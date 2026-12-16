# Value Regime Portfolio

> A reproducible, event-driven trading system that integrates fundamental valuation, regime-aware execution timing, and risk-managed portfolio construction for a concentrated equity portfolio — and is validated against *backtest overfitting*, not just backtested.

![status](https://img.shields.io/badge/status-research--in--progress-yellow)
![python](https://img.shields.io/badge/python-3.11%2B-blue)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Why this exists

Most retail-facing algorithmic trading tools implement one discipline in isolation — a fundamental screen, a technical signal, or a mean-variance optimiser — and report Sharpe ratios that rarely survive genuine out-of-sample testing. Naive order placement and ad-hoc position sizing also erode realised returns relative to what a disciplined, risk-controlled process would capture.

Converge Trader investigates whether combining four separately well-established disciplines into one auditable, event-driven pipeline — and screening every result for overfitting before reporting it — produces risk-adjusted performance that holds up, for a concentrated (max. 10-position), long-only equity portfolio.

**This is not a live trading bot.** It runs against a broker paper-trading account only; no real capital is ever placed, and nothing here is investment advice.

## What's original here

The individual building blocks below are all established theory. The contribution is their **integration** into one pipeline, plus the explicit overfitting controls most retail-facing backtests skip:

| Discipline | Established theory it draws on |
|---|---|
| Fundamental quality-value screening & intrinsic valuation | Graham (1949); Greenblatt (2005); Damodaran (2012) |
| Regime-aware execution timing | Hamilton (1989); Ang & Bekaert (2002); Hasbrouck (2007) |
| Concentrated-portfolio construction under estimation error | Markowitz (1952); Black & Litterman (1992); Ledoit & Wolf (2004); Kelly (1956) |
| Leakage-resistant validation & overfitting detection | López de Prado (2018); Bailey & López de Prado (2014) |

## Architecture — five layers

1. **Fundamental & Valuation** — screens a historical equity universe on ROIC > 15%, D/E < 0.5, and multi-year FCF stability; ranks survivors by DCF / Owner-Earnings intrinsic value; advances only names at ≥25% margin of safety.
2. **Technical & Execution** — classifies VIX term structure, credit spreads, and market breadth into regime states; times entries/exits with VWAP deviation and ATR thresholds; executes via the IBKR TWS API (`ib_async`) in **paper-trading mode only**.
3. **Portfolio Construction & Risk** — allocates capital via Black-Litterman with Ledoit-Wolf shrinkage covariance, inverse-ATR vol-parity, and fractional-Kelly sizing, bounded by single-name, sector-correlation, and CVaR limits.
4. **Backtesting & Validation** — Walk-Forward Optimisation and Combinatorial Purged Cross-Validation (CPCV); every result is additionally screened with the Probability of Backtest Overfitting (PBO) and Deflated Sharpe Ratio before being reported.
5. **Governance & Compliance** — structured audit logging and kill-switch controls modelled on MiFID II RTS 6 / SEC Rule 15c3-5 *principles*, for deterministic academic audit — not a claim of regulatory status.

## Evaluation

Benchmarked against three independent baselines: a passive buy-and-hold index, an equal-weighted (1/N) portfolio of the screened universe, and a technical-momentum strategy. Primary metrics: Sharpe, Sortino, Calmar, Maximum Drawdown, CVaR. A held-out test window is never inspected until final write-up.

## Getting started

```bash
git clone <repo-url>
cd converge-trader
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```
