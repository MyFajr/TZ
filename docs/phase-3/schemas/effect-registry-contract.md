# Effect Registry Contract

**Status:** Accepted  
**Date:** 2026-12-02  

## 1. Goal

Allow new visual effects and compositions to be added without changing the core Palette Schema or Background Schema.

## 2. Provider interface (conceptual)

```ts
interface EffectProvider {
  providerId: string;          // e.g. "esds.core", "esds.mesh"
  apiVersion: string;          // semver
  capabilities: string[];      // e.g. ["linear", "radial", "conic", "mesh-v1"]
  validate(params: unknown): ValidationResult;
  buildRenderPlan(params: unknown, ctx: RenderContext): RenderPlan;
  getFallback(params: unknown): LayerDescriptor | null;
}
```

- `validate` returns structured errors; never throws opaque exceptions into the host.
- `buildRenderPlan` returns an ordered list of CSS-safe layer descriptors (colours, stops, geometry, opacity, blend). No raw user CSS, no URLs, no scripts.
- Host registers providers at startup; unknown providerId is rejected or reduced via fallback.

## 3. RenderPlan

Ordered list of layer contributions that the CSS emitter can turn into `background-image`, `background-blend-mode`, etc. Order matches CSS multiple-backgrounds (first = topmost).

## 4. Security rules

- No network requests from effect data.
- No `eval`, Function constructor, or dynamic script.
- No arbitrary CSS strings from imported files.
- Only values that pass the provider’s own schema and the host’s colour / range validators are emitted.

## 5. Extensibility guarantee

Adding a new provider or a new preset that uses existing providers MUST NOT require a major bump of Palette Schema or Background Schema, as long as the descriptor shape remains compatible.

## 6. Example core providers

- `esds.core` — linear, radial, conic, repeating variants, solid
- `esds.mesh` (example extension) — multi-spot radial composition
- Future: `esds.aurora`, `esds.nebula`, etc.

## 7. Negative cases (must be rejected)

- providerId unknown and no fallback
- params containing raw CSS (`"background: url(...)"`)
- executable fields
- colour values outside allowed formats

## 8. Related fixtures

- `fixtures/effects/valid-third-party-provider-mesh.json` — valid composition using extension provider `esds.mesh` with core fallback on the layer.
- `fixtures/effects/invalid-unknown-provider.json` — unknown `providerId`; must not be executed; host rejects or marks unsupported.
