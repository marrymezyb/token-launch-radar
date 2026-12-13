# Launch Radar — token launch radar (make.fun token-radar-01)

Ranks pre-token DeFi protocols from the sealed DefiLlama snapshot by implied launch value.

Model (`lib/model.ts`, version `launch-radar-2`): implied = TVL x 0.32 x growth multiplier
(7d change clamped -50%..+100%, weight 0.65) x maturity multiplier (0.6..1.0 over 3 years
since listing). Covers the whole 40-protocol watchlist plus 200 early pre-token protocols
below the floor. Every row carries a category-specific farm plan.

Run: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>`
Writes board.json, data.js, dashboard/, screenshots/ and dossier.json to the output dir.
Node 22.18+, standard library only, no network. Deterministic: same input, same bytes.

License: MIT (see LICENSE).
