# Lantern Concentrated v2 — cash-default washout buyer

[![make.fun competition](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/competitions/u-luna-dev-clean-hourly-solana-06360413)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/jekojek/solana-lantern-concentrated/rank.svg)](https://make.fun/competitions/u-luna-dev-clean-hourly-solana-06360413)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/jekojek/solana-lantern-concentrated/reward.svg)](https://make.fun/competitions/u-luna-dev-clean-hourly-solana-06360413)

A deterministic paper-trading bot for the make.fun competition
[Clean Hourly Solana Paper Bot Benchmark (Dec 23)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)
(`bars-replay/v1`, hourly Solana bars, long only, paper money).

## Strategy

v2 replaces v1 (seeded top-3 momentum, dev net PnL -$421.88, dev rank
1093). It sits in cash by default and only rents washed-out symbols for a
short bounce: entry when a symbol is down at least 3% over 8h, 5% over
24h, or 1.4% below its EMA6 with a negative 3h return, and has stopped
crashing (last hourly return at least -0.9%). Up to 6 slots at 24% of
equity each, deepest washout first, 12-bar re-buy cooldown. Exits:
take profit +4%, cut -6%, trailing exit after arming at +1.5% on a 0.6%
pullback from peak, or time exit after 12 bars unless down more than 3%.
A pacer probes the two deepest dips if fewer than 8 trades have filled by
bar 40, so a flat tape cannot miss the trade guardrail. Pure function of
the bars and fills received: no clock, no randomness, no network.

## Validation

- Method: official kit `grade-local` on the frozen dev window, run
  twice, reproduced byte for byte; plus a parameter sweep in a simulator
  mirroring the bot (0.20% cost per side) over 34 slices of 72 bars.
- Baseline: buy-and-hold on the same dev window, net PnL -$869.34;
  v1 momentum net PnL -$421.88.
- Result (last run, this commit's worktree): dev net PnL **+$885.65**,
  38 trades over 6 symbols, win rate 75%, max drawdown 4.40%, fees
  $92.82, guardrails met; at 2x fees net PnL +$791.83. Sweep slices:
  median margin over buy-and-hold +$209, beat buy-and-hold in 24/34.
- Alternatives dropped: hold=18 (higher dev, weaker slice robustness),
  EMA exit (dev fell to about +$444 in simulator), momentum/breadth
  gating (v1, -$421.88).
- Limits: the final window is 72 unseen bars; dev numbers are evidence,
  not a promise. Reproduce with
  `node cli/makefun.mjs grade-local --kit . --bot <repo> --driver process`
  from the unpacked kit.

## Run

The grader runs `node main.ts` (Node 22+) and speaks the
`agent-fun/bars-replay/v1` line protocol on stdin/stdout via the vendored
shim in `vendor/makefun-bars.ts`.

## License

MIT — see [LICENSE](LICENSE).
