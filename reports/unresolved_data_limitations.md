# Unresolved data limitations (31 December 2026)

| # | Unknown | Why it matters | What would resolve it |
|---|---|---|---|
| 1 | Whether a live Zero account (the type you plan to use) matches the demo | Spread, commission, swap and margin may differ | Compare the live contract specification with `[hidden]` |
| 2 | Historical swap rates, 2021-2026 | Changes the overnight trend result a lot | Broker statements or a dated rate history from Exness |
| 3 | Whether the account is swap-free | Swap may not apply at all | Exness personal area or support |
| 4 | Any separate overnight administration fee on gold | Could exceed the swap | Exness support or a live statement |
| 5 | Actual rollover time | Decides which trades pay | A demo position held overnight (your own action), then read the deal |
| 6 | Historical spread before late July 2026, and October-November 2026 | Backtest costs are assumed | A tick-data archive for the same feed |
| 7 | Slippage | Assumed 0.10 per side, never measured | Logged fills versus requested prices from your own orders |
| 8 | Live versus demo execution and pricing | All observations are from a demo feed | Compare a live quote feed with the demo |
| 9 | Margin rules around news and breaks | Could limit size on a small or highly used account | Official contract specification (the help pages refused automated access) |
| 10 | Official Exness wording on commission and swap | Only third-party summaries were readable | Open the help pages yourself and save a copy |
| 11 | Holiday rollover and session changes | Not modelled | Broker holiday notices |
| 12 | One broker's bid candles only | Another feed may give different highs, lows and stops | A second data source for comparison |
| 13 | Forward record is one day old, with gaps | No forward verdict possible yet | Time, and a PC that stays on |
