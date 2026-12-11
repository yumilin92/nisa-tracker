# NISA Tracker

A small web app for tracking a Japanese NISA portfolio: current prices, gain and loss in yen, how much of the NISA growth limit is used, and a simple volatility-based risk tier.

Live demo: https://nisa-tracker-app.onrender.com

## What it does

- Current prices from Yahoo Finance via `yfinance` for the two tracked funds (tickers `2558.T` and `2559.T`) and USD/JPY.
- Portfolio calculator: cost, current value and gain per position and in total.
- NISA growth-limit tracker, measured at cost against the limit in `backend/portfolio.py`.
- Risk tier per fund and for the portfolio, from the annualized volatility of daily returns over the last year: below 15% is Low, below 25% Medium, otherwise High.
- Price history chart for 1 month to 2 years.

## How it works

The FastAPI backend (`backend/`) exposes `/prices`, `/history/{fund_name}`, `/portfolio` and `/risk`. Prices are fetched from `yfinance` on every request; nothing is stored. The React + Vite frontend (`frontend/`) calls the API and draws the chart with Recharts. Both are deployed on Render.

Portfolio volatility is the cost-weighted sum of each fund's volatility. That ignores correlation between the funds, so it overstates the risk of a diversified mix.

## Limitations and next steps

- Positions live only in the browser session and are lost on reload.
- No caching: every request goes to Yahoo Finance, which is slow and can hit rate limits.
- Only the growth limit is tracked, and only at cost. The tsumitate limit is defined but not used.
- Portfolio risk ignores correlation. Using the covariance matrix of daily returns would give the real portfolio volatility.
- The API URL is hard-coded in the frontend components, and there are no tests yet.

## How to run

Backend:

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload        # http://127.0.0.1:8000/docs
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

The frontend calls the deployed API (`https://nisa-tracker.onrender.com`). To use a local backend, change the `API` constant in `src/App.jsx`, `src/components/HistoryChart.jsx` and `src/components/RiskCard.jsx`.

## Structure

```
backend/
  main.py        # FastAPI routes
  prices.py      # yfinance prices and history
  portfolio.py   # position and portfolio maths, NISA limits
  risk.py        # volatility and risk tiers
frontend/src/
  App.jsx        # page layout and state
  components/    # price cards, portfolio form and table, risk card, history chart
```

Stack: Python, FastAPI, yfinance, NumPy, React, Vite, Recharts, Render.
