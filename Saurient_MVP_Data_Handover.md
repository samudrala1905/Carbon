# Carbon Passport MVP Data Handover

**For Dilli and the pilot team**  
Implementation scope for Saurient Carbon Passport

## 1. What we are building and why

Replace mock totals with a real, traceable pilot: **one organisation, one facility, one product batch and one eligible electricity meter**. The operator should be able to explain where each number came from. A reviewer should be able to reproduce it. An incomplete screen should show the next action instead of displaying invented numbers.

The first proof is **meter reading → validated kWh → documented batch allocation → electricity emissions contribution → reviewable evidence**. This is a useful milestone even if a complete product carbon footprint (PCF) is not yet possible. Add actual fuel, material and other required activity records before publishing a complete result for the chosen boundary.

## 2. How the screens and records connect

1. **Facility and asset registry:** Organisation → facility → asset or production line → gateway/meter. Record which loads a meter covers, including parent/submeter relationships. A main meter cannot identify individual machines by itself.
2. **Telemetry:** An approved meter profile interprets raw messages and produces validated consumption intervals. The interval links back to the exact source readings and profile version.
3. **Carbon Accounting:** Summarises eligible facility activities for a reporting period. Electricity invoices can reconcile meter totals. Do not count the same electricity from both sources.
4. **Value Chain:** Links suppliers, material receipts, transport legs and evidence to the quantities actually consumed by the batch.
5. **PCF:** Joins the batch production window, output, allocated facility activities and material records. Each calculation line references its source, factor, rule and allocation decision.
6. **CBAM Readiness:** Reuses underlying evidence where relevant but evaluates a separate goods/installation methodology. Keep the PCF result and CBAM embedded emissions result separate.
7. **Review and issuance:** Freeze the inputs, factor versions, calculations and evidence references at submission. Later corrections create a new revision. Authorised review and issuance are separate actions. Public QR shows approved fields and status only.

The same meter evidence may support multiple views. Those views answer different questions: **facility accounting** reports emissions for a defined organisation/facility period; **PCF** attributes emissions to a defined product unit and life-cycle boundary; **CBAM** applies rules for a specific good and producing installation. See the [GHG Protocol Corporate Standard](https://ghgprotocol.org/corporate-standard) and [Product Life Cycle Standard](https://ghgprotocol.org/sites/default/files/standards/Product-Life-Cycle-Accounting-Reporting-Standard_041613.pdf).

## 3. Screen requirements and data collection

### Carbon Accounting — keep a facility-period view

**Why:** Let the facility team reconcile consumption and understand which activities drive reported emissions.

**Collect:** Organisation and facility IDs, reporting dates and boundary; electricity bills and meter intervals; purchased steam/heat/cooling where applicable; fuel type, quantity and unit from invoices or operation logs; process or refrigerant records when applicable; factor and evidence references. For purchased electricity, record the chosen accounting method and supporting evidence; do not apply contract-specific factors without backing records.

**Show:** Filter by facility and period. Activity rows with quantity, unit, source, method, factor, kg CO₂e and status. Display Scope 1 and 2 subtotals only with coverage and exclusions visible. Show any collected Scope 3 categories separately as partial coverage. Defer the full corporate inventory and multi-site comparisons.

### Data & Telemetry — keep raw and calculated views

**Why:** Raw deliveries establish what arrived. Validated intervals establish what can support a calculation.

**Collect:** Gateway and meter identifiers as strings, exact device model, register/profile version, counter type, unit, scaling, meter boundary, expected cadence, source timestamp if supplied and server receipt time. Agree a restart-safe event ID or sequence identifier and replay behaviour with Instrutel. Preserve raw payload references and timestamps; use UTC for comparisons and display the facility time zone alongside audit times.

**Show:** Meter registry, facility/asset mapping, last received/last measured, raw register, validated kWh and calculation eligibility with reasons. Never label receipt time as measurement time. If receipt time is allowed for a demo, label that basis and keep it distinct from audit-quality observation. Flag stale feeds, gaps, invalid units and resets; do not silently count duplicates or estimate missing intervals.

**First defect to resolve:** Raw MQTT delivery appeared for gateway **09001**, meter **0001**, but Register Product Batch reported no readings from a profiled meter for the period. Show selected facility, matched meter/profile, requested production window and time zone, timestamp basis, candidate count, accepted count and exclusion reasons. Check the mapping and overlap before treating this as an ingestion failure. Preserve the actual production window of a real batch.

### Value Chain — reduce to a material and supplier evidence table

**Why:** Electricity cannot explain upstream material emissions. A purchase total cannot tell us how much material this batch consumed.

**Collect:** BOM and actual material issues/consumption; supplier, origin/site where known, lot and receipt reference, batch quantity and unit; supplier-declared footprint, declared unit, boundary, period, method and verification status. Where transport is in scope, collect shipment reference, origin/destination, mode, weight and distance or suitable carrier evidence.

**Show:** One row per material/source or transport leg with quantity, evidence status, factor source and missing item. Keep supplier-specific and fallback data labelled. Record whether a supplier factor already includes freight to avoid counting it twice. Defer supplier portals, maps and downstream analytics.

### PCF Calculation — keep one batch and a traceable rulebook

**Why:** A buyer or reviewer must be able to reproduce the result for a product unit.

**Collect:** Product/batch ID, facility and line, actual start/end, time zone, good output quantity and unit, boundary and exclusions, activity inputs, approved allocation basis for shared utilities, versioned factors and calculation rules. For shared meters, keep the allocation numerator, denominator and justification. For direct metering, document which process the meter exclusively covers.

**Show:** Readiness checklist, activity/evidence links, line calculation, batch total and intensity per declared unit. Validate units, required inputs and positive output before running CEL rules. Absent inputs are missing, even if a rule engine could default them to zero. Allow draft partial contributions with a visible boundary and block a complete PCF claim while required inputs remain missing.

**Illustrative only:** Validated import register increases from 1,200 to 1,250 kWh, with no reset and adequate coverage: 50 kWh. An approved 40% allocation gives 20 kWh to the batch. At a synthetic 0.60 kg CO₂e/kWh this gives 12 kg CO₂e. For 100 kg of output, show 0.12 kg CO₂e/kg **from electricity only**. Never use this synthetic factor for the real pilot.

### CBAM Readiness — defer filing and cost estimates

**Why:** Help the exporter and importer identify missing evidence without implying regulatory acceptance.

**Collect:** Confirmed CN code, origin, producing installation and operator, route, reporting period, production quantity, shipment/import references where relevant, applicable methodology version, relevant direct and indirect emissions and precursor inputs as required. Keep actual and permitted default values distinct, with their source and applicability. Record verification evidence and status where applicable.

**Show:** Applicability unconfirmed/in scope/out of scope, missing evidence, calculation basis, verification state and a draft export to review. Do not mark compliant based on a sector label, PCF, or demo QR. The operator provides installation data, accredited verifiers review actual emissions where required, and the authorised declarant handles the declaration. See [European Commission CBAM verification](https://taxation-customs.ec.europa.eu/carbon-border-adjustment-mechanism/cbam-verification_en).

## 4. Shared records and ownership

- **Activity:** ID, organisation/facility, optional asset/batch/material reference, period, quantity, unit, source type, source evidence ID, data quality, approval state and revision.
- **Factor:** ID/version, applicable activity and geography, year or validity period, numerator/denominator units, method, source link and approval state.
- **Calculation:** Version, method/boundary, input and factor IDs, conversion, allocation, result unit, exclusions, completeness and evidence snapshot reference.
- **Facility engineer:** Supplies asset/meter map, production batch sheet, output, invoices/operating logs and allocation context.
- **Instrutel:** Supplies a redacted payload, register definitions, time semantics, cadence, identity and replay details.
- **Production/procurement:** Supply BOM, quantities consumed, supplier documents and logistics evidence.
- **Carbon/trade owners:** Approve methods, factors, boundaries and classification. Dilli implements validation and traceability; the application does not infer regulatory eligibility from a commodity name.

For the pilot, accept reviewed manual entry or a validated CSV for data without a connector. Use existing graph relationships for business context, time-series storage for readings and evidence storage for files/frozen snapshots. Do not move raw telemetry into the graph. Keep simulated/seed data visibly labelled and separate from live results. Where an existing screen or API already supports this workflow, extend it rather than duplicate it.

## 5. Build order and acceptance tests

1. **Qualify one meter.** Match the raw register to an approved profile and a reference reading. Test no mapping, missing observation time, duplicate/replay and reset. Success: explain every rejected interval without displaying zero for missing data.
2. **Produce one evidence-linked result.** Reconcile site electricity, allocate one interval/window to a real batch and show the exact readings, factor, method and output used. Changing an input updates the draft; a frozen result is unchanged.
3. **Add real materials and fuel.** Import one material and one fuel record where applicable, then complete the approved boundary. A missing supplier factor or zero output must not produce a completed PCF.
4. **Add CBAM readiness and review.** An unconfirmed CN code stays unconfirmed. Distinguish actual/default and verification status. Verify that unsupported claims cannot be issued as verified results, and that a reviewer can reproduce the snapshot without exposing private evidence on the public QR page.

**Next demo:** One valid meter-to-batch calculation, one missing-data case with an actionable explanation, and one frozen calculation trace the reviewer can reproduce. Keep the wider dashboards and integrations out of the critical path until this works.
