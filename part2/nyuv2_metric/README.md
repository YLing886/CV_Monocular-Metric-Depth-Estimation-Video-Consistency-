# NYUv2 Metric Depth: UniDepthV2 ViT-S

[Executed Colab notebook](Part2_NYUv2_UniDepthV2_Metric.ipynb)

## Reproduce

Select a GPU runtime, run all cells and authorize Google Drive. Setup downloads the official model code and pretrained weights automatically. Existing NYUv2 labeled data are reused when available. The split is downloaded directly from the [NYU URL linked by the course PDF](https://horatio.cs.nyu.edu/mit/silberman/indoor_seg_sup/splits.mat), with its checksum recorded. Runtime packages are listed in [environment.txt](results/environment.txt).

## Course protocol

Model: `lpiccinelli/unidepth-v2-vits14`. RGB-only official `infer(rgb)` preprocessing; no supplied intrinsics and no GT scale or shift fitting. Use filled `depths` in meters and all 654 `testNdxs` indices converted to zero-based Python indices. Evaluate at 480 x 640 in crop `[45:471, 41:601]`, with finite GT in [0.001, 10] meters. Clip predictions to that interval, retain all GT-valid pixels, and average metrics equally per image. These course-protocol results are not an exact paper-score reproduction.

| AbsRel | RMSE (m) | delta1 |
|---:|---:|---:|
| 0.114522 | 0.398778 | 0.892331 |

All 654 predictions completed. T4, official FP16 autocast, encoder input 490 x 644: 51.07 ms/image, 19.58 FPS, peak allocated GPU memory 418.90 MiB. Timing includes preprocessing, device transfers and postprocessing, excluding disk I/O and scoring. Clipped prediction fraction: 0.3468%.

[Per-image metrics](results/metrics_per_image.csv) · [Summary](results/metrics_summary.json) · [Configuration and revisions](results/config.json) · [Test indices](results/test_indices.csv)

## Difficult-case candidates

The following images have the three highest AbsRel values. They are selected for inspection; scene-specific failure explanations require visual analysis.

![Test index 468](results/figures/case_0468.png)
![Test index 87](results/figures/case_0087.png)
![Test index 516](results/figures/case_0516.png)

Raw float predictions are preserved in `unidepth_vits_0klqnisv.zip` locally and on Drive; the large archive is not tracked in Git. The notebook regenerates these outputs.

## References

- [UniDepth](https://github.com/lpiccinelli-eth/UniDepth)
- [UniDepthV2 ViT-S weights](https://huggingface.co/lpiccinelli/unidepth-v2-vits14)
- [NYUv2](https://cs.nyu.edu/~fergus/datasets/nyu_depth_v2.html)
