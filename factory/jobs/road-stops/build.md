# road-stops: build notes (fast route, 5 November 2026)

Branch `factory/road-stops`, started from the local branch `factory/intro-visit`, then rebased onto `origin/main` at 708c3a0 (after pull requests #46 intro-visit and #47 no-age-limit). Pull request #49, https://github.com/fumnanyanketa/puhuscribe-v3/pull/49. Preview link (behind Cloudflare Access): https://factory-road-stops-puhuscribe-preview.fumnanya.workers.dev. Not merged. Main has since gained #48 (landing headline only); GitHub reports the pull request as mergeable.

## What was built

- **Stop pictures.** The 36 approved unDraw pictures are in `public/stops/01.svg` to `36.svg`, shrunk with svgo 3.3.2 (about 1.6 to 16 kB each, 236 kB in all). Their source and licence are in `design/stop-pictures/README.md`. That note could not sit inside `public/stops/`: the test `[content 17]` keeps `public/` to images only, so no text travels into the built app. `src/road/stop-pictures.ts` gives each stop its address and its width to height ratio, so a picture's room is kept before it loads.
- **Pictures on the road.** Each sign shows its stop's picture just above its board, smaller toward the sun. With the card gone, the signs spread down the road toward Start (`signSpots` in `src/components/landscape-geometry.ts`, only when pictures are on; the landing page and the reference page draw the road as before). The farthest sign keeps a little more room below the sun. The existing sign fitting still decides how many signs show, with two changes. A board and its picture count as two boxes, because one box round both would cover the empty corners beside a narrow picture. And no picture may stand behind the "you" marker. In number pin mode (text at 200 percent, or a name that wraps) the pins keep their pictures only when everything fits. Otherwise the pictures go first, then signs.
- **Opening animation.** The signs pop up one after another, nearest first, while the road is drawn toward the A1 sun. Each picture pops a moment after its board, then the view settles as before. The whole opening is still about 4.5 seconds. Skip and the 6 second failsafe are unchanged. With reduced motion the end state shows at once, with no pop.
- **Clean road for everyone.** The bottom card is gone. That covers the stop name, "Stop 1 · 4 short lessons", the number tile, "Have an account? Sign in", the guest note, the privacy link, the review count and minutes, "Next stop" and "Practise ... again". The bottom now holds one Start, the app's mint button, centred, 56 px tall and not full width (`src/road/RoadStart.tsx`).
- **The person button.** It is unchanged. For a visitor with no account it opens the account page, which says "There is no account on this device." and offers "Sign in with your email". So nothing needed building; a test now protects it.
- **Finished stops.** Tapping a finished stop's sign still opens its practice sheet for a signed in learner.
- **Aleksi's bubble.** On the road shown right after "Nice to meet you", his round photo and "These are the stops I’ll take you through." sit above Start. The photo uses the owner's crop: cover, 50% 18%, scale 1.12 from 50% 30%. The bubble keeps its room during the opening animation but stays hidden, then fades in once the animation is over (at once with reduced motion). It is not shown on later road opens in the visit, to learners who do not meet Aleksi, or after Start has been pressed.
- **Aleksi's stop screen** (`src/road/StopScreen.tsx`), as in the mockup:
  - A back button to the road.
  - The stop's picture, large.
  - Aleksi's photo with two bubbles: "This is stop N, **name**." (the screen's heading, focused when it opens) and "Here you’ll learn to ...".
  - A full width mint Continue with its arrow.
  - Only for a visitor with no account, one quiet line: "Starting creates a guest account on this device so your progress is saved." and the "Privacy notice" link. No age, and no Finnish on the screen.
  - The phone's back gesture also returns to the road: the screen adds one history entry. It keeps nothing on the phone.
- **The 36 second person lines** are one map in `src/road/stop-can-do.ts`, written from the published stops in `supabase/migrations/20261101120100_load_road_stops.sql`. For example, "say who you are and where you’re from, and ask the same".
- **What Start does** (`src/road/start-plan.ts`), so Continue does exactly what Start or Continue did on the old card in each state:

  | State | Start | Then Continue |
  | --- | --- | --- |
  | Visitor, day one | Stop screen for stop 1 | Guest account through the Turnstile flow, then the lesson |
  | Signed in, about to begin a stop (no lessons of it done) | Stop screen for that stop | Finds the account (POST /api/guest, as the old Start), then the lesson |
  | A stop just finished | Stop screen for the next stop | Straight to the lesson, as the old Continue |
  | Part way through a stop (some lessons done) | Straight to the lesson, through POST /api/guest as before | Not shown |
  | A session already open | Straight to the session, as the old Continue | Not shown |
  | Review due | Straight to the review, as the old "Start review" | Not shown |
  | Nothing ready (done for today, not ready, every dialogue done) | No Start, as the old card had no button; only its one line | Not shown |

- **Messages.** "Your guest session ended…", "You are signed out…" and the done for today lines show as one plain line above Start, in a white bubble so they read over the dark road.

### For the owner: island tag, unchanged

The "Your island" tag stays exactly as it is today. It shows at the top, under the progress bar and the account button, for a signed in learner who has an island line or a finished stop whose line waits, once the opening animation is over. Tapping it opens the island card.

## Done when, and the tests that protect each

Browser tests are in `e2e/road-stops.spec.ts`, label `[road-stops N]`, run in Chromium and WebKit at 375 x 812.

1. **Every stop shows its own picture on the road.**
   - Browser: day one and further along (stop 25), every sign has `/stops/NN.svg`, loaded and standing above its board. The animation test checks that the pictures pop.
   - Unit: `tests/road-stops-pictures.test.ts` checks 36 files, one per stop, none shared; plain small SVGs with no script and no outside link; each ratio matches its file; and the licence note exists.
2. **The road shows no card, only Start.**
   - Browser, in five states (visitor, part way, session open, review, stop just finished): no card text, one Start (centred, 54 to 60 px, not full width, mint) and the account link. Nothing ready: no Start, one line. A session that ended: one line above Start.
   - Unit: `src/road/start-plan.test.ts` [road-stops 2].
3. **The bubble shows only on the visit Aleksi introduced himself, after the animation.** Browser:
   - Hidden while the opening plays, visible with the right text and crop after it, just above Start.
   - Skip shows it.
   - Not after a reload in the same visit.
   - Not for an email account with a finished stop.
   - Gone after Start.
4. **Start opens the stop screen with the right stop number, name, picture and second person line.**
   - Browser: stop 1 for a visitor and stop 25 for a signed in learner. Back and the browser's Back both return to the road with focus on Start.
   - Unit: `src/road/start-plan.test.ts` [road-stops 4] (stops 1, 25 and 4 after a finished stop). `tests/road-stops-can-do.test.ts`: all 36 published stops have a line, in the second person, at most 64 characters, English only.
5. **Continue opens the lesson, and makes the guest account for a visitor.** Browser:
   - A visitor's Continue makes the guest account, then opens the lesson.
   - Cloudflare's check runs when the Worker asks, and the token is sent: the second POST carries it.
   - A signed in learner's Continue opens the lesson.
   - After a finished stop, Continue goes straight to the session.
6. **The guest note shows only for a visitor without an account and states no age.**
   - Browser: shown with the privacy link for a visitor, with no "18" or "adult". Not shown for a signed in learner or a guest with an account.
   - Unit: `src/screens/protected-copy.test.ts` keeps main's wording, from the no-age-limit job.
7. **Part way through a stop, Start goes straight to the lesson.** Browser: two lessons into stop 3, a session open, and a review due. Unit: `src/road/start-plan.test.ts` [road-stops 7].
8. **A visitor can reach sign in from the person button.** Browser: account page, then "Sign in with your email", then the sign in page. `e2e/account-pages.spec.ts` [accounts 1] [road-stops 8] does the same with the keyboard path.
9. **Reduced motion shows the end state with no pop.** Browser: the page is watched from its first moment. It never shows Skip and never turns the animation on. No finite animation runs, and the bubble and every picture are there at once.
10. **Nothing overflows at 375 x 812 in Chromium and WebKit, and with text at 200 percent.** Browser, at 100 and 200 percent:
    - No sideways scroll on the road or the stop screen.
    - Every sign, picture, Start, the bubble and the top bar lie inside the screen.
    - No two signs or pictures touch, and none comes below the top of Start's area.
    - On the stop screen, Continue and the privacy link are reachable.
    - The same at 320 px wide with text at 200 percent.

## Each protection broken on purpose

Each break was made on its own, the app rebuilt, the one test run in Chromium, then the file restored. The output of each is in the evidence folder as `break-<N>-road-stops.txt`.

| Break | Test | Result |
| --- | --- | --- |
| 1: road signs drawn without pictures | [road-stops 1] day one | red |
| 2: the old card's line "Stop 1 · 4 short lessons" put back above Start | [road-stops 2] visitor | red |
| 2b: Start 44 px tall instead of 56 | [road-stops 2] visitor | red |
| 2 (first try): Start given `block` | [road-stops 2] visitor | stayed green: the button sits in a centred grid, so `block` did not widen it. Replaced by 2 and 2b above |
| 3: bubble shown during the animation | [road-stops 3] after the animation | red |
| 3b: bubble shown without meeting Aleksi | [road-stops 3] a learner who does not meet Aleksi | red |
| 4: the stop screen reads the next stop's line | [road-stops 4] stop 25 | red |
| 5: Continue does nothing | [road-stops 5] visitor's Continue | red |
| 6: guest note shown to everyone | [road-stops 6] stop 25 signed in, and a guest with an account | red (2) |
| 7: part way counts as not begun | [road-stops 7] two lessons into stop 3 | red |
| 8: person button goes to the privacy page | [road-stops 8] | red |
| 9: animation plays despite reduced motion | [road-stops 9] | green at first: the old test waited, and the short crossfade ended before it looked. I made the test watch the page from its first moment for any Skip or animation. Then red |
| 10: Start's least width 26rem | [road-stops 10] at 100 percent | red |

## Tests changed because the owner's design changed

Each change follows the owner's approval of 5 November 2026: no card, one Start, and the stop screen before a stop. Nothing else was loosened.

- **New helper `e2e/road-start.ts`, `pressStart`.** It presses Start, then Continue when the stop screen opens. It replaces the plain Start press in `e2e/session-helpers.ts`, `account-helpers.ts`, `save-progress-helpers.ts`, `first-session.spec.ts` (three places), `patterns.spec.ts`, `save-progress.spec.ts`, `spoken-review.spec.ts`, `speaking-feedback.spec.ts`, `intro-visit.spec.ts`, `aleksi-intro.spec.ts` and `design-reference.spec.ts`. The road's "Continue" into an open session is now Start: `walkContinuedSession`, `daily-review.spec.ts` (two places), `first-session.spec.ts` and `speaking-feedback.spec.ts`.
- **`e2e/redesign-road.spec.ts`.**
  - The five [redesign 15] card tests now check one Start in each state, what Start does, and the stop screen's name, guest line and privacy link.
  - [redesign 16] now also shows that the stop screen makes nothing.
  - [redesign 13] (markup) now runs as a visitor and checks the name on the stop screen. It allows only the app's own pictures.
  - The animation and reduced motion tests look at Start's area instead of the card.
  - The 320 px test reads the full name from the sign list.
- **`e2e/daily-review.spec.ts`.** The bottom of the road replaces the card. The review count and minutes are gone, so the test checks one Start. "Done for today" is now the one plain line, and "no picture" allows the stop pictures only.
- **`e2e/front-door.spec.ts`.**
  - [session 1] finds the guest line on the stop screen.
  - [smoke 3] presses Continue on the stop screen.
  - [smoke 1] [design 19] also allows `/stops/NN.svg`.
- **`e2e/account-pages.spec.ts`.**
  - [accounts 1] checks the account button leads to sign in, and that the privacy link sits under Continue.
  - [accounts 16] opens the stop screen to find the privacy link on `/learn`.
  - [accounts 27] goes to sign in through the account button with the keyboard.
- **Other files.**
  - `e2e/accounts.spec.ts`: after sign out, the account button replaces the Sign in link.
  - `e2e/aleksi-intro.spec.ts`: the account button replaces the card's Sign in.
  - `e2e/real-road.spec.ts`: the first sign and the stop screen carry the real name.
  - `e2e/road-sign-overflow.spec.ts`: the current stop's full name is read from the sign list, not the card.
  - `e2e/design-reference.spec.ts`: the problem message's button is Continue.
  - `tests/content-audio.test.ts` [content 17]: `stops` is added to the image-only folders of `public/`, and each file in it must be an image.

**Two stale tests on main, in their own commit (9135329), as the manager asked:**

- `[smoke 1] [design 19]` (`e2e/front-door.spec.ts`) forbade every image and audio file on `/learn`, but the owner approved Aleksi's portrait and greeting there on 4 November. It now allows exactly `public/aleksi/portrait-*.webp` and `GREETING_AUDIO`, from the app's own address, and refuses everything else.
- `[redesign 39]` (`e2e/redesign-pages.spec.ts`) expected "Updated 3 November 2026". It now builds the date from `NOTICE_UPDATED`, so it reads 5 November today.

## Checks run (this computer, worktree `.worktrees/road-stops`)

Command output is in `factory/jobs/road-stops/evidence/`, under the names given below.

- **`npm run check:code`** (`local-check-code.txt`). The type check and lint pass. The format check reports 13 files under `design-drafts/`. This branch does not touch them, they are the same on main, and they fail there too. Every file this job changed passes Prettier, and lefthook formatted each commit.
- **`npx vitest run`** (`local-vitest.txt`). 1376 passed and 2 skipped. Two `scripts/hooks/commit-tool.test.ts` tests timed out at 5 seconds under the full run's load. They call gitleaks, and this job does not touch those files. Run alone they pass, 13 of 13 (`local-vitest-commit-tool-alone.txt`).
- **Browser tests** against the built app (`vite build`, `vite preview` on port 4183 with `PLAYWRIGHT_BASE_URL=http://localhost:4183`, `PUHUSCRIBE_REAL_ROAD=0`).
  - `e2e/road-stops.spec.ts`: 64 passed, Chromium and WebKit (`local-road-stops-chromium-webkit.txt`).
  - The affected specs without a database (redesign-road, road-sign-overflow, aleksi-intro, intro-visit, redesign-pages, front-door, account-pages, road-stops): 208 passed in Chromium, 204 passed in WebKit (`local-affected-specs-chromium.txt`, `local-affected-specs-webkit.txt`). Excluded: `@seed`, `@email` and `@preview`, and the reference page tests, because the reference page is not in a production build.
- **On GitHub, pull request #49.** The secret scan passes and the preview link deployed. Until the MVP launch, no other check runs on pull requests.

## Not verified, or uncertain

- **Database browser tests.** The specs tagged `@seed` and `@email` were updated to the new Start flow but not run. This computer has no Docker, so there is no local Supabase. They are first-session, daily-review, save-progress, accounts, patterns, spoken-review, speaking-feedback, real-road, analytics, and the helpers they use. They run in the owner's full run before launch.
- **Not tried on a real phone.** The animation, the bubble and the stop screen were not checked on an iPhone or Android phone. Only Playwright's Chromium and WebKit were used.
- **Marker over a long name.** A long sign name can still reach across the road near the "you" marker, as before this job, for example "Small talk: weather and the weekend" as the done sign before stop 7. Pictures are kept clear of the marker; boards are not, so the number of signs did not drop below what main showed.
- **Landing page.** The landing page's hero still draws the old card, through `src/road/RoadCard.tsx`, and so does the reference page. Changing the landing page was not asked for.
- **Practise again.** The stop finished card's "Practise ... again" button went with the card. Finished signs still open practice.

## How to run it locally

1. In `.worktrees/road-stops`: `npm ci`, then `npm run build`.
2. Run `npx vite preview --port 4183`, then open http://localhost:4183/learn. A new tab is a new visit, so Aleksi introduces himself and the bubble shows after "Nice to meet you".
3. Browser tests: `PLAYWRIGHT_BASE_URL=http://localhost:4183 PUHUSCRIBE_REAL_ROAD=0 npx playwright test e2e/road-stops.spec.ts`. Add `PUHUSCRIBE_EVIDENCE=1` to save the screenshots into `factory/jobs/road-stops/evidence/`.

## Evidence

All in `factory/jobs/road-stops/evidence/`, Chromium at 375 x 812:

- `1-2-3-road-new-visitor-with-bubble-375x812.png` and `1-2-3-road-returning-learner-375x812.png`: the road after the animation.
- `1-3-animation-frame-a-600ms.png`, `1-3-animation-frame-b-1300ms.png` and `1-3-animation-frame-c-settled.png`: the opening.
- `4-6-stop-screen-stop-1-visitor-375x812.png` and `4-6-stop-screen-stop-25-signed-in-375x812.png`: the stop screen.
- `10-road-200-percent-375x812.png` and `10-stop-screen-200-percent-375x812.png`: text at 200 percent.
- The break outputs, `break-*.txt`, and the check outputs, `local-*.txt`.

Result: checks pass
