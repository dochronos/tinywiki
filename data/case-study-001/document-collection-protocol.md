# Document Collection Protocol — Case Study #001

- **Sprint:** 47
- **Status:** Draft
- **Scope:** EDEA electricity, Camuzzi natural gas, and OSSE water and sanitation documents.

## 1. Purpose

Establish a repeatable process to receive, identify, preserve, register, and review utility documents used in Case Study #001.

The protocol supports traceability between original documents, document receipt records, and measurement observations.

## 2. Source Preservation

1. Preserve original PDFs and email records without modification.
2. Do not overwrite or delete original source documents.
3. Keep original archives and source documents in their protected local directories.
4. Use descriptive aliases and stable document identifiers in analytical records.
5. Do not publish invoices, personal information, account identifiers, addresses, or private email content.

## 3. Document Receipt Workflow

For every distinct source file received or collected:

1. Identify the utility provider.
2. Assign a unique `document_id` to the source file.
3. Identify the source channel: `email`, `website`, `archive`, or `other`.
4. Record the email receipt date only when it can be verified from the original email.
5. Assign a unique and descriptive `source_file_alias`.
6. Record the document type and a traceable email reference when applicable.
7. Review the source file and record its review status.
8. Preserve unresolved questions in the notes field.

Create one document-receipt-log row per distinct source file. A PDF containing multiple invoices or installment records receives one document record, not multiple document records.

Do not create duplicate document records merely because a PDF contains multiple invoices. If the same source file is referenced by multiple invoice records, reuse its `document_id`.

Never invent historical email receipt dates or infer them from invoice issue dates, due dates, filenames, or billing labels.

## 4. Document Receipt Log

The private document receipt log is maintained at:

`data/case-study-001/source-documents/document-control/document-receipt-log.csv`

It records source-file-level information, including:

- Unique document ID.
- Provider and source channel.
- Verifiable email receipt date, when available.
- Document type.
- Unique source-file alias.
- Email reference, when applicable.
- Review status and notes.

The `document_id` identifies one distinct source file and must be unique within this log. The `source_file_alias` must also be unique.

The receipt log does not store invoice-specific installment metadata when a source file contains multiple invoices. That information belongs in the invoice record register.

## 5. Invoice Record Register

The private invoice record register is maintained at:

`data/case-study-001/source-documents/document-control/invoice-record-register.csv`

It records one row per identifiable invoice or installment invoice.

Each row must include:

- A unique `invoice_record_id`.
- The `document_id` of the source file containing the invoice.
- Provider and original billing-period label.
- Actual reading interval, when explicitly documented.
- Installment number and total installments, when applicable.
- Invoice issue date and due date, when available.
- Notes for unresolved questions or limitations.

The `document_id` is a reference to the document receipt log. It may appear in multiple invoice-register rows when one source PDF contains multiple invoices or installment invoices.

Do not invent invoice metadata or infer missing dates. Leave unsupported fields empty.

Supporting documents that do not contain an identifiable invoice remain in the document receipt log and do not require an invoice-register row.

The invoice record register is not a consumption dataset. It must not be used to count installment invoices as separate consumption periods.

## 6. Measurement Log

The private operational measurement log is maintained at:

`data/case-study-001/private/measurement-log.csv`

Use the variable IDs defined in `measurement-register.csv`.

For period-based variables, record one observation per variable and actual measurement period. For invoice-level variables, record one observation per invoice.

For electricity and gas:

- Record billed consumption once per actual reading period.
- Preserve the reading start and end dates when documented.
- Do not derive consumption dates from a billing label.
- Keep meter transitions and unresolved reconciliation differences identifiable.

For water and sanitation:

- Record the nominal amount and tariff type shown on each OSSE invoice.
- Do not record physical consumption unless a suitable source explicitly reports volume in cubic meters.
- Do not interpret nominal amount changes as physical consumption changes.

## 7. Observation Dates and Periods

- `observation_date`: date associated with the source observation, normally the invoice issue date for invoice-derived observations.
- `period_start` and `period_end`: actual documented measurement or billing interval, when available.
- `period_label`: original period label as printed on the source.
- Do not invent dates when the source does not provide them.
- For invoice-level amounts without a documented interval, leave period dates empty and preserve the source billing label.

Email receipt dates belong in the document receipt log, not in place of observation dates.

## 8. Evidence and Source References

Current utility invoice observations use evidence level `1`.

Use source types consistently, such as:

- `utility_invoice`
- `utility_invoice_calculation`
- `independent_measurement`
- `professional_measurement`

Use the stable `document_id` or source-file alias in `source_reference`. Multiple source document IDs may be recorded when an observation is supported by multiple distinct source files; separate them with semicolons. When multiple invoices within the same PDF support an observation, reference the source file once. Do not use `invoice_record_id` as a substitute for source-file references. Do not place private email content, personal identifiers, or absolute local file paths in public documentation.

Future system-reported or independently measured observations must be classified only after the installed equipment, measurement method, and data access have been verified.

## 9. Review and Validation

Each observation must be traceable to its source.

Before marking an observation as validated:

1. Confirm the provider and document identity.
2. Confirm the variable ID and unit against the measurement register.
3. Check dates and period boundaries against the source.
4. Check the value against the source document.
5. Confirm that the observation does not duplicate an existing variable-period record.
6. Preserve unresolved discrepancies and explain them in notes.

Use `pending` for observations awaiting review, `validated` only after checks are complete, `needs_review` when information is missing, ambiguous, or inconsistent, and `rejected` when an observation cannot be supported by its source or violates its measurement definition.

Do not silently correct source values or reconcile unresolved differences.

## 10. Missing Data and Payment Status

- Missing information is not zero.
- Invoice issuance does not establish payment.
- Do not infer payment status from an invoice or due date.
- Do not interpolate missing historical periods.
- Keep unavailable physical measurements explicitly unavailable.
- Record limitations and unresolved questions.

## 11. Privacy and Publication

The document receipt log, invoice record register, measurement log, original invoices, email records, and supporting private audit material must remain outside version control.

Only reviewed, appropriately aggregated, and privacy-safe outputs may be considered for publication.

## 12. Methodological Boundary

This protocol governs document handling and data traceability. It does not establish independent meter accuracy, prove payment, replace professional inspections, or demonstrate household energy or water performance.