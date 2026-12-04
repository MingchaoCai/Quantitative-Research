# Quantitative Finance Research

Independent quantitative finance research projects focusing on systematic trading, quantitative investment strategies, and financial market analysis.

Projects are developed using **Python, statistical modelling, and empirical backtesting**, with an emphasis on understanding financial intuition, evaluating risk-adjusted performance, and examining the robustness of quantitative strategies.

## Featured Project — Gold CTA Strategy Replication

**[View Research Notebook](04-CTA/Gold-Time-Series-Momentum-Strategy/Gold-CTA.ipynb)**

**Research Question:** Can a systematic gold trading strategy combining time-series momentum, monetary policy signals, and volatility scaling improve risk-adjusted performance relative to passive gold investment?

### Strategy Overview

A long-only gold allocation strategy constructed using three components:

- **Time-Series Momentum:** Compares 6-month and 12-month GLD returns against corresponding Treasury bill return benchmarks.
- **Monetary Policy Signal:** Compares the US 2-year Treasury yield with the 20-day moving average of the Effective Federal Funds Rate.
- **Volatility Scaling:** Uses EWMA volatility estimation to dynamically adjust gold exposure against a 15% volatility target.

The strategy is evaluated against GLD Buy-and-Hold and a Momentum + Volatility benchmark.

### Preliminary Backtesting Results

Historical backtest: approximately 2006–2026.

| Metric | Buy & Hold | Momentum + Volatility | Full CTA |
|---|---:|---:|---:|
| CAGR | 9.34% | 8.65% | 8.27% |
| Annualised Volatility | 18.60% | 11.50% | 8.97% |
| Sharpe Ratio | 0.479 | 0.626 | 0.734 |
| Maximum Drawdown | −45.56% | −24.92% | −12.71% |
| Average Gold Exposure | 100.00% | 56.04% | 40.10% |

**Preliminary Finding:** The Full CTA strategy achieves a higher Sharpe Ratio and lower maximum drawdown than the benchmarks, despite a lower CAGR.

Further analysis indicates that the monetary policy signal's relationship with subsequent gold returns varies across market periods, motivating additional robustness testing.

*Results are based on historical simulation and simplified assumptions, including a Treasury bill cash-return proxy and the exclusion of transaction costs and slippage. They do not represent live trading performance.*

### Research Progress

- [x] Market data collection, cleaning and alignment
- [x] Momentum, monetary policy and volatility signal construction
- [x] Strategy backtesting and benchmark comparison
- [x] Performance evaluation and exposure-matched analysis
- [x] Preliminary statistical significance and stability analysis
- [ ] Extended parameter sensitivity analysis
- [ ] Transaction cost and execution modelling
- [ ] Further out-of-sample and robustness validation

### Data & Tools

- **Market Data:** Yahoo Finance (GLD), Federal Reserve Economic Data — FRED
- **Python Libraries:** NumPy, Pandas, Matplotlib, SciPy, Statsmodels
- **Research Environment:** Jupyter Notebook

---

## Additional Research

**Portfolio Optimisation — On Hold**

An exploratory project examining equal-weight versus optimised portfolios, estimation error, and out-of-sample portfolio performance. Research implementation remains pending.

Future research interests include systematic investment strategies, relative-value approaches, and quantitative market analysis.

---

## Research Approach

The objective of this repository is to develop reproducible quantitative research through:

**Financial Intuition → Mathematical Modelling → Strategy Implementation → Backtesting → Statistical Evaluation → Robustness Analysis**

Projects are intended for research and educational purposes rather than live investment recommendations.