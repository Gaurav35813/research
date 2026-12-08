# IDD-3D Dataset Plan

## Selected dataset

**IDD-3D: Indian Driving Dataset for 3D Unstructured Road Scenes** (WACV 2023), by Shubham Dokania, A. H. Abdul Hafez, Anbumani Subramaniam, Manmohan Chandraker, and C. V. Jawahar.

- Official project page: https://idd3d.github.io/
- Official INSAAN dataset catalog: https://insaan.iiit.ac.in/datasets/
- Official download portal: https://idd.insaan.iiit.ac.in/dataset/download/
- Paper: https://openaccess.thecvf.com/content/WACV2023/papers/Dokania_IDD-3D_Indian_Driving_Dataset_for_3D_Unstructured_Road_Scenes_WACV_2023_paper.pdf
- Citation: Dokania et al., “IDD-3D: Indian Driving Dataset for 3D Unstructured Road Scenes,” WACV 2023, pp. 4482–4491, DOI: https://doi.org/10.1109/WACV56688.2023.00446.

The official project page describes six RGB cameras, a LiDAR sensor, and roughly 12,000 annotated LiDAR frames. The official dataset catalog lists the full IDD-3D download as **236 GiB**. The portal requires an account and says the dataset license is displayed before downloading.

## Intended use in this project

Use synchronized camera frames for the YOLO11 + ByteTrack and SAM 2.1 experiments. Use the dataset’s annotations and instance IDs where they match the evaluated camera views and frames. Keep the two experiments independent and pass their outputs to the same collision-prediction and evaluation components.

IDD-3D is a multimodal driving-sequence dataset with LiDAR and 3D annotations; it is not confirmed to provide explicit collision-event labels or only intersection scenes. Before evaluation, inspect the downloaded metadata and sequences to determine which camera views, annotation projections, temporal tracks, and intersection/conflict cases are available. Collision-event ground truth and risk definitions may need a separate annotation protocol. Do not infer collision labels from proximity alone.

## Acquisition status and storage

- Status: not downloaded; no IDD-3D files are present in `data/`.
- Access: official download route redirects to account login; the portal displays a license before download. A user account and license review/acceptance are required before retrieval.
- Storage check (2026-12-08): C: had approximately 237 GiB free, while the official catalog lists 236 GiB for the full download. That leaves too little headroom for a reliable download and extraction. Arrange a separate volume with at least 500 GiB free before downloading and unpacking the full dataset.
- Store the dataset under `data/` locally. `.gitignore` excludes dataset files; never commit or push the dataset, extracted copies, or derived copies.

## Next acquisition steps

1. Provide a separate drive or volume with at least 500 GiB free.
2. Sign in to the official IDD portal (or create an account), review and accept its displayed dataset license.
3. Download the full dataset from the official portal into a local, ignored directory under `data/`.
4. Verify archive integrity and contents, then document the exact downloaded package/version, checksum if available, and usable sequences/splits here and in `PROJECT_PROGRESS.md`.
