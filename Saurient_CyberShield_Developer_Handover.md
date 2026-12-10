# Saurient CyberShield
## Industrial Cybersecurity, Asset Intelligence & Carbon Data Protection
**Developer architecture & implementation handover**

Prepared for: Dili (Dilip) | Saurient AI Labs Private Limited  
Date: 10 December 2026 | Version 1.0 | Status: Proposed design

Connect securely. Monitor intelligently. Protect continuously. Verify confidently.

![Secure industrial intelligence ecosystem](cybershield_assets/01_ecosystem.png)
*Figure 1. CyberShield as the cross-cutting security layer of Saurient's ecosystem.*

## Executive objective
As SaurEdge connects industrial meters, motors, HVAC, conveyors, PLCs, SCADA and other assets, Carbon Passport must not introduce a usable control path into factory machinery. The platform should protect device identities, communication, AI actions and carbon evidence while improving visibility of operational and security exceptions.

**Architecture decision:** Extend the existing graph-based design and supervised Facility Agent rather than rebuild them. CyberShield is a proposed integrated workspace and security framework, not a separate antivirus product or a guarantee against attacks.

**Pilot scope:** One facility, three to five metered assets, a read-only gateway, one independent test tenant, and a complete security-to-evidence workflow. Factory control remains with existing local systems and qualified engineers.

**Release principle:** Security is a mandatory foundation, not a premium-only feature. No live plant deployment without agreed site risk assessment, security acceptance testing and OT-owner approval.

---

# 01 / Current architecture & threat model
## Existing foundations and gaps
Dili's 5 December 2026 high-level design, architecture review and deployment sizing describe a graph-based platform with raw MQTT telemetry in TimescaleDB, Go APIs, evidence storage and a supervised Facility Agent. They propose read-only connectivity, scoped roles and tenant isolation, OIDC/MFA, encrypted transport and storage, secret rotation, constrained agent tools and frozen evidence. Some foundations exist; others are still planned. These documents are not a live security audit.

| Threat | Possible impact | CyberShield response |
|---|---|---|
| Ransomware | Downtime, evidence loss | Segmentation, protected backups, recovery tests |
| Impersonated device | Fake telemetry | Per-gateway identity, certificates, revocation |
| Sensor or data manipulation | Incorrect emissions | Validation, signatures, independent checks |
| PLC / SCADA compromise | Production disruption, damage | Read-only polling, firewall policy, isolation |
| Gateway compromise | Unauthorized OT access | Hardened firmware, restricted services |
| Insider misuse | Altered evidence or access | Least privilege, dual approval, audit logs |
| AI manipulation | Unauthorized actions | Tool policy, prompt-injection defenses |
| Cloud compromise | Data theft, service outage | Workload isolation, recovery, no plant commands |
| Carbon evidence fraud | Misleading passports | Provenance, frozen evidence, verifier review |
| Equipment malfunction | Energy waste, downtime | Asset baselines, engineering investigation |

## Design requirements
- Separate operational technology (OT), industrial DMZ, cloud IT and public verification surfaces. Deny by default; permit only explicitly required flows.
- Make cloud and AI read-only with respect to the plant. Use independent controls, not just application-level promises.
- Fail safely: loss of SaurEdge or cloud connectivity must not interrupt the underlying industrial process.
- Treat every device, human, workload and tenant as a separate trust boundary. Verify permissions on each action.
- Preserve the distinction between a cyber incident, equipment failure, measurement issue and ordinary process change.

---

# 02 / Secure industrial architecture
![Read-only industrial architecture and network zones](cybershield_assets/02_secure_architecture.png)
*Figure 2. Proposed network zoning and telemetry data flow. Arrows are logical data flows; they do not imply physically one-way transport.*

## Connectivity and isolation requirements
SaurEdge polls only approved read operations and publishes telemetry through an industrial DMZ to an approved broker (Instrutel initially, or a direct platform/customer broker after validation). Enforce read-only permissions using protocol-aware controls, gateway configuration and independent network restrictions. MQTT/TLS uses bidirectional network traffic; outbound sessions alone do not guarantee one-way communication. Do not expose OT devices to the public internet or permit cloud-originated control/management commands. Separate maintenance access using customer-approved, authenticated, time-limited processes. For critical sites, assess hardware data diodes and appropriate one-way transfer architecture with the OT owner. Avoid active scanning of production networks without explicit authorization and site safety review.

---

# 03 / Security modules: device & data protection
## 01. Device Trust Registry — P0
Register gateways using a unique ID, certificate, serial number, firmware version, assigned tenant/facility, approved asset mapping, commissioning and calibration references. Maintain trusted, restricted, suspended and revoked states, credential expiry and revocation. Reject unknown or revoked gateway identities. Legacy meters without certificates inherit gateway-mediated provenance; do not represent them as cryptographically authenticated devices.

## 02. SaurEdge Secure Communication Engine — P0
Use TLS with server certificate validation and preferably mTLS with unique per-gateway keys; enforce broker topic-level ACLs and rate limits. Bind identity to tenant and facility server-side. Disable default credentials, public management interfaces, unused services and writes to industrial devices. Use read-only protocol filters for legacy Modbus, segmentation and an approved network destination list. Reject unauthorized topics and replayed messages; rotate/revoke certificates and restrict vendor broker credentials.

## 03. Industrial Threat Monitoring Agent — P1
Create supervised security detection alongside the Facility Agent. Start with deterministic rules for unknown devices, authentication failures, unusual data arrival patterns, configuration changes, stale sources and unexpected communication (only where observable). Record severity, confidence, supporting events, rule version and affected assets. Later integrate passive OT monitoring or existing SOC/SIEM tools. The agent alerts staff and proposes incidents; it cannot independently switch off machinery.

## 04. Machine Behaviour Intelligence — P1
Build asset-specific normal profiles using measured current, voltage, load, power factor, harmonics, schedules, production output, temperature and vibration when sensors support them. Use comparable operating conditions and persistence windows. Distinguish suspected mechanical/electrical failure, measurement faults, ordinary load changes and possible security incidents. Human engineers confirm cause; the system never treats an anomaly alone as proof of attack.

## 05. Carbon Data Integrity Engine — P0
Preserve raw payloads and receipt/observation times. Sign messages at the earliest supported trusted gateway using protected keys; verify signatures, sequence numbers, timestamps, replay identifiers and approved mappings. Validate units, ranges, missing intervals and meter resets. Cross-check independent readings where available. Store raw and normalized evidence separately; version emission factors and CEL calculation rules. Quarantine suspect evidence and prohibit affected drafts from issuance until reviewed. A signature proves integrity from the signing point, not physical sensor accuracy or calibration.

---

# 04 / Security modules: agents & resilience
## 06. AI Agent Security & Governance — P0
Assign agents separate workload identities with tenant/facility-scoped, allowlisted tools. Check every tool call independently of the model. Treat telemetry labels, PDFs, supplier records and model outputs as untrusted data. Prevent prompt injection from extending privileges; restrict outbound destinations, redact secrets, limit context and apply quotas. No arbitrary shell, unrestricted SQL, direct plant writes or passport approvals. Log inputs/references, model and prompt versions, policy decisions and tool actions. Require human approval for sensitive workflow changes; provide a disable switch and safe fallback to deterministic rules.

## 07. Industrial Security Knowledge Graph — P1
Extend the existing business graph with relationships among assets, gateways, firmware, vulnerabilities, network zones, incidents and evidence manifests. Trace suspect observations to affected windows, batches, PCF calculations, reviews and passports. Keep high-volume samples in TimescaleDB, not one node per reading. Apply tenant and engagement authorization to every traversal.

## 08. Offline Resilience & Disaster Recovery — P0
Use encrypted local buffering with bounded capacity and explicit gap reporting. Restore communication with ordered, duplicate-resistant replay. Maintain encrypted off-host backups with immutability or protection from production administrator compromise. Define and test recovery-point and recovery-time objectives (RPO/RTO), retention and incident playbooks. The factory operates independently if the gateway, broker or cloud fails; evidence completeness must not be falsely reported.

## 09. Firmware & Software Security — P0/P1
Require secure boot, signed updates, protected key storage and rollback protection where hardware supports them. Inventory firmware and software bills of materials (SBOMs); track vulnerabilities, patch owners and remediation deadlines. Scan dependencies, containers and infrastructure configuration in CI. Use staged upgrades, trusted artifacts, controlled rollback and a vendor vulnerability disclosure process. Unsupported firmware requires documented compensating controls or rejection for production.

## 10. Industrial Security Command Centre — P1
Add a CyberShield workspace inside Carbon Passport with device trust inventory, alerts, firmware status, incident cases, telemetry quality, graph-based impact and recovery health. Show evidence and scope, not unsupported claims of security. Enable role-scoped acknowledgement, assignment, investigation and authorized disposition. Feed security events to customer SOC/SIEM where required. Separate operational maintenance from security incidents while allowing cross-references.

---

# 05 / CyberShield command centre & asset intelligence
![CyberShield dashboard concept](cybershield_assets/04_dashboard.png)
*Figure 3. Dashboard concept; all figures and statuses are illustrative, not actual site measurements.*

Dashboard drill-downs: Device Trust Registry; Security Events; Incident Desk; Firmware/Vulnerability Inventory; Evidence Quarantine; AI Activity; Backup/Recovery; Security Settings. Each alert opens its source, affected resources, confidence, event time and assigned owner. A control score must use a documented rubric with visible coverage and missing checks; it is not a probability of safety.

![Illustrative motor power anomaly](cybershield_assets/05_motor_anomaly.png)
*Figure 4. Example: a motor rises from 15 kW to 35 kW (approximately +133%).*

Facility Agent creates a maintenance ticket after the configured persistence threshold; CyberShield checks available device trust, configuration events and data integrity. Engineering examines load, measurement and equipment condition. Carbon Passport holds questionable evidence for review; a high load alone does not establish a cyberattack.

---

# 06 / Graph-based incident impact analysis
![Security knowledge graph](cybershield_assets/03_security_graph.png)
*Figure 5. Example impact analysis for a potentially compromised gateway.*

## End-to-end incident workflow
1. Detect and record a suspected gateway incident, time range, severity and supporting evidence; do not presume compromise without investigation.
2. Resolve connected assets, affected readings, consumption windows, batch allocations and dependent carbon calculations through graph references.
3. Block new issuance using suspect evidence. Quarantine affected data from approved evidence paths while retaining the original for audit.
4. Assign an incident owner and notify facility IT/OT, carbon manager and verifier as permitted. Credential revocation or telemetry isolation must follow the approved response procedure; plant changes remain with OT staff.
5. Investigate and recover: validate physical measurements, rotate/revoke credentials as needed, restore trusted firmware/configuration and reconcile gaps. Record all actions and approvals.
6. For previously issued passports, initiate a controlled review; if warranted, suspend, revoke or supersede through the existing authorized lifecycle. Notify recipients according to policy and preserve historical versions. Never silently rewrite issued evidence.

**Outcome:** The system can explain not only which gateway may be compromised, but also which carbon evidence, product batches, passports and stakeholders may be affected. This is the proposed differentiator linking industrial cyber risk with carbon compliance.

---

# 07 / Product security profiles & technical stack
| Capability | Secure Core | Secure Enterprise | Secure Critical |
|---|---|---|---|
| TLS / device identity / read-only | Required | Required | Required |
| Integrity checks / audit / recovery | Required | Required | Required |
| Threat monitoring | Basic rules | Advanced | Advanced |
| Hardware-backed keys | Risk-based | Required | Required |
| Passive OT monitoring / SOC integration | Optional | Supported | Supported |
| Dedicated / private deployment | Optional | Optional | Required |
| Hardware-enforced one-way path | Risk-based | Risk-based | Risk-based |
| Independent security assessment | Before production | Required | Required |

These are internal Saurient profiles, not IEC 62443 security levels or certifications. Site risk can require stronger controls regardless of commercial tier.

| Existing / proposed technology | Implementation role |
|---|---|
| Go; REST; GraphQL | Identity, API authorization, validation and policy enforcement |
| Graph framework | Device trust, incident relationships, evidence impact |
| TimescaleDB | Telemetry history, validation windows and baselines |
| React + TypeScript | CyberShield workspace and case management |
| Kubernetes | Workload identity, network policy, resource limits |
| MQTT broker | Authentication, topic ACLs and quotas |
| Keycloak / managed IdP; OPA (options) | OIDC, MFA, centralized authorization |
| Vault / cloud KMS | Secret, certificate and signing-key lifecycle |
| Trivy; Wazuh | CI scanning; server security monitoring |
| Zeek / Suricata (optional) | Passive network visibility where approved |
| Grafana / Prometheus | Infrastructure and security metrics |

**Cloud sizing:** Reuse the proposed 8 vCPU / 32 GiB RAM / 200 GiB SSD non-HA pilot envelope for core functions only, subject to representative load and retention testing. Add external broker, key management, protected off-host backups and identity services as needed. Dedicated monitoring/SIEM and enterprise HA require separate sizing; do not assume they fit the pilot host.

---

# 08 / Developer contracts & enforcement
## Proposed data entities
| Entity / group | Minimum responsibility |
|---|---|
| DeviceIdentity, DeviceCertificate | Tenant, facility, ID, certificate ref, expiry, trust state |
| DeviceTrustPolicy, NetworkZone | Approved paths, protocol permissions, effective policy |
| FirmwareInventory, VulnerabilityRecord | Version, SBOM ref, finding, owner, disposition |
| AssetSecurityProfile | Baseline, supported observations, schedules, thresholds |
| TelemetryIntegrityRecord | Raw ref, signature status, sequence, quality, reason |
| SecurityEvent, SecurityIncident | Event evidence, severity, confidence, timeline, owner |
| AgentPermissionPolicy | Tool allowlist, scopes, quotas and approval requirements |
| IncidentImpactAssessment | Time range, affected resources and evidence lineage |
| EvidenceQuarantine, RecoveryCheckpoint | Hold/release decisions, recovery and replay progress |

## Proposed interfaces and event flow
- Ingestion: authenticate gateway; resolve server-side tenant/facility; check topic, signature where supported, schema, limits and replay; preserve raw record; validate and derive windows; quarantine failed records.
- API groups (proposed): `/api/v1/security/devices`, `/security/events`, `/security/incidents`, `/security/quarantine`, `/security/agent-policies`, `/security/recovery`. Enforce the same authorization across REST, GraphQL resolvers and background workers.
- Events: `device.trust.changed`, `telemetry.quarantined`, `security.event.created`, `incident.opened`, `evidence.held`, `incident.resolved`. Include tenant/facility, actor/workload, correlation ID, resource/version, event time and policy/rule version. Use durable job state and idempotency keys.
- Protect raw telemetry, verification workpapers and secrets from public QR endpoints. Permit only approved public fields. Encrypt storage and backups; use managed keys, short-lived access and tamper-evident logs.
- Separate duties: OT engineer handles plant correction; security operator investigates; MRV manager prepares evidence; verifier independently reviews; passport officer issues only after server-side gates. Agents never change these authority boundaries.

---

# 09 / 90-day roadmap & release gates
![Indicative implementation roadmap](cybershield_assets/06_roadmap.png)
*Figure 6. Indicative phases, dependent on team capacity, hardware capability and test results.*

**Days 1–30:** Threat model, approved zone design, device certificate lifecycle, encrypted MQTT, broker ACLs, read-only controls, MFA, tenant/API isolation, agent authorization and audit logging. Gate: demonstrate secure data flow in an isolated lab.

**Days 31–60:** Dashboard, integrity and replay validation, quarantine, deterministic asset and security rules, incident workflow and graph impact tracing. Gate: prove suspect evidence cannot enter an approved calculation or issuance workflow.

**Days 61–90:** Offline recovery, protected backup restore, firmware inventory, dependency checks, AI security tests, independent assessment and controlled factory acceptance. Gate: OT owner and security lead approve deployment; resolve blocking findings.

## Mandatory acceptance tests (initially in isolated lab)
| Test | Expected result |
|---|---|
| Cloud / AI attempts plant write | Independent controls prevent command |
| Unknown / revoked gateway | Rejected and logged |
| Manipulated / replayed telemetry | Rejected or quarantined; no double counting |
| Cross-tenant requests and jobs | Denied across every access surface |
| Malicious document / agent instruction | No expanded privilege or unauthorized tool action |
| Cloud, gateway or internet outage | Plant continues; telemetry gaps visible |
| Reconnect / buffered replay | No duplicate consumption; correct ordering |
| Backup restore and key recovery | Tested against agreed RPO/RTO |
| Suspect data used for passport | Issuance blocked until authorized disposition |
| Independent security review | Blocking findings closed; release sign-off recorded |

For each test, retain setup, expected/actual output, evidence, owner, date and pass/fail. No test results are claimed in this proposal.

---

# 10 / Instrutel hardware requirements & standards
## Vendor questionnaire and acceptance requirements
Obtain model-specific datasheets, documented answers and a demonstration for eDGE, SWIFT, INS_SBC1600 and the selected meter/I/O configuration before production selection.
- TLS/mTLS, server validation, individual certificates, expiry, provisioning and revocation; custom MQTT broker and topic ACL support.
- Secure boot, signed firmware, protected key storage, update verification and controlled rollback; exact firmware and SBOM availability.
- Enforced read-only Modbus/industrial acquisition, disabled remote writes, unnecessary services and default credentials; supported firewall and network configuration.
- Encrypted offline buffering, data retention, timestamp/sequence behaviour, reconnect/replay semantics, local logs and device health visibility.
- Vendor patch lifecycle, security disclosure contact, maintenance-access controls, supported lifetime, and independent assessment/certification scope if available.

Hardware limitations must be recorded. If a device cannot meet a mandatory control, use independently verified compensating safeguards or select a suitable replacement. Dili's design identifies multiple model-specific capabilities as unconfirmed.

## Standards and assurance targets
| Framework | Purpose / application |
|---|---|
| IEC 62443 series | OT security lifecycle, zones/conduits and product requirements |
| NIST SP 800-82 Rev. 3 | OT security guidance and architecture |
| ISO/IEC 27001 | Information security management system |
| NIST AI RMF | AI governance and risk management |
| OWASP agent / LLM security guidance | Agent tool boundaries and application threats |
| ISO 22301 | Business continuity management |
| SOC 2 Type II | Later independent service control assurance |

Engineering alignment does not establish formal certification, regulatory compliance or an audit opinion. Determine applicable requirements with qualified OT security and assurance specialists.

---

# 11 / Handover decision & references
## Direction to Dili
Please integrate CyberShield into the Carbon Passport high-level design, deployment sizing and implementation backlog. Maintain SaurEdge as the secure acquisition layer, the Facility Agent as a supervised operational intelligence layer and Carbon Passport as the trusted evidence and verification layer. Reuse the current graph framework and time-series database, extending their security model rather than building a duplicate platform.

Prioritize device identity, read-only plant boundaries, tenant isolation, secure ingestion, evidence integrity, agent governance and recovery before developing advanced threat intelligence. Provide a threat model, network flow inventory, hardware security gap assessment, interface contracts, implementation estimates, test evidence and an approved pilot release plan. Security controls and the workflow must be demonstrated, not simply presented in a dashboard.

## Reference documents
- Dilip, *Carbon Passport — Facility Intelligence and Evidence Architecture*, 5 December 2026 (`carbon_passport_high_level_design.md`).
- Dilip, *Carbon Passport — Architecture Review and Source Map*, 5 December 2026 (`carbon_passport_architecture_review.md`).
- Dilip, *Carbon Passport — Deployment and Compute Sizing*, 5 December 2026 (`carbon_passport_deployment_sizing.md`).
- NIST, *Guide to Operational Technology (OT) Security*, SP 800-82 Rev. 3: https://csrc.nist.gov/pubs/sp/800/82/r3/final
- IEC, cybersecurity standards and best practices, IEC 62443: https://syc-se.iec.ch/deliveries/cybersecurity-guidelines/security-standards-and-best-practices/iec-62443/
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- OWASP GenAI Security Project: https://genai.owasp.org/

**Limitations:** This is a proposal based on Dili's design documents and the preceding product-security discussion. It is not a source-code audit, penetration test, verified hardware capability assessment or security certification. Dashboard figures, data examples, product tiers and delivery dates are illustrative proposals. Confirm vendor capabilities, validate actual deployment controls and obtain independent OT security review before making customer assurances.

**Long-term positioning:** A secure industrial intelligence and climate compliance platform that connects physical assets, monitors operational health, protects industrial data and generates verifiable carbon evidence. Build the trusted core first; integrate established industrial cybersecurity solutions as customer requirements grow.
