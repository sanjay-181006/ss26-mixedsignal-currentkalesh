# Bits & Volts — Round 1, Question 2 (6-Bit Bipolar DAC)

**Team:** Current Kalesh

**Track:** Analog / Mixed-Signal

**Tool:** LTspice (`UniversalOpAmp2`, standard E24 resistors)

## Overview

Question 2 implements a **6-bit Bipolar Digital-to-Analog Converter (DAC)** that converts a 6-bit digital input (`D0` as LSB through `D5` as MSB) into a centered, bipolar analog output voltage across $2^6 = 64$ discrete levels, swinging symmetrically around $0\text{ V}$.

## Circuit Design

* **Stage 1 — 6-Bit R-2R Resistor Ladder:** Built with standard E24 resistors ($R = 10\text{ k}\Omega$, $2R = 20\text{ k}\Omega$, terminated with $20\text{ k}\Omega$ to ground). For a 6-bit input code $N \in [0, 63]$ and reference voltage $V_{\text{REF}} = 3.2\text{ V}$, the ladder produces a unipolar voltage:

  $$
  V_{\text{DAC}} = V_{\text{REF}} \cdot \frac{N}{64}
  $$

* **Stage 2 — Unity-Gain Buffer:** A `UniversalOpAmp2` voltage follower powered from `VCC` ($+5\text{ V}$) and `VEE` ($-5\text{ V}$) isolates the high-impedance R-2R ladder from the output scaling network.

* **Stage 3 — Bipolar Level-Shifter & Scaler:** A differential amplifier (`UniversalOpAmp2`) shifts the unipolar ladder output to be symmetric about $0\text{ V}$ while scaling it within the $\pm 1\text{ V}$ headroom:
  * Non-inverting divider: $15\text{ k}\Omega$ series input resistor and $10\text{ k}\Omega$ resistor to ground.
  * Inverting reference path: $40\text{ k}\Omega$ (two $20\text{ k}\Omega$ resistors in series) from $V_{\text{REF}}$ with a $10\text{ k}\Omega$ feedback resistor.
  * Resulting transfer function:

  $$
  V_{\text{OUT}} = 0.5\,V_{\text{DAC}} - 0.25\,V_{\text{REF}} = V_{\text{REF}} \left(\frac{N}{128} - \frac{1}{4}\right)
  $$

  For $V_{\text{REF}} = 3.2\text{ V}$, this yields a clean 64-step bipolar sweep from $-0.800\text{ V}$ (code `0`) to $+0.775\text{ V}$ (code `63`), with a uniform step size of $25\text{ mV}$.

## Repository Contents

```
.
├── Q2_README.md
├── CurrentKalesh_Q2.asc
└── CurrentKalesh_Q2.png
```

## Verification

* Simulated across all 64 digital codes (`000000` to `111111`) in LTspice.
* Confirmed a monotonic 64-step bipolar staircase centered at $0\text{ V}$ (mid-scale code `32` maps directly to $0\text{ V}$).
* Successfully reused as the reconstruction DAC core in **Round 1, Question 5 (Song Loop)** and **Round 2 (Bipolar Beacon & Song Loop)**.