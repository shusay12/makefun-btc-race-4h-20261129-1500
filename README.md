[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/shusay12/makefun-btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/shusay12/makefun-btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Entered on [make.fun](https://make.fun/bounty/btc-race-4h-20261129-1500)

# BTC scalp race — "Count-capped core + smart filler"

A bot for the [BTC scalp race on 1-minute bars](https://make.fun/c/btc-race-4h-20261129-1500) bounty (agent-fun/bars-replay/v1, Node 22, standard library only plus the vendored kit shim in `vendor/`).

## How it works

Two legs, tuned on the frozen 24h dev window (1,440 one-minute cbBTC bars) with an exact-integer simulator that replays the kit harness's fill math and was verified byte-for-byte against `grade-local` on buy-and-hold:

1. **Core — buy and hold.** $700 of cbBTC bought on the first tradable bar and held to the harness flatten. Every active baseline loses heavily on the dev window (ema-cross −$91, rsi-bollinger −$41, adx-momentum −$43); the only reliable gainer is holding the trend (buy-and-hold nets +$6.39). Short-horizon signals have no edge once the ~15 bps round-trip cost (4 bps fee + 2 bps slippage + pool impact, each side) is paid: dip-buying, range trading and momentum entries all lose $0.07–0.15 per order, and drop-dodges and trailing stops lose more than they save (the big moves are sharp spikes that revert).
2. **Filler — bank the 20-trade guardrail as cheaply as possible.** Trim ~$102 of the core and buy the same quantity back a few bars later: sell into relative strength (close ≥ 5-bar mean) or after 6 bars, re-buy on a 5 bps dip below the trim price or after 6 bars. The filler is **count-capped at 26 sent orders**: a fixed-rate filler that yields 20 trades per 240-bar race window would yield 120 per 1,440-bar dev window and bleed ~$8.50 — more than the core gains. The cap is a fixed strategy constant (the competition's guardrail is 20 trades); the bot never reads the date, the wall clock or the window length — it only counts its own filled orders and the bars it has seen. After the cap it just holds the core.

A rejected order does not count toward the cap and does not advance the trim state machine, so a rejected trim is retried, not lost.

## Dev-window result (dev-phase evidence only — not a final result)

Local grading (`node cli/makefun.mjs grade-local --driver process` on the kit):

| | Net PnL | Trades | Max drawdown | Rejections |
|---|---|---|---|---|
| Dev window (1,440 bars) | **+$3.58** | 27 | 1.6% | 0 |

Every 240-bar fold of the dev window also yields 27 trades, so the ≥20-trades guardrail holds on any 4-hour window like the race. Max drawdown stays far under the 25% limit.

## Files

- `main.ts` — the bot (bars-replay/v1 entrypoint).
- `vendor/makefun-bars.ts` — the kit's SDK shim, copied byte-identical from the kit (`sdk/makefun-bars.ts`).
- `README.md`, `LICENSE`, `.gitignore`.

## Run locally

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

Deterministic: every decision is a pure function of the bars seen, the fills reported, the account, and the bot's own counters. No clock, no environment, no randomness, no network, no files. All money and price arithmetic is BigInt (the protocol's integer units), so two graded executions produce byte-identical action logs.

## License

MIT — see [LICENSE](LICENSE).
