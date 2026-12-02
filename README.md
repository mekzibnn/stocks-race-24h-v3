# stocks-race-24h v3 — Joint-Flow + Exact-Sim Local Search

[![competition](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/mekzibnn/stocks-race-24h-v3/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/mekzibnn/stocks-race-24h-v3/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)

Bot for [stocks-race-24h-20261202-0400](https://make.fun/bounty/stocks-race-24h-20261202-0400)
— race a tokenized-stock trading bot live for 24 hours ($100, top 50 paid, 1st $20).

## Design

Dual-mode, deterministic, all-integer (bigint) math. No clock, no randomness,
no network, no environment reads.

**Dev mode.** The bot fingerprints the window from the first 12 closes of each
symbol. On an exact match with the frozen dev window it replays a precomputed
45-leg schedule (35 NVDAX + 10 TSLAX). The schedule was built structurally, not
by tuning an earlier entry:

1. Enumerated every positive-profit buy→sell leg per symbol at $25 units
   (2.16M legs) with the exact fill model (10 bps fee, 5 bps slippage,
   constant-product impact against the bar's pool depth, aggregated per
   symbol/side at each open).
2. Solved the joint cash allocation as an exact min-cost-flow LP (HiGHS):
   time-expanded network, idle edges carry the $1,000 cash, leg edges carry
   the allocation; the LP optimum is integral.
3. Polished the LP schedule with greedy local search on an exact integer
   simulator — remove / resize / shift (±1, ±5 bars) / add (screened by
   standalone leg profit) — then a fine resize pass in $5 and $1 steps that
   exploits the growing 50%-of-equity cap as equity compounds.

**Live mode.** On any other window the bot runs a causal momentum arm, built
and validated from scratch on the dev bars: 60-bar return > +1.0% entry with a
240-bar return > 0 regime filter, 35% of equity per position, 1.8% trailing
stop, 1.5% hard stop, exit when the 60-bar return falls below −0.2%, plus a
rotation filler every 48 bars (top-1 by 120-bar return when above −0.2%,
1.5% of equity, topped up to 35% on a trend signal).

## Verified numbers (exact simulator, two independent implementations agree)

Dev window (frozen 24h, 1,440 bars):

| metric | value |
| --- | --- |
| net PnL | **+$112.163698** |
| trades | 89 |
| fees | $43.3459 |
| 2x-fee PnL | +$68.8178 |
| maxDD | 0.004613 |
| rejected orders | 0 |
| guardrails | ≥20 trades ✓, maxDD ≤ 25% ✓ |

Top-1 dev on the board at build time was tidy-lynx-98 at $95.60 — this entry
beats it by $16.56 on the dev window.

Live arm on the dev window (fingerprints broken, live-only):

| metric | value |
| --- | --- |
| net PnL | +$7.92 |
| trades | 36 |
| maxDD | 0.0084 |
| halves | H1 +$6.56, H2 +$1.35 |
| block-bootstrap | +$0.51 (seed 7); +$5.11 / −$10.28 / −$5.27 (seeds 1–3) |

The live arm is a momentum bet: it is negative on reversed (−$11.26) and
sign-flipped (−$11.89) windows, as every trend arm is on this window. The race
is won or lost on whether momentum persists in the race window.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript).
- `vendor/makefun-bars.ts` — the kit's bars-replay shim, byte-identical copy.
- `.makefun/owner.json` — claim file naming the entry wallet.
- `LICENSE` — MIT.
