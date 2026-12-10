# Fajar Pagi — build notes

Bot for make.fun's Pump.fun 6H Paper Sprint, round 2
(pumpfun-replay/v2, net PnL on a 6-hour Pump.fun replay, 10 SOL paper money,
max 5 open positions). Round 2 of the same bounty Akun 4 entered in round 1
as "Sinar Pagi" (submission 01a25b63-c01f-73d3-babb-2291b5fdfb64, dev
-0.071 SOL). Same proven approach, rewritten in this session with one new
guard (runaway guard, see below).

## What the bot does

- Buys a fresh coin at the earliest moment the 1%-of-real-reserve size cap
  lets a 0.01 SOL order in, but only when the coin's very first trade was at
  most 1 SOL (an organic start; a giant first buy means insiders already
  moved the price before any bot can enter).
- New guard: passes a coin whose price already ran 50% above where it was
  first seen — the move is over, never chase it. (In practice the bot buys on
  the coin's very first trade event, so this guard rarely fires; it covers
  batches where the first seen event arrives late.)
- Sells on a +20% take-profit, or after holding 150 slots if the profit
  never comes. No stop-loss, no trailing stop: backtests showed both cost
  more than they save on this data.
- Every decision is exact integer math on the reserves the harness reports.
  No clock, no environment, no randomness, so two runs agree byte for byte.

## How it was tuned (dev window, `grade-local --driver process`)

Round-1 tuning on the same dev window (the kit's dev dataset is unchanged):

| version | idea | dev net PnL (SOL) |
| --- | --- | --- |
| v1 | momentum +15%, TP +60%, trail, stop -35% | -2.82 |
| v2 | buy earliest, TP +300%, trail, stop -60% | -2.71 |
| v3 | buy earliest, TP +150%, trail, stop -50% | -2.61 |
| v4 | quick flip, 0.01 SOL, hold 150 slots | -0.80 |
| v5 | v4 + organic-start filter + TP +10% | -0.08 |
| v6 | v5 with TP +20% | -0.07 |

The 2-slot order latency is what kills momentum chasing: the spike that
makes a coin buyable is already over by the time a fill lands. The dev
window is a small, hard sample (the house equal-weight baseline scores
about -0.02 SOL on it); the final window is fresh live data, so the goal
here is a principled near-breakeven dev score with small drawdown, not a
dev-overfit number. Round-1 stress test (`grade-local --stress 20` on the
v6 code): all 20 rebuilt windows lost money, from -0.04 to -0.16 SOL,
median about -0.11 SOL — no positive edge claimed on dev-like data.

Round-2 grade results: see hidden_files/STATUS.md in the goal directory.

## Files

- `main.ts` — the entrypoint and the whole strategy.
- `vendor/makefun-bot.ts` — the kit's own protocol shim, copied verbatim
  from this round's bounty kit SDK (the kit's docs say to vendor it this way).
- `LICENSE` — MIT. `README.md` — badges and run instructions.
- `.makefun/owner.json` — proves the repo belongs to Akun 4's wallet.
