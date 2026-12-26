# Sprint 49 Report — Camuzzi Gas Formula Verification and Reconciliation

## 1. Objective

Advance the Camuzzi documentary review established in Sprint 48 by examining the consumption calculation published on the reverse side of the invoices, recalculating consumption using invoice-printed inputs, and reconciling the results with historical consumption and installment values.

The sprint also reviewed the provenance of previously stored extended-precision correction factors.

This work improves calculation traceability. It does not constitute final validation of the gas consumption series or independent verification of meter accuracy.

## 2. Scope

The analytical review covered six billing periods:

- 2025-06
- 2026-01
- 2026-02
- 2026-03
- 2026-04
- 2026-05

The formula verification focused on the three periods for which replacement-meter readings and invoice-printed calculation inputs were available:

- 2026-03: meter transition period.
- 2026-04: preliminary replacement-meter observation.
- 2026-05: preliminary replacement-meter observation.

The source material included the twelve billing installment PDFs and the meter replacement notice previously registered in Sprint 48.

The following analytical files were reviewed or updated:

- `gas-invoice-verification.csv`
- `camuzzi-invoice-line-items.csv`
- `indicator-catalog.csv`

The source documents and private Camuzzi analytical CSV files remain under the ignored `source-documents` directory. The indicator catalog is maintained separately in the version-controlled documentation tree.

## 3. Published Camuzzi Calculation Formula

The reverse side of the reviewed March, April, and May 2026 invoices publishes the formula used to calculate billed gas consumption:

`Consumption (m3) = Registered volume × Correction factor × Calorific value / 9300`

The formula and divisor were visually reviewed on page 2 of each invoice.

The corresponding page 1 records provide the printed registered volume, correction factor, calorific value, historical consumption, and installment values.

The formula structure is therefore supported by the reviewed source documents.

The invoices do not explicitly establish, in the reviewed formula section, whether the final displayed consumption is rounded or truncated to two decimal places.

## 4. Recalculation Using Invoice-Printed Inputs

The three replacement-meter-related periods were recalculated using only the inputs printed on the invoices.

| Billing period | Registered volume (m3) | Printed correction factor | Calorific value (kcal) | Recalculated consumption (m3) | Historical invoice consumption (m3) |
|---|---:|---:|---:|---:|---:|
| 2026-03 | 121 | 1.03490 | 9352 | 125.923071 | 125.92 |
| 2026-04 | 905 | 1.03491 | 9537 | 960.461579 | 960.46 |
| 2026-05 | 904 | 1.03491 | 9651 | 970.868434 | 970.86 |

The recalculated values are retained to six decimal places to avoid imposing an unsupported decimal presentation convention.

At two decimal places:

- March: both conventional rounding and truncation produce 125.92 m3.
- April: both conventional rounding and truncation produce 960.46 m3.
- May: conventional rounding produces 970.87 m3, while truncation produces 970.86 m3.

Truncation is compatible with all three reviewed historical invoice values. However, this observation does not independently establish Camuzzi's official decimal handling policy.

## 5. Extended-Precision Correction Factor Provenance

The existing `correction_factor` field contains the following extended-precision values:

| Billing period | Previously stored factor | Factor printed on invoice |
|---|---:|---:|
| 2026-03 | 1.03490121 | 1.03490 |
| 2026-04 | 1.03491905 | 1.03491 |
| 2026-05 | 1.03491904 | 1.03491 |

Searches across the current project files did not identify an independent source for these extended-precision values.

A Git history search using `git log -S` also returned no matching commits for the three values in the verification CSV.

These searches do not establish that the values are incorrect. Their origin and derivation remain undocumented.

The existing values were preserved without modification. New fields were added to distinguish the invoice-printed inputs and the recalculation based on those inputs.

The `correction_factor_source_status` field refers to the provenance of the previously stored extended-precision factor in `correction_factor`. It does not indicate that the invoice-printed factor lacks documentary support.

## 6. Installment Reconciliation

The twelve invoice line-item records were reviewed and retained.

The fields have distinct meanings:

- `gas_consumption_line_m3`: consumption shown in the itemized Gas Consumption charge.
- `installment_consumption_m3`: volume shown in the individual installment footer.

The two values must not be conflated or summed indiscriminately.

| Billing period | Gas consumption line per invoice (m3) | Installment 1 (m3) | Installment 2 (m3) | Installment total (m3) | Historical consumption (m3) |
|---|---:|---:|---:|---:|---:|
| 2026-03 | 62.96 | 62.96 | 62.96 | 125.92 | 125.92 |
| 2026-04 | 480.22 | 480.22 | 480.23 | 960.45 | 960.46 |
| 2026-05 | 485.43 | 485.43 | 485.43 | 970.86 | 970.86 |

The April 2026 period retains a documented difference of 0.01 m3 between historical invoice consumption and the sum of its two installment values.

No adjustment was introduced to force agreement between these values.

## 7. Analytical Eligibility and Limitations

The existing analytical statuses and eligibility classifications were preserved.

- **2025-06, 2026-01 and 2026-02:** documentary-only records associated with the previous meter. Unchanged meter readings do not establish zero actual consumption.
- **2026-03:** transition period containing records from both the previous and replacement meters. It remains excluded from the regular replacement-meter series pending review.
- **2026-04 and 2026-05:** preliminary replacement-meter observations. They remain pending validation.

The following limitations remain:

1. The physical accuracy of the meters has not been independently established.
2. The provenance of the previously stored extended-precision correction factors remains unverified.
3. The official decimal rounding or truncation convention has not been independently established.
4. The April historical-consumption versus installment-total difference of 0.01 m3 remains unresolved.
5. Only two consecutive preliminary replacement-meter periods are currently available.
6. The formula verification does not independently establish the accuracy of the meter readings or the contractual application of the calculation.

## 8. Dataset and Indicator Updates

The `gas-invoice-verification.csv` file was extended with:

- `invoice_printed_correction_factor`
- `correction_factor_source_status`
- `calculated_consumption_printed_factor_m3`

The previous `correction_factor` and `calculated_consumption_m3` values were preserved.

The `gas_consumption_reconciliation` indicator in `indicator-catalog.csv` was updated to reference the recalculation using invoice-printed inputs while retaining the historical calculation as an unverified value.

Its availability remains `Partially available` and its status remains `Pending`.

The twelve invoice line-item records were not modified during this update.

## 9. Conclusion

Sprint 49 established documentary support for the Camuzzi consumption formula and produced reproducible recalculations using the inputs printed on the March, April, and May 2026 invoices.

The review also identified that previously stored extended-precision correction factors have no independently identified provenance in the current project files or the searched Git history.

Installment reconciliation confirms agreement for March and May, while April retains a 0.01 m3 difference between historical consumption and installment totals.

The results improve traceability and calculation reproducibility but do not constitute final validation of the replacement-meter gas consumption series.

Further validation requires clarification of the extended-precision factors, decimal presentation convention, and the remaining documentary discrepancy.

## 10. Sprint Status

**Documentary formula review:** Completed.

**Invoice-input recalculation:** Completed for March, April, and May 2026.

**Installment reconciliation:** Completed for the twelve reviewed invoice records.

**Extended-precision factor provenance review:** Completed; provenance remains unresolved.

**Replacement-meter series validation:** Pending.

**Final analytical approval:** Pending.

