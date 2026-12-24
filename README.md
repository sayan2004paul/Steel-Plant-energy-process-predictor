# Steel Plant Energy & Process Predictor

### Day-Ahead Energy Forecasting, Anomaly Detection & Industrial Energy Efficiency Analysis

\

---

## 1. Project Overview

The **Steel Plant Energy & Process Predictor** is an end-to-end industrial energy analytics project designed to forecast electricity consumption, identify unusual consumption patterns and analyse potential energy-efficiency improvement areas in a steel manufacturing environment.

Steel manufacturing is an energy-intensive industrial process. Operations such as electric arc furnace melting, reheating, rolling and finishing require substantial electrical and thermal energy. Monitoring and forecasting this consumption can help industrial energy managers improve planning, identify unusual operating patterns and investigate potential inefficiencies.

This project uses historical electricity consumption data from a steel plant in Gwangyang, South Korea, to develop a machine learning-based forecasting and anomaly detection framework.

The primary model predicts electricity consumption using historical consumption patterns and time-related variables. Its predictions are then compared against actual readings to identify periods where energy consumption is significantly higher or lower than expected.

The project also incorporates power-factor analysis and shift-wise energy consumption analysis to provide additional industrial insights.

### Key Highlights

- Day-ahead electricity consumption forecasting using historical time-series data.
- Exploratory Data Analysis (EDA) to identify industrial energy consumption patterns.
- Time-based feature engineering using lag variables and rolling averages.
- Chronological train-validation-test splitting to prevent temporal data leakage.
- Comparison of Linear Regression, Random Forest and XGBoost.
- Model interpretation using SHAP.
- Statistical anomaly detection using validation-derived thresholds.
- Shift-wise energy consumption and low power-factor analysis.
- Interactive Streamlit dashboard for presenting predictions and analytical findings.

---

## 2. Problem Statement & Industrial Motivation

### 2.1 Understanding the Industrial Problem

Steel manufacturing facilities are among the most energy-intensive industrial operations.

Major processes such as:

- Electric Arc Furnace (EAF) operations
- Reheating furnaces
- Rolling mills
- Material handling and finishing operations

consume substantial amounts of electricity and fuel.

Energy consumption directly influences manufacturing costs, operational efficiency and the carbon footprint of steel production.

However, monitoring electricity consumption alone does not necessarily explain whether a particular consumption level is normal or abnormal.

Industrial energy managers generally face two important challenges:

# **1. Energy Consumption Forecasting**

Without a reliable estimate of future electricity demand, it becomes difficult to anticipate consumption patterns, plan energy requirements and understand whether upcoming energy usage is consistent with historical operating behaviour.

## **2. Identification of Unusual Energy Consumption**

Higher electricity consumption does not always indicate higher production. It may also result from unexpected equipment operation, inefficient scheduling, idle running or other operational irregularities.

Therefore, identifying periods where actual consumption significantly deviates from expected consumption can help energy managers prioritise operational investigation.

### 2.2 Project Objective

The project addresses these challenges through two interconnected analytical components.

## **Part A — Energy Consumption Forecasting**

Develop a machine learning model that predicts electricity consumption using historical usage patterns and information available before the forecasted interval.

## **Part B — Anomaly Detection & Efficiency Analysis**

Identify periods where actual electricity consumption differs significantly from expected consumption and analyse these periods using operational indicators such as load type, shift and power factor.

### 2.3 Core Questions

The project aims to answer two fundamental questions:

1. **What will the plant's electricity consumption look like?**
2. **Which periods show unusually high or low consumption compared with the expected pattern?**

The overall objective is to transform historical electricity meter readings into a forecasting and investigation-support system.

---

## 3. Dataset Description

### 3.1 Dataset Source

The project uses the **Steel Industry Energy Consumption Dataset** available through the UCI Machine Learning Repository.

- Dataset: Steel Industry Energy Consumption
- Dataset ID: 851
- Location: Gwangyang, South Korea
- Time period: 1 January 2018 – 31 December 2018
- Total observations: 35,040
- Sampling frequency: 15-minute intervals
- Missing values: None reported in the dataset checks
- Dataset licence: Creative Commons Attribution 4.0 International (CC BY 4.0)

**Dataset attribution:**

Sathishkumar V E, Shin and Cho — Steel Industry Energy Consumption Dataset, UCI Machine Learning Repository.

### 3.2 Dataset Characteristics

The dataset contains electricity consumption measurements and associated operational and electrical parameters.

| Feature                                | Description                                       |
| -------------------------------------- | ------------------------------------------------- |
| `date`                                 | Date and time of the recorded observation         |
| `Usage_kWh`                            | Electricity consumption in kWh; prediction target |
| `Lagging_Current_Reactive.Power_kVarh` | Lagging reactive power consumption                |
| `Leading_Current_Reactive_Power_kVarh` | Leading reactive power consumption                |
| `CO2(tCO2)`                            | Recorded CO2 emissions                            |
| `Lagging_Current_Power_Factor`         | Lagging power factor                              |
| `Leading_Current_Power_Factor`         | Leading power factor                              |
| `NSM`                                  | Number of seconds from midnight                   |
| `WeekStatus`                           | Weekday or weekend classification                 |
| `Day_of_week`                          | Day of the week                                   |
| `Load_Type`                            | Light, Medium or Maximum load category            |

### 3.3 Target Variable

The primary prediction target is:

`Usage_kWh`

It represents electricity consumption during each 15-minute interval.

The forecasting task is therefore formulated as a time-series regression problem.

### 3.4 Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the original CSV dataset using Pandas.
2. Inspected dataset dimensions, columns and data types.
3. Checked missing values and duplicate records.
4. Converted the date column into a proper datetime format using day-first parsing.
5. Sorted observations chronologically.
6. Verified the time interval between consecutive readings.
7. Checked the distribution of weekday/weekend observations and load categories.
8. Prepared the dataset for time-series analysis and feature engineering.

All 35,039 consecutive timestamp gaps were verified to be exactly 15 minutes.

The first week of observations was subsequently removed during feature engineering to accommodate the historical lookback requirements.

---

## 4. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was conducted to understand the plant's electricity consumption behaviour, daily operating schedule, load distribution and electrical characteristics.

The objective was to identify patterns that could inform feature engineering, model selection and anomaly detection.

### 4.1 Daily and Weekly Consumption Patterns

The initial analysis revealed a strong relationship between electricity consumption and the plant's operating schedule.

Key observations:

- Weekday consumption generally increases around 08:00.
- The plant remains relatively active during daytime and evening operating hours.
- Consumption decreases substantially during the night.
- Night-time electricity consumption remains around 4–5 kWh per 15-minute interval.
- A recurring consumption dip is visible around midday.

These patterns indicate that time of day and day of week are important variables for predicting electricity consumption.

### 4.2 Weekday vs Weekend Analysis

The analysis identified significant differences between weekday and weekend consumption.

| Day             | Average Usage (kWh per 15-minute interval) |
| --------------- | -----------------------------------------: |
| Weekday average |                                     \~33.6 |
| Saturday        |                                     \~15.9 |
| Sunday          |                                      \~7.6 |

Compared with the weekday average:

- Saturday consumption is approximately 53% lower.
- Sunday consumption is approximately 78% lower.

This suggests that Saturday and Sunday should not simply be treated as identical weekend categories. Their consumption patterns differ considerably.

### 4.3 Load Type Analysis

The dataset contains three operating categories:

- Light Load
- Medium Load
- Maximum Load

The analysis showed that these categories have overlapping electricity consumption values and are closely associated with time-of-day patterns.

| Load Type    | Share of Readings | Share of Total Energy |
| ------------ | ----------------: | --------------------: |
| Light Load   |             51.6% |                 16.2% |
| Maximum Load |             20.8% |                 44.9% |
| Medium Load  |   Remaining share |       Remaining share |

Maximum Load accounts for a disproportionately large share of total electricity consumption despite representing a smaller share of the observations.

Load Type was retained for post-forecast analysis rather than used as a forecasting input.

### 4.4 Power Factor Analysis

Power factor was analysed to understand the electrical characteristics associated with different load conditions.

The analysis primarily focused on lagging power factor.

Important observations:

- Light Load showed the weakest lagging power factor, with a median of approximately 66%.
- Approximately 79.3% of Light Load readings had a lagging power factor below 90%.
- Maximum Load also showed a considerable proportion of readings below the 90% threshold.
- Medium Load generally exhibited better power-factor behaviour.

A 90% power-factor threshold was adopted as an analytical assumption for identifying low-power-factor readings.

### 4.5 Correlation and Leakage Analysis

Correlation analysis was performed to understand relationships between electricity consumption and other electrical variables.

Important findings:

- `Usage_kWh` and CO2 showed a correlation of approximately 0.99.
- `Usage_kWh` and lagging reactive power showed a correlation of approximately 0.90.
- `NSM` showed a relatively weak linear correlation with electricity consumption.

CO2 and reactive power were excluded from the forecasting model because they are closely related to the target and may not be independently available at forecast time.

Power-factor variables were also excluded because they are calculated from contemporaneous electrical measurements.

### 4.6 Historical Lag Correlation

Historical consumption was examined at different time intervals.

| Historical Interval | Correlation with Current Usage |
| ------------------- | -----------------------------: |
| 15 minutes          |                          0.912 |
| 1 hour              |                          0.687 |
| 1 day               |                          0.606 |
| 1 week              |                          0.677 |

The results indicate that recent historical consumption contains useful predictive information.

However, using very recent observations changes the forecasting problem. Therefore, the main project focuses on day-ahead forecasting rather than relying on short-term persistence.

### 4.7 EDA Visualisations

The following visualisations were generated during the analysis:

- Weekly electricity consumption profile.
- Daily energy consumption and rolling averages.
- Average hourly usage by weekday and weekend.
- Consumption distribution by load type.
- Load-type distribution across different hours.
- Power-factor distribution by load type.
- Correlation heatmap.
- Historical lag correlation analysis.

---

## 5. Feature Engineering & Data Leakage Prevention

Feature engineering was one of the most important stages of this project.

Since the objective was to forecast future electricity consumption, the model was restricted to information that would realistically be available before the prediction interval.

### 5.1 Calendar-Based Features

The following calendar variables were created:

| Feature        | Description                                |
| -------------- | ------------------------------------------ |
| `hour`         | Hour of the day                            |
| `dow`          | Day of the week                            |
| `is_weekend`   | Binary indicator for weekend observations  |
| `hour_weekend` | Combined hour and weekday/weekend category |
| `NSM`          | Number of seconds from midnight            |

These variables help the model learn daily operating schedules and differences between weekday and weekend consumption.

### 5.2 Historical Lag Features

Historical electricity consumption was used to construct lag variables.

| Feature         | Description                                                                          |
| --------------- | ------------------------------------------------------------------------------------ |
| `usage_lag_96`  | Consumption at the same time one day earlier                                         |
| `usage_lag_672` | Consumption at the same time one week earlier                                        |
| `roll_4h_d1`    | Four-hour rolling average based on historical readings ending one day earlier        |
| `roll_24h_d1`   | Twenty-four-hour rolling average based on historical readings ending one day earlier |

Since the dataset contains 96 readings per day:

- 96 observations represent one day.
- 672 observations represent one week.
- 16 observations represent four hours.

All rolling features were shifted appropriately to prevent the target observation from entering its own historical window.

### 5.3 Leakage Prevention

A key design decision was to exclude variables that could reveal information about the target at prediction time.

The following variables were excluded from the forecasting inputs:

- Electricity consumption itself (`Usage_kWh`).
- Lagging reactive power.
- Leading reactive power.
- CO2 emissions.
- Lagging power factor.
- Leading power factor.
- Load Type.
- Month.

These variables were either directly related to contemporaneous electricity consumption, unavailable in advance or not useful enough to justify inclusion in the final feature set.

**The central rule followed throughout feature engineering was:**

> Would this information realistically be available before the electricity consumption value is predicted?

This helped maintain a realistic forecasting setup.

---

## 6. Train, Validation & Test Split

A chronological split was used instead of random sampling.

This is particularly important for time-series forecasting because a model should be trained on historical observations and evaluated on later observations.

### 6.1 Data Split

| Dataset    | Percentage | Number of Observations |
| ---------- | ---------: | ---------------------: |
| Training   |        70% |                 24,057 |
| Validation |        15% |                  5,155 |
| Testing    |        15% |                  5,156 |
| **Total**  |   **100%** |             **34,368** |

### 6.2 Chronological Arrangement

- Training: 8 January – 15 September 2018
- Validation: 15 September – 8 November 2018
- Testing: 8 November – 31 December 2018

The first seven days were excluded because the day-ahead feature engineering requires historical lookback data.

### 6.3 Why No Random Split?

Random splitting can introduce future observations into the training set while earlier observations appear in the test set.

This does not reflect a real-world forecasting scenario.

The chronological split ensures:

- Training uses historical data.
- Validation is used for model selection and tuning.
- Testing evaluates performance on a later, unseen period.

The test set was kept separate from model selection.

---

## 7. Baseline Forecasting

Before developing machine learning models, simple historical forecasting methods were evaluated.

These baselines provide a reference point to determine whether more complex models offer meaningful improvements.

The following baselines were implemented:

| Baseline            | Method                                                            |
| ------------------- | ----------------------------------------------------------------- |
| Same Time Yesterday | Uses electricity consumption from 96 intervals earlier            |
| Same Time Last Week | Uses electricity consumption from 672 intervals earlier           |
| Four-Week Average   | Average consumption at the same time over the previous four weeks |

A separate persistence baseline was also used for the short-term forecasting experiment:

## **Same as 15 Minutes Ago**

The four-week average was the strongest of the main day-ahead baselines, providing a more demanding benchmark for the machine learning models.

---

## 8. Machine Learning Model Development

Three machine learning algorithms were developed and evaluated for the main day-ahead forecasting task.

### 8.1 Linear Regression

Linear Regression was implemented as an interpretable baseline machine learning model.

The implementation used:

- Numerical historical consumption features.
- One-hot encoding for categorical time-related variables.
- A preprocessing and modelling pipeline.

It provides a useful reference for understanding how far a relatively simple model can capture the plant's consumption patterns.

### 8.2 Random Forest Regressor

Random Forest was implemented as an ensemble learning model.

It combines multiple decision trees to capture nonlinear relationships between historical consumption, operating schedules and electricity demand.

Hyperparameter tuning included:

- Number of estimators: 200.
- Minimum samples per leaf: 5, 20 and 50.
- Maximum features: 0.5 and 1.0.
- Random state: 42.

The model was selected using validation MAE.

**Random Forest was selected as the final day-ahead forecasting model.**

### 8.3 XGBoost Regressor

XGBoost was implemented as a gradient-boosting model.

It builds sequential decision trees, with each new tree attempting to reduce the errors of the previous ensemble.

The implementation used:

- 1,000 maximum estimators.
- Learning rate: 0.05.
- Subsample: 0.8.
- Column sample by tree: 0.8.
- Maximum depth: 3, 5 and 7.
- Minimum child weight: 1 and 20.
- Early stopping based on validation performance.

XGBoost was compared with the other models using the same day-ahead forecasting setup.

### 8.4 Model Selection Strategy

The final model was selected using validation MAE rather than test performance.

The test dataset was used only for final performance evaluation.

This approach helps avoid selecting a model based on information from the held-out test period.

---

## 9. Model Evaluation & Performance

The models were evaluated using two standard regression metrics.

### 9.1 Evaluation Metrics

## **Mean Absolute Error (MAE)**

MAE measures the average absolute difference between actual and predicted electricity consumption.

A lower MAE indicates better typical prediction accuracy.

## **Root Mean Squared Error (RMSE)**

RMSE measures prediction error while assigning greater weight to larger errors.

A lower RMSE indicates fewer or smaller large prediction errors.

Both metrics are reported in kWh per 15-minute interval.

### 9.2 Day-Ahead Forecasting Results

The final held-out test results are presented below.

| Model / Baseline    |  Test MAE | Test RMSE |
| ------------------- | --------: | --------: |
| Same Time Yesterday |     14.62 |     27.00 |
| Same Time Last Week |     12.81 |     24.40 |
| Four-Week Average   |     10.69 |     19.07 |
| Linear Regression   |     11.74 |     18.87 |
| **Random Forest**   | **10.14** | **18.44** |
| XGBoost             |     10.23 |     18.03 |

### 9.3 Final Model Performance

Random Forest was selected based on validation MAE.

On the held-out test dataset, it achieved:

| Metric                                    |        Result |
| ----------------------------------------- | ------------: |
| Test MAE                                  | **10.14 kWh** |
| Test RMSE                                 | **18.44 kWh** |
| Improvement over yesterday baseline (MAE) |     **30.6%** |
| Improvement over last-week baseline (MAE) |     **20.8%** |
| Improvement over four-week average (MAE)  |      **5.1%** |

The model demonstrates a clear improvement over the previous-day and previous-week baselines.

However, the improvement over the four-week average is comparatively modest.

This indicates that historical averaging is already a strong forecasting approach for this dataset.

The project therefore presents the Random Forest model as a modest improvement over a strong historical baseline, rather than claiming exceptionally high forecasting accuracy.

### 9.4 Performance by Operating Category

The model was also evaluated across different operating conditions.

| Category     | Random Forest MAE | Last-Week Baseline MAE |
| ------------ | ----------------: | ---------------------: |
| Weekday      |             11.07 |                  13.86 |
| Weekend      |              7.96 |                  10.34 |
| Light Load   |              6.25 |                   7.28 |
| Medium Load  |             14.42 |                  19.14 |
| Maximum Load |             15.27 |                  19.76 |

Maximum Load and Medium Load exhibit higher prediction errors, indicating that electricity consumption during more intensive operating conditions is comparatively difficult to predict using historical consumption alone.

### 9.5 Short-Term Forecasting Experiment

An additional short-term forecasting experiment was conducted using recent consumption information.

Unlike the main day-ahead model, this experiment uses recent lag features, including the previous 15-minute and one-hour observations.

| Model                  | Test MAE | Test RMSE |
| ---------------------- | -------: | --------: |
| Same as 15 Minutes Ago |     5.04 |     11.68 |
| Short-Term XGBoost     |     4.54 |      8.59 |

The short-term XGBoost model achieved approximately:

- 9.9% lower MAE.
- 26.5% lower RMSE.

This is a separate and easier forecasting task because it uses more recent consumption information. It is included as an additional experiment and is not directly comparable to the day-ahead model.

The main project objective remains day-ahead forecasting.

---

## 10. Model Interpretability Using SHAP

SHAP (SHapley Additive exPlanations) was used to understand the contribution of different features to the final tree-based forecasting model.

A sample of test observations was analysed using SHAP TreeExplainer.

### 10.1 Important Features

The analysis identified the following major feature groups:

1. Previous-day electricity consumption.
2. Previous-week electricity consumption.
3. Time-of-week information.
4. Time-of-day information.
5. Historical rolling averages.

The most influential individual features were:

- `usage_lag_96`
- `usage_lag_672`
- `hour_weekend`
- `NSM`

### 10.2 Interpretation

The SHAP results indicate that historical electricity consumption and operating schedules play important roles in predicting future electricity usage.

Higher historical consumption generally pushes the prediction upward, while lower historical consumption pushes it downward.

Time-related features help the model capture the differences between weekday and weekend operating schedules.

Some time variables carry overlapping information, so their individual SHAP importance should be interpreted as a group rather than as completely independent effects.

### 10.3 SHAP Visualisations

The following figures were generated:

- SHAP feature importance bar plot.
- SHAP summary beeswarm plot.

These visualisations help explain the model's prediction behaviour rather than treating it as a black-box forecasting system.

---

## 11. Anomaly Detection & Energy Efficiency Analysis

After completing the day-ahead forecasting model, the prediction errors were used to identify unusual electricity consumption patterns.

The anomaly detection layer compares actual electricity consumption against the expected consumption predicted by the Random Forest model.

### 11.1 Anomaly Detection Logic

The prediction gap is calculated as:

`Gap = Actual Usage - Predicted Usage`

Interpretation:

- Positive gap: Actual consumption is higher than expected.
- Negative gap: Actual consumption is lower than expected.
- Small gap: Consumption is within the expected prediction range.

The standard deviation of validation residuals was used to establish anomaly thresholds.

The threshold was calculated separately for weekday/weekend categories and operating shifts.

The threshold rule was:

`Threshold = 2 × Standard Deviation of Validation Residuals`

The thresholds were derived using validation data and subsequently applied to the unseen test period.

### 11.2 Higher and Lower Consumption Flags

Two types of deviations were identified:

## **Higher Than Expected**

Actual electricity consumption is significantly greater than the predicted value.

These periods may indicate:

- Unexpected equipment operation.
- Idle running.
- Additional production activity.
- Unscheduled operational changes.
- Unusual energy consumption patterns.

## **Lower Than Expected**

Actual electricity consumption is significantly lower than the predicted value.

These periods may indicate:

- Unexpected plant inactivity.
- Shutdowns.
- Holidays.
- Reduced production.
- Operational schedule changes.

Both categories are important because unusual consumption does not necessarily mean energy wastage.

### 11.3 Shift-Based Anomaly Analysis

The analysis divided operating periods into three simplified shifts:

| Shift   | Time            |
| ------- | --------------- |
| Day     | 08:00–16:45     |
| Evening | 17:00–20:45     |
| Night   | Remaining hours |

The evening shift is treated separately for weekdays, while the remaining periods are grouped into the simplified night category.

Anomaly thresholds were calculated independently for weekday/weekend categories and shifts.

This allows the framework to account for the fact that normal energy consumption varies significantly between daytime production periods and low-consumption night-time periods.

### 11.4 Anomaly Detection Results

Approximately 5% of the test-period readings were flagged.

| Flag Category        | Number of Readings |
| -------------------- | -----------------: |
| Higher than Expected |                167 |
| Lower than Expected  |                105 |
| Total Flagged        |                272 |

### 11.5 Key Anomaly Finding — 28 November 2018

One of the most notable events occurred during the night of 28 November.

The analysis identified an approximately eight-hour period with:

| Parameter                            |    Value |
| ------------------------------------ | -------: |
| Actual Energy Consumption            |  720 kWh |
| Expected Energy Consumption          |  119 kWh |
| Consumption Difference               | +601 kWh |
| Approximate Actual-to-Expected Ratio |     6.1× |

This was identified as a strong investigation lead.

Possible explanations include equipment operating unexpectedly during a low-consumption period or an unscheduled operational activity.

However, the dataset does not contain operator logs or equipment-level information, so the actual cause cannot be confirmed.

### 11.6 Other Important Observations

- **17 November:** An unusually high-consumption event was identified, potentially associated with additional production activity.
- **16 December:** Higher-than-expected weekend consumption was observed.
- **25 and 31 December:** The plant showed very low consumption compared with the normal weekday forecast, consistent with possible shutdown or holiday conditions.
- **14 November:** A lower-than-expected event was identified that may be associated with a preceding late-running operation.

These observations illustrate how forecasting errors can be used to prioritise periods for operational investigation.

**Important:** Anomaly flags are not proof of energy wastage or equipment failure. They are indicators that require confirmation using actual production records, shutdown schedules and operator information.

---

## 12. Power Factor & Shift-Wise Energy Efficiency Analysis

The project also examines electrical efficiency indicators using the available power-factor information.

### 12.1 Low Power Factor Analysis

Lagging power factor was used to identify periods where electrical power-factor performance was below the adopted threshold.

The project uses:

`Lagging Power Factor < 90%`

as the definition of a low-power-factor reading.

This 90% cutoff is an analytical assumption used for this project.

### 12.2 Energy-Weighted Low Power Factor

Instead of looking only at the percentage of readings below the threshold, the analysis calculates the amount of energy consumed during low-power-factor periods.

The indicator is:

`Energy at Low PF (%) = (Energy consumed during low-PF readings / Total energy consumed) × 100`

This provides an energy-weighted view of the periods associated with lower power-factor readings.

It should not be interpreted as the percentage of energy wasted.

### 12.3 Key Finding

The weekday day shift accounts for approximately:

- **57% of total energy consumption.**
- **64% of the energy consumed during low-power-factor readings.**

This indicates that the weekday day shift is a useful starting point for further power-factor investigation and possible corrective measures.

Actual power-factor correction requirements would need to be verified using detailed electrical-system information.

### 12.4 Efficiency Indicators

The shift-wise analysis includes:

- Total energy consumption in MWh.
- Energy consumed during low-power-factor readings.
- Percentage of energy associated with low power factor.
- Comparison across operating shifts and day categories.

---

## 13. Streamlit Dashboard

An interactive Streamlit dashboard was developed to present the forecasting results, anomaly events and energy-efficiency analysis in a more accessible format.

The dashboard uses precomputed CSV outputs generated by the analysis notebook. It does not retrain the machine learning models whenever the application is opened.

### Dashboard Modules

**Page 1 — Forecast vs Actual**

- Select a date range.
- Compare actual and predicted electricity consumption.
- View MAE for the selected period.
- Identify whether observations belong to validation or test data.

## **Page 2 — Periods to Investigate**

- View higher-than-expected and lower-than-expected consumption.
- Explore flagged readings.
- Filter anomaly events by type and shift.
- Compare actual, expected and excess/deficit consumption.
- Examine the duration and average power factor of events.

## **Page 3 — Efficiency by Shift**

- Compare energy consumption across operating shifts.
- Review energy consumed during low-power-factor readings.
- Identify shifts that may deserve further electrical-efficiency investigation.

## **Page 4 — Results and Limitations**

- Review model performance.
- Compare forecasting results.
- Understand the anomaly detection methodology.
- Explore the assumptions and limitations of the project.



### Live Application

**Streamlit Application:** [https://steelindustry-energy-consumption-prediction-bqfvb3xwz3hwvztvvm.streamlit.app/]

---

## 14. Project Workflow

The complete project follows an end-to-end analytical workflow:

```text
Raw Steel Industry Energy Dataset
              |
              v
     Data Loading & Inspection
              |
              v
   Data Cleaning & Preprocessing
              |
              v
 Exploratory Data Analysis (EDA)
              |
              v
      Feature Engineering
              |
              v
 Chronological Train/Validation/Test Split
              |
              v
       Baseline Forecasting
              |
              v
    Machine Learning Models
              |
              v
     Model Evaluation & Selection
              |
              v
       SHAP Interpretation
              |
              v
     Day-Ahead Predictions
              |
              v
       Anomaly Detection
              |
              v
 Shift-Wise Energy Efficiency Analysis
              |
              v
       Streamlit Dashboard
              |
              v
       Industrial Insights
```

---

## 15. Technology Stack

| Technology                      | Application                                             |
| ------------------------------- | ------------------------------------------------------- |
| Python                          | Core programming language                               |
| Pandas                          | Data manipulation and preprocessing                     |
| NumPy                           | Numerical computations                                  |
| Matplotlib                      | Data visualisation                                      |
| Seaborn                         | Exploratory data visualisation                          |
| Scikit-learn                    | Preprocessing, regression, Random Forest and evaluation |
| XGBoost                         | Gradient boosting                                       |
| SHAP                            | Model interpretability                                  |
| Streamlit                       | Interactive dashboard                                   |
| Jupyter Notebook / Google Colab | Development and experimentation                         |
| Git & GitHub                    | Version control and project documentation               |

---

## 16. Repository Structure

The GitHub repository is organised to separate analysis, application files, processed outputs and documentation.

```text
steel-plant-energy-process-predictor/
│
├── README.md
├── requirements.txt
├── requirements-notebook.txt
├── .gitignore
│
├── app/
│   ├── app.py
│   └── data/
│       ├── predictions.csv
│       ├── results_table.csv
│       ├── anomalies.csv
│       ├── anomaly_events.csv
│       └── efficiency_by_shift.csv
│
├── notebooks/
│   └── steel_energy_analysis.ipynb
│
├── figures/
│   ├── normal_week.png
│   ├── worst_day.png
│   ├── daily_total.png
│   ├── error_by_hour.png
│   ├── shap_bar.png
│   ├── shap_dots.png
│   └── anomalies.png
│
├── src/
│   ├── data_preprocessing.py
│   ├── feature_engineering.py
│   ├── model_training.py
│   ├── model_evaluation.py
│   └── anomaly_detection.py
│
└── docs/
    ├── problem_statement.md
    ├── methodology.md
    ├── exploratory_data_analysis.md
    ├── feature_engineering.md
    ├── model_development.md
    ├── anomaly_detection.md
    ├── results_and_findings.md
    └── limitations_and_future_work.md
```

---

## 17. Installation & Execution

### 17.1 Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/steel-plant-energy-process-predictor.git

cd steel-plant-energy-process-predictor
```

### 17.2 Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

## **Windows**

```bash
venv\Scripts\activate
```

**macOS / Linux**

```bash
source venv/bin/activate
```

### 17.3 Install Dependencies

For the Streamlit dashboard:

```bash
pip install -r requirements.txt
```

For reproducing the complete notebook analysis:

```bash
pip install -r requirements-notebook.txt
```

### 17.4 Run the Streamlit Application

From the repository root:

```bash
streamlit run app/app.py
```

The dashboard should open in your browser.

### 17.5 Dataset Access

Download the Steel Industry Energy Consumption dataset from the UCI Machine Learning Repository (Dataset ID: 851).

Place the dataset in the location expected by the analysis notebook before executing the complete workflow.

The dashboard uses the processed CSV files stored in `app/data/`.

---

## 18. Key Findings & Industrial Insights

The project produced several observations that may be useful for industrial energy monitoring.

| Area                | Key Finding                                                                                  |
| ------------------- | -------------------------------------------------------------------------------------------- |
| Operating Schedule  | Strong weekday operating pattern with substantially lower weekend consumption                |
| Night Consumption   | Stable base consumption of approximately 4–5 kWh per 15-minute interval                      |
| Load Distribution   | Maximum Load accounts for approximately 44.9% of total energy                                |
| Power Factor        | Light Load exhibits the weakest lagging power-factor behaviour                               |
| Forecasting         | Random Forest achieved a test MAE of 10.14 kWh per 15-minute interval                        |
| Baseline Comparison | 5.1% lower MAE than the four-week-average baseline                                           |
| Anomaly Detection   | Approximately 5% of test readings were flagged                                               |
| Significant Event   | Approximately 720 kWh consumed during an eight-hour night event against 119 kWh expected     |
| Shift Efficiency    | Weekday day shift accounts for about 64% of energy consumed during low-power-factor readings |

The most important practical outcome is that historical energy data can be used not only to estimate future consumption but also to identify specific periods that deserve operational investigation.

---

## 19. Project Limitations

Although the project demonstrates an end-to-end forecasting and anomaly detection workflow, several limitations should be considered.

### 19.1 Limited Dataset Coverage

The dataset represents one plant over one year.

The model has not been validated across multiple steel manufacturing facilities or different production environments.

### 19.2 Plant-Level Data

The available data represents overall plant electricity consumption.

It does not provide separate energy readings for:

- Electric Arc Furnaces.
- Reheating furnaces.
- Rolling mills.
- Individual motors or equipment.
- Specific production lines.

Therefore, the model cannot identify the exact equipment responsible for an unusual consumption pattern.

### 19.3 Absence of Production Information

The dataset does not include detailed production information such as:

- Steel production tonnage.
- Production schedules.
- Furnace operating conditions.
- Equipment utilisation.
- Maintenance records.

This limits the ability to distinguish legitimate production-related consumption increases from operational inefficiencies.

### 19.4 Shutdown and Holiday Information

The forecasting model does not have a verified plant shutdown or holiday calendar.

Consequently, unexpected idle days may result in large negative prediction gaps.

### 19.5 Anomaly Detection Limitations

Anomaly detection is based on deviations from expected electricity consumption.

A flagged event does not necessarily indicate wasted energy, equipment malfunction or an operational fault.

Every event requires further validation using actual plant records.

### 19.6 Forecasting Accuracy

Although Random Forest outperformed the selected historical baselines, its improvement over the four-week-average baseline was modest.

The daily-total prediction error was also approximately 30% of an average day's consumption.

Therefore, the forecasting framework should be considered a prototype and not a production-ready energy forecasting system.

---

## 20. Future Improvements

Several improvements could make the framework more useful in a real industrial environment.

### 20.1 Production Schedule Integration

Integrating production plans and expected production tonnage could improve forecasting accuracy by explaining changes in electricity consumption that historical meter readings alone cannot capture.

### 20.2 Shutdown and Holiday Calendar

A verified shutdown calendar and holiday indicators could help the model distinguish normal production days from scheduled idle periods.

### 20.3 Historical Feature Enhancement

The four-week historical average could be incorporated directly into the machine learning feature set, as it performed strongly as an independent baseline.

### 20.4 Equipment-Level Energy Monitoring

Access to individual equipment or production-line energy measurements could help identify the sources of unusual electricity consumption more precisely.

### 20.5 Advanced Anomaly Detection

Future work could explore:

- Residual-based statistical monitoring.
- Isolation Forest.
- Local Outlier Factor.
- More detailed shift-specific anomaly models.
- Equipment-level anomaly detection.

### 20.6 Real-Time Forecasting

The current dashboard uses precomputed predictions and analytical outputs.

A future version could integrate live or regularly updated meter readings and automatically generate new forecasts and anomaly alerts.

---

## 21. Conclusion

The **Steel Plant Energy & Process Predictor** demonstrates how machine learning and industrial energy analytics can be combined to develop a structured electricity forecasting and anomaly investigation framework.

The project progresses from raw meter data and exploratory analysis to feature engineering, chronological model validation, machine learning, SHAP interpretation, statistical anomaly detection and an interactive Streamlit dashboard.

The final Random Forest model achieved a test MAE of 10.14 kWh per 15-minute interval, outperforming the same-time-yesterday, same-time-last-week and four-week-average baselines.

Beyond forecasting, the anomaly detection layer identified unusual consumption events, including an approximately eight-hour night-time event where actual consumption was significantly higher than expected.

The shift-wise power-factor analysis also highlighted the weekday day shift as an important area for further electrical-efficiency investigation.

Overall, the project provides a practical prototype for converting historical industrial electricity data into predictive insights and actionable investigation leads.

---

## 22. References & Acknowledgements

## **Dataset**

Sathishkumar V E, Shin and Cho. *Steel Industry Energy Consumption Dataset.*

UCI Machine Learning Repository, Dataset ID: 851.

Dataset licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## **Libraries and Frameworks**

- [Pandas](https://pandas.pydata.org/)
- [NumPy](https://numpy.org/)
- [Scikit-learn](https://scikit-learn.org/)
- [XGBoost](https://xgboost.readthedocs.io/)
- [SHAP](https://shap.readthedocs.io/)
- [Streamlit](https://streamlit.io/)
- [Matplotlib](https://matplotlib.org/)
- [Seaborn](https://seaborn.pydata.org/)

---

**Project:** Steel Plant Energy & Process Predictor
**Focus:** Industrial Energy Analytics | Time-Series Forecasting | Machine Learning | Anomaly Detection | Energy Efficiency Analysis
