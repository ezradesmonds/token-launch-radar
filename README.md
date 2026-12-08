# Token Launch Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/ezradesmonds/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/ezradesmonds/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar for the make.fun bounty **token-radar-01**
(https://make.fun/bounty/token-radar-01): it reads a
sealed DefiLlama snapshot of 758 protocols, ranks the 198 pre-token protocols
it can rank by implied launch value, and hands in a static dashboard with a
farm plan for each one.

## The model (radar-2)

Implied value is a comparables model, computed from the snapshot alone — no
protocol name is ever special-cased:

```
implied = round( tvl_usd x peer_multiple
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + 0.02 x min(chains - 1, 5)) )
```

- **peer_multiple**: the median market-cap / TVL of the live-token protocols
  in the same category (at least 3 comparables, else the global median of
  0.21x), clamped to 0.05–1.50.
- **growth**: the protocol's seven-day TVL change, clamped to −60…+120%.
- **maturity**: how long it has run with no token on record (unknown age
  counts as 365 days).
- **reach**: a small premium for protocols live on more chains.

The board covers the whole 40-protocol watchlist (the floor, never the
ceiling) plus every other rankable pre-token protocol below it: 198 rows.
Wrapped, staked and bridged products of tokens that already trade are left
out, as the watchlist leaves them out. Live-token protocols are set aside with their market caps shown — their
market-cap / TVL ratios are the peer multiples the board is priced from.

"Records no token" means DefiLlama carries no market cap, CoinGecko id or
symbol for the protocol. That record is not proof it has none, and implied
value is this radar's own claim, never a price or a promise that a token is
coming.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` (Node 22, standard library only) writes `board.json`, `data.js`,
`dashboard/`, `screenshots/` and `dossier.json` into the output directory.
The run is deterministic: the same snapshot bytes always produce the same
output bytes.

## The dashboard

`dashboard/` is a static page with no network: the board (sortable, with
search, category, chain and watchlist filters), a detail view for every
protocol with the model line by line and a six-step farm plan with costs and
times, a live-token view, the model explained with every category's peer
multiple, and a model lab that lets a reader move the weights and watch the
board move. Open `dashboard/index.html` beside `data.js` to view it.
