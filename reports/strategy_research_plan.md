# XAUUSD strategy research plan

Written 30 December 2026, **before any of these four hypotheses was run**. No strategy result is in this document, nothing was optimised and no trade was placed. The only numbers computed for it are how often each entry rule triggers and what the assumed costs are (`[hidden]`, which looks at no outcomes).

Changing a rule after seeing its result creates a new hypothesis: it gets a new name, is counted as an extra test and cannot use the same data as proof.

## 1. Where we start

| Already known | Source | Consequence |
|---|---|---|
| Volatility is forecastable (test QLIKE 45-56% below a 20-day average) | Volatility research | Forecasts can be inputs |
| Return autocorrelation and momentum averages do not survive testing | Market behaviour research | Expect weak or no directional effects |
| Low volatility tends to be followed by low volatility | Market behaviour research | Argues against hypothesis 3 |
| 20-day trend strength looks like chance | Market behaviour research | Argues against better trend filtering |
| 29 algorithm tests on gold: none survived correction. Trend rules made money on 2023-26 without clearly beating holding gold; mean reversion lost or was flat | `REPORT.md` | This data has been searched |
| Further breakout and pullback rules were tried on the same years | Earlier gold/USDJPY study | Same |

**There is no untouched out-of-sample period in the historical data.** Results on 2021-2026 can reject an idea or make it worth watching. Only data arriving after the rules are frozen can confirm one.

## 2. Hypothesis comparison

| | H1 Expansion breakout | H2 Trend by regime | H3 Contraction breakout | H4 Extreme-move fade |
|---|---|---|---|---|
| Volatility claim | A forecast rise comes before larger, straighter moves | Trend behaviour differs by forecast regime | A quiet spell comes before expansion | None; volatility only scales and classifies |
| Direction claim | A 24-hour-range break after the rise continues | The 20-session direction continues | The first break of the quiet box continues | A very large hourly move reverses |
| Timeframe / holding | H1 / up to 8 h | Daily / days to weeks | H1 / up to 8 h | H1 / up to 4 h |
| Prior from research | Volatility part likely, direction doubtful | Doubtful | Volatility part probably false | Doubtful |
| Signals 2021-26 | 705 | 155 position changes | 640 | 746 |
| Per week (about) | 2.5 | 0.6 | 2.3 | 2.6 |
| Cost per trade (share of risk), 2023-24 | 0.05 R | small, plus swap | 0.06 R | 0.06 R |
| Smallest effect detectable, 2021-24 | 0.17 R | 0.36 standard deviations | 0.18 R | 0.17 R |
| Smallest effect detectable, 2025-26 | 0.22 R | 0.47 | 0.24 R | 0.21 R |
| Main danger | Buying after the move is over; news | Just the gold rally | Choosing "quiet" with hindsight | Fading real news |

**R** is the money lost if the stop fills as planned. "Smallest effect detectable" is the average result per trade that would be found 80% of the time at the corrected significance level, assuming a per-trade standard deviation of 1 R (to be checked). **Edges of 0.05-0.10 R, which would be realistic and worth having, will mostly go undetected. A "not supported" result will not prove there is nothing there.** Counts are before the end-of-day entry rule below, so actual trades will be somewhat fewer.

## 3. Definitions shared by all hypotheses

- **Decision time:** the close of an H1 bar (H2: the close of a session). Every input ends at or before it.
- **Entry:** open of the next 1-minute bar (H2: see below). One open position per hypothesis; signals while in a trade are ignored.
- **Volatility level L:** the Phase 3 EWMA (decay 0.7) of hourly realised variance divided by its usual value for that hour (previous 60 sessions). L = 1 means normal for the time of day.
- **Forecast σ:** square root of L times the usual variance for the coming hour.
- **Daily regime:** the 24-hour EWMA forecast made at the session open, ranked against the previous 250 sessions (at least 120): low (bottom third), normal, high (top third).
- **ATR:** Wilder, 14 closed H1 bars (H2: daily bars).
- **Session end (H1, H3, H4):** no new entry after 15:00 New York; any open trade closes at 16:45. No overnight or weekend risk, no swap.

## 4. Entry and exit rules

### H1. Volatility expansion breakout
1. **Armed** when L ≥ 1.25 × the average of the previous 24 values of L, on this bar or one of the 3 before it.
2. **Long** if the H1 close is above the highest high of the previous 24 H1 bars; **short** if below the lowest low.
3. **Stop:** 2 × ATR from entry. **Exit:** stop, 8 hours, or session end. No profit target.

### H2. Trend following by volatility regime
1. At each session close, **direction** = sign of (close − close 20 sessions earlier).
2. Hold that direction. Trade at the first 1-minute open at or after 19:00 New York, to avoid the reopening spread.
3. **Exit** when the sign changes. **Protective stop:** 3 × daily ATR; after a stop, wait for the next sign change.
4. **Filtered version (H2F):** flat whenever the daily regime is high; re-enter in the trend direction when it is not.

### H3. Volatility contraction breakout
1. **Quiet** when L has been in the bottom 20% of the previous 60 sessions of hourly values for 6 consecutive bars.
2. **Box** = high and low of those 6 bars, usable for the next 8 bars.
3. **Long** on the first H1 close above the box; **short** on the first close below it.
4. **Stop:** 2 × ATR. **Exit:** stop, 8 hours, or session end.

### H4. Regime-based mean reversion
1. z = the hour's log return ÷ σ forecast **before** that hour began.
2. **Short** if z ≥ 2.5; **long** if z ≤ −2.5. Returns across the daily break are excluded.
3. **Stop:** 1.5 × ATR. **Exit:** stop, 4 hours, or session end.

## 5. Testing methodology

### 5.1 Three separate questions per hypothesis
| Gate | Question | Measured how | Uses direction? |
|---|---|---|---|
| V: volatility | Does the condition change what happens to the **size** of moves? | Against other hours with the same hour of day and quarter | No |
| D: direction | Is the return, **signed by the rule**, above zero after the trigger? | Fixed-horizon return, no stops | Yes |
| T: tradability | Does the full rule make money after costs and beat the baselines? | Trade simulation on 1-minute bars | Yes |

A good V result with a failed D result is a volatility finding, useful for risk, and **not** a trading edge.

### 5.2 The eight primary tests (fixed now)
| # | Test |
|---|---|
| 1 | H1-V: after arming, how often is the 4-hour absolute move at least twice its usual size for that time of day, and is the move more efficient (net ÷ path) than usual? Primary measure: the first |
| 2 | H1-D: signed return 4 hours after an H1 signal |
| 3 | H2-D: next-session trend-signed return in low and normal regimes minus that in the high regime |
| 4 | H2-F: daily returns of H2F minus H2 at the same average risk |
| 5 | H3-V: after a quiet spell, how often is the next 8 hours' time-of-day-adjusted volatility in its trailing top 20% |
| 6 | H3-D: signed return 4 hours after an H3 signal |
| 7 | H4-D: signed return 2 hours after an H4 signal |
| 8 | H4-R: that return in the high regime minus the low regime |

All are two-sided, Holm-corrected across the eight at 5%. Everything else is exploratory and labelled so. Errors are clustered by week; where periods are compared, a 20-day block bootstrap is used.

### 5.3 Chronological periods
| Period | Dates | Role | Status |
|---|---|---|---|
| Training | Jul 2021 - Dec 2022 (signals start after warm-up) | Build and debug the code | Seen |
| Validation | 2023 - 2024 | Gate decisions, together with training | Seen |
| Test | 2025 - 30 Dec 2026 | Opened once per hypothesis, after code and rules are committed | Seen by earlier studies |
| **Forward** | After the freeze | **Confirmation** | Unseen |

A signal whose outcome window crosses a period boundary is dropped from both periods.

### 5.4 Walk-forward
No parameter is fitted, so there is nothing to re-optimise. Walk-forward means: every percentile, average and forecast uses trailing data only; results are reported for each consecutive 6-month block; and an effect must have the same sign in at least 60% of the blocks. If a fitted element is ever added, it is refitted on an expanding window before each block, and the block is then scored once.

### 5.5 Overlap
- **Trades:** one position per hypothesis, so trades do not overlap within a strategy. The four are tested separately; combining them would need the portfolio limits of the risk engine.
- **Event studies:** outcome windows overlap, so week-clustered errors are used, never a plain t-test.
- **Forecasts:** the 24-hour forecast is made at the session open and is not updated inside the session.
- **Returns:** Sharpe uses one value per day, including flat days, not one per trade.

### 5.6 Costs and fills
| Item | Base | Stress |
|---|---|---|
| Spread | 0.20 USD/oz | 0.40 |
| Commission | 11 USD per lot = 0.11 USD/oz | same |
| Slippage | 0.10 USD/oz per side | 0.20 |
| Total round trip | 0.51 USD/oz | 0.91 |
| Swap (H2 only) | long −1.89 USD/oz per night, triple Wednesday; short 0 | also run with none |

Candles are bid prices. Longs buy at bid + spread; shorts exit at bid + spread, and a short stop triggers when bid + spread reaches it. A bar that opens beyond a stop fills at the open. If one minute touches both a stop and an exit, the stop is assumed first.

### 5.7 Baselines
| Name | What it is | What it shows |
|---|---|---|
| B0 | No trading | Zero after costs |
| B1 | Holding gold at the same average risk | Whether it is only the rally |
| B2 | 1,000 random entry sets: same count, long/short mix, hour of day, year and exits | Whether timing matters. **Main benchmark** |
| B3 | The same price rule **without** the volatility condition (H1, H3: plain breakout; H4: fixed move size; H2: unfiltered) | What volatility adds |

### 5.8 Metrics
For each hypothesis, period, 6-month block, regime, and long/short: number of trades and trades per week; win rate; expectancy in R and USD/oz; profit factor; maximum drawdown and Sharpe ratio (daily, annualised with √252) at 0.5% risk per trade through the risk engine; each with and without 2026. Lot rounding is ignored in research and reported separately for real account sizes.

### 5.9 Sensitivity, not optimisation
One change at a time, all reported, none selected:

| Setting | Base | Also run |
|---|---|---|
| Expansion ratio (H1) | 1.25 | 1.15, 1.40 |
| Breakout look-back (H1) | 24 h | 12, 48 |
| Quiet percentile (H3) | 20% | 10%, 30% |
| Quiet length (H3) | 6 h | 4, 10 |
| Extreme threshold (H4) | 2.5 | 2.0, 3.0 |
| Trend look-back (H2) | 20 | 10, 60 |
| Stop multiple | as above | ×0.75, ×1.5 |
| Holding time | as above | ×0.5, ×2 |
| Entry delay | next minute | +5, +60 minutes |
| Costs | base | stress |

A conclusion that flips under these is reported as fragile. The best row never replaces the base rule.

### 5.10 Decision rules
| Verdict | Requires |
|---|---|
| **Not supported** | The primary D test fails on 2021-24 |
| **Volatility finding only** | V passes, D fails |
| **Worth watching** | D passes after correction; same sign in training and validation; beats B2 and B3; expectancy above zero at stress costs |
| **Survived the seen test** | Also: expectancy above zero and profit factor above 1 on 2025-26 |
| **Confirmed** | Also: frozen forward record of at least 200 trades and 12 months, with a one-sided 95% lower bound of expectancy above zero |

No verdict short of **Confirmed** may be described as profitable. At about 2.5 trades a week, 200 forward trades take about 18 months. Confirming a 0.10 R edge with 80% power would take roughly 600 trades, or four to five years.

## 6. Required data

| Data | Have it? | Needed for |
|---|---|---|
| M1 bid candles, Jul 2021 - Dec 2026 | Yes, validated | Everything |
| Volatility forecast methods (Phase 3) | Yes | L, σ, regimes. Recomputed over history with trailing data only |
| Contract specification and commission | Yes, one demo account | Costs |
| New bars after the freeze | Being collected by the forward logger | Confirmation |
| Bid/ask ticks or spread history | **No** (history unusable) | Real costs, especially around news and the daily break |
| Economic release calendar | **No** | Separating news moves (H1, H4) |
| Holiday calendar | **No** | Thin sessions |
| Swap history | **No** | H2 costs in earlier years |
| Second price source | **No** | Checking extreme bars, which H4 depends on |

## 7. Potential biases and how each is handled

| Bias | Risk here | Handling | What remains |
|---|---|---|---|
| Data snooping | This data has had dozens of earlier tests | Declare it; require forward confirmation | Cannot be removed from history |
| Researcher choice | These thresholds were chosen by someone who had seen the research results | Fixed now; sensitivity reported | Real |
| Look-ahead | Percentiles, boxes, forecasts | Trailing only; a test that changes future bars must not change past signals | Low |
| Forecast settings | EWMA decay was chosen on 2023-24 | Disclosed; H1-H4 do not tune it | Small optimism in validation |
| Single regime | Mostly a strong gold rally, extreme 2026 | B1, B2 with matched year, long/short split, without-2026 results | Large |
| Multiple testing | Four ideas, many cuts | Eight primary tests, Holm | Exploratory cuts stay unproven |
| Bid-only prices and spread | Flattering fills, short stops | Spread added by rule; stress costs | News spreads unknown |
| Intrabar order | Stop and exit in one minute | Stop first | Slightly conservative |
| Time zones and daylight saving | Session boundaries | UTC stored, New York rules, tested in the pipeline | Low |
| Missing and short bars | Holidays | Counted; signals need 90% of minutes | Unscheduled closures |
| Demo execution | Fills better than live | Slippage assumption | Unknown until measured |
| Low power | Small samples | Stated in section 2 | A true small edge may be rejected |

## 8. Proposed order of work
1. Build the simulator with tests: signals cannot see the future, fills and costs match hand-worked examples, random entries lose about the cost.
2. Commit rules and code (record the file hashes).
3. Run gates V and D on 2021-24, then gate T and the baselines. Report all four, including failures.
4. Open 2025-26 once.
5. Freeze anything "worth watching" or better and log its signals forward alongside the volatility forecasts. Still no live orders.

**Recommended priority:** H1 and H3 share code and answer the most useful volatility question, so build them first, then H4, then H2, which has the least statistical power.

## Addendum A: recorded before the first run (30 December 2026)

**Naming.** The four hypotheses are called Ideas 1-4 (H1-H4 above) so they are not confused with chart timeframes.

**Timeframes.** Ideas 1, 3 and 4 run on **1-hour bars (the approved rules)** and on **3-hour bars (a comparison)**, both built from 1-minute data, counted from 18:00 New York. Idea 2 is daily by design.
- Why 1 hour: the volatility research forecasts it well, it gives a few signals a week, and costs are about 6% of the risk.
- Why 3 hours: fewer, larger moves relative to cost, at the price of fewer signals. It divides the session evenly apart from a 2-hour last block.
- Sensible alternatives for later, not run now: 15 minutes (more signals, costs roughly double relative to risk), 4 hours, daily.
- On 3-hour bars every duration keeps its **clock** length, rounded up to whole bars (24 h = 8 bars, 4 h = 2, 6 h = 2, 8 h = 3). ATR is 14 bars of that timeframe, so stops are wider.
- The eight primary tests remain the 1-hour ones, Holm-corrected among themselves. The six 3-hour tests are reported with a correction across all fourteen.

**Implementation choices not settled above.**
1. The stop distance is measured from the bid at entry, so the planned loss is stop + spread + both slippages + commission, as in the risk engine. R uses that.
2. An entry needs a 1-minute bar within 5 minutes of the decision.
3. A quiet box is used up by its first break.
4. Idea 3 baseline B3 is a break of the previous 6 hours' range, without the quiet condition. Idea 4 baseline B3 is an hourly return 2.5 times its own trailing 60-session standard deviation, ignoring the forecast.
5. Gate horizons stop at 16:45. Size measures are compared with the same clock time over the previous 60 sessions.
6. Sharpe and drawdown are reported at 0.5% risk **without** the engine's halts (a halt would hide what a losing rule does). The result with halts is shown separately.
7. B2 draws random entries of the same year, hour and direction; they may overlap.
