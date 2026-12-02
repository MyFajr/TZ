# Background Schema v1.0

**Status:** Accepted for Stage 3 Extension  
**Schema version:** `1.0`  
**Type:** `esds-background`  
**Date:** 2026-12-02  

## 1. Purpose

Describes only the note canvas (ESDS container background). Independent of any palette.

## 2. Top-level structure

```json
{
  "schemaVersion": "1.0",
  "type": "esds-background",
  "id": "string (stable machine id)",
  "name": "string",
  "description": "string?",
  "author": "string?",
  "backgroundVersion": "string (semver of this design)",
  "metadata": { },
  "baseColor": "<normalized color>",
  "composition": {
    "layers": [ /* LayerDescriptor */ ]
  },
  "fallback": {
    "type": "solid",
    "color": "<normalized color>"
  },
  "capabilities": [ "string" ],
  "accessibilityProfile": { },
  "migration": { }
}
```

## 3. LayerDescriptor (conceptual)

```json
{
  "id": "stable-layer-id",
  "providerId": "esds.core" | "esds.mesh" | "...",
  "effectType": "linear" | "radial" | "conic" | "solid" | "mesh" | "aurora" | "...",
  "params": { /* structured, provider-specific */ },
  "opacity": 0.0-1.0,
  "blendMode": "normal" | "multiply" | "screen" | "...",
  "order": 0,
  "priority": 100,
  "fallback": { /* optional simpler descriptor */ }
}
```

- `order` defines paint order (higher = closer to user, matching CSS multiple-background convention).
- `priority` is used by the runtime budget simplifier (lower priority dropped first).
- No raw CSS strings. No executable code.

## 4. Gradient primitives (core provider)

Supported by `esds.core`:

- linear / repeating-linear
- radial / repeating-radial
- conic / repeating-conic
- solid

Common parameters (where applicable):
- stops: array of `{ "color": "...", "position": number }`
- angleDeg / fromAngleDeg
- position (normalized x/y)
- shape (circle | ellipse)
- opacity, blendMode, order, priority, fallback

Stops are typed objects, not free-form CSS strings. Equal positions are allowed (hard edges). Order of stops is preserved.

## 5. Composition vs preset

A composition is an ordered list of LayerDescriptors.  
Presets (Mesh, Aurora, Nebula, Prism, …) are convenient named combinations of the same primitives; they are **not** new CSS primitives and are not hard-coded into the core schema.

## 6. Forbidden content

Background MUST NOT contain:
- semanticRoles
- typography
- callout styles
- table cell/row/column fills
- any dependency on a concrete palette id (pairing is done at application time)

## 7. Validation

- Unknown major schemaVersion → reject
- Unknown providerId / major apiVersion → mark composition unsupported or apply fallback
- Missing fallback → reject
- Raw CSS or script → reject (security)

## 8. Runtime

Renderer applies adaptive budget (ADR-009). Same data may render differently on Desktop vs Android; visual identity and contrast with the active palette must be preserved as far as the budget allows.
