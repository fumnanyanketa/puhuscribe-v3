# stop-clearer, build notes (fast route, owner, 5 November 2026)

## What changed

While recording, the screen used to show a grey "Listening" caption and a small underlined "Stop" link under the wave. Neither said what to do. Now there is one white pill under the wave that reads "Tap to stop listening", in the app's secondary button style (52 px tall, token colours). Tapping it stops. Tapping the orange record button still stops too (it already did; kept).

The words live in one place, `STOP_LISTENING` in `src/components/RecordControl.tsx`, so every screen that uses the record control shows the same line: Hear it, say it and the Recap (`RECORD_HINTS` and `RECAP_HINTS` in `src/screens/SayIt.tsx` no longer carry a recording hint), the island step (`src/island/IslandStep.tsx`), and Keep it's spoken answer (`src/screens/SpokenAnswer.tsx`, which used to say "Recording 0:03. Tap to stop." and now shows the same pill; the seconds stay in the record button's screen reader name). The design reference demo label "Listening" became "Recording".

Not changed, on purpose. The tutor's speak button (`src/tutor/TutorStep.tsx`) and the island card's "Say it all" (`src/island/IslandCard.tsx`) do not use the record control. They are their own small buttons with their own wording ("Listening. Tap again when you have finished." and "Stop"). Say if they should match.

Accessibility. The record button's name still says what tapping does ("Stop recording, 3 seconds recorded"). The new pill's name is its visible text. There was no separate live region for "recording started" before this change: screen readers hear the start because focus stays on the record button and its name changes to "Stop recording, 0 seconds recorded". That is unchanged. The removed "Listening" caption was plain text, not a live region.

## Statements and tests

1. While recording, one line under the wave says what to do, with no "Listening" caption or "Stop" link, on every screen that uses the control. `e2e/redesign-lesson.spec.ts` `[stop-clearer 1]` (Hear it, say it) and `e2e/design-reference.spec.ts` `[stop-clearer 1]` (the control without screen hints, as Keep it uses it).
2. The stop line is a secondary pill at least 44 px tall, and tapping it stops. `[stop-clearer 2]` in `e2e/redesign-lesson.spec.ts`.
3. Tapping the orange record button also stops. `[stop-clearer 3]` (passed before the change too; it guards what was kept).
4. At 320 px wide with 200% text the pill fits, the page does not scroll sideways, and nothing covers it. `[stop-clearer 4]`.

Statements 1, 2 and 4 failed before the code change and pass after it.

## Checks

- `npm run check:code`: passes (type check, lint, format).
- `npx vitest run`: 1325 passed, 1 failed under full parallel load (`scripts/hooks/commit-tool.test.ts`, `[tooling 13]`), which passes when run alone (13 of 13). Not related to this change.
- `VITE_DESIGN_REFERENCE=1 npm run build` then `npx playwright test e2e/redesign-lesson.spec.ts e2e/design-reference.spec.ts`: 184 passed, 5 skipped, 1 failed. The failure is `[design 9]` focus order in WebKit on Windows; it fails the same way on origin/main without this change (checked by stashing the change and rebuilding). The recording tests skip in Windows WebKit (no Web Audio); the GitHub run covers WebKit.
- Commit hook (Prettier, gitleaks): passed.

## Evidence

`factory/jobs/stop-clearer/evidence/` on the branch, made with `PUHUSCRIBE_EVIDENCE=1 PUHUSCRIBE_SHOT=before|after npx playwright test e2e/stop-clearer-evidence.spec.ts --project=chromium`:
`before-recording-375.png`, `after-recording-375.png`, `before-recording-320-large-text.png`, `after-recording-320-large-text.png`. At 320 px with 200% text the pill wraps onto two lines and stays clear of "I can't speak right now"; before, the "Stop" link sat partly under it.

## Run it locally

`npm run build`, then `npx vite preview --port 4173`, open `/learn/session` signed in, turn on speaking feedback and tap the record button.

Result: checks pass
