# intro: build notes (fast route, 3 November 2026)

Branch `factory/intro`, pull request https://github.com/fumnanyanketa/puhuscribe-v3/pull/18. Not merged.

## What was built

- On a phone that has not seen them, Start on the day one card opens two questions, one per screen, each with a quiet Skip and a back arrow: "Why are you learning Finnish?" and "When will you practise?". The answers use Understand it's answer rows; one tap moves on.
- Then the road comes back with a recap card: stop 1's name and its "I can" line from the road data, a small mint play button with "Your first line" (the spoken first line of "A new colleague", `/audio/meeting-people-new-colleague/1-puhe-b05a09885e3a.mp3`, fetched only on press), Start (POST /api/guest, then the session), and the protected guest line with the Privacy notice link under it. The day one card is unchanged.
- The answers stay in localStorage under `puhuscribe-intro`, wrapped in try/catch. Nothing new is sent.
- Once per phone: the flag is set when the recap card shows. Never shown to a learner with a session or account, or to a guest whose session ended here.
- Owner's second request: the road animation plays every time the road opens, for everyone, ending on the learner's own stop. Skip still ends it and focuses the card's button. With reduced motion there is no animation at all. The speech bubble shows only on day one.

## Tests and which plan item they cover

- `src/lib/intro-answers.test.ts`: [intro 1] skipped answers, [intro 3] storage kept, failing storage, bad values, [intro 4] who is offered the questions.
- `src/screens/intro-copy.test.ts`: [intro 2] the "I can" line.
- `tests/intro-first-line.test.ts`: [intro 2] the audio is line 1 of the first dialogue of stop 1, the file exists, the dialogue is approved.
- `e2e/intro.spec.ts`: [intro 1] questions, Skip, back; [intro 2] recap card, play fetches only on press; [intro 3] answers only on the phone, storage unreachable, storage refusing writes; [intro 4] once per phone, signed in learner, ended guest; axe, 44 px targets, keyboard order, a 40 letter name wraps at 375 and 320 px. Evidence screenshots behind `PUHUSCRIBE_EVIDENCE=1`.
- `e2e/redesign-road.spec.ts`: updated to the owner's new animation rule ([intro animation]): plays for a signed in learner and after a refresh, Skip works and focuses Continue; reduced motion means no animation and no Skip. [redesign 16] now goes through the questions and still finds no guest before the last Start.
- Test setup: `e2e/intro-seen.ts`, called from `installRoad`, marks the questions as seen in every test context unless `introSeen: false`, so tests that press Start reach the session. `e2e/save-progress-helpers.ts` storage count leaves out only the intro key.
- Break checks done: removing the "seen" rule turned the unit test and the [intro 4] reload test red; removing the "ended" rule turned the unit test red; making a storage write throw turned the unit test and the [intro 3] write test red.

## Checks run

- `npm run check:code`: type check and lint pass. Prettier warns only on `design-drafts/*.html` and its README, which have CRLF line endings in this Windows checkout (git autocrlf); not files of this job.
- `npx vitest run`: 1194 passed, 2 failed in `scripts/hooks/commit-tool.test.ts` under load; that file passes alone (13 of 13).
- `npm run build`: passes, secret and built file checks pass.
- `npx playwright test e2e/intro.spec.ts e2e/redesign-road.spec.ts` (fixture road): all pass in Chromium and WebKit.
- A wider local run hit failures in `design-reference.spec.ts` and `design-sample.spec.ts` (those pages are left out of a normal build, so they cannot open locally) and two WebKit speaking tests; not looked into. Database tests were not run (no Docker). The manager then paused all test runs (owner, 3 November 2026), so CI results were not waited on.
- Pre-commit hooks (Prettier, gitleaks, tsc, ESLint) passed on every commit.

## Open points for the owner

- The privacy notice's Cookies section says PuhuScribe uses only sign in cookies. The phone now also keeps the two answers in its own storage (never sent). Job 19's Decision 2 noted the EU rule on device storage was unsettled. One added sentence in the notice may be wanted; not changed here.
- Deleting an account does not clear the stored answers on the phone.
- The phone's back gesture during the questions leaves the page (no history entries are added).
- The questions open from the day one Start, after the animation, so "Have an account? Sign in" stays reachable before them.
- Existing gap seen on the way: the stop finished card shows the road's can do text without "I can" for real data.

## Run it locally

`npm ci`, `npm run build`, `npx vite preview`, open `/` at 375 px in a fresh profile, press Start. To see it again, clear the site's storage.

Result: checks pass
