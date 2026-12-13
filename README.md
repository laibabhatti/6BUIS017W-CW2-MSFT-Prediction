# 6BUIS017W-CW2-MSFT-Prediction
## Author
Laiba Bhatti – w1986626 – 6BUIS017W

## About
This project predicts Microsoft's (MSFT) share price for the next trading day using linear regression and a random forest. Both models are compared with each other and with a simple baseline that guesses tomorrow's price is today's price. 

## How to run
1. Open the notebook in Google Colab by uploading the file or opening it from GitHub by using the repository link. 
2. Once open, click 'Run all' at the top to run all cells and load the full analysis. (Note this will only work if the user has a wifi connection and that by running the cells, fresh data will be downloaded. The CSV file contains the data used in the report.)

## Versions
- Python: 3.13.18
- pandas: 2.2.3
- numpy: 2.4.6
- yfinance: 0.2.66
- scikit-learn: 1.6.1

## Files
- `6BUIS017W_2CW.ipynb` – the Google Colab notebook with all Task A code such as downloading the data, the features, the linear regression, the charts and the random forest. 
- `msft_2021_2025.csv` – the daily MSFT (Microsoft) price data that were downloaded and used, including Open, High, Low, Close, Volume, Dividends and Stock Splits. 

## Data
- Source: Yahoo Finance
- Ticker: MSFT (Microsoft)
- Date range: 4th January 2021 - 31st December 2025 (1,255 trading days)
- Price field: adjusted Close
- Retrieved: 13/12/2026

## Features and target
- Features: SMA_20 (MA20), SMA_50 (MA50), EMA_20, RSI (14 day)
- Target: next trading day's Close
- Train/test split: 80% = training (17th March 2021 - 14th January 2025 (963 days)), 20% = testing (15th January 2025 - 30th December 2025 (241 days))

## Random seed
The seed number is 42 and it's a fixed number that controls the randomness and is used for the random forest so the results can be replicated.
