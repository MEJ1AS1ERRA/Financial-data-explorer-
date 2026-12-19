# Financial Data Explorer

> Personal project built from the beginning of my university career to learn how financial analysis works with real market data.
What it does:

A console-based CRUD system that connects to Yahoo Finance to analyze real stocks, build a portfolio, and apply investment logic — not just static datasets.

## What it does:

- **CRUD portfolio:** Create, read, search, and delete analyses, saved persistently in JSON
Portfolio analysis: Correlation heatmap, portfolio Sharpe average, and return comparison vs US Treasury Bond (^TNX)

- **Real market data:** Downloads historical prices with `yfinance` for 60+ companies by name or ticker (e.g. apple → AAPL)

- **Risk metrics:** Calculates annualized volatility and Sharpe Ratio from daily returns

- **Investment strategy:** Applies a "Quality at a Reasonable Price" rule using ROE > 15% and Earnings Yield > 5%

- **Return projection:** Estimates pessimistic / base / optimistic prices using a Gordon-Shapiro model: `Return = EY + g + Dividend`

- **Portfolio analysis:** Correlation heatmap, portfolio Sharpe average, and return comparison vs US Treasury Bond (^TNX)

- **Visualization:** Interactive charts with Plotly

  ## Tech stack:
Python, Pandas, yfinance, Plotly, JSON

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MEJ1AS1ERRA/Financial-data-explorer-/blob/main/financial_Data_explorer.ipynb)

How to run it:
Click "Open in Colab" and run the notebook. Choose option 1 to analyze an asset, option 2 to manage your portfolio.
