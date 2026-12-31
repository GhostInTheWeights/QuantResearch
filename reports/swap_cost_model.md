# Overnight swap cost model (XAUUSD)

Added 30 December 2026. No entry, exit or stop rule changed. No parameters tuned. No orders placed.

## What it does

Swap is a **separate component** (`[hidden]`). The backtest first runs on prices, spread, slippage and commission; swap is then added to each finished trade and to the day it was charged.

- Separate **long** and **short** rates.
- A position pays at a rollover if it was opened before it and closed at or after it.
- Rollover at **17:00 New York** (21:00 UTC in US summer, 22:00 in winter).
- **Wednesday counts three times**, covering the weekend. No rollover on Saturday or Sunday.
- **Dated history** is read from `[hidden]`. A rate applies only to the dates on its row and is never stretched.
- A rate observed on another date is used **only when asked**, and is labelled estimated. Otherwise the night is counted as unknown and nothing is charged.

## What is actually known

| Item | Value | How sure |
|---|---|---|
| Long rate | -1888.8 points = -1.89 USD per ounce (-188.88 per lot) a night | Read from the demo account on 30 December 2026 |
| Short rate | 0 | Same |
| Triple day | Wednesday | Same |
| Rollover time | 17:00 New York | **Assumed**: unofficial summaries and the daily break in prices |
| Historical rates | **None** beyond 30 December 2026 itself | No archive found; MT5 does not provide one |
| Actually charged on this account | **Unknown** | None of its past positions was held overnight |

## Results with and without estimated swap

Only the daily trend idea holds overnight. Average result per trade in multiples of the planned loss (R):

| Rule | Period | Without swap | With estimated swap |
|---|---|---|---|
| Trend | 2021-24 | -0.031 | -0.222 |
| Trend | 2025-26 | +0.163 | +0.079 |
| Trend, filtered | 2021-24 | -0.061 | -0.182 |
| Trend, filtered | 2025-26 | +0.134 | +0.088 |

- "Without swap" is what historical data supports: the single dated row falls after the last trade's nights, so history charges nothing.
- The verdict is unchanged: neither version shows an edge. In 2021-24 the range without swap includes zero; with it, the range is below zero. In 2025-26 both ranges include zero.
- **Volatility risk study:** still 0 of 45 tests improved, 14 worse. The trend results without swap are in that report.
- **Intraday results:** identical to before.
- With the estimate, 8 trend trades (5 filtered) differ slightly from the earlier figures (at most 0.054R; 2021-24 average -0.222 against -0.220). The expected cause is that rollovers are now counted by calendar, including weekdays without price data.

## Limitations

- **The estimate may be far off.** Swap follows interest rates and broker pricing, which changed a great deal between 2021 and 2026. It could overstate or understate past costs, and no figure here says which.
- A **swap-free** account status would remove the charge. Whether it applies to this account is not known.
- Rates can change daily. A live account may differ from the demo.
- Holiday adjustments to rollover or to the triple day are not modelled.
- Only rates quoted in **points** are supported.
- **Planned loss at entry still excludes swap**, so a multi-day trade can lose more than the 0.5% plan (the worst trend trade lost 0.75%). Position sizing was not changed here.

## Building a real history

Run this on trading days, with the MT5 demo terminal open. It only reads, and never changes a date already recorded. Nothing runs it automatically.

*[code hidden]*

If the broker supplies a dated rate history or account statements, add rows to the CSV with `valid_from`, `valid_to`, both rates and the source.

## Tests and files

`[hidden]` covers overnight and intraday positions, the exact rollover moment, the triple day, weekends, daylight saving, long and short rates, dated versus estimated rates, unknown nights, and that a snapshot never overwrites. Settings are in `[hidden]`.
