# Metric Point-Cloud Application

Input: three NYUv2 test images (zero-based IDs [468, 1101, 1249]).
Selection: maximum, nearest-median, and minimum scale-only AbsRel gain over original
in the frozen 654-image table. These examples are not randomly sampled.
The median represents gain, not necessarily scene content or absolute error.
No test-ground-truth parameter fitting occurs.

## View
- pointcloud_comparison.mp4: synchronized orbit, 216 frames at 12 FPS.
- figures/: RGB, depth/error panels, and point-cloud comparison panels.
- pointclouds/: binary little-endian colored PLY; X right, Y down, Z forward, meters.
- arrays/: RGB, GT, raw and calibrated depths, and estimated K for each image.
- records/: frozen parameters, sources, selection, rerun metrics, cameras and exclusions.

## Interpretation
All methods for an image share estimated K and metric view limits.
The GT-depth reference uses the same estimated K; it is not calibrated 3D GT.
Projection uses (u+0.5,v+0.5) pixel centers and optical-axis depth. The course crop is
a mask on original coordinates. Prediction PLYs share in-range pixels without GT
validity filtering; GT-reference validity is separate. Out-of-range raw predictions
are excluded from point clouds, while evaluation clips according to the course.
PLYs use camera coordinates; upright plots use (X,Z,-Y).
Intrinsic errors, missing backsides and depth-boundary errors remain.
An AbsRel decrease does not guarantee better local geometry or visible improvement.

Reference-score check within stated tolerances: True.
Inspect records/part3_reproduction_check.csv. These rerun scores do not replace Part 3.
Record visual findings in records/visual_review.csv after inspecting outputs.
This ZIP does not include the required rollercoaster video; add the existing
comparison when preparing the final depth_results.zip.

## Sources
Project: https://github.com/YLing886/CV_Monocular-Metric-Depth-Estimation-Video-Consistency-/tree/593dd0933ad71e1ab988d9fd805e2a40a93390d7/part3
UniDepth: https://github.com/lpiccinelli-eth/UniDepth/tree/8d8cfe4c7ee15297099983607febf0d4f32eb3d6
Weights: https://huggingface.co/lpiccinelli/unidepth-v2-vits14/tree/038c238f06c87b6c2f5b3749fd51fbf442b1f218
NYUv2: https://cs.nyu.edu/~fergus/datasets/nyu_depth_v2.html
Camera helpers: unidepth/utils/camera.py and coordinate.py at the pinned revision.
