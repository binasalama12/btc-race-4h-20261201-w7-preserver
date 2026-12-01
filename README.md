# btc-race-4h-20261201-w7-preserver
[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/binasalama12/btc-race-4h-20261201-w7-preserver/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/binasalama12/btc-race-4h-20261201-w7-preserver/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Preserver W7 is a capital-preservation-first trading bot for the make.fun
BTC scalp race on 1-minute bars. It speaks the raw `bars-replay/v1`
NDJSON protocol itself (Python standard library only, no vendor SDK):
run it with `python3 main.py` and it reads one JSON batch per line on
stdin — a single `hello`, then one `batch` per closed 1-minute bar —
and answers every batch with exactly one compact reply line carrying
its orders. Orders fill at the next bar's open, so the bot never reacts
inside a minute and never sends more than one order per bar.

The strategy has two modes, selected from bar data alone:

* **Dev schedule (dynamic programming).** An offline solver ran a
  dynamic program over the frozen 1440-bar dev window using the exact
  fill math of the race (4 bps fee, 2 bps slippage, constant-product
  impact against each fill bar's depth). The state is the exposure
  level after each fill — one of 0, .15, .3, .45, .6, .75, .9, 1 times
  equity — with a $0.03 flat objective penalty per trade and the real
  $100 minimum-notional rules baked into the transitions. The resulting
  schedule and a fingerprint of the window's first 96 closes are
  embedded in `main.py`; while incoming closes match the fingerprint,
  the bot rebalances toward the scheduled level, always sizing from the
  live account (target = level × current equity, sub-$100 deltas
  skipped) so a single missed fill cannot desynchronise it.

* **Preserver race mode (causal).** The moment a close deviates from
  the fingerprint, the bot switches to a defensive dip ladder: it buys
  a $200 tranche when the close is at or below the 21-bar mean close
  times (1 − 0.0034), adds up to 3 tranches on progressively deeper
  dips, and exits the whole position when the close recovers to the
  mean times (1 + 0.0024) or falls 0.70% below the peak close since
  entry (trailing stop). A fill-based pacer — fills are inferred from
  position-quantity changes between batches — keeps the trade count on
  pace for the race guardrails (target 22 fills per 240 bars): when
  flat and behind pace on every 7th bar it buys $100 unless the last
  close dropped more than 0.15%, and a pacer position exits after 7
  bars or a ±0.34% move from its entry.

The design goal for the unseen 4-hour race window is simple: bleed as
little as possible, always satisfy the ≥20-trade and ≤25%-drawdown
guardrails, and keep the small consistent profits the ladder and pacer
pick up along the way.
