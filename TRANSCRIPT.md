# AI coding-agent session transcript — BTC scalp race bot

Agent: Muse (Meta), acting for the user Xijie, on 2026-12-02 (UTC+8).
Task: build a bot for the make.fun bounty "BTC scalp race on 1-minute bars"
(`btc-race-4h-20261201-1000`, $100, top 50 paid in USDC on Solana) to a
submittable state. The agent was told NOT to submit: submission needs the
user's GitHub account and Solana wallet.

This file is the session transcript for that build: what was read, what was
tried, what broke, and what was finally validated. It is a faithful log of
the agent's work, condensed from the session's tool calls and outputs.

## 1. Reading the task

- Read the bounty page (`https://make.fun/bounty/btc-race-4h-20261201-1000`)
  and the platform guide `make.fun/skill.md`.
- Key rules established (page governs): Python 3.13 `main.py` (or Node 22
  `main.ts`), stdlib + vendored source only, no network, no wall clock, no
  files outside the repo; two executions must produce byte-identical action
  logs. Start $1,000 USDC, long only, max 1 open position, max weight 100%
  of equity, buy ≥ $100, sell ≥ $100 unless emptying the position, max 16
  orders per reply, orders fill at the next bar's open, 4 bps fee + 2 bps
  modelled slippage + constant-product price impact against that bar's open
  depth; everything held at the end is sold at the last close. Dev gate:
  latest dev grade net PnL > 0 on the frozen 24h dev window (1440 bars,
  2026-11-30 10:00 UTC → 2026-12-01 10:00 UTC). Race: 240 bars, ≥ 20 trades
  and max drawdown ≤ 25% to rank with the qualifiers; ranking by race net
  PnL; top 50 paid whatever their sign.
- Downloaded the kit to `kit/btc-race-4h-20261201-1000-kit/` (kit.json,
  RULES.txt, protocol.schema.json, dataset, baselines, sdk, harness, cli).

## 2. Building a validated local replay engine

- Wrote `work/replay.py`: integer-math mirror of the kit harness
  (`sim/bars/engine.ts`) fill model, plus the decision-time checks
  (min notional, weight cap, cash, max slippage vs the decision bar's close).
- Validated it exactly: it reproduces the official grader on the kit's
  EMA-cross baseline — net PnL −$74.32, 56 trades, max drawdown 0.0799,
  fees $21.56 — identical to `grade-local`.
- Baselines on the dev window (official grader): buy-and-hold +$25.32 (1
  trade), momentum +$19.38 (1), rsi-bollinger −$13.57 (14), adx-momentum
  −$53.91 (28), ema-cross −$74.32 (56), hold-cash $0.00 (0, fails gate).

## 3. Getting out-of-sample data

- The dev window is one 24h slice; tuning on it alone would overfit. Fetched
  Coinbase BTC-USD 1-minute candles, 2026-11-20 → 2026-11-30
  (`work/oos/`, 11 files, 1445 bars/day), and built 60 four-hour windows
  (Nov 20–29) as race-window stand-ins plus 10 full 24h days.
- Dev window stats: 59,207.20 → 60,925.69 (+2.90%), min 57,832.10,
  max 61,219.06; 1-min return stdev 7.49 bps, mean +0.20 bps; 113 flat bars;
  depth median ~$755k. A full-size round trip costs ~26 bps.

## 4. Strategy search (all measured with the validated replay engine)

- Frequent mean-reversion dip-buying loses badly on dev (−$215 to −$401 at
  full size; −$43.88 even at 25% size): ~15 bps/round-trip costs plus adverse
  selection dominate; 1-min conditional edges are ~0 after the dev window's
  +2.9% drift is accounted for (lag-1 return autocorrelation only +0.108).
- EMA trend-following loses everywhere (12/48: dev −$20.64, OOS-24h mean
  −$38.32; 8/21: dev −$46.52, OOS mean −$72.17).
- Buy-and-hold 80%: dev +$20.65, OOS 4h mean −$2.90, min −$32.48 — but only
  1 trade, failing the 20-trade guardrail.
- Small dip scalps ($100–150, dip 20–30 bps, TP 30–40 / SL 15–20, hold
  30–60): dev −$1.67 to −$14.42, 4h mean −$0.80 to −$2.34, and reach 20
  trades in only 9–36 of 60 four-hour windows — unreliable count.
- Hybrid (SMA-120 regime core + dip scalps): dev −$15 to −$32 — the core
  whipsaws and the scalps bleed; worse than buy-and-hold.
- Conditional-edge check on 10 OOS days (k-bar drop > T → next-H-bar
  return): pooled means −1.5 to −5.3 bps across all dip variants — the
  "edge" seen on dev was dev-sample noise. No reliable dip-buying edge.
- Stops tested and rejected: a −150 bps core stop turns dev from +$24.46
  into −$24.90 (it fires on the dev window's mid-day dip and misses the
  rally); a −100 bps trailing stop does the same (−$15.86).

## 5. The two bugs that shaped the final design

- **Bug 1 — the $100 min-notional trap.** A $100 farm lot, sold while the
  core is held, is a partial sell: it must be worth ≥ $100 at the latest
  close. After fees/impact the lot is worth ~$99.85, so the sell is rejected
  (`below_min_notional`), the lot gets stuck, cash drains $100 per cycle,
  and the farm dies. Found by tracing a spy log (cash falling $100 per farm
  cycle). Fix: farm size $110 (after-fill value ~$109.8, safe even after a
  −500 bps move), which restored the trade count to 22–23 in every window.
- **Bug 2 — two buys in one reply.** When a core buy and a farm buy landed
  in the same reply, the fill-attribution code credited the combined
  quantity to the first (core) order, absorbing the farm lot into the core;
  cash then stuck below $110 and the farm never traded again (dev trades
  fell to 12). Fix: never send a core buy and a farm buy in the same reply
  (skip the farm that bar); at most one buy per reply by construction.

## 6. The final design

- Core: buy 85% of equity the first time the close is ≥ 150 bps below the
  window's first open, hold to the end, no stop.
- Farm: $110 lots every 20 scored bars, only in the first 240 scored bars,
  exit after 5 bars or at +20/−20 bps vs lot cost; max slippage 200 bps.
  11 round trips + the core buy = 23 trades; the front-loading keeps the
  farm's ~$1.80 cost from being paid six times over on the 1440-bar dev
  window while covering the whole 240-bar race window.
- Dip threshold chosen by grid (50/75/100/125/150/175/200/225 bps × core
  0.80/0.85/0.88): deeper dips are better on every metric in the OOS
  sample, but 150 bps was picked over 200–225 bps to avoid overfitting to
  the dev window's exact −233 bps dip and to keep triggering in calmer
  windows (median 4h max dip is only 53 bps).

## 7. Validation of the shipped code

- Official local grade, twice (`node cli/makefun.mjs grade-local --kit .
  --bot <repo> --driver process --json`):
  - dev net PnL **+$33.20** (33,195,056 micro USDC), 23 trades, max
    drawdown 0.0104, fees $1.66, 0 rejected, valid, status finished.
  - Action-log sha256 identical across both runs
    (25eceb1098218d45a5b2cf9952a7e16012df29027b46305621ed83b046685757) —
    deterministic.
  - Note: the VM had no Python 3.13, so the grader's process driver was run
    with a `python3.13` symlink to the system Python 3.12 for local
    validation only; the submitted bot uses stdlib only and is 3.13-compatible.
- The shipped `main.py` (driven through the real vendored shim) was also run
  over the OOS sets with the validated replay engine:
  - 60 × 4h windows: mean −$1.87, median −$1.75, min −$23.07, max +$31.60;
    ≥ 20 trades in 60/60 (min 22); max drawdown ≤ 25% in 60/60 (max 2.8%);
    0 rejected.
  - 10 × 24h days: mean +$3.71, median +$1.16, min −$34.25, max +$26.97;
    0 rejected.
- Honest assessment recorded in the repo README: the expected race PnL is
  roughly −$1.50 ± $10 (the farm costs ~$1.80 for the guardrail; the core is
  a coin flip on a 4h horizon). The design optimises for passing the gate
  with a large margin and qualifying reliably, not for a predicted win.

## 8. What was NOT done

- No submission was made. Submission needs the user's GitHub account (the
  repo must be public, created after the competition opened, under an
  OSI-approved license — MIT is included) and a Solana wallet for the USDC
  prize. No account was created, no money was spent, no paid service was
  registered.
- No real funds are involved anywhere: this is a paper-money simulation.
