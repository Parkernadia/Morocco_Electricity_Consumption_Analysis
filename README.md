# Morocco Electricity Consumption and Environmental Factors Analysis

## Project Overview

This project explores electricity consumption patterns across three geographical zones in Morocco and examines their relationships with environmental variables.

It was completed as part of the **AnalystLab Africa Experience Lab Internship Programme – Week 5, Track 1: Data Analytics**.

The analysis focuses on identifying consumption trends, comparing zone-level patterns, exploring environmental associations, and developing insights that may support electricity demand planning.

## Business Objectives

- Compare recorded electricity consumption across three zones.
- Identify hourly, weekday, and monthly consumption patterns.
- Examine relationships between electricity consumption and environmental variables.
- Identify trends that may support demand planning.
- Develop practical, evidence-based recommendations.

## Dataset

The original dataset contains **52,416 observations** recorded at 10-minute intervals.

- **Period:** January 1 – December 30, 2017
- **Geographical coverage:** Three electricity consumption zones
- **Original variables:** Datetime, Temperature, Humidity, WindSpeed, GeneralDiffuseFlows, DiffuseFlows, and electricity consumption readings for Zones 1, 2, and 3.

The data dictionary was also reviewed as part of the analysis.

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
│   └── processed/
│       └── morocco_electricity_cleaned.csv
│
├── notebooks/
│   └── morocco_electricity_analysis.ipynb
│
├── charts/
│   ├── environmental_correlations.png
│   ├── hourly_consumption.png
│   ├── monthly_consumption.png
│   ├── weekday_consumption.png
│   └── interactive_hourly_consumption.html
│
├── report/
│   ├── data_quality_report.md
│   ├── executive_summary.md
│   └── Morocco_Electricity_Analysis_Report.pdf
│
├── .gitignore
└── README.md
```

**Note:** The original raw datasets are excluded from the GitHub repository. Place the source CSV files in `data/raw/` locally before rerunning the notebook.

## Methodology

The project followed these stages:

1. **Data inspection:** Examined the dataset structure, variables, and data dictionary.
2. **Data quality assessment:** Checked missing values, duplicate records, timestamp validity, chronological order, and 10-minute recording intervals.
3. **Data preparation:** Converted timestamps, created time-based analytical features, and calculated total recorded consumption across the three zones.
4. **Exploratory analysis:** Examined descriptive statistics, consumption distributions, and potential outliers.
5. **Trend analysis:** Compared consumption by zone, hour, weekday, and month.
6. **Environmental analysis:** Examined correlations between consumption and environmental variables.
7. **Visualization and reporting:** Created static charts, an interactive Plotly visualization, and a PDF analytical report.

## Key Findings

- **Zone 1** recorded the highest average consumption at 32,344.97, followed by Zone 2 at 21,042.51 and Zone 3 at 17,835.41.
- All three zones recorded their highest hourly average consumption at **8 PM**.
- The lowest hourly averages occurred at 6 AM in Zones 1 and 2, and 7 AM in Zone 3.
- Zones 1 and 2 recorded their highest monthly averages in August, while Zone 3 peaked in July.
- Temperature had a positive correlation with consumption across all three zones.
- Humidity had a negative correlation with consumption across all three zones.
- Consumption patterns varied by zone, highlighting the importance of zone-specific monitoring.

## Visualizations

The project includes:

- **Hourly consumption:** Compares average consumption patterns across the three zones throughout the day.
- **Monthly consumption:** Highlights differences in monthly consumption patterns.
- **Weekday consumption:** Compares average consumption across days of the week.
- **Environmental correlations:** Shows relationships between consumption and environmental variables.
- **Interactive hourly visualization:** Allows users to explore hourly consumption patterns using Plotly.

The static charts are available in the `charts/` folder.Open `charts/interactive_hourly_consumption.html` in a web browser

## Recommendations

1. Investigate evening demand peaks and consider appropriate demand-management measures.
2. Review operational plans ahead of the observed July–August increases.
3. Strengthen zone-specific monitoring to account for differences in consumption patterns and environmental relationships.

## Data Quality and Limitations

- The dataset contains 52,416 records with no missing values or duplicate rows.
- All recorded timestamps followed the expected 10-minute interval.
- The dataset ends on December 30, 2017, and does not include December 31.
- The data dictionary's descriptions of `GeneralDiffuseFlows` and `DiffuseFlows` require verification. Their physical interpretation should not be treated as confirmed emissions measurements.
- The measurement basis of the electricity consumption readings has not been independently established. Findings therefore focus on recorded values and averages rather than annual energy totals.
- Correlations indicate associations, not causation.
- Potential statistical outliers were retained rather than removed without further investigation.

Further details are available in the data quality report and executive summary in the `report/` folder.

## Reproducibility

The cleaned dataset is available at:

`data/processed/morocco_electricity_cleaned.csv`

The Jupyter notebook contains the data preparation, exploratory analysis, and visualization workflow.

To reproduce the analysis:

1. Clone or download the repository.
2. Set up a Python environment and install the required libraries.
3. Place the original dataset and data dictionary in `data/raw/`.
4. Open `notebooks/morocco_electricity_analysis.ipynb`.
5. Select the appropriate Python environment and run the notebook.

## Author

**Nadia Parker**  
Data Analytics | Statistics & Technology
