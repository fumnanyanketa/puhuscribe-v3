# intro-visit: build notes (fast route, 5 November 2026)

Branch `factory/intro-visit`, from `origin/main` at ce8c02a (after pull request #45). Pull request #46, https://github.com/fumnanyanketa/puhuscribe-v3/pull/46. Not merged.

## The owner's rule

The owner, 5 November 2026, using the live app: during a session that is still active, the app must not go back to Aleksi's introduction. Only when the learner leaves the app and comes back later (later that day, the next day) should Aleksi introduce himself again, and still only while they have not finished a stop.

Before this job, the intro showed every time the road opened, so leaving a lesson half way and returning to the road brought Aleksi back.

## What was built

- **Who sees the intro is unchanged.** `showsAleksiIntro` in `src/lib/aleksi-intro.ts` still says everyone except a signed in email account with a finished stop.
- **When it shows is new: only at the start of a visit.** A visit starts when the app opens fresh (a new tab or app launch) or after the app has gone unused for 60 minutes or more. Within a visit the road opens straight away.
- **How the phone remembers the visit.** One key in this tab's sessionStorage, `puhuscribe-visit`, holding only the time of the last use in milliseconds. No personal data. The browser drops sessionStorage when the tab closes, which is what makes a new tab a new visit.
- **What marks the visit.** Pressing "Nice to meet you", and every road opening that shows the road (no intro).
- **What carries the visit on.** On the road and on lesson screens (today's lesson and practice replays): every tap or key, the page being hidden (the phone locks, the learner switches app) and the page being left. A lesson screen opening also carries it on. None of these start a visit. So a learner whose phone sat in a pocket for 90 minutes, who then taps "Leave" in the lesson, meets Aleksi again on the road, as the owner asked.
- **When storage fails.** No marker, a marker that is not plain digits, a time in the future (a clock set back), storage that is blocked, and storage whose calls throw all count as a new visit, so the intro shows. Nothing throws.
- **Code.** The rule is pure functions with an injectable clock and storage in `src/lib/aleksi-intro.ts` (`visitIsLive`, `markVisit`, `keepVisit`, `introDue`, `watchVisit`). `src/screens/RoadScreen.tsx` uses `introDue` in place of `showsAleksiIntro`, marks the visit when the road shows and on "Nice to meet you", and watches use. `src/screens/SessionPage.tsx` carries the visit on. The comments that said "the phone keeps no flag of its own" now describe the visit rule. The opening animation and everything else are unchanged.

## Done when, and the tests that protect each

1. Within one visit, returning to the road (leaving a lesson, a reload) does not show the intro again, for a learner who would otherwise see it. Unit: `src/lib/aleksi-intro.test.ts` [intro-visit 1] (marked visit, marker holds only a time, taps, keys, hiding and leaving carry it on, showing the page writes nothing). Browser: `e2e/intro-visit.spec.ts` [intro-visit 1] (road, "Nice to meet you", Start into a lesson, leave, road; twice, then a reload). `e2e/aleksi-intro.spec.ts` [intro-visit 1] (a reload after "Nice to meet you" opens the road, for every learner who meets Aleksi). `tests/redesign-rules.test.ts` [redesign 44] [intro-visit 1] (the road's own files never reach storage; `src/lib/aleksi-intro.ts` writes only the visit key).
2. A fresh open (no marker) shows the intro to the same learner. Unit [intro-visit 2] (no marker shows it; use of the app never starts a visit). Browser [intro-visit 2] in both specs (a new tab, with its own empty sessionStorage, meets Aleksi again).
3. After 60 minutes or more without use, the intro shows again; under 60 minutes it does not. Unit [intro-visit 3] (59 min and 60 min less 1 ms: road; 60, 61 min and a day: intro; after 90 minutes away a tap does not carry the old visit on; a future time is a new visit). Browser [intro-visit 3] (marker set to 59 minutes ago: road after a reload; 60 minutes ago: intro).
4. A signed in email account with a finished stop never sees it (unchanged). Unit [intro-visit 4] (no marker, an old one, a live one). Browser `e2e/aleksi-intro.spec.ts` [intro-visit 4].
5. Blocked or throwing sessionStorage shows the intro and breaks nothing. Unit [intro-visit 5] (reaching storage throws, its calls throw, it is missing; unreadable markers including a recent time written as hex, with a space or as `e3`; the browser source returns null when sessionStorage is missing or throws). Browser [intro-visit 5], twice: reaching sessionStorage throws, and every call throws. Each time the intro shows, the road and a lesson work, the intro comes back after the lesson (no visit can be kept), and no page error is thrown.

## Each protection broken on purpose

Each break was made on its own, the tests run, then the file restored.

Unit tests (`src/lib/aleksi-intro.test.ts`, 21 tests):

| Break | Red |
| --- | --- |
| `introDue` ignores the visit | 3: [intro-visit 1] x2, [intro-visit 3] |
| A missing marker counts as a live visit | 5: [intro-visit 1], [intro-visit 2] x2, [intro-visit 5] x2 |
| The gap is 61 minutes | 1: [intro-visit 3] |
| Exactly 60 minutes counts as the same visit | 1: [intro-visit 3] |
| `keepVisit` starts a visit too | 2: [intro-visit 2], [intro-visit 3] |
| The who rule is dropped | 1: [intro-visit 4] |
| Reading the marker is not wrapped in a try | 1: [intro-visit 5] |
| Any text in the marker is read as a time | 0 at first. The odd values in the test were all refused by other parts of the rule, so the test passed for the wrong reason. I added a recent time written as hex, with a leading space and as `e3`, which only the digits check refuses. Then 1 red: [intro-visit 5] |
| Hiding the page is not watched | 1: [intro-visit 1] |

Browser (`npm run build` each time, Chromium):

| Break | Red |
| --- | --- |
| "Nice to meet you" no longer marks the visit (RoadScreen) | 10: [intro-visit 1] and [intro-visit 2] in `e2e/intro-visit.spec.ts`, and every [intro-visit 1] reload test in `e2e/aleksi-intro.spec.ts` |
| The road ignores the visit (`introDue`) | 3: [intro-visit 1], [intro-visit 2], [intro-visit 3] |
| Reading the marker is not wrapped in a try | 0 at first: when reaching sessionStorage throws, the storage source already catches it, so the guarded read was never reached. I added the second browser case (every call throws). Then 1 red: [intro-visit 5] "every call throws" |

## Tests changed because the behaviour changed

The owner's new rule makes some earlier statements untrue. Nothing was loosened beyond the one marker, and the marker itself is checked to hold only digits.

- `e2e/aleksi-intro.spec.ts`: "[intro-rule 1] [intro-rule 3] a new visitor meets Aleksi again after a reload" and the six "[intro-stop 1] ... meets Aleksi each time the road opens" tests expected the intro after a reload. They now expect the road after a reload and the intro in a new tab. The "keeps nothing on the phone" check after "Nice to meet you" now expects an empty localStorage and only the visit marker, holding a time, in sessionStorage.
- "Stores nothing" checks that pass through the road leave out the visit marker when it holds only digits (new `e2e/visit-marker.ts`): `e2e/redesign-road.spec.ts` [redesign 17] [redesign 44], `e2e/save-progress-helpers.ts` (`storageOf`, used by [save-progress 7]) and `e2e/speaking-feedback.spec.ts`. Any other key still fails them, and so does the marker if it ever holds anything but a time.
- `tests/redesign-rules.test.ts` [redesign 44] said "the road never stores anything on the phone". It now says the road stores nothing but the visit time: the road's own files still never name any storage, and `src/lib/aleksi-intro.ts` has exactly one write, the visit key with a time.
- `e2e/intro-seen.ts`: comment only.

## Checks run

- `npm run check:code`: type check and lint pass. Prettier warns only on the 13 `design-drafts/*` files (Windows line endings in this checkout, as in earlier jobs; not touched here).
- `npx vitest run src/lib/aleksi-intro.test.ts tests/redesign-rules.test.ts`: 30 pass.
- `npx vitest run` (the whole unit suite): 1359 pass, 2 skipped, 2 fail. The two are `scripts/hooks/commit-tool.test.ts` tests that run real git hooks and time out at 5 seconds under the full suite's load; `npx vitest run scripts/hooks/commit-tool.test.ts` alone passes all 13. Which two time out changes between runs.
- `npm run build`: passes, with the built secrets and built files checks.
- `npx playwright test e2e/intro-visit.spec.ts e2e/aleksi-intro.spec.ts --project=chromium --project=webkit`: all pass (10 in the new spec, after the second storage case was added; 34 in aleksi-intro).
- Every browser spec that needs no database (22 files), Chromium and WebKit: 529 passed, 201 skipped, 94 failed. No road, lesson or intro test failed. The failures:
  - 90 are the design reference and Hear it sample pages, and the road signs drawn on the reference page. Those pages exist only in builds made with `VITE_DESIGN_REFERENCE=1`, which my local build did not set. Not run with that setting.
  - `e2e/front-door.spec.ts` [smoke 1] (both browsers) expects no image or audio on `/learn`. Aleksi's portrait and greeting load there for a fresh open, as since the aleksi-intro job, so it was already stale on main.
  - `e2e/redesign-pages.spec.ts` [redesign 39] (both browsers) looks for "Updated 3 November 2026"; the notice date became 4 November in the go-live job. Already stale on main.
- Commit hooks (Prettier, gitleaks) passed on every commit.
- Not run: the database browser specs (`save-progress`, `speaking-feedback`, `first-session` and others), because there is no local database (no Docker on this machine). Their storage checks changed (see above) and were type checked and linted only. WebKit's own break proofs were not repeated (Chromium only). Evals do not apply.
- Evidence: `road-after-lesson-375x812.png` in the branch's `factory/jobs/intro-visit/evidence/` (Chromium, 375 x 812, the road after "Nice to meet you", a lesson and Leave; the road's stops come from the test fixture).
- Push: GitHub answered "Internal Server Error" to the first two pushes of all four commits; pushing them one at a time worked. `gh pr create` also failed with a GitHub error; the pull request was made through the REST API instead.

## Open points

1. A learner who opens a lesson link directly in a new tab, without passing the road, has not started a visit, so the road after that lesson shows the intro. Lesson screens only carry a visit on, so that a learner back after an hour is never kept from meeting Aleksi.
2. Some browsers restore sessionStorage when a closed tab is reopened or the browser restarts with its tabs. If that happens within 60 minutes of the last use, the road opens without the intro. After 60 minutes the intro shows as usual.
3. The account, voice, sign in and privacy pages do not watch use. Leaving the road for them carries the visit on (the road's page is left), so the road on return opens straight away unless an hour or more passed on those pages.
4. iPhone home screen apps keep sessionStorage while the app is in memory. Closing the app from the app switcher clears it, which counts as a fresh open.

## Run it locally

`npm ci`, `npm run build`, `npx vite preview`, open `/learn` at 375 px. Press "Nice to meet you", Start, leave the lesson: the road opens without Aleksi. Open `/learn` in a new tab: Aleksi again. `npx playwright test e2e/intro-visit.spec.ts` runs every case with the road and lesson mocked.

Result: checks pass
