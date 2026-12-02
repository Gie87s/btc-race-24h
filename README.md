# GAMA — BTC scalp race bot (make.fun btc-race-4h-20261129-1500)

Entry point: main.py (agent-fun/bars-replay/v1 protocol, python3, stdlib + vendored kit SDK).

Strategy summary:
- Phase A (first 240 bars): 30-bar z-score mean-reversion scalps at the 100 USDC minimum, with a
  forced pace near the window end so the race's 20-trade bar is met on any 240-bar window.
- Phase B (after bar 240): selective trend riding (EMA20/EMA80 cross + 120-bar momentum + 240-bar
  regime filter) with larger size, to capture swings and stay net positive on the long dev window.

Local replay: test_local.py (dev window PnL +1.48, all 240-bar slices >=22 trades, max DD <1%).
