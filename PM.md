### HPU Protection Logic — 072-PM-31101A (Location: HYDRAULIC POWER UNIT)

OR-logic protection group: any of three sensors triggers the SAME two effects — **Amber Alarm -072-XL-33001E ON** + **Pump -072-PM-31101A trip**. Triggers differentiated only by amber pulse-count for the operator.

#### Protection Inputs (HPU Skid Sensors)
- **PTC Protection Pump (-072-TE-31104B):** PTC thermistor loop Tp1/Tp2 in motor winding, monitored by relay **-101K6**. Aux **97-98 (NO)** is in series with pump coil -150Q4 A1 (wire 165). Normal = closed; overtemp trip = open. Hardware-direct trip (PLC-independent). PLC detects only indirectly via pump feedback loss → alarm **E5** (5 pulses).
- **Level Switch Oil Tank (-072-LS-31061A):** Assumed **NC fail-safe**. Fed by 24VDC_FIO (wire 160) → PLC **-400D4.1 term 1**, address **%IX18.0**, signal **I_OIL_LEVEL**. HIGH = level OK, LOW (falling edge) = trip + alarm **E14** (14 pulses). ⚠️ NC/NO type TBD — verify before final ladder.
- **Temperature Sensor Oil Tank (-072-TE-31061A):** 4-20mA 2-wire transmitter. Supply from wire 160 → PLC **-400D6.3 term 1**, address **%IW10**, signal **AI_OIL_TEMPERATURE**; return wire 156 (0VDC_FIO). Software threshold ≈ 80°C trip / ~70°C reset → alarm **E15** (15 pulses). Scaling: T = (mA − 4) × (URV−LRV)/16 + LRV.

#### Actuators & Outputs
- **Pump Contactor Coil (-150Q4):** Drops = motor STOP (380VAC 3-pole open). Two drop paths: **(A) hardware** — aux -101K6 97-98 opens (PTC only); **(B) PLC** — PLC drops **O_PUMP_ON (%QX6.1) LOW** → wire 165 = 0V (LS/TE and all other trips).
- **Amber Alarm -072-XL-33001E:** PLC drops **O_RED_SIGNAL_OFF (%QX6.5) LOW** → coil **-420K5** de-energizes → NC (21-22) closes → wire 230 = 24V → HPU amber + LCP amber ON (single net, branch split). Fail-safe inverted (amber auto-ON if PLC loses power).

#### Interlock & Sequence Logic (Ladder Rungs)
- **PTC Hardware Interlock (Rung — hardwired, not PLC):** wire 165 (PUMP_ON) → aux -101F2 (13-14) NO → aux -101K6 (97-98) NO → coil -150Q4 A1. Any open contact drops the pump. Auto-recovery when winding cools (hysteresis ~10-20°C).
- **Pump Run Enable:** `O_PUMP_ON` HIGH requires all permissives intact (E-Stop chain, mode switch, no active alarm latch). Drops LOW on any protection trip.
- **Level Low Trip:** `I_OIL_LEVEL` LOW → set alarm latch E14 → drop `O_PUMP_ON` + drop `O_RED_SIGNAL_OFF`.
- **Oil Temp High Trip:** `AI_OIL_TEMPERATURE` ≥ 80°C → set alarm latch E15 → drop `O_PUMP_ON` + drop `O_RED_SIGNAL_OFF`.
- **Amber Alarm (OR of all latches):** any active alarm latch (E5 / E14 / E15 / …) → drop `O_RED_SIGNAL_OFF` LOW → amber ON.
- **Diagnostic Pulse-Count:** software toggles `O_RED_SIGNAL_OFF` in a repeating pattern = alarm code (E5 = 5, E14 = 14, E15 = 15 pulses) per IOM Chapter T.
- **Reset / Recovery:** trip condition must clear (winding cool / oil refilled above hysteresis / oil cooled below reset) → operator presses Reset (wire 129 chain) → PLC clears latch → amber OFF; pump restart requires PB Start (LCP -318S4).

#### Quick I/O Address Map
| Signal | Device | PLC Module | Address | Type |
|--------|--------|-----------|---------|------|
| PTC trip (hardware) | -072-TE-31104B / -101K6 aux 97-98 | — (hardwired) | — | NO in series w/ -150Q4 |
| I_OIL_LEVEL | -072-LS-31061A | -400D4.1 t1 | %IX18.0 | DI (NC assumed) |
| AI_OIL_TEMPERATURE | -072-TE-31061A | -400D6.3 t1 | %IW10 | AI 4-20mA |
| O_PUMP_ON | -150Q4 (via wire 165) | -400D4.2 | %QX6.1 | DO |
| O_RED_SIGNAL_OFF | -420K5 → amber | -400D4.2 t6 | %QX6.5 | DO (fail-safe inv.) |

#### TBD Before Final Ladder
- Verify LS -072-LS-31061A contact type (NC vs NO) — inverts input logic.
- Confirm LS trip threshold (~20-30% tank) and TE trip/reset thresholds + 4-20mA range (assumed 0-100°C).
- Confirm PTC→PLC detection path / source of I_PUMP_TH_ALARM (currently indirect via feedback loss).
