# Volatility-aware risk management (XAUUSD)

Run on 30 December 2026 on history only. No orders, no changes to entry rules, no tuning after results.

## Answer first

**The volatility forecast did not improve risk management beyond what risking a little less, steadily, achieves.**

- Against **fixed 0.5% risk**, the volatility rules usually gave smaller swings and smaller drawdowns. That is because they **risk less**.
- Against a **steady risk of the same average size**, they were no better: of 45 pre-written tests, **none showed an improvement**; 14 showed the volatility rule was significantly *worse* (more volatile or bigger bad days); the rest were inconclusive.
- **Wider stops** did cut stop-outs compared with fixed stops. Widening only in volatile times was **not better than always widening** by the same average.
- Using the volatility values on the **wrong dates** worked about as well as the right ones. The timing added nothing measurable.

**Practical choice:** keep the fixed percentage and ATR stop. To lower risk, lower the percentage. The overlay stays in the code, switched off by default.

None of the five entry sets makes money reliably, so smaller losses here are **not** evidence of profit.

![Volatility against a steady control](volatility_risk/volatility_vs_steady.png)

## Why it did not help

The existing stop is 2 x ATR, and ATR **already grows when gold is volatile**. A wider stop means a smaller position for the same money at risk. So the baseline was already volatility-adjusted. After that, trades in high-volatility conditions were **not measurably more dangerous** per dollar risked than others:

| Entries | v | Trades | Avg R | Spread of R | Stopped | Worst R |
|---|---|---|---|---|---|---|
| Idea 1 breakout | below 0.8 | 26 | +0.101 | 0.89 | 27% | -1.00 |
| Idea 1 breakout | 0.8 to 1.2 | 279 | -0.093 | 0.87 | 32% | -1.00 |
| Idea 1 breakout | above 1.2 | 410 | +0.016 | 0.93 | 28% | -1.00 |
| Idea 3 breakout | below 0.8 | 353 | -0.041 | 0.91 | 30% | -1.00 |
| Idea 3 breakout | 0.8 to 1.2 | 170 | -0.065 | 1.04 | 41% | -1.00 |
| Idea 3 breakout | above 1.2 | 13 | +0.026 | 1.19 | 46% | -1.00 |
| Idea 4 fade | below 0.8 | 65 | -0.083 | 1.09 | 28% | -1.00 |
| Idea 4 fade | 0.8 to 1.2 | 290 | -0.022 | 0.86 | 27% | -1.00 |
| Idea 4 fade | above 1.2 | 338 | -0.098 | 0.92 | 36% | -1.00 |
| Idea 2 trend | below 0.8 | 10 | -0.035 | 0.89 | 0% | -1.09 |
| Idea 2 trend | 0.8 to 1.2 | 83 | -0.052 | 0.71 | 0% | -1.48 |
| Idea 2 trend | above 1.2 | 41 | -0.117 | 0.55 | 0% | -0.89 |
| Random entries | below 0.8 | 268 | -0.046 | 0.97 | 25% | -1.00 |
| Random entries | 0.8 to 1.2 | 705 | -0.087 | 0.81 | 29% | -1.00 |
| Random entries | above 1.2 | 395 | -0.023 | 0.80 | 21% | -1.00 |

("R" is the result as a multiple of the planned loss.) Cutting size for some trades and not others, when they are equally risky, adds unevenness instead of removing it.

## What was compared

| Policy | Risk per trade | Stop |
|---|---|---|
| 1 Fixed | 0.5% of equity | ATR stop |
| 2 Volatility size | 0.5% x (1 / v), between 0.125% and 0.5% | ATR stop |
| 3 Volatility stop | 0.5% | ATR stop x v, between 1x and 2x |
| 4 Combined | as 2 | as 3 |

**v** = forecast volatility compared with its recent normal (1 = normal, 2 = twice). A wider stop always comes with a smaller position, so planned loss never exceeds 0.5%.

**Entry sets (identical across policies):** Ideas 1, 3, 4 (1-hour) and Idea 2 (daily) from the last study, plus random entries with no view. Idea 3 enters after quiet spells, so v was rarely high (13 trades above 1.2): it says little here.

**Steady control:** the same average risk (and for stops, the same average width) on every trade. It is the fair yardstick. It uses whole-period averages, so it is a yardstick and not a tradable rule.

The rules were written first: [protocol](volatility_risk_protocol.md), with file fingerprints.

## Primary tests: volatility rule minus steady control

Each cell: **2021-24 difference (corrected p) / 2025-26 difference**. For volatility and bad-day loss, **positive is worse**. For Sharpe, positive is better. "Bad-day loss" is the average of the worst 5% of days. Block bootstrap: 20-day blocks, 5,000 draws, Holm correction across 45.

| Entries | Policy | Volatility (pts) | Bad-day loss (pts) | Sharpe |
|---|---|---|---|---|
| Idea 1 breakout | vol size | +0.154 (p 1.00) / +0.188 | +0.114 (p 0.02) / +0.053 | -0.20 (p 1.00) / +0.40 |
| Idea 1 breakout | vol stop | +0.205 (p 0.29) / +0.296 | +0.004 (p 0.30) / -0.010 | -0.29 (p 0.58) / +0.37 |
| Idea 1 breakout | combined | +0.486 (p 0.02) / +0.669 | +0.117 (p 0.02) / +0.072 | -0.48 (p 0.29) / +0.51 |
| Idea 3 breakout | vol size | -0.016 (p 1.00) / +0.034 | -0.003 (p 1.00) / +0.007 | -0.02 (p 1.00) / +0.06 |
| Idea 3 breakout | vol stop | -0.019 (p 1.00) / +0.050 | -0.006 (p 1.00) / +0.001 | +0.02 (p 1.00) / +0.03 |
| Idea 3 breakout | combined | -0.013 (p 1.00) / +0.093 | -0.006 (p 1.00) / +0.009 | +0.01 (p 1.00) / +0.07 |
| Idea 4 fade | vol size | +0.237 (p 1.00) / +0.193 | +0.085 (p 0.02) / +0.049 | +0.13 (p 1.00) / +0.11 |
| Idea 4 fade | vol stop | +0.260 (p 0.97) / +0.230 | +0.008 (p 1.00) / +0.007 | +0.16 (p 1.00) / +0.13 |
| Idea 4 fade | combined | +0.645 (p 0.10) / +0.555 | +0.097 (p 0.02) / +0.079 | +0.29 (p 1.00) / +0.16 |
| Idea 2 trend | vol size | +0.113 (p 0.02) / +0.017 | +0.020 (p 0.02) / -0.003 | +0.06 (p 1.00) / +0.02 |
| Idea 2 trend | vol stop | +0.146 (p 0.02) / +0.064 | +0.025 (p 0.02) / +0.004 | +0.07 (p 1.00) / +0.02 |
| Idea 2 trend | combined | +0.256 (p 0.02) / +0.162 | +0.045 (p 0.02) / +0.019 | +0.12 (p 1.00) / +0.03 |
| Random entries | vol size | +0.217 (p 1.00) / +0.029 | +0.058 (p 0.02) / +0.058 | -0.12 (p 1.00) / -0.14 |
| Random entries | vol stop | +0.309 (p 0.07) / +0.171 | -0.000 (p 1.00) / +0.000 | -0.11 (p 1.00) / -0.06 |
| Random entries | combined | +0.683 (p 0.02) / +0.397 | +0.058 (p 0.02) / +0.058 | -0.13 (p 1.00) / -0.06 |

**Reading it honestly**

- The bad-day result is partly built in. The steady control's largest risk (about 0.44%) is below the volatility rule's ceiling (0.5%), and the worst days are full-size days. I chose this yardstick before running; it is right for average exposure, but it is not equal at the ceiling. Compared with fixed 0.5% (same ceiling), bad days are smaller, but a lower constant percentage does that too.
- Idea 1 in 2025-26 looks good for Sharpe (about +0.4 to +0.5). In 2021-24 the sign was opposite, so it does not count.

## Stop-outs

"Premature" means stopped out on a trade that would have been profitable if held to its time exit.

| Entries | Compared with | Trades | Measure | Vol stop | Other | Difference (95% range) |
|---|---|---|---|---|---|---|
| Idea 1 breakout | always-wider | all trades | stopped | 18.6% | 16.2% | +2.3 (+0.2 to +4.4) |
| Idea 1 breakout | always-wider | all trades | premature | 1.8% | 1.2% | +0.6 (-0.1 to +1.2) |
| Idea 1 breakout | always-wider | volatility above usual | stopped | 15.4% | 15.4% | +0.0 (-2.0 to +2.0) |
| Idea 1 breakout | always-wider | volatility above usual | premature | 1.2% | 1.0% | +0.2 (-0.4 to +0.8) |
| Idea 1 breakout | fixed | all trades | stopped | 18.6% | 29.4% | -10.9 (-13.1 to -8.6) |
| Idea 1 breakout | fixed | all trades | premature | 1.8% | 4.1% | -2.3 (-3.4 to -1.3) |
| Idea 1 breakout | fixed | volatility above usual | stopped | 15.4% | 29.1% | -13.7 (-16.3 to -11.1) |
| Idea 1 breakout | fixed | volatility above usual | premature | 1.2% | 4.2% | -2.9 (-4.3 to -1.6) |
| Idea 3 breakout | always-wider | all trades | stopped | 33.2% | 33.8% | -0.6 (-1.4 to +0.3) |
| Idea 3 breakout | always-wider | all trades | premature | 3.0% | 3.0% | no difference |
| Idea 3 breakout | always-wider | volatility above usual | stopped | 32.4% | 43.2% | -10.8 (-21.1 to -0.5) |
| Idea 3 breakout | always-wider | volatility above usual | premature | 2.7% | 2.7% | no difference |
| Idea 3 breakout | fixed | all trades | stopped | 33.2% | 34.0% | -0.7 (-1.5 to -0.0) |
| Idea 3 breakout | fixed | all trades | premature | 3.0% | 3.0% | no difference |
| Idea 3 breakout | fixed | volatility above usual | stopped | 32.4% | 43.2% | -10.8 (-21.1 to -0.5) |
| Idea 3 breakout | fixed | volatility above usual | premature | 2.7% | 2.7% | no difference |
| Idea 4 fade | always-wider | all trades | stopped | 22.5% | 21.7% | +0.8 (-1.3 to +3.0) |
| Idea 4 fade | always-wider | all trades | premature | 2.3% | 2.0% | +0.3 (-0.5 to +1.1) |
| Idea 4 fade | always-wider | volatility above usual | stopped | 19.5% | 22.2% | -2.7 (-5.2 to -0.2) |
| Idea 4 fade | always-wider | volatility above usual | premature | 1.9% | 2.1% | -0.2 (-1.1 to +0.7) |
| Idea 4 fade | fixed | all trades | stopped | 22.5% | 31.0% | -8.5 (-10.6 to -6.4) |
| Idea 4 fade | fixed | all trades | premature | 2.3% | 3.8% | -1.6 (-2.5 to -0.7) |
| Idea 4 fade | fixed | volatility above usual | stopped | 19.5% | 32.0% | -12.6 (-15.5 to -9.6) |
| Idea 4 fade | fixed | volatility above usual | premature | 1.9% | 4.2% | -2.3 (-3.6 to -1.0) |
| Random entries | always-wider | all trades | stopped | 22.4% | 20.5% | +1.9 (+0.8 to +3.0) |
| Random entries | always-wider | all trades | premature | 2.0% | 1.3% | +0.7 (+0.2 to +1.2) |
| Random entries | always-wider | volatility above usual | stopped | 18.9% | 20.5% | -1.6 (-2.8 to -0.4) |
| Random entries | always-wider | volatility above usual | premature | 0.9% | 0.9% | +0.0 (-0.4 to +0.4) |
| Random entries | fixed | all trades | stopped | 22.4% | 25.5% | -3.1 (-4.1 to -2.2) |
| Random entries | fixed | all trades | premature | 2.0% | 2.2% | -0.2 (-0.5 to +0.0) |
| Random entries | fixed | volatility above usual | stopped | 18.9% | 25.2% | -6.3 (-8.1 to -4.5) |
| Random entries | fixed | volatility above usual | premature | 0.9% | 1.3% | -0.4 (-0.9 to +0.1) |

- Compared with **fixed** stops, volatility-wide stops were hit less often (up to 11 points less across all trades, 14 among volatile ones) and often had fewer premature exits.
- Compared with **always wider** stops, overall stop-outs were equal or higher. Only among the volatile trades themselves were there sometimes fewer.
- Fewer stop-outs did not give reliably better returns (see the tables below).
- The trend idea's daily stops are almost never hit, so it cannot show anything here.

## Same volatility values, wrong dates

The v series was slid to other dates 300 times (2021-24). p is the share of those that did at least as well as the real dates. Small would mean the timing matters.

| Entries | Policy | Measure | Actual | Typical with wrong dates | p |
|---|---|---|---|---|---|
| Idea 1 breakout | vol size | volatility | 0.0404 | 0.0403 | 0.5249 |
| Idea 1 breakout | vol size | es95 | 0.0053 | 0.0051 | 0.9934 |
| Idea 1 breakout | vol size | sharpe | -1.1569 | -0.9124 | 0.9203 |
| Idea 1 breakout | vol stop | volatility | 0.0432 | 0.0428 | 0.6445 |
| Idea 1 breakout | vol stop | es95 | 0.0053 | 0.0053 | 0.6611 |
| Idea 1 breakout | vol stop | sharpe | -0.9339 | -0.8345 | 0.7409 |
| Idea 1 breakout | combined | volatility | 0.0363 | 0.0364 | 0.4817 |
| Idea 1 breakout | combined | es95 | 0.0052 | 0.005 | 0.9468 |
| Idea 1 breakout | combined | sharpe | -1.1242 | -0.8142 | 0.8671 |
| Idea 3 breakout | vol size | volatility | 0.0462 | 0.0465 | 0.1296 |
| Idea 3 breakout | vol size | es95 | 0.0063 | 0.0063 | 0.0532 |
| Idea 3 breakout | vol size | sharpe | -1.1108 | -1.0852 | 0.7409 |
| Idea 3 breakout | vol stop | volatility | 0.0463 | 0.0466 | 0.1063 |
| Idea 3 breakout | vol stop | es95 | 0.0063 | 0.0063 | 0.1429 |
| Idea 3 breakout | vol stop | sharpe | -1.1181 | -1.0975 | 0.7542 |
| Idea 3 breakout | combined | volatility | 0.0458 | 0.0464 | 0.093 |
| Idea 3 breakout | combined | es95 | 0.0062 | 0.0063 | 0.0764 |
| Idea 3 breakout | combined | sharpe | -1.1289 | -1.0883 | 0.7542 |
| Idea 4 fade | vol size | volatility | 0.044 | 0.0432 | 0.7807 |
| Idea 4 fade | vol size | es95 | 0.0054 | 0.0054 | 0.6113 |
| Idea 4 fade | vol size | sharpe | -0.1529 | -0.2637 | 0.1993 |
| Idea 4 fade | vol stop | volatility | 0.0461 | 0.0454 | 0.7342 |
| Idea 4 fade | vol stop | es95 | 0.0057 | 0.0056 | 0.9203 |
| Idea 4 fade | vol stop | sharpe | -0.372 | -0.322 | 0.6312 |
| Idea 4 fade | combined | volatility | 0.041 | 0.0402 | 0.7409 |
| Idea 4 fade | combined | es95 | 0.0054 | 0.0054 | 0.7143 |
| Idea 4 fade | combined | sharpe | -0.2486 | -0.2985 | 0.4286 |
| Idea 2 trend | vol size | volatility | 0.0182 | 0.0172 | 0.9834 |
| Idea 2 trend | vol size | es95 | 0.0029 | 0.0027 | 1.0 |
| Idea 2 trend | vol size | sharpe | -1.4934 | -1.5314 | 0.2326 |
| Idea 2 trend | vol stop | volatility | 0.0182 | 0.0172 | 0.9834 |
| Idea 2 trend | vol stop | es95 | 0.0029 | 0.0027 | 0.9834 |
| Idea 2 trend | vol stop | sharpe | -1.4936 | -1.5463 | 0.196 |
| Idea 2 trend | combined | volatility | 0.0178 | 0.0161 | 0.9834 |
| Idea 2 trend | combined | es95 | 0.0029 | 0.0026 | 1.0 |
| Idea 2 trend | combined | sharpe | -1.444 | -1.51 | 0.2292 |
| Random entries | vol size | volatility | 0.0632 | 0.0621 | 0.9302 |
| Random entries | vol size | es95 | 0.005 | 0.005 | 0.9701 |
| Random entries | vol size | sharpe | -1.1868 | -1.0499 | 0.8937 |
| Random entries | vol stop | volatility | 0.0643 | 0.0635 | 0.8472 |
| Random entries | vol stop | es95 | 0.005 | 0.005 | 0.6545 |
| Random entries | vol stop | sharpe | -1.2578 | -1.1005 | 0.9269 |
| Random entries | combined | volatility | 0.0609 | 0.0593 | 0.9402 |
| Random entries | combined | es95 | 0.005 | 0.005 | 0.9701 |
| Random entries | combined | sharpe | -1.2785 | -1.0703 | 0.9136 |

## Results for every policy

### 2021-24

| Entries | Policy | Trades | Avg risk | Return | Volatility | Sharpe | Sortino | Max drawdown | Return/drawdown | Bad day 95% | 99% | Worst day | Worst 20 days | Stopped | Premature | Worst trade |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Idea 1 breakout | fixed | 465 | 0.50% | -16.4% | 5.09% | -0.95 | -1.47 | 19.1% | -0.25 | 0.54% | 0.69% | -1.00% | -3.9% | 31% | 4.1% | -0.50% |
| Idea 1 breakout | vol size | 465 | 0.39% | -15.7% | 4.04% | -1.16 | -1.71 | 17.6% | -0.26 | 0.53% | 0.65% | -0.83% | -3.3% | 31% | 4.1% | -0.50% |
| Idea 1 breakout | vol size (steady control) | 465 | 0.38% | -12.7% | 3.89% | -0.95 | -1.47 | 14.9% | -0.25 | 0.41% | 0.53% | -0.76% | -3.0% | 31% | 4.1% | -0.38% |
| Idea 1 breakout | vol stop | 465 | 0.50% | -13.8% | 4.32% | -0.93 | -1.39 | 16.8% | -0.24 | 0.53% | 0.65% | -1.00% | -3.2% | 22% | 2.2% | -0.50% |
| Idea 1 breakout | vol stop (steady control) | 465 | 0.50% | -9.4% | 4.11% | -0.65 | -0.98 | 12.5% | -0.22 | 0.53% | 0.63% | -1.00% | -3.1% | 18% | 1.1% | -0.50% |
| Idea 1 breakout | combined | 465 | 0.39% | -13.8% | 3.63% | -1.12 | -1.61 | 15.5% | -0.26 | 0.52% | 0.62% | -0.83% | -3.0% | 22% | 2.2% | -0.50% |
| Idea 1 breakout | combined (steady control) | 465 | 0.38% | -7.2% | 3.14% | -0.65 | -0.98 | 9.6% | -0.21 | 0.40% | 0.48% | -0.76% | -2.4% | 18% | 1.1% | -0.38% |
| Idea 3 breakout | fixed | 332 | 0.50% | -17.1% | 4.69% | -1.09 | -1.59 | 20.1% | -0.25 | 0.64% | 0.98% | -1.00% | -4.0% | 38% | 3.0% | -0.50% |
| Idea 3 breakout | vol size | 332 | 0.49% | -17.1% | 4.62% | -1.11 | -1.62 | 20.1% | -0.25 | 0.63% | 0.94% | -1.00% | -4.0% | 38% | 3.0% | -0.50% |
| Idea 3 breakout | vol size (steady control) | 332 | 0.49% | -16.9% | 4.64% | -1.09 | -1.59 | 19.9% | -0.25 | 0.63% | 0.97% | -0.99% | -4.0% | 38% | 3.0% | -0.49% |
| Idea 3 breakout | vol stop | 332 | 0.50% | -17.3% | 4.63% | -1.12 | -1.62 | 20.2% | -0.25 | 0.63% | 0.96% | -1.00% | -4.0% | 37% | 3.0% | -0.50% |
| Idea 3 breakout | vol stop (steady control) | 332 | 0.50% | -17.6% | 4.65% | -1.14 | -1.64 | 20.5% | -0.26 | 0.64% | 0.98% | -1.00% | -4.1% | 38% | 3.0% | -0.50% |
| Idea 3 breakout | combined | 332 | 0.49% | -17.2% | 4.58% | -1.13 | -1.64 | 20.3% | -0.25 | 0.62% | 0.94% | -1.00% | -4.0% | 37% | 3.0% | -0.50% |
| Idea 3 breakout | combined (steady control) | 332 | 0.49% | -17.4% | 4.60% | -1.14 | -1.64 | 20.3% | -0.26 | 0.63% | 0.97% | -0.99% | -4.0% | 38% | 3.0% | -0.50% |
| Idea 4 fade | fixed | 440 | 0.50% | -5.6% | 5.24% | -0.28 | -0.46 | 11.2% | -0.14 | 0.58% | 0.84% | -1.00% | -3.6% | 30% | 3.9% | -0.50% |
| Idea 4 fade | vol size | 440 | 0.40% | -2.7% | 4.40% | -0.15 | -0.25 | 10.8% | -0.07 | 0.54% | 0.73% | -0.90% | -3.1% | 30% | 3.9% | -0.50% |
| Idea 4 fade | vol size (steady control) | 440 | 0.40% | -4.4% | 4.16% | -0.28 | -0.46 | 8.9% | -0.14 | 0.46% | 0.67% | -0.79% | -2.9% | 30% | 3.9% | -0.40% |
| Idea 4 fade | vol stop | 440 | 0.50% | -6.3% | 4.61% | -0.37 | -0.58 | 11.6% | -0.16 | 0.57% | 0.83% | -1.00% | -3.6% | 22% | 2.7% | -0.50% |
| Idea 4 fade | vol stop (steady control) | 440 | 0.50% | -8.3% | 4.35% | -0.53 | -0.80 | 10.3% | -0.23 | 0.56% | 0.78% | -1.00% | -3.4% | 21% | 2.7% | -0.50% |
| Idea 4 fade | combined | 440 | 0.40% | -3.9% | 4.10% | -0.25 | -0.40 | 11.0% | -0.10 | 0.54% | 0.72% | -0.90% | -3.1% | 22% | 2.7% | -0.50% |
| Idea 4 fade | combined (steady control) | 440 | 0.40% | -6.6% | 3.46% | -0.53 | -0.80 | 8.2% | -0.23 | 0.45% | 0.62% | -0.79% | -2.7% | 21% | 2.7% | -0.40% |
| Idea 2 trend | fixed | 96 | 0.50% | -10.0% | 1.88% | -1.55 | -1.99 | 10.1% | -0.29 | 0.30% | 0.46% | -0.71% | -1.8% | 3% | 0.0% | -0.75% |
| Idea 2 trend | vol size | 96 | 0.47% | -9.4% | 1.82% | -1.49 | -1.92 | 9.4% | -0.29 | 0.29% | 0.45% | -0.71% | -1.6% | 3% | 0.0% | -0.75% |
| Idea 2 trend | vol size (steady control) | 96 | 0.45% | -9.1% | 1.71% | -1.55 | -1.99 | 9.2% | -0.29 | 0.27% | 0.42% | -0.65% | -1.6% | 3% | 0.0% | -0.68% |
| Idea 2 trend | vol stop | 96 | 0.50% | -9.4% | 1.82% | -1.49 | -1.92 | 9.4% | -0.29 | 0.29% | 0.45% | -0.71% | -1.6% | 3% | 0.0% | -0.75% |
| Idea 2 trend | vol stop (steady control) | 96 | 0.50% | -9.0% | 1.68% | -1.57 | -2.01 | 9.1% | -0.29 | 0.27% | 0.41% | -0.63% | -1.6% | 2% | 0.0% | -0.66% |
| Idea 2 trend | combined | 96 | 0.47% | -8.9% | 1.78% | -1.44 | -1.86 | 8.9% | -0.29 | 0.29% | 0.45% | -0.71% | -1.6% | 3% | 0.0% | -0.75% |
| Idea 2 trend | combined (steady control) | 96 | 0.45% | -8.2% | 1.52% | -1.57 | -2.01 | 8.3% | -0.29 | 0.24% | 0.37% | -0.58% | -1.4% | 2% | 0.0% | -0.60% |
| Random entries | fixed | 903 | 0.50% | -23.8% | 6.90% | -1.07 | -1.65 | 26.9% | -0.27 | 0.50% | 0.50% | -0.50% | -5.2% | 27% | 2.3% | -0.50% |
| Random entries | vol size | 903 | 0.45% | -24.1% | 6.32% | -1.19 | -1.83 | 27.5% | -0.27 | 0.50% | 0.50% | -0.50% | -4.7% | 27% | 2.3% | -0.50% |
| Random entries | vol size (steady control) | 903 | 0.44% | -21.3% | 6.10% | -1.07 | -1.65 | 24.1% | -0.27 | 0.44% | 0.44% | -0.44% | -4.6% | 27% | 2.3% | -0.44% |
| Random entries | vol stop | 903 | 0.50% | -25.7% | 6.43% | -1.26 | -1.91 | 28.8% | -0.28 | 0.50% | 0.50% | -0.50% | -5.0% | 24% | 2.2% | -0.50% |
| Random entries | vol stop (steady control) | 903 | 0.50% | -22.8% | 6.12% | -1.15 | -1.72 | 25.0% | -0.28 | 0.50% | 0.50% | -0.50% | -5.0% | 22% | 1.2% | -0.50% |
| Random entries | combined | 903 | 0.45% | -24.9% | 6.09% | -1.28 | -1.95 | 28.4% | -0.27 | 0.50% | 0.50% | -0.50% | -4.8% | 24% | 2.2% | -0.50% |
| Random entries | combined (steady control) | 903 | 0.44% | -20.4% | 5.41% | -1.15 | -1.72 | 22.4% | -0.27 | 0.44% | 0.44% | -0.44% | -4.4% | 22% | 1.2% | -0.44% |

### 2025-26 (already seen by earlier studies)

| Entries | Policy | Trades | Avg risk | Return | Volatility | Sharpe | Sortino | Max drawdown | Return/drawdown | Bad day 95% | 99% | Worst day | Worst 20 days | Stopped | Premature | Worst trade |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Idea 1 breakout | fixed | 262 | 0.50% | 8.7% | 5.32% | +0.79 | +1.35 | 5.0% | +0.84 | 0.55% | 0.74% | -0.86% | -2.6% | 27% | 4.2% | -0.50% |
| Idea 1 breakout | vol size | 262 | 0.37% | 10.7% | 4.25% | +1.19 | +2.22 | 3.5% | +1.47 | 0.47% | 0.50% | -0.51% | -2.0% | 27% | 4.2% | -0.50% |
| Idea 1 breakout | vol size (steady control) | 262 | 0.38% | 6.6% | 4.07% | +0.79 | +1.35 | 3.8% | +0.84 | 0.42% | 0.57% | -0.66% | -2.0% | 27% | 4.2% | -0.38% |
| Idea 1 breakout | vol stop | 262 | 0.50% | 13.3% | 4.43% | +1.40 | +2.53 | 3.2% | +1.98 | 0.51% | 0.53% | -0.63% | -2.3% | 13% | 1.1% | -0.50% |
| Idea 1 breakout | vol stop (steady control) | 262 | 0.50% | 8.8% | 4.14% | +1.02 | +1.69 | 3.4% | +1.25 | 0.52% | 0.58% | -0.73% | -2.4% | 13% | 1.5% | -0.50% |
| Idea 1 breakout | combined | 262 | 0.37% | 12.6% | 3.83% | +1.54 | +2.92 | 2.6% | +2.35 | 0.47% | 0.50% | -0.50% | -1.8% | 13% | 1.1% | -0.50% |
| Idea 1 breakout | combined (steady control) | 262 | 0.38% | 6.7% | 3.16% | +1.02 | +1.69 | 2.6% | +1.25 | 0.39% | 0.44% | -0.56% | -1.8% | 13% | 1.5% | -0.38% |
| Idea 3 breakout | fixed | 204 | 0.50% | 5.6% | 4.77% | +0.59 | +0.98 | 4.2% | +0.65 | 0.65% | 0.96% | -1.00% | -2.9% | 27% | 2.9% | -0.50% |
| Idea 3 breakout | vol size | 204 | 0.50% | 6.2% | 4.75% | +0.64 | +1.08 | 4.2% | +0.71 | 0.65% | 0.96% | -1.00% | -2.9% | 27% | 2.9% | -0.50% |
| Idea 3 breakout | vol size (steady control) | 204 | 0.49% | 5.6% | 4.71% | +0.59 | +0.98 | 4.1% | +0.65 | 0.64% | 0.95% | -0.99% | -2.9% | 27% | 2.9% | -0.49% |
| Idea 3 breakout | vol stop | 204 | 0.50% | 5.9% | 4.75% | +0.61 | +1.02 | 4.2% | +0.68 | 0.65% | 0.96% | -1.00% | -2.9% | 27% | 2.9% | -0.50% |
| Idea 3 breakout | vol stop (steady control) | 204 | 0.50% | 5.5% | 4.70% | +0.58 | +0.96 | 3.8% | +0.70 | 0.65% | 0.95% | -1.00% | -2.6% | 27% | 2.9% | -0.50% |
| Idea 3 breakout | combined | 204 | 0.50% | 6.3% | 4.74% | +0.65 | +1.09 | 4.2% | +0.72 | 0.65% | 0.96% | -1.00% | -2.9% | 27% | 2.9% | -0.50% |
| Idea 3 breakout | combined (steady control) | 204 | 0.49% | 5.4% | 4.65% | +0.58 | +0.96 | 3.8% | +0.70 | 0.64% | 0.94% | -0.99% | -2.6% | 27% | 2.9% | -0.49% |
| Idea 4 fade | fixed | 266 | 0.50% | -17.9% | 4.76% | -2.00 | -2.51 | 18.8% | -0.49 | 0.73% | 1.00% | -1.00% | -3.4% | 32% | 3.8% | -0.50% |
| Idea 4 fade | vol size | 266 | 0.40% | -14.3% | 3.97% | -1.89 | -2.41 | 15.2% | -0.48 | 0.63% | 0.94% | -1.00% | -2.8% | 32% | 3.8% | -0.50% |
| Idea 4 fade | vol size (steady control) | 266 | 0.40% | -14.4% | 3.78% | -2.00 | -2.51 | 15.2% | -0.48 | 0.58% | 0.79% | -0.79% | -2.7% | 32% | 3.8% | -0.40% |
| Idea 4 fade | vol stop | 266 | 0.50% | -15.2% | 4.22% | -1.89 | -2.35 | 16.0% | -0.48 | 0.68% | 1.00% | -1.00% | -3.0% | 23% | 1.5% | -0.50% |
| Idea 4 fade | vol stop (steady control) | 266 | 0.50% | -15.4% | 4.00% | -2.02 | -2.43 | 16.1% | -0.49 | 0.67% | 1.00% | -1.00% | -3.0% | 23% | 0.8% | -0.50% |
| Idea 4 fade | combined | 266 | 0.40% | -13.3% | 3.73% | -1.86 | -2.35 | 14.1% | -0.48 | 0.61% | 0.94% | -1.00% | -2.8% | 23% | 1.5% | -0.50% |
| Idea 4 fade | combined (steady control) | 266 | 0.40% | -12.4% | 3.17% | -2.02 | -2.43 | 13.0% | -0.48 | 0.54% | 0.79% | -0.79% | -2.4% | 23% | 0.8% | -0.40% |
| Idea 2 trend | fixed | 60 | 0.50% | 2.2% | 2.39% | +0.45 | +0.64 | 3.2% | +0.33 | 0.36% | 0.66% | -0.94% | -2.0% | 0% | 0.0% | -0.48% |
| Idea 2 trend | vol size | 60 | 0.43% | 2.1% | 2.19% | +0.48 | +0.68 | 3.0% | +0.35 | 0.33% | 0.60% | -0.94% | -1.9% | 0% | 0.0% | -0.48% |
| Idea 2 trend | vol size (steady control) | 60 | 0.45% | 2.0% | 2.17% | +0.45 | +0.64 | 2.9% | +0.33 | 0.33% | 0.60% | -0.85% | -1.8% | 0% | 0.0% | -0.44% |
| Idea 2 trend | vol stop | 60 | 0.50% | 2.1% | 2.19% | +0.48 | +0.68 | 3.0% | +0.35 | 0.33% | 0.60% | -0.94% | -1.9% | 0% | 0.0% | -0.48% |
| Idea 2 trend | vol stop (steady control) | 60 | 0.50% | 1.9% | 2.13% | +0.45 | +0.64 | 2.8% | +0.33 | 0.32% | 0.59% | -0.84% | -1.8% | 0% | 0.0% | -0.43% |
| Idea 2 trend | combined | 60 | 0.43% | 2.1% | 2.09% | +0.49 | +0.70 | 2.8% | +0.36 | 0.31% | 0.57% | -0.94% | -1.8% | 0% | 0.0% | -0.48% |
| Idea 2 trend | combined (steady control) | 60 | 0.45% | 1.8% | 1.93% | +0.45 | +0.64 | 2.6% | +0.33 | 0.29% | 0.53% | -0.76% | -1.6% | 0% | 0.0% | -0.39% |
| Random entries | fixed | 515 | 0.50% | -13.6% | 6.22% | -1.12 | -1.68 | 14.9% | -0.46 | 0.50% | 0.50% | -0.50% | -5.1% | 23% | 1.9% | -0.50% |
| Random entries | vol size | 515 | 0.43% | -13.6% | 5.53% | -1.26 | -1.88 | 14.9% | -0.46 | 0.50% | 0.50% | -0.50% | -4.4% | 23% | 1.9% | -0.50% |
| Random entries | vol size (steady control) | 515 | 0.44% | -12.1% | 5.50% | -1.12 | -1.68 | 13.3% | -0.46 | 0.44% | 0.44% | -0.44% | -4.5% | 23% | 1.9% | -0.44% |
| Random entries | vol stop | 515 | 0.50% | -15.1% | 5.67% | -1.39 | -2.02 | 16.4% | -0.47 | 0.50% | 0.50% | -0.50% | -4.6% | 19% | 1.6% | -0.50% |
| Random entries | vol stop (steady control) | 515 | 0.50% | -14.1% | 5.50% | -1.33 | -1.91 | 15.2% | -0.47 | 0.50% | 0.50% | -0.50% | -4.4% | 18% | 1.4% | -0.50% |
| Random entries | combined | 515 | 0.43% | -14.1% | 5.26% | -1.38 | -2.04 | 15.3% | -0.47 | 0.50% | 0.50% | -0.50% | -4.0% | 19% | 1.6% | -0.50% |
| Random entries | combined (steady control) | 515 | 0.44% | -12.6% | 4.86% | -1.33 | -1.91 | 13.5% | -0.47 | 0.44% | 0.44% | -0.44% | -3.9% | 18% | 1.4% | -0.44% |

### Whole period

| Entries | Policy | Trades | Avg risk | Return | Volatility | Sharpe | Sortino | Max drawdown | Return/drawdown | Bad day 95% | 99% | Worst day | Worst 20 days | Stopped | Premature | Worst trade |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Idea 1 breakout | fixed | 727 | 0.50% | -9.1% | 5.18% | -0.30 | -0.48 | 21.0% | -0.08 | 0.54% | 0.71% | -1.00% | -3.9% | 29% | 4.1% | -0.50% |
| Idea 1 breakout | vol size | 727 | 0.38% | -6.7% | 4.13% | -0.28 | -0.44 | 18.7% | -0.07 | 0.51% | 0.60% | -0.83% | -3.3% | 29% | 4.1% | -0.50% |
| Idea 1 breakout | vol size (steady control) | 727 | 0.38% | -6.9% | 3.96% | -0.30 | -0.48 | 16.4% | -0.08 | 0.41% | 0.54% | -0.76% | -3.0% | 29% | 4.1% | -0.38% |
| Idea 1 breakout | vol stop | 727 | 0.50% | -2.3% | 4.37% | -0.07 | -0.12 | 16.8% | -0.02 | 0.52% | 0.61% | -1.00% | -3.2% | 19% | 1.8% | -0.50% |
| Idea 1 breakout | vol stop (steady control) | 727 | 0.50% | -1.4% | 4.13% | -0.04 | -0.06 | 12.5% | -0.02 | 0.52% | 0.61% | -1.00% | -3.1% | 16% | 1.2% | -0.50% |
| Idea 1 breakout | combined | 727 | 0.38% | -3.0% | 3.71% | -0.12 | -0.20 | 15.8% | -0.03 | 0.50% | 0.58% | -0.83% | -3.0% | 19% | 1.8% | -0.50% |
| Idea 1 breakout | combined (steady control) | 727 | 0.38% | -1.0% | 3.15% | -0.04 | -0.06 | 9.6% | -0.02 | 0.40% | 0.47% | -0.76% | -2.4% | 16% | 1.2% | -0.38% |
| Idea 3 breakout | fixed | 536 | 0.50% | -12.4% | 4.72% | -0.47 | -0.72 | 20.1% | -0.12 | 0.64% | 0.97% | -1.00% | -4.0% | 34% | 3.0% | -0.50% |
| Idea 3 breakout | vol size | 536 | 0.49% | -12.0% | 4.67% | -0.46 | -0.71 | 20.1% | -0.11 | 0.64% | 0.95% | -1.00% | -4.0% | 34% | 3.0% | -0.50% |
| Idea 3 breakout | vol size (steady control) | 536 | 0.49% | -12.3% | 4.67% | -0.47 | -0.72 | 19.9% | -0.12 | 0.63% | 0.96% | -0.99% | -4.0% | 34% | 3.0% | -0.49% |
| Idea 3 breakout | vol stop | 536 | 0.50% | -12.4% | 4.68% | -0.48 | -0.73 | 20.2% | -0.12 | 0.64% | 0.96% | -1.00% | -4.0% | 33% | 3.0% | -0.50% |
| Idea 3 breakout | vol stop (steady control) | 536 | 0.50% | -13.1% | 4.68% | -0.51 | -0.77 | 20.5% | -0.12 | 0.64% | 0.97% | -1.00% | -4.1% | 34% | 3.0% | -0.50% |
| Idea 3 breakout | combined | 536 | 0.49% | -12.1% | 4.65% | -0.47 | -0.71 | 20.3% | -0.11 | 0.63% | 0.95% | -1.00% | -4.0% | 33% | 3.0% | -0.50% |
| Idea 3 breakout | combined (steady control) | 536 | 0.49% | -12.9% | 4.62% | -0.51 | -0.77 | 20.3% | -0.12 | 0.63% | 0.96% | -0.99% | -4.0% | 34% | 3.0% | -0.50% |
| Idea 4 fade | fixed | 706 | 0.50% | -22.5% | 5.08% | -0.87 | -1.27 | 22.5% | -0.20 | 0.63% | 0.99% | -1.00% | -3.6% | 31% | 3.8% | -0.50% |
| Idea 4 fade | vol size | 706 | 0.40% | -16.7% | 4.25% | -0.74 | -1.12 | 16.7% | -0.19 | 0.58% | 0.84% | -1.00% | -3.1% | 31% | 3.8% | -0.50% |
| Idea 4 fade | vol size (steady control) | 706 | 0.40% | -18.2% | 4.03% | -0.87 | -1.27 | 18.2% | -0.19 | 0.50% | 0.79% | -0.79% | -2.9% | 31% | 3.8% | -0.40% |
| Idea 4 fade | vol stop | 706 | 0.50% | -20.6% | 4.48% | -0.89 | -1.28 | 20.6% | -0.19 | 0.61% | 0.96% | -1.00% | -3.6% | 23% | 2.3% | -0.50% |
| Idea 4 fade | vol stop (steady control) | 706 | 0.50% | -22.4% | 4.23% | -1.04 | -1.44 | 22.4% | -0.20 | 0.60% | 0.94% | -1.00% | -3.4% | 22% | 2.0% | -0.50% |
| Idea 4 fade | combined | 706 | 0.40% | -16.7% | 3.97% | -0.80 | -1.18 | 16.8% | -0.19 | 0.57% | 0.83% | -1.00% | -3.1% | 23% | 2.3% | -0.50% |
| Idea 4 fade | combined (steady control) | 706 | 0.40% | -18.2% | 3.36% | -1.04 | -1.44 | 18.2% | -0.19 | 0.48% | 0.75% | -0.79% | -2.7% | 22% | 2.0% | -0.40% |
| Idea 2 trend | fixed | 156 | 0.50% | -8.0% | 2.09% | -0.70 | -0.94 | 10.6% | -0.14 | 0.32% | 0.54% | -0.94% | -2.0% | 2% | 0.0% | -0.75% |
| Idea 2 trend | vol size | 156 | 0.45% | -7.5% | 1.97% | -0.69 | -0.93 | 9.7% | -0.14 | 0.30% | 0.51% | -0.94% | -1.9% | 2% | 0.0% | -0.75% |
| Idea 2 trend | vol size (steady control) | 156 | 0.45% | -7.3% | 1.89% | -0.70 | -0.94 | 9.6% | -0.14 | 0.29% | 0.49% | -0.85% | -1.8% | 2% | 0.0% | -0.68% |
| Idea 2 trend | vol stop | 156 | 0.50% | -7.5% | 1.97% | -0.69 | -0.93 | 9.7% | -0.14 | 0.30% | 0.51% | -0.94% | -1.9% | 2% | 0.0% | -0.75% |
| Idea 2 trend | vol stop (steady control) | 156 | 0.50% | -7.3% | 1.86% | -0.71 | -0.95 | 9.5% | -0.14 | 0.29% | 0.48% | -0.84% | -1.8% | 1% | 0.0% | -0.66% |
| Idea 2 trend | combined | 156 | 0.45% | -7.0% | 1.90% | -0.67 | -0.90 | 9.1% | -0.14 | 0.30% | 0.49% | -0.94% | -1.8% | 2% | 0.0% | -0.75% |
| Idea 2 trend | combined (steady control) | 156 | 0.45% | -6.6% | 1.69% | -0.71 | -0.95 | 8.7% | -0.14 | 0.26% | 0.44% | -0.76% | -1.6% | 1% | 0.0% | -0.60% |
| Random entries | fixed | 1418 | 0.50% | -34.2% | 6.66% | -1.08 | -1.66 | 35.7% | -0.20 | 0.50% | 0.50% | -0.50% | -5.2% | 25% | 2.2% | -0.50% |
| Random entries | vol size | 1418 | 0.44% | -34.4% | 6.04% | -1.21 | -1.84 | 35.9% | -0.20 | 0.50% | 0.50% | -0.50% | -4.7% | 25% | 2.2% | -0.50% |
| Random entries | vol size (steady control) | 1418 | 0.44% | -30.9% | 5.89% | -1.08 | -1.66 | 32.2% | -0.20 | 0.44% | 0.44% | -0.44% | -4.6% | 25% | 2.2% | -0.44% |
| Random entries | vol stop | 1418 | 0.50% | -37.0% | 6.16% | -1.30 | -1.94 | 38.4% | -0.20 | 0.50% | 0.50% | -0.50% | -5.0% | 22% | 2.0% | -0.50% |
| Random entries | vol stop (steady control) | 1418 | 0.50% | -33.7% | 5.90% | -1.21 | -1.78 | 34.8% | -0.20 | 0.50% | 0.50% | -0.50% | -5.0% | 20% | 1.3% | -0.50% |
| Random entries | combined | 1418 | 0.44% | -35.4% | 5.80% | -1.31 | -1.98 | 36.9% | -0.20 | 0.50% | 0.50% | -0.50% | -4.8% | 22% | 2.0% | -0.50% |
| Random entries | combined (steady control) | 1418 | 0.44% | -30.4% | 5.22% | -1.21 | -1.78 | 31.4% | -0.20 | 0.44% | 0.44% | -0.44% | -4.4% | 20% | 1.3% | -0.44% |

## Drawdown outlook (block bootstrap, one year)

Days are resampled in 20-day blocks, keeping streaks together. No bell curve or independence is assumed. It assumes the future resembles this history.

| Entries | Policy | Typical 1-year drawdown | Bad year (95th) | Chance of 10% drawdown |
|---|---|---|---|---|
| Idea 1 breakout | fixed | 5.8% | 11.4% | 10% |
| Idea 1 breakout | vol size | 4.7% | 9.5% | 4% |
| Idea 1 breakout | vol stop | 4.4% | 9.2% | 3% |
| Idea 1 breakout | combined | 3.9% | 8.2% | 1% |
| Idea 3 breakout | fixed | 5.4% | 10.6% | 7% |
| Idea 3 breakout | vol size | 5.3% | 10.4% | 7% |
| Idea 3 breakout | vol stop | 5.4% | 10.5% | 7% |
| Idea 3 breakout | combined | 5.3% | 10.4% | 7% |
| Idea 4 fade | fixed | 7.7% | 13.7% | 26% |
| Idea 4 fade | vol size | 6.2% | 11.1% | 9% |
| Idea 4 fade | vol stop | 6.8% | 12.3% | 17% |
| Idea 4 fade | combined | 5.8% | 10.6% | 7% |
| Idea 2 trend | fixed | 2.9% | 5.6% | 0% |
| Idea 2 trend | vol size | 2.8% | 5.2% | 0% |
| Idea 2 trend | vol stop | 2.8% | 5.2% | 0% |
| Idea 2 trend | combined | 2.7% | 5.0% | 0% |
| Random entries | fixed | 10.3% | 17.5% | 53% |
| Random entries | vol size | 9.9% | 16.5% | 49% |
| Random entries | vol stop | 10.5% | 17.3% | 55% |
| Random entries | combined | 9.9% | 16.4% | 49% |

Lower figures than "fixed" mostly reflect less risk and, for some rows, the weak average result of these entries.

## Stress tests

### Sudden price gap against an open position

Loss as a share of equity; worst case across all five entry sets.

| Policy | Price gap | Typical loss | Worst loss |
|---|---|---|---|
| fixed | 1% | 1.2% | 2.7% |
| fixed | 3% | 3.4% | 8.0% |
| fixed | 5% | 5.7% | 13.3% |
| vol size | 1% | 1.1% | 2.7% |
| vol size | 3% | 3.3% | 8.0% |
| vol size | 5% | 5.5% | 13.3% |
| vol stop | 1% | 1.1% | 2.7% |
| vol stop | 3% | 3.3% | 8.0% |
| vol stop | 5% | 5.5% | 13.3% |
| combined | 1% | 1.1% | 2.7% |
| combined | 3% | 3.3% | 8.0% |
| combined | 5% | 5.5% | 13.3% |

**Important:** the worst case is the same for every policy. The largest positions occur in **calm** conditions with tight stops, and volatility scaling does not shrink those. A stop does not protect against a gap. The risk engine's notional limit, not this overlay, is the tool for that.

### Volatility suddenly multiplies (10,000 USD account)

| Volatility x | Lots opened before | Loss if already open (share of equity) | Lots if sized after | Stop after (USD) |
|---|---|---|---|---|
| 1 | 0.02 | 0.0048 | 0.02 | 23.6825 |
| 2 | 0.02 | 0.0049 | 0.01 | 47.365 |
| 3 | 0.02 | 0.005 | 0.0 | 71.0476 |
| 5 | 0.02 | 0.0052 | 0.0 | 118.4126 |

### Changed assumptions

How often a volatility rule beat its steady control (2021-24). "Base" is the main setup.

| Change | Lower volatility than control (of 15) | Smaller bad days (of 15) | Higher Sharpe (of 15) |
|---|---|---|---|
| size floor 0.5 | 3 | 3 | 8 |
| stop cap 1.5 | 3 | 4 | 7 |
| stop cap 3 | 3 | 3 | 8 |
| daily volatility measure | 0 | 1 | 10 |
| stress costs | 3 | 3 | 8 |
| stop fills 25% of bar worse | 3 | 3 | 8 |
| stop fills at far end of bar or worse | 3 | 1 | 7 |
| base | 3 | 3 | 8 |

Worse costs, worse stop fills, other limits and a daily volatility measure do not change the answer. 5-day and 60-day bootstrap blocks give the same picture (`[hidden]`).

### Can a small account place the trade?

Share of entries whose correct size is below the 0.01 lot minimum.

| Entries | Policy | 5,000 USD | 10,000 USD | 100,000 USD |
|---|---|---|---|---|
| Idea 1 breakout | fixed | 26% | 4% | 0% |
| Idea 1 breakout | vol size | 37% | 16% | 0% |
| Idea 1 breakout | vol stop | 36% | 14% | 0% |
| Idea 1 breakout | combined | 50% | 26% | 1% |
| Idea 3 breakout | fixed | 19% | 1% | 0% |
| Idea 3 breakout | vol size | 19% | 1% | 0% |
| Idea 3 breakout | vol stop | 19% | 1% | 0% |
| Idea 3 breakout | combined | 20% | 1% | 0% |
| Idea 4 fade | fixed | 18% | 2% | 0% |
| Idea 4 fade | vol size | 28% | 9% | 0% |
| Idea 4 fade | vol stop | 26% | 7% | 0% |
| Idea 4 fade | combined | 38% | 17% | 1% |
| Idea 2 trend | fixed | 100% | 99% | 1% |
| Idea 2 trend | vol size | 100% | 99% | 5% |
| Idea 2 trend | vol stop | 100% | 99% | 5% |
| Idea 2 trend | combined | 100% | 99% | 11% |
| Random entries | fixed | 25% | 4% | 0% |
| Random entries | vol size | 31% | 9% | 0% |
| Random entries | vol stop | 30% | 8% | 0% |
| Random entries | combined | 36% | 15% | 1% |

Volatility adjustment makes more trades unplaceable on small accounts. The main results ignore lot rounding.

## Trend idea without swap

The trend results above include an **estimated** swap (today's rate applied to the past). Without it:

| Policy | Period | Return | Sharpe | Volatility | Max drawdown | Volatility minus control (pts) | Bad-day minus control (pts) | Sharpe minus control |
|---|---|---|---|---|---|---|---|---|
| fixed | 2021-24 | -1.4% | -0.20 | 1.89% | 2.8% |  |  |  |
| fixed | 2025-26 | 4.8% | +0.97 | 2.40% | 2.7% |  |  |  |
| vol size | 2021-24 | -0.9% | -0.13 | 1.83% | 2.6% | +0.114 | +0.019 | +0.064 |
| vol size | 2025-26 | 4.6% | +1.01 | 2.20% | 2.5% | +0.018 | -0.004 | +0.036 |
| vol stop | 2021-24 | -0.9% | -0.14 | 1.83% | 2.6% | +0.147 | +0.024 | +0.077 |
| vol stop | 2025-26 | 4.6% | +1.01 | 2.20% | 2.5% | +0.065 | +0.003 | +0.035 |
| combined | 2021-24 | -0.6% | -0.09 | 1.78% | 2.6% | +0.257 | +0.043 | +0.126 |
| combined | 2025-26 | 4.4% | +1.02 | 2.10% | 2.4% | +0.163 | +0.017 | +0.046 |

The conclusion is the same: in 2021-24 the volatility rules were still more volatile than their steady controls. Intraday entry sets never hold overnight.

## Things found along the way

- **Overnight swap is not inside the planned loss.** The trend idea's worst trade lost 0.75% against a 0.5% plan. Before any multi-day strategy uses the risk engine, expected swap should be added to the planned loss.
- The baseline sizing already reacts to volatility through ATR. That is worth keeping.

## Limits

- Swap history is unavailable; see [swap_cost_model.md](swap_cost_model.md). The swap component was added after this study, and a rerun left all intraday results identical.
- One market, five and a half years, one broker's demo prices; spread and slippage are assumed (0.20 and 0.10 USD/oz, commission 0.11; stress 0.40 and 0.20).
- 2025-26 is not an unseen exam.
- Trend has only 156 trades.
- Other volatility forecasts or other scaling formulas could behave differently. Trying them on this same history would be a new, weaker test.
- Drawdown halts from the risk engine were left off, so that every policy sees the same trades.

## The reusable module

`[hidden]` (stop and risk from a volatility ratio), `[hidden]` (replays fixed entries on 1-minute bars), `[hidden]` (tail measures, block bootstrap). None of them knows about any strategy.

*[code hidden]*

## Rerun

*[code hidden]*
