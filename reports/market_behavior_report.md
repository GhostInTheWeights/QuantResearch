# XAUUSD market behaviour: exploratory research

Data: 02 July 2021 to 30 December 2026, from the validated Parquet files. Produced by `[hidden]`. **This is description, not a strategy.** Nothing was optimised, and none of the relationships below shows cause.

## Five findings worth remembering

1. **Volatility is predictable in a way direction is not.** A calm or wild day tends to be followed by another: daily realised volatility has a 0.74 correlation with the day before (log scale).
2. **The clock matters a great deal for movement.** Between 08:00 and 11:00 New York a 5-minute candle is about twice as wide as in quiet hours, and very large moves are about three times as frequent as average.
3. **Direction is close to a coin flip.** 0 of 84 autocorrelation lags and 0 of 30 momentum averages survive correction for multiple testing. One small oddity: at short horizons the move continues slightly *less* than half the time (48.9% to 49.8%), while the average forward return is about zero.
4. **Price has tended to rise across the daily break** (about 2 bps a night), though not in every year. At this account's current swap, holding long overnight costs more than that.
5. **Gold's 20-day "trends" look like chance.** Its trend-strength measure is no higher than that of randomly shuffled daily returns, and a trending month does not tend to be followed by another.

## 1. Method

- **Returns** are close to close. Intraday statistics use only pairs of candles exactly one bar apart in the same New York trading day (18:00 to 17:00). Returns across the daily break, weekends or missing bars are labelled and counted separately, never dropped silently.
- **No look-ahead:** past returns, ATR, percentiles and regime labels use only closed bars. A test changes future prices and checks that they do not move.
- **Forward returns** are outcomes, measured from the close of the decision bar. You could not trade exactly at that close, so momentum is also measured from one minute later.
- **Significance:** momentum and session means use standard errors clustered by week (observations overlap and cluster). Autocorrelation uses a band that allows changing volatility. High-volatility comparisons use a 20-day block bootstrap. P-values in a family are Benjamini-Hochberg adjusted. The correction is applied within each family, not across the whole report.
- **Thresholds were fixed before looking:** expansion = 5-day / 60-day volatility above 1.25, contraction below 0.8; high volatility = above the 90% point of the past 250 days; trend and volatility regimes = thirds of the past 250 days.
- **1 bps** = 0.01%. At 3,560 USD gold, 1 bps is about 0.36 USD per ounce.

### Observation counts and missing data

| TF | Candles | Intraday returns | Across daily break | Across weekend or holiday | Across missing bars | First row | Incomplete candles |
|---|---|---|---|---|---|---|---|
| M1 | 1,941,135 | 1,939,543 | 1,127 | 291 | 173 | 1 | 0 |
| M5 | 389,048 | 387,607 | 1,127 | 291 | 22 | 1 | 2,527 |
| M15 | 129,777 | 128,349 | 1,127 | 291 | 9 | 1 | 2,727 |
| H1 | 32,476 | 31,053 | 1,127 | 291 | 4 | 1 | 1,683 |
| H4 | 8,481 | 7,062 | 1,127 | 291 | 0 | 1 | 323 |

Incomplete candles (under 98% of expected minutes) are kept. No price is filled in. The 2,040 daily and hourly bars that preceded real 1-minute data were already excluded by the pipeline.

## 2. Return distribution

![Return distributions](research/02_return_distribution.png)

| TF | Return | n | Mean bps | Median bps | Std bps | Skew | Excess kurtosis | Up % | Down % | Flat % |
|---|---|---|---|---|---|---|---|---|---|---|
| M1 | simple | 1,939,543 | 0.0027 | 0.0051 | 3.09 | -0.46 | 76.7 | 50.06 | 49.80 | 0.14 |
| M1 | log | 1,939,543 | 0.0023 | 0.0051 | 3.09 | -0.50 | 77.5 | 50.06 | 49.80 | 0.14 |
| M5 | simple | 387,607 | 0.0136 | 0.0260 | 6.80 | 0.02 | 61.3 | 50.28 | 49.66 | 0.05 |
| M5 | log | 387,607 | 0.0113 | 0.0260 | 6.80 | -0.04 | 60.2 | 50.28 | 49.66 | 0.05 |
| M15 | simple | 128,349 | 0.0350 | 0.0775 | 11.89 | -0.31 | 51.0 | 50.49 | 49.48 | 0.03 |
| M15 | log | 128,349 | 0.0279 | 0.0775 | 11.89 | -0.41 | 50.6 | 50.49 | 49.48 | 0.03 |
| H1 | simple | 31,053 | 0.1227 | 0.1627 | 23.59 | -0.89 | 23.9 | 50.49 | 49.49 | 0.02 |
| H1 | log | 31,053 | 0.0949 | 0.1627 | 23.62 | -0.99 | 25.3 | 50.49 | 49.49 | 0.02 |
| H4 | simple | 7,062 | 0.2343 | 0.4038 | 45.43 | -0.16 | 9.4 | 50.59 | 49.38 | 0.03 |
| H4 | log | 7,062 | 0.1311 | 0.4038 | 45.45 | -0.24 | 9.3 | 50.59 | 49.38 | 0.03 |

- **Fat tails:** excess kurtosis falls from 77 on M1 to 9 on H4 (a normal curve is 0). Very large moves are far more common than a normal model says.
- **Spread of returns grows roughly with the square root of time** (M1 to H1), which is what nearly independent returns would do.
- Up and down candles are almost equally frequent.

Largest H1 and M5 moves (all are kept):

| TF | Candle (UTC) | Move % | Close | Type |
|---|---|---|---|---|
| M5 | 2021-08-08 22:00 | -3.54 | 1702.59 | across_weekend_or_holiday |
| M5 | 2021-08-08 22:05 | +3.32 | 1760.04 | within_session |
| M5 | 2026-03-23 11:05 | +2.87 | 4407.20 | within_session |
| M5 | 2026-02-02 01:05 | -2.12 | 4656.38 | within_session |
| M5 | 2026-02-12 16:10 | -1.98 | 4950.94 | within_session |
| M5 | 2026-01-29 15:25 | -1.97 | 5191.45 | within_session |
| M5 | 2026-06-14 22:00 | +1.93 | 4301.01 | across_weekend_or_holiday |
| M5 | 2026-02-01 23:00 | -1.86 | 4801.37 | across_weekend_or_holiday |
| H1 | 2026-01-29 15:00 | -5.90 | 5182.98 | within_session |
| H1 | 2021-08-08 22:00 | -3.53 | 1702.79 | across_weekend_or_holiday |
| H1 | 2026-02-01 23:00 | -3.12 | 4741.54 | across_weekend_or_holiday |
| H1 | 2026-02-05 02:00 | -3.01 | 4812.06 | within_session |
| H1 | 2026-02-02 05:00 | -2.83 | 4549.45 | within_session |
| H1 | 2026-01-30 17:00 | -2.75 | 4850.00 | within_session |
| H1 | 2026-03-23 11:00 | +2.55 | 4379.26 | within_session |
| H1 | 2026-03-23 00:00 | -2.50 | 4354.48 | within_session |

![Price history](research/01_price.png)

## 3. Volatility

![Rolling volatility](research/03_rolling_volatility.png)

![Volatility clustering](research/04_volatility_clustering.png)

- **Clustering is strong at every scale.** Ljung-Box tests reject "no memory" for daily absolute returns (p <0.001) and daily realised volatility (p <0.001).
- **Part of the intraday pattern is just the clock** (the peaks every session). Removing the average time-of-day profile leaves most of the memory in place. That profile uses the whole sample, so it describes and should not be used to forecast.

### ATR and true range

| TF | Year | Bars | Median true range USD | Median ATR(14) USD | ATR % of price |
|---|---|---|---|---|---|
| H1 | 2021 | 2,962 | 3.06 | 3.80 | 0.21 |
| H1 | 2022 | 5,909 | 3.85 | 4.51 | 0.25 |
| H1 | 2023 | 5,887 | 3.32 | 4.11 | 0.21 |
| H1 | 2024 | 5,932 | 4.90 | 5.91 | 0.24 |
| H1 | 2025 | 5,912 | 9.26 | 10.11 | 0.29 |
| H1 | 2026 | 5,874 | 16.98 | 18.82 | 0.43 |
| D1 | 2021 | 130 | 19.14 | 21.96 | 1.21 |
| D1 | 2022 | 258 | 22.97 | 24.76 | 1.40 |
| D1 | 2023 | 257 | 21.02 | 23.63 | 1.23 |
| D1 | 2024 | 259 | 30.82 | 33.16 | 1.35 |
| D1 | 2025 | 258 | 51.27 | 51.96 | 1.46 |
| D1 | 2026 | 257 | 96.60 | 104.96 | 2.47 |

![ATR by year](research/11_atr.png)

2026 is much more volatile than earlier years even relative to price. Any fixed-dollar rule would mean something different in 2026 than in 2022.

### Expansion and contraction

| State | Days | Share % | Episodes | Median length (days) |
|---|---|---|---|---|
| expansion | 169 | 12.4 | 23 | 6 |
| contraction | 253 | 18.6 | 49 | 2 |
| neither | 938 | 69.0 | 72 | 8 |

59 warm-up days have no 60-day figure.

### After unusually high volatility

147 high days out of 1167 tested (2 very short sessions left out; the first 250 days are warm-up).

| Measure | After high days | After other days | Difference | 95% low | 95% high |
|---|---|---|---|---|---|
| vol next 1d / 60d median | 1.65 | 1.02 | 0.63 | 0.41 | 0.85 |
| vol next 1d / today's | 0.87 | 1.06 | -0.19 | -0.25 | -0.14 |
| return next 1d (bps) | -4.25 | 7.92 | -12.17 | -35.08 | 7.61 |
| abs return next 1d (bps) | 132.49 | 81.15 | 51.34 | 16.70 | 84.35 |
| vol next 5d / 60d median | 1.56 | 1.04 | 0.52 | 0.31 | 0.69 |
| vol next 5d / today's | 0.84 | 1.09 | -0.25 | -0.31 | -0.20 |
| return next 5d (bps) | 48.84 | 30.41 | 18.43 | -59.23 | 94.85 |
| abs return next 5d (bps) | 265.57 | 190.55 | 75.02 | 20.93 | 127.92 |
| vol next 10d / 60d median | 1.48 | 1.06 | 0.43 | 0.25 | 0.56 |
| vol next 10d / today's | 0.81 | 1.11 | -0.30 | -0.36 | -0.24 |
| return next 10d (bps) | 112.71 | 60.40 | 52.31 | -60.44 | 167.65 |
| abs return next 10d (bps) | 339.79 | 276.61 | 63.19 | -5.93 | 133.96 |

- The following days are still much more volatile than usual, but **calmer than the high day itself**.
- Part of that calming is automatic: a day picked for being extreme is likely to be followed by a less extreme one.
- **No detectable effect on direction:** every return difference has an interval spanning zero.

## 4. Momentum

![Return autocorrelation](research/05_return_autocorrelation.png)

No lag passes after adjusting across all 84 lags and timeframes. The largest raw result is a very small negative value at 2 minutes on M1. H4 has at most 4 lags because a session holds only six H4 candles.

![Momentum grid](research/08_momentum_grid.png)

![Forward returns after rises and falls](research/09_forward_returns.png)

Decision points are every 5 minutes: 387,545 on 1,419 days. A case is "not usable" when its window would cross the daily break or lands on a missing minute, which is why long windows have fewer cases. "1 day" means the same clock time on the previous trading day. Observations overlap, so n overstates the independent information.

| Past (min) | Next (min) | n | Not usable | Correlation | After rise bps | After fall bps | Signed mean bps | Adj. p | Continues % | Adj. p (vs 50%) | Continues %, 1 min later | Favourable bps | Adverse bps | Signed bps, 1 min later |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5 | 5 | 384,512 | 3,033 | +0.004 | +0.01 | +0.01 | +0.00 | 0.964 | 49.26 | <0.001 | 49.32 | 4.2 | 4.1 | -0.03 |
| 15 | 5 | 381,649 | 5,896 | +0.002 | +0.01 | +0.01 | -0.00 | 0.865 | 49.18 | <0.001 | 49.42 | 4.3 | 4.1 | -0.01 |
| 30 | 5 | 377,367 | 10,178 | +0.004 | +0.03 | -0.01 | +0.02 | 0.237 | 49.31 | <0.001 | 49.60 | 4.3 | 4.1 | +0.02 |
| 60 | 5 | 368,882 | 18,663 | -0.002 | +0.03 | -0.01 | +0.02 | 0.237 | 49.45 | <0.001 | 49.59 | 4.3 | 4.1 | +0.02 |
| 240 | 5 | 317,883 | 69,662 | -0.001 | +0.02 | -0.02 | +0.02 | 0.237 | 49.76 | 0.008 | 49.83 | 4.3 | 4.2 | +0.02 |
| 1d | 5 | 383,779 | 3,766 | +0.002 | +0.02 | -0.00 | +0.01 | 0.414 | 50.01 | 0.981 | 50.08 | 4.2 | 4.2 | +0.01 |
| 5 | 15 | 381,650 | 5,895 | +0.003 | +0.02 | +0.04 | -0.01 | 0.734 | 49.15 | <0.001 | 49.27 | 7.5 | 7.3 | -0.02 |
| 15 | 15 | 378,788 | 8,757 | +0.003 | +0.02 | +0.03 | -0.00 | 0.993 | 48.94 | <0.001 | 49.18 | 7.6 | 7.3 | +0.01 |
| 30 | 15 | 374,508 | 13,037 | +0.003 | +0.07 | -0.02 | +0.05 | 0.237 | 49.23 | <0.001 | 49.40 | 7.6 | 7.3 | +0.04 |
| 60 | 15 | 366,028 | 21,517 | -0.004 | +0.05 | -0.01 | +0.03 | 0.414 | 49.29 | <0.001 | 49.38 | 7.7 | 7.4 | +0.03 |
| 240 | 15 | 315,035 | 72,510 | -0.001 | +0.06 | -0.06 | +0.06 | 0.237 | 49.70 | 0.021 | 49.76 | 7.7 | 7.4 | +0.06 |
| 1d | 15 | 381,018 | 6,527 | +0.004 | +0.07 | -0.02 | +0.05 | 0.247 | 50.02 | 0.981 | 49.97 | 7.5 | 7.4 | +0.05 |
| 5 | 30 | 377,366 | 10,179 | +0.004 | +0.06 | +0.03 | +0.02 | 0.777 | 49.38 | <0.001 | 49.44 | 10.8 | 10.6 | -0.00 |
| 15 | 30 | 374,506 | 13,039 | +0.002 | +0.07 | +0.02 | +0.02 | 0.767 | 49.20 | <0.001 | 49.31 | 10.8 | 10.5 | +0.02 |
| 30 | 30 | 370,258 | 17,287 | -0.002 | +0.07 | +0.02 | +0.02 | 0.777 | 49.17 | <0.001 | 49.30 | 10.9 | 10.5 | +0.01 |
| 60 | 30 | 361,744 | 25,801 | -0.007 | +0.04 | +0.04 | +0.00 | 0.964 | 49.20 | <0.001 | 49.24 | 11.0 | 10.6 | -0.01 |
| 240 | 30 | 310,767 | 76,778 | -0.001 | +0.12 | -0.12 | +0.12 | 0.237 | 49.59 | 0.020 | 49.64 | 11.1 | 10.7 | +0.11 |
| 1d | 30 | 376,866 | 10,679 | +0.005 | +0.15 | -0.06 | +0.11 | 0.237 | 49.92 | 0.831 | 49.99 | 10.8 | 10.6 | +0.11 |
| 5 | 60 | 368,847 | 18,698 | -0.001 | +0.16 | +0.03 | +0.06 | 0.247 | 49.61 | <0.001 | 49.69 | 15.5 | 15.3 | +0.05 |
| 15 | 60 | 365,991 | 21,554 | -0.003 | +0.11 | +0.07 | +0.02 | 0.865 | 49.23 | <0.001 | 49.35 | 15.6 | 15.3 | +0.03 |
| 30 | 60 | 361,710 | 25,835 | -0.006 | +0.11 | +0.06 | +0.02 | 0.865 | 49.26 | <0.001 | 49.28 | 15.7 | 15.3 | +0.01 |
| 60 | 60 | 353,227 | 34,318 | -0.011 | +0.07 | +0.09 | -0.01 | 0.964 | 49.16 | <0.001 | 49.14 | 15.8 | 15.4 | -0.02 |
| 240 | 60 | 302,249 | 85,296 | +0.002 | +0.23 | -0.23 | +0.23 | 0.237 | 49.68 | 0.204 | 49.62 | 16.0 | 15.4 | +0.22 |
| 1d | 60 | 368,609 | 18,936 | +0.007 | +0.31 | -0.14 | +0.23 | 0.237 | 49.99 | 0.981 | 50.02 | 15.6 | 15.2 | +0.23 |
| 5 | 240 | 317,818 | 69,727 | -0.000 | +0.27 | +0.07 | +0.10 | 0.414 | 50.00 | 0.981 | 49.99 | 33.2 | 32.9 | +0.10 |
| 15 | 240 | 314,968 | 72,577 | -0.001 | +0.30 | -0.01 | +0.15 | 0.361 | 49.99 | 0.981 | 49.98 | 33.2 | 32.8 | +0.17 |
| 30 | 240 | 310,699 | 76,846 | -0.001 | +0.38 | -0.14 | +0.26 | 0.247 | 50.01 | 0.981 | 50.03 | 33.4 | 32.8 | +0.28 |
| 60 | 240 | 302,206 | 85,339 | +0.001 | +0.40 | -0.26 | +0.33 | 0.247 | 50.21 | 0.445 | 50.17 | 33.5 | 32.9 | +0.34 |
| 240 | 240 | 251,176 | 136,369 | +0.005 | +0.62 | -0.75 | +0.68 | 0.247 | 50.24 | 0.730 | 50.19 | 35.0 | 33.8 | +0.66 |
| 1d | 240 | 318,704 | 68,841 | +0.015 | +0.84 | -0.57 | +0.71 | 0.263 | 50.03 | 0.981 | 50.02 | 33.6 | 32.4 | +0.70 |

Reading it:
- **Favourable and adverse movement** are the furthest the price went for and against the past direction. Favourable is larger in 30 of 30 rows, by at most 1.2 bps, with no significance test of its own.
- **The largest averages** are after 240 minutes or 1 day, looking 240 minutes ahead (about +0.7 bps). They do not pass the test.
- **Continuation below 50% with a flat average** means reversals are slightly more frequent and continuations slightly bigger. A one-minute delay shrinks part of the shortfall, which points to quote noise for that part.
- **For scale:** a round trip on this demo costs very roughly 0.4 bps (11 USD per lot commission plus a small spread), before slippage.

Signed mean over the next 240 minutes, by year (bps):

| Past | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|
| 5 | -0.01 | +0.09 | +0.12 | +0.17 | +0.27 | -0.09 |
| 15 | +0.17 | +0.09 | -0.06 | +0.19 | +0.21 | +0.34 |
| 30 | +0.51 | +0.06 | +0.08 | +0.13 | +0.24 | +0.68 |
| 60 | +0.43 | +0.02 | +0.13 | +0.26 | +0.58 | +0.61 |
| 240 | +0.74 | +0.19 | +0.44 | +0.70 | +1.45 | +0.60 |
| 1d | +0.98 | -1.19 | +0.58 | +1.32 | +1.94 | +0.77 |

## 5. Sessions

| Session | Local hours | Time zone |
|---|---|---|
| Asia | 09:00 to 18:00 | Tokyo (no daylight saving) |
| London | 08:00 to 17:00 | London |
| New York | 08:00 to 17:00 | New York |

Each candle is converted with its own date, so daylight saving is handled. The sessions overlap: London with New York (usually 4 hours, 5 in the weeks when US and UK clock changes differ), and Asia with London (2 hours in British summer, 1 in winter). Gold also trades outside all three.

![Session performance](research/06_session_performance.png)

| Session | Days | Short days left out | Mean return bps | Median | Adj. p | Up days % | Range bps | Realised vol bps | Directional efficiency |
|---|---|---|---|---|---|---|---|---|---|
| Asia | 1,415 | 3 | +1.72 | +3.26 | 0.859 | 53.0 | 88.2 | 53.2 | 0.104 |
| London | 1,417 | 1 | -0.41 | -0.35 | 0.859 | 49.7 | 120.2 | 74.3 | 0.105 |
| New York | 1,370 | 48 | -0.44 | -0.18 | 0.859 | 49.9 | 120.6 | 74.2 | 0.109 |

Daily range compared day by day (Wilcoxon):

| Pair | Days | Median difference bps | Adj. p |
|---|---|---|---|
| Asia vs London | 1,366 | -30.9 | <0.001 |
| London vs New York | 1,366 | +1.2 | <0.001 |
| Asia vs New York | 1,366 | -26.7 | <0.001 |

- Asia has a clearly narrower range. London and New York differ by about 1 bps: statistically detectable with this many days, practically nothing.
- No session has a mean return distinguishable from zero.
- Directional efficiency (net move divided by distance travelled) is about 0.10 everywhere.

Non-overlapping segments, 5-minute candles:

| Segment | Candles | Range bps | Std of return bps | Mean return bps | Large moves % |
|---|---|---|---|---|---|
| Asia only | 125,925 | 7.4 | 6.0 | +0.022 | 0.73 |
| Asia+London | 27,085 | 8.5 | 6.2 | -0.009 | 0.51 |
| London only | 56,807 | 7.6 | 5.8 | +0.025 | 0.50 |
| London+New York | 69,187 | 13.2 | 9.8 | -0.026 | 2.53 |
| New York only | 82,095 | 6.9 | 5.8 | +0.016 | 0.72 |
| outside all three | 27,949 | 5.9 | 5.9 | +0.069 | 0.76 |

![Hour of day](research/07_hour_of_day.png)

By year:

| Year | Session | Mean return bps | Mean range bps |
|---|---|---|---|
| 2021 | Asia | +5.4 | 57 |
| 2021 | London | -1.5 | 101 |
| 2021 | New York | -1.8 | 97 |
| 2022 | Asia | -3.5 | 69 |
| 2022 | London | +1.8 | 113 |
| 2022 | New York | +3.4 | 112 |
| 2023 | Asia | +0.5 | 57 |
| 2023 | London | -1.7 | 98 |
| 2023 | New York | -0.2 | 101 |
| 2024 | Asia | +3.6 | 71 |
| 2024 | London | +0.8 | 107 |
| 2024 | New York | +1.9 | 107 |
| 2025 | Asia | +7.8 | 103 |
| 2025 | London | +6.6 | 121 |
| 2025 | New York | +5.8 | 119 |
| 2026 | Asia | -1.7 | 157 |
| 2026 | London | -9.0 | 172 |
| 2026 | New York | -12.5 | 177 |

## 6. The daily break

This was not asked for; it showed up when returns across closures were separated. Candles are bid, and spreads widen around the break, so it is measured at the edges and then further away.

| Price change from, to (New York) | Nights | Mean bps | p (unadjusted) |
|---|---|---|---|
| last bar to first bar | 1,127 | +1.95 | <0.001 |
| 16:55 to 18:15 | 1,087 | +2.17 | <0.001 |
| 16:00 to 19:00 | 1,088 | +2.05 | 0.004 |
| 15:00 to 20:00 | 1,091 | +4.74 | <0.001 |

| Measured | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|
| 15:00 to 20:00 | +2.2 | -0.3 | +4.9 | +4.6 | +7.5 | +8.3 |
| 16:00 to 19:00 | +0.2 | -0.6 | +2.6 | +3.1 | +3.0 | +3.1 |
| 16:55 to 18:15 | +1.8 | -0.2 | +2.8 | +1.9 | +1.8 | +4.7 |
| last bar to first bar | +1.4 | +0.1 | +1.7 | +0.0 | +2.2 | +6.0 |

- It persists an hour or more from the break, so it is not only a spread effect. The wider windows also include ordinary market hours, so they measure an overnight drift more than the jump itself.
- It was near zero or negative in 2022.
- **Cost:** on 30 December 2026 this demo charges a long position 1.89 USD per ounce per night (about 5 bps), and nothing on a short. Swap history is unknown. Part of the rise may simply reflect financing costs.

## 7. Market regimes

Two descriptive measures, ranked against the previous 250 days only: **efficiency ratio** over 20 days (trending if in the top third, ranging if in the bottom third) and **20-day realised volatility** (same thirds). No model is trained.

![Regimes](research/10_regimes.png)

Days in each combination ("unclassified" is warm-up):

| Trend state | high vol | low vol | normal vol | unclassified |
|---|---|---|---|---|
| mixed | 161 | 110 | 120 | 0 |
| ranging | 157 | 106 | 116 | 0 |
| trending | 120 | 115 | 144 | 0 |
| unclassified | 0 | 0 | 1 | 269 |

Is there more trending than chance would give?

| Measure | Observed | Shuffled returns | p |
|---|---|---|---|
| average 20-day efficiency ratio | 0.236 | 0.252 | 0.840 |
| share of windows with ratio above 0.5 | 0.100 | 0.110 | 0.647 |

Does a state carry into the next 20 days? (blocks that share no days)

| Measure | Block pairs | Rank correlation | p |
|---|---|---|---|
| efficiency ratio | 68 | -0.20 | 0.094 |
| 20-day volatility | 69 | +0.59 | <0.001 |

- **Volatility regimes persist and are usable as a description of what comes next. Trend labels do not.**
- A trend label says what the last 20 days looked like, nothing more.
- About 68 blocks is a small sample, and shuffling also removes volatility clustering, so the chance benchmark is approximate.

## 8. Limitations

- About five and a half years, mostly a strong gold rally with an exceptional 2026. One regime can drive an average.
- Bid candles only; no reliable spread history, so costs are not measured here.
- One broker, demo server, no second price source. Extreme moves are not independently confirmed.
- No economic calendar or holiday calendar.
- **This data has been studied before** in earlier projects. Treat every pattern as a lead, not a result.
- Many things were measured. With this many tables, some will look interesting by luck.

## 9. Hypotheses, not conclusions

| Hypothesis | Why it is only a hypothesis | How to test it |
|---|---|---|
| Tomorrow's volatility can be forecast better than "same as today" | Clustering is shown, forecasting skill is not | Walk-forward comparison of simple forecasts (today, 20-day average, daily/weekly/monthly mix) scored on later data |
| Price drifts up overnight | Bid data, one rally-heavy sample, swap may offset it | Measure with bid and ask ticks and a futures series; log it forward |
| Short-horizon reversals are more frequent than continuations | Tiny, partly quote noise | Repeat on mid prices from tick history |
| Behaviour differs on high-volatility days or in the New York morning | Not tested here; slicing invites luck | Write down two or three cases first, then test once |
| Scheduled US releases drive the 08:00 to 11:00 activity | Time of day is shown, the cause is not | Event study with a release calendar |

## Reproduce
*[code hidden]*
Full tables are in `[hidden]` as CSV. Random steps use a fixed seed. The overnight swap and the cost figure in the text were read from the terminal and earlier work, not computed by this run.
