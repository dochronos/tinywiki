# Measurement Plan — Case Study #001

- **Sprint:** 46
- **Status:** Reviewed — Pending Publication
- **Scope:** Household energy, water and utility monitoring

## 1. Purpose

Define a traceable measurement and monitoring methodology for Case Study #001, supporting the analysis of the household before, during and after its planned energy transition.

The methodology must distinguish documented utility data, independently measured data and professionally obtained measurements.

## 2. Current Monitoring Stage — Documentary Baseline

The current monitoring system relies exclusively on documents issued by utility providers.

### Electricity — EDEA

Available information may include:
- Billed electricity consumption.
- Meter readings printed on invoices.
- Actual reading start and end dates, when provided.
- Billing-period labels.
- Invoice amounts and installment information.

Known limitations:
- Monthly invoices may correspond to bimonthly consumption readings.
- Billing-period labels must not be interpreted automatically as calendar-month consumption.
- Invoice issuance does not establish payment.
- No independent household electricity measurements are currently available.

### Natural Gas — Camuzzi

Available information may include:
- Billed consumption.
- Meter readings and registered volume.
- Reading intervals.
- Correction factor and calorific value, when stated.
- Invoice amounts and installment information.

Known limitations:
- Historical records from the previous meter have documented reliability concerns.
- The meter replacement and transition period must remain separately identified.
- New-meter consumption reconciliation must retain any unresolved discrepancies.
- Invoice issuance does not establish payment.

Camuzzi invoices are received monthly, while the documented gas reading intervals may be bimonthly. Invoice frequency must not be confused with consumption measurement frequency.

### Water and Sanitation — OSSE

Available information includes:
- Monthly billed amounts.
- Tariff and service concepts.
- Invoice dates and billing periods.

Known limitations:
- Reviewed invoices use a fixed monthly tariff.
- No physical water-consumption volume in cubic meters is currently available from these invoices.
- Nominal billed amounts must not be interpreted as changes in physical consumption.
- Invoice issuance does not establish payment.

## 3. Measurement Sources and Evidence Levels

All observations must identify their source and evidence level.

| Level | Source | Current status |
|---|---|---|
| 1 | Utility-issued documents and records | Available |
| 2 | Independent household instruments | Not currently available |
| 3 | Professional or authorized measurements | Not currently available |

No manual access to restricted electricity or gas meters is included in this plan.

## 4. Future Monitoring Stages

### Stage A — Documentary Baseline

Continue collecting and validating utility invoices and supporting records.

Preserve:
- Original documents.
- Billing-period labels.
- Actual reading intervals.
- Document receipt dates.
- Verification status.
- Missing-data records and unresolved discrepancies.

### Stage B — Household Transformation

As household improvements are implemented, document:
- Implementation dates.
- Equipment and system specifications.
- Changes in energy sources.
- Installation and commissioning records.
- Relevant professional assessments.
- Changes in monitoring coverage.

Do not attribute consumption changes to an individual improvement without sufficient evidence.

### Stage C — Centralized Energy Monitoring

Following the planned transition toward a fully electric household, evaluate the use of inverter data and compatible monitoring devices.

Potential variables, subject to equipment capabilities, configuration and data availability, include:
- Solar energy generation.
- Household energy consumption.
- Grid energy import.
- Grid energy export.
- Battery charging and discharging.
- Battery state of charge.
- System availability and performance.

The final variable list must be based on the installed equipment and verified data interfaces. These measurements are future capabilities, not currently available observations.

## 5. Data Quality and Comparability Rules

1. Preserve original source documents and raw records.
2. Distinguish billing labels from actual consumption intervals.
3. Keep invoice receipt, invoice issuance, due date and payment status as separate concepts.
4. Never treat missing data as zero.
5. Never infer physical consumption from a fixed tariff.
6. Identify estimates, assumptions and calculated values explicitly.
7. Record changes in meters, equipment, tariffs and monitoring sources.
8. Do not combine measurements with different coverage or definitions without documenting the methodological differences.
9. Retain unresolved discrepancies rather than silently reconciling them.
10. Do not claim energy independence, system efficiency or household performance without adequate evidence.
11. Maintain one document-receipt record per received invoice or PDF, separately from measurement observations.
12. Record consumption once per actual reading period. Multiple installment invoices referring to the same reading period must not create duplicate consumption observations. Invoice amounts remain separate invoice-level observations.
13. Calculate billed amount variation only against the immediately preceding comparable invoice. If billing periods or service concepts are not comparable, do not calculate the variation.

## 6. Current Instrument Inventory

No independent measurement instruments are currently available for this case study.

The absence of instruments is a documented limitation of the current monitoring stage, not evidence that the household has no measurable consumption.

## 7. Planned Deliverables

- `measurement-register.csv`: catalog of observable variables and their definitions.
- `measurement-log-template.csv`: structured record of observations and their sources.
- `measurement-equipment-inventory.md`: inventory of available and future monitoring equipment.
- `sprint46-report.md`: sprint decisions, methodology and results.

The private document receipt log is maintained separately under the protected source-documents directory, with one row per received invoice or PDF.

The measurement log records one observation per variable and measurement period, not one observation per invoice. Installment invoices for the same consumption period must not duplicate consumption. Invoice amounts can still be recorded separately for each invoice.

## 8. Methodological Boundary

This plan establishes a documentary monitoring baseline and a framework for future measurement.

It does not replace technical inspections, professional assessments, equipment commissioning or legally required measurements.

All conclusions must remain proportional to the quality, coverage and traceability of the available evidence.
