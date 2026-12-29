# UAV & Drone Engineering Plan
**Date:** 2026-12-29  
**Why UAV for EEE:** Combines power electronics, RF/telemetry, embedded flight control, control theory, and autonomous AI — high global demand in defense, agriculture, inspection, mapping, and delivery.

---

## 1. Core Hardware & EEE Knowledge
- [ ] **Propulsion & Power:** BLDC motors, KV ratings, ESCs (BLHeli / AM32), LiPo/Li-Ion battery sizing, BECs, Power Distribution Boards (PDB).
- [ ] **Flight Controllers (FC):** STM32-based FCs (Pixhawk / CubePilot / Holybro), IMU (accel/gyro), barometer, magnetometer, GPS/RTK.
- [ ] **Communications & Telemetry:** RC protocols (CRSF, SBUS, ELRS), Telemetry radios (SiK, RFD900), Video links (analog/digital), link-budget basics.
- [ ] **Custom PCB Design:** Design a compact PDB or carrier board in **KiCad** (power filtering, current sensing, UART/CAN routing).

---

## 2. Flight Stack & Software (Industry Standard)
- [ ] **ArduPilot & PX4:** Understand parameter tuning, PID loops, flight modes (Stabilize, AltHold, Loiter, Guided/Offboard, Auto).
- [ ] **Ground Control Stations:** QGroundControl / Mission Planner.
- [ ] **MAVLink & MAVSDK:** Write Python/C++ scripts to send waypoints, read telemetry, and trigger actions programmatically.
- [ ] **SITL Simulation:** Run **PX4 SITL + Gazebo** or **ArduPilot SITL** on Ubuntu to test autonomous missions safely before touching real hardware.

---

## 3. Autonomy & AI Integration
- [ ] **Companion Computer:** Raspberry Pi / NVIDIA Jetson connected to FC via UART/MAVLink.
- [ ] **ROS 2 + PX4 (`uxrce-dds`):** Bridge flight controller topics into ROS 2 for offboard control.
- [ ] **Autonomous Tasks:** Precision landing (ArUco markers), obstacle avoidance (depth camera / LiDAR), object detection & following (YOLO).

---

## 4. Portfolio Projects (Build & Document on GitHub)
1. [ ] **Project 1 (Simulation):** Autonomous waypoint + precision landing drone in **PX4 SITL + Gazebo + ROS 2**.
2. [ ] **Project 2 (EEE Hardware):** Custom **Drone Power Distribution + Sensor Carrier PCB** in KiCad with full schematic, BOM, and 3D render.
3. [ ] **Project 3 (AI + UAV):** Real-time aerial person/vehicle detection & tracking pipeline using **YOLO + MAVSDK**.
