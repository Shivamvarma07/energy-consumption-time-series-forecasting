# Energy Consumption Time Series Analysis & SARIMA Forecasting

An end-to-end time series analysis and forecasting project using Python and statistical methods. This project explores monthly energy consumption data, investigates trend and seasonal patterns, examines stationarity, applies transformations, and builds a seasonal SARIMA model to forecast energy consumption.

## Project Overview

The objective is to understand historical energy consumption patterns and apply time series forecasting techniques to estimate future consumption.

The project follows a structured analytical workflow:

1. **Data Preparation:** Load the dataset, convert monthly dates into datetime format, and establish a time-based index.
2. **Exploratory Data Analysis:** Examine descriptive statistics, visualize the time series, and analyze distributions using histograms, KDE plots, and yearly boxplots.
3. **Seasonal Decomposition:** Explore trend, seasonal, and residual components using additive and multiplicative decomposition.
4. **Stationarity Analysis:** Investigate rolling statistics and apply the Augmented Dickey-Fuller (ADF) test.
5. **Transformations:** Explore log, square-root, and Box-Cox transformations to investigate variance stabilization.
6. **Autocorrelation Analysis:** Examine ACF and PACF plots to understand temporal dependencies.
7. **Smoothing and Differencing:** Apply moving averages, exponential smoothing, and differencing techniques.
8. **Forecasting:** Train a seasonal SARIMA model and evaluate its predictions against a held-out test period.

## Dataset Details

- **Observation frequency:** Monthly
- **Time period:** January 2004 – December 2015
- **Total observations:** 144
- **Target variable:** Energy Consumption
- **Missing values:** None reported in the notebook

The dataset contains monthly energy consumption observations.

## Forecasting Methodology

A seasonal autoregressive integrated moving average model (SARIMA) was implemented using `statsmodels`.

**Model configuration:**

- Non-seasonal order: `(1, 1, 1)`
- Seasonal order: `(1, 1, 1, 12)`
- Training period: January 2004 – December 2013
- Testing period: January 2014 – December 2015
- Forecast horizon: 24 months

The model was fitted on log-transformed energy consumption data. Forecasts were converted back to the original scale for evaluation.

## Model Evaluation

The model was evaluated using three regression metrics:

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 36.07 |
| Root Mean Squared Error (RMSE) | 39.81 |
| Mean Absolute Percentage Error (MAPE) | 7.78% |

These results represent the notebook's recorded evaluation on the 2014–2015 test period.

**Model limitation:** The notebook reports a SARIMA convergence warning during model fitting. The reported metrics should therefore be interpreted with this limitation in mind.

## Technologies Used

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** Statsmodels
- **Forecasting:** SARIMAX / SARIMA
- **Model Evaluation:** Scikit-learn
- **Additional Statistical Methods:** SciPy

## Repository Contents

- `Time_series_forecasting (1).ipynb` — Jupyter Notebook containing the analysis, visualizations, statistical tests, model training, and forecasting evaluation.
- `README.md` — Project documentation.

**Dataset note:** The notebook references a file named `dataset.csv`. Its source and redistribution permissions have not been established in this documentation. Check the dataset's licensing before including it in this public repository.

## Key Learning Outcomes

- Understanding time series data and temporal patterns.
- Performing exploratory time series analysis.
- Identifying trend, seasonality, and non-stationarity.
- Applying statistical transformations and differencing.
- Interpreting ACF, PACF, and ADF test results.
- Implementing seasonal forecasting using SARIMA.
- Evaluating forecasting performance using MAE, RMSE, and MAPE.

---

**Project Category:** Data Science | Time Series Analysis | Statistical Forecasting
