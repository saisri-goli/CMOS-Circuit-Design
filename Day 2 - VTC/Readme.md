# Day 2 – CMOS Circuit Design

## Index

1. [SPICE Simulation](#1-spice-simulation)
2. [Analysis of Voltage Transfer Characteristics](#2-analysis-of-voltage-transfer-characteristics)
3. [Conclusion](#3-conclusion)

---

# 1. SPICE Simulation

In Day 1, we understood the basics of SPICE simulation, MOSFET model parameters and the effect of transistor dimensions.

In Day 2, we continued SPICE simulations to understand the effect of transistor dimensions on drain current and explored the concept of **Velocity Saturation**.

## 1.1 Understanding Velocity Saturation

Velocity saturation is an important phenomenon observed in MOSFETs, particularly in short-channel devices.

When an electric field is applied across the channel, electrons move from source to drain.

Initially, as the electric field increases, the velocity of electrons also increases.

However, beyond a certain electric field, the electron velocity approaches a maximum value called the **Saturation Velocity**.

Even if the electric field increases further, the electron velocity cannot increase proportionally.

This phenomenon is called Velocity Saturation.

## 1.2 Effect of Width and Length on Drain Current

To understand the effect of transistor dimensions, we simulated two NMOS devices with different Width (W) and Length (L) values.

**Device 1:**
- W = 1.8 µm
- L = 1.2 µm
- Peak current ≈ 410 µA

**Device 2:**
- W = 0.375 µm
- L = 0.25 µm
- Peak current ≈ 210 µA

### Simulation Comparison

![Velocity Saturation Comparison](images/velocity_saturation_comparison.png)

### Observations

1. Initially, we simulated the NMOS device with W = 1.8 µm and L = 1.2 µm.
2. We then reduced both the width and length to W = 0.375 µm and L = 0.25 µm.
3. After changing the dimensions, we reran the simulation.
4. We observed that the peak drain current reduced from approximately 410 µA to 210 µA.

### Why does the current reduce?

The drain current depends on the transistor dimensions, particularly the W/L ratio.

When the channel dimensions are reduced, the transistor characteristics change.

In short-channel devices, velocity saturation limits the carrier velocity. Therefore, the drain current does not follow the ideal long-channel current equations.

**Observation:** Reducing the transistor dimensions changes the drain current, and velocity saturation becomes an important factor in short-channel MOSFET operation.

## 1.3 NMOS ID vs VDS Characteristics

Next, we studied the relationship between drain current (ID) and drain-to-source voltage (VDS).

For this simulation:

- VGS is kept constant for each characteristic curve.
- VDS is varied.
- Drain current is observed for different VGS values.

The resulting ID–VDS characteristics show two operating regions:

1. Linear Region – Drain current increases with VDS.
2. Saturation Region – Drain current becomes approximately constant with increasing VDS in the ideal long-channel model.

As VGS increases, the drain current also increases.

This is because a higher gate voltage creates a stronger inversion channel, allowing more current to flow.

## 1.4 NMOS ID vs VGS Characteristics

Next, we studied the relationship between drain current (ID) and gate-to-source voltage (VGS).
<img width="1597" height="831" alt="id_vds" src="https://github.com/user-attachments/assets/ab7b159c-3474-4df1-a212-52608e6c1ba4" />


For this simulation:

- VDS is kept constant.
- VGS is varied.
- Drain current is observed for different gate voltages.

When VGS is below the threshold voltage, the transistor is in the OFF or weak-inversion region.

When VGS exceeds the threshold voltage, an inversion channel is formed and the drain current increases.

The ID–VGS graph helps us understand the threshold voltage of the NMOS transistor.

## 1.5 Threshold Voltage Extraction

The threshold voltage can be estimated from the ID–VGS characteristic.

By observing the graph, we identify the region where the drain current starts increasing significantly.

We move the cursor along the tangent to the approximately linear portion of the characteristic and identify its intersection with the VGS axis.

From our simulation, the extracted threshold voltage is approximately:

**VTH = 0.77 V**

This value represents the threshold voltage obtained from the particular simulated device and model conditions.
<img width="1608" height="895" alt="id_vgs" src="https://github.com/user-attachments/assets/d2cc12a1-d222-48f4-a552-d2c54e2d4cde" />


---

# 2. Analysis of Voltage Transfer Characteristics

A CMOS inverter is one of the most fundamental building blocks in digital circuit design.

It consists of:
- One PMOS transistor connected to the positive supply (VDD).
- One NMOS transistor connected to the ground supply (VSS).
- Both gates connected together to form the input (VIN).
- Both drains connected together to form the output (VOUT).

The output is the logical complement of the input.

## 2.1 MOSFET as a Switch

For understanding digital circuit operation, a MOSFET can be approximated as a voltage-controlled switch.

### OFF Condition

When:

$$
\[
|V_{GS}| < |V_T|
\]
$$

The MOSFET is considered OFF.

It behaves approximately like an open circuit between source and drain in the ideal switch model.

### ON Condition

When:

$$
\[
|V_{GS}| > |V_T|
\]
$$

The MOSFET turns ON and provides a conducting path between source and drain.

It behaves approximately like a closed switch in the ideal switch model.

**Note:** An ON MOSFET is not a perfect short circuit. It has a finite ON resistance, and its current depends on the operating region and applied voltages.

For an NMOS, the gate voltage must be sufficiently positive relative to the source.

For a PMOS, the gate voltage must be sufficiently negative relative to the source.

## 2.2 Working of CMOS Inverter

A CMOS inverter consists of complementary NMOS and PMOS transistors.

The operation depends on the input voltage.

### Case 1: VIN = 0 V

- PMOS transistor is ON.
- NMOS transistor is OFF.
- The output is connected to VDD through the PMOS.
- The load capacitance (CL) charges.
- VOUT becomes approximately VDD.

Therefore, the output is HIGH.

### Case 2: VIN = HIGH

- NMOS transistor is ON.
- PMOS transistor is OFF.
- The load capacitance (CL) discharges through the NMOS.
- VOUT becomes approximately 0 V.

Therefore, the output is LOW.

### CMOS Inverter Operation

| Input (VIN) | PMOS | NMOS | Output (VOUT) |
|---|---|---|---|
| 0 V | ON | OFF | VDD (HIGH) |
| HIGH | OFF | ON | 0 V (LOW) |

**Observation:** A CMOS inverter produces an output that is the logical complement of its input.

## 2.3 NMOS and PMOS Output Characteristics

To analyze the CMOS inverter mathematically, we first study the output characteristics of the individual NMOS and PMOS transistors.

The two transistors share the same input and output voltages.

For the NMOS:

$$
\[
V_{GSN}=V_{IN}-V_{SS}
\]
$$

$$
\[
V_{DSN}=V_{OUT}-V_{SS}
\]
$$

For the PMOS:

$$
\[
V_{GSP}=V_{IN}-V_{DD}
\]
$$

$$
\[
V_{DSP}=V_{OUT}-V_{DD}
\]
$$

The current relationship is:

$$
\[
I_{DSP}=-I_{DSN}
\]
$$

The negative sign represents the opposite reference direction of the PMOS and NMOS drain currents.

### NMOS ID vs VDS Characteristics

For the NMOS, we plot drain current (IDSN) against drain-to-source voltage (VDSN) for different gate-to-source voltages (VGSN).

As VGSN increases, the drain current increases.

The output characteristics show the linear and saturation operating regions.

### PMOS ID vs VDS Characteristics

Similarly, we plot the PMOS drain current against its drain-to-source voltage for different gate-to-source voltages.

The PMOS characteristics are represented using negative voltage and current reference directions in the chosen convention.

As the magnitude of the PMOS gate-to-source voltage increases, the magnitude of its drain current also increases.

### Combined Characteristics

![CMOS Inverter Output Characteristics](images/cmos_inverter_output_characteristics.png)

The image shows:

- CMOS inverter circuit with NMOS and PMOS.
- NMOS IDSN vs VDSN output characteristics.
- PMOS IDSP vs VDSP output characteristics.
- Voltage relationships between VIN, VOUT, VDD and VSS.
- The relationship between the NMOS and PMOS drain currents.

These individual transistor characteristics are used to analyze the complete CMOS inverter.

## 2.4 Load-Line Analysis

After obtaining the NMOS and PMOS output characteristics, we convert them into curves using the common input and output voltages.

For each fixed input voltage (VIN):

**For NMOS:**

$$
\[
V_{GSN}=V_{IN}
\]
$$

$$
\[
V_{DSN}=V_{OUT}
\]
$$

**For PMOS:**

$$
\[
V_{GSP}=V_{IN}-V_{DD}
\]
$$

$$
\[
V_{DSP}=V_{OUT}-V_{DD}
\]
$$

Since both transistors are connected to the same output node, they must satisfy the same output voltage.

At DC equilibrium, the current flowing through the PMOS must balance the current flowing through the NMOS.

Therefore, we superimpose the corresponding NMOS and PMOS characteristics and identify their intersection.

The intersection gives the output voltage for the selected input voltage.

We repeat this process for different input voltages.

The input voltages considered are:

- VIN = 0 V
- VIN = 0.5 V
- VIN = 1 V
- VIN = 1.5 V
- VIN = 2 V

The corresponding output voltages are obtained from the intersections of the NMOS and PMOS characteristics.

## 2.5 Voltage Transfer Characteristics

The Voltage Transfer Characteristic (VTC) represents the relationship between the input voltage (VIN) and output voltage (VOUT) of a CMOS inverter.

After identifying the intersection points for different input voltages, we plot VOUT against VIN.

### Load-Line Intersections and VTC

![CMOS Inverter VTC](images/cmos_inverter_vtc.png)

The graph shows:

1. NMOS and PMOS load-line characteristics.
2. Intersection points for different input voltages.
3. Corresponding output voltages.
4. Final Voltage Transfer Characteristic curve.

### VTC Observation Table

For the simulation with VDD = 2 V, we observe the following operating conditions:

| VIN (V) | VOUT (V) | PMOS Region | NMOS Region |
|---:|---:|---|---|
| 0 | 2 | Linear | OFF |
| 0.5 | 1.5 to 2 | Linear | Saturation |
| 1 | 1 | Saturation | Saturation |
| 1.5 | 0 to 0.5 | Saturation | Linear |
| 2 | 0 | OFF | Linear |

### Explanation of Each Operating Point

**1. When VIN = 0 V**

- PMOS is ON.
- NMOS is OFF.
- Output is approximately 2 V.
- PMOS operates in the linear region.

**2. When VIN = 0.5 V**

- PMOS operates in the linear region.
- NMOS operates in saturation.
- Output voltage is between 1.5 V and 2 V.

**3. When VIN = 1 V**

- Both PMOS and NMOS operate in saturation.
- Output voltage is approximately 1 V.
- This is around the switching region of the inverter.

**4. When VIN = 1.5 V**

- PMOS operates in saturation.
- NMOS operates in the linear region.
- Output voltage is between 0 V and 0.5 V.

**5. When VIN = 2 V**

- PMOS is OFF.
- NMOS is ON.
- Output voltage is approximately 0 V.
- NMOS operates in the linear region.

**Observation:** As the input voltage increases from 0 V to 2 V, the output voltage decreases from approximately 2 V to 0 V.

This confirms the inverting behavior of the CMOS inverter.

---

# 3. Conclusion

In Day 2, we explored the effect of transistor dimensions on drain current and understood the concept of velocity saturation in short-channel MOSFETs.

We performed SPICE simulations to study the ID–VDS and ID–VGS characteristics and extracted the threshold voltage from the ID–VGS curve.

We then studied the working principle of a CMOS inverter and understood how NMOS and PMOS transistors operate for different input voltages.

Finally, we analyzed the individual NMOS and PMOS output characteristics, performed load-line analysis and identified their intersection points to obtain the Voltage Transfer Characteristic.

**Day 2 Outcome:** Understanding velocity saturation, MOSFET output characteristics, CMOS inverter operation, load-line analysis and Voltage Transfer Characteristics (VTC).
