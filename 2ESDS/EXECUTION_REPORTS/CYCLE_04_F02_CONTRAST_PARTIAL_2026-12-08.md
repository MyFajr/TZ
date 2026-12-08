# Cycle 04 — F02 Callout contrast partial

**HEAD:** `0eeed78`

- Title contrast uses `headerSurface` when present
- Body contrast uses `contentSurface` when present
- Transparent/unresolved surfaces → `CALLOUT_CONTRAST_UNKNOWN` (never PASS)
- Link color checked against content surface
- Residual: icons, borders, separators, gradient continuous min, exact threshold tests without rounding
