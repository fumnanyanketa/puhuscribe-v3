# Build notes: 17-landing-page (owner's fast route, 3 November 2026)

Branch `factory/17-landing-page`, worktree `.worktrees/17-landing-page`, pull request https://github.com/fumnanyanketa/puhuscribe-v3/pull/29 (not merged).

The owner paused tests until the MVP. This round was checked by looking at the page in Chromium and WebKit at 375 px and 1440 px, as the manager asked. No test suite was run. The spec's numbered "done when" list was written for an earlier plan (plain HTML, no script, a social card, a company line); the owner's fast route replaced it, so this file reports against the manager's brief, not the 28 statements.

## What was built

- **The landing page at `/`.** The owner's approved copy (`approved-copy.md`, every change the manager relayed up to commit `2c579b2` on main) and approved design (`approved-design.html`), rebuilt in React with the app's tokens and Poppins from @fontsource. Files: `landing.html`, `src/landing/` (`Landing.tsx`, `Landing.module.css`, `HeroRoad.tsx`, `use-reveal.ts`, `road-stops.ts`, `main.tsx`, `render.tsx`).
- **The page is drawn into its HTML at build time** by `scripts/landing/prerender.ts`, which `npm run build` now runs after `vite build`. Without script every heading, paragraph, link and picture is there. React then attaches for the hero animation and the scroll reveal.
- **The hero phone plays the app's road opening animation.** I reused the app's own components (`RoadPicture`, `RoadTop`, `RoadCard` and the road screen's styles), not a capture. The road shows a new visitor's state at stop 1, Meeting people, with the stop names copied from the road migration into `src/landing/road-stops.ts`, so there is no data call. It is drawn at 375 x 812 and scaled into the phone frame. It is `inert` and hidden from screen readers (the frame carries a description), it plays once on load, and with reduced motion on it shows the end state and never animates.
- **Pictures.** Real app screens at device scale 2, WebP, in `public/landing/`: `hero-say-it.webp`, `hero-otso.webp` (500 x 766), `hear-it.webp` (600 x 672), `say-it.webp`, `island.webp`, `otso.webp`, `review.webp` (600 x 1299). Sizes 12 to 34 KB each. Made by `e2e/landing-shots.spec.ts` from the lesson mocks (how to remake them is in the README). The Otso avatar is the app's own `public/otso/avatar.webp`. Favicon `public/landing/icon.svg` is the nav's mint dot.
- **The app moved under `/learn`.** `src/lib/app-paths.ts` names every address once (`PATHS`, with `landing: '/'`) and holds the fixed forwarding map `OLD_PATHS`. Every hard coded address in `src/` now uses it (App, account notice, KeepIt, SayIt, SessionPage, ReviewFinish, OwnerPage, save note, Hear it sample). The shell forwards old addresses before drawing anything, keeping query and fragment; `/account/anything` goes to `/learn/account`; any other address outside `/learn` goes to `/`. `/learn/nonsense` shows the road as before.
- **Worker.** `worker/page-routes.ts` and `run_worker_first` in `wrangler.jsonc` list `/`, `/learn` and the nine pages under it, plus `/landing`. `worker/index.ts` answers `/` with `landing.html` (GET and HEAD only; other methods get 405 with `Allow: GET, HEAD`, body read first) and sends `/landing` and `/landing.html` to `/` with a 301. Arrivals at `/` are counted as before (job 14's counter, unchanged code). The owner host answers `/learn/owner` and `/learn/sign-in`; the old `/owner` and `/sign-in` and every other page there redirect with 302.
- **Shell** `index.html` gains `noindex, follow`. `public/robots.txt` allows everything except `/api/`.
- **Browser tests** in `e2e/` now open the new addresses (27 files, address changes only, no assertion removed). Not run.
- `public/landing-preview.html` removed. README and `docs/conventions.md` updated for the new addresses, the `src/landing/` and `scripts/landing/` folders, and the `[landing N]` label.

## Owner changes received during the build, all applied

Journey section as the straight road to the A1 sun with six signs (the winding road and the card versions were replaced); hero headline and subline; problem paragraph; plain story section with the washed example card; example card also on phones (now a `figure` that screen readers read); island heading and "fluently" sentence; Otso text without "stop 4"; review heading and both sentences; journey text without "108 conversations".

## Checks, with commands

- Type check `npx tsc -b`: passes. ESLint on the changed files (`npx eslint src/landing scripts/landing e2e/landing-shots.spec.ts src/lib/app-paths.ts src/main.tsx worker src/screens src/App.tsx`): passes. Prettier: applied. Commit hook (Prettier, gitleaks): passed on every commit.
- `npm run build`: passes, including `check:env-names`, `check:built-secrets` and `check:built-files` (3871 files, none runs the Worker or loads another site).
- Every approved copy line was compared with the built page text by script: all present (only the picture captions of the copy doc, which are image labels, are not page text).
- Looked at in Chromium and WebKit at 375 and 1440 px (`vite preview`), screenshots in `factory/jobs/17-landing-page/evidence/` on the branch: `chromium-375-hero.png`, `chromium-1440-hero.png`, `webkit-375-hero.png`, `webkit-1440-hero.png` and the four `-full.png` pages. In all four: one h1, no sideways scroll, no cookie, nothing in local or session storage, no request to another origin, no `/api` request, all three buttons have `href="/learn"`.
- Address checks in both browsers: `/session`, `/account/`, `/account/delete?x=1`, `/sign-in`, `/privacy#voice`, `/feedback?from=account`, `/owner`, `/voice`, `/account/anything` all land on their `/learn` address with query and fragment kept; `/nonsense` goes to `/`; `//evil.example` stays on this site; the hero button lands on `/learn` with no cookie set; the footer link opens `/learn/privacy`. `curl`: `/` 200 landing, `/learn` 200 shell, `/landing` 301 to `/`, `/landing.html` 307 to `/landing`, `/index.html` 307 to `/`, `POST /` 405. The dev server (`npm run dev`) also serves the landing at `/` and the app at `/learn`.
- Reduced motion: the hero shows the road's end state, never `data-intro="on"`. Keyboard: Tab goes nav button, hero button, the five questions, closing button, privacy link; nothing in the phone takes focus.
- Lighthouse 12.8.2, mobile settings (150 ms round trip, 1.6 Mbps, 4x CPU slowdown), three runs each:
  - served compressed, as Cloudflare does (a small local gzip server): performance 98, 98, 99; first paint 1.4 to 1.6 s; largest paint 2.1 to 2.3 s; layout shift 0.001; total 238 KB.
  - `vite preview` (no compression): performance 82 to 88, accessibility 100, best practices 100, SEO 92. The SEO miss is Lighthouse failing to fetch `robots.txt` from inside the page, which the page's `connect-src 'none'` policy blocks; search engines fetch it directly.
- WebKit logs "Refused to apply a stylesheet" only when Playwright takes a screenshot (it injects a style); I checked that the page itself has no policy violation in either browser.

## Open points for the owner and reviewers

1. **Finnish in the pictures is the lesson mocks' test dialogue** ("Paljonks noi mansikat maksaa?", Otso's "Voinks mä maksaa kortilla?"), the same lines as the approved design's pictures, plus the approved island lines. The mocks say this dialogue exists in no app build, so it has not been through the native reviewer. The floating pieces and the example card ("Mä oon kotoisin Nigeriasta.", "Paljonks se maksaa?", "Mistä sä oot kotoisin?") are the owner's approved design text. All of it should go to the native reviewer before the page is public, or the shots can be retaken from a published dialogue.
2. **Design rule conflict.** The approved design uses washed gradient panels and the hero ground. `tests/design-css.test.ts` allows only the page fade, so it will flag `src/landing/Landing.module.css`. I did not change the test; `design.md` needs the owner's written exception for the landing page.
3. **Unit tests not updated for the move** (not run, tests paused): `tests/analytics-rules.test.ts`, `tests/redesign-rules.test.ts`, `tests/save-progress-rules.test.ts`, `worker/owner.test.ts`, `worker/visits.test.ts`, `worker/crash.test.ts`, `src/lib/crash-clean.test.ts` still name old addresses and will need address edits when tests resume. None was deleted or weakened.
4. **Left out from the old spec**, because the fast route did not ask for them: the social card and Open Graph image, `sitemap.xml`, the canonical link (the built files check reads any `link` to another site as an outside load), the company line with the business ID, and the picture manifest with hashes.
5. On a phone the "How it works" screens sit above their text, as the approved copy says; the design file's own rule for this did not take effect, so I followed the copy.
6. The landing loads React and the shared app chunk (about 78 KB compressed) for the hero animation; the page shows before it arrives.

## How to run it locally

```
cd .worktrees/17-landing-page
npm ci
npm run build
npx vite preview
```

Open the printed address: `/` is the landing page, `/learn` the app. `npm run dev` works too.

Result: checks pass
