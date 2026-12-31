# XAUUSD Quant Lab: round 1 (2026-12-29)

**Answer: no strategy has a statistically proven edge yet.** Trend following on H4/H1 is the only candidate worth more work. It made money after costs in 2023-26, but it did not beat simply holding gold, and a daily version of the same idea lost money in 2017-20.

## Data
- Exness MT5 demo. Daily: Nov 2016 to 29 Dec 2026. H4 and H1: Mar 2021 to 29 Dec 2026.
- The broker's "intraday" files before 2021 contain daily bars, so they were excluded. No bad or duplicate bars were found in the rest.

## Method
- Signal at a bar's close, trade at the next bar's open. 10% yearly volatility target, max 2x leverage.
- Costs: $0.30/oz per round trip, plus swap on longs at 4.7% a year (today's Exness rate applied to all years).
- Walk-forward: each year uses the setting that was best on earlier data only. Out-of-sample = 2020-26 for daily, 2023-26 for H4/H1.
- 63 rule settings on each of 3 timeframes, plus 2 machine-learning models on each.
- Custom NumPy/pandas engine and scikit-learn; vectorbt and Backtrader were not used.
- Checks: no look-ahead on D1/H4 signals, fills match, random signals average a Sharpe of -0.14 (about costs).

## Out-of-sample results, net of costs
| Experiment | TF | Sharpe | 95% range | CAGR | Max DD | Profit factor | Trades | Grid settings > 0 |
|---|---|---|---|---|---|---|---|---|
| **Trend** | H4 | **1.06** | 0.19 to 1.88 | 12.9% | 10.2% | 1.83 | 152 | 100% |
| **Trend** | H1 | **0.96** | 0.05 to 1.85 | 10.1% | 11.3% | 1.64 | 164 | 94% |
| Trend | D1 | 0.17 | -0.66 to 0.96 | 1.3% | 39.2% | 1.19 | 75 | 100% |
| Mean reversion | H4 | -0.81 | -1.63 to 0.14 | -3.0% | 13.9% | 0.32 | 20 | 19% |
| Mean reversion | H1 | -0.44 | -1.42 to 0.86 | -1.3% | 8.8% | 0.74 | 59 | 26% |
| Mean reversion | D1 | 0.00 | -0.74 to 0.73 | 0.0% | 8.5% | 1.02 | 6 | 22% |
| Volatility breakout | H4 | -0.12 | -0.89 to 0.74 | -0.6% | 8.1% | 0.88 | 79 | 75% |
| Volatility breakout | H1 | 0.78 | -0.19 to 1.74 | 5.0% | 9.9% | 1.22 | 618 | 30% |
| Volatility breakout | D1 | 0.21 | -0.54 to 0.97 | 1.1% | 18.0% | 1.30 | 38 | 65% |
| ML logistic | H4 / H1 / D1 | 0.40 / 0.39 / 0.29 | all include 0 | 3.2 / 3.0 / 2.4% | 19.7 / 18.3 / 16.0% | 1.14 / 1.14 / 1.22 | 388 / 348 / 103 | - |
| ML boosting | H4 / H1 / D1 | 0.80 / 0.95 / 0.19 | all include 0 | 6.5 / 8.5 / 1.4% | 16.2 / 20.5 / 35.2% | 1.27 / 1.35 / 1.16 | 341 / 352 / 114 | - |
| *Buy & hold, same sizing* | H4 / H1 | 1.12 / 1.24 | - | 12.9 / 12.0% | 18.7 / 19.9% | - | 1 | - |
| *Buy & hold, same sizing* | D1 | 0.71 | - | 7.6% | 19.5% | - | 1 | - |

## Machine learning learned noise
Boosting predicted direction well on data it had seen (AUC 0.70-0.79) and barely better than a coin on new data (0.49-0.53, where 0.50 is a coin flip).

## Trying to break H4 trend (EMA 10/50)
| Test | Result |
|---|---|
| Higher costs | Holds. Sharpe still 0.98 at $1.20 per round trip |
| Nearby settings | Holds. All 29 EMA pairs positive in 2023-26 (0.41 to 1.10), 28 of 29 in 2021-22 |
| Falling months (gold down >3%) | Holds. +1.75% a month vs -4.20% for buy & hold (only 8 months) |
| Flat months | Loses 0.47% a month (23 of 48 months) |
| Long vs short | Longs Sharpe 1.43, shorts -0.17 |
| Older years | **Fails.** The daily equivalent (EMA 2/8) had Sharpe -0.13 and a 33% drawdown in 2017-20 |
| Beats buy & hold? | **Not shown.** Similar return with about half the drawdown |
| Corrected for 15 experiments | **Fails.** Timing p = 0.019 alone, 0.28 after correction |

## Limits
- Real H4 data covers under 6 years, mostly a very strong gold market. The 2017-20 test is a daily stand-in, not true H4.
- The long-only split was looked at after the results, so it is a lead to test, not a finding.
- The 2023-26 window has now been used. Re-tuning on it would make any later result look better than it is.
- Spread is a flat assumption; news-time slippage is not modelled.

## Files
`[hidden]` data, `[hidden]` engine, `[hidden]` checks, `[hidden]` experiments 1-3, `[hidden]` experiment 4, `[hidden]` stress tests, `[hidden]` raw output.

---
# Round 2: eight more algorithm families (2026-12-29)

**Answer: still no proven edge.** Everything that made money is a form of trend following, and none of it reliably beats holding gold. Non-trend ideas (time of day, opening range, pattern matching, gold/silver ratio) showed nothing.

Same data, costs, sizing and walk-forward as round 1. Models that learn (HMM, pattern matching, time of day) are refitted each January on earlier bars only. Every signal passed a strict look-ahead test: history cut at mid-2025 reproduces identical earlier signals.

| Algorithm | TF | Sharpe | CAGR | Max DD | PF | Trades | Settings > 0 | Extra return vs holding gold (t) |
|---|---|---|---|---|---|---|---|---|
| Multi-speed momentum | H4 | 1.19 | 11.3% | 9.1% | 4.15 | 111 | 100% | +2.6%/yr (1.0) |
| Hidden Markov regimes | H4 | 1.08 | 10.7% | 18.7% | 8.71 | 42 | 50% | +0.9 (0.4) |
| Trend only when efficient | H1 | 1.03 | 6.8% | 5.2% | 1.37 | 436 | 83% | +4.7 (1.5) |
| Multi-speed momentum | D1 | 0.80 | 6.6% | 17.1% | 4.88 | 40 | 100% | +1.8 (1.0) |
| Kalman trend | H4 | 0.80 | 8.9% | 11.4% | 1.90 | 90 | 100% | +5.8 (1.1) |
| Kalman trend | D1 | 0.78 | 8.4% | 24.8% | 3.62 | 18 | 100% | +5.7 (1.5) |
| Hidden Markov regimes | D1 | 0.68 | 6.2% | 19.7% | 7.00 | 36 | 83% | +0.5 (0.3) |
| Pattern matching (kNN) | H4 | 0.54 | 3.0% | 9.6% | 1.20 | 341 | 50% | +1.8 (0.7) |
| Trend only when efficient | H4 | 0.48 | 4.8% | 9.4% | 1.43 | 125 | 75% | +1.4 (0.3) |
| Pattern matching (kNN) | H1 | 0.08 | 0.3% | 9.8% | 1.06 | 1207 | 25% | -0.2 (-0.1) |
| Opening-range breakout | H1 | -0.04 | -0.2% | 6.8% | 1.03 | 504 | 50% | -0.4 (-0.3) |
| Gold/silver ratio | D1 | -0.27 | -2.6% | 31.6% | 0.81 | 86 | 33% | -2.3 (-0.7) |
| Day of week / month | D1 | -0.29 | -1.4% | 15.6% | 0.89 | 281 | 0% | -1.3 (-0.8) |
| Time of day | H1 | -2.44 | -8.2% | 29.2% | 0.86 | 3546 | 0% | -8.7 (-5.1) |

D1 rows cover 2020-26, H4/H1 rows 2023-26. t needs to be about 2 or more to mean anything; none is. High profit factors with 18-42 trades come from a few big gold rallies.

## Stress tests
- **Luck:** with 29 tests run across both rounds, the best timing result (Kalman D1, p = 0.010) becomes p = 0.29.
- **Kalman D1:** 6 of 7 settings positive in 2018-19, 5 of 7 in 2020-22, all in 2023-26. But only 18 trades in 7 years, and it lost 21% in 2021.
- **Trend only when efficient, H1:** all 42 neighbouring settings positive in 2023-26, but 29 of 42 were negative in 2021-22, including the chosen one (-0.19). It depends on the period. Sharpe falls to 0.65 at $1.20 costs.
- **Shorts:** about zero in both (Kalman 0.10, H1 -0.10). The profit is from longs.
- **All 14 combined, no picking (2023-26, 10% volatility):** Sharpe 1.13 vs 1.14 for holding gold, drawdown 12.3% vs 16.1%. The chance it is not better is 53%.

## Correction made during the work
A first run gave the 14-strategy mix a Sharpe of 1.37. That was a date error: daily returns were stamped a day before H4 returns, which faked diversification. The figures above are after the fix.

Files: `[hidden]`, `[hidden]`, `[hidden]`, `[hidden]`, `[hidden]`.

---
# Round 3: same 29 tests on EURUSD, GBPUSD, USDJPY (2026-12-29)

**Answer: the gold results do not carry over to currencies.** No algorithm made money on all three pairs, and only 29% of the 87 results were positive after costs. Trend following, the best idea on gold, lost on all three pairs on H4 and D1.

## Setup
- Algorithms, settings and walk-forward unchanged. Gold was re-run on the updated engine: all 29 results identical.
- Cost 1.4 pips per round trip (commission seen in this account on GBPUSD is about 1.2). Today's Exness swap applied to all years: EURUSD long -0.55 pips a night, GBPUSD long -0.23 / short -0.06, USDJPY short -7.9 (about 18% a year). "No swap" was also checked because today's swap is wrong for older years.
- Out-of-sample: D1 2020-26; H4/H1 2023-26, except EURUSD 2019-26 (it has real intraday data from 2016).
- The gold/silver ratio has no direct FX version. It was replaced by EURUSD vs GBPUSD, GBPUSD vs EURUSD, and USDJPY vs EURUSD.

## Sharpe after costs, best timeframe of each trend family and all others of note
| Algorithm | Gold | EURUSD | GBPUSD | USDJPY | 3 pairs combined |
|---|---|---|---|---|---|
| Multi-speed momentum H4 | 1.19 | -0.58 | -0.92 | 0.20 | -0.94 |
| Trend H4 | 1.06 | -0.81 | -0.36 | -0.29 | -0.46 |
| Trend only when efficient H1 | 1.03 | -0.53 | -1.09 | -0.30 | -1.01 |
| Kalman trend H4 | 0.80 | -0.57 | -0.11 | -0.12 | -0.32 |
| Multi-speed momentum D1 | 0.80 | -0.29 | -0.41 | 0.60 | 0.03 |
| Mean reversion H1 | -0.44 | 0.14 | -0.29 | 0.74 | 0.32 |
| Day of week / month D1 | -0.29 | 0.53 | 1.24 | -1.11 | 0.53 |
| Opening-range breakout H1 | -0.04 | -0.25 | -0.86 | 1.27 | -0.19 |
| ML logistic H1 | 0.39 | 1.30 | -0.04 | 0.69 | 0.10 |
| ML boosting H4 | 0.80 | 0.74 | -0.55 | 0.64 | 0.15 |
| *Hold long D1* | *0.71* | *-0.48* | *-0.27* | *0.77* | - |

Combined uses 2023-26 for H4/H1. All 29 rows are in `[hidden]`. Without swap 43% of results are positive, and the conclusion does not change.

## The apparent winners, checked
- **EURUSD ML logistic H1 (Sharpe 1.30, 1,011 trades): rejected.** Timing p is far below 0.001, so it is not plain luck over the full period. But all the profit is from 2019-22 (+38%, +44%, +10%, +10%); 2023-26 has Sharpe -0.54. It fails on GBPUSD. A 3-hour entry delay cuts it to 0.75. The 2019-20 accuracy (AUC 0.65-0.67) is unusually high and not fully explained; year-end prices match real history.
- **USDJPY opening-range breakout (1.27): rejected.** It rests on one window (07-08 UTC: 1.52 in 2023-26, 0.07 in 2021-22). The others are near zero or negative.
- **GBPUSD day of week / month (1.24): not proven.** Opposite result on USDJPY, and no significant timing after correction.
- **Time of day H1:** EURUSD and GBPUSD show a pattern before costs (one setting: Sharpe 2.6 and 2.0) that costs turn into heavy losses (-4.3 and -2.4). Part of it may be spreads widening at the daily rollover, since the bars are bid prices.

## What this says about gold
Gold trend following worked because gold itself trended strongly in 2023-26. The same rules on three other markets found nothing, which makes a general trend edge on these timeframes less likely.

Files: `[hidden]`, `[hidden]`, `[hidden]`, `[hidden]`, `[hidden]`, `[hidden]`, folders `EURUSD/ GBPUSD/ USDJPY/`, `[hidden]`. `gold_ref/` holds the earlier gold results used for the regression check.
