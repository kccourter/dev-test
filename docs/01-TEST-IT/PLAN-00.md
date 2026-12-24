# PLAN-00: Particle filter tutorial

## Purpose
This goal has two purposes. First, exercise the full phase workflow (bootstrap through closeout) on a small, low-risk project, and find rough edges in the skills. Second, produce a particle filter tutorial that continues the existing series in `kccourter/kalman`, which already covers 1D, constant-velocity, EKF and UKF filters (`tutorial.md`, `tutorial_2_constant_velocity.md`, `tutorial_3_unscented.md`).

## Requirements
- **R1** `kccourter/kalman` is cloned as a **sibling** of this worktree (`../kalman`, outside this repo) and available to work against, on a working branch, without modifying upstream `main`. (from BLUF; location confirmed `../kalman`)
- **R2** A particle filter tutorial exists (markdown, e.g. `tutorial_4_particle.md`) following the style, structure and math depth of `tutorial_3_unscented.md`, positioning particle filters as the next step after the UKF. (from BLUF; depth confirmed)
- **R3** The tutorial is backed by a runnable Python particle filter (e.g. `particle_filter.py`) and a demo script that reproduces the tutorial's figures, in the repo's existing style. (confirmed: markdown plus code)
- **R4** The tutorial uses a **new multimodal scenario** where the Kalman family visibly struggles, and compares the particle filter against EKF and/or UKF on it. (confirmed)
- **R5** Dependencies are numpy and matplotlib only, unless something else is clearly needed to get the job done; any extra dependency is justified in `DECISIONS.md`. (confirmed)
- **R6** The deliverable is submitted as a **pull request against `kccourter/kalman`** from a working branch (e.g. `task/particle-filter`), opened only with the user's go-ahead and left for the user to merge. (confirmed)
- **R7** The demo is verified end to end, and the closeout runbook reproduces it. (inferred, confirm)
- **R8** Every phase's artifacts are produced, gated and recorded as `CLAUDE.md` describes, and workflow friction found along the way is logged in `DECISIONS.md`. (inferred, confirm)

## Non-goals
- Changing existing Kalman, EKF or UKF code or tutorials, except an optional cross-link.
- Advanced variants (Rao-Blackwellized, auxiliary, regularized) beyond a brief mention.
- A notebook version.
- Pushing to or merging anything in `kccourter/kalman` `main`; only a working-branch push and a PR, with the user's go-ahead.

## Open questions
None outstanding. Bootstrap is ready for your approval (`/research`). The kalman repo's default branch is `main`, so the PR base will be `main` unless you say otherwise.
