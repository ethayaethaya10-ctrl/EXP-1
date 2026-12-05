## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |Ethaya E  | **Reg. No.:** | 26018330 |
|---|---|---|---|
| **Date:** |05-12-2026 | **Batch / Section:** |26ODJ102 |
.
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
<img width="1080" height="638" alt="What 5" src="https://github.com/user-attachments/assets/3ea85092-8fc1-4e29-bc7f-e146e19541ac" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1080" height="632" alt="What 6" src="https://github.com/user-attachments/assets/f444c1d9-bc5f-4c50-a822-5b3616a7de69" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1017" height="641" alt="Screenshot 2026-12-05 100406" src="https://github.com/user-attachments/assets/12cda302-3153-4a24-8e5e-87698a3ab7c1" />



**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1030" height="712" alt="Screenshot 2026-12-05 100429" src="https://github.com/user-attachments/assets/3a2bb4c4-465b-49cb-81a2-3a9470767cca" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 20 | 30 | 50| 100|
| Practical | 100| 20 | 30 | 50 | 100 |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoretical | 12 | 0.60 | 0.20  | 0.133 | 0.267 | 0.60 |
| Practical | 12  | 0.60 | 0.20 | 0.133 | 0.267 | 0.60 |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1080" height="1107" alt="what 2" src="https://github.com/user-attachments/assets/dd332826-717f-48eb-af85-d4d5b8d270ef" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1080" height="627" alt="what 3" src="https://github.com/user-attachments/assets/fca624f8-f48d-4ee0-86cc-39286457b26b" />
<img width="1080" height="645" alt="what 4" src="https://github.com/user-attachments/assets/dcc50d2b-26b1-44d6-aa02-f34938f9a28f" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
