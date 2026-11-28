# Bits & Volts — Round 1, Question 3 (3-Bit Flash ADC + Bonus)

**Team:** Current Kalesh

**Track:** Analog / Mixed-Signal

**Tool:** LTspice (`UniversalOpAmp2`, standard E24 resistors)

## Overview

Question 3 implements a **3-bit Flash Analog-to-Digital Converter (ADC)** that quantizes an analog input voltage (`VIN` from $0\text{ V}$ to $3.2\text{ V}$) into $2^3 = 8$ discrete levels (`0` through `7`) in a single parallel comparison step, producing a 7-bit thermometer-coded output (`T1`–`T7`).

Both the **standard (main)** ladder and the **half-LSB shifted (bonus)** ladder are implemented and verified.

## Main Circuit Design

* **Reference Resistor Ladder ($80\text{ k}\Omega$ total):** Eight equal $10\text{ k}\Omega$ E24 resistors (`R1`–`R8`) connected between $V_{\text{REF}} = 3.2\text{ V}$ and ground generate 7 evenly spaced thresholds ($1\text{ LSB} = 0.4\text{ V}$):

  $$
  V_{\text{th},k} = V_{\text{REF}} \cdot \frac{k}{8} = 0.4k\text{ V}, \quad k \in \{1, 2, \dots, 7\}
  $$

  *(Thresholds: $0.4\text{ V}, 0.8\text{ V}, 1.2\text{ V}, 1.6\text{ V}, 2.0\text{ V}, 2.4\text{ V}, 2.8\text{ V}$.)*

* **Parallel Comparator Bank:** Seven open-loop `UniversalOpAmp2` op-amps (`U1`–`U7`) powered from `VCC` ($+5\text{ V}$) and `VEE` ($-5\text{ V}$). Each comparator drives its thermometer output `Tk` HIGH ($+5\text{ V}$) when $V_{\text{IN}} > V_{\text{th},k}$ and LOW ($-5\text{ V}$) otherwise.

## Bonus: Half-LSB Shifted (Mid-Tread) Flash ADC

To minimize quantization error by centering each code around its nominal analog voltage, the reference ladder is redesigned to shift every threshold down by $0.5\text{ LSB}$ ($0.2\text{ V}$):

* **Shifted Resistor Ladder ($160\text{ k}\Omega$ total):**
  * Bottom resistor (`R8` to GND): $10\text{ k}\Omega$ ($0.5R$)
  * Middle resistors (`R2`–`R7`): $20\text{ k}\Omega$ each ($R$)
  * Top resistor (`R1` to $V_{\text{REF}}$): $30\text{ k}\Omega$ ($1.5R$)

* **Shifted Thresholds:**

  $$
  V_{\text{th},k} = V_{\text{REF}} \cdot \frac{k - 0.5}{8} = (0.4k - 0.2)\text{ V}, \quad k \in \{1, 2, \dots, 7\}
  $$

  *(Thresholds: $0.2\text{ V}, 0.6\text{ V}, 1.0\text{ V}, 1.4\text{ V}, 1.8\text{ V}, 2.2\text{ V}, 2.6\text{ V}$.)*

* **Benefit:** Reduces the maximum quantization error from $1\text{ LSB}$ ($0$ to $+0.4\text{ V}$) down to $\pm 0.5\text{ LSB}$ ($\pm 0.2\text{ V}$).

## Repository Contents

```
.
├── Q3_README.md
├── CurrentKalesh_Q3.asc
├── CurrentKalesh_Q3_bonus.asc
└── CurrentKalesh_Q3.png
```

## Verification

* **Main Circuit:** Simulated with a $0\text{ V} \to 3.2\text{ V}$ linear ramp over $32\text{ ms}$; `.meas` directives confirmed exact transitions of `T1`–`T7` at $0.4\text{ V}$ intervals ($4\text{ ms}, 8\text{ ms}, \dots, 28\text{ ms}$) with clean $-5\text{ V}$ to $+5\text{ V}$ swings.
* **Bonus Circuit:** Verified all 7 transitions shifted cleanly by $-0.2\text{ V}$ ($0.2\text{ V}, 0.6\text{ V}, \dots, 2.6\text{ V}$).
* **Round 2 Reuse:** The main 3-bit Flash ADC was reused directly in **Round 2 (Octal Meter)** to decode 42 consecutive $1\text{ ms}$ voltage slots into the octal ASCII flag `BV{0CT4L_R34D}`.