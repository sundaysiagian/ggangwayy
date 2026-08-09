# Wire Documentation — File 4 of 4

Wires **475 → 490** (final of 4). Reformatted, deduplicated, and path-renumbered only — **no wiring changed**. Path labels are renumbered per wire (P01, P02 …, reset each wire); the original dotted diagram code is preserved in `<sub>diagram ref: …</sub>`. Renumbered wires carry an italic `orig 9xx — renumbered` note; lamp outputs **481–490** also carry their shared-return cross-reference.

---

### Wire 475 — AI_POSITION_TELESCOPING
_orig 985 — renumbered._

**P01 — Telescoping Position Sensor Signal**  ·  <sub>diagram ref: 985.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Analog Input Module (%IW10 AI_POSITION_TELESCOPING) | -400D6.1 | 2 (shorted with 1) |
| 310 | Terminal (External) | -X5 | 17 |
| 310 | Terminal (External) | -X5 | 22 |
| 310 | Position Telescoping Sensor | -072-ZE-31060A | 3 |

**P02 — Telescoping Position Sensor Return / Common**  ·  <sub>diagram ref: 985.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Analog Input Module | -400D6.1 | 9 |
| 310 | Terminal (External) | -X5 | 18 |
| 310 | Terminal (Internal) | -X5 | 23 |
| 310 | Position Telescoping Sensor | -072-ZE-31060A | 2 |

---

### Wire 476 — AI_BOXTEMP_CB0001
_orig 984 — renumbered._

**P01 — Cabinet Temperature Sensor Signal Input**  ·  <sub>diagram ref: 984.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 305 | Analog Input Module (%IW11 AI_BOXTEMP_CB0001) | -400D6.1 | 4 (shorted with 3) |
| 305 | Temp Sensor Cabinet | -311TT6 | 1→2 |
| 305 | Analog Input Module | -400D6.1 | 1 |

---

### Wire 477 — AI_ANGLE_SLEWING
_orig 983 — renumbered._

**P01 — Slewing Angle Sensor Signal Input**  ·  <sub>diagram ref: 983.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Analog Input Module (%IW12 AI_ANGLE_SLEWING) | -400D6.1 | 6 (shorted with 5) |
| 310 | Terminal (External) | -X5 | 19 |
| 310 | Terminal (Internal) | -X5 | 24 |
| 311 | Position Slewing Sensor | -072-ZE-31059A | 3 |

**P02 — Slewing Angle Sensor Return / Common**  ·  <sub>diagram ref: 983.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Analog Input Module | -400D6.1 | 13 |
| 310 | Terminal (External) | -X5 | 20 |
| 310 | Terminal (Internal) | -X5 | 25 |
| 311 | Position Slewing Sensor | -072-ZE-31059A | 2 |

---

### Wire 478 — I_ELEVATOR_LEVEL
_orig 982 — renumbered._

**P01 — Elevator Level Sensor Signal Input**  ·  <sub>diagram ref: 982.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 317 | Digital Input Module (%IX18.7 I_ELEVATOR_LEVEL) | -400D4.1 | 8 |
| 317 | Terminal (External) | -X4 | 46 |
| 317 | Terminal (Internal) | -X4 | 23 |
| 317 | Elevator Level Detection Sensor | -072-LS-31172A | BK |

---

### Wire 479 — I_LUFFING_UP
_orig 981 — renumbered._

**P01 — Luffing UP Sensor Signal Input**  ·  <sub>diagram ref: 981.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 317 | Digital Input Module (%IX18.8 I_LUFFING_UP) | -400D4.1 | 9 |
| 317 | Terminal (External) | -X4 | 47 |
| 317 | Terminal (Internal) | -X4 | 26 |
| 317 | Luffing UP Detection Sensor | -072-LS-31173A | BK |

---

### Wire 480 — I_LUFFING_DOWN
_orig 980 — renumbered._

**P01 — Luffing DOWN Sensor Signal Input**  ·  <sub>diagram ref: 980.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 317 | Digital Input Module (%IX18.9 I_LUFFING_DOWN) | -400D4.1 | 10 |
| 317 | Terminal (External) | -X4 | 48 |
| 317 | Terminal (Internal) | -X4 | 29 |
| 317 | Luffing DOWN Detection Sensor | -072-LS-31174A | BK |

---

### Wire 481 — O_LP01_RED_IND
_orig 979 — renumbered.  return → 156-1 (0VDC), origin -300T8 (M)._

**P01 — LP01 Red Indicator Output Circuit**  ·  <sub>diagram ref: 979.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 321 | Digital Output Module (%QX7.3 O_LP01_RED_IND) | -400D4.3 | 4 |
| 321 | Terminal (External) | -X4 | 81 |
| 321 | Terminal (Internal) | -X4 | 9 |
| 321 | AM Indicator Lamp | -321H1 | X1 |
| 321 | AM Indicator Lamp | -321H1 | X2 |
| 321 | Terminal (Internal) | -X4 | 4 |
| 321 | Terminal (External) | -X4 | 76 |
| 309 | Terminal (External) | -X4 | 25 |
| 300 | Terminal | -X300 | 5 |
| 200 | 10A 24VDC Converter (Wire 156 0VDC) | -300T8 | M |

---

### Wire 482 — O_LP01_GREEN_IND
_orig 978 — renumbered.  return → 156-1 (0VDC), origin -300T8 (M)._

**P01 — LP01 Green Indicator Output Circuit**  ·  <sub>diagram ref: 978.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 321 | Digital Output Module (%QX7.4 O_LP01_GREEN_IND) | -400D4.3 | 5 |
| 321 | Terminal (External) | -X4 | 82 |
| 321 | Terminal (Internal) | -X4 | 10 |
| 321 | GN Indicator Lamp | -321H2 | X1 |
| 321 | GN Indicator Lamp | -321H2 | X2 |
| 321 | Terminal (Internal) | -X4 | 4 |
| 321 | Terminal (External) | -X4 | 76 |
| 309 | Terminal (External) | -X4 | 25 |
| 300 | Terminal | -X300 | 5 |
| 200 | 10A 24VDC Converter (Wire 156 0VDC) | -300T8 | M |

---

### Wire 483 — O_LP02_RED_IND
_orig 977 — renumbered.  return → 156-1 (0VDC), origin -300T8 (M)._

**P01 — LP02 Red Indicator Output Circuit**  ·  <sub>diagram ref: 977.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 322 | Digital Output Module (%QX7.5 O_LP02_RED_IND) | -400D4.3 | 6 |
| 322 | Terminal (External) | -X4 | 93 |
| 322 | Terminal (Internal) | -X4 | 9 |
| 322 | AM Indicator Lamp | -322H1 | X1 |
| 322 | AM Indicator Lamp | -322H1 | X2 |
| 322 | Terminal (Internal) | -X4 | 4 |
| 322 | Terminal (External) | -X4 | 88 |
| 309 | Terminal (External) | -X4 | 25 |
| 300 | Terminal | -X300 | 5 |
| 200 | 10A 24VDC Converter (Wire 156 0VDC) | -300T8 | M |

---

### Wire 484 — O_LP02_GREEN_IND
_orig 976 — renumbered.  return → 156-1 (0VDC), origin -300T8 (M)._

**P01 — LP02 Green Indicator Output Circuit**  ·  <sub>diagram ref: 976.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 322 | Digital Output Module (%QX7.6 O_LP02_GREEN_IND) | -400D4.3 | 7 |
| 322 | Terminal (External) | -X4 | 94 |
| 322 | Terminal (Internal) | -X4 | 10 |
| 322 | GN Indicator Lamp | -322H2 | X1 |
| 322 | GN Indicator Lamp | -322H2 | X2 |
| 322 | Terminal (Internal) | -X4 | 4 |
| 322 | Terminal (External) | -X4 | 88 |
| 309 | Terminal (External) | -X4 | 25 |
| 300 | Terminal | -X300 | 5 |
| 200 | 10A 24VDC Converter (Wire 156 0VDC) | -300T8 | M |

---

### Wire 485 — O_LP03_RED_IND
_orig 975 — renumbered.  return → 156-1 (0VDC), origin -300T8 (M)._

**P01 — LP03 Red Indicator Output Circuit**  ·  <sub>diagram ref: 975.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 323 | Digital Output Module (%QX7.7 O_LP03_RED_IND) | -400D4.3 | 8 |
| 323 | Terminal (External) | -X4 | 105 |
| 323 | Terminal (Internal) | -X4 | 9 |
| 323 | AM Indicator Lamp | -323H1 | X1 |
| 323 | AM Indicator Lamp | -323H1 | X2 |
| 323 | Terminal (Internal) | -X4 | 4 |
| 323 | Terminal (External) | -X4 | 100 |
| 309 | Terminal (External) | -X4 | 25 |
| 300 | Terminal | -X300 | 5 |
| 200 | 10A 24VDC Converter (Wire 156 0VDC) | -300T8 | M |

---

### Wire 486 — O_LP03_GREEN_IND
_orig 974 — renumbered.  return → 156-1 (0VDC), origin -300T8 (M)._

**P01 — LP03 Green Indicator Output Circuit**  ·  <sub>diagram ref: 974.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 323 | Digital Output Module (%QX7.8 O_LP03_GREEN_IND) | -400D4.3 | 9 |
| 323 | Terminal (External) | -X4 | 106 |
| 323 | Terminal (Internal) | -X4 | 10 |
| 323 | GN Indicator Lamp | -323H2 | X1 |
| 323 | GN Indicator Lamp | -323H2 | X2 |
| 323 | Terminal (Internal) | -X4 | 4 |
| 323 | Terminal (External) | -X4 | 100 |
| 309 | Terminal (External) | -X4 | 25 |
| 300 | Terminal | -X300 | 5 |
| 200 | 10A 24VDC Converter (Wire 156 0VDC) | -300T8 | M |

---

### Wire 487 — O_LP04_RED_IND
_orig 973 — renumbered.  return → 156-1 (0VDC), origin -300T8 (M)._

**P01 — LP04 Red Indicator Output Circuit**  ·  <sub>diagram ref: 973.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 324 | Digital Output Module (%QX7.9 O_LP04_RED_IND) | -400D4.3 | 10 |
| 324 | Terminal (External) | -X4 | 117 |
| 324 | Terminal (Internal) | -X4 | 9 |
| 324 | AM Indicator Lamp | -324H1 | X1 |
| 324 | AM Indicator Lamp | -324H1 | X2 |
| 324 | Terminal (Internal) | -X4 | 4 |
| 324 | Terminal (External) | -X4 | 112 |
| 309 | Terminal (External) | -X4 | 25 |
| 300 | Terminal | -X300 | 5 |
| 200 | 10A 24VDC Converter (Wire 156 0VDC) | -300T8 | M |

---

### Wire 488 — O_LP04_GREEN_IND
_orig 972 — renumbered.  return → 156-1 (0VDC), origin -300T8 (M)._

**P01 — LP04 Green Indicator Output Circuit**  ·  <sub>diagram ref: 972.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 324 | Digital Output Module (%QX7.10 O_LP04_GREEN_IND) | -400D4.3 | 11 |
| 324 | Terminal (External) | -X4 | 118 |
| 324 | Terminal (Internal) | -X4 | 10 |
| 324 | GN Indicator Lamp | -324H2 | X1 |
| 324 | GN Indicator Lamp | -324H2 | X2 |
| 324 | Terminal (Internal) | -X4 | 4 |
| 324 | Terminal (External) | -X4 | 112 |
| 309 | Terminal (External) | -X4 | 25 |
| 300 | Terminal | -X300 | 5 |
| 200 | 10A 24VDC Converter (Wire 156 0VDC) | -300T8 | M |

---

### Wire 489 — O_LP05_RED_IND
_orig 971 — renumbered.  return → 156-1 (0VDC), origin -300T8 (M)._

**P01 — LP05 Red Indicator Output Circuit**  ·  <sub>diagram ref: 971.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 325 | Digital Output Module (%QX7.11 O_LP05_RED_IND) | -400D4.3 | 12 |
| 325 | Terminal (External) | -X4 | 129 |
| 325 | Terminal (Internal) | -X4 | 9 |
| 325 | AM Indicator Lamp | -325H1 | X1 |
| 325 | AM Indicator Lamp | -325H1 | X2 |
| 325 | Terminal (Internal) | -X4 | 4 |
| 325 | Terminal (External) | -X4 | 124 |
| 309 | Terminal (External) | -X4 | 25 |
| 300 | Terminal | -X300 | 5 |
| 200 | 10A 24VDC Converter (Wire 156 0VDC) | -300T8 | M |

---

### Wire 490 — O_LP05_GREEN_IND
_orig 970 — renumbered.  return → 156-1 (0VDC), origin -300T8 (M)._

**P01 — LP05 Green Indicator Output Circuit**  ·  <sub>diagram ref: 970.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 325 | Digital Output Module (%QX7.12 O_LP05_GREEN_IND) | -400D4.3 | 13 |
| 325 | Terminal (External) | -X4 | 130 |
| 325 | Terminal (Internal) | -X4 | 10 |
| 325 | GN Indicator Lamp | -325H2 | X1 |
| 325 | GN Indicator Lamp | -325H2 | X2 |
| 325 | Terminal (Internal) | -X4 | 4 |
| 325 | Terminal (External) | -X4 | 124 |
| 309 | Terminal (External) | -X4 | 25 |
| 300 | Terminal | -X300 | 5 |
| 200 | 10A 24VDC Converter (Wire 156 0VDC) | -300T8 | M |

---

_Dropped-duplicate note: none — no pure-duplicate rows were found across the 4 source files for wires 475–490 (each wire exists in exactly one source: 475–480 in Wire_summary_4, 481–490 in Wire_summary_3), so no rows were removed._
