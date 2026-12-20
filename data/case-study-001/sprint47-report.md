# Sprint 47 Report — Operational Data Collection & Historical Data Integration

- **Sprint:** 47
- **Status:** In Progress
- **Scope:** Operational collection workflow and selective historical integration
- **Providers:** EDEA, Camuzzi, OSSE
- **Integration status:** Initial historical integration completed; all observations pending review

## 1. Objective

Establish a repeatable process for collecting, organizing, validating, and integrating utility documents and measurement observations while preserving source fidelity, traceability, and methodological limitations.

## 2. OSSE Historical Integration

The 2026 OSSE billing dataset was reviewed and integrated into the private measurement log.

### Source coverage

- 12 consecutive billing records, from 2026-01 through 2026-12.
- 12 unique source document IDs.
- No missing billing periods in the reviewed dataset.
- No duplicated source document IDs.
- Source amounts are nominal ARS values recorded on a `first_due_date_amount` basis.
- Payment status is not documented.
- Physical water consumption in cubic meters is unavailable in the reviewed records.
- The invoices report a fixed monthly tariff and include water, sewer, and stormwater service concepts.

### Integrated observations

| Variable ID | Description | Observations |
|---|---|---:|
| `WATER_001` | Invoice amount | 12 |
| `WATER_002` | Tariff type | 12 |
| `WATER_003` | Physical consumption | 0 |
| `WATER_004` | Nominal billed amount variation | 11 |
| **Total** | | **35** |

The 11 `WATER_004` observations compare each invoice amount with the immediately preceding comparable invoice. Values are nominal percentage changes, not physical consumption changes or inflation-adjusted variations.

## 3. EDEA Historical Electricity Integration

The historical EDEA electricity dataset was integrated into the private measurement log.

### Source coverage

- 39 documented reading periods.
- 17,089 kWh of documented billed consumption.
- 2,377 elapsed reading days.
- No invalid reading intervals in the reviewed dataset.
- Historical documentary gaps remain excluded; no interpolation was performed.

### Integrated observations

| Variable ID | Description | Observations |
|---|---|---:|
| `ELEC_001` | Billed consumption | 39 |
| `ELEC_002` | Starting meter reading | 0 |
| `ELEC_003` | Ending meter reading | 0 |
| `ELEC_004` | Reading start date | 39 |
| `ELEC_005` | Reading end date | 39 |
| `ELEC_006` | Billed amount | 0 |
| `ELEC_007` | Average daily consumption | 39 |
| **Total** | | **156** |

Meter reading values were not integrated because the historical dataset does not contain the required numeric readings.

The `csv_importe_ars` field was excluded because its meaning as an invoice amount has not been established.

### Calculated Observation Method

Average daily electricity consumption was calculated as documented billed consumption divided by elapsed calendar days between the actual reading dates:

`period_end - period_start`

No inclusive endpoint day was added. Daily values were stored rounded to four decimal places.

The aggregate historical baseline remains 17,089 kWh across 2,377 documented reading days, equivalent to approximately 7.19 kWh/day.

### Validation Results

A cross-check compared all 156 integrated observations against the historical EDEA dataset.

The check covered:

- Observation cardinality by variable and reading period.
- Billed consumption values.
- Reading start and end dates.
- Recalculated average daily consumption.
- Units, source references, and reading intervals.

**Result: 0 discrepancies across 156 observations.**

All integrated observations remain `pending`. This confirms consistency with the historical baseline dataset, not independent meter certification or final validation of the original invoices.

## 4. Camuzzi Historical Gas Documentation Integration

Camuzzi source records were reviewed and selected historical date observations were integrated into the private measurement log.

### Source coverage

- 6 documented billing periods, from 2025-06 through 2026-05.
- Reading start and end dates were available for all 6 periods.
- Source references preserve the document identifiers needed to trace the installment invoices associated with each period.
- Old-meter, transition-period, and new-meter records remain analytically distinct.

### Integrated observations

| Variable ID | Description | Observations |
|---|---|---:|
| `GAS_001` | Billed consumption | 0 |
| `GAS_002` | Registered meter volume | 0 |
| `GAS_003` | Reading start date | 6 |
| `GAS_004` | Reading end date | 6 |
| `GAS_005` | Billed amount | 0 |
| `GAS_006` | Average daily consumption | 0 |
| **Total** | | **12** |

Only documented reading dates were integrated. Consumption, registered meter volumes, billed amounts, and average daily consumption were not added at this stage.

The old-meter periods remain excluded from quantitative consumption analysis because their readings are considered unreliable. The meter transition period remains pending review. The new-meter series is preliminary and has not yet been validated sufficiently for quantitative integration.

A zero billed consumption value is not evidence of zero physical gas use.

### Validation Results

A cross-check compared the 12 integrated date observations against the Camuzzi gas invoice verification dataset.

The check covered:

- Six source billing periods.
- One start-date and one end-date observation per period.
- Reading dates and observation values.
- Actual reading intervals.
- Source document references.

**Result: 0 discrepancies across 12 observations.**

All 12 observations remain `pending`. This confirms consistency with the reviewed source dataset, not final validation of gas consumption or meter accuracy.

## 5. Consolidated Integration and Validation Results

The private measurement log contains 203 observations from the three reviewed providers.

| Provider | Variables integrated | Observations |
|---|---|---:|
| EDEA | `ELEC_001`, `ELEC_004`, `ELEC_005`, `ELEC_007` | 156 |
| Camuzzi | `GAS_003`, `GAS_004` | 12 |
| OSSE | `WATER_001`, `WATER_002`, `WATER_004` | 35 |
| **Total** | | **203** |

The integration checks confirmed:

- 203 observations in the private measurement log.
- No duplicated observation IDs.
- No missing essential fields in the structural review.
- All 203 observations remain `pending`.
- Zero discrepancies in the EDEA, Camuzzi, and OSSE source cross-checks.

These checks establish consistency between the reviewed source datasets and the integrated observations. They do not constitute final approval of every observation or independent verification of utility meter accuracy.

## 6. Data Interpretation and Limitations

- Nominal invoice amounts do not establish payment.
- Fixed monthly tariffs do not provide evidence of physical water consumption.
- No cubic-meter observations were created because the reviewed OSSE invoices do not report physical consumption.
- Nominal amount variations must not be interpreted as inflation-adjusted costs or changes in physical water use.
- Invoice billing labels are retained as period labels; they are not treated as physical measurement intervals.
- EDEA's `csv_importe_ars` field remains excluded because its meaning has not been established.
- Camuzzi consumption eligibility remains unresolved for the transition and preliminary new-meter periods.
- Old-meter Camuzzi readings are excluded from quantitative consumption analysis.
- No unsupported observation dates, reading intervals, or historical receipt dates were inferred.
- Historical documentary gaps remain unfilled; no interpolation was performed.

## 7. Data Protection

The private document receipt log is stored at:

`data/case-study-001/source-documents/document-control/document-receipt-log.csv`

The private invoice record register is stored at:

`data/case-study-001/source-documents/document-control/invoice-record-register.csv`

The private measurement log is stored at:

`data/case-study-001/private/measurement-log.csv`

Private operational records and original source documents remain outside version control.

The document receipt log identifies distinct source files. The invoice record register identifies individual invoices or installment invoices and references their source files through `document_id`.

Historical email receipt dates are not reconstructed where supporting evidence is unavailable.

## 8. Deliverables and Current State

- `document-receipt-log.csv` — Private; source-file-level register initialized
- `invoice-record-register.csv` — Private; invoice-level register initialized
- `document-collection-protocol.md` — Draft
- `data-validation-rules.md` — Draft
- `measurement-log.csv` — Private; 203 observations integrated
- `sprint47-report.md` — In progress

### Integration status

- OSSE: 35 observations; source cross-check completed.
- EDEA: 156 observations; source cross-check completed.
- Camuzzi: 12 date observations; source cross-check completed.
- All observations remain pending review.

## 9. Methodological Boundary

This sprint establishes an operational structure for document collection, observation recording, and selective historical integration.

The integration improves traceability and consistency with the reviewed source datasets. It does not prove payment, establish unavailable physical consumption, certify meter accuracy, independently verify all original invoices, or demonstrate household energy or water performance.
