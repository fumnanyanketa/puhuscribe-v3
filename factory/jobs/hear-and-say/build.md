# Build notes: Hear it, say it (hear-and-say), round 1

Fast route, 3 November 2026. Branch `factory/hear-and-say`, worktree `.worktrees/hear-and-say`, pull request https://github.com/fumnanyanketa/puhuscribe-v3/pull/23 (not merged). Owner's choice: "Hear + say per line, short recap".

## What was built

- **Hear it, say it** (step 1, stored as "hear"). Each line shows as Hear it did, then Say it's record button with the same consent sheet, feedback states and "I can't speak right now". "Next line" appears after a try. Without speaking feedback ("Not now" or withdrawn) or after "I can't speak right now", the learner hears each line and moves on, as in Hear it. "Not now" is remembered for the rest of that page's session, so the recap does not ask again.
- **Recap** (step 3, stored as "say"). At most 3 key lines from memory. The card shows the speaker and Meaning; the Finnish is covered by a quiet "Show the Finnish" in a soft dashed box until a try or a tap. "I can't speak right now" ends the recap, as it ended Say it.
- **Key line rule** (`keyLinesOf`, `worker/session-plan.ts`): a line's score is its distinct forms that enter review in this lesson (readable, no card yet). Top 3 scores, ties to the earlier line, asked in line order. Sent as `keyLines` with the session; the app falls back to the first three lines when it is missing. A failed card read counts every form as new.
- **Progress bar**: "Hear it, say it" fills 3 shares, each other step 1 (`STEP_SHARES`, `src/components/SessionFrame.tsx`).
- **Tip**: one sentence added, "After each line, say it back." The recorder and consent sheet wait until it closes. Focus goes back to "Next line", or "I can't speak right now" before a try.
- **Step names** (eye and screen reader): "Hear it, say it", "Understand it", "Recap", "Keep it", "Use it".
- **Server**: `POST /api/speech/say` accepts a line at no step yet as well as at Understand it. Migration `supabase/migrations/20261103170000_hear_and_say.sql` alters the attempts insert rule to allow a session at no step yet. No grant changes.
- `design.md` describes the two screens, the bar shares and the tip sentence.
- Files: `src/screens/SayIt.tsx` (the shared screen `SpeakLines` and the recap), `src/screens/HearIt.tsx` (now a thin wrapper), `src/screens/LineCard.tsx` (`cover` prop), `src/screens/FirstLessonTip.tsx`, `src/screens/session-steps.ts`, `worker/speech.ts`, `worker/api.ts`, `worker/learner-db.ts` (`cardFormIds`), `worker/test-fakes.ts`.

## Tests and what they protect

No spec with numbered statements (fast route). Labels used:
- `[hear-and-say recap]`: `worker/session-plan.test.ts` (4 cases of the key line rule), `src/screens/session-steps.test.ts` (recap takes the named lines; falls back to the first three).
- `[hear-and-say bar]`: `src/screens/session-steps.test.ts` (bar shares).
- `[hear-and-say]`: `worker/speech.test.ts` (a say at no step yet is checked), `src/screens/session-steps.test.ts` (first step shows the card with play buttons while loading), `supabase/tests/database/speaking_feedback.test.sql` (learner C: allowed at no step, still refused at "hear"; plan 101 to 103).
- Existing unit tests that pin the step names were updated to the new names, keeping their labels and assertions (`session-steps.test.ts`, `keep-it.test.ts`, `patterns-panel.test.ts`).

## Check results

- `npx tsc -b`: pass. `npx eslint` on every changed TypeScript file: pass. Prettier and gitleaks through the lefthook commit hook: pass on all three commits.
- Not run, by the owner's pause until the MVP: Vitest, Playwright, pgTAP, evals.
- Browser check at 375 x 812 (Chromium, Playwright driving `npx vite` with the API mocked by `e2e/lesson-mocks.ts` and the tone microphone stub): no horizontal scroll on any screen (scrollWidth 375). Screenshots in `factory/jobs/hear-and-say/evidence/` on the branch.

## Unfinished or uncertain

- **Preview link**: a spoken try during Hear it, say it fails on the preview until merge, because the preview uses the shared test database and the migration reaches it only on merge. The recap works there.
- **Browser tests in `e2e/`** still walk the old Hear it then Say it flow and look for headings "Hear it" and "Say it". They need updating before the full run.
- Screenshots use the made up test lines of `e2e/lesson-mocks.ts`, not approved content.
- Merge with `factory/16-tutor-step`: this branch renames entries in `LOOP_STEPS` (`src/components/SessionFrame.tsx`) and `SESSION_STEPS` (`src/screens/session-steps.ts`). If the tutor job adds a step to either list, expect a small conflict there. The tutor builder had no tracked file changes when this was pushed.

## How to run it locally

`npm ci`, then `npx vite --port 5193 --host 127.0.0.1`. Without a local database, drive `/session` with the mocks: the script used is `node shoot.mts <worktree> <out>` in this session's scratchpad (it calls `mockLesson` and `stubMicrophone` from `e2e/`).

Result: checks pass
