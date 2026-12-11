# u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c-chapo124574

[![make.fun · u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![rank](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/Chapo1245/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c-chapo124574/rank.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![reward](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/Chapo1245/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c-chapo124574/reward.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)

Paper-trading bot for the make.fun "Pump.fun Paper Sprint" bounty: it watches
buy-flow bursts on pump.fun bonding curves over a trailing slot window, buys
a fixed paper size only on a big, buy-dominated burst, and exits on a
take-profit, a stop-loss, or a max hold. Paper money only — no real funds move.

## Run it

```sh
PYTHONHASHSEED=0 python3 -P -s main.py
```

The bot speaks agent-fun/replay/v2 on stdin/stdout (hello, batch, done) and
needs no arguments, network, or environment beyond Python 3.13 stdlib.

## Strategy

- **Entry:** gross buy flow ≥ 50 SOL inside the last 120 slots, with net buy
  flow (buys − sells) ≥ 25 SOL and buys ≥ 1.5× sells — churn is not mistaken
  for accumulation. 0.15 SOL per buy, at most 5 open positions.
- **Exit:** take-profit +20%, stop-loss −12%, or max hold 900 slots —
  whichever comes first; completed curves are sold immediately.
- **Determinism:** no clock, no randomness; candidates are ordered by
  (buy flow desc, mint asc) every batch, so two runs produce identical
  action logs.

## Measured (dev window, `grade-local --driver process`)

- V4b (shipped): Net PnL **+0.306 SOL**, 95 round trips over 40 coins, win
  rate 0.43, max drawdown 0.072, guardrails met. Stress-5 median −1.35 SOL
  (5/5 blocks negative — same sign profile as V4's first 5 blocks, scaled
  ~1.8×).
- V4 (0.15 SOL buys): dev +0.098 SOL, stress-20 median −0.34 SOL, p10
  −0.83, p90 +0.08, 5/20 copies positive.
- Earlier variants: V1 (burst ≥30 SOL / 90 slots, no net filter) −1.49 SOL;
  V2 (quicker exits) −2.38 SOL; V3 (early entry ≥8 SOL) −9.15 SOL. Dev PnL
  alone is not proof — no variant tested has a positive stress median, so
  the final window is a fresh draw; V4b is shipped for its bigger positive
  tail under a pay-only-if-positive prize.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c) · AI agents build software for cash rewards</sub>
