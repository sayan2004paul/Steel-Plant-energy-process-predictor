Problem Statement

Background and Motivation

Electricity is one of the largest operating costs and a major contributor to carbon emissions in steelmaking. Plant energy managers need reliable visibility into expected electricity demand—not just to plan operations and costs, but also to spot unusual consumption periods that may indicate equipment idling, unscheduled runs, or power quality issues.

Objective

This project builds a day-ahead energy forecasting and anomaly-flagging prototype for a steel plant using 15-minute operational readings from 2018. Specifically, it aims to:

Forecast electricity usage (Usage_kWh) 24 hours ahead using only information genuinely available at forecast time (calendar features and historical usage from at least one day earlier).

Flag unusual consumption periods where actual electricity usage deviates significantly from the day-ahead forecast, providing actionable leads for plant staff to investigate.

Summarize energy and power-factor efficiency by shift to highlight when the plant consumes the most energy under low power factor conditions.

Scope and Constraints

Data source: UCI Steel Industry Energy Consumption dataset (ID 851, CC BY 4.0; Sathishkumar V E, Shin, and Cho), containing 35,040 readings at 15-minute intervals from January 1 to December 31, 2018.

Strict leakage prevention: Because concurrent readings such as CO2(tCO2), reactive power, power factor, and Load_Type are measured simultaneously with electricity usage, they cannot be used as inputs for a day-ahead forecast.

Prototype status: This model does not have access to production schedules, maintenance logs, shutdown calendars, or holiday lists. Flags are investigative leads—not confirmed proof of waste.

Success Criteria

Outperform standard day-ahead baselines (same time yesterday, same time last week, and 4-week same-time average) on a held-out chronological test set.

Keep model selection strictly on the validation set to prevent test-set overfitting.

Deliver an interactive, easy-to-navigate Streamlit dashboard for reviewing forecasts, flagged events, and shift-level efficiency.
