# Interactive Stock Tracker

A Streamlit web app for stock portfolio analysis — pick any tickers and any year at runtime and get returns, volatility, and correlation analysis on demand.

Companion project to [stock-price-tracker](https://github.com/waseeishtiaque/stock-price-tracker), which does the same analysis in a fixed Jupyter notebook (AAPL/MSFT/JPM, 2024 only). This app makes the same pipeline interactive.

## What it does

- Lets you enter any comma-separated tickers and pick any year from a dropdown
- Downloads historical price data from Yahoo Finance via `yfinance`
- Visualizes close prices, normalized performance (base = 100), daily returns, and 30-day rolling volatility
- Computes a return/risk correlation matrix (for multi-ticker portfolios)
- Produces a summary report (total return, average daily return, volatility, best/worst day) per ticker

## Tools

- Python 3.10
- pandas
- yfinance
- matplotlib
- Streamlit

## Running it

```bash
pip install -r requirements.txt
streamlit run app.py
```
