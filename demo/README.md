# Depth-Aware Background Blur Demo

[Executed Colab notebook](Depth_Aware_Blur_Demo.ipynb) · [Application video](results/application/depth_aware_blur_demo.mp4) · [Configuration](results/demo_config.json) · [Diagnostics](results/application/application_diagnostics.csv)

## Application

Use metric depth to keep nearby content clear and progressively blur more distant regions. Compare the original UniDepthV2 prediction, scale-only calibration, scale-and-bias calibration, and a GT-depth reference with identical rendering parameters. This application complements [Part 3](../part3/README.md); it does not replace its quantitative evaluation.

Three examples (NYUv2 indices **487, 1401, 1403**, zero-based) are the first three images in the fixed Part 3 validation partition. They were selected before inspecting application outputs, not chosen as test-set successes. These are illustrative development examples, not representative coverage of all scene types.

## Fixed rendering protocol

- Keep pixels at or below **2 m** clear; apply full Gaussian blur at or beyond **3 m**.
- Use `t=clip((D-2)/(3-2),0,1)`, `alpha=t*t*(3-2*t)`, and `(1-alpha)*RGB + alpha*GaussianBlur(RGB)`.
- Gaussian sigma is **12 pixels**, applied at native 640 × 480 resolution.
- Use the same thresholds and blur settings for every method; no per-method normalization or visual tuning.
- Scale-only: `clip(0.94*D,0.001,10)`.
- Scale and bias: `clip(0.9682846822*D-0.0567797480,0.001,10)`.
- GT-invalid pixels retain the original RGB for all methods. GT is available for this dataset demonstration; it is not supplied to the depth model or used to refit calibration.

Parameters are frozen from Part 3. GT reference rendering uses the same approximate compositor; it is not an oracle segmentation or a physically exact depth-of-field rendering.

## Visual outputs

Each five-column panel shows RGB, original-depth blur, scale-only blur, scale-and-bias blur, and GT reference. Separate depth panels share a 0–10 m color range.

![Development example 487](results/application/0487_application_comparison.png)
![Development example 1401](results/application/1401_application_comparison.png)
![Development example 1403](results/application/1403_application_comparison.png)

[Depth example 487](results/application/0487_depth_comparison.png) · [Depth example 1401](results/application/1401_depth_comparison.png) · [Depth example 1403](results/application/1403_depth_comparison.png)

The application video holds each case for five seconds: **15 s, 360 frames, 24 FPS, 1600 × 320**. It is a montage of static-image application outputs, not a temporal-depth experiment. Native-resolution panels are provided for detailed inspection.

## Observations and limitations

Diagnostics use the fixed course crop and GT-valid mask. Blur-weight MAE measures disagreement with GT-derived blending weights under this particular transfer function; it is an application-specific proxy, not a standard benchmark or perceptual-quality score.

| Example | Original blur-weight MAE ↓ | Scale only ↓ | Scale and bias ↓ |
|---:|---:|---:|---:|
| 487 | 0.125789 | 0.070342 | 0.066001 |
| 1401 | 0.062805 | 0.038607 | 0.039087 |
| 1403 | 0.042523 | 0.055827 | 0.049692 |

Calibration improves this proxy for 487 and 1401 relative to original but worsens 1403. Adding bias is not uniformly better than scale only either. Avoid a universal visual-improvement claim. Small changes in depth can change blur assignment near the fixed distance transition, while global calibration cannot repair local geometry or boundaries. Full-image Gaussian blur followed by compositing can leak foreground/background colors and produce halos. GT-driven renders share the compositor's limitations.

## Required video and submission package

The existing [RGB / DA-V2 / VDA rollercoaster comparison](../part2/rollercoaster_video/results/rgb_dav2_vda_comparison.mp4) provides the required RGB/depth video. The source submission archive contains the identical 70-frame, 24 FPS comparison (1920 × 360). The project records instructor clarification permitting all 70 supplied frames; preserve that clarification with the report where needed.

`depth_results.zip` is retained as the final submission attachment and is **not uploaded here**. It includes both the rollercoaster comparison and application outputs. Raw `.npy` arrays and redundant individual PNG renders are also omitted from Git; the notebook regenerates them and the ZIP retains them. Screen recording can be made by the presenters; the rendered application video is already included.

## Reproduce

Open the notebook in a fresh Colab T4 GPU session and run sequentially, authorizing Drive. Dependencies, NYUv2 downloads and official split checks are included. Code revision `8d8cfe4c7ee15297099983607febf0d4f32eb3d6`, weight revision `038c238f06c87b6c2f5b3749fd51fbf442b1f218`, RGB-only official infer preprocessing and 490 × 644 encoder input match Part 3. Compatible versioned Drive predictions are reused; otherwise the model infers the examples.

The final cell finds the existing Part 2 comparison in Drive or prompts for its rendered MP4, then exports the complete `depth_results.zip`. Save the executed notebook separately. See [environment](results/environment.txt) and [provenance](provenance.json) for the supplied run and source hashes.

## Project status

Parts 1–3 and the application outputs are complete. The final report, any separately required presentation recording, public-repository access and final course submission still require completion/verification.

## References

[UniDepth](https://github.com/lpiccinelli-eth/UniDepth) · [UniDepthV2 ViT-S weights](https://huggingface.co/lpiccinelli/unidepth-v2-vits14) · [NYUv2](https://cs.nyu.edu/~fergus/datasets/nyu_depth_v2.html)
