# Frame-wise monocular depth

Three Colab experiments use Depth Anything V2 Small to predict relative inverse depth independently in every frame. Run the corresponding notebook with a GPU runtime and upload the original clip when prompted. Each run exports a ZIP with float32 predictions and evaluation artifacts.

| Experiment | Executed notebook | Results |
|---|---|---|
| Static-camera flicker | [Still](Part1_Still_Flicker.ipynb) | [422 frames](results/still/) |
| Moving-camera scale variation | [Corridor](Part1_Move1_Scale_Drift.ipynb) | [534 frames](results/move1/) |
| Occlusion and reappearance | [Courtyard](Part1_Move2_Occlusion.ipynb) | [606 frames](results/move2/) |

The [summary table](results/summary.csv) reports aligned temporal MAE in model units and the fraction of pixels retained by the optical-flow check. Camera motion can change physical depth, so the median absolute log ratio is a proxy for scale drift. Each clip uses a fixed color range throughout playback. Per-pair metrics, configuration, figures and RGB/depth videos are available in each results folder.

![Courtyard occlusion sequence](results/move2/occlusion_sequence.png)

[Model and weights](https://huggingface.co/depth-anything/Depth-Anything-V2-Small-hf)
