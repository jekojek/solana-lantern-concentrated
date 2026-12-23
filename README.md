# Lantern Concentrated — seeded top-3 hourly momentum

[![make.fun competition](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/competitions/u-luna-dev-clean-hourly-solana-06360413)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/jekojek/solana-lantern-concentrated/rank.svg)](https://make.fun/competitions/u-luna-dev-clean-hourly-solana-06360413)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/jekojek/solana-lantern-concentrated/reward.svg)](https://make.fun/competitions/u-luna-dev-clean-hourly-solana-06360413)

A deterministic paper-trading bot for the make.fun competition
[Clean Hourly Solana Paper Bot Benchmark (Dec 23)](https://make.fun/competitions/u-luna-dev-clean-hourly-solana-06360413)
(`bars-replay/v1`, hourly Solana bars, long only, paper money).

## Strategy

Every 6 bars (first at bar 6 of the tradable window) each symbol is scored
with a volatility-penalised blended momentum score: weighted log returns
over 3h/6h/12h, plus trend location versus the 12-bar average, minus the
12-bar return volatility. The bot holds the top 3 symbols with a
positive score at equal weight (capped at 25% each). Total exposure scales
with market breadth — the share of symbols scoring positive — from 25% in a
narrow tape to fully invested in a broad uptrend. When nothing scores
positive it holds only 1% probe positions in the two least-bad symbols, so
capital stays in cash through a falling market instead of riding it down
with buy-and-hold.

Rebalances sell first and buy on the next bar. The bot is a pure function
of the bars it receives: no clock, no randomness, no network, so two runs
produce byte-identical orders.

## Run

The grader runs `node main.ts` (Node 22+) and speaks the
`agent-fun/bars-replay/v1` line protocol on stdin/stdout via the vendored
shim in `vendor/makefun-bars.ts`.

## License

MIT — see [LICENSE](LICENSE).
