# Sprint 46 — Measurement Planning & Field Data Collection Design

- **Project:** TinyWiki — Case Study #001
- **Status:** Reviewed — Pending Publication
- **Sprint:** 46

## 1. Objective

Establish a traceable monitoring methodology for the household energy and utility baseline, covering the current documentary stage, the household transformation process and the planned future centralized energy monitoring system.

## 2. Scope and Methodological Decisions

The current monitoring system relies exclusively on utility-issued documentation.

No independent household measurement instruments are currently available.

The monitoring framework distinguishes three evidence levels:

1. Utility-issued documents and records.
2. Independent household measurements.
3. Professional or authorized measurements.

No manual access to restricted EDEA or Camuzzi meters is included.

## 3. Utility Data Coverage

### Electricity — EDEA

- Electricity invoices and documented consumption records are the current source.
- Monthly invoices must be distinguished from actual bimonthly reading intervals.
- Billing-period labels must not be interpreted automatically as calendar-month consumption.
- Invoice issuance does not establish payment.

### Natural Gas — Camuzzi

- Utility invoices and their documented meter readings are the current source.
- Camuzzi invoices are received monthly, while meter reading intervals may be bimonthly. These frequencies must remain distinct.
- Previous-meter records, the transition period and new-meter records remain distinct.
- Unresolved reconciliation differences must be preserved.
- Invoice issuance does not establish payment.

### Water and Sanitation — OSSE

- Current records provide monthly billed amounts and tariff concepts.
- Reviewed invoices use a fixed monthly tariff and do not report physical consumption in cubic meters.
- Nominal billed amount variation must not be interpreted as physical consumption variation.
- Invoice issuance does not establish payment.

## 4. Future Monitoring Architecture

The planned household transformation includes a transition toward a fully electric energy system.

Following installation and commissioning, the monitoring architecture may incorporate inverter data and compatible devices.

Potential variables include:
- Solar generation.
- Household energy consumption.
- Grid energy import.
- Grid energy export.
- Battery charging and discharging.
- Battery state of charge.

These are planned capabilities, not currently available measurements.

The actual monitoring scope will depend on equipment specifications, configuration, measurement coverage and verified data access.

## 5. Deliverables

| Deliverable | Description | Status |
|---|---|---|
| `measurement-plan.md` | Monitoring methodology and evidence boundaries | Created |
| `measurement-register.csv` | Catalog of 22 observable and planned variables | Created |
| `measurement-log-template.csv` | Structured observation template with 14 fields | Created |
| `measurement-equipment-inventory.md` | Current equipment availability and future monitoring criteria | Created |
| `sprint46-report.md` | Sprint methodology and decisions | Draft |

A separate private document receipt log was created under the protected `source-documents/document-control/` directory.

It records document receipt separately from consumption observations.

## 6. Data Quality and Comparability

The sprint establishes the following rules:

- Preserve original documents and raw records.
- Do not treat missing data as zero.
- Separate invoice receipt, invoice issue date, due date and payment status.
- Maintain one receipt-log row per received invoice or PDF, separately from measurement observations.
- Record consumption once per actual reading period; installment invoices for the same period must not duplicate consumption observations.
- Record invoice amounts separately at invoice level.
- Calculate nominal billed amount variation against the immediately preceding comparable invoice; do not calculate it when periods or service concepts are not comparable.
- Distinguish billing labels from actual reading intervals.
- Do not infer water consumption from fixed-tariff invoices.
- Keep documented, calculated, estimated and future measurements distinct.
- Record changes in meters, equipment and monitoring sources.
- Do not claim energy independence or system performance without sufficient evidence.

## 7. Limitations

The current baseline does not include:
- Independent appliance-level electricity measurements.
- Independent indoor or outdoor environmental measurements.
- Independent household water-volume measurements.
- Centralized inverter monitoring.
- Independently verified total household energy consumption.

The absence of these measurements limits the scope of conclusions that can currently be supported.

## 8. Next Steps

1. Review the five Sprint 46 deliverables for consistency.
2. Confirm the measurement register definitions and evidence classifications.
3. Define document receipt and observation logging procedures.
4. Maintain the documentary baseline as new utility invoices arrive.
5. Evaluate inverter monitoring capabilities after equipment selection and installation.
6. Establish a documented transition point between the current utility-based baseline and future centralized monitoring.

## 9. Conclusion

Sprint 46 establishes the methodological foundation for a staged household monitoring system.

The current stage is documentary. Future stages may incorporate independent and centralized measurements as equipment becomes available and its data quality and coverage are verified.

All conclusions must remain proportional to the available evidence.
