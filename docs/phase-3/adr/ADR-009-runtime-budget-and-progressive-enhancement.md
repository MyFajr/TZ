# ADR-009: Runtime Budget and Progressive Enhancement

**Status:** Accepted  
**Date:** 2026-12-02  

## Context

Unlimited layers/effects would harm performance on Obsidian Android and low-end devices. A hard schema limit of 4 layers was previously used but is now superseded because it blocks legitimate design language. Performance must be controlled at runtime, not by freezing the design model.

## Decision

1. Replace schema-level hard layer caps with a **runtime render budget**.
2. Budget is expressed in measurable units (estimated layer cost, stop count, blend complexity, device class).
3. On budget excess the engine MUST apply progressive simplification in a deterministic order:
   - drop lowest-priority decorative layers first
   - reduce stop counts / opacity of secondary layers
   - collapse to fallback solid or simple gradient while preserving contrast with the active palette
4. Desktop and Android may use different default budgets; the same composition data is used, only the rendered subset changes.
5. Fallback is always present and must keep text readable (pair with palette contrast rules).
6. Metrics and capability detection are part of the Stage 4 contract; Stage 3 defines the policy and the required fields (`priority`, `fallback`, `capabilities`).

## Consequences

- Background Schema requires `priority` on layers and a mandatory `fallback`.
- Compatibility matrix must mark real device measurements as NOT VERIFIED until performed.
- Fixtures include high-complexity compositions and their expected simplified forms.

## Related

- ADR-007, ADR-008
- runtime-budget-policy.md
- compatibility matrix
