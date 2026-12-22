# Day 5 – Power Supply and Process Variation in CMOS Inverters

## Index

1. [Power Supply Variation](#1-power-supply-variation)
2. [Process Variation](#2-process-variation)
3. [Learning Outcomes](#3-learning-outcomes)

---

## 1. Power Supply Variation

Power supply variation is an important factor in CMOS circuit design. Changing the supply voltage affects the switching characteristics, gain, power consumption and overall performance of a CMOS inverter.

In this experiment, a CMOS inverter was simulated by varying the supply voltage while keeping the transistor dimensions constant.

### 1.1 SPICE Simulation

A CMOS inverter was designed with the following transistor dimensions:

- PMOS width (Wp) = 0.9375 µm
- NMOS width (Wn) = 0.375 µm
- Supply voltage (VDD) was varied from 2.5 V to 1 V.
- The transistor dimensions were kept constant during the simulation.

The purpose of this experiment was to understand how reducing the supply voltage affects the inverter's electrical characteristics.

![CMOS inverter with different supply voltages](images/supply_voltage_variation.png)

### 1.2 Voltage Transfer Characteristics

After running the SPICE simulation, the Voltage Transfer Characteristics (VTC) were obtained for different supply voltage values.

The graph represents the relationship between the input voltage (Vin) and output voltage (Vout) for different VDD values.

![VTC curves for different supply voltages](images/supply_variation_vtc.png)

**Observations:**

- As the supply voltage decreases, the output voltage swing also decreases.
- The switching transition shifts according to the applied supply voltage.
- The inverter gain changes with the supply voltage.
- Lower supply voltage reduces the energy consumed during switching.

### 1.3 Advantages of Lower Supply Voltage

**1. Increase in voltage gain**

From the VTC curves, the transition slope becomes steeper when moving towards the lower supply voltage operating point in the measured examples.

The gain is calculated using:

$$
A_V = \left|\frac{\Delta V_{OUT}}{\Delta V_{IN}}\right|
$$

A steeper VTC transition indicates a higher voltage gain magnitude.

**2. Reduction in switching energy**

The energy consumed during charging of the load capacitance is:

$$
E = \frac{1}{2}CV_{DD}^{2}
$$

Since energy is proportional to the square of the supply voltage, reducing VDD significantly reduces switching energy.

For example, comparing 2.5 V and 0.5 V:

$$
E_{2.5} = \frac{1}{2}C(2.5)^2
$$

$$
E_{0.5} = \frac{1}{2}C(0.5)^2
$$

Percentage reduction:

$$
\text{Reduction} =
\left(1-\frac{0.5^2}{2.5^2}\right)\times100
$$

$$
\boxed{\text{Energy Reduction}=96\%}
$$

Thus, reducing the supply voltage provides significant energy savings.

### 1.4 Performance Impact

Although reducing VDD provides energy savings, it also introduces performance limitations.

- At very low supply voltages, the available voltage swing becomes smaller.
- The transistors have less overdrive voltage.
- The charging and discharging capability of the inverter decreases.
- The output may not reach its required logic levels within the desired time.

Therefore, reducing the supply voltage involves a trade-off between power consumption and circuit performance.

### 1.5 Gain Calculation 

We observe this by running the simulation in ubuntu 
<img width="1603" height="892" alt="lab 1" src="https://github.com/user-attachments/assets/ff83a3ce-b393-417b-b7a9-37652a43df56" />

The gain of the inverter was calculated from the VTC curve by selecting two points in the transition region.

The magnitude of gain is:

$$
A_V = \left|\frac{V_{OUT2}-V_{OUT1}}
{V_{IN2}-V_{IN1}}\right|
$$

**Case 1: First operating point**

From the simulation:

- VOUT1 = 1.69 V
- VOUT2 = 0.0975 V
- VIN1 = 0.783099 V
- VIN2 = 0.987324 V

$$
A_V = \frac{1.69-0.0975}
{0.987324-0.783099}
$$

$$
\boxed{A_V \approx 7.80}
$$

![Gain calculation at first operating point](images/gain_calculation_1_8v.png)

**Case 2: Second operating point**

From the simulation:

- VOUT1 = 1.165 V
- VOUT2 = 0.03 V
- VIN1 = 0.559155 V
- VIN2 = 0.683099 V

$$
A_V = \frac{1.165-0.03}
{0.683099-0.559155}
$$

$$
\boxed{A_V \approx 9.16}
$$

![Gain calculation at second operating point](images/gain_calculation_1_2v.png)

**Observation:**

The calculated gain increases from approximately 7.80 to 9.16.

This corresponds to an increase of approximately 17.4% between these two measured operating points.

The calculation gives the average slope between the selected points. It approximates the local gain when the points are selected sufficiently close to the transition region.

---

## 2. Process Variation

Process variation occurs during semiconductor fabrication due to variations in manufacturing parameters.

These variations affect transistor dimensions, oxide thickness, threshold voltage and other device characteristics.

As a result, the electrical behaviour of fabricated CMOS circuits may differ from the ideal design.

### 2.1 Mask Variation

During fabrication, photolithography is used to transfer the designed transistor patterns onto the wafer.

The ideal mask dimensions may differ from the actual fabricated dimensions due to lithography and etching variations.

![Ideal mask versus actual mask](images/process_variation_mask.png)

**Observations:**

- The ideal mask has accurately defined width and length.
- The actual fabricated mask may have dimensional deviations.
- These variations affect the effective channel width (W) and channel length (L).
- Changes in W/L affect the drain current of the MOS transistor.

The drain current in the linear region can be expressed as:

$$
I_D = \mu C_{ox}\frac{W}{L}
\left[(V_{GS}-V_T)V_{DS}
-\frac{V_{DS}^{2}}{2}\right]
$$

From the equation:

- Increasing W generally increases the drain current.
- Increasing L generally decreases the drain current.
- Therefore, variations in the fabricated transistor dimensions affect its current-driving capability.

### 2.2 Oxide Thickness Variation

<img width="1070" height="518" alt="Screenshot 2026-12-22 065206" src="https://github.com/user-attachments/assets/d2ef1193-7735-4419-b139-96a26056686c" />

Oxide thickness is another important fabrication parameter.

The gate oxide capacitance per unit area is:

$$
C_{ox} = \frac{\epsilon_{ox}}{t_{ox}}
$$

Where:

- εox = Permittivity of gate oxide.
- tox = Gate oxide thickness.

From this equation, oxide capacitance is inversely proportional to oxide thickness.

**Observations:**

- If oxide thickness increases, gate oxide capacitance decreases.
- A reduction in gate oxide capacitance generally reduces the drain current for the same operating conditions.
- If oxide thickness decreases, gate oxide capacitance increases, which can increase the transistor's drive current.

Thus, oxide thickness variation influences transistor performance and CMOS inverter characteristics.

### 2.3 PMOS and NMOS Strength Variation

In this experiment, the relative strengths of PMOS and NMOS transistors were studied by changing their width-to-length ratios.

Two different configurations were considered:

**Case 1: Strong PMOS and Weak NMOS**

- PMOS width (Wp) = 1.875 µm
- NMOS width (Wn) = 0.375 µm
- Both transistor lengths = 0.15 µm.

**Case 2: Weak PMOS and Strong NMOS**

- PMOS width (Wp) = 0.375 µm
- NMOS width (Wn) = 1.875 µm
- Both transistor lengths = 0.15 µm.

By changing the relative transistor strengths, the switching point of the CMOS inverter changes.

The switching threshold is the point at which:

$$
V_{IN}=V_{OUT}=V_M
$$

At this point, both transistors conduct and their drain currents are equal in magnitude.

$$
I_{DSP}+I_{DSN}=0
$$

The switching threshold depends on the relative drive strengths of PMOS and NMOS transistors.

### 2.4 SPICE Simulation Using SKY130 Models

To analyse the process-related transistor strength variation, a CMOS inverter was simulated using the SKY130 transistor models.

The following SPICE netlist was used:

```spice
* Model Description
.param temp=27
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 W=7 L=0.15
XM2 out in 0   0   sky130_fd_pr__nfet_01v8 W=0.42 L=0.15

Cload out 0 50fF

Vdd vdd 0 1.8
Vin in 0 0

* Simulation Commands
.op
.dc Vin 0 1.8 0.01

.control
run
plot v(in) v(out)
.endc

.end
```
**Simulation Output**
<img width="1540" height="892" alt="device variations" src="https://github.com/user-attachments/assets/47fc357e-725d-4010-88e0-d6ff799d4fc9" />


**Simulation observations:**

- The SKY130 PMOS and NMOS transistor models were included in the simulation.
- The transistor dimensions were defined independently.
- A DC sweep was performed by varying Vin from 0 V to 1.8 V.
- The resulting VTC was used to observe the switching behaviour of the inverter.

From the simulated VTC, the point where Vin and Vout become equal was identified.

The switching threshold was approximately:

$$
\boxed{V_M \approx 0.988\text{ V}}
$$

The graphically identified value may show a slight difference due to cursor placement and plotting resolution.

---

## 3. Learning Outcomes

Through Day 5 experiments, I learned:

1. Understood the effect of supply voltage variation on CMOS inverter characteristics.
2. Analysed VTC curves for different supply voltage levels using SPICE.
3. Understood the relationship between supply voltage and switching energy.
4. Calculated inverter voltage gain using the slope of the VTC curve.
5. Studied the trade-off between power consumption and circuit performance.
6. Understood process variations caused by mask dimensions and fabrication inaccuracies.
7. Learned how gate oxide thickness affects oxide capacitance and transistor drain current.
8. Analysed the effect of PMOS and NMOS strength variations on inverter switching threshold.
9. Performed DC simulations using SKY130 transistor models in ngspice.
10. Understood how fabrication variations influence the electrical behaviour of CMOS circuits.

**Conclusion:**

The experiments demonstrated that CMOS inverter performance depends on both supply voltage and fabrication parameters. Optimizing the supply voltage and transistor dimensions is essential to achieve a suitable balance between power consumption, gain, switching behaviour and circuit performance.
