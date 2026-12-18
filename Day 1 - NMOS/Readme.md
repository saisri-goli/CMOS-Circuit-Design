# Day 1 – CMOS Circuit Design

## Index

1. [Introduction to NMOS and Surface Inversion](#1-introduction-to-nmos-and-surface-inversion)
2. [NMOS Operating Regions – Linear and Saturation](#2-nmos-operating-regions--linear-and-saturation)
3. [SPICE Simulations](#3-spice-simulations)
4. [Conclusion](#4-conclusion)

---

# 1. Introduction to NMOS and Surface Inversion

An NMOS transistor consists of two heavily doped N-type regions (Source and Drain) formed inside a P-type substrate (Body).

The four terminals of an NMOS transistor are:

- **Gate (G):** Controls the formation of the channel.
- **Source (S):** Provides electrons to the channel.
- **Drain (D):** Collects electrons from the channel.
- **Body (B):** P-type substrate.

## 1.1 NMOS Working Principle

Initially, when the gate-to-source voltage (VGS) is zero, there is no conducting inversion channel between the source and drain.

The source and drain form two PN junctions with the P-type substrate.

When a positive VGS is applied:

1. The positive charge on the gate repels the positively charged holes away from the surface of the P-substrate.
2. As VGS increases, holes move away from the region beneath the gate, creating a depletion region.
3. With a further increase in VGS, electrons are attracted towards the gate-oxide and semiconductor interface.
4. When sufficient electrons accumulate, an N-type conducting channel is formed between the source and drain.

The conversion of the surface region of the P-substrate into an N-type region is called **Surface Inversion**.

The minimum gate-to-source voltage required to establish strong surface inversion is called the **Threshold Voltage (VT)**.

Below threshold voltage, the transistor does not have a strong inversion channel. Above threshold voltage, the channel becomes conductive.

## 1.2 Effect of Body Voltage (VSB)

The threshold voltage of an NMOS transistor depends on the voltage between the source and body.

We consider two cases:

| VSB = 0 V | VSB = Positive |
|---|---|
| Source and body are at the same potential. | Source is at a higher potential than the body. |
| Surface inversion occurs more easily. | More gate voltage is required for surface inversion. |
| Threshold voltage is VTO. | Threshold voltage is VTO + V1 |

Here, **VTO** represents the threshold voltage when VSB = 0.

When a positive VSB is applied, the source-body junction becomes more reverse biased. This increases the depletion charge beneath the gate.

Therefore, additional gate voltage is required to establish surface inversion.

Hence,

VT = VTO + V1

where V1 represents the additional threshold voltage due to body bias.

## 1.3 Body Effect Equation

The mathematical expression for threshold voltage considering body bias is:

VT = VTO + γ [√(2φF + VSB) − √(2φF)]

Where:

- **VT:** Threshold voltage with body bias.
- **VTO:** Threshold voltage at VSB = 0.
- **γ:** Body-effect coefficient.
- **φF:** Fermi potential.
- **VSB:** Source-to-body voltage.

**Observation:** As VSB increases, the threshold voltage increases. This phenomenon is known as the **Body Effect**.

---

# 2. NMOS Operating Regions – Linear and Saturation

An NMOS transistor operates in different regions depending on the applied gate-to-source voltage (VGS) and drain-to-source voltage (VDS).

The two important operating regions studied here are:

1. Linear Region (resistive Region)
2. Saturation Region

To understand these regions, we first consider the channel dimensions and drain current equation.

## 2.1 Channel Dimensions

The channel formed beneath the gate has two important dimensions:

- **L (Channel Length):** Distance between source and drain along the channel.
- **W (Channel Width):** Width of the channel perpendicular to its length.

The effective channel length is the actual conducting channel length after accounting for the effects near the source and drain.

![NMOS Channel Dimensions](images/channel_dimensions_xy.png)

## 2.2 Drain Current Equation

The drain current equation in the linear region is:

![Drain Current Equation](images/drain_current_equation.png)

$$
\[
I_D = \mu_n C_{ox}\frac{W}{L}
\left[(V_{GS}-V_T)V_{DS}-\frac{V_{DS}^2}{2}\right]
\]
$$

Where:

- **ID:** Drain current.
- **μn:** Electron mobility.
- **Cox:** Gate oxide capacitance per unit area.
- **W:** Channel width.
- **L:** Channel length.
- **VGS:** Gate-to-source voltage.
- **VT:** Threshold voltage.
- **VDS:** Drain-to-source voltage.

The drain current depends on the gate voltage, drain voltage, mobility, oxide capacitance and channel dimensions.

## 2.3 Linear and Saturation Conditions

The operating region can be determined using the following conditions.

**Linear Region:**

$$
\[
V_{GS}-V_{DS}>V_T
\]
$$

In this region, a continuous inversion channel exists between the source and drain.

The transistor behaves approximately like a voltage-controlled resistor.

**Saturation Region:**

$$
\[
V_{GS}-V_{DS}\leq V_T
\]
$$

In this region, the channel becomes pinched off near the drain.

The drain current becomes approximately independent of VDS in the ideal long-channel model.

The two conditions can also be written as:

- Linear: VDS < VGS − VT
- Saturation: VDS ≥ VGS − VT

## 2.4 VGS and VDS Analysis

To understand the transition between linear and saturation regions, we keep VGS constant at 1 V and VT at 0.45 V.

We gradually increase VDS and calculate VGS − VDS.

The results are tabulated below.

### Comparison Table

![VGS and VDS Comparison](images/vgs_vds_comparison_table.png)

### Linear Region

When VGS − VDS is greater than VT, the transistor operates in the linear region.

A continuous channel exists between the source and drain.

![NMOS Linear Region](images/nmos_linear_region.png)

### Saturation Region

When VGS − VDS is equal to or less than VT, the transistor enters saturation.

At the boundary, VDS = VGS − VT. As VDS increases further, pinch-off occurs near the drain.

![NMOS Saturation Region](images/nmos_saturation_region.png)

**Observation:**

For the given values:

- VGS = 1 V
- VT = 0.45 V

The transition occurs at:

$$
\[
V_{DS}=V_{GS}-V_T
\]
$$

$$
\[
V_{DS}=1-0.45=0.55V
\]
$$

Therefore:

- VDS < 0.55 V: Linear Region.
- VDS = 0.55 V: Boundary between Linear and Saturation.
- VDS > 0.55 V: Saturation Region.

---

# 3. SPICE Simulations

## 3.1 Introduction to SPICE

SPICE stands for **Simulation Program with Integrated Circuit Emphasis**.

SPICE is used to simulate electronic circuits and analyze their electrical behavior.

A circuit diagram alone is not sufficient for SPICE. It requires a textual description of the circuit called a **Netlist**, along with the necessary device models.

The netlist describes the circuit connections, component values, transistor dimensions and voltage sources.

The MOSFET model parameters describe the electrical characteristics of the transistor.

Using these inputs, SPICE performs circuit simulation and produces results such as voltage and current waveforms.

## 3.2 SPICE Netlist

The following is the NMOS circuit netlist used for the simulation:

![SPICE Netlist](images/spice_netlist.png)

```spice
M1 vdd n1 0 0 nmos W=1.8u L=1.2u

R1 in n1 55

Vdd vdd 0 2.5

Vin in 0 2.5
```

### Explanation of Netlist Components

| Component | Description |
|---|---|
| M1 | NMOS transistor |
| R1 | Resistor of 55 ohms |
| Vdd | Drain supply voltage of 2.5 V |
| Vin | Input voltage of 2.5 V |
| W | Channel width = 1.8 µm |
| L | Channel length = 1.2 µm |
| nmos | NMOS transistor model |

The MOSFET terminal order in this netlist is:

M1 Drain Gate Source Body Model

## 3.3 MOSFET Model Parameters

SPICE requires transistor model parameters to represent the electrical characteristics of the MOSFET.

Some important parameters include:

- **VTO:** Zero-body-bias threshold voltage.
- **KP:** Transconductance parameter.
- **K2:** Body-effect-related model parameter in the model being studied.
- **LAMBDA:** Channel-length modulation parameter.
- **W/L:** Transistor channel dimensions.

The model parameters and different W/L ratios are available in the provided circuit design workshop repository.

![SPICE Model Parameters](images/spice_model_parameters.png)

## 3.4 PVT Corners

PVT stands for:

- **P – Process:** Manufacturing variations in the semiconductor fabrication process.
- **V – Voltage:** Variations in the supply voltage.
- **T – Temperature:** Variations in operating temperature.

Different PVT corners represent different combinations of process, voltage and temperature conditions.

These corners help us understand how circuit performance changes under different operating conditions.

![PVT Corners](images/pvt_corners.png)

## 3.5 NGSPICE Simulation and Waveform

For the practical simulation, we use the open-source circuit design workshop repository:

[sky130CircuitDesignWorkshop – GitHub Repository](https://github.com/kunalg123/sky130CircuitDesignWorkshop)

### Simulation Procedure

1. Clone the GitHub repository.

2. Navigate to the required Day 1 simulation directory.

3. Explore the `cells` directory to understand the different transistor dimensions and SPICE model parameters.

4. Explore the `models` directory to understand the available PVT corners.

5. Run the Day 1 netlist using NGSPICE.

```bash
ngspice day1
```

6. Once the simulation is loaded, plot the current through the VDD voltage source.

```spice
plot -vdd#branch
```

### Understanding the Waveform

NGSPICE generates the waveform based on the circuit netlist and the selected transistor model.

- The X-axis represents the simulation variable.
- The Y-axis represents the plotted current.
- Clicking on any point of the waveform displays the corresponding X and Y values in the terminal.

This allows us to examine the simulation results and understand the electrical behavior of the circuit.

![NGSPICE Simulation Waveform](images/ngspice_waveform.png)

---

# 4. Conclusion

In Day 1, we studied the fundamental working principles of an NMOS transistor and understood how a conducting channel is formed through surface inversion.

We explored the effect of body voltage on threshold voltage and understood the body effect.

We also studied the linear and saturation operating regions, derived the drain current equation and analyzed the transition between the two regions by varying VDS while keeping VGS constant.

Finally, we were introduced to SPICE simulations, transistor model parameters, PVT corners and NGSPICE. We created a netlist, simulated the circuit and analyzed the resulting waveform.

**Day 1 Outcome:** Understanding NMOS operation, MOSFET operating regions, threshold voltage, body effect and the basics of SPICE-based circuit simulation.
