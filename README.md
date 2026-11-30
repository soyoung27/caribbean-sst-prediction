# Seven-Day-Ahead Sea Surface Temperature Forecasting Using Machine Learning

## Project Overview

This project was conducted as part of my MSc Data Science dissertation at Birkbeck, University of London.

The study explores the application of machine learning models to seven-day-ahead sea surface temperature (SST) forecasting using historical SST observations and meteorological variables.

## Data Source

- **Source:** NOAA National Data Buoy Center (NDBC)
- **Station:** 42057, Western Caribbean Sea
- **Period:** 2023–2025

## Methodology

- Data collection, cleaning and daily aggregation
- Feature engineering, including lag features, rolling averages, cyclical seasonal encoding and meteorological variables
- Chronological train/test splitting with a seven-day buffer to prevent training targets from overlapping with the test period
- Correlation analysis
- Model development and performance evaluation
- Monthly forecasting error analysis
- Residual analysis and feature importance analysis

## Models

- Persistence Model (baseline)
- Linear Regression
- Random Forest
- XGBoost

## Model Evaluation

Model performance was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)

## Key Findings

XGBoost outperformed Random Forest on the test dataset across all three evaluation metrics.

Additional analyses were conducted to examine monthly forecasting performance, residual patterns and feature importance.

## Repository Structure

The Jupyter notebooks contain the data preparation, feature engineering, train/test splitting, correlation analysis, model development and model evaluation procedures described in the dissertation.

Each subsequent notebook incorporates code from the preceding stages, along with additional analyses or visualisations. The notebooks are listed below in the order in which the analysis was developed.

1. `noaa_data_download.ipynb`
2. `Data_preparation.ipynb`
3. `Feature_Engineering.ipynb`
4. `Train_Test_split.ipynb`
5. `Correlation_Analysis.ipynb`
6. `Correlation_Analysis_Graph.ipynb`
7. `Implement_Models.ipynb`
8. `Monthly_MAE_analysis.ipynb`
9. `Monthly_MAE_plot.ipynb`
10. `Actual_vs_Predicted_SST_plot.ipynb`
11. `Residuals_over_time_(XGBoost).ipynb`
12. `Feature_Importance.ipynb`
13. `Feature_Importance_Values.ipynb`
