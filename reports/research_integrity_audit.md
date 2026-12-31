# Research integrity audit (XAUUSD)

31 December 2026. No rule or parameter changed. No existing report, result table or forecast record rewritten. No orders placed. Nothing here says any strategy is profitable.

## Short answer

- **No lookahead found** in the signals: 574,549 values computed on cut-off history match those computed on all of it.
- **The arithmetic reproduces.** Both published studies were re-run in memory and every saved table came out the same. A separate re-check of trades from raw minute bars found no price, stop or profit errors.
- **The weak point is cost data, not code.** Historical spread, slippage and swap are mostly unknown. The demo's long swap rate was -1888.8 points on 30 December and -203.7 on 31 December.
- **A few small inconsistencies** exist (section 3). None was fixed, because fixing would change published results.

## Part 1: transaction costs

### Contract (read from the demo terminal, 31 December 2026)

Server Exness-MT5Trial8, **demo**, symbol `[hidden]`, account currency USD. You confirmed on 31 December 2026 that you plan to use a **Zero** account live. The figures below are still from the demo; a live Zero account has not been checked.

| Item | Used in research | Observed | Status |
|---|---|---|---|
| Contract size | 100 oz per lot | 100 | matches |
| Tick size / tick value | 0.001 / 0.10 USD | 0.001 / 0.10; a 1.00 USD move on 1 lot = 100 USD | matches |
| Lot minimum / maximum / step | 0.01 / 200 / 0.01 | same | matches |
| Commission | 11 USD per lot round turn | 4 demo positions: 0.11 per 0.01 lot, all charged on opening | matches. Third-party pages mostly say 5.50 per side; one says 3.50 |
| Margin | risk module assumes 1:200 | 177.63 USD for 1 lot at 3552.6, which is 1:2000; margin call 30%, stop out 0% | assumption is stricter than the demo |
| Leverage around news and breaks | not modelled | Exness reportedly caps gold at 1:100 to 1:1000 then | unverified (official page refused access) |
| Triple swap day | Wednesday | terminal says Wednesday | matches |
| Short swap | 0 | 0 on both days | current value only |
| Long swap | estimate -1888.8 points | **-203.7 points** | changed about ninefold in one day |

Backtest positions implied by 0.5% risk use a median of 0.7 times equity and at most 2.6 times, so margin would not have blocked them at the observed leverage. The backtest itself has no margin rule.

### Spread

| Source | Coverage | Result |
|---|---|---|
| Minute-bar spread column | full history | recorded as zero in most bars; unusable |
| Demo tick history | 59 days between 29 July and 30 December 2026 (none returned for October or November) | daily median typically 0.02 to 0.05 USD; worst daily 99th percentile 0.09; largest single 0.92 |
| Research assumption | all dates | 0.20, plus 0.10 slippage each side |

The assumption is wider than anything typical in the sample. That says nothing about 2021 to mid-2026, about news spikes on a live account, or about another account type. Daily figures: `[hidden]`.

### Slippage

No data. The demo has four positions, which cannot measure it. It stays an assumption.

### Swap

- **Are the past rates genuine?** No. Every non-zero swap figure in the earlier reports is an **estimate**: one rate read on 30 December 2026 applied to all years. Results "without swap" charge nothing. The dated history holds only 30 and 31 December 2026, neither of which covers a past trade.
- Calculation checked: points x 0.001 x nights per ounce, long and short separate, Wednesday counted three times, charged only if the position is open over the rollover.
- Rollover time of 17:00 New York is **assumed**. No position on this account has been held overnight.
- Whether this account is swap-free is **unknown**. Third-party pages say Exness accounts start swap-free and can lose that status.
- One review site mentions a separate overnight "administration fee" on gold of 250 USD per lot per night. It is unverified and not in the backtest.
- Today's reading was added as one new dated row in `[hidden]`. The estimate in `[hidden]` was left alone.

### Sensitivity: spread and slippage

Average result per trade in R (R = the planned loss). Same signals; commission 0.11 per ounce throughout. Spread / slippage per side, in USD.

| Idea | Bars | Period | 0.05/0.02 | 0.20/0.10 (base) | 0.40/0.20 | 1.00/0.50 |
|---|---|---|---|---|---|---|
| 1 Expansion | 1h | 2021-24 | -0.041 | -0.069 | -0.103 | -0.190 |
| 1 Expansion | 1h | 2025-26 | +0.070 | +0.058 | +0.043 | +0.002 |
| 1 Expansion | 3h | 2021-24 | -0.013 | -0.031 | -0.053 | -0.112 |
| 1 Expansion | 3h | 2025-26 | +0.082 | +0.076 | +0.067 | +0.042 |
| 3 Contraction | 1h | 2021-24 | -0.048 | -0.084 | -0.127 | -0.234 |
| 3 Contraction | 1h | 2025-26 | +0.049 | +0.034 | +0.016 | -0.035 |
| 3 Contraction | 3h | 2021-24 | -0.015 | -0.035 | -0.060 | -0.128 |
| 3 Contraction | 3h | 2025-26 | +0.001 | -0.007 | -0.018 | -0.046 |
| 4 Fade | 1h | 2021-24 | +0.022 | -0.019 | -0.067 | -0.186 |
| 4 Fade | 1h | 2025-26 | -0.118 | -0.132 | -0.149 | -0.196 |
| 4 Fade | 3h | 2021-24 | +0.026 | +0.003 | -0.026 | -0.103 |
| 4 Fade | 3h | 2025-26 | -0.042 | -0.050 | -0.060 | -0.088 |

The low-cost column is not a finding: no confidence test was run on it, and none of these rows was significant before.

### Sensitivity: swap (trend idea only; the others never hold overnight)

Hypothetical **constant** rates on the unchanged trade list. None is historical. Points per night, long / short.

| Scenario | Trend 2021-24 | Trend 2025-26 | Filtered 2021-24 | Filtered 2025-26 |
|---|---|---|---|---|
| none | -0.031 | +0.163 | -0.061 | +0.134 |
| -203.7 / 0 | -0.052 | +0.154 | -0.074 | +0.129 |
| -500 / 0 | -0.081 | +0.141 | -0.093 | +0.122 |
| -1000 / 0 | -0.132 | +0.119 | -0.125 | +0.110 |
| -1888.8 / 0 | -0.222 | +0.079 | -0.182 | +0.088 |
| -1888.8 / +500 | -0.186 | +0.088 | -0.156 | +0.094 |
| -500 / -500 | -0.117 | +0.132 | -0.118 | +0.116 |
| -2500 / -2500 (about the size of the unverified fee) | -0.459 | +0.007 | -0.350 | +0.044 |

The overnight result depends heavily on a number nobody has for the past.

## Part 2: research code

| Check | How | Result |
|---|---|---|
| Lookahead | Signals, ATR, volatility level and daily regime recomputed on history cut at four dates | 0 differences |
| Timestamps | Daily reopen time across 1,091 sessions | 18:00 New York in 1,089 (22:00 UTC summer, 23:00 winter), as expected |
| Entries | 3,362 intraday and 310 trend trades against raw bars | entry at the first minute open at or after the signal; none earlier |
| Stops | same | no earlier touch missed; gaps fill at the open |
| Costs | trade-by-trade arithmetic | spread once per round trip, slippage both sides, commission once: correct |
| Swap | trend trades | R values agree with price, cost and swap |
| Position sizing | 20,000 random cases against exact decimal arithmetic | same lots, never above the risk budget |
| Performance figures | 36 intraday rows recomputed from the trade list | agree |
| Reproducibility | both studies re-run, 19 tables compared | all the same |
| Tests | `[hidden]` | 135 passed |

Scripts: `[hidden]` (new). Raw output: `[hidden]`.

The independent performance recalculation covers the intraday rows. Trend and risk-study performance tables are covered by the re-run, which shows they reproduce, not that a second method agrees.

## 3. Inconsistencies and limitations found

| # | Finding | Effect |
|---|---|---|
| 1 | **Backtests risk exact fractions; they do not round lots.** At 0.5% risk, about 33% of saved trades could not be placed on 5,000 USD, 16% on 10,000, 0.1% on 100,000; rounding down also lowers the risk taken (median 79%, 87%, 98% of intended) | Small-account results would differ from the backtest |
| 2 | **Filtered trend uses day completeness.** A day with under 90% of its minutes gets regime "unknown", which is only known after the day. 20 filtered trades opened on such days | Minor lookahead in the filter. Size of effect not measured |
| 3 | **Short stops are triggered on the bid.** This equals a real stop placed one spread higher on the ask, only if the spread stays as assumed | Widening the ask by up to 1.00 USD moved intraday averages by at most 0.01R |
| 4 | **Stop fills at the stop price** unless the bar opens beyond it (2 intraday gap fills) | Optimistic in fast markets; the risk study's stressed fills address part of this |
| 5 | **Costs are constant.** No wider spread or higher margin around news or the daily break | Unmeasured |
| 6 | **Trend daily profit is booked at 19:00 New York marks**, the risk study's replay at session close | Small differences in daily risk figures between the two |
| 7 | **2 trend trades cross 1 January 2025.** Trade statistics count them by entry date, daily returns by day | Slight mixing of the two periods |
| 8 | Confidence ranges use 1.96; p-values use a t distribution | Negligible |
| 9 | Volatility gate compares with non-events from the whole quarter, and the random-entry baseline draws from the whole year | Fine for description and baselines; neither is a tradable signal |
| 10 | Account limits in `with_limits_return` are applied in entry order, not tick by tick | Approximation |
| 11 | Planned loss and sizing exclude swap | Multi-day trades can lose more than planned |
| 12 | **The "frozen before run" hashes are out of date** for code changed later by the swap work, and the project is not under version control | Re-running reproduces the tables, but the history of changes cannot be proven |
| 13 | `[hidden]` holds the 30 December swap; `[hidden]` will now report a difference | Expected |

## What this audit does not show

It does not show that the fills would happen on a live account, that the past costs were what was assumed, or that any idea has an edge. The earlier conclusion stands: no demonstrated edge.

## Sources

Read only as search summaries, not official confirmation: [CompareForexBrokers](https://www.compareforexbrokers.com/reviews/exness/), [FXRecap](https://fxrecap.com/top-broker/exness-review/zero-spread-account), [Exness commodities help page](https://get.exness.help/hc/en-us/articles/17854173039388-Commodities), [Exness higher margin page](https://get.exness.help/hc/en-us/articles/20618327917596-Higher-Margin-Requirements-HMR). Both Exness pages returned "403 Forbidden" when fetched directly.
