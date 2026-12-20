# Data Validation Rules — Case Study #001

- **Sprint:** 47
- **Status:** Draft
- **Scope:** Utility documents and measurement observations

## 1. Purpose

Define consistent validation rules for document receipt records and measurement observations.

Validation must preserve source fidelity, traceability, and methodological limitations. It must not silently alter source data or resolve unsupported discrepancies.

## 2. Document-Level Validation

For each document-receipt-log record:

- Confirm that the provider is identified as EDEA, Camuzzi, or OSSE.
- Confirm that `document_id` is unique within the document receipt log.
- Confirm that `source_file_alias` is unique and traceable.
- Confirm that the source channel is recorded consistently as `email`, `website`, `archive`, or `other`.
- Confirm that the document type matches the source file.
- Record email receipt dates only when supported by the original email.
- Confirm that the email reference is traceable when applicable.
- Preserve missing fields as empty; do not replace missing values with zero or inferred dates.

A document must not be marked reviewed solely because it was received or stored.

Use the following values in the document receipt log `review_status` field:

| Status | Meaning |
|---|---|
| `pending` | Source file recorded but not yet reviewed |
| `reviewed` | Source-file identity, provider, type, and available provenance metadata checked |
| `needs_review` | Source identity, metadata, or provenance remains ambiguous or incomplete |

Document-level `reviewed` status does not imply that every invoice contained in the source file or every associated measurement observation has been validated.

## 3. Invoice-Level Validation

For each invoice-record-register entry:

- Confirm that `invoice_record_id` is unique within the invoice record register.
- Confirm that `document_id` references an existing document-receipt-log record.
- Allow multiple invoice records to reference the same `document_id` when a source file contains multiple invoices or installment invoices.
- Confirm that the provider and document reference are consistent.
- Confirm that the billing-period label matches the source.
- Check invoice issue dates and due dates against the invoice.
- Record reading start and end dates only when explicitly documented.
- Check installment number and total installment count when applicable.
- Preserve missing fields as empty; do not replace missing values with zero or inferred dates.

An invoice record must remain traceable to its source file. Repeated `document_id` values in the invoice register are not duplicates by themselves.

## 4. Measurement-Level Validation

For each measurement-log observation:

- Confirm that `variable_id` exists in `measurement-register.csv`.
- Confirm that the variable belongs to the stated provider and domain.
- Confirm that the unit matches the register and source.
- Confirm that the value can be traced to the referenced document or measurement record.
- Preserve the source value and its original meaning.
- Identify whether the observation is documented, calculated, system-reported, independently measured, or professionally measured.
- Do not classify future capabilities as current observations.

## 5. Date and Period Validation

- Use ISO 8601 date format: `YYYY-MM-DD`.
- Confirm that `period_start` is not later than `period_end`.
- Do not derive actual reading dates from billing labels.
- Distinguish invoice issue date, email receipt date, due date, and actual reading interval.
- Do not assume that a monthly invoice represents one calendar month of consumption.
- Leave unsupported dates empty.
- For invoice-level amounts, use the invoice issue date as `observation_date` when available.
- For consumption observations, use the documented actual reading interval.

## 6. Duplicate and Installment Controls

- Maintain one document-receipt-log row per distinct source file.
- Maintain one invoice-record-register row per identifiable invoice or installment invoice.
- A source PDF containing multiple invoices may be referenced by multiple invoice records through the same `document_id`.
- Do not duplicate document-receipt-log entries merely because a PDF contains multiple invoices.
- Record billed consumption only once per variable and actual reading period.
- Record invoice-level billed amounts separately for each invoice.
- Check for existing observations with the same variable ID and period before adding consumption.
- Do not treat repeated values as duplicates automatically; verify the source and period first.
- Preserve legitimate repeated observations when they represent distinct invoices or documented events.

## 7. Provider-Specific Rules

### EDEA

- Use billed consumption as reported by the invoice.
- Preserve actual meter readings and reading dates when available.
- Do not interpret the `Importe` field as a confirmed total-period amount without supporting evidence.
- Do not interpret invoice issuance as payment confirmation.
- Keep billing labels distinct from actual reading intervals.

### Camuzzi

- Preserve the source unit and calculation basis.
- Keep old-meter, transition-period, and new-meter observations identifiable.
- Do not assume that registered volume and billed consumption are identical.
- Retain unresolved formula or rounding discrepancies.
- Do not treat zero billed consumption as proof of zero physical consumption.
- Documented reading start and end dates may be integrated independently of consumption eligibility.
- Keep old-meter, transition-period, and new-meter consumption eligibility separate. Do not integrate consumption or calculate average daily consumption until the relevant meter series and source reconciliation have been sufficiently validated.
- Preserve all supporting source document IDs in `source_reference`, separated by semicolons when multiple distinct source files support the observation. When multiple installment invoices are contained in the same source file, reference that document only once.

### OSSE

- Record nominal invoice amounts and stated tariff type.
- Record physical water consumption only when a suitable source explicitly reports cubic meters.
- Do not infer volume from fixed tariffs or billed amounts.
- Calculate nominal amount variation only against the immediately preceding comparable invoice.
- Do not interpret nominal amount variation as physical consumption variation or inflation-adjusted cost.

## 8. Calculated Observations

Calculated observations must identify their inputs and method in `measurement_method` or `notes`.

### Average Daily Consumption

- Require documented consumption and actual reading interval start and end dates.
- Calculate interval duration as the elapsed calendar days between the documented dates: `period_end - period_start`.
- Do not add one day to count both endpoints.
- Calculate electricity average daily consumption as documented billed consumption in kWh divided by interval duration in days (`kWh/day`).
- Calculate gas average daily consumption using validated documented consumption divided by interval duration in days. Preserve the source consumption unit (`source_unit/day`) and its calculation basis.
- Apply the calculation only when consumption and both actual reading dates are available and the interval duration is greater than zero.
- Do not derive reading dates from billing-period labels or invoice frequency.
- Record the inputs, interval duration, unit, and calculation method in `measurement_method` or `notes`.

The historical EDEA baseline uses this elapsed-day convention. Its 17,089 kWh across 2,377 documented reading days produces approximately 7.19 kWh/day. This historical result does not imply continuous coverage because documentary gaps remain excluded.

### Other Calculated Observations

- Nominal billed amount variation requires comparable consecutive invoices and consistent service concepts.
- Do not calculate indicators when required inputs are missing or incomparable.
- Do not interpolate missing historical periods or annualize incomplete observations.

## 9. Validation Status

Use the following values in `validation_status`:

| Status | Meaning |
|---|---|
| `pending` | Recorded but not yet fully reviewed |
| `validated` | Source, variable, unit, dates, value, and duplication checks completed |
| `needs_review` | Missing, ambiguous, inconsistent, or unresolved information |
| `rejected` | Observation cannot be supported by the referenced source or violates the measurement definition |

A rejected observation must not be silently deleted. Preserve the audit trail and explain the reason in notes.

## 10. Missing Data and Uncertainty

- Missing data is not zero.
- Unknown payment status remains undocumented.
- Unavailable physical measurements remain unavailable.
- Unresolved discrepancies must remain visible.
- Estimates and assumptions must be explicitly identified.
- Do not claim independent measurement accuracy based only on provider invoices.
- Do not infer causality between household improvements and consumption changes without sufficient evidence.

## 11. Publication Controls

Before producing public analytical outputs:

1. Review the source and validation status of every included observation.
2. Exclude personal identifiers, account numbers, addresses, private email references, and confidential document details.
3. Verify that aggregations do not expose private household information.
4. Disclose missing periods, coverage limitations, assumptions, and unresolved discrepancies.
5. Keep operational logs and original source documents outside version control.

## 12. Methodological Boundary

These rules establish data consistency and traceability controls. They do not certify utility meter accuracy, prove payment, replace professional verification, or establish household energy or water performance.
