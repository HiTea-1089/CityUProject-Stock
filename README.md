<div align="center">
  <img src="banner.jpeg" width="100%" alt="Stock Market Analysis & Prediction System">
</div>

# ML and DL Based Stock Analysis and Forecasting

This project implements machine learning and deep learning models to analyze and predict stock market movements, with a focus on S&P 500 futures and Apple stock price data.

## Overview

This project explores historical stock market data from January 1, 2015 to December 10, 2024, applying various machine learning and deep learning techniques to uncover market patterns and forecast future price trends. The implementation compares classical regression methods with modern deep learning architectures such as LSTM and GRU networks to evaluate their effectiveness in time series forecasting.

## Features

- Historical data analysis of S&P 500 futures and Apple stock prices
- Data preprocessing and feature engineering pipeline
- Time series analysis and forecasting
- Implementation of multiple prediction models (Linear Regression, XGBoost, LSTM, GRU)
- Model performance evaluation and comparison
- Visualization of predicted vs. actual price trends

## Dataset

- **Date range:** January 1, 2015 – December 10, 2024
- **Features:** Date, Price, Open, High, Low, Volume, Change %
- **Frequency:** Daily market data points
- **Size:** Over 2,500 trading days of historical data
- **Files:**
  - `Apple Stock Price History.csv` — historical Apple (AAPL) stock price data
  - `S&P 500 Futures Historical Data.csv` — historical S&P 500 futures data
  - `Data Sources.txt` — details on where the datasets were obtained

## Models

| Model | Type | File |
|---|---|---|
| Linear Regression | Classical ML | Implemented in `main.ipynb` |
| XGBoost Regressor | Gradient Boosting | Implemented in `main.ipynb` |
| LSTM | Deep Learning | `lstm_model.pt` |
| GRU | Deep Learning | `gru_model.pt` |

## Project Structure

```
CityUProject-Stock/
├── Apple Stock Price History.csv
├── S&P 500 Futures Historical Data.csv
├── Data Sources.txt
├── main.ipynb
├── gru_model.pt
├── lstm_model.pt
└── README.md
```

## Dependencies

- numpy
- pandas
- torch
- seaborn
- matplotlib
- scikit-learn
- statsmodels
- xgboost
- tqdm

Install all dependencies with:

```bash
pip install numpy pandas torch seaborn matplotlib scikit-learn statsmodels xgboost tqdm
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/HiTea-1089/CityUProject-Stock.git
   cd CityUProject-Stock
   ```
2. Install the required dependencies (see above).
3. Open and run `main.ipynb` in Jupyter Notebook or JupyterLab to explore the data analysis and model training pipeline.
4. Pre-trained LSTM and GRU model weights (`lstm_model.pt`, `gru_model.pt`) are provided and can be loaded directly for inference without retraining.

## Methodology

The workflow follows a standard time series forecasting pipeline: raw data is cleaned and preprocessed, relevant features are engineered from price and volume data, and the dataset is split into training and testing sets. Classical models (Linear Regression, XGBoost) are trained as baselines, while deep learning models (LSTM, GRU) are trained to capture sequential dependencies in the price movements. Model performance is then evaluated using standard regression metrics and visualized against actual market data.

## License

No license has been specified for this repository. Please contact the repository owner for usage permissions.
