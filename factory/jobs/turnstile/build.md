# turnstile: build notes (round 2, 3 November 2026)

## Round 2 (manager's decisions)

- **Rename (option b).** The secret setting is `TURNSTILE_SECRET` everywhere: Worker, both upload steps, `write-test-settings.ts`, `.env.example`, `docs/turnstile.md` (including the owner's `gh secret set TURNSTILE_SECRET` step). `tests/personal-data.test.ts` [accounts 26] is unchanged and now passes. The site key keeps its name `TURNSTILE_SITE_KEY`.
- **Narrow screens.** `src/lib/human-check.ts` uses Turnstile's compact size (150 x 140 px) when the slot is under 300 px wide or the screen under 360 px.
- **Sign in and guest line reachable.** The road card already scrolls inside its 42 percent of the screen (`RoadScreen.module.css`), so while the box shows, the learner can scroll the card to reach "Sign in", the guest line and the Privacy notice link. No layout change was needed beyond the compact size.
- **Looked at** 320 x 640 and 375 x 812, Chromium and WebKit, forced check key `3x00000000000000000000FF`, real Turnstile script, page data mocked as before. In all four runs: the box shows inside the card (compact at 320, flexible 305 px at 375), after scrolling the card both "Sign in" and "Privacy notice" are fully on screen, the page never scrolls sideways, and ticking the box sent the token and opened /session. Evidence: `round2-start-320-check-shown-chromium.png`, `round2-start-320-check-shown-webkit.png`, `round2-start-375-check-shown-chromium.png`, `round2-start-375-check-shown-webkit.png`, and the matching `round2-start-*-card-scrolled-*.png`.
- **Checks this round:** `npx tsc -b` passes, ESLint on the changed files passes, `npm run build` with its secret checks passes, the commit hook passed, and `tests/personal-data.test.ts`, `tests/worker-rules.test.ts` and `worker/human-check.test.ts` pass (28 tests). Commit 334860c, pushed to the same pull request.

## Round 1 (kept for its proof)

Branch `factory/turnstile`, worktree `.worktrees/turnstile`, pull request https://github.com/fumnanyanketa/puhuscribe-v3/pull/27 (not merged). Owner's choice of 3 November 2026: "Cloudflare Turnstile". No spec file; the manager's brief is the spec. Tests are paused until the MVP, so the work was checked by looking at it.

### What I built

- **Worker.** `POST /api/guest` now needs a Cloudflare Turnstile token before it makes a new guest. Without one it answers 403 `check_needed` with the public site key. A refused token answers 403 `check_failed`; if Cloudflare cannot be reached, or the secret is wrong, 503 `check_unavailable`. Supabase is asked only after a pass. A learner already signed in gets `existing` with no token and Cloudflare is not asked. Real keys also check that the token came from this hostname and from the action `guest`. The Worker sends Cloudflare only the secret and the token (no internet address) and logs nothing. Code: `worker/providers/human-check.ts` (the only Worker file that talks to Turnstile), `worker/api.ts`.
- **Keys.** `TURNSTILE_SITE_KEY` and `TURNSTILE_SECRET_KEY` are Worker settings, used only as a pair. Without the pair, local and `*.workers.dev` addresses use Cloudflare's published test keys (always pass). Any other address without the pair makes no new guests, so the live domain can never run with a check that always passes.
- **Browser.** Start first sends the request as before. Only when the Worker says `check_needed` does the browser run Turnstile; for a learner the page thinks is not signed in, the script starts loading at the moment Start is pressed. Never on page load, never for a signed in learner. Managed widget, `appearance: interaction-only`, size flexible, light theme, English. Most learners see only the busy Start button. When Cloudflare wants an action, the widget appears in the road card above Start with one quiet line. Kind messages when the check fails or cannot load. Code: `src/lib/human-check.ts`, `src/screens/RoadScreen.tsx`, `src/road/RoadCard.tsx` and its CSS, copy in `src/screens/road-copy.ts`.
- **Uploads.** The preview and main-link upload steps in `.github/workflows/checks.yml` pass both GitHub secrets to `scripts/ci/write-test-settings.ts`, which writes each into the Worker secrets file only when it exists.
- **Privacy notice.** One line in the Cloudflare entry (what Turnstile checks and reads, per Cloudflare's Turnstile Privacy Addendum, last updated 18 June 2025) with a link to the addendum. `human-check.ts` is listed in Cloudflare's `modules`, so the provider rule in `tests/personal-data.test.ts` sees it.
- **Docs.** `docs/turnstile.md`: how it works, click by click widget creation, `gh secret set` for both keys without showing values, go-live note, CSP note, test keys. README and `.env.example` name the two settings.

### Two choices that differ from the brief (please confirm)

1. **The site key is not a build variable.** The build's secret check (`check:built-secrets`) fails any build whose browser files contain the value of an environment variable whose name contains `KEY`, so baking `TURNSTILE_SITE_KEY` into the build would fail every CI build once the secret exists. Instead the Worker holds both keys and hands the public site key to the browser in the `check_needed` answer. This also guarantees the site key and secret always match. The name `TURNSTILE_SITE_KEY` is unchanged and the owner still stores it with `gh secret set`.
2. **Content Security Policy.** The app's pages send no CSP today (only the owner page sends `frame-ancestors`, which does not restrict scripts or frames), so nothing blocked Turnstile and nothing was changed. `docs/turnstile.md` says what to allow if a CSP is added later. I did not add a CSP to the app: that is a bigger change than this job.

### Numbered statements and their tests

Statements (from the brief): 1 the script loads only for a new guest's Start; 2 the Worker makes no guest without a passing token, with a clear refusal; 3 signed in learners need no token; 4 test keys only locally and on workers.dev without the real pair, no guests elsewhere; 5 real keys check hostname and action, and a wrong secret is the app's fault (503).

- `worker/human-check.test.ts`: `[turnstile 2]` five tests, `[turnstile 3]` one, `[turnstile 4]` three, `[turnstile 5]` two.
- Statement 1 has no automated test (browser tests paused). It was checked by looking (below).
- Shared fakes: `worker/test-fakes.ts` now carries the test key pair in `ENV`, a guest `post()` carries Cloudflare's dummy token, and both fakes answer siteverify as Cloudflare's test secret does, kept apart from the recorded Supabase requests. No existing test was edited or weakened.

### Checks run

- `npx tsc -b`: passes.
- `npx eslint .`: passes.
- `npx prettier --check .`: only the 13 `design-drafts/` files that already fail on main.
- `npm run build` (includes `check:env-names`, `check:built-secrets`, `check:built-files`): passes. The built browser files hold no Turnstile key.
- Commit hook (Prettier and gitleaks): passed on all three commits.
- `npx vitest run` (whole unit suite, run once to make sure nothing broke): 16 failed, 1247 passed. Compared with origin/main in a separate clean copy: 15 of those fail on main too (tests outdated while tests are paused). **One is new: `tests/personal-data.test.ts` [accounts 26]**, see below.
- Python tests, database tests, browser tests: not run (paused until the MVP, and this job changes no Python or migration).
- Real Cloudflare siteverify, called from `worker/providers/human-check.ts` with the published test secrets: always-pass secret gave `passed`, always-fail and already-spent secrets gave `failed`; no key pair on a non-preview hostname gave no keys.

### The new red test (needs a decision, not edited)

`tests/personal-data.test.ts` "[accounts 26] no Worker file, in any folder, reads a Supabase secret key or service role key" fails any file in `worker/` that contains the text `SECRET_KEY`. Its purpose is to keep a Supabase secret key out of the Worker. The owner's setting name `TURNSTILE_SECRET_KEY` trips it in `worker/providers/human-check.ts`. I did not edit the test (AGENTS.md). Options: (a) narrow the test to allow exactly `TURNSTILE_SECRET_KEY` while still refusing every other `SECRET_KEY`; (b) rename the setting (for example `TURNSTILE_SECRET`) in code, workflow, docs and the GitHub secret. I recommend (a), since the test's own name says it is about Supabase.

### Looked at, at 375 x 812 (evidence folder)

Run against the local dev server with the page's reads and the guest answers mocked to the Worker's real shapes (local Supabase settings are not configured in this copy, so the real guest route stops at `not_available` before the check), and the real Turnstile script from Cloudflare:

- `start-375-before.png`: the road card before Start. No Turnstile script on the page (counted: 0).
- `start-375-quiet-check-webkit.png`: test key that passes quietly. Only the busy Start button; the card is unchanged. Then the token was sent and the page went to /session (Chromium and WebKit).
- `start-375-check-shown-chromium.png`, `start-375-check-shown-webkit.png`: test key that forces a check. The widget sits inside the card above Start, 305 px wide, with the quiet line. Ticking it sent the token and opened /session in both engines.
- `start-375-check-failed.png`: test key that always fails. The kind problem line, Start ready again.
- Signed in learner: Start sent no token, loaded no Turnstile script and went to /session.
- `privacy-cloudflare-entry.png`: the new line in the privacy notice.

### Unfinished or uncertain

- While the check is shown, the card grows by about 120 px, so "Have an account? Sign in" and the guest line move below the bottom edge at 812 px tall until the check is done. Worth a design review look.
- Turnstile's flexible widget is at least 300 px wide; the card's inside is 305 px at 375 px. On a 320 px wide phone the widget would be clipped by the slot.
- The dashboard menu name ("Application security", "Add hostnames") in `docs/turnstile.md` is from Cloudflare's docs and may differ slightly in the live dashboard; the direct link is given as a fallback. Whether Cloudflare accepts `fumnanya.workers.dev` as a hostname is not verified; the doc says what to do if it refuses.
- The live production Worker needs the pair set at liftoff (`docs/turnstile.md`, "At go live"), or the live domain makes no guests.
- The pull request preview sits behind Cloudflare Access, so I could not open it; it will use the test keys until the owner stores the real ones.

### How to run it locally

`npm ci`, then `npm run dev` in the worktree. No Turnstile setting is needed: the Worker uses Cloudflare's test keys on localhost. To see the check inside the card, temporarily set `TURNSTILE_SITE_KEY=3x00000000000000000000FF` and `TURNSTILE_SECRET=1x0000000000000000000000000000000AA` in `.env.local` (public test values).

Round 1 result: blocked on the setting name, settled in round 2 by renaming it to TURNSTILE_SECRET.

Result: checks pass
