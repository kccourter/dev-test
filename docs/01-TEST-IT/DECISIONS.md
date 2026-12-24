# DECISIONS

## 2026-12-24: bootstrap
- Goal `01-TEST-IT` created on branch `task/test-it` from `origin/dev`.
- The loaded `/bootstrap` skill text said `origin/main`. `origin/dev` already had the updated skill (PR #3), so `origin/dev` was used, matching `CLAUDE.md`.
- BLUF recorded verbatim in README.md. R3 to R6 are inferred and flagged for confirmation.

## 2026-12-24: bootstrap review, answers to open questions
- Clone location: **sibling clone** of the worktree (`../kalman`).
- Deliverable format: **markdown plus code** (no notebook).
- Scenario: **new multimodal** scenario, not a reuse of radar/thermostat/trajectory.
- Math depth: **same as the UKF tutorial**.
- Dependencies: **numpy and matplotlib only**, if that gets the job done.
- PLAN-00 revised: R3 and R4 firmed up, dependency requirement added as R5, old R5/R6 renumbered R6/R7. Two questions remain (final landing place of the deliverable; sibling clone path).

## 2026-12-24: bootstrap review, round 2
- Deliverable lands as a **PR against `kccourter/kalman`** (added as R6; later requirements renumbered R7, R8). Sibling clone path confirmed: `../kalman`.
- Workflow fix split out to PR dev-test#4 (`chore/dev-base-cleanup`): `--no-track` on goal worktrees (the first worktree inherited `origin/dev` as upstream until `push -u` corrected it), cross-repo goal rules in CLAUDE.md, PR base recorded in PR notes. Audit found no remaining `origin/main` references on `origin/dev`.
