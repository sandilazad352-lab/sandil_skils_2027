# Robotics & Embedded Systems Plan
**Date:** 2026-12-29  
**Why Robotics:** Every physical AI system needs embedded engineers who understand both **electronics/motors** and **ROS 2 / autonomy software**.

---

## 1. Embedded Systems & Hardware (EEE Core Strength)
- [ ] **Languages:** Embedded C (pointers, structs, bit manipulation, state machines), Modern C++ (OOP, STL for ROS 2), Python.
- [ ] **MCUs:** **ESP32** (Wi-Fi/BLE/IoT) and **STM32** (industrial standard — CubeIDE, HAL/LL, timers, DMA, interrupts).
- [ ] **Interfaces:** UART, SPI, I2C, CAN bus (crucial for robotics/UAVs), PWM, ADC/DAC.
- [ ] **RTOS:** **FreeRTOS** (tasks, queues, semaphores, mutexes).
- [ ] **Motor Control:** DC motors, Stepper motors, BLDC, Encoders, H-bridge, PID speed/position control, intro to Field-Oriented Control (FOC).
- [ ] **PCB Design:** **KiCad** (schematic capture, 2/4-layer layout, EMI/grounding, Gerber generation, JLCPCB-ready BOM).

---

## 2. Robotics Middleware & Simulation (ROS 2)
- [ ] **OS:** Ubuntu Linux (22.04 / 24.04), bash scripting, Docker basics.
- [ ] **ROS 2 (Humble / Jazzy):** Nodes, Topics, Services, Actions, Launch files, TF2 transforms, `ros2_control`.
- [ ] **Robot Modeling:** URDF / Xacro, inertia, joints, sensors (LiDAR, IMU, RGB-D camera).
- [ ] **Simulation:** **Gazebo** (Harmonic/Fortress) — simulate differential-drive and 4-wheel robots before buying hardware.
- [ ] **Navigation:** **SLAM Toolbox** (mapping) + **Nav2** (autonomous path planning & obstacle avoidance).

---

## 3. Portfolio Projects (Build & Document on GitHub)
1. [ ] **Project 1 (Embedded):** STM32/ESP32 closed-loop **PID Motor Controller** with encoder feedback + FreeRTOS + serial telemetry plot.
2. [ ] **Project 2 (PCB):** Custom **Robot Controller / Motor Driver PCB** in KiCad (MCU + power regulation + motor driver + CAN/UART).
3. [ ] **Project 3 (ROS 2):** Autonomous mobile robot in **Gazebo** with **URDF + SLAM + Nav2** navigating a mapped room.
