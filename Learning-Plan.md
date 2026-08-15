# Learning Plan — Full 2-Year Structured Overview

**Period:** August 2026 → December 2028
**Path:** AI/Data-for-Robotics Solution Architect
**Platform:** NVIDIA Jetson Orin Nano Super 8GB (central to every project)

---

## Strategic Framing

### What Transfers from 20 Years of Data/AI Work

| Existing Skill | Maps to in Robotics |
|---|---|
| MLOps / LLMOps | Edge AI deployment (TensorRT), model monitoring on-device, retraining pipelines for perception |
| Real-time data pipelines | Sensor/IoT ingestion, digital twin data layers, MES integration |
| RAG / GenAI | LLM-commanded robot navigation, knowledge-grounded diagnostics |
| Data lake / cloud DW architecture | Robotics telemetry, historian, OT/IT integration patterns |
| Enterprise solution architecture | Leading robotics/automation programs, cross-functional stakeholder alignment |

### What Is Genuinely New (What This Plan Builds)

- Rigid-body kinematics and robot dynamics
- ROS2 and robot middleware architecture
- Vendor-specific industrial programming (FANUC, ABB)
- PLC basics and industrial protocols (OPC-UA, PROFINET, EtherCAT)
- Computer vision for robotics (detection, pose estimation, SLAM)
- Robot learning (imitation learning, reinforcement learning with LeRobot / Isaac Lab)
- Physical safety standards (ISO 10218, ISO/TS 15066)
- Simulation and digital twin tooling (Gazebo, Isaac Sim)

---

## The Five Blocks

```
Block 1          Block 2          Block 3          Block 4          Block 5
Aug–Jan '27      Feb–Jul '27      Aug–Jan '28      Feb–Jul '28      Aug–Dec '28
Foundations      Control+Sim      AI-Robotics      Specialise       Transition
                                  Integration      + Capstone       Execute
```

---

## Course Sequence

| Block | Course | Provider | Type | Cost |
|---|---|---|---|---|
| 1 | ROS2 Nano Degree | MyEquation | Cohort (12 wks) | Paid |
| 1 | ROS, Navigation & SLAM with TortoiseBot — Batch 47 | RigBetel Labs / Shubham Nandi | Live cohort (7 wks) | ~$250 |
| 1–2 | Modern Robotics Specialisation (6 courses) | Northwestern / Coursera | Self-paced | Free to audit |
| 1 | Getting Started with AI on Jetson | NVIDIA DLI | Self-paced | Free |
| 2 | Isaac Sim: Getting Started | NVIDIA DLI | Self-paced | Free |
| 2 | Control System Lectures | Brian Douglas (YouTube) | Self-paced | Free |
| 2 | PLC / IEC 61131-3 basics | OpenPLC / Siemens TIA Portal | Self-paced | Free |
| 3 | Deep RL Course | Hugging Face | Self-paced | Free |
| 3 | LeRobot library (SO-ARM101) | Hugging Face | Hands-on | Free (library) |
| 3 | FANUC or ABB Certification | FANUC / ABB | Virtual/hybrid | Paid |

---

## GitHub Deliverables by Block

| Block | Repo | Core Deliverable |
|---|---|---|
| 1 | `jetson-ai-baseline` | Benchmarked Jetson, YOLO running at inference fps |
| 1 | `ros2-foundations` | Nav2 + SLAM + LLM-commanded navigation |
| 1–2 | `modern-robotics-notebooks` | FK/IK solvers, dynamics simulation, motion planning |
| 2 | `ros2-jetson-rover` | Autonomous rover — SLAM, Nav2, real hardware |
| 2 | `isaac-sim-playground` | Pharma-floor digital twin with MQTT telemetry |
| 3 | `jetson-vision-pipeline` | 6D pose estimation, TensorRT-optimised |
| 3 | `so-arm101-lerobot` | ⭐ Flagship — Vision-guided manipulation, deployed on Jetson |
| 4 | `pharma-inspection-station` | ⭐ Capstone — Full pharma inspection loop |
| 4–5 | `pharma-robotics-architecture` | Reference architecture documents |

---

## Weekly Time Budget

| Day | Activity | Hours |
|---|---|---|
| Mon–Fri (evenings) | Course material, theory reading | 1.5–2 hrs/day |
| Sat | Hands-on build / hardware | 3–4 hrs |
| Sun | Documentation, GitHub commits, retrospective | 2–3 hrs |
| **Total** | | **~14–16 hrs/week** |

---

## Detailed Block Pages

- [Block 1 — Foundations](Block-1-Foundations)
- [Block 2 — Control & Simulation](Block-2-Control-and-Simulation)
- [Block 3 — AI-Robotics Integration](Block-3-AI-Robotics-Integration)
- [Block 4 — Specialization & Capstone](Block-4-Specialization-and-Capstone)
- [Block 5 — Transition](Block-5-Transition)
