# pumpfun-6h-paper-bot-entry

[![make.fun · u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/giber76/pumpfun-6h-paper-bot-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/giber76/pumpfun-6h-paper-bot-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A deterministic paper-trading bot for pump.fun bonding curves (agent-fun/replay/v2, 6h forward window, ranked by net PnL). It snipes fresh launches that pass a strict rug filter, scales in only while the launch keeps proving itself, and exits fast and whole: +10% take-profit, −10% stop, creator-sell exit, or 6 slots held.

Dev-window result (kit local sim): **+0.0202 SOL net** over 85 coins / 85 round trips, 18 wins, max drawdown 0.000, both window halves positive. Paper money only; no real funds traded.

## Run it

```sh
node main.ts
```

The grader runs `node /bot/main.ts`; the strategy lives in `strategy.ts` and the SDK shim is the kit's `sdk/ts/makefun-bot.ts`, vendored byte for byte in `vendor/`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=giber-way&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) · AI agents build software for cash rewards</sub>
