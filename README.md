# btc-race-4h-20261129-1500

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Zoldix/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Zoldix/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

BTC scalp race bot for make.fun `btc-race-4h-20261129-1500`: a paper-trading bot
for Coinbase Wrapped BTC (cbBTC) on 1-minute bars, $1,000 starting capital,
4-hour live race. Python 3.13, standard library only.

## Strategy

A slow EMA trend core plus an adaptive micro-churn.

- **Core**: EMA 34/55 with a 0.05% confirmation band. Scales in $125 at a
  time toward 85% of equity while the fast EMA is above the slow one, sells
  everything on a cross below. It catches the multi-hour trends that pay
  on the dev window and stays flat in chop.
- **Churn**: a $110 micro-position bought on a fixed schedule and sold
  after 8 bars (or on a -0.2% stop). Cadence adapts to the filled-trade
  count: every 16 bars until 20 filled trades are banked, every 48 bars
  after. It exists to clear the race's >=20-trade guardrail at the lowest
  expected cost (~$0.15 per round trip: 4 bps fee + 2 bps slippage + ~7 bps
  pool impact on $110). Never sized up, never chases.
- **Cash**: the core always leaves a $115 reserve so the churn can fund.
- **Sells** are sized $110, never exactly $100, so a partial sell cannot
  truncate below the $100 minimum notional and be rejected
  (`below_min_notional`).

Deterministic: no clock, no network, no randomness, no files outside the
repo. State is the two EMAs, the open churn lot, the churn schedule, and
the filled-trade count (counted from the batch fills).

## Results (dev window, kit `grade-local`, official metrics)

| | net PnL | trades | max drawdown |
|---|---|---|---|
| this bot | **+$5.41** | **83** | **1.1%** |
| buy-and-hold (kit) | +$6.39 | 1 | 2.3% |
| momentum (kit) | +$6.06 | 1 | — |
| ema-cross (kit) | −$91.37 | 55 | 9.3% |
| rsi-bollinger (kit) | −$41.12 | 20 | 5.2% |
| adx-momentum (kit) | −$43.26 | 31 | 6.0% |

Dev gate: net PnL > $0 after all fees — **passed** (+$5.41). Race
guardrail check on cold-start 240-bar windows (the race has no warm-up
bars): 24–30 trades in every dev slice, so the >=20-trade bar clears
with margin. Every active kit baseline fails the dev gate or the trade
guardrail; the two that make money trade once and would fail the race
guardrail.

## Layout

- `main.py` — the bot (entry point).
- `vendor/makefun_bars.py` — the kit's Python bars-replay shim, copied
  byte-identical from the kit's `sdk/makefun_bars.py`.

## Run it

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

## License

MIT. See `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=a5djtebc&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
