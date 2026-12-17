# Saurient Industrial Utility Intelligence

**Carbon Passport | Industry-specific telemetry and continuous digital MRV**  
Developer handover for Dilip (Dilli) • Saurient AI Labs Pvt. Ltd.  
17 December 2026 | Version 1.0 | Proposed architecture for review

## 1. Executive direction

Following the 16 December meeting, Instrutel has verbally agreed, as reported by Santhosh, to support private-labelled hardware under Saurient names such as SaurEdge. Their existing utility monitoring work includes solvent tanks, boilers, water inlet/outlet systems, motors, meters with RS485 interfaces and PLC-connected equipment. The commercial and technical terms are still to be confirmed in writing.

**Decision requested:** extend Carbon Passport into a configurable industrial utility intelligence platform, not a collection of industry-specific applications. Keep the existing graph runtime, Go APIs, React UI, MQTT ingestion, TimescaleDB, CEL rules, Facility Agent, Maintenance Desk and evidence workflow. Implement a reusable Industry Domain Engine that selects and configures utility, asset, telemetry, KPI and emission-mapping templates. The Facility Agent and much of the measurement interpretation remain planned capabilities, not proven production features.

| Product or capability | Responsibility |
|---|---|
| SaurEdge | Industrial connectivity and telemetry acquisition |
| Saurient Utility Intelligence | Industry-aware asset and utility monitoring |
| Saurient Facility Agent | Findings, maintenance workflow and savings assessment |
| Saurient CyberShield | Read-only OT integration, identity and security controls |
| Carbon Passport | Carbon accounting, PCF, evidence, review and passport issuance |

**Commercial proposition:** connect, monitor, optimise, decarbonise and verify. Sell measurable operational benefits first (energy, water, material loss, maintenance and cost), then support continuous carbon evidence. A utility reading alone does not establish a verified footprint, carbon credit or government compliance.

**MVP recommendation:** one authorised pharmaceutical or chemical facility in Hyderabad, using a boiler, a water system and an electrical meter or motor. Extend to solvent tanks only after the appropriate site safety and instrumentation review. Pilot access and hardware compatibility are not yet confirmed.

<!-- pagebreak -->
## 2. Industry Domain Engine

Onboarding sequence: organisation → facility → industry profile → utility selection → asset instances → device/tag mapping → commissioning → dashboard activation. Industry defaults are recommendations, not automatic proof of installed equipment. Facilities may enable additional utility systems or select a secondary industry profile. Reuse shared utility templates across industries.

| Industry profile | Suggested utility and asset templates | Example KPIs / opportunities |
|---|---|---|
| Pharmaceuticals | Solvent tanks, boilers, HVAC, purified water, chillers | Solvent reconciliation, steam efficiency, water balance |
| Chemicals | Tanks, reactors, pumps, boilers | Material balance, fuel intensity, abnormal losses |
| Steel and metals | Furnaces, motors, compressors, cooling | Energy per tonne, fuel intensity |
| Cement | Kilns, mills, conveyors, fans | Thermal efficiency, energy per tonne |
| Ceramics | Kilns, dryers, compressors, motors | Gas per unit, electricity intensity |
| Textiles | Boilers, dyeing, ETP, water | Steam and water per kg of fabric |
| Food and beverages | Refrigeration, boilers, pumps, cold stores | Energy per tonne, refrigeration efficiency |
| Commercial buildings | HVAC, lifts, DG, meters, pumps | Energy per m², water consumption |
| Data centres | UPS, cooling, power distribution | PUE, cooling intensity |
| Mining | Crushers, conveyors, pumps, diesel assets | Fuel and electricity per tonne |
| Automotive | Paint shop, compressors, pumps, assembly | Energy per vehicle, compressed air intensity |
| Power and energy | Turbines, boilers, auxiliaries, meters | Auxiliary load, heat rate where measurable |

### Template design principles

- Version industry, utility and asset templates separately; compose rather than duplicate templates. Allow tenant-specific overrides with approval, effective dates and traceability.
- Each asset recipe declares required and optional tags, metric units, sampling cadence, operating state, baseline method, KPI formula, thresholds and maintenance actions. Incomplete tags show “not available,” never zero.
- Define common metric IDs independently of the OEM or protocol. An industry profile selects dashboards and relevant rules, while the asset instance owns the actual mapping.
- Make templates configuration-driven; do not hardcode a separate frontend or backend per industry. Preserve historical calculation and template revisions.

<!-- pagebreak -->
## 3. Reusable utility monitoring catalogue

| Utility | Required / recommended telemetry (where instrumented) | Agent output and KPI |
|---|---|---|
| Solvent tanks | Level, temperature, inlet/outlet flow, inventory; pressure where applicable, density and recovery records | Inventory reconciliation, unexplained losses; engineer review |
| Boiler and steam | Fuel flow/total, steam flow/total, pressure, temperature; feedwater, flue gas, blowdown, run hours | Fuel per tonne of steam, efficiency trend; inspect losses |
| Water systems | Inlet/outlet total and flow, tank levels, recycled water, pump energy | Water balance, consumption per output, potential leakage |
| Motors and pumps | Power, current, voltage, run state/hours; load, temperature and vibration if available | Idle operation, sustained load deviation, energy per duty |
| Electrical meters | kWh, kW, kVA, voltage, current, PF, harmonics, demand, phase readings | Energy use, peak demand, power quality exceptions |
| Compressed air | Pressure, flow, compressor power, loaded/unloaded hours | kWh per standard m³, possible leakage |
| HVAC and cooling | Temperature, humidity, power, chilled water flow, supply/return temperatures | Cooling output, COP or kW/TR if supported, excess demand |
| DG sets | Fuel total/flow, run hours, electrical output | Fuel per kWh, combustion activity |

### Required inputs beyond telemetry

A usable KPI requires an appropriate denominator, operating state, measurement boundary and time window. For example, fuel intensity needs both fuel and steam quantities; motor load and mechanical health need appropriate load/sensor evidence; power alone cannot diagnose a specific mechanical failure. Water balance includes storage change, measured consumption, recycling boundaries and known discharges. Solvent reconciliation may require calibrated tank geometry, density, temperature correction and production/inventory records.

### Scope and safety boundaries

The platform is an advisory monitoring layer, not a safety instrumented system or replacement for SCADA/BMS. For solvent tanks with flammable materials, use site-approved hazardous-area instrumentation, barriers and installation methods where required. Never allow cloud AI to control PLCs, valves, boilers or motors in the MVP. Site engineers retain authority over maintenance and operational changes.

<!-- pagebreak -->
## 4. Target architecture and data flow

```mermaid
flowchart TD
  A[Boilers / Tanks / Water / Motors / Meters / HVAC] --> B[PLC / SCADA / Sensors / Remote I/O]
  B --> C[SaurEdge gateway: read-only + buffer]
  C -->|MQTT over TLS| D[Raw ingestion + validation + normalisation]
  D --> E[TimescaleDB: samples and windows]
  D --> F[Graph runtime: assets and mapping references]
  E --> G[Industry Domain Engine: recipes and KPIs]
  F --> G
  G --> H[Facility Agent + Maintenance Desk]
  G --> I[Carbon calculations + allocation]
  H --> J[Evidence + review]
  I --> J
  J --> K[Carbon Passport / reports]
  L[Object storage: raw archives + frozen manifests] --- J
```

**Acquisition:** reuse the existing Instrutel broker/subscriber during the pilot, subject to authorised credentials and supported secure transport; retain a configurable broker boundary for Saurient or customer-hosted options. Read PLC tags through approved connectors. RS485 is a physical interface; Modbus RTU is one possible protocol. Confirm actual protocols and firmware support. OPC UA, Ethernet/Modbus TCP, analog and digital inputs are optional based on equipment and approved integration.

**Persistence:** raw payloads, normalized samples, quality flags and consumption intervals belong in TimescaleDB/PostgreSQL. The graph owns tenant, facilities, equipment, mapping, rule and evidence references, not high-volume samples. Object storage retains raw archives, calibration files and frozen manifests. Link each data product to its tenant, facility, asset, source and revision.

**Processing:** durable ingestion → idempotent decoding → quality checks → unit normalization → consumption windows → KPI/rule evaluation → findings and carbon calculations. Preserve original deliveries even when invalid. Support replay and late arrivals without changing previously frozen reports.

<!-- pagebreak -->
## 5. Graph model and configuration

```mermaid
flowchart TD
  T[Organisation / tenant] --> F[Facility]
  P[Industry profile: versioned] --> F
  F --> U[Utility system / area]
  U --> A[Asset instance]
  X[Utility template + asset type] --> A
  A --> D[Device / gateway association]
  D --> M[Telemetry tag + mapping version]
  A --> R[Asset recipe + KPI definition]
  M --> W[Measurement / consumption window reference]
  W --> E[Emission source mapping / allocation]
  R --> N[Agent finding / maintenance ticket]
  E --> V[Calculation + frozen evidence]
  N --> V
```

| Proposed graph entity | Main responsibility |
|---|---|
| IndustryProfile, UtilityTemplate | Versioned domain and utility defaults |
| UtilitySystem, AssetType, AssetInstance | Facility hierarchy, equipment metadata and parent/submeter relationships |
| DeviceProfile, DeviceInstance | OEM/model, protocol, firmware, credential reference, serial and gateway mapping |
| TelemetryTag, MetricDefinition | Register/tag, canonical metric, unit, data type, scaling, counter semantics |
| AssetRecipe, KPIDefinition | Required inputs, applicable states, thresholds, CEL formula and window |
| EmissionSourceMapping | Accounting boundary, factor references, scope and allocation method |
| IndustryBenchmark, MitigationRecipe | Approved comparison references and recommended interventions |
| Existing workflow extensions | FacilityAgentConfig, AgentRun, RuleFinding, MaintenanceTicket, Intervention, BaselineVersion, MitigationAssessment, ConsumptionWindow, AllocationVersion, CalculationRun, EvidenceManifest, PassportVersion |

Use Dilli's generated graph model and shared APIs. Add explicit tenant ownership and versioned edges; templates may be published globally only when deliberately approved. Never assume a namespace alone provides tenant isolation. Keep graph model changes backward compatible with current facility and meter records.

<!-- pagebreak -->
## 6. Instrutel / SaurEdge telemetry contract

Example normalized observation (proposed, not Instrutel's native payload):

```json
{
  "schema_version": "1.0",
  "tenant_id": "PHARMA_001",
  "facility_id": "PLANT_001",
  "industry": "pharmaceutical",
  "utility_domain": "steam",
  "asset_type": "boiler",
  "asset_id": "BOILER_001",
  "gateway_id": "SAUREDGE_001",
  "device_id": "GAS_METER_001",
  "event_id": "EVT_10001",
  "protocol": "MODBUS_RTU",
  "metric": "natural_gas_flow",
  "value": 125.4,
  "unit": "Nm3/h",
  "observed_at": "2026-12-17T06:30:00Z",
  "received_at": "2026-12-17T06:30:02Z",
  "quality": "GOOD",
  "mapping_version": "1.0",
  "raw_message_ref": "RAW_10001"
}
```

### Device profile and ingestion rules

- Confirm OEM register maps, register type/address, byte and word order, scaling, offsets, units, counter vs instantaneous values, timestamp source, status bits and calibration. Gas standard conditions must be documented for Nm³.
- Derive tenant and facility from authenticated source configuration; reject conflicts with payload identity. Use stable source event IDs or documented deterministic deduplication; preserve raw receipts separately. Never invent a measurement timestamp if unavailable; flag receipt-time-only readings.
- Treat missing, stale, invalid, out-of-range and communications-failed values explicitly. Track duplicates, late data, counter resets/rollovers, gaps and coverage; do not silently fill unknowns with zero.
- Compute consumption from validated counter deltas or approved rate integration. Persist interval boundaries, source samples, mapping and algorithm versions. Aggregate by tenant/facility/asset/metric and time window.
- Use configurable cadence and offline buffering subject to gateway capability; pilot target: 60-second observations where appropriate, with configurable stale threshold. Not suitable for high-frequency vibration diagnosis.

<!-- pagebreak -->
## 7. User experience and dashboard design

Proposed navigation: **Facility Overview → Utility Intelligence → Asset Registry → Live Telemetry → Trends & KPIs → Agent Activity → Maintenance Desk → Mitigation Results → Carbon & MRV → Passport Registry.**

| Screen / component | Requirements |
|---|---|
| Industry onboarding | Choose industry profile, recommend utilities, configure actual asset counts and monitoring coverage |
| Device commissioning | Register gateway/PLC/device, map tags, inspect raw/normalized samples and approve mapping |
| Facility overview | Connected assets, telemetry freshness, utility consumption, findings, data coverage and carbon status |
| Utility detail | Asset filter, live readings, historical trends, operating state, baseline, KPI, data quality and findings |
| Agent Activity | Rule, severity, supporting window, evidence, assumptions, owner and acknowledgment |
| Maintenance Desk | Assign ticket, due date, corrective action, engineering approval, close or reopen |
| Mitigation Results | Compare approved periods, show resource and financial savings, assumptions and review status |
| Carbon/MRV | Scope mapping, emission factors, allocation, missing inputs, frozen evidence and verifier workflow |

### Illustrative pharmaceutical facility dashboard

| Overview metric | Demo value | Utility tabs |
|---|---|---|
| Connected assets | 28 | Overview / Boilers / Solvent Tanks |
| Electricity today | 2,480 kWh | Water / Electrical / Motors / HVAC |
| Water inlet today | 125 m³ | Filter by facility, asset and time |
| Open findings | 4 | Show stale/missing quality separately |

Example boiler view: fuel 125 Nm³/h; steam 1.8 t/h; pressure 8.2 bar; fuel intensity 69.4 Nm³/t. Example solvent view: level 72%, temperature 28.4 °C, inlet 2,400 L, outlet 1,850 L; require stock change before claiming loss. Example water view: inlet 125 m³, outlet 87 m³, recycled 24 m³, pump electricity 82 kWh. Example electrical view: 2,480 kWh, 312 kW, PF 0.91 and 415 V. Example motor view: 12/15 active, two idle, 68% load if measured, 420 kWh.

All values above are synthetic UI fixtures, not live readings or verified measurements. Never display simulated data as connected live telemetry.

<!-- pagebreak -->
## 8. Facility Agent, maintenance and mitigation

```mermaid
flowchart TD
  A[One supervised Facility Agent per facility] --> B[Boiler / Water / Solvent recipes]
  A --> C[Electrical / Motor / HVAC recipes]
  B --> D[Validate + evaluate KPIs and baselines]
  C --> D
  D --> E[Evidence-linked finding]
  E --> F[Maintenance Desk: assign + approve action]
  F --> G[Engineer performs corrective action]
  G --> H[Comparable before/after assessment]
  H --> I[Review + freeze evidence]
```

Keep one logical Facility Agent per facility. Utility “agents” initially represent reusable recipes and analytical functions, not separate AI models, processes or servers. Run deterministic rules against validated windows; use AI for explanations and proposed actions with source references. Use approved baselines, operating state and sustained deviations; suppress duplicate alerts and require human review.

| Example recipe | Evidence and recommended workflow |
|---|---|
| Boiler fuel intensity | Compare fuel per tonne of steam for comparable operating conditions. If above approved threshold, propose inspection for efficiency losses. |
| Water balance | Reconcile inlet/outlet and changes in storage; account for internal recycling. Investigate unexplained discrepancies. |
| Motor idle operation | Compare power/run state with approved production schedules; propose engineer inspection. |
| Electrical deviation | Compare demand or PF with site targets; avoid double counting main meter and submeters. |
| Stale source | Trigger data-quality finding when expected observations stop; distinguish source outage from equipment failure. |

Example finding: “Boiler 01 fuel intensity is 8% above its approved baseline for comparable steam output. Review combustion efficiency, insulation and steam losses.” Record the rule version, comparison window, supporting observations, confidence/limitations and suggested task. Do not diagnose causes from one metric alone.

After an engineer documents corrective action, assess normalized before/after performance, with operating hours, production output and relevant conditions controlled. Distinguish estimated, measured, assessed and reviewed savings; keep raw evidence and intervention history.

<!-- pagebreak -->
## 9. Carbon, cost and digital MRV integration

| Utility activity | Carbon accounting treatment (boundary dependent) |
|---|---|
| Boiler / DG fuel | Scope 1 combustion where directly owned or controlled |
| Purchased electricity | Scope 2; motor, HVAC and compressed air consumption allocate from electrical activity |
| Purchased steam or cooling | Scope 2 where applicable; avoid double counting generated steam |
| Water supply / treatment | Relevant indirect or direct activities, method-dependent; no automatic water-to-carbon conversion |
| Solvent losses / recovery | Substance-specific emissions if applicable; relevant material footprint and recovery accounting |
| Refrigerants | Applicable fugitive emissions based on documented substance and leakage activity |

Use approved, versioned factors and accounting boundaries. Identify main/submeter relationships and prevent duplicate aggregation. Link utility activity to product batches through production windows and justified allocation drivers; electricity telemetry alone is not a complete PCF. Missing inputs block final calculations rather than defaulting to zero. Freeze source windows, factor values, formula and allocation versions, calculation results and evidence manifests for review. Corrections create successors; independently reviewed or issued snapshots remain unchanged.

### Worked boiler savings example (illustrative)

| Assumption / result | Value |
|---|---:|
| Daily gas consumption | 1,000 Nm³/day |
| Assumed efficiency improvement | 8% |
| Annual operating days | 330 |
| Gas cost | INR 50/Nm³ |
| Illustrative emission factor | 2.0 kg CO₂e/Nm³ |
| Annual gas saving = 1,000 × 8% × 330 | 26,400 Nm³ |
| Annual gross fuel cost saving | INR 13,20,000 |
| Estimated emissions reduction | 52.8 tCO₂e |

These values are a sensitivity example, not a guaranteed return or an approved emission factor. Net savings must account for intervention costs. Validate site fuel basis, tariff, operating conditions and actual performance. Do not issue credits or claim regulatory acceptance automatically.

<!-- pagebreak -->
## 10. Private-label hardware and Instrutel handover

| Proposed Saurient brand | Product category / candidate mapping |
|---|---|
| SaurEdge | Industrial IoT gateway (evaluate eDGE / SWIFT IW_SF01 / Ecom-05_10) |
| SaurEdge Pro | Advanced PLC / industrial connectivity gateway; model to confirm |
| SaurLink AI | Analog input acquisition (evaluate INOS EA80 / A80); AI = analog input |
| SaurLink DI | Digital input acquisition (evaluate INOS D1200) |
| SaurCore 1600 | Industrial controller (candidate INS_SBC1600; reconcile SAUR-SBC1600 alias) |
| SaurMeter | Compatible multifunction electrical energy meter; OEM to confirm |
| SaurFlow / SaurTank / SaurSteam | Compatible flow / tank / steam monitoring solution bundles |
| Saurient CyberShield | Software/security capability, not a hardware model |

All names and OEM mappings are provisional. Confirm trademark availability, exact models, private-label terms, hardware certifications, firmware ownership, warranty, calibration, RMA and technical support before publication or procurement. Do not imply every sensor is manufactured by Instrutel.

### Technical meeting checklist with Instrutel

- Obtain actual hardware catalogue, protocol matrix, PLC brands, supported register maps and existing industry utility installations. Request boiler, tank and water monitoring reference architecture and anonymized sample data.
- Request actual MQTT topic/payload examples, observation timestamps, event IDs, status codes, sample cadence, scaling, units and meter totals. Confirm broker ownership, credentials, TLS, authentication and data access rights.
- Confirm serial number and firmware inventory, offline buffering, reconnection, remote configuration, signed firmware updates where supported, calibration accuracy and approved installation requirements.
- Agree read-only PLC access, site-approved network isolation, data retention, OEM support and security incident escalation. Confirm permissible use of vendor branding and data, private-label responsibilities and BOM/quotation.
- Conduct live demonstration: physical sensor or meter → gateway/PLC → authorised broker → Carbon Passport raw history → normalized reading → utility dashboard. Reconcile the displayed quantity against the source instrument.

<!-- pagebreak -->
## 11. Engineering work packages and proposed roadmap

| Phase | Work package | Indicative duration |
|---|---|---|
| 1 | Domain templates, graph extensions, asset onboarding, device/tag registry and version control | 2 weeks |
| 2 | Instrutel pilot feed, decoder profiles, durable ingestion, data quality, replay and normalized windows | 2 weeks |
| 3 | Boiler, water and electrical/motor dashboards, KPIs and trend API | 2 weeks |
| 4 | Facility Agent rules, maintenance loop, savings assessment, carbon mapping and evidence | 2 weeks |
| 5 | On-site pilot, calibration/commissioning, baseline, security tests and review | 4 weeks |

**Planning estimate: 12 weeks** assuming a suitable facility, agreed hardware, usable telemetry and adequate engineering capacity. Dilli should confirm dependencies and estimate against current code. The pilot is not a commitment to production rollout.

### Backend / frontend implementation backlog

- Go: extend existing services for template registry, asset onboarding, device mapping, normalized measurements, windows, KPI evaluation and agent findings; expose authenticated tenant-scoped REST/GraphQL interfaces. Proposed API resources: /industry-profiles, /utility-templates, /facilities/{id}/assets, /assets/{id}/tags, /telemetry/normalized, /utilities/{id}/kpis, /agent/findings and /maintenance/tickets. Align names with existing routes before implementation.
- TimescaleDB: separate raw receipt and normalized measurement records; tenant/facility/asset/metric/time indexes; approved retention and aggregate windows. Use durable processing checkpoints and reproducible calculation records. Protect archived evidence.
- CEL: validate required input presence, units and denominator before rule evaluation. Version formulas, thresholds and baselines. Do not substitute missing activity or zero output with default values.
- React: template-driven utility tabs, metric cards, status and quality badges, trends, commissioning mapping UI, findings, maintenance and carbon/MRV views. Maintain explicit demo/live distinction.
- Security: common authentication and object authorization for REST, GraphQL, jobs and agent tools. Address known tenant isolation and local authentication gaps before production. Encrypt secrets, use tenant-specific credentials and least privilege; log mapping edits and access; segment OT networks and restrict commands.

<!-- pagebreak -->
## 12. Pilot acceptance and validation

| Test / gate | Acceptance criterion |
|---|---|
| Domain onboarding | Pharma profile recommends utilities; engineer creates three real assets and enables only available tags. |
| Real acquisition | Each pilot asset sends authorized actual readings; timestamps, units and scaling reconciled against source. |
| Data integrity | Duplicate, late, malformed, stale and reset cases are tested; raw data retained; gaps visible, no invented zero values. |
| KPI accuracy | Boiler, water and electrical/motor outputs reconcile with source measurements and documented formulas within site-agreed tolerances. |
| Agent / maintenance | At least one valid rule finding becomes an engineer-reviewed task, with action and reassessment linked. Synthetic rule tests are marked as such. |
| Carbon accounting | One measured activity produces a reproducible carbon contribution; factor and allocation versions retained; no parent/submeter double count. |
| Isolation and security | Second test tenant cannot read or write other tenant assets, tags, readings or evidence; unauthorized PLC writes unavailable. |
| Evidence lifecycle | Review locks snapshot; correction produces a new version; exported evidence can reproduce reported result. |
| Pilot exit | Site engineer and Saurient sign off source mapping, measurement quality, limitations, operational value and backlog. |

### Pilot commissioning sequence

- Before installation: obtain site authorization, network approval, asset list, instrument certificates, data access and agreed measurement tolerances. Record the approved baseline and monitoring boundary.
- During commissioning: compare live values to source meters, test outage/reconnection and identify any missing tags. Approve the device mapping version before using its readings for calculations.
- During monitoring: record operating conditions, coverage, quality exceptions and engineer-reviewed findings. Use comparable windows to assess an intervention; if no real opportunity occurs, demonstrate the workflow with explicitly synthetic data.
- At exit: deliver the signed commissioning sheet, telemetry quality report, KPI reconciliation, one maintenance workflow record, one reproducible carbon evidence package and the prioritized expansion backlog.

<!-- pagebreak -->
## 13. Technical discussion and next steps

### Meeting decisions

1. Can we implement the Industry Domain Engine as extensions to the current graph and rulebook models? Which existing modules can be reused?
2. Which three assets have complete instrumentation and authorized pilot access? Who owns each mapping and commissioning sign-off?
3. What actual Instrutel MQTT payload and protocol details are missing? Agree a joint engineering demonstration and data contract.
4. Which P0 gaps from the architecture review must close before pilot and production? Confirm security, calculation and evidence gates.
5. Who owns template development, backend, frontend, gateway integration and site validation? Agree milestones and acceptance tests.

### Message to Dilli

Hi Dilli, following my meeting with Instrutel, I want to extend Carbon Passport from generic meter telemetry into industry-specific industrial utility intelligence. They are already working on solvent tanks, boilers, water monitoring, motors and PLC-connected equipment, and have agreed in principle to private-labelled hardware. Please retain our graph, TimescaleDB, CEL, Facility Agent and MRV foundation. Build a configurable Industry Domain Engine with reusable utility and asset templates, normalized telemetry, operational KPIs, maintenance and savings workflows, and governed carbon mapping. Let us coordinate with Instrutel's technical team and prove it in one facility with three utilities before expanding to other industries.

### Internal reference documents and status

- Dilip, *Saurient Carbon Passport — Facility Intelligence and Evidence Architecture*, `carbon_passport_high_level_design.md`, 5 December 2026 (proposed architecture).
- Dilip, `carbon_passport_architecture_review.md`, 5 December 2026 (implementation foundations and identified gaps).
- Santhosh's 16 December 2026 Instrutel meeting report and subsequent 17 December discussion (reported agreement and utility capabilities, not independently validated).

This handover proposes extensions and acceptance criteria, not a source-code audit or evidence of live implementation. Exact model capabilities, project timing and commercial terms remain subject to confirmation.
