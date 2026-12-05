# Carbon Passport — Architecture Gap Closure & Enhancement Brief

**Prepared for:** Dilli, Engineering Team  
**Prepared by:** Saurient AI Labs Private Limited  
**Baseline:** Carbon Passport high-level target design, 5 December 2026  
**Status:** Proposed engineering addendum — not a repository audit

## 1. Architecture decision

The high-level architecture is aligned with our product vision. Retain the existing design and extend its capabilities rather than rebuild the platform. Facility Intelligence must remain an integrated Carbon Passport module, not a separate product.

Preserve SaurEdge acquisition, configurable MQTT broker, tenant identity gateway, Collect & Validate, Accounting & PCF, Evidence & MRV, authorized versioned passport issuance, Facility Agent, Maintenance Desk, Mitigation Results, tenant graph platform, time-series storage and evidence object storage.

The following items are missing or not explicit in the diagram. They are proposed enhancements, not confirmed defects in the implementation. Dilli should map each item to existing code before creating new services.

## 2. Gap register and placement

| ID | Enhancement | Extend existing component | Priority |
|---|---|---|---|
| G01 | Industrial asset and device registry | Tenant graph platform | P0 |
| G02 | Secure hardware onboarding and telemetry reliability | SaurEdge / Collect & Validate | P0 |
| G03 | Signed telemetry and evidence provenance | SaurEdge / Evidence & MRV | P0 design; P1 hardware validation |
| G04 | Machine-level energy intelligence | Facility Agent | P0 |
| G05 | Condition monitoring and predictive maintenance | Facility Agent / Maintenance Desk | P1 |
| G06 | Production analytics and OEE | Facility Agent / Accounting & PCF | P1 |
| G07 | Daily operational and carbon reports | Facility Agent / Accounting & PCF | P1 |
| G08 | Protocol expansion and reusable device profiles | SaurEdge acquisition | P1/P2 |
| G09 | Regulatory methodology and reporting modules | Accounting & PCF / Evidence & MRV | P1/P2 |
| G10 | Supplier evidence and batch allocation | Accounting & PCF / Evidence & MRV | P1 |
| G11 | Storage and scaling strategy | Tenant graph / data stores | P0 design |
| G12 | Mitigation measurement and validation | Maintenance Desk / Mitigation Results | P1 |

P0 = foundation and pilot; P1 = operational product; P2 = expansion. Priorities are proposed and should be estimated by engineering.

## 3. Detailed engineering requirements

### G01 — Industrial asset and device registry

Extend the existing tenant graph model with Organization → Facility → Area → Production Line → Asset → Device → Measurement Point. Support motors, HVAC, compressors, conveyors, pumps, boilers and other equipment.

- Record asset ID, make/model, rated power, criticality, location, operating schedule, maintenance history and baseline.
- Maintain device serial number, firmware, calibration reference, protocol, register/tag mapping, units and effective dates.
- Support many-to-many asset/meter relationships where necessary; prevent overlapping energy totals from being counted twice.
- Provide asset detail, device onboarding and sensor mapping screens. Preserve tenant and facility authorization.
- Acceptance: register a facility with a main meter and three to five representative assets; trace every measurement to its registered source and applicable mapping version.

### G02 — Reliable industrial telemetry

Keep Instrutel as the initial pilot provider, with a configurable broker and hardware-independent ingestion adapter. Confirm whether direct MQTT/JSON to a Saurient-controlled broker is supported; do not assume it is already available.

- Device-level credentials, encrypted transport, credential rotation, network segmentation and read-only plant access.
- Define telemetry envelope: tenant_id, facility_id, asset_id, device_id, metric_id, event_time_utc, received_time_utc, value, unit, quality_flag, sequence_id, calibration_ref and source. Resolve tenant identity from authenticated device mapping, not untrusted payload claims.
- Support offline buffering, store-and-forward, replay, idempotency, timestamp validation, duplicate suppression, late/out-of-order events and missing-data alerts.
- Preserve raw messages and normalized readings. Decode cumulative meter readings into consumption windows, handling resets and rollovers.
- Pilot electrical interval: 10–60 seconds where hardware supports it; operational aggregates: 1–5 minutes. Tune per device and use case.
- Acceptance: disconnect and reconnect a gateway; recover buffered readings without duplicate accounting. Demonstrate stale-data alerts and rejection of unauthorized device messages.

### G03 — Hardware-signed telemetry and evidence integrity

Benchmark the source-level evidence approach discussed in the Calypsion IronTrust comparison. Add this to existing acquisition and Evidence & MRV, not as a new product.

- Evaluate device certificates, hardware-backed private keys/secure elements, signed payloads or signed batches, firmware identity and tamper indicators with Instrutel.
- Define canonical signed payload, key ID, timestamp, sequence, signature and verification status; retain original signed bytes and key history.
- Distinguish source-signed, gateway-signed and unsigned legacy measurements. A gateway signature cannot prove the original meter signed the data.
- Support key rotation/revocation, signature validation, replay checks and tamper-evident frozen evidence manifests.
- Record calibration and measurement uncertainty separately; cryptographic integrity does not establish accuracy or regulatory acceptance.
- Acceptance: verify authentic data, reject altered signed payloads, detect replays and expose provenance status to authorized verifiers. If pilot hardware cannot sign, document the limitation and do not market data as hardware-signed.

### G04 — Facility Agent internal capabilities

Retain one logical agent per facility, with shared tenant-scoped services and asset-specific context. Do not create a separate deployed AI model for every machine.

| Capability | Responsibility |
|---|---|
| Facility Master | Prioritize incidents, coordinate findings and summarize facility performance |
| Energy Intelligence | Monitor kWh, kW, current, voltage, power factor, demand, frequency, imbalance and harmonics where available |
| Asset Health | Assess operating/idle/stopped/unknown states and deviations from baseline |
| Predictive Maintenance | Combine available condition signals and maintenance history |
| Production Intelligence | Runtime, throughput, scrap and efficiency |
| Carbon Intelligence | Deterministic daily emissions and attribution |
| Maintenance Supervisor | Deduplicated incidents, assignment, escalation and closure |
| Passport Evidence | Assemble traceable evidence for existing review and issuance workflows |

Use rules and deterministic calculations as the foundation. AI explanations must cite authorized evidence, distinguish suspected causes from confirmed faults, and never override calculation results or human approvals.

### G05 — Machine condition and predictive maintenance

- Integrate compatible vibration, bearing temperature, RPM, pressure, flow, electrical imbalance and operating-hour signals as available.
- Use local high-rate vibration acquisition/feature extraction where needed; ordinary slow Modbus polling is not equivalent to vibration waveform capture.
- Start with configurable thresholds and comparable-condition baselines. Add validated predictive models only after collecting suitable labeled maintenance/failure data.
- Extend Maintenance Desk with severity, evidence, confidence, assigned owner, due date, work order, technician findings, parts replaced, downtime and closure approval.
- Acceptance: demonstrate an abnormal reading triggering one deduplicated incident, a technician inspection and an approved closure. Do not claim remaining useful life without validation.

### G06 — Production and OEE analytics

Add production runs, shifts, planned production time, actual runtime, ideal cycle time, total count, good count and scrap to existing production inputs.

- OEE = Availability × Performance × Quality, with explicit definitions and units.
- Availability = runtime / planned production time; Performance = ideal cycle time × total count / runtime; Quality = good count / total count.
- Flag missing denominators and implausible values instead of inventing metrics.
- Link energy and emissions intensity to actual production output, asset and batch. Support kWh/unit and kgCO2e/unit.
- Acceptance: reconcile one shift's production counts and runtime, calculate OEE from known inputs and show energy intensity against comparable output.

### G07 — Daily facility and machine reports

Extend existing dashboards and reporting with daily energy, demand, operating/idle hours, abnormal assets, downtime, open maintenance incidents, production quantity, energy intensity, measured versus estimated savings, Scope 1/2 emissions and available Scope 3 inputs.

Include data completeness, measurement quality, factor versions, facility timezone and reporting period. Provide authorized drill-down, export and scheduled delivery. Show unknown data as unknown, never as zero.

### G08 — Industrial protocol roadmap

| Phase | Protocol | Purpose |
|---|---|---|
| P0 | Modbus RTU, MQTT/JSON | Initial meter and gateway pilot |
| P0/P1 | Modbus TCP, HTTPS | Networked instruments and secure ingestion |
| P1/P2 | OPC UA, BACnet | Approved PLC/SCADA and HVAC interfaces |
| P2 | Siemens S7, EtherNet/IP, others | Customer-driven industrial expansion |

Implement reusable device profiles with register maps, scaling, units, polling and data-quality rules. Support controlled device discovery only on approved networks; no unapproved scanning or write/control actions. Confirm protocol licensing and gateway capabilities before commitment.

### G09 — Carbon compliance and methodology extensions

Retain deterministic CEL calculations and add versioned methodology profiles for GHG Scope 1/2/3, PCF/CCF, EU CBAM, India CCTS and Paris/NDC mitigation mapping where applicable. Include jurisdiction, sector, reporting period, boundaries, approved factors, allocation rules, applicable templates and review requirements.

- Electricity telemetry alone is not a complete product footprint. Include relevant fuel, process emissions, materials, suppliers and logistics inputs.
- Keep reporting frameworks distinct; do not assume one method satisfies every regulation.
- Validate current regulatory requirements and templates with qualified specialists before claiming compliance.
- Maintain factor and methodology versions and generate reproducible evidence exports.
- Climate finance evidence is an optional output; neither emissions reductions nor carbon passports automatically create carbon credits or funding eligibility.

### G10 — Supplier evidence and batch allocation

Extend existing accounting inputs with supplier declarations, supporting documents, purchased material quantities, production runs and product/batch links. Prefer direct metering where possible; otherwise use documented allocation based on runtime, output or another justified method.

Reconcile facility main meters against submeters; preserve measured, estimated and missing data classifications. Freeze exact input versions and allocation assumptions for review. Corrections to verified passports require controlled new versions or revocation, not silent overwrite.

### G11 — Long-term storage and scaling

Do not replace the current Graph API merely because the database layer may evolve. Evaluate the existing etcd-backed business model against production workload, transaction semantics, query patterns, backup/restore and tenant isolation.

| Component | Proposed responsibility |
|---|---|
| Graph API | Stable application contracts and entity relationships |
| etcd | Coordination, configuration and suitable metadata; existing business storage to be assessed |
| PostgreSQL or equivalent | Candidate durable transactional store for business records if evaluation warrants migration |
| Time-series database | Raw/validated telemetry, aggregates and processing progress |
| Object storage | Original evidence, signed payload archives, frozen manifests, reports |
| Redis (optional) | Cache and short-lived queues, not authoritative evidence |

Define retention, partitioning, indexing, recovery objectives and load tests before selecting or migrating storage. Keep high-frequency telemetry out of etcd/CRDs. Preserve generated APIs, SDKs, tenant policies and existing product workflows.

### G12 — Mitigation results and measured improvement

Extend existing Mitigation Results with baseline period, operating conditions, production normalization, action record, post-action period, comparison method and approval. Distinguish estimated opportunity from measured savings and verified outcomes.

Example: a motor increases from 100 to 125 kWh/day under comparable conditions. At illustrative ₹8/kWh and 0.70 kgCO2e/kWh, excess cost is ₹200/day and excess emissions are 17.5 kgCO2e/day. These are illustrative assumptions, not actual site tariffs or factors. Only report realized savings after measurement and normalization.

## 4. Proposed integrated workflow

```mermaid
flowchart TD
 A[Industrial assets and approved sensors] --> B[SaurEdge acquisition and device identity]
 B --> C[Configurable MQTT broker]
 C --> D[Collect and Validate: quality, provenance, replay]
 D --> E[Accounting and PCF: deterministic methods]
 D --> F[Facility Agent: energy, health, production]
 F --> G[Maintenance Desk: human approved action]
 G --> H[Mitigation Results: assessed improvements]
 I[Supplier, fuel and production inputs] --> E
 E --> J[Evidence and MRV: frozen versions]
 H --> J
 J --> K[Independent review and authorized issuance]
 K --> L[Carbon Passport: versioned record and public QR]
```

This is an extension of Dilli's existing design. The registry, tenant gateway and data stores support all applicable components. Operational alerts must not automatically change verified records or issue passports.

## 5. Joint Instrutel and Dilli demonstration

Request a live demonstration using actual hardware readings, not simulated JSON alone. Candidate products: eDGE, SWIFT IW_SF01, INS_SBC1600, INOS EA80/A80, INOS D1200 and Ecom-05_10 (availability and capabilities to be confirmed). Ask Instrutel to recommend the minimum compatible combination rather than procure all devices automatically.

- Connect a calibrated energy meter and representative analog/digital signals to a gateway using approved safe installation practices.
- Send actual telemetry directly to a Saurient-controlled endpoint if supported; otherwise demonstrate the configurable pilot broker and document dependencies.
- Onboard hardware into Carbon Passport and display asset-level data with timestamps and quality flags.
- Test connectivity loss, buffering/replay, duplicate handling and device authentication.
- Demonstrate a controlled anomaly, maintenance ticket, assessment and deterministic carbon calculation using an approved factor.
- Show raw-to-calculated evidence lineage, reviewer access, controlled versioned issuance and public QR verification using a clearly marked demo passport.
- Request BOM, device datasheets, register maps, sample payloads, firmware/security capabilities, OEM branding feasibility, quotations and support commitments. Confirm any signed-telemetry limitations.

Agree measurable acceptance thresholds (latency, completeness, accuracy, buffering duration and throughput) with Instrutel and the pilot customer before testing. No autonomous equipment control in the pilot.

## 6. Phased implementation and deliverables

| Phase | Deliverables | Exit gate |
|---|---|---|
| P0 — Foundation | Code gap audit; asset registry; real hardware ingestion; data quality; storage/security design; energy dashboard and daily carbon calculation | Live source-to-platform demo, tenant isolation and replay tests pass |
| P1 — Facility intelligence | Condition signals; agent capabilities; Maintenance Desk; mitigation assessment; production/OEE; signed telemetry prototype; batch evidence | Controlled incident-to-closure and traceable batch calculation demonstrated |
| P2 — Market expansion | Validated compliance modules; additional protocols; supplier workflows; advanced models where justified | Methodology review and end-to-end verification tests pass |

Defer 3D digital twins, factory simulation and RTLS unless customer demand justifies them. No fixed delivery dates are assumed; Dilli should provide estimates after the repository and hardware review.

## 7. Definition of done and response requested from Dilli

For each gap, provide: existing implementation status (available / partial / missing / not applicable), relevant repository paths, proposed extension, data/API changes, UI changes, hardware dependencies, security implications, tests, estimated effort, owner and phase. Identify blockers explicitly.

Deliver the updated architecture diagram, prioritized engineering backlog, device integration contract, storage decision record, test plan and pilot demonstration plan. Preserve existing functionality through regression testing, especially tenant isolation, deterministic calculations, reviewer permissions, frozen verified records, versioning and QR verification.

## 8. Product direction

**Monitor every machine. Optimize every facility. Account for every relevant emission.**

Our goal is a connected industrial carbon intelligence platform: Machine → Intelligence → Optimization → Carbon Evidence → Verification → Global Trade. The competitive benchmark informs enhancements but does not require cloning a competitor's full suite.

### Basis and limitations

- Dilli's high-level target design dated 5 December 2026 is the architectural baseline.
- The prior Facility Intelligence brief dated 2 December 2026 supplies the agent, telemetry and pilot requirements.
- The earlier Calypsion comparison informs proposed competitive enhancements; vendor claims are not independently validated here.
- No fresh codebase audit, hardware testing or regulatory verification has been performed for this addendum. Product choices, priorities and storage recommendations are proposals for engineering review, not confirmed implementation decisions.
