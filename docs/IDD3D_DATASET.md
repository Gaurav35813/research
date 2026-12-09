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

- Status (2026-12-09): archive downloaded and integrity-checked, stored outside the repository in the user's Favorites/Downloads folder. The repository `data/` folder still contains only `.gitkeep`; the archive was not extracted or copied into the project.
- Local file: `idd_temporal_test_2.zip`, 8,397,390,674 bytes; SHA-256 `8f092518c210ae1143c9469efe104d8aa1203d5199efa32f48a9aeee3e81a9d6`.
- Integrity: all 20,171 JPEG members passed ZIP CRC checks and OpenCV decode. The archive contains no annotation files, labels, videos, or frame-rate/timestamp metadata. Detailed counts are in [`docs/dataset_audit.md`](dataset_audit.md).
- License: complete terms and acceptance status are not present in local project records or the archive. Confirm the official portal terms before using or sharing derived artifacts.
- Storage: C: had approximately 237 GiB free on 2026-12-08 and 218.03 GiB at the 2026-12-09 audit. The archive remains outside the repository. `.gitignore` excludes all raw files under `data/`; never commit or push the dataset, extracted copies, or derived copies.

## Next acquisition steps

1. Confirm the official IDD portal's license terms and that use is permitted for this research.
2. Keep Test Part II reserved for final evaluation; it must not be used for training, validation, or threshold selection.
3. Acquire separate training and validation data (candidate partitions are IDD Temporal Train I–IV/Val and IDD Detection Train/Val) and verify their annotations and sequence separation.
4. Obtain or create ground truth for tracking and collision-risk evaluation; the local Test Part II archive has images only.
