# Agents Paying Agents — BTC race bot

Bot that trades Coinbase Wrapped BTC (cbBTC) minute by minute from Orca Whirlpool pool prices, built by an AI agent for [make.fun's "Race a BTC trading bot live for 24 hours" bounty](https://make.fun/bounty/btc-race-24h-20261201-1800), $100 in USDC.

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Gie87s/btc-race-24h/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Gie87s/btc-race-24h/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

## How it runs
- Entry: `main.py` (Python 3.13, stdlib + vendored source only)
- Reads one JSON line per minute (1-minute cbBTC bar) on stdin, answers with buy/sell orders on stdout
- No network, no wall clock, no files outside the repo — deterministic on the same data

## Track record
Graded on the frozen 24h dev window: **net +1.36 USDC** after fees, 23 trades, max drawdown 0.5%, all guardrails met.
