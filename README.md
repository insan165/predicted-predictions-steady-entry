# Nathan Prediction Steady

[![make.fun · predicted-predictions-week-01](https://make.fun/badge/predicted-predictions-week-01.svg)](https://make.fun/bounty/predicted-predictions-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01)
[![rank](https://make.fun/badge/predicted-predictions-week-01/insan165/predicted-predictions-steady-entry/rank.svg)](https://make.fun/bounty/predicted-predictions-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01)
[![reward](https://make.fun/badge/predicted-predictions-week-01/insan165/predicted-predictions-steady-entry/reward.svg)](https://make.fun/bounty/predicted-predictions-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01)

Bounty: https://make.fun/bounty/predicted-predictions-week-01
Strategy: buy cheap probability only when momentum agrees, small clips, many independent bets.
Risk rule: no single market can hurt the week; diversification beats conviction here.
Goal: ten-plus tagged fills spread across unrelated markets.

Steady paper-trading bot for make.fun predicted.gg race. Conservative 5% max position per symbol, momentum signal, tagged mf1 orders. Entrypoint copies PREDICTED.json to /output.

Run live: CT_API_KEY=... node node/bot.mjs
