Methodology

1. Data Preparation and Integrity Checks

Loaded Steel_industry_data.csv (35,040 rows, 15-minute resolution across calendar year 2018).

Renamed long columns for clarity (lag_react, lead_react, CO2, lag_pf, lead_pf).

Parsed timestamps (dayfirst=True), sorted chronologically, and indexed by date.

Verified with an assertion that every consecutive timestamp is exactly 15 minutes apart, ensuring lag features built via .shift(n) align accurately in time.

2. Feature Engineering and Leakage Guards

Features were grouped into two horizons:

Day-Ahead Features (Primary Task):

Calendar features: hour, NSM (seconds from midnight), dow (day of week, 0 = Monday), is_weekend, and hour_weekend (0–23 for weekdays, 24–47 for weekends).

Historical usage features (at least 24 hours old): usage_lag_96 (same time yesterday), usage_lag_672 (same time last week), roll_4h_d1 (4-hour rolling mean ending 24 hours ago), and roll_24h_d1 (24-hour rolling mean ending 24 hours ago).

Short-Term Features (Secondary Comparison):

Added usage_lag_1 (15 min ago), usage_lag_4 (1 hour ago), and roll_4h_s (4-hour rolling mean ending 15 min ago).

A hard assert guard explicitly banned Usage_kWh, lag_react, lead_react, CO2, lag_pf, lead_pf, and Load_Type from all model feature lists. Rows without complete 1-week history (the first week of January) were dropped.

3. Chronological Train / Validation / Test Split

To reflect real-world forecasting and prevent future leakage, the dataset was split strictly in time order without shuffling:

Training set: First 70%

Validation set: Next 15% (used for hyperparameter tuning, early stopping, model selection, and anomaly thresholds)

Test set: Final 15% (held out strictly for final evaluation)

4. Baselines and Models

Models were evaluated using MAE (Mean Absolute Error) and RMSE (Root Mean Squared Error) in kWh per 15 minutes.

Day-Ahead Baselines:

Same time yesterday (lag 96)

Same time last week (lag 672)

Average of the same time over the last 4 weeks

Machine Learning Models:

Linear Regression: One-hot encoded hour_weekend and dow, combined with numeric lag/rolling features in a scikit-learn Pipeline.

Random Forest Regressor: Grid-searched over min_samples_leaf (5, 20, 50) and max_features (0.5, 1.0) with n_estimators=200.

XGBoost Regressor: Grid-searched over max_depth (3, 5, 7) and min_child_weight (1, 20) with learning_rate=0.05 and early stopping on validation MAE.

Short-Term Benchmark:

Compared a short-term XGBoost model against a 15-minute persistence baseline (usage_lag_1).

5. Interpretability

Generated SHAP (TreeExplainer) summary bar and beeswarm plots on an 800-row sample of the test set to quantify each feature's contribution and direction of effect on the best tree-based model.

6. Anomaly Detection Approach

Defined shift windows: Day (08:00–16:59), Evening (17:00–20:59 on weekdays), and Night (all other hours).

Computed residual gap = actual - predicted.

Derived anomaly thresholds strictly from the validation set as 2 * std(gap) per (WeekStatus, shift).

Flagged test readings as Higher (gap > threshold), Lower (gap < -threshold), or Normal.

Grouped consecutive flagged readings of the same direction into discrete events with total duration, actual vs. expected kWh, gap kWh, and average lagging power factor.
