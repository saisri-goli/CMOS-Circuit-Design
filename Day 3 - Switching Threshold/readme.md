
# Day 3 –  CMOS Switching threshold and dynamic simulations

## Index

1. [SPICE Simulations](#1-spice-simulations)
2. [Switching Threshold (VM)](#2-switching-threshold-vm)
3. [Learning Outcomes](#3-learning-outcomes)

---

# 1. SPICE Simulations

In Day 1 and Day 2, we studied the basics of SPICE simulation, MOSFET characteristics and CMOS inverter operation.

In Day 3, we continued with CMOS inverter simulations to understand its DC and transient behavior.

We created a SPICE deck containing the CMOS inverter circuit, transistor model information, component values and simulation commands.

## 1.1 CMOS Inverter SPICE Deck

The following SPICE deck describes a CMOS inverter consisting of one PMOS and one NMOS transistor.

![CMOS Inverter SPICE Deck](images/cmos_inverter_spice_deck.png)

The circuit consists of:

- One PMOS transistor (M1).
- One NMOS transistor (M2).
- A load capacitance (Cload) of 10 fF.
- A supply voltage (VDD) of 2.5 V.
- An input voltage source (VIN).

Both transistor gates are connected to the input, and their drains are connected together to form the output.

## 1.2 Understanding the Netlist

Let us understand the important statements in the SPICE deck.

### 1. MOSFET Definitions

**PMOS:**

```spice
M1 out in vdd vdd pmos W=0.375u L=0.25u
```

**NMOS:**

```spice
M2 out in 0 0 nmos W=0.375u L=0.25u
```

The MOSFET terminal order is:

```text
Mname Drain Gate Source Body Model
```

Therefore:

- M1 is the PMOS connected between VDD and the output.
- M2 is the NMOS connected between the output and ground.
- Both gates receive the same input voltage.
- Both transistors have W = 0.375 µm and L = 0.25 µm.

### 2. Load Capacitance

```spice
cload out 0 10f
```

This connects a 10 fF load capacitor between the output node and ground.

The capacitor represents the load connected to the inverter output.

### 3. Supply Voltage

```spice
Vdd vdd 0 2.5
```

This provides a DC supply voltage of 2.5 V to the circuit.

### 4. Input Voltage

```spice
Vin in 0 2.5
```

This defines the input voltage source.

The DC sweep command below varies the input voltage during DC analysis.

### 5. Operating Point Analysis

```spice
.op
```

This calculates the DC operating point of the circuit.

### 6. DC Sweep Analysis

```spice
.dc Vin 0 2.5 0.05
```

This command performs a DC sweep of the input voltage.

- Starting voltage = 0 V
- Ending voltage = 2.5 V
- Voltage increment = 0.05 V

By varying VIN, we can observe how VOUT changes and obtain the Voltage Transfer Characteristic (VTC).

### 7. Including the Model Library

```spice
.LIB "tsmc_025um_model.mod" CMOS_MODELS
```

This includes the required CMOS transistor models from the model library.

The selected model section provides the electrical characteristics used by SPICE to simulate the PMOS and NMOS devices.

### 8. End of Simulation Deck

```spice
.end
```

This indicates the end of the SPICE netlist.

## 1.3 Voltage Transfer Characteristic Simulation

After creating the SPICE deck, we execute the simulation using NGSPICE in Ubuntu.

The DC sweep varies VIN from 0 V to 2.5 V in steps of 0.05 V.

We plot the output voltage against the input voltage to obtain the CMOS inverter Voltage Transfer Characteristic.

![CMOS Inverter VTC](images/cmos_inverter_vtc.png)

### Observations

- When VIN is LOW, the PMOS is ON and the NMOS is OFF. Therefore, VOUT is HIGH.
- When VIN is HIGH, the NMOS is ON and the PMOS is OFF. Therefore, VOUT is LOW.
- During the transition region, both transistors conduct.
- The output voltage decreases as the input voltage increases.

The VTC helps us understand the switching behavior and noise margins of the CMOS inverter.

## 1.4 Transient Response – VOUT vs Time

Next, we study the transient response of the CMOS inverter.

Unlike DC analysis, transient analysis studies how the output voltage changes with time when the input voltage changes.

For transient simulation, the input source is generally defined using a pulse waveform, and a transient analysis command is used.

Example:

```spice
Vin in 0 PULSE(0 2.5 0 10p 10p 5n 10n)
```

The transient analysis is performed using a command such as:

```spice
.tran 10p 50n
```

Here:

- 10 ps represents the simulation time step.
- 50 ns represents the total simulation duration.

We then plot the input and output waveforms against time.

![CMOS Inverter Transient Response](images/cmos_inverter_transient_response.png)

### Observations

- When VIN changes from LOW to HIGH, VOUT changes from HIGH to LOW.
- When VIN changes from HIGH to LOW, VOUT changes from LOW to HIGH.
- The output does not change instantaneously because of the load capacitance and transistor switching characteristics.

This analysis helps us understand the switching delays of the CMOS inverter.

---

# 2. Switching Threshold (VM)

The switching threshold is an important parameter used to evaluate the static behavior and robustness of a CMOS inverter.

## 2.1 Introduction to Switching Threshold

The switching threshold (VM) is defined as the input voltage at which the input voltage and output voltage are equal.

Therefore:

$$
\[
V_{IN}=V_{OUT}=V_M
\]
$$

At this operating point, both NMOS and PMOS transistors are ON and conduct current.

The current flowing through the PMOS is equal in magnitude and opposite in reference direction to the NMOS current.

$$
\[
I_{DSP}=-I_{DSN}
\]
$$

Or,

$$
I_{DSP}+I_{DSN}=0
$$

During the transition region, both transistors conduct simultaneously, resulting in short-circuit current from VDD to ground.

The switching threshold determines the balance between the pull-up and pull-down strengths of the inverter.

## 2.2 Derivation of Switching Threshold

To calculate the switching threshold, we apply the current-balance condition at the switching point.

At VM:

$$
\[
V_{IN}=V_{OUT}=V_M
\]
$$

Both NMOS and PMOS are considered to be operating in saturation for the derivation shown.

Using the drain current equations:

**NMOS current:**

$$
\[
I_{DSN}=K_n
\left[
(V_M-V_{TN})V_{DSATN}
-\frac{V_{DSATN}^{2}}{2}
\right]
\]
$$

**PMOS current magnitude:**

$$
\[
|I_{DSP}|=K_p
\left[
(V_{DD}-V_M-|V_{TP}|)V_{DSATP}
-\frac{V_{DSATP}^{2}}{2}
\right]
\]
$$

Since the current magnitudes are equal:

$$
\[
|I_{DSP}|=I_{DSN}
\]
$$

Equating the two expressions and rearranging gives:

$$
\[
V_M=\frac{R\cdot V_{DD}}{1+R}
\]
$$

Where:

$$
\[
R=\frac{K_p\cdot V_{DSATP}}
{K_n\cdot V_{DSATN}}
\]
$$

Considering the transistor dimensions:

$$
\[
K_n=K_n'\left(\frac{W_n}{L_n}\right)
\]
$$

$$
\[
K_p=K_p'\left(\frac{W_p}{L_p}\right)
\]
$$

Therefore:

$$
\[
R=
\frac{
\left(\frac{W_p}{L_p}\right)K_p'V_{DSATP}
}{
\left(\frac{W_n}{L_n}\right)K_n'V_{DSATN}
}
\]
$$

This shows that the switching threshold depends on the relative strengths of the PMOS and NMOS transistors.

### Switching Threshold Derivation

![Switching Threshold VM Derivation](images/switching_threshold_vm_derivation.png)

**Observation:**

- When PMOS and NMOS strengths are balanced, the switching threshold is approximately half of VDD.
- Increasing PMOS strength shifts VM towards a higher voltage.
- Increasing NMOS strength shifts VM towards a lower voltage.

## 2.3 Calculating PMOS and NMOS W/L Ratio

From the switching threshold equation:

$$
\[
V_M=\frac{R\cdot V_{DD}}{1+R}
\]
$$

We rearrange:

$$
\[
R=\frac{V_M}{V_{DD}-V_M}
\]
$$

Substituting the expression for R:

$$
\[
\frac{V_M}{V_{DD}-V_M}
=
\frac{
\left(\frac{W_p}{L_p}\right)K_p'V_{DSATP}
}{
\left(\frac{W_n}{L_n}\right)K_n'V_{DSATN}
}
\]
$$

Rearranging to calculate the required W/L ratio:

$$
\[
\boxed{
\frac{(W_p/L_p)}{(W_n/L_n)}
=
\frac{
K_n'V_{DSATN}V_M
}{
K_p'V_{DSATP}(V_{DD}-V_M)
}
}
\]
$$

This equation helps us determine the required PMOS-to-NMOS sizing ratio for a desired switching threshold.

### W/L Ratio Calculation

![PMOS NMOS W/L Calculation](images/wp_lp_wn_ln_calculation.png)

Using this relationship, we can modify the PMOS width while keeping the NMOS dimensions and channel lengths fixed.

We then simulate the inverter for different PMOS-to-NMOS sizing ratios and observe the resulting switching threshold.

## 2.4 Effect of W/L Ratio on Rise and Fall Delay

The switching behavior of a CMOS inverter depends on the relative strengths of the PMOS and NMOS transistors.

To understand this, we keep the NMOS dimensions constant and gradually increase the PMOS width.

The following ratios are considered:

1. Wp/Lp = Wn/Ln
2. Wp/Lp = 2 × Wn/Ln
3. Wp/Lp = 3 × Wn/Ln
4. Wp/Lp = 4 × Wn/Ln
5. Wp/Lp = 5 × Wn/Ln

For each configuration:

- We modify the PMOS width.
- We keep the NMOS dimensions constant.
- We run the SPICE simulation again.
- We observe the rise delay.
- We observe the fall delay.
- We record the switching threshold VM.

### Why do rise and fall delays change?

**Rise Delay:**

When the PMOS width increases, its drive strength increases.

Therefore, the load capacitance charges faster, reducing the rise delay.

**Fall Delay:**

When the PMOS width increases, its pull-up strength also increases.

During a falling transition, the NMOS must discharge the load capacitance while competing with the PMOS pull-up current during the transition.

This can increase the fall delay.

Therefore, changing the PMOS-to-NMOS sizing ratio affects both rise and fall delays.

## 2.5 Simulation Results and Observations

The following table summarizes the results obtained by changing the PMOS-to-NMOS W/L ratio.

### Comparison Table

![CMOS Inverter Delay and Switching Threshold Comparison](images/inverter_delay_comparison.png)

| PMOS W/L Ratio | NMOS W/L Multiple | Rise Delay | Fall Delay | VM |
|---|---:|---:|---:|---:|
| Wp/Lp | 1 × Wn/Ln | 148 ps | 71 ps | 0.99 V |
| Wp/Lp | 2 × Wn/Ln | 80 ps | 76 ps | 1.20 V |
| Wp/Lp | 3 × Wn/Ln | 57 ps | 80 ps | 1.25 V |
| Wp/Lp | 4 × Wn/Ln | 45 ps | 84 ps | 1.35 V |
| Wp/Lp | 5 × Wn/Ln | 37 ps | 88 ps | 1.40 V |

### Observations

1. When the PMOS and NMOS W/L ratios are equal, the rise delay is 148 ps and the fall delay is 71 ps.

2. When the PMOS W/L ratio is increased to twice the NMOS W/L ratio, the rise delay reduces to 80 ps and the fall delay increases to 76 ps.

3. As the PMOS width increases further, the rise delay continues to decrease.

4. The fall delay gradually increases because the stronger PMOS pull-up opposes the output discharge during the falling transition.

5. The switching threshold VM increases as the PMOS becomes stronger relative to the NMOS.

### Important Observation

When:

$$
\[
\frac{W_p}{L_p}=2\left(\frac{W_n}{L_n}\right)
\]
$$

The rise delay and fall delay are approximately equal.

$$
\[
T_{rise}=80ps
\]
$$

$$
\[
T_{fall}=76ps
\]
$$

This configuration provides a more balanced rise and fall response.

**Why is this useful?**

In practical digital circuits, we generally want the output to rise and fall with similar delays.

A balanced inverter helps avoid excessive delay in one transition direction and improves timing symmetry.

Other sizing configurations can also be used depending on the required switching threshold, power consumption and timing specifications.

---

# 3. Learning Outcomes

Through Day 3, we learned the following concepts:

1. Created and understood a CMOS inverter SPICE deck.
2. Understood the purpose of MOSFET definitions, load capacitance, supply sources and model libraries.
3. Performed DC sweep analysis to obtain the Voltage Transfer Characteristic.
4. Understood transient simulation and the relationship between input and output waveforms over time.
5. Learned the concept of switching threshold (VM), where VIN = VOUT.
6. Derived the switching threshold equation using the current-balance condition of PMOS and NMOS.
7. Understood how transistor W/L ratios influence the switching threshold.
8. Studied the effect of PMOS sizing on rise delay and fall delay.
9. Identified a sizing configuration that provides approximately balanced rise and fall delays.

**Day 3 Outcome:** Understanding CMOS inverter SPICE simulations, switching threshold derivation, transistor sizing optimization and the effect of transistor dimensions on inverter timing performance.
