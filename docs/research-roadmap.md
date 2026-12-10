# ARGUS Research Roadmap (phased, undated)

> No dates. Phases are ordered by dependency and by risk, not by calendar. Each has entry criteria (what must be true before starting) and exit criteria (what must be true before moving on). Cost figures are **rough 2026 estimates in USD, to be re-checked before any purchase**; only figures marked "listed" were seen on a vendor page, and those change. This roadmap aligns with the stage numbering in `argus-01-prototype.md` (private working note, not published here) and the phase numbering in `manufacturing-roadmap.md` (private working note, not published here). "PANOPTES I" is used here as the name for the ARGUS-01 software stages (Stages 1–4).

## 0. Ranked priorities

1. **Customer discovery** — nothing else matters if no worker will wear the result.
2. **Literature review** — cheap, and it has already killed one bad idea (body-heat actuation).
3. **PANOPTES I software** — builds the core skill chain with zero physical risk.
4. **Guardian architecture review with a qualified engineer** — gates all actuator work.
5. **IMU/sensor experiments** — measured behaviour on the founder's own body (passive sensing only).
6. **TEG bench experiment** — small, cheap, settles THERMA with numbers.
7. **Bench mechanical** — last, because it is the first phase where something can move.

The phase order below differs slightly because some low-priority items are cheap enough to run in parallel.

## Phase A — Literature review

**Purpose:** know what is established, what is experimental, and what is already sold.

- **Entry:** none; already under way (this knowledge base).
- **Work:** maintain the per-topic documents; retrieve and tag every new claim; track ASTM F48 publications and ISO 13482 revision status; keep a list of commercial devices with verified specifications (currently Ottobock Shoulder/Paexo, Ekso EVO, Hilti EXO-S, German Bionic Cray X).
- **Exit:** every document has a Sources section with retrieved URLs only; `research-questions.md` is current; the founder can explain the TEG arithmetic and the two-rail power architecture without notes.
- **Cost:** USD 0–100 (occasional paywalled paper; prefer open-access copies).

## Phase B — Customer discovery

**Purpose:** find the task, the user and the constraint before designing anything.

- **Entry:** the founder can describe passive vs active devices and their known weights (2–4 kg passive; ~7 kg for the one verified active device).
- **Work:** 20–30 conversations across construction, logistics, firefighting and EMS: which task hurts, current workarounds, heat, donning/doffing time, whether a commercial device has been tried. Record without pitching.
- **Exit:** one ranked problem statement per field; one target task chosen for all later phases; the commercial benchmark device for that task named.
- **Cost:** USD 0–200 (travel, coffee). Time is the real cost.

## Phase C — PANOPTES I software (ARGUS-01 Stages 1–4)

**Purpose:** sense → visualise → interpret, entirely in software first, then on the founder's own passive recordings.

- **Entry:** Phase A sufficient to specify realistic EMG/IMU signal properties (see `emg-and-sensors.md` (private working note, not published here)); a laptop; open-source tools.
- **Work:** Stage 1 simulators for EMG and IMU (noise, 50/60 Hz hum, motion artefact) with a *mock* safety layer from day one; Stage 2 desk review and optional purchase of hobby-grade sensors, battery powered only during skin contact; Stage 3 dashboard that replays files, counts dropped samples and flags out-of-range values; Stage 4 simple movement classification with a confidence output.
- **Exit:** classifier reports confidence; low confidence maps to "less assistance" in the mock controller; a written note on cross-session accuracy drop on the founder's own data; human contact limited to passive sensing of the founder.
- **Cost:** Stages 1, 3, 4: USD 0–50 each; Stage 2 hobby path USD 100–300 (MyoWare 2.0 previously listed at USD 43.50 per channel on a retired SparkFun page; IMU breakouts USD 5–40 each); research-board path USD 1,300+ (OpenBCI Cyton listed at USD 1,249, shown sold out when checked).

## Phase D — TEG bench experiment (THERMA T1–T3)

**Purpose:** replace literature numbers with measured ones for the one harvesting idea ARGUS is still entertaining.

- **Entry:** `thermoelectric-research.md` (private working note, not published here) §11 read; a multimeter with a mV range; nobody expecting watts.
- **Work:** TEC1-12706 module, heatsink, resistor load sweep on warm water and a palm (T1); strapped to forearm seated vs walking (T2); LTC3108 evaluation board fed from the module into a defined load (T3). Log ambient temperature and airflow every run.
- **Exit:** measured µW/cm² on the forearm, matched-load resistance, end-to-end converter efficiency at the real input; a one-paragraph go/no-go against the criteria in `argus-therma.md` (private working note, not published here).
- **Cost:** module USD 3–10; heatsink and paste USD 5–15; resistors USD 5; multimeter USD 20–60 if not owned; LTC3108 evaluation board **rough estimate USD 50–150 (not verified on a vendor page)**. Total rough estimate **USD 90–250**. Runs in parallel with Phase C; an afternoon, not a quarter.

## Phase E — IMU/sensor experiments (THERMA T4–T5 plus ARGUS-01 Stage 2 follow-up)

**Purpose:** measure real sensor behaviour and real power draw.

- **Entry:** Phase C Stage 2 hardware in hand; Phase D optional but useful.
- **Work:** record IMU data near a running motor or steel structure to test magnetometer corruption (research question 10); profile a duty-cycled nRF52840-class node with IMU (T4) against datasheet figures (1.5 µA idle, 52 µA/MHz run, 4.8 mA TX peak; BMI270 685 µA); test hold-up with a supercapacitor and a small protected cell (T5).
- **Exit:** measured average power for one defined duty cycle; a documented 6-axis vs 9-axis decision; measured hold-up time per storage option.
- **Cost:** power profiler **rough estimate USD 100–250 (not verified)**; dev kits USD 40–100; supercapacitor and protected cell USD 10–30. Total rough estimate **USD 150–400**.

## Phase F — Guardian architecture review with a qualified engineer

**Purpose:** have `backup-power-and-safety.md` (private working note, not published here) and the Guardian concept torn apart by someone who has shipped a safety-related control system, **before** any motor is bought.

- **Entry:** Phases C and E concrete enough to review (real sensors, real power numbers); a draft ISO 12100-structured hazard analysis for the Stage 5 bench robot; a list of Guardian thresholds still "TBD".
- **Work:** a paid review by a machinery- or functional-safety engineer of the separation concept (ISO 13849-1 methodology), E-stop and enable chain, power-loss behaviour (backdrivability, clutch/release), backup store sizing, electrode isolation, and the review-requirements table. Record every objection.
- **Exit:** revised Guardian document with comments addressed or explicitly deferred; agreement on what the Stage 5 rig may do; the reviewer's view on applicable standards (ISO 13482 scope, ASTM F48 outputs) recorded as their opinion, not ARGUS's claim.
- **Cost:** **rough estimate USD 1,000–5,000** for hours to days of consulting, highly variable (not verified; university or professional-society contacts may review for free or co-authorship).
- **Hard rule:** no actuator purchase before this exit criterion is met.

## Phase G — Bench mechanical (ARGUS-01 Stage 5, then manufacturing Phase 4)

**Purpose:** the first phase in which something moves — on a bench, inside an enclosure, never on a person.

- **Entry:** Phase F exit met; a second person present for every powered test (R19); written test procedures; hardware E-stop built and tested with software disabled.
- **Work:** a small, constrained single-joint rig with hard end stops and hardware current limiting; Guardian MCU enforcing angle, torque and speed limits; fault injection (cut the heartbeat, short a sensor, pull the pack) logged; backdrivability and release demonstrated unpowered; only then connect PANOPTES I output through the rate-limited controller.
- **Exit:** every R01–R04 mitigation demonstrated with the main software off; second-person sign-off on the test log; a decision on whether a passive (spring) concept answers the Phase B problem better than a powered one — if so, the powered track pauses.
- **Cost:** USD 50–300 for the Stage 5 rig per `argus-01-prototype.md` (private working note, not published here); a bench joint with a proper driver and protected pack **rough estimate USD 500–2,000 (not verified)**.

## Not on this roadmap

- Any wearable powered device (manufacturing Phase 5): waits for a team, funding, full ISO 12100-style hazard analysis, external review and ethics approval.
- Any flexible TEG fabrication; THERMA T6 (one commercial flexible module) only if T1–T5 pass.
- Any claim of unit cost, production volume or delivery date.

## Milestone summary

| Milestone | Phase | Exit evidence | Rough 2026 cost (USD) |
|---|---|---|---|
| M1 Knowledge base sourced and tagged | A | Sources sections complete | 0–100 |
| M2 Target task chosen | B | Ranked problem statements | 0–200 |
| M3 Simulator with mock safety layer | C | Stage 1 code and tests | 0–50 |
| M4 Own-data classifier with confidence | C | Stage 4 report | 100–300 (hobby path) |
| M5 Measured TEG µW/cm² on forearm | D | Load-sweep data | 90–250 |
| M6 Measured duty-cycled node power | E | Profiler trace | 150–400 |
| M7 Guardian reviewed by a qualified engineer | F | Reviewer comments addressed | 1,000–5,000 |
| M8 Bench joint passes fault injection | G | Test log, second-person sign-off | 50–300 (minimum rig) |

Cumulative rough total for everything above on the hobby path: roughly **USD 1,400–6,600**, dominated by the engineering review. That is deliberate: the most expensive item is the one that prevents injury.

## Sources

- TEC1-12706 datasheet (reseller copy): https://www.tinytronics.nl/product_files/006495_Data_Sheet_of_TEC1-12706_Peltier_Element.pdf
- Analog Devices, LTC3108 product page: https://www.analog.com/en/products/ltc3108.html
- Nordic Semiconductor, nRF52840 key features: https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/keyfeatures_html5.html
- Bosch Sensortec, BMI270: https://www.bosch-sensortec.com/products/motion-sensors/imus/bmi270/
- ISO 12100:2010: https://www.iso.org/standard/51528.html
- ISO 13849-1:2023: https://www.iso.org/standard/73481.html
- ISO 13482:2014: https://www.iso.org/standard/53820.html
- Billotte WG, Lowe BD, Peterson DR. "ASTM F48 Formation and Standards for Industrial Exoskeletons and Exosuits," 2019: https://www.nist.gov/node/1557396
- Ottobock newsroom, "New exoskeleton for comfortable overhead work" (April 2022): https://corporate.ottobock.com/en/media/newsroom/new-exoskeleton-for-comfortable-overhead-work
- Ekso Bionics, Ekso EVO technical sheet: https://eksobionics.com/static/46a879fd6bdb04b7442754362c4e5e8d/Ekso-EVO-Technical-Sheet.pdf
- Exoskeleton Report, Hilti EXO-S: https://exoskeletonreport.com/product/exo-s/
- Exoskeleton Report, German Bionic Cray X: https://exoskeletonreport.com/product/cray-x/
