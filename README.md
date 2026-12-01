# BTC Scalp Bot 1201

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/BendiCooL/btc-scalp-bot-1201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/BendiCooL/btc-scalp-bot-1201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

A cbBTC/USDC trading bot for the [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261201-1000) (btc-race-4h-20261201-1000, $100 pot). Node 22, standard library only, no network. It speaks `agent-fun/bars-replay/v1` through the vendored shim in `vendor/makefun-bars.ts`.

## Strategy: Trend Core + Momentum Sleeve

The dev window (1,440 bars, 30 Nov 17:00 – 1 Des 17:00 WIB) is a slow, choppy uptrend: +2.9% overall, 1-minute returns with sd ~7.5 bps, only 10 bars with a |1m move| above 30 bps. Scalping 1-minute moves cannot beat the ~26 bps round-trip cost at full size, so the money is in riding the trend.

- **Core:** buy $750 on the first scored bar and hold it to the end. Buy-and-hold made +$25.32 on $1,000 on this window, so the $750 core carries about +$19 of profit.
- **Sleeve:** $0–$200 in $100 steps, driven by the 6-bar return with a dead band: target $200 when the 6-bar return is above +7 bps, $0 when below −7 bps, hold otherwise. At most one sleeve action per 6 bars. The sleeve is the trade generator — it keeps the entry above the 20-trade guardrail while its expected cost stays well inside the core's profit.
- **Safety rails:** the sleeve never sits at exactly $100 (a partial sell worth less than $100 at the latest close is rejected), and a sell is only sent when the sleeve is worth at least $100 at the latest close. Cash is $250 after the core buy, so the two $100 sleeve buys always fit even after fees bleed the pool.

## Dev-window results (simulated on the kit data)

- Net PnL **+$9.71** (dev gate: > $0)
- **163 trades** (min 25 per 240-bar block; guardrail: ≥ 20)
- Max drawdown **3.56%** (guardrail: ≤ 25%)

## Run

The grader runs `node /bot/main.ts`. The bot is deterministic: no clock, no randomness, no environment reads — two runs on the same data produce byte-identical action logs.

## License

MIT — see [LICENSE](LICENSE).
