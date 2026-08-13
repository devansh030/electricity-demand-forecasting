# Electricity Demand Forecasting

## Overview

This project investigates whether weather information can improve the prediction of daily peak electricity demand.

The analysis combines:

- Ausgrid Distribution Zone Substation electricity-demand data
- Bureau of Meteorology (BOM) weather data
- Historical demand and calendar information

The analysis focuses on the **City North 132/11kV substation** and predicts daily peak electricity demand in megawatts (MW).

Two machine-learning algorithms are compared:

- Random Forest Regression
- Support Vector Regression (SVR)

The main objective is to compare models using only historical demand/calendar information with models that also include weather variables.

---

## Project Structure

Recommended repository structure:

```text
electricity-demand-forecasting/
│
├── electricity_demand_forecasting.ipynb
├── README.md
│
├── DATA_DIR/
│   ├── FY2025 Distribution Zone Substation Data.zip
│   ├── max temp 2024.csv
│   ├── max temp 2025.csv
│   ├── min temp 2024.csv
│   ├── min temp 2025.csv
│   ├── rainfall 2024.csv
│   └── rainfall 2025.csv
│
├── figures/
│   ├── daily_peak_demand.png
│   ├── temp_vs_peak_demand.png
│   ├── chronological_split.png
│   ├── model_results_table.png
│   ├── actual_vs_predicted.png
│   └── permutation_importance_rf_svr.png
│
├── final_modelling_dataset.csv
├── model_results.csv
├── random_forest_feature_importance.csv
└── svr_feature_importance.csv
