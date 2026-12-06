# Motion Detection

**Andy Lopez and Eliseo Marinez**  
Computer Vision — CSCI 3240U

Two Python notebooks for detecting motion in recorded videos and live webcam feeds using classical computer vision. No machine learning is used.

## Implementations

| Notebook | Method | Display |
|---|---|---|
| `Motion_Detection_Baseline.ipynb` | Consecutive frame differences | Bounding boxes and a binary motion mask |
| `Motion_Detection_Optical_Flow.ipynb` | Pyramidal Lucas–Kanade optical flow | Motion arrows and a separate movement view |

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

Install the packages:

```bash
pip install opencv-python numpy matplotlib
```

## Running the Notebooks

### Recorded Video

Run sections **1-4** in either notebook to process the MP4s in `VIDEOS/`. To run specific clips, edit `video_paths` in the setup cell.

Each clip saves its own `<clip>_motion.avi` under `motion_outputs/baseline/` or `motion_outputs/optical_flow/`.

The optical-flow notebook uses more sensitive recorded settings for `BusyHighway.mp4` and `Leaves.mp4` and draws their arrows at five times the measured displacement.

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