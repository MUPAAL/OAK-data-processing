# Vulva measurement (Task B)

!!! info "Work in progress"
    This pipeline runs end to end, but detection still needs tuning. Treat measurements as experimental.

The goal is to measure vulva length, width and height from OAK-D depth frames and track swelling around estrus. The method follows Xu et al. (2023); see [Methodology](../METHODOLOGY.md#9-task-b-overview--reference-paper-mapping).

## Before you start

- Install Open3D: `pip install open3d`
- Have a data folder in the [standard layout](posture.md#input-data-format) with `depth_*.raw` and `ir_vis_*.jpg` files
- Step 2 and the manual alternative open interactive windows, so run them on a machine with a display

## Step 1: Build 3D point clouds

Converts every depth frame into a 3D point cloud, written to `depthmap/`:

```bash
python vulva/build_depthmaps.py
```

To build one frame and look at the result:

```bash
python vulva/point_cloud.py --depth-raw path/to/pig0_depth_XXX.raw --ir-img path/to/pig0_ir_vis_XXX.jpg
python vulva/view_pointcloud.py depthmap/SESSION/PIG
```

## Step 2: Crop around the vulva

An interactive tool shows each IR image. Drag a rectangle around the vulva, or cancel if none is visible. Results go to `depthmap_rect/`.

```bash
python vulva/build_vulva_rect_crops.py
```

!!! tip "Why IR and not RGB"
    The IR image comes from the same sensor as the depth map, so its pixels line up exactly. The RGB camera is offset and has no usable calibration file.

Cancelled frames get an `error.txt` and are skipped in later steps.

## Step 3: Surface analysis and measurement

Runs the paper-style analysis on one crop: plane fit, grid resampling, vulva detection with DBSCAN and ellipse fitting, then length, width and volume.

```bash
python vulva/build_paper_vulva_surfaces.py depthmap_rect/SESSION/PIG
```

Volume is estimated as **W × L × H**, which correlated with true volume at R² = 0.92 in the reference paper.

## Alternative: manual length and width

Click two points for length and two for width on each IR image. The tool converts clicks to millimetres using the depth data.

```bash
python vulva/label_vulva_length_width.py
```

## Known issues and next steps

- **Oversized detections:** when the whole crop protrudes evenly (for example pig 15), the fitted ellipse can cover too much of the surface.
- **Accuracy check:** compare measurements with caliper ground truth (20 pigs, 11 days).
- **Still to do:** behavioural indices, a 1D CNN estrus model, and tracking each sow across days.
