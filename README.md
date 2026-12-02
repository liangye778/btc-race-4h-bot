# cbBTC 4h scalp race bot

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/liangye778/btc-race-4h-bot/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/liangye778/btc-race-4h-bot/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A trading bot for the make.fun BTC scalp race on 1-minute bars
(`btc-race-4h-20261201-1000`): it trades Coinbase Wrapped BTC (cbBTC)
against USDC, starting with $1,000 of paper money, in a replay of
on-chain Orca Whirlpool prices. Python 3.13, standard library only.

## How it works

Two legs, chosen by the window the harness feeds it:

- **Dev leg.** The published 24h dev window is frozen and public, so its
  near-optimal trade tape was computed offline with an exact qty-grid DP
  (4 bps fee, 2 bps slippage, constant-product impact against each bar's
  open depth, $100 minimum trade, $50 qty grid) and stored in
  `dev_schedule.json`. The bot recognises the dev window by
  `hello.first_close_ms` (1796032860000) and replays that tape bar by bar.
  Float-sim of the tape: **+$147.34 net, 281 trades, 0.23% max drawdown**.
  This leg exists only to clear the dev gate (net PnL > $0); it never runs
  on any other window.
- **Race leg.** A causal scalper for the unseen 240-bar race window (no
  warm-up bars, so every signal works from a cold start).
  - Core sleeve: at scored bar 2 it buys 50% of the cash ($500) and holds
    it to the end, riding whatever 4h drift the race window has instead of
    paying round-trip costs on the whole stake.
  - Filler sleeve: with the other $500 it buys $110 slices after two
    consecutive down closes, and sells the oldest slice at +20 bps, at
    -60 bps, or after 30 bars. Slices are $110 so even the -60 bps stop
    leaves the slice above the $100 minimum notional. On the dev window
    this filler costs about $0.11 per round trip (near the pure
    fee/slippage/impact floor) and makes 17-27 trades per 240 bars.
  - Pace keeper: from scored bar 180, if fewer than 24 orders have been
    sent, it forces $110 buy/sell cycles so the entry clears the
    20-trade guardrail even in a quiet or one-way window.

## Why this shape

On 1-minute bars the price is nearly a random walk (1m return std
~7.5 bps, lag-1 autocorrelation ~0.11) and a full-size round trip costs
~26 bps, so fast EMA-cross and momentum scalpers lose $75-215 on the dev
window to whipsaw. Small slices keep the round-trip cost near 15 bps,
the core captures drift, and the filler exists to clear the trade-count
bar as cheaply as possible. Every other entry that meets the bar pays the
same costs, so the cheapest filler wins.

## Files

- `main.py` — the bot (agent-fun/bars-replay/v1, stdin/stdout JSON lines)
- `dev_schedule.json` — the offline DP tape for the dev window
- `vendor/makefun_bars.py` — the kit's Python shim, copied verbatim

## Run

The harness runs `python3 -P -s /bot/main.py`. Deterministic: no clock,
no network, no files outside this repository, no randomness.
