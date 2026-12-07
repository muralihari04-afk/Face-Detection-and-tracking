# Real-Time Face Detection

A lightweight Python project that detects human faces in a live webcam feed using OpenCV and a Haar Cascade classifier. Each detected face is highlighted with a bounding box in real time.

## Features

- Live webcam capture with OpenCV
- Frontal face detection using the pre-trained `haarcascade_frontalface_default.xml` classifier
- Real-time bounding boxes drawn around every detected face
- Simple, readable code (under 20 lines) that is easy to extend
- Press `Esc` to exit cleanly

## How It Works

1. The script opens the default webcam (`cv2.VideoCapture(0)`).
2. Each frame is read and converted to grayscale, which is what Haar cascades operate on.
3. `detectMultiScale` scans the frame at multiple scales and returns the position and size `(x, y, w, h)` of each face.
4. A rectangle is drawn around each face and the frame is displayed in a window.
5. The loop repeats until `Esc` is pressed, then the camera and windows are released.

### Detection Parameters

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `scaleFactor` | 1.3 | How much the image is shrunk at each scale. Smaller values are more accurate but slower. |
| `minNeighbors` | 4 | How many overlapping detections are needed to confirm a face. Higher values reduce false positives. |

## Requirements

- Python 3.8+
- A working webcam
- OpenCV (`opencv-python`; see [Challenges and Solutions](#challenges-and-solutions))

```bash
pip install opencv-python
```

## Installation

```bash
git clone https://github.com/muralihari04-afk/Face-Detection-and-tracking-.git
cd Face-Detection-and-tracking
pip install opencv-python
```

Make sure `haarcascade_frontalface_default.xml` is in the same folder as the script. You can download it from the [OpenCV GitHub repository](https://github.com/opencv/opencv/tree/master/data/haarcascades).

## Usage

```bash
python new_face.py
```

- A window titled **FaceDetection** opens showing your webcam feed.
- Faces are outlined with a bounding box.
- Press **Esc** to quit.

## Project Structure

```
.
├── new_face.py                           # Main detection script
├── haarcascade_frontalface_default.xml   # Pre-trained Haar cascade model
└── README.md
```

## Challenges and Solutions

**1. `CascadeClassifier` availability in newer OpenCV**

- **Problem:** I had read that newer versions of OpenCV (5.x) no longer provide `CascadeClassifier` in the main package, so I was unsure which OpenCV package to install.
- **Cause:** OpenCV 5 moved the classic Haar cascade classifier out of the main modules and into the `opencv_contrib` repository (the `xobjdetect` module).
- **Solution:** I installed only the standard `opencv-python` package (version 5.1.0.95) and did not install `opencv-contrib-python`. The script ran with this setup. If it does not work on your setup, install either `opencv-contrib-python` or an older `opencv-python` (below version 5), but never both, because they share the same `cv2` module.
- **Lesson learned:** Newer library versions can move or remove features, so check the migration notes when code that worked before suddenly breaks.

**2. Empty frame error (`!_src.empty()`)**

- **Problem:** The script crashed at `cv2.cvtColor` with `error: (-215:Assertion failed) !_src.empty()`.
- **Cause:** I had the wrong camera index in `cv2.VideoCapture()`. No camera existed at that index, so `cam.read()` returned no frame and OpenCV tried to convert an empty image. The error appears at `cvtColor`, but the real mistake was earlier in the code.
- **Solution:** I changed the index to `0`, which is my laptop's built-in camera, and the script ran. Adding checks for `cam.isOpened()` and the `ret` value from `cam.read()` is also recommended, so the program exits with a clear message instead of crashing.
- **Lesson learned:** Check the camera index first (`0` is usually the built-in camera; `1` and above are external cameras). A crash at one line is not always caused by that line.

## Limitations

- Works best on **frontal** faces with good lighting; side profiles and heavy occlusion (masks, hands) may be missed.
- Haar cascades can produce occasional false positives on busy backgrounds.
- The current version performs detection on every frame independently. It does not yet assign identities to faces or follow them between frames.

## Future Improvements

- **Face tracking:** link detections across frames using a tracker (e.g. OpenCV's CSRT/KCF trackers or centroid tracking) and give each face a persistent ID
- Replace the Haar cascade with a DNN-based detector (e.g. OpenCV's `FaceDetectorYN` or MediaPipe), which is more robust and is the approach OpenCV recommends for new projects
- Add face counting and an on-screen FPS display
- Save snapshots or log detections with timestamps
- Add error handling for when no camera is found

## Technologies Used

- Python
- OpenCV (`cv2`)
- Haar Cascade classifier

## Author

**Murali Hariharan**
- GitHub: [muralihari04-afk](https://github.com/muralihari04-afk)
- LinkedIn: [Murali Hariharan](https://www.linkedin.com/in/murali-hariharan-01299b257)
