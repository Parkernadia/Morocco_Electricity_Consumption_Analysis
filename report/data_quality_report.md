# Data Quality Report
## Morocco Electricity Consumption and Environmental Factors Analysis

### 1. Dataset Overview

- Records: 52,416
- Columns: 9 original fields
- Period: January 1, 2017 to December 30, 2017
- Recording frequency: 10 minutes
- Geographical coverage: Three power consumption zones

### 2. Data Quality Checks

| Check | Result |
|---|---|
| Missing values | None |
| Exact duplicate rows | None |
| Invalid timestamps | None |
| Chronological order | Correct |
| Expected 10-minute intervals | 52,415 |
| Unexpected intervals | 0 |
| Zero consumption readings | None |
| Negative consumption readings | None |

### 3. Data Preparation

The Datetime field was converted to datetime format. Additional fields were created for date, year, month, month name, day, weekday, hour and minute.

A combined recorded consumption measure was calculated by adding the three zone readings at each observation.

The prepared dataset contains 52,416 rows and 19 columns and is saved as:

`data/processed/morocco_electricity_cleaned.csv`

### 4. Potential Outliers

The Interquartile Range (IQR) method identified:

- Zone 1: 0 potential outliers
- Zone 2: 7 potential outliers
- Zone 3: 1,191 potential outliers

These observations were retained because statistical outliers are not automatically errors. Further investigation would be needed before excluding them.

### 5. Limitations and Data Considerations

- The dataset ends on December 30, 2017, and does not include December 31.
- The data dictionary describes the diffuse-flow variables as measurements of emissions gases diffusing into the atmosphere. Their precise physical meaning requires verification before drawing environmental conclusions.
- The dictionary labels the consumption fields in kWh, but the measurement basis of each 10-minute reading has not been independently established. Therefore, this analysis focuses on recorded values and averages rather than annual energy totals.
- Correlation results describe associations and do not establish causation.

### 6. Overall Assessment

The dataset passed the principal structural and interval checks. No missing values, duplicate records, invalid timestamps, or irregular time intervals were identified. The data was prepared for exploratory analysis while retaining potentially valid extreme observations.