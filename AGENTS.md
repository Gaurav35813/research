# AGENTS.md — Mandatory Development and GitHub Push Policy

## Project

Vehicle–Obstacle Collision Prediction Research

Repository: https://github.com/Gaurav35813/research.git
Default branch: `main`

## 1. Mandatory Git workflow

Whenever a meaningful coding or documentation task is complete:

1. Inspect the current Git status.
2. Review all changed files and the full diff.
3. Run relevant tests and validation; report exactly what was run and its outcome.
4. Update `PROJECT_PROGRESS.md`.
5. Update `EXPERIMENT_LOG.md` whenever an experiment is performed.
6. Stage only the intended project files.
7. Create a meaningful commit using the convention below.
8. Push the commit to GitHub without force-pushing.
9. Verify that the remote branch contains the pushed commit.
10. Report the commit hash and changed files.

Do not make meaningless commits for individual lines or temporary edits.

## 2. Git safety

Before each commit, inspect `git status` and `git diff`; check for accidental deletions, secrets, credentials, personal information, and `.gitignore` coverage. Never force-push. Never overwrite remote changes without inspecting them. Never commit datasets, videos, model checkpoints, caches, generated files, credentials, or temporary debugging files unless explicitly required.

If a push is rejected, inspect remote changes, fetch the latest branch, reconcile safely, retest as needed, and push again. Never use `git reset --hard` or destructive cleanup to resolve conflicts without explicit approval.

## 3. Research progress records

Maintain `PROJECT_CONTEXT.md`, `PROJECT_PROGRESS.md`, and `EXPERIMENT_LOG.md`. Read the existing research documents before starting a new development session. After work, record the date, objective, implementation, files changed, tests and outcomes, errors and unresolved issues, experimental results if any, commit hash, and next recommended task. Do not invent test results or mark incomplete work complete.

## 4. Exactly two independent experiments

This project has exactly these two experiments:

1. **Experiment 1 — YOLO11 + ByteTrack.**
2. **Experiment 2 — SAM 2.1 point-prompted video segmentation and tracking.**

Do not introduce a third or hybrid experiment. Both experiments must use a common collision-prediction and evaluation framework. YOLO must not be used for detection or tracking in Experiment 2.

## 5. Commit message convention

Use a meaningful prefix, such as:

- `feat: add SAM point prompt interface`
- `fix: correct trajectory extraction`
- `experiment: evaluate YOLO tracking`
- `experiment: evaluate SAM propagation`
- `docs: update project progress`
- `test: add collision prediction tests`
- `refactor: modularize video processing`

## 6. Final task report

At the end of each meaningful task, report the implementation summary, changed files, tests and outcomes, commit hash, push status, remaining issues, and next recommended task. GitHub synchronization is complete only after the push is verified. If network or authentication problems prevent a push, report the failure and preserve local changes.

## 7. Research integrity

Correctness and reproducibility take priority over speed. Never fabricate datasets, annotations, experimental results, citations, or performance improvements. Distinguish image coordinates from calibrated road-plane coordinates and do not claim physical speed without calibration or known scale. Proximity alone does not establish a collision.
