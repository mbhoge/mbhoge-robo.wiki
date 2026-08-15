# Block 4 — Specialization & Pharma Capstone

**Period:** February 2028 → July 2028 (6 months)
**Theme:** Narrow to pharma smart manufacturing. Build the capstone that frames everything in business context.

---

## Objective

By the end of Block 4, you can present a complete, pharma-contextualized robotics solution — from sensor to cloud — that any pharma manufacturing or smart-factory team would recognize as a real deliverable, not a student project.

---

## Capstone Project: Pharma Vision Inspection Station

A quality-control inspection station using the SO-ARM101 arm + Jetson + vision pipeline, mimicking a real-world pharma inline inspection use case.

### System Architecture

```
                ┌─────────────────────────────────────────┐
Camera feed ───►│  Jetson Orin Nano Super                 │
                │  - YOLOv8 defect detection (TensorRT)   │
                │  - Classification: accept / reject       │
                │  - ROS2 action server → SO-ARM101        │
                │  - MQTT publisher → telemetry broker     │
                └─────────────┬──────────────┬────────────┘
                              │              │
                    SO-ARM101 ▼              ▼ MQTT broker
                   (pick & remove       InfluxDB time-series
                    defective item)          │
                                            ▼
                                      Grafana dashboard
                                   (live KPIs: throughput,
                                    defect rate, uptime)
```

---

## Monthly Breakdown

### Feb–Mar 2028 — Inspection Station MVP

- Design the inspection station (camera mount, conveyor mock-up, item types)
- Port vision pipeline to classify items as accept/reject
- Wire SO-ARM101 to remove rejected items via ROS2 action
- Set up MQTT → InfluxDB → Grafana telemetry stack
- Document as a pharma use-case architecture (GMP context, cleanroom considerations)

**Deliverables:**
- `pharma-inspection-station` — MVP with detect → classify → actuate → log

### Apr–May 2028 — Hardening + Internal Pilot

- Add OPC-UA interface (simulating MES integration)
- Improve robustness: multi-object types, lighting variation, false-positive handling
- Propose and initiate an internal robotics AI pilot at your pharma organisation
- Write first LinkedIn/blog technical post: "How I built a pharma-grade robot inspection station with a $200 arm and a Jetson"

**Deliverables:**
- `pharma-inspection-station` — production-hardened with OPC-UA + MES mock integration

### Jun–Jul 2028 — Reference Architectures + Visibility

- Write 2–3 architecture reference documents:
  1. "AI + Robotics Integration Patterns for Pharma Manufacturing"
  2. "Edge AI Deployment on Jetson: From Prototype to Production"
  3. "Digital Twin Architecture for Robot Work-Cells"
- Present at internal tech talk or external meetup
- Functional safety study (TÜV-style basics if pursuing cert)

**Deliverables:**
- `pharma-robotics-architecture` — reference architecture docs (Mermaid diagrams, decision trees)
- Block 4 retrospective committed

---

## Block 4 Exit Criteria

- [ ] Pharma inspection station demo video (detect → remove → log → dashboard)
- [ ] OPC-UA integration documented
- [ ] At least one LinkedIn/blog post published
- [ ] `pharma-robotics-architecture` has 2+ reference documents
- [ ] Internal pilot proposed or started
- [ ] Block 4 retrospective committed
