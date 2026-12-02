## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | VARSHA S  | **Reg. No.:** | 212225040482 |
|---|---|---|---|
| **Date:** |2/12/2026 | **Batch / Section:** |26OD2200 |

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


<img width="1600" height="1522" alt="WhatsApp Image 2026-12-02 at 8 58 22 PM" src="https://github.com/user-attachments/assets/2751f41f-19ac-4135-805a-56cef48a98eb" />



**Figure 1:** KVL verification circuit

### B. KCL circuit diagram



<img width="1035" height="777" alt="WhatsApp Image 2026-12-02 at 8 58 43 PM" src="https://github.com/user-attachments/assets/62d3a311-7310-4ee8-bc36-96eeedcf3d07" />




**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation


<img width="1902" height="981" alt="Screenshot 2026-12-01 214026" src="https://github.com/user-attachments/assets/48826a54-488f-40fd-bd33-df70033f6a75" />



**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation



<img width="1902" height="977" alt="Screenshot 2026-12-01 220039" src="https://github.com/user-attachments/assets/747bd8a9-864f-4ebf-af5e-323572d99bca" />




**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements


<img width="1080" height="291" alt="WhatsApp Image 2026-12-02 at 9 07 50 PM" src="https://github.com/user-attachments/assets/cd03a3d9-3ea2-4d8a-b4ff-d20bac46e78e" />



### B. KCL – Current measurements



<img width="1280" height="487" alt="WhatsApp Image 2026-12-02 at 9 08 07 PM" src="https://github.com/user-attachments/assets/1bf970f9-c0f6-4dcb-96d8-a626e8efc40d" />



## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.


<img width="1080" height="847" alt="WhatsApp Image 2026-12-02 at 9 08 07 PM (1)" src="https://github.com/user-attachments/assets/de7cbecc-7c2d-422b-9743-d47a144b3f39" />




**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.


<img width="1080" height="1159" alt="WhatsApp Image 2026-12-02 at 9 08 08 PM" src="https://github.com/user-attachments/assets/ba0765cc-e2ad-4cc3-848a-124afda8f056" />


<img width="989" height="1280" alt="WhatsApp Image 2026-12-02 at 9 08 08 PM (1)" src="https://github.com/user-attachments/assets/f1e4d8be-8f02-42d7-a1bd-4a426d5223cf" />




**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
