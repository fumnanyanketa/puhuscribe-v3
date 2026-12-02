# Build notes: no-age-limit (fast route)

Branch `factory/no-age-limit`, worktree `.worktrees/no-age-limit`, made from origin/main at ce8c02a.

## Owner decision

On 5 November 2026 the owner wrote: "let's remove any age restriction. There is nothing in the app that someone who is even 5 years old cannot go through... The content is clean... Please remove it. There is no age restriction to this app."

Warning given once before the build, recorded here as asked. The manager told the owner that in Finland a child under 13 needs a parent's consent before an online service may rely on the child's own consent to process their data (GDPR article 8, Finnish Data Protection Act), and that Anthropic has extra rules for products used by minors (Aleksi's tutor uses Claude). The owner chose to remove the limit anyway. Nothing in this job adds parental consent or changes how the tutor is offered.

## What I built

- The guest line on the road now reads "Starting creates a guest account on this device so your progress is saved." The sentence "Aleksi is for adults, 18 and over." is gone. The comment above it no longer says the app is for adults, and now names the right test file.
- The privacy notice no longer has its "Age" section. That section held only the age sentence, so heading and text went together. The notice date moved to 5 November 2026, so both the "Last updated" section and the "Updated" line at the foot show the new date.
- AGENTS.md privacy rules and `docs/scope/scope.md` now say "No age limit (owner, 5 November 2026)." in place of the under 18 rule.
- I searched docs/, the landing page (`src/landing/`), the app, the Worker and the database migrations with git grep. No other age limit is stated anywhere. The landing page never had one.

Left as they are, on purpose:

- `scripts/generate/drafting.py` says the dialogues are "for adults who have just moved to Finland". It describes who the content is written for, not an age rule.
- `docs/plan.md` ("for adults who have moved to Finland") and `docs/scope/scope.md` line 3 ("for adults who moved to Finland in the last 18 months") describe the audience in the same way. Neither states an age limit. The "18 months" is time since moving.

## Changed requirement, not a weaker test

Five tests froze the old sentence or the "Age" heading. The owner changed the requirement, so each now asserts the new wording and that no age limit is stated. None was deleted or loosened. Each still checks exact wording where it did before.

- `src/screens/protected-copy.test.ts`: the guest line word for word (new wording), and no "18 and over" or "for adults". Renamed to "[redesign 43] [no-age-limit 1] the guest line is word for word, with no age limit".
- `src/screens/privacy-page.test.ts`: the section list without "Age". The [accounts 16] test is renamed from "says it is for adults 18 and over, and when it was last updated" to "[accounts 16] [no-age-limit 1] states no age limit, and says when it was last updated".
- `src/privacy/first-layer.test.ts`: the notice date is now 2026-11-05.
- `e2e/account-pages.spec.ts`: the section list without "Age", and the full notice contains no "18 and over" or "for adults".
- `e2e/front-door.spec.ts` and `e2e/redesign-road.spec.ts`: the guest line in full with the new wording (exact match).

## New tests for "done when" 1

[no-age-limit 1] No app text or privacy notice contains "18 and over" or "for adults".

- `src/screens/no-age-limit.test.ts`: the guest line, and the rendered privacy notice (no age section, no age wording).
- `tests/no-age-limit.test.ts`: every tracked text file in `src/`, `worker/`, `public/` and `index.html`, tests left out, is free of both phrases. It also checks that the list really includes the privacy page, the guest line file and the landing page.

Proof that they can fail: I put "Aleksi is for adults, 18 and over." back into `src/landing/Landing.tsx`, and the file scan went red. I put it back into the privacy notice, and both privacy checks and the file scan went red. Both files were then restored.

## Checks run (in the worktree)

- `npm run typecheck`: pass.
- `npm run lint`: pass.
- `npm run format:check`: every file this job changed passes. The check as a whole flags 13 files in `design-drafts/`, which this job does not touch. They fail the same way on an unchanged checkout, because Windows checked them out with CRLF line endings.
- `npx vitest run`: 1350 passed, 2 skipped, 1 failed. The failure is `[tooling 13] a clean change passes with no advice` in `scripts/hooks/commit-tool.test.ts`. It ran gitleaks for 7.5 seconds under the load of the full run, over Vitest's 5 second default limit. Run alone it passes. This job does not touch it.
- `npm run build`: pass, including the built secrets and built files checks.
- `npx playwright test e2e/account-pages.spec.ts e2e/front-door.spec.ts e2e/redesign-road.spec.ts --project=chromium --project=webkit`: 134 passed, 2 skipped, 2 failed. Both failures are `[smoke 1] [design 19] loads only its own stylesheet and font files ... and no image or media files` (Chromium and WebKit). The front door now loads Aleksi's portrait (`aleksi/portrait-360.webp`) and greeting audio, which that older test forbids. It fails the same way on unchanged main (ce8c02a, rebuilt and run on its own), so it is not caused by this job. It belongs to the Aleksi introduction work.
- The pre-commit hook (Prettier and gitleaks) passed on both commits.

Test debug files (`test-results/`) were deleted after the run. No secret header was set during the browser tests.

## Not verified

- I did not open the live site; nothing here is released.
- The two failures above are left for the Aleksi introduction work. The `[design 19]` test needs a decision on whether the front door may load Aleksi's portrait and greeting.

## How to run it locally

In `.worktrees/no-age-limit`: `npm run build`, then `npx vite preview --port 4173`, and open `/learn` (the guest line) and `/learn/privacy` (press "Read the full notice").

Result: checks pass
