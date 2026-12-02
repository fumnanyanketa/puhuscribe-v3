# Build notes: 16-tutor-step (Otso, the AI tutor), round 1

Branch `factory/16-tutor-step`, pull request https://github.com/fumnanyanketa/puhuscribe-v3/pull/24 (not merged). Owner's fast route of 3 November 2026: tests paused except the database test for the new table; the screens were checked by looking at them at 375 px.

## What was built

- **Where Otso appears.** From stop 4 of the road ("units 4 to 6" in the spec now means stops 4 onwards), a lesson ends with Otso's chat, named "Use it" in the top bar. It sits after Keep it and **before** the island step: the chat warms the learner up, and the island line stays the last thing a stop leaves them with. The frame now takes the step's position, so two steps named "Use it" count correctly ("step 5 of 6", "step 6 of 6").
- **The chat, as the owner's mockup.** Otso's lines are milky bubbles on the left with the English under them; the learner's answers are mint bubbles on the right; a "1 of 3" counter, then "2 of 3 · Otso's replies are written by AI and checked to use only words you know."; the composer with field, microphone (send when there is text) and ä and ö keys; "Nicely done" and a peach tip at the end. Otso's AI-made portrait (36 px round, `public/otso/avatar.webp`, alt "Otso, your AI tutor") sits beside his name with a quiet "AI" note; a mint "O" stands in if the file cannot load. No audio for his AI lines; his opening, fallback lines and the tip are approved lines with audio.
- **Rules in code** (`src/lib/tutor-words.ts`): every word Otso says must be the spoken shape of a met form or a name from a met dialogue; every pair of neighbouring words must occur in a met approved line (strict, `content/checks/tutor-thresholds.json`). Two retries name the failing words and pairs (never the learner's text), then an approved line of today's dialogue is served, then "That is enough Finnish for now. Nice work." The English meaning is shown only if short, plain and free of words like "wrong".
- **AI provider** (`worker/providers/ai.ts`): Anthropic's Messages API through the official SDK (`@anthropic-ai/sdk` 1.1.0, MIT, pinned), model `claude-haiku-5-5`, thinking off, effort low, JSON output, 300 tokens, 15 seconds by AbortController and a timer, no library retries. Dated price table; models that need data retention are refused. A fake with fixtures for tests and evidence.
- **Spoken answers**: a plain transcription mode in `worker/providers/speech-feedback.ts` (no reference text), route `POST /api/tutor/transcribe`. It needs the tutor consent and a voice consent of version `voice-2026-11.1`, whose text now names this use; the transcript returns to the learner to check, then goes to Anthropic as their reply. It uses job 10's rate limit slot (no content) and stores nothing.
- **Consent, account, privacy.** A consent screen before the first chat (`src/lib/tutor-consent.ts`, `tutor-2026-11.1`); "Not now" turns Otso off. The account page has a "Talk with Otso" On/Off row (email accounts). The privacy notice gains "Talking with Otso" with the owner's line, Anthropic in the processor list (United States), and "Calls to Otso" in what we keep.
- **Database**: `20261103140000_tutor_consent_kind.sql` adds `ai_tutor` (its own file: a new enum value cannot be used in the transaction that adds it). `20261103140100_tutor_calls.sql` adds `tutor_calls` (no text column), `private.tutor_limits` (2 chats a day, email accounts only, $10 a month, $0.3333 a day, $0.002 reserved per call), `reserve_tutor_call` (security definer, locks, every cap counted on reserved cost before the call, a slot never given back), `tutor_allowance`, job 10's withdrawal trigger narrowed to voice kinds, and the export.
- **Secrets**: `ANTHROPIC_API_KEY` is written as a Worker secret by the pull request preview and main link uploads (`scripts/ci/write-test-settings.ts`, `.github/workflows/checks.yml`), never into the browser files. The local and CI browser tests get no key, so earlier jobs never meet the step.

## Which "done when" statements the work covers

Built: 1 (stop 4, provider, consent, email only, cap), 2 (no route or page), 4, 5, 6, 7, 8, 9 (meaning shown under the line per the mockup instead of behind a button), 10, 11, 12, 13, 14, 15, 16, 17, 19, 20 (300 tokens, 15 s, slot per retry), 21 (nothing logged), 22, 23 (nothing stored), 24, 25, 26, 27 (adjusted: the owner chose Anthropic in the United States, so the EU region rule is replaced by the notice line), 28 and 29 (run, see below), 33 (docs/tutor.md, README cost row), 34 (the owner's portrait).

Changed from the spec, with reasons:
- Statement 3: no `/api/tutor/done` and no stored step. The island step on main also stores nothing, and storing `use` would skip the island step on a reload. A reload restarts Otso from his opening; the day's caps still count.
- Statement 4: a provider failure on the first try shows "Otso is not available right now."; on a retry an approved line is served (statement 14).
- The cap note uses the gentle status style, as the owner asked for "a kind note"; service trouble keeps the problem style.

## Tests and checks

- pgTAP for the new table: `supabase/tests/database/tutor_calls.test.sql`, 37 tests labelled `[tutor 19]`, `[tutor 22]`, `[tutor 24]` (a learner reads and finishes only their own rows, cannot insert, delete or change `reserved_usd`; consent, guest, one call at a time, turn order, two chats a day and the money cap each refuse; a withdrawn tutor consent leaves kept recordings alone; rows go with the account). **Not run**: there is no Docker here. It runs after the next apply on main, beside the island test (new step in `apply-test-db`). If it fails there, it blocks the main link until fixed.
- Updated pinned tests (correct updates, not weakened): `data_model_schema.test.sql` (new table, enum, consent value), `analytics.test.sql` (catalogue finds `tutor_calls`), `src/lib/voice-consent.test.ts` (fingerprint of `voice-2026-11.1`), `src/privacy/first-layer.test.ts` (six sections), `e2e/speaking-feedback.spec.ts` (voice label). Already stale before this job and left alone: `daily_review.test.sql`'s table list lacks `island_lines` and now `tutor_calls`.
- `src/lib/database.types.ts` was edited by hand in the CLI's format, because no local database could run. The full run's "types match" step must confirm it (lesson: types must be the CLI's exact output).
- Commands run: `npx tsc -b` (clean), `npx eslint` on every changed file (clean), Prettier, lefthook's gitleaks on every commit (no leaks), `npm run build` (passes, including the built secrets and built files checks), `PUHUSCRIBE_EVIDENCE=1 npx playwright test e2e/tutor-evidence.spec.ts --project=chromium` (screenshots only, mocked answers), `AI_PROVIDER=fake node scripts/tutor-eval/run.ts` (harness: 100 % with an approved line, and with a planted outside word M2 0 % and every turn served by an approved line, as expected). No Vitest or browser test suite was run (paused).

## The live quality check

Workflow "Tutor eval", run 41648647247 (on this branch, through a temporary push trigger that was removed afterwards; from now on it is manual only, once on main). Claude Haiku 5.5, 102 replies, 149 calls, $0.10. Results: `factory/jobs/16-tutor-step/evidence/tutor-eval-results-anthropic.json`.

| Measure | Result | Bar |
|---|---|---|
| M1 allowed words in the model's raw replies | 95.9 % | 97 % (missed) |
| M2 first try with no outside word | 85.3 % | 80 % (estimate) |
| M3 turns served by an approved line: strict, middle, off | 13.7 %, 13.7 %, 3.9 % | 20 % at strict (estimate) |
| M4 served words that are allowed | 100 % | 100 % |
| M5 served tips that were offered | 100 % | 100 % |

M1 misses the scope's bar by 1.1 points. Learners never see an outside word (M4), because failing replies are retried or replaced; the miss costs retries and fallbacks, not trust. The spec says the next step is the larger model (Sonnet 5.5, about 20 times the price); I did not switch, because the owner chose Haiku. The most common outside words were spoken question forms with a clitic the learner had not met as one word (`haluuksä`, `tuuksä`, `nukuitsä`). Many served replies reuse dialogue lines whole, so some answer loosely (a learner's "Minä olla hyvä kiitos" got "Litra on viis euroo."). The 30 line reading by the reviewer before launch is still owed.

## Unfinished or uncertain

- Not checked: Anthropic's data processing terms and transfer basis (the manager checks before real learners), and what Anthropic keeps for Haiku 5.5 (the notice says only what is known).
- Spoken answers were not tried with a real microphone or the real speech service.
- The transcription cost is not logged (it has no text-free cost row of its own; on the F0 tier it is free).
- Statement 31 stays open, as the spec says. Statement 18's hostile set and statement 30's judge and Voikko pass were not built (tests paused).
- Lines for `.env.example` (the builder does not open `.env*` files): `AI_PROVIDER=` with the comment "anthropic (default) or fake", and `ANTHROPIC_API_KEY=` noting it is now also read by the Worker for the tutor.

## How to run it locally

`npm run build`, then `PUHUSCRIBE_EVIDENCE=1 npx playwright test e2e/tutor-evidence.spec.ts --project=chromium` for the screens with mocked answers. A real chat needs a local Supabase with the migrations and `ANTHROPIC_API_KEY` in `.env.local`; the preview link of the pull request has the key as a Worker secret.

Result: checks pass
