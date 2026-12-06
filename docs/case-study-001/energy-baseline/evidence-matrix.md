# Evidence Matrix — Case Study #001

- **Project:** TinyWiki — Case Study #001
- **Sprint:** 45
- **Stage:** B2 — Evidence Mapping
- **Status:** Initial baseline
- **Last updated:** November 30, 2026

## 1. Purpose

This document establishes a structured inventory of the evidence required to characterize the household's energy and water systems, understand resource consumption, and evaluate future efficiency and independence improvements.

The matrix distinguishes between:

- Evidence already identified in the project repository.
- Information that is partially documented or validated.
- Variables that can be calculated from documented source data.
- Evidence that remains pending collection or verification.

The matrix is designed to evolve as additional bills, measurements, technical documentation, and household records become available.

It does not establish that a service or system is present at the property merely because it is included in the scope.

## 2. Scope

The evidence framework covers six dimensions:

1. Electricity.
2. Gas.
3. Water supply.
4. Sanitation and wastewater.
5. Household and building characteristics.
6. Energy and water interventions.

Electricity, gas, and water are treated as resource supply and consumption dimensions. Sanitation is included as a separate infrastructure and water-management dimension.

Household and building characteristics provide context for interpreting resource demand. Intervention records will support future before-and-after assessments.

## 3. Evidence status definitions

| Status | Definition |
|---|---|
| Documented | An identifiable source supports the recorded information. |
| Partially documented | Evidence exists, but coverage, completeness, or validation is limited. |
| Calculable | A value can be derived from documented inputs using an explicit calculation method. |
| Pending evidence | Sufficient supporting evidence has not yet been identified in the inspected project repository. |
| Not applicable | The category has been confirmed as irrelevant to the property or analysis, with supporting justification. |

A pending status does not mean that a service, system, or measurement is absent. It means that its existence or characteristics have not yet been established through the available evidence.

An empty field must never be interpreted as zero consumption, zero cost, or absence of a service.

## 4. Evidence matrix

### 4.1 Resource supply and consumption

| Dimension | Variables and evidence required | Evidence currently identified | Initial status | Main limitations |
|---|---|---|---|---|
| Electricity | Utility bills, billing periods, meter readings, grid consumption, tariff components, payment records | EDEA historical records, consumption dataset, billing dataset, document inventory, and targeted invoice verification | Partially documented | 39 documented consumption periods; 6 selected periods verified through invoice consumption and printed meter-reading arithmetic. Historical coverage is incomplete. |
| Gas | Utility bills, meter readings, billing periods, consumption calculations, tariff components, and payment records | Camuzzi invoices covering six selected billing periods, including previous-meter records, a meter-transition period, and preliminary records from the replacement meter | Partially documented | Previous-meter readings are unreliable for quantitative reconstruction. The transition period is kept separate. The replacement-meter series remains preliminary and requires further validation. |
| Water supply | Utility bills, billing periods, tariff structure, meter readings, physical consumption, and alternative supply records where applicable | Twelve OSSE invoices covering January–December 2026, with a fixed monthly tariff for the documented service | Partially documented | The reviewed invoices contain no meter readings or billed volume in m³. Physical water consumption cannot be established from these records. |
| Sanitation and wastewater | Sewer and stormwater service documentation, wastewater arrangements, relevant infrastructure, and maintenance records | OSSE invoices include sewer and stormwater-related billing concepts | Partially documented | Billing concepts do not establish infrastructure configuration, wastewater volumes, discharge characteristics, or management arrangements. |

### 4.2 Household and building characteristics

| Dimension | Variables and evidence required | Evidence currently identified | Initial status | Main limitations |
|---|---|---|---|---|
| Household occupancy | Number of occupants, occupancy periods, relevant schedule and routine changes | No property-specific occupancy records identified | Pending evidence | Historical consumption cannot currently be related to documented occupancy patterns. |
| Electrical equipment | Equipment inventory, rated power, operating schedules, and measured consumption where available | No property-specific equipment inventory identified | Pending evidence | Individual equipment contributions cannot be established. |
| Heating and cooling | Equipment type, energy source, rated capacity, operating hours, and seasonal use | No property-specific equipment records identified | Pending evidence | Heating and cooling demand cannot be isolated or attributed. |
| Indoor conditions | Temperature, relative humidity, measurement location, timestamps, and monitoring periods | No property-specific measurement records identified | Pending evidence | Indoor comfort and thermal performance cannot currently be assessed from measurements. |
| Building characteristics | Floor area, orientation, construction systems, insulation, windows, shading, and relevant technical documentation | No property-specific technical survey identified | Pending evidence | Building-related demand factors have not been sufficiently characterized. |

### 4.3 Interventions and on-site systems

| Dimension | Variables and evidence required | Evidence currently identified | Initial status | Main limitations |
|---|---|---|---|---|
| Energy and water interventions | Intervention description, installation date, specifications, costs, maintenance, and supporting records | No complete property-specific intervention register identified | Pending evidence | No reliable intervention timeline is available for before-and-after comparisons. |
| Renewable generation | System type, installed capacity, inverter readings, generation records, grid export, and operating periods | No property-specific generation or inverter records identified | Pending evidence | On-site generation and its contribution cannot currently be established. |
| Energy storage | Storage technology, usable capacity, charge/discharge records, operating conditions, and maintenance | No property-specific storage records identified | Pending evidence | Storage capacity and operating performance are unknown. |
| Water autonomy and reuse | Rainwater collection, storage capacity, alternative supply, reuse systems, measurements, and maintenance | No property-specific system records identified | Pending evidence | Alternative water sources and reuse contributions have not been documented. |

## 5. Existing resource evidence

### 5.1 Electricity evidence

The electricity dimension currently has the most developed documentary baseline.

The historical dataset contains:

- 39 documented consumption periods.
- 78 billing installment records.
- 85 recovered PDF files, including repeated copies.
- 17,089 kWh of recorded consumption across the documented periods.
- Six selected consumption periods covered by targeted invoice-level verification.

The six verified periods are not a complete audit of the historical dataset. The remaining 33 documented periods have not been covered by the same targeted verification procedure.

The historical dataset also contains chronological gaps. Missing periods must not be interpolated or interpreted as zero consumption.

EDEA invoice amounts remain nominal historical values. The available evidence does not establish a consistently comparable effective electricity cost per kWh.

The electricity baseline is therefore suitable for limited historical analysis, but not for complete household energy characterization or causal assessment of efficiency interventions.

### 5.2 Gas evidence

The gas evidence currently consists of six selected Camuzzi billing periods documented through twelve installment invoices.

The records must be interpreted in three distinct groups:

- **Previous meter:** Historical readings are retained as documentary evidence, but excluded from quantitative consumption indicators because repeated unchanged readings and reported meter problems make the series unreliable. Zero billed consumption must not be interpreted as zero actual consumption.
- **Meter-transition period:** The billing period containing the replacement of the previous meter is kept separate because it includes records from both meters. It is excluded from the regular replacement-meter series pending further validation.
- **Replacement meter:** The two subsequent reviewed billing periods provide a preliminary starting point for a new gas-consumption series. More consecutive observations are required before establishing a reliable trend.

Camuzzi's consumption calculation is assessed separately from the utility-reported historical consumption and the individual installment values. Small differences between these figures are preserved as documented discrepancies rather than silently corrected.

Installment invoices represent billing components for the same consumption period, not separate consumption observations. Invoice issuance does not establish payment.

The detailed verification record is maintained separately from this public evidence matrix. Meter identifiers, individual readings, and detailed household consumption values are not reproduced here.

### 5.3 Water supply and sanitation evidence

The reviewed OSSE documentation consists of twelve monthly invoices covering January through December 2026.

The invoices identify a fixed monthly tariff and include billed concepts related to water service, sewer service, and stormwater drainage.

The available documentation supports the following conclusions:

- A documentary record of monthly OSSE billing is available for the reviewed year.
- The invoices do not provide meter readings or physical water volume in cubic metres.
- Nominal invoice amounts can support a separate economic analysis, but cannot be used to infer changes in physical water consumption.
- Sewer and stormwater billing concepts document billed services, but do not establish the property's infrastructure configuration or wastewater volumes.
- Invoice issuance alone does not establish payment.

Water consumption measurement, alternative supply arrangements, sanitation infrastructure, and wastewater management remain open evidence requirements.

## 6. Evidence quality and coverage

Evidence quality and evidence coverage must be assessed separately.

**Evidence quality** considers:

- Source identification and provenance.
- Original document availability.
- Measurement or calculation method.
- Internal consistency.
- Independent verification where applicable.

**Evidence coverage** considers:

- Time period represented.
- Completeness of the available records.
- Frequency of measurements.
- Missing intervals.
- Representativeness of the recorded conditions.

A reliable document may support a specific value without representing the full period or the household's overall resource consumption.

Calculated indicators must retain references to their source inputs and calculation methods. Estimates and assumptions must remain explicitly identified and must never be presented as direct measurements.

## 7. Future evidence collection plan

Evidence collection should progress in the following order:

1. **Service and infrastructure identification**
   - Establish which services and alternative systems are actually present at the property.
   - Record connection status and supporting documentation.

2. **Historical documentation**
   - Collect available utility bills and supporting records.
   - Identify billing periods, units, meter readings, and missing intervals.
   - Preserve original documents and source references.

3. **Current measurements**
   - Establish dated meter-reading records where feasible.
   - Define measurement frequency, units, and responsible recording method.
   - Record relevant operating conditions during measurement periods.

4. **Household and building characterization**
   - Document occupancy, equipment, heating and cooling, and building characteristics.
   - Record indoor conditions where measurements are available.

5. **Intervention documentation**
   - Register existing and future interventions.
   - Preserve specifications, dates, costs, and supporting technical documentation.

6. **Validation and analytical preparation**
   - Check consistency between documents, measurements, and derived values.
   - Identify remaining limitations before calculating scenarios or performance indicators.

## 8. Rules for future updates

- Preserve original source documents and raw data.
- Record source identifiers for every documented value.
- Keep billing periods distinct from calendar months when their dates differ.
- Distinguish utility-reported consumption from independent physical measurements.
- Do not infer service availability from the existence of a category in this matrix.
- Do not interpret missing information as zero.
- Do not infer payment status from an issued invoice.
- Do not combine individual billing installments into a consumption period without a documented methodology.
- Separate measured values, documented values, calculations, estimates, assumptions, and pending evidence.
- Record limitations and validation status whenever the matrix is updated.
- Do not make causal or intervention-performance claims without suitable supporting evidence.
- Technical assessments and proposed modifications must be validated by appropriately qualified professionals.

## 9. Analytical readiness

The current evidence supports a preliminary historical electricity baseline, partial documentary evidence for gas, and documentary evidence of fixed water and sanitation billing, each with distinct limitations.

The broader household energy and water analysis is not yet ready for complete consumption attribution, resource autonomy calculations, or intervention-performance claims.

Gas consumption trends, physical water consumption, sanitation infrastructure, household characteristics, building performance, and on-site systems remain subject to further evidence collection and validation.

This matrix provides the initial structure for progressively extending the case study as reliable documentation and measurements become available.

**Next review:** Update the matrix when new property-specific documents, measurements, or technical assessments are incorporated into the project.