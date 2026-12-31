# XAUUSD risk management report

The engine in `[hidden]` answers **how much to risk, and when to stop**. It contains no entry signals, no broker connection and no order code. Every win rate below is an **assumption for illustration**; the research so far has found no directional edge. The default limits are starting suggestions to edit in `[hidden]`, not personal financial advice.

## 1. Contract specification (verified)

Read on 2026-12-30 from Exness-MT5Trial8 (demo), account type from symbol path `[hidden]`. **A live account or another account type can differ; re-verify before relying on it.**

| Item | Value |
|---|---|
| Contract size | 100 oz per 1.00 lot |
| Tick size / tick value | 0.001 / 0.1 USD per lot |
| Value of a 1 USD price move | 100 USD per lot (0.01 lot: 1 USD) |
| Volume minimum / step / maximum | 0.01 / 0.01 / 200 lots |
| Commission | 11 USD per lot, charged once at entry (from 4 past demo trades) |
| Swap per lot per night | long -188.88 USD, short 0.00 USD; Wednesday counts three times |
| Leverage observed | 1:2000 |
| Quiet-market spread seen | 0.02 USD |

**Assumed (not measured):** spread 0.2 USD and slippage 0.1 USD per side, deliberately wider than the quiet spread. Margin is calculated at 1:200, not the observed figure, because brokers can raise margin around news and closures (not verified here). Total assumed cost: 51 USD per lot.

## 2. Formulas

*[code hidden]*

**Order of checks in `size_trade`:** blocks (halt, daily, weekly, streak, position count) → risk per trade (capped, halved in drawdown) → room left under daily, weekly and open-risk limits → volatility scale → leverage and margin caps → round down.

**Use either** a stop that widens with volatility (ATR or forecast) **or** the volatility scale on a fixed stop. Using both shrinks size twice for the same reason.

**Assumptions:** a day starts at 18:00 New York; open positions are counted at their loss-at-stop; stops can fill far worse than planned; account currency is USD; swap is not included in position sizing.

## 3. Limits in force

| Limit | Default |
|---|---|
| Risk per trade / hard maximum | 0.50% / 1.0% |
| Daily / weekly loss limit | 2.0% / 5.0% |
| Drawdown: halve risk / stop | 5.0% / 10.0% (stop lasts until manual reset) |
| Consecutive losses | 4, then pause to the next day |
| Total open risk / positions | 1.5% / 3 |
| Notional leverage / margin used | 10x / 20% |

## 4. Position sizing with current data

Data ends 2026-12-30 07:40 UTC. Gold 3,559.78. ATR(14): H1 12.05, D1 88.85 USD. Volatility forecasts: 15m 9 bps (from 07:30), 1h 18 bps (from 07:00), 4h 37 bps (from 07:00), 24h 124 bps (from 23:00). These are a snapshot and go stale immediately.

| Stop | USD | Equity | Lots | Risk USD | Leverage | Notes |
|---|---|---|---|---|---|---|
| 2 x H1 ATR | 24.10 | 1,000 | 0.00 | 0.00 | 0.0x | below the minimum lot: stop too wide or account too small |
| 2 x H1 ATR | 24.10 | 5,000 | 0.01 | 24.61 | 0.7x | - |
| 2 x H1 ATR | 24.10 | 25,000 | 0.05 | 123.03 | 0.7x | - |
| 1 x D1 ATR | 88.85 | 1,000 | 0.00 | 0.00 | 0.0x | below the minimum lot: stop too wide or account too small |
| 1 x D1 ATR | 88.85 | 5,000 | 0.00 | 0.00 | 0.0x | below the minimum lot: stop too wide or account too small |
| 1 x D1 ATR | 88.85 | 25,000 | 0.01 | 89.36 | 0.1x | - |
| 2 x 1h forecast | 12.95 | 1,000 | 0.00 | 0.00 | 0.0x | below the minimum lot: stop too wide or account too small |
| 2 x 1h forecast | 12.95 | 5,000 | 0.01 | 13.46 | 0.7x | - |
| 2 x 1h forecast | 12.95 | 25,000 | 0.09 | 121.11 | 1.3x | - |

Smallest account that can take the minimum lot (0.01) within the risk limit:

| Stop | USD | 0.25% risk | 0.5% risk | 1% risk |
|---|---|---|---|---|
| 2 x H1 ATR | 24.10 | 9,842 | 4,921 | 2,461 |
| 1 x D1 ATR | 88.85 | 35,745 | 17,873 | 8,936 |
| 2 x 1h forecast | 12.95 | 5,383 | 2,691 | 1,346 |

A small account cannot follow these limits with wide stops. The engine returns 0 lots; it does not round up.

## 5. Volatility-adjusted sizing

Fixed stop of 88.85 USD on 25,000 USD. Reference volatility = median daily forecast of the last 250 sessions, 144 bps.

| Condition | Forecast bps | Scale | Lots | Risk USD |
|---|---|---|---|---|
| Calm (10th percentile) | 120 | 1.00 | 0.01 | 89.36 |
| Median | 144 | 1.00 | 0.01 | 89.36 |
| Busy (90th percentile) | 240 | 0.60 | 0.00 | 0.00 |
| Highest seen | 555 | 0.26 | 0.00 | 0.00 |
| Current forecast | 124 | 1.00 | 0.01 | 89.36 |

The scale is capped at 1, so a quiet forecast never adds size.

## 6. Limits at work: a bad stretch

| Day | Risk budget USD | Result | Equity | Drawdown | Why limited |
|---|---|---|---|---|---|
| 1 | 125 | -1.0R | 24,875 | 0.5% | - |
| 1 | 124 | -1.0R | 24,751 | 1.0% | - |
| 2 | 124 | -1.0R | 24,627 | 1.5% | - |
| 2 | 123 | -1.0R | 24,504 | 2.0% | - |
| 3 | 123 | +1.9R | 24,737 | 1.1% | - |
| 3 | 124 | -1.0R | 24,613 | 1.5% | - |
| 4 | 123 | -1.0R | 24,490 | 2.0% | - |
| 4 | 122 | -3.0R | 24,122 | 3.5% | - |
| 5 | 121 | -1.0R | 24,002 | 4.0% | - |
| 5 | 0 | refused | 24,002 | 4.0% | consecutive loss pause until next trading day |
| 6 | 120 | -1.0R | 23,882 | 4.5% | - |
| 6 | 119 | -1.0R | 23,762 | 5.0% | - |
| 7 | 119 | -1.0R | 23,644 | 5.4% | - |
| 7 | 59 | -1.0R | 23,584 | 5.7% | reduced for drawdown |
| 8 | 59 | -1.0R | 23,526 | 5.9% | reduced for drawdown |

-3R is a stop that filled far beyond its price. Limits cannot prevent that; they only act afterwards.

## 7. Portfolio exposure

Two 0.01-lot positions, one long and one short, on 25,000 USD: open risk 0.20%, gross leverage 0.28x, net 0.00x, margin used 0.14%. Budget for another trade: 125 USD. Offsetting positions still count in full towards open risk, because both stops can be hit.

## 8. Monte Carlo and risk of ruin

500 trades per path, 2 a day, reward 2R, stop 24.10 USD so costs are 2.1% of the risk, and 1 trade in 200 gaps to -3R. 10,000 paths without limits, 1,000 with. **Ruin = ever being 30% below the starting equity.** Lot rounding is ignored.

![Risk of ruin](risk/01_risk_of_ruin.png)

### Losing (30% wins): -0.129R per trade

Longest losing streak: median 15, 95th percentile 22.

| Risk | Median end | 5th pct end | 95th pct drawdown | Ruin | Ruin bound, unlimited trades | Limits: median end | Limits: 95th drawdown | Limits: ruin | Limits: halted |
|---|---|---|---|---|---|---|---|---|---|
| 0.25% | 0.85 | 0.75 | 26.4% | 0.8% | 100.0% | 0.91 | 10.1% | 0.0% | 70.4% |
| 0.50% | 0.72 | 0.56 | 46.0% | 50.9% | 100.0% | 0.92 | 10.2% | 0.0% | 98.9% |
| 1.00% | 0.51 | 0.30 | 71.5% | 91.9% | 100.0% | 0.92 | 10.4% | 0.0% | 100.0% |
| 2.00% | 0.23 | 0.08 | 92.5% | 98.9% | 100.0% | 0.93 | 10.8% | 0.0% | 100.0% |
| 5.00% | 0.01 | 0.00 | 99.9% | 99.9% | 100.0% | 0.93 | 11.2% | 0.0% | 100.0% |

### No edge (33.3% wins): -0.031R per trade

Longest losing streak: median 13, 95th percentile 19.

| Risk | Median end | 5th pct end | 95th pct drawdown | Ruin | Ruin bound, unlimited trades | Limits: median end | Limits: 95th drawdown | Limits: ruin | Limits: halted |
|---|---|---|---|---|---|---|---|---|---|
| 0.25% | 0.96 | 0.84 | 18.3% | 0.0% | 100.0% | 0.96 | 10.1% | 0.0% | 20.0% |
| 0.50% | 0.91 | 0.71 | 33.5% | 6.9% | 100.0% | 0.94 | 10.2% | 0.0% | 81.7% |
| 1.00% | 0.82 | 0.49 | 56.7% | 45.5% | 100.0% | 0.95 | 10.4% | 0.0% | 100.0% |
| 2.00% | 0.61 | 0.22 | 82.6% | 79.2% | 100.0% | 0.95 | 10.9% | 0.0% | 100.0% |
| 5.00% | 0.14 | 0.01 | 99.3% | 96.6% | 100.0% | 0.95 | 11.2% | 0.0% | 100.0% |

### Assumed edge (38% wins): +0.106R per trade

Longest losing streak: median 11, 95th percentile 17.

| Risk | Median end | 5th pct end | 95th pct drawdown | Ruin | Ruin bound, unlimited trades | Limits: median end | Limits: 95th drawdown | Limits: ruin | Limits: halted |
|---|---|---|---|---|---|---|---|---|---|
| 0.25% | 1.14 | 1.00 | 9.6% | 0.0% | 0.0% | 1.13 | 7.7% | 0.0% | 0.4% |
| 0.50% | 1.29 | 0.99 | 18.5% | 0.0% | 0.1% | 1.18 | 10.2% | 0.0% | 22.5% |
| 1.00% | 1.62 | 0.96 | 34.3% | 2.5% | 3.3% | 1.06 | 10.4% | 0.0% | 93.3% |
| 2.00% | 2.37 | 0.83 | 58.4% | 18.0% | 21.7% | 1.01 | 10.9% | 0.0% | 100.0% |
| 5.00% | 4.12 | 0.31 | 92.0% | 60.4% | 66.8% | 1.01 | 11.2% | 0.0% | 100.0% |

![Equity paths](risk/02_equity_paths.png)

- **Limits cap the damage; they do not create profit.** A losing or zero-edge method still ends below where it started.
- **With an edge, a 10% halt also stops many paths that would have recovered.** Compare the median endings. That is the price of the protection.
- The ruin bound is for trading forever; over 500 trades the measured figure is lower.
- Streak pauses barely matter when trades are independent. Real losses may cluster, which these draws do not model.

## 9. Stress tests

### Losing streaks (no limits)

| Risk | 5 losses | 10 | 15 | 20 | Losses to reach 10% |
|---|---|---|---|---|---|
| 0.25% | 1.2% | 2.5% | 3.7% | 4.9% | 43 |
| 0.50% | 2.5% | 4.9% | 7.2% | 9.5% | 22 |
| 1.00% | 4.9% | 9.6% | 14.0% | 18.2% | 11 |
| 2.00% | 9.6% | 18.3% | 26.1% | 33.2% | 6 |
| 5.00% | 22.6% | 40.1% | 53.7% | 64.2% | 3 |

### Volatility and costs multiply

100,000 USD, 0.50% risk, starting stop 24.10 USD.

| Shock | Lots opened before | Loss if it stops out in the shock | Stop after re-sizing | Lots after re-sizing |
|---|---|---|---|---|
| 1x | 0.20 | 0.49% | 24.10 | 0.20 |
| 2x | 0.20 | 0.50% | 48.19 | 0.10 |
| 3x | 0.20 | 0.51% | 72.29 | 0.06 |
| 5x | 0.20 | 0.52% | 120.48 | 0.04 |

If a stop fills near its price, the loss stays close to plan however volatile the market is. Higher volatility mainly means stops are hit sooner. The serious danger is a gap, below.


### Gaps through the stop

A position sized normally (25,000 USD account), then price jumps straight past the stop.

| Event | Move | Loss with 0.05 lots (normal) | Loss with 0.70 lots (at the leverage cap) |
|---|---|---|---|
| 99th percentile weekend gap | 2.06% | 1.48% | 20.7% |
| Worst weekend gap (2021-08-08) | 3.47% | 2.48% | 34.7% |
| Worst hour (2026-01-29) | 5.73% | 4.09% | 57.2% |
| Hypothetical 10% gap | 10.00% | 7.13% | 99.8% |

History: 291 weekend or holiday gaps. The move is measured from the last close before the gap to the close of the first hour after it. **The leverage cap, not the stop, is what limits a gap loss.**

## 10. Using the engine

*[code hidden]*

`[hidden]` supplies forecasts from research data; `simulate.bootstrap` accepts a future strategy's real results in R.

## 11. Limitations

- Specification and commission come from one demo account.
- Spread and slippage are assumptions; news can be far worse.
- Simulated trades are independent and identically distributed. Real ones are not.
- The monitor holds state in memory; a future execution layer must save it and feed it true fills.
- Floating losses on open trades are represented by loss-at-stop, not marked to market.
- Stop-out level and margin changes are not modelled.

## Reproduce
*[code hidden]*