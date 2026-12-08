# Project Context

## Research problem

Road intersection videos contain multiple moving road users and obstacles whose paths may conflict. This project will investigate whether point-prompted video segmentation with SAM 2.1 can provide useful tracking for collision-risk prediction compared with conventional automatic detection and tracking with YOLO11 and ByteTrack.

## Research objective and question

Develop and compare two independent approaches for road-user and obstacle tracking and collision-risk prediction. The central question is: **Can point-prompted video segmentation using SAM 2.1 provide useful tracking performance compared with YOLO-based detection and tracking for collision-risk prediction?**

## Experimental approaches

### Experiment 1 — YOLO11 + ByteTrack

Use YOLO11 for automatic road-user detection and ByteTrack for multi-object tracking. Extract bounding-box centroid trajectories, estimate motion (using Kalman filtering where appropriate), and pass trajectories to the common collision-risk module. Supported classes should include cars, motorcycles, bicycles, buses, trucks, pedestrians, and other supported road users.

### Experiment 2 — SAM 2.1 point-prompted tracking

Let a user independently point-prompt each selected object, including unusual obstacles that a detector might not recognize. Use the SAM 2.1 video predictor to propagate masks over time, maintain persistent object IDs, derive mask-centroid trajectories, and account for confidence, occlusion, and propagation failures. Do not use YOLO for detection or tracking in this experiment. Record SAM initialization time separately.

These are the only two experiments; no hybrid experiment is in scope.

## Fair comparison

Use the same source videos, evaluation frames, ground-truth annotations, collision prediction algorithm, prediction horizon, and risk definitions for both experiments. Document the different initialization procedures: YOLO is automatic, while SAM uses user point prompts. Report SAM initialization time separately from steady-state processing efficiency.

## System architecture

Planned modular areas:

- Video loading and frame processing.
- Experiment 1 detection and tracking (YOLO11 and ByteTrack).
- Experiment 2 point prompting and SAM 2.1 video propagation.
- Common trajectory extraction and motion estimation.
- Camera calibration and coordinate conversion.
- Common collision-risk calculation and risk classification.
- Evaluation, comparison tables, plots, and visualizations.

A common interface should represent tracked observations consistently across the two experiments.

## Trajectory and coordinate data

A trajectory observation should support frame number, timestamp, persistent object ID, class when known, bounding box when available, mask centroid when available, center coordinates, velocity, acceleration, and tracking confidence. Clearly mark image coordinates versus calibrated road-plane coordinates. Do not report metres-per-second speed without camera calibration or another known scale.

## Collision-risk methodology

The shared module should account for relative position and velocity, predicted future trajectories, closest point of approach, minimum predicted separation, time-to-collision when applicable, object dimensions, and intersection conflict zones. It should support moving objects and static obstacles, and configurable low/medium/high risk classes. Calibrate thresholds using validation data. A close pass alone must not be treated as a collision.

## Evaluation methodology

Planned metric families:

- Detection: precision, recall, mAP50, mAP50-95.
- Segmentation: mask IoU and Dice coefficient.
- Tracking: HOTA, IDF1, ID switches, and track fragmentation.
- Trajectory: ADE and FDE.
- Collision prediction: precision, recall, F1, PR-AUC, false alarms per minute, missed collision events, and warning lead time.
- Efficiency: FPS, processing latency, and GPU memory consumption.

Metrics requiring unavailable ground truth must be marked as not calculable; no results are available until runs and annotations exist.

## Dataset selection

The current acquisition target is **IDD Temporal Test — Part II (7.8 GB)**, an India-specific temporal-frame package listed in the official INSAAN catalog. The catalog describes IDD Temporal as nearby frames (±15) around images from IDD Segmentation and Detection. Verify the downloaded package structure, temporal continuity, and applicable annotations before treating it as suitable for tracking or evaluation. It is a test partition, so do not use it for training or tune thresholds on it. Explicit collision-event labels are not established. The initially considered IDD-3D package (236 GiB) is not the current target because its size leaves inadequate local storage headroom. Acquisition details are in `docs/IDD3D_DATASET.md`.

## Data and experiment records

Keep large/private source videos, datasets, model checkpoints, and generated artifacts out of Git by default. Record dataset identity, split, frame selection, configuration, metrics, and observations for each actual experiment in `EXPERIMENT_LOG.md`. Never fabricate a dataset or result.

## Current implementation state

At project initialization, the repository contains only its starter README. No source modules, datasets, annotations, model checkpoints, or experimental results are included in this repository. The architecture and methodology above are plans, not completed implementation claims.
