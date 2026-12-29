# AI, Computer Vision & Edge AI Plan
**Date:** 2026-12-29  
**Why Edge AI:** Generic AI is crowded; **Physical & Edge AI** (running vision/models on Jetson, Raspberry Pi, and MCUs for robots and drones) is where EEE + AI creates a rare, high-paying niche.

---

## 1. Core AI & Math Foundations
- [ ] **Python Stack:** NumPy, Pandas, Matplotlib, OpenCV.
- [ ] **Math Refresh:** Linear algebra (matrices, transformations), probability, calculus/gradients (already familiar from EEE).
- [ ] **Deep Learning:** **PyTorch** (tensors, autograd, training loops, transfer learning).

---

## 2. Computer Vision for Robotics & UAVs
- [ ] **OpenCV:** Image filtering, thresholding, contour detection, camera calibration, ArUco marker pose estimation.
- [ ] **Object Detection & Tracking:** **YOLOv8 / YOLO11** (custom dataset labeling, training, evaluation), ByteTrack/DeepSORT.
- [ ] **Depth & 3D Vision:** Stereo cameras / RGB-D (RealSense), Optical Flow, Visual Odometry basics.

---

## 3. Edge Deployment & Sensor Fusion
- [ ] **Model Optimization:** Export PyTorch → **ONNX** → **TensorRT** / **OpenVINO** for real-time FPS on edge devices.
- [ ] **Edge Hardware:** **NVIDIA Jetson** (Orin Nano / Xavier), **Raspberry Pi 5** (+ Hailo/Coral), **TinyML** (Edge Impulse / TFLite Micro on ESP32/STM32).
- [ ] **Sensor Fusion:** **Kalman Filter / Extended Kalman Filter (EKF)** combining IMU + GPS + Odometry / Vision.
- [ ] **Modern AI / VLMs:** Using Vision-Language Models / LLM tool-calling for high-level robot task planning (e.g., "inspect the solar panel on the left").

---

## 4. Portfolio Projects (Build & Document on GitHub)
1. [ ] **Project 1 (Vision):** Custom-trained **YOLO** model (e.g., defect/crack detection or drone landing pad detection) exported to **ONNX** with FPS benchmarks.
2. [ ] **Project 2 (Sensor Fusion):** Python/C++ **EKF** fusing noisy IMU + GPS/encoder data with plotted trajectory comparison.
3. [ ] **Project 3 (Edge AI + ROS 2):** ROS 2 node running real-time camera inference + sending velocity commands to a simulated robot/drone.
