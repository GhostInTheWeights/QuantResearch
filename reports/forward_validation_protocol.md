# Forward validation protocol (volatility forecasts)

Written 31 December 2026, after logging began on 30 December. It documents the running system and changes no code, model or rule in it. **No trading. No strategy signals. No profit claim.**

## Scope

Only the question: do the frozen volatility forecasts hold up on data that did not exist when they were frozen? The four strategy ideas are not run forward here, and their rules are not changed.

## What is frozen

| Item | Value |
|---|---|
| Models | `[hidden]`, version `v1-5ff776dd`, trained on data to 30 December 2026 07:40 UTC |
| Forecasting code | hash `6db7cdcfeadf` over `[hidden]`, `[hidden]`, `[hidden]`, `[hidden]` |
| Horizons | 15 minutes, 1 hour, 4 hours, 24 hours |
| Roles per horizon | primary, challenger, benchmark (20-day average) |
| Data source | MT5 demo M1 bid candles, read only |

A change to any model or hashed file starts a **new version with its own record**. Old rows are kept.

## What each forecast row holds

Time issued, interval start and end (UTC), horizon, role, model and version, predicted volatility, **market regime** (low, normal, high from earlier days), **session** (Asia, London, New York and overlaps), last data time used, code hash, and a chain hash. Outcomes are stored separately with realised volatility, coverage and bar count.

## Rules against using the future

1. A forecast uses only bars that closed before the interval started.
2. It must be written within the grace time after the start: 2 minutes (15m), 5 (1h), 15 (4h), 60 (24h). Typically about 6 seconds, so it is written just after the start, not before it.
3. A missed interval stays missed. Nothing is backfilled.
4. Stale price data (more than 5 missing minutes) means no forecast.
5. A stored minute bar is never replaced by a later broker revision.
6. Outcomes are computed only after the interval has ended.

## Immutability

The database refuses updates and deletes, and each row is chained to the previous one. This is **tamper-evident, not tamper-proof**: someone who rebuilt the whole file could rebuild the chain. To guard against that, keep a copy of the latest hashes elsewhere once a week (email them to yourself or write them down).

Anchor taken 31 December 2026 13:12 UTC:

| Log | Rows | Head (first 16 characters) |
|---|---|---|
| forecasts | 291 | `f8bbdf5d26640797` |
| outcomes | 94 | `bb5666655f89fedf` |

At that time: chain intact, no row used data after its interval began, one model version, one code hash, all 94 outcomes usable.

## How it is judged (fixed when the models were frozen)

For each horizon, the score is QLIKE (lower is better). A verdict needs **both** enough scored intervals and at least 20 trading days: 500 (15m), 200 (1h), 60 (4h), 40 (24h).

| Verdict | Condition |
|---|---|
| too early to say | not enough intervals or days |
| not shown to beat the 20-day average | 95% range of the gain over the benchmark, grouped by day, includes zero or less |
| beats the benchmark but has weakened | beats it, but primary QLIKE is over 1.5 times its historical test value |
| still useful | beats it and has not weakened |

Do not stop, restart the count or swap primary and challenger because of early numbers. Four horizons are judged separately, so one "useful" result among four is weaker evidence than it looks. A useful volatility forecast says nothing about direction or profit.

## Coverage, and the current gap

The logger runs only while the PC is on, signed in and MT5 is connected. Coverage from the first forecast to 31 December 13:00 UTC:

| Horizon | Logged | Intervals in that span |
|---|---|---|
| 15m | 73 | 108 |
| 1h | 19 | 27 |
| 4h | 5 | 6 |
| 24h | 0 | 1 |

- **The 24-hour forecast is likely to be missed every day** if the PC is off at 18:00 New York (23:00 UTC in winter, 22:00 in summer). That horizon will then never get a verdict.
- Missing hours are not random. Results describe the hours the PC was on, mostly Asia and London so far, and so far only the "low" regime.
- To close the gap, leave the PC on and awake, or run the logger on an always-on machine. Neither was set up here.

## Routine

All read-only toward the broker. Run from `[hidden]`.

| When | Command | Purpose |
|---|---|---|
| Automatic | scheduled task `XAUUSD_Forward_Logger` | record forecasts and outcomes; refreshes `reports/forward_forecast_report.md` |
| Weekly | `[hidden]` | check both chains; note the heads |
| Trading days (optional) | `[hidden]` | add today's swap rate to the dated history |
| Monthly | read the forward report and count missed intervals | report coverage with every result |

## Never

Edit or delete records, backfill, refit inside version v1, add a filter after seeing results, place orders, or change the historical strategy rules.
