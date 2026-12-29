# Radar, Signal Processing & Electronic Warfare (EW) Plan
**Date:** 2026-12-29  
**Goal:** Become a senior-level **RF, Signal Processing, Radar & Electronic Warfare (EW) Engineer** — one of the highest-value, hardest-to-replace specializations for an EEE engineer globally (defense, aerospace, anti-drone/C-UAS, satcom, and autonomous sensing).

---

## 1. Mathematical & DSP Foundations (The Core of Superior EW/Radar Engineers)
- [ ] **Signals & Systems Mastery:** Continuous/Discrete Fourier Transform, Laplace, Z-transform, Nyquist sampling, aliasing, windowing.
- [ ] **Digital Signal Processing (DSP):** FIR & IIR filter design, Multirate DSP (decimation, interpolation, polyphase filters), I/Q (quadrature) baseband processing.
- [ ] **Time-Frequency Analysis:** STFT (Spectrograms), Wavelet Transform, Chirplet/Wigner-Ville (critical for LPI radar &chirp signals).
- [ ] **Detection & Estimation Theory:** Matched Filtering, Neyman-Pearson criterion, ROC curves, **CFAR (CA-CFAR, OS-CFAR)**, Cramer-Rao Lower Bound (CRLB).
- [ ] **Adaptive & Array Signal Processing:** LMS, RLS, Kalman/EKF, **Digital Beamforming**, Direction of Arrival (DOA) estimation (**MUSIC, ESPRIT, Capon**).

---

## 2. RF, Microwave & Antenna Engineering (EEE Hardware Edge)
- [ ] **RF Fundamentals:** Transmission lines, Impedance matching, **S-parameters**, Smith Chart, Noise Figure (Friis formula), Dynamic Range (IIP3, P1dB).
- [ ] **RF Transceiver Architecture:** Superheterodyne vs. Direct-Conversion (Zero-IF), Mixers, PLLs/Synthesizers, LNAs, Power Amplifiers (PAs), ADCs/DACs (direct RF sampling).
- [ ] **Antennas & Phased Arrays:** Patch, horn, dipole, array factor, grating lobes, **AESA (Active Electronically Scanned Array)** & T/R modules.
- [ ] **Simulation Tools:** **MATLAB/Simulink** (RF/Phased Array Toolbox), **Ansys HFSS / CST Studio** (antennas), **Keysight ADS / QucsStudio** (RF circuits), **KiCad** (controlled-impedance RF PCB).

---

## 3. Radar Systems Engineering
- [ ] **Radar Physics:** Radar Range Equation, SNR, RCS (Radar Cross Section), atmospheric attenuation, multipath & clutter.
- [ ] **Radar Waveforms & Modes:**
  - **Pulse-Doppler Radar** (Range-Doppler maps, ambiguity function, blind speeds)
  - **FMCW Radar** (chirp slope, beat frequency, 2D-FFT range-velocity — used in UAVs, automotive, C-UAS)
  - **SAR (Synthetic Aperture Radar)** & **ISAR** basics
  - **MTI (Moving Target Indication)** & Pulse Compression (LFM / Barker / Phase-coded)
- [ ] **Target Tracking:** Alpha-Beta, Kalman Filter, IMM (Interacting Multiple Model), Multi-Target Tracking (MHT / JPDA).

---

## 4. Electronic Warfare (EW) Engineering
Understand the three core pillars of modern EW and how they interact with UAVs, Radar, and Comms:

### A. Electronic Support (ES / ESM / ELINT / COMINT)
- [ ] **Signal Interception & Spectrum Sensing:** Wideband channelization, energy detection, cyclostationary feature detection.
- [ ] **Emitter Identification:** Pulse Descriptor Words (PDW: TOA, PW, RF, PRI, AOA), de-interleaving, Specific Emitter Identification (SEI) with ML/AI.
- [ ] **Direction Finding (DF):** Amplitude comparison, Phase interferometry, TDOA/FDOA, MUSIC/ESPRIT.

### B. Electronic Attack (EA / ECM) — Theory & Defense Modeling
- [ ] **Noise Jamming:** Spot, barrage, swept jamming (J/S ratio analysis).
- [ ] **Deception Jamming:** **DRFM (Digital Radio Frequency Memory)** concepts, RGPO (Range Gate Pull-Off), VGPO (Velocity Gate Pull-Off), false targets.
- [ ] **Counter-UAS (C-UAS):** RF detection of drone control/telemetry links, GPS/GNSS spoofing awareness & mitigation.

### C. Electronic Protection (EP / ECCM)
- [ ] **Anti-Jamming Techniques:** Frequency Hopping Spread Spectrum (FHSS), Direct Sequence Spread Spectrum (DSSS), **Adaptive Nulling / Sidelobe Canceling**.
- [ ] **LPI (Low Probability of Intercept) Radar:** Wideband, low-power, frequency-agile, complex waveforms.

---

## 5. Software-Defined Radio (SDR) & Real-Time FPGA DSP
To move from theory to a **senior systems engineer**:
- [ ] **Python & MATLAB:** NumPy, SciPy, Matplotlib for algorithm prototyping & waveform simulation.
- [ ] **SDR Stack:** **GNU Radio**, **RTL-SDR** (receive-only learning), **HackRF / BladeRF / ADALM-Pluto / USRP** (full-duplex lab experimentation).
- [ ] **FPGA for High-Speed DSP:** **Verilog / VHDL**, Xilinx **Vivado** / **Vitis HLS** — implementing FFT, DDC/DUC, FIR filters, and correlators in hardware for microsecond EW latency.

---

## 6. Safe, Legal Portfolio Projects (Build & Publish on GitHub)
*(Always follow local RF transmission laws — use simulations, cabled/attenuated bench tests, or receive-only SDR.)*
1. [ ] **Project 1 (Radar DSP):** Python/MATLAB **FMCW & Pulse-Doppler Radar Simulator** generating Range-Doppler maps + **CA-CFAR** target detection + clutter.
2. [ ] **Project 2 (Array/EW):** **Phased Array Beamforming & MUSIC DOA Estimator** in Python showing angle-of-arrival tracking and **adaptive nulling** against a simulated jammer.
3. [ ] **Project 3 (SDR / ESM):** Receive-only **SDR Spectrum Monitor / ADS-B or ISM Signal Classifier** (using GNU Radio + Python + ML/CNN for modulation classification).
4. [ ] **Project 4 (FPGA):** Synthesizable **Verilog/HLS Pipelined FFT or FIR Filter** with testbench comparing fixed-point FPGA output vs. Python reference.
