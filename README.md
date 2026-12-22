# CMOS Circuit Design – Five Days of Learning and SPICE Simulations

## Overview

This repository documents my five-day learning journey in **CMOS Circuit Design**, covering fundamental MOSFET concepts, CMOS inverter characteristics, SPICE simulations, switching threshold, noise margins, power supply variations, and process variations.

Throughout these five days, I explored the electrical behaviour of NMOS and PMOS transistors, understood how transistor sizing affects circuit performance, and performed practical simulations using **NGSPICE in the Ubuntu environment**.

The main objective of this learning journey was to understand how CMOS circuits behave under different operating conditions and how transistor parameters influence power, performance, and reliability.

---

## Index

1. [Day 1 – NMOS](Day%201%20-%20NMOS/Readme.md)
2. [Day 2 – Voltage Transfer Characteristics](Day%202%20-%20VTC/Readme.md)
3. [Day 3 – Switching Threshold](Day%203%20-%20Switching%20Threshold/readme.md)
4. [Day 4 – Noise Margin Analysis](Day%204%20-%20Noise%20Margin/Readme.md)
5. [Day 5 – Power Supply and Process Variations](Day%205%20-%20Power%20Supply%20and%20Device%20Variations/readme.md)

---

## Day-wise Learning Overview

### Day 1 – MOSFET Fundamentals and SPICE Introduction

The first day focused on understanding the fundamental operating principles of MOSFETs, particularly NMOS transistors.

**Topics Covered:**

- NMOS transistor structure and channel formation.
- Inversion layer formation and its importance in MOSFET operation.
- Body effect and its impact on threshold voltage.
- Linear and saturation operating regions.
- Relationship between gate voltage, drain voltage, and drain current.
- MOSFET drain current equations.
- Introduction to SPICE simulations using NGSPICE.
- Understanding SPICE netlists and model parameters.
- Introduction to the SKY130 PDK.
- Process, Voltage, and Temperature (PVT) variations.

**Practical Learning:**

Explored MOSFET characteristics using SPICE netlists and studied how different transistor parameters influence drain current and device behaviour.

[Go to Day 1 README →](Day%201%20-%20NMOS/Readme.md)

---

### Day 2 – Velocity Saturation and CMOS Inverter Characteristics

The second day focused on understanding velocity saturation and the electrical characteristics of a CMOS inverter.

**Topics Covered:**

- Understanding carrier velocity saturation.
- Difference between long-channel and short-channel MOSFET behaviour.
- Impact of transistor dimensions on drain current.
- Introduction to CMOS inverter operation.
- Working principles of NMOS and PMOS in an inverter.
- CMOS inverter input-output characteristics.
- Voltage Transfer Characteristics (VTC).
- Understanding the relationship between input voltage and output voltage.
- Ideal and practical inverter switching behaviour.

**Practical Learning:**

Studied CMOS inverter characteristics and explored how transistor sizing and device behaviour affect the inverter's output response.

[Go to Day 2 README →](Day%202%20-%20VTC/Readme.md)

---

### Day 3 – SPICE Simulations and Switching Threshold

The third day focused on CMOS inverter simulations and the analysis of switching threshold using transistor sizing.

**Topics Covered:**

- Understanding CMOS inverter SPICE netlists.
- Defining NMOS and PMOS transistor dimensions.
- Applying supply voltage and input voltage sources.
- Performing DC sweep simulations using NGSPICE.
- Plotting Voltage Transfer Characteristics.
- Understanding the switching threshold voltage (Vm).
- Deriving the switching threshold condition using NMOS and PMOS drain currents.
- Understanding the relationship between PMOS and NMOS W/L ratios.
- Analysing rise time and fall time.
- Studying the effect of transistor sizing on inverter delay.

**Practical Learning:**

Performed simulations with different PMOS-to-NMOS sizing ratios and compared switching threshold, rise delay, and fall delay.

Observed that appropriate transistor sizing can balance rise and fall delays, which is important for practical CMOS circuit design.

[Go to Day 3 README →](Day%203%20-%20Switching%20Threshold/readme.md)

---

### Day 4 – Noise Margin Analysis

The fourth day focused on understanding noise margins and the noise immunity of CMOS circuits.

**Topics Covered:**

- Understanding ideal and practical inverter VTC curves.
- Infinite slope and finite slope characteristics.
- Identifying VOH, VOL, VIH, and VIL.
- Understanding the transition and undefined voltage regions.
- Noise Margin High (NMH).
- Noise Margin Low (NML).
- Calculating noise margins using inverter voltage levels.
- Understanding how noise affects digital logic levels.
- Analysing the effect of transistor W/L ratios on noise margins.
- Comparing switching threshold and noise margin values.

**Practical Learning:**

Studied different transistor sizing combinations and compared their NMH, NML, and switching threshold values using SPICE simulations.

Also explored how noise-induced voltage variations can affect the interpretation of logic 0 and logic 1.

[Go to Day 4 README →](Day%204%20-%20Noise%20Margin/Readme.md)

---

### Day 5 – Power Supply and Process Variations

The fifth day focused on understanding how supply voltage and fabrication-related variations influence CMOS inverter performance.

**Topics Covered:**

**1. Power Supply Variation**

- Studying CMOS inverter operation at different supply voltages.
- Comparing inverter characteristics at different VDD values.
- Understanding the relationship between supply voltage and inverter gain.
- Calculating voltage gain from the VTC curve.
- Understanding dynamic energy consumption using E = ½CV².
- Analysing the trade-off between energy consumption and circuit performance.
- Understanding the impact of reduced supply voltage on charging and discharging behaviour.

**2. Process Variation**

- Understanding ideal and actual mask dimensions.
- Studying how fabrication variations affect transistor dimensions.
- Understanding the influence of W/L ratio on drain current.
- Studying oxide thickness (tox) and its relationship with drain current.
- Understanding the impact of transistor strength variations.
- Comparing strong PMOS/weak NMOS and weak PMOS/strong NMOS configurations.
- Analysing switching threshold variations using SKY130 transistor models.

**Practical Learning:**

Performed SPICE simulations using different supply voltages and transistor sizing combinations.

Compared inverter gain, switching threshold, and output characteristics to understand the impact of power supply and process variations.

[Go to Day 5 README →](Day%205%20-%20Power%20Supply%20and%20Device%20Variations/readme.md)

---

## Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Ubuntu | Linux simulation environment |
| NGSPICE | SPICE circuit simulation |
| SKY130 PDK | CMOS transistor models |
| SPICE Netlists | Circuit description and simulation setup |
| VTC Analysis | Studying inverter input-output characteristics |
| Waveform Viewer | Analysing simulation results |

---

## Key Concepts Explored

During this five-day learning journey, I explored the following important CMOS design concepts:

- MOSFET operating regions and device characteristics.
- Threshold voltage and body effect.
- Velocity saturation.
- CMOS inverter operation.
- Voltage Transfer Characteristics (VTC).
- Switching threshold voltage (Vm).
- Transistor sizing and W/L ratio.
- Rise time, fall time, and propagation delay.
- Noise Margin High and Noise Margin Low.
- Power supply scaling and energy consumption.
- Process variations and fabrication effects.
- Trade-offs between power, performance, and reliability.

---

## Overall Learning Outcomes

By completing these five days of CMOS circuit design studies and practical simulations, I gained an understanding of:

1. The fundamental working principles of NMOS and PMOS transistors.
2. How CMOS inverters operate and how their VTC curves are analysed.
3. How transistor sizing influences switching threshold and circuit delay.
4. How noise margins determine the reliability of digital logic levels.
5. How supply voltage variations affect power consumption and performance.
6. How fabrication-related process variations influence transistor characteristics.
7. How to create SPICE netlists and perform DC simulations using NGSPICE.
8. How to interpret simulation results and relate theoretical concepts to practical circuit behaviour.

---

## Conclusion

These five days provided a strong foundation in CMOS circuit design, starting from individual MOSFET characteristics and progressing towards CMOS inverter analysis and practical SPICE simulations.

By combining theoretical understanding with hands-on simulations, I learned how transistor dimensions, supply voltage, noise, and process variations influence the overall behaviour of CMOS circuits.

This repository serves as a record of my learning, simulation experiments, observations, and understanding of fundamental CMOS design principles.
