# Application Demo: Metric Point Clouds

[Executed notebook and detailed protocol](pointcloud/README.md) · [Point-cloud comparison video](pointcloud/results/pointcloud_comparison.mp4) · [Reference data](pointcloud/PointCloud_Reference_Data.zip)

The project's selected application is **single-view metric point-cloud visualization**. Original UniDepthV2 depth, frozen scale-only calibration, frozen scale-and-bias calibration, and a filled-GT-depth reference are shown in a shared metric frame.

## Included outputs

| Artifact | Location |
|---|---|
| Executed Colab notebook | [Part3_NYUv2_PointCloud_Demo.ipynb](pointcloud/Part3_NYUv2_PointCloud_Demo.ipynb) |
| 18-second synchronized video | [pointcloud_comparison.mp4](pointcloud/results/pointcloud_comparison.mp4) |
| RGB, depth/error and point-cloud figures | [figures](pointcloud/results/figures/) |
| Twelve colored PLY files | [pointclouds](pointcloud/results/pointclouds/) |
| RGB, depth and estimated-camera arrays | [arrays](pointcloud/results/arrays/) |
| Reproduction checks, selection and camera records | [records](pointcloud/results/records/) |

Examples 468, 1101 and 1249 illustrate the largest gain, nearest median gain and largest loss under the previously evaluated scale-only correction. They are selected illustrations, not a random sample or an additional benchmark. Calibration is frozen; no test-image parameter fitting is performed.

![Selected examples](pointcloud/results/figures/selected_rgb.png)

## Interpretation

Each image's methods share the same estimated intrinsics, meter-based limits, orthographic camera and orbit trajectory. PLY coordinates are X right, Y down, Z forward; upright views use (X,Z,-Y). The GT-depth reference uses estimated intrinsics and is not independently calibrated 3D ground truth. Only visible surfaces are reconstructed; hidden surfaces and local geometric errors remain. Better depth scores do not guarantee improvement in every displayed scene.

## Reproduce

Open the notebook in a fresh Colab T4 GPU session and follow the detailed [run instructions](pointcloud/README.md). Upload the supplied small reference-data ZIP when requested. The pinned model and dataset download automatically; another group member's Drive cache is not required. Saved outputs can be viewed without rerunning inference.

## Final submission

The mandatory demo package contains both:

1. The existing [RGB / DA-V2 / VDA comparison](../part2/rollercoaster_video/results/rgb_dav2_vda_comparison.mp4) on all 70 supplied rollercoaster frames at 24 FPS, following the project's recorded instructor clarification.
2. The point-cloud application video and representative figures from this directory.

Pack these outputs into **depth_results.zip** for course submission. The point-cloud run ZIP alone does not contain the rollercoaster video. The complete submission ZIP is maintained separately and is not uploaded here. Keep the executed notebook and configuration records for reproducibility.

The point-cloud exports and recorded metric checks are available. The supplied `visual_review.csv` remains pending; complete the final playback and qualitative review before submission. The report, public-repository access and final submission remain separate tasks.
