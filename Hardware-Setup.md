# Hardware Setup — Jetson Orin Nano Super 8GB

---

## Quick Reference

| Spec | Value |
|---|---|
| AI Performance | 67 TOPS (Super unlock via JetPack 6.2+) |
| GPU | 1024-core NVIDIA Ampere, 32 Tensor Cores |
| CPU | 6-core Arm Cortex-A78AE v8.2 |
| Memory | 8GB LPDDR5, 102 GB/s bandwidth |
| Storage | microSD + M.2 NVMe slot |
| Power modes | 7W (MaxQ) · 15W · 25W (MaxN — use for sustained AI workloads) |
| OS | Ubuntu 22.04 LTS via JetPack 6.2+ |

> **Critical:** The "Super" performance boost (40 TOPS → 67 TOPS) is a **firmware + JetPack software unlock**. You must flash JetPack 6.2 or later to get the full 67 TOPS. Check with `sudo nvpmodel -q`.

---

## Initial Setup Steps

### 1. Flash JetPack 6.2+

Use NVIDIA SDK Manager on a Ubuntu host PC, or flash a microSD directly via the SD card image (check https://developer.nvidia.com/embedded/jetpack).

Verify after boot:
```bash
# Check JetPack version
cat /etc/nv_tegra_release

# Check AI performance mode (should show MaxN for 67 TOPS)
sudo nvpmodel -q

# Set MaxN mode (full performance)
sudo nvpmodel -m 0
sudo jetson_clocks
```

### 2. Install jtop (System Monitor)

```bash
sudo pip3 install jetson-stats
sudo jtop
```
`jtop` is your best friend — shows GPU/CPU load, temperature, memory, power mode in real time.

### 3. Install ROS2 Humble

```bash
# Add ROS2 apt repository
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
  http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | \
  sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
sudo apt update
sudo apt install ros-humble-desktop python3-argcomplete ros-dev-tools

# Source in .bashrc
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 4. Verify CUDA + TensorRT

```bash
# CUDA
nvcc --version          # Should show 12.x

# Python CUDA check
python3 -c "import torch; print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0))"

# TensorRT
python3 -c "import tensorrt; print(tensorrt.__version__)"
```

### 5. Run First YOLO Inference (Block 1 deliverable)

```bash
pip3 install ultralytics
python3 -c "from ultralytics import YOLO; m = YOLO('yolov8n.pt'); m.export(format='engine'); print('TensorRT engine ready')"
```

---

## Thermal Management

**Active cooling is mandatory for sustained AI workloads** — the Jetson will throttle at ~90°C.

- Fan should spin at full speed during inference workloads: `sudo jetson_clocks` enables this
- For the wheeled rover chassis, ensure the Jetson is not in a sealed enclosure
- Monitor temperature continuously with `jtop`

---

## Storage Recommendation

| Use case | Recommendation |
|---|---|
| OS + ROS2 | 64GB+ microSD (minimum) or boot from NVMe |
| Training datasets | External NVMe via M.2 slot (Samsung 970 EVO or equivalent) |
| Model checkpoints | NVMe or mount a NAS via NFS |

Training on-device is possible but slow — use a desktop GPU for training, export to ONNX/TensorRT, then deploy to Jetson. This is the intended workflow.

---

## References

- [Official JetPack documentation](https://developer.nvidia.com/embedded/jetpack)
- [Jetson Orin Nano Super setup — detailed guide](https://thomasthelliez.com/blog/isaac-ros-on-nvidia-jetson-orin-nano-super/)
- [NVIDIA Jetson Generative AI Lab](https://www.jetson-ai-lab.com/)
- [jtop / jetson-stats](https://github.com/rbonghi/jetson_stats)
