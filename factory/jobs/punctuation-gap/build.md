# punctuation-gap: build notes

Quick lane fix (owner's fast route, 3 November 2026). No spec. Branch `factory/punctuation-gap`, pull request https://github.com/fumnanyanketa/puhuscribe-v3/pull/19 (not merged).

## What was built

In the Finnish lines, a tappable word followed by punctuation showed a gap, so "Hei!" read as "Hei !". The word's highlight box (the face) has 0.14em padding on each side, and since job 19 round 4 the "!" sits inside the word's button after that padding. Now, on the side where punctuation touches a word, the face keeps 0.02em of padding and the button (or the plain word span) drops its negative side margin. Words without punctuation are unchanged.

Files: `src/components/FinnishLine.tsx`, `src/components/FinnishLine.module.css`. LineCard.tsx and Screens.module.css were not touched.

Reach: every line card (Hear it, Understand it, Say it, Keep it). The finish screen and the review prompt (GapLine) print plain text and had no gap.

## Checks

- Tests are paused until the MVP by the owner's decision. No test suite was run and no "done when" tests were written.
- Commit hook (lefthook) on commit `a3dfb45`: Prettier, ESLint, type check (tsc -b), gitleaks. All passed.
- Browser check at 375 x 812 in Chromium, `vite` dev server on port 4191 with `e2e/lesson-mocks.ts` and the real road line "Hei! Mä oon Aino." Gap from word text to its mark: 2.7 px before, 0.4 px after (spoken); 2.4 px to 0.3 px (written). Every word button stays 44 px tall.
- Long word check: a 46 letter compound followed by a comma still wraps inside the card with the comma on its last piece, and a "?" after a changed word stays on its row. Same as before the fix.

Screenshots (scratchpad, not committed): `hear-it-375-before.png`, `hear-it-375-after.png`, `hear-it-375-before-long.png`, `hear-it-375-after-long.png` in C:/Users/fumna/AppData/Local/Temp/claude/C--Users-fumna-dev-puhuscribe-v3/4c61d26d-55cf-47da-8e64-ec4ef75e493b/scratchpad/pgap/

## Uncertain or not done

- When a word with punctuation is lit or hovered, its wash is slightly narrower on the punctuation side (0.02em against 0.14em). This keeps the mark outside the wash and the peach ring.
- Seen but not changed: when a long word wraps onto a new row, that row starts with a small indent from the space before the word. It was there before this fix.

## Run it locally

From the worktree: `../../node_modules/.bin/vite --port 4191`, then open `/session` with the lesson mocks (or sign in on the preview link).

Result: checks pass
