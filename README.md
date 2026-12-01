# Quantitative Portfolio Optimization

Mean-variance optimization, out-of-sample backtest and Monte Carlo simulation on a multi-asset portfolio.

## Assets
The model uses **12 assets** across 4 classes (2016–2026, daily data via `yfinance`):

| Class | Tickers |
|---|---|
| US Equities | MSFT, JPM, PG, XOM |
| International Equities | ASML, TSM |
| Fixed Income | TLT, LQD, TIP, EMB |
| Commodities | GLD, DBA |

Benchmark: S&P 500 (`^GSPC`).

## Methodology
* **Asset statistics**: annualized return, volatility, Sharpe ratio and correlation matrix.
* **Optimization** (`scipy`, SLSQP): Max Sharpe and Min Volatility portfolios, long-only, fully invested, 25% cap per asset, compared with an Equal Weight portfolio.
* **Monte Carlo A**: 10,000 random portfolios to draw the efficient frontier.
* **Out-of-sample backtest**: weights optimized on 2016–2022 and evaluated on 2023–2025 against the S&P 500 (CAGR, volatility, Sharpe, VaR, CVaR).
* **Monte Carlo B**: 1,000 one-year simulations (252 days) of the Max Sharpe portfolio from a multivariate normal distribution, giving a distribution of final wealth, probability of loss, VaR and CVaR.

$$\text{Sharpe} = \frac{\mu_p - r_f}{\sigma_p} \qquad \sigma_p = \sqrt{w^\top \Sigma\, w} \qquad \text{VaR}_{95\%} = Q_{5\%}(r)$$

## Usage
```bash
pip install numpy pandas yfinance seaborn matplotlib scipy jinja2
jupyter notebook Portfolio_Optimizer.ipynb
```

## Limitations
* Normality assumption may underestimate extreme tail risk (99% VaR, CVaR).
* Historical returns and covariances are noisy estimates of future ones (estimation error); the Monte Carlo median is not a forecast.
* No transaction costs, taxes or rebalancing.

## Author
Florent Yigbe, Mathematics in Business and Economics
