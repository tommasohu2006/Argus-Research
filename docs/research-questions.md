# Open Research Questions

> These are questions ARGUS does **not** yet know the answers to. Each is tagged with how solid its starting assumption is, and with the phase where it could first be explored. Answering them is the work; none have been answered.

## How to use this list (Founder Learning Mode)

- **What it is:** A prioritized backlog of unknowns.
- **How it works:** Each question gets a hypothesis, a cheapest-possible test, and a "what would change our mind" note.
- **Why ARGUS needs it:** Prevents building things based on assumptions; keeps the beginner founder focused on learning.
- **Limitations:** Lists grow forever; prioritize by safety impact first, then by learning value.
- **What the founder needs to learn:** How to write a testable hypothesis; how to read a paper critically (sample size, methods, conflicts of interest).
- **Next practical experiment:** Pick the top three questions below and, for each, find two peer-reviewed papers. Summarize each in five sentences in your own words.

## ARGUS MOTION (biomechanics and mechanics)

1. **Which target task has the clearest, measurable physical burden?** (overhead work, lifting, patient transfer, carrying) — **[Hypothesis]** lifting and overhead work are best studied, since exoskeletons mainly target the lower back and arms (Howard et al., 2020). Phase 1.
2. **Does assistance at one joint shift load to another?** **[Hypothesis]** possibly; must be measured. Phase 5 (with ethics approval).
3. **How should NIOSH lifting analysis (Waters et al., 1993) be used when a device is worn?** Applicability **needs verification**. Phase 1 literature review.
4. **What joint misalignment is tolerable before discomfort or injury?** Unknown to ARGUS. Phase 1 literature review.
5. **Passive vs active for each use case?** **[Hypothesis]** passive devices may suffice for some static postures; active may be needed for dynamic tasks. Phase 1.

## ARGUS NEURAL (sensing, intention, control)

6. **How early can EMG indicate a movement compared with IMU data, on the founder's own recordings?** **[Established in literature]** EMG can precede visible movement (Zhang et al., 2025); ARGUS must measure its own pipeline. ARGUS-01 Stage 4.
7. **How much does classification accuracy drop across sessions, electrode re-placement, sweat, and fatigue?** **[Established]** these factors degrade performance (Zhang et al., 2025); size of the effect in ARGUS's setup is unknown. Stage 4.
8. **What is the safest response to low classifier confidence?** **[Hypothesis]** reduce assistance smoothly; must be validated in bench tests. Stage 5.
9. **Can the independent safety layer be simple enough to verify fully?** **[Hypothesis]** yes, if kept to threshold checks and timers; study ISO 13849-1. Phase 2–4.
10. **Do construction/industrial environments (motors, steel, vibration) corrupt IMU magnetometer readings enough to require 6-axis-only fusion?** **[Hypothesis]** likely; test near a running motor on the bench. Phase 3.
11. **How should EMG data be stored and protected?** Requires legal advice; Phase 2 before any data from people other than the founder.

## ARGUS ENERGY (power, harvesting, shutdown)

12. **What is the realistic thermoelectric output at ARGUS-relevant body sites during real tasks?** Literature suggests roughly µW to tens of µW per cm² (HDIAC; Leonov, 2011; Soleimani et al., 2021). Phase 3 bench test with a commercial module.
13. **Can an ultra-low-power, duty-cycled sensor node run on harvested energy alone?** **[Hypothesis]** possibly for very low duty cycles; arithmetic suggests a typical always-on board (~100 mW class; Knafo et al., 2025) is far beyond harvesting. Phase 3.
14. **Does adding TEG patches worsen heat stress for firefighters and hot-environment workers?** **[Hypothesis]** yes, potentially. Literature review, Phase 1.
15. **Is motion harvesting worth its added user effort for any ARGUS use?** **[Established]** knee harvesting produced watts but added metabolic cost (Donelan et al., 2008, as reported by Physics World). Phase 1 review.
16. **What exactly is the "safe state" for each device type and task?** Must come from hazard analysis; cutting power is not always safe. Phase 4.
17. **How large must the backup cell be?** Depends on safety monitor load and time-to-safe-state; calculate from datasheets. Phase 3.
18. **Which battery chemistry best balances weight and thermal safety for wearables?** **[Hypothesis]** LFP vs NMC trade-off (Battery Design data). Phase 3 desk research.

## Standards, regulation, and ethics

19. **Which standards apply to which ARGUS use case?** ISO 13482 (physical assistant robots), ASTM F48 outputs, ISO 12100, ISO 13849-1, battery standards; IEC 60601-1 only if medical. Requires expert consultation. Phase 1 onward.
20. **Would an EMS patient-handling device be regulated as a medical device anywhere?** Unknown; **needs verification** with regulatory experts. Phase 1.
21. **What ethics approvals are needed for any human data collection beyond the founder?** Unknown; **needs verification** (e.g., university ethics boards if collaborating). Before Phase 5.
22. **How should ARGUS enforce its non-weaponization policy in licensing and sales?** Policy question; Phase 6 but decided early.

## Speculative (long-horizon, low priority)

23. **[Speculative]** Could a hybrid of passive springs and small actuators reduce battery mass enough to matter?
24. **[Speculative]** Could EMG-derived fatigue indicators warn workers before risky lifts? (Fatigue is known to affect EMG; whether it can be used reliably as a warning is unproven.)

## Sources

- Howard J, et al. "Industrial Exoskeletons: Need for Intervention Effectiveness Research." *Am J Ind Med*, 2020: https://stacks.cdc.gov/view/cdc/221246
- Waters TR, et al. "Revised NIOSH equation for the design and evaluation of manual lifting tasks." *Ergonomics*, 1993: https://stacks.cdc.gov/view/cdc/205542
- Zhang X, et al. "Review of sEMG for Exoskeleton Robots." *Sensors* 25(8):2448, 2025: https://www.mdpi.com/1424-8220/25/8/2448/htm
- HDIAC, "Wearable Thermoelectric Generators Powered by Body Heat": https://hdiac.dtic.mil/?p=1111
- Leonov V. "Human Machine and Thermoelectric Energy Scavenging for Wearable Devices." *ISRN Renewable Energy*, 2011: https://core.ac.uk/download/193248578.pdf
- Soleimani Z, et al. *Nano Energy* 89:106325, 2021: https://eprints.whiterose.ac.uk/176363/1/2021-A%20comprehensive%20review%20on%20the%20output%20voltage%3Apower%20of%20wearable%20thermoelectric%20generators%20.pdf
- Knafo Y, et al. "Toward an active exoskeleton with full energy autonomy." *Frontiers in Robotics and AI*, 2025: https://www.frontiersin.org/articles/10.3389/frobt.2025.1597271/full
- Physics World on Donelan et al. (2008): https://physicsworld.com/?p=18770
- Battery Design, "Lithium Ion Chemistry": https://www.batterydesign.net/chemistry/lithium-ion-chemistry/
- ISO 13482:2014: https://www.iso.org/standard/53820.html
- ISO 13849-1:2023: https://www.iso.org/standard/73481.html
