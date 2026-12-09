# Part 3: Global Metric Depth Calibration

[Notebook](Part3_Metric_Calibration.ipynb)

This submission consolidates scale-only calibration and the scale-and-bias extension into one executed notebook. Both methods use the same pinned UniDepthV2 ViT-S predictions, development partition, and course evaluation protocol. The notebook retains numerical results, visual comparisons, calibration-size ablations, and reproduction records.

## Method and protocol

Use 600 NYUv2 development images for calibration, 195 for validation, and the official 654-image test split for frozen-parameter evaluation. Seed: 3201. Fit only on development ground truth; no per-test-image calibration is performed. Evaluate filled depth at 480 × 640 in crop `[45:471,41:601]`, with finite GT in inclusive [0.001,10] m and equal-image metric averaging.

- Original: unchanged pretrained metric prediction.
- Scale only: `clip(0.94 * D, 0.001, 10)`.
- Scale and bias: `clip(0.9682846822 * D - 0.0567797480, 0.001, 10)`.

Calibration minimizes equal-image sampled AbsRel using up to 4096 valid pixels per image. Scale-only uses grid search; scale and bias uses bounded Powell optimization initialized at the scale-only solution. Parameters are frozen before test evaluation.

## Test results

| Method | AbsRel ↓ | RMSE (m) ↓ | δ1 ↑ |
|---|---:|---:|---:|
| Original | 0.114522 | 0.398778 | 0.892331 |
| Scale only | 0.101551 | 0.395642 | 0.896720 |
| Scale and bias | **0.100535** | **0.389813** | **0.900393** |

Scale-only calibration reduces test AbsRel by 11.33% relative; adding bias yields a 12.21% reduction relative to original and approximately 1.00% relative to scale only. The original model reproduces Part 2. Validation also improves, supporting average generalization within NYUv2. However, scale only worsens 264 of 654 images; scale and bias worsens 241 images relative to scale only. Global calibration cannot correct local geometry or guarantee improvement in every scene. Cross-dataset generalization is not established.

The bias experiment is reported as follow-up exploration after inspection of the earlier scale-only test results; its parameters were fitted on calibration data only. The notebook includes the full 50/200/600-image validation ablation and improvement/failure examples. The single-scale experiment fulfills Direction B; bias is an additional ablation/extension.

## Reproduction

Open the notebook in a fresh Colab T4 GPU session and run sequentially. Authorize Drive. Dependencies and official data downloads are included. UniDepth code is pinned to `8d8cfe4c7ee15297099983607febf0d4f32eb3d6`; weight revision is `038c238f06c87b6c2f5b3749fd51fbf442b1f218`. Compatible predictions under `MyDrive/Project3/part3_scale/cache` are reused. Save the executed notebook and exported result ZIP; retain raw prediction caches separately. The selected point-cloud application is provided separately in [demo/pointcloud](../demo/pointcloud/README.md).

Executed computational cells and outputs are preserved from the supplied merged notebook. Documentation timing is aligned with the supplied result archive; predictions are unchanged. The three-way run includes both scale-only and scale-and-bias calibration.

## References

[UniDepth](https://github.com/lpiccinelli-eth/UniDepth) · [Weights](https://huggingface.co/lpiccinelli/unidepth-v2-vits14) · [NYUv2](https://cs.nyu.edu/~fergus/datasets/nyu_depth_v2.html)

## Artifacts and calibration-size ablation

[Full test table](results/test_summary.csv) · [Validation ablation](results/validation_summary.csv) · [Frozen parameters](results/frozen_calibration.json) · [Affine optimization](results/affine_fit.csv) · [Part 2 consistency](results/part2_baseline_comparison.csv)

Both calibrators are fitted on nested subsets of 50/200/600 images. Scale-only validation AbsRel is 0.095253/0.095253/0.094800; scale-and-bias AbsRel is 0.093835/0.093415/0.093463. Adding bias improves all three validation metrics at each size. More calibration data does not monotonically improve validation performance; 600 images is the prespecified primary configuration, not a test-selected winner. This is one fixed random image-level split, not repeated or scene-independent validation.

## Visual examples and limitations

The panels show RGB, GT, all three predictions, and matched error maps. Depth limits are shared (0–10 m), as are error limits (0–2 m). Examples are selected by the largest AbsRel gains/losses of scale and bias relative to scale only; they are illustrative extremes, not a measure of prevalence.

![Example 196](results/figures/case_0196.png)
![Example 128](results/figures/case_0128.png)
![Example 709](results/figures/case_0709.png)
![Example 733](results/figures/case_0733.png)

Global transforms change absolute distances but do not recover local geometry or missing boundaries. Improvements depend on scene-specific bias; the 413 improved/241 worsened images show that adding bias is not uniformly beneficial. Material-specific failure explanations require further visual analysis. Model pretraining overlap has not been audited.

## Efficiency and storage

The supplied rerun records 45.60 ms/model call, 0.2532 ms/CPU affine transform, and 418.90 MiB peak allocated model GPU memory on T4, Torch 2.14.1+cu130. The model benchmark repeats one development image 20 times after three warmups, excluding disk I/O/scoring; transformation is timed separately. Offline fitting cost is not included and timing variation is not a model speedup. See [efficiency.json](results/efficiency.json) and [environment.txt](results/environment.txt).

Large raw floating-point predictions remain in the versioned Drive cache and are not duplicated in Git. The source archive's predictions directory is empty by design. Source hashes are recorded in [provenance.json](provenance.json). The selected [point-cloud application demo](../demo/README.md) is available separately. Final report and course submission packaging remain to be completed.
