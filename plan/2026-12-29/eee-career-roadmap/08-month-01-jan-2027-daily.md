# Month 1 (Jan 2027) — Hard Daily Execution Breakdown
**Dates:** Jan 1 – Jan 31, 2027 (Weeks 1–4)  
**Class Routine & Chapter-Wise Book List:** [09-month-01-class-routine-and-books.md](file:///g:/2027/plan/2026-12-29/eee-career-roadmap/09-month-01-class-routine-and-books.md)  
**Intensity:** **11.5 hrs/day (Mon–Sat)** + **Sunday Mock & Review**  
**Month 1 Non-Negotiable Outputs:**
1. **BD Gov EEE:** 100% of **Circuit Theory** + **Analog & Digital Electronics** + 10 years of PGCB/BPDB/DESCO/BPSC questions solved.
2. **Tech & DSP:** **Ubuntu + Git/GitHub**, **Embedded C/C++** core, **Python (NumPy/SciPy)**, and **DSP Fundamentals (FFT, I/Q, STFT, FIR, IIR)**.
3. **Shipped Deliverable:** GitHub Repo #1 — `dsp-filter-toolkit` with clean `README.md`, plots, and unit tests.

---

## Daily Hard Routine (Mon – Sat)
- **06:00 – 09:00 (3.0h) | BD Gov EEE Core:** Theory + numerical problem solving (no calculator shortcuts — practice fast hand math).
- **09:30 – 12:30 (3.0h) | Primary Tech / DSP Sprint:** Deep concept study + derivations.
- **14:00 – 17:00 (3.0h) | Hard Coding & Lab:** Write code from scratch (C/C++ & Python), zero copy-paste.
- **19:30 – 21:00 (1.5h) | BD Gov Non-Tech + Formula Sheet:** English, Bangla, GK, Math + update formula notebook.
- **21:00 – 22:00 (1.0h) | Recall & Tech Reading:** Active recall of the day's formulas + GitHub/documentation reading.

---

## Week 1 (Jan 1 – Jan 7): Setup, C/C++ Core, Signals & DC/AC Circuits

- **Day 1 (Fri, Jan 1):**
  - [ ] **Gov (3h):** KVL, KCL, Nodal & Mesh analysis (20 numerical problems).
  - [ ] **Tech (3h):** Dual-boot/WSL2 **Ubuntu**, terminal mastery, **Git/GitHub** SSH + branching.
  - [ ] **Lab (3h):** C refresher — pointers, pointer arithmetic, arrays, structs.
  - [ ] **Night (2.5h):** Formula sheet setup + English grammar (tense/voice/clauses).
- **Day 2 (Sat, Jan 2):**
  - [ ] **Gov (3h):** Thevenin, Norton, Superposition, Maximum Power Transfer (20 problems).
  - [ ] **Tech (3h):** **Embedded C** — bitwise ops (`&`, `|`, `^`, `<<`, `>>`), `volatile`, `const`, `static`, state machines.
  - [ ] **Lab (3h):** Code a C ring-buffer & finite state machine (FSM) from scratch.
  - [ ] **Night (2.5h):** Bangla grammar + 30 min C pointer/bitwise recall.
- **Day 3 (Sun, Jan 3 — Hard Mock & Setup):**
  - [ ] **Morning (3h):** Baseline 100-mark Diagnostic Mock (Circuits + Non-Tech) to find weak spots.
  - [ ] **Afternoon (2h):** Review every wrong answer; plan Week 2 targets.
- **Day 4 (Mon, Jan 4):**
  - [ ] **Gov (3h):** AC steady-state — phasors, impedance, complex power ($P, Q, S$), power factor correction.
  - [ ] **Tech (3h):** **C++ for Robotics/DSP** — classes, references, RAII, `std::vector`, templates.
  - [ ] **Lab (3h):** Implement a C++ `Complex` & `Matrix` class with basic ops.
  - [ ] **Night (2.5h):** Math/Aptitude (percentage, ratio) + BD Power Sector GK.
- **Day 5 (Tue, Jan 5):**
  - [ ] **Gov (3h):** Resonance (series/parallel, Q-factor, bandwidth) + Two-port networks ($Z, Y, ABCD$).
  - [ ] **Tech (3h):** **Signals & Systems** — continuous vs. discrete signals, LTI systems, convolution, impulse response.
  - [ ] **Lab (3h):** Python setup (`venv`, `numpy`, `scipy`, `matplotlib`) — implement discrete convolution without `np.convolve`.
  - [ ] **Night (2.5h):** English translation & precis + Circuit formula recall.
- **Day 6 (Wed, Jan 6):**
  - [ ] **Gov (3h):** Transient analysis — 1st & 2nd order $RL, RC, RLC$ circuits (initial/final conditions).
  - [ ] **Tech (3h):** Sampling theorem, **Nyquist rate**, aliasing, quantization noise, SNR ($6.02N + 1.76$ dB).
  - [ ] **Lab (3h):** Python script demonstrating aliasing & quantization error on multi-tone signals.
  - [ ] **Night (2.5h):** Past PGCB/BPDB Circuit Theory questions (25 problems).
- **Day 7 (Thu, Jan 7):**
  - [ ] **Gov (3h):** **3-Phase Circuits** — Star/Delta, balanced/unbalanced, 2-wattmeter method.
  - [ ] **Tech (3h):** **I/Q (Quadrature) Signals** — analytic signal, complex baseband, negative frequencies (crucial for Radar/EW).
  - [ ] **Lab (3h):** Generate & plot I/Q modulated signals and phase/amplitude in Python.
  - [ ] **Night (2.5h):** Week 1 full formula revision + English vocabulary.

---

## Week 2 (Jan 8 – Jan 14): FFT, Spectral Analysis & Analog Electronics

- **Day 8 (Fri, Jan 8):**
  - [ ] **Gov (3h):** **Circuit Theory Marathon** — 40 mixed past Gov written/MCQ problems timed.
  - [ ] **Tech (3h):** **DFT & FFT** — spectral leakage, zero-padding, frequency resolution ($\Delta f = f_s / N$).
  - [ ] **Lab (3h):** Build an FFT spectrum analyzer script in Python (compare rectangular vs. Hann/Hamming/Blackman windows).
  - [ ] **Night (2.5h):** Bangla literature & essay outline + Circuits weak-area fix.
- **Day 9 (Sat, Jan 9):**
  - [ ] **Gov (3h):** **Semiconductors & Diodes** — PN junction, clippers, clampers, rectifiers, Zener regulator.
  - [ ] **Tech (3h):** **STFT (Short-Time Fourier Transform)** & Spectrograms — time vs. frequency resolution tradeoff.
  - [ ] **Lab (3h):** Generate an **LFM Chirp signal** (radar waveform!) and plot its STFT spectrogram in Python.
  - [ ] **Night (2.5h):** GK (Bangladesh Constitution & Current Affairs) + FFT math recall.
- **Day 10 (Sun, Jan 10 — Mock Exam):**
  - [ ] **Morning (3h):** Full 3-hr Mock Exam (Circuit Theory + Non-Tech).
  - [ ] **Afternoon (2h):** Error log analysis + Week 3 prep.
- **Day 11 (Mon, Jan 11):**
  - [ ] **Gov (3h):** **BJT Biasing & DC Analysis** — fixed, voltage-divider, stability factor, load line.
  - [ ] **Tech (3h):** **Z-Transform & Pole-Zero Plots** — stability (ROC, unit circle), frequency response from poles/zeros.
  - [ ] **Lab (3h):** Python script plotting pole-zero diagrams and magnitude/phase response ($H(e^{j\omega})$).
  - [ ] **Night (2.5h):** Analytical & Mental Ability + Diode/BJT formulas.
- **Day 12 (Tue, Jan 12):**
  - [ ] **Gov (3h):** **BJT Small-Signal AC Analysis** ($r_\pi, g_m$, CE/CB/CC gain, input/output impedance).
  - [ ] **Tech (3h):** **FIR Filter Design** — linear phase, window method, Parks-McClellan (`scipy.signal.firwin`, `remez`).
  - [ ] **Lab (3h):** Design Low-pass, Band-pass, and Notch FIR filters in Python; test on noisy ECG/RF-like signals.
  - [ ] **Night (2.5h):** English comprehension & error correction.
- **Day 13 (Wed, Jan 13):**
  - [ ] **Gov (3h):** **MOSFET** — $I_D$-$V_{DS}$ equations, biasing, small-signal CS/CD/CG amplifiers.
  - [ ] **Tech (3h):** **IIR Filter Design** — Butterworth, Chebyshev Type I/II, Elliptic; Bilinear Transform.
  - [ ] **Lab (3h):** Compare FIR vs. IIR (group delay, phase distortion, computation cost) in Python.
  - [ ] **Night (2.5h):** Past DESCO/DPDC Electronics questions (25 problems).
- **Day 14 (Thu, Jan 14):**
  - [ ] **Gov (3h):** **Op-Amps** — ideal/non-ideal, inverting, non-inverting, summing, integrator, differentiator, Schmitt trigger.
  - [ ] **Tech (3h):** **Correlation & Matched Filtering** (the #1 radar/EW detection tool!).
  - [ ] **Lab (3h):** Implement a **Matched Filter** in Python to detect a buried chirp pulse in heavy white noise (SNR < 0 dB).
  - [ ] **Night (2.5h):** Week 2 revision + formula sheet update.

---

## Week 3 (Jan 15 – Jan 21): Digital Electronics, Multirate DSP & Hard Drills

- **Day 15 (Fri, Jan 15):**
  - [ ] **Gov (3h):** **Op-Amp & BJT/MOSFET Numericals** — 30 timed written problems.
  - [ ] **Tech (3h):** **Multirate DSP** — Decimation, Interpolation, anti-aliasing/imaging filters, Polyphase structure basics.
  - [ ] **Lab (3h):** Implement 4x decimation & interpolation pipeline in Python and verify spectrum.
  - [ ] **Night (2.5h):** Bangla grammar + English essay practice.
- **Day 16 (Sat, Jan 16):**
  - [ ] **Gov (3h):** **Digital Logic I** — Number systems, Boolean algebra, K-maps (up to 5 variables), Combinational circuits (MUX, Adder, Decoder).
  - [ ] **Tech (3h):** **Noise & SNR Estimation** — PSD (Welch's method), SNR calculation in frequency domain, dB/dBm math.
  - [ ] **Lab (3h):** Compute PSD using Welch's method in Python and measure SNR before/after filtering.
  - [ ] **Night (2.5h):** GK (International affairs + Energy/Defense tech news).
- **Day 17 (Sun, Jan 17 — Mock Exam):**
  - [ ] **Morning (3h):** Full 3-hr Mock Exam (Circuits + Analog Electronics + Non-Tech).
  - [ ] **Afternoon (2h):** Deep error review + target weak topics.
- **Day 18 (Mon, Jan 18):**
  - [ ] **Gov (3h):** **Digital Logic II** — Flip-flops (SR, JK, D, T), Counters (sync/async), Shift registers, FSMs.
  - [ ] **Tech (3h):** **Fixed-Point vs. Floating-Point DSP** — Q-format (Q15/Q31), overflow, quantization (bridge to STM32/FPGA).
  - [ ] **Lab (3h):** Implement a fixed-point FIR filter in **C** and compare output error against Python `float64`.
  - [ ] **Night (2.5h):** Math/Aptitude + Digital Logic formula recall.
- **Day 19 (Tue, Jan 19):**
  - [ ] **Gov (3h):** **ADC/DAC & 555 Timer / Logic Families** (TTL/CMOS, fan-out, noise margin).
  - [ ] **Tech (3h):** **Software Architecture for DSP** — modular Python packages, `pytest` unit testing, CLI tools (`argparse`).
  - [ ] **Lab (3h):** Structure **GitHub Repo #1 (`dsp-filter-toolkit`)** — clean modules for signals, FFT/STFT, FIR/IIR, matched filter.
  - [ ] **Night (2.5h):** Past BPSC/PGCB Digital Electronics questions.
- **Day 20 (Wed, Jan 20):**
  - [ ] **Gov (3h):** **Electronics Full Revision** — Diodes, BJT, MOSFET, Op-Amp, Digital.
  - [ ] **Tech (3h):** Write `pytest` suite for `dsp-filter-toolkit` (verify filter attenuation, FFT peak accuracy, matched filter SNR gain).
  - [ ] **Lab (3h):** Generate high-res comparison plots (Chirp STFT, Matched Filter SNR gain, FIR vs. IIR phase).
  - [ ] **Night (2.5h):** English translation & precis practice.
- **Day 21 (Thu, Jan 21):**
  - [ ] **Gov (3h):** **Mixed Circuits + Electronics Speed Drill** — 50 MCQs in 40 mins + 5 written derivations.
  - [ ] **Tech (3h):** Write a professional `README.md` with math equations, architecture, installation, and embedded result plots.
  - [ ] **Lab (3h):** Finalize `dsp-filter-toolkit` + push clean commits to **GitHub** + record 45-sec demo clip.
  - [ ] **Night (2.5h):** Week 3 review + rest eyes early.

---

## Week 4 (Jan 22 – Jan 31): Past Gov Question Bank Mastery + Month 2 Bridge

- **Day 22 – Day 25 (Fri–Mon, Jan 22–25): 10-Year BD Gov Question Bank Blitz**
  - [ ] **Gov + Lab (6h/day):** Solve past 10 years of **PGCB, BPDB, DESCO, DPDC, NESCO, BPSC** questions on **Circuits & Electronics** under strict timer. Log every recurring pattern.
  - [ ] **Tech (3h/day):** **Month 2 Bridge** — Install **STM32CubeIDE** / **PlatformIO** + **KiCad 8**; blink LED + UART printf + timer PWM on hardware (or STM32/ESP32 simulator).
  - [ ] **Night (2.5h/day):** Non-Tech full sweep (Bangla, English, GK, Math).
- **Day 26 – Day 29 (Tue–Fri, Jan 26–29): Weak-Area Demolition & C++ DSP**
  - [ ] **Gov (3h/day):** Re-solve every question you got wrong in Days 22–25.
  - [ ] **Tech + Lab (6h/day):** Port your **Matched Filter & IIR/FIR** to **C/C++** so you can run DSP on microcontrollers in Month 2.
  - [ ] **Night (2.5h/day):** Formula notebook polish + LinkedIn post sharing `dsp-filter-toolkit`.
- **Day 30 (Sat, Jan 30): Month 1 Grand Mock Exam**
  - [ ] **Morning (3h):** Full 100-mark BUET/MIST-style written + MCQ exam (Circuits + Electronics + Non-Tech).
  - [ ] **Afternoon (3h):** Grade strictly; identify any remaining gaps.
- **Day 31 (Sun, Jan 31): Month 1 Audit & Month 2 Launch**
  - [ ] Verify **Month 1 Exit Gate** (below) before moving to Feb (STM32 + KiCad PCB + Electrical Machines).

---

## Month 1 Exit Gate (Must Pass Before Feb 1)
- [ ] **GitHub Repo #1 (`dsp-filter-toolkit`)** is public with `README.md`, plots, and passing `pytest` tests.
- [ ] **C/C++ & Python** fundamentals are solid (can write FFT/FIR/Matched Filter & C bitwise/FSM code without tutorials).
- [ ] **BD Gov Circuits + Electronics** score ≥ **75%** on timed mock exams.
- [ ] **KiCad & STM32/ESP32** toolchain is installed and ready for Day 1 of Month 2.
