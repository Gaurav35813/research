# PROJECT_PROGRESS.md

## Project status

- Overall status: Planning.
- Current phase: Phase A — repository and dataset audit complete; training-readiness gate blocked.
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

- 2026-12-09: Audited the specified `research.git` checkout before implementation. It was clean on `main` and matched `origin/main` at `be62c1c`. Source and test directories contain placeholders only. The earlier checked Downloads locations did not include the actual `Favorites/Downloads` directory; an expanded search found the reported archive there.
- 2026-12-09: Verified `idd_temporal_test_2.zip` in place (8,397,390,674 bytes; SHA-256 `8f092518c210ae1143c9469efe104d8aa1203d5199efa32f48a9aeee3e81a9d6`). All 20,171 JPEG archive members passed ZIP CRC reads and OpenCV decoding. The archive contains 651 temporal folders across 17 drive IDs; 650 contain 31 images and one contains 21. Only JPEG images are present; no annotations, labels, persistent object IDs, timestamps, FPS metadata, videos, or collision events were found. The archive remains outside the repository and was not extracted.
- 2026-12-09: Recorded hardware and environment state. The installed `intersection` Conda environment is CPU-only in PyTorch and has no SAM 2 package. A dedicated compatible GPU environment has not been configured. Training readiness remains blocked because no independent training/validation dataset or track/risk ground truth was found locally; the test partition remains reserved for final evaluation.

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

Training is **BLOCKED / NOT READY**. The local archive is the held-out IDD Temporal Test Part II partition and is image-only. No independent training/validation set or track/risk ground truth is present locally. Official IDD Temporal Train Parts I–IV and IDD Temporal Val are acquisition candidates; official IDD Detection train/validation partitions with boxes are candidates for YOLO detector training only. Their local availability, annotations, license terms, sequence overlap, and suitability have not been verified. Do not use the test partition for training, validation, or threshold selection.

1. Confirm the official license terms and accepted-use status for the downloaded test archive; do not redistribute it.
2. Acquire an independent training/validation source. Verify its annotations and confirm split/sequence separation from Test Part II before use.
3. Identify track and collision-event ground truth or define an annotation protocol; detection-box data alone is insufficient for tracking and collision-risk evaluation.
4. After the data gate is cleared, create a dedicated version-pinned environment compatible with Windows, the RTX 3050, PyTorch CUDA, Ultralytics, SAM 2.1, OpenCV, NumPy, and TorchVision. The existing environment is CPU-only and is not a validated training environment.
5. Specify shared classes, frame sampling/observation windows, prediction horizon, coordinate assumptions, risk labels/threshold calibration split, and metric eligibility before implementing pipelines or running experiments.

- No source code, model checkpoint, annotation, or ground-truth labels are present in the repository. The Test Part II archive is present locally outside the repository.
- The selected temporal package is a test partition and must not be used for training or threshold tuning. It contains JPEG frames only; explicit collision-event labels, object categories, dense object tracks, and intersection/conflict labels are absent from the archive.
- Explicit collision-event ground truth has not been confirmed and may require a separate annotation protocol.
- GPU and software inventory is recorded in `docs/dataset_audit.md`; framework/CUDA compatibility has not been validated and no model was loaded.
- All experimental metrics are pending; none have been measured.

## Latest validation

- Official catalog lists Test Part II as 7.8 GB and describes nearby frames (±15) around IDD Segmentation and Detection images.
- Verified every archive member's ZIP CRC and decoded all 20,171 images with OpenCV; all passed. Recorded archive SHA-256 and image dimensions in `data/metadata/dataset_inventory.json`.
- Verified `.gitignore` excludes raw data and permits only the new small `data/metadata/` audit records.
- No application tests were run because the source and test directories contain only placeholders; no model, training, inference, or experiment was run.

## Dataset audit

- Repository `data/` contains only `.gitkeep`; the archive is outside Git at `Favorites/Downloads/idd_temporal_test_2.zip` and remains unextracted.
- Archive contents are 20,171 `.jpeg` images only, with 13,258 at 1920×1080 and 6,913 at 1280×720. There are 650 groups with 30 neighboring frames plus an anchor and one group with 20 neighbors plus an anchor. FPS, timestamps, categories, object tracks, and collision labels are not supplied.
- The official portal's full license text and whether it was accepted are not verifiable from the archive or local project records.
- Full inventory and limitations: `docs/dataset_audit.md`, `data/metadata/dataset_inventory.json`, and `data/metadata/annotation_summary.csv`.

## Latest Git information

- Repository: `https://github.com/Gaurav35813/research.git`.
- Branch: `main`.
- Audit baseline: `be62c1c` (`docs: audit research and dataset readiness`), clean and synchronized with `origin/main` before this work.
- Audit documentation commit: `132856f` (`docs: audit IDD dataset and training readiness`), pushed to `origin/main`; `git ls-remote` verified the remote ref at the same hash.
- This final progress/log closeout is part of the current documentation update; its synchronization is verified before task completion.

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

1. Confirm the IDD license terms/acceptance in the official portal.
2. Acquire and audit separate train/validation partitions; do not use Test Part II for model selection.
3. Obtain or create separate tracking and collision-risk ground truth and define eligible metrics.
4. Then choose and verify a CUDA-enabled Python environment before implementing training or inference pipelines.
