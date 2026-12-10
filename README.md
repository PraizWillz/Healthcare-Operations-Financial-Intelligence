# Healthcare Operations & Financial Intelligence Dashboard

**AnalystLab Africa — Experience Lab Internship | Week 3, Track A (Data Analytics)**

A Power BI healthcare operations dashboard supported by independent Python/Pandas analysis and validation. The project examines historical encounter activity, patient flow, recorded claim costs, payer coverage, and procedure utilisation to support operational and financial decision-making.

![Power BI Executive Overview](06_Dashboard_Screenshots/03_Executive_Overview.png)

## Business problem

Healthcare operations and finance teams need a reliable view of historical service demand, encounter duration, recorded costs, payer coverage, and procedure workload. The project translates five related operational tables into an interactive reporting model, with independently checked metrics and actionable recommendations.

## Tools and methodology

- **Power BI Desktop:** interactive dashboard, Power Query preparation, relationships and DAX measures.
- **Python / Pandas (Jupyter):** data quality assessment, independent KPI calculations, grouped analysis and filter validation.
- **Excel and PDF:** KPI definitions, reporting and validation documentation.
- **Source data:** AnalystLab Africa healthcare CSV pack and data dictionary. The SQL reference questions were reviewed; the optional database setup script was not executed.

The source data were inspected for missingness, duplicate records, key integrity, valid timestamps, negative amounts and other consistency issues. Five operational tables (Encounters, Patients, Procedures, Payers and Organizations) and a DateTable support reporting through one-to-many relationships; procedures are filtered by the associated encounter. Eighteen DAX measures were defined and checked against independently calculated Python results.

## Dashboard pages

1. [Executive Overview](06_Dashboard_Screenshots/03_Executive_Overview.png) — headline measures and annual trends.
2. [Encounter Trends & Patient Flow](06_Dashboard_Screenshots/04_Encounter_and_Patient_Flow.png) — monthly activity, encounter class, duration and prolonged encounters.
3. [Financial & Claim Cost Analysis](06_Dashboard_Screenshots/05_Financial_Analysis.png) — claim totals and mean claim costs by class.
4. [Payer Coverage Analysis](06_Dashboard_Screenshots/06_Payer_Coverage_Analysis.png) — coverage rates, zero coverage and payer differences.
5. [Procedure Utilisation Analysis](06_Dashboard_Screenshots/07_Procedure_Utilisation.png) — procedure frequency and base costs.

The working dashboard supports Year, Encounter Class and Payer slicers. The public screenshots are static previews.

## Key findings

| Metric | Result |
|---|---:|
| Recorded encounters | 27,891 |
| Distinct patients with encounters | 974 |
| Procedure records | 47,701 |
| Average encounter duration | 7.27 hours |
| Encounters lasting over 24 hours | 75 (0.27%) |
| Total recorded claim cost | 101,514,375.52 |
| Total recorded payer coverage | 31,097,506.99 |
| Payer coverage rate | 30.63% |
| Zero-coverage encounters | 13,586 (48.71%) |
| Average procedure base cost | 2,212.06 |

All financial amounts are in dataset monetary units; the source currency is unconfirmed.

- **Demand:** ambulatory encounters accounted for 44.95% of encounters; 2014 had the highest recorded annual volume (3,885).
- **Anomaly:** February 2014 recorded 1,179 encounters involving 269 patients, with no duplicate encounter IDs. The cause is unknown.
- **Patient flow:** inpatient encounters averaged 36.84 hours and accounted for 58 of the 75 encounters lasting more than 24 hours.
- **Coverage:** recorded payer coverage represented 30.63% of total claims. Zero coverage is not necessarily uninsured status or a denied claim.
- **Procedure costs:** electrical cardioversion occurred 1,383 times, with a combined base cost of 35,824,002 monetary units. ICU admission led the mean-cost ranking but had only five occurrences; the analysis also applied a sensitivity threshold of at least ten procedures.

## Validation

All 18 baseline KPI values and 42 numerical filter-scenario results (seven metrics for the unfiltered baseline and five filtered scenarios) were independently reproduced from the source CSVs. The five filter tests were corroborated by supplied Power BI screenshots. Abbreviated financial cards were compared at their displayed precision.

The investigation identified a fixed-decimal rounding discrepancy: the original Power BI average procedure cost displayed 2,212.07, while Python produced 2,212.064967 (2,212.06 to two decimals). The revised calculation converts the summed base cost to DOUBLE before division. The [corrected dashboard](06_Dashboard_Screenshots/07_Procedure_Utilisation.png) confirms 2,212.06 in both the KPI card and matrix total.

Selected evidence: [18-KPI Python validation](06_Dashboard_Screenshots/08_Python_KPI_Validation.png) and [filter validation results](06_Dashboard_Screenshots/11_Python_Filter_Validation.png).

## Recommendations

1. Investigate zero-coverage patterns and source payer coding before interpreting the coverage gap as a payment problem.
2. Investigate the February 2014 spike and use monthly ambulatory trends to inform demand and capacity planning.
3. Review inpatient flow exceptions using the prolonged-encounter evidence, while considering clinical context and discharge processes.
4. Review recurring high-cost procedures using both frequency and total base costs, not mean cost alone.
5. Confirm source currency and data definitions and maintain repeatable quality checks before wider use.

## Deliverables

| Document | Link |
|---|---|
| Detailed business report | [PDF](05_Reports/Healthcare_Business_Analysis_Report.pdf) |
| Executive summary | [PDF](05_Reports/Healthcare_Executive_Summary.pdf) |
| Data quality assessment | [PDF](05_Reports/Healthcare_Data_Quality_Assessment.pdf) |
| KPI definitions | [XLSX](05_Reports/Healthcare_KPI_Definitions.xlsx) |

The complete independent validation report, working PBIX, notebook and source files are maintained in the private project/submission folder rather than this public portfolio package.

## Reproduction and limitations

With authorised access to the original data pack, load the CSVs into the private project, run the data-quality and independent validation notebook, and use the KPI definition sheet to reproduce the DAX measures. The full private submission contains the working dashboard, notebook and detailed validation evidence. No clinical claims or treatment recommendations are made.

The dataset covers one organisation; encounter starts range from January 2011 through early February 2022, making 2022 a partial year. Missing reason fields limit causal interpretation. Recorded claim amounts are not realised revenue, and uncovered claims are not proven patient payments. Patient counts are distinct in each filter context and cannot be added across overlapping slices.

## Privacy and attribution

Source: AnalystLab Africa Week 3 Batch G Assignment (Track A) and supplied healthcare analytics data pack. This repository presents aggregate analytical outputs; raw patient-level data, database setup SQL and any PBIX/notebook containing underlying identifiable data are excluded from public publication unless explicitly authorised and reviewed for privacy. This is an educational, descriptive analytics project.
