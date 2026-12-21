# Sprint 48 Report — Camuzzi Documentary Review and Traceability

## 1. Objective

Apply the document collection and data validation framework established in Sprint 47 to the Camuzzi gas billing records available for Case Study #001.

The sprint focused on establishing source-document traceability, registering individual invoice records, reviewing meter replacement evidence, and checking the consistency of references between the documentary registers and the gas invoice verification dataset.

This work advances the documentary foundation of the case study. It does not constitute final validation of the gas consumption series.

## 2. Scope

The review covered six Camuzzi billing periods:

- 2025-06
- 2026-01
- 2026-02
- 2026-03
- 2026-04
- 2026-05

The source material included twelve billing PDFs, corresponding to two installment documents per billing period, and one meter replacement visit notice.

The following records were updated:

- `document-receipt-log.csv`
- `invoice-record-register.csv`
- `gas-invoice-verification.csv`

All three files are located under the ignored `source-documents` directory.

## 3. Document Inventory

The documentary inventory contains:

| Record type | Records |
|---|---:|
| Billing source documents | 12 |
| Meter replacement notice | 1 |
| **Total source documents** | **13** |
| Individual invoice/installment records | **12** |
| Billing periods reviewed | **6** |

Each source PDF was registered as a distinct document. Each billing installment was registered as an individual invoice record.

The distinction between document-level and invoice-level records is intentional:

- `document_id` identifies a source document.
- `invoice_record_id` identifies an individual invoice or installment record.
- `invoice_record_register.document_id` references the corresponding source document.
- A billing period may contain multiple invoice records without representing multiple consumption measurements.

The meter replacement notice was registered as a documentary source, not as an invoice record.

## 4. Meter Replacement Evidence

The reviewed Camuzzi notice, dated 30 April 2026, announced a planned visit for 21 May 2026 to replace meter `SIA 1151343` for operational reasons.

The case-study owner confirmed that the replacement took place on 21 May 2026, at approximately 13:00. This confirmation is recorded as owner-provided information; the notice itself establishes the planned visit, not independent proof of completion.

The meter identifiers recorded in the verification dataset were updated as follows:

- Previous meter: `SIA 1151343`
- Replacement meter: `DAE 787`

The verification records associate the previous meter with the periods preceding and spanning the transition, and the replacement meter with the subsequent readings.

The March 2026 billing period is treated as a transition period because its documentary readings include the change between meters. It is not treated as an ordinary observation from the new-meter series.

## 5. Documentary Verification Results

The following integrity checks were completed:

| Check | Result |
|---|---:|
| Registered source documents | 13 |
| Registered invoice records | 12 |
| Duplicate document IDs | 0 |
| Duplicate invoice record IDs | 0 |
| Orphan invoice references | 0 |
| Invoice records with missing source documents | 0 |
| Missing verification references | 0 |
| Billing periods with exactly two installment records | 6 |
| Meter replacement notice incorrectly registered as an invoice | 0 |

All six billing periods have exactly two corresponding installment records. All invoice records reference an existing source document, and all source-document references in the gas verification dataset resolve to registered documents.

The `source_document_ids` field in `gas-invoice-verification.csv` was updated to use the stable document identifiers established in the receipt log. The meter identifiers and all other verification fields were preserved during this update.

These checks establish documentary traceability and register integrity. They do not independently establish the accuracy of the gas meter measurements or the final validity of the consumption observations.

## 6. Preliminary Consumption Review

The existing gas invoice verification records retain their previously assigned analytical statuses:

- **2025-06, 2026-01 and 2026-02:** documentary-only records associated with the previous meter. The unchanged old-meter readings do not provide reliable evidence of actual consumption for these periods.
- **2026-03:** transition-period record. The new-meter reading difference and invoice calculation are documented, but the period remains excluded pending further review.
- **2026-04 and 2026-05:** preliminary observations from the replacement meter series. They remain pending validation.

Minor differences between calculated consumption, invoice historical consumption and installment totals were identified in the new-meter records. These differences remain documented in `gas-invoice-verification.csv`; no unsupported adjustments or rounding corrections were introduced during this sprint.

No analytical eligibility or validation status was upgraded as part of the documentary register updates.

## 7. Data Protection and Version Control

The source PDFs and the three working CSV files are stored under:

`data/case-study-001/source-documents/`

The directory is excluded through the repository's `.gitignore` configuration.

Git ignore checks confirmed that the receipt log, invoice register and gas verification CSV are currently ignored by the configured rule.

No source PDFs or private working CSV files were intentionally added to version control during this sprint. The repository status was checked after the updates, and no tracked changes associated with these files were observed.

This check documents the current repository state; it should not be interpreted as a general guarantee that private files can never be tracked through a different Git operation or configuration.

## 8. Limitations

The following limitations remain:

1. Documentary review does not equal final measurement validation.
2. The old-meter periods remain analytically excluded because unchanged readings do not establish actual consumption.
3. The March 2026 transition period remains excluded pending review of the meter replacement transition.
4. The April and May 2026 new-meter observations remain preliminary and pending validation.
5. Minor differences between calculated values, invoice historical consumption and installment totals remain documented and unresolved.
6. The actual completion of the meter replacement is supported by the case-study owner's confirmation; the notice documents the planned visit rather than independently confirming completion.
7. No independent physical meter inspection was performed as part of this sprint.

## 9. Next Steps

The next stage should focus on the progressive review of the gas consumption observations, including:

- Reviewing the supporting invoice evidence for each new-meter observation.
- Rechecking the relationship between meter readings, registered volume, correction factors and invoice calculations.
- Assessing the documented rounding differences without silently modifying source values.
- Reviewing the transition period separately from the regular new-meter series.
- Updating validation and analytical eligibility statuses only when the evidence supports the change.

The documentary registers established in this sprint provide a traceable basis for that subsequent work.

## 10. Sprint 48 Outcome

Sprint 48 completed the initial Camuzzi documentary inventory and traceability work for six billing periods.

A total of thirteen source documents and twelve individual invoice records were registered. Referential integrity checks passed, the meter identifiers were reconciled with the reviewed evidence and owner confirmation, and the existing analytical limitations and pending validation statuses were preserved.

**Outcome:** Documentary registration and traceability completed. Gas consumption validation remains in progress.
