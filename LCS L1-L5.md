To help you build your ladder diagram, I have compiled the five tower Local Control Stations (LP-01 through LP-05) into a single streamlined logic set. Levels 1–5 are electrically **identical** — same three buttons, same two lamps, same one door switch per level — so the logic is described **once (generic per-level "LPxx")** and all addressing differences are collapsed into the mapping table at the end. The system separates a hardware-driven safety layer (E-Stop → pump trip) from a software-driven control layer (alarm lamps, horn, elevator request via PLC).

Here is the streamlined logic focusing strictly on the per-level LCS operation.

### Hardware Inputs (Contacts)
- **Emergency Stop (-3xxES2):** Latching mushroom button in each LCS. Provides **two** contacts — one **NC** wired into the series safety chain, one **NO** wired to the PLC for source identification.
- **Reset Button (-3xxS4):** A momentary **NO** button. Injects 24 V onto the shared Reset bus (wire 129) to trigger the safety relatch. Not read directly by the PLC.
- **Elevator Request Button (-3xxS5):** A momentary **NO** button. Sends 24 V to a dedicated PLC input to request the elevator to that level.
- **Door Limit Switch (-072-LS-3132xA):** A **NO** contact, one per level. Closes to confirm door position; read by the PLC for elevator arrival verification and movement interlock.
- **Shared Supply Rails:** 24VDC_FIO (wire 160) feeds all three button NO inputs plus the door switch; 0VDC_FIO (wire 156) is the common return for both lamps.

### Outputs (Coils & Actuators)
- **Amber Alarm Lamp — AM LPxx:** Direct PLC digital output (no relay). Lit **ON exclusively** for the level whose E-Stop was pressed.
- **Green Request Lamp — GN LPxx:** Direct PLC digital output. **Blinks** during elevator movement to that level, then goes **continuous ON** on arrival.
- **Alarm Horn (-072-XA-31309A):** Shared single horn at the winch. Driven via coils **-420K2** (power) + **-420K3** (ALARM tone). Sounds for any E-Stop or elevator request.
- **Proportional Winch Solenoid (-072-SDY-31309A):** Shared analog actuator (PLC word %QW4 via module -400D5.2). Drives the elevator up/down toward the requested level.
- **Safety Relay Reset Coil (-390K7):** Receives the reset pulse from the wire 129 bus to relatch the main safety relay -390K3.

### Hardware Interlock Logic (Ladder Rungs)
- **Safety Chain (E-Stop → Pump Trip):** All eight NC E-Stop contacts sit in **one series loop** — HPU (-150ES8), LCP (-318ES2), then the five tower levels (-321ES2 → -322ES2 → -323ES2 → -324ES2 → -325ES2), and finally the sheet-331 station (-331ES5). If **any** button is pressed, the loop opens, the safety relay -390K3 drops, and the pump contactor -150Q4 de-energizes → **motor stops**. This rung is pure hardware, PLC-independent.
- **Safety Relatch:** After the pressed E-Stop(s) are twist-released (chain re-closed), pressing **any one** Reset button (-3xxS4, wired in parallel on the wire 129 bus) energizes -390K7 and relatches -390K3. The PLC then detects the LOW→HIGH transition of I_EMERGENCYSTOP_OK and clears the active alarm.
- **Amber Lamp (E-Stop Indication):** When a level's E-Stop NO closes, the PLC reads that level's dedicated input and drives **only that level's** amber output HIGH → AM LPxx ON. No other amber lamp lights (exclusive per level). Reset drops that same output → AM LPxx OFF.
- **Horn Actuation:** The PLC sets O_SOUNDER_ON + O_SOUNDER_ALARM HIGH whenever any E-Stop **or** any elevator request is active → coils -420K2/-420K3 sound the horn with ALARM tone.
- **Elevator Request:** When a level's Request NO closes, the PLC reads that level's dedicated input, validates no active alarm, sounds the horn, drives the winch solenoid (%QW4) toward that level, and **blinks** that level's green lamp. On arrival (door switch or position match) it stops the winch, silences the horn, and sets the green lamp continuous ON.
- **Fail-Silent Note:** Both lamps are direct PLC outputs, so if the PLC hangs or output module -400D4.3 fails, **no LCS lamp lights** — but the safety chain (motor stop) still functions independently in hardware.

### Per-Level Address & Wiring Map (L1–L5)
All levels share the same structure; only the tags, PLC channels, and terminal numbers change per level.

| Item | L1 (sht 321) | L2 (sht 322) | L3 (sht 323) | L4 (sht 324) | L5 (sht 325) |
|---|---|---|---|---|---|
| LCS housing | -072-LCS-31001A | -072-LCS-31002A | -072-LCS-31003A | -072-LCS-31004A | -072-LCS-31005A |
| P&ID loop | 33002 | 33006 | 33007 | 33008 | 33009 |
| E-Stop tag | -321ES2 | -322ES2 | -323ES2 | -324ES2 | -325ES2 |
| Reset tag | -321S4 | -322S4 | -323S4 | -324S4 | -325S4 |
| Request tag | -321S5 | -322S5 | -323S5 | -324S5 | -325S5 |
| Door LS tag | -072-LS-31321A | -072-LS-31322A | -072-LS-31323A | -072-LS-31324A | -072-LS-31325A |
| PLC DI — E-Stop | %IX17.0 | %IX17.3 | %IX17.6 | %IX17.9 | %IX17.12 |
| PLC DI — Request | %IX17.1 | %IX17.4 | %IX17.7 | %IX17.10 | %IX17.13 |
| PLC DI — Door | %IX17.2 | %IX17.5 | %IX17.8 | %IX17.11 | %IX17.14 |
| PLC DO — Amber | %QX7.3 | %QX7.5 | %QX7.7 | %QX7.9 | %QX7.11 |
| PLC DO — Green | %QX7.4 | %QX7.6 | %QX7.8 | %QX7.10 | %QX7.12 |
| E-Stop chain wire (in→out) | 228→243 | 243→249 | 249→255 | 255→262 | 262→464 |
| -X4 external range | 73–84 | 85–96 | 97–108 | 109–120 | 121–130 + PE |

**Fixed across all levels (no per-level variation):**
- PLC input module = **-400D3.2** (16-ch DI, 750-1405); output module = **-400D4.3** (16-ch DO).
- -X4 **internal** terminals always 1–12: int1/2 = E-Stop NC in/out, int3 = shared 24 V tap to 3 buttons, int4 = shared 0 V return to 2 lamps, int5 = Reset→wire 129, int6 = E-Stop NO→PLC, int7 = Request NO→PLC, int8 = Door→PLC, int9 = AM X1, int10 = GN X1, int11/12 = Door LS cable.
- Reset bus = **wire 129** (8 parallel NO sources → coil -390K7).
- Shared actuators: horn -072-XA-31309A, winch solenoid -072-SDY-31309A, safety relay -390K3.

If any single E-Stop in the series chain is pressed, the pump drops system-wide; each level's amber and green lamps, however, respond only to that level's own buttons. This is the complete per-level logic needed for the ladder diagram.
