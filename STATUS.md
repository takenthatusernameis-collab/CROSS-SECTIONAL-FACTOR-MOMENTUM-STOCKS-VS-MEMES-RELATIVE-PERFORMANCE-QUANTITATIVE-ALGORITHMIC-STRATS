# Bitget Stocks vs Crypto — Paper Portfolio Status

> **Automatically synchronized main-branch snapshot.** The authoritative live dashboard and SQLite ledger continue to update on [the durable state branch](https://github.com/takenthatusernameis-collab/CROSS-SECTIONAL-FACTOR-MOMENTUM-STOCKS-VS-MEMES-RELATIVE-PERFORMANCE-QUANTITATIVE-ALGORITHMIC-STRATS/tree/bitget-paper-portfolio-state). Open the [latest live dashboard](https://github.com/takenthatusernameis-collab/CROSS-SECTIONAL-FACTOR-MOMENTUM-STOCKS-VS-MEMES-RELATIVE-PERFORMANCE-QUANTITATIVE-ALGORITHMIC-STRATS/blob/bitget-paper-portfolio-state/STATUS.md) for the newest marks.

> **Paper-only simulation.** No exchange orders are placed. Market data comes from Bitget public endpoints.

## At a glance

| Metric | Latest value |
|---|---:|
| Current NAV | **5.49 USDT** |
| Starting capital | 10.00 USDT |
| NAV change vs starting capital | **-4.51 USDT** |
| Portfolio ROI vs starting capital | **-45.11%** |
| Current-cycle ROI | Not available |
| Unrealized P&L (gross) | -0.01 USDT |
| Cumulative realized gross P&L | -3.50 USDT |
| Fees paid to date | 0.49 USDT |
| Funding posted to ledger | -0.51 USDT |
| Estimated funding pending | 0.00 USDT |
| Gross exposure | 11.00 USDT |
| Closed trades | 54 |

_NAV source: entry-time portfolio snapshot (awaiting first monitor mark). Values as of 2027-01-02 00:37:11 UTC._

## Latest workflow result

- **Paper runner status:** **PAPER_UPDATED**
- **Ranking data gate:** PASS
- **Monitoring operation:** MONITORING
- **Age of latest saved mark/snapshot:** 0 minutes

## Lifetime strategy performance

- **Initial capital:** 10.00 USDT
- **Current equity P&L vs initial capital:** **-4.51 USDT**
- **Lifetime portfolio ROI:** **-45.11%**
- **Equity-curve observations:** 186
- **Closed trades:** 54 | **Open trades:** 2
- **Realized net P&L on closed trades:** -4.49 USDT
- **Closed-trade win rate:** 48.15%
- **Profit factor:** 0.8125352620727044455755059692
- **Annualized Sortino ratio:** **22.14**
- **Sortino status:** AVAILABLE
- **Sortino method:** consecutive UTC daily equity closes, 0% minimum acceptable return, annualized by √365; requires at least 20 valid daily returns and 5 negative days.
- **Sampled equity-curve MDD:** -99.08%

![Portfolio equity curve](https://raw.githubusercontent.com/takenthatusernameis-collab/CROSS-SECTIONAL-FACTOR-MOMENTUM-STOCKS-VS-MEMES-RELATIVE-PERFORMANCE-QUANTITATIVE-ALGORITHMIC-STRATS/bitget-paper-portfolio-state/equity_curve.svg)
[Complete equity curve CSV](https://github.com/takenthatusernameis-collab/CROSS-SECTIONAL-FACTOR-MOMENTUM-STOCKS-VS-MEMES-RELATIVE-PERFORMANCE-QUANTITATIVE-ALGORITHMIC-STRATS/blob/bitget-paper-portfolio-state/equity_curve.csv) · [Daily equity and returns](https://github.com/takenthatusernameis-collab/CROSS-SECTIONAL-FACTOR-MOMENTUM-STOCKS-VS-MEMES-RELATIVE-PERFORMANCE-QUANTITATIVE-ALGORITHMIC-STRATS/blob/bitget-paper-portfolio-state/daily_equity.csv) · [Complete trade history](https://github.com/takenthatusernameis-collab/CROSS-SECTIONAL-FACTOR-MOMENTUM-STOCKS-VS-MEMES-RELATIVE-PERFORMANCE-QUANTITATIVE-ALGORITHMIC-STRATS/blob/bitget-paper-portfolio-state/trade_history.csv)

### Full trade history

| Trade | Entry date | Leg | Contract | Status | Entry price | Exit price | Net P&L | Trade ROI |
|---:|---|---|---|---|---:|---:|---:|---:|
| 1 | 2026-11-14 | LONG | SOXSUSDT | CLOSED | 52.82500000 | 53.49900000 | 0.11 USDT | 1.14% |
| 2 | 2026-11-14 | SHORT | BANANAS31USDT | CLOSED | 0.00391800 | 0.00434400 | -0.86 USDT | -10.97% |
| 3 | 2026-11-15 | LONG | SKDDUSDT | CLOSED | 10.64400000 | 10.94700000 | 0.27 USDT | 2.94% |
| 4 | 2026-11-15 | SHORT | KAVAUSDT | CLOSED | 0.02938000 | 0.02945000 | -0.31 USDT | -3.41% |
| 5 | 2026-11-16 | LONG | DXYZUSDT | CLOSED | 27.72300000 | 26.60642424 | -0.38 USDT | -4.16% |
| 6 | 2026-11-16 | SHORT | SOPHUSDT | CLOSED | 0.00090900 | 0.00094800 | -0.54 USDT | -5.90% |
| 7 | 2026-11-17 | LONG | UVXYUSDT | CLOSED | 20.38900000 | 21.66700000 | 0.54 USDT | 6.64% |
| 8 | 2026-11-17 | SHORT | JCTUSDT | CLOSED | 0.00214100 | 0.00203200 | 0.42 USDT | 5.10% |
| 9 | 2026-11-18 | LONG | SHAZUSDT | CLOSED | 24.25000000 | 21.62000000 | -1.02 USDT | -11.11% |
| 10 | 2026-11-18 | SHORT | BREVUSDT | CLOSED | 0.08598000 | 0.07592000 | 0.81 USDT | 8.76% |
| 11 | 2026-11-19 | LONG | BITOUSDT | CLOSED | 16.65200000 | 15.62000000 | -0.56 USDT | -6.22% |
| 12 | 2026-11-19 | SHORT | SKYUSDT | CLOSED | 0.04017000 | 0.04365000 | -0.79 USDT | -8.75% |
| 13 | 2026-11-20 | LONG | SKDDUSDT | CLOSED | 15.15600000 | 14.32000000 | -0.40 USDT | -5.34% |
| 14 | 2026-11-20 | SHORT | AKEUSDT | CLOSED | 0.00625270 | 0.00526220 | 1.21 USDT | 15.73% |
| 15 | 2026-11-21 | LONG | CONLUSDT | CLOSED | 1.63700000 | 1.70600000 | 0.35 USDT | 4.09% |
| 16 | 2026-11-21 | SHORT | MMTUSDT | CLOSED | 0.21040000 | 0.21730000 | -0.29 USDT | -3.43% |
| 17 | 2026-11-22 | LONG | SNXXUSDT | CLOSED | 1.96800000 | 2.10200000 | 0.56 USDT | 6.52% |
| 18 | 2026-11-22 | SHORT | EVAAUSDT | CLOSED | 2.33990000 | 2.83860000 | -1.50 USDT | -21.40% |
| 19 | 2026-11-24 | LONG | NVDLUSDT | CLOSED | 16.81200000 | 14.07800000 | -1.24 USDT | -16.37% |
| 20 | 2026-11-24 | SHORT | UNITASUSDT | CLOSED | 0.18050000 | 0.19110000 | -0.45 USDT | -5.96% |
| 21 | 2026-11-25 | LONG | SOXSUSDT | CLOSED | 64.72300000 | 59.18600000 | -0.50 USDT | -8.58% |
| 22 | 2026-11-25 | SHORT | DOSUSDT | CLOSED | 0.09663000 | 0.07840000 | 1.08 USDT | 18.70% |
| 23 | 2026-11-26 | LONG | FLNCUSDT | CLOSED | 4.80600000 | 5.22500000 | 0.55 USDT | 8.59% |
| 24 | 2026-11-26 | SHORT | SKYAIUSDT | CLOSED | 0.03259000 | 0.03373000 | -0.23 USDT | -3.57% |
| 25 | 2026-11-27 | LONG | SNXXUSDT | CLOSED | 1.92200000 | 1.95100000 | 0.09 USDT | 1.39% |
| 26 | 2026-11-27 | SHORT | EVAAUSDT | CLOSED | 1.32240000 | 1.65000000 | -1.64 USDT | -24.85% |
| 27 | 2026-11-29 | LONG | SHAZUSDT | CLOSED | 18.40000000 | 20.30000000 | 0.51 USDT | 9.92% |
| 28 | 2026-11-29 | SHORT | WLFIUSDT | CLOSED | 0.01688000 | 0.01345000 | 1.01 USDT | 19.23% |
| 29 | 2026-11-30 | LONG | ARQQUSDT | CLOSED | 15.74900000 | 14.61528571 | -0.46 USDT | -6.91% |
| 30 | 2026-11-30 | SHORT | OUSDT | CLOSED | 0.54960000 | 0.55890000 | -0.12 USDT | -1.75% |
| 31 | 2026-12-02 | LONG | GTLBUSDT | CLOSED | 53.20000000 | 54.24000000 | 0.10 USDT | 1.78% |
| 32 | 2026-12-02 | SHORT | TRUMPUSDT | CLOSED | 0.78190000 | 0.78340000 | -0.04 USDT | -0.66% |
| 33 | 2026-12-04 | LONG | SOXSUSDT | CLOSED | 45.16400000 | 47.03500000 | 0.22 USDT | 3.79% |
| 34 | 2026-12-04 | SHORT | EVAAUSDT | CLOSED | 0.77300000 | 0.41770000 | 2.94 USDT | 47.57% |
| 35 | 2026-12-06 | LONG | SNXXUSDT | CLOSED | 2.78100000 | 2.60600000 | -0.60 USDT | -6.36% |
| 36 | 2026-12-06 | SHORT | JCTUSDT | CLOSED | 0.00064600 | 0.00082300 | -2.59 USDT | -27.49% |
| 37 | 2026-12-07 | LONG | MSTUUSDT | CLOSED | 5.72620000 | 5.59080000 | -0.15 USDT | -2.45% |
| 38 | 2026-12-07 | SHORT | FFUSDT | CLOSED | 0.05986000 | 0.05236000 | 0.77 USDT | 12.44% |
| 39 | 2026-12-08 | LONG | SNXXUSDT | CLOSED | 17.17113561 | 15.35100000 | -0.75 USDT | -10.91% |
| 40 | 2026-12-08 | SHORT | POWERUSDT | CLOSED | 0.14341000 | 0.08672000 | 2.67 USDT | 39.56% |
| 41 | 2026-12-09 | LONG | FRHCUSDT | CLOSED | 172.51000000 | 193.85000000 | 1.08 USDT | 12.51% |
| 42 | 2026-12-09 | SHORT | ZETAUSDT | CLOSED | 0.03127582 | 0.03219000 | -0.31 USDT | -3.50% |
| 43 | 2026-12-10 | LONG | VKTXUSDT | CLOSED | 39.89500000 | 38.06456522 | -0.42 USDT | -4.62% |
| 44 | 2026-12-10 | SHORT | ALLOUSDT | CLOSED | 0.12703000 | 0.12617000 | 0.05 USDT | 0.58% |
| 45 | 2026-12-12 | LONG | MUUUSDT | CLOSED | 13.94600000 | 14.33900000 | 0.24 USDT | 2.70% |
| 46 | 2026-12-12 | SHORT | POWERUSDT | CLOSED | 0.09187000 | 0.13524000 | -4.27 USDT | -47.00% |
| 47 | 2026-12-13 | LONG | CLSKUSDT | CLOSED | 4.87300000 | 5.24300000 | 0.38 USDT | 7.48% |
| 48 | 2026-12-13 | SHORT | SKYAIUSDT | CLOSED | 0.03726000 | 0.03228000 | 0.69 USDT | 13.35% |
| 49 | 2026-12-29 | LONG | GPROUSDT | CLOSED | 0.92113659 | 0.74960000 | -1.16 USDT | -18.73% |
| 50 | 2026-12-29 | SHORT | SKYAIUSDT | CLOSED | 0.03223000 | 0.01920000 | 2.46 USDT | 39.60% |
| 51 | 2026-12-30 | LONG | CYPHUSDT | CLOSED | 19.37460000 | 19.75760000 | 0.20 USDT | 3.43% |
| 52 | 2026-12-30 | SHORT | FIGHTUSDT | CLOSED | 0.01607500 | 0.01715600 | -0.51 USDT | -6.82% |
| 53 | 2026-12-31 | LONG | ANTDUSDT | CLOSED | 4.16400000 | 4.25100000 | 0.14 USDT | 1.97% |
| 54 | 2026-12-31 | SHORT | MAGMAUSDT | CLOSED | 2.61303500 | 3.51349000 | -1.85 USDT | -35.38% |
| 55 | 2027-01-02 | LONG | UVXYUSDT | OPEN | 17.73800000 | — | — USDT | Not available |
| 56 | 2027-01-02 | SHORT | C98USDT | OPEN | 0.00762000 | — | — USDT | Not available |

Sortino remains unavailable until enough daily observations exist; no ratio is inferred from a short initial sample.


## Inverted-position alternative

- This is a retrospective counterfactual using the same selected contracts, entry/exit times and quantities with both position directions reversed.
- **Alternative equity:** **13.57 USDT** from 10.00 USDT
- **Alternative lifetime ROI:** **35.73%**
- **Alternative sampled MDD:** -50.30%
- **Observations:** 186 | **Closed legs:** 54 | **Open legs:** 2

![Inverted positions counterfactual equity curve](https://raw.githubusercontent.com/takenthatusernameis-collab/CROSS-SECTIONAL-FACTOR-MOMENTUM-STOCKS-VS-MEMES-RELATIVE-PERFORMANCE-QUANTITATIVE-ALGORITHMIC-STRATS/bitget-paper-portfolio-state/inverted_equity_curve.svg)
[Inverted equity curve CSV](https://github.com/takenthatusernameis-collab/CROSS-SECTIONAL-FACTOR-MOMENTUM-STOCKS-VS-MEMES-RELATIVE-PERFORMANCE-QUANTITATIVE-ALGORITHMIC-STRATS/blob/bitget-paper-portfolio-state/inverted_equity_curve.csv) · [Inverted daily equity](https://github.com/takenthatusernameis-collab/CROSS-SECTIONAL-FACTOR-MOMENTUM-STOCKS-VS-MEMES-RELATIVE-PERFORMANCE-QUANTITATIVE-ALGORITHMIC-STRATS/blob/bitget-paper-portfolio-state/inverted_daily_equity.csv) · [Alternative metrics](https://github.com/takenthatusernameis-collab/CROSS-SECTIONAL-FACTOR-MOMENTUM-STOCKS-VS-MEMES-RELATIVE-PERFORMANCE-QUANTITATIVE-ALGORITHMIC-STRATS/blob/bitget-paper-portfolio-state/inverted_performance_metrics.json)

- **Costs:** recorded entry/exit fees retained; posted and pending funding cashflows sign-reversed
- **Execution limitation:** Original paper fill prices and quantities are reused for both directions. Historical opposite-side order-book VWAP was not stored, so incremental bid/ask spread impact for the inverted fills cannot be reconstructed.

## Open positions

| Leg | Contract | Quantity | Entry | Latest mark | Unrealized P&L | Trade ROI |
|---|---|---:|---:|---:|---:|---:|
| LONG | UVXYUSDT | 0.310000 | 17.73800000 | 17.72200000 | -0.00 USDT | -0.15% |
| SHORT | C98USDT | 721.900000 | 0.00762000 | 0.00763000 | -0.01 USDT | -0.19% |

## Risk

- **Strategy maximum drawdown:** -95.27% (observed minute history)
- **Current holding-cycle MDD:** Not available (not established yet)
- **Minute-data coverage:** not started; awaiting first completed one-minute interval
- **Risk-data quality:** **NO_MINUTE_HISTORY**
- **Historical risk intervals:** 26 complete / 1 incomplete
- **Latest completed risk interval:** COMPLETE

## Cooldown safeguard

- **Cooldown flag:** **ACTIVE (1)**
- Activated: 2027-01-02 00:36:24 UTC
- Scheduled reset: 2027-01-03 00:37:00 UTC
- Current cycle start: 2027-01-02 00:36:24 UTC
- A new pair is built only when the binary flag is 0 and the ranking/depth/accounting gates pass.

## Timestamps and provenance

- **STATUS.md generated:** 2027-01-02 00:37:21 UTC
- **Paper workflow started:** 2027-01-02 00:36:24 UTC
- **Latest saved market observation:** 2027-01-02 00:37:11 UTC
- **Workflow trigger:** **schedule / paper**
- **GitHub Actions run:** [53223865206](https://github.com/takenthatusernameis-collab/CROSS-SECTIONAL-FACTOR-MOMENTUM-STOCKS-VS-MEMES-RELATIVE-PERFORMANCE-QUANTITATIVE-ALGORITHMIC-STRATS/actions/runs/53223865206)

## Interpretation notes

- NAV includes cash and mark-to-market unrealized P&L. Open-leg unrealized P&L is gross; an estimated exit fee has not yet been charged.
- Pending funding is an estimate and is not posted to the accounting ledger until the next successful rebalance.
- Without a current-pair monitor observation, marks fall back to the entry-time snapshot and are not live quotes.
- MDD is identified as unavailable until supported by minute-level observations; incomplete coverage is shown explicitly.
- This page is derived from the durable SQLite ledger after a successful paper run. The database remains the accounting source of truth.
