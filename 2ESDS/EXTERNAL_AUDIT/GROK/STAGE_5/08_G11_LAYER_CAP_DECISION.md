# 08 — Proposed Owner Decision G-11 (maxBackgroundLayers)

**Date:** 2026-12-03  
**Status:** OWNER DECISION REQUIRED — not applied  
**Code evidence (Stage 4 @ ebe4123):**

```
src/app/lifecycle/plugin.ts
  capabilities.maxBackgroundLayers: 8   // StylingController / reading-view oriented

src/platform/obsidian/live-preview/live-preview-adapter.ts
  livePreviewCapabilities().maxBackgroundLayers: 6

src/core/visualization/build-render-plan.ts
  clips layers to capabilities.maxBackgroundLayers (deterministic drop by priority)
```

## Problem
One StyleSession may be applied on surfaces with different caps if Live Preview uses `livePreviewCapabilities()` while controller was constructed with 8. Visual parity and diagnostics (“why layer missing”) become surface-dependent.

## Options

| ID | Option | Pros | Cons |
|---|---|---|---|
| A | Unify both to **8** | Parity with controller default | Heavier LP on weak Android |
| B | Unify both to **6** | Safer mobile default | Clips desktop RV more aggressively |
| C | **Keep split**; document per-surface clip; session stores full plan, adapter clips | Honest about device cost | Two expected render outcomes |
| D | Session stores full plan; **single global cap=8**; LP downscales via effect budget only | One number | Must redefine budget vs layer cap |

## Recommendation for owner (non-binding)
Prefer **C** short-term (document behavior) or **A** if Desktop parity is priority and LP measured OK.

## Acceptance tests (after decision)
1. Same Background fixture with 8 layers: count visible layers on RV and LP matches decision.  
2. Diagnostics list dropped layer IDs.  
3. No implicit raise of cap above schema/engine limits.

## Documents to update after decision
- `08_COMPLETENESS_AUDIT.md` OPEN → RESOLVED G-11  
- `07_INTERACTION_DATA_CONTRACTS.md` apply/preview capabilities  
- CURRENT_CONTEXT decision log  
- Stage 4 code only when implementation stage allows (not in this audit)

**Do not change code in this audit branch.**
