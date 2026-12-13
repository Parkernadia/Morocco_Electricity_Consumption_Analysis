# Morocco Electricity Consumption and Environmental Factors Analysis

## Project Overview

This project explores electricity consumption patterns across three geographical zones in Morocco and examines their relationships with environmental factors.

It was completed as part of the AnalystLab Africa Experience Lab Internship Programme, Week 5 – Track 1: Data Analytics.

## Business Objectives

- Compare recorded electricity consumption across three zones.
- Identify hourly, weekday and monthly consumption patterns.
- Examine associations between consumption and environmental variables.
- Identify patterns that may support electricity demand planning.
- Develop practical, evidence-based recommendations.

## Dataset

The dataset contains 52,416 observations recorded at 10-minute intervals.

**Period:** January 1 – December 30, 2017

**Original fields:** Datetime, Temperature, Humidity, WindSpeed, GeneralDiffuseFlows, DiffuseFlows and electricity consumption readings for Zones 1, 2 and 3.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly

## Project Structure

```text
Morocco_Electricity_Consumption_Analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── morocco_electricity_analysis.ipynb
│
├── charts/
│
├── report/
│   ├── data_quality_report.md
│   ├── executive_summary.md
│   └── Morocco_Electricity_Analysis_Report.pdf
│
├── documentation/
│
├── README.md
└── .gitignore
```

## Methodology

1. Loaded and inspected the original dataset and data dictionary.
2. Checked missing values, duplicates, timestamp validity and recording intervals.
3. Converted timestamps and created time-based analytical fields.
4. Examined descriptive statistics and potential outliers.
5. Compared consumption patterns by zone, hour, weekday and month.
6. Examined correlations between recorded consumption and environmental variables.
7. Created static and interactive visualizations.

## Key Findings

- Zone 1 recorded the highest average consumption (32,344.97), followed by Zone 2 (21,042.51) and Zone 3 (17,835.41).
- All three zones recorded their highest hourly averages at 8 PM.
- Zones 1 and 2 recorded their lowest hourly averages at 6 AM; Zone 3 recorded its lowest at 7 AM.
- Zones 1 and 2 peaked in August, while Zone 3 peaked in July.
- Temperature had the strongest positive correlation with consumption across all three zones.
- Humidity was negatively correlated with consumption in all three zones.

## Recommendations

1. Investigate evening demand peaks and consider demand-management measures.
2. Review operational plans ahead of the observed July–August increases.
3. Use zone-specific monitoring because consumption patterns differ across the three zones.

## Limitations

- The dataset ends on December 30, 2017, and does not include December 31.
- The precise physical interpretation of the diffuse-flow fields requires verification.
- The measurement basis of the consumption readings has not been independently established. Findings therefore focus on recorded values and averages rather than annual energy totals.
- Correlations do not establish causation.
- Potential statistical outliers were retained pending further investigation.

## Reproducibility

The cleaned dataset is saved in `data/processed/`. The Jupyter notebook contains the data preparation, analysis and visualization steps.

The original datasets should be placed in `data/raw/` before running the notebook.

## Author

Nadia Parker
