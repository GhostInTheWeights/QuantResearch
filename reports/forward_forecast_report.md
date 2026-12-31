# Forward volatility forecasts

Updated 2026-12-31 14:15 UTC. Models frozen 2026-12-30T09:07:59+00:00 on data to 2026-12-30T07:40:00+00:00 (version v1-5ff776dd). Every row below was logged at the start of its interval, before the outcome existed. No trading.

**Log integrity:** intact. Forecasts: 309 rows, head f842347d29730226. Outcomes: 100 rows, head 6454fce68340c5f1.

## Are the forecasts still useful?

| Horizon | Logged | Scored / needed | Days / needed | Unscorable | QLIKE so far | Phase 3 test QLIKE | Gain over 20-day | Verdict |
|---|---|---|---|---|---|---|---|---|
| 15m | 78 | 77 of 500 | 2 of 20 | 0 | 0.174 | 0.280 | +0.187 | **too early to say** |
| 1h | 20 | 19 of 200 | 2 of 20 | 0 | 0.131 | 0.239 | +0.092 | **too early to say** |
| 4h | 5 | 4 of 60 | 2 of 20 | 0 | 0.064 | 0.183 | +0.047 | **too early to say** |
| 24h | 0 | 0 of 40 | 0 of 20 | 0 | n/a | 0.129 | n/a | **too early to say** |

Rule, fixed at freeze time: with enough forecasts and days, the chosen model must beat the 20-day average (95% interval, errors clustered by day, above zero). It is marked weakened if its QLIKE is more than 1.5 times the Phase 3 test figure. Looking repeatedly at a growing sample raises the chance of a lucky verdict, so treat an early one with care.

![Average QLIKE](forward/rolling_qlike.png)

## All models

| Horizon | Role | Model | n | QLIKE | MAE bps | RMSE bps | Bias bps |
|---|---|---|---|---|---|---|---|
| 15m | benchmark | 20-day average | 77 | 0.361 | 5.45 | 6.44 | +3.46 |
| 15m | challenger | HAR + all features | 77 | 0.166 | 3.17 | 4.24 | +1.26 |
| 15m | primary | EWMA + clock | 77 | 0.174 | 3.00 | 4.58 | +0.18 |
| 1h | benchmark | 20-day average | 19 | 0.223 | 9.27 | 10.17 | +6.17 |
| 1h | challenger | HAR + all features | 19 | 0.087 | 5.10 | 6.91 | +3.20 |
| 1h | primary | EWMA + clock | 19 | 0.131 | 5.60 | 8.03 | -0.39 |
| 4h | benchmark | 20-day average | 4 | 0.111 | 12.22 | 14.26 | +12.22 |
| 4h | challenger | EWMA + clock | 4 | 0.085 | 6.14 | 9.33 | -5.83 |
| 4h | primary | HAR + all features | 4 | 0.064 | 9.70 | 9.90 | +5.37 |

## Over time (chosen model)

| Horizon | Month | n | QLIKE | MAE bps | RMSE bps | Bias bps |
|---|---|---|---|---|---|---|
| 15m | 2026-12 | 77 | 0.174 | 3.00 | 4.58 | +0.18 |
| 1h | 2026-12 | 19 | 0.131 | 5.60 | 8.03 | -0.39 |
| 4h | 2026-12 | 4 | 0.064 | 9.70 | 9.90 | +5.37 |

## By volatility regime

Regime = the previous day's volatility ranked against the 250 days before it, stored with the forecast.

| Horizon | Regime | Role | n | QLIKE | MAE bps | RMSE bps | Bias bps |
|---|---|---|---|---|---|---|---|
| 15m | low | benchmark | 77 | 0.361 | 5.45 | 6.44 | +3.46 |
| 15m | low | challenger | 77 | 0.166 | 3.17 | 4.24 | +1.26 |
| 15m | low | primary | 77 | 0.174 | 3.00 | 4.58 | +0.18 |
| 1h | low | benchmark | 19 | 0.223 | 9.27 | 10.17 | +6.17 |
| 1h | low | challenger | 19 | 0.087 | 5.10 | 6.91 | +3.20 |
| 1h | low | primary | 19 | 0.131 | 5.60 | 8.03 | -0.39 |
| 4h | low | benchmark | 4 | 0.111 | 12.22 | 14.26 | +12.22 |
| 4h | low | challenger | 4 | 0.085 | 6.14 | 9.33 | -5.83 |
| 4h | low | primary | 4 | 0.064 | 9.70 | 9.90 | +5.37 |

## By session (chosen model)

| Horizon | Session | n | QLIKE | MAE bps | RMSE bps | Bias bps |
|---|---|---|---|---|---|---|
| 15m | Asia | 23 | 0.170 | 3.16 | 4.92 | -0.17 |
| 15m | Asia+London | 4 | 0.065 | 1.72 | 2.18 | +0.88 |
| 15m | London | 31 | 0.130 | 1.74 | 2.11 | -0.05 |
| 15m | London+New York | 19 | 0.275 | 5.15 | 6.88 | +0.83 |
| 1h | Asia | 6 | 0.234 | 7.77 | 9.98 | -3.23 |
| 1h | Asia+London | 1 | 0.087 | 5.12 | 5.12 | +5.12 |
| 1h | London | 7 | 0.022 | 1.72 | 2.08 | -1.23 |
| 1h | London+New York | 5 | 0.168 | 8.53 | 10.68 | +3.09 |
| 4h | Asia | 2 | 0.059 | 9.01 | 9.02 | +0.35 |
| 4h | London | 1 | 0.029 | 7.78 | 7.78 | +7.78 |
| 4h | London+New York | 1 | 0.106 | 12.99 | 12.99 | +12.99 |

## What this can and cannot show

- Intervals missed while the logger was off stay missed. Running it only at convenient times would bias the sample; leave it running.
- The models are never refitted. If they are, that is a new version with its own record.
- Forecasts are issued shortly after the interval starts (the inputs are all from before it). The exact time is stored.
- The log is tamper-evident, not tamper-proof. Keep a copy of the head hashes somewhere else to detect removal of the newest rows.
- Bid prices from one demo account. Holidays are not in the calendar.
