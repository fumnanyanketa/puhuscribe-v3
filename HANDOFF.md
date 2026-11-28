# Handoff

Read this first when a session starts here, including on a different Claude account. Before a session ends, update it: overwrite anything stale, keep it short, commit it.

This repo is public on GitHub. Never put private notes, client data or keys in this file.

Last updated: 28 Nov 2026

## Where we are

- Aleksi (PuhuScribe v3), live at meetaleksi.com.
- 26 Nov: the factory plugin project started (plan in `docs/factory-plugin-plan.md`). Step 1, the list of what carries over and what is stripped, is in `docs/factory-plugin-carryover.md`, with the owner's four decisions: its own repo, named `software-factory`, dashboard redesigned first, factory only.
- The plugin is being built locally in `C:/Users/fumna/dev/software-factory`. Not on GitHub yet; going public needs the owner's OK.
- This folder (`puhuscribe-v3-public`) is the copy to work in. The `puhuscribe-v3` folder has drifted hundreds of commits from GitHub.
- Uncommitted on purpose: the design drafts in `design-drafts/`, and `factory/progress.md`, which the turn logger hook fills with lines about unrelated sessions.

## What's next

- Plugin: strip the manager and the five workers, add the setup step, the dashboard is done (the live curved belt factory) and the plugin passed a full hands off test run on a made up app, with its findings fixed (28 Nov; see `software-factory/HANDOFF.md`), then test on one simple idea from an empty folder.
- Then the hand-over to `Publishing/youtube/003-aleksi/` (the plan file says `002-aleksi`, which is out of date).

## Open questions

- Should the turn logger hook keep writing to `factory/progress.md` in this public repo?
- Which open source licence the plugin uses (MIT is the common choice).

## Where the detail lives

- `docs/plan.md`: the plan. `factory/progress.md`: the session-by-session log. `AGENTS.md`: the rulebook.
