# Apple Stock Price Forecasting: ARIMA vs SARIMA

A time-series forecasting project that explores Apple's (AAPL) historical stock prices and compares statistical forecasting approaches.

## Project objective

Explore historical closing prices, check stationarity, train ARIMA and SARIMA models, and compare their forecasts against a simple naive baseline using a chronological holdout set.

## Notebooks

| Notebook | Description |
|---|---|
| [Original exploration notebook](Stock%20Price%20Forecasting%20using%20ARIMA%20%26%20SARIMA.ipynb) | Initial exploration of AAPL prices, ADF testing, differencing, and an ARIMA forecast. |
| [Model evaluation notebook](Stock_Forecasting_ARIMA_SARIMA_Evaluation.ipynb) | Improved workflow with chronological train/test split, ARIMA and SARIMA comparison, naive baseline, MAE/RMSE/MAPE, residual plot, and a 10-business-day forecast. |

## Workflow in the evaluation notebook

1. Download adjusted AAPL daily prices from Yahoo Finance (2021-01-01 to 2024-01-01).
2. Inspect the data and visualize the closing-price series.
3. Run the Augmented Dickey-Fuller test on the original and first-differenced series.
4. Split observations chronologically (first 80% for training, final 20% for testing).
5. Fit ARIMA (1, 1, 1) and SARIMA (1, 1, 1) x (1, 1, 1, 5) on the training set.
6. Compare both models with a naive last-training-value baseline.
7. Calculate MAE, RMSE, and MAPE on the held-out test period and visualize actual versus predicted prices.
8. Inspect ARIMA residuals and generate a 10-business-day forecast after fitting on all available observations.

## Evaluation

The notebook calculates metrics at runtime. No performance values are hard-coded in this README. Identify the best model from the test-period results after executing the notebook; SARIMA is not assumed to outperform ARIMA.

## Tools and libraries

- Python
- yfinance
- pandas and NumPy
- Matplotlib
- statsmodels
- scikit-learn

## Run the project

1. Open the evaluation notebook in Google Colab or Jupyter Notebook.
2. Run the installation cell.
3. Run all cells from top to bottom with internet access so the notebook can retrieve AAPL data from Yahoo Finance.

## Limitations

- The seasonal period of five trading sessions is a modeling assumption for comparison, not a proven market pattern.
- Results depend on the selected historical period and train/test split. Walk-forward validation would provide a stronger assessment.
- These univariate models do not include news, company fundamentals, macroeconomic variables, or other external drivers.
- This is an educational project, not investment advice. Historical performance does not guarantee future results.
