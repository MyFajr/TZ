# Cycle 04 — F01 border sides mode

**HEAD:** `031eee1`

- `CalloutBorder.mode` includes `"sides"`
- Flags `top` / `bottom` / `start` / `end` parsed and emitted as `border-block-*` / `border-inline-*`
- Unit tests green (40 in callout-v12-contract)
- Residual: independent per-side width/style/color, density presets, nested depth
