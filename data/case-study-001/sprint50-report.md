# Sprint 50 Report — Camuzzi Replacement-Meter Gas Series Validation

## 1. Objective

Extend the analytical review of the Camuzzi gas consumption records by examining the continuity of the replacement meter series, recalculating consumption using invoice-printed inputs, and assessing the available documentary reconciliation.

The sprint extends the review through billing-period label 06/26.

This work improves documentary traceability and analytical consistency. It does not constitute final validation of gas consumption or independent verification of physical meter accuracy.

## 2. Scope

The review covered the following periods:

- 2026-03: meter transition period.
- 2026-04: preliminary replacement-meter observation.
- 2026-05: preliminary replacement-meter observation.
- 2026-06: preliminary replacement-meter observation, corresponding to billing-period label 06/26.

For billing-period label 06/26, the actual meter-reading interval is 2026-09-30 to 2026-11-30. The label does not indicate that the consumption occurred during calendar June 2026.

The following private analytical and documentary-control files were updated or reviewed:

- `gas-invoice-verification.csv`
- `camuzzi-invoice-line-items.csv`
- `document-receipt-log.csv`
- `invoice-record-register.csv`

The version-controlled indicator catalog was updated separately:

- `indicator-catalog.csv`

The source documents and private Camuzzi analytical CSV files remain under the ignored `source-documents` directory.

## 3. Replacement-Meter Reading Continuity

The replacement meter is identified as DAE 787.

The reviewed readings form the following consecutive sequence:

| Billing period | Reading start | Reading end | Registered volume (m3) |
|---|---:|---:|---:|
| 2026-03 | 0 | 121 | 121 |
| 2026-04 | 121 | 1026 | 905 |
| 2026-05 | 1026 | 1930 | 904 |
| 2026-06 | 1930 | 2663 | 733 |

The ending reading of each period matches the starting reading of the following period.

The cumulative registered volume across these records is 2,663 m3, corresponding to the difference between the initial reading of 0 and the final reading of 2,663.

This establishes arithmetic continuity between the recorded readings. It does not independently establish physical meter accuracy or prove that registered volume is identical to billed consumption.

The meter replacement took place on 2026-05-21, according to the user's confirmation of the completed replacement. The March 2026 reading interval includes the transition between the previous meter and DAE 787 and remains analytically separate from the regular replacement-meter observations.

## 4. Published Consumption Formula and Recalculation

The reviewed Camuzzi invoices publish the following formula:

`Consumption (m3) = Registered volume × Correction factor × Calorific value / 9300`

The formula was previously reviewed on the reverse side of the March, April, and May 2026 invoices. The June billing-period invoice also provides the formula.

The recalculations below use the correction factor and calorific value printed on each invoice.

| Billing period | Registered volume (m3) | Printed correction factor | Calorific value (kcal) | Recalculated consumption (m3) | Historical consumption (m3) |
|---|---:|---:|---:|---:|---:|
| 2026-03 | 121 | 1.03490 | 9352 | 125.923071 | 125.92 |
| 2026-04 | 905 | 1.03491 | 9537 | 960.461579 | 960.46 |
| 2026-05 | 904 | 1.03491 | 9651 | 970.868434 | 970.86 |
| 2026-06 | 733 | 1.03491 | 9534 | 777.676109 | 777.67 |

The recalculated values are retained to six decimal places. No unsupported decimal presentation convention has been imposed.

At two decimal places:

- 2026-03: conventional rounding and truncation both produce 125.92 m3.
- 2026-04: conventional rounding and truncation both produce 960.46 m3.
- 2026-05: conventional rounding produces 970.87 m3; truncation produces 970.86 m3.
- 2026-06: conventional rounding produces 777.68 m3; truncation produces 777.67 m3.

Truncation is compatible with the historical invoice values for the reviewed periods. This does not independently establish Camuzzi's official decimal handling policy.

The previously stored extended-precision correction factors remain of unverified provenance. The invoice-printed factors are recorded separately and are supported by the reviewed invoices.

## 5. Installment Reconciliation

The invoice line-item dataset contains 13 reviewed invoice records, including the first installment for billing-period label 06/26.

The fields retain distinct meanings:

- `gas_consumption_line_m3`: consumption shown in the itemized Gas Consumption charge.
- `installment_consumption_m3`: volume shown in the individual installment footer.

The available period-level reconciliation is:

| Billing period | Historical consumption (m3) | Installment 1 (m3) | Installment 2 (m3) | Installment total (m3) |
|---|---:|---:|---:|---:|
| 2026-03 | 125.92 | 62.96 | 62.96 | 125.92 |
| 2026-04 | 960.46 | 480.22 | 480.23 | 960.45 |
| 2026-05 | 970.86 | 485.43 | 485.43 | 970.86 |
| 2026-06 | 777.67 | 388.83 | Pending | Pending |

The April 2026 difference of 0.01 m3 between historical consumption and the sum of installment values remains documented and unadjusted.

For billing-period label 06/26:

- The reviewed invoice is installment 1 of 2.
- The first installment reports 388.83 m3.
- The historical consumption reported by Camuzzi is 777.67 m3.
- The second installment had not been issued or made available as of 2026-12-29, according to the user's confirmation.
- The installment total therefore remains incomplete.

The first installment must not be interpreted as the total consumption for the period. No second installment record has been fabricated or inferred.

## 6. Analytical Eligibility

The existing eligibility classifications remain unchanged:

- **2025-06, 2026-01 and 2026-02:** documentary-only records associated with the previous meter. Unchanged meter readings do not establish zero actual consumption.
- **2026-03:** transition period involving the previous and replacement meters. Excluded from the regular replacement-meter series pending review.
- **2026-04 and 2026-05:** preliminary replacement-meter observations pending validation.
- **2026-06:** preliminary replacement-meter observation pending validation. Its installment reconciliation is additionally incomplete because the second installment has not yet been issued or made available.

The replacement-meter reading sequence is arithmetically continuous across March through the billing period labeled 06/26. This does not remove the separate transition-period classification for March.

## 7. Limitations and Open Issues

The following limitations remain:

1. The physical accuracy of the previous and replacement meters has not been independently established.
2. The provenance of previously stored extended-precision correction factors remains unverified.
3. The official decimal rounding or truncation convention has not been independently established.
4. The April 2026 difference of 0.01 m3 between historical consumption and installment totals remains unresolved.
5. The second installment for billing-period label 06/26 was not issued or made available as of 2026-12-29. Its installment reconciliation remains incomplete.
6. The March transition period remains excluded from the regular replacement-meter series.
7. Formula recalculation does not independently establish the accuracy of meter readings or the contractual application of the calculation.
8. Arithmetic continuity of recorded meter readings does not by itself establish the accuracy of the meter or the completeness of billing documentation.

## 8. Dataset and Indicator Updates

The gas verification dataset was extended from six to seven billing-period records by adding billing-period key `2026-06`.

The new record preserves:

- Actual reading interval: 2026-09-30 to 2026-11-30.
- Meter identifier: DAE 787.
- Reading sequence: 1930 to 2663.
- Registered volume: 733 m3.
- Invoice-printed correction factor: 1.03491.
- Calorific value: 9534 kcal.
- Recalculated consumption using printed inputs: 777.676109 m3.
- Historical consumption reported by Camuzzi: 777.67 m3.
- First installment: 388.83 m3.
- Second installment and installment total: blank pending the second invoice.

The new record uses `pending_second_installment` as its verification status and retains `preliminary_new_meter_series_pending_validation` as its analytical eligibility.

The indicator catalog was updated to document the incomplete installment reconciliation for billing-period label 06/26.

The indicator availability remains `Partially available` and its status remains `Pending`.

The previous extended-precision correction-factor values were not overwritten.

## 9. Conclusion

Sprint 50 extended the Camuzzi replacement-meter review through billing-period label 06/26.

The recorded DAE 787 readings form an arithmetically continuous sequence across the reviewed periods, from 0 to 2,663 m3. Formula recalculations using invoice-printed inputs were retained for the March, April, May, and June billing-period records.

The review confirms that the historical consumption values are compatible with truncation to two decimal places for the four recalculated periods, but the official decimal convention remains unverified.

Installment reconciliation remains complete for March and May, retains the documented 0.01 m3 difference for April, and is incomplete for billing-period label 06/26 because the second installment has not yet been issued or made available.

The replacement-meter series remains preliminary and pending validation. The results improve traceability and arithmetic consistency but do not constitute final analytical approval or independent verification of meter accuracy.

## 10. Sprint Status

**Replacement-meter reading continuity review:** Completed for the recorded sequence through billing-period label 06/26.

**Invoice-input formula recalculation:** Completed for March, April, May, and June billing-period records.

**Installment reconciliation:** Completed for March and May; April retains a 0.01 m3 difference; billing-period label 06/26 remains incomplete pending the second installment.

**Extended-precision factor provenance review:** Completed; provenance remains unresolved.

**Replacement-meter series validation:** Pending.

**Final analytical approval:** Pending.
