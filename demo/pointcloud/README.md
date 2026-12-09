# Metric Point-Cloud Application

[Executed notebook](Part3_NYUv2_PointCloud_Demo.ipynb) · [Comparison video](results/pointcloud_comparison.mp4) · [Reference data for rerunning](PointCloud_Reference_Data.zip)

This application extends Part 3 Direction B with colored, single-view point clouds on three NYUv2 test images. It compares original UniDepthV2 Small predictions, frozen scale-only calibration, frozen scale-and-bias calibration, and a filled-GT-depth reference.

## Run

Open the notebook in a fresh Colab T4 GPU runtime and run sequentially. Authorize your own Drive. When requested, upload the small PointCloud_Reference_Data.zip from this directory. NYUv2 data, pinned model code, and Small weights download automatically; a partner's Drive cache is not required.

The notebook contains saved outputs, including the video. Viewing these requires no execution. If GitHub's notebook preview is unavailable, download it and open it in Colab. Readable reference CSV and JSON files are also in [reference_data](reference_data/).

Completed runs save a folder and ZIP under MyDrive/Project3/pointcloud_demo/. This repository stores expanded results instead of duplicating the full result ZIP.

## Selection and observed results

Examples are selected by scale-only AbsRel gain over original across the recorded 654-image test table: largest gain, nearest median gain, and largest loss. Indices are zero-based. They are illustrative examples, not a random sample or a new estimate of overall accuracy.

| NYUv2 index | Selection | Original AbsRel | Scale only | Scale + bias |
|---|---|---:|---:|---:|
| 468 | Largest gain | 0.562701 | 0.476585 | 0.495093 |
| 1101 | Nearest median gain | 0.096581 | 0.077609 | 0.075834 |
| 1249 | Largest loss | 0.065882 | 0.121778 | 0.111790 |

All nine rerun metric rows agree with the recorded Part 3 metrics within the notebook's diagnostic tolerances. These scores do not replace the full test evaluation.

![Selected RGB images](results/figures/selected_rgb.png)

![Point-cloud comparison, index 468](results/figures/pointcloud_comparison_0468.png)

[Index 1101 point clouds](results/figures/pointcloud_comparison_1101.png) · [Index 1249 point clouds](results/figures/pointcloud_comparison_1249.png) · [Depth and error panels](results/figures/)

## Geometry and comparison protocol

- Frozen transforms: 0.94 D and 0.9682846822 D - 0.0567797480 m. No fitting occurs on the selected test images.
- Code revision: 8d8cfe4c7ee15297099983607febf0d4f32eb3d6; weight revision: 038c238f06c87b6c2f5b3749fd51fbf442b1f218.
- RGB-only inference returns optical-axis depth and estimated intrinsics at 480 × 640. Pixel centers follow the model's half-pixel convention.
- All methods for an image share estimated intrinsics, metric limits, orthographic view, and orbit trajectory. No independent point-cloud scaling or alignment is applied.
- The course crop masks original image coordinates. Prediction clouds share a five-pixel sampling grid and pixels with finite, unclipped depth in [0.001, 10] m across all methods. GT validity is handled separately.
- PLY coordinates are X right, Y down, Z forward, in meters. Upright plots use (X, Z, -Y).
- GT depth is projected with the same estimated camera. It is a depth-reference visualization, not independently calibrated 3D ground truth.

The video contains 216 frames at 12 FPS (18 seconds). There are twelve PLY files, four per image. Single-view point clouds represent visible surfaces; missing backsides and intrinsic/depth errors remain. Better AbsRel need not create an obvious visual improvement, and calibration does not repair all local geometry.

## Artifacts

| Path | Contents |
|---|---|
| results/figures/ | Seven RGB, depth/error, and point-cloud panels |
| results/pointcloud_comparison.mp4 | Synchronized application video |
| results/pointclouds/ | Twelve colored binary PLY files |
| results/arrays/ | Three NPZ files: RGB, GT, raw/calibrated depth, estimated K |
| results/records/ | Metrics, cameras, selection, efficiency, environment, provenance |
| results/summary.json | Completion and reproduction status |
| results/manifest_sha256.json | Original result-file checksums |

The source run used a Tesla T4 with default FP16 inference, encoder input 490 × 644, mean pipeline time 73.42 ms over three images after one warmup, and peak allocated GPU memory 418.90 MiB. CPU rendering took 113.44 seconds. These timings are separate and are not full-benchmark measurements.

The supplied visual-review CSV remains pending; successful inference/export does not imply that qualitative observations have been filled in.

The notebook was reorganized after execution to move encoded reference records into supplied data files. All 32 original outputs are preserved; inference, calibration, selection, and rendering are unchanged. This is the project's selected [application demo](../README.md) and complements the existing [rollercoaster comparison](../../part2/rollercoaster_video/README.md).

## Sources

[NYUv2](https://cs.nyu.edu/~fergus/datasets/nyu_depth_v2.html) · [UniDepth](https://github.com/lpiccinelli-eth/UniDepth) · [Small weights](https://huggingface.co/lpiccinelli/unidepth-v2-vits14) · [Part 3 calibration](../../part3/README.md)
