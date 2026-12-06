# Motion Detection

**Andy Lopez and Eliseo Marinez**  
Computer Vision — CSCI 3240U

This project uses classical computer vision to detect motion in recorded videos and live webcam feeds. Two notebooks implement the detectors, and a third benchmarks them on the same recorded clips.

## Implementations

| Notebook | Method | Results |
|---|---|---|
| [Motion_Detection_Baseline.ipynb](Motion_Detection_Baseline.ipynb) | Consecutive frame differences | Bounding boxes, a binary motion mask, and heatmaps for recorded clips |
| [Motion_Detection_Optical_Flow.ipynb](Motion_Detection_Optical_Flow.ipynb) | Pyramidal Lucas–Kanade optical flow | Motion arrows and a separate movement view |
| [Motion_Detection_Comparison.ipynb](Motion_Detection_Comparison.ipynb) | Both methods on the same frame pairs | Processing speed, flagged frame counts, and detection scores when labels are supplied |

### Frame-Difference Baseline

Frames are converted to grayscale and smoothed with a Gaussian filter. Absolute differences between consecutive frames are thresholded to identify changes. Morphological opening and closing clean the mask, and contours above a minimum area receive bounding boxes.

### Optical Flow

Motion is estimated using a NumPy implementation of Lucas–Kanade. Gaussian pyramids allow displacement estimates to be calculated at coarse resolutions and refined at finer resolutions.

The implementation uses image gradients, bilinear interpolation, least squares, and structure-tensor eigenvalues to estimate movement and reject unreliable patches.

## Requirements

- Python 3
- Jupyter Notebook or VS Code with a Python kernel
- OpenCV
- NumPy
- Matplotlib
- pandas for the comparison notebook
- Git LFS for the video files

Install the Python packages.

```bash
pip install opencv-python numpy matplotlib pandas
```

After installing Git LFS, run these commands from the project folder to download the input and output videos.

```bash
git lfs install --local
git lfs pull
```

## Running the Notebooks

### Recorded Video

Run sections **1–4** in the baseline or optical flow notebook to process the MP4s in `VIDEOS/`. To run specific clips, edit `video_paths` in the setup cell.

Each clip saves its own `<clip>_motion.avi` under `motion_outputs/baseline/` or `motion_outputs/optical_flow/`. Rerunning the recorded-video section replaces the corresponding AVI files.

Section **4** of the baseline notebook displays a motion heatmap below each clip's preview. It overlays the first frame and shows the percentage of consecutive frame pairs where each pixel appeared in the cleaned motion mask. Read the color bar for each clip.

The optical-flow notebook uses more sensitive recorded settings for `BusyHighway.mp4` and `Leaves.mp4` and draws their arrows at five times the measured displacement.

### Comparing the Methods

Run sections **1–5** of the comparison notebook to compare processing FPS, median time per frame pair, and how many pairs each method flags as motion. The default uses up to 180 frames per clip. Set `MAX_FRAMES` to `None` to process whole clips. To calculate detection scores, supply verified `motion` and `still` frame ranges in the setup cell.

### Live Webcam

Run the notebooks locally with camera access enabled.

- **Baseline:** run sections **1 and 2**, then **section 6**.
- **Optical flow:** run sections **1–3**, then **section 5**.

Both implementations open two display windows. Press **Q** while either window is focused, or close either window, to stop.

## Parameters

The baseline exposes a brightness-change threshold and minimum contour area.

The optical-flow notebook exposes pyramid depth, patch size, point spacing, iteration count, reliability thresholds, and a minimum displacement for displaying movement.

## Limitations

Keep the camera stationary. Camera movement, shadows, and lighting changes can affect both methods.

Optical flow can struggle with low-texture regions, occlusion, and fast movement. Its NumPy implementation has a lower frame rate than the baseline. Black regions in its movement view indicate no displayed estimate, not necessarily an absence of motion.

Frame counts and moving-point counts describe detections; they do not measure accuracy or count objects.
