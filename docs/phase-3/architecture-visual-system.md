# Visual System Architecture (Phase 3)

## 1. Layer model

```
Semantic contract (Stage 2, immutable)
        ↓
Visual model (roles, slots, tokens — this stage)
        ↓
Palette data (concrete values, schema v1)
        ↓
Palette validation (schema + contrast + rules)
        ↓
Appearance adapter / renderer (Stage 4)
        ↓
Obsidian Reading View / Live Preview (platform)
```

**Forbidden directions:** Visual model must not modify semantic registry. Palette must not embed arbitrary CSS. Renderer must not rewrite Markdown source.

## 2. Module boundaries (aligned with existing modular monolith)

- `core/visual-model/` (future pure types & contracts) — no Obsidian imports
- `core/palette/` (schema types, validation pure functions)
- `platform/obsidian/` (adapters only in Stage 4)
- Features remain vertical; no circular deps

## 3. CSS delivery strategy (contract for Stage 4)

- Namespace: `--esds-*` custom properties
- Scope: applied only inside notes that are under ESDS control (exact activation rule defined in Stage 4 contract)
- No global selectors that affect ordinary notes
- No reliance on `.theme-light` / `.theme-dark` for palette values
- Variables set at note or container level; components consume them

## 4. Theme invariance

Palette values are absolute. Changing Obsidian theme or OS theme must leave the rendered note visually identical. This is an acceptance criterion, not an optional nice-to-have.

## 5. Background model (four layers)

A palette declares an ordered list of up to four background layers. Each layer has:
- `type`: solid | linear-gradient | radial-gradient | soft-spot | (limited geometric)
- parameters (colors, stops, positions, opacity)
- optional blend mode (restricted set)

Renderer composites layers back-to-front. Android may collapse to a simplified 1–2 layer fallback that preserves identity and contrast.

## 6. Reading View vs Live Preview

- Reading View: post-processor / DOM decoration after Markdown render
- Live Preview: CodeMirror 6 decorations / editor extensions (Stage 4)
- Same visual model; different adapters. Specs do not assume identical DOM.

## 7. Mermaid & Callouts

- Mermaid: style the output of the built-in renderer only. No replacement, no re-init.
- Callouts: only standard Obsidian types + aliases. No custom decorative system.

## 8. Related ADRs

- ADR-003: Palette independence & theme invariance
- ADR-004: Four-layer background model
- ADR-005: CSS namespace & scoping
- ADR-006: Reading View / Live Preview boundary