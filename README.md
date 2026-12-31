# Autonomous Multidrone Cinematography

A Python prototype for coordinating multiple DJI Tello drones while recording and tracking a subject. The application provides a Pygame-based map interface for drawing each drone's route, subject location and real-time flight status, then combines path planning, YOLO person detection and collision avoidance during flight.

![Example planned path](images/pathPlanned2.png)

## Features

- Interactive Pygame map for defining a route for each drone
- Subject placement and person tracking using YOLOv3-Tiny
- Automatic per-drone camera streams
- Basic collision detection and height assignment
- Battery, height, horizontal speed and yaw display
- Linux, macOS and Windows Wi-Fi adapter binding helpers

## Hardware

- One or more DJI Ryze/Tello drones
- A separate Wi-Fi adapter for each drone
- A computer with Wi-Fi and Python
- Enough open space for takeoff and testing

> [!WARNING]
> This software sends real flight commands. Test only in an open, obstruction-free area with the required safety precautions. The onboard battery and connection checks are safeguards, not substitutes for operator supervision.

## How It Works

1. The program asks for the IP address of each Wi-Fi adapter.
2. It asks for the SSID/name of each Tello network.
3. The Pygame interface lets the operator draw a path for every drone.
4. The operator marks the subject on the map.
5. Once connection and battery checks pass, the drones take off and follow their planned routes.
6. YOLO detects the subject in each camera feed and adjusts each drone's yaw to keep the subject centered.

Each drone's path is saved under `images/pathPlanned_<drone-index>.png`.

## Requirements

- Python 3.10 or newer
- Pygame
- OpenCV
- NumPy
- FFmpeg Python bindings
- DJI Tello firmware and network access
- FFmpeg installed on the system
- Administrative/root access may be required to configure Wi-Fi adapters and routes

Install the Python dependencies:

```bash
python -m pip install pygame opencv-python numpy ffmpeg-python
```

On macOS or Linux, install FFmpeg with your system package manager. For example:

```bash
# Ubuntu/Debian
sudo apt install ffmpeg

# macOS with Homebrew
brew install ffmpeg
```

## Project Files

- `main.py` - interactive application entry point and multi-drone flight loop
- `map.py` - Pygame route drawing and map coordinate calculations
- `mapBackground.py` - map background image handling
- `wifi_bind.py` - Wi-Fi network and route configuration
- `helper_algorithms/customtello.py` - Tello UDP commands and video handling
- `helper_algorithms/subject_tracking.py` - YOLO person detection and yaw correction
- `helper_algorithms/collision_avoidance.py` - basic drone collision/height logic
- `helper_algorithms/drone_movement_recalculation.py` - path movement calculations
- `helper_algorithms/PyGame_Interface.py` - additional Pygame interface helpers
- `localizeIRT.py` - map localization and visualization helper
- `yolo_model/` - YOLOv3-Tiny configuration, weights and COCO class names

## Setup

1. Clone the repository and enter the project directory.

   ```bash
   git clone https://github.com/ryanbai2008/autonomous-multidrone-cinematography.git
   cd autonomous-multidrone-cinematography
   ```

2. Install the required Python and system packages.

3. Connect one Wi-Fi adapter to one Tello drone at a time. Tello drones normally expose the SSID of their own network.

4. Run the application from the repository root:

   ```bash
   python main.py
   ```

5. Enter the local IP address of each adapter when prompted, followed by the matching Tello network name. Enter `done` when finished adding adapters and drones.

6. Enter a map scale in centimeters per pixel, or enter `N/A` to use the default.

7. Draw the path for each drone by selecting two points on the map.

8. Mark the subject location and wait for the safety and connection checks.

## Controls

- **Left click** - add route points or place the subject
- **Window close** - stop the flight loop
- **Q** - stop the flight loop while camera windows are active

## Notes and Limitations

- The Tello network is expected at `192.168.10.1`.
- Adapter binding is OS-dependent and may require elevated privileges.
- The Wi-Fi and static-IP setup is intended for a multi-adapter Linux/Windows environment.
- The collision system is an experimental avoidance aid, not a certified collision-prevention system.
- The subject tracker identifies the COCO `person` class only.
- The project has no automated test suite or package manifest.
