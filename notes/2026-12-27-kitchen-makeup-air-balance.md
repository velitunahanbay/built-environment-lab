# Restaurant Fit-Out: Close the Makeup-Air Balance Before Ordering the Hood

*27 December 2026 · Tender and commissioning field note*

A new kitchen extract canopy can be correctly selected for the cooking equipment and still cause an uncomfortable restaurant if nobody owns the replacement air. The tender should identify how air enters the building, moves between the dining room and kitchen, and leaves through the extract systems. A recirculating air conditioner does not supply replacement outdoor air.

This is a separate coordination check from the [extract cleaning-access note](2026-12-11-kitchen-extract-cleaning-access.md). HSE's catering ventilation guidance addresses clean replacement air and combustion safety; the US Department of Energy's kitchen ventilation guidance also addresses the interaction between the hood, makeup air and dining-space ventilation. Use the guidance as engineering context, not a substitute for the applicable local requirements.

## Draw two air-balance boundaries

- **Kitchen:** map the dedicated makeup-air supply, any general supply and extract, the canopy extract and transfer from adjoining clean spaces. Verify the origin and available volume of the transfer air; a door opening is not a scheduled airflow.
- **Entire restaurant:** account for outdoor supply, all external exhausts (including toilets and kitchen), returns and intended pressure relationships. Do not count dining-to-kitchen transfer as a second outdoor-air intake. Confirm the landlord's plant hours and allocation against the actual kitchen trading hours.
- **Interfaces:** agree responsibility for external intake and discharge routes, duct space, filtration, heating/cooling and electrical capacity, controls, noise, and any fire or smoke requirements at partitions. Confirm that a proposed transfer route is compatible with the fire and acoustic design.
- **Cooking schedule:** have the food-service and mechanical designers agree the appliance list and concurrent operation. Capture, containment and safe operation take precedence over airflow or energy-cost reductions.

## Worked tender screen

Assume a restaurant refurbishment has the following kitchen-side design flows for a single proposed full-cooking mode. The values are illustrative, not prescribed design rates; treat the air densities as equivalent for this first-pass volumetric check.

| Flow | m³/h |
| --- | ---: |
| Canopy exhaust | 3,000 |
| Separate kitchen general exhaust | 300 |
| Proposed dedicated outdoor makeup air | 2,200 |
| Available, approved clean transfer from dining area | 600 |
| Total scheduled exhaust | 3,300 |
| Total scheduled replacement | 2,800 |
| **Unresolved replacement-air balance** | **500** |

The proposed schedules leave 500 m³/h of air without a defined source (about 139 L/s). At steady state the air will have to come from somewhere, or the assumed fan flows will not be delivered. Uncontrolled ingress is not evidence of a satisfactory design. Commissioning may reveal unexpected door forces, draughts, crossflows that disrupt the canopy or adverse effects on adjacent tenants.

The residual is a coordination flag, not an instruction to add exactly 500 m³/h to a fan or to make the kitchen neutral in pressure. The mechanical designer must reconcile both boundaries, including intentional pressure differences, leakage, outdoor-air capacity, transfer-path resistance, hood capture and any combustion/flue constraints. Keep this scope unresolved in the bid until that review is complete.

### Put tempering cost on the same sheet

If the designer ultimately needs an additional 500 m³/h of outdoor air to be heated through 20 K during a winter operating condition, a simple sensible-heat screen is:

`Q = 1.2 kg/m³ × 500/3600 m³/s × 1.0 kJ/(kg·K) × 20 K ≈ 3.3 kW`

For ten hours at those conditions this is about 33 kWh of delivered heat. It is not 33 kWh of purchased electricity: heat recovery, heater efficiency or heat-pump performance, humidity, fan power, schedules and weather alter the energy and cost calculation. Conversely, routing the replacement through existing dining-room HVAC does not make it free. Identify which system provides the outdoor air and who pays for any additional conditioning capacity.

## What to buy and what to prove

Ask bidders to return a coordinated airflow schedule at the named operating modes, not just hood and fan data sheets. Include intake/filter access, air tempering, transfer provisions, control integration, commissioning and a clearly owned allowance for unverified existing-system capacity. If demand-controlled kitchen ventilation is proposed, have the designer document permitted minimum flow and the coordinated supply/extract controls; do not assume an arbitrary percentage reduction.

Before occupation, require the responsible mechanical team to verify terminal and extract flows, actual outdoor-air supply, intended pressure relationships and hood capture under representative duty with the finished doors, partitions and neighbouring systems in their intended states. Include low-duty and full-duty modes and approved safe-control sequences as applicable. Where gas or solid-fuel equipment is present, the competent specialists must verify the associated air supply, combustion safety and required protections. Record results, corrective actions and operating/maintenance instructions. No calculation in this note is a commissioning certificate or permission to operate equipment.

## Primary references

- [HSE, CAIS10: Ventilation in catering kitchens](https://www.hse.gov.uk/pubns/cais10.pdf), replacement air, canopy performance, combustion considerations and commissioning records (UK guidance).
- [US Department of Energy, Guidance on Demand-Controlled Kitchen Ventilation (2015), makeup air and air balance](https://betterbuildingssolutioncenter.energy.gov/sites/default/files/attachments/Guidance-on-Demand-Controlled-Kitchen-Ventilation.pdf#page=5), Figure 1 and the adjacent explanation of flow between spaces.
- [US Department of Energy, Kitchen Equipment & Design](https://www.energy.gov/cmei/buildings/zeb-technologies-kitchen-equipment-design), coordination of cooking layout, hood, extract and makeup-air design.
