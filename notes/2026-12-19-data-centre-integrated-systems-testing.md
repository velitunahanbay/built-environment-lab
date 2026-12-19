# Data Centre Commissioning: Script the Failure Before Handing Over the Keys

*19 December 2026 — data centres / commissioning*

A data centre is not proven when each item of plant starts. It is proven when the whole building behaves correctly on the worst day: utility power disappears, a generator refuses to start, a UPS module faults, a chiller trips, or the controls network goes quiet — and the critical load never notices. That distinction is why commissioning is a process that runs from project inception through operation, not a single test at the end. ASHRAE Guideline 0 describes commissioning as a quality-focused process for achieving, validating and documenting performance against the owner's objectives, and ASHRAE/IES Standard 202 puts that process in contract-ready language.

In practice, data centre projects organise the work as five gated levels: factory witness testing (L1), delivery and static inspection (L2), component start-up (L3), functional performance testing of each system (L4), and integrated systems testing, or IST (L5). The levels only work as gates. L5 should not start because the programme says so; it starts when L4 issues are closed, sequences of operation are frozen, alarms are rationalised, and every trade knows its role in the script.

IST loads the white space with load banks that draw real power through the full distribution path and reject real heat into the cooling system. Then failures are injected deliberately: loss and return of utility supply, a generator failing during an outage, UPS operation on battery and bypass, loss of a chiller, pump or cooling unit at load, loss of controls or monitoring, and fire-alarm interfaces. The pass criterion is never "the equipment restarted." It is measurable: no drop on the critical bus, transfer inside the design window, rack-inlet temperatures staying inside the project limits through cooling restart, correct alarm order, and a sequenced recovery without improvised manual help.

This is also where third-party certification separates from commissioning. Uptime Institute's Tier Certification of Constructed Facility is a separate, performance-based evaluation with live system demonstrations under real-world conditions, tailored to the facility's exact topology; design-document certification is its prerequisite, and the demonstrations are typically performed after Level 5 commissioning. Planning IST scenarios with that witness in mind avoids proving the same failure twice — or discovering during certification week that a scenario was never rehearsed.

## Practical takeaways

- **Write acceptance and abort limits into every script** before the test day: load in kW/MW, transfer and recovery times in seconds, temperature limits, coolant flow and pressure, and who may call a stop.
- **Synchronise the evidence.** Align clocks across EPMS, BMS, UPS, generator controllers and power-quality meters so the sequence of events can be reconstructed second by second after a failure.
- **Test cooling ride-through, not just restart.** Peak rack-inlet temperature and time back inside limits matter more than a chiller's "running" status light.
- **Rehearse with operations staff, not only vendors.** The people who will run the building at 03:00 should perform the demonstrations, with procedures in hand.
- **Protect the commissioning window in the programme.** If construction delay eats L5, the project hands over an unproven building; Uptime Institute explicitly warns clients to schedule adequate time for Level 5 and certification so overruns do not compromise either.

## Sources

- ASHRAE, "Updated Commissioning Guideline" — Guideline 0-2019 and its harmonisation with Standard 202: https://www.ashrae.org/news/esociety/updated-commissioning-guideline
- ASHRAE, "Effectively Applying the Commissioning Process": https://www.ashrae.org/news/esociety/effectively-applying-the-commissioning-process
- Uptime Institute, Tier Certification of Constructed Facility: https://uptimeinstitute.com/tier-certification/construction
- Uptime Institute Journal, "Lessons Learned from Tier Certification of Constructed Facilities": https://journal.uptimeinstitute.com/tiercertificationpreparation/
- ProjectCM, "Data Centre Commissioning: A Practical Guide" (L1–L5 gates and IST planning): https://projectcm.com.au/guides/data-centre-commissioning
