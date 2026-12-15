<h1 align="center"><img src="media/motionrun-logo.svg" alt="MotionRun" width="560"/></h1>

<p align="center">
  <a href="media/northwestern-cv-award.svg">
    <img src="media/northwestern-cv-award.svg" alt="Creative Computer Vision Award from Northwestern" width="180"/>
  </a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=FzbV1yiBkpk&t=43s">
    <img src="media/demo.gif" alt="Subway Surfers pose-controlled gameplay demo" width="900"/>
  </a>
</p>

MotionRun is an open-source project that turns webcam-tracked body movement into browser-game controls. The current demo works with **Subway Surfers**; the goal is to bring movement-based play to more favorite browser games through community contributions.

## How It Works

Your webcam captures your body pose in real-time, and the application maps physical movements to keyboard inputs:

| Movement            | Game Action         |
| ------------------- | ------------------- |
| Move body **left**  | Swipe Left          |
| Move body **right** | Swipe Right         |
| **Jump**            | Swipe Up            |
| **Crouch**          | Swipe Down          |
| **Join both hands** | Start / Resume Game |

### Pose Detection Pipeline

1. **Pose Estimation** — MediaPipe detects 33 body landmarks in each frame
2. **Horizontal Position** — Shoulder landmarks determine if the player is left, center, or right
3. **Vertical Posture** — Shoulder Y-coordinates are compared against a calibrated midpoint to detect jumping, crouching, or standing
4. **Hand Status** — Euclidean distance between wrists determines if hands are joined (used to start/resume the game)
5. **Keyboard Simulation** — `pyautogui` sends the corresponding key presses to the game

## Requirements

- Python 3.11+
- Webcam

## Installation

```bash
# Clone the repository
git clone https://github.com/DevAmbani/SubwaySurfersCV.git
cd SubwaySurfersCV

# Create a virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install opencv-python mediapipe pyautogui matplotlib
```

## Usage

1. Open the Jupyter Notebook:
   ```bash
   jupyter notebook "Playing Subway Surfers Game using Pose Detection.ipynb"
   ```
2. Run all cells up to the **"Building the Final Application"** section
3. Open Subway Surfers in a browser (e.g. [poki.com](https://poki.com/en/g/subway-surfers))
4. **Join both hands** in front of the camera to start the game
5. Move your body left/right, jump, or crouch to control the character
6. Press `Esc` to quit

## Tech Stack

- **[MediaPipe](https://mediapipe.dev/)** — Real-time pose estimation
- **[OpenCV](https://opencv.org/)** — Video capture and frame processing
- **[PyAutoGUI](https://pyautogui.readthedocs.io/)** — Keyboard/mouse automation
- **[Matplotlib](https://matplotlib.org/)** — Visualization of pose landmarks

## License

This project is open source and available under the [MIT License](LICENSE).
