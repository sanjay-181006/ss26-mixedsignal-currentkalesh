# Bits & Volts — Round 1, Question 5 (Song Loop: Audio ADC → DAC → Filter)

**Team:** Current Kalesh

**Track:** Analog / Mixed-Signal

**Tool:** LTspice (`UniversalOpAmp2`, standard E24 resistors, capacitors)

## Overview

Question 5 closes the full mixed-signal audio loop: an analog audio signal (`practice.wav` on `SIG`, within $\pm 1\text{ V}$) is conditioned, digitized at $f_s = 8\text{ kHz}$ ($125\ \mu\text{s}$ per conversion) by a 6-bit bipolar SAR ADC, reconstructed back into an analog staircase by a 6-bit bipolar DAC, and smoothed by a 4th-order active low-pass reconstruction filter to produce `OUT` (`out.wav`). The entire chain fits within the 6-op-amp budget (`U1`–`U6`, powered from `VCC` $= +5\text{ V}$ and `VEE` $= -5\text{ V}$).

## Circuit Design

### BOX 1 — Input Conditioning & SAR ADC Front-End (2 Op-Amps)

* **Input Gain Stage (`U1`):** A non-inverting amplifier ($R_1 = 10\text{ k}\Omega$ feedback, $R_2 = 20\text{ k}\Omega$ to ground) boosts `SIG` ($\pm 1\text{ V}$) to `VIN` ($\pm 1.5\text{ V}$) so the audio utilizes nearly the full $\pm 1.6\text{ V}$ dynamic range of the ADC:

  $$
  A_v = 1 + \frac{10\text{ k}\Omega}{20\text{ k}\Omega} = 1.5
  $$

* **6-Bit Bipolar SAR Core (`U2`):** Reuses the lean 1-op-amp Q4 architecture—a 6-bit R-2R guess DAC (`G0`–`G5`, $10\text{ k}\Omega / 20\text{ k}\Omega$ with a $20\text{ k}\Omega$ shunt resistor) compared against a passive `VH`/`VREF` summing network ($10\text{ k}\Omega / 20\text{ k}\Omega$) by open-loop comparator `U2` driving `CMP`.

### BOX 2 — Reconstruction DAC & Active Filter (4 Op-Amps)

* **6-Bit Bipolar Reconstruction DAC (`U3`, `U4`):** Reuses the Q2 DAC topology (`B0`–`B5` R-2R ladder $\rightarrow$ unity-gain buffer `U3` $\rightarrow$ differential level-shifter/scaler `U4` with $15\text{ k}\Omega / 10\text{ k}\Omega$ on the non-inverting path and $40\text{ k}\Omega$ / $10\text{ k}\Omega$ on the inverting reference path). This outputs a zero-centered bipolar staircase on `VRAW` within $\pm 0.75\text{ V}$, preserving headroom inside LTspice's $\pm 1\text{ V}$ `.wave` clipping limit.

* **4th-Order Sallen-Key Butterworth Reconstruction Filter (`U5`, `U6`):** Removes the $8\text{ kHz}$ sampling steps and spectral images above the $4\text{ kHz}$ Nyquist frequency using two cascaded unity-gain Sallen-Key low-pass stages ($f_c \approx 3.4\text{ kHz}$):
  * **Stage 1 (`U5`):** $R_{35} = R_{36} = 9.1\text{ k}\Omega$, $C_2 = 5.6\text{ nF}$ (feedback), $C_1 = 4.7\text{ nF}$ (to ground).
  * **Stage 2 (`U6`):** $R_{37} = R_{38} = 9.1\text{ k}\Omega$, $C_4 = 13.6\text{ nF}$ (feedback), $C_3 = 2\text{ nF}$ (to ground).

## Repository Contents

```
.
├── Q5_README.md
├── CurrentKalesh_Q5.asc
├── CurrentKalesh_Q5_out.wav
└── CurrentKalesh_Q5.png
```

## Verification

* Simulated over the full $0.75\text{ s}$ duration ($6000$ SAR conversions) in LTspice using `.tran 0 0.75 0 0.5u` and `.wave out.wav 16 48000 V(out)`.
* Confirmed `V(out)` is centered cleanly at $0\text{ V}$, stays within $\pm 0.75\text{ V}$ without clipping, and closely tracks `V(sig)` with staircase ripple suppressed.
* Audio playback of `CurrentKalesh_Q5_out.wav` cleanly reproduces all 7 notes of `practice.wav`.
* Successfully reused in **Round 2 (Song Loop)** to digitize, reconstruct, and recover the flag `BV{WRAP4K}`.