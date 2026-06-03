# Kraft Heston Welfare Gain Under Real World Frictions

Research project measuring how much of the theoretical Kraft and Heston stochastic volatility welfare gain survives once you add real world constraints. Coauthored with a university professor.

## The question

Kraft (2005), building on Heston (1993), derived a closed form optimal allocation for a CRRA investor under stochastic volatility. Under perfect info and zero costs, it dominates static allocations. In practice you face:

- Rolling parameter estimation error (you don't know true mu, kappa, theta, rho, xi, v0)
- Transaction costs from rebalancing as variance moves
- Leverage constraints (Reg T, broker margin)
- Discrete trading vs continuous time math

How much welfare gain actually survives?

## Method

- SPX daily returns 2000 to 2025
- 3 month Treasury rates from FRED
- Realized variance from 5 minute SPY bars via Alpaca
- VIX as ex ante variance proxy
- Heston parameter estimation via MLE and Bayesian methods on rolling windows
- Kraft (2005) closed form via Riccati ODE
- Benchmarks: 60/40, constant vol targeting, buy and hold SPX

## Status

| Phase | Status |
|-------|--------|
| Data pipeline | In progress |
| Parameter estimation | Planned |
| Allocation backtest | Planned |
| Welfare gain decomposition | Planned |

## Stack

Python, NumPy, pandas, scipy, statsmodels, FRED API, Alpaca API
