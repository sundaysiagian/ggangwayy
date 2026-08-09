# Master Wire List — v2 (Consolidated, All 4 Source Files)

> **Changes vs v1:** (1) `997 OVERRULE_ECS_OUT` folded into **156-3 (0VDC_ES)** per your #8 → new-wire series now ends at **490** (was 491). (2) Clash-symbol convention applied (`-1 / -2` …). (3) Cross-references added, nothing merged. (4) `134/135` split by sheet.
> Format: `Wire <number> (<name>)` + cross-ref note. Full path detail lives in the 4 divided files.

---

## Clash-Symbol Legend (one number, multiple identities — kept split & flagged)

| Symbol | Name | Source | Precise sheets |
|---|---|---|---|
| **156-1** | 0VDC — main 0V return rail *(a.k.a. "0VDC Rail")* | F1 | 200/300 origin `-300T8 (M)`; distributed 100–390 |
| **156-2** | 0VDC_IF (interface 0V) | F3 | Sh330 interface block |
| **156-3** | 0VDC_ES (e-stop 0V) *(now includes ex-997 path `156.E.3`)* | F3 | Sh300 `-X300`/6 → Sh390 `-390K8` |
| **156-4** | 0VDC_FIO (field-IO 0V) | F2/F3 | Sh150/301 field-IO returns |
| **158-1** | 24VDC_IO | F1 | Sh300 `-300F3` feeder |
| **158-2** | 24VDC_315JB1 (junction-box tap) | F2 | Sh315 JB1 |
| **161-1** | 24VDC_ES | F3 | Sh318 area supply rail |
| **161-2** | ES_MCS0001 (e-stop series feeder) | F1 | Sh301 → Sh318, path 159.A.2.3.A |
| **134/135** | GEN_ALARM (one net, two numbers) | F1 | **134 = Sh301** / **135 = Sh150** |

---

## Part A — Original Numbered Wires (ascending, `<500`) — 41 items

| # | Wire | Name | Source | Note / Cross-ref |
|---|------|------|--------|------------------|
| 1 | 100 | 380VAC_L1 | F1 | dedicated |
| 2 | 102 | 380VAC_L2 | F1 | dedicated |
| 3 | 104 | 380VAC_L3 | F1 | dedicated |
| 4 | 105 | 380VAC_N | F1 | dedicated |
| 5 | 108 | *(unnamed — PTC pump relay return)* | F1 | inline only |
| 6 | 109 | PE_PS | F1 | dedicated |
| 7 | 110 | 220VAC_PS | F1 | dedicated |
| 8 | 112 | 0VAC_PS | F1 | dedicated |
| 9 | 126 | PUMP MANUAL | F1 | dedicated |
| 10 | 129 | RESET ALARM | F1, F3 | dedup — use longer/complete version (#6 rule) |
| 11 | 130 | EMERGENCY STOP | F1 | inline only |
| 12 | 131 | IO_ES | F1 | inline only |
| 13 | 132 | FB_PUMP | F1 | inline only |
| 14 | 133 | AL_PUMP | F1 | inline only |
| 15 | **134/135** | GEN_ALARM | F1 | 134 = Sh301 / 135 = Sh150 (#7) |
| 16 | 153 | 24VDC | F1 | duplicated section → keep longer/complete (#6) |
| 17 | **156-1** | 0VDC (main rail) | F1 | ⚑ clash; return for 465/466/481–490 |
| 18 | **156-2** | 0VDC_IF | F3 | ⚑ clash |
| 19 | **156-3** | 0VDC_ES | F3 | ⚑ clash; **absorbs ex-997 path 156.E.3** |
| 20 | **156-4** | 0VDC_FIO | F2/F3 | ⚑ clash |
| 21 | 157 | 24VDC_CPU | F1 | dedicated |
| 22 | **158-1** | 24VDC_IO | F1 | ⚑ clash |
| 23 | **158-2** | 24VDC_315JB1 | F2 | ⚑ clash |
| 24 | 159 | 24VDC_PS | F1 | dedicated (large — carries ES-loop feeders) |
| 25 | 160 | 24VDC_FIO | F2 | dedicated (large) |
| 26 | **161-1** | 24VDC_ES | F3 | ⚑ clash |
| 27 | **161-2** | ES_MCS0001 | F1 | ⚑ clash |
| 28 | 162 | 24VDC_IF | F3 | dedicated |
| 29 | 163 | PUMP_AUTO1 | F3 | numbered → kept (rule #4) |
| 30 | 164 | PUMP_AUTO2 | F1, F3 | inline only |
| 31 | 165 | PUMP_ON | F3 | numbered → kept |
| 32 | 166 | SYSTEM_OK | F3 | numbered → kept |
| 33 | 218 | ALARM SIGNAL | F3 | numbered → kept |
| 34 | 228 | ES_LCP01 | F1 | inline only |
| 35 | 230 | ALARM | F1, F2 | inline only |
| 36 | 243 | ES_LP01 | F1 | inline only |
| 37 | 249 | ES_LP02 | F1 | inline only |
| 38 | 255 | ES_LP03 | F1 | inline only |
| 39 | 262 | ES_LP04 | F1 | inline only |
| 40 | 269 | ES_LP10 | F1 | inline only |
| 41 | 464 | ES_LP05 | F1 | inline only — highest original number |

---

## Part B — New Wires (renumbered, start **465**, highest-orig → lowest-new) — 26 items

*997 removed (folded to 156-3). 996/995/994 are path labels of real wires 163/218/166, not new wires.*

| # | Final | Name | (orig) | Source | Cross-ref |
|---|------|------|--------|--------|-----------|
| 42 | 465 | AUTO_ESD_IF_1 | 999 | F3 | Sh330 |
| 43 | 466 | AUTO_ESD_IF_2 | 998 | F3 | Sh330; return of 465 loop |
| 44 | 467 | AO_WINCH | 993 | F4 | Sh309 |
| 45 | 468 | AI_POSITION_WINCH | 992 | F4 | Sh309 |
| 46 | 469 | AO_GW_LUFFING | 991 | F4 | Sh310 |
| 47 | 470 | AO_GW_TELESCOPING | 990 | F4 | Sh310 (was nested in 991 section) |
| 48 | 471 | AI_LUFFING_LEVER | 989 | F4 | Sh310 |
| 49 | 472 | AI_SLEWING_LEVER | 988 | F4 | Sh310 |
| 50 | 473 | AI_TELESCOPING_LEVER | 987 | F4 | Sh310 |
| 51 | 474 | AI_ANGLE_LUFFING | 986 | F4 | Sh310→311 |
| 52 | 475 | AI_POSITION_TELESCOPING | 985 | F4 | Sh310 |
| 53 | 476 | AI_BOXTEMP_CB0001 | 984 | F4 | Sh305 |
| 54 | 477 | AI_ANGLE_SLEWING | 983 | F4 | Sh310→311 |
| 55 | 478 | I_ELEVATOR_LEVEL | 982 | F4 | Sh317 |
| 56 | 479 | I_LUFFING_UP | 981 | F4 | Sh317 |
| 57 | 480 | I_LUFFING_DOWN | 980 | F4 | Sh317 |
| 58 | 481 | O_LP01_RED_IND | 979 | F3 | Sh321; return → 156-1 |
| 59 | 482 | O_LP01_GREEN_IND | 978 | F3 | Sh321; return → 156-1 |
| 60 | 483 | O_LP02_RED_IND | 977 | F3 | Sh322; return → 156-1 |
| 61 | 484 | O_LP02_GREEN_IND | 976 | F3 | Sh322; return → 156-1 |
| 62 | 485 | O_LP03_RED_IND | 975 | F3 | Sh323; return → 156-1 |
| 63 | 486 | O_LP03_GREEN_IND | 974 | F3 | Sh323; return → 156-1 |
| 64 | 487 | O_LP04_RED_IND | 973 | F3 | Sh324; return → 156-1 |
| 65 | 488 | O_LP04_GREEN_IND | 972 | F3 | Sh324; return → 156-1 |
| 66 | 489 | O_LP05_RED_IND | 971 | F3 | Sh325; return → 156-1 |
| 67 | 490 | O_LP05_GREEN_IND | 970 | F3 | Sh325; return → 156-1 |

**Total: 41 + 26 = 67 line items.**

---

## Even split into 4 (contiguous, ~25% each → 17 / 17 / 17 / 16)

- **File 1 (items 1–17):** wires **100 → 156-1**
- **File 2 (items 18–34):** wires **156-2 → 228**
- **File 3 (items 35–51):** wires **230 → 474 (AI_ANGLE_LUFFING)**
- **File 4 (items 52–67):** wires **475 → 490 (O_LP05_GREEN_IND)**

> ⚠️ Split is by **count**, so content volume is uneven: Files 1–2 carry the giant **156-1 / 159 / 160** wires. That's the cost of equal-count division; say the word if you'd prefer balancing by path-count instead.
