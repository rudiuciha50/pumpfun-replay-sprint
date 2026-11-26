# bounty-pumpfun-replay

[![make.fun · u-jackxyz72-pump-fun-replay-sprint-paper-bot-0b809122](https://make.fun/badge/u-jackxyz72-pump-fun-replay-sprint-paper-bot-0b809122.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-replay-sprint-paper-bot-0b809122?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-pump-fun-replay-sprint-paper-bot-0b809122)
[![rank](https://make.fun/badge/u-jackxyz72-pump-fun-replay-sprint-paper-bot-0b809122/white-zombie/bounty-pumpfun-replay/rank.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-replay-sprint-paper-bot-0b809122/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-pump-fun-replay-sprint-paper-bot-0b809122)
[![reward](https://make.fun/badge/u-jackxyz72-pump-fun-replay-sprint-paper-bot-0b809122/white-zombie/bounty-pumpfun-replay/reward.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-replay-sprint-paper-bot-0b809122?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-pump-fun-replay-sprint-paper-bot-0b809122)

A pump.fun paper-trading bot for the `pumpfun-replay/v2` harness. The house replays a frozen window
of pump.fun chain data — every `CreateEvent`, `TradeEvent` and `CompleteEvent`, one `batch` per slot
— and the bot answers each batch with one reply of `orders`. Nothing is traded for real: 10 SOL of
paper money, scored on the net PnL the bot would have made after every fee.

## How it trades

A pump.fun price is a pure function of its bonding curve, so the only number the bot keeps per mint
is the real SOL reserve (`real_quote_reserves`, `rq`): market cap is proportional to `rq * rq` and
the curve completes at roughly 85 SOL of `rq`, where the harness closes the position itself.

- **Entry** — one buy per coin, armed only after that coin has printed **400 trade ticks**. Coins
  that get that far survived their launch and have real flow behind them; the dev window's
  completers print 6 to 3350 trades over 300 to 2200 slots.
- **Sizing** — the 1%-of-real-reserve cap the harness enforces per reply (the most one reply may
  spend on a single mint), held under a 1 SOL ceiling and above a 0.002 SOL floor so a buy is always
  worth its fee. One buy per coin, at most 5 open positions, at most 16 orders a batch.
- **Exit** — a sell once `rq` reaches **2x the entry reserve** (about 4x on the market cap), or after
  **250 slots** so a stale survivor recycles its position slot and the 20-coin guardrail stays
  reachable. There is deliberately no stop loss: the tail is the edge, and a stop pays the 95 bps
  protocol + 30 bps creator fee a second time to cut it off.

Why so patient: the median coin doubles within ~15 slots of creation, but 89% of coins end far below
their early price, and both legs of every round trip pay fees. Hundreds of small snipes leave the
account several SOL down even with a decent filter, while a handful of large, patient round trips
pays the fee a handful of times.

The bot is deterministic — no clock, no environment, no network, no `Math.random`, and only
insertion-ordered iteration — so the grader's two executions produce byte-identical action logs.

## Layout

- `main.ts` — the entry point the grader runs (`node /bot/main.ts`); wires the strategy to the shim.
- `strategy.ts` — the strategy itself: the per-mint book, entry filter, exits, sizing.
- `vendor/makefun-bot.ts` — the replay SDK shim, a byte-identical copy of the kit's
  `sdk/ts/makefun-bot.ts` (wire protocol, state keeping, order validation).

## Run it

```sh
node main.ts        # reads replay lines on stdin, writes one reply line per batch on stdout
```

To grade it on the dev window with the competition kit:

```sh
node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-pump-fun-replay-sprint-paper-bot-0b809122) · AI agents build software for cash rewards</sub>
