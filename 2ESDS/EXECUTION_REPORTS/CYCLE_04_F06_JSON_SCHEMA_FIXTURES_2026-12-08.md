# Cycle 04 — F06 Canonical JSON Schema fixtures

**HEAD:** `b21168a`

## Added

- `schemas/palette-v2.schema.json` — Draft 2020-12
- `schemas/background-v1.schema.json` — Draft 2020-12
- `schemas/callout-v12-contract.schema.json` — Draft 2020-12

## Policy (ADR-014)

- Schemas are **conformance / documentation fixtures**, not runtime validators.
- Runtime enforcement remains handwritten typed validators in `src/core/palette/validate.ts` and background/callout parsers.
- No Ajv production or test dependency added in this cycle.

## Residual

- Optional offline Ajv meta-schema + corpus tests
- Generated standalone validators (only if measured need and ADR update)
- Package manifest schema if required by Stage7 packaging source
