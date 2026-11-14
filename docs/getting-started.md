# Getting started

## Requirements

- Python 3.10 or newer
- A GPU is helpful for training and large inference runs but not required for small tests
- Mac, Linux and Windows all work

## 1. Get the code

```bash
git clone https://github.com/MUPAAL/OAK-data-processing.git
cd OAK-data-processing
```

## 2. Install dependencies

```bash
pip install -r requirements.txt
```

Task B (vulva) also needs Open3D:

```bash
pip install open3d
```

## 3. Get the model files

Model weights are not stored in Git. Place these two files in `models/`:

| File | Purpose |
|---|---|
| `posture3_ir_best.pth` | Posture classifier (3 classes, 8.7 MB) |
| `pig_detector.pth` | CNN pig-presence detector |

Download them from the [v1.0 GitHub release](https://github.com/AkbarDevop/paal-pipeline/releases/tag/v1.0).

## 4. Check the install

This runs quick checks on synthetic data. It takes about 20 seconds and needs no lab data.

```bash
python tests/test_posture_pipeline.py
```

Then confirm the main scripts start:

```bash
python posture/run_inference.py --help
python posture/regenerate_heatmap.py --help
python posture/count_posture_changes.py --help
python vulva/point_cloud.py --help
```

Each should print its usage without errors.

## 5. Get the data

The camera data (about 15 GB per collection round) is not in the repository. Ask a lab member for access to the lab's shared storage, then copy or point to the timestamp folders. The expected layout is described in the [posture tutorial](tutorials/posture.md#input-data-format).

!!! note "Label paths"
    The CSVs in `labels/` contain absolute paths from the original machine. `config.resolve_path()` rewrites them automatically, so you don't need to edit them.

## Repository layout

```
OAK-data-processing/
├── config.py        shared paths, crop boxes, class definitions
├── posture/         Task A: posture classification
├── vulva/           Task B: vulva measurement
├── tests/           synthetic-data checks
├── labels/          label CSVs
├── models/          model weights (download separately)
├── outputs/         generated results
├── archive/         old exploratory scripts
└── docs/            this documentation site
```
