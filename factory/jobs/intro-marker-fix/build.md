# intro-marker-fix: build notes (fast route, 6 November 2026)

Branch `fast/intro-marker-fix`, from `origin/main` at 1110dc2. Pull request #55, https://github.com/fumnanyanketa/puhuscribe-v3/pull/55. Not merged.

## The bug, and its cause

On the live site the "you" marker sat behind Aleksi's bubble for several seconds at the end of the intro, and the road only moved up later. I triaged it as a real bug.

I reproduced it on a production build served locally (`npm run build`, then `vite preview`), in Playwright Chromium on a first visit, with Slow 3G network and a 4 times slower CPU. When the intro ended (Start shows at about 6.7 s), two things happened:

- The bubble's play button appeared and the line wrapped to two lines, so the bubble grew 44 px taller. At 375 x 812 its top moved from 653 px to 609 px.
- The road was no longer measured from that moment until its opening animation ended. The measuring was switched on only while the intro was on the road, or after the animation.

So the marker's ring sat 27 px under the bubble from about 7 s until the road settled (by 12 s), at both 375 x 812 and 390 x 844.

## The fix

- `src/road/RoadStart.tsx` and `src/road/RoadStart.module.css`: the bubble's play button is always in the bubble and keeps its room. While the intro says the line it is hidden with `visibility: hidden`, so it cannot be focused or tapped. The bubble never changes size.
- `src/screens/RoadScreen.tsx`: `measureNow = !playing || justMet`. On the intro visit the road does not zoom, so it keeps being measured, also whenever the bottom area changes size, until it settles.

## Proof

`factory/jobs/intro-marker-fix/evidence/local-marker-bubble-throttled.txt` logs the marker and bubble boxes at 4.6, 5, 6, 7, 8 and 12 s, at 375 x 812 and 390 x 844, before and after the fix, under the same throttling:

- **Before:** 16 px clear until 6 s, then 27 px under the bubble at 7 s and 8 s, then 16 px clear at 12 s.
- **After:** 16 px clear at every sample, at both sizes. The marker does not move at all (550 to 580 px at 375 x 812, 582 to 612 px at 390 x 844).

The coordinator's live measurement also showed the marker covered at 5.0 s. Locally, under throttling, it was clear at 5.0 s before the fix. The fix keeps the road measured throughout either way, but the 5.0 s case on live is not reproduced here.

## Checks

- `npm run check:code`: the type check and lint pass. The format check flags only the 13 old `design-drafts/` files that are already on main.
- Unit tests in `src/road`, `src/screens` and the intro voice: 93 passed.
- No new tests: the owner's rule pauses tests until launch.

Result: checks pass
