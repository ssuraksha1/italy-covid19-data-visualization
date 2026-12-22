# Exercise 4 — Quality Assessment and Data Cleaning

## 1. Dataset overview

The project uses the Our World in Data (OWID) COVID-19 Compact Dataset. The analysis focuses on Italy from 1 January 2020 to 31 December 2023.

The original dataset contains 640,326 rows and 61 columns. After filtering for Italy and the selected period, the resulting dataset contains 1,461 daily observations and 61 columns.

## 2. Quality assessment

The following checks were performed using Python:

- **Missing values:** Missing values were counted for the selected variables and examined by year.
- **Duplicate records:** No duplicate complete rows were found.
- **Date coverage:** The dataset contains 1,461 daily observations, with no missing calendar dates between 1 January 2020 and 31 December 2023.
- **Negative values:** No negative values were found in the selected variables `new_cases`, `new_deaths`, `hosp_patients`, `icu_patients` and `people_vaccinated_per_hundred`.

### Missing-value findings

| Variable | Missing observations |
|---|---:|
| new_cases | 3 |
| new_deaths | 3 |
| hosp_patients | 54 |
| icu_patients | 54 |
| people_vaccinated_per_hundred | 423 |
| people_fully_vaccinated_per_hundred | 422 |
| total_boosters_per_hundred | 423 |

Vaccination information begins in late December 2020. Excess mortality data are also sparse, with only 209 observations available during the study period.

## 3. Cleaning and preparation

The following steps were performed:

1. Loaded the original OWID compact dataset into Python.
2. Filtered the data to include Italy only.
3. Restricted the period to 1 January 2020–31 December 2023.
4. Converted the date column to a date format and sorted observations chronologically.
5. Selected 11 relevant columns for the main analysis.
6. Created a monthly summary containing 48 observations for the four-year period.

Monthly new cases and deaths were calculated as sums of daily reported values. Hospital and ICU patient figures were aggregated using monthly averages. Vaccination coverage was represented by the last available daily observation in each month.

## 4. Cleaning decisions and limitations

Missing values were not automatically replaced with zero because a missing observation does not necessarily mean that no cases, deaths or vaccinations occurred.

The `handwashing_facilities` variable was excluded because all 1,461 observations were missing. Excess mortality and testing variables were not included in the main visualisation because of limited availability.

December 2023 was excluded from the comparative vaccination chart because vaccination records were very sparse in that month. The last available observation for fully vaccinated people was not representative of a complete monthly record.

No records were artificially created to fill missing observations, and no missing values were automatically imputed.

## 5. Difficulties encountered

The original compact dataset was large, which made downloading and processing it more challenging. The analysis therefore used Python to filter the Italy observations and prepare a smaller analytical dataset.

Another difficulty was handling variables with different levels of missingness and availability. Monthly aggregation also required different methods for daily counts, hospital occupancy and vaccination coverage.

## 6. Output files

The following files were created during the process:

- `italy_covid_raw_2020_2023.csv` — filtered raw Italy dataset.
- `italy_covid_analysis_2020_2023.csv` — selected analytical dataset.
- `italy_covid_monthly_2020_2023.csv` — monthly summary dataset.
- `italy_monthly_for_calc.csv` — data prepared for LibreOffice Calc visualisation.

## 7. Reproducibility

The data filtering, quality checks and monthly aggregation were performed using Python. The original data and processed outputs are retained separately so that the preparation steps can be reviewed and reproduced.
