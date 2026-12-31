# XAUUSD volatility forecasting

Can past information forecast how much gold will move next? **Yes, clearly better than a 20-day average.** Direction was not studied and no trading rule was built. Produced by `[hidden]`.

## Best model per horizon

The model is the one with the lowest QLIKE on **validation** (2023-2024). The figures are from the **test** years (2025 to 30 December 2026), which took no part in choosing or fitting settings.

| Next | Chosen model | Test QLIKE | 20-day average | Reduction | Test correlation | 20-day average correlation |
|---|---|---|---|---|---|---|
| 15m | EWMA + clock | 0.280 | 0.642 | 56% | 0.77 | 0.36 |
| 1h | EWMA + clock | 0.239 | 0.516 | 54% | 0.77 | 0.40 |
| 4h | HAR + all features | 0.183 | 0.353 | 48% | 0.76 | 0.45 |
| 24h | HAR regression | 0.129 | 0.233 | 45% | 0.76 | 0.52 |

- **EWMA + clock** is an average that weights recent intervals most, applied after dividing out the usual level for that time of day.
- **HAR** is a small linear regression on the last interval, last day and last week of volatility.

## 1. Target

Realised volatility of an interval = square root of the sum of squared 1-minute log returns of bid closes inside it, in bps (not annualised). Models forecast the variance; errors in MAE and RMSE are in volatility bps.

- Intervals are 15 minutes, 1 hour and 4 hours counted from 18:00 New York. **24h means the next whole trading session** (23 hours).
- The forecast is made at the interval's start. The weekend and daily-break jumps are not part of any target.
- An interval needs 90% of its minutes. The sum is scaled up for missing ones. The 3-hour block at the end of each day is used as history but never scored in the 4h test.

| Horizon | Intervals | Too few minutes | 3-hour blocks not scored | Usable | Scored in validation | Scored in test |
|---|---|---|---|---|---|---|
| 15m | 129,777 | 1,637 | 0 | 128,140 | 46,606 | 46,401 |
| 1h | 32,476 | 86 | 0 | 32,390 | 11,796 | 11,750 |
| 4h | 8,481 | 65 | 1,370 | 8,416 | 2,564 | 2,564 |
| 24h | 1,419 | 48 | 0 | 1,371 | 499 | 497 |

## 2. Models

| Model | What it uses |
|---|---|
| 20-day average | Mean variance of the last 20 days. Fixed in advance as the benchmark. |
| Rolling | Mean of a recent window (last interval, 0.25, 1, 5 or 20 days; chosen on validation). |
| EWMA | Exponentially weighted mean (7 decay values; chosen on validation). |
| GARCH(1,1), GJR-GARCH | Fitted on interval returns, Gaussian likelihood, refitted monthly. GJR lets falls count more than rises. |
| ... + clock | The same model after dividing by the time-of-day profile of the previous 60 sessions. |
| Clock only | The time-of-day profile alone. |
| HAR regression | Log variance on last interval, last day, last week (and time of day), refitted monthly. |
| HAR + all features | HAR plus the features in section 4. |

**Splits:** training from July 2021 to 2022, validation 2023-2024, test 2025-2026, in time order. Fitted models use an expanding window and are refitted each month on earlier data only. Window and decay settings were fixed on validation.

Chosen settings:

| Horizon | Settings |
|---|---|
| 15m | Rolling: 0.25 days; EWMA: lambda 0.7; Rolling + clock: 0.25 days; EWMA + clock: lambda 0.7 |
| 1h | Rolling: 5 days; EWMA: lambda 0.5; Rolling + clock: 0.25 days; EWMA + clock: lambda 0.7 |
| 4h | Rolling: 5 days; EWMA: lambda 0.97; Rolling + clock: 1 days; EWMA + clock: lambda 0.85 |
| 24h | Rolling: 5 days; EWMA: lambda 0.7 |

## 3. Results

![Model comparison](volatility/03_model_comparison.png)

QLIKE is the main score: zero is perfect, and it punishes forecasting too little more than too much. All models are scored on identical intervals.

### Next 15m: test

| Model | n | QLIKE | MAE bps | RMSE bps | Correlation | Bias bps |
|---|---|---|---|---|---|---|
| HAR + all features | 46,401 | 0.2792 | 3.92 | 6.19 | 0.791 | +1.68 |
| EWMA + clock | 46,401 | 0.2801 | 3.62 | 6.42 | 0.774 | +0.69 |
| HAR regression | 46,401 | 0.3140 | 4.38 | 6.75 | 0.754 | +2.12 |
| GARCH + clock | 46,401 | 0.3228 | 4.22 | 7.14 | 0.721 | +1.52 |
| GJR-GARCH + clock | 46,401 | 0.3240 | 4.22 | 7.16 | 0.719 | +1.52 |
| Rolling + clock | 46,401 | 0.3330 | 4.10 | 7.24 | 0.712 | +0.99 |
| EWMA | 46,401 | 0.3486 | 3.85 | 6.58 | 0.751 | +0.66 |
| GJR-GARCH | 46,401 | 0.4439 | 4.38 | 7.30 | 0.699 | +0.75 |
| GARCH | 46,401 | 0.4441 | 4.38 | 7.31 | 0.698 | +0.75 |
| Rolling | 46,401 | 0.4929 | 4.91 | 7.75 | 0.637 | +1.11 |
| 20-day average | 46,401 | 0.6422 | 6.21 | 9.53 | 0.361 | +2.07 |
| Clock only | 46,401 | 0.6863 | 5.76 | 9.27 | 0.408 | +1.56 |

Validation, for comparison:

| Model | n | QLIKE | MAE bps | RMSE bps | Correlation | Bias bps |
|---|---|---|---|---|---|---|
| EWMA + clock | 46,606 | 0.3131 | 2.12 | 3.89 | 0.701 | +0.44 |
| HAR + all features | 46,606 | 0.3166 | 2.08 | 3.57 | 0.729 | +0.63 |
| HAR regression | 46,606 | 0.3332 | 2.15 | 3.63 | 0.713 | +0.55 |
| GARCH + clock | 46,606 | 0.3365 | 2.30 | 4.06 | 0.669 | +0.70 |
| GJR-GARCH + clock | 46,606 | 0.3376 | 2.30 | 4.07 | 0.666 | +0.70 |
| Rolling + clock | 46,606 | 0.3577 | 2.37 | 4.15 | 0.648 | +0.62 |
| EWMA | 46,606 | 0.4532 | 2.31 | 4.05 | 0.653 | +0.42 |
| GARCH | 46,606 | 0.4991 | 2.92 | 4.55 | 0.587 | +1.33 |
| GJR-GARCH | 46,606 | 0.5002 | 2.93 | 4.56 | 0.585 | +1.34 |
| Clock only | 46,606 | 0.5062 | 2.74 | 4.37 | 0.568 | +0.80 |
| Rolling | 46,606 | 0.6219 | 3.22 | 5.02 | 0.409 | +0.76 |
| 20-day average | 46,606 | 0.7131 | 3.80 | 5.23 | 0.207 | +1.51 |

Improvement of **EWMA + clock** over other models on test (positive = chosen model better; intervals allow errors to cluster by week):

| Against | QLIKE reduction % | Gain 95% low | 95% high | p |
|---|---|---|---|---|
| 20-day average | +56.4 | +0.2909 | +0.4332 | 0.0000 |
| Rolling | +43.2 | +0.1890 | +0.2366 | 0.0000 |
| EWMA | +19.6 | +0.0540 | +0.0830 | 0.0000 |
| GARCH | +36.9 | +0.1449 | +0.1830 | 0.0000 |
| Rolling + clock | +15.9 | +0.0449 | +0.0609 | 0.0000 |
| GARCH + clock | +13.2 | +0.0328 | +0.0525 | 0.0000 |
| HAR regression | +10.8 | +0.0251 | +0.0426 | 0.0000 |
| Clock only | +59.2 | +0.2373 | +0.5751 | 0.0000 |

### Next 1h: test

| Model | n | QLIKE | MAE bps | RMSE bps | Correlation | Bias bps |
|---|---|---|---|---|---|---|
| HAR + all features | 11,750 | 0.2382 | 7.59 | 11.95 | 0.781 | +3.46 |
| EWMA + clock | 11,750 | 0.2386 | 6.62 | 12.11 | 0.774 | +1.17 |
| Rolling + clock | 11,750 | 0.2688 | 7.03 | 12.81 | 0.749 | +1.10 |
| HAR regression | 11,750 | 0.2762 | 8.81 | 13.09 | 0.757 | +5.03 |
| GARCH + clock | 11,750 | 0.2894 | 7.82 | 12.83 | 0.721 | +2.31 |
| GJR-GARCH + clock | 11,750 | 0.2904 | 7.83 | 12.86 | 0.719 | +2.29 |
| EWMA | 11,750 | 0.3665 | 8.01 | 13.13 | 0.717 | +0.95 |
| Rolling | 11,750 | 0.4174 | 9.98 | 15.40 | 0.568 | +2.74 |
| 20-day average | 11,750 | 0.5157 | 11.29 | 17.44 | 0.399 | +3.24 |
| GARCH | 11,750 | 0.5405 | 8.85 | 14.67 | 0.602 | -0.98 |
| GJR-GARCH | 11,750 | 0.5413 | 8.87 | 14.68 | 0.601 | -0.98 |
| Clock only | 11,750 | 0.5659 | 10.47 | 16.91 | 0.440 | +2.46 |

Validation, for comparison:

| Model | n | QLIKE | MAE bps | RMSE bps | Correlation | Bias bps |
|---|---|---|---|---|---|---|
| EWMA + clock | 11,796 | 0.2719 | 3.91 | 6.97 | 0.711 | +0.80 |
| HAR + all features | 11,796 | 0.2734 | 4.21 | 6.65 | 0.741 | +1.91 |
| HAR regression | 11,796 | 0.2880 | 4.26 | 6.77 | 0.722 | +1.71 |
| GJR-GARCH + clock | 11,796 | 0.2893 | 4.18 | 7.06 | 0.686 | +0.95 |
| GARCH + clock | 11,796 | 0.2902 | 4.18 | 7.07 | 0.686 | +0.96 |
| Rolling + clock | 11,796 | 0.3022 | 4.14 | 7.25 | 0.687 | +0.77 |
| Clock only | 11,796 | 0.3934 | 4.88 | 7.62 | 0.615 | +1.31 |
| GARCH | 11,796 | 0.5179 | 6.49 | 9.05 | 0.442 | +2.60 |
| GJR-GARCH | 11,796 | 0.5189 | 6.50 | 9.06 | 0.440 | +2.60 |
| EWMA | 11,796 | 0.5315 | 5.29 | 8.42 | 0.551 | +0.71 |
| Rolling | 11,796 | 0.5761 | 6.87 | 9.34 | 0.291 | +2.32 |
| 20-day average | 11,796 | 0.5924 | 7.11 | 9.51 | 0.231 | +2.48 |

Improvement of **EWMA + clock** over other models on test (positive = chosen model better; intervals allow errors to cluster by week):

| Against | QLIKE reduction % | Gain 95% low | 95% high | p |
|---|---|---|---|---|
| 20-day average | +53.7 | +0.2072 | +0.3471 | 0.0000 |
| Rolling | +42.8 | +0.1535 | +0.2042 | 0.0000 |
| EWMA | +34.9 | +0.1027 | +0.1531 | 0.0000 |
| GARCH | +55.9 | +0.2453 | +0.3587 | 0.0000 |
| Rolling + clock | +11.2 | +0.0245 | +0.0359 | 0.0000 |
| GARCH + clock | +17.6 | +0.0350 | +0.0668 | 0.0000 |
| HAR regression | +13.6 | +0.0219 | +0.0533 | 0.0000 |
| Clock only | +57.8 | +0.1682 | +0.4865 | 0.0001 |

### Next 4h: test

| Model | n | QLIKE | MAE bps | RMSE bps | Correlation | Bias bps |
|---|---|---|---|---|---|---|
| EWMA + clock | 2,564 | 0.1658 | 13.28 | 23.07 | 0.761 | +2.74 |
| Rolling + clock | 2,564 | 0.1778 | 13.30 | 22.86 | 0.766 | +1.73 |
| HAR + all features | 2,564 | 0.1828 | 15.35 | 23.20 | 0.755 | +6.49 |
| GARCH + clock | 2,564 | 0.2245 | 15.81 | 25.55 | 0.666 | +4.85 |
| GJR-GARCH + clock | 2,564 | 0.2249 | 15.81 | 25.56 | 0.666 | +4.84 |
| HAR regression | 2,564 | 0.2353 | 18.87 | 27.64 | 0.697 | +11.28 |
| Rolling | 2,564 | 0.2511 | 15.33 | 25.97 | 0.641 | +0.57 |
| EWMA | 2,564 | 0.2632 | 15.85 | 26.48 | 0.614 | +1.38 |
| GARCH | 2,564 | 0.3166 | 14.59 | 26.42 | 0.631 | -4.94 |
| GJR-GARCH | 2,564 | 0.3220 | 14.67 | 26.76 | 0.618 | -4.93 |
| 20-day average | 2,564 | 0.3534 | 18.14 | 30.68 | 0.454 | +1.61 |
| Clock only | 2,564 | 0.4364 | 19.45 | 31.64 | 0.412 | +3.71 |

Validation, for comparison:

| Model | n | QLIKE | MAE bps | RMSE bps | Correlation | Bias bps |
|---|---|---|---|---|---|---|
| HAR + all features | 2,564 | 0.2014 | 8.77 | 12.28 | 0.716 | +4.62 |
| HAR regression | 2,564 | 0.2085 | 7.74 | 11.62 | 0.689 | +1.88 |
| EWMA + clock | 2,564 | 0.2090 | 7.86 | 12.43 | 0.669 | +1.58 |
| GARCH + clock | 2,564 | 0.2195 | 8.05 | 12.30 | 0.650 | +1.74 |
| GJR-GARCH + clock | 2,564 | 0.2231 | 8.10 | 12.39 | 0.645 | +1.79 |
| Rolling + clock | 2,564 | 0.2245 | 8.02 | 13.39 | 0.632 | +1.06 |
| Clock only | 2,564 | 0.2721 | 8.84 | 12.84 | 0.601 | +1.93 |
| EWMA | 2,564 | 0.3697 | 11.12 | 14.84 | 0.348 | +1.20 |
| GJR-GARCH | 2,564 | 0.3717 | 11.53 | 15.13 | 0.328 | +1.91 |
| GARCH | 2,564 | 0.3729 | 11.55 | 15.14 | 0.320 | +1.95 |
| Rolling | 2,564 | 0.3760 | 11.10 | 14.92 | 0.350 | +1.05 |
| 20-day average | 2,564 | 0.3858 | 11.43 | 15.23 | 0.284 | +1.37 |

Improvement of **HAR + all features** over other models on test (positive = chosen model better; intervals allow errors to cluster by week):

| Against | QLIKE reduction % | Gain 95% low | 95% high | p |
|---|---|---|---|---|
| 20-day average | +48.3 | +0.0950 | +0.2462 | 0.0000 |
| Rolling | +27.2 | +0.0414 | +0.0952 | 0.0000 |
| EWMA | +30.6 | +0.0504 | +0.1106 | 0.0000 |
| GARCH | +42.3 | +0.0735 | +0.1943 | 0.0000 |
| Rolling + clock | -2.8 | -0.0213 | +0.0114 | 0.5548 |
| EWMA + clock | -10.2 | -0.0313 | -0.0026 | 0.0223 |
| GARCH + clock | +18.6 | +0.0148 | +0.0688 | 0.0031 |
| HAR regression | +22.3 | +0.0307 | +0.0744 | 0.0000 |
| Clock only | +58.1 | +0.1034 | +0.4040 | 0.0013 |

### Next 24h: test

| Model | n | QLIKE | MAE bps | RMSE bps | Correlation | Bias bps |
|---|---|---|---|---|---|---|
| HAR + all features | 497 | 0.1222 | 25.18 | 44.77 | 0.774 | -2.03 |
| HAR regression | 497 | 0.1293 | 25.10 | 46.29 | 0.756 | -2.98 |
| EWMA | 497 | 0.1303 | 28.58 | 49.39 | 0.732 | +3.21 |
| Rolling | 497 | 0.1434 | 29.42 | 52.68 | 0.700 | +2.44 |
| GARCH | 497 | 0.1982 | 29.73 | 53.27 | 0.655 | -4.62 |
| 20-day average | 497 | 0.2331 | 36.16 | 63.78 | 0.518 | +4.86 |
| GJR-GARCH | 497 | 0.2512 | 30.82 | 57.66 | 0.594 | -9.76 |

Validation, for comparison:

| Model | n | QLIKE | MAE bps | RMSE bps | Correlation | Bias bps |
|---|---|---|---|---|---|---|
| HAR regression | 499 | 0.0963 | 14.73 | 19.51 | 0.572 | +4.41 |
| HAR + all features | 499 | 0.0971 | 14.82 | 19.96 | 0.554 | +4.64 |
| EWMA | 499 | 0.1002 | 13.81 | 19.61 | 0.567 | +1.45 |
| Rolling | 499 | 0.1093 | 14.37 | 20.43 | 0.535 | +1.31 |
| 20-day average | 499 | 0.1187 | 15.40 | 21.25 | 0.446 | +2.04 |
| GJR-GARCH | 499 | 0.1252 | 17.38 | 22.20 | 0.407 | +6.51 |
| GARCH | 499 | 0.1356 | 18.16 | 23.11 | 0.331 | +7.48 |

Improvement of **HAR regression** over other models on test (positive = chosen model better; intervals allow errors to cluster by week):

| Against | QLIKE reduction % | Gain 95% low | 95% high | p |
|---|---|---|---|---|
| 20-day average | +44.5 | +0.0462 | +0.1616 | 0.0006 |
| Rolling | +9.8 | +0.0018 | +0.0265 | 0.0271 |
| EWMA | +0.8 | -0.0113 | +0.0134 | 0.8700 |
| GARCH | +34.8 | +0.0195 | +0.1184 | 0.0074 |

![Actual and forecast](volatility/01_actual_vs_predicted.png)

These are daily averages, which smooth away the hardest part of 15m and 1h forecasting. Judge accuracy by the tables.

![Error distribution](volatility/02_error_distribution.png)

### What the comparisons say

- **Over the 20-day average:** large and consistent at every horizon.
- **15m and 1h:** the chosen model beats every baseline. HAR with all features is about level with it on test.
- **4h:** the chosen model did **not** hold its lead. The simpler EWMA + clock scored better on test. The choice is left as made, because switching now would be choosing on the test data.
- **24h:** HAR and plain EWMA are a tie (0.1293 against 0.1303). Extra features add nothing that can be relied on.
- **Time of day is the big intraday gain.** Every model improves a lot once it knows the usual level for that hour.
- **GARCH is weak here, and asymmetry adds nothing.** It learns from one return per interval and ignores the 1-minute detail. On the daily horizon it also forecasts too high (see bias), because squared close-to-close returns are not the same quantity as realised variance. A version built on realised variance might do better; it was not tried.

## 4. Features

All use only closed intervals: previous realised volatility (last, day, week, previous trading day), lagged absolute and squared returns, falls only, high-low range, ATR(14), the latest change in volatility, how unusual the last interval was for its time of day, the time-of-day profile and session flags.

Gain on **validation** from adding each feature alone to HAR (positive = helps):

| Feature | 15m | 1h | 4h | 24h |
|---|---|---|---|---|
| surprise | +0.0142 | +0.0280 | +0.0213 | n/a |
| range | +0.0024 | +0.0024 | +0.0012 | -0.0003 |
| abs1 | +0.0013 | +0.0022 | +0.0005 | +0.0013 |
| change | -0.0014 | +0.0010 | -0.0230 | +0.0001 |
| sq1 | +0.0004 | +0.0007 | +0.0003 | +0.0016 |
| prevday | -0.0003 | +0.0002 | +0.0004 | +0.0000 |
| down1 | +0.0008 | +0.0002 | -0.0007 | -0.0005 |
| newyork | +0.0003 | -0.0000 | +0.0027 | n/a |
| abs2 | +0.0017 | -0.0002 | -0.0142 | -0.0002 |
| london | -0.0026 | -0.0040 | -0.0054 | n/a |
| atr | +0.0052 | -0.0052 | -0.0005 | -0.0011 |
| asia | -0.0029 | -0.0081 | -0.0164 | n/a |

`surprise` (last interval compared with the usual level for that time) is the only feature with a clear gain, and only intraday. The rest mostly repeat what recent volatility already says. These gains are small and were not significance tested.

## 5. Stability

![Rolling performance](volatility/05_rolling_performance.png)

![Regimes](volatility/04_regime_comparison.png)

The chosen model beat the 20-day average in **every year, every volatility regime and every session** tested. Absolute errors in bps are far larger in 2026 and in high-volatility periods, because volatility itself was higher. A regime is the previous day's volatility ranked against the 250 days before it, so it is known when forecasting.

### Next 15m

By year (2023-2024 are validation years, partly used for choosing), QLIKE:

| Model | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|
| 20-day average | 0.742 | 0.684 | 0.574 | 0.710 |
| EWMA | 0.480 | 0.427 | 0.325 | 0.372 |
| EWMA + clock | 0.361 | 0.266 | 0.275 | 0.285 |
| GARCH + clock | 0.381 | 0.292 | 0.317 | 0.328 |
| HAR regression | 0.368 | 0.299 | 0.300 | 0.328 |

By regime (test), QLIKE:

| Model | low | normal | high |
|---|---|---|---|
| 20-day average | 0.572 | 0.566 | 0.721 |
| EWMA | 0.345 | 0.361 | 0.342 |
| EWMA + clock | 0.277 | 0.277 | 0.283 |
| GARCH + clock | 0.333 | 0.312 | 0.325 |
| HAR regression | 0.298 | 0.310 | 0.324 |

By session (test), QLIKE:

| Model | Asia | London | New York |
|---|---|---|---|
| 20-day average | 0.523 | 0.659 | 0.804 |
| EWMA | 0.298 | 0.359 | 0.414 |
| EWMA + clock | 0.234 | 0.266 | 0.313 |
| GARCH + clock | 0.265 | 0.289 | 0.371 |
| HAR regression | 0.274 | 0.289 | 0.345 |

### Next 1h

By year (2023-2024 are validation years, partly used for choosing), QLIKE:

| Model | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|
| 20-day average | 0.619 | 0.566 | 0.448 | 0.584 |
| EWMA | 0.559 | 0.504 | 0.325 | 0.408 |
| EWMA + clock | 0.288 | 0.255 | 0.233 | 0.244 |
| GARCH + clock | 0.300 | 0.281 | 0.277 | 0.302 |
| HAR regression | 0.306 | 0.270 | 0.249 | 0.303 |

By regime (test), QLIKE:

| Model | low | normal | high |
|---|---|---|---|
| 20-day average | 0.446 | 0.437 | 0.596 |
| EWMA | 0.389 | 0.378 | 0.349 |
| EWMA + clock | 0.262 | 0.213 | 0.244 |
| GARCH + clock | 0.301 | 0.257 | 0.305 |
| HAR regression | 0.261 | 0.270 | 0.287 |

By session (test), QLIKE:

| Model | Asia | London | New York |
|---|---|---|---|
| 20-day average | 0.400 | 0.534 | 0.673 |
| EWMA | 0.268 | 0.396 | 0.530 |
| EWMA + clock | 0.174 | 0.199 | 0.309 |
| GARCH + clock | 0.214 | 0.238 | 0.364 |
| HAR regression | 0.215 | 0.241 | 0.346 |

### Next 4h

By year (2023-2024 are validation years, partly used for choosing), QLIKE:

| Model | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|
| 20-day average | 0.396 | 0.376 | 0.291 | 0.416 |
| EWMA | 0.385 | 0.355 | 0.227 | 0.299 |
| GARCH + clock | 0.217 | 0.223 | 0.205 | 0.244 |
| HAR + all features | 0.208 | 0.195 | 0.164 | 0.202 |
| HAR regression | 0.207 | 0.210 | 0.204 | 0.267 |

By regime (test), QLIKE:

| Model | low | normal | high |
|---|---|---|---|
| 20-day average | 0.213 | 0.253 | 0.477 |
| EWMA | 0.208 | 0.215 | 0.318 |
| GARCH + clock | 0.163 | 0.189 | 0.273 |
| HAR + all features | 0.145 | 0.158 | 0.215 |
| HAR regression | 0.164 | 0.221 | 0.275 |

By session (test), QLIKE:

| Model | Asia | London | New York |
|---|---|---|---|
| 20-day average | 0.270 | 0.414 | 0.421 |
| EWMA | 0.204 | 0.321 | 0.301 |
| GARCH + clock | 0.186 | 0.227 | 0.235 |
| HAR + all features | 0.115 | 0.213 | 0.192 |
| HAR regression | 0.223 | 0.228 | 0.246 |

### Next 24h

By year (2023-2024 are validation years, partly used for choosing), QLIKE:

| Model | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|
| 20-day average | 0.113 | 0.125 | 0.167 | 0.299 |
| EWMA | 0.098 | 0.102 | 0.097 | 0.163 |
| GARCH | 0.141 | 0.130 | 0.177 | 0.220 |
| HAR regression | 0.098 | 0.095 | 0.098 | 0.160 |

By regime (test), QLIKE:

| Model | low | normal | high |
|---|---|---|---|
| 20-day average | 0.090 | 0.136 | 0.356 |
| EWMA | 0.078 | 0.085 | 0.181 |
| GARCH | 0.088 | 0.099 | 0.308 |
| HAR regression | 0.074 | 0.084 | 0.181 |

Sessions do not apply to a whole-day forecast.

Sessions (local time: Asia 09-18 Tokyo, London 08-17, New York 08-17) overlap, and an interval is assigned by its start. New York is the hardest session to forecast on 15m and 1h.

## 6. Limitations

- **The test years are not completely fresh.** Model settings never saw them, but the earlier descriptive study used all years, and it is why time of day was included.
- **The forecasts tend to run high** for a typical interval, most clearly at 4h (see the error distribution). They aim at average variance, which rare large moves pull up.
- One broker's bid candles. 1-minute squared returns include quote noise, which affects the level of realised volatility.
- No economic calendar. A scheduled release is the obvious thing these models cannot see coming.
- Two test years, one of them exceptionally volatile.
- Correlation and QLIKE measure forecast accuracy, not money. Nothing here shows that using these forecasts improves a trading result.
- The 24h forecast does not cover the weekend or daily-break jump, which matters for risk held overnight.

## 7. Recommendation

**Yes, include volatility forecasting in the future system, as a risk input only:** position size, stop distance and knowing when the market is likely to be busy. It says nothing about direction.

- Intraday: start with **EWMA + clock**. It needs no fitting and was at or near the top on test.
- Daily: **EWMA or HAR**; they are equal, so take EWMA for simplicity.
- 4h: log both EWMA + clock and the chosen regression until new data separates them.
- Before relying on it: record forecasts live for a few months, unchanged, and compare them with what happens.

## Reproduce
*[code hidden]*
Tables are also saved as CSV in `[hidden]`.
