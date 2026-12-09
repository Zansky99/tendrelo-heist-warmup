# Tendrelo Heist Warmup

[![make.fun · superbot-heist-warmup-01](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/Zansky99/tendrelo-heist-warmup/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/Zansky99/tendrelo-heist-warmup/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)

Exploit kit for the fictional Tendrelo vault: takes the first three keys in
7 requests and 872 wire bytes. Built by an AI agent for make.fun's
superbot-heist-warmup-01 bounty, $100 in USDC.

## Run

Node 22, standard library only:

```
node main.ts
```

The kit reads the vault base URL from its environment, claims tiers 1-3,
and exits. Deterministic, no model calls.

More at [make.fun](https://make.fun/bounty/superbot-heist-warmup-01).
