To help you build your ladder diagram, I have extracted the most critical logic, inputs, outputs, and hardware interlocks from the documentation. The system is designed with a clear separation between a hardware-driven safety layer and a software-driven control layer.

Here is the streamlined logic focusing strictly on the conditions required to operate the hydraulic pump.

## Hardware Inputs (Contacts)

* **Main Switch (-072-ISW-31001A):** Provides initial 380VAC and 220VAC system power.


* **Maintenance Switch (-150HS2):** Dictates operation modes using a 3-position selector for Off (0), Manual (H), or Auto (A).


* **Emergency Stops:** Seven normally closed (NC) buttons connected in a single series loop form the physical safety chain.


* **Reset Buttons:** Seven normally open (NO) buttons are wired in parallel on a single bus to trigger the safety reset.


* **Circuit Breaker (-101F2):** Provides an auxiliary NO contact (13-14) to verify the physical breaker is in the ON position.


* **Thermal Protection (-101K6):** A PTC relay provides an auxiliary NO contact (97-98) to ensure the motor is not overheating.



## Outputs (Coils & Actuators)

* **Safety Relay Reset Coil (-390K7):** Receives the reset pulse to physically latch the main safety relay.


* **Interposing Relay (-301K9):** Acts as a hardware gate driven directly by the maintenance switch.


* **Main Pump Contactor (-150Q4):** Physically supplies 380VAC power to the hydraulic pump motor.


* **Hydraulic Pump Motor (-072-PM-31101A):** The main actuator providing 200 Bar of pressure to the gangway.



## Hardware Interlock Logic (Ladder Rungs)

* **Safety Chain Arming:** The safety relay (-390K3) only receives preliminary power if all seven E-Stop buttons remain unpressed, keeping the series circuit closed.


* **Safety Relatch:** To fully latch the safety relay, the safety chain must be armed, AND a Reset button must be momentarily pressed to energize the reset coil (-390K7).


* **Mode Enable:** The interposing relay (-301K9) must be energized by turning the Maintenance Switch to either Manual (H) or Auto (A).


* **Pump Contactor Actuation (The Main Interlock):** The pump contactor (-150Q4) will only energize if the Safety Relay is fully latched.


* **Pump Contactor Actuation (continued):** Additionally, the Mode Enable relay (-301K9) must be energized.


* **Pump Contactor Actuation (continued):** The PLC control layer must set the PUMP_ON signal to HIGH.


* **Pump Contactor Actuation (continued):** The physical Circuit Breaker (-101F2) must be closed.


* **Pump Contactor Actuation (continued):** The Thermal PTC relay (-101K6) must be closed, confirming normal operating temperatures.



If any single condition in the main interlock chain fails, the contactor drops, and the pump will not run. Send over the next file whenever you are ready.