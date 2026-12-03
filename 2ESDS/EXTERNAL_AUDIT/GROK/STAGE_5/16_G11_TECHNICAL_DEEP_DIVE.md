# 16 — G-11 Technical deep dive (maxBackgroundLayers)

**Date:** 2026-12-03  
**Code HEAD:** ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec

## Call chain
1. `ESDSPlugin.onload` constructs `StylingController({ capabilities: { maxBackgroundLayers: 8, kind: "reading-view", ... }})`.
2. Session/`buildRenderPlan` uses controller capabilities for plan clipping.
3. `livePreviewCapabilities()` returns **independent** object with `maxBackgroundLayers: 6`.
4. If LP apply path ever calls `buildRenderPlan` with LP capabilities, clips differ from RV.

## Failure modes
| Scenario | Result |
|---|---|
| Same session stylesheet applied on both surfaces without re-plan | Cap difference may not apply (stylesheet already built at 8) |
| Re-plan on LP with LP capabilities | Layers 7–8 dropped on LP only |
| User compares RV vs LP | “Missing glow” reports |

## Interaction with effect budget
`applyEffectBudget` / priority floor can drop layers for other reasons — G-11 must not be confused with unsafe-layer rejection.

## Recommendation engineering detail for option C
- Store **full validated layer list** on domain object.
- Plan building accepts `AdapterCapabilities` per surface.
- Diagnostics: `skipped: layer:id (maxBackgroundLayers)`.
- UI may show “N layers hidden on this surface”.

## Owner decision still required
See `08_G11_LAYER_CAP_DECISION.md`. No default applied.
