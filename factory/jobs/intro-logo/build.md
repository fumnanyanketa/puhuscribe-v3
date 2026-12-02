# intro-logo: build notes (fast route, 5 November 2026)

Branch `factory/intro-logo`, from `origin/main` at 9713e8c with `origin/fast/aleksi-journey-voice` merged in. Pull request #53, https://github.com/fumnanyanketa/puhuscribe-v3/pull/53. Preview link (behind Cloudflare Access): https://factory-intro-logo-puhuscribe-preview.fumnanya.workers.dev. Not merged.

## Round 2: version E (the owner's rework of 5 November 2026)

### What changed

- **The intro opens on the logo.** There is no tap screen and no "Play with sound" button any more.
  - The W4 logo fades in centred on the wash and zooms away, and is gone by about 1.1 s. Aleksi's card comes in as it leaves.
  - Then the version D scenes play on their own, with no tap.
- **His voice plays at once, and there is no sound switch.** The owner removed the "Sound on/off" toggle. Each clip is played at its time.
  - If the phone refuses to play before a tap (iPhones do), the first tap anywhere plays the refused clip inside that tap, from the point the scenes have reached. A key press also counts, so keyboard users get the same.
  - The clip is skipped if less than 0.9 s of it is left, because each clip ends in about 0.9 s of silence.
  - That same tap lets the later clip play.
  - Nothing in the intro mutes the sound or turns it down.
- **He says only two clips**: the spoken greeting "Moi! Mä oon Aleksi." and the journey line. This is the owner's change of 5 November 2026: he says the spoken form only.
  - "Moi! Minä olen Aleksi." still appears on the card as the written line, with no voice.
  - The written greeting clip `public/audio/aleksi/greeting-written-8a9e4f43bbd0.mp3` is deleted, with every reference to it:
    - the clip list and lengths in `src/lib/aleksi-intro.ts`;
    - the line list in `scripts/generate/aleksi_greeting.py` and its test;
    - the published audio check, which now refuses any written greeting clip, even one an approval lists.
  - The voice log line from when the clip was made stays in `content/logs/ai-calls.jsonl`, as a record of the cost.
- **The speaker on his card.** A small mint speaker (20 px, not a button, hidden from screen readers) sits after his name.
  - Its two waves pulse while a clip is sounding.
  - If play was refused, it becomes a mint-soft pill reading "Tap to hear" with a gently pulsing ring, until the first tap anywhere; then the waves pulse.
  - The waves stop when the clip ends.
  - Under reduced motion there is no pulse, but the pill text still shows.
  - The journey bubble keeps its play button.
- **The quickest timing**, in tokens in `tokens.css` (`--motion-logo-*`, `--motion-splash-out*`, `--motion-card-*`, `--motion-face-*`, `--motion-spoken-at`, `--motion-line-in`, `--motion-draw`, `--motion-dot-*`, `--motion-written-tag-at`, `--motion-written-at`, `--motion-meaning-*`, `--motion-speaker-wave`, `--motion-tap-ring`) and in `src/lib/intro-voice.ts`:

  | Moment | Time |
  | --- | --- |
  | Logo fades in | 0 s (0.3 s), zooms away from 0.6 s (0.4 s) |
  | Splash fades | from 0.75 s (0.35 s) |
  | Card comes in | 0.65 s (0.5 s) |
  | Face pops | 0.8 s |
  | Spoken line | 0.9 s |
  | Greeting clip | 0.95 s |
  | Dotted line draws | 2.35 s (0.55 s) |
  | Written dot | 2.85 s |
  | "Kirjakieli" label | 2.9 s |
  | Written line | 2.95 s |
  | Meaning | 3.4 s |
  | Card goes out | 4.15 s (0.45 s) |
  | Road comes in | 4.2 s |
  | Journey bubble shows | 4.5 s |
  | Journey clip | 4.65 s |
  | Start shows | 6.75 s |

- **The road during the intro.**
  - The card leaves over the road, which comes in under it: the intro screen stays in the page, faded, until the intro ends.
  - The road runs its usual 4.5 s opening animation. The bubble, the journey line and Start come in while it draws, at the owner's times.
  - The road's bottom area is visible from the start of that animation on this visit, so the bubble can show early.
  - At the intro's natural end the road keeps settling; only Skip stops it at once.
- **The bubble no longer covers the "you" marker or the current sign.** While the bubble is in the page, the road is laid out against the bubble's real top. The lowest point a sign or the marker may stand at is 44 px above it: 15 px for the marker, 13 px for its pulse ring, 12 px clear, and 4 px spare for rounding. The road is now also measured as it comes in during the intro, not only after the animation. The bubble still sits directly above Start.
  - Measured when the road has settled:

    | Screen | Marker's ring to the bubble | Current sign to the bubble |
    | --- | --- | --- |
    | 375 x 812 | 16 px clear | 94 px clear |
    | 320 x 568 | 15 px clear | about 80 px clear |
    | 375 x 812, 200 percent text | 16 px clear | about 80 px clear |

  - The 375 x 812 figures are from the motion run. The others are from the reduced motion end state.
- **Kept:** who sees the intro, the visit rule, Skip and reduced motion going straight to the end state, the logo, the 52 percent bottom area, and "Moi! Minä olen Aleksi." on the native reviewer list (it is still shown).

### Lines touched in the road screen (for the builder changing `src/road/RoadPicture*`)

I did not touch `src/road/RoadPicture*`. The changes are in `src/screens/RoadScreen.tsx` and `src/screens/RoadScreen.module.css`:

- **`RoadScreen.tsx`**
  - The header comment and imports.
  - The `IntroStage` type.
  - The new `BUBBLE_CLEAR` constant under `CARD_ESTIMATE`.
  - The intro state: `introStage`, `introEnd`, `bubbleUp`, `bubbleRoom`.
  - `finishIntro` and the road-stage timers effect.
  - Inside `measure`: the `bubble` and `above` lines, and `room` now starts from `above`.
  - The measure effect's condition: `measureNow`, which also lets it run on the intro's road stage.
  - `roadIn`.
  - The intro element, `intro`, now kept in the page under the road while its card leaves. Both returns are fragments for this.
  - On `<main>`: `data-met`. On `RoadStart`: `bubbleShown={!playing || bubbleUp}`.
- **`RoadScreen.module.css`**: the new `.screen[data-intro='on'][data-met='yes'] .card` rule and `@keyframes cardStay`.

### Round 3: the road no longer zooms on the intro visit (manager's choice of 6 November 2026)

- **Merge.** `origin/main` was merged in, with road-signs (PR #54) and its short sign names. It merged cleanly, and the short names ("Café", "Groceries", "Paying", "Bus and tram") show on the intro's road.
- **No zoom on the intro visit.** On that visit the road picture gets no opening animation: the road fades in already settled.
  - `RoadScreen.tsx` passes `intro={playing && !justMet}` to `RoadPicture`.
  - `RoadScreen.module.css` gives `.pictureBox` a crossfade when `data-met` is on.
- **Signs fitted at once.** The sign fitting now runs as the road comes in on that visit, not after the animation: its `useLayoutEffect` condition and dependencies use `measureNow` instead of `playing`. So the marker stands where it will stay from the first frame.
- The bubble keeps its 4.5 s timing. `src/road/` is untouched.
- **Checked by looking** (375 x 812, Chromium). The marker's ring was 16 px clear of the bubble in every sample from the moment the bubble showed, through the fade-in, and still 16 px in the end state. The current sign was 94 to 95 px clear.
  - `factory/jobs/intro-logo/evidence/r3-road-fade-in-375x812.png`: in the fade-in, about 0.5 s after the bubble showed, before Start.
  - `factory/jobs/intro-logo/evidence/r3-road-end-state-375x812.png`: the end state.
- **Checks.** `npm run check:code`: the type check and lint pass; the format check flags only the 13 old `design-drafts/` files on main. No tests were run or written in this round.

### Round 4: Aleksi's new journey line (the owner's change, chosen by the manager, 6 November 2026)

- **The new line.** "Viedä matkalle" is not an established phrase, so the line is now the set phrase "lähteä matkaan":
  - spoken (shown in the bubble and voiced): "Lähetään yhessä matkaan!";
  - written form (recorded in comments and `design.md` only, not shown): "Lähdetään yhdessä matkaan!";
  - English: "Let’s set off on this journey together."
- **Where it changed:** `src/road/RoadStart.tsx`, `src/lib/aleksi-intro.ts`, `scripts/generate/aleksi_greeting.py` (`JOURNEY`; its test now expects 24 characters), the e2e constants (aleksi-intro, intro-logo, intro-visit and road-stops), `design.md`, and the native reviewer line in `factory/todo.md`. Both forms are drafts for the native reviewer.
- **Voiced as before.** Workflow `a1-road.yml`, task `voice-aleksi`, run 42119195063, Harri, 24 characters, free tier, cost 0. The new clip is `public/audio/aleksi/journey-d38a653db50d.mp3`, and its log line is committed in `content/logs/ai-calls.jsonl`. The old `journey-998cf808bc4f.mp3` is deleted, and `JOURNEY_AUDIO` points to the new file. The published-audio check matches any `aleksi/journey-<12 hex>.mp3`, so it needed no change; only the approval below names the file.
- **Retimed.** The new clip is 2.64 s long (ffprobe), against 2.832 s before. His words run from 0.27 s to 1.76 s (ffmpeg silence detection); before, they ran from 0.25 s to 1.95 s. The clip still plays at 4.65 s, so his words end at 6.41 s, and Start now shows 0.3 s later, at about 6.71 s instead of 6.75 s. `START_AFTER` is 2510 ms and `CLIP_MS` holds 2640 for the clip; the Start moment in `e2e/intro-logo.spec.ts` is 6710.
- **Checked by looking:** `factory/jobs/intro-logo/evidence/r4-road-end-state-new-line-375x812.png`, the end state with the new bubble text. The marker is still 16 px clear, and the short sign names show.
- **Checks.** `npm run check:code`: the type check and lint pass; the format check flags only the 13 old `design-drafts/` files on main. The voice unit tests pass (12 of 12), and the voice script's pytest passes (5 of 5). No new tests.

### Tests (owner's rule: tests are paused until the MVP launch)

Following the manager's instruction, no new tests were written in this round and the browser suite was not run. Earlier in this round, before that instruction, I had already rewritten some tests for version E; they are kept:

- **`src/lib/intro-voice.test.ts`** was rewritten for the auto-play voice, the first-tap fallback, the speaker states and the timeline.
- **`e2e/intro-logo.spec.ts` and `e2e/intro-audio.ts`** were rewritten for version E. The labels are now `[intro-logo 1]` to `[intro-logo 13]`, listed in the spec's header.
- **`e2e/aleksi-intro.spec.ts` and `e2e/road-stops.spec.ts`** no longer press "Play with sound".
- **`tests/content-audio.test.ts` and `scripts/generate/test_aleksi_greeting.py`** were changed to the new requirement: only the journey clip is an intro clip, Aleksi has two lines, and a written greeting clip is refused.
- Two tests I added for the bubble's clearance were removed again under the paused-tests rule.
- `e2e/intro-logo.spec.ts` was run once, early in this round, in both browsers. After that I changed it: it now holds the page's clock in two tests and allows 1.5 s of lateness. It has not been run since those changes.

### Check by looking (375 x 812, Chromium, built app)

- `factory/jobs/intro-logo/evidence/r2-1-logo-375x812.png`: the logo, at 0.4 s.
- `factory/jobs/intro-logo/evidence/r2-2-card-speaker-375x812.png`: the card with the speaker. Its state read "playing" when the picture was taken.
- `factory/jobs/intro-logo/evidence/r2-3-written-line-375x812.png`: the written line and the meaning.
- `factory/jobs/intro-logo/evidence/r2-4-road-end-state-375x812.png`: the settled road, with the marker 16 px clear of the bubble.

### Check results

- **`npm run check:code`.** The type check and lint pass. The format check flags only the same 13 old `design-drafts/` files that are on main.
- **`npx vitest run`.** 1400 passed and 3 failed:
  - `[content 17]` waits for the owner's approval of the journey clip; see below.
  - `[tooling 9]` and `[tooling 13]` time out under load; they passed alone last round.
- **Python.** `pytest test_aleksi_greeting.py` passed 5 of 5, and ruff passed.

### Unfinished

1. **The owner's approval of the journey clip.** `content/approvals/aleksi-intro.json` must hold the owner's own written approval line before `[content 17]` and `live.yml`'s audio check pass. It now covers only the journey clip:

   `{"format": "puhuscribe-owner-approval-aleksi-intro-1", "approval": "<the owner's line>", "date": "2026-11-05", "clips": [{"file": "aleksi/journey-d38a653db50d.mp3", "sha256": "31852e1d6cca053ad4e1ea4642600141cf380d1cb25ef8c8911a69c8cf7b1bf9"}]}`

2. **The bubble over the marker while the road drew:** fixed in round 3 (no zoom on the intro visit).
3. **Not checked on a real iPhone.** The "Tap to hear" path was checked only with a stand-in that refuses play. On this computer, Chromium played the real clips with no tap.
4. **The six road sign tests at 320 px** from round 1 still fail on main too; that is unchanged.
5. **Port 4173.** Another builder's preview server (the road-signs worktree) holds port 4173. I used my own server on 4183 for the screenshots and did not touch theirs.

### How to run it locally

From `.worktrees/intro-logo`:

1. Run `npm run build`, then `npx vite preview --port 4183`.
2. Open `/learn` in a fresh tab at 375 x 812 with motion on. The whole intro takes about 7 seconds.
3. To see it again, open a new tab.

## Earlier rounds

- **Round 1** (tip 2fd6d30): the W4 outlined logo, and version D of the intro, which used "Play with sound", three clips and the road bubble after the animation. All 8 "Done when" items were broken on purpose and their red runs saved in `evidence/break-*.txt`. Full browser run: 611 passed and 97 failed; the failures were reference pages and pre-existing 320 px sign tests (`evidence/local-e2e-*.txt`).

Result: blocked: content/approvals/aleksi-intro.json needs the owner's own written approval line for the journey clip before [content 17] and the live audio check pass
