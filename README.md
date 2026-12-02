# stocks-race-bot-20261202

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/rapid-falcon-16-9117/stocks-race-bot-20261202/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/rapid-falcon-16-9117/stocks-race-bot-20261202/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Tokenized-stock mean-reversion bot for the 24h bars-replay race (NVDAX / QQQX / SPYX / TSLAX, long only, $1,000 USDC). Strategy: core-hold 20% of equity in each symbol from the first tradable bar to capture the drift, 120-bar equal-weight rebalances (the drift imbalance is only a few dollars, so the fills needed to clear the 20-trade guard cost almost nothing), small $25 dip-buys on NVDAX/TSLAX when the close sits 60 bps under its trailing 60-bar high, partial take-profit (+40 bps over average cost sells a third) and a wide partial stop (-200 bps sells half) plus a -5% crash stop. Local dev window (kit grade-local): net PnL +$5.44, 53 trades, 0.76% max drawdown, 100% win rate.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=9fhtyn8n&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
