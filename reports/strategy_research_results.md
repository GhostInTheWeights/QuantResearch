# Gold (XAUUSD) strategy experiments: results

Run on 30 December 2026. History only. No orders were placed and no settings were tuned after seeing results.

## Answer first

**None of the four ideas has a demonstrated trading edge.** One finding about *volatility* is solid and one assumption turned out backwards.

| Idea | Verdict | In one line |
|---|---|---|
| 1 Expansion breakout | **Volatility finding only** | After volatility jumps, a large 4-hour move is more likely. Its direction is not predictable from the breakout. |
| 2 Trend following | **Not supported** | 2021-24: -0.22R with estimated swap, -0.03R without. The 2025-26 gain is within luck either way. The volatility filter made no measurable difference. |
| 3 Contraction breakout | **Not supported** | Quiet was followed by *more quiet*, not by expansion. |
| 4 Extreme-move fade | **Not supported** | No reliable bounce, in any volatility regime. |

![Average result per trade](strategy/expectancy.png)

"R" is the amount risked on a trade: -0.07R means losing 7 cents on average for every dollar risked.

**Swap (added later the same day).** No historical swap rates exist, so trend results are shown twice: without swap ("rule") and **with estimated swap** (the rate observed on 30 December 2026 applied to the past, which may be far from what was really charged). Intraday ideas never hold overnight. See [swap_cost_model.md](swap_cost_model.md).

## Words used here

- **Idea 1-4**: the four hypotheses (the plan calls them H1-H4). **1h / 3h**: the bar size. Your "H1 and H3" could mean either, so both were covered: all four ideas, and the three intraday ones on both bar sizes.
- **95% range**: the plausible values of the true average given this much data. If it includes zero, the result cannot be told apart from nothing.
- **p after correction**: chance of a result this strong from luck, made stricter because many tests were run. Below 0.05 counts.
- **Profit factor**: money won divided by money lost (above 1 is a gain). **Sharpe**: return relative to how much it swings, per year. **Drawdown**: worst fall from a peak.
- **Random p**: share of 1,000 sets of random entries (same year, hour, long/short, same exits) that did at least as well. Small is good.

## Why 1-hour and 3-hour bars

- **1 hour (main):** the volatility forecasts were tested at this length, it gives a few signals a week, and costs are a modest share of each stop.
- **3 hours (comparison):** bigger moves relative to cost, fewer signals. Durations keep the same clock length; stops are wider because they use 3-hour ranges.
- **Not yet compared:** 15 minutes, 4 hours, daily entry. These were not run, so nothing here says 1h or 3h is the best execution timeframe.

## The statistical tests

V = does volatility behave as claimed (no direction). D = does price move the signal's way over a fixed time, before stops and costs. R and F = does the volatility regime or filter help. Effects for V are changes in probability (0.075 = 7.5 points); D and R are in basis points (1 bp = 0.01%).

| Idea | Bars | Test | n | 2021-24 effect (95% range) | p | p after correction | 2025-26 effect (95% range) | Half-years with same sign |
|---|---|---|---|---|---|---|---|---|
| 1 Expansion breakout | 1h | V: large 4h move after volatility rise | 3587 | +0.076 (+0.053 to +0.098) | 0.000 | 0.000 | +0.042 (+0.007 to +0.077) | 100% |
| 3 Contraction breakout | 1h | V: expansion after quiet spell | 1855 | -0.141 (-0.180 to -0.101) | 0.000 | 0.000 | -0.286 (-0.342 to -0.229) | 100% |
| 1 Expansion breakout | 1h | D: signed 4h return after signal (bps) | 811 | -1.308 (-4.736 to +2.120) | 0.456 | 1.000 | +4.382 (-2.526 to +11.290) | 36% |
| 3 Contraction breakout | 1h | D: signed 4h return after signal (bps) | 588 | -2.205 (-5.858 to +1.447) | 0.239 | 1.000 | +2.716 (-2.491 to +7.922) | 64% |
| 4 Extreme-move fade | 1h | D: signed 2h return after signal (bps) | 480 | +0.154 (-3.450 to +3.758) | 0.933 | 1.000 | -2.980 (-9.089 to +3.129) | 55% |
| 4 Extreme-move fade | 1h | R: fade in high minus low regime (bps) | 310 | +3.869 (-4.566 to +12.304) | 0.369 | 1.000 | -2.931 (-17.798 to +11.937) | 44% |
| 1 Expansion breakout | 3h | V: large 4h move after volatility rise | 926 | +0.081 (+0.052 to +0.110) | 0.000 | 0.000 | +0.083 (+0.038 to +0.127) | 100% |
| 3 Contraction breakout | 3h | V: expansion after quiet spell | 1148 | -0.167 (-0.205 to -0.130) | 0.000 | 0.000 | -0.317 (-0.376 to -0.258) | 100% |
| 1 Expansion breakout | 3h | D: signed 4h return after signal (bps) | 364 | -0.316 (-5.129 to +4.498) | 0.898 | 1.000 | +5.170 (-5.287 to +15.627) | 55% |
| 3 Contraction breakout | 3h | D: signed 4h return after signal (bps) | 580 | -0.697 (-3.722 to +2.328) | 0.653 | 1.000 | +0.255 (-4.784 to +5.295) | 64% |
| 4 Extreme-move fade | 3h | D: signed 2h return after signal (bps) | 142 | +3.163 (-3.119 to +9.444) | 0.326 | 1.000 | -5.699 (-16.806 to +5.408) | 55% |
| 4 Extreme-move fade | 3h | R: fade in high minus low regime (bps) | 90 | +13.169 (-1.244 to +27.582) | 0.073 | 0.733 | -2.173 (-29.436 to +25.090) | 67% |
| 2 Trend | daily | D: next-session trend return, low+normal minus high (bps) | 753 | -1.520 (-15.731 to +12.691) | 0.834 | 1.000 | +10.439 (-14.020 to +34.898) | 60% |
| 2 Trend | daily | F: filtered minus unfiltered, daily (equal risk) | 880 | -0.026 (-0.070 to +0.019) | 0.262 | 1.000 | +0.012 (-0.082 to +0.106) | 64% |

**How to read it**

- **Idea 1 volatility:** a 4-hour move at least twice its usual size happens about 23% of the time on any 1-hour bar; after a volatility jump it is about 7.5 points more likely. It held in 2025-26 (4 points) and on 3-hour bars (8 points). This is consistent with volatility clustering found earlier. The move is *not* straighter (exploratory test in `[hidden]`), and in 2025-26 it was slightly choppier.
- **Idea 3 volatility:** an unusually high-volatility 8 hours happens about 22% of the time; after a quiet spell it is 14 points *less* likely (29 points less in 2025-26). The "spring coiling" assumption is contradicted.
- **Direction:** all six direction and regime tests on 1h/daily have corrected p = 1.0. Cost per trade was about 2.7 bps in 2021-24 (1.3 bps in 2025-26, because gold's price doubled). For Ideas 1 and 3 on 1h, the top of the 2021-24 range (+2.1 and +1.4 bps) is below that cost, so a useful edge at that holding time is unlikely there. For Idea 4 and the trend test the ranges are wider and a small edge cannot be ruled out.
- **Overlap check (added after the run):** the D tests count every signal, including ones that arrive while a trade would already be open. Counting only signals actually traded gives the same answer (for example Idea 3, 1h, 2021-24: -3.2 bps, p = 0.08).

## Trading-rule results after costs

For the trend ideas, "rule" excludes swap; the estimated-swap version is in Appendix A. Regime, side, sensitivity and half-year tables also exclude it.

| Idea | Bars | Period | Trades | Per week | Win | Avg R (95% range) | Profit factor | Sharpe | Max drawdown | Random p |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 Expansion breakout | 1h | 2021-24 | 482 | 2.7 | 43% | -0.069 (-0.149 to +0.011) | 0.82 | -0.90 | 18.5% | 0.69 |
| 1 Expansion breakout | 1h | 2025-26 | 273 | 2.7 | 51% | +0.058 (-0.041 to +0.157) | 1.17 | +0.71 | 6.0% | 0.10 |
| 1 Expansion breakout | 3h | 2021-24 | 269 | 1.5 | 45% | -0.031 (-0.102 to +0.041) | 0.87 | -0.44 | 8.3% | 0.51 |
| 1 Expansion breakout | 3h | 2025-26 | 169 | 1.6 | 52% | +0.076 (-0.008 to +0.159) | 1.43 | +1.21 | 1.6% | 0.02 |
| 2 Trend | daily | 2021-24 | 96 | 0.5 | 30% | -0.031 (-0.169 to +0.107) | 0.86 | -0.19 | 2.7% |  |
| 2 Trend | daily | 2025-26 | 60 | 0.6 | 33% | +0.163 (-0.118 to +0.445) | 2.01 | +0.93 | 2.7% |  |
| 2F Trend, filtered | daily | 2021-24 | 98 | 0.5 | 41% | -0.061 (-0.148 to +0.026) | 0.69 | -0.53 | 3.8% |  |
| 2F Trend, filtered | daily | 2025-26 | 56 | 0.5 | 43% | +0.134 (-0.041 to +0.308) | 2.13 | +1.46 | 1.2% |  |
| 3 Contraction breakout | 1h | 2021-24 | 378 | 2.1 | 39% | -0.084 (-0.183 to +0.015) | 0.81 | -0.87 | 18.9% | 0.77 |
| 3 Contraction breakout | 1h | 2025-26 | 223 | 2.2 | 48% | +0.034 (-0.087 to +0.156) | 1.09 | +0.36 | 4.9% | 0.23 |
| 3 Contraction breakout | 3h | 2021-24 | 402 | 2.2 | 43% | -0.035 (-0.103 to +0.033) | 0.87 | -0.55 | 13.8% | 0.67 |
| 3 Contraction breakout | 3h | 2025-26 | 210 | 2.0 | 53% | -0.007 (-0.073 to +0.058) | 0.96 | -0.15 | 4.1% | 0.54 |
| 4 Extreme-move fade | 1h | 2021-24 | 456 | 2.5 | 44% | -0.019 (-0.112 to +0.074) | 0.95 | -0.22 | 12.5% | 0.10 |
| 4 Extreme-move fade | 1h | 2025-26 | 277 | 2.7 | 43% | -0.132 (-0.229 to -0.036) | 0.68 | -1.87 | 17.9% | 0.99 |
| 4 Extreme-move fade | 3h | 2021-24 | 140 | 0.8 | 49% | +0.003 (-0.104 to +0.109) | 1.01 | +0.03 | 2.9% | 0.19 |
| 4 Extreme-move fade | 3h | 2025-26 | 83 | 0.8 | 52% | -0.050 (-0.169 to +0.070) | 0.81 | -0.58 | 4.1% | 0.70 |

- **No row** has a 95% range entirely above zero.
- **Best-looking row:** Idea 1 on 3-hour bars in 2025-26 (+0.076R, profit factor 1.43, random p 0.016). It is one of many comparisons, on a period earlier studies had already looked at; its range still includes zero; and the same rule lost in 2021-24 (-0.031R). It is **not** evidence of an edge.
- **2025-26 generally** flatters long trades because gold rose strongly. Simply holding gold had a Sharpe of 0.73 over 2025-26 and 0.83 over 2021-24.
- With the risk engine's 10% drawdown halt switched on, several rules would have been stopped during 2021-24.

## Volatility regimes (average R per trade)

| idea | timeframe | value | sample | trades | expectancy_r | low | high | win_rate |
|---|---|---|---|---|---|---|---|---|
| idea1 | 1h | high | 2021-24 | 153 | +0.070 | -0.066 | +0.207 | 48% |
| idea1 | 1h | low | 2021-24 | 159 | -0.081 | -0.231 | +0.069 | 44% |
| idea1 | 1h | normal | 2021-24 | 117 | -0.223 | -0.355 | -0.091 | 36% |
| idea1 | 1h | unknown | 2021-24 | 53 | -0.094 | -0.335 | +0.147 | 42% |
| idea1 | 1h | high | 2025-26 | 116 | +0.082 | -0.084 | +0.248 | 56% |
| idea1 | 1h | low | 2025-26 | 66 | +0.144 | -0.061 | +0.349 | 52% |
| idea1 | 1h | normal | 2025-26 | 87 | -0.010 | -0.159 | +0.139 | 46% |
| idea1 | 1h | unknown | 2025-26 | 4 | -0.581 |  |  | 25% |
| idea3 | 1h | high | 2021-24 | 71 | -0.010 | -0.240 | +0.219 | 45% |
| idea3 | 1h | low | 2021-24 | 159 | -0.060 | -0.234 | +0.115 | 40% |
| idea3 | 1h | normal | 2021-24 | 99 | -0.128 | -0.305 | +0.049 | 36% |
| idea3 | 1h | unknown | 2021-24 | 49 | -0.182 | -0.384 | +0.021 | 33% |
| idea3 | 1h | high | 2025-26 | 108 | +0.011 | -0.163 | +0.185 | 43% |
| idea3 | 1h | low | 2025-26 | 50 | -0.081 | -0.374 | +0.212 | 46% |
| idea3 | 1h | normal | 2025-26 | 56 | +0.180 | -0.116 | +0.477 | 59% |
| idea3 | 1h | unknown | 2025-26 | 9 | +0.036 |  |  | 44% |
| idea4 | 1h | high | 2021-24 | 157 | +0.059 | -0.084 | +0.202 | 50% |
| idea4 | 1h | low | 2021-24 | 139 | -0.055 | -0.222 | +0.111 | 38% |
| idea4 | 1h | normal | 2021-24 | 103 | +0.081 | -0.138 | +0.300 | 50% |
| idea4 | 1h | unknown | 2021-24 | 57 | -0.327 | -0.530 | -0.125 | 32% |
| idea4 | 1h | high | 2025-26 | 127 | -0.173 | -0.287 | -0.058 | 41% |
| idea4 | 1h | low | 2025-26 | 67 | -0.015 | -0.238 | +0.208 | 49% |
| idea4 | 1h | normal | 2025-26 | 78 | -0.161 | -0.373 | +0.051 | 41% |
| idea4 | 1h | unknown | 2025-26 | 5 | -0.229 |  |  | 40% |
| idea1 | 3h | high | 2021-24 | 78 | +0.006 | -0.126 | +0.137 | 46% |
| idea1 | 3h | low | 2021-24 | 86 | +0.024 | -0.116 | +0.164 | 50% |
| idea1 | 3h | normal | 2021-24 | 71 | -0.139 | -0.252 | -0.026 | 39% |
| idea1 | 3h | unknown | 2021-24 | 34 | -0.026 | -0.244 | +0.191 | 44% |
| idea1 | 3h | high | 2025-26 | 73 | +0.068 | -0.065 | +0.201 | 58% |
| idea1 | 3h | low | 2025-26 | 46 | +0.170 | +0.011 | +0.330 | 57% |
| idea1 | 3h | normal | 2025-26 | 45 | +0.033 | -0.107 | +0.174 | 42% |
| idea1 | 3h | unknown | 2025-26 | 5 | -0.304 |  |  | 20% |
| idea3 | 3h | high | 2021-24 | 74 | +0.066 | -0.099 | +0.230 | 51% |
| idea3 | 3h | low | 2021-24 | 181 | -0.075 | -0.179 | +0.029 | 39% |
| idea3 | 3h | normal | 2021-24 | 103 | -0.016 | -0.130 | +0.098 | 46% |
| idea3 | 3h | unknown | 2021-24 | 44 | -0.085 | -0.316 | +0.147 | 34% |
| idea3 | 3h | high | 2025-26 | 95 | +0.002 | -0.086 | +0.091 | 55% |
| idea3 | 3h | low | 2025-26 | 56 | +0.053 | -0.070 | +0.176 | 57% |
| idea3 | 3h | normal | 2025-26 | 49 | -0.048 | -0.209 | +0.112 | 51% |
| idea3 | 3h | unknown | 2025-26 | 10 | -0.237 | -0.432 | -0.042 | 20% |
| idea4 | 3h | high | 2021-24 | 49 | +0.014 | -0.153 | +0.181 | 55% |
| idea4 | 3h | low | 2021-24 | 40 | -0.075 | -0.307 | +0.158 | 40% |
| idea4 | 3h | normal | 2021-24 | 33 | +0.065 | -0.145 | +0.275 | 42% |
| idea4 | 3h | unknown | 2021-24 | 18 | +0.029 | -0.206 | +0.265 | 61% |
| idea4 | 3h | high | 2025-26 | 34 | -0.068 | -0.267 | +0.132 | 47% |
| idea4 | 3h | low | 2025-26 | 19 | -0.130 | -0.371 | +0.112 | 42% |
| idea4 | 3h | normal | 2025-26 | 29 | +0.028 | -0.144 | +0.201 | 66% |
| idea4 | 3h | unknown | 2025-26 | 1 | -0.181 |  |  | 0% |
| idea2 | daily | high | 2021-24 | 31 | -0.099 | -0.284 | +0.086 | 23% |
| idea2 | daily | low | 2021-24 | 20 | +0.209 | -0.259 | +0.678 | 50% |
| idea2 | daily | normal | 2021-24 | 27 | -0.017 | -0.230 | +0.195 | 26% |
| idea2 | daily | unknown | 2021-24 | 18 | -0.202 | -0.431 | +0.028 | 28% |
| idea2 | daily | high | 2025-26 | 26 | +0.046 | -0.256 | +0.348 | 35% |
| idea2 | daily | low | 2025-26 | 13 | +0.767 | -0.215 | +1.749 | 54% |
| idea2 | daily | normal | 2025-26 | 17 | -0.051 | -0.360 | +0.257 | 18% |
| idea2 | daily | unknown | 2025-26 | 4 | -0.120 |  |  | 25% |
| idea2f | daily | low | 2021-24 | 20 | +0.027 | -0.218 | +0.271 | 50% |
| idea2f | daily | normal | 2021-24 | 56 | -0.040 | -0.146 | +0.066 | 41% |
| idea2f | daily | unknown | 2021-24 | 22 | -0.192 | -0.359 | -0.025 | 32% |
| idea2f | daily | low | 2025-26 | 13 | +0.333 | -0.104 | +0.770 | 54% |
| idea2f | daily | normal | 2025-26 | 30 | +0.080 | -0.167 | +0.327 | 37% |
| idea2f | daily | unknown | 2025-26 | 13 | +0.059 | -0.113 | +0.232 | 46% |

No idea is positive in the same regime in both periods with a range clear of zero. "unknown" is the warm-up before a regime can be computed.

## Long versus short

| idea | timeframe | value | sample | trades | expectancy_r | low | high | win_rate |
|---|---|---|---|---|---|---|---|---|
| idea1 | 1h | long | 2021-24 | 245 | -0.142 | -0.256 | -0.028 | 39% |
| idea1 | 1h | short | 2021-24 | 237 | +0.007 | -0.102 | +0.116 | 47% |
| idea1 | 1h | long | 2025-26 | 125 | +0.101 | -0.045 | +0.246 | 57% |
| idea1 | 1h | short | 2025-26 | 148 | +0.022 | -0.125 | +0.169 | 47% |
| idea3 | 1h | long | 2021-24 | 201 | -0.058 | -0.190 | +0.074 | 40% |
| idea3 | 1h | short | 2021-24 | 177 | -0.113 | -0.267 | +0.040 | 37% |
| idea3 | 1h | long | 2025-26 | 118 | +0.056 | -0.122 | +0.234 | 47% |
| idea3 | 1h | short | 2025-26 | 105 | +0.009 | -0.157 | +0.176 | 48% |
| idea4 | 1h | long | 2021-24 | 222 | +0.020 | -0.123 | +0.164 | 47% |
| idea4 | 1h | short | 2021-24 | 234 | -0.056 | -0.187 | +0.074 | 41% |
| idea4 | 1h | long | 2025-26 | 147 | -0.102 | -0.248 | +0.044 | 44% |
| idea4 | 1h | short | 2025-26 | 130 | -0.166 | -0.289 | -0.043 | 42% |
| idea1 | 3h | long | 2021-24 | 133 | -0.045 | -0.145 | +0.055 | 46% |
| idea1 | 3h | short | 2021-24 | 136 | -0.017 | -0.114 | +0.081 | 45% |
| idea1 | 3h | long | 2025-26 | 79 | +0.070 | -0.032 | +0.171 | 53% |
| idea1 | 3h | short | 2025-26 | 90 | +0.081 | -0.055 | +0.216 | 51% |
| idea3 | 3h | long | 2021-24 | 211 | -0.054 | -0.148 | +0.039 | 41% |
| idea3 | 3h | short | 2021-24 | 191 | -0.014 | -0.106 | +0.078 | 44% |
| idea3 | 3h | long | 2025-26 | 111 | -0.011 | -0.116 | +0.093 | 53% |
| idea3 | 3h | short | 2025-26 | 99 | -0.003 | -0.098 | +0.092 | 53% |
| idea4 | 3h | long | 2021-24 | 62 | +0.000 | -0.143 | +0.143 | 50% |
| idea4 | 3h | short | 2021-24 | 78 | +0.004 | -0.143 | +0.152 | 47% |
| idea4 | 3h | long | 2025-26 | 47 | +0.012 | -0.162 | +0.185 | 64% |
| idea4 | 3h | short | 2025-26 | 36 | -0.130 | -0.284 | +0.024 | 36% |
| idea2 | daily | long | 2021-24 | 48 | +0.086 | -0.170 | +0.343 | 31% |
| idea2 | daily | short | 2021-24 | 48 | -0.149 | -0.252 | -0.045 | 29% |
| idea2 | daily | long | 2025-26 | 30 | +0.349 | -0.186 | +0.884 | 40% |
| idea2 | daily | short | 2025-26 | 30 | -0.022 | -0.200 | +0.156 | 27% |
| idea2f | daily | long | 2021-24 | 51 | -0.012 | -0.159 | +0.135 | 47% |
| idea2f | daily | short | 2021-24 | 47 | -0.113 | -0.210 | -0.017 | 34% |
| idea2f | daily | long | 2025-26 | 31 | +0.211 | -0.049 | +0.471 | 45% |
| idea2f | daily | short | 2025-26 | 25 | +0.038 | -0.177 | +0.253 | 40% |

## Sensitivity: one setting changed at a time (average R)

All rows are shown. None was picked, and the rules above were not changed.

| idea | timeframe | change | 2021-24 | 2025-26 |
|---|---|---|---|---|
| idea1 | 1h | base | -0.069 | +0.058 |
| idea1 | 1h | costs = stress | -0.103 | +0.043 |
| idea1 | 1h | delay = 300 | -0.102 | +0.079 |
| idea1 | 1h | delay = 3600 | -0.077 | +0.062 |
| idea1 | 1h | expansion = 1.15 | -0.092 | +0.040 |
| idea1 | 1h | expansion = 1.4 | -0.056 | +0.041 |
| idea1 | 1h | hold = 0.5 | -0.067 | +0.032 |
| idea1 | 1h | hold = 2.0 | -0.030 | +0.113 |
| idea1 | 1h | lookback_h = 12 | -0.086 | +0.054 |
| idea1 | 1h | lookback_h = 48 | -0.096 | +0.147 |
| idea1 | 1h | stop = 0.75 | -0.082 | +0.051 |
| idea1 | 1h | stop = 1.5 | -0.039 | +0.053 |
| idea1 | 3h | base | -0.031 | +0.076 |
| idea1 | 3h | costs = stress | -0.053 | +0.067 |
| idea1 | 3h | delay = 300 | -0.037 | +0.074 |
| idea1 | 3h | delay = 3600 | -0.020 | +0.066 |
| idea1 | 3h | expansion = 1.15 | -0.027 | +0.074 |
| idea1 | 3h | expansion = 1.4 | -0.032 | +0.034 |
| idea1 | 3h | hold = 0.5 | -0.032 | -0.008 |
| idea1 | 3h | hold = 2.0 | -0.017 | +0.073 |
| idea1 | 3h | lookback_h = 12 | -0.059 | +0.074 |
| idea1 | 3h | lookback_h = 48 | -0.066 | +0.107 |
| idea1 | 3h | stop = 0.75 | -0.047 | +0.084 |
| idea1 | 3h | stop = 1.5 | -0.021 | +0.052 |
| idea2 | daily | base | -0.031 | +0.163 |
| idea2 | daily | delay = 300 | -0.031 | +0.170 |
| idea2 | daily | delay = 3600 | -0.033 | +0.171 |
| idea2 | daily | estimated swap | -0.222 | +0.079 |
| idea2 | daily | lookback = 10 | +0.017 | +0.048 |
| idea2 | daily | lookback = 60 | +0.209 | +0.499 |
| idea2 | daily | stop = 2.25 | -0.027 | +0.219 |
| idea2 | daily | stop = 4.5 | -0.027 | +0.109 |
| idea2f | daily | base | -0.061 | +0.134 |
| idea2f | daily | delay = 300 | -0.061 | +0.134 |
| idea2f | daily | delay = 3600 | -0.059 | +0.133 |
| idea2f | daily | estimated swap | -0.182 | +0.088 |
| idea2f | daily | lookback = 10 | -0.017 | +0.068 |
| idea2f | daily | lookback = 60 | +0.016 | +0.138 |
| idea2f | daily | stop = 2.25 | -0.067 | +0.180 |
| idea2f | daily | stop = 4.5 | -0.043 | +0.089 |
| idea3 | 1h | base | -0.084 | +0.034 |
| idea3 | 1h | costs = stress | -0.127 | +0.016 |
| idea3 | 1h | delay = 300 | -0.088 | +0.031 |
| idea3 | 1h | delay = 3600 | -0.111 | +0.065 |
| idea3 | 1h | hold = 0.5 | -0.094 | +0.010 |
| idea3 | 1h | hold = 2.0 | -0.062 | +0.046 |
| idea3 | 1h | quiet_h = 10 | -0.020 | +0.000 |
| idea3 | 1h | quiet_h = 4 | -0.067 | +0.068 |
| idea3 | 1h | quiet_pct = 0.1 | -0.044 | +0.022 |
| idea3 | 1h | quiet_pct = 0.3 | -0.080 | +0.035 |
| idea3 | 1h | stop = 0.75 | -0.097 | +0.035 |
| idea3 | 1h | stop = 1.5 | -0.084 | +0.023 |
| idea3 | 3h | base | -0.035 | -0.007 |
| idea3 | 3h | costs = stress | -0.060 | -0.018 |
| idea3 | 3h | delay = 300 | -0.031 | +0.003 |
| idea3 | 3h | delay = 3600 | -0.015 | -0.001 |
| idea3 | 3h | hold = 0.5 | -0.052 | -0.019 |
| idea3 | 3h | hold = 2.0 | -0.078 | +0.026 |
| idea3 | 3h | quiet_h = 10 | -0.082 | +0.014 |
| idea3 | 3h | quiet_h = 4 | -0.035 | -0.007 |
| idea3 | 3h | quiet_pct = 0.1 | -0.065 | -0.023 |
| idea3 | 3h | quiet_pct = 0.3 | -0.026 | +0.002 |
| idea3 | 3h | stop = 0.75 | -0.048 | +0.016 |
| idea3 | 3h | stop = 1.5 | -0.007 | +0.000 |
| idea4 | 1h | base | -0.019 | -0.132 |
| idea4 | 1h | costs = stress | -0.067 | -0.149 |
| idea4 | 1h | delay = 300 | -0.019 | -0.116 |
| idea4 | 1h | delay = 3600 | -0.040 | -0.120 |
| idea4 | 1h | extreme_z = 2.0 | -0.029 | -0.101 |
| idea4 | 1h | extreme_z = 3.0 | -0.087 | -0.113 |
| idea4 | 1h | hold = 0.5 | -0.027 | -0.081 |
| idea4 | 1h | hold = 2.0 | +0.014 | -0.147 |
| idea4 | 1h | stop = 0.75 | -0.005 | -0.194 |
| idea4 | 1h | stop = 1.5 | -0.029 | -0.112 |
| idea4 | 3h | base | +0.003 | -0.050 |
| idea4 | 3h | costs = stress | -0.026 | -0.060 |
| idea4 | 3h | delay = 300 | +0.016 | -0.046 |
| idea4 | 3h | delay = 3600 | -0.031 | -0.044 |
| idea4 | 3h | extreme_z = 2.0 | -0.040 | -0.050 |
| idea4 | 3h | extreme_z = 3.0 | -0.088 | -0.111 |
| idea4 | 3h | hold = 0.5 | -0.020 | -0.088 |
| idea4 | 3h | hold = 2.0 | +0.045 | -0.064 |
| idea4 | 3h | stop = 0.75 | -0.014 | -0.094 |
| idea4 | 3h | stop = 1.5 | -0.008 | -0.046 |

In 2021-24 almost every intraday variation stays negative, so those failures are not caused by one unlucky setting. The trend rows exclude swap, and two are positive in 2021-24 (60-day lookback +0.21R, 10-day +0.02R). They were not selected: choosing one after seeing it would be fitting to the past.

## Costs and assumptions

| Item | Base | Stress |
|---|---|---|
| Spread (USD/oz) | 0.20 | 0.40 |
| Slippage per side | 0.10 | 0.20 |
| Commission (11 USD/lot, round trip) | 0.11 | 0.11 |
| Total per trade | 0.51 | 0.91 |
| Swap, long, per night (Idea 2), estimate only | 0 or 1.89, triple Wednesday | 0 |

- Prices are Exness **demo** bid candles. Spread and slippage are assumptions because the recorded spread history is unusable. A real account may differ.
- Contract: 100 oz per lot, from the demo "Zero" account specification.
- Entries at the next 1-minute open. Stops are checked minute by minute; a gap through a stop fills at the open. If stop and time exit fall in one minute, the stop is taken first.
- Intraday ideas: no entry after 15:00 New York, flat by 16:45.
- The full rule set and the choices made before the run are in [strategy_research_plan.md](strategy_research_plan.md) (Addendum A). File fingerprints taken before the run: frozen_before_run.txt.

## Testing method and its limits

- **Chronological:** 2021-24 decided the verdicts; Code and rules were fingerprinted first; one program run then computed both periods, and no rule changed afterwards.
- **Walk-forward:** nothing is fitted; every threshold uses only past data. "Half-years with same sign" shows stability over 11 six-month blocks.
- **2025-26 is not a clean exam.** Earlier studies in this project had already seen it. Only new data from now on would be a true test.
- **Power:** roughly 500 trades can only detect an average edge of about 0.17R or more. A smaller real edge could be missed. "Not supported" means not shown, not proven impossible.
- **Not done from the plan:** the block-bootstrap comparison between periods, and a separate lot-size rounding check. Neither can turn these results into evidence of an edge.
- **Also differs from the plan:** Sharpe and drawdown are shown without the risk engine's halts (the halted version is in Appendix A), and Idea 2 trades that cross a period boundary are counted in the period they started.

## What could be done next

1. Use the volatility finding for **risk control** (wider stops or smaller size after a jump), not for direction.
2. Treat any new idea as a new hypothesis, written down first and judged on data recorded from now on.
3. Comparing other timeframes on this same history adds more tests to the same data, so any "winner" would need forward confirmation.

No rule qualifies for forward testing under the plan's own standard.

## Appendix A: every version, every period

| Idea | Bars | Period | Version | Trades | Per week | Win | Avg R (95% range) | Profit factor | Sharpe | Max drawdown | Account with halts | Random p |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 Expansion breakout | 1h | 2021-24 | rule | 482 | 2.7 | 43% | -0.069 (-0.149 to +0.011) | 0.82 | -0.90 | 18.5% | -8.8% (halted) | 0.69 |
| 1 Expansion breakout | 1h | 2021-24 | stress costs | 482 | 2.7 | 41% | -0.103 (-0.179 to -0.026) | 0.74 | -1.39 | 24.2% | -9.1% (halted) |  |
| 1 Expansion breakout | 1h | 2021-24 | B3 without volatility | 944 | 5.2 | 44% | -0.066 (-0.125 to -0.006) | 0.83 | -1.20 | 30.1% | -9.4% (halted) |  |
| 1 Expansion breakout | 1h | 2025-26 | rule | 273 | 2.7 | 51% | +0.058 (-0.041 to +0.157) | 1.17 | +0.71 | 6.0% | +5.7% | 0.10 |
| 1 Expansion breakout | 1h | 2025-26 | stress costs | 273 | 2.7 | 51% | +0.043 (-0.054 to +0.141) | 1.12 | +0.54 | 7.0% | +4.6% |  |
| 1 Expansion breakout | 1h | 2025-26 | B3 without volatility | 559 | 5.4 | 49% | +0.014 (-0.053 to +0.081) | 1.04 | +0.26 | 5.9% | -2.3% |  |
| 1 Expansion breakout | 1h | 2025 only | rule | 137 | 2.7 | 47% | -0.059 (-0.192 to +0.074) | 0.84 | -0.76 | 6.0% | -4.4% |  |
| 1 Expansion breakout | 1h | 2025 only | stress costs | 137 | 2.7 | 45% | -0.076 (-0.207 to +0.054) | 0.80 | -1.00 | 7.0% | -4.8% |  |
| 1 Expansion breakout | 1h | 2025 only | B3 without volatility | 297 | 5.8 | 49% | -0.021 (-0.111 to +0.068) | 0.94 | -0.40 | 5.9% | -5.7% |  |
| 1 Expansion breakout | 3h | 2021-24 | rule | 269 | 1.5 | 45% | -0.031 (-0.102 to +0.041) | 0.87 | -0.44 | 8.3% | -4.2% | 0.51 |
| 1 Expansion breakout | 3h | 2021-24 | stress costs | 269 | 1.5 | 42% | -0.053 (-0.122 to +0.017) | 0.78 | -0.78 | 10.1% | -5.6% |  |
| 1 Expansion breakout | 3h | 2021-24 | B3 without volatility | 795 | 4.4 | 48% | -0.010 (-0.053 to +0.033) | 0.95 | -0.26 | 10.6% | -5.1% |  |
| 1 Expansion breakout | 3h | 2025-26 | rule | 169 | 1.6 | 52% | +0.076 (-0.008 to +0.159) | 1.43 | +1.21 | 1.6% | +6.5% | 0.02 |
| 1 Expansion breakout | 3h | 2025-26 | stress costs | 169 | 1.6 | 51% | +0.067 (-0.016 to +0.150) | 1.38 | +1.08 | 1.7% | +5.7% |  |
| 1 Expansion breakout | 3h | 2025-26 | B3 without volatility | 482 | 4.7 | 52% | +0.012 (-0.033 to +0.056) | 1.06 | +0.34 | 5.1% | +2.6% |  |
| 1 Expansion breakout | 3h | 2025 only | rule | 78 | 1.5 | 50% | +0.007 (-0.080 to +0.094) | 1.04 | +0.13 | 1.1% | +0.3% |  |
| 1 Expansion breakout | 3h | 2025 only | stress costs | 78 | 1.5 | 49% | -0.004 (-0.090 to +0.082) | 0.98 | -0.07 | 1.2% | -0.2% |  |
| 1 Expansion breakout | 3h | 2025 only | B3 without volatility | 244 | 4.7 | 52% | -0.016 (-0.078 to +0.046) | 0.92 | -0.48 | 5.1% | -1.9% |  |
| 2 Trend | daily | 2021-24 | rule | 96 | 0.5 | 30% | -0.031 (-0.169 to +0.107) | 0.86 | -0.19 | 2.7% | -1.5% |  |
| 2 Trend | daily | 2021-24 | with estimated swap | 96 | 0.5 | 22% | -0.222 (-0.318 to -0.125) | 0.26 | -1.54 | 10.1% | -7.6% |  |
| 2 Trend | daily | 2021-24 | stress costs | 96 | 0.5 | 29% | -0.036 (-0.173 to +0.101) | 0.84 | -0.23 | 2.8% | -1.8% |  |
| 2 Trend | daily | 2025-26 | rule | 60 | 0.6 | 33% | +0.163 (-0.118 to +0.445) | 2.01 | +0.93 | 2.7% | +4.9% |  |
| 2 Trend | daily | 2025-26 | with estimated swap | 60 | 0.6 | 33% | +0.079 (-0.134 to +0.292) | 1.46 | +0.43 | 3.2% | +2.3% |  |
| 2 Trend | daily | 2025-26 | stress costs | 60 | 0.6 | 33% | +0.161 (-0.120 to +0.442) | 1.99 | +0.92 | 2.7% | +4.9% |  |
| 2 Trend | daily | 2025 only | rule | 37 | 0.7 | 32% | +0.265 (-0.179 to +0.710) | 2.82 | +1.21 | 2.7% | +4.9% |  |
| 2 Trend | daily | 2025 only | with estimated swap | 37 | 0.7 | 32% | +0.140 (-0.183 to +0.463) | 1.87 | +0.41 | 3.2% | +2.6% |  |
| 2 Trend | daily | 2025 only | stress costs | 37 | 0.7 | 32% | +0.262 (-0.181 to +0.705) | 2.78 | +1.19 | 2.7% | +4.9% |  |
| 2F Trend, filtered | daily | 2021-24 | rule | 98 | 0.5 | 41% | -0.061 (-0.148 to +0.026) | 0.69 | -0.53 | 3.8% | -3.0% |  |
| 2F Trend, filtered | daily | 2021-24 | with estimated swap | 98 | 0.5 | 31% | -0.182 (-0.273 to -0.090) | 0.33 | -1.68 | 8.5% | -6.9% |  |
| 2F Trend, filtered | daily | 2021-24 | stress costs | 98 | 0.5 | 40% | -0.066 (-0.152 to +0.021) | 0.67 | -0.58 | 4.0% | -3.2% |  |
| 2F Trend, filtered | daily | 2025-26 | rule | 56 | 0.5 | 43% | +0.134 (-0.041 to +0.308) | 2.13 | +1.46 | 1.2% | +3.8% |  |
| 2F Trend, filtered | daily | 2025-26 | with estimated swap | 56 | 0.5 | 43% | +0.088 (-0.071 to +0.247) | 1.68 | +0.94 | 1.3% | +2.5% |  |
| 2F Trend, filtered | daily | 2025-26 | stress costs | 56 | 0.5 | 43% | +0.131 (-0.042 to +0.305) | 2.10 | +1.43 | 1.2% | +3.7% |  |
| 2F Trend, filtered | daily | 2025 only | rule | 29 | 0.6 | 45% | +0.211 (-0.070 to +0.491) | 2.77 | +2.25 | 1.2% | +3.1% |  |
| 2F Trend, filtered | daily | 2025 only | with estimated swap | 29 | 0.6 | 45% | +0.135 (-0.108 to +0.378) | 1.99 | +1.41 | 1.3% | +2.0% |  |
| 2F Trend, filtered | daily | 2025 only | stress costs | 29 | 0.6 | 45% | +0.207 (-0.073 to +0.487) | 2.72 | +2.21 | 1.2% | +3.0% |  |
| 3 Contraction breakout | 1h | 2021-24 | rule | 378 | 2.1 | 39% | -0.084 (-0.183 to +0.015) | 0.81 | -0.87 | 18.9% | -9.0% (halted) | 0.77 |
| 3 Contraction breakout | 1h | 2021-24 | stress costs | 378 | 2.1 | 39% | -0.127 (-0.222 to -0.032) | 0.72 | -1.36 | 24.4% | -9.1% (halted) |  |
| 3 Contraction breakout | 1h | 2021-24 | B3 without volatility | 2006 | 11.1 | 42% | -0.076 (-0.113 to -0.038) | 0.81 | -1.98 | 57.2% | -9.3% (halted) |  |
| 3 Contraction breakout | 1h | 2025-26 | rule | 223 | 2.2 | 48% | +0.034 (-0.087 to +0.156) | 1.09 | +0.36 | 4.9% | +5.2% | 0.23 |
| 3 Contraction breakout | 1h | 2025-26 | stress costs | 223 | 2.2 | 47% | +0.016 (-0.103 to +0.135) | 1.04 | +0.17 | 5.4% | +3.1% |  |
| 3 Contraction breakout | 1h | 2025-26 | B3 without volatility | 1121 | 10.9 | 48% | +0.010 (-0.038 to +0.059) | 1.03 | +0.27 | 10.2% | -2.9% |  |
| 3 Contraction breakout | 1h | 2025 only | rule | 139 | 2.7 | 45% | +0.025 (-0.141 to +0.191) | 1.07 | +0.29 | 4.9% | +2.6% |  |
| 3 Contraction breakout | 1h | 2025 only | stress costs | 139 | 2.7 | 45% | +0.003 (-0.159 to +0.165) | 1.01 | +0.04 | 5.4% | +1.1% |  |
| 3 Contraction breakout | 1h | 2025 only | B3 without volatility | 563 | 10.9 | 47% | -0.009 (-0.076 to +0.059) | 0.98 | -0.22 | 10.2% | -3.6% |  |
| 3 Contraction breakout | 3h | 2021-24 | rule | 402 | 2.2 | 43% | -0.035 (-0.103 to +0.033) | 0.87 | -0.55 | 13.8% | -8.1% (halted) | 0.67 |
| 3 Contraction breakout | 3h | 2021-24 | stress costs | 402 | 2.2 | 40% | -0.060 (-0.127 to +0.006) | 0.78 | -0.97 | 17.0% | -8.3% (halted) |  |
| 3 Contraction breakout | 3h | 2021-24 | B3 without volatility | 1624 | 9.0 | 44% | -0.049 (-0.076 to -0.021) | 0.79 | -1.86 | 34.8% | -10.1% (halted) |  |
| 3 Contraction breakout | 3h | 2025-26 | rule | 210 | 2.0 | 53% | -0.007 (-0.073 to +0.058) | 0.96 | -0.15 | 4.1% | -0.8% | 0.54 |
| 3 Contraction breakout | 3h | 2025-26 | stress costs | 210 | 2.0 | 52% | -0.018 (-0.082 to +0.047) | 0.91 | -0.35 | 4.5% | -1.8% |  |
| 3 Contraction breakout | 3h | 2025-26 | B3 without volatility | 883 | 8.6 | 48% | +0.002 (-0.029 to +0.033) | 1.01 | +0.08 | 6.7% | -0.1% |  |
| 3 Contraction breakout | 3h | 2025 only | rule | 132 | 2.6 | 52% | -0.011 (-0.091 to +0.068) | 0.94 | -0.26 | 3.8% | -0.5% |  |
| 3 Contraction breakout | 3h | 2025 only | stress costs | 132 | 2.6 | 52% | -0.024 (-0.102 to +0.054) | 0.88 | -0.54 | 4.0% | -1.3% |  |
| 3 Contraction breakout | 3h | 2025 only | B3 without volatility | 437 | 8.5 | 49% | -0.002 (-0.044 to +0.040) | 0.99 | -0.09 | 4.1% | -1.2% |  |
| 4 Extreme-move fade | 1h | 2021-24 | rule | 456 | 2.5 | 44% | -0.019 (-0.112 to +0.074) | 0.95 | -0.22 | 12.5% | -6.3% | 0.10 |
| 4 Extreme-move fade | 1h | 2021-24 | stress costs | 456 | 2.5 | 41% | -0.067 (-0.155 to +0.021) | 0.83 | -0.83 | 15.9% | -10.1% (halted) |  |
| 4 Extreme-move fade | 1h | 2021-24 | B3 without volatility | 467 | 2.6 | 45% | -0.026 (-0.121 to +0.068) | 0.93 | -0.30 | 11.2% | -6.5% |  |
| 4 Extreme-move fade | 1h | 2025-26 | rule | 277 | 2.7 | 43% | -0.132 (-0.229 to -0.036) | 0.68 | -1.87 | 17.9% | -9.1% (halted) | 0.99 |
| 4 Extreme-move fade | 1h | 2025-26 | stress costs | 277 | 2.7 | 43% | -0.149 (-0.243 to -0.055) | 0.64 | -2.15 | 19.7% | -9.2% (halted) |  |
| 4 Extreme-move fade | 1h | 2025-26 | B3 without volatility | 312 | 3.0 | 51% | -0.034 (-0.127 to +0.060) | 0.91 | -0.49 | 12.9% | -1.7% |  |
| 4 Extreme-move fade | 1h | 2025 only | rule | 138 | 2.7 | 45% | -0.096 (-0.246 to +0.053) | 0.75 | -1.35 | 8.9% | -5.9% |  |
| 4 Extreme-move fade | 1h | 2025 only | stress costs | 138 | 2.7 | 44% | -0.120 (-0.264 to +0.025) | 0.69 | -1.72 | 9.7% | -6.6% |  |
| 4 Extreme-move fade | 1h | 2025 only | B3 without volatility | 167 | 3.2 | 55% | +0.010 (-0.121 to +0.142) | 1.03 | +0.17 | 6.2% | +1.1% |  |
| 4 Extreme-move fade | 3h | 2021-24 | rule | 140 | 0.8 | 49% | +0.003 (-0.104 to +0.109) | 1.01 | +0.03 | 2.9% | +0.6% | 0.19 |
| 4 Extreme-move fade | 3h | 2021-24 | stress costs | 140 | 0.8 | 46% | -0.026 (-0.130 to +0.077) | 0.89 | -0.27 | 3.5% | -1.4% |  |
| 4 Extreme-move fade | 3h | 2021-24 | B3 without volatility | 157 | 0.9 | 44% | -0.059 (-0.157 to +0.038) | 0.76 | -0.67 | 7.0% | -3.7% |  |
| 4 Extreme-move fade | 3h | 2025-26 | rule | 83 | 0.8 | 52% | -0.050 (-0.169 to +0.070) | 0.81 | -0.58 | 4.1% | -2.1% | 0.70 |
| 4 Extreme-move fade | 3h | 2025-26 | stress costs | 83 | 0.8 | 51% | -0.060 (-0.178 to +0.059) | 0.77 | -0.70 | 4.2% | -2.5% |  |
| 4 Extreme-move fade | 3h | 2025-26 | B3 without volatility | 118 | 1.1 | 48% | -0.030 (-0.126 to +0.066) | 0.87 | -0.42 | 3.2% | -1.0% |  |
| 4 Extreme-move fade | 3h | 2025 only | rule | 39 | 0.8 | 56% | +0.082 (-0.087 to +0.252) | 1.46 | +1.00 | 1.3% | +1.6% |  |
| 4 Extreme-move fade | 3h | 2025 only | stress costs | 39 | 0.8 | 56% | +0.068 (-0.100 to +0.236) | 1.37 | +0.84 | 1.4% | +1.3% |  |
| 4 Extreme-move fade | 3h | 2025 only | B3 without volatility | 62 | 1.2 | 50% | +0.036 (-0.085 to +0.157) | 1.20 | +0.58 | 1.3% | +1.3% |  |

## Appendix B: half-year blocks

| idea | timeframe | value | sample | trades | expectancy_r | low | high | win_rate |
|---|---|---|---|---|---|---|---|---|
| idea1 | 1h | 2021-H2 | 2021-24 | 51 | -0.075 | -0.338 | +0.187 | 41% |
| idea1 | 1h | 2022-H1 | 2021-24 | 68 | -0.163 | -0.356 | +0.031 | 41% |
| idea1 | 1h | 2022-H2 | 2021-24 | 66 | -0.012 | -0.236 | +0.212 | 42% |
| idea1 | 1h | 2023-H1 | 2021-24 | 71 | -0.115 | -0.323 | +0.094 | 45% |
| idea1 | 1h | 2023-H2 | 2021-24 | 67 | -0.003 | -0.259 | +0.252 | 43% |
| idea1 | 1h | 2024-H1 | 2021-24 | 79 | -0.121 | -0.310 | +0.069 | 41% |
| idea1 | 1h | 2024-H2 | 2021-24 | 80 | +0.005 | -0.178 | +0.189 | 48% |
| idea1 | 1h | 2025-H1 | 2025-26 | 72 | -0.074 | -0.251 | +0.103 | 50% |
| idea1 | 1h | 2025-H2 | 2025-26 | 65 | -0.042 | -0.247 | +0.163 | 43% |
| idea1 | 1h | 2026-H1 | 2025-26 | 68 | +0.254 | +0.055 | +0.453 | 63% |
| idea1 | 1h | 2026-H2 | 2025-26 | 68 | +0.097 | -0.080 | +0.275 | 49% |
| idea3 | 1h | 2021-H2 | 2021-24 | 38 | -0.136 | -0.351 | +0.080 | 37% |
| idea3 | 1h | 2022-H1 | 2021-24 | 59 | -0.018 | -0.253 | +0.217 | 46% |
| idea3 | 1h | 2022-H2 | 2021-24 | 62 | -0.151 | -0.408 | +0.107 | 29% |
| idea3 | 1h | 2023-H1 | 2021-24 | 48 | -0.163 | -0.534 | +0.208 | 38% |
| idea3 | 1h | 2023-H2 | 2021-24 | 38 | -0.044 | -0.323 | +0.234 | 45% |
| idea3 | 1h | 2024-H1 | 2021-24 | 82 | -0.110 | -0.338 | +0.118 | 39% |
| idea3 | 1h | 2024-H2 | 2021-24 | 51 | +0.045 | -0.196 | +0.286 | 41% |
| idea3 | 1h | 2025-H1 | 2025-26 | 63 | -0.010 | -0.237 | +0.217 | 43% |
| idea3 | 1h | 2025-H2 | 2025-26 | 76 | +0.054 | -0.195 | +0.303 | 47% |
| idea3 | 1h | 2026-H1 | 2025-26 | 56 | +0.224 | +0.028 | +0.421 | 57% |
| idea3 | 1h | 2026-H2 | 2025-26 | 28 | -0.301 | -0.525 | -0.077 | 39% |
| idea4 | 1h | 2021-H2 | 2021-24 | 53 | -0.341 | -0.554 | -0.128 | 26% |
| idea4 | 1h | 2022-H1 | 2021-24 | 65 | -0.093 | -0.261 | +0.074 | 43% |
| idea4 | 1h | 2022-H2 | 2021-24 | 62 | +0.112 | -0.119 | +0.343 | 47% |
| idea4 | 1h | 2023-H1 | 2021-24 | 70 | +0.061 | -0.208 | +0.331 | 46% |
| idea4 | 1h | 2023-H2 | 2021-24 | 60 | +0.039 | -0.211 | +0.290 | 42% |
| idea4 | 1h | 2024-H1 | 2021-24 | 74 | +0.062 | -0.182 | +0.307 | 53% |
| idea4 | 1h | 2024-H2 | 2021-24 | 72 | -0.038 | -0.321 | +0.245 | 47% |
| idea4 | 1h | 2025-H1 | 2025-26 | 70 | -0.145 | -0.311 | +0.022 | 41% |
| idea4 | 1h | 2025-H2 | 2025-26 | 68 | -0.046 | -0.299 | +0.206 | 49% |
| idea4 | 1h | 2026-H1 | 2025-26 | 63 | -0.275 | -0.492 | -0.057 | 35% |
| idea4 | 1h | 2026-H2 | 2025-26 | 76 | -0.079 | -0.215 | +0.056 | 46% |
| idea1 | 3h | 2021-H2 | 2021-24 | 33 | -0.054 | -0.287 | +0.178 | 42% |
| idea1 | 3h | 2022-H1 | 2021-24 | 35 | -0.108 | -0.324 | +0.108 | 40% |
| idea1 | 3h | 2022-H2 | 2021-24 | 39 | -0.067 | -0.205 | +0.072 | 41% |
| idea1 | 3h | 2023-H1 | 2021-24 | 44 | -0.080 | -0.294 | +0.133 | 48% |
| idea1 | 3h | 2023-H2 | 2021-24 | 38 | -0.019 | -0.172 | +0.134 | 42% |
| idea1 | 3h | 2024-H1 | 2021-24 | 41 | +0.100 | -0.082 | +0.282 | 51% |
| idea1 | 3h | 2024-H2 | 2021-24 | 39 | +0.003 | -0.169 | +0.174 | 51% |
| idea1 | 3h | 2025-H1 | 2025-26 | 46 | -0.016 | -0.128 | +0.096 | 50% |
| idea1 | 3h | 2025-H2 | 2025-26 | 32 | +0.040 | -0.101 | +0.182 | 50% |
| idea1 | 3h | 2026-H1 | 2025-26 | 42 | +0.218 | +0.035 | +0.402 | 64% |
| idea1 | 3h | 2026-H2 | 2025-26 | 49 | +0.062 | -0.113 | +0.238 | 45% |
| idea3 | 3h | 2021-H2 | 2021-24 | 37 | -0.056 | -0.329 | +0.216 | 38% |
| idea3 | 3h | 2022-H1 | 2021-24 | 64 | -0.162 | -0.304 | -0.020 | 36% |
| idea3 | 3h | 2022-H2 | 2021-24 | 56 | +0.087 | -0.143 | +0.317 | 45% |
| idea3 | 3h | 2023-H1 | 2021-24 | 54 | +0.002 | -0.208 | +0.212 | 43% |
| idea3 | 3h | 2023-H2 | 2021-24 | 48 | -0.091 | -0.316 | +0.134 | 42% |
| idea3 | 3h | 2024-H1 | 2021-24 | 94 | -0.059 | -0.180 | +0.061 | 44% |
| idea3 | 3h | 2024-H2 | 2021-24 | 49 | +0.067 | -0.080 | +0.215 | 51% |
| idea3 | 3h | 2025-H1 | 2025-26 | 66 | +0.019 | -0.070 | +0.108 | 56% |
| idea3 | 3h | 2025-H2 | 2025-26 | 66 | -0.042 | -0.175 | +0.091 | 48% |
| idea3 | 3h | 2026-H1 | 2025-26 | 49 | +0.023 | -0.124 | +0.170 | 59% |
| idea3 | 3h | 2026-H2 | 2025-26 | 29 | -0.041 | -0.253 | +0.170 | 45% |
| idea4 | 3h | 2021-H2 | 2021-24 | 17 | +0.018 | -0.231 | +0.268 | 59% |
| idea4 | 3h | 2022-H1 | 2021-24 | 21 | +0.132 | -0.217 | +0.481 | 57% |
| idea4 | 3h | 2022-H2 | 2021-24 | 23 | -0.020 | -0.200 | +0.160 | 48% |
| idea4 | 3h | 2023-H1 | 2021-24 | 23 | +0.144 | -0.114 | +0.402 | 57% |
| idea4 | 3h | 2023-H2 | 2021-24 | 12 | -0.379 | -0.727 | -0.032 | 17% |
| idea4 | 3h | 2024-H1 | 2021-24 | 26 | +0.052 | -0.244 | +0.349 | 54% |
| idea4 | 3h | 2024-H2 | 2021-24 | 18 | -0.133 | -0.322 | +0.055 | 33% |
| idea4 | 3h | 2025-H1 | 2025-26 | 15 | +0.133 | -0.116 | +0.383 | 53% |
| idea4 | 3h | 2025-H2 | 2025-26 | 24 | +0.050 | -0.179 | +0.280 | 58% |
| idea4 | 3h | 2026-H1 | 2025-26 | 22 | -0.300 | -0.517 | -0.083 | 36% |
| idea4 | 3h | 2026-H2 | 2025-26 | 22 | -0.033 | -0.260 | +0.193 | 59% |
| idea2 | daily | 2021-H2 | 2021-24 | 15 | -0.326 | -0.535 | -0.117 | 13% |
| idea2 | daily | 2022-H1 | 2021-24 | 13 | +0.074 | -0.358 | +0.507 | 31% |
| idea2 | daily | 2022-H2 | 2021-24 | 13 | +0.080 | -0.207 | +0.366 | 38% |
| idea2 | daily | 2023-H1 | 2021-24 | 7 | +0.223 |  |  | 57% |
| idea2 | daily | 2023-H2 | 2021-24 | 13 | -0.119 | -0.392 | +0.154 | 23% |
| idea2 | daily | 2024-H1 | 2021-24 | 25 | -0.007 | -0.372 | +0.359 | 28% |
| idea2 | daily | 2024-H2 | 2021-24 | 10 | +0.006 | -0.472 | +0.483 | 40% |
| idea2 | daily | 2025-H1 | 2025-26 | 20 | +0.195 | -0.369 | +0.759 | 25% |
| idea2 | daily | 2025-H2 | 2025-26 | 17 | +0.349 | -0.381 | +1.078 | 41% |
| idea2 | daily | 2026-H1 | 2025-26 | 9 | -0.031 |  |  | 44% |
| idea2 | daily | 2026-H2 | 2025-26 | 14 | +0.019 | -0.259 | +0.296 | 29% |
| idea2f | daily | 2021-H2 | 2021-24 | 15 | -0.298 | -0.518 | -0.078 | 20% |
| idea2f | daily | 2022-H1 | 2021-24 | 10 | -0.086 | -0.367 | +0.195 | 40% |
| idea2f | daily | 2022-H2 | 2021-24 | 11 | +0.045 | -0.254 | +0.344 | 45% |
| idea2f | daily | 2023-H1 | 2021-24 | 10 | +0.060 | -0.140 | +0.261 | 60% |
| idea2f | daily | 2023-H2 | 2021-24 | 16 | -0.151 | -0.380 | +0.078 | 31% |
| idea2f | daily | 2024-H1 | 2021-24 | 20 | +0.074 | -0.087 | +0.234 | 50% |
| idea2f | daily | 2024-H2 | 2021-24 | 16 | -0.048 | -0.250 | +0.155 | 44% |
| idea2f | daily | 2025-H1 | 2025-26 | 12 | +0.286 | -0.134 | +0.706 | 42% |
| idea2f | daily | 2025-H2 | 2025-26 | 17 | +0.157 | -0.201 | +0.516 | 47% |
| idea2f | daily | 2026-H1 | 2025-26 | 7 | +0.076 |  |  | 43% |
| idea2f | daily | 2026-H2 | 2025-26 | 20 | +0.043 | -0.207 | +0.292 | 40% |

## Appendix C: holding gold (benchmark)

| sample | sharpe | max_drawdown |
|---|---|---|
| train | 0.16 | 0.12 |
| validation | 1.33 | 0.06 |
| test | 0.73 | 0.12 |
| 2021-24 | 0.83 | 0.12 |
| 2025-26 | 0.73 | 0.12 |
| 2025 only | 2.66 | 0.04 |

## Files and how to rerun

*[code hidden]*

`[hidden]` holds `[hidden]` (every trade), `[hidden]`, `[hidden]`, `[hidden]`, `[hidden]`, `[hidden]`, `[hidden]`. Code is in `[hidden]`, tests in `[hidden]`.
