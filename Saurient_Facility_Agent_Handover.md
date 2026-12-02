# Saurient Facility Agent Developer Handover

**Prepared for Dilli — 2 December 2026**  
Proposed implementation for Saurient Carbon Passport

## Product decision

Build one supervised agent per facility. It should monitor connected motors, HVAC units, conveyors and electrical feeders, explain exceptions, route corrective work to the Maintenance Desk, and preserve the evidence used in carbon calculations. Use one shared service with facility-specific configuration and reusable rules per asset type. An asset does not need its own AI model.

The first release should prove a complete loop: **observe → detect → assign → correct → assess → prepare evidence → review → issue a demo passport**. The existing roadmap covers telemetry, carbon calculations and verification; the proposed addition is the operational loop between them. Confirm what is already implemented before estimating work.

## Competitive benchmarks

| Reference | Published capability | Decision for Saurient |
|---|---|---|
| [Zero Carbon One](https://zerocarbon.one/services/esg-reporting) | Agentic ESG reporting, Scope 1–3 inputs and forecasting | Lead with an operational improvement the customer can measure. |
| [Newtral](https://newtral.io/product/collect-data) | Integrations, documents, supplier surveys, uploads and live feeds | Improve collection workflows and preserve links to original sources. |
| [Calypsion](https://calypsion.com/about.html) | Industrial gateways, operational diagnostics and carbon evidence | Closest overlap. Demonstrate maintenance follow-through and batch-level evidence in one workflow. |
| [CBAM-UK](https://www.cbam.uk.com/) | Consultancy covering CBAM, LCA, EPD and verification support | Enable consultant and verifier collaboration and evidence export. |

These are vendor descriptions, not independently tested capabilities. Newtral also markets frozen [audit snapshots](https://newtral.io/product/audit), and Calypsion markets [hardware-sealed MRV](https://calypsion.com/irontrust.html). Treat evidence provenance as a requirement and avoid claiming it as exclusive. CBAM-UK is a consultancy; use official requirements for regulatory mappings.

## Architecture and ownership

**Data path:** Meter or approved PLC/BMS tag → SaurEdge or compatible gateway → Instrutel MQTT broker → Carbon Passport subscriber → validated telemetry → facility rules → Maintenance Desk and evidence records. The frontend reads Carbon Passport APIs.

- **Instrutel:** Confirm secure subscriber access, topics, test credentials, sample payloads, measurement definitions, units, cadence, QoS and offline replay. Confirm which assets can actually be observed.
- **Dilli:** Build or extend the subscriber, device registry, validation, event replay handling, facility rules, ticketing and evidence links. Reuse Instrutel’s broker when access is provisioned. Keep the broker interface configurable.
- **Facility engineer:** Approve asset mappings and schedules, investigate alerts, record actions and validate operating context. The facility agent can propose tickets; people own and approve corrective actions.
- **Verifier:** Review the applicable method, evidence and findings; approve only what the assessment supports. Issuance remains a separate authorised workflow.

## Data model and quality

Model **organisation → facility → line or area → asset → meter/tag**. Record meter coverage, shared feeders, parent/submeter relationships, schedules, expected reading cadence and the baseline version. Map external topics and device IDs through the registered source, with tenant isolation.

Store the raw payload reference, stable event identity, measurement time, received time, metric, value, unit, quality and mapping version. Deduplicate replay, flag stale readings and avoid treating missing values as zero. Preserve source timestamps on late arrival. Handle counter resets explicitly. Keep high-volume readings in telemetry storage; use the graph for relationships and evidence references.

Main-incomer readings describe the circuits covered. Asset-level attribution requires suitable submeters or approved tags; clearly label any allocation or inference. Power anomalies alone do not establish equipment failure. Where relevant, use operating state, speed, temperature or vibration data before making diagnostic claims.

## Facility Agent and Maintenance Desk

| Asset or source | First rule | Evidence and operator action |
|---|---|---|
| HVAC | Power remains above threshold outside the approved schedule | Attach the schedule and trend; confirm occupancy and any legitimate override. |
| Motor or pump | Sustained power deviation while in a comparable operating state | Compare load and runtime; ask the engineer to investigate. |
| Conveyor | Draws power while production reports no throughput | Confirm line status and idle policy before proposing a change. |
| Meter or feeder | Readings are stale or inconsistent with expected cadence | Open a data-quality issue; check connectivity or mapping. |

Use configurable thresholds, persistence windows and repeat-alert suppression. Use deterministic logic for calculations and AI to explain findings or draft summaries from the evidence. The PoC has read-only access to plant systems and no automatic machine control.

A ticket should capture the asset, rule and version, severity, observation window, reading references, proposed next action, assignee and due date. Track **Open → Acknowledged → In progress → Resolved → Reviewed**. Allow dismissal with a reason. Closure records the action and evidence; a separate assessment decides whether savings can be supported.

## From intervention to carbon evidence

For example, detect after-hours HVAC consumption, open a ticket, record the approved schedule correction and compare a suitable post-change period with a baseline. Account for operating hours, occupancy and weather where material. If periods are not comparable, show the result as inconclusive. Label forecast savings separately from assessed savings. Record period, coverage, assumptions and reviewer.

For a product assessment, take validated period consumption, apply a documented batch allocation, and compute emissions with versioned formulas and factors. Avoid counting both a parent meter and the same energy again through submeters. Preserve the trace from result to allocation, consumption and readings. Missing inputs remain visible. A maintenance saving is a separate result; it does not automatically reduce a product footprint or create a carbon credit.

Freeze the calculation inputs, factor versions, allocation rules and evidence references at submission. Late data may trigger a revision without changing the frozen record. Keep raw factory data permission-controlled; a public demo passport shows only the approved summary and clear demo labels.

## Pilot scope and delivery order

1. **Connect:** One facility, three assets with separate measurements or suitable tags, one broker connection. Record which readings are live or simulated.
2. **Act:** Deliver Facility Overview, Asset Registry, Agent Activity and Maintenance Desk. Prove one issue through assignment, corrective action and closure.
3. **Assess:** Add Mitigation Results and evidence links to the existing calculation and passport workflow. Demonstrate one electricity contribution for one batch, clearly bounded.
4. **Expand:** Add invoice extraction with human confirmation, supplier requests and multi-site benchmarking. Evaluate device signatures with Instrutel; signatures help establish provenance but do not establish calibration or completeness. Defer full SCADA, advanced predictive maintenance and credit issuance.

## Pilot acceptance tests

| Test | Pass condition |
|---|---|
| Live measurement | A known meter reading matches the dashboard value, unit, asset and observation time. |
| Disconnect and replay | Stale data is visible; replay preserves timestamps and does not double-count. |
| Facility and tenant boundaries | The correct operator sees the alert; another tenant cannot access it. |
| Rule and ticket | A sustained after-hours condition creates one evidence-linked ticket; an approved override or transient spike does not. |
| Corrective work | An engineer can assign, record and review the action; ticket closure does not mark savings as verified. |
| Savings assessment | Comparable periods produce a reproducible result; poor coverage is flagged or yields an inconclusive result. |
| Calculation trace | A reviewer can trace the batch result back to inputs, units, factors and allocation. Late data opens a revision without changing the frozen snapshot. |

**Pilot success:** Show a facility manager where energy was wasted, who corrected it, and what the evidence supports. Track data coverage, time to acknowledge, time to resolve, and assessed energy improvement without setting savings promises before the baseline is known.
