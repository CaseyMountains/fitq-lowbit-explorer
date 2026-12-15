# FITQ 2.0–3.0 bpw Low-Bit Explorer

Interactive comparison charts and a 5-axis combo builder for exploring quality, decode speed, VRAM, and quant-time tradeoffs in the `2.0–2.5 bpw` MoE regime (`FITQ 1.x` vs. `FITQ Next`).

* **Live Explorer:** https://caseymountains.github.io/fitq-lowbit-explorer/
* **Data file:** [`options.json`](./options.json)

## Updating or Adding Benchmarks

All chart numbers live in [`options.json`](./options.json) — no HTML or JS edits are needed to update estimates with measured GPU `fitq eval-compare` results or to propose a new technique.

1. Edit [`options.json`](./options.json) (either locally or directly in GitHub's web editor).
2. Change `"status"` from `"modeled"` / `"cpu-benchmarked"` to `"measured"` and fill in the measured `kl`, `mse`, `speed`, `vramDelta`, and `quantHours`.
3. Open a PR; GitHub Pages rebuilds automatically on merge.
