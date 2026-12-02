# full-run-fixes: build notes (4 November 2026)

Branch `factory/full-run-fixes`, worktree `.worktrees/full-run-fixes`, cut from origin/main at 49a3652.
The job: make the one full test run before the MVP launch green. The failing run was
https://github.com/fumnanyanketa/puhuscribe-v3/actions/runs/41696883756.

## What I did, in plain English

Most failures were tests that still described the app before the fast-route features of 3 November
(the app moved to /learn, "Hear it, say it" and the Recap, islands, Otso, Turnstile, the landing page,
practice replays). I changed those tests to the new intended behaviour, kept every label, and wrote a
short comment in each saying why. No test was deleted. Four failures were real problems in the code or
in a check, and I fixed those in the code.

### Real bugs fixed in code

1. **The approved-audio check did not cover island clips.** `scripts/ci/check-published-audio.ts`
   knew line and word clips only, so all 418 island clips failed it, and nothing stopped an unapproved
   island clip. It now accepts an island clip only when it is listed in `src/lib/islands-data.json`
   made from the approved `islands.md`, and is byte for byte the clip in `content/island-audio/`. Five
   new tests in `tests/content-audio.test.ts` prove each refusal.
2. **A second microphone request outside the recorder module.** The island card asked for the
   microphone itself. It now opens it through `openMicrophone()` in `src/lib/recorder.ts`, the one
   module allowed to.
3. **The landing page set text sizes in px**, so they ignored the browser's text size setting. They
   are now in rem (the same size at the default setting).
4. **Otso's chat bubble corners were written as numbers** instead of tokens. They now come from
   `--bubble-radius` and `--bubble-tail` in `tokens.css` (same look).

Privacy check asked for by the manager: `island_lines` and `tutor_calls` **are** in
`export_my_data()` and go with the account (`on delete cascade`). The pgTAP failure came from the test
file seeding no row in those two tables, so the export and deletion checks never looked at them. The
test now seeds one row of each for every test account, so they are checked. No privacy bug.

### One line per failure

Unit tests (Vitest), 40 failures in 17 files:
- analytics-rules [analytics 3] x3: old test. App pages live under /learn and App.tsx names them via `PATHS`. Test reads `PATHS`.
- checks-workflow [smoke 11]: old test. The owner kept two lock tests on the test project; the password goes to 4 steps, each only a `supabase` command.
- content-audio [content 17] repository audio: **bug**, see 1 above.
- content-audio [content 17] content/ in the app: old test. `islands.ts` reads the owner's approval record and `tutor-words.ts` reads a numbers-only thresholds file; both allowed like the speech thresholds. public/ also holds the landing and Otso pictures and robots.txt (images only, checked).
- content-audio [content 19]: old test. Otso's provider `worker/providers/ai.ts` may use Anthropic's SDK and key; the privacy texts may name Anthropic; the address, SDK and key stay refused everywhere else.
- design-build [design 16] [redesign 19]: old test. "kotoisin" is now approved content (island line, landing); the marker is the sample's own `"Mist"`, plus the island design page.
- design-css [design 18]: owner-approved exception. The landing page's washed panels are allowed in `src/landing/Landing.module.css` only, and only with `var(...)` colours. Recorded in design.md ("The landing page exception").
- design-rules [design 5]: **bug**, see 3.
- design-rules [design 13] [speak 1]: **bug**, see 2.
- design-rules [design 14]: landing exception (its scroll fade at 0.7 s, still off under reduce motion).
- design-tokens [design 3]: landing exception (its named panel colours and its SVG hero art only).
- design-tokens [redesign 3]: **bug**, see 4.
- design-tokens [redesign 5]: landing exception (its own type sizes, in rem).
- design-tokens [redesign 2] x3: old test. The landing, the recap cover box and the island card use the colour roles for spoken, written and changed Finnish, as intended.
- redesign-rules [redesign 19]: old test. The island design page (dev only) also uses the road fixture.
- redesign-rules [redesign 13]: old test. A done stop's sign is now a practice button (fast route go-back); the test pins exactly that one button.
- save-progress-rules [save-progress 17] x2: old test. The constant now names `PATHS.accountEmail`; two e2e files used `'/learn'` and now use `PATHS`.
- crash, owner, visits (worker) [analytics 1, 2, 3, 4, 7, 13, 14, 24, 27]: old tests. Addresses moved under /learn; the owner host forwards old /owner and /sign-in.
- learner-db [session 7]: old test. Starting a session also reads the learner's cards (recap key lines) and the readable dialogues a second time (island step).
- review [review 6], keep-it [review 6]: old tests. The answer has `keyLines`; the first step is named "Hear it, say it".
- privacy-page [analytics 29]: old test. Anthropic is a processor for Otso, not for crash reports.
- protected-copy [redesign 43] [redesign 29]: old test. The consent text gained the Otso paragraph and moved to `voice-2026-11.1`.

Python, 3 failures:
- test_road_publish [a1-road 21]: old test. It required the road migrations to sort after every later migration; it now checks what the order needs (after every migration that creates or changes a table they use).
- test_road_voice [a1-road 19] x2: old tests. The island voice step holds the Azure key; the task list is longer.

Database (pgTAP), 4 failures:
- accounts [accounts 19] and [accounts 21]: old test fixture, not a privacy bug (see above). Rows seeded.
- daily_review [review 18]: old table list; adds island_lines and tutor_calls.
- data_model_schema [data 2]: old grant list; adds the 6 update grants on tutor_calls (73 in all).

Browser tests: the job was cancelled because it hit its 30 minute limit. Many tests waited 30 s each
for screens that no longer exist (the old Hear it and Say it, the consent after Understand it), so the
run never reached the end. Fixes (all old tests unless said):
- Helpers walk "Hear it, say it" (answering the consent with "Not now" or "I can't speak right now") and the Recap.
- Turnstile: every test context answers Cloudflare's script with a stand-in that hands over Cloudflare's dummy token (the Worker still checks it with the test secret). Tests that keep every request on the app's address leave out that one script; [session 1] counts the 403 check_needed before the guest.
- speaking-feedback, first-session, analytics-journey: speaking each line, the consent sheet and the recorder are tested in the first step; the Recap's own rules (no play buttons, its hint, "I can't speak right now" ends it) where they differ.
- redesign-lesson (mocked, run locally in both browsers): the new steps; recording checks know when the browser has no Web Audio (Windows WebKit only).
- Word card: these tests serve a tone for every /audio/ request, so every word has a clip; the card shows the word buttons and "Play the whole line".
- Addresses under /learn, privacy notice updated 3 November with six sections, the road's practice signs and its four-sign window beside the taller card, crash paths /learn and /learn/owner.
- The browser test against the test project (after merge) runs only on main, so it cannot run from this branch. It runs on the first full run on main after the merge.

## Checks run

- `npx vitest run`: all pass locally (1272, 2 skipped). Two `commit-tool` tests can time out under load on Windows; they pass alone.
- `npm run check:code`: type check and lint pass; Prettier flags only the `design-drafts/` files that fail on any Windows checkout.
- `python -m pytest`, `ruff check`, `ruff format --check`: pass locally (Voikko tests skip on Windows, run on GitHub).
- pgTAP and the types check: green on GitHub (run 41706926542). The committed `database.types.ts` matches the migrated database, so it needed no regenerating.
- Browser tests: a temporary diagnosis workflow on the branch `factory/full-run-fixes-diag` (never merged, deleted after) ran each browser with the HTML reporter off and JSON results kept, to get the full failure list. Mocked specs ran locally.
- Full run on this branch, every job green, both browsers (1017 browser tests: 839 passed, 178 skipped; the skips are the empty-content pass and the evidence screenshot specs, the same as before plus the new landing, intro and tutor evidence specs): https://github.com/fumnanyanketa/puhuscribe-v3/actions/runs/41801995003

## Unfinished or uncertain

- The Python test count stays 318 (no Python test was added), so `checks.yml` is unchanged.
- An old bookmark such as /session is answered by the app shell and forwarded under /learn in the browser; that visit is not counted (the Worker never sees it). Not changed here.
- Starting a session reads the readable dialogues twice (once for the pick, once for the island step). Harmless, but a small waste.

## How to run locally

`npm ci`, `npm run build` (with `VITE_DESIGN_REFERENCE=1` for the design pages), then
`npx playwright test e2e/redesign-lesson.spec.ts` for the mocked specs. Specs tagged `@seed` need the
local Supabase in Docker, so they run on GitHub.

Result: checks pass
