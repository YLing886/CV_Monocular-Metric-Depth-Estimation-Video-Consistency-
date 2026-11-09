# Part 2: Video Depth Anything Small Comparison

[Executed notebook](Part2_Rollercoaster_VideoDepthAnything_Comparison.ipynb) · [Three-column video](results/rgb_dav2_vda_comparison.mp4) · [Configuration](results/summary.json) · [Efficiency comparison](results/efficiency_comparison.csv)

## Experimental setup

Compare offline Video Depth Anything Small with the [Part 1 frame-wise Depth Anything V2 Small baseline](../../part1/rollercoaster_framewise/README.md). Following instructor clarification reported by the student, use all 70 frames of the supplied rollercoaster clip at 24 FPS. The video model reads the exact RGB arrays saved by the baseline; output resolution is 360 x 640. Input and baseline prediction hashes are recorded.

Run in a fresh Colab GPU runtime and authorize Drive. The notebook downloads official video-model code and relative-depth Small weights, and reads the completed baseline from `MyDrive/Project3/rollercoaster_baseline/run_fyohvodm`. Update that path if needed. Official offline inference uses FP16 and input_size=518. Internal temporal window padding, overlap alignment and blending are retained; exported predictions contain exactly 70 frames.

Both models use inferno, with fixed per-method clip-wide 2nd/98th percentile limits. No frame-wise normalization or GT alignment is applied. Colors represent relative depth, not a shared metric scale.

## Qualitative observations

On this 70-frame clip, inspection did not reveal a clear overall reduction in flicker with Video Depth Anything. Both methods preserve the main track and support structures. Remaining issues include thickened or merged thin structures, loss of detail in moving rider silhouettes, and local boundary variations near occlusions. Some changes also reflect real scene motion. The short clip and lack of depth ground truth limit conclusions: these observations neither establish metric accuracy nor demonstrate that video modeling is ineffective in general.

Representative frames across the clip and consecutive frames 28–33 and 50–55 were inspected. No numerical temporal-error reduction is claimed.

![Representative three-column comparison](results/representative_comparison.png)

## Efficiency

| Method | ms per output frame | FPS | Peak allocated GPU memory (MiB) |
|---|---:|---:|---:|
| DA V2 Small | 110.78 | 9.03 | 340.31 |
| Video DA Small | 213.49 | 4.68 | 8013.80 |

Both runs use Tesla T4 and FP16 autocast, with network spatial input 518 x 924. VDA took 14.94 seconds for the clip. Its per-frame time is amortized offline processing cost, not streaming latency. Timings include preprocessing, transfers and reconstruction, excluding decoding and export; warm-up procedures differ (five image predictions versus a 32-frame video warm-up). These measurements characterize the two pipelines rather than isolated forward-pass speed.

The uploaded executed notebook preserves the original run output, where `network_hw` was empty because the initial hook did not capture it. The subsequently supplied result ZIP contains the corrected patch-embedding probe measurement, 518 x 924, recorded in `results/summary.json`; timing measurements were not changed.

Raw float predictions remain in `vda_6e4elksz.zip` locally and on Drive. The small review artifacts are tracked here; the full archive is not uploaded.

## Sources

- [Video Depth Anything](https://github.com/DepthAnything/Video-Depth-Anything)
- [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2)
