## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** |Vishal P | **Reg. No.:** | 26008149 |
|---|---|---|---|
| **Date:** | 05-12-26| **Batch / Section:** | 26ODJ153|

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

*[ <img width="1600" height="1200" alt="straight three" src="https://github.com/user-attachments/assets/046dc413-17d1-4875-b412-63030fcda336" />
 ]*

**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 | UP  | UP  | ON | 
| 2 | UP  | DOWN| OFF|
| 3 | DOWN| UP  | OFF|
| 4 | DOWN| DOWN| ON |

## B. CROSS CONNECTION

### Circuit diagram


*[ <img width="1200" height="1600" alt="cross three" src="https://github.com/user-attachments/assets/c82ed724-b0d0-4fe7-bd56-22799a4a15c1" />
 ]*


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 | UP  | UP  | OFF|
| 2 | UP  | DOWN| ON |
| 3 | DOWN| UP  | ON |
| 4 | DOWN| DOWN| OFF|

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

*[ <img width="1912" height="1075" alt="Screenshot 2026-11-20 152723" src="https://github.com/user-attachments/assets/39f44fda-b43b-4d25-a1ab-ce74664f2941" />
 ]*
 
**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

*[ <img width="1917" height="1075" alt="Screenshot 2026-11-20 152544" src="https://github.com/user-attachments/assets/30bee139-6d3b-4d67-a3fb-d5f878bbf737" />
 ]*

**Figure 4:** Proteus simulation – cross connection

## RESULT
<img width="1912" height="932" alt="four three" src="https://github.com/user-attachments/assets/681d2479-d2e1-4b79-b05a-1bcc5e8e6137" />

<img width="1912" height="932" alt="Screenshot 2026-12-05 185739" src="https://github.com/user-attachments/assets/304f14bd-b8be-4101-a145-d989f63ed8ca" />

<img width="1916" height="920" alt="three three" src="https://github.com/user-attachments/assets/ddd8ad08-cd36-47ca-90db-cd7395d65bb0" />

<img width="1916" height="920" alt="Screenshot 2026-12-05 185715" src="https://github.com/user-attachments/assets/40a98983-f786-459b-aff0-a654198c69ab" />


Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
