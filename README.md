# Token Launch Radar

![make.fun](https://make.fun/badge/token-radar-01.svg)
![rank](https://make.fun/badge/token-radar-01/marrymezyb/token-launch-radar/rank.svg)
![reward](https://make.fun/badge/token-radar-01/marrymezyb/token-launch-radar/reward.svg)

A dashboard that ranks pre-token DeFi protocols by the value a future token
could carry, built for the [make.fun token-radar-01 bounty](https://make.fun/bounty/token-radar-01).

## What it does

- Reads the sealed DefiLlama snapshot (758 protocols, 40 on the watchlist).
- Scores every protocol that records no token with one shared model, then
  ranks the whole watchlist plus the strongest early protocols below the
  $50M floor: 226 rows in the current snapshot.
- Shows a ranked board, a detail view per protocol, category and chain
  filters, and a concrete farm plan on every row.

## The model

`implied = TVL x 0.32 x growth x maturity`

- Growth: 7-day TVL change clamped to -50%..+100%, weight 0.65, so a hot
  week lifts a protocol but never dominates its size.
- Maturity: 0.6 rising to 1.0 over three years since DefiLlama began
  tracking the protocol; unknown age counts as one year.
- No protocol is special-cased. The same function scores every row, and
  the dashboard states the constants so a reader can judge them.

## Run it

```
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input snapshot.json
```

Node 22.18+, standard library only, no network. The run is deterministic:
same snapshot in, same bytes out. It writes board.json, data.js, the
dashboard, screenshots and dossier.json into the output directory.

## Layout

- `main.ts` — entrypoint: reads the snapshot, writes every output.
- `lib/model.ts` — scoring, board building, farm plans, validation.
- `dashboard/` — static page (index.html, app.css, app.js), offline.
- `vendor/makefun-board.ts` — the kit's dossier builder, unchanged.

License: MIT (see LICENSE).
