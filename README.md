# Capture the Flag: "Type It, Robot Builds It"

An autonomous ground robot that spells a word typed by the user. It finds the matching letter cubes in the arena, plans a collision-free path to each one, and places them in the correct order in a target area.

Team project by **Firas Hilu, Adam Assi and Jimmy Bittar**, developed at **ICST, the Interdisciplinary Center for Smart Technologies**, Taub Faculty of Computer Science, Technion.

![Project poster](https://github.com/user-attachments/assets/c1fde1a4-9627-4bcd-9c4d-18be69c3ab9f)

## Overview

| | |
| --- | --- |
| **Input** | A word, entered in the desktop control application |
| **Sensing** | OptiTrack motion capture streams the 3D pose of the robot and of every letter cube (NatNet protocol) |
| **Planning** | Visibility-graph A* (default), RRT* or RCS, with Bezier smoothing; other cubes are treated as dynamic obstacles |
| **Control** | Heading-based waypoint steering; motion commands are sent over Wi-Fi to an HTTP server on the ESP32 |
| **Actuation** | 4 DC motors on an L293D driver with independent left/right speed control, a servo for the cube mechanism, a buzzer and LEDs for feedback |

## System architecture

```mermaid
flowchart TB
    UI["pygame control app<br/>(word input, arena setup, manual control)"] -->|starts / stops| MAIN["Mission controller<br/>main.py"]
    OT["OptiTrack cameras"] -->|NatNet stream| MAIN
    MAIN --> BANK["Cube bank<br/>letter → cube ID, live positions"]
    MAIN --> PLAN["Path planner<br/>A* on visibility graph · RRT* · RCS"]
    PLAN --> SMOOTH["Bezier path smoothing"]
    SMOOTH --> CTRL["Waypoint steering<br/>turn-to-target, speed by steering angle"]
    CTRL -->|HTTP GET over Wi-Fi| ESP["ESP32 async web server"]
    ESP --> HW["L293D motor driver · servo · buzzer · LEDs"]
```

### Mission loop (simplified)
1. Convert the word into an ordered list of cubes (`cubeBank.py`, `helper_functions.extract_order`).
2. For each cube: plan a path to it, drive along the smoothed waypoints while correcting heading from the live OptiTrack pose, and pick it up with the servo.
3. Plan from the cube to its slot in the target area. If another cube is blocking the slot, move that cube away first.
4. Release, back off, and continue with the next letter.

## Path-planning benchmark

The repository includes benchmark scripts (`benchmark_*.py`) and their results (`*_benchmark_results.csv`): 100 random start/goal queries per planner on the arena map.

| Planner | Success | Median planning time | Median path length |
| --- | --- | --- | --- |
| A* on visibility graph | 100 / 100 | 0.43 s | 2.64 m |
| RRT* | 97 / 100 | 0.43 s | 3.15 m |
| RCS (resolution-complete search) | 98 / 100 | 12.0 s | 3.99 m |

Each planner was run on its own random queries, so the numbers indicate trends rather than a paired comparison. Based on these results, A* on a visibility graph is the default (`PlannerConfig.ALGORITHM` in `PARAMETERS.py`).

## Repository structure

| Path | Contents |
| --- | --- |
| `main.py` | Mission controller: OptiTrack callbacks, planning, steering, pick and place |
| `game/` | pygame desktop application: menu, word bank, arena/obstacle configuration, robot settings, manual control, live map preview |
| `path_algorithms/` | A*, visibility graph, RRT*, RCS, map environment, Bezier smoothing, planner tests (`algo_testing_adam/`) |
| `robotCommands.py` | HTTP client for the robot's endpoints (`/go`, `/back`, `/steer`, `/servo`, `/slider`, …) |
| `ESP32/` | Robot firmware (Arduino/ESP32): async web server, motor control, servo, LEDs, buzzer |
| `our_code/` | Earlier iterations, including the first Streamlit-based interface and motor-driver code |
| `Unit Tests/` | Hardware unit tests for individual components |
| `PARAMETERS.py` | All tunable settings: network, OptiTrack rigid-body IDs, planner, arena |
| `Documentation/`, `assests/` | Wiring diagram, poster, 3D-printed parts (`.stl`) |

The main user interface is the **pygame** application in `game/`. A Streamlit prototype (`our_code/my_app.py`) was used early in the project and is kept for reference.

## Hardware

- ESP32 (CH9102) on a car-platform PCB
- L293D motor driver, 4 DC motors
- Micro servo, active buzzer, LEDs
- 9 V / 12 V battery with an LM2596 DC-DC buck converter
- OptiTrack reflective markers on the robot and on each cube

On this platform the driver's ENA and ENB pins are tied together. To control left and right speed independently, the firmware drives the motor pins directly with its own PWM logic instead of using a motor library.

<img width="583" alt="Connection diagram" src="https://github.com/user-attachments/assets/9f422e02-cc05-414c-bb46-fe26ac5644c6" />

## Running the project

Requirements: the OptiTrack system (Motive) streaming over NatNet on the same network, the robot powered on and connected to the project Wi-Fi network, and Python 3 with `numpy`, `matplotlib`, `pygame` and `requests`.

1. **Firmware:** flash `ESP32/add_LEDS_tosteering_robot/add_LEDS_tosteering_robot.ino` with the Arduino IDE (ESP32 core 2.0.17; libraries: AsyncTCP 3.3.2, ESPAsyncWebServer 3.6.0, ESP32Servo 3.0.6). Set your own Wi-Fi network name and password in the sketch before flashing.
2. **Configuration:** set the OptiTrack server address, the robot's IP and the rigid-body IDs in `PARAMETERS.py`.
3. **Run:**
   ```bash
   cd game && python app.py   # control application (starts the mission controller)
   # or, without the UI, from the repository root:
   python main.py
   ```

## Team

**Firas Hilu · Adam Assi · Jimmy Bittar**

The robot, its software and its hardware were designed and built together by the team.

ICST – The Interdisciplinary Center for Smart Technologies, Taub Faculty of Computer Science, Technion: https://icst.cs.technion.ac.il/
