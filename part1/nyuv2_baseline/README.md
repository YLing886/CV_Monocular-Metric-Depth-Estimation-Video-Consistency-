# NYUv2 relative-depth baseline

[Executed notebook](Part1_NYUv2_Baseline.ipynb)

Run all cells in Google Colab with a GPU and authorize Google Drive. The notebook downloads the NYUv2 labeled data, the official Depth Anything V2 Small code and weights, and the BTS-hosted split-file copy. Dependencies are installed by the setup cell; no training is required.

## Evaluation

654 test images; inpainted `depths` GT in meters; full 480 x 640 images without cropping; finite GT satisfying 0.1 < depth < 10 m. Per-image least-squares scale-and-shift alignment fits relative inverse depth to inverse GT. Aligned inverse depth is clipped before inversion; all GT-valid pixels remain scored. Metrics are averaged per image. These are **GT-aligned relative-depth results**, not native metric-depth accuracy. Comparisons require the same evaluation settings.

The split copy is from [BTS](https://github.com/cleinc/bts/blob/master/utils/splits.mat); its original-server equivalence has not been independently verified. File checksums, model revision and settings are in [config.json](results/config.json).

## Results

| AbsRel | SqRel | RMSE (m) | RMSE-log | delta1 | delta2 | delta3 |
|---|---|---|---|---|---|---|
| 0.093927 | 0.062868 | 0.428778 | 0.154249 | 0.913238 | 0.973241 | 0.988664 |

All 654 images completed; 0.02524% of valid pixels were clipped. Tesla T4, FP32, network input 518 x 686: 10.55 FPS, 94.75 ms/image, peak allocated GPU memory 282.66 MiB. Timing includes preprocessing, transfers, inference and output interpolation, excluding disk I/O and evaluation.

![RGB, GT, aligned prediction and absolute error](results/comparison.png)

The results folder contains per-image metrics, aggregate metrics, test indices, alignment diagnostics, failures and efficiency measurements. Raw predictions and the full result ZIP are excluded from Git history. The source archive is `20261108_133815_2xnge3bg.zip`; running the notebook regenerates a ZIP in Google Drive.

## Sources

- [NYUv2](https://cs.nyu.edu/~fergus/datasets/nyu_depth_v2.html)
- [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2)
- [Small checkpoint](https://huggingface.co/depth-anything/Depth-Anything-V2-Small)
