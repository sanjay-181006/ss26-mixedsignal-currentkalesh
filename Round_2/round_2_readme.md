# Bits & Volts — Round 2 (Analog CTF)

**Team:** Current Kalesh  
**Track:** Analog / Mixed-Signal  

---

## Summary of Answers

| # | Challenge | Points | Answer / Flag | Circuit File in Repo |
| :-: | :--- | :-: | :--- | :--- |
| **1** | **Look Closer** | 50 | **`BV{SP3CTRUM}`** | *Audacity only* |
| **2** | **Backwards** | 75 | **`BV{TIME_OLIP}`** | *Audacity only* |
| **3** | **Hex Painter** | 150 | **`HEATWAVE`** *(Flag: `BV{HEATWAVE}`)* | `CurrentKalesh_hex_painter.asc` |
| **4** | **Octal Meter** | 150 | **`BV{OCT4L_R34D}`** | `CurrentKalesh_octal_meter.asc` |
| **5** | **Bipolar Beacon** | 200 | *Circuit built; output did not decode to a readable word* | `CurrentKalesh_beacon.asc` |
| **6** | **Song Loop** | 300 | **`WRAP4K`** *(Flag: `BV{WRAP4K}`)* | `CurrentKalesh_song_loop.asc` |

---

## Repository Contents

```text
.
├── README.md
├── CurrentKalesh_hex_painter.asc
├── CurrentKalesh_octal_meter.asc
├── CurrentKalesh_beacon.asc
└── CurrentKalesh_song_loop.asc
```

## Notes
* All circuit challenges were simulated in **LTspice** using standard E24 resistors, capacitors, and default `UniversalOpAmp2` models as required by the Round 2 rules.
* For **Challenge 5 (Bipolar Beacon)**, the 6-bit bipolar DAC circuit is included in the repository (`CurrentKalesh_beacon.asc`), though the reconstructed signal did not yield a recognizable word.