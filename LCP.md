## Elevator Control Panel & Console Logic

### Operator Inputs (Local Control Panel & Console)
*   **PB Start (-318S4):** Normally Open (NO). Sends a rising edge signal (`I_LCP01_START`) to the PLC to activate controls[cite: 3].
*   **PB Stop (-318S5):** Normally Closed (NC) fail-safe. In steady-state, it sends a HIGH signal (`I_LCP01_STOP`). Pressing it creates a falling edge (LOW) to stop controls[cite: 3].
*   **PB Emergency Stop (-318ES2):** Dual-contact. The NC contact breaks the physical hardware E-Stop chain. The NO contact sends a HIGH signal to the PLC for alarms[cite: 3].
*   **PB Reset Alarm (-318S3):** NO contact. Sends a 24V pulse to the physical hardware reset bus (wire 129)[cite: 3].
*   **PB Auto ON (-318S6) / Auto OFF (-318S7):** Auto ON is NO (rising edge trigger), and Auto OFF is NC fail-safe (falling edge trigger)[cite: 3].
*   **PB ECS START (-318S8) / ECS STOP (-318S9):** ECS Start is NO, ECS Stop is NC. ECS Start requires a software debounce hold of 3 seconds to trigger[cite: 3].
*   **SEL Switch Freeze Elevator (-318S9,2):** Maintained-contact selector switch. Triggers `I_FREEZE_ELEV` continuously while selected[cite: 3]. 
*   **Mechanical Levers (Auto Mode & Safety Cylinder):** Purely mechanical pilot overrides (zero electrical wiring) that physically actuate the hydraulic spool valves via a physical OR-gate[cite: 3].
*   **Safety Latch Limit Switches (-072-LS-31152A to -31157A):** Six discrete physical sensors that verify the locking pin engagement on all 6 elevator doors[cite: 3].

### Actuators & Outputs
*   **Winch Proportional Solenoid (-072-SDY-31309A):** Driven by an analog output (`%QW4`). Fixed high setpoint (~80-100%) during ECS, or dynamic tracking during Auto Mode[cite: 3].
*   **Bistable Dual-Coil Solenoids (-072-SDY-31166A & -072-SDY-31167A):** Used for Auto Mode and Safety Latching. Requires independent ON and OFF pulses (500ms)[cite: 3].
*   **Tower & Panel Lights:** Controlled by PLC outputs. Green blinks during Auto Mode, Amber activates on faults, and White indicates controls are active[cite: 3].
*   **Horn (-072-XA-31309A):** Requires power gate + tone select signals. ALARM tone requires `O_SOUNDER_ALARM`, and SLOW WHOOP tone requires `O_SOUNDER_ECS`[cite: 3].

### Interlock & Sequence Logic (Ladder Rungs)
*   **Emergency Stop Interlock:** Pressing the LCP E-Stop physically breaks the safety loop, dropping the pump contactor without PLC intervention[cite: 3]. Simultaneously, the PLC triggers the Amber alarms and ALARM horn[cite: 3].
*   **Reset Interlock:** The Reset button will only clear the alarm and re-arm the safety relay if the entire E-Stop chain is physically closed (i.e., all E-Stop buttons are released)[cite: 3].
*   **Start/Stop Latch:** The "Controls Activated" state requires a pulse from PB Start to latch ON[cite: 3]. It unlatches immediately if PB Stop generates a falling edge[cite: 3].
*   **Emergency Control System (ECS) Sequence:** 
    *   Requires PB ECS START to be held for exactly 3 seconds[cite: 3].
    *   Triggers SLOW WHOOP horn, overrides the hardware E-Stop (via `O_OVERRULEECS`), blocks slewing, and initiates a 30-second countdown before activating the winch lift-off[cite: 3].
*   **Safety Latching / Freeze Interlock:** 
    *   The `O_LATCHING_ON` and `O_LATCHING_OFF` coils are mutually exclusive; they must never be energized simultaneously[cite: 3].
    *   The PLC compares the commanded state with the actual state via the six Safety Latch Limit Switches. If all six switches do not read HIGH (fully locked) within a specific timeout, the PLC triggers an E20 Latch Alarm (20 amber flashes)[cite: 3].
    *   Auto-movement of the elevator is strictly blocked if the actual latch state (all six sensors) reads TRUE[cite: 3].