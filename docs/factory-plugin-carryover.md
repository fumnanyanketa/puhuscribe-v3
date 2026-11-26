# Factory plugin: what carries over and what is stripped

Step 1 of `docs/factory-plugin-plan.md`. Written 26 November 2026 from the files in this repo and the official Claude Code plugin docs (sources at the end). Nothing is built yet.

## Your decisions (26 November 2026)

- **Home:** a new repo of its own, `software-factory`, built and tested locally first. It goes public on GitHub only with your OK.
- **Name:** `software-factory`, so commands are typed `/software-factory:start` and so on.
- **Dashboard:** redesigned before the plugin is done, so the first version ships with a good looking board.
- **Skills:** the factory only. Your wider skill set stays out.

## What the factory is made of today

- The manager: `.claude/skills/factory/SKILL.md` (114 lines).
- Five workers in `.claude/agents/`: spec writer, builder, security reviewer, design reviewer, evaluator (23 to 35 lines each).
- The board: `factory/board.json`, `features.json`, `progress.md`, `todo.md`, `run-plan.md`, and one folder per job with `spec.md`, `build.md`, reviews, `evaluation.md`, `evidence/` and `summary.md`.
- The dashboard: `factory/dashboard/` (a page and a small server, 373 lines).
- Two hooks in `.claude/settings.json`: a check that runs when the builder stops (`scripts/hooks/stop-checks.ts`, 324 lines) and the turn logger for the recording.
- One borrowed file: the decision format in `.claude/skills/architect/spec-template.md`, which the spec writer uses.

## Carries over, made general

- **The line itself.** Spec, your spec OK, build, checks, review, preview, evaluate, your approval, merge, learn. Three rounds, then blocked.
- **The two approvals.** Risky jobs keep both. Routine jobs get one, at the end.
- **The flags.** "Look closely" for user data, sign in, secrets, payments or running costs, and database access rules. The Finnish content flag goes.
- **Faster mode and parallel mode**, as options the person turns on, with the reasons written in plain English.
- **The learn step.** Every caught mistake becomes a line in the project's rulebook.
- **The five workers**, with every mention of PuhuScribe, the PRD, v2 and Finnish removed. They read the project's own rulebook and feature list instead.
- **The spec template**, trimmed to what the spec writer uses.
- **The builder stop check**, rewritten to run whatever check command the project's rulebook names, instead of this app's TypeScript checks.
- **A starter set of general lessons** from `AGENTS.md`, the ones true for any project (a test can pass for the wrong reason, never search `.env` files, pin GitHub Actions to a commit, prove each protection by breaking it).

## New

- **`/factory start`** (name to be decided). Interviews the person about their idea from an empty folder, then writes their rulebook (`AGENTS.md`), their feature list and an empty board.
- **A short guide** for people without an engineering background: install, start, approve, what each worker does.

## Stripped

- Finnish learning content, the native reviewer, the five learning principles, the "Not in v3.0" list, the PRD and the v2 imports.
- Supabase, Azure and Cloudflare specifics, migration and pgTAP rules, the Switzer fonts, and this app's exact phone and browser test sizes (the evaluator uses the sizes the project names).
- The recording setup: `recording/shot.mjs`, `scenes.md` and the turn logger.
- Dated owner decisions written into the manager ("owner decision, 21 October 2026").
- Your wider skill set (`/architect`, `/develop`, `/check` and the rest). The factory does not call them, so the plugin stays small without them.

## Limits the plugin format puts on it

- **Plugin hooks run in every session once installed**, not only during a factory job. The builder stop check must do nothing in folders that are not factory projects.
- **Plugin agents cannot carry their own hooks or permission settings.** Hooks live at plugin level.
- **Commands get the plugin's name in front.** A plugin called `factory` with a skill called `start` is typed `/factory:start`.
- **Files the plugin writes go into the person's project** (`${CLAUDE_PROJECT_DIR}`), never into the plugin's own folder, which is replaced on every update.
- **Not confirmed:** whether a plugin can ship permission rules. The docs pages read do not mention it.

## Sources

- https://code.claude.com/docs/en/plugins/create.md
- https://code.claude.com/docs/en/plugins/manifest-reference.md
- https://code.claude.com/docs/en/plugins/components.md
- https://code.claude.com/docs/en/plugins/create-marketplace.md
- https://code.claude.com/docs/en/plugins/install.md
