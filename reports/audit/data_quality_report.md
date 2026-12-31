# XAUUSD data quality report

Run 2026-12-30 06:57:08 UTC by `[hidden]`. Audit only: no strategy work, no parameters, no data created, repaired or filled. Every input file was hashed before and after the run; all unchanged: **True**.

## 1. Verdict

| Use | Suitable? | Why |
|---|---|---|
| Price-pattern research on M1 and higher, July 2021 onwards | Yes, with care | Clean timestamps and candles; under 2% of expected minutes absent, mostly holidays |
| Daily-bar research, November 2016 onwards | Yes, with care | Watch the small Sunday bars |
| Backtest with realistic costs, September 2021 to January 2026 | **No, not from this data alone** | Spread is recorded as zero in most bars |
| Intrabar execution (which of stop or target hit first) | **Only October 2026 exactly** | Tick file covers 30 days; M1 only approximates it elsewhere |
| Scalping or sub-minute strategies | **No** | Not enough tick history |

## 2. Most important findings

1. **Spreads are missing for most of the history.** From October 2021 to January 2026 the large majority of bars show spread 0 (table in section 9). The October 2026 tick file contains no zero-spread tick at all. A backtest that reads the spread column would trade almost free and look far better than reality.
2. **Real M1 history starts in July 2021, not earlier.** The terminal pads older history with coarser bars: one bar per day from January to 2 March 2021, then hourly bars from 3 March to 1 July. Several exported files carry these rows labelled as M5, M15 or M30. Files starting in 2016 hold daily bars until March 2021.
3. **Your longest minute history exists only inside the MT5 terminal.** The exported M1 files on disk start in January 2023. M1 from July 2021 is in the terminal's own cache, which the broker or terminal can trim or revise. No frozen copy of it exists as a file.
4. **Candles are bid prices.** Proven against ticks (section 6). Buying happens at the ask, so ask must be modelled.
5. **Timestamps are UTC.** Verified from the data, not assumed (section 5).
6. **The account is a demo** (`Exness-MT5Trial8`). Its spreads and fills may not match a live account.
7. **This data has already been studied.** Earlier projects (`[hidden]`, `[hidden]`, `[hidden]`, the Desktop experiments) tested many rules on these same years. No historical period is a truly untouched test set any more; only data recorded from now on is.

## 3. Files found

Two locations: `[hidden]` ("[hidden]" below) and `[hidden]`. The folder `[hidden]` holds no data.

"Usable from" is where bar spacing first matches the file's label. "Missing" counts expected bars from that date (Sunday 18:00 to Friday 17:00 New York, less the 17:00 hour; holidays are not excluded).

| File | TF | MB | Rows | First | Last | Usable from | Missing % | Zero-spread % |
|---|---|---|---|---|---|---|---|---|
| `[hidden]` | D1 | 0.03 | 1,214 | 2023-01-02 | 2026-11-24 | 2023-01-02 |  | 62.0 |
| `[hidden]` | H1 | 0.65 | 23,040 | 2023-01-02 | 2026-11-24 | 2023-01-03 | 1.357 | 77.6 |
| `[hidden]` | H4 | 0.17 | 6,233 | 2023-01-02 | 2026-11-24 | 2023-01-03 |  | 75.1 |
| `[hidden]` | M1 | 38.56 | 1,377,106 | 2023-01-02 | 2026-11-24 | 2023-01-02 | 1.732 | 77.9 |
| `[hidden]` | M15 | 2.58 | 92,075 | 2023-01-02 | 2026-11-24 | 2023-01-02 | 1.446 | 78.2 |
| `[hidden]` | M30 | 1.29 | 46,050 | 2023-01-02 | 2026-11-24 | 2023-01-02 | 1.419 | 78.0 |
| `[hidden]` | M5 | 7.73 | 276,030 | 2023-01-02 | 2026-11-24 | 2023-01-02 | 1.515 | 78.4 |
| `[hidden]` | H1 | 3.17 | 22,656 | 2023-01-02 | 2026-10-30 | 2023-01-03 | 1.38 | 80.3 |
| `[hidden]` | H1 | 2.33 | 22,674 | 2023-01-02 | 2026-11-02 | 2023-01-03 | 1.379 | 80.2 |
| `[hidden]` | H4 | 0.86 | 6,129 | 2023-01-02 | 2026-10-30 | 2023-01-03 |  | 81.0 |
| `[hidden]` | H4 | 0.63 | 6,135 | 2023-01-02 | 2026-11-02 | 2023-01-03 |  | 80.9 |
| `[hidden]` | M1 | 34.25 | 1,354,083 | 2023-01-02 | 2026-10-30 | 2023-01-02 | 1.758 | 79.2 |
| `[hidden]` | M1 | 139.24 | 1,356,271 | 2023-01-02 | 2026-11-03 | 2023-01-02 | 1.756 | 79.1 |
| `[hidden]` | M15 | 12.62 | 90,538 | 2023-01-02 | 2026-10-30 | 2023-01-02 | 1.47 | 80.0 |
| `[hidden]` | M15 | 9.3 | 90,610 | 2023-01-02 | 2026-11-02 | 2023-01-02 | 1.469 | 79.9 |
| `[hidden]` | M5 | 37.7 | 271,418 | 2023-01-02 | 2026-10-30 | 2023-01-02 | 1.541 | 79.8 |
| `[hidden]` | M5 | 27.91 | 271,856 | 2023-01-02 | 2026-11-03 | 2023-01-02 | 1.538 | 79.6 |
| `[hidden]` | D1 | 0.16 | 2,576 | 2016-11-22 | 2026-10-30 | 2016-11-22 |  | 92.9 |
| `[hidden]` | M1 | 24.05 | 353,626 | 2025-10-30 | 2026-10-30 | 2025-10-30 | 1.82 | 26.4 |
| `[hidden]` | M5 | 18.45 | 271,353 | 2023-01-02 | 2026-10-30 | 2023-01-02 | 1.541 | 79.8 |
| `[hidden]` | M5 | 25.84 | 379,952 | 2020-01-02 | 2026-10-30 | 2021-07-02 | 1.604 | 82.6 |
| `[hidden]` | D1 | 0.18 | 3,136 | 2016-11-22 | 2026-12-29 | 2016-11-22 |  | 91.3 |
| `[hidden]` | H1 | 2.36 | 35,772 | 2016-11-22 | 2026-12-29 | 2021-03-03 | 1.448 | 82.4 |
| `[hidden]` | H4 | 0.71 | 10,642 | 2016-11-22 | 2026-12-29 | 2021-03-03 |  | 83.5 |
| `[hidden]` | M15 | 8.71 | 133,023 | 2016-11-22 | 2026-12-29 | 2021-07-02 | 1.575 | 80.7 |
| `[hidden]` | D1 | 0.18 | 3,136 | 2016-11-22 | 2026-12-29 | 2016-11-22 |  | 91.3 |
| `[hidden]` | H1 | 1.47 | 13,758 | 2024-07-03 | 2026-11-23 | 2024-07-03 | 4.229 |  |
| `[hidden]` | H1 | 0.49 | 7,266 | 2025-09-01 | 2026-11-23 | 2025-09-01 | 1.277 | 36.9 |
| `[hidden]` | H1 | 2.24 | 33,917 | 2021-01-03 | 2026-11-23 | 2021-03-03 | 1.386 | 83.8 |
| `[hidden]` | H1 | 2.26 | 34,242 | 2021-01-03 | 2026-12-11 | 2021-03-03 | 1.385 | 83.1 |
| `[hidden]` | H4 | 0.13 | 1,965 | 2025-09-01 | 2026-11-23 | 2025-09-01 |  | 37.8 |
| `[hidden]` | H4 | 0.61 | 9,213 | 2021-01-03 | 2026-11-23 | 2021-03-03 |  | 85.0 |
| `[hidden]` | M15 | 1.92 | 29,041 | 2025-09-01 | 2026-11-23 | 2025-09-01 | 1.345 | 36.2 |
| `[hidden]` | M15 | 8.47 | 129,426 | 2021-01-03 | 2026-11-23 | 2021-07-02 | 1.509 | 82.2 |
| `[hidden]` | M1 | 21.38 | 327,259 | 2025-12-21 | 2026-11-24 | 2025-12-22 | 1.838 | 13.3 |
| `[hidden]` | M30 | 4.32 | 65,752 | 2021-01-03 | 2026-11-23 | 2021-07-02 | 1.472 | 82.5 |
| `[hidden]` | M5 | 24.92 | 383,918 | 2021-01-03 | 2026-11-23 | 2021-07-02 | 1.586 | 81.6 |
| `[hidden]` | M5 | 1.1 | 16,611 | 2026-09-01 | 2026-11-24 | 2026-09-01 | 0.186 | 0.0 |
| `[hidden]` | D1 | 0.11 | 1,849 | 2021-01-03 | 2026-12-11 | 2021-01-03 |  | 85.9 |
| `[hidden]` | H1 | 2.26 | 34,256 | 2021-01-03 | 2026-12-11 | 2021-03-03 | 1.384 | 83.0 |
| `[hidden]` | H4 | 0.62 | 9,303 | 2021-01-03 | 2026-12-11 | 2021-03-03 |  | 84.1 |
| `[hidden]` | M15 | 8.56 | 130,782 | 2021-01-03 | 2026-12-11 | 2021-07-02 | 1.508 | 81.3 |
| `MT5 terminal M1` | M1 |  | 1,943,132 | 2021-01-03 | 2026-12-30 | 2021-07-02 | 1.86 | 79.1 |
| `[hidden]` | tick | 54.31 | 5,891,349 | 2026-09-30 | 2026-10-30 | 2026-09-30 |  | 0.0 |

- **Best starting points:** `[hidden]` (UTC and New York time columns, 2023 on) and the MT5 terminal M1 (July 2021 on).
- `[hidden]` is **not Exness spot gold**. It is COMEX gold futures from Yahoo, a different price series. Do not mix it with the XAUUSD files.
- The Yahoo file's bars start on the half hour in places, so its "missing" figure is only indicative.
- `[hidden]`, `[hidden]` and `[hidden]` versions are mostly the same data exported on different dates.
- Not audited: other symbols (EURUSD, GBPUSD, USDJPY, silver, Indian indices), trade lists, result tables and indicator scripts.

## 4. Columns, types and sample records

**`[hidden]`** (pandas pickle)

| Column | Type | Sample 1 | Sample 2 |
|---|---|---|---|
| time_utc | datetime64[us, UTC] | [hidden] | [hidden] |
| time_ny | datetime64[us, America/New_York] | [hidden] | [hidden] |
| session | str | [hidden] | [hidden] |
| open | float64 | [hidden] | [hidden] |
| high | float64 | [hidden] | [hidden] |
| low | float64 | [hidden] | [hidden] |
| close | float64 | [hidden] | [hidden] |
| spread | float64 | [hidden] | [hidden] |
| ask_open | float64 | [hidden] | [hidden] |
| ask_high | float64 | [hidden] | [hidden] |
| ask_low | float64 | [hidden] | [hidden] |
| ask_close | float64 | [hidden] | [hidden] |
| tick_volume | uint64 | [hidden] | [hidden] |

**`[hidden]`** (CSV)

| Column | Type | Sample 1 | Sample 2 |
|---|---|---|---|
| time | str | [hidden] | [hidden] |
| open | float64 | [hidden] | [hidden] |
| high | float64 | [hidden] | [hidden] |
| low | float64 | [hidden] | [hidden] |
| close | float64 | [hidden] | [hidden] |
| tick_volume | int64 | [hidden] | [hidden] |
| spread | int64 | [hidden] | [hidden] |
| real_volume | int64 | [hidden] | [hidden] |

**`[hidden]`** (binary (28-byte records))

| Column | Type | Sample 1 | Sample 2 |
|---|---|---|---|
| time | int32 | [hidden] | [hidden] |
| open | float32 | [hidden] | [hidden] |
| high | float32 | [hidden] | [hidden] |
| low | float32 | [hidden] | [hidden] |
| close | float32 | [hidden] | [hidden] |
| volume | float32 | [hidden] | [hidden] |
| spread | float32 | [hidden] | [hidden] |

**`[hidden]`** (tick data, gzip CSV, read in 500,000-row chunks)

| Column | Type | Sample 1 | Sample 2 |
|---|---|---|---|
| time | str | [hidden] | [hidden] |
| bid | float64 | [hidden] | [hidden] |
| ask | float64 | [hidden] | [hidden] |
| spr | float64 | [hidden] | [hidden] |

In words:

- **Candles (OHLC):** open, high, low, close per period. All files except the tick file.
- **Ticks:** each quote change with its bid and ask. One file, 30 days.
- **`volume` / `tick_volume`** counts price updates, **not ounces or contracts traded**.
- **`spread`** is in points (0.001 USD) in raw MT5 exports, but already in USD in the Desktop `[hidden]` files and `[hidden]` files. Mixing them is a 1000x error.
- The `ask_*` columns in the Desktop files are not observed quotes: they are bid + the bar's *minimum* spread.

## 5. Timezone

The checks below all point to UTC.

**Server clock:** latest tick stamped 2026-12-30 06:57:34 while this computer's UTC clock read 2026-12-30 06:57:34.

**Daily market break** follows US daylight saving (source: MT5 terminal M1):

| Season | Emptiest hour in the data | Expected if UTC |
|---|---|---|
| US summer (UTC-4) | 21:00 | 21:00 |
| US winter (UTC-5) | 22:00 | 22:00 |

**US payrolls (08:30 New York, taken as the first Friday):** where minute-bar size jumps most.

| Season | Fridays | Jump found at | Expected UTC | Size vs previous 10 min |
|---|---|---|---|---|
| US summer | 41 | 12:30 | 12:30 | 9.5x |
| US winter | 23 | 13:30 | 13:30 | 6.7x |

**What this means:** stamps are UTC and do not shift with daylight saving. Session rules written in New York or London time must be converted date by date, never with a fixed offset. Raw MT5 exports carry no timezone marker, so code must attach it. The Yahoo futures file is stamped New York time.

## 6. Bid, ask or mid

Minute candles were rebuilt from the tick file and compared over 30,311 minutes (30 September to 30 October 2026):

| Candle close equals | Share of minutes |
|---|---|
| last **bid** | 100.0% |
| last mid | 0.0% |
| last ask | 0.0% |

High and low match bid in 100.0% of minutes, tick volume equals the tick count in 99.98%, and the bar spread equals the smallest tick spread of the minute in 100.0%. So **candles are bid**, and the bar spread is a best case rather than the typical cost. The proof covers only the period with ticks; earlier years are very likely built the same way but cannot be tested.

## 7. Missing data and gaps

Main M1 series (`MT5 terminal M1`, 2021-07-02 to 2026-12-30): 1,941,103 bars present, 36,795 of 1,977,898 expected minutes absent (1.86%).

| Kind of gap | Blocks | Minutes | Plain meaning |
|---|---|---|---|
| 60 minutes or longer | 71 | 30,695 | Looks like holidays and early closes (not checked against an exchange calendar) |
| Short, at the daily close or reopen | 2579 | 5,008 | Gold shuts a few minutes early and reopens a few minutes late |
| Other | 149 | 1,092 | Holes inside the trading day: quiet market or feed interruptions |

Missing share by year: 2021: 1.85%, 2022: 1.64%, 2023: 1.94%, 2024: 1.99%, 2025: 1.96%, 2026: 1.78%.

Longest non-weekend gaps:

| Last bar before | Next bar | Hours |
|---|---|---|
| 2026-12-24 18:44:00 | 2026-12-27 23:01:00 | 76.3 |
| 2024-03-28 20:56:00 | 2024-03-31 22:05:00 | 73.2 |
| 2022-04-14 20:57:00 | 2022-04-17 22:05:00 | 73.1 |
| 2023-04-06 20:57:00 | 2023-04-09 22:05:00 | 73.1 |
| 2023-12-22 21:57:00 | 2023-12-25 23:05:00 | 73.1 |
| 2023-12-29 21:57:00 | 2024-01-01 23:05:00 | 73.1 |
| 2025-04-17 20:57:00 | 2025-04-20 22:05:00 | 73.1 |
| 2021-12-23 21:58:00 | 2021-12-26 23:05:00 | 73.1 |

The tick file has 22 gaps over 5 minutes; the longest are weekends, followed by the daily break.

**Effect on backtests:** a stop or target cannot be tested inside a gap. After a weekend or holiday, price can reopen beyond a stop, so the fill must be the first available price, not the stop level.

## 8. Duplicates, invalid prices and abnormal moves

| Check (all bar files together) | Count |
|---|---|
| Duplicate timestamps | 0 |
| Timestamps out of order | 0 |
| Empty (NaN) prices | 0 |
| Zero or negative prices | 0 |
| Impossible candles (high below open or close, etc.) | 0 |
| Saturday bars | 0 |
| Negative spread | 0 |

Ticks: 5,891,349 rows, 0 out of order, 0 non-positive, 0 with ask below bid, 40 exact repeats of time, bid and ask (harmless for price research). Zero-volume bars appear only in the Yahoo file.

Unusual bars in the main M1 series: 175 with a range over 20 times the recent typical range, 3 jumps between consecutive minutes, 45 flat bars. Largest close-to-close moves between neighbouring rows:

| Time (UTC) | Move | Close |
|---|---|---|
| 2021-08-08 22:00:00 | 3.48% | [hidden] |
| 2021-08-08 22:05:00 | 3.48% | [hidden] |
| 2026-01-29 15:27:00 | 2.29% | [hidden] |
| 2026-02-01 23:01:00 | 1.84% | [hidden] |
| 2022-02-27 23:05:00 | 1.76% | [hidden] |

None was removed. The data alone cannot separate a bad quote from a real shock. Several of these fall at weekly reopenings, and 8 August 2021 matches a widely reported gold flash crash (general knowledge, not checked against a second feed). **No independent price source was compared**, so prices are checked for internal consistency, not for agreement with the wider market.

## 9. Spread (trading cost)

From the main M1 series. October 2026 ticks: median 0.04 USD, 95th percentile 0.04, 99th 0.05.

| Year | Bars with zero spread | Median (USD) | 95th percentile (USD) |
|---|---|---|---|
| 2021 | 65.9% | 0.0 | 0.02 |
| 2022 | 97.9% | 0.0 | 0.0 |
| 2023 | 97.5% | 0.0 | 0.0 |
| 2024 | 96.8% | 0.0 | 0.0 |
| 2025 | 99.8% | 0.0 | 0.0 |
| 2026 | 9.8% | 0.04 | 0.097 |

The change by month (share of zero-spread bars): 2021-07: 9.6%, 2021-08: 39.7%, 2021-09: 62.4%, 2021-10: 85.7%, 2021-11: 98.6%, 2026-01: 100.0%, 2026-02: 19.3%, 2026-03: 0.2%.

Zero means **unrecorded or unrepresentative**, not free trading. Non-zero values are each minute's minimum, so typical cost is at least that. Commission, swap (overnight fee), slippage and news-time widening are **not in the data** and must be stated as assumptions.

## 10. Consistency between files

40 comparisons (same timeframe across exports, and M5, M15 and H1 rebuilt from M1). Bars whose prices differ by more than 0.01 USD, ignoring each file's final bar: **0**. The differences that do exist are final bars still forming when a file was exported (up to 97.756 USD). **Always drop the last bar of an export.** Volume and spread were not compared. Prices agree across files, but they share one source, so this is not independent confirmation.

## 11. Limitations that could affect backtest accuracy

| Limitation | Risk | What to do |
|---|---|---|
| Spread mostly missing 2021 to early 2026 | Profits overstated, worst for frequent trading | Apply an assumed spread and also test higher ones |
| Bid-only candles | Short stops and long entries happen at the ask | Model ask = bid + spread |
| Order of prices inside a bar unknown | Stop and target in one bar is ambiguous | Use M1; assume the stop hit first |
| Coarse bars padded into old history | False signals and false calm before July 2021 | Start every intraday series at 2 July 2021 or later |
| Only 30 days of ticks | Slippage and news spreads unmeasured | Obtain longer tick history |
| Demo server, single broker | Live costs and prices may differ | Log quotes from a live account |
| Unfinished last bar in exports | Wrong final value | Drop it |
| Sunday bars on D1 | Distorts daily averages and day-of-week tests | Pick a day boundary (for example 17:00 New York) and rebuild from M1 |
| Gold price rose strongly over the sample | Rules may only fit a rising market | Report results by year and market regime |
| Data already studied | Results look better than they are | Judge on data collected from now on |

## 12. Recommended before strategy research (needs your approval)

1. **Freeze one master dataset:** export terminal M1 from 2 July 2021 to a new read-only file with a checksum, leaving existing files as they are.
2. **Look for longer bid/ask tick history.** Exness offers tick-history downloads on its website; check the years and account type available. It would address both the spread and intrabar problems.
3. **Agree cost assumptions** (spread, commission, swap, slippage) in writing before any test.
4. **Reserve a forward period** that nobody looks at until a strategy is frozen.

## 13. Reproduce

*[code hidden]*
Needs Python with pandas and numpy; `--mt5` also needs the MetaTrader5 package and a running terminal, and reads history into memory without saving prices. Without `--mt5` only the files are audited. Full detail and file checksums are in `[hidden]` and `[hidden]`. The interpretation text describes the data as of 30 December 2026; re-read it if the data changes.
