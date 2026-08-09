# Wire Documentation — File 3 of 4

**Scope:** Wires 230, 243, 249, 255, 262, 269, 464, 465, 466, 467, 468, 469, 470, 471, 472, 473, 474
**Rebuild rules applied:** reformatting, deduplication, and label renumbering only — no wiring changed. All merged detail pulled from `Wire_summary_1..4.md`; paths restyled to a clean per-wire `P01, P02…` sequence with the original dotted code preserved in `<sub>diagram ref: …</sub>`. Tables are byte-for-byte identical to the sources.

---

### Wire 230 — ALARM

**P01 — Alarm Feeder to Sheet 301**  ·  <sub>diagram ref: 160.Q.4.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Relay Aux Contact | -420K5 | 21→22 (NC) |
| 318 | Wire 230 (ALARM) — continues to Sheet 301 | — | — |

---

### Wire 243 — ES_LP01
*E-stop series-loop segment: upstream Wire 228 (ES_LCP01, File 2) → downstream Wire 249 (ES_LP02).*

**P01 — Sheet 321 E-Stop Loop → Wire 243 (ES_LP01)**  ·  <sub>diagram ref: 159.A.2.3.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 321 | Terminal (External) | -X4 | 73 |
| 321 | Terminal (Internal) | -X4 | 1 |
| 321 | Emergency Stop PB | -321ES2 (072-HS-33002A) | 1→2 (NC) |
| 321 | Terminal (Internal) | -X4 | 2 |
| 321 | Terminal (External) | -X4 | 74 |
| 322 | Wire 243 (ES_LP01) | — | — |

---

### Wire 249 — ES_LP02
*E-stop series-loop segment: upstream Wire 243 (ES_LP01) → downstream Wire 255 (ES_LP03).*

**P01 — Sheet 322 E-Stop Loop → Wire 249 (ES_LP02)**  ·  <sub>diagram ref: 159.A.2.3.D</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 322 | Terminal (External) | -X4 | 85 |
| 322 | Terminal (Internal) | -X4 | 1 |
| 322 | Emergency Stop PB | -322ES2 | 1→2 (NC) |
| 322 | Terminal (Internal) | -X4 | 2 |
| 322 | Terminal (External) | -X4 | 86 |
| 323 | Wire 249 (ES_LP02) | — | — |

---

### Wire 255 — ES_LP03
*E-stop series-loop segment: upstream Wire 249 (ES_LP02) → downstream Wire 262 (ES_LP04).*

**P01 — Sheet 323 E-Stop Loop → Wire 255 (ES_LP03)**  ·  <sub>diagram ref: 159.A.2.3.E</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 323 | Terminal (External) | -X4 | 97 |
| 323 | Terminal (Internal) | -X4 | 1 |
| 323 | Emergency Stop PB | -323ES2 | 1→2 (NC) |
| 323 | Terminal (Internal) | -X4 | 2 |
| 323 | Terminal (External) | -X4 | 98 |
| 324 | Wire 255 (ES_LP03) | — | — |

---

### Wire 262 — ES_LP04
*E-stop series-loop segment: upstream Wire 255 (ES_LP03) → downstream Wire 464 (ES_LP05).*

**P01 — Sheet 324 E-Stop Loop → Wire 262 (ES_LP04)**  ·  <sub>diagram ref: 159.A.2.3.F</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 324 | Terminal (External) | -X4 | 109 |
| 324 | Terminal (Internal) | -X4 | 1 |
| 324 | Emergency Stop PB | -324ES2 | 1→2 (NC) |
| 324 | Terminal (Internal) | -X4 | 2 |
| 324 | Terminal (External) | -X4 | 110 |
| 325 | Wire 262 (ES_LP04) | — | — |

---

### Wire 269 — ES_LP10
*E-stop series-loop segment: upstream Wire 464 (ES_LP05); terminates at safety relay -390K3 A1 (Sheet 390).*

**P01 — Sheet 331 E-Stop Loop → Wire 269 (ES_LP10)**  ·  <sub>diagram ref: 159.A.2.3.H</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 331 | Terminal (External) | -X4 | 119 |
| 331 | Terminal (Internal) | -X4 | 1 |
| 331 | Emergency Stop PB | -331ES2 | 1→2 (NC) |
| 331 | Terminal (Internal) | -X4 | 2 |
| 331 | Terminal (External) | -X4 | 120 |
| 390 | Wire 269 (ES_LP10) | — | — |

**P02 — Safety Relay Termination (Sheet 390)**  ·  <sub>diagram ref: 159.A.2.3.I</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 390 | Wire 269 (ES_LP10) | — | — |
| 390 | Emergency Stop Safety Relay Coil | -390K3 | A1 |

---

### Wire 464 — ES_LP05
*E-stop series-loop segment: upstream Wire 262 (ES_LP04) → downstream Wire 269 (ES_LP10).*

**P01 — Sheet 325 E-Stop Loop → Wire 464 (ES_LP05)**  ·  <sub>diagram ref: 159.A.2.3.G</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 325 | Terminal (External) | -X4 | 121 |
| 325 | Terminal (Internal) | -X4 | 1 |
| 325 | Emergency Stop PB | -325ES2 | 1→2 (NC) |
| 325 | Terminal (Internal) | -X4 | 2 |
| 325 | Terminal (External) | -X4 | 122 |
| 331 | Wire 464 (ES_LP05) | — | — |

---

### Wire 465 — AUTO_ESD_IF_1
*orig 999 — renumbered.*
*Drive leg of the -330K2 ECS-extern coil loop; return leg is Wire 466 (AUTO_ESD_IF_2).*

**P01 — Auto ESD Relay Output to ECS Extern Coil**  ·  <sub>diagram ref: 999.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 330 | Auto ESD Signal SIS to SIL3 Relay | 072-XS-31853 | Leftmost Terminal |
| 330 | Terminal | -X6 | 1 |
| 330 | ECS Extern Relay Coil | -330K2 | A1 |

---

### Wire 466 — AUTO_ESD_IF_2
*orig 998 — renumbered.*
*Return leg of the -330K2 ECS-extern coil loop; drive leg is Wire 465 (AUTO_ESD_IF_1).*

**P01 — ECS Extern Coil Return to Auto ESD Relay**  ·  <sub>diagram ref: 998.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 330 | ECS Extern Relay Coil | -330K2 | A2 |
| 330 | Terminal | -X6 | 2 |
| 330 | Auto ESD Signal SIS to SIL3 Relay | 072-XS-31853 | Middle Terminal |

---

### Wire 467 — AO_WINCH
*orig 993 — renumbered.*
*Winch solenoid -072-SDY-31309A chassis PE ground runs on a separate wire (F1 path 109.B.5.A).*

**P01 — Proportional Solenoid Winch Drive & Return Circuit**  ·  <sub>diagram ref: 993.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 309 | Proportional Valve Module 750-632 (%QW4 AO_WINCH) | -400D5.2 | 6 |
| 309 | Terminal (External) | -X4 | 19 |
| 309 | Terminal (Internal) | -X4 | 1 |
| 309 | Proportional Solenoid Winch | -072-SDY-31309A | 2 |
| 309 | Proportional Solenoid Winch | -072-SDY-31309A | 3 |
| 309 | Proportional Valve Module 750-632 | -400D5.2 | 7 |

**P02 — Solenoid Shield / Ground Loop Connection**  ·  <sub>diagram ref: 993.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 309 | Proportional Solenoid Winch | -072-SDY-31309A | 1 |
| 309 | Terminal (Internal) | -X4 | 3 |
| 309 | Terminal (External) | -X4 | 21 |
| 309 | Proportional Valve Module 750-632 | -400D5.2 | 14 & 15 |

---

### Wire 468 — AI_POSITION_WINCH
*orig 992 — renumbered.*
*Winch position sensor -072-ZE-31309A chassis PE ground runs on a separate wire (F1 path 109.B.5.B).*

**P01 — Winch Position Feedback Signal**  ·  <sub>diagram ref: 992.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 309 | Position Winch Sensor | -072-ZE-31309A | 2 |
| 309 | Terminal (Internal) | -X4 | 4 |
| 309 | Terminal (External) | -X4 | 22 |
| 309 | 4CH Analog Input Module (%IW13 AI_POSITION_WINCH) | -400D6.1 | 7 & 8 |

**P02 — Winch Position Sensor Return / Common**  ·  <sub>diagram ref: 992.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 309 | Position Winch Sensor | -072-ZE-31309A | 3 |
| 309 | Terminal (Internal) | -X4 | 5 |
| 309 | Terminal (External) | -X4 | 23 |
| 309 | 4CH Analog Input Module | -400D6.1 | 15 |

---

### Wire 469 — AO_GW_LUFFING
*orig 991 — renumbered.*
*Luffing solenoid -072-SDY-31055A chassis PE ground runs on a separate wire (F1 path 109.B.6.A).*

**P01 — Proportional Solenoid Luffing Drive & Return Circuit**  ·  <sub>diagram ref: 991.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Proportional Valve Module 750-632 (%QWX2 AO_GW_LUFFING) | -400D5.1 | 6 |
| 310 | Terminal (External) | -X5 | 1 |
| 310 | Terminal (Internal) | -X5 | 1 |
| 310 | Proportional Solenoid Luffing | -072-SDY-31055A | 2 |
| 310 | Proportional Solenoid Luffing | -072-SDY-31055A | 3 |
| 310 | Terminal (Internal) | -X5 | 2 |
| 310 | Terminal (External) | -X5 | 2 |
| 310 | Proportional Valve Module 750-632 | -400D5.1 | 7 |

**P02 — Solenoid Shield / Ground Loop Connection**  ·  <sub>diagram ref: 991.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Proportional Solenoid Luffing | -072-SDY-31055A | 1 |
| 310 | Terminal (Internal) | -X5 | 3 |
| 310 | Terminal (External) | -X5 | 3 |
| 310 | Proportional Valve Module 750-632 | -400D5.1 | 14 & 15 |

---

### Wire 470 — AO_GW_TELESCOPING
*orig 990 — renumbered.*
*Extracted from the 991 (AO_GW_LUFFING) section in F4 — presented here as its own wire.*
*Telescoping solenoid -072-SDY-31057A chassis PE ground runs on a separate wire (F1 path 109.B.6.C).*

**P01 — Proportional Solenoid Telescoping Drive & Return Circuit**  ·  <sub>diagram ref: 990.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Proportional Valve Module 750-632 (%QWX8 AO_GW_TELESCOPING) | -400D5.3 | 6 |
| 310 | Terminal (External) | -X5 | 4 |
| 310 | Terminal (Internal) | -X5 | 7 |
| 310 | Proportional Solenoid Telescoping | -072-SDY-31057A | 2 |
| 310 | Proportional Solenoid Telescoping | -072-SDY-31057A | 3 |
| 310 | Terminal (Internal) | -X5 | 8 |
| 310 | Terminal (External) | -X5 | 5 |
| 310 | Proportional Valve Module 750-632 | -400D5.3 | 7 |

**P02 — Solenoid Shield / Ground Loop Connection**  ·  <sub>diagram ref: 990.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Proportional Solenoid Telescoping | -072-SDY-31057A | 1 |
| 310 | Terminal (Internal) | -X5 | 9 |
| 310 | Terminal (External) | -X5 | 6 |
| 310 | Proportional Valve Module 750-632 | -400D5.3 | 14 & 15 |

---

### Wire 471 — AI_LUFFING_LEVER
*orig 989 — renumbered.*
*Luffing-lever pot -072-ZE-31055A is supplied on terminal 2 by Wire 160 (F2 path 160.D).*

**P01 — Luffing Lever Signal Input**  ·  <sub>diagram ref: 989.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Lever Luffing Potentiometer | -072-ZE-31055A | 1 |
| 310 | Terminal (Internal) | -X5 | 10 |
| 310 | Terminal (External) | -X5 | 7 |
| 310 | 4CH Analog Input Module 750-468 (%IW6 AI_LUFFING_LEVER) | -400D5.4 | 1 |

---

### Wire 472 — AI_SLEWING_LEVER
*orig 988 — renumbered.*
*Slewing-lever pot -072-ZE-31056A is supplied on terminal 2 by Wire 160 (F2 path 160.E).*

**P01 — Slewing Lever Signal Input**  ·  <sub>diagram ref: 988.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Lever Slewing Potentiometer | -072-ZE-31056A | 1 |
| 310 | Terminal (Internal) | -X5 | 13 |
| 310 | Terminal (External) | -X5 | 10 |
| 310 | 4CH Analog Input Module 750-468 (%IW7 AI_SLEWING_LEVER) | -400D5.4 | 5 |

---

### Wire 473 — AI_TELESCOPING_LEVER
*orig 987 — renumbered.*
*Telescoping-lever pot -072-ZE-31057A is supplied on terminal 2 by Wire 160 (F2 path 160.F).*

**P01 — Telescoping Lever Signal Input**  ·  <sub>diagram ref: 987.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Lever Telescoping Potentiometer | -072-ZE-31057A | 1 |
| 310 | Terminal (Internal) | -X5 | 16 |
| 310 | Terminal (External) | -X5 | 12 |
| 310 | 4CH Analog Input Module 750-468 (%IW8 AI_TELESCOPING_LEVER) | -400D5.4 | 2 |

---

### Wire 474 — AI_ANGLE_LUFFING
*orig 986 — renumbered.*
*Luffing position sensor -072-ZE-31058A is supplied on terminal 1 by Wire 160 (F2 path 160.G).*

**P01 — Luffing Angle Signal Input**  ·  <sub>diagram ref: 986.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | 4CH Analog Input Module 750-468 (%IW9 AI_ANGLE_LUFFING) | -400D5.4 | 6 |
| 310 | Terminal (External) | -X5 | 16 |
| 310 | Terminal (Internal) | -X5 | 21 |
| 311 | Position Luffing Sensor | -072-ZE-31058A | 2 |

---

> **Dropped-duplicate note:** No rows were dropped as pure duplicates. Each File-3 wire's path detail exists in only one source file (ES-loop feeders 230/243/249/255/262/269/464 in F1/F2; 465/466 in F3; 467–474 in F4), so there were no identical rows to de-duplicate across files. The `-072-SDY-…`/`-072-ZE-…` occurrences found in F1 (path 109.B.x) and F2 (path 160.x) are separate PE-ground and sensor-supply wires for the same physical components — kept as italic cross-references, not merged.
