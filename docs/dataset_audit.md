# Local Dataset Audit

- **Audit date:** 2026-12-09
- **Repository:** `https://github.com/Gaurav35813/research.git`, branch `main`
- **Target partition:** IDD Temporal Test — Part II
- **Disposition:** Archive integrity verified; held out for final testing only. Training readiness is blocked.

## Search and local state

The archive reported as downloaded was found outside the repository at `Favorites/Downloads/idd_temporal_test_2.zip`. It was not moved or extracted. `data/` in the repository contains only `.gitkeep`; the checked user-profile search found no extracted IDD Temporal directory. The regular `Downloads` and `OneDrive/Downloads` locations were also checked. The archive remains outside Git; no extracted copy was found.

| Property | Finding |
| --- | --- |
| Dataset / partition | IDD Temporal Test — Part II |
| Published version | No version identifier found; catalog entry says added 2018-08-01 |
| Local archive | `idd_temporal_test_2.zip` in the user Favorites/Downloads folder |
| Archive size | 8,397,390,674 bytes (8.40 GB decimal; 7.82 GiB) |
| ZIP members | 20,840 total entries: 20,171 JPEG files and 669 directory entries |
| Uncompressed member bytes | 8,404,489,102 |
| SHA-256 | `8f092518c210ae1143c9469efe104d8aa1203d5199efa32f48a9aeee3e81a9d6` |
| Integrity | Every file member was read to completion and passed its ZIP CRC check; no CRC/read errors |
| Image readability | OpenCV decoded all 20,171 JPEG files; no decode failures |
| Extraction | Not extracted; inspected directly from the archive |

The checksum identifies the local file; no publisher-provided checksum was available for comparison.

## Image and sequence inventory

The archive contains only JPEG images. No videos, annotation files, metadata tables, or other file types were present.

| Measure | Finding |
| --- | ---: |
| Images / frames | 20,171 |
| Temporal folders | 651 |
| Drive ID folders | 17 |
| 1920×1080 RGB images | 13,258 |
| 1280×720 RGB images | 6,913 |
| Other image dimensions | 0 |
| Video files / frame rate metadata | None / unavailable |

Folder layout is `idd_temporal_test_2/<drive-id>/<anchor-name>_leftImg8bit/<frame>.jpeg`. 650 folders contain a named anchor image plus 30 neighboring images. One folder (`00134/592333_leftImg8bit`) contains the anchor plus 20 neighboring images. This shorter group is a temporal-context limitation; its cause is not established by the archive alone. The catalog describes the temporal frames as ±15-frame neighborhoods around IDD Segmentation and Detection images. Filename grouping supports temporal ordering, but the archive has no timestamps or FPS metadata, so frame cadence and full source-video continuity cannot be verified.

## Annotation and task suitability

| Capability | Local evidence |
| --- | --- |
| Annotation formats | None present in the archive |
| Object categories | Not available locally; cannot produce a category inventory from these files |
| Bounding boxes / semantic or instance masks | None present |
| Persistent object track IDs | None present |
| Collision-event labels | None present |
| Calibrated road-plane coordinates | None present |

The folder names group frames around source images; they are not object track IDs. The archive does not support supervised detector evaluation, tracking metrics, trajectory metrics, or collision-prediction metrics on its own. Do not infer collisions from proximity or frame appearance.

## Split policy and missing data

This is a **test partition**. It must remain excluded from training, validation, threshold calibration, hyperparameter selection, and prompt/protocol tuning. Use it only for the final evaluation after the protocol and models are fixed and suitable ground truth is available.

No independent training or validation data was found locally. The official catalog lists IDD Temporal Train Parts I–IV and IDD Temporal Val as separate partitions. It also lists IDD Detection train and validation partitions with bounding-box annotations (31,569 and 10,225 images, respectively). These are acquisition candidates, not verified local resources. Temporal annotation coverage and any sequence overlap must be checked after acquisition. Detection boxes could support YOLO detector training, but do not provide dense tracks or collision-event labels. A separate track/risk annotation source or annotation protocol is still required for full validation and comparison.

## License and provenance

The official catalog identifies the dataset and its partitioning but does not expose the complete usage terms in the catalog text. The current IDD site directs users to sign in and view the dataset license before downloading. No license document or accepted-terms record is bundled in the ZIP or repository, so the applicable terms and acceptance status are **not verified by this audit**. Confirm the terms in the official portal before using, publishing, or sharing derived artifacts. Do not redistribute the archive or extracted images.

## Hardware and software readiness snapshot

| Resource | Finding |
| --- | --- |
| OS | Windows 11 Home Single Language, version 10.0.26300 |
| CPU | AMD Ryzen 7 7435HS, 8 cores / 16 logical processors |
| RAM | 15.82 GiB visible |
| GPU | NVIDIA GeForce RTX 3050 Laptop GPU, 4,096 MiB VRAM |
| Driver | 566.07; `nvidia-smi` reports CUDA version 12.7 support |
| C: storage | 218.03 GiB free at audit time |
| Existing Conda environments | `base`, `datascience`, `intersection` |
| Base environment | Python 3.13.13; no PyTorch, OpenCV, NumPy, or Pandas installed |
| Project environment inspected | `intersection`, Python 3.10.20 |
| Installed versions there | Torch 2.14.1+cpu; torchvision 0.29.2+cpu; Ultralytics 8.4.226; OpenCV 5.1.0; NumPy 2.2.6; Pandas 2.3.3 |
| CUDA in inspected PyTorch | Unavailable; installed Torch is CPU-only |
| SAM 2 package | Not installed |

This is an environment inventory, not a compatibility endorsement. Do not use the existing `intersection` environment for GPU training as configured. A dedicated, version-pinned environment needs a separate compatibility review after the data-readiness gate is cleared. The 4 GiB GPU and desktop VRAM use constrain model/batch selection; no model was loaded during this audit.

## Reproducibility artifacts

- [`data/metadata/dataset_inventory.json`](../data/metadata/dataset_inventory.json) — archive identity, integrity, image/sequence counts, and readiness flags.
- [`data/metadata/annotation_summary.csv`](../data/metadata/annotation_summary.csv) — machine-readable annotation availability summary.
- [`docs/IDD3D_DATASET.md`](IDD3D_DATASET.md) — acquisition and selection history, updated with current local status.

The archive was inspected in place and not copied into the project. No application tests or experiments were run. This dataset audit does not establish model performance or collision-prediction accuracy.

## Sources

- [Official INSAAN dataset catalog](https://insaan.iiit.ac.in/datasets/) — IDD Temporal partitions, approximate download sizes, temporal-neighborhood description, and IDD Detection train/validation counts.
- [Official IDD portal](https://indiadrivingdata.org/) — account and license workflow.
