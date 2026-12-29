# High-Speed, Mixed-Signal & RF PCB Design Plan
**Date:** 2026-12-29  
**Goal:** Master **Mixed-Signal (Analog + Digital + Power)**, **High-Speed Digital**, and **RF PCB Design** in **KiCad & Altium** — one of the highest-paying remote freelance & senior hardware engineering skills globally.

---

## 1. Mixed-Signal PCB Design (Analog + Digital + Power)
*Critical for STM32/ADC sensor boards, power meters, motor drivers, and UAV avionics.*

- [ ] **Component Partitioning:** Physically separate **Analog**, **Digital**, **High-Current Power/Switching**, and **RF** zones on the board.
- [ ] **Grounding & Return Paths:**
  - Understand **high-frequency vs. low-frequency return currents** (HF current returns directly under the trace!).
  - Use a **solid, continuous Ground Plane** (avoid accidental splits under high-speed or clock traces).
  - Route noisy digital/switching currents away from sensitive analog zones (virtual partitioning / moat only when strictly engineered).
- [ ] **Precision Analog & ADC/DAC Layout:**
  - Kelvin (4-wire) current-sensing traces, differential sensor routing, guard rings for high-impedance op-amp nodes.
  - Analog reference ($V_{REF}$) filtering and clean AGND/DGND tie point near the mixed-signal IC.
- [ ] **Power Integrity (PI) & Switching Power Layout:**
  - Minimize **hot-loop area** in Buck/Boost converters (input cap + high-side/low-side FET + inductor).
  - **PDN (Power Distribution Network):** Decoupling capacitor selection (0.1 µF + 1 µF + 10 µF), package size ESL, Self-Resonant Frequency (SRF), via-in-pad / short trace to power/ground planes.
  - **Stackup Design:** 4-layer (`Sig - GND - PWR/GND - Sig`) and 6-layer (`Sig - GND - Sig - PWR - GND - Sig`).

---

## 2. High-Speed Digital PCB Design (SI / PI / EMC)
*Critical for STM32H7, Embedded Linux (MPU/SoC), DDR, Ethernet, USB, MIPI, and FPGA boards.*

- [ ] **Transmission Line Physics:**
  - When a trace becomes a transmission line ($L > \frac{t_r}{6 \cdot t_{pd}}$ — governed by **edge rise time $t_r$**, not just clock frequency!).
  - Characteristic impedance: **$50\,\Omega$ single-ended**, **$90\,\Omega$ USB**, **$100\,\Omega$ Ethernet / LVDS / HDMI / PCIe** differential pairs.
- [ ] **Signal Integrity (SI):**
  - Reflections & ringing; **Series source termination** ($R_s + R_{out} \approx Z_0$), parallel, and AC termination.
  - **Crosstalk Mitigation:** **3W rule** (spacing $\ge 3\times$ trace width), tight coupling to reference plane, avoiding broadside coupling on adjacent layers.
  - **Length Matching & Skew:** Serpentine/trombone tuning for **RMII/RGMII Ethernet, SDIO, QSPI, USB, DDR**.
  - **Via Engineering:** Return-path **stitching vias** next to signal vias when changing reference layers; via stub awareness.
- [ ] **EMI / EMC & Protection:**
  - Common-mode chokes on USB/CAN/Ethernet, **TVS/ESD diodes** placed right at the connector before stubs, chassis vs. signal ground isolation/capacitive coupling.

---

## 3. RF & Microwave PCB Design (Bridge to Radar / EW / UAV)
- [ ] **Controlled-Impedance RF Traces:** **Microstrip** and **Coplanar Waveguide with Ground (CPWG)** $50\,\Omega$ calculations.
- [ ] **Substrates:** FR-4 limits vs. **Rogers (RO4003C / RO4350B)** — dielectric constant ($D_k$), loss tangent ($\tan\delta$), copper roughness.
- [ ] **RF Layout Rules:** $45^\circ$ or curved bends (no sharp $90^\circ$ corners), dense **via fence** around RF traces, clean **SMA / U.FL** connector launch footprints, $\pi$/L-matching networks, and antenna keep-out zones.

---

## 4. Tools & Manufacturing Workflow
- [ ] **KiCad 8/9:** Schematic hierarchy, net classes, differential pair router, interactive length tuning, impedance calculator, custom DRC rules.
- [ ] **Altium Designer:** Industry standard for high-speed/mixed-signal enterprise & freelance contracts (xSignals, polygon pours, stackup manager).
- [ ] **Calculators & Simulators:** **Saturn PCB Design Toolkit** (impedance, via current, crosstalk), **LTspice** (power/analog sim), **QucsStudio** (RF matching).
- [ ] **DFM / Manufacturing:** Gerber X2, drill files, BOM, Pick-and-Place (CPL), JLCPCB / PCBWay impedance-control stackup specs.

---

## 5. Chapter-Wise Reference Books (High-Speed & Mixed-Signal)
1. **Signal Integrity Bible:** *Signal and Power Integrity — Simplified* — **Eric Bogatin** (Ch 1–11: Impedance, Capacitance, Inductance, Reflections, Crosstalk, Differential Pairs, PDN).
2. **Classic High-Speed:** *High-Speed Digital Design: A Handbook of Black Magic* — **Howard Johnson & Martin Graham** (Ch 1–6: High-speed properties, Transmission lines, Ground planes, Terminations, Vias).
3. **EMC & Mixed-Signal:** *Printed Circuit Board Design Techniques for EMC Compliance* — **Mark I. Montrose** (Ch 1–5: Stackup, Grounding, Bypassing, Routing).
4. **Mixed-Signal & Analog:** *The Circuit Designer's Companion* — **Tim Williams** (Ch 1–3: Grounding, PCB layout, EMC).

---

## 6. High-Value Portfolio PCB Projects (For Global Clients)
1. [ ] **Project 1 (Mixed-Signal + High-Speed 4/6-Layer):** **STM32H7 / F7 Industrial & IoT Controller** with **100M Ethernet (RMII) + USB HS + Isolated RS485/CAN + 24-bit Precision ADC** (full KiCad project + impedance calculations + 3D render + DFM files).
2. [ ] **Project 2 (UAV / Robotics Mixed-Signal):** **4-Layer Drone Power Distribution & Avionics Carrier PCB** (high-current switching regulator + Kelvin current sense + Pixhawk/CAN/UART + EMI filtering).
3. [ ] **Project 3 (RF / Radar Front-End):** **2.4 GHz / 5.8 GHz LNA + Bandpass Filter $50\,\Omega$ CPWG PCB** with via fencing and SMA launch.
