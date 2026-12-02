# Build notes: word-audio (fast route, 3 November 2026)

Branch `factory/word-audio`, worktree `.worktrees/word-audio`, pull request https://github.com/fumnanyanketa/puhuscribe-v3/pull/21. Built from the manager's simplified plan, not the full spec: no database table, no Worker change.

## What was built

- `scripts/generate/road_words.py`, also reachable through `road_import.py`. One clip per distinct word text of the road: each form's written text, plus its spoken text where it differs, from the committed road drafts and `content/road/word-notes.tsv` (every word-notes row is in a draft, so nothing extra). One voice, `fi-FI-SelmaNeural`. Key = `voice.py`'s `request_hash(text, voice)` (64 hex). Clips live at `content/word-audio/<key>.mp3` and are skipped when they exist. A text belongs to the part where it first appears. Commands:
  - `list-words --part <n|all>` and `count-words --part <n|all>` (dry count, no key).
  - `voice-words --part <n> [--limit 600]`: uses `providers/voice.py` (logs each call with characters, cost and `"dialogue": "words-part-<n>"`), refuses on an uncommitted voice log and over the 450,000 guard, at most 600 clips a run, prints what remains.
  - `review-words --part <n> --out <folder>`: one self contained listening page per part (`words-part-<n>.html`), audio embedded, no script, CSP blocks the network, token colours.
  - `publish-words --part <n>`: copies only the keys in `content/approvals/part-<n>-words.json` (format `puhuscribe-owner-word-approval-1`: part, the owner's approval line, date, keys) to `public/audio/words/`. Refuses and writes nothing on a missing or wrong file, a key that is not a word of the part, a missing clip or a fake provider clip.
- `.github/workflows/a1-road.yml`: tasks `count-words`, `voice-words`, `review-words`. The Azure key is only in the new voice-words step (plus the existing voice step and secret check). Pinned actions, the secret check before upload, and the log refusal are kept. The gather step uploads `content/word-audio/` and the log.
- `src/lib/word-audio.ts` and `src/components/WordCard.tsx`: on session cards the card computes the key and sends a HEAD to `/audio/words/<key>.mp3`. Only an `audio/*` answer counts, because a missing file comes back as the app page with status 200 (seen on the local dev server). With a clip: "Play the word", "Play the spoken word", "Play the written word", and a new "Play the whole line" control (visible label "The whole line") in the tapped register. Without: exactly today's names and the hidden "Plays the whole line." caption. No new colours.
- `scripts/ci/check-published-audio.ts`: files under `public/audio/words/` must be listed in an owner approval and equal their clip; an approved key must have its file.
- `docs/content-pipeline.md`: "Word clips (job word-audio)".

## Checks (tests paused by the owner until the MVP)

- Not run: vitest, Playwright, pytest, pgTAP. No new tests were written.
- Two existing expectations in `scripts/generate/test_road_voice.py` were updated for the new key holding step and the new "all" task (`count-words`). `tests/content-audio.test.ts` now passes the approvals and clip folders to the repository check. Neither was run.
- Ran: `npx tsc -b` (clean), `npx eslint` and `npx prettier --check` on the changed TS files (clean), `ruff check` and `ruff format` on the changed Python (clean), `node scripts/ci/check-published-audio.ts` (passes).
- Looked at: the browser key equals the Python key for `mä` and `tässä`; a fake provider run with limit 3 made 3 clips, logged 3 lines and skipped them on the next count (temporary files removed); `publish-words --part 1` refuses with no approval file; the card at 375 px with two temporary clips shows the word buttons and "The whole line", and with none shows today's names (harness and clips removed, nothing committed).

## Dry count (`python scripts/generate/road_words.py count-words`)

Part 1: 334 clips, 2,112 characters. Part 2: 306, 2,139. Part 3: 275, 2,085. Part 4: 288, 2,057. Part 5: 291, 2,275. Part 6: 213, 1,556. Road: 1,707 clips, 12,224 characters.

## Open

- Nothing is voiced. The manager runs `voice-words` per part from main after merge, commits the clips and the log, runs `review-words` for the owner, then adds the approval file and runs `publish-words`.
- Every card open sends one or two HEAD requests; before any approval they all miss.
- The listening page has no "Sounds wrong" switch or marks file (not in the simplified plan). The owner names the clip ids shown under each word to leave them out, and the manager leaves those keys out of the approval file.

## Run locally

`python scripts/generate/road_words.py count-words` (no Voikko needed). `npm run dev`, open a session and tap a word.

Result: checks pass
