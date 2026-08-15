# Block 3 — AI-Robotics Integration

**Period:** August 2027 → January 2028 (6 months)
**Theme:** Your GenAI/MLOps background compounds here. Computer vision at production quality. Real arm. Flagship project.

---

## Objective

By the end of Block 3, you can:
- Run a production-quality 6D pose estimation pipeline on Jetson with TensorRT optimization
- Teleoperate a physical 6-DOF robot arm, collect demonstration data, and train an imitation learning policy
- Deploy a trained manipulation policy on-device on the Jetson (no cloud dependency)
- Demonstrate vision-guided autonomous pick-and-place with the SO-ARM101
- Pass at least one industrial vendor certification (FANUC or ABB)

---

## The Flagship Project: SO-ARM101 + LeRobot on Jetson

The SO-ARM101 is an open-source 6-DOF robot arm (~$200) designed natively for the Hugging Face LeRobot learning framework. The combination of SO-ARM101 + LeRobot + Jetson Orin Nano Super is the most complete, affordable, and architecturally credible "AI-to-physical-action" demonstration stack available in 2026.

### Project Pipeline

```
Teleoperation (leader arm)
        ↓
Demonstration data collection (50–100 episodes)
        ↓
Imitation learning training on desktop GPU (ACT / Diffusion Policy via LeRobot)
        ↓
Policy export → ONNX → TensorRT (Jetson optimisation)
        ↓
On-device inference on Jetson Orin Nano Super
        ↑
Camera (USB/CSI) → YOLOv8 pose estimation → 3D target coordinates
        ↓
Vision-guided autonomous pick-and-place
```

---

## Monthly Breakdown

### Aug–Sep 2027 — Vision Pipeline

- Computer vision: OpenCV fundamentals → YOLOv8 object detection → 6D pose estimation (FoundationPose or BundleSDF)
- TensorRT optimisation: ONNX export → TensorRT engine → benchmark INT8 vs FP16 on Jetson
- Hugging Face Deep RL Course — RL theory grounding
- Order SO-ARM101 kit (Hiwonder / Seeed / ThinkRobotics)

**Deliverables:**
- `jetson-vision-pipeline` ⭐ — real-time object detection + 6D pose estimation on Jetson, TensorRT benchmarks, published as ROS2 topic

### Oct–Nov 2027 — SO-ARM101 Build + Training

- Assemble SO-ARM101 (3–4 hrs, leader + follower arms)
- Calibrate servos via LeRobot calibration script
- First teleoperation — collect 50–100 demonstration episodes
- Train ACT (Action Chunking with Transformers) or Diffusion Policy on desktop GPU
- Deploy policy on Jetson, integrate with vision pipeline
- Iterate: improve success rate, add new object categories

**Deliverables:**
- `so-arm101-lerobot` ⭐ **Flagship** — complete project: assembly → training → Jetson deployment → demo video with architecture diagram

### Dec 2027–Jan 2028 — Vendor Cert + Architecture Documentation

- Complete FANUC Roboguide or ABB certification program
- Write the SO-ARM101 project as a formal architecture document (problem → system design → data pipeline → ML approach → edge deployment → results)
- Block 3 retrospective

---

## Block 3 Exit Criteria

- [ ] `jetson-vision-pipeline` with TensorRT benchmark table
- [ ] SO-ARM101 assembled and calibrated
- [ ] Imitation learning policy trained and deployed on Jetson
- [ ] Vision-guided pick-and-place demo video (autonomous, on-device)
- [ ] Architecture document in `so-arm101-lerobot/docs/`
- [ ] Vendor certification (FANUC or ABB) in progress or complete
- [ ] Block 3 retrospective committed

---

## Key Resources

| Resource | URL |
|---|---|
| LeRobot library | https://github.com/huggingface/lerobot |
| SO-ARM101 (Hiwonder) | https://www.hiwonder.com/products/lerobot-so-101 |
| Isaac Sim sim-to-real SO-101 guide (NVIDIA) | https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/ |
| Hugging Face Deep RL Course | https://huggingface.co/learn/deep-rl-course |
| FoundationPose (6D pose) | https://github.com/NVlabs/FoundationPose |
| YOLOv8 on Jetson | https://docs.ultralytics.com/guides/nvidia-jetson/ |
