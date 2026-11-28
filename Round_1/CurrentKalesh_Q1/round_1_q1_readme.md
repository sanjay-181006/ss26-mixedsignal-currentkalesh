# Bits & Volts — Round 1, Question 1 (4-Bit DAC)

**Team:** Current Kalesh  
**Track:** Analog / Mixed-Signal  
**Tool:** LTspice (`UniversalOpAmp2`, standard E24 resistors)

## Overview

Question 1 implements a **4-bit Digital-to-Analog Converter (DAC)** that converts a 4-bit digital input (`D0` as LSB through `D3` as MSB) into a linear, monotonic analog output voltage (`OUT`) across $2^4 = 16$ discrete voltage levels.

## Circuit Design

* **Core Topology:** 4-bit **R-2R Resistor Ladder** using standard E24 resistor values ($R = 10\text{ k}\Omega$, $2R = 20\text{ k}\Omega$).
* **Output Stage:** `UniversalOpAmp2` buffer/scaling stage powered from `VCC` and `VEE` to prevent loading of the R-2R ladder and set the required output voltage range.
* **Transfer Function:** For a 4-bit binary input $(D_3 D_2 D_1 D_0)_2$ with logic high voltage $V_{\text{REF}}$, the ladder output voltage is:
  $$V_{\text{DAC}} = V_{\text{REF}} \cdot \frac{8 D_3 + 4 D_2 + 2 D_1 + D_0}{16}$$

## Repository Contents

```text
.
├── Q1_README.md
├── CurrentKalesh_Q1.asc
└── CurrentKalesh_Q1.png
```

## Verification

* Simulated across all 16 input combinations (`0000` to `1111`) in LTspice.
* Confirmed a clean, monotonic 16-step staircase waveform on `V(out)` with uniform step sizes ($\Delta V = V_{\text{FS}} / 16$).
* Verified reuse in **Round 2 (Hex Painter)**, where two copies of this DAC successfully drove the X and Y axes to render the hidden flag.