## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | ETHAYA E | **Reg. No.:** |26018330  |
|---|---|---|---|
| **Date:** | 05-12-2026 | **Batch / Section:** | 260DJ102 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1080" height="638" alt="What 5" src="https://github.com/user-attachments/assets/4fc8dc0f-9008-4d8d-80ad-34e466f4b9f1" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1080" height="632" alt="What 6" src="https://github.com/user-attachments/assets/b7619bb3-1b9a-4a55-91dd-1fd69a95492d" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="1017" height="641" alt="Screenshot 2026-12-05 100406" src="https://github.com/user-attachments/assets/0d328eec-7cfe-4fe8-ab4a-5cbe48636e09" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1030" height="712" alt="Screenshot 2026-12-05 100429" src="https://github.com/user-attachments/assets/ae4a9f30-ed75-4bd3-8f96-7037cf808085" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 20 | 30  | 50| 100|
| Practical |100 |20 |30 |50 |100 |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 12| 0.60|0.20 |0.133 |0.267 |0.60 |
| Practical | 12 | 0.60| 0.20| 0.133| 0.267| 0.60|

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1080" height="1107" alt="what 2" src="https://github.com/user-attachments/assets/c4840feb-34c4-4f4b-b57e-2e70880ad32f" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1080" height="627" alt="what 3" src="https://github.com/user-attachments/assets/43b985be-6482-4b5b-8c8c-2875b3884928" />

<img width="1080" height="627" alt="what 3 - Copy" src="https://github.com/user-attachments/assets/79bd499d-8e9f-4cd8-9140-8db8aa082d3b" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
