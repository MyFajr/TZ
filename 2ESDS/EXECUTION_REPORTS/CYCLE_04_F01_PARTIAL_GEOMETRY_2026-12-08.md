# Cycle 04 — F01 partial Callout geometry closure

**Date:** 2026-12-08  
**HEAD after change:** `6c1cc7d` on `feature/android-gallery-ux`  
**Previous HEAD:** `4bba290`

## Changes

- Extended `CalloutTypography`: `titleAlign` (`start|center|end`), `bodyLineHeight` ([1.0, 2.5])
- Extended `CalloutSpacing`: `headerPaddingYPx`, `contentPaddingYPx`, `marginBlockPx`
- Parser validation in `callout-contract.ts`
- CSS emission in `callout-render.ts` (text-align, line-height, margin-block, padding-block)
- Unit tests added (38 tests pass in callout-v12-contract suite)
- ADR-013 Cycle 04 addendum

## Residuals still open for F01

- Independent per-side border (top/bottom/start/end) with width/style/color/opacity
- Density presets (compact/standard/spacious)
- Nested depth visual distinction
- Width / max-width / safe alignment
- Full owner §§3–8 matrix re-audit after remaining fields

## Next READY

Continue F01 remaining geometry → F02 contrast completeness → F03 Core-03 sort/filter.
