# Sprint 45 — Energy Baseline: Data Readiness & Evidence Mapping

## 1. Sprint objective

Extend the energy baseline documentation beyond the historical electricity dataset by identifying, classifying, and assessing the available evidence for electricity, natural gas, water supply, and sanitation.

The objective was to establish:

- Which resource-related records are currently available.
- Which values are documented, calculated, preliminary, or pending validation.
- What the existing evidence can reliably support.
- Which physical measurements and documentary sources are still required.
- The conditions that must be met before developing broader consumption, efficiency, savings, or resource-autonomy scenarios.

This sprint focused on evidence readiness and methodological consistency. It did not attempt to establish a complete physical characterization of household resource consumption.

## 2. Scope of work

The sprint covered:

- Synchronization of the analytical framework with Sprint 44 verification results.
- Review of available Camuzzi natural gas invoices.
- Documentary assessment of the gas meter replacement and transition period.
- Review of twelve OSSE monthly invoices for 2026.
- Expansion of the evidence matrix to include gas, water supply, and sanitation.
- Expansion of the indicator catalog.
- Definition of additional evidence requirements and analytical limitations.
- Protection of detailed household source records in local storage.

No changes were made to the original electricity-consumption dataset or EcoBuild Insight calculation formulas.

## 3. Deliverables

The following project records were created or updated:

- `analytical-framework.md`
- `evidence-matrix.md`
- `gas-data-methodology.md`
- `indicator-catalog.csv`

The indicator catalog now contains 21 indicators, preserving the 12 original entries and adding nine resource-related indicators.

Detailed household-level gas verification records and OSSE billing analysis are maintained separately in protected local storage. They are not included in the public documentation.

## 4. Electricity evidence status

The existing electricity baseline remains the most developed resource dataset.

Current documented evidence includes:

- 39 unique consumption periods.
- 78 billing installment records.
- 85 recovered PDF files, including repeated copies.
- 17,089 kWh of recorded consumption across documented periods.
- Six selected periods covered by targeted invoice-level verification.

The six selected periods were checked against invoice consumption and printed meter-reading arithmetic.

This verification remains targeted and does not constitute a complete audit of the historical dataset. The remaining 33 documented periods have not been covered by the same verification procedure.

Historical coverage gaps remain. Missing periods are not interpolated or interpreted as zero consumption.

Electricity invoice amounts also remain nominal historical values. The available evidence does not establish a consistently comparable effective electricity cost per kWh.

## 5. Natural gas evidence assessment

The available Camuzzi documentation covers six selected billing periods represented by twelve installment invoices.

The review identified three distinct analytical categories:

| Evidence category | Reviewed periods | Analytical treatment |
|---|---:|---|
| Previous meter | 3 | Documentary evidence only; excluded from quantitative consumption indicators |
| Meter transition | 1 | Kept separate from the regular replacement-meter series |
| Replacement meter | 2 | Preliminary quantitative evidence requiring further validation |

Repeated unchanged readings and reported historical meter problems make the previous-meter series unreliable for quantitative baseline reconstruction.

Reported zero billed consumption from the previous meter is not interpreted as proof of zero actual consumption.

The transition period contains records from both meters and is therefore excluded from the regular replacement-meter series pending further clarification.

The two subsequent replacement-meter periods provide a preliminary starting point for future gas-consumption analysis. They are insufficient to establish a robust consumption trend.

The review also compared formula-derived consumption, utility-reported historical consumption, and installment values. Small differences were identified and preserved as documented discrepancies rather than silently corrected.

The calculation methodology and analytical eligibility rules are documented in `gas-data-methodology.md`.

Invoice issuance does not establish payment status.

## 6. Water supply and sanitation evidence assessment

The reviewed OSSE documentation consists of twelve monthly invoices covering January through December 2026.

The invoices identify a fixed monthly tariff and include billing concepts related to water service, sewer service, and stormwater drainage.

The available documentation supports an economic analysis of nominal billed amounts, subject to the following limitations:

- The invoices do not provide meter readings or physical water volume in cubic metres.
- Changes in nominal invoice amounts cannot be interpreted as changes in physical water consumption.
- The billed amount includes multiple service and administrative concepts.
- The documentation does not independently establish payment.
- Sewer and stormwater billing concepts do not establish the property's infrastructure configuration, wastewater volumes, or management arrangements.

Consequently, the project can document the existence of the reviewed billing records and calculate nominal invoice indicators, but cannot currently establish physical water consumption or wastewater volumes.

## 7. Evidence matrix and indicator catalog

The evidence matrix was expanded to cover four resource dimensions:

- Electricity.
- Natural gas.
- Water supply.
- Sanitation and wastewater.

It also identifies evidence requirements related to household occupancy, electrical equipment, heating and cooling, indoor conditions, building characteristics, interventions, renewable generation, energy storage, and water autonomy.

The indicator catalog now contains 21 unique indicators.

The nine additional indicators cover:

- Documented gas billing periods.
- Replacement-meter observations.
- Meter-transition periods.
- Gas consumption reconciliation.
- Documented water billing periods.
- Total nominal OSSE billed amount.
- Average monthly nominal OSSE billed amount.
- Nominal OSSE invoice amount variation.
- Physical water consumption.

The catalog distinguishes calculable indicators from preliminary and pending indicators.

Physical water consumption remains unavailable because the reviewed OSSE invoices contain no volumetric measurements.

The twelve original indicators were checked against the previous catalog and preserved without changes.

## 8. Methodological safeguards and data protection

The sprint reinforces the following principles:

- Utility-reported values must remain distinguishable from independent measurements.
- Calculated values must not overwrite original source values.
- Billing periods must not automatically be interpreted as calendar months.
- Installment invoices must not be counted as independent consumption periods.
- Invoice issuance must not be interpreted as proof of payment.
- Missing information must not be interpreted as zero consumption or absence of a service.
- Preliminary observations must not be presented as established trends.
- Nominal billing amounts must not be interpreted as physical consumption.
- Technical conclusions and proposed modifications require appropriate professional validation.

Original Camuzzi, EDEA, and OSSE source documents and detailed household records remain in protected local storage.

Public project documentation uses anonymized references and avoids exposing personal identifiers, meter readings, and detailed household-level records.

## 9. Current analytical readiness

The evidence currently supports:

- Limited historical electricity analysis, with six selected periods verified at invoice level.
- Partial documentary assessment of natural gas, with the previous-meter series excluded from quantitative baseline calculations.
- Preliminary replacement-meter gas observations requiring additional consecutive records.
- Economic analysis of nominal OSSE billing amounts.
- Documentation of water and sanitation billing without physical volumetric consumption data.

The evidence does not yet support:

- Complete household energy consumption attribution.
- Reliable gas consumption trend analysis.
- Physical water consumption calculations.
- Wastewater volume or sanitation performance assessment.
- Complete resource-autonomy calculations.
- Causal claims about efficiency improvements or intervention performance.

The broader household energy and water analysis therefore remains at the data-readiness stage.

## 10. Recommended next steps

1. Continue collecting consecutive replacement-meter gas invoices and validate future readings.
2. Preserve the transition-period records separately until their treatment is clarified.
3. Investigate whether reliable volumetric water measurements can be obtained or introduced.
4. Document household occupancy, major energy-consuming equipment, and relevant operating schedules.
5. Collect building characteristics and technical documentation required for energy-demand assessment.
6. Identify existing energy, water, and sanitation infrastructure through appropriate documentation and inspection.
7. Define a practical measurement plan before developing savings, efficiency, or autonomy scenarios.
8. Keep the evidence matrix, indicator catalog, and analytical framework synchronized as new records are incorporated.

## 11. Sprint conclusion

Sprint 45 established a broader documentary structure for the energy and resource baseline of TinyWiki Case Study #001.

The project now distinguishes the available electricity, natural gas, water, and sanitation evidence while documenting the limitations that prevent a complete physical characterization of household resource consumption.

The most important outcome is the explicit separation of documented facts, preliminary observations, calculated indicators, nominal billing information, and pending measurements.

The work provides a more reliable foundation for subsequent data collection and analytical development without overstating the quality or completeness of the available evidence.

No changes were made to the original electricity-consumption dataset or EcoBuild Insight calculation formulas.

---

**Project:** TinyWiki — Case Study #001  
**Sprint:** 45  
**Focus:** Energy baseline data readiness and evidence mapping  
**Status:** Draft — pending review and publication