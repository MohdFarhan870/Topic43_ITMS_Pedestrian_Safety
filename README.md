# Topic 43: Effectiveness of ITMS on Pedestrian Safety in Cities

**Course:** Experiments for Data Analytics and Visualization  
**Assignment topic:** 43 — Effectiveness of ITMS on Pedestrian Safety in Cities  
**Student roll-number seed:** `12413008`  
**Study period:** January 2022–December 2025  
**Dataset:** Reproducibly generated synthetic panel data

> **Important:** This is an instructional simulation. It does not contain observed records from real cities, intersections, police departments, camera deployments or road crashes. All sites, deployments, operational measures and outcomes are synthetic. The statistical estimates must not be interpreted as evidence of actual ITMS effectiveness.

## 1. Project overview

This project demonstrates an end-to-end data analytics workflow for studying the relationship between Intelligent Traffic Management System (ITMS) interventions and pedestrian safety. It uses a synthetic monthly panel of **30 signalised intersections over 48 months**, producing **1,440 intersection-month observations**.

The simulated study compares a no-ITMS control cohort with four deployment cohorts. Treated sites are assigned an illustrative deployment date of **1 January 2024** to support a pre-/post-deployment comparison. The analysis considers pedestrian exposure, severe pedestrian casualties, infrastructure and road-environment indicators, enforcement activity, device uptime and false-alert rates.

## 2. Research objectives

- Examine differences in pedestrian safety outcomes across simulated ITMS deployment cohorts.
- Explore trends in severe pedestrian casualties relative to pedestrian crossing exposure.
- Demonstrate data cleaning, integration, statistical testing and leakage-conscious prediction.
- Identify how operational and infrastructure indicators can be explored alongside safety outcomes.
- Produce reproducible visual summaries and an executive dashboard.

## 3. Repository contents

A suggested GitHub repository layout is:

```text
Topic43-ITMS-Pedestrian-Safety/
├── README.md
├── Topic43_ITMS_Pedestrian_Safety.ipynb
├── topic43_synthetic_dataset.csv
├── topic43_results_summary.csv
├── Topic43_ITMS_Pedestrian_Safety_Report.pdf
├── Topic43_ITMS_Pedestrian_Safety_Report.docx
├── topic43_fig1_quarterly_trend.png
├── topic43_fig2_cohort_distribution.png
├── topic43_fig3_executive_dashboard.png
└── requirements.txt
```

The notebook generates the synthetic dataset, results summary and visualisations in its current working directory. Include the notebook and generated files in the repository so that the submitted work can be reviewed without having to reconstruct the deliverables from screenshots.

## 4. Dataset description

The synthetic panel contains:

- **30** simulated signalised intersections.
- **48** monthly time points, from January 2022 to December 2025.
- **1,440** intersection-month rows.
- A control cohort and four simulated ITMS deployment cohorts.
- Traffic exposure, road/infrastructure, enforcement and ITMS operational indicators.
- Pedestrian fatalities, serious injuries and derived severe-casualty rates.

The primary rate measure is defined as:

\[
\text{Severe-casualty rate} = \frac{\text{Fatalities + Serious injuries}}{\text{Monthly pedestrian crossings}}\times 100,000
\]

The random seed is set to `12413008` so the synthetic data can be regenerated reproducibly. The seed is a reproducibility setting; it does not make the generated observations real.

## 5. Methods implemented

### Data integration and preprocessing

- Harmonise differently named fields from simulated source tables and join on site and month identifiers.
- Remove exact duplicate records and resolve conflicting duplicate site-month readings using the median.
- Impute missing numerical values using area-type medians with a global-median fallback; fill categorical gaps using the mode.
- Audit extreme values using the interquartile-range (IQR) rule and apply the notebook's outlier-handling procedure.
- Demonstrate binning/rolling summaries for noise smoothing and Pearson/Chi-square checks for relationships and redundancy.

### Statistical analysis

- Cohort summaries and pre-/post-deployment comparisons.
- One-way ANOVA on site-level mean severe-casualty rates across the five cohorts.
- Poisson difference-in-differences (DiD) model with site and calendar-month fixed effects, pedestrian-volume exposure offset and standard errors clustered by intersection.

### Data reduction, transformation and prediction

- Robust scaling and two-component Principal Component Analysis (PCA).
- K-means clustering of intersection profiles.
- Decision-tree-based supervised discretisation of the risk index.
- Linear regression as a compact representation of the aggregate monthly trend.
- A dependency-free, level-1 Haar wavelet demonstration.
- Cohort-stratified sampling and OLAP-style roll-up, drill-down, slice, dice and pivot summaries.
- A chronological Random Forest train/test pipeline, with October–December 2025 held out for testing and outcome-derived variables excluded from the feature set.

## 6. Executed results (synthetic data)

The saved results summary reports:

| Metric | Executed result |
|---|---:|
| Intersections | 30 |
| Months | 48 |
| Panel observations | 1,440 |
| Simulated fatalities | 69 |
| Simulated serious injuries | 703 |
| One-way ANOVA p-value | 0.1091 |
| Poisson DiD estimated rate change | −20.6% |
| Poisson DiD p-value | 0.1840 |
| DiD incidence-rate-ratio 95% CI | 0.565–1.116 |
| PCA variance explained by first 2 components | 39.2% |
| Random Forest test MAE | 0.526 |
| Random Forest test R² | −0.073 |

The estimated DiD change is **not statistically significant**: its confidence interval includes an incidence rate ratio of 1 and its p-value is 0.1840. Therefore, this simulated analysis does not establish an ITMS effect. The predictive R² is also negative on the chronological holdout, indicating weak out-of-sample predictive performance for this particular setup.

These figures describe only the generated dataset. They must not be reported as real-world Indian or city-level road-safety statistics.

## 7. Visualisations

The project exports high-resolution figures, including:

1. `topic43_fig1_quarterly_trend.png` — quarterly severe-casualty trends by cohort.
2. `topic43_fig2_cohort_distribution.png` — distribution of site-month rates across deployment cohorts.
3. `topic43_fig3_executive_dashboard.png` — multi-panel executive dashboard combining safety, operational and cluster views.

A monthly trend figure may also be included if generated by the notebook version in the repository.

## 8. Installation and execution

Use Python **3.10 or newer**. From the repository directory, install the dependencies:

```bash
python -m pip install numpy pandas matplotlib seaborn scipy scikit-learn statsmodels jupyter
```

Then open the notebook using JupyterLab, Jupyter Notebook or VS Code and run all cells from top to bottom:

```bash
jupyter lab Topic43_ITMS_Pedestrian_Safety.ipynb
```

The notebook uses the fixed seed `12413008` and does not need to download a dataset from the internet. It writes the generated CSV and PNG outputs to its working directory.

## 9. Limitations and requirements for a real evaluation

This simulation is suitable for demonstrating course methods, but it cannot establish whether ITMS reduces pedestrian fatalities in actual cities. A real empirical study would require, at minimum:

- Verified installation and commissioning dates for each camera/system.
- Geocoded and consistently classified crash records, including severity.
- Pedestrian and vehicle exposure measures over time.
- Stable intersection identifiers and comparable control locations.
- Documentation of concurrent road-safety interventions and reporting changes.
- Sufficient pre- and post-deployment observations and appropriate checks of DiD assumptions.

## 10. Academic integrity and reproducibility

The notebook, dataset and figures are intended to be submitted together. Clearly label the data and findings as synthetic in the report, notebook and presentation. Do not replace the synthetic-data notice with claims about actual ITMS performance. Before final submission, add the student's name, course details and GitHub repository URL to the report cover page.

---

**Project:** Topic 43 — Effectiveness of ITMS on Pedestrian Safety in Cities  
**Reproducibility seed:** `12413008`
