# AR4 Palletizing Robot — 6-Axis Arm on a 7th Linear Axis

![ROS 2](https://img.shields.io/badge/ROS_2-Jazzy-22314E?logo=ros)
![Gazebo](https://img.shields.io/badge/Gazebo-Simulation-orange)
![MoveIt 2](https://img.shields.io/badge/MoveIt_2-Motion_Planning-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Classical_Vision-green?logo=opencv)
![Status](https://img.shields.io/badge/Status-Simulation_%2F_In_Progress-yellow)

A graduation-project palletizing robot: a **6-axis robot arm mounted on a 7th
linear track axis**, designed to pick very small boxes from a conveyor and
stack them on a pallet. The extra linear axis lets the whole arm travel along
the pallet row instead of being fixed to one spot.

![Robot arm on its linear track — SolidWorks CAD](images/robot-on-linear-track.png)

*The robot in CAD: six rotary axes on a linear track frame. More views in
[`images/`](images/), and a design walkthrough video in
[`video/cad-design.mp4`](video/cad-design.mp4).*

| Top view | URDF mesh validation |
|---|---|
| ![Top view](images/robot-top-view.png) | ![URDF mesh validation](images/urdf-mesh-validation.png) |

## Highlights

- **6 rotary axes + 1 linear axis** — the prismatic track joint (`joint_7`,
  0.45 m travel measured from SolidWorks) is part of the robot model, the
  MoveIt planning group, and the controllers — not an afterthought.
- **Classical computer vision** — a fixed camera locates each box with
  OpenCV (thresholding, contours, ArUco). No deep learning: the boxes are
  known, uniform, and uncluttered, so classical CV is the right tool.
- **3-Claw servo gripper (SG90)** — three self-centering jaws. No pneumatics.
- **Full ROS 2 stack** — URDF/Xacro description, RViz, Gazebo world with
  conveyor + pallet + boxes, MoveIt 2 motion planning, and `ros2_control`
  with a Joint Trajectory Controller.
- **Measured, not guessed** — link lengths, masses, and mesh origins were
  calibrated from the SolidWorks assembly (93 parts) into the URDF.

## How it works

```text
Conveyor ──► Fixed camera ──► OpenCV box detection (pose)
                                    │
                                    ▼
                        Palletizing state machine
                        (pick ─► travel on track ─► place)
                                    │
                                    ▼
              MoveIt 2 planning (arm + joint_7) ─► ros2_control
                                    │
                                    ▼
                        Gazebo simulation / hardware (later)
```

1. A small box arrives on the conveyor and stops at the pick point.
2. The overhead camera detects it; OpenCV returns its position and orientation.
3. The state machine plans a pick with MoveIt 2, closes the 3-Claw gripper,
   slides along the linear track to the pallet column, and places the box.
4. Repeat until the pallet pattern layer is complete.

## Repository structure

```text
ar4-palletizing-robot/
├── images/                  # CAD renders and validation screenshots
├── video/                   # CAD design walkthrough
├── docs/                    # Architecture, setup, URDF, MoveIt, vision guides
└── src/
    ├── ar4_description/     # URDF/Xacro model + RViz launch
    ├── ar4_gazebo/          # Gazebo world: track, conveyor, pallet, boxes, camera
    ├── ar4_moveit_config/   # MoveIt 2: SRDF, kinematics, OMPL planning
    ├── ar4_control/         # ros2_control controllers (mock hardware first)
    ├── ar4_palletizing/     # Vision node + palletizing state machine + demo
    └── ar4_bringup/         # Top-level launch files
```

## Run the simulation

Requirements: **Ubuntu 24.04 + ROS 2 Jazzy**.

```bash
git clone https://github.com/AhmedAtefErfan/ar4-palletizing-robot.git ~/ar4_ws
cd ~/ar4_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build
source install/setup.bash

# View the robot in RViz
ros2 launch ar4_description view_robot.launch.py

# Gazebo world with conveyor, pallet and boxes
ros2 launch ar4_gazebo palletizing_world.launch.py

# MoveIt 2 planning (separate terminal)
ros2 launch ar4_moveit_config move_group.launch.py
ros2 launch ar4_moveit_config moveit_rviz.launch.py

# Palletizing demo: vision + state machine
ros2 launch ar4_palletizing palletizing_demo.launch.py
```

See [`docs/setup.md`](docs/setup.md) for the full setup guide.

## Project status — honest version

This is a **simulation-first graduation project, still in progress**. The
ROS 2 packages, URDF, Gazebo world, MoveIt config, controllers, and vision
node are in this repository and the workspace builds with `colcon`. The
physical robot is **not finished yet** — no hardware results are claimed.

Known open items:

- [ ] Final box dimensions/weight and pallet pattern (rows × layers)
- [ ] Gripper jaw angles and SG90 wiring on real hardware
- [ ] Power supply sizing for arm + track motor
- [ ] Emergency stop and track limit switches
- [ ] Conveyor stop sensor at the pick point
- [ ] Gazebo vibration tuning and joint drift observed in simulation
- [ ] Hardware interface (Teensy 4.1) once the mechanics are built

## Documentation

| Guide | Contents |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | System overview and package map |
| [`docs/setup.md`](docs/setup.md) | Install, build, and run |
| [`docs/urdf-guide.md`](docs/urdf-guide.md) | URDF structure and SolidWorks mesh export |
| [`docs/urdf-measured-values.md`](docs/urdf-measured-values.md) | Measured link lengths, masses, track travel |
| [`docs/moveit-guide.md`](docs/moveit-guide.md) | Planning groups, including `joint_7` |
| [`docs/vision-guide.md`](docs/vision-guide.md) | Classical OpenCV box detection |
| [`docs/hardware-checklist.md`](docs/hardware-checklist.md) | Hardware TODO list |

## Author

**Ahmed Atef Erfan Ibrahim** — Mechatronics Engineering, Benha University,
Faculty of Engineering at Shoubra.

- GitHub: [@AhmedAtefErfan](https://github.com/AhmedAtefErfan)
- Related project: [4-DoF SCARA robot arm](https://github.com/AhmedAtefErfan/scara-robot-arm)
  (SolidWorks → Simscape → Simulink PID → ROS 2)
