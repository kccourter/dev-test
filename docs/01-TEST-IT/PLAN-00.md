# PLAN-00: Particle filter tutorial

## Purpose
This goal has two purposes. First, exercise the full phase workflow (bootstrap through closeout) on a small, low-risk project, and find rough edges in the skills. Second, produce a particle filter tutorial that continues the existing series in `kccourter/kalman`, which already covers 1D, constant-velocity, EKF and UKF filters (`tutorial.md`, `tutorial_2_constant_velocity.md`, `tutorial_3_unscented.md`).

## Requirements
- **R1** The `kccourter/kalman` repo is cloned and available to work against, without modifying the upstream repo. (from BLUF)
- **R2** A particle filter tutorial exists (markdown, e.g. `tutorial_4_particle.md`) that follows the style and structure of the existing tutorials and positions particle filters as the next step after the UKF. (from BLUF)
- **R3** The tutorial is backed by a runnable Python particle filter implementation in the repo's existing style (e.g. `particle_filter.py`), with a demo script that reproduces the tutorial's figures. (inferred — confirm)
- **R4** The tutorial motivates particle filters through a case where the Kalman family struggles (nonlinear and/or non-Gaussian, e.g. multimodal), ideally reusing an existing demo scenario for comparison with EKF/UKF. (inferred — confirm)
- **R5** The tutorial's code is checked by running the demo end to end, and the closeout runbook reproduces it. (inferred — confirm)
- **R6** Every phase's artifacts are produced, gated and recorded as `CLAUDE.md` describes, and workflow friction found along the way is logged in `DECISIONS.md`. (inferred — confirm)

## Non-goals
- Changing existing Kalman, EKF or UKF code or tutorials, except an optional cross-link.
- Advanced variants (Rao-Blackwellized, auxiliary, regularized) beyond a brief mention.
- Pushing to or merging anything in `kccourter/kalman` itself.

## Open questions
1. **Clone location.** The kalman repo is a separate repo, so it can't live inside this worktree as tracked content. Options: (a) clone to `artifacts/kalman/` (untracked) and keep the tutorial there, delivered as a patch or PR notes; (b) copy the repo's contents into a tracked subfolder of this repo; (c) clone as a sibling of the worktree. Where should the tutorial deliverable finally land: this repo, or a PR against `kccourter/kalman`?
2. **Scope of "tutorial".** Markdown plus code, matching tutorials 1 to 3, or also a notebook?
3. **Which scenario** should the tutorial use (radar/polar, thermostat, trajectory, or a new multimodal one)?
4. **Math depth.** The same level as the UKF tutorial?
5. **Dependencies.** Is numpy and matplotlib only acceptable, as the existing code seems to use?
