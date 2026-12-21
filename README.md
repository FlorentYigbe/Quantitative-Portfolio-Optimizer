# Quantitative Portfolio Optimizer

**Author:** Florent Yigbe | **Program:** BSc, Mathematics in Business and Economics

A quantitative portfolio optimization, risk analysis, and out-of-sample backtesting framework built in Python. This project implements Modern Portfolio Theory (Markowitz mean-variance optimization) alongside two distinct Monte Carlo simulations across a diversified 10-asset multi-class universe.

---

## Project Overview

The notebook evaluates how static portfolios optimized on historical data perform on unseen future market regimes without data leakage:

1. **Data Collection & Strict Train/Test Split (`2021–2025`):**
   * **Universe (10 Assets):** US & European Equities (`NVDA`, `JPM`, `ASML`, `SAP`, `BNP.F`, `MOH.F`), Fixed Income (`TLT`, `LQD`), and Commodities (`GLD`, `DBA`).
   * **Benchmark:** S&P 500 ETF (`SPY`).
   * **In-Sample (Train):** `2021-01-01` to `2024-12-31` (992 trading days) — parameter estimation & optimization.
   * **Out-of-Sample (Test):** `2025-01-01` to `2025-12-31` (244 trading days) — unseen performance & risk evaluation.
   * **Constraints:** Long-only ($w_i \ge 0$), fully invested ($\sum w_i = 1$), max allocation cap ($w_i \le 25\%$), and constant risk-free rate ($r_f = 4.5\%$).

2. **In-Sample Statistical Analysis:**
   * Annualized expected returns ($\mu$), volatilities ($\sigma$), Sharpe ratios, and asset correlation matrix heatmap.

3. **Mean-Variance Optimization (`SLSQP`):**
   * **Max Sharpe Ratio Portfolio:** $\max_w \frac{w^\top \mu - r_f}{\sqrt{w^\top \Sigma w}}$
   * **Minimum Volatility Portfolio:** $\min_w \sqrt{w^\top \Sigma w}$
   * **Equal Weight Benchmark ($1/N$):** $w_i = 10\%$ per asset.

4. **Monte Carlo A — Efficient Frontier:**
   * Simulates **10,000 random portfolios** via Dirichlet sampling under the 25% weight cap and plots the exact Efficient Frontier curve.

5. **Out-of-Sample Backtest & Risk Metrics (`2025`):**
   * Evaluates fixed weights from 2024 on unseen 2025 data using **CAGR**, **Annualized Volatility**, **Sharpe Ratio**, **Daily VaR (95%)**, **Daily CVaR / Expected Shortfall (95%)**, and **Maximum Drawdown (Max DD)**.

6. **Monte Carlo B — 1-Year Forward Wealth Simulation:**
   * Simulates **1,000 correlated return paths** over 252 trading days ($r_t \sim \mathcal{N}(\mu_d, \Sigma_d)$) on a **$1,000,000** initial portfolio to estimate terminal wealth distribution, loss probability, and 1-Year VaR/CVaR (95%).

---

## Out-of-Sample Results (`2025`)

| Strategy | CAGR | Volatility | Sharpe Ratio | Daily VaR (95%) | Daily CVaR (95%) | Max Drawdown |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Max Sharpe** | **37.59%** | 18.62% | 1.78 | -1.54% | -2.67% | -15.43% |
| **Min Vol** | 20.91% | **8.39%** | **1.96** | **-0.68%** | **-1.12%** | **-6.03%** |
| **Equal Weight** | 28.26% | 15.77% | 1.51 | -1.34% | -2.17% | -14.22% |
| **S&P 500 (`SPY`)** | 19.57% | 19.43% | 0.78 | -1.63% | -2.69% | -18.76% |

### Key Takeaways
* **Strong Risk-Adjusted Outperformance:** Both optimized strategies outperformed the **S&P 500** (`19.57%` CAGR, `0.78` Sharpe) on unseen 2025 data. **Max Sharpe** delivered the highest return (**`37.59%` CAGR**), driven by max-capped allocations to `NVDA` (`25.0%`), `DBA` (`25.0%`), `GLD` (`22.0%`), and `JPM` (`19.4%`).
* **Superior Downside Protection:** **Min Vol** achieved the highest Sharpe ratio (**`1.96`**), cutting volatility by more than half (`8.39%` vs. `19.43%` for `SPY`) and limiting Maximum Drawdown to **`-6.03%`**.
* **1-Year Monte Carlo Risk Profile:** On a $1,000,000 initial investment in the Max Sharpe portfolio, the simulated median terminal wealth is **$1,324,879** with a **5.2%** probability of loss and a 1-Year CVaR (95%) of **-6.1%** (`-$61,248`).

---

## Getting Started

### Prerequisites
Install the required Python libraries:

```bash
pip install numpy pandas yfinance scipy matplotlib seaborn jupyter
```

### Running the Notebook
1. Clone the repository:
   ```bash
   git clone https://github.com<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. Open the `.ipynb` file and run all cells.

---

## Limitations & Future Improvements
* **Estimation Error:** Sample means ($\mu$) and covariances ($\Sigma$) are sensitive to historical noise; implementing **Ledoit-Wolf shrinkage** or **Black-Litterman** views would improve stability.
* **Fat Tails:** Multivariate normal Monte Carlo simulations underestimate extreme tail events compared to **Student-$t$ copulas** or **historical bootstrapping**.
* **Market Frictions:** Future iterations can incorporate **periodic rebalancing** (e.g., quarterly) alongside transaction costs and turnover constraints.

