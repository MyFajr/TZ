# Background & Effects Constraints

**Status:** Updated for Stage 3 Extension.  
**Supersedes:** previous statements that limited layers to 1–4 and treated background as a palette-owned object (ADR-004).

## Background system (see ADR-007, Background Schema v1.0)

- Background is an independent `esds-background` object.
- Composition is an ordered list of LayerDescriptors from the Effect Registry.
- Core effect types (provider `esds.core`): solid, linear, radial, conic, and their repeating variants.
- Higher-level compositions (Mesh, Aurora, Nebula, Prism, …) are assembled from primitives; they are not new CSS primitives and are not hard-coded into the core schema.
- Each layer has: stable id, providerId, effectType, structured params, opacity, blendMode, order, priority, optional fallback.
- Mandatory top-level `fallback` (solid or simple gradient).

## Runtime budget (ADR-009)

- No schema-level hard maximum of four layers.
- Complexity is controlled at runtime by an adaptive budget (layer cost, stop count, blend complexity, device class).
- On budget excess the engine simplifies deterministically (lowest priority first) while preserving contrast with the active palette.
- Desktop and Android may use different default budgets; the same composition data is used.

## Performance & safety rules

- No large base64 images as background.
- No network-loaded background assets.
- No heavy continuous animation.
- Limit filter/shadow application on large areas (especially Android).
- Deterministic: no random noise that changes on re-render.
- No raw CSS strings or executable code from imported data (Effect Registry security contract).

## Surfaces vs background

Background = note canvas only.  
Surfaces = elevated regions (blocks, code, Callouts, etc.) owned by the Palette System. Surfaces have their own contrast requirements against their content.

## Effects

Subtle shadows, radii, limited opacity allowed via palette surfaces or background modifiers.  
Any effect that reduces readability below WCAG thresholds is forbidden.
