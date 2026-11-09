# Middlebury stereo baseline

[Executed notebook](Part1_Middlebury_Stereo.ipynb) · [Per-scene metrics](results/metrics_per_scene.csv) · [Summary](results/metrics_scene_macro.csv)

## Run

Download `MiddEval3-data-Q.zip` and `MiddEval3-GT0-Q.zip` from the [Middlebury benchmark](https://vision.middlebury.edu/stereo/submit3/). Place them in `MyDrive/dataset`, or edit `ARCHIVES`. Run the notebook sequentially in Colab and authorize Drive. Results are written to `MyDrive/Project3/results_corrected`. Python, NumPy, pandas, OpenCV, Matplotlib and SciPy are required; matching runs on CPU.

## Protocol

Use all 15 quarter-resolution training scenes, paired by scene name with their calibration and left-view ground truth. No image resizing or cropping is performed. Divide OpenCV fixed-point disparity by 16. Metric depth is `f * (baseline_mm / 1000) / (disparity + doffs)`.

The evaluation region contains finite, strictly positive GT disparities. Raw predictions are valid when finite and greater than `minDisparity - 1`. Disparity MAE (`EPE`) is measured on valid predictions; `coverage` reports their fraction of GT-valid pixels. Primary results are the `raw/all` rows, averaged equally across scenes. These are quarter-resolution course results, not official leaderboard scores.

| Method | Disparity MAE (px) | Valid prediction fraction |
|---|---:|---:|
| StereoBM | 1.925114 | 0.598121 |
| StereoSGBM | 1.974327 | 0.759808 |

BM has slightly lower conditional MAE but substantially lower coverage. Error and coverage must be interpreted together. Optional left-right filtering reduces SGBM MAE to 1.406274 px while retaining 0.636089 coverage. Non-occluded-region, metric-depth and boundary scores are supplementary diagnostics, separate from NYUv2 metric-model evaluation.

Timing and environment details are recorded in the per-scene CSV and [manifest](results/manifest.json). CPU timings exclude I/O and plotting. GPU memory and neural checkpoint size are not applicable.

![RGB, disparity, invalid regions, consistency and metric depth](results/comparison.png)

![Ground-truth depth and disparity error](results/gt_error.png)

![Sensitivity to disparity perturbations](results/sensitivity.png)

The executed notebook and result artifacts come from the same supplied run. Full disparity/depth arrays and the point cloud remain in the local/Drive `Middlebury_results.zip`; the small review artifacts are tracked here.
