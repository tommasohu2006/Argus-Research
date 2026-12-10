# Safety and Risk Register

> Living document. ARGUS is at concept stage; this register is a **starting hazard list for learning and planning**, not a completed risk assessment. Severity and likelihood ratings are **preliminary judgments** by a non-expert and must be reviewed by qualified safety professionals before any hardware work involving people. Owner for every risk is **TBD** until ARGUS has a team.

## 1. Founder Learning Mode — risk assessment

- **What it is:** A structured way to find hazards, estimate how bad and how likely harm is, and reduce risk before building or using a machine.
- **How it works [Established]:** ISO 12100:2010 sets out basic terminology, principles, and a methodology for machinery safety: identify hazards across the whole life cycle, estimate and evaluate risk, then eliminate hazards or reduce risk sufficiently, and document the process. A common order of preference is (1) inherently safe design, (2) safeguarding/protective measures, (3) information for use (warnings, training).
- **Why ARGUS needs it:** An exoskeleton applies force directly to a human body. Risk assessment decides whether a stage may proceed.
- **Limitations:** Only as good as the hazards you think of; beginners miss things; ratings are subjective without data.
- **What the founder needs to learn:** ISO 12100 concepts, severity/likelihood matrices, failure modes and effects analysis (FMEA), fault trees.
- **Next practical experiment:** For ARGUS-01 Stage 5 (bench robot), list every way it could move unexpectedly; for each, write how you would detect and stop it without relying on the main software.

## 2. Relevant standards (verified to exist)

| Standard / body | What it is | Relevance to ARGUS |
|---|---|---|
| **ISO 12100:2010** | Safety of machinery — general principles for design — risk assessment and risk reduction. Confirmed current in 2022; a revision (ISO/DIS 12100) is under development | Foundation method for all hazard analysis |
| **ISO 13482:2014** | Safety requirements for personal care robots: mobile servant robots, **physical assistant robots**, person carrier robots. Excludes robots used as medical devices, industrial robots (ISO 10218), and military/public-force robots. Confirmed current in 2020, marked "to be revised" | Physical assistant robots include some wearable assist devices; check scope carefully |
| **ASTM F48** (Committee on Exoskeletons and Exosuits) | ASTM technical committee formed in fall 2017 to develop exoskeleton standards; planned subcommittees span design/manufacturing, human factors/ergonomics, task performance/environment, maintenance/disposal, security/IT, and terminology (Billotte et al., 2019). Still active — e.g., met with US CPSC staff in 2025 | Primary standards body for industrial exoskeletons; ARGUS should track its published standards (specific standard numbers **not verified here**) |
| **ISO 13849-1:2023** | Safety of machinery — safety-related parts of control systems — general principles for design, including software | Design method for the independent safety layer |
| **IEC 60601-1** | Medical electrical equipment — general requirements for basic safety and essential performance | **Only if** ARGUS ever develops a medical device (e.g., EMS rehabilitation use); currently out of scope |
| **IEC 62133-2, UL 2054, UL 2271** | Lithium battery safety standards (see `battery-and-backup-power.md` (private working note, not published here)) | Battery packs |

**[Established]** NIOSH researchers have noted that exoskeleton safety risks are not well understood and called for consensus safety standards and effectiveness research (Howard et al., 2020).

## 3. Rating scales (preliminary)

- **Severity:** 1 Negligible · 2 Minor (first aid) · 3 Moderate (medical treatment) · 4 Major (lasting injury) · 5 Catastrophic (death/permanent disability)
- **Likelihood:** 1 Rare · 2 Unlikely · 3 Possible · 4 Likely · 5 Almost certain
- **Risk = S × L.** ≥12: stop — do not proceed. 6–11: mitigate and review. ≤5: monitor.
These scales are a common teaching format, not taken from a specific standard.

## 4. Risk register

| ID | Hazard | Cause | Consequence | S | L | Mitigation | Owner |
|---|---|---|---|---|---|---|---|
| R01 | Unexpected actuator motion | Misclassified intention; software bug | Joint forced beyond safe range; sprain, fracture | 4 | 3 | Independent safety layer; mechanical end stops; torque/speed limits; low confidence → no action; bench-only until Phase 5 | TBD |
| R02 | Excessive torque/force on a joint | Wrong gain; sensor fault; motor driver failure | Ligament/joint injury | 4 | 2 | Hardware current limiting; mechanical torque limit (e.g., slip clutch) **[Hypothesis]**; fault-injection testing | TBD |
| R03 | Safety layer bypassed by AI/software | Poor architecture; shared processor; developer shortcut | Loss of all protection | 5 | 2 | Separate safety hardware; code review; rule: no ML in safety path; ISO 13849-1 study | TBD |
| R04 | Pinch/crush points | Moving links near skin, fingers, clothing | Lacerations, crush injury | 3 | 3 | Guards, covers, gap sizing (to be researched); bench enclosure for Stage 5 | TBD |
| R05 | Joint misalignment | Rigid hinge doesn't follow human joint | Skin shear, pressure sores, joint stress | 3 | 3 | Adjustable fit; research self-aligning designs; pressure mapping later | TBD |
| R06 | Lithium battery thermal runaway | Overcharge, short, damage, heat | Burns, fire, toxic smoke | 5 | 2 | Certified cells/packs; BMS; fusing; no DIY packs without qualified supervision; storage rules | TBD |
| R07 | Sudden loss of power mid-task | Battery depletion; BMS cut-off; connector failure | Loss of support while holding load; fall | 4 | 3 | Early low-battery warning; graceful reduction of assistance; backup cell for safety monitor; defined safe state | TBD |
| R08 | Electrical shock/leakage via electrodes | Mains-connected recording; faulty isolation | Shock, burns | 4 | 2 | Battery-powered acquisition; isolation; follow IEC 60601-1 principles as reference; expert review | TBD |
| R09 | Skin irritation from electrodes/straps | Adhesive gel, sweat, pressure | Rash, sores | 2 | 3 | Limit wear time; check skin; hypoallergenic materials | TBD |
| R10 | Heat stress | Device mass, insulation, heatsinks, protective gear (firefighting) | Heat illness | 4 | 3 | Thermal analysis; minimize covered skin; no TEG patches that trap heat in hot environments | TBD |
| R11 | Load shifted to other body parts | Device transfers forces to hips/shoulders | New musculoskeletal injuries | 3 | 3 | Biomechanical measurement in later phases; literature review | TBD |
| R12 | Fall risk / balance change | Added mass; restricted motion; inertia | Fall injury | 4 | 3 | Mass budget; never test on stairs/heights early; spotter/harness in Phase 5 | TBD |
| R13 | Impeded emergency egress | User can't remove device quickly (fire, collapse) | Entrapment, death | 5 | 2 | Quick-release design requirement; donning/doffing tests | TBD |
| R14 | Over-reliance / false confidence | User assumes device prevents injury | Riskier lifting behavior | 3 | 3 | Training; honest labeling; no performance claims | TBD |
| R15 | Sensor degradation | Sweat, electrode slip, fatigue, magnetic interference | Wrong intention estimate | 3 | 4 | Confidence monitoring; sensor plausibility checks; fusion with IMU | TBD |
| R16 | Cybersecurity / unauthorized commands | Unsecured wireless link | Unexpected motion; data leak | 4 | 2 | No wireless actuator commands early; authentication; ASTM F48 security topics | TBD |
| R17 | Biometric data privacy | EMG/motion data stored insecurely | Privacy harm | 2 | 3 | Consent, minimization, anonymization, legal advice | TBD |
| R18 | Misuse / weaponization | Third party adapts technology | Harm to others | 5 | 1 | Non-weaponization policy; licensing terms; refuse such work | TBD |
| R19 | Founder testing alone | No second person present | Delayed response to injury | 3 | 3 | Never test powered hardware alone; written test procedures | TBD |
| R20 | Hobby components end-of-life | Using parts listed as EOL/NRND (e.g., ICM-20948, BNO055) | Redesign; supply failure | 1 | 4 | Check lifecycle before Phase 3 designs | TBD |

## 5. Phase gates (safety)

- **Stage 1–4 (software, passive sensing):** R08, R09, R17 reviewed.
- **Stage 5 (bench robot):** written hazard analysis; R01–R04 mitigations verified with software disabled; second-person review.
- **Phase 5 (human-wearable):** formal design, full ISO 12100-style hazard analysis, safety validation, qualified external review, and ethics approval for any human testing. **No exceptions.**

## 6. Next steps
- Assign owners when a team exists.
- Convert top risks into FMEA rows for ARGUS-01 Stage 5.
- Track ASTM F48 published standards and confirm which apply.

## Sources

- ISO 12100:2010: https://www.iso.org/standard/51528.html
- ISO 13482:2014: https://www.iso.org/standard/53820.html
- ISO 13849-1:2023: https://www.iso.org/standard/73481.html
- Billotte WG, Lowe BD, Peterson DR. "ASTM F48 Formation and Standards for Industrial Exoskeletons and Exosuits," 2019 (NIST listing): https://www.nist.gov/node/1557396
- US CPSC public calendar, meeting with ASTM F48 Committee on Exoskeletons and Exosuits (Oct 2025): https://www.cpsc.gov/Newsroom/Public-Calendar/2025-10-03-103000/ASTM-F48-Committee-on-Exoskeletons-and-Exosuits
- IEC 60601-1:2005+AMD1:2012 (GlobalSpec listing): https://reference.globalspec.com/standard/3879386/iec-60601-1-2005-amd1-2012-csv
- Howard J, et al. "Industrial Exoskeletons: Need for Intervention Effectiveness Research." *Am J Ind Med*, 2020: https://stacks.cdc.gov/view/cdc/221246
- TDK InvenSense ICM-20948: https://invensense.tdk.com/products/motion-tracking/9-axis/icm-20948/
- Bosch Sensortec BNO055: https://www.bosch-sensortec.com/products/smart-sensor-systems/bno055/
