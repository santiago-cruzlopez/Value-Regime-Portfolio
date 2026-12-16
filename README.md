# Value Regime Portfolio

> A reproducible, event-driven trading system that integrates fundamental valuation, regime-aware execution timing, and risk-managed portfolio construction for a concentrated equity portfolio — and is validated against *backtest overfitting*, not just backtested.

![status](https://img.shields.io/badge/status-research--in--progress-yellow)
![python](https://img.shields.io/badge/python-3.11%2B-blue)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Why this exists

Most retail-facing algorithmic trading tools implement one discipline in isolation — a fundamental screen, a technical signal, or a mean-variance optimiser — and report Sharpe ratios that rarely survive genuine out-of-sample testing. Naive order placement and ad-hoc position sizing also erode realised returns relative to what a disciplined, risk-controlled process would capture.

Value Regime Portfolio investigates whether combining four separately well-established disciplines into one auditable, event-driven pipeline — and screening every result for overfitting before reporting it — produces risk-adjusted performance that holds up, for a concentrated (max. 10-position), long-only equity portfolio.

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
cd value-regime-portfolio
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Configure data and broker credentials in `.env` (see `.env.example`). **Never commit real credentials.**

```bash
pytest                   # run unit tests
python -m vrp.screen      # run the fundamental screening layer
python -m vrp.backtest    # run the walk-forward / CPCV backtest
```

## Repository structure

```
value-regime-portfolio/
├── vrp/
│   ├── screening/      # Layer 1 — fundamental & valuation
│   ├── execution/      # Layer 2 — regime filter & paper-trading execution
│   ├── portfolio/      # Layer 3 — allocation & risk management
│   ├── backtest/       # Layer 4 — WFO, CPCV, PBO, Deflated Sharpe
│   └── governance/      # Layer 5 — audit logging, kill-switches
├── tests/
├── notebooks/           # exploratory analysis, not used for reported results
├── data/                # not committed — see data-sourcing note below
└── README.md
```

## Data

Point-in-time fundamentals (to avoid survivorship bias) are sourced from a licensed provider (e.g. Nasdaq Data Link/Sharadar, Norgate, or WRDS). If no licensed source is available, the universe falls back to current index constituents, with that limitation documented in results. No raw vendor data is committed to this repository.

## Academic context

This repository is the practical artefact accompanying an MSc Computer Science dissertation (University of Wolverhampton, module 7CS077/UZ1). It uses only publicly available market/fundamental data and a broker paper-trading account — no human participants, no personal data, no real capital.

## References

Ang, A. and Bekaert, G. (2002) 'International Asset Allocation with Regime Shifts', *Review of Financial Studies*, 15(4), pp. 1137–1187.
Bailey, D.H. and Lopez de Prado, M. (2014) 'The Deflated Sharpe Ratio', *Journal of Portfolio Management*, 40(5), pp. 94–107.
Black, F. and Litterman, R. (1992) 'Global Portfolio Optimization', *Financial Analysts Journal*, 48(5), pp. 28–43.
Damodaran, A. (2012) *Investment Valuation*. 3rd edn. Hoboken, NJ: Wiley.
Graham, B. (2006) *The Intelligent Investor*. Revised edn. New York: HarperBusiness. (Originally published 1949.)
Greenblatt, J. (2005) *The Little Book That Beats the Market*. Hoboken, NJ: Wiley.
Hamilton, J.D. (1989) 'A New Approach to the Economic Analysis of Nonstationary Time Series and the Business Cycle', *Econometrica*, 57(2), pp. 357–384.
Hasbrouck, J. (2007) *Empirical Market Microstructure*. New York: Oxford University Press.
Kelly, J.L. (1956) 'A New Interpretation of Information Rate', *Bell System Technical Journal*, 35(4), pp. 917–926.
Ledoit, O. and Wolf, M. (2004) 'Honey, I Shrunk the Sample Covariance Matrix', *Journal of Portfolio Management*, 30(4), pp. 110–119.
Lopez de Prado, M. (2018) *Advances in Financial Machine Learning*. Hoboken, NJ: Wiley.
Markowitz, H. (1952) 'Portfolio Selection', *Journal of Finance*, 7(1), pp. 77–91.

## License

MIT — see [LICENSE](LICENSE).

## Disclaimer

This project is academic research. It is not investment advice, is not offered to any third party, and trades only through a broker paper-trading account. Past or simulated performance is not indicative of future results.
