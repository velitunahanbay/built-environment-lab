# Grid-Interactive Buildings: Prove the Flexible Load Before Sizing the Battery

*2026-12-22 · Smart buildings / sustainability*

A battery is easy to price and easy to oversize. The harder question in a hotel, office or large villa retrofit is how much load can move in time without the occupant noticing. That flexible load — pre-cooling a slab, pausing EV charging, heating water earlier, coasting a chiller through a peak — is often cheaper than stored kilowatt-hours, but only if it is measured before equipment is ordered.

The International Energy Agency (IEA) frames this as efficiency plus flexibility: buildings that can receive a grid or price signal and adjust demand smooth peaks, and demand-response measures could cut household electricity bills by 7–12% by 2050 in advanced economies and by almost 20% in emerging economies. Its demand-flexibility brief adds that flexibility can deliver capacity at up to three times lower cost than building new capacity, while shifting use away from peak hours when emissions are generally higher. Those are system-level figures, not a promise for one building — which is exactly why a site test matters.

## Four moves, in order

1. **Shed:** briefly reduce load, for example a small cooling-setpoint drift within an agreed comfort band, or dimming non-critical lighting.
2. **Shift:** move energy earlier or later — pre-cool/pre-heat using thermal mass, charge vehicles and hot-water tanks off-peak.
3. **Modulate:** follow a signal continuously with variable-speed fans, pumps and compressors rather than on/off steps.
4. **Generate/store:** only then size PV self-consumption and batteries against the residual peak that shed/shift/modulate cannot cover.

## A one-week proof before tender

- Log interval demand (15-minute or finer) for the main incomer and the big end uses: HVAC, hot water, EV charging, kitchen/laundry where relevant. A monthly bill cannot show coincidence with the peak tariff window.
- Write the comfort and operations envelope first: temperature band, minimum ventilation, hot-water recovery time, vehicle departure state of charge, and loads that must never move (life safety, IT, medical, process).
- Run two controlled events on comparable days: one pre-condition + coast, one setpoint shed. Record peak kW avoided, extra kWh used before/after (pre-cooling can raise total energy), comfort complaints, and how fast load rebounds when the event ends. Rebound is the hidden second peak.
- Price the result against the actual tariff: demand charge, time-of-use spread, export price and any demand-response payment — separately. A strategy that saves carbon may not save money, and vice versa.
- Specify controls as a sequence, not a product list: signal source, local override, fail-safe state if communications drop, metering points, and who can change the comfort band. Cybersecurity and access control belong in that sequence, not as an afterthought.

## Practical takeaways

- Do not let a battery vendor size storage from the nameplate peak; size it from the measured residual after flexible loads have done their work.
- Thermal storage (hot/chilled water, building mass) shifts thermal load well but cannot power lights, lifts or IT — do not present it as backup power.
- In a retrofit, the cheapest flexibility is usually already installed: tanks, mass, variable-speed drives and chargers that only need metering, controls and permission to move.
- Put the event test in the commissioning plan, with pass criteria in kW, duration, rebound and comfort — the same discipline as a fire-alarm cause-and-effect test.

## Sources

- IEA, *More efficient and flexible buildings are key to clean energy transitions*: https://www.iea.org/commentaries/more-efficient-and-flexible-buildings-are-key-to-clean-energy-transitions
- IEA, *The Value of Demand Flexibility* (executive summary): https://www.iea.org/reports/the-value-of-demand-flexibility/executive-summary
