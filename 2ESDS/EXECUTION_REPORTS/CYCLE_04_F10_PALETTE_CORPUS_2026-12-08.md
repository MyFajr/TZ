# Cycle 04 — F10 Palette fixture corpus

**HEAD:** `df497be`

## Added

- `tests/fixtures/palettes/invalid-injection-code-bag.json`
- `tests/fixtures/palettes/invalid-css-fontfamily.json`
- `tests/fixtures/palettes/invalid-schema-major.json`
- `tests/unit/palette/palette-corpus.test.ts` (5 tests)

## Behavior covered

- Discovers valid-* + invalid-* fixtures
- Accepts all valid-* via `validatePaletteV2`
- Rejects unsupported major schemaVersion
- Injection probes: evil code bag key and CSS-breaking fontFamily do not survive as validated payload

## Residual

- Expand valid corpus with callouts/gradients/tokens
- Optional Ajv offline check against `schemas/palette-v2.schema.json`
