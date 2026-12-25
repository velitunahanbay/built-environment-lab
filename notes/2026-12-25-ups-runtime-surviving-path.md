# Data Centre UPS Procurement: Compare Runtime on the Surviving Power Path

25 December 2026

**Decision:** A redundant uninterruptible power supply (UPS) design must be evaluated for both its output capacity and battery autonomy after the agreed loss of a power path. A quotation showing long runtime at the normal shared load is insufficient. Ask for the guaranteed autonomy at the actual post-failure load and battery replacement threshold before deciding between bids.

## Freeze the operating cases before sizing

1. **Define protected load.** Record the design-phase and mature critical load at the UPS output, in kW and kVA, including any essential ancillary equipment actually supplied by the UPS. Allow for credible growth, load steps and the applicable power factor. Do not multiply the entire facility load by a generic resilience factor or omit ancillary loads that really depend on battery support.
2. **Map redundancy.** Identify each independent path, UPS module and available battery string for the specified outage and maintenance cases. Check the surviving path against its rated output and runtime independently. Whether load transfers successfully depends on the actual distribution design and connected equipment; a 2N label alone does not prove it.
3. **Set the autonomy requirement.** Establish the required bridge to stable alternative supply, including the specified transfer and recovery sequence, or the time needed for safe shutdown where appropriate. Agree a justified margin and the conditions under which a second interruption must be supported. Record how essential cooling continues during the interval; electrical ride-through does not imply unlimited thermal ride-through.
4. **Specify lifecycle evidence.** Ask the supplier to calculate runtime for the exact battery chemistry, string configuration, discharge power, cut-off limits, temperature range and agreed end-of-life condition. Require recharge time and availability after an interruption, monitoring and replacement assumptions, and any restrictions on maintenance with a string unavailable. Do not treat an ampere-hour capacity percentage as the same percentage of minutes at a high discharge rate.

## Worked example: one power path has to take the load

Consider a small illustrative IT room with two 10 kW UPS paths, each normally carrying 4 kW. Assume the distribution is engineered to transfer the entire 8 kW critical load to the surviving path safely. The specified autonomy is 15 minutes after the loss of either path. Actual data-centre sizing requires the relevant design and manufacturer evidence; this is not a proposed installation.

Schneider Electric's March 2026 Easy UPS 3S Pro runtime guide, Table 1 for model E3SP10KHB with standard E3SBT4 battery modules at 25 °C, gives the following estimates:

| Case | Load on assessed UPS | Published estimate with one string | Comparison with 15-minute target |
| --- | ---: | ---: | --- |
| Normal shared load | 4 kW | 27.5 min | Above target, but wrong acceptance case |
| Surviving path | 8 kW | 11 min | Below target |
| Surviving path, alternative two-string configuration | 8 kW | 28 min | Above target at stated reference conditions only |

The 10 kW nominal output rating exceeds the 8 kW surviving-path load, but that does not make the one-string configuration adequate. Doubling the load reduces the published runtime by more than half. The two-string estimate is a candidate for further evaluation, not proof of guaranteed autonomy at the end of battery life.

The theoretical energy delivered to the load for 8 kW × 15 minutes is 2 kWh. This is an output-energy floor, **not** a battery nameplate requirement. Conversion losses, high-rate discharge performance, voltage limits, aging, environmental conditions and unavailable battery capacity must be assessed by the supplier using the selected system's data.

## What to buy and verify

Include a tender matrix with one row per operating case and columns for surviving UPS kW/kVA, available strings, required autonomy, guaranteed autonomy at initial and replacement conditions, recharge interval, assumptions, exclusions and evidence references. Price batteries and replacement access, room and structural requirements, appropriate thermal management, required fire-safety provisions, maintenance and monitoring as well as the UPS itself.

Acceptance should follow the approved electrical design, manufacturer's procedure and site safety plan. Require the design calculations and witnessed evidence from qualified personnel; do not interrupt an operational data centre or initiate a battery discharge merely to check an unverified quotation. Maintain the same acceptance basis when changing load or battery configuration.

## Primary references

- Schneider Electric, [Easy UPS 3S Pro Battery Runtimes, March 2026](https://download.se.com/files?p_Doc_Ref=E3SPro_Runtimes_EN&p_enDocType=Specification+guide#page=1), Table 1 (pages 1–2). Model-specific estimates at 25 °C; obtain a current project-specific guarantee rather than extrapolating them.
- Eaton, [UPS sizing guide](https://www.eaton.com/us/en-us/products/backup-power-ups-surge-it-power-distribution/backup-power-ups/ups-sizing-guide.html). Distinguishes output rating from runtime and identifies growth and redundancy as separate sizing considerations.
- Eaton, [UPS and power management fundamentals handbook, page 19](https://www.eaton.com/content/dam/eaton/products/backup-power-ups-surge-it-power-distribution/backup-power-ups/eaton-ups-fundamentals-handbook-en-us-2025.pdf#page=19). Discusses battery end-of-useful-life capacity and the distinction between adding batteries and increasing UPS power rating.
- Schneider Electric, [Battery Technology for Data Centers: VRLA vs. Li-ion, White Paper 229, rev. 1](https://download.se.com/files?p_Doc_Ref=SPD_VAVR-A5AJXY_EN#page=10). Discusses constant-power discharge, temperature effects and differences between battery technologies.

These manufacturer documents explain the design variables and illustrate the numerical example; they are not a universal resilience specification. Use current local electrical, fire-safety and occupational-safety requirements and project-specific engineering approvals.
