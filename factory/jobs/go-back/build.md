# go-back: build notes

Owner's fast route, 3 November 2026 ("Yes, both"). Branch `factory/go-back`, pull request https://github.com/fumnanyanketa/puhuscribe-v3/pull/30 (not merged).

## What was built

- **Previous line.** In Hear it, say it and the Recap, a round back arrow ("Previous line", 52 px, the secondary white round) sits beside "Next line". It returns to the line before and brings back that line's try: the feedback, Play mine, the clear card, and in the Recap whether the Finnish was shown. It is unavailable on line 1, and on line 1 before a try it is not drawn (a lone greyed circle looked broken). Going back to line 1 moves focus to that line's next action. A check still running when the learner changes line is ignored, so a result never lands on the wrong line. Tries stay in page memory only and are let go when the step ends or the learner leaves.
- **Practise a finished lesson.** A done stop's sign on the road is a button ("Stop 1, Meeting people, done. Practise its lessons"; the tap area is the whole sign with its pole, 150 x 80 px at 375). The "stop done" card has a quiet "Practise <stop> again". Both open a sheet listing the stop's finished lessons ("Lesson 2. Where are you from?"). Picking one opens `/learn/session?practice=<dialogue id>`: Hear it, say it, Understand it, the Recap and Keep it for that dialogue, then "Practice finished" with "This was practice. Your road, your progress and your review words have not changed." and "Back to the road".

## What practice writes

Nothing of its own. Checked against the worker routes and the database rules:
- New read only route `GET /api/practice` (finished lessons, road order) and `GET /api/practice?dialogue=<id>` (the lesson, 404 unless the learner has an ended session for it). File `worker/practice.ts`.
- No step route, no complete route, no review answer or review done route is called. Keep it answers are graded in the browser with the same grader (`gradeReview`); spoken Keep it answers are off in practice because the Worker would save them.
- Speaking checks (allowed by the owner): `POST /api/speech/say` takes `practice: true`, and then needs the learner's own finished session. Without the flag the rule is as before. Each check still writes its `speaking_attempts` row with cost, as every check does. No database rule changed: the insert rule already allows a session at Understand it or later.
- The practice answer sends Keep it's answers with the items. That is safe only because nothing is stored from practice; reviewers should know.

## Checks

- `npx tsc -b`: pass. `npx eslint src worker --quiet`: pass. Commit hooks (Prettier, gitleaks): pass.
- Not run, by the owner's pause until the MVP: Vitest, Playwright, pgTAP, evals. No new tests written.
- Browser look at 375 x 812, Chromium, `npx vite --port 5194`, API mocked with `e2e/lesson-mocks.ts` and `e2e/road-mocks.ts` (made up test lines, not approved content). No sideways scroll on any screen. A full practice replay sent only five `POST /api/speech/say`, each with `practice: true`. Script and screenshots in `factory/jobs/go-back/evidence/` on the branch (`shoot-375.mts.txt`, `1a2-line-1-after-try-previous-disabled.png`, `1b-line-2-with-previous.png`, `1c-back-on-line-1-kept.png`, `2a-road-done-sign.png`, `2b-pick-a-lesson.png`, `2c-stop-done-card.png`, `3a` to `3d` practice screens).

## Unfinished or uncertain

- Not tried against a real database: the practice route's reads and the say route's practice path are unproven until a preview or the test database.
- Browser tests in `e2e/` do not cover the new controls yet.
- In practice the Recap's key lines are the lesson's busiest lines (every form counted as new), not the ones the first visit picked.
- On the road the "you" marker can sit over the done sign just behind it (existing layout); the sign stays tappable around it.
- WebKit not looked at.

## Run it locally

`npm ci`, then `npx vite --port 5194 --host 127.0.0.1`, then `node <script> <worktree> <out>` with the evidence script, or open `/learn` against a local Worker and test database.

## Stop hook

The stop hook in `C:/Users/fumna/dev/puhuscribe-v3` flags three worktrees of other jobs: `10-speaking-feedback` (untracked `worker/speech-db.ts` from 22 October, type errors), `19-keep-it-marks` and `19-sign-overflow` (no main branch to compare). This job never touched them, and builder rules forbid editing another job's files, so they are left for the manager. This job's own worktree passes the type check and lint.

Result: checks pass
