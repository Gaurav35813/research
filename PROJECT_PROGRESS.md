# PROJECT_PROGRESS.md

## Project status

- Overall status: Planning.
- Current phase: Phase 1 — project setup.
- Research approach: Exactly two independent experiments.
- Last updated: 2026-12-09.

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

- 2026-12-09: Audited the complete repository before implementation. `main` is clean and matches `origin/main` at `fe52987`; source, dataset, checkpoint, and result directories contain placeholders only. No archive matching IDD/Temporal was found in the checked Downloads locations. Dataset acquisition is therefore not currently verified as active or complete; earlier progress notes about a browser download are stale relative to the current repository audit. No training or experiments were run.

- 2026-12-08: Inspected the specified `research.git` repository. It contained only a starter README at the initial commit; the working tree was clean on `main`.
- 2026-12-08: Added project policy, research context, progress and experiment log documents, ignore rules, and the planned directory skeleton.
- 2026-12-08: Changed the acquisition target to **IDD Temporal Test — Part II (7.8 GB)** based on the official INSAAN catalog. The catalog describes nearby frames (±15) around IDD Segmentation and Detection images; this temporal package is more manageable than the initially considered 236 GiB IDD-3D package.
- 2026-12-08: Confirmed C: has about 237 GiB free and `data/` contains only `.gitkeep`. The official portal initially redirected to account registration; after access was established, the user started the download in Edge. At the latest check, `idd_temporal_test_2.zip` was downloading (396 MB of 7.8 GB; Edge estimated about two hours remaining). The partial archive has not been opened or moved, and no dataset files are yet in the project `data/` folder; the browser download location has not yet been identified.
- No model code or experiment has been implemented or executed as part of this session.

## Current working files and structure

- `AGENTS.md` — mandatory development, research integrity, and GitHub workflow.
- `PROJECT_CONTEXT.md` — research objective, two experiments, architecture, data, and evaluation plan.
- `PROJECT_PROGRESS.md` — implementation status and next tasks.
- `EXPERIMENT_LOG.md` — empty run log template; no experiment has been performed.
- `.gitignore` — excludes data, videos, checkpoints, credentials, caches, and generated outputs.
- `docs/IDD3D_DATASET.md` — selected dataset, official sources, applicability, access requirements, and storage constraints.
- `data/`, `models/`, `src/`, `tests/`, `results/`, and `docs/` — planned project directories.

## Training readiness and exact next steps

Training is **BLOCKED / NOT READY**. There is no verified training dataset or validation split; the selected IDD Temporal Test Part II is evaluation-only. No implementation, dependency environment, model checkpoint, label inventory, or supported hardware configuration is present. Do not start training on the test split.

1. Confirm dataset acquisition/access and license, then inventory the archive and verify integrity and labels. Keep the test partition reserved for final evaluation.
2. Select and document a separate training/validation source with compatible road-user labels; establish whether it has dense tracks and collision-event ground truth. If collision labels are absent, define an annotation protocol before supervised collision evaluation.
3. Determine hardware and a supported Python environment; document framework/model versions and pretrained-weight provenance. YOLO11 may use documented pretrained weights and validation data; SAM 2.1 methodology must be chosen and recorded separately. Do not imply training if only pretrained inference/adaptation is performed.
4. Specify shared classes, frame sampling/observation windows, prediction horizon, coordinate assumptions, risk labels/threshold calibration split, and metric eligibility before runs.
5. Implement and validate reproducible data loaders and one experiment at a time. Record configuration, revision, hardware, outputs, errors, and eligible metrics; compare both approaches on the same held-out videos and protocol.

- No source code, dataset, ground-truth annotations, or checkpoints are present yet.
- IDD Temporal Test Part II acquisition status and destination need confirmation before inspection.
- The selected temporal package is a test partition and must not be used for training or threshold tuning. Verify its videos/frames, labels, and temporal organization after acquisition; explicit collision-event labels and intersection/conflict cases remain unconfirmed.
- Explicit collision-event ground truth has not been confirmed and may require a separate annotation protocol.
- Dependency and hardware compatibility have not been validated; no model was loaded.
- All experimental metrics are pending; none have been measured.

## Latest validation

- Verified the official catalog lists IDD Temporal Test Part II as 7.8 GB and describes nearby frames (±15) around IDD Segmentation and Detection images.
- The 2026-12-08 browser check recorded an active download; current status was not independently verifiable in this audit.
- Verified representative data, video, checkpoint, credential, cache, and results paths are ignored by Git.
- Passed `git diff --check`, required documentation/experiment-section checks, and representative `.gitignore` checks for dataset, model-weight, and credential paths. Application tests were not run because no application code exists.

## Dataset audit

- Repository `data/` contains only `.gitkeep`; no dataset files are tracked or present there.
- No IDD/Temporal archive was found in `C:\Users\Gaura\Downloads` or `C:\Users\Gaura\OneDrive\Downloads` during this audit. This is a limited location check, not proof that no download exists elsewhere.
- `docs/IDD3D_DATASET.md` records the earlier access/license gate and a not-downloaded status. The prior 2026-12-08 progress note reports an active browser download, but this was not independently observable in the current audit; confirm its status before relying on it.

## Latest Git information

- Repository: `https://github.com/Gaurav35813/research.git`.
- Branch: `main`.
- Previous commit: `97372a6f72dd3f065278e09756167f0aff50fc0e`.
- This dataset-plan update: recorded in the current `main` revision; push verification pending.

## Experimental results

| Metric | YOLO11 + ByteTrack | SAM 2.1 |
|---|---:|---:|
| Detection precision / recall / mAP | Pending | N/A |
| Segmentation IoU / Dice | N/A | Pending |
| HOTA / IDF1 | Pending | Pending |
| ADE / FDE | Pending | Pending |
| Collision prediction F1 / PR-AUC | Pending | Pending |
| FPS / latency / GPU memory | Pending | Pending |

## Current implementation inventory

- `src/`, `tests/`, `models/`, and `results/` contain only `.gitkeep` placeholders; no scripts, configs, checkpoints, or generated outputs were found.
- The only tracked experiment record is the empty run template in `EXPERIMENT_LOG.md`; no experiment has been run.
- Recent history consists of project documentation and dataset acquisition planning, with `fe52987` recording the prior active-download report.

## Next recommended tasks

1. Confirm whether the previously reported browser download is still active and identify its destination; current checked Downloads locations and repository data directory contain no archive.
2. Once obtained, verify archive integrity and inventory temporal organization and annotations; reserve the test split for evaluation only.
3. Identify a separate training/validation source and inspect track and collision-event labels before fixing evaluation.
4. Define a supported Python/dependency environment for YOLO11, ByteTrack, SAM 2.1, and the target hardware.
