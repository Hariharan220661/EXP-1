## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:*Hariharan M* |  | **Reg. No.:*26015112* |  |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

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

<img width="1055" height="535" alt="Screenshot 2026-12-05 165847" src="https://github.com/user-attachments/assets/4fda4156-1d94-4e1f-bd5b-3a84f50802a3" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1057" height="550" alt="Screenshot 2026-12-05 165947" src="https://github.com/user-attachments/assets/40b4204a-fb2c-409e-9bb8-3f1fdf577508" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### CALCULATION
### A. KVL 

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.



<img width="523" height="552" alt="Screenshot 2026-12-05 170134" src="https://github.com/user-attachments/assets/0bb7e964-8f73-4da6-b4f1-8d7e80f9a14f" />

<img width="523" height="841" alt="Screenshot 2026-12-05 170202" src="https://github.com/user-attachments/assets/759fb182-b528-4b36-8c54-a9649f68dcad" />


### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.


<img width="550" height="828" alt="Screenshot 2026-12-05 170219" src="https://github.com/user-attachments/assets/a91d89a7-bea1-4ff9-9a3b-6a73682d8b9d" />

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements


<img width="362" height="457" alt="Screenshot 2026-12-05 171051" src="https://github.com/user-attachments/assets/b2224be1-adf6-4a4b-b4af-d873204254e9" />



### B. KCL – Current measurements


<img width="360" height="627" alt="Screenshot 2026-12-05 171115" src="https://github.com/user-attachments/assets/3b4315c3-5baa-419a-8068-6c6ac34399fa" />



## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
