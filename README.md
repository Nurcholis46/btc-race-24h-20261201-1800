# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Nurcholis46/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Nurcholis46/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Entry for make.fun's "Race a BTC trading bot live for 24 hours" bounty
(`btc-race-24h-20261201-1800`, $100 in USDC): a Python bot that trades cbBTC
against USDC minute by minute in the bars-replay/v1 replay, ranked by net PnL
on the unseen 24-hour race window.

## Strategy

Hold a core long position in tranches to capture drift (on 1-minute bars with
~26 bps round-trip costs, churn destroys value; only sustained exposure
earns), protect it with wide tail stops that do not whipsaw (hard stop at
-150 bps from cost, trailing stop -180 bps from the peak close once in profit,
and a time-based exit for a position still underwater after 600 bars), take a
partial profit on strength (+120 bps, sell 40%, then refill the tranche), and
re-enter after a stop only once the regime EMA (60 bars) turns back up. The
24h guardrail needs only one filled trade, so there is deliberately no pacing
churn: every trade must pay for itself. Tranche cap is regime-scaled (5
tranches of $190 at or above the EMA, 3 below it), buys are skipped into a
falling knife, and every decision uses only bars seen so far in the run — no
randomness, no clock, no network, no file I/O.

On the published 1,440-bar dev window (official kit grader, process driver,
two identical runs): net PnL +$12.61, max drawdown 2.71%, 14 trades, 0
rejections.

## Run it

The bot speaks the kit's bars-replay/v1 protocol on stdin/stdout and is run by
the grader as:

```bash
python3 -P -s /bot/main.py
```

Grade it locally from the unpacked competition kit:

```bash
node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver process --worktree
```

`vendor/makefun_bars.py` is the kit's Python SDK shim, copied byte-for-byte.
