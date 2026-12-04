# makefun-token-radar-01

[![Token Radar](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/vienridehcm-art/makefun-token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard)
[![Reward](https://make.fun/badge/token-radar-01/vienridehcm-art/makefun-token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01/leaderboard)

Token Radar ranks every pre-token protocol in the sealed DefiLlama snapshot by the implied value
of the token it might one day issue — and tells you how to farm each one before it does.

## What it is

The snapshot (758 protocols, fetched 2026-11-14) records 342 protocols with no token on record.
The radar scores **all 197 rankable ones**: the whole 40-protocol watchlist (every protocol with
at least $50M of TVL and no token on record) plus every other pre-token protocol below the floor
or left off the list — no TVL cut, no top-N shortlist. Wrapped, staked and bridged products of a
token that already trades (WBTC, Binance staked ETH, USDT0 and the like) are left out, by the
watchlist's own rule: their token already trades, so there is no launch left to rank. The 416 protocols whose token already
trades are set aside in a separate Live token view at their market cap, never mixed into the ranking.

## The model (radar-2)

Implied value follows only from the snapshot's own figures — TVL, seven-day growth, age since
listing, category and chains. No protocol name is ever special-cased.

```
implied = round( tvl_usd x 0.20 x category x breadth x growth x maturity )
```

- **Base x0.20** — a token is worth a slice of the value it secures.
- **Category x1.30 / x1.15 / x1.00 / x0.85** — fee-governing markets (Dexs, Lending, Derivatives,
  Yield) score highest; wrappers, bridges and staking products score lowest.
- **Breadth +0.04 per extra chain** (up to five, x1.20 at most) — each extra chain is another
  user base.
- **Growth** — seven-day TVL change clamped to -50%…+150%, weighted x0.6.
- **Maturity x0.70…x1.20** — age since first listing, capped at 1,460 days; an unknown age
  counts as 365 days. The longer a protocol has run with no token, the more its record is worth.

Every row carries a seven-step farm plan derived from its own category, chains, TVL and age —
concrete steps with a cost and a time, including a second-chain position when the protocol runs
on more than one chain. The dashboard restates the model, recomputes each row in the page, and
shows the same farm plan the board carries, so screenshots and source agree.

The dashboard is a static page with no network: a sortable, filterable board (search, category,
chain, watchlist / early / live tabs), a detail view for every protocol with the model factor by
factor, and the live-token set at market value.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot>
```

`main.ts` reads the sealed snapshot (default `/input/snapshot.json`, or `--input <file|dir>`),
writes the ranked board to `board.json`, the dashboard data to `data.js`, copies `dashboard/`
and `screenshots/` into the output directory, and writes `dossier.json` with the vendored
make.fun library. Node 22, standard library only, no network. Two runs write byte-identical
output.

## The bounty

Built for the [make.fun token launch radar bounty](https://make.fun/bounty/token-radar-01) —
the best token launch radar wins $1,000. Entered with referral code `vckb6aay`:
https://make.fun/bounty/token-radar-01?ref=vckb6aay
