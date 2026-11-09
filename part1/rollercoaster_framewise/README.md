# Part 1: Rollercoaster Frame-wise Depth Baseline

[Executed Colab notebook](Part1_Rollercoaster_Framewise_Baseline.ipynb) · [RGB/depth video](results/rgb_relative_depth.mp4) · [Run configuration](results/summary.json)

## Scope and reproduction

Depth Anything V2 Small independently predicts relative inverse depth for every frame of the supplied `davis_rollercoaster.mp4`. The repository clip contains 70 frames at 24 FPS (approximately 2.92 seconds). Following instructor clarification reported by the student, all 70 original frames are used without duplication or temporal interpolation.

Open the notebook in Colab, select a GPU, run sequentially and authorize Drive. The clip, official code and Small weights download automatically. The output long edge is limited to 640 pixels, preserving aspect ratio: RGB and prediction arrays are 360 x 640. Official image-model preprocessing produces a 518 x 924 network input.

No temporal fusion, ground-truth alignment or metric conversion is applied. Outputs are **relative inverse depth, not meters**. The inferno palette uses fixed 2nd/98th percentile limits computed over the entire clip (0.0, 2.443413); larger values indicate nearer structure. Display saturation does not alter saved float predictions.

## Results and efficiency

70 input frames and finite depth predictions were verified, and the comparison video decodes to 70 frames at 24 FPS. Tesla T4, FP16 autocast: 110.78 ms/frame, 9.03 FPS, peak allocated GPU memory 340.31 MiB. Timing includes preprocessing, transfers, inference and output interpolation, excluding decoding and export; five warm-up predictions are excluded. [Per-frame timing](results/latency_ms.csv).

![Representative RGB/depth frames](results/representative_frames.png)

This is the image-based baseline for the Part 2 Video Depth Anything Small comparison on the same frames. Temporal improvement and metric accuracy cannot be established from this run alone.

Raw input frames and float predictions are retained in `run_fyohvodm.zip` locally and on Drive, rather than in Git history. The notebook regenerates them. The archive contains `input_frames.npz` and `relative_inverse_depth.npz` with identical frame indices 0–69 and source FPS.

## Sources

- [Depth Anything V2 code and Small checkpoint](https://github.com/DepthAnything/Depth-Anything-V2)
- [Video Depth Anything source clip](https://github.com/DepthAnything/Video-Depth-Anything/blob/main/assets/example_videos/davis_rollercoaster.mp4)
