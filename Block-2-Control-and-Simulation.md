# Block 2 — Control, Simulation & Industrial Basics

**Period:** February 2027 → July 2027 (6 months)
**Theme:** Real hardware rover. Isaac Sim digital twin. Industrial automation layer. Control theory.

---

## Objective

By the end of Block 2, you can:
- Drive a real Jetson-powered rover autonomously using SLAM and Nav2
- Build and navigate inside an Isaac Sim simulation of a pharma manufacturing floor
- Explain PID control, state-space representation, and design a feedback controller
- Read a PLC ladder diagram and describe industrial protocols (OPC-UA, PROFINET, EtherCAT)
- Run a basic pick-and-place program in FANUC Roboguide or ABB RobotStudio simulation
- Architect a simple digital twin (sensor → MQTT → InfluxDB → Grafana)

---

## Courses & Resources This Block

| Resource | Type | Hours |
|---|---|---|
| Modern Robotics Courses 4–6 | Self-paced | ~30 hrs total |
| Isaac Sim Getting Started + ROS2 bridge | Free DLI | ~5 hrs |
| Brian Douglas Control Systems (YouTube) | Free playlist | ~15 hrs |
| OpenPLC / Siemens TIA Portal PLC trainer | Free tools | ~10 hrs |
| FANUC Roboguide (free eval) or ABB RobotStudio | Vendor sim | ~10 hrs |

---

## Monthly Breakdown

### Feb–Mar 2027 — Rover Autonomy + Isaac Sim

- Add LiDAR or depth camera to physical rover
- Run real-world SLAM in your office/room → save map
- Port Nav2 to run on Jetson with the real rover (autonomous waypoint navigation)
- Isaac Sim: create pharma-floor scene (aisles, shelves, conveyors), import URDF rover, run Nav2 inside sim
- Begin sim-to-real transfer experiments

**Deliverables:**
- `ros2-jetson-rover` — SLAM map of real environment + autonomous Nav2 demo ⭐ *First interview-ready project*
- `isaac-sim-playground` — pharma warehouse scene with rover navigating

### Apr–May 2027 — Industrial Automation Basics

- PLC ladder logic basics via OpenPLC (open-source, free)
- IEC 61131-3 standard — the 5 PLC programming languages overview
- OPC-UA protocol — build an OPC-UA client node on Jetson (use `asyncua` Python library)
- FANUC Roboguide OR ABB RobotStudio — write a basic pick-and-place TP/RAPID program in simulation
- ISO 10218 safety standard — skim the key clauses (Part 1: robot design; Part 2: integration)

**Deliverables:**
- `ros2-jetson-rover` — OPC-UA client node on Jetson reading from OpenPLC simulation
- `isaac-sim-playground` — FANUC-style pick-and-place cell simulated

### Jun–Jul 2027 — Control Theory + Digital Twin

- Brian Douglas control series: transfer functions → PID → state-space → Bode plots → stability
- Design a PID controller in Python, test on a simulated pendulum
- Build the digital twin data pipeline: Isaac Sim (or physical sensor) → MQTT (Mosquitto) → InfluxDB → Grafana dashboard
- Study pharma smart manufacturing digital twin patterns (PAT, MES integration, ISA-88/ISA-95)

**Deliverables:**
- `isaac-sim-playground` — digital twin: real-time telemetry from Isaac Sim to Grafana dashboard

---

## Block 2 Exit Criteria

- [ ] Rover navigating autonomously in real environment (demo video)
- [ ] Isaac Sim pharma-floor scene with ROS2 bridge working
- [ ] OPC-UA client node built and tested
- [ ] At least one FANUC or ABB simulation program written
- [ ] Grafana dashboard showing live robot telemetry
- [ ] Modern Robotics Courses 4–6 complete
- [ ] Block 2 retrospective written and committed
