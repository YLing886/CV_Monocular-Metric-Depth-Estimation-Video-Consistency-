# Project 3 · Monocular Metric Depth Estimation & Video Consistency

## Part 1 · Middlebury Stereo

[Executed notebook and results](part1/middlebury_stereo/README.md)

StereoBM/SGBM on 15 quarter-resolution training scenes.

## Part 1 · Rollercoaster Frame-wise Depth

[Executed notebook, comparison video and efficiency](part1/rollercoaster_framewise/README.md)

All 70 supplied frames at 24 FPS, following instructor clarification.

## Part 2 · NYUv2 Metric Depth

[UniDepthV2 ViT-S: executed notebook and results](part2/nyuv2_metric/README.md)

RGB-only metric inference on 654 test images using the course crop and depth range, without GT scale alignment.

## Part 2 · Video Depth Comparison

[Video Depth Anything Small: executed notebook, comparison video and findings](part2/rollercoaster_video/README.md)

Same 70 rollercoaster frames as Part 1; offline relative-depth comparison and efficiency measurements.

## Part 3 · Metric Scale Calibration

[Combined notebook, results and generalization analysis](part3/README.md)

Development-only global scale calibration reduces test AbsRel by 11.33%. A follow-up scale-and-bias extension reduces it by 12.21% relative to original. The three-way comparison uses the same 654 NYUv2 test images, course protocol and pinned Part 2 model versions. Calibration-size ablations and improvement/failure examples are included.

## Point-Cloud Application Demo

[Demo overview](demo/README.md) · [Executed notebook, reference data and results](demo/pointcloud/README.md)

The selected application is metric point-cloud visualization on three NYUv2 test examples: largest scale-calibration gain, nearest median gain, and largest loss. Includes the 18-second synchronized video, twelve colored point clouds, RGB/depth/error panels and Part 3 reproduction checks. All variants share estimated intrinsics and metric viewing settings; the GT-depth reference is not independently calibrated 3D ground truth.

For the final course submission, combine the point-cloud application outputs with the existing [70-frame RGB/depth comparison](part2/rollercoaster_video/results/rgb_dav2_vda_comparison.mp4) in `depth_results.zip`. The complete ZIP is maintained separately rather than duplicated in Git.
