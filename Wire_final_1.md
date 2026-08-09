# Wire Documentation — File 1 of 4

> **Scope:** Wires `100, 102, 104, 105, 108, 109, 110, 112, 126, 129, 130, 131, 132, 133, 134/135, 153, 156-1`.
> Reformatted, deduplicated, and re-labelled only. **No wiring changed** — all connections as verified in the 4 source files.
> Path labels renumbered **P01, P02…** per wire; original dotted codes preserved as `diagram ref` for diagram navigation.

---

### Wire 100 — 380VAC_L1
_Cross-ref: cabinet-heater branch feeds Wire 110 (220VAC_PS); origin -078-MCCE-31202A / L1._

**P01 — Surge Arrestor**  ·  <sub>diagram ref: 100.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | L1 |
| 100 | Terminal | -X1 | 1 |
| 100 | Main Switch 40A | 072-ISW-31001A | 2→1 |
| 100 | Surge Arrestor | -100F | L1 |

**P02 — Cabinet Heater Supply**  ·  <sub>diagram ref: 100.B.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | L1 |
| 100 | Terminal | -X1 | 1 |
| 100 | Main Switch 40A | 072-ISW-31001A | 2→1 |
| 100 | Control Power RCBO 16A 30mA | -100F8 | 1→2 |
| 100 | Thermostat / Thermal Switch | -200S8 | 1→2 (NC) |
| 100 | Cabinet Heater 200W | -200HE8 | L1 |

**P03 — 220VAC Control Power Feeder (To Wire 110 220VAC_PS)**  ·  <sub>diagram ref: 100.B.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | L1 |
| 100 | Terminal | -X1 | 1 |
| 100 | Main Switch 40A | 072-ISW-31001A | 2→1 |
| 100 | Control Power RCBO 16A 30mA | -100F8 | 1→2 |
| 100 | Terminal | -X2 | 6 |

**P04 — Hydraulic Pump Motor**  ·  <sub>diagram ref: 100.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | L1 |
| 100 | Terminal | -X1 | 1 |
| 100 | Main Switch 40A | 072-ISW-31001A | 2→1 |
| 101 | Circuit Breaker 30A | -101F2 | 1→2 |
| 101 | Pump Contactor | -150Q4 | 1→2 |
| 101 | Terminal | -X2 | 1 |
| 101 | 3-phase AC Motor (hydraulic pump) | 072-PM-31101A | U |

**P05 — Standstill/Anticondensation Heater**  ·  <sub>diagram ref: 100.D</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | L1 |
| 100 | Terminal | -X1 | 1 |
| 100 | Main Switch 40A | 072-ISW-31001A | 2→1 |
| 101 | Circuit Breaker 0.25A | -101F4 | 1→2 |
| 101 | SS Heating Aux Contact | -150K5 | 11→12 (NC) |
| 101 | Terminal | -X2 | 4 |
| 101 | Standstill/Anticondensation Heater | 072-TE-31104A | H1 |

---

### Wire 102 — 380VAC_L2
_Cross-ref: L2 phase; origin -078-MCCE-31202A / L2._

**P01 — Surge Arrestor**  ·  <sub>diagram ref: 102.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | L2 |
| 100 | Terminal | -X1 | 2 |
| 100 | Main Switch 40A | 072-ISW-31001A | 4→3 |
| 100 | Surge Arrestor | -100F | L2 |

**P02 — Hydraulic Pump Motor**  ·  <sub>diagram ref: 102.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | L2 |
| 100 | Terminal | -X1 | 2 |
| 100 | Main Switch 40A | 072-ISW-31001A | 4→3 |
| 101 | Circuit Breaker 30A | -101F2 | 3→4 |
| 101 | Pump Contactor | -150Q4 | 3→4 |
| 101 | Terminal | -X2 | 2 |
| 101 | 3-phase AC Motor (hydraulic pump) | 072-PM-31101A | V |

**P03 — Standstill/Anticondensation Heater**  ·  <sub>diagram ref: 102.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | L2 |
| 100 | Terminal | -X1 | 2 |
| 100 | Main Switch 40A | 072-ISW-31001A | 4→3 |
| 101 | Circuit Breaker 0.25A | -101F4 | 3→4→5→6 |
| 101 | SS Heating Aux Contact | -150K5 | 21→22 (NC) |
| 101 | Terminal | -X2 | 5 |
| 101 | Standstill/Anticondensation Heater | 072-TE-31104A | H2 |

---

### Wire 104 — 380VAC_L3
_Cross-ref: L3 phase; origin -078-MCCE-31202A / L3._

**P01 — Surge Arrestor**  ·  <sub>diagram ref: 104.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | L3 |
| 100 | Terminal | -X1 | 3 |
| 100 | Main Switch 40A | 072-ISW-31001A | 6→5 |
| 100 | Surge Arrestor | -100F | L3 |

**P02 — Hydraulic Pump Motor**  ·  <sub>diagram ref: 104.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | L3 |
| 100 | Terminal | -X1 | 3 |
| 100 | Main Switch 40A | 072-ISW-31001A | 6→5 |
| 101 | Circuit Breaker 30A | -101F2 | 5→6 |
| 101 | Pump Contactor | -150Q4 | 5→6 |
| 101 | Terminal | -X2 | 3 |
| 101 | 3-phase AC Motor (hydraulic pump) | 072-PM-31101A | W |

---

### Wire 105 — 380VAC_N
_Cross-ref: neutral rail; 0VAC branch feeds Wire 112 (0VAC_PS). No formal wire name in source._

**P01 — Surge Arrestor**  ·  <sub>diagram ref: 105.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | N |
| 100 | Terminal | -X1 | 4 |
| 100 | Main Switch 40A | 072-ISW-31001A | N→N |
| 100 | Surge Arrestor | -100F | N |

**P02 — Cabinet Heating**  ·  <sub>diagram ref: 105.B.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | N |
| 100 | Terminal | -X1 | 4 |
| 100 | Main Switch 40A | 072-ISW-31001A | N→N |
| 100 | Control Power RCBO 16A 30mA | -100F8 | N→N |
| 100 | Cabinet Heater 200W | -200HE8 | N |

**P03 — 0VAC Power Feeder (To Wire 112 0VAC_PS)**  ·  <sub>diagram ref: 105.B.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Power Supply | -078-MCCE-31202A | N |
| 100 | Terminal | -X1 | 4 |
| 100 | Main Switch 40A | 072-ISW-31001A | N→N |
| 100 | Control Power RCBO 16A 30mA | -100F8 | N→N |
| 100 | Terminal | -X2 | 7 |

---

### Wire 108 — (unnamed — PTC Pump Motor Relay return)
_Cross-ref: **inline-only wire, no dedicated table.** It is the return leg of PTC Pump Motor Relay -101K6; documented within Path 156.C.1 (0VDC return, see Wire 156-1 below) and supplied by Wire 159 Path 159.A.1 (24VDC_PS, File 2). return → 156-1 (0VDC); supply → 159 (File 2)._

---

### Wire 109 — PE_PS
_Cross-ref: protective-earth rail; single origin -X1/PE, distributed to all field grounds._

**P01 — Surge Arrestor Grounding**  ·  <sub>diagram ref: 109.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Surge Arrestor | -100F | PE |

**P02 — Service Socket Grounding**  ·  <sub>diagram ref: 109.B.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 200 | Service Socket | -200XD4 | PE |

**P03 — Enclosure Lighting Grounding**  ·  <sub>diagram ref: 109.B.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 200 | Terminal | -X2 | PE |
| 200 | Lighting Powerpack | -072-ESL-31200A | PE |
| 200 | Lighting Elevator | -072-ESL-31201A | PE |

**P04 — 24VDC Converter Grounding**  ·  <sub>diagram ref: 109.B.3</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 200 | 10A 24VDC Converter | -300T8 | PE |

**P05 — Control Panel Ground Feeder**  ·  <sub>diagram ref: 109.B.4</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 301 | Terminal | -X4 | PE |

**P06 — Proportional Solenoid Winch Grounding**  ·  <sub>diagram ref: 109.B.5.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 309 | Terminal | -X4 | PE |
| 309 | Proportional Solenoid Winch | -072-SDY-31309A | PE |

**P07 — Position Winch Grounding**  ·  <sub>diagram ref: 109.B.5.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 309 | Terminal | -X4 | PE |
| 309 | Position Winch | -072-ZE-31309A | PE |

**P08 — Proportional Solenoid Luffing Grounding**  ·  <sub>diagram ref: 109.B.6.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 310 | Proportional Solenoid Luffing | -072-SDY-31055A | PE |

**P09 — Proportional Solenoid Slewing Grounding**  ·  <sub>diagram ref: 109.B.6.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 310 | Proportional Solenoid Slewing | -072-SDY-31056A | PE |

**P10 — Proportional Solenoid Telescoping Grounding**  ·  <sub>diagram ref: 109.B.6.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 310 | Proportional Solenoid Telescoping | -072-SDY-31057A | PE |

**P11 — Lever Luffing Grounding**  ·  <sub>diagram ref: 109.B.6.D</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 310 | Lever Luffing | -072-ZE-31055A | PE |

**P12 — Lever Slewing Grounding**  ·  <sub>diagram ref: 109.B.6.E</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 310 | Lever Slewing | -072-ZE-31056A | PE |

**P13 — Lever Telescoping Grounding**  ·  <sub>diagram ref: 109.B.6.F</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 310 | Lever Telescoping | -072-ZE-31057A | PE |

**P14 — Position Luffing Grounding**  ·  <sub>diagram ref: 109.B.6.G</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 311 | Position Luffing | -072-ZE-31058A | PE |

**P15 — Position Slewing Grounding**  ·  <sub>diagram ref: 109.B.6.H</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 311 | Position Slewing | -072-ZE-31059A | PE |

**P16 — Automode Solenoid Grounding**  ·  <sub>diagram ref: 109.B.7.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 316 | Automode Solenoid | -072-SDY-31166A | PE |

**P17 — Latching Solenoid Grounding**  ·  <sub>diagram ref: 109.B.7.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 316 | Latching Solenoid | -072-SDY-31167A | PE |

**P18 — Auto ESD Signal Relay Grounding**  ·  <sub>diagram ref: 109.B.8</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 100 | Terminal | -X2 | PE |
| 330 | Auto ESD Signal SIS to SIL3 Relay | 072-XS-31853 | PE |

**P19 — Hydraulic Pump Motor Grounding**  ·  <sub>diagram ref: 109.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X1 | PE |
| 101 | Terminal | -X2 | PE |
| 101 | 3-phase AC Motor (hydraulic pump) | 072-PM-31101A | PE |

---

### Wire 110 — 220VAC_PS
_Cross-ref: fed from Wire 100 Path 100.B.2; supplies 24VDC converter -300T8._

**P01 — Cabinet Heating**  ·  <sub>diagram ref: 110.A.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X2 | 6 |
| 200 | Terminal | -X2 | 1 |
| 200 | Circuit Breaker 10A (SERVICES) | -200F3 | 1→2 |
| 200 | Thermal Switch | -200S3 | 1→2 (NC) |
| 200 | Cabinet Heater 20W | -200HE3 | L1 |

**P02 — Service Socket Power Supply**  ·  <sub>diagram ref: 110.A.2.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X2 | 6 |
| 200 | Terminal | -X2 | 1 |
| 200 | Circuit Breaker 10A (SERVICES) | -200F3 | 1→2 |
| 200 | Service Socket | -200XD4 | L |

**P03 — Cabinet & Elevator Lighting**  ·  <sub>diagram ref: 110.A.2.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X2 | 6 |
| 200 | Terminal | -X2 | 1 |
| 200 | Circuit Breaker 10A (SERVICES) | -200F3 | 1→2 |
| 200 | Lighting Aux Contact | -420K8 | 11→14 (NO) |
| 200 | Terminal | -X2 | 3 |
| 200 | Lighting Powerpack | -072-ESL-31200A | L |
| 200 | Lighting Elevator | -072-ESL-31201A | L |

**P04 — 24VDC Power Supply Feeder**  ·  <sub>diagram ref: 110.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X2 | 6 |
| 200 | Terminal | -X2 | 1 |
| 200 | Circuit Breaker 10A (24VDC POWER SUPPLY) | -200F7 | 1→2 |
| 200 | 10A 24VDC Converter | -300T8 | L |

---

### Wire 112 — 0VAC_PS
_Cross-ref: fed from Wire 105 Path 105.B.2; neutral return for services + 24VDC converter._

**P01 — Cabinet Heating Neutral**  ·  <sub>diagram ref: 112.A.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X2 | 7 |
| 100 | Terminal | -X2 | 2 |
| 200 | Circuit Breaker 10A (SERVICES) | -200F3 | 3→4 |
| 200 | Cabinet Heater 20W | -200HE3 | N |

**P02 — Service Socket Neutral**  ·  <sub>diagram ref: 112.A.2.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X2 | 7 |
| 100 | Terminal | -X2 | 2 |
| 200 | Circuit Breaker 10A (SERVICES) | -200F3 | 3→4 |
| 200 | Service Socket | -200XD4 | N |

**P03 — Cabinet & Elevator Lighting Neutral**  ·  <sub>diagram ref: 112.A.2.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X2 | 7 |
| 100 | Terminal | -X2 | 2 |
| 200 | Circuit Breaker 10A (SERVICES) | -200F3 | 3→4 |
| 200 | Lighting Aux Contact | -420K8 | 21→24 (NO) |
| 200 | Terminal | -X2 | 4 |
| 200 | Lighting Powerpack | -072-ESL-31200A | N |
| 200 | Lighting Elevator | -072-ESL-31201A | N |

**P04 — 24VDC Power Supply Neutral Feeder**  ·  <sub>diagram ref: 112.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 100 | Terminal | -X2 | 7 |
| 100 | Terminal | -X2 | 2 |
| 200 | Circuit Breaker 10A (24VDC POWER SUPPLY) | -200F7 | 3→4 |
| 200 | 10A 24VDC Converter | -300T8 | N |

---

### Wire 126 — PUMP MANUAL
_Cross-ref: supply fed from Wire 159 Path 159.A.2.1 (AUTO-MAN switch, File 2); drives Pump Manual Relay -301K9._

**P01 — Pump Manual Relay Coil Feeder**  ·  <sub>diagram ref: 126.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Fuse 4A | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Maintenance Switch (HOA Button) | -150HS2 | 3→4 (NO) |
| 150 | Terminal | -X4 | 10 |
| 301 | Terminal | -X4 | 10 |
| 301 | Pump Manual Relay | -301K9 | A1 |

---

### Wire 129 — RESET ALARM
_Cross-ref: appears in F1 (full A–H) and F3 (single 129.G); per dedup rule the longer F1 version is kept. Supply origin -300F4 (Fuse 4A)._

**P01 — Reset PB Sheet 318 Control Circuit**  ·  <sub>diagram ref: 129.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Fuse 4A | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Reset Alarm PB | -150PB7 | 3→4 (NO) |
| 150 | Terminal | -X4 | 9 |
| 301 | Terminal | -X4 | 9 |
| 318 | Terminal (External) | -X4 | 56 |
| 318 | Terminal (Internal) | -X4 | 5 |
| 318 | Reset PB | -318S3 | 3→4 (NO) |

**P02 — Reset PB Sheet 321 Control Circuit**  ·  <sub>diagram ref: 129.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Fuse 4A | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Reset Alarm PB | -150PB7 | 3→4 (NO) |
| 150 | Terminal | -X4 | 9 |
| 301 | Terminal | -X4 | 9 |
| 321 | Terminal (External) | -X4 | 77 |
| 321 | Terminal (Internal) | -X4 | 5 |
| 321 | Reset PB | -321S4 | 3→4 (NO) |

**P03 — Reset PB Sheet 322 Control Circuit**  ·  <sub>diagram ref: 129.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Fuse 4A | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Reset Alarm PB | -150PB7 | 3→4 (NO) |
| 150 | Terminal | -X4 | 9 |
| 301 | Terminal | -X4 | 9 |
| 322 | Terminal (External) | -X4 | 89 |
| 322 | Terminal (Internal) | -X4 | 5 |
| 322 | Reset PB | -322S4 | 3→4 (NO) |

**P04 — Reset PB Sheet 323 Control Circuit**  ·  <sub>diagram ref: 129.D</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Fuse 4A | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Reset Alarm PB | -150PB7 | 3→4 (NO) |
| 150 | Terminal | -X4 | 9 |
| 301 | Terminal | -X4 | 9 |
| 323 | Terminal (External) | -X4 | 101 |
| 323 | Terminal (Internal) | -X4 | 5 |
| 323 | Reset PB | -323S4 | 3→4 (NO) |

**P05 — Reset PB Sheet 324 Control Circuit**  ·  <sub>diagram ref: 129.E</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Fuse 4A | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Reset Alarm PB | -150PB7 | 3→4 (NO) |
| 150 | Terminal | -X4 | 9 |
| 301 | Terminal | -X4 | 9 |
| 324 | Terminal (External) | -X4 | 113 |
| 324 | Terminal (Internal) | -X4 | 5 |
| 324 | Reset PB | -324S4 | 3→4 (NO) |

**P06 — Reset PB Sheet 325 Control Circuit**  ·  <sub>diagram ref: 129.F</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Fuse 4A | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Reset Alarm PB | -150PB7 | 3→4 (NO) |
| 150 | Terminal | -X4 | 9 |
| 301 | Terminal | -X4 | 9 |
| 325 | Terminal (External) | -X4 | 125 |
| 325 | Terminal (Internal) | -X4 | 5 |
| 325 | Reset PB | -325S4 | 3→4 (NO) |

**P07 — Reset Emergency Stop PLC Output**  ·  <sub>diagram ref: 129.G</sub>

_F3 variant tags this PLC output %QX6.8 O_RESET_EMERGENCY_STOP (-400D4.2 / 9) → -390K7 A1; kept here as reference._

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Fuse 4A | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Reset Alarm PB | -150PB7 | 3→4 (NO) |
| 150 | Terminal | -X4 | 9 |
| 301 | Terminal | -X4 | 9 |
| 390 | Reset Emergency Stop PLC Output Module | -400D42 | 9 |

**P08 — Reset Emergency Stop Relay Coil Return Feeder**  ·  <sub>diagram ref: 129.H</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 300 | Fuse 4A | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Reset Alarm PB | -150PB7 | 3→4 (NO) |
| 150 | Terminal | -X4 | 9 |
| 301 | Terminal | -X4 | 9 |
| 390 | Reset Emergency Stop Relay | -390K7 | A1 |

---

### Wire 130 — EMERGENCY STOP
_Cross-ref: **inline-only.** -150ES8 NC contact net at Sheet 150/301 that opens the E-stop series loop. Supply from Wire 159 (24VDC_PS, File 2); continues as Wire 161 ES_MCS0001 (File 2) through the ES loop (Sheets 318→390). Defining segment shown below (from Path 159.A.2.3.A)._

**P01 — Emergency Stop NC Contact — Sheet 150 to Sheet 301 (feeds Wire 161)**  ·  <sub>diagram ref: 159.A.2.3.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 150 | Emergency Stop PB | -150ES8 | 1→2 (NC) |
| 150 | Terminal | -X4 | 11 |
| 301 | Terminal (Wire 161 ES_MCS0001) | -X4 | 11 |
| 318 | Terminal (External) | -X4 | 52 |

---

### Wire 131 — IO_ES
_Cross-ref: **inline-only** (documented within Wire 159, File 2). Supply origin -300F4 (24VDC_PS, File 2); Wire 131 segment = -X4/12 (Sh301) → PLC DI %IX16.1._

**P01 — Emergency Stop NO Contact to PLC Digital Input**  ·  <sub>diagram ref: 159.A.2.4</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Emergency Stop PB (NO Contact) | -150ES8 (072-HS-33001B) | 3→4 (NO) |
| 150 | Terminal | -X4 | 12 |
| 301 | Terminal (Wire 131 IO_ES) | -X4 | 12 |
| 301 | Digital Input Module (%IX16.1 I_MCB0001_ES) | -400D3.1 | 2 |

---

### Wire 132 — FB_PUMP
_Cross-ref: **inline-only** (documented within Wire 159, File 2). Wire 132 segment = -X4/13 (Sh301) → PLC DI %IX16.2._

**P01 — Pump Contactor NO Auxiliary Contact to PLC Digital Input**  ·  <sub>diagram ref: 159.A.2.5</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 150 | Pump Contactor Auxiliary Switch | -150Q4 | 13→14 (NO) |
| 150 | Terminal | -X4 | 13 |
| 301 | Terminal (Wire 132 FB_PUMP) | -X4 | 13 |
| 301 | Digital Input Module (%IX16.2 I_PUMP_FB) | -400D3.1 | 3 |

---

### Wire 133 — AL_PUMP
_Cross-ref: **inline-only** (documented within Wire 159, File 2). Wire 133 segment = -X4/14 (Sh301) → PLC DI %IX16.3._

**P01 — PTC Pump Motor Relay NC Contact to PLC Digital Input**  ·  <sub>diagram ref: 159.A.2.6</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 101 | PTC Pump Motor Relay | -101K6 | 95→96 (NC) |
| 150 | Terminal | -X4 | 14 |
| 301 | Terminal (Wire 133 AL_PUMP) | -X4 | 14 |
| 301 | Digital Input Module (%IX16.3 I_PUMP_TH_ALARM) | -400D3.1 | 4 |

---

### Wire 134/135 — GEN_ALARM  (clash: one net, two numbers — kept split)
_Cross-ref: **134 = Sheet 301**, **135 = Sheet 150** (one net, two numbers, never merged). **Inline-only** within Wire 159 (File 2). Sheet-150 branches OR at a common node, cross to Sheet 301, terminate at PLC DI %IX16.4 I_TH_ALARM._

#### 135 — Sheet 150 side (source-side gather)

**P01 — -100F6 Auxiliary Contact Branch**  ·  <sub>diagram ref: 159.A.2.7</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 100 | Overcurrent Protection Auxiliary Contact | -100F6 | 11→14 (NO) |
| 150 | Common Node (OR-ed Connection) | — | — |

**P02 — -101F4 Auxiliary Contact Branch**  ·  <sub>diagram ref: 159.A.2.8</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 301 | Fuse 4A Supply Feeder | -300F4 | 2 |
| 301 | Terminal | -X4 | 1 |
| 150 | Terminal | -X4 | 1 |
| 101 | Overcurrent Protection Auxiliary Contact | -101F4 | 11→14 (NO) |
| 150 | Common Node (OR-ed Connection) | — | — |

#### 134 — Sheet 301 side (PLC input)

**P01 — Sheet 150 Common Node to PLC Digital Input (Sheet 301)**  ·  <sub>diagram ref: 159 Common Continuation</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 150 | Common Node (OR-ed Connection) | — | — |
| 150 | Terminal | -X4 | 15 |
| 301 | Terminal (Wire 134/135 GEN_ALARM) | -X4 | 15 |
| 301 | Digital Input Module (%IX16.4 I_TH_ALARM) | -400D3.1 | 5 |

---

### Wire 153 — 24VDC
_Cross-ref: appeared twice in F1 with different path sets — merged here into one section (all unique paths A/B/C kept). Origin -300T8 (+); feeds Wires 157, 158, 159._

**P01 — 24VDC CPU Supply Feeder (To Wire 157)**  ·  <sub>diagram ref: 153.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | + |
| 300 | Fuse 4A | -300F2 | 1→2 |

**P02 — 24VDC IO Supply Feeder (To Wire 158)**  ·  <sub>diagram ref: 153.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | + |
| 300 | Fuse 4A | -300F3 | 1→2 |

**P03 — 24VDC MCB0001 Supply Feeder (To Wire 159)**  ·  <sub>diagram ref: 153.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | + |
| 300 | Fuse 4A | -300F4 | 1→2 |

---

### Wire 156-1 — 0VDC (main 0V return rail)
_Cross-ref: shared 0V return for many outputs; origin -300T8 (M). Also the return rail for renumbered outputs 465/466 and 481–490 (Files 2–4). The separate identities 156-2 (0VDC_IF), 156-3 (0VDC_ES) and 156-4 (0VDC_FIO) are **not** included here — they live in File 2._

**P01 — CPU 0VDC Supply**  ·  <sub>diagram ref: 156.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 2 |
| 410 | CPU 750-8203 | -400D2 | 0V |

**P02 — CPU Negative Supply**  ·  <sub>diagram ref: 156.B.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 3 |
| 410 | CPU 750-8203 | -400D2 | - |

**P03 — Lighting Output Control Circuit**  ·  <sub>diagram ref: 156.B.2.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 3 |
| 420 | Lighting Relay Coil Return | -420K8 | A2 |
| 420 | Lighting Relay Coil Supply | -420K8 | A1 |
| 420 | Digital Output Module (%QX7.13 O_LIGHTING) | -400D4.3 | 14 |

**P04 — Green Light Output Control Circuit**  ·  <sub>diagram ref: 156.B.2.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 3 |
| 420 | Green Light Relay Coil Return | -420K7 | A2 |
| 420 | Green Light Relay Coil Supply | -420K7 | A1 |
| 420 | Digital Output Module (%QX6.7 O_GREEN_LIGHT) | -400D4.2 | 8 |

**P05 — Yellow Light Output Control Circuit**  ·  <sub>diagram ref: 156.B.2.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 3 |
| 420 | Yellow Light Relay Coil Return | -420K6 | A2 |
| 420 | Yellow Light Relay Coil Supply | -420K6 | A1 |
| 420 | Digital Output Module (%QX6.6 O_YELLOW_LIGHT) | -400D4.2 | 7 |

**P06 — Red Light Off Output Control Circuit**  ·  <sub>diagram ref: 156.B.2.D</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 3 |
| 420 | Red Light Off Relay Coil Return | -420K5 | A2 |
| 420 | Red Light Off Relay Coil Supply | -420K5 | A1 |
| 420 | Digital Output Module (%QX6.5 O_RED_SIGNAL_OFF) | -400D4.2 | 6 |

**P07 — ECS Sound Output Control Circuit**  ·  <sub>diagram ref: 156.B.2.E</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 3 |
| 420 | ECS Sound Relay Coil Return | -420K4 | A2 |
| 420 | ECS Sound Relay Coil Supply | -420K4 | A1 |
| 420 | Digital Output Module (%QX6.4 O_SOUNDER_ECS) | -400D4.2 | 5 |

**P08 — Alarm Sound Output Control Circuit**  ·  <sub>diagram ref: 156.B.2.F</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 3 |
| 420 | Alarm Sound Relay Coil Return | -420K3 | A2 |
| 420 | Alarm Sound Relay Coil Supply | -420K3 | A1 |
| 420 | Digital Output Module (%QX6.3 O_SOUNDER_ALARM) | -400D4.2 | 4 |

**P09 — Sounder Output Control Circuit**  ·  <sub>diagram ref: 156.B.2.G</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 3 |
| 420 | Sounder Relay Coil Return | -420K2 | A2 |
| 420 | Sounder Relay Coil Supply | -420K2 | A1 |
| 420 | Digital Output Module (%QX6.2 O_SOUNDER_ON) | -400D4.2 | 3 |

**P10 — Latching Off Output Control Circuit**  ·  <sub>diagram ref: 156.B.3.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 3 |
| 421 | Latching Off Relay Coil Return | -421K7 | A2 |
| 421 | Latching Off Relay Coil Supply | -421K7 | A1 |
| 421 | Digital Output Module (%QX6.15 O_LATCHING_OFF) | -400D4.2 | 16 |

**P11 — Latching On Output Control Circuit**  ·  <sub>diagram ref: 156.B.3.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 3 |
| 421 | Latching On Relay Coil Return | -421K6 | A2 |
| 421 | Latching On Relay Coil Supply | -421K6 | A1 |
| 421 | Digital Output Module (%QX6.14 O_LATCHING_ON) | -400D4.2 | 15 |

**P12 — Automode Off Output Control Circuit**  ·  <sub>diagram ref: 156.B.3.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 3 |
| 421 | Automode Off Relay Coil Return | -421K5 | A2 |
| 421 | Automode Off Relay Coil Supply | -421K5 | A1 |
| 421 | Digital Output Module (%QX6.13 O_AUTOMATICMODE_OFF) | -400D4.2 | 14 |

**P13 — Automode On Output Control Circuit**  ·  <sub>diagram ref: 156.B.3.D</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 3 |
| 421 | Automode On Relay Coil Return | -421K4 | A2 |
| 421 | Automode On Relay Coil Supply | -421K4 | A1 |
| 421 | Digital Output Module (%QX6.12 O_VALVEAUTOMATICMODE) | -400D4.2 | 13 |

**P14 — PTC Pump Motor Relay Return (To Wire 108)**  ·  <sub>diagram ref: 156.C.1</sub>

_return leg = Wire 108 (inline)._

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 4 |
| 301 | Terminal | -X4 | 2 |
| 150 | Terminal | -X4 | 2 |
| 101 | PTC Pump Motor Relay | -101K6 | A2 |

**P15 — SS Heating & Pump Contactor Coil Return**  ·  <sub>diagram ref: 156.C.2.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 4 |
| 301 | Terminal | -X4 | 2 |
| 150 | Terminal | -X4 | 2 |
| 150 | SS Heating Coil | -150K5 | A2 |
| 150 | Pump Contactor Coil | -150Q4 | A2 |

**P16 — SYSTEM OK Indicator Lamp Return**  ·  <sub>diagram ref: 156.C.2.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 4 |
| 301 | Terminal | -X4 | 2 |
| 150 | Terminal | -X4 | 2 |
| 150 | WH Indicator Lamp SYSTEM OK | -150XL5 (072-XL-33001D) | X2 |

**P17 — ALARM Indicator Lamp Return**  ·  <sub>diagram ref: 156.C.2.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 4 |
| 301 | Terminal | -X4 | 2 |
| 150 | Terminal | -X4 | 2 |
| 150 | AM Indicator Lamp ALARM | -150XL6 (072-XL-33001E) | X2 |

**P18 — Temperature Sensor Module 0VDC Return**  ·  <sub>diagram ref: 156.D.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 305 | 4CH Analog Input Module (Temperature Sensor) | -400D6.3 | 2 |

**P19 — Horn S3 Control Circuit Return**  ·  <sub>diagram ref: 156.D.2.A.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 309 | Terminal (Internal) | -X4 | 7 |
| 309 | Terminal (Internal) | -X4 | 8 |
| 309 | Terminal (External) | -X4 | 26 |
| 309 | Alarm Sound Relay Aux Contact | -420K3 | 11→14 (NO) |
| 309 | Terminal (External) | -X4 | 27 |
| 309 | Terminal (Internal) | -X4 | 9 |
| 309 | Horn / Sounder | -072-XA-31309A | S3 |

**P20 — Horn S2 Control Circuit Return**  ·  <sub>diagram ref: 156.D.2.A.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 309 | Terminal (Internal) | -X4 | 7 |
| 309 | Terminal (Internal) | -X4 | 8 |
| 309 | Terminal (External) | -X4 | 26 |
| 309 | ECS Sound Relay Aux Contact | -420K4 | 11→14 (NO) |
| 309 | Terminal (External) | -X4 | 28 |
| 309 | Terminal (Internal) | -X4 | 10 |
| 309 | Horn / Sounder | -072-XA-31309A | S2 |

**P21 — Luffing Lever AI Return**  ·  <sub>diagram ref: 156.D.2.B.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 310 | 4CH Analog Input Module (Luffing Lever Demand) | -400D5.4 | 3 |

**P22 — Lever Telescoping Potentiometer Return**  ·  <sub>diagram ref: 156.D.2.B.2.A.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 310 | Terminal (External) | -X5 | 9 |
| 310 | Terminal (Internal) | -X5 | 18 |
| 310 | Lever Telescoping Potentiometer | -072-ZE-31057A | 3 |

**P23 — Lever Slewing Potentiometer Return**  ·  <sub>diagram ref: 156.D.2.B.2.A.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 310 | Terminal (External) | -X5 | 9 |
| 310 | Terminal (Internal) | -X5 | 15 |
| 310 | Lever Slewing Potentiometer | -072-ZE-31056A | 3 |

**P24 — Lever Luffing Potentiometer Return**  ·  <sub>diagram ref: 156.D.2.B.2.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 310 | Terminal (External) | -X5 | 9 |
| 310 | Terminal (Internal) | -X5 | 12 |
| 310 | Lever Luffing Potentiometer | -072-ZE-31055A | 3 |

**P25 — Slewing Lever AI Return**  ·  <sub>diagram ref: 156.D.2.B.3</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 310 | 4CH Analog Input Module (Slewing Lever Demand) | -400D5.4 | 7 |

**P26 — Telescoping Lever AI Return**  ·  <sub>diagram ref: 156.D.2.B.4</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 310 | 4CH Analog Input Module (Telescoping Lever Demand) | -400D5.4 | 4 |

**P27 — Position Luffing Sensor Return**  ·  <sub>diagram ref: 156.D.2.B.5</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 311 | Terminal (External) | -X5 | 15 |
| 311 | Terminal (Internal) | -X5 | 20 |
| 311 | Position Luffing Sensor | -072-ZE-31058A | 3 |

**P28 — Green Signal Lamp Return (Auto Mode Started)**  ·  <sub>diagram ref: 156.D.2.B.6.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 316 | Terminal (External) | -X4 | 38 |
| 316 | Terminal (Internal) | -X4 | 9 |
| 316 | Green Signal Lamp (Auto Mode Started) | -072-ESL-31162A | N |

**P29 — White Signal Lamp Return (Controls Active)**  ·  <sub>diagram ref: 156.D.2.B.6.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 316 | Terminal (External) | -X4 | 38 |
| 316 | Terminal (Internal) | -X4 | 11 |
| 316 | White Signal Lamp (Controls Active) | -072-ESL-31163A | N |

**P30 — Amber Signal Lamp Return (Alarm Caution)**  ·  <sub>diagram ref: 156.D.2.B.6.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 316 | Terminal (External) | -X4 | 38 |
| 316 | Terminal (Internal) | -X4 | 13 |
| 316 | Amber Signal Lamp (Alarm Caution) | -072-ESL-31164A | N |

**P31 — Auto Mode Solenoid Valve Return**  ·  <sub>diagram ref: 156.D.2.B.6.D</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 316 | Terminal (External) | -X4 | 38 |
| 316 | Terminal (Internal) | -X4 | 17 |
| 316 | Auto Mode Solenoid Valve | -072-SDY-31166A | 1 |

**P32 — Latching Solenoid Valve Return**  ·  <sub>diagram ref: 156.D.2.B.6.E</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 316 | Terminal (External) | -X4 | 38 |
| 316 | Terminal (Internal) | -X4 | 20 |
| 316 | Latching Solenoid Valve | -072-SDY-31167A | 1 |

**P33 — Elevator Level Detection Return (0VDC_315JB1)**  ·  <sub>diagram ref: 156.D.2.B.6.F</sub>

_via Wire 158 / 24VDC_315JB1 (File 2)._

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 316 | Terminal (External) | -X4 | 38 |
| 317 | Terminal (Internal) | -X4 | 22 |
| 317 | Elevator Level Detection Sensor | -072-LS-31172A | BU |

**P34 — Luffing UP Detection Return (0VDC_315JB1)**  ·  <sub>diagram ref: 156.D.2.B.6.G</sub>

_via Wire 158 / 24VDC_315JB1 (File 2)._

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 316 | Terminal (External) | -X4 | 38 |
| 317 | Terminal (Internal) | -X4 | 25 |
| 317 | Luffing UP Detection Sensor | -072-LS-31173A | BU |

**P35 — Luffing DOWN Detection Return (0VDC_315JB1)**  ·  <sub>diagram ref: 156.D.2.B.6.H</sub>

_via Wire 158 / 24VDC_315JB1 (File 2)._

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 316 | Terminal (External) | -X4 | 38 |
| 317 | Terminal (Internal) | -X4 | 28 |
| 317 | Luffing DOWN Detection Sensor | -072-LS-31174A | BU |

**P36 — Analog Input Module 0VDC Return**  ·  <sub>diagram ref: 156.D.2.B.7</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 317 | 4CH Analog Input Module | -400D6.3 | 6 |

**P37 — AM Indicator Light Return (Sheet 318)**  ·  <sub>diagram ref: 156.D.2.B.9.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 318 | Terminal (External) | -X4 | 55 |
| 318 | Terminal (Internal) | -X4 | 4 |
| 318 | AM Indicator Light | -318H1 | X2 |

**P38 — GN Indicator Light 1 Return (Sheet 318)**  ·  <sub>diagram ref: 156.D.2.B.9.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 318 | Terminal (External) | -X4 | 55 |
| 318 | Terminal (Internal) | -X4 | 4 |
| 318 | GN Indicator Light | -318H2 | X2 |

**P39 — GN Indicator Light 2 Return (Sheet 318)**  ·  <sub>diagram ref: 156.D.2.B.9.C</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 318 | Terminal (External) | -X4 | 55 |
| 318 | Terminal (Internal) | -X4 | 4 |
| 318 | GN Indicator Light | -318H3 | X2 |

**P40 — GN Indicator Light 3 Return (Sheet 318)**  ·  <sub>diagram ref: 156.D.2.B.9.D</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 318 | Terminal (External) | -X4 | 55 |
| 318 | Terminal (Internal) | -X4 | 4 |
| 318 | GN Indicator Light | -318H4 | X2 |

**P41 — AM Indicator Light Return (Sheet 321)**  ·  <sub>diagram ref: 156.D.2.B.10.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 321 | Terminal (External) | -X4 | 76 |
| 321 | Terminal (Internal) | -X4 | 4 |
| 321 | AM Indicator Light | -321H1 | X2 |

**P42 — GN Indicator Light Return (Sheet 321)**  ·  <sub>diagram ref: 156.D.2.B.10.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 321 | Terminal (External) | -X4 | 76 |
| 321 | Terminal (Internal) | -X4 | 4 |
| 321 | GN Indicator Light | -321H2 | X2 |

**P43 — AM Indicator Light Return (Sheet 322)**  ·  <sub>diagram ref: 156.D.2.B.11.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 322 | Terminal (External) | -X4 | 88 |
| 322 | Terminal (Internal) | -X4 | 4 |
| 322 | AM Indicator Light | -322H1 | X2 |

**P44 — GN Indicator Light Return (Sheet 322)**  ·  <sub>diagram ref: 156.D.2.B.11.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 322 | Terminal (External) | -X4 | 88 |
| 322 | Terminal (Internal) | -X4 | 4 |
| 322 | GN Indicator Light | -322H2 | X2 |

**P45 — AM Indicator Light Return (Sheet 323)**  ·  <sub>diagram ref: 156.D.2.B.12.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 323 | Terminal (External) | -X4 | 100 |
| 323 | Terminal (Internal) | -X4 | 4 |
| 323 | AM Indicator Light | -323H1 | X2 |

**P46 — GN Indicator Light Return (Sheet 323)**  ·  <sub>diagram ref: 156.D.2.B.12.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 323 | Terminal (External) | -X4 | 100 |
| 323 | Terminal (Internal) | -X4 | 4 |
| 323 | GN Indicator Light | -323H2 | X2 |

**P47 — AM Indicator Light Return (Sheet 324)**  ·  <sub>diagram ref: 156.D.2.B.13.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 324 | Terminal (External) | -X4 | 112 |
| 324 | Terminal (Internal) | -X4 | 4 |
| 324 | AM Indicator Light | -324H1 | X2 |

**P48 — GN Indicator Light Return (Sheet 324)**  ·  <sub>diagram ref: 156.D.2.B.13.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 324 | Terminal (External) | -X4 | 112 |
| 324 | Terminal (Internal) | -X4 | 4 |
| 324 | GN Indicator Light | -324H2 | X2 |

**P49 — AM Indicator Light Return (Sheet 325)**  ·  <sub>diagram ref: 156.D.2.B.14.A</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 325 | Terminal (External) | -X4 | 124 |
| 325 | Terminal (Internal) | -X4 | 4 |
| 325 | AM Indicator Light | -325H1 | X2 |

**P50 — GN Indicator Light Return (Sheet 325)**  ·  <sub>diagram ref: 156.D.2.B.14.B</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 5 |
| 309 | Terminal (External) | -X4 | 25 |
| 325 | Terminal (External) | -X4 | 124 |
| 325 | Terminal (Internal) | -X4 | 4 |
| 325 | GN Indicator Light | -325H2 | X2 |

**P51 — Emergency Stop Safety Relay Return**  ·  <sub>diagram ref: 156.E.1</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 6 |
| 390 | Emergency Stop Safety Relay | -390K3 | A2 |

**P52 — Reset Emergency Stop Coil Return**  ·  <sub>diagram ref: 156.E.2</sub>

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 6 |
| 390 | Reset Emergency Stop Relay | -390K7 | A2 |

**P53 — Overrule ECS Coil Return**  ·  <sub>diagram ref: 156.E.3</sub>

_also folded into 156-3 (0VDC_ES), File 2 — F3 gives the fuller %QX6.9 O_OVERRULE_ECS variant._

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 6 |
| 390 | Overrule ECS Relay | -390K8 | A2 |

**P54 — ECS2 Extern Coil Return**  ·  <sub>diagram ref: 156.F.1</sub>

_interface-side return → also 156-2 (0VDC_IF), File 2._

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 7 |
| 330 | Terminal | -X6 | 4 |
| 330 | Terminal | -X8 | 4 |
| 330 | ECS2 Extern Relay | -330K3 | A2 |

**P55 — Automode Coil Return**  ·  <sub>diagram ref: 156.F.2</sub>

_interface-side return → also 156-2 (0VDC_IF), File 2._

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 7 |
| 330 | Automode Relay | -330K8 | A1 |

**P56 — Gen Alarm Coil Return**  ·  <sub>diagram ref: 156.F.3</sub>

_interface-side return → also 156-2 (0VDC_IF), File 2._

| Sheet | Node/Component Name | Tag | Terminal |
| --- | --- | --- | --- |
| 200 | 10A 24VDC Converter | -300T8 | M |
| 300 | Terminal | -X300 | 7 |
| 330 | Gen Alarm Relay | -330K7 | A1 |

---

### Note on dropped duplicates
Only one row/path was dropped as a pure duplicate: **F3 Path 129.G** (Reset Emergency Stop PLC Output) — it duplicates the connection already carried by F1 Paths 129.G + 129.H, so it was not added as a separate path (its unique PLC tag %QX6.8 O_RESET_EMERGENCY_STOP is preserved as a note on P07 above).
