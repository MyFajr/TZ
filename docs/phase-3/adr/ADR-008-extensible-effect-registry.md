# ADR-008: Extensible Effect Registry

**Status:** Accepted  
**Date:** 2026-12-02  

## Context

A closed list of background primitives (solid / linear / radial / soft-spot) and a hard 1–4 layer limit prevent growth of visual language (Mesh, Aurora, Nebula, Prism, Holographic, multi-layer compositions, future providers). Adding every new visual idea by changing core palette/background schema is unacceptable.

## Decision

1. Introduce an **Effect Registry** that holds providers of visual effects.
2. Each provider declares:
   - stable `providerId` and `apiVersion`
   - supported effect types / capabilities
   - input parameter schema (structured data only)
   - render-plan contribution (ordered list of CSS-safe layer descriptors)
   - fallback behaviour when capability is missing
3. Core schemas of Palette and Background reference effects by provider + type + parameters; they do not embed raw CSS strings or executable code.
4. Adding a new preset or a new provider MUST NOT require a major change of the core Palette or Background schema, provided the descriptor contract remains compatible.
5. Unknown provider or unknown major apiVersion → composition is marked unsupported or reduced via fallback; never executed as code and never interpreted by guessing.
6. Security: no network fetches, no `eval`, no arbitrary CSS from imported files, no user-supplied script. Only structured, validated descriptors are accepted by the renderer contract.

## Consequences

- Effect Engine becomes the single extension point for new visual language.
- Background Schema v1.0 contains a `composition` object that lists layers/effects by provider references.
- Fixtures include at least one custom provider example and negative cases (raw CSS, unknown provider).
- Stage 4 implements the registry and the safe CSS emitter; Stage 3 only defines the contracts.

## Related

- ADR-007
- effect-registry-contract.md
- background-schema-v1.md
