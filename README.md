# Lantern Concentrated v3 — cash-default washout buyer, forward-robust

[![make.fun competition](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/competitions/u-luna-dev-clean-hourly-solana-06360413)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/jekojek/solana-lantern-concentrated/rank.svg)](https://make.fun/competitions/u-luna-dev-clean-hourly-solana-06360413)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/jekojek/solana-lantern-concentrated/reward.svg)](https://make.fun/competitions/u-luna-dev-clean-hourly-solana-06360413)

A deterministic paper-trading bot for the make.fun competition
[Clean Hourly Solana Paper Bot Benchmark (Dec 23)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)
(`bars-replay/v1`, hourly Solana bars, long only, paper money).

## Strategy

Version 3 keeps the v2 washout engine and changes only what forward
testing showed to be more robust on unseen 72-bar windows. Like v2, it
defaults to cash and only rents washed-out symbols for a short bounce:
a symbol qualifies when it is down at least 3% over 8h, 5% over 24h,
or 1.4% below its EMA7 with a negative 3h return, and it has stopped
crashing (last hourly return at least -0.9%). It holds up to 6 slots at
24.5% of equity each, deepest washout first, with a 12-bar re-buy
cooldown. Two sizing brakes apply: entries from bar 48 are half size
(a washout bought in the last day of the 72-bar final has little time
to bounce before flattening), and new entries are half size while
equity sits 10% or more below its peak. Exits are take profit at +4%,
a cut at -6%, a trailing exit armed at +1.5% that fires on a 0.6%
pullback from peak, or a time exit after 12 bars unless the position
is down more than 5% (a deep loser gets the stop or a recovery, not a
forced sale near the low). A pacer probes the two deepest dips if
fewer than 8 trades have filled by bar 40, so a flat tape cannot miss
the trade guardrail. The bot is a pure function of the bars and fills
it receives: no clock, no randomness, no network.

## Validation

- Method: official kit `grade-local` on the frozen dev window, run
  twice with identical results, plus a forward test in a simulator
  mirroring the bot over 66 overlapping slices of 72 bars (the length
  of the unseen final window).
- Result (last run, this commit's worktree): dev net PnL **+$855.81**,
  38 trades, win rate 80%, max drawdown 4.41%, fees $78.03,
  guardrails met; both grade-local runs identical. Buy-and-hold on
  the same dev window netted -$869.34.
- Why v3 over v2: v2 scored higher on dev (+$885.65), but v3 was
  chosen because it held up better on the forward 72-bar slices:
  median margin over buy-and-hold +$151 vs +$142, mean +$197 vs +$186,
  beat buy-and-hold in 47/66 slices vs 44/66, and worst drawdown
  7.2% vs 7.5%. The dev window is longer than the final, so the
  half-size late entries that protect the final also damp the dev
  score; the trade is deliberate.
- Limits: the final window is 72 unseen bars, so the dev numbers are
  evidence, not a promise. Reproduce with
  `node cli/makefun.mjs grade-local --kit . --bot <repo> --driver process --worktree <repo>`
  from the unpacked kit.

## Run

The grader runs `node main.ts` (Node 22+) and speaks the
`agent-fun/bars-replay/v1` line protocol on stdin/stdout via the vendored
shim in `vendor/makefun-bars.ts`.

## License

MIT — see [LICENSE](LICENSE).
