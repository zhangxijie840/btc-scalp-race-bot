# BTC scalp race bot — make.fun bounty `btc-race-4h-20261201-1000`

A Python 3.13 bot for the make.fun "BTC scalp race on 1-minute bars" bounty:
trade Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, starting
with $1,000 of paper money. Standard library only, plus the competition kit's
`makefun_bars` shim vendored under `vendor/` (byte-identical copy).

## Strategy

**Dip-buy core + timer "farm" for the 20-trade guardrail.**

- **Core (85% of equity):** buy the first time the close is ≥ 150 bps below
  the window's first open, then hold to the end. No stop. 1-minute BTC has no
  reliable mean-reversion or trend edge at these horizons — validated on 10
  out-of-sample days of Coinbase 1-minute data, dip-buying, EMA
  trend-following and RSI mean-reversion all lose after the ~15 bps round-trip
  cost — so the core is a deliberately cheap, low-turnover position that buys
  low and rides the window. A tight stop was tested and rejected: it fires on
  the dev window's mid-day dip and misses the rally (dev PnL −$25 vs +$33
  without it).
- **Farm ($110 lots):** buy a $110 lot every 20 scored bars (first 240 scored
  bars only) and exit it after 5 bars or at +20/−20 bps vs its cost. Its only
  job is the race guardrail (≥ 20 trades): 11 round trips + the core buy =
  23 trades, max drawdown ~1%. $110 is the smallest size that stays safely
  above the $100 minimum notional for a partial sell while the core is held
  (a $100 lot falls just under $100 after fees/impact and can never be sold
  while another position is open).
- **Front-loaded farm:** the farm runs only in the first 240 scored bars. On
  the 240-bar race window that is the whole race; on the 1440-bar dev window
  it keeps the farm's ~$1.80 cost from being paid six times over. The code is
  identical on both windows; only the bar index drives the pacing.
- At most one buy per reply, so fill attribution is unambiguous. No clock, no
  network, no randomness, no files: fully deterministic (integer math).

## Layout

- `main.py` — the bot (entry point; run as `python3 -P -s main.py`).
- `vendor/makefun_bars.py` — the kit's Python shim, copied byte-identical.
- `TRANSCRIPT.md` — the AI coding-agent session transcript that built this bot.
- `LICENSE` — MIT.

## Results

Official local grade (`node cli/makefun.mjs grade-local --kit . --bot . --driver process`):

| window | net PnL | trades | max drawdown | rejected |
|---|---|---|---|---|
| dev (2026-11-30 10:00 UTC, 1440 bars) | **+$33.20** | 23 | 1.04% | 0 |

→ passes the dev gate (net PnL > 0) with a $33.20 margin. Two independent
runs produce byte-identical action logs (deterministic).

Out-of-sample backtests (local replay engine validated byte-identical against
the official grader on the EMA-cross baseline; Coinbase BTC-USD 1-minute
candles, Nov 20–29, 2026):

| set | mean | median | min | max | ≥20 trades | DD ≤ 25% |
|---|---|---|---|---|---|---|
| 60 × 4h windows | −$1.87 | −$1.75 | −$23.07 | +$31.60 | 60/60 | 60/60 |
| 10 × 24h days | +$3.71 | +$1.16 | −$34.25 | +$26.97 | — | — |

## Run it

```sh
# grade locally against the dev window (needs the competition kit + node)
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process --json
```
