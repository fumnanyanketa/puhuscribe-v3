# written-form-feedback: build notes

Real bug from the owner's test on the live site, 5 November 2026. No spec. Branch `factory/written-form-feedback`, pull request https://github.com/fumnanyanketa/puhuscribe-v3/pull/44 (not merged). Commit `1ed094e`.

## The bug

On "Hear it, say it", line "Hei! Mä oon Aino." (spoken) / "Hei! Minä olen Aino." (written). Saying the spoken form gave "clear". Saying the written form gave "Close. Listen to Mä once more, then try again."

Debug triage: a real bug.

## Proven cause

`worker/speech.ts` sent Azure only the spoken line as the pronunciation reference text, for both `/api/speech/say` and `/api/speech/recall`. Azure scores the audio against that reference and its transcript leans towards it. A well said "Hei! Minä olen Aino." can come back as "hei mä oon aino" with mä and oon scored low. The rules (`classifySpeech` in `src/lib/speech-feedback.ts`) then see the spoken line said in full ("clear"), and the flag step turns it into "close" with the hint on the lowest scored flagged word, "Mä".

Evidence, from a probe run through vitest against the unchanged code:

- Transcript "hei minä olen aino" (the written words) with every one of the 64 possible sets of flagged words: the only messages are "Yes, that was clear.", "Listen to Hei" and "Listen to Aino". None says "Mä".
- Transcript "hei mä oon aino" with mä 22 and oon 35 flagged: "Close. Listen to Mä once more, then try again." This is the owner's message exactly.

So the owner's message needs a transcript holding "mä", which is what the spoken reference produces. The probe also showed a second flaw: a flagged written word (minä, olen) was never hinted, because the flag step looked only at the spoken line's words (`lineWords(target.spoken)`).

Not confirmed live: I tried to check whether the Azure settings were available locally (printing only yes or no) so I could send the voiced written line (`content/drafts/meeting-people-new-colleague/audio/1-kirja.mp3`) to Azure against the spoken reference. The session's safety rule refused it because it reads the local settings file. Two ways to confirm: look at the transcript stored for the owner's try (`speaking_attempts.transcript` in the live database, which agents may not read), or run that one Azure call yourself.

## What was built

- A try is checked against the spoken line first, as before. If it was heard but not clear, and the written line has other words, it is checked a second time with the written line as Azure's reference text. The better answer counts: the better feedback class, and on a tie the answer whose words Azure scored higher on average, else the first.
- The second answer is judged against the written line only, because Azure scored no other words, so its hint always names a written word.
- The flag step now looks for the flagged word in the line the learner matched (spoken, written, or both mixed), so a badly said written word gets its hint.
- Both speech routes use this: "Hear it, say it" and the recap (`/api/speech/say`), and spoken recall in review (`/api/speech/recall`).
- One try still takes one slot of the rate limit (40 checks in 10 minutes). The attempt row stores the transcript of the answer that counted and the cost of each call that answered. If the second call fails, the first answer is used and only one call is costed.
- The speech provider module (`worker/providers/speech-feedback.ts`) is unchanged; the route asks it twice. Swapping the provider still changes that one file.

Files: `src/lib/speech-feedback.ts`, `worker/speech.ts`, tests in `src/lib/speech-feedback.test.ts`, `worker/speech.test.ts`, `worker/recall.test.ts`, and `worker/test-fakes.ts` (the counting fake now passes the reference text to its answer function).

## Azure cost, per option

Azure bills by audio length for each call (S0: $1 per audio hour; F0: free up to 5 hours a month).

- Chosen, second call only when needed: a clear spoken try is 1 call, as before. A try that is not clear on the first call costs 2 calls. That is every written form try, and every badly said spoken try. A 3 second try goes from about $0.0008 to $0.0017.
- Always check both forms: 2 calls on every try, double the cost of today.
- Transcribe first without a reference, pick the closer form, then assess: also 2 calls on every try.
- One call against the written line only: breaks the spoken form, which is the form the product teaches first.

## Statements and tests

Labels `[written-form-feedback N]`:

1. The written form said well is clear. Tests: `src/lib/speech-feedback.test.ts`, `worker/speech.test.ts` (the owner's line, Azure shaped answers, two calls, cost of two), `worker/recall.test.ts` (minä in review is graded Good).
2. The written form with a badly said word hints at that written word ("olen"). Tests in `src/lib/speech-feedback.test.ts` (two, one for the flag step alone) and `worker/speech.test.ts`.
3. The spoken form is judged as before: said well it is clear after one call; with a badly said word it keeps its spoken hint ("oon") whichever way Azure answers the written reference. Tests in both files.
4. The second call happens only for a heard try that is not clear on a line with other written words; ties go to the higher scored answer; a failed second call leaves the first answer with the cost of one call. Tests in `src/lib/speech-feedback.test.ts` and `worker/speech.test.ts`.

Proof that the tests catch the bug: before the fix, the route test for statement 1 answered `close` with the hint "Mä", the flag step test answered `clear`, and the recall test failed. With `worker/speech.ts` put back to main, the recall test fails again.

## Checks

- `npx vitest run src/lib/speech-feedback.test.ts worker/speech.test.ts worker/recall.test.ts worker/providers/speech-feedback.test.ts`: 92 passed.
- `npm run eval:speech`: 30 of 30 golden cases, pass rate 100 percent. No golden case was changed or added; the golden test checks the set holds exactly 30 cases, so the new cases are unit tests instead.
- `npm run typecheck`: passes. `npm run lint`: passes.
- `npm run format:check`: fails on 13 files in `design-drafts/` that are already unformatted on origin/main. My changed files pass `prettier --check`.
- `npm test`: 1338 passed, 2 skipped, 1 failed: `[tooling 13] a clean change passes with no advice` in `scripts/hooks/commit-tool.test.ts` took 6.9 seconds and failed once under the full run; run alone, all 13 tests in that file pass. Not related to this change; cause not proven.
- Commit hook (lefthook): Prettier and gitleaks passed.
- Browser tests not run locally (they need the local Supabase). Every speech fixture the browser tests use gives the same feedback as before (checked with a probe), and the fake costs nothing. The pull request's browser job runs them.

## Unfinished or uncertain

- The live Azure behaviour is inferred from the code and the owner's message, not observed (see above).
- The tie rule (higher mean word score wins) is a reasoned choice, not measured on real clips. Risk test 3 should check it.
- The word error rate eval (`scripts/eval/speech-wer.ts`) still checks each clip once against the spoken line. Left unchanged to keep the scope to the bug.
- The repository is public; the branch push and the pull request are public.

## Run it locally

From the worktree: `npx vitest run src/lib/speech-feedback.test.ts worker/speech.test.ts worker/recall.test.ts`. To try it in the app, the speech provider must be Azure; the fake answers both references the same way.

Result: checks pass
