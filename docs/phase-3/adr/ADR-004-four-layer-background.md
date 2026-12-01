# ADR-004: Four-layer background model

**Status:** Accepted  
**Date:** 2026-12-02  

## Context

Product requirement: palette identity must be visible primarily through the note background. Single flat color is insufficient; four color layers are mandated for expressive, distinguishable compositions. Android performance and fallback are mandatory.

## Decision

Palette schema exposes an ordered array `background.layers` of length 1–4.  
Each layer:

```json
{
  "type": "solid" | "linear-gradient" | "radial-gradient" | "soft-spot",
  "color": "<normalized color>",
  "opacity": 0.0-1.0,
  "params": { /* type-specific, e.g. angle, stops, position */ }
}
```

Renderer composites from first (back) to last (front).  
A required `fallback` solid color (or simple gradient) is always present for low-capability devices or when layer count is reduced.

## Consequences

- Schema validation enforces max 4 layers and restricted types.
- No arbitrary CSS background strings.
- Android may render only the fallback + at most one additional layer while preserving contrast and identity.
- Test fixtures include multi-layer and fallback-only variants.