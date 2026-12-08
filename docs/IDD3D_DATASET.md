# IDD Dataset Selection and Acquisition

## Selected dataset

**Current target: IDD Temporal Test — Part II (7.8 GB).** The official INSAAN catalog lists this as the smallest part of IDD Temporal. It describes the temporal data as nearby frames (±15) from the IDD Segmentation and Detection datasets, organized in correspondingly named subfolders around many IDD Segmentation frames. See the [official catalog](https://insaan.iiit.ac.in/datasets/).

IDD-3D (Indian Driving Dataset for 3D Unstructured Road Scenes, WACV 2023) was the initial candidate, but is not the current target due to its much larger size.

- Official INSAAN dataset catalog: https://insaan.iiit.ac.in/datasets/
- Official download portal: https://idd.insaan.iiit.ac.in/dataset/download/

The official catalog lists IDD-3D as 236 GiB. IDD Temporal Test Part II is listed as 7.8 GB. Current C: free space is about 237 GiB.

## Intended use in this project

Assess whether the temporal frames and annotations support both independent tracking experiments and the common collision-prediction/evaluation framework. Since this is a test partition, reserve it for final evaluation; do not train models or tune thresholds on it. Identify separate training and validation data.

The ±15-frame description suggests temporal context, but does not by itself establish dense object tracks, frame rates, persistent instance IDs, or collision-event labels. Inspect package contents and annotations after download. Do not infer collision labels from proximity alone.

## Acquisition status and storage

- Status: not downloaded; `data/` contains only `.gitkeep`.
- Access: official download route redirected to account registration in the current browser session. Registration/sign-in and review/acceptance of the displayed license are required before retrieval; neither was performed.
- Storage check (2026-12-08): C: had approximately 237 GiB free; the listed 7.8 GB package fits comfortably.
- Store the dataset under `data/` locally. `.gitignore` excludes dataset files; never commit or push the dataset, extracted copies, or derived copies.

## Next acquisition steps

1. Register/sign in to the official IDD portal and personally review/accept its displayed dataset license.
2. Download IDD Temporal Test Part II into a local, ignored directory under `data/`.
3. Verify archive integrity and contents, then document the checksum if available, temporal organization, labels, and limitations here and in `PROJECT_PROGRESS.md`.
