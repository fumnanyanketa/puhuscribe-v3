# Build notes: language islands (islands), round 1

Fast route, 3 November 2026. Branch `factory/islands`, worktree `.worktrees/islands`, pull request https://github.com/fumnanyanketa/puhuscribe-v3/pull/22 (not merged).

## What was built

- **Content.** `scripts/generate/islands.py` reads `content/islands/islands.md` only when its SHA-256 matches `content/approvals/islands.json` (69215b0c...), and writes `src/lib/islands-data.json`: 33 stops with a line, 28 fill-in lists, the clip keys of every line. `src/lib/islands.ts` checks the hash again and loads no island on a mismatch. islands.md was not changed. The English of each choice (for the "Meaning" line) is new English text in `content/islands/meanings.tsv`; the manager may want to glance at it.
- **Checks on the lines.** `islands.py unmet` wrote `content/islands/unmet-words.md`. `check-islands` (Voikko, the spoken to written mapping, the unmet words) is a new task of `.github/workflows/a1-road.yml`, because Voikko does not load on this Windows machine. It has not run.
- **Voices.** `count-islands` and `voice-islands` tasks in the same workflow. Selma, keyed by voice.py's `request_hash` (SHA-256 of voice, new line, text), existing clips skipped, Azure key only in that step, voice.py's uncommitted-log refusal and 450,000 monthly guard, the existing secret scan before upload. The stop 1 name sentence is never voiced. `publish-islands` copies the clips to `public/audio/islands/` and refuses fake clips. Nothing was voiced.
- **Database.** `supabase/migrations/20261103120000_island_lines.sql`: `public.island_lines`, one row per learner per stop (choice number, and a first name at stop 1 only, at most 30 characters, no digits or symbols). Everything revoked from the API roles; select, insert by column and update of choice and name only, row level security on the learner's own id; no deletes; on delete cascade with the account; added to `export_my_data()`. Privacy notice line added (`src/privacy/data-inventory.ts`). `docs/data-model.md` describes it.
- **App.** Session of a stop's last lesson ends with Use it (fill, then hear and say, then "Add to my island"; stop 21 can be skipped). Road: "Your island · N lines" tag opens the island card (lines with play, written under, "Entä sä?", Play all, Say it all, Change a line, "Add your line for stop N" for finished stops without a line). `GET`/`POST /api/island` in `worker/island.ts`, with the learner's own token, storing only a line the approved data can make, and only for a stop whose dialogues all reached Say it.
- **Guests.** The island is stored on the guest account like progress; adding an email keeps the same user id, so it moves with the account.

## Tests and "done when"

There is no spec with numbered statements for this fast route. The one test allowed, `supabase/tests/database/island_lines.test.sql` (41 checks), is labelled:
- `[islands lock]`: the owner reads, adds and changes own rows; another learner and an anonymous visitor cannot read, add or change them; grants exact.
- `[islands shape]`: each table rule refused on its own (stop without a line, choice past the list, missing choice, choice on a line with no list, name off stop 1, name removed at stop 1, 31 characters, digit, markup, leading space).
- `[islands account]`: the export lists the learner's own lines; deleting an account deletes them.
`data_model_schema.test.sql` gained the new table and its 6 column grants in its exact lists (no assertion removed).

## Check results

- `npx tsc -b`: pass. `npx eslint src worker`: pass. `npx prettier --check` on the changed files: pass. `python -m ruff check` and `ruff format` on islands.py: pass.
- Commit hook (Prettier, gitleaks) passed on every commit.
- Not run, by the owner's pause: Vitest, Playwright, the pgTAP suite (the island test may run on GitHub), evals.
- Visual check at 375 px with Playwright on the dev-only page `/sample/island` (no horizontal scroll, scrollWidth 375).

## Unfinished or uncertain

- `src/lib/database.types.ts` gained `island_lines` by hand in the CLI's format: Docker is not available here, so the CLI could not generate it. Regenerate before the MVP checks (AGENTS.md lesson: types must be the CLI's output).
- The session and road flow with a real database were not run (no local Supabase). The screens were checked through `/sample/island`.
- Voikko findings are unknown until `check-islands` runs. The word mapping (no Voikko needed) refuses most lines because the written line drops "mä" (the road's rule wants a written pronoun); that is a property of the approved lines, not changed.

## How to run it locally

`npm ci`, then `npx vite --port 5191`, then open `http://127.0.0.1:5191/sample/island` (fill and say), `?stop=N` for another stop, `?view=card` for the road with the card. `python scripts/generate/islands.py build | unmet | count-islands` run anywhere; `check-islands` needs Voikko.

Result: checks pass
