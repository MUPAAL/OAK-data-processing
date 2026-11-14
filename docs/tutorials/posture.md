# Posture classification (Task A)

This tutorial runs the full posture pipeline on a new batch of OAK-D data and explains the outputs.

## Input data format

Point the pipeline at a folder of timestamp subfolders, as the camera writes them:

```
/path/to/data/
├── 20260211-14-30-00/
│   ├── pig0_ir_vis_20260211-14-30-17.jpg
│   ├── pig0_depth_20260211-14-30-17.raw
│   ├── pig0_rgb_20260211-14-30-17.jpg
│   ├── pig1_ir_vis_20260211-14-30-18.jpg
│   └── ...
├── 20260211-14-45-00/
└── ...
```

| File | Used for |
|---|---|
| `pigN_ir_vis_*.jpg` | Posture classifier input |
| `pigN_depth_*.raw` | Depth check for pig presence |
| `pigN_rgb_*.jpg` | Optional |

Older `*_cropped.jpg` files are recognised and never cropped twice.

## Run the pipeline

One command does everything:

```bash
python posture/run_inference.py /path/to/data
```

On Windows, quote paths that contain spaces:

```bash
python posture/run_inference.py "D:\Pig data\Pictures_OAK"
```

The pipeline:

1. Scans every capture and cleans camera pig IDs (see [Camera ID corrections](#camera-id-corrections))
2. Crops each image to the stall region in memory. Raw files are never modified.
3. Drops empty stalls using a depth check and the CNN pig-presence detector
4. Classifies posture in batches with MobileNetV2 on IR images
5. Writes CSV files, heatmaps and Excel reports to `outputs/`

### Useful options

| Option | What it does |
|---|---|
| `--start 20260206 --end 20260211` | Process only folders in this date range |
| `--output-dir outputs/feb06` | Write results somewhere other than `outputs/` |
| `--model PATH` | Try a different checkpoint |
| `--batch-size N`, `--workers N` | Tune speed for your machine |
| `--smooth 3` | Add a temporally smoothed prediction column |
| `--id-policy modulo` | Reproduce v1.0 numbers (not recommended) |

!!! warning "Don't use smoothing for transition counts"
    `--smooth 3` hides real posture changes. In testing it cut nightly transitions from 8.0 to 2.5 per sow, so leave it off when counting transitions.

## Outputs

| File | Contents |
|---|---|
| `predictions.csv` | One row per stall per folder: predicted posture, class probabilities and a `posture_changed` column |
| `posture_matrix.csv` | Rows are timestamp folders, columns are pig0 to pig19 |
| `predictions_excluded.csv` | Captures set aside (overflow IDs, duplicates) |
| `data_quality.csv` | Folders with missing, extra or duplicate pig IDs that need a human look |
| `coverage_by_pig_day.csv` | How many frames each pig has per day |
| Heatmap PNGs | Posture over time, one row per sow |
| Excel workbooks | Per-pig reports and a master workbook with daily statistics |

## Follow-up tasks

### Rebuild the heatmap without re-running inference

Takes seconds instead of about 30 minutes:

```bash
python posture/regenerate_heatmap.py
```

### Count nighttime posture changes against estrus records

Counts transitions between 19:00 and 08:00 per pig per night and compares them with heat-day labels:

```bash
python posture/count_posture_changes.py --estrus path/to/estrus.xlsx
```

Options: `--min-confidence 0.7`, `--use-smoothed`.

### Score against manual posture labels

```bash
python posture/eval_ground_truth.py --gt "sow position.xlsx" --pred outputs/predictions.csv --out outputs/ground_truth_eval.csv
```

### Build the master Excel report

```bash
python posture/generate_master_report.py
```

## Camera ID corrections

The camera numbers pigs in order as it moves along the stalls. When a stall magnet misfires, you get IDs of 20 or more and double captures. `posture/id_corrections.py` handles this automatically:

- Known bad date ranges are fixed by explicit rules
- Any other ID of 20 or more is set aside as `overflow`
- A second capture of the same stall in one folder is set aside as `duplicate`
- Everything set aside goes to `predictions_excluded.csv`

**Found a new bad range?** Add a rule to `CORRECTIONS` in `posture/id_corrections.py` and re-run inference, or re-run `regenerate_heatmap.py` / `count_posture_changes.py` on the existing CSV.

!!! note "Still open"
    A *skipped* stall (only 19 captures) shifts every later ID by one. These folders appear in `data_quality.csv` as `missing_stalls`, but deciding which stall was skipped still needs a manual image check.

## Re-training

```bash
# Compare recipes with grouped 5-fold cross-validation by pig
python posture/benchmark.py --data-root /path/to/labelled/folders

# Train the posture classifier (train pigs 0–11, validate 12–15, test 16–19)
python posture/train.py --class-set posture3 --modality ir --recipe baseline --data-root /path/to/data

# Evaluate on held-out pigs 16–19
python posture/eval.py --model-prefix posture3 --class-set posture3 --num-classes 3 --data-root /path/to/data

# Retrain the pig-presence detector
python posture/train_pig_detector.py
```

Splitting by pig ID keeps the same animal out of both training and test sets. The `improved` recipe catches more sitting frames but mislabels more lying sows as sitting, so `baseline` is still the shipped recipe. See the [changelog](../reference/changelog.md) for the numbers.
