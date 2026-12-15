# MotionRun

<p align="center">
  <img src="media/motionrun.svg" alt="MotionRun" width="344"/>
</p>

<p align="center"><strong>Move your body. Play browser games.</strong></p>

<p align="center">
  <a href="media/northwestern-cv-award.svg">
    <img src="media/northwestern-cv-award.svg" alt="MotionRun Creative Computer Vision Award from Northwestern" width="180"/>
  </a><br/>
  <small>Creative Computer Vision Award · Northwestern</small>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=FzbV1yiBkpk&t=43s">
    <img src="media/demo.gif" alt="Subway Surfers pose-controlled gameplay demo" width="640"/>
  </a>
</p>

MotionRun is an open-source project exploring a more physical way to play browser games. It uses **MediaPipe Pose Detection** and **OpenCV** to track body movements through a webcam and translate them into in-game controls.

The current demo controls **Subway Surfers** with body movement. The long-term goal is to support more people's favorite browser games and make it easy for the community to contribute new game integrations and movement controls. MotionRun is at an early stage, and broader game support is a future direction.

## The Vision

Make browser games an invitation to move. MotionRun aims to grow from this first pose-controlled game into an open-source project where contributors can bring movement-based play to more games. Contributions and ideas for new games, controls, and improvements are welcome.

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
