# Data-centre water use: draw the meter boundary before comparing cooling bids

*2026-12-14 · Field note for modular and mixed-use projects*

A rack cooling loop can be closed while the plant that rejects its heat still uses water. Ask for the path from rack to final heat rejection and a meter schedule before comparing bids. One annual figure cannot answer three different questions: how much water enters the facility, how much of it is potable, and what the site will need on a hot day.

## Put the measurement points on the bid drawing

1. **At the facility boundary:** show the potable and non-potable supply points separately. If the module shares a campus water supply or cooling plant, show which flow is attributable to the data centre and how it will be measured or, where the applicable method allows, allocated. Do not silently use a whole-building meter.
2. **At the heat-rejection plant:** show tower or adiabatic make-up and any blowdown points so operators can diagnose what drives demand. These are plant checks; do not add the same water to the facility total a second time. Internal circulation is not a fresh input.
3. **On the electrical one-line:** identify the IT energy meter and compare it with the water meters over the same reporting interval. Keep facility energy as a separate quantity. Ask each bidder to use the same IT load profile, weather file and resilience assumptions, and show the electricity trade-off as well as water. Request peak design-day volume and peak make-up flow separately from annual water input.

For sites to which it applies, EU Delegated Regulation 2024/1364 distinguishes total and potable water inputs, gives measurement rules and uses IT energy as the WUE denominator. Check the reporting scope, methodology and WUE category before using the example below as anything more than a design comparison.

## Worked example: the rankings change with the question

Both bids assume **4,000 MWh of IT energy per year**. The following annual volumes are hypothetical and already use the same facility boundary:

| Bid | Total input | Potable input | Total WUE | Potable intensity for design comparison |
| --- | ---: | ---: | ---: | ---: |
| A | 3,600 m³ | 1,200 m³ | 0.90 L/kWh | 0.30 L/kWh |
| B | 2,400 m³ | 2,400 m³ | 0.60 L/kWh | 0.60 L/kWh |

One m³/MWh equals one L/kWh. Bid B has the lower total WUE, but Bid A uses half as much potable water annually because 2,400 m³ comes from a non-potable source. The last column is an added design comparison, not a second EU WUE indicator. Before choosing A on that basis, verify summer availability and quality of the non-potable supply, operating restrictions, and the peak demand on the potable connection during fallback. Before choosing B, test the annual and peak electricity assumptions. The example proves neither a cooling technology's efficiency nor a site water entitlement.

## Handover check

Make the controls contractor show each meter tag, unit, multiplier and timestamp in a sample export. Reconcile supply and plant readings over a common period, and explain differences before sign-off. Keep the boundary drawing and the method for dealing with missing readings with the operating records, so a future expansion does not quietly change what the numbers mean.

## Primary references

- [Commission Delegated Regulation (EU) 2024/1364](https://eur-lex.europa.eu/eli/reg_del/2024/1364/oj), Annex II for measurement points, total and potable water input, and IT energy; Annex III for WUE.
- [U.S. Department of Energy FEMP, Cooling Water Efficiency Opportunities for Federal Data Centers](https://www.energy.gov/cmei/femp/cooling-water-efficiency-opportunities-federal-data-centers), on cooling-tower make-up, blowdown and operational water efficiency.
