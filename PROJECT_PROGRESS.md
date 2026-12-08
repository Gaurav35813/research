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
- 2026-12-08: Changed the acquisition target to **IDD Temporal Test — Part II (7.8 GB)** based on the official INSAAN catalog. The catalog describes nearby frames (±15) around IDD Segmentation and Detection images; this temporal package is more manageable than the initially considered 236 GiB IDD-3D package.
- 2026-12-08: Confirmed C: has about 237 GiB free and `data/` contains only `.gitkeep`. The official portal redirected to account registration, so the package was not downloaded; registration/sign-in and review/acceptance of the portal license require the user.
- No model code or experiment has been implemented or executed as part of this session.

## Current working files and structure

- `AGENTS.md` — mandatory development, research integrity, and GitHub workflow.
- `PROJECT_CONTEXT.md` — research objective, two experiments, architecture, data, and evaluation plan.
- `PROJECT_PROGRESS.md` — implementation status and next tasks.
- `EXPERIMENT_LOG.md` — empty run log template; no experiment has been performed.
- `.gitignore` — excludes data, videos, checkpoints, credentials, caches, and generated outputs.
- `docs/IDD3D_DATASET.md` — selected dataset, official sources, applicability, access requirements, and storage constraints.
- `data/`, `models/`, `src/`, `tests/`, `results/`, and `docs/` — planned project directories.

## Known issues and limitations

- No source code, dataset, ground-truth annotations, or checkpoints are present yet.
- IDD Temporal Test Part II access requires an account and review/acceptance of the official dataset license. It has not been downloaded.
- The selected temporal package is a test partition and must not be used for training or threshold tuning. Verify its videos/frames, labels, and temporal organization after acquisition; explicit collision-event labels and intersection/conflict cases remain unconfirmed.
- Explicit collision-event ground truth has not been confirmed and may require a separate annotation protocol.
- Dependency and hardware compatibility have not been validated; no model was loaded.
- All experimental metrics are pending; none have been measured.

## Latest validation

- Verified the official catalog lists IDD Temporal Test Part II as 7.8 GB and describes nearby frames (±15) around IDD Segmentation and Detection images.
- Verified the official download route redirects to account registration when no signed-in session is present. No credentials were entered and no license was accepted.
- Verified representative data, video, checkpoint, credential, cache, and results paths are ignored by Git.
- Passed `git diff --check`, required documentation/experiment-section checks, and representative `.gitignore` checks for dataset, model-weight, and credential paths. Application tests were not run because no application code exists.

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

## Next recommended tasks

1. Register/sign in to the official IDD portal and review/accept the dataset license.
2. Download IDD Temporal Test Part II into ignored `data/` and verify archive integrity, contents, temporal continuity, and available annotations.
3. Keep this test split for evaluation only; identify a separate training/validation source and inspect collision-event labels before fixing the evaluation protocol.
4. Define a supported Python/dependency environment for YOLO11, ByteTrack, SAM 2.1, and the target hardware.
