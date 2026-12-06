# Data Centre Waste Heat: Qualify the Heat Customer Before Buying the Heat Pump

6 December 2026

A data centre may have heat to reject every hour without having anyone who can use it every hour. For a modular project, screen the heat customer, temperature lift and start dates before committing to a heat pump or pipe route. Keep the data centre's cooling capable of operating independently of the export system.

## What to ask for before feasibility

| Ask | Evidence to request | What can stop the project |
| --- | --- | --- |
| How much heat can the module actually hand over? | Recoverable output and leaving-water temperature at the proposed exchanger, at initial and mature IT loads; planned maintenance and commissioning dates | A design figure based on fully occupied racks when the first phase will operate well below that load |
| When can the buyer take it, and at what temperature? | A year of hourly demand and supply/return temperatures, including summer demand and winter extremes; the date the buyer can connect | Poor overlap or a temperature lift that makes the electricity cost uneconomic |
| Who carries the cost and downtime risk? | Connection route and cost, responsibility for power and backup, proposed tariff and volume terms, meter locations and settlement rules | An unsigned offtake assumption, or a contract that leaves the cooling system dependent on a third party |

[ITU-T L.1328](https://www.itu.int/epublications/publication/itu-t-l-1328-2025-09-specification-for-waste-heat-reuse-in-telecommunication-rooms-and-data-centres) distinguishes direct use at sufficient temperature from applications that require a heat pump. Compare a direct-use customer against a temperature-lift option before choosing equipment. For the heat-pump option, use the vendor's performance map at the actual source and delivery temperatures, not a single catalogue coefficient of performance (COP).

## Worked screen: 300 kW of recoverable heat

Illustrative assumptions: 300 kW of source heat available whenever required, a heat pump operating at a heating COP of 4, and a customer that accepts 400 kW for 3,000 equivalent full-load hours. Ignore line losses and auxiliary power for this first pass.

- At full load, the pump draws 100 kW of electricity and adds it to 300 kW of source heat to deliver 400 kW.
- Over the year, that is **900 MWh recovered from the data centre**, **300 MWh of heat-pump electricity**, and **1,200 MWh delivered** before losses. The 300 kW source could theoretically supply 2,628 MWh in a year at full output; only about 34% of that is recovered in this scenario.
- If COP falls to 3 at the same 400 kW delivery rate, compressor draw rises to about 133 kW, or 400 MWh over the same operating hours. That is 100 MWh more electricity before pumps and losses.

For an investment decision, replace equivalent hours with an hourly model matching source availability and customer demand. Value delivered heat against the buyer's actual alternative, then subtract electricity, pumping, maintenance and connection costs. Test a delayed data-centre ramp-up and lower summer demand before crediting any heat revenue.

## Meter the two sides separately

Draw the data-centre boundary and agree three readings: heat handed over at the source boundary, electricity consumed by the lift plant and auxiliaries, and heat delivered at the buyer's meter. Do not use heat-pump output as a proxy for recovered heat. In the [EU data-centre reporting framework, Annexes II and III](https://eur-lex.europa.eu/eli/reg_del/2024/1364/oj/eng), the Energy Reuse Factor divides eligible off-site reused energy by the data centre's total energy consumption. It does not measure buyer heat sales or avoided emissions.

**A real sequencing example:** [Fortum's May 2026 update](https://www.fortum.com/en/media/2026/05/fortum-has-started-heat-production-two-large-data-centre-sites-finland) said its two Finnish plants started with ambient-air heat pumps and electric boilers. The utility planned to add Microsoft data-centre heat in phases from 2027 as those sites came online. The useful lesson for a small project is to plan explicitly for the months or years when either side may come online first.

**Decision:** If there is no temperature-compatible buyer with a credible start date and demand profile, allow for future tie-ins where inexpensive, but leave heat revenue out of the base case and defer buying the export plant.
