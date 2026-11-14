# PAAL OAK-D Pipeline

Automated sow monitoring from **OAK-D ToF camera** data, built at the Precision Animal Agriculture Lab (PAAL), University of Missouri.

The pipeline has two parts:

| Task | What it does | Status |
|---|---|---|
| **A: Posture classification** | Labels every stall frame as standing, sitting or lying and summarises posture changes per sow per day | Production (98.4% on held-out pigs) |
| **B: Vulva measurement** | Builds 3D point clouds from depth frames and measures vulva length, width and volume for estrus detection | In progress |

![Posture heatmap: one row per sow, colour = posture over time](assets/posture_heatmap.png)

## Where to start

- **New to the project?** Read [Getting started](getting-started.md) to install and check your setup.
- **Run posture inference on new data:** [Posture classification tutorial](tutorials/posture.md)
- **No Python setup?** Use the [Colab notebook](tutorials/colab.md).
- **Working on vulva measurement:** [Vulva measurement tutorial](tutorials/vulva.md)
- **Why things are done the way they are:** [Methodology](METHODOLOGY.md)

## Key results (Task A)

| Metric | Value |
|---|---|
| Test accuracy | 98.4% (190 held-out frames from unseen pigs) |
| 5-fold CV by pig | 97.6% accuracy, 89.5% macro-F1 |
| Independent test (Feb 6–11) | 91.3% accuracy (94.1% at night); nightly transitions per sow r = 0.84 |
| Best model | MobileNetV2 on IR images (2.2M parameters) |

## Pipeline overview

```
OAK-D ToF camera → crop stall region → CNN pig-presence detector → MobileNetV2 posture classifier
                                                                          ↓
                                              heatmap + predictions CSV + Excel reports
```
