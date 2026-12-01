# Quantitative Portfolio Optimizer

Mean-variance optimization (SLSQP), downside risk modeling (VaR & CVaR), and benchmark evaluation across a 30-asset global multi-asset universe.

## Assets

The model uses **30 global assets** across 4 asset classes (2016–2026, 2,513 trading days via `yfinance`):

| Class | Tickers |
| :--- | :--- |
| **US Equities (10)** | `MSFT`, `NVDA`, `LLY`, `JPM`, `AMZN`, `PG`, `XOM`, `CAT`, `NEE`, `AMT` |
| **International Equities (10)** | `ASML`, `NSRGY`, `SAP`, `TM`, `SONY`, `TSM`, `BABA`, `HDB`, `VALE`, `RY` |
| **Fixed Income (6)** | `TLT`, `IEF`, `TIP`, `LQD`, `BNDX`, `EMB` |
| **Commodities (4)** | `GLD`, `SLV`, `USO`, `DBA` |

**Benchmark:** S&P 500 (`^GSPC`) & Equal-Weight Portfolio (`1/N`).

## Methodology

* **Asset Risk & Correlation Metrics:** Annualized return, annualized volatility, Sharpe ratio ($r_f = 4.5\%$), and cross-asset correlation heatmap.
* **Mean-Variance Optimization (`scipy.optimize`, SLSQP):** Construction of the **Maximum Sharpe Ratio** and **Minimum Volatility** portfolios under long-only ($w_i \ge 0$) and full-investment ($\sum w_i = 1$) constraints.
* **Downside Risk Modeling:** Historical Value-at-Risk (VaR) and Conditional Value-at-Risk (CVaR) evaluated at **95\%** and **99\%** confidence levels on a €1,000,000 portfolio.
* **Performance Evaluation:** Cumulative return growth (€1 invested) and risk-adjusted metrics compared against an Equal-Weight portfolio and the S&P 500.

$$\text{Sharpe} = \frac{\mu_p - r_f}{\sigma_p} \qquad \sigma_p = \sqrt{w^\top \Sigma w} \qquad \text{VaR}_{95\%} = Q_{5\%}(r) \qquad \text{CVaR}_{95\%} = \mathbb{E}[r \mid r \le \text{VaR}_{95\%}]$$

## Usage

```bash
pip install -r requirements.txt
jupyter notebook "Portfolio Optimizer.ipynb"
```

## Limitations & Future Improvements

* **In-sample optimization (look-ahead bias):** Static weights optimized once over the full 2016–2026 window; future extension includes a walk-forward rolling backtest with periodic rebalancing.
* **Mean-variance & normality assumptions:** Relies on historical mean returns and a sample covariance matrix; could be extended with Ledoit-Wolf shrinkage, Black-Litterman, or Hierarchical Risk Parity (HRP).
* **No market frictions:** Excludes transaction costs, slippage, taxes, and FX hedging costs for international holdings.

## Author

**Florent Yigbe** — Mathematics in Business and Economics
