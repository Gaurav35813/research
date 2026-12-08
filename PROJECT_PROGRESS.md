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
- 2026-12-08: Selected IDD-3D and verified the official project page, catalog, and download route. The catalog lists 236 GiB; the download portal requires account login and displays a license before download.
- 2026-12-08: Checked storage and project data folder. C: has about 237 GiB free, and `data/` contains only `.gitkeep`; the full dataset has not been downloaded because there is not enough room for reliable download and extraction.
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
- Full IDD-3D acquisition requires a volume with substantially more free space and a user account plus review/acceptance of the official dataset license.
- The dataset is multimodal with LiDAR and 3D annotations; camera alignment, usable sequences, and intersection/conflict cases must be checked after access.
- Explicit collision-event ground truth has not been confirmed and may require a separate annotation protocol.
- Dependency and hardware compatibility have not been validated; no model was loaded.
- All experimental metrics are pending; none have been measured.

## Latest validation

- Verified the official catalog lists IDD-3D as 236 GiB.
- Verified the official download route redirects to account login and indicates a dataset license is shown before download.
- Verified representative data, video, checkpoint, credential, cache, and results paths are ignored by Git.
- Documentation checks are recorded with the dataset plan commit; application tests were not run because no application code exists.

## Latest Git information

- Repository: `https://github.com/Gaurav35813/research.git`.
- Branch: `main`.
- Previous documentation commit: `d4170ab7e2c4af4b3e78acb07e0d1c3233a06872`.
- IDD-3D plan commit: `c3790df333b84a809eba248281f5f6c1db92d730`.
- Push status: verified on `origin/main`; the remote head matched the IDD-3D plan commit before this progress update.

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

1. Arrange a volume with at least 500 GiB free, then sign in to the official IDD portal and review/accept its dataset license.
2. Download IDD-3D from the official portal into the ignored `data/` directory and verify its archive and contents.
3. Inspect camera/annotation alignment, sequence splits, and collision-event labels before fixing the evaluation protocol.
4. Define a supported Python/dependency environment for YOLO11, ByteTrack, SAM 2.1, and the target hardware.
