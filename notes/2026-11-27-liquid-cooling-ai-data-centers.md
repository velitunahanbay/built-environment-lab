# Liquid Cooling for AI Data Centers: Direct-to-Chip vs. Immersion

**Date:** 2026-11-27
**Topic:** Data centers — thermal design for AI workloads

## Summary

Rack power density is the force reshaping data center design. A single NVIDIA
GB200 NVL72 rack draws roughly 120–132 kW, against about 8 kW for an average
enterprise rack — one AI rack now consumes as much power as fifteen ordinary
ones. Air cooling hits a physical ceiling at roughly 30–40 kW per rack, so for
AI halls the question is no longer whether to use liquid cooling, but which
type and how to build for it.

Two architectures dominate. **Direct-to-chip (DTC) liquid cooling** circulates
coolant through cold plates mounted on CPUs and GPUs, then to a coolant
distribution unit (CDU) and a heat-rejection system. **Immersion cooling**
submerges whole servers in dielectric fluid, reaching a partial PUE near 1.01.
In 2026, single-phase DTC accounts for about 55% of the liquid cooling market
while immersion stays under 10% of installations — and Schneider Electric
describes DTC as "the default choice likely to dominate the next 5–10 years."

The shift is visible in the numbers. Goldman Sachs forecasts that 76% of all AI
servers will run on liquid cooling by the end of 2026, up from 15% in 2024.
Switching a GB200 NVL72 rack from air (PUE 1.56) to DTC (PUE 1.10) saves an
estimated $53,000–$80,000 per year in electricity at $0.10–$0.15/kWh. The
market is valued at roughly $6–8.5 billion in 2026 and is projected to reach
$45–60 billion by 2034. NVIDIA's Vera Rubin platform, presented at CES in
January 2026, is 100% liquid-cooled on 45 °C inlet water — warm enough that, in
favourable climates, a data center needs no chiller at all.

The supply chain is consolidating around the same conclusion: Ecolab agreed to
buy CoolIT Systems for about $4.75 billion, Trane completed its acquisition of
LiquidStack in March 2026, and Schneider Electric took a 75% stake in Motivair
for about $850 million.

## Practical takeaways

- **Design AI halls for liquid from day one.** DTC cold plates can be
  retrofitted row by row through CDUs tied into existing chilled-water plants;
  immersion needs dedicated tanks, reinforced slabs, drainage and lifting
  equipment, so it suits greenfield builds above ~150 kW per rack, not
  retrofits.
- **Warm water changes the plant.** Operating at 45 °C inlet lets dry coolers
  replace chillers in temperate climates, cutting both capex and energy — but
  verify secondary-loop temperatures, which can still justify a chiller.
- **Check the structure, not just the cooling.** AI racks exceed 1,300 kg;
  Schneider Electric's White Paper 110 recommends racks rated above 2,270 kg
  static load and slabs rated above 3,000 kg.
- **Treat heat as an asset.** Liquid loops deliver high-grade waste heat that
  can feed district heating or nearby buildings — a real revenue and
  sustainability lever, including for sites in Türkiye's temperate climate.
- **Mind warranties and the grid.** Major OEMs (Dell, HPE, Lenovo) offer
  factory-integrated DTC configurations with standard warranties; immersion
  warranty coverage varies by vendor. And at 100 MW–1 GW scale, grid
  interconnection and substation capacity, not the accelerator model, decide
  where compute lands.

## Sources

- Build.inc — Direct-to-Chip Liquid Cooling for Data Centers: The Developer's Decision Guide: https://build.inc/insights/direct-to-chip-liquid-cooling-developer-guide
- Meticulous Research — Liquid and Immersion Cooling Market Outlook 2026–2034: https://www.meticulousresearch.com/meticulous-next/liquid-and-immersion-cooling-outlook-2026-2034
- Axis Intelligence — Data Center Liquid Cooling Statistics 2026: https://axis-intelligence.com/data-center-liquid-cooling-statistics/
- Michael Bommarito — Rack Density Evolution: From 5kW to 350kW Per Rack: https://michaelbommarito.com/wiki/datacenters/technology/rack-density/
- BlackForge Data Centers — Data Center Rack Density Trends: https://www.blackforgedatacenters.com/guides/data-center-rack-density-trends
