# Grip-Proved Push Handles with a Slip-Decoupled Blade Brake for Existing Table Saws

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Distributed Manufacturing](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=distributed-manufacturing)

---

### Why We Invented This Technology
Carpenters, small-shop workers and hobbyists are losing fingers to a hazard that was technically solved two decades ago. US table saw injuries are put at about 40,000 emergency visits a year ([National Consumers League](https://nclnet.org/table-saw-safety/)), a statement in CPSC minutes cites about 65,000 amputations since 2003 ([CPSC](https://www.cpsc.gov/s3fs-public/Comm-Mtg-Min-TableSaws-SupplementalNPR-Decisional.pdf)), and total costs are estimated at $2-4 billion a year. Workshops outside the US face the same hazard, but I found no reliable count for them. The best existing answer, SawStop, works but starts at about $899 against $129-$599 for ordinary bench saws, and Bosch lost an infringement case over its rival system. A key patent runs to 2033, and the offer to release it depended on a federal rule that was dropped in August 2025 ([ENR](https://www.enr.com/articles/61263-safety-commission-drops-planned-consumer-table-saw-rule)). Part of the price gap is real hardware cost rather than patent rent, but the enclosure limits competition that could lower it. Guards and push sticks are cheap, but guards are often removed and neither stops the blade once a hand reaches it. If nothing changes, tens of thousands of people a year will keep being hurt, some losing fingers and their livelihoods.

### The Innovation
## Abstract
Table-saw protection normally waits for a hand to reach the blade. This invention reverses that: the saw runs only while both hands are proved to be somewhere else. Two push handles use tunneling-magnetoresistance (TMR) sensors, the parts found in drift-resistant game controllers, to confirm that each handle is gripped by a live hand and seated flat on the stock. Losing either proof fires a reusable caliper onto a low-inertia blade that slips free of the motor. The calculated worst-case stop of 58 ms is shorter than the time a hand moving at 1.6 m/s needs to cover the handle's built-in 103 mm separation. It is an openly buildable retrofit with an estimated parts cost of $135.

## Background & Prior Work
The practical incumbent is a contact-detecting saw such as SawStop. Most owners of cheaper saws rely on guards and push sticks, which nothing enforces. **This retrofit is expected to cost about one-seventh as much as buying the cheapest contact-detecting saw.**

*Basis: incumbent about $899 (project brief); this design $135 in parts (estimate); 899 ÷ 135 = 6.7×. A $179 assembled kit would still be 5.0× cheaper.*

[US 10,252,439](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10252439) describes a push-stick handle that cuts saw power on release. [US 2008/0110309](https://patents.justia.com/patent/20080110309) places a wireless stop button near the pushing hand. [US 9,724,840](https://patents.justia.com/patent/9724840) mentions blade slip on the arbor during hard braking. Hold-to-run pushing and blade slip are therefore not claimed as new. What differs is that seating is measured as well as grip, and that the handle's height is matched to a decoupled, reusable stop.

## Competitive Landscape & Strategic Edge
SawStop's brake reacts to skin contact within milliseconds but consumes a cartridge and must be built into the saw. Blade-retraction designs also need a purpose-built machine. Push blocks are cheap, but they cannot tell whether they are being used. Power-cutting handles leave the blade coasting after release. The blind spot is treating stopping time and hand position as separate problems. Machine-safety practice links them through a separation distance. If the stop is short enough, that distance fits inside a push handle, so contact detection and millisecond braking become unnecessary. False stops consume no parts, so the controller can always choose to stop when uncertain.

## Core Concept
**Governing rule.** The saw may run only while the following holds for both hands:

D_min ≥ K × (t_sense + t_link + t_release + t_stop)

Here K = 1.6 m/s, the hand speed used in ISO 13855 (recalled). D_min is the smallest distance from hand to blade that the seated handle permits. The kit has four parts: two handles, a clutch hub, a caliper brake and a control box with a foot pedal.

**Handles.** The right handle is a push block that hooks the trailing end of the stock. The left is a hold-down used beside or ahead of the blade.
- Each sole is about 250 × 75 mm of plywood or MDF with a replaceable face and, on the right handle, a kerf channel.
- The shrouded grip lies within the sole footprint, with its lowest finger position 150 mm above the sole.
- The kit blade rises at most 47 mm above the table, so a seated handle keeps fingers at least 150 − 47 = 103 mm above the blade top. Stock thickness only adds to this.
- Magnets, electronics and metal stay at least 60 mm above the sole, clear of the blade.

**Tunneling-based proof.** Each TMR bridge contains magnetic tunnel junctions: two ferromagnetic layers separated by a magnesium-oxide barrier 1–2 nm thick. Electrons cross only by quantum tunneling, with conductance G(θ) = G₀(1 + P² cos θ), where P is spin polarization and θ is the angle between layer magnetizations. A small magnet's movement therefore becomes a contactless electrical signal that is tolerant of sawdust. Each handle makes two proofs:
- **Grip.** A four-finger lever has 4 mm of travel, 3 N/mm stiffness and a preload that returns it on release. Running is allowed only between 1.5 and 3 mm. Release and panic clenching both stop the saw, as does a lever taped to its end stop.
- **Seat.** Two spring plungers sit 200 mm apart in the sole, each read by its own TMR bridge. If either extends more than 2 mm, the handle has lifted or tilted and permission ends.

With a 3 mT/mm field gradient, 10 mV/V/mT sensitivity, a 3 V supply and a gain of 8, grip output is about 0.72 V/mm. A 12-bit converter then resolves roughly 1 µm.

**Anti-cheat liveness.** Borrowing from game anti-cheat, the controller looks for a human signature in the grip. For one second before arming, it measures lever movement relative to the handle body in the 6–14 Hz tremor band. An initial acceptance range is 3–100 µm RMS, to be tuned in user trials. A wedged lever moves with the body and shows almost no relative motion. Liveness is rechecked during running, but the emergency path uses only grip and seat thresholds.

**Permission link.** The handles send authenticated, numbered 2.4 GHz frames at 1 kHz, the polling rate of gaming mice, hopping channels between frames.
1. Any valid "released" or "unseated" frame removes permission immediately.
2. Eight milliseconds without a valid frame from either handle removes permission.
3. Each pair of valid frames toggles a charge pump that powers the brake-holding magnet. A frozen processor stops toggling, so the magnet loses power.
4. A second, independent timer opens the motor contactor and the magnet circuit.

**Low-inertia blade and clutch hub.** A 190 mm blade with a 30 mm bore and a body about 1.3 mm thick replaces the 254 mm blade. Its inertia is about 0.0014 kg·m², against roughly 0.006 kg·m² for the larger blade.
- The hub is a steel sleeve fitting the saw's 5/8-inch arbor, at most 12 mm wide. The arbor nut clamps the sleeve solidly and does not set the clutch load.
- Two flanges keyed to the sleeve grip the blade through friction liners at 38 mm mean radius.
- A separate disc spring supplies about 400 N. At μ = 0.3, slip torque is 2 × 0.3 × 400 × 0.038 ≈ 9 N·m. This exceeds the estimated continuous cutting torque of about 3 N·m and most short peaks.

When the blade is braked, the motor slips past it, so the caliper never has to absorb the full motor inertia.

**Caliper.** A floating two-pad caliper shares a bracket with a matching riving knife and rises and tilts with the arbor assembly. A second reaction leg bears on the arbor housing.
- Organic pads of about 500 mm² each press on the blade body, not the teeth, at 60 mm effective radius.
- Springs apply 1,200 N per pad. A 4:1 lever lets a 300 N holding magnet keep the pads 0.5 mm open.
- A voltage clamp collapses the magnet current quickly.
- A foot pedal cocks the springs through a cable, needing about 2 J.

| Interval | Worst-case design budget |
|---|---|
| Lever or plunger detection | 2 ms |
| Radio timeout | 8 ms |
| Magnet release and pad travel | 12 ms |
| Blade stop at 4,800 rpm, μ = 0.2 | 36 ms |
| **Total** | **58 ms** |

The stop follows from t = Iω/(2μNr − T_slip) = 0.0014 × 503/(28.8 − 9) ≈ 36 ms. At μ = 0.35 it is about 17 ms. Required separation is 1.6 m/s × 58 ms = 93 mm, below the available 103 mm.

**Operating sequence.** The operator positions the stock clear of the blade, seats and grips both handles, then presses the pedal. The pedal cocks the brake and starts the motor. Both handles stay seated throughout the cut; on long stock, the right handle hooks the trailing end from the start. Releasing either handle stops the blade. Restarting requires both proofs and a new pedal press, so regripping alone cannot restart the saw. A bare-hand cut cannot be started while the kit is installed.

**Optional embodiment.** A miter-gauge handle with the same 150 mm grip height uses a TMR sensor to confirm its bar is in the table slot. It needs its own separation check, because side approach to the blade differs from approach from above.

## Physics & Logical Feasibility
At 503 rad/s the blade stores about 177 J. Motor inertia referred to the blade is estimated at 0.003 kg·m², or 380 J. At μ = 0.2 the caliper absorbs about 260 J and the clutch about 300 J, matching the 557 J total. After power is cut, the motor slips to rest in about 0.17 s. This heats 100 g of steel by less than 10 °C per stop, although repeated stops need thermal testing.

With independent 5% frame loss, eight consecutive losses have a probability of about 4 × 10⁻¹¹; real interference comes in bursts and will be worse. The 10 mm margin assumes a hand speed of 1.6 m/s. At 2.5 m/s, a hand could cover 103 mm in 41 ms and meet a blade at about 47% speed in the worst-friction case. At μ = 0.35, the blade would already have stopped.

## Implementation Readiness & Key Constraints
TMR sensors, 1 kHz radios, friction clutches and spring-applied brakes are all mature. The integration is untested. A proposed people-led roadmap, with estimated durations, is:
- **Months 0–4:** shielded bench rig measuring stop time, pad friction with resin and dust, and clutch drift.
- **Months 4–10:** brackets for three common saw families, plus fault-injection and 10,000-stop endurance tests.
- **Months 10–18:** supervised usability trials and independent safety assessment.
- **Months 18–24:** release of validated drawings, firmware and saw-fit data.

Estimated development cost is $3–6 million, well under the ceiling. The hardest dependency is bracket strength: at μ = 0.35, the pads create about 840 N of tangential force. Saws lacking a sound riving-knife mount, adequate arbor length or compatible blade geometry must be excluded. No one should use a prototype for hand-fed cutting before the shielded tests pass.

## Utility & Purpose
The kit targets severe finger and hand injuries when a hand slips, reaches across the blade or leaves the push tool during a cut. Its beneficiaries are home woodworkers, job-site carpenters, school workshops and small shops that cannot replace a working saw. Immediate uses are ripping sheet goods and nominal two-inch lumber, which is 38 mm thick. The blade also stops at the end of every cut, removing the coast-down period when people clear offcuts. There is no cartridge to replace after a stop, and local workshops can make or replace the soles, brackets, liners and pads.

## Potential Applications & Impact
The same rule could suit router tables, jointers and small shapers, where hands also guide stock past a cutter. Each needs its own separation geometry and stop calculation. Makerspaces could log lost-seat events without cameras, giving instructors evidence of poor technique. With the saw unplugged and its blade removed, the handles could also act as game controllers for practising feed rhythm and steady pressure.

The wider contribution is a design method: measure the safe posture, calculate the stop, then size the tool so the two agree. Distributed manufacturers could apply it to older machines without waiting for replacement equipment. Over time, open test data on stop times and bracket fits could support affordable retrofit standards.

## Market/Adoption Feasibility (If Applicable)
Estimated small-batch parts cost is $135: handles $36, control and power box $27, caliper and knife $30, clutch hub $18, blade $16, and pedal and cable $8. A $179 kit is a target that leaves little room for liability insurance and support, so workshop cooperatives or nonprofit assembly may be needed. The hub needs lathe work, while most other parts suit laser cutting, printing or hand tools. Adoption barriers include saw-specific brackets, a 47 mm maximum blade height and changed work habits. Wide availability of controller-grade TMR sensors and low-latency radios helps keep the electronics inexpensive.

## Risk & Counterarguments
The kit does not detect flesh. It cannot protect bystanders, forearms leaning over the blade, or anyone who removes it. Kickback can move a hand faster than assumed. Resin could reduce pad friction below 0.2, so a timed self-test should lock out the saw if any stop exceeds 36 ms. Clutch glazing, bracket failure and radio faults need formal hazard analysis. Users may resent holding both handles, making usability a safety requirement. Modification may affect warranties or certification. Existing patents may still cover individual elements, and no freedom-to-operate opinion was obtained. Publication can block later patents on what is disclosed, but does not cancel existing ones.

## Open Questions & Future Research Directions
- What hand speeds occur in real slips and kickback, and is 1.6 m/s conservative enough?
- Do liveness limits work for users with tremor, gloves, cold hands or limited grip strength?
- How do pad and liner friction change with resin, humidity and thousands of stops?
- Can one adjustable bracket fit several saw families without excessive flex?
- Can a slimmer hub fit shorter arbors?
- Would a taller grip add useful margin without making the handle unstable?
- Can sudden handle acceleration predict kickback early enough to save several milliseconds?

## Novelty Threshold Justification
**Medium Novelty.** The closest art found is [US 10,252,439](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10252439), whose text describes a push-stick grip that cuts power when released. [US 9,724,840](https://patents.justia.com/patent/9724840) discloses optional blade slip during braking, and [WO 00/18012](https://patents.google.com/patent/WO2000018012A1/en) covers grip sensing and considers clamping or taping. The searches did not find the combination proposed here: joint grip-and-seat proof that turns hand separation into a measured condition, with handle height dimensioned against a slip-decoupled, non-destructive caliper stop. This is more than adding a brake to a dead-man handle, because seating validates the distance on which the stopping calculation depends. Only search excerpts were reviewed, so full-text examination remains necessary.

## References & Prior Art Checks
- Linked above: US 10,252,439; US 2008/0110309; US 9,724,840; WO 00/18012.
- [US 7,064,502](https://patents.google.com/patent/US7064502), remote stop.
- Recalled, not searched: ISO 13855; slip-clutch washers on circular saws.

**Prior art searched:**
1. "patent table saw push block handle grip sensor both hands wireless signal saw motor stops or brakes when operator releases push tool handle". Used: US 2008/0110309, US 7,064,502.
2. "patent table saw blade slip clutch arbor flange decouples motor inertia friction caliper brake on blade reusable stop milliseconds hand presence safety". Used: US 9,724,840.
3. "dead man switch push stick OR push block table saw patent enabling switch in pusher handle saw runs only while gripped, workpiece contact sensor, blade brake". Used: US 10,252,439, WO 00/18012.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/grip-proved-push-handles-with-a-slip-decoupled-blade-brake-for-existing-table-saws)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-grip-proved-push-handles-with-a-slip-decoupled-blade-brake-for-existing-table-saws)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-grip-proved-push-handles-with-a-slip-decoupled-blade-brake-for-existing-table-saws)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Grip-Proved-Push-Handles-with-a-Slip-Decoupled-Blade-Brake-for-Existing-Table-Saws.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Grip-Proved-Push-Handles-with-a-Slip-Decoupled-Blade-Brake-for-Existin.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Grip-Proved-Push-Handles-with-a-Slip-Decoupled-Blade-Brake-for-Exist.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/9eBkkHB7IC_vz5cBhpblbAueg0Yv5DLQiDrEV6yBwoY)
- [View Implementation Guide on Arweave](https://arweave.net/op0Ft4cQBYHEP5vKNzIa6TdJgGmSe1DMdPXYU7Fs9bg)

**Suggested Citation:**
> Unpatentable.org (2026). *Grip-Proved Push Handles with a Slip-Decoupled Blade Brake for Existing Table Saws.* Defensive Publication Series.
> https://unpatentable.org/innovation/grip-proved-push-handles-with-a-slip-decoupled-blade-brake-for-existing-table-saws

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Distributed Manufacturing",
  "published": "2026-12-29",
  "arweave_main_tx": "9eBkkHB7IC_vz5cBhpblbAueg0Yv5DLQiDrEV6yBwoY",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "op0Ft4cQBYHEP5vKNzIa6TdJgGmSe1DMdPXYU7Fs9bg",
  "value_unlocked": "$0.7B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
