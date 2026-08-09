# Wire Documentation — File 2 of 4

> **Scope:** File 2 covers wires **156-2 → 228** (17 line items) from the consolidated master list, rebuilt from all four source summaries. Wiring is unchanged — this is a pure reformat/dedup/renumber. Path codes are renumbered **P01, P02…** per wire, with the original dotted code preserved in `diagram ref:`. Clash symbols are kept split and flagged. Cross-references are noted, never merged.

---

### Wire 156-2 — 0VDC_IF (interface 0V, Sheet 330)
_⚑ number clash with 156-1 (0VDC main rail), 156-3 (0VDC_ES) & 156-4 (0VDC_FIO) — see conflict log._

**P01 — ECS2 Extern Coil Return & Console Push Button**  ·  <sub>diagram ref: 156_IF.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Terminal | -X300 | 7 |
| 330 | Terminal | -X4 | 4 |
| 330 | Terminal (Internal) | -X4 | 4 |
| 330 | ECS2 Extern Relay Coil | -330K3 | A2→A1 |
| 330 | Terminal (Internal) | -X8 | 2 |
| 330 | Push Button LCR23 Console Wired | 072-HS-31851 | Middle Terminal |

**P02 — Automode Relay Coil Return**  ·  <sub>diagram ref: 156_IF.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Terminal | -X300 | 7 |
| 330 | Automode Relay Coil | -330K8 | A1→A2 |
| 330 | Digital Output Module (%QX7.1 O_IF_AUTOM_MODE_ON) | — | 2 |

**P03 — General Alarm Relay Coil Return**  ·  <sub>diagram ref: 156_IF.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Terminal | -X300 | 7 |
| 330 | General Alarm Relay Coil | -330K7 | A1→A2 |
| 330 | Digital Output Module (%QX7.0 O_IF_GENERAL_ALARM) | -400D.3 | 1 |

---

### Wire 156-3 — 0VDC_ES (e-stop 0V)
_⚑ number clash with 156-1 (0VDC main rail), 156-2 (0VDC_IF) & 156-4 (0VDC_FIO) — see conflict log._

**P01 — Overrule ECS Safety Control Circuit (ex-Wire 997 OVERRULE_ECS_OUT)**  ·  <sub>diagram ref: 156.E.3</sub>
_absorbs ex-997 path — 0VDC_ES return, Sh300 -X300/6 → Sh390 -390K8 → DO %QX6.9 O_OVERRULE_ECS_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Terminal | -X300 | 6 |
| 390 | Overrule ECS Relay Coil Return | -390K8 | A2 |
| 390 | Overrule ECS Relay Coil Supply | -390K8 | A1 |
| 390 | Digital Output Module (%QX6.9 O_OVERRULE_ECS) | -400D4.2 | 10 |

---

### Wire 156-4 — 0VDC_FIO (field-IO 0V)
_⚑ number clash with 156-1 (0VDC main rail), 156-2 (0VDC_IF) & 156-3 (0VDC_ES) — see conflict log._
_field-IO 0V return (Sh150/301). No standalone table in the sources — this net is documented inline as the return leg of field-IO wires (notably Wire 160)._

**P01 — Field-IO 0V return tie-point (LCP01 reset return)**  ·  <sub>diagram ref: via 160.P.3</sub>
_return net — appears inline in Wire 160 (Path 160.P.3, LCP01 Reset PB); ties field-IO 0V to Sheet 318 -X4/55. No further detail exists in sources._

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 55 |
| 318 | Wire 156 (0VDC_FIO) | — | — |

---

### Wire 157 — 24VDC_CPU

**P01 — CPU 24VDC Supply**  ·  <sub>diagram ref: 157.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Fuse 4A | -300F2 | 2 |
| 410 | CPU 750-8203 | -400D2 | 24V |

---

### Wire 158-1 — 24VDC_IO
_⚑ number clash with 158-2 (24VDC_315JB1) — see conflict log._

**P01 — CPU Positive Supply**  ·  <sub>diagram ref: 158.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Fuse 4A | -300F3 | 2 |
| 410 | CPU 750-8203 | -400D2 | + |

---

### Wire 158-2 — 24VDC_315JB1 (junction-box tap)
_⚑ number clash with 158-1 (24VDC_IO) — see conflict log._
_junction-box supply tap (Sh315/317). No standalone table in the sources — this net is documented inline as the 24V feed inside Wire 160 (Paths 160.H.7–160.H.10). Tap points at JB 072-JB-31315A shown below._

**P01 — JB-315 24V distribution to field detection sensors**  ·  <sub>diagram ref: via 160.H.7–160.H.10</sub>
_tap points transcribed from Wire 160 rows; full sensor branches live under Wire 160._

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 317 | Junction Box — feeds Elevator Level Detection (160.H.7) | 072-JB-31315A | 21 |
| 317 | Junction Box — feeds Luffing UP Detection (160.H.8) | 072-JB-31315A | 24 |
| 317 | Junction Box — feeds Luffing DOWN Detection (160.H.9) | 072-JB-31315A | 27 |
| 317 | Junction Box — feeds Auto Pressure Switch (160.H.10) | 072-JB-31315A | 30 |

---

### Wire 159 — 24VDC_PS
_Large wire — carries the control-power feeder plus the full emergency-stop series loop (feeders to 228 / 243 / 249 / 255 / 262 / 269 / 464)._

**P01 — Control Power Feeder to Sheet 150**  ·  <sub>diagram ref: 159.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |

**P02 — PTC Pump Motor Relay Supply (To Sheet 101)**  ·  <sub>diagram ref: 159.A.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 101 | PTC Pump Motor Relay | -101K6 | B1 |

**P03 — AUTO-MAN Switch (To Wire 126 / Sheet 301)**  ·  <sub>diagram ref: 159.A.2.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Maintenance Switch (HOA Button) | -150HS2 | 3→4 (NO) |
| 150 | Terminal | -X4 | 10 |
| 301 | Terminal (Wire 126 PUMP MANUAL) | -X4 | 10 |
| 301 | Pump Manual Relay Coil | -301K9 | A1 |

**P04 — RESET ALARM PB to Sheet 301 Main Feeder**  ·  <sub>diagram ref: 159.A.2.2.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Reset Alarm PB | -150PB7 (072-HS-33001C) | 3→4 (NO) |
| 150 | Terminal | -X4 | 9 |
| 301 | Terminal (Wire 129 RESET ALARM) | -X4 | 9 |

**P05 — RESET ALARM Extension to Sheet 318 Control Circuit**  ·  <sub>diagram ref: 159.A.2.2.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Terminal (Wire 129 RESET ALARM) | -X4 | 9 |
| 318 | Terminal (External) | -X4 | 56 |
| 318 | Terminal (Internal) | -X4 | 5 |
| 318 | Reset PB | -318S3 | 3→4 (NO) |

**P06 — RESET ALARM Extension to Sheet 321 Control Circuit**  ·  <sub>diagram ref: 159.A.2.2.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Terminal (Wire 129 RESET ALARM) | -X4 | 9 |
| 321 | Terminal (External) | -X4 | 77 |
| 321 | Terminal (Internal) | -X4 | 5 |
| 321 | Reset PB | -321S4 | 3→4 (NO) |

**P07 — RESET ALARM Extension to Sheet 322 Control Circuit**  ·  <sub>diagram ref: 159.A.2.2.D</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Terminal (Wire 129 RESET ALARM) | -X4 | 9 |
| 322 | Terminal (External) | -X4 | 89 |
| 322 | Terminal (Internal) | -X4 | 5 |
| 322 | Reset PB | -322S4 | 3→4 (NO) |

**P08 — RESET ALARM Extension to Sheet 323 Control Circuit**  ·  <sub>diagram ref: 159.A.2.2.E</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Terminal (Wire 129 RESET ALARM) | -X4 | 9 |
| 323 | Terminal (External) | -X4 | 101 |
| 323 | Terminal (Internal) | -X4 | 5 |
| 323 | Reset PB | -323S4 | 3→4 (NO) |

**P09 — RESET ALARM Extension to Sheet 324 Control Circuit**  ·  <sub>diagram ref: 159.A.2.2.F</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Terminal (Wire 129 RESET ALARM) | -X4 | 9 |
| 324 | Terminal (External) | -X4 | 113 |
| 324 | Terminal (Internal) | -X4 | 5 |
| 324 | Reset PB | -324S4 | 3→4 (NO) |

**P10 — RESET ALARM Extension to Sheet 325 Control Circuit**  ·  <sub>diagram ref: 159.A.2.2.G</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Terminal (Wire 129 RESET ALARM) | -X4 | 9 |
| 325 | Terminal (External) | -X4 | 125 |
| 325 | Terminal (Internal) | -X4 | 5 |
| 325 | Reset PB | -325S4 | 3→4 (NO) |

**P11 — RESET ALARM Extension to Safety PLC / Relay Outputs (Sheet 390)**  ·  <sub>diagram ref: 159.A.2.2.H</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Terminal (Wire 129 RESET ALARM) | -X4 | 9 |
| 390 | Reset Emergency Stop PLC Output Module | -400D42 | 9 |
| 390 | Reset Emergency Stop Relay Coil | -390K7 | A1 |

_Path 159.A.2.3 — Emergency Stop NC Contact (→ Wire 130 EMERGENCY STOP / Sheet 301): opens the emergency-stop series loop detailed in the following segments._

**P12 — Sheet 301 to Sheet 318 Feeder**  ·  <sub>diagram ref: 159.A.2.3.A</sub>
_≙ Wire 161-2 (ES_MCS0001) — same physical feeder, see clash entry_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 150 | Emergency Stop PB | -150ES8 | 1→2 (NC) |
| 150 | Terminal | -X4 | 11 |
| 301 | Terminal (Wire 161 ES_MCS0001) | -X4 | 11 |
| 318 | Terminal (External) | -X4 | 52 |

**P13 — Sheet 318 E-Stop Loop**  ·  <sub>diagram ref: 159.A.2.3.B</sub>
_→ Wire 228 (ES_LCP01)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 52 |
| 318 | Terminal (Internal) | -X4 | 1 |
| 318 | Emergency Stop PB | -321ES2 | 1→2 (NO) |
| 318 | Terminal (Internal) | -X4 | 2 |
| 318 | Terminal (External) | -X4 | 53 |
| 321 | Wire 228 (ES_LCP01) | — | — |

**P14 — Sheet 321 E-Stop Loop**  ·  <sub>diagram ref: 159.A.2.3.C</sub>
_→ Wire 243 (ES_LP01)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 321 | Terminal (External) | -X4 | 73 |
| 321 | Terminal (Internal) | -X4 | 1 |
| 321 | Emergency Stop PB | -321ES2 (072-HS-33002A) | 1→2 (NC) |
| 321 | Terminal (Internal) | -X4 | 2 |
| 321 | Terminal (External) | -X4 | 74 |
| 322 | Wire 243 (ES_LP01) | — | — |

**P15 — Sheet 322 E-Stop Loop**  ·  <sub>diagram ref: 159.A.2.3.D</sub>
_→ Wire 249 (ES_LP02)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 322 | Terminal (External) | -X4 | 85 |
| 322 | Terminal (Internal) | -X4 | 1 |
| 322 | Emergency Stop PB | -322ES2 | 1→2 (NC) |
| 322 | Terminal (Internal) | -X4 | 2 |
| 322 | Terminal (External) | -X4 | 86 |
| 323 | Wire 249 (ES_LP02) | — | — |

**P16 — Sheet 323 E-Stop Loop**  ·  <sub>diagram ref: 159.A.2.3.E</sub>
_→ Wire 255 (ES_LP03)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 323 | Terminal (External) | -X4 | 97 |
| 323 | Terminal (Internal) | -X4 | 1 |
| 323 | Emergency Stop PB | -323ES2 | 1→2 (NC) |
| 323 | Terminal (Internal) | -X4 | 2 |
| 323 | Terminal (External) | -X4 | 98 |
| 324 | Wire 255 (ES_LP03) | — | — |

**P17 — Sheet 324 E-Stop Loop**  ·  <sub>diagram ref: 159.A.2.3.F</sub>
_→ Wire 262 (ES_LP04)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 324 | Terminal (External) | -X4 | 109 |
| 324 | Terminal (Internal) | -X4 | 1 |
| 324 | Emergency Stop PB | -324ES2 | 1→2 (NC) |
| 324 | Terminal (Internal) | -X4 | 2 |
| 324 | Terminal (External) | -X4 | 110 |
| 325 | Wire 262 (ES_LP04) | — | — |

**P18 — Sheet 325 E-Stop Loop**  ·  <sub>diagram ref: 159.A.2.3.G</sub>
_→ Wire 464 (ES_LP05)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 325 | Terminal (External) | -X4 | 121 |
| 325 | Terminal (Internal) | -X4 | 1 |
| 325 | Emergency Stop PB | -325ES2 | 1→2 (NC) |
| 325 | Terminal (Internal) | -X4 | 2 |
| 325 | Terminal (External) | -X4 | 122 |
| 331 | Wire 464 (ES_LP05) | — | — |

**P19 — Sheet 331 E-Stop Loop**  ·  <sub>diagram ref: 159.A.2.3.H</sub>
_→ Wire 269 (ES_LP10)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 331 | Terminal (External) | -X4 | 119 |
| 331 | Terminal (Internal) | -X4 | 1 |
| 331 | Emergency Stop PB | -331ES2 | 1→2 (NC) |
| 331 | Terminal (Internal) | -X4 | 2 |
| 331 | Terminal (External) | -X4 | 120 |
| 390 | Wire 269 (ES_LP10) | — | — |

**P20 — Safety Relay Termination (Sheet 390)**  ·  <sub>diagram ref: 159.A.2.3.I</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 390 | Wire 269 (ES_LP10) | — | — |
| 390 | Emergency Stop Safety Relay Coil | -390K3 | A1 |

**P21 — Emergency Stop NO Contact to PLC Digital Input (IO_ES / Sheet 301)**  ·  <sub>diagram ref: 159.A.2.4</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Emergency Stop PB (NO Contact) | -150ES8 (072-HS-33001B) | 3→4 (NO) |
| 150 | Terminal | -X4 | 12 |
| 301 | Terminal (Wire 131 IO_ES) | -X4 | 12 |
| 301 | Digital Input Module (%IX16.1 I_MCB0001_ES) | -400D3.1 | 2 |

**P22 — Pump Contactor NO Auxiliary Contact to PLC Digital Input (FB_PUMP / Sheet 301)**  ·  <sub>diagram ref: 159.A.2.5</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Pump Contactor Auxiliary Switch | -150Q4 | 13→14 (NO) |
| 150 | Terminal | -X4 | 13 |
| 301 | Terminal (Wire 132 FB_PUMP) | -X4 | 13 |
| 301 | Digital Input Module (%IX16.2 I_PUMP_FB) | -400D3.1 | 3 |

**P23 — PTC Pump Motor Relay NC Contact to PLC Digital Input (AL_PUMP / Sheet 301)**  ·  <sub>diagram ref: 159.A.2.6</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 101 | PTC Pump Motor Relay | -101K6 | 95→96 (NC) |
| 150 | Terminal | -X4 | 14 |
| 301 | Terminal (Wire 133 AL_PUMP) | -X4 | 14 |
| 301 | Digital Input Module (%IX16.3 I_PUMP_TH_ALARM) | -400D3.1 | 4 |

**P24 — -100F6 Auxiliary Contact Branch**  ·  <sub>diagram ref: 159.A.2.7</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 100 | Overcurrent Protection Auxiliary Contact | -100F6 | 11→14 (NO) |
| 150 | Common Node (OR-ed Connection) | — | — |

**P25 — -101F4 Auxiliary Contact Branch**  ·  <sub>diagram ref: 159.A.2.8</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 101 | Overcurrent Protection Auxiliary Contact | -101F4 | 11→14 (NO) |
| 150 | Common Node (OR-ed Connection) | — | — |

**P26 — Common Continuation — Sheet 150 to PLC Digital Input (GEN_ALARM / Sheet 301)**  ·  <sub>diagram ref: 159.A.2 (common)</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 150 | Common Node (OR-ed Connection) | — | — |
| 150 | Terminal | -X4 | 15 |
| 301 | Terminal (Wire 134/135 GEN_ALARM) | -X4 | 15 |
| 301 | Digital Input Module (%IX16.4 I_TH_ALARM) | -400D3.1 | 5 |

**P27 — Pump Manual NO Contact to PUMP_AUTO2 Feeder**  ·  <sub>diagram ref: 159.B.1</sub>
_→ Wire 164 (PUMP_AUTO2); identical rows to Wire 164 P02_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Pump Manual Relay | -301K9 | 11→14 (NO) |
| 301 | Terminal | -X4 | 4 |
| 150 | Wire 164 (PUMP_AUTO2) | — | — |

**P28 — Pump Manual NO Contact to Safety Relay / PUMP_ON Feeder**  ·  <sub>diagram ref: 159.B.2</sub>
_→ Wire 165 (PUMP_ON); feeds Wire 165 P01_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Pump Manual Relay | -301K9 | 11→14 (NO) |
| 301 | Emergency Stop Safety Relay | -390K3 | 23→24 (NO) |
| 301 | Terminal | -X4 | 5 |
| 150 | Wire 165 (PUMP_ON) | — | — |

**P29 — Pump Manual PLC Digital Input Feeder**  ·  <sub>diagram ref: 159.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Pump Manual Relay | -301K9 | 21→24 (NO) |
| 301 | Digital Input Module (%IX16.5 I_PUMP_MANUAL) | -400D3.1 | 6 |

---

### Wire 160 — 24VDC_FIO
_Large wire — carries the field-IO 24V supply for LCP/latch/indicator/door paths across Sheets 310–325._

**P01 — Oil Level Low Detection**  ·  <sub>diagram ref: 160.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Terminal (External) | -X4 | 17 |
| 310 | Level Switch Oil Low Alarm | -072-LS-31061A | — |
| 310 | Terminal (External) | -X4 | 18 |
| 310 | Digital Input Module 750-1405 (%IX18.0 I_OIL_LEVEL) | -400D4.1 | 1 |

**P02 — Oil Temperature Sensor Supply & Signal**  ·  <sub>diagram ref: 160.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Terminal (External) | -X4 | 29 |
| 310 | Oil Temperature Sensor | -072-TE-31061A | 1→2 |
| 310 | Terminal (External) | -X4 | 30 |
| 310 | 4CH Analog Input Module (%IW10 TEMPERATURE SENSOR) | -400D6.3 | 1 |

**P03 — Horn / Sounder 24V Supply**  ·  <sub>diagram ref: 160.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 309 | Relay Aux Contact | -420K2 | 11→14 (NO) |
| 309 | Terminal (External) | -X4 | 24 |
| 309 | Terminal (Internal) | -X4 | 6 |
| 309 | Horn / Sounder | -072-XA-31309A | 24V |

**P04 — Lever Luffing Potentiometer Supply**  ·  <sub>diagram ref: 160.D</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Series Resistor 1 kΩ | -310R7 | 1→2 |
| 310 | Terminal (External) | -X5 | 8 |
| 310 | Terminal (Internal) | -X5 | 11 |
| 310 | Lever Luffing Potentiometer | -072-ZE-31055A | 2 |

**P05 — Lever Slewing Potentiometer Supply**  ·  <sub>diagram ref: 160.E</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Series Resistor 1 kΩ | -310R8 | 1→2 |
| 310 | Terminal (External) | -X5 | 11 |
| 310 | Terminal (Internal) | -X5 | 14 |
| 310 | Lever Slewing Potentiometer | -072-ZE-31056A | 2 |

**P06 — Lever Telescoping Potentiometer Supply**  ·  <sub>diagram ref: 160.F</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 310 | Series Resistor 1 kΩ | -310R9 | 1→2 |
| 310 | Terminal (External) | -X5 | 13 |
| 310 | Terminal (Internal) | -X5 | 17 |
| 310 | Lever Telescoping Potentiometer | -072-ZE-31057A | 2 |

**P07 — Position Luffing Sensor Supply**  ·  <sub>diagram ref: 160.G</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 311 | Terminal (External) | -X5 | 14 |
| 311 | Terminal (Internal) | -X5 | 19 |
| 311 | Position Luffing Sensor | -072-ZE-31058A | 1 |

**P08 — Safety Latch L1**  ·  <sub>diagram ref: 160.H.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 315 | Terminal (External) | -X4 | 31 |
| 315 | Junction Box | 072-JB-31315A | 1 |
| 315 | Junction Box | 072-JB-31152A | 1 |
| 315 | Safety Latch L1 | -072-LS-31152A | — |
| 315 | Junction Box | 072-JB-31152A | 2 |
| 315 | Junction Box | 072-JB-31315A | 2 |
| 315 | Terminal (External) | -X4 | 32 |
| 315 | Digital Input Module (%IX18.1 I_LATCH_L1) | -400D4.1 | 2 |

**P09 — Safety Latch L2**  ·  <sub>diagram ref: 160.H.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 315 | Terminal (External) | -X4 | 31 |
| 315 | Junction Box | 072-JB-31315A | 1 |
| 315 | Junction Box | 072-JB-31153A | 3 |
| 315 | Safety Latch L2 | -072-LS-31153A | — |
| 315 | Junction Box | 072-JB-31153A | 4 |
| 315 | Junction Box | 072-JB-31315A | 3 |
| 315 | Terminal (External) | -X4 | 33 |
| 315 | Digital Input Module (%IX18.2 I_LATCH_L2) | -400D4.1 | 3 |

**P10 — Safety Latch L3**  ·  <sub>diagram ref: 160.H.3</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 315 | Terminal (External) | -X4 | 31 |
| 315 | Junction Box | 072-JB-31315A | 1 |
| 315 | Junction Box | 072-JB-31154A | 5 |
| 315 | Safety Latch L3 | -072-LS-31154A | — |
| 315 | Junction Box | 072-JB-31154A | 6 |
| 315 | Junction Box | 072-JB-31315A | 4 |
| 315 | Terminal (External) | -X4 | 34 |
| 315 | Digital Input Module (%IX18.3 I_LATCH_L3) | -400D4.1 | 4 |

**P11 — Safety Latch R1**  ·  <sub>diagram ref: 160.H.4</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 315 | Terminal (External) | -X4 | 31 |
| 315 | Junction Box | 072-JB-31315A | 5 |
| 315 | Junction Box | 072-JB-31155A | 1 |
| 315 | Safety Latch R1 | -072-LS-31155A | — |
| 315 | Junction Box | 072-JB-31155A | 2 |
| 315 | Junction Box | 072-JB-31315A | 6 |
| 315 | Terminal (External) | -X4 | 35 |
| 315 | Digital Input Module (%IX18.4 I_LATCH_R1) | -400D4.1 | 5 |

**P12 — Safety Latch R2**  ·  <sub>diagram ref: 160.H.5</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 315 | Terminal (External) | -X4 | 31 |
| 315 | Junction Box | 072-JB-31315A | 5 |
| 315 | Junction Box | 072-JB-31156A | 3 |
| 315 | Safety Latch R2 | -072-LS-31156A | — |
| 315 | Junction Box | 072-JB-31156A | 4 |
| 315 | Junction Box | 072-JB-31315A | 7 |
| 315 | Terminal (External) | -X4 | 36 |
| 315 | Digital Input Module (%IX18.5 I_LATCH_R2) | -400D4.1 | 6 |

**P13 — Safety Latch R3**  ·  <sub>diagram ref: 160.H.6</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 315 | Terminal (External) | -X4 | 31 |
| 315 | Junction Box | 072-JB-31315A | 5 |
| 315 | Junction Box | 072-JB-31157A | 5 |
| 315 | Safety Latch R3 | -072-LS-31157A | — |
| 315 | Junction Box | 072-JB-31157A | 6 |
| 315 | Junction Box | 072-JB-31315A | 8 |
| 315 | Terminal (External) | -X4 | 37 |
| 315 | Digital Input Module (%IX18.6 I_LATCH_R3) | -400D4.1 | 7 |

**P14 — Elevator Level Detection (via Wire 158 / 24VDC_315JB1)**  ·  <sub>diagram ref: 160.H.7</sub>
_supply ← Wire 158-2 (24VDC_315JB1)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 317 | Wire 158 (24VDC_315JB1) | — | — |
| 317 | Junction Box | 072-JB-31315A | 21 |
| 317 | Elevator Level Detection Sensor | -072-LS-31172A | + (BR) |

**P15 — Luffing UP Detection (via Wire 158 / 24VDC_315JB1)**  ·  <sub>diagram ref: 160.H.8</sub>
_supply ← Wire 158-2 (24VDC_315JB1)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 317 | Wire 158 (24VDC_315JB1) | — | — |
| 317 | Junction Box | 072-JB-31315A | 24 |
| 317 | Luffing UP Detection Sensor | -072-LS-31173A | + (BR) |

**P16 — Luffing DOWN Detection (via Wire 158 / 24VDC_315JB1)**  ·  <sub>diagram ref: 160.H.9</sub>
_supply ← Wire 158-2 (24VDC_315JB1)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 317 | Wire 158 (24VDC_315JB1) | — | — |
| 317 | Junction Box | 072-JB-31315A | 27 |
| 317 | Luffing DOWN Detection Sensor | -072-LS-31174A | + (BR) |

**P17 — Auto Pressure Switch (via Wire 158 / 24VDC_315JB1)**  ·  <sub>diagram ref: 160.H.10</sub>
_supply ← Wire 158-2 (24VDC_315JB1)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 317 | Wire 158 (24VDC_315JB1) | — | — |
| 317 | Junction Box | 072-JB-31315A | 30 |
| 317 | Auto Pressure Switch | -072-PS-31176A | — |
| 317 | Junction Box | 072-JB-31315A | 31 |
| 317 | Terminal (External) | -X4 | 49 |
| 317 | Analog Input Module (%IW11 AUTOM PRESSURE) | -400D6.3 | 5 |

**P18 — Green Signal Light**  ·  <sub>diagram ref: 160.I</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 316 | Relay Aux Contact | -420K7 | 11→14 (NO) |
| 316 | Terminal (External) | -X4 | 39 |
| 316 | Terminal (Internal, 072-JB-31315A) | -X4 | 10 |
| 316 | Green Signal Light | -072-ESL-31162A | — |

**P19 — White Signal Light**  ·  <sub>diagram ref: 160.J</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 316 | Relay Aux Contact | -420K6 | 11→14 (NO) |
| 316 | Terminal (External) | -X4 | 40 |
| 316 | Terminal (Internal, 072-JB-31315A) | -X4 | 12 |
| 316 | White Signal Light | -072-ESL-31163A | — |

**P20 — Amber Signal Light**  ·  <sub>diagram ref: 160.K</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 316 | Relay Aux Contact | -420K5 | 11→12 (NC) |
| 316 | Terminal (External) | -X4 | 41 |
| 316 | Terminal (Internal, 072-JB-31315A) | -X4 | 14 |
| 316 | Amber Signal Light | -072-ESL-31164A | — |

**P21 — Automode Solenoid**  ·  <sub>diagram ref: 160.L</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 316 | Relay Aux Contact | -421K4 | 11→14 (NO) |
| 316 | Terminal (External) | -X4 | 42 |
| 316 | Terminal (Internal, 072-JB-31315A) | -X4 | 15 |
| 316 | Automode Solenoid | -072-SDY-31166A | 2 |

**P22 — Automode Solenoid**  ·  <sub>diagram ref: 160.M</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 316 | Relay Aux Contact | -421K5 | 11→14 (NO) |
| 316 | Terminal (External) | -X4 | 43 |
| 316 | Terminal (Internal, 072-JB-31315A) | -X4 | 16 |
| 316 | Automode Solenoid | -072-SDY-31166A | 3 |

**P23 — Latching Solenoid**  ·  <sub>diagram ref: 160.N</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 316 | Relay Aux Contact | -421K6 | 11→14 (NO) |
| 316 | Terminal (External) | -X4 | 44 |
| 316 | Terminal (Internal, 072-JB-31315A) | -X4 | 18 |
| 316 | Latching Solenoid | -072-SDY-31167A | 2 |

**P24 — Latching Solenoid**  ·  <sub>diagram ref: 160.O</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 316 | Relay Aux Contact | -421K7 | 11→14 (NO) |
| 316 | Terminal (External) | -X4 | 45 |
| 316 | Terminal (Internal, 072-JB-31315A) | -X4 | 19 |
| 316 | Latching Solenoid | -072-SDY-31167A | 3 |

**P25 — Auto Mode Detection**  ·  <sub>diagram ref: 160.P.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 54 |
| 318 | Terminal (Internal, 072-LCP-31001A) | -X4 | 3 |
| 318 | Terminal (Internal) | -X4 | 22 |
| 318 | Auto Mode Detection | -072-LS-31810A | — |
| 318 | Terminal (Internal) | -X4 | 21 |
| 318 | Terminal (Internal) | -X4 | 6 |
| 318 | Terminal (External) | -X4 | 57 |
| 318 | Digital Input Module (%IX16.8 I_AUTOMATIC_MODE) | -400D3.1 | 9 |

**P26 — LCP01 Emergency Stop**  ·  <sub>diagram ref: 160.P.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 54 |
| 318 | Terminal (Internal, 072-LCP-31001A) | -X4 | 3 |
| 318 | Emergency Stop PB (mech. linked) | -321ES2 | 3→4 (NO) |
| 318 | Terminal (Internal) | -X4 | 13 |
| 318 | Terminal (External) | -X4 | 64 |
| 318 | Digital Input Module (%IX16.15 I_LCP01_EMERGENCYSTOP) | -400D3.1 | 16 |

**P27 — LCP01 Reset PB (Return to Wire 156 / 0VDC_FIO)**  ·  <sub>diagram ref: 160.P.3</sub>
_return → Wire 156-4 (0VDC_FIO)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 54 |
| 318 | Terminal (Internal, 072-LCP-31001A) | -X4 | 3 |
| 318 | Reset PB | -318S3 | 4→3 (NO) |
| 318 | Terminal (Internal) | -X4 | 5 |
| 318 | Terminal (External) | -X4 | 55 |
| 318 | Wire 156 (0VDC_FIO) | — | — |

**P28 — LCP01 Start PB**  ·  <sub>diagram ref: 160.P.4</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 54 |
| 318 | Terminal (Internal, 072-LCP-31001A) | -X4 | 3 |
| 318 | Start PB | -318S4 | 3→4 (NO) |
| 318 | Terminal (Internal) | -X4 | 7 |
| 318 | Terminal (External) | -X4 | 58 |
| 318 | Digital Input Module (%IX16.9 I_LCP01_START) | -400D3.1 | 10 |

**P29 — LCP01 Stop PB**  ·  <sub>diagram ref: 160.P.5</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 54 |
| 318 | Terminal (Internal, 072-LCP-31001A) | -X4 | 3 |
| 318 | Stop PB | -318S5 | 1→2 (NC) |
| 318 | Terminal (Internal) | -X4 | 8 |
| 318 | Terminal (External) | -X4 | 59 |
| 318 | Digital Input Module (%IX16.10 I_LCP01_STOP) | -400D3.1 | 11 |

**P30 — LCP01 Auto ON PB**  ·  <sub>diagram ref: 160.P.6</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 54 |
| 318 | Terminal (Internal, 072-LCP-31001A) | -X4 | 3 |
| 318 | Auto ON PB | -318S6 | 3→4 (NO) |
| 318 | Terminal (Internal) | -X4 | 9 |
| 318 | Terminal (External) | -X4 | 60 |
| 318 | Digital Input Module (%IX16.11 I_LCP01_AUTO_ON) | -400D3.1 | 12 |

**P31 — LCP01 Auto OFF PB**  ·  <sub>diagram ref: 160.P.7</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 54 |
| 318 | Terminal (Internal, 072-LCP-31001A) | -X4 | 3 |
| 318 | Auto OFF PB | -318S7 | 1→2 (NC) |
| 318 | Terminal (Internal) | -X4 | 10 |
| 318 | Terminal (External) | -X4 | 61 |
| 318 | Digital Input Module (%IX16.12 I_LCP01_AUTO_OFF) | -400D3.1 | 13 |

**P32 — LCP01 ECS Start PB**  ·  <sub>diagram ref: 160.P.8</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 54 |
| 318 | Terminal (Internal, 072-LCP-31001A) | -X4 | 3 |
| 318 | ECS Start PB | -318S8 | 3→4 (NO) |
| 318 | Terminal (Internal) | -X4 | 11 |
| 318 | Terminal (External) | -X4 | 62 |
| 318 | Digital Input Module (%IX16.13 I_LCP01_ECS_ON) | -400D3.1 | 14 |

**P33 — LCP01 ECS Stop PB**  ·  <sub>diagram ref: 160.P.9</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 54 |
| 318 | Terminal (Internal, 072-LCP-31001A) | -X4 | 3 |
| 318 | ECS Stop PB | -318S9 | 1→2 (NC) |
| 318 | Terminal (Internal) | -X4 | 12 |
| 318 | Terminal (External) | -X4 | 63 |
| 318 | Digital Input Module (%IX16.14 I_LCP01_ECS_OFF) | -400D3.1 | 15 |

**P34 — Freeze Elevator**  ·  <sub>diagram ref: 160.P.10</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 54 |
| 318 | Terminal (Internal, 072-LCP-31001A) | -X4 | 3 |
| 318 | Freeze Elevator | -318S9,2 | 1→2 (NO) |
| 318 | Terminal (Internal) | -X4 | 14 |
| 318 | Terminal (External) | -X4 | 65 |
| 318 | Digital Input Module (%IX18.10 I_FREEZE_ELEV) | -400D4.1 | 11 |

**P35 — GN Indicator Lamp**  ·  <sub>diagram ref: 160.Q.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Relay Aux Contact | -420K4 | 21→24 (NO) |
| 318 | Terminal (External) | -X4 | 69 |
| 318 | Terminal (Internal) | -X4 | 18 |
| 318 | GN Indicator Lamp | — | X1 |

**P36 — GN Indicator Lamp**  ·  <sub>diagram ref: 160.Q.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Relay Aux Contact | -420K7 | 21→24 (NO) |
| 318 | Terminal (External) | -X4 | 68 |
| 318 | Terminal (Internal) | -X4 | 17 |
| 318 | GN Indicator Lamp | — | X1 |

**P37 — GN Indicator Lamp**  ·  <sub>diagram ref: 160.Q.3</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Relay Aux Contact | -420K6 | 21→24 (NO) |
| 318 | Terminal (External) | -X4 | 67 |
| 318 | Terminal (Internal) | -X4 | 16 |
| 318 | GN Indicator Lamp | — | X1 |

**P38 — Alarm Feeder to Sheet 301 (Wire 230 ALARM)**  ·  <sub>diagram ref: 160.Q.4.1</sub>
_→ Wire 230 (ALARM)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Relay Aux Contact | -420K5 | 21→22 (NC) |
| 318 | Wire 230 (ALARM) — continues to Sheet 301 | — | — |

**P39 — AM Indicator Lamp**  ·  <sub>diagram ref: 160.Q.4.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Relay Aux Contact | -420K5 | 21→22 (NC) |
| 318 | Terminal (External) | -X4 | 66 |
| 318 | Terminal (Internal) | -X4 | 15 |
| 318 | AM Indicator Lamp | — | X1 |

**P40 — Door Level Detection (LP01)**  ·  <sub>diagram ref: 160.R.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 321 | Wire 160 (24VDC_FIO) | — | — |
| 321 | Terminal (External) | -X4 | 75 |
| 321 | Terminal (Internal) | -X4 | 3 |
| 321 | Terminal (Internal) | -X4 | 11 |
| 321 | Door Level 1 | -072-LS-31321A | — |
| 321 | Terminal (Internal) | -X4 | 12 |
| 321 | Terminal (Internal) | -X4 | 8 |
| 321 | Terminal (External) | -X4 | 80 |
| 321 | Digital Input Module 750-1405 (%IX17.2 I_DOOR_LEVEL_1) | -400D3.2 | 3 |

**P41 — Emergency Stop (LP01)**  ·  <sub>diagram ref: 160.R.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 321 | Wire 160 (24VDC_FIO) | — | — |
| 321 | Terminal (External) | -X4 | 75 |
| 321 | Terminal (Internal) | -X4 | 3 |
| 321 | Emergency Stop PB | -321ES2 (072-HS-33002A) | 4→3 (NO) |
| 321 | Terminal (Internal) | -X4 | 6 |
| 321 | Terminal (External) | -X4 | 78 |
| 321 | Digital Input Module 750-1405 (%IX17.0 I_LP01_EMERGENCYSTOP) | -400D3.2 | 1 |

**P42 — Alarm / Reset PB (LP01)**  ·  <sub>diagram ref: 160.R.3</sub>
_→ Wire 129 (RESET ALARM)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 321 | Wire 160 (24VDC_FIO) | — | — |
| 321 | Terminal (External) | -X4 | 75 |
| 321 | Terminal (Internal) | -X4 | 3 |
| 321 | Alarm PB | -321S4 | 4→3 (NO) |
| 321 | Terminal (Internal) | -X4 | 5 |
| 321 | Wire 129 (RESET ALARM) | — | — |

**P43 — Elevator Request PB (LP01)**  ·  <sub>diagram ref: 160.R.4</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 321 | Wire 160 (24VDC_FIO) | — | — |
| 321 | Terminal (External) | -X4 | 75 |
| 321 | Terminal (Internal) | -X4 | 3 |
| 321 | Request PB | -321S5 | 4→3 (NO) |
| 321 | Terminal (Internal) | -X4 | 7 |
| 321 | Terminal (External) | -X4 | 79 |
| 321 | Digital Input Module 750-1405 (%IX17.1 I_LP01_ELEVATOR_REQ) | -400D3.2 | 2 |

**P44 — Door Level Detection (LP02)**  ·  <sub>diagram ref: 160.S.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 322 | Wire 160 (24VDC_FIO) | — | — |
| 322 | Terminal (External) | -X4 | 87 |
| 322 | Terminal (Internal) | -X4 | 3 |
| 322 | Terminal (Internal) | -X4 | 11 |
| 322 | Door Level 2 | -072-LS-31322A | — |
| 322 | Terminal (Internal) | -X4 | 12 |
| 322 | Terminal (Internal) | -X4 | 8 |
| 322 | Terminal (External) | -X4 | 92 |
| 322 | Digital Input Module 750-1405 (%IX17.5 I_DOOR_LEVEL_2) | -400D3.2 | 6 |

**P45 — Emergency Stop (LP02)**  ·  <sub>diagram ref: 160.S.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 322 | Wire 160 (24VDC_FIO) | — | — |
| 322 | Terminal (External) | -X4 | 87 |
| 322 | Terminal (Internal) | -X4 | 3 |
| 322 | Emergency Stop PB | -322ES2 (072-HS-33006A) | 4→3 (NO) |
| 322 | Terminal (Internal) | -X4 | 6 |
| 322 | Terminal (External) | -X4 | 90 |
| 322 | Digital Input Module 750-1405 (%IX17.3 I_LP02_EMERGENCYSTOP) | -400D3.2 | 4 |

**P46 — Alarm / Reset PB (LP02)**  ·  <sub>diagram ref: 160.S.3</sub>
_→ Wire 129 (RESET ALARM)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 322 | Wire 160 (24VDC_FIO) | — | — |
| 322 | Terminal (External) | -X4 | 87 |
| 322 | Terminal (Internal) | -X4 | 3 |
| 322 | Alarm PB | -322S4 | 4→3 (NO) |
| 322 | Terminal (Internal) | -X4 | 5 |
| 322 | Wire 129 (RESET ALARM) | — | — |

**P47 — Elevator Request PB (LP02)**  ·  <sub>diagram ref: 160.S.4</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 322 | Wire 160 (24VDC_FIO) | — | — |
| 322 | Terminal (External) | -X4 | 87 |
| 322 | Terminal (Internal) | -X4 | 3 |
| 322 | Request PB | -322S5 | 4→3 (NO) |
| 322 | Terminal (Internal) | -X4 | 7 |
| 322 | Terminal (External) | -X4 | 91 |
| 322 | Digital Input Module 750-1405 (%IX17.4 I_LP02_ELEVATOR_REQ) | -400D3.2 | 5 |

**P48 — Door Level Detection (LP03)**  ·  <sub>diagram ref: 160.T.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 323 | Wire 160 (24VDC_FIO) | — | — |
| 323 | Terminal (External) | -X4 | 99 |
| 323 | Terminal (Internal) | -X4 | 3 |
| 323 | Terminal (Internal) | -X4 | 11 |
| 323 | Door Level 3 | -072-LS-31323A | — |
| 323 | Terminal (Internal) | -X4 | 12 |
| 323 | Terminal (Internal) | -X4 | 8 |
| 323 | Terminal (External) | -X4 | 104 |
| 323 | Digital Input Module 750-1405 (%IX17.8 I_DOOR_LEVEL_3) | -400D3.2 | 9 |

**P49 — Emergency Stop (LP03)**  ·  <sub>diagram ref: 160.T.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 323 | Wire 160 (24VDC_FIO) | — | — |
| 323 | Terminal (External) | -X4 | 99 |
| 323 | Terminal (Internal) | -X4 | 3 |
| 323 | Emergency Stop PB | -323ES2 (072-HS-33007A) | 4→3 (NO) |
| 323 | Terminal (Internal) | -X4 | 6 |
| 323 | Terminal (External) | -X4 | 102 |
| 323 | Digital Input Module 750-1405 (%IX17.6 I_LP03_EMERGENCYSTOP) | -400D3.2 | 7 |

**P50 — Alarm / Reset PB (LP03)**  ·  <sub>diagram ref: 160.T.3</sub>
_→ Wire 129 (RESET ALARM)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 323 | Wire 160 (24VDC_FIO) | — | — |
| 323 | Terminal (External) | -X4 | 99 |
| 323 | Terminal (Internal) | -X4 | 3 |
| 323 | Alarm PB | -323S4 | 4→3 (NO) |
| 323 | Terminal (Internal) | -X4 | 5 |
| 323 | Wire 129 (RESET ALARM) | — | — |

**P51 — Elevator Request PB (LP03)**  ·  <sub>diagram ref: 160.T.4</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 323 | Wire 160 (24VDC_FIO) | — | — |
| 323 | Terminal (External) | -X4 | 99 |
| 323 | Terminal (Internal) | -X4 | 3 |
| 323 | Request PB | -323S5 | 4→3 (NO) |
| 323 | Terminal (Internal) | -X4 | 7 |
| 323 | Terminal (External) | -X4 | 103 |
| 323 | Digital Input Module 750-1405 (%IX17.7 I_LP03_ELEVATOR_REQ) | -400D3.2 | 8 |

**P52 — Door Level Detection (LP04)**  ·  <sub>diagram ref: 160.U.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 324 | Wire 160 (24VDC_FIO) | — | — |
| 324 | Terminal (External) | -X4 | 111 |
| 324 | Terminal (Internal) | -X4 | 3 |
| 324 | Terminal (Internal) | -X4 | 11 |
| 324 | Door Level 4 | -072-LS-31324A | — |
| 324 | Terminal (Internal) | -X4 | 12 |
| 324 | Terminal (Internal) | -X4 | 8 |
| 324 | Terminal (External) | -X4 | 116 |
| 324 | Digital Input Module 750-1405 (%IX17.11 I_DOOR_LEVEL_4) | -400D3.2 | 12 |

**P53 — Emergency Stop (LP04)**  ·  <sub>diagram ref: 160.U.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 324 | Wire 160 (24VDC_FIO) | — | — |
| 324 | Terminal (External) | -X4 | 111 |
| 324 | Terminal (Internal) | -X4 | 3 |
| 324 | Emergency Stop PB | -324ES2 (072-HS-33008A) | 4→3 (NO) |
| 324 | Terminal (Internal) | -X4 | 6 |
| 324 | Terminal (External) | -X4 | 114 |
| 324 | Digital Input Module 750-1405 (%IX17.9 I_LP04_EMERGENCYSTOP) | -400D3.2 | 10 |

**P54 — Alarm / Reset PB (LP04)**  ·  <sub>diagram ref: 160.U.3</sub>
_→ Wire 129 (RESET ALARM)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 324 | Wire 160 (24VDC_FIO) | — | — |
| 324 | Terminal (External) | -X4 | 111 |
| 324 | Terminal (Internal) | -X4 | 3 |
| 324 | Alarm PB | -324S4 | 4→3 (NO) |
| 324 | Terminal (Internal) | -X4 | 5 |
| 324 | Wire 129 (RESET ALARM) | — | — |

**P55 — Elevator Request PB (LP04)**  ·  <sub>diagram ref: 160.U.4</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 324 | Wire 160 (24VDC_FIO) | — | — |
| 324 | Terminal (External) | -X4 | 111 |
| 324 | Terminal (Internal) | -X4 | 3 |
| 324 | Request PB | -324S5 | 4→3 (NO) |
| 324 | Terminal (Internal) | -X4 | 7 |
| 324 | Terminal (External) | -X4 | 115 |
| 324 | Digital Input Module 750-1405 (%IX17.10 I_LP04_ELEVATOR_REQ) | -400D3.2 | 11 |

**P56 — Door Level Detection (LP05)**  ·  <sub>diagram ref: 160.V.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 325 | Wire 160 (24VDC_FIO) | — | — |
| 325 | Terminal (External) | -X4 | 123 |
| 325 | Terminal (Internal) | -X4 | 3 |
| 325 | Terminal (Internal) | -X4 | 11 |
| 325 | Door Level 5 | -072-LS-31325A | — |
| 325 | Terminal (Internal) | -X4 | 12 |
| 325 | Terminal (Internal) | -X4 | 8 |
| 325 | Terminal (External) | -X4 | 128 |
| 325 | Digital Input Module 750-1405 (%IX17.14 I_DOOR_LEVEL_5) | -400D3.2 | 15 |

**P57 — Emergency Stop (LP05)**  ·  <sub>diagram ref: 160.V.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 325 | Wire 160 (24VDC_FIO) | — | — |
| 325 | Terminal (External) | -X4 | 123 |
| 325 | Terminal (Internal) | -X4 | 3 |
| 325 | Emergency Stop PB | -325ES2 (072-HS-33009A) | 4→3 (NO) |
| 325 | Terminal (Internal) | -X4 | 6 |
| 325 | Terminal (External) | -X4 | 126 |
| 325 | Digital Input Module 750-1405 (%IX17.12 I_LP05_EMERGENCYSTOP) | -400D3.2 | 13 |

**P58 — Alarm / Reset PB (LP05)**  ·  <sub>diagram ref: 160.V.3</sub>
_→ Wire 129 (RESET ALARM)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 325 | Wire 160 (24VDC_FIO) | — | — |
| 325 | Terminal (External) | -X4 | 123 |
| 325 | Terminal (Internal) | -X4 | 3 |
| 325 | Alarm PB | -325S4 | 4→3 (NO) |
| 325 | Terminal (Internal) | -X4 | 5 |
| 325 | Wire 129 (RESET ALARM) | — | — |

**P59 — Elevator Request PB (LP05)**  ·  <sub>diagram ref: 160.V.4</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 325 | Wire 160 (24VDC_FIO) | — | — |
| 325 | Terminal (External) | -X4 | 123 |
| 325 | Terminal (Internal) | -X4 | 3 |
| 325 | Request PB | -325S5 | 4→3 (NO) |
| 325 | Terminal (Internal) | -X4 | 7 |
| 325 | Terminal (External) | -X4 | 127 |
| 325 | Digital Input Module 750-1405 (%IX17.13 I_LP05_ELEVATOR_REQ) | -400D3.2 | 14 |

---

### Wire 161-1 — 24VDC_ES
_⚑ number clash with 161-2 (ES_MCS0001) — see conflict log._

**P01 — Emergency Stop Safety Circuit Loop**  ·  <sub>diagram ref: 161.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | 24VDC Main Supply | Wire 153 | — |
| 300 | Fuse 4A | -300F6 | 1→2 |
| 390 | Emergency Stop Safety Relay Contact | -390K3 | 11→14 (NO) |
| 390 | Emergency Stop Loop Feeder | Wire 269 (ES_LP10) | — |
| 390 | Emergency Stop Safety Relay Coil | -390K3 | A1 |

**P02 — Emergency Stop Status Digital Input**  ·  <sub>diagram ref: 161.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | 24VDC Main Supply | Wire 153 | — |
| 300 | Fuse 4A | -300F6 | 1→2 |
| 390 | Emergency Stop Auxiliary Contact | -390K3 | 14→13 (NO) |
| 390 | 16 CH Digital Input Module (750-1405) | -400D3.1 | 1 (I_EMERGENCYSTOP_OK) |

---

### Wire 161-2 — ES_MCS0001 (e-stop series feeder)
_⚑ number clash with 161-1 (24VDC_ES) — see conflict log._
_Unrelated net to 161-1 — this is the e-stop series feeder Sh301→318 (F1 path 159.A.2.3.A)._

**P01 — Sheet 301 to Sheet 318 Feeder**  ·  <sub>diagram ref: 159.A.2.3.A</sub>
_segment of Wire 159 ES loop; feeds → Wire 228 (ES_LCP01)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 150 | Emergency Stop PB | -150ES8 | 1→2 (NC) |
| 150 | Terminal | -X4 | 11 |
| 301 | Terminal (Wire 161 ES_MCS0001) | -X4 | 11 |
| 318 | Terminal (External) | -X4 | 52 |

---

### Wire 162 — 24VDC_IF

**P01 — ECS Extern Signal to PLC Digital Input**  ·  <sub>diagram ref: 162.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | 10A 24VDC Converter | -300T8 | + |
| 300 | Fuse 4A | -300F7 | 1→2 |
| 330 | ECS Extern Relay | -330K2 | 14→11 (NO) |
| 330 | Digital Input Module (%IX16.6 I_IF_ECS) | -400D3.1 | 7 |

**P02 — Push Button LCR23 Console Wired Connection**  ·  <sub>diagram ref: 162.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | 10A 24VDC Converter | -300T8 | + |
| 300 | Fuse 4A | -300F7 | 1→2 |
| 330 | Terminal | -X8 | 3 |
| 330 | Terminal (Internal) | -X8 | 3→1 |
| 330 | Push Button LCR23 Console Wired | 072-HS-31851 | Leftmost Terminal |

**P03 — ECS Signal to PLC Digital Input**  ·  <sub>diagram ref: 162.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | 10A 24VDC Converter | -300T8 | + |
| 300 | Fuse 4A | -300F7 | 1→2 |
| 330 | Terminal | -X8 | 5 |
| 330 | Terminal (Internal) | -X8 | 5 |
| 330 | ECS Relay Contact | -330K3 | 13→14 (NO) |
| 330 | Terminal (Internal) | -X8 | 6 |
| 330 | Terminal | -X8 | 6 |
| 330 | Digital Input Module (%IX16.6 I_LP06_ECS) | -400D3.1 | 8 |

---

### Wire 163 — PUMP_AUTO1
_Numbered NEW wire — number kept as-is; the 996 prefix is just a path label._

**P01 — PLC Output to HOA Maintenance Switch**  ·  <sub>diagram ref: 996.A</sub>
_original label 996; feeds → Wire 164 (PUMP_AUTO2)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 420 | 16 CH Digital Output Module (750-1504) (%QX6.0 O_PUMP_ON) | -400D4.2 | 1 |
| 301 | Terminal (Internal) | -X4 | 3 |
| 150 | Terminal (External) | -X4 | 3 |
| 150 | Maintenance Switch (HOA Button) | -150HS2 | 4→3 (NO) |
| 150 | Terminal (External) | -X4 | 4 |
| 150 | Wire 164 (PUMP_AUTO2) | — | — |

---

### Wire 164 — PUMP_AUTO2
_Inline-only wire — feed from Wire 163 (PUMP_AUTO1)._

**P01 — Auto Mode Feeder (from Sheet 150 HOA Switch)**  ·  <sub>diagram ref: 164.A</sub>
_feed ← Wire 163 (PUMP_AUTO1)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 420 | Digital Output Module (%QX6.0 O_PUMP_ON) | -400D4.2 | 1 |
| 301 | Terminal | -X4 | 3 |
| 150 | Terminal | -X4 | 3 |
| 150 | Maintenance Switch (HOA Button) | -150HS2 | 4→3 (NO) |
| 150 | Terminal | -X4 | 4 |
| 150 | Wire 164 (PUMP_AUTO2) | — | — |

**P02 — Manual Mode Feeder (from Sheet 301 Pump Manual Relay)**  ·  <sub>diagram ref: 164.B / 159.B.1</sub>
_identical in F1 (159.B.1) and F3 (164.B) — deduped to one_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Pump Manual Relay | -301K9 | 11→14 (NO) |
| 301 | Terminal | -X4 | 4 |
| 150 | Wire 164 (PUMP_AUTO2) | — | — |

---

### Wire 165 — PUMP_ON
_Numbered UPDATED wire — number kept as-is._

**P01 — Pump Contactor & Standstill Heater Control Circuit**  ·  <sub>diagram ref: 165.A / 159.B.2</sub>
_merged: F3 165.A (complete, to pump contactor & SS-heater coils) + unique top feeder row from F1 159.B.2 (-300F4/2)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Pump Manual Relay | -301K9 | 11→14 (NO) |
| 301 | Emergency Stop Safety Relay | -390K3 | 23→24 (NO) |
| 301 | Terminal | -X4 | 5 |
| 150 | Wire 165 (PUMP_ON) | — | — |
| 150 | Circuit Breaker Auxiliary Contact | -101F2 | 13→14 (NO) |
| 150 | PTC Pump Motor Relay Auxiliary Contact | -101K6 | 97→98 (NO) |
| 150 | Common Node (Branch Point at Terminal 98) | — | — |
| 150 | Pump Contactor Coil | -150Q4 | A1 |
| 150 | Standstill Heating Relay Coil | -150K5 | A1 |

---

### Wire 166 — SYSTEM_OK
_Numbered NEW wire — number kept as-is; the 994 prefix is just a path label._

**P01 — System OK Output Control Circuit**  ·  <sub>diagram ref: 994.A</sub>
_original label 994; return → Wire 156-1 (0VDC Rail)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | 16 CH Digital Output Module (750-1504) (%QX6.1 O_SYSTEM_OK) | -400D4.2 | 2 |
| 301 | Terminal (Internal) | -X4 | 6 |
| 150 | Terminal (External) | -X4 | 6 |
| 150 | WH Indicator Lamp (SYSTEM OK) | -150XL5 (072-XL-33001D) | X1 |
| 150 | WH Indicator Lamp (SYSTEM OK) | -150XL5 (072-XL-33001D) | X2 |
| 150 | Wire 156 (0VDC Rail) | — | — |

---

### Wire 218 — ALARM SIGNAL
_Numbered NEW wire — number kept as-is; the 995 prefix is just a path label._

**P01 — Alarm Signal to AM ALARM Indicator / Push Button**  ·  <sub>diagram ref: 995.A</sub>
_original label 995; return → Wire 156-1 (0VDC Rail)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Alarm Feeder Terminal | -X4 | 7 |
| 150 | Terminal (External) | -X4 | 7 |
| 150 | AM ALARM Indicator Lamp / Push Button | -150PB7 | X1 |
| 150 | AM ALARM Indicator Lamp / Push Button | -150PB7 | X2 |
| 150 | Wire 156 (0VDC Rail) | — | — |

---

### Wire 228 — ES_LCP01
_Inline-only wire — exists as the Sheet-318 segment of the emergency-stop series loop (Wire 159, Path 159.A.2.3.B)._

**P01 — Sheet 318 E-Stop Loop**  ·  <sub>diagram ref: 159.A.2.3.B</sub>
_return ← Wire 161-2 (ES_MCS0001); feeds → Wire 243 (ES_LP01)_

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 318 | Terminal (External) | -X4 | 52 |
| 318 | Terminal (Internal) | -X4 | 1 |
| 318 | Emergency Stop PB | -321ES2 | 1→2 (NO) |
| 318 | Terminal (Internal) | -X4 | 2 |
| 318 | Terminal (External) | -X4 | 53 |
| 321 | Wire 228 (ES_LCP01) | — | — |

---

## Conflict Log (number clashes in File 2)

| Symbol | Identity | Source | Precise location |
|---|---|---|---|
| **156-2** | 0VDC_IF (interface 0V) | F3 | Sh330 interface block |
| **156-3** | 0VDC_ES (e-stop 0V, absorbs ex-997) | F3 | Sh300 -X300/6 → Sh390 -390K8 |
| **156-4** | 0VDC_FIO (field-IO 0V) | F2 (inline) | Sh150/301 field-IO returns; tie at Sh318 -X4/55 |
| **158-1** | 24VDC_IO | F1 | Sh300 -300F3 feeder → CPU |
| **158-2** | 24VDC_315JB1 (junction-box tap) | F2 (inline) | Sh315/317 JB 072-JB-31315A |
| **161-1** | 24VDC_ES (supply rail) | F3 | Sh318 area supply rail |
| **161-2** | ES_MCS0001 (e-stop series feeder) | F1 | Sh301 → Sh318, path 159.A.2.3.A |

_Note: 156-1 (0VDC main 0V return rail, F1) lives in File 1 and is deliberately **not** pulled into 156-2/3/4._

---

### Duplicate dropped
_Dropped as a pure duplicate: **Wire 164 Path 164.B (F3)** — its four rows are byte-for-byte identical to **Wire 159 Path 159.B.1 (F1)** (Fuse 4A -300F4/2 → -301K9 11→14 → -X4/4 → Wire 164); kept once under Wire 164 P02 and cross-referenced from Wire 159._