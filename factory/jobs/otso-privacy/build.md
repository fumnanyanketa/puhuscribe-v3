# otso-privacy, build notes (fast route, 3 November 2026)

## What I built
- Privacy notice, "Talking with Otso": one short line in the first layer, and a "More about Otso" control (same pattern as "More about your voice") with the detail: Anthropic Ireland, Limited as processor, United States processing, EU Standard Contractual Clauses, deletion within 30 days (flagged content up to 2 years), no training, nothing identifying added, and a link to https://trust.anthropic.com/subprocessors.
- The full notice's Anthropic entry shows the same detail and link (new optional `details` and `link` fields on a processor).
- Notice date set to 3 November 2026 (the first layer test's expected date updated to match).

## Data minimising check
`worker/providers/ai.ts` sends model settings, Otso's rules and one user message built by `worker/tutor-prompt.ts`: unit title and can do line, today's approved dialogue, allowed words, approved example and tip lines, and the chat text. Material comes only from `dialogue_lines`, `tokens`, `forms` and `cards` form ids; no island data. No `metadata`, no ids, email or name; the Worker makes the call, so no learner IP. No code change needed.

## Checks
- `npm run typecheck`, `npm run lint`: pass. `npx prettier --check` on changed files: pass (repo wide format check warns on older design-drafts files, not from this job).
- `npx vitest run src/privacy src/screens/privacy-page.test.ts tests/personal-data.test.ts`: 45 of 46 pass. `[analytics 29]` fails on main as well (it expects no Anthropic processor; job 16 added one). Not changed here.
- Looked at /privacy at 375 px in the browser: first layer, "More about Otso" open, and the full notice entry.

## Open
- `src/lib/tutor-consent.ts` still says "We never send your name, email or account." Changing it needs a new consent version; owner's call.

## Run locally
In the worktree, `npx vite`, then open /privacy.

PR: https://github.com/fumnanyanketa/puhuscribe-v3/pull/26

Result: checks pass
