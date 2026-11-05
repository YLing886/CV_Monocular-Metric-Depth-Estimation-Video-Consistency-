# Middlebury stereo baseline

[Open the notebook](Part1_Middlebury_Stereo.ipynb) to compare OpenCV StereoBM and StereoSGBM on the 15 Middlebury v3 quarter-resolution training pairs. Each pair uses its own left-view ground truth and camera calibration.

## Run in Colab

1. Download MiddEval3-data-Q.zip and MiddEval3-GT0-Q.zip from the [Middlebury benchmark](https://vision.middlebury.edu/stereo/submit3/).
2. Put both archives in MyDrive/dataset, or edit ARCHIVES in the first code cell.
3. Open the notebook in Colab and run all cells. Allow the Drive mount. Outputs go to MyDrive/Project3/results_corrected.

The notebook uses Python, NumPy, pandas, OpenCV, Matplotlib and SciPy. CPU execution is sufficient.

## Results

[Summary](results/metrics_scene_macro.csv) · [Per-scene metrics](results/metrics_per_scene.csv) · [Boundary evaluation](results/boundary_selected.csv)

Across the 15 scenes, applying the left-right check to SGBM reduced mean absolute disparity error on retained predictions from 1.97 to 1.41 quarter-resolution pixels. Coverage of the known ground truth decreased from 76.0% to 63.6%. Each scene has equal weight.

![BM and SGBM results on Adirondack](results/comparison.png)

![Sensitivity of metric depth to one pixel of disparity error](results/sensitivity.png)
