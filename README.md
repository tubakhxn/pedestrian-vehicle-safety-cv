# Smart Crosswalk Safety System

A real-time computer vision application that detects and tracks vehicles and pedestrians at a crosswalk, evaluates their positions against a set of safety zones, and flags unsafe conditions such as a vehicle failing to yield while a pedestrian is crossing.

The system is built on top of the YOLOv8 object detector for detection, the ByteTrack algorithm (via the `supervision` library) for persistent multi-object tracking, and OpenCV for video I/O and rendering. It is intended as a reference implementation for crosswalk and intersection safety monitoring, and can be adapted to fixed traffic cameras, drone footage, or dashcam video.

## About the project

Pedestrian-vehicle collisions at crosswalks are a well-studied problem in traffic safety engineering. This project applies modern object detection and tracking to a simplified version of that problem: given a video feed of an intersection, identify which pedestrians are waiting, which are crossing, which vehicles have stopped for them, and which vehicles have not.

The scene is divided into four zones:

- Crosswalk: the marked area where pedestrians are expected to cross.
- Waiting zone: sidewalk areas adjacent to the crosswalk where pedestrians gather before crossing.
- Near-crosswalk zone: a caution strip immediately before the crosswalk, used to judge vehicle approach behavior.
- Vehicle stop zone: the area a vehicle is expected to stop within when yielding.

Every tracked object is tested against these zones on every frame using point-in-polygon checks. Vehicle speed is estimated from recent track history to classify a vehicle as stopped or moving, and that classification is combined with pedestrian crossing state to determine whether a vehicle is yielding correctly or creating a collision risk.

Background reading:

- Object detection: https://en.wikipedia.org/wiki/Object_detection
- You Only Look Once (YOLO): https://en.wikipedia.org/wiki/You_Only_Look_Once
- Video tracking / multi-object tracking: https://en.wikipedia.org/wiki/Video_tracking
- Convolutional neural network: https://en.wikipedia.org/wiki/Convolutional_neural_network
- Pedestrian detection: https://en.wikipedia.org/wiki/Pedestrian_detection
- Pedestrian crossing: https://en.wikipedia.org/wiki/Pedestrian_crossing
- Intelligent transportation system: https://en.wikipedia.org/wiki/Intelligent_transportation_system
- OpenCV: https://en.wikipedia.org/wiki/OpenCV
- Point in polygon: https://en.wikipedia.org/wiki/Point_in_polygon

## Project structure

```
smart_crosswalk_safety_system/
├── app.py
├── zones.py
├── requirements.txt
└── README.md
```

`zones.py` defines the `Zone` and `ZoneManager` classes used to build, draw, and query the four safety zones described above.

`app.py` contains the application entry point: automatic model download, automatic demo video download, threaded video capture, YOLOv8 inference, ByteTrack tracking, zone evaluation, and the on-screen HUD.

## Requirements

- Python 3.9 or newer
- A webcam is not required; the application operates on video files

Dependencies are listed in `requirements.txt`:

```
ultralytics
opencv-python
supervision
numpy
tqdm
requests
```

## Installation

```bash
git clone https://github.com/tubakhxn/smart-crosswalk-safety-system.git
cd smart-crosswalk-safety-system
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate the virtual environment with `venv\Scripts\activate` instead.

## Usage

```bash
python app.py
```

On first run, the application creates a `models/` directory and downloads the YOLOv8n weights into it. It then prompts for a video file path:

```
Enter a path to a traffic video (or press Enter to use the demo clip):
  Video path >
```

Provide a path to your own video, or press Enter to have a demo clip downloaded automatically into `demo_videos/`. Press Q at any time to close the video window.

Free traffic and crosswalk footage for testing can be obtained from:

- https://www.pexels.com/search/videos/traffic%20intersection/
- https://pixabay.com/videos/search/traffic/
- https://www.pexels.com/search/videos/crosswalk/
- https://pixabay.com/videos/search/road/

## Forking and contributing

To fork this repository on GitHub:

1. Open the repository page and click Fork in the top right corner.
2. Clone your fork locally:
   ```bash
   git clone https://github.com/<your-username>/smart-crosswalk-safety-system.git
   cd smart-crosswalk-safety-system
   ```
3. Create a branch for your changes:
   ```bash
   git checkout -b my-feature
   ```
4. Make your changes, then commit and push:
   ```bash
   git add .
   git commit -m "Description of change"
   git push origin my-feature
   ```
5. Open a pull request from your fork back to the original repository.

Some areas that are natural extensions of this project:

- Replacing the fixed default zone layout in `zones.py` with a calibration step for a specific camera angle.
- Swapping `yolov8n.pt` for a larger YOLOv8 variant for higher accuracy.
- Adding a configuration file for zone coordinates instead of hardcoded percentages.
- Logging violations (vehicles not yielding) to a file or database with timestamps.

## Configuration

Key parameters are defined near the top of `app.py`:

```python
MODEL_NAME = "yolov8n.pt"
MAX_FRAME_WIDTH = 1280
SPEED_STOPPED_THRESHOLD = 1.6
FPS_SMOOTHING_WINDOW = 30
```

## License

MIT License.

## Developer

tubakhxn
GitHub: https://github.com/tubakhxn
Portfolio: https://tubakhan.vercel.app
