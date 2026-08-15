# Block 1 — Foundations

**Period:** August 2026 → January 2027 (6 months)
**Theme:** ROS2 fluency + kinematics backbone + Jetson operational from Week 1

---

## Objective

By the end of Block 1, you can:
- Write, launch, and debug multi-node ROS2 systems in Python and basic C++
- Build a custom robot in URDF, simulate it in Gazebo, add sensors (LiDAR, camera, IMU)
- Run SLAM and Nav2 autonomous navigation on a simulated robot
- Build an LLM-commanded navigation pipeline (GenAI background meets ROS2)
- Explain and implement forward/inverse kinematics from the math up
- Run optimised YOLO inference on the Jetson Orin Nano Super

---

## Courses Running in This Block

| Course | Provider | Start | End | Hrs/week |
|---|---|---|---|---|
| ROS2 Nano Degree | MyEquation | Aug 2026 | Oct 2026 | ~6 |
| ROS, Nav & SLAM — TortoiseBot Batch 47 | RigBetel Labs / Shubham Nandi | Aug 10, 2026 | Sep 28, 2026 | ~4 |
| Modern Robotics (Courses 1–3) | Northwestern / Coursera | Aug 2026 | Nov 2026 | ~3 |
| Getting Started with AI on Jetson (DLI) | NVIDIA | Sep 2026 | Sep 2026 | 8 hrs total |

> **Note on concurrency:** MyEquation teaches ROS2 grammar; Batch 47 immediately applies it to a real robot scenario. They reinforce each other — one teaches the syntax, the other uses it in production sentences.

---

## Week-by-Week Plan

### Month 1 — August 2026

| Week | Theory / Course | Build Task | GitHub Commit |
|---|---|---|---|
| W1 (Aug 3–9) | Linux, Python basics (MyEquation). Flash Jetson JetPack 6.2+ | Set up GitHub meta-repo structure. Verify Jetson with `jtop` | `robotics-transition-journey/` README. `jetson-ai-baseline/` — system spec screenshot |
| W2 (Aug 10–16) | ROS2 workspace, packages, nodes. Batch 47 starts — topics/services | Write custom publisher + subscriber pair | `ros2-foundations/` — first custom node pair with graph diagram |
| W3 (Aug 17–23) | Launch files, TurtleSim. Modern Robotics Ch.1 (C-space, DOF) | Launch file orchestrating 3+ nodes. FK notebook | `ros2-foundations/` launch file. `modern-robotics-notebooks/` — C-space visualiser |
| W4 (Aug 24–30) | Closed-loop position controller (Batch 47). ROS2 CLI deep dive | Working closed-loop sim controller | `ros2-foundations/` — closed-loop position control node |

### Month 2 — September 2026

| Week | Theory / Course | Build Task | GitHub Commit |
|---|---|---|---|
| W5 (Sep 1–6) | URDF basics (MyEquation + Batch 47). Start NVIDIA DLI Jetson AI | Custom diff-drive URDF in RViz2 | `ros2-foundations/` — URDF with RViz2 screenshot |
| W6 (Sep 7–13) | Gazebo plugins, sensors. DLI: image classification on Jetson | URDF spawned in Gazebo with sensor topics. Jetson classification demo | `ros2-foundations/` — Gazebo sensor topics. `jetson-ai-baseline/` — ResNet inference fps |
| W7 (Sep 14–20) | Custom Gazebo world (pharma-floor layout). Jetson YOLO setup | Custom warehouse/pharma Gazebo world. YOLOv8 on Jetson with TensorRT | `ros2-foundations/` — custom world. `jetson-ai-baseline/` — YOLO benchmark table |
| W8 (Sep 21–27) | EKF odometry and sensor fusion (Batch 47). Modern Robotics velocity kinematics | EKF node fusing wheel + IMU odometry | `ros2-foundations/` — EKF node. `modern-robotics-notebooks/` — Jacobian exercises |

### Month 3 — October 2026

| Week | Theory / Course | Build Task | GitHub Commit |
|---|---|---|---|
| W9 (Oct 1–7) | SLAM on simulation — slam_toolbox / cartographer. MR inverse kinematics | SLAM mapping a Gazebo world | `ros2-foundations/` — saved map + SLAM GIF |
| W10 (Oct 8–14) | Nav2 stack — planners, controllers, costmaps | Nav2 navigating the custom Gazebo world autonomously | `ros2-foundations/` — Nav2 demo video |
| W11 (Oct 15–21) | OpenCV perception nodes. Deep learning in ROS2. LLM integration (Batch 47) | Object detection node publishing 3D positions | `ros2-foundations/` — perception pipeline |
| W12 (Oct 22–28) | Batch 47 capstone sessions — LLM-commanded navigation | **LLM-commanded navigation: "go to the red object" → robot autonomously navigates** | `ros2-foundations/` — 🎯 Block 1 capstone demo video + architecture diagram |

### Month 4 — November 2026

| Week | Theory / Course | Build Task | GitHub Commit |
|---|---|---|---|
| W13 (Nov 1–7) | Modern Robotics Course 3: dynamics (Euler-Lagrange). C++ ROS2 node basics | Dynamics simulation: forward dynamics of a 2-link arm in Python | `modern-robotics-notebooks/` — dynamics chapter |
| W14 (Nov 8–14) | Modern Robotics Course 3 continued. ROS2 on Jetson install | ROS2 Humble running on Jetson, camera publishing | `jetson-ai-baseline/` — ROS2 node on Jetson |
| W15 (Nov 15–21) | Isaac Sim getting-started (1.5 hrs free DLI). Plan rover hardware (BOM) | First Isaac Sim scene loaded | `isaac-sim-playground/` — first scene screenshot |
| W16 (Nov 22–28) | Modern Robotics Course 3 complete. Repo clean-up sprint | READMEs updated, architecture diagrams added, demo videos linked | Block 1 retrospective → `docs/block-retrospectives/block-01-retrospective.md` |

### Months 5–6 — December 2026 → January 2027

| Week | Theory / Course | Build Task | GitHub Commit |
|---|---|---|---|
| W17–18 (Dec) | Modern Robotics Course 4: motion planning (RRT, PRM). Order rover parts | Motion planning visualisations (RRT tree growth, PRM roadmap) | `modern-robotics-notebooks/` — planning chapter |
| W19–20 (Jan 1–14) | Modern Robotics Course 4 continued. Rover assembly + first drive | `ros2-jetson-rover` repo initialised — BOM, wiring diagram, assembly photos | `ros2-jetson-rover/` — hardware setup |
| W21–22 (Jan 15–31) | Modern Robotics Course 5: wheeled mobile robots | Rover driving via keyboard teleop. Camera stream publishing | `ros2-jetson-rover/` — teleop demo video |

---

## Block 1 Exit Criteria (Milestone Check)

- [ ] Jetson flashed with JetPack 6.2+, YOLO running at measured fps
- [ ] Custom URDF robot spawned in Gazebo with sensor data publishing
- [ ] SLAM map saved from simulated run
- [ ] Nav2 autonomous navigation working in custom world
- [ ] LLM-commanded navigation demo video recorded
- [ ] Modern Robotics Courses 1–3 complete; can implement FK/IK from scratch
- [ ] Block 1 retrospective written and committed

---

## Key Reference Links for This Block

| Resource | URL |
|---|---|
| Modern Robotics textbook (free PDF) | https://modernrobotics.org |
| ROS2 Documentation (Humble) | https://docs.ros.org/en/humble/ |
| NVIDIA DLI Jetson course | https://learn.nvidia.com |
| Isaac ROS on Jetson Orin Nano Super (setup guide) | https://thomasthelliez.com/blog/isaac-ros-on-nvidia-jetson-orin-nano-super/ |
| RigBetel TortoiseBot GitHub | https://github.com/rigbetellabs/tortoisebot |
| YOLOv8 TensorRT on Jetson | https://docs.ultralytics.com/guides/nvidia-jetson/ |
