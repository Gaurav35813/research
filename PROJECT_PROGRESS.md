# PROJECT_PROGRESS.md

## Project status

- Overall status: Planning.
- Current phase: Phase 1 — project setup.
- Research approach: Exactly two independent experiments.
- Last updated: 2026-12-08.

## Research objective

Compare YOLO11 detection with ByteTrack tracking against SAM 2.1 point-prompted video segmentation and tracking for road collision-risk prediction. The two experiments must share the collision prediction and evaluation framework; no hybrid experiment is permitted.

## Experiment 1 — YOLO11 + ByteTrack

- [ ] Automatic YOLO11 detection.
- [ ] ByteTrack multi-object tracking.
- [ ] Bounding-box centroid trajectory extraction.
- [ ] Motion estimation.
- [ ] Common collision prediction.
- [ ] Evaluation.

## Experiment 2 — SAM 2.1 point-prompted tracking

- [ ] SAM 2.1 installation and configuration.
- [ ] Point-prompt interface and independent multiple-object selection.
- [ ] Video mask propagation and persistent object IDs.
- [ ] Mask-centroid trajectory extraction.
- [ ] Motion estimation and handling of confidence, occlusion, and propagation failures.
- [ ] Common collision prediction.
- [ ] Evaluation.

YOLO is not to be used as a detection or tracking component in Experiment 2.

## Common components

- [ ] Video preprocessing.
- [ ] Camera calibration and coordinate handling.
- [ ] Common collision prediction and configurable risk classification.
- [ ] Evaluation framework.
- [ ] Comparison visualizations.

## Latest completed work

- 2026-12-08: Inspected the specified `research.git` repository. It contained only a starter README at the initial commit; the working tree was clean on `main`.
- 2026-12-08: Added project policy, research context, progress and experiment log documents, ignore rules, and the planned directory skeleton.
- No model code or experiment has been implemented or executed as part of this setup task.

## Current working files and structure

- `AGENTS.md` — mandatory development, research integrity, and GitHub workflow.
- `PROJECT_CONTEXT.md` — research objective, two experiments, architecture, data, and evaluation plan.
- `PROJECT_PROGRESS.md` — implementation status and next tasks.
- `EXPERIMENT_LOG.md` — empty run log template; no experiment has been performed.
- `.gitignore` — excludes data, videos, checkpoints, credentials, caches, and generated outputs.
- `data/`, `models/`, `src/`, `tests/`, `results/`, and `docs/` — planned project directories; currently contain placeholders only.

## Known issues and limitations

- No source code, dataset, ground-truth annotations, or checkpoints are present yet.
- Dependency and hardware compatibility have not been validated; no model was loaded.
- Camera calibration, dataset split, evaluation frames, prediction horizon, and validation-derived collision thresholds remain to be selected.
- All experimental metrics are pending; none have been measured.

## Latest validation

- Documentation validation: passed required-heading, exactly-two-experiment, and planned-directory checks.
- Ignore-rule validation: passed sample video, dataset, model checkpoint, credential, cache, and generated-results checks; directory placeholders remain includable.
- `git diff --check`: passed.
- Automated/code tests: not run; no application code or tests exist yet.

## Latest Git information

- Repository: `https://github.com/Gaurav35813/research.git`.
- Branch: `main`.
- Starting commit inspected: `dda9c269c5e1415abfb8d68335a786072d08a891` (initial commit).
- Documentation setup commit: `904979a46bd7f383105b042306bf187d27de4bd6`.
- Push status: verified on `origin/main`; remote head matched the setup commit before this progress-hash update.

## Experimental results

| Metric | YOLO11 + ByteTrack | SAM 2.1 |
|---|---:|---:|
| Detection precision / recall / mAP | Pending | N/A |
| Segmentation IoU / Dice | N/A | Pending |
| HOTA / IDF1 | Pending | Pending |
| ADE / FDE | Pending | Pending |
| Collision prediction F1 / PR-AUC | Pending | Pending |
| FPS / latency / GPU memory | Pending | Pending |

## Next recommended tasks

1. Confirm a dataset and annotation format and document the selected split and evaluation frames.
2. Define a supported Python/dependency environment for YOLO11, ByteTrack, SAM 2.1, and the target hardware.
3. Implement and test the YOLO11 + ByteTrack pipeline incrementally, without marking it complete until verified.
4. Add the common trajectory and collision-risk interfaces before the SAM implementation so both experiments can be compared consistently.
