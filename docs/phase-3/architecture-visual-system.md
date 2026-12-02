# Visual System Architecture (Phase 3)

**Status:** Updated for Stage 3 Extension (independent Palette / Background systems).  
**Supersedes:** previous statements that embedded background layers inside the palette and limited them to 1–4 layers (see ADR-004, now Superseded).

## 1. Layer model

```
Semantic contract (Stage 2, immutable)
        ↓
Visual model (roles, slots, tokens — this stage)
        ↓
┌─────────────────────┬──────────────────────┐
│  Palette data       │  Background data     │
│  (schema v2.0)      │  (schema v1.0)       │
│  content appearance │  note canvas only    │
└─────────────────────┴──────────────────────┘
        ↓                       ↓
   independent validation & pairing (contrast on the pair)
        ↓
Appearance adapter / renderer (Stage 4)
  - Palette applicator
  - Background applicator
  - shared Effect Engine / Registry
        ↓
Obsidian Reading View / Live Preview (platform)
```

**Forbidden directions:** Visual model must not modify semantic registry. Palette and Background must not embed arbitrary CSS or executable code. Renderer must not rewrite Markdown source.

## 2. Independent systems (ADR-007)

- **Palette System** owns colours and visual parameters of content (text, 30 semantic classes, typography, surfaces, borders, standard Callouts, code, structural slots). It MUST NOT contain note background layers or a mandatory link to a specific background.
- **Background System** owns only the note canvas (baseColor, composition of layers/effects, fallback, capabilities). It MUST NOT contain semanticRoles, typography or callout styles.
- Selection, versioning, catalogues and lifecycle are independent. Changing one MUST NOT reset the other.

## 3. Module boundaries (aligned with existing modular monolith)

- `core/visual-model/` (future pure types & contracts) — no Obsidian imports
- `core/palette/` (schema types, validation pure functions)
- `core/background/` (background schema, composition validation)
- `core/effects/` (Effect Registry, providers, render-plan)
- `platform/obsidian/` (adapters only in Stage 4)
- Features remain vertical; no circular deps

## 4. CSS delivery strategy (contract for Stage 4)

- Namespace: `--esds-*` custom properties
- Scope: applied only inside notes that are under ESDS control
- No global selectors that affect ordinary notes
- No reliance on `.theme-light` / `.theme-dark` for palette or background values
- Variables set at note or container level; components consume them

## 5. Theme invariance

Palette and Background values are absolute. Changing Obsidian theme or OS theme must leave the rendered note visually identical. This is an acceptance criterion.

## 6. Background composition model (replaces former 1–4 layer hard limit)

- Background is an independent object (`esds-background`).
- Composition is an ordered list of LayerDescriptors supplied by the Effect Registry (ADR-008).
- Core primitives: solid, linear, radial, conic (+ repeating variants).
- Higher-level compositions (Mesh, Aurora, Nebula, …) are built from primitives/providers; they are not new CSS primitives.
- Complexity is controlled by a **runtime budget** and progressive simplification (ADR-009), not by a schema hard limit of four layers.
- Mandatory `fallback` (solid or simple gradient) that preserves contrast with the active palette.

## 7. Reading View vs Live Preview

- Reading View: post-processor / DOM decoration after Markdown render
- Live Preview: CodeMirror 6 decorations / editor extensions (Stage 4)
- Same visual model; different adapters. Specs do not assume identical DOM.

## 8. Mermaid & Callouts

- Mermaid: style the output of the built-in renderer only. No replacement, no re-init.
- Callouts: only standard Obsidian types + aliases. No custom decorative system of 32 types.

## 9. Related ADRs

- ADR-003: Palette independence & theme invariance
- ADR-004: Four-layer background model — **Superseded**
- ADR-005: CSS namespace & scoping
- ADR-006: Reading View / Live Preview boundary
- ADR-007: Independent Palette System and Background System
- ADR-008: Extensible Effect Registry
- ADR-009: Runtime Budget and Progressive Enhancement
