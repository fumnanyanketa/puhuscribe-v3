# main-link: build notes

Owner's fast route, 3 November 2026. No spec file; the "done when" list below is the factory manager's brief, numbered here.

## What was built

Merged work on main now has a fixed preview address, https://main-puhuscribe-preview.fumnanya.workers.dev, behind the same Cloudflare Access lock as every pull request preview.

A new job, "Main preview link (Cloudflare Worker behind Access)" (`main-preview` in `.github/workflows/checks.yml`), runs on every push to main that runs the checks. It waits for the secret scan and for "Apply database changes to the test project", and runs only if both succeeded. It builds the app the same way the pull request preview does and uploads a version of the same `puhuscribe-preview` Worker with the alias `main`. It writes the link and the commit on the run's summary page. It runs no browser test, uploads no artifact and posts no comment. Uploads queue in push order, like the apply job, so the newest main is what the link shows.

The pull request preview now refuses a branch whose name would turn into the alias `main`, so no branch can replace the main link.

README: the "Tests until the MVP launch" list and the "Preview links" section describe the main link.

## Done when, and the tests that cover each

1. It runs on every push to main, after the secret scan passed and the apply job succeeded, and two uploads never run at once. Tests `[main-link 1]` in `tests/checks-workflow.test.ts`, plus the extended `[fast 1] [main-link 1]` and `[tooling 17] [main-link 1]` tests.
2. It builds and uploads with the fixed alias `main`, with the preview's secret guards. Tests `[main-link 2]`.
3. No browser test, no artifact, no comment, no action from outside GitHub. Tests `[main-link 3]`, plus the extended `[public 1] [main-link 3]` font job tests.
4. No pull request branch can take the alias `main`. Test `[main-link 4]`.
5. README names the main link. Not tested (prose).

Existing tests changed, none weakened: the font job list, the "only the secret scan, the previews and the apply job can run" test and the job concurrency test each now name `main-preview` and add the same checks for it.

## Check results

- Tests: not run. The owner paused every test until the MVP (3 November 2026), and the manager said not to run test suites.
- Type check: not run (no `node_modules` in the worktree, and paused with the tests).
- `npx prettier --write` on the three changed files: clean.
- Workflow YAML parsed with Python's yaml.safe_load: the job, its needs, its queue and its seven steps read as intended.
- Commit hook (lefthook): Prettier and gitleaks passed, no leaks found.
- Pushed `factory/main-link`; pull request https://github.com/fumnanyanketa/puhuscribe-v3/pull/20. Not merged.

## Uncertain or unfinished

- The link first appears after this pull request is merged, from that merge's run. Nobody has seen the upload run yet.
- A push to main that changes only `factory/` or `recording/` files skips the checks, so it leaves the main link as it was. That is intended: such pushes hold no app code.
- If the apply job fails, the main link is not updated until the failed jobs of that run are re-run.
- The Access lock is assumed to cover the new alias because it already covers every `<alias>-puhuscribe-preview` address (`wrangler.jsonc` comment and job 1-stack evidence). Check once after merge by opening the link in a private window: it should show the Access sign in page first.

## How to see it

After merge, open https://main-puhuscribe-preview.fumnanya.workers.dev and sign in through Cloudflare Access. The run's summary page on GitHub Actions names the commit it shows.

Result: blocked: tests not run (paused by the owner until the MVP); change pushed and pull request 20 open
