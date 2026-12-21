# Day 4 – Noise Margin Analysis of CMOS Inverter

## Index

1. [Noise Margin Analysis](#1-noise-margin-analysis)
2. [Learning Outcomes](#2-learning-outcomes)

---

## 1. Noise Margin Analysis

Noise margin is an important parameter in CMOS circuit design. It represents the maximum amount of unwanted noise voltage that a digital circuit can tolerate without incorrectly interpreting a logic HIGH or logic LOW signal.

### 1.1 Ideal and Practical Voltage Transfer Characteristics

![Ideal and Practical VTC](images/01_ideal_vs_practical_vtc.png)

The Voltage Transfer Characteristic (VTC) represents the relationship between input voltage (Vin) and output voltage (Vout) of a CMOS inverter.

**Ideal VTC:**
- An ideal inverter has an almost vertical transition at the switching point.
- The slope is considered infinite during the transition.
- The output changes immediately from VDD to 0.

**Practical VTC:**
- In a real CMOS inverter, the transition does not happen instantaneously.
- The VTC has a finite slope because of the actual transistor characteristics.
- The output gradually changes from VOH to VOL as the input voltage increases.

Here:
- VOH – Minimum output voltage recognized as logic HIGH.
- VOL – Maximum output voltage recognized as logic LOW.
- VIL – Maximum input voltage recognized as logic LOW.
- VIH – Minimum input voltage recognized as logic HIGH.

### 1.2 Actual Input/Output Characteristics

![Actual Inverter VTC](images/02_actual_inverter_vtc.png)

The practical VTC of a CMOS inverter is a curved characteristic rather than an ideal vertical transition.

To identify the input transition limits, we consider the points where the slope of the VTC is equal to -1.

$$
\frac{dV_{out}}{dV_{in}}=-1
$$

The two points where this condition is satisfied determine:

- **VIL:** Lower transition limit of the undefined input region.
- **VIH:** Upper transition limit of the undefined input region.

The output voltage limits are:

- **VOH:** Output HIGH voltage.
- **VOL:** Output LOW voltage.

These voltage levels are used to calculate the noise margins.

### 1.3 Noise Margin and Logic-Level Regions

![Noise Margin Regions](images/03_noise_margin_regions.png)

Noise margins are calculated using the voltage limits obtained from the VTC.

**Noise Margin High (NMH):**

The difference between the minimum output HIGH voltage and the minimum input HIGH voltage.

$$
NM_H=V_{OH}-V_{IH}
$$

**Noise Margin Low (NML):**

The difference between the maximum input LOW voltage and the maximum output LOW voltage.

$$
NM_L=V_{IL}-V_{OL}
$$

The voltage regions are classified as follows:

| Voltage range | Logic interpretation |
|---|---|
| 0 to VOL | Logic LOW |
| VOL to VIL | Valid logic LOW region |
| VIL to VIH | Undefined region |
| VIH to VOH | Valid logic HIGH region |
| VOH to VDD | Logic HIGH |

The undefined region is a voltage range where the input cannot be reliably interpreted as either logic 0 or logic 1.

### 1.4 Noise Bump Analysis

![Noise Bump Analysis](images/04_noise_margin_summary.png)

Noise margin determines how much unwanted voltage disturbance a digital signal can tolerate.

The figure illustrates three different noise bump conditions:

**Case 1 – Noise bump within NML:**
- The noise bump stays between VOL and VIL.
- The signal is still interpreted as logic 0.
- The circuit correctly recognizes the LOW signal.

**Case 2 – Noise bump within the undefined region:**
- The noise bump falls between VIL and VIH.
- The signal cannot be reliably interpreted as logic 0 or logic 1.
- The logic state becomes undefined.

**Case 3 – Noise bump within NMH:**
- The noise bump stays between VIH and VOH.
- The signal is still interpreted as logic 1.
- The circuit correctly recognizes the HIGH signal.

Therefore, a larger noise margin provides better immunity against unwanted voltage disturbances.

### 1.5 Comparison of Noise Margins for Different W/L Ratios

![Noise Margin Comparison](images/05_noise_margin_comparison.png)

The NMOS and PMOS transistor sizing affects the switching threshold and noise margins of a CMOS inverter.

By changing the PMOS width-to-length ratio while keeping the NMOS dimensions constant, we can observe how the inverter characteristics change.

The following table summarizes the observed simulation results:

| PMOS W/L ratio | NMOS W/L scaling | NMH (V) | NML (V) | Vm (V) |
|---|---|---:|---:|---:|
| Wp/Lp | Wn/Ln | 0.30 | 0.30 | 0.99 |
| Wp/Lp | 2Wn/Ln | 0.35 | 0.30 | 1.20 |
| Wp/Lp | 3Wn/Ln | 0.40 | 0.30 | 1.25 |
| Wp/Lp | 4Wn/Ln | 0.42 | 0.27 | 1.35 |
| Wp/Lp | 5Wn/Ln | 0.42 | 0.27 | 1.40 |

**Observations:**

1. As the transistor sizing ratio changes, the switching threshold (Vm) also changes.
2. NMH increases from 0.30 V to 0.42 V as the NMOS scaling factor increases.
3. NML initially remains at 0.30 V and later decreases to 0.27 V.
4. The switching threshold shifts towards a higher voltage as the relative transistor sizing changes.
5. Changing the PMOS and NMOS sizing helps control the balance between the HIGH and LOW noise margins.

The comparison shows that transistor sizing plays an important role in determining the noise immunity and switching characteristics of a CMOS inverter.

### 1.6 SPICE Simulation Output

![SPICE Noise Margin Output](images/06_spice_noise_margin_output.png)

The noise margin characteristics were also studied using SPICE simulation in the Ubuntu environment.

The simulated VTC was used to identify the voltage limits and analyse the noise margin of the CMOS inverter.

The simulation helps connect the theoretical concepts of VOH, VOL, VIH and VIL with the actual circuit behaviour.

---

## 2. Learning Outcomes

Through Day 4, I learned:

1. Understood the difference between ideal and practical Voltage Transfer Characteristics (VTC).
2. Understood how the slope of the VTC is used to identify VIL and VIH.
3. Learned the definitions and calculations of Noise Margin High (NMH) and Noise Margin Low (NML).
4. Understood the logic LOW, logic HIGH and undefined voltage regions.
5. Learned how noise disturbances affect digital signal interpretation.
6. Analysed how changing NMOS and PMOS W/L ratios affects the switching threshold and noise margins.
7. Performed SPICE simulations in Ubuntu to study the noise margin characteristics of a CMOS inverter.

**Conclusion:**

Noise margin is an important measure of the reliability of a CMOS digital circuit. Proper transistor sizing helps achieve suitable switching characteristics and adequate noise immunity, ensuring reliable logic-level operation even in the presence of unwanted noise.

