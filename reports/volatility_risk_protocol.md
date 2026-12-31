# Volatility-aware risk management: rules written before testing (30 December 2026)

**Question.** Can a volatility forecast reduce risk for the same entries, beyond what simply risking less (or always using wider stops) would do?

**Entries (identical for every policy).** Five sets: Ideas 1, 3, 4 (1-hour) and Idea 2 (daily trend) with their published rules, and a random set (one random decision hour and direction per session, seed 11) as a control with no view. An intraday signal is taken only after the previous trade's **time** exit, not its stop, so no policy can change which trades happen.

**Baseline risk and stops.** 0.5% of equity per trade, planned loss including costs. Stops: 2 x ATR (Ideas 1, 3, random), 1.5 x ATR (Idea 4), 3 x daily ATR (Idea 2). Exits otherwise unchanged.

**Volatility ratio v** (known at the decision): square root of (forecast variance / its trailing median). Intraday: hourly EWMA 0.7 of time-of-day-adjusted variance against the previous 60 sessions of hourly values. Trend: daily EWMA 0.7 forecast against the previous 250 sessions. Unknown v: baseline.

**Policies.**
1. Fixed: risk 0.5%, stop S.
2. Volatility size: risk 0.5% x clip(1/v, 0.25, 1). Never above 0.5%.
3. Volatility stop: stop S x clip(v, 1, 2), size cut so the planned loss stays 0.5%.
4. Combined: both.

**Fair controls.** Policy 2 against a constant risk equal to its average. Policy 3 against a constant stop multiple equal to its average. Policy 4 against both constants. The averages use the whole set, so controls are yardsticks, not tradable rules. A second check moves the v series by random circular shifts (same values, wrong dates).

**Primary tests.** For each of policies 2-4 and each entry set, against its fair control: daily return volatility, 95% expected shortfall of daily returns, and Sharpe. 45 tests, paired moving-block bootstrap of trading days (20-day blocks, 5,000 draws), Holm correction across all 45. Sample: 2021-24. An improvement counts only if its corrected p is below 0.05 and 2025-26 has the same sign.

**Secondary (reported, not decisive).** Max drawdown, 99% shortfall, trade-level tails, stop-out and premature stop-out rates, 5 and 60-day blocks, other clip limits, a daily volatility measure for intraday entries, stress costs, worse stop fills, price gaps, lot rounding.

**Premature stop-out:** a trade stopped out that would have been profitable after costs if held to its time exit.

No clip limit or window is chosen from results. 2025-26 has been seen by earlier studies.
