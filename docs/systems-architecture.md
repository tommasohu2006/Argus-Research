# ARGUS Systems Architecture (Conceptual)

> This is a **conceptual** architecture for learning and planning. Nothing here has been built or tested. Block names are placeholders.

## 1. The big picture

A future ARGUS wearable system can be thought of as five layers. The most important design idea is that **the safety layer is independent** of the "smart" layers.

```
 [ Human ]
    |  (skin contact: sEMG electrodes, IMUs, straps)
    v
 [1] SENSING LAYER ---------- low-power domain (µW–mW)
    |  raw EMG, acceleration, angular rate, joint angle, temperature
    v
 [2] ESTIMATION / INTENTION LAYER (filters, sensor fusion, ML classifier)
    |  "user appears to be starting a lift" + confidence
    v
 [3] CONTROL LAYER (assist profile, torque/position commands)
    |  requested command
    v
 [4] INDEPENDENT SAFETY LAYER  <-- simple, verifiable, cannot be overridden by [2] or [3]
    |  limits: torque, speed, range of motion, temperature, battery state, e-stop
    v
 [5] ACTUATION + POWER LAYER --- high-power domain (tens of W and up)
       motors/drivers, main battery + BMS
 
 Separate: BACKUP POWER for monitoring, logging and safe-state (never for actuators)
```

## 2. Layer by layer

### 2.1 Sensing layer (ARGUS NEURAL + ENERGY)
- sEMG front-ends, IMUs, joint encoders, possibly force sensors and skin/battery temperature sensors.
- **[Established]** Surface EMG is small (roughly 0–10 mV peak-to-peak) with most useful content below about 500 Hz, and is vulnerable to power-line interference and motion artifacts (De Luca, 2002). This drives sensor choice and filtering.
- Lives in the **low-power domain**. This is the only domain where energy harvesting is even considered.

### 2.2 Estimation / intention layer (ARGUS NEURAL)
- Filtering, feature extraction (e.g., RMS, mean absolute value), sensor fusion with IMU data, classification.
- **[Established]** Reviews of sEMG for exoskeletons report that EMG changes can precede visible movement, but that sweat, electrode movement, fatigue, and person-to-person variation degrade recognition (Zhang et al., 2025).
- Outputs must include a **confidence value**, and low confidence must lead to *less* assistance, never more.

### 2.3 Control layer
- Turns an estimated intention into a command (e.g., a desired assist torque profile).
- Rate-limited and bounded. In early ARGUS work this layer drives only a **simulation** or a **bench robot**, never a person.

### 2.4 Independent safety layer — the core of the design
- **Rule:** AI must never bypass independent safety limits.
- Implemented as simple logic that can be reviewed line by line, ideally on separate hardware (e.g., a dedicated safety microcontroller and/or hardware current/torque limiting, mechanical end stops).
- Checks: joint angle within human-safe range, torque/current below limit, speed below limit, temperatures OK, battery OK, communication heartbeat alive, emergency stop not pressed.
- On any violation → **safe state** (e.g., actuators de-energized or switched to a defined compliant mode — exactly what "safe" means must come out of hazard analysis, because simply cutting power is not always safe if the device is holding a load).
- **[Established]** ISO 13849-1:2023 provides a methodology for designing safety-related parts of control systems, including software. ARGUS should study it before Phase 4. Whether it is the right standard for a given product must be confirmed with qualified experts.

### 2.5 Actuation and power layer (ARGUS MOTION + ENERGY)
- Motors, gearboxes or cable drives, motor drivers, main battery, BMS.
- **[Established]** Example scale: an autonomous ankle exoskeleton studied at MIT used a mean electrical power of about 45 W during walking (Mooney et al., 2014). Actuator power is therefore in the **tens of watts** (peaks can be higher), many orders of magnitude above anything body-heat harvesting can supply.

### 2.6 Backup power domain
- A small, separate cell (or supercapacitor) that keeps the **safety monitor, logging, and alarms** alive long enough to reach and report a safe state if the main battery fails.
- **Never** connected to actuators.

## 3. Power domains — keep them separate

| Domain | Typical scale | Loads | Possible sources |
|---|---|---|---|
| Harvested trickle | µW to ~mW | Ultra-low-power sensor node, wake-up timer | Thermoelectric, small motion harvester **[Hypothesis: useful only for tiny loads]** |
| Sensor/compute | ~0.1 W class (example: one research exoskeleton's electronics drew 101.5 mW; Knafo et al., 2025) | MCU, IMUs, EMG front-ends, radio | Main battery via regulator; backup cell |
| Actuator | tens to hundreds of W | Motors and drivers | Main battery only |

**Founder Learning Mode — power domains**
- **What it is:** Splitting a system's electrical supply into separate rails, each with its own budget and protection.
- **How it works:** Each domain has its own regulator, fuse/current limit, and monitoring; high-current motor noise is kept away from tiny EMG signals.
- **Why ARGUS needs it:** Prevents the mistake of thinking harvesting helps actuators; protects sensitive sensors; ensures the safety monitor still works if motors fail.
- **Limitations:** More parts, more weight, more design effort.
- **What to learn:** Voltage regulators, grounding, noise coupling, fuses, and the basics of a BMS.
- **Next practical experiment:** Draw a power budget spreadsheet with three tabs (harvest, sensor, actuator). Fill only with values you have looked up and cited.

## 4. Data flow and timing

**[Hypothesis]** Latency matters: if assistance arrives late, it can fight the user. ARGUS should measure end-to-end delay (sensor → estimate → command) in simulation and on the bench before ever choosing a target. No latency target is promised here.

## 5. Data and privacy

EMG and motion data are biometric/health-adjacent. **[Hypothesis]** ARGUS should treat them as sensitive by default: collect only with informed consent, store minimal data, anonymize, and get advice on applicable privacy law before collecting from anyone other than the founder.

## 6. Architecture principles (summary)

1. Safety layer independent, simple, and able to veto everything.
2. Low-power and high-power domains never mixed.
3. Uncertain estimate → less assistance.
4. Everything logged so failures can be investigated.
5. Simulate → bench → (much later) wearable.

## 7. Next steps

- Build Stage 1 simulator that already includes a *mock* safety layer (see `argus-01-prototype.md` (private working note, not published here)).
- List all hazards per layer in `safety-and-risk-register.md`.

## Sources

- De Luca CJ. *Surface Electromyography: Detection and Recording.* DelSys Inc., 2002: https://www.delsys.com/downloads/TUTORIAL/semg-detection-and-recording.pdf
- Zhang X, et al. "Review of sEMG for Exoskeleton Robots: Motion Intention Recognition Techniques and Applications." *Sensors* 25(8):2448, 2025: https://www.mdpi.com/1424-8220/25/8/2448/htm
- Mooney LM, Rouse EJ, Herr HM. "Autonomous exoskeleton reduces metabolic cost of human walking." *J NeuroEng Rehabil* 11:151, 2014: https://link.springer.com/article/10.1186/1743-0003-11-151
- Knafo Y, et al. "Toward an active exoskeleton with full energy autonomy." *Frontiers in Robotics and AI*, 2025: https://www.frontiersin.org/articles/10.3389/frobt.2025.1597271/full
- ISO 13849-1:2023, Safety of machinery — Safety-related parts of control systems — Part 1: https://www.iso.org/standard/73481.html
