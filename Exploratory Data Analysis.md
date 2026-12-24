Exploratory Data Analysis (EDA)

1. Dataset Overview

Observations: 35,040 readings (15-minute intervals, full year 2018).

Data quality: Checked for missing values, duplicate rows, zero-usage readings, and extreme values. Timestamps are evenly spaced at 15-minute intervals.

Categorical columns: WeekStatus (Weekday vs. Weekend), Day_of_week, and Load_Type (Light_Load, Medium_Load, Maximum_Load).

2. Temporal Patterns

Daily rhythm: Inspecting a single week (Mon Jan 8 – Sun Jan 14, 2018) reveals a clear industrial cycle with sharp ramps during weekday working hours and lower, flatter consumption overnight and on weekends.

Annual trend: Daily total usage plotted with a 7-day rolling mean highlights seasonal shifts and a noticeable December slowdown.

Weekday vs. Weekend profile: Hourly mean usage curves diverge sharply between weekdays and weekends, motivating the engineered hour_weekend interaction feature.

Day of week: Average usage is significantly higher Monday–Friday than on Saturday and Sunday.

3. Operating Regimes (Load_Type)

Usage distributions separate cleanly across Light_Load, Medium_Load, and Maximum_Load.

Comparing each load type's share of time against its share of total energy demonstrates that higher load regimes consume a disproportionately large fraction of total electricity.

Hour-by-load-type heatmaps confirm that Maximum_Load and Medium_Load concentrate heavily during daytime weekday hours, whereas Light_Load dominates nights and weekends.

4. Power Factor Analysis

Boxplots of lagging (lag_pf) and leading (lead_pf) power factor by Load_Type show distinct power quality profiles across operating states.

Using an assumed 90% lagging power factor cutoff (lag_pf < 90), the analysis quantifies how frequently each load type operates at low power factor.

Weekday day shifts account for roughly 57% of total energy used (from Jan 8 to Dec 31), but roughly 64% of the energy consumed at lagging power factor below 90%.

5. Correlation & Leakage Evidence

A correlation heatmap of Usage_kWh, lag_react, lead_react, CO2, lag_pf, lead_pf, and NSM confirms strong contemporaneous relationships between Usage_kWh and process/emissions variables—proving why they must be excluded from day-ahead forecasting.

Autocorrelation (lag checks): Measuring correlation between Usage_kWh and past lags (15 min, 1 hour, 1 day, 1 week) confirms strong short-term persistence and meaningful daily/weekly seasonality that support lag-based forecasting.

6. Oddities and Data Checks

Inspected zero-usage readings, top 10 highest readings, distinct CO2 values, rows where lag_pf == 0, and Light_Load readings exceeding 100 kWh to flag potential data quirks before modeling.
