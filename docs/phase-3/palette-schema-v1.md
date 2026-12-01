# Palette Schema v1

**Status:** Draft for Stage 3 acceptance  
**Schema version:** `1.0`  
**Date:** 2026-12-02

## 1. Top-level structure

```json
{
  "schemaVersion": "1.0",
  "id": "string (stable machine id)",
  "name": "string (display name)",
  "description": "string?",
  "author": "string?",
  "paletteVersion": "string (semver of this design)",
  "metadata": { ... },
  "background": { ... },
  "typography": { ... },
  "surfaces": { ... },
  "borders": { ... },
  "spacing": { ... },
  "semanticRoles": { ... },
  "structural": { ... },
  "code": { ... },
  "mermaid": { ... },
  "callouts": { ... },
  "effects": { ... },
  "accessibility": { ... }
}
```

Unknown major `schemaVersion` → reject.  
Unknown optional fields → ignore with warning (forward-compatible minor).

## 2. Color representation

All colors are normalized to one of:
- `#RRGGBB` or `#RRGGBBAA`
- `rgba(r,g,b,a)` with r/g/b 0-255, a 0-1
- named token reference `"$token.path"` (resolved inside the same palette)

Arbitrary CSS color functions or `var(--obsidian-*)` are rejected.

## 3. Background (1–4 layers)

```json
"background": {
  "layers": [
    {
      "type": "solid" | "linear-gradient" | "radial-gradient" | "soft-spot",
      "color": "<color>",
      "opacity": 0.0-1.0,
      "params": { }
    }
  ],
  "fallback": { "type": "solid", "color": "<color>" }
}
```

- `layers` length 1–4, ordered back → front.
- `fallback` mandatory; used on constrained devices or when layers cannot be rendered.

## 4. Typography (excerpt)

- `text.primary`, `text.secondary`, `text.muted`
- `heading.h1` … `heading.h6` (size, weight, lineHeight, color, margin)
- Font family stacks must include system fallbacks; no remote font loading.

## 5. Surfaces

Roles: `note`, `block`, `nested`, `code`, `callout`, `table`, `neutral`, `accent`.

Each surface: background color/token, optional border reference, contrast requirements against text.

## 6. Semantic roles

Object keyed by the exact 30 semantic IDs (`st-pr`, `st-wa`, …).  
Each entry may specify:
- `textColor`
- `surface` (reference or inline)
- `accent`
- `marker` (optional decorative cue)
- inheritance from a base role is explicit, never magical.

## 7. Structural slots

Covered under `structural` and dedicated sections (`code`, `mermaid`, `callouts`).  
Headings, paragraphs, lists, tables, links, math, images are all first-class slots with their own token sets.  
No semantic ID is invented for them.

## 8. Code

```json
"code": {
  "inline": { "text", "background", "border", "radius", "font" },
  "block": { "text", "background", "border", "radius", "padding", "font", "lineHeight" },
  "syntax": {
    "default": "...",
    "comment": "...",
    "keyword": "...",
    "string": "...",
    "number": "...",
    "function": "...",
    "type": "...",
    "operator": "...",
    "punctuation": "...",
    "invalid": "..."
    /* additional language-agnostic roles as needed */
  }
}
```

## 9. Validation rules (summary)

- Required fields present.
- Colors parseable and within allowed formats.
- Layer count between 1 and 4 inclusive (0 and >4 rejected).
- All 30 semantic IDs present or explicitly inherit.
- Contrast pairs (defined in accessibility section) meet WCAG 2.2 AA or documented exception.
- No raw CSS strings that could inject selectors or properties outside the token model.

## 10. Fixtures

See `fixtures/palettes/`:
- `valid-minimal.json` (1 layer)
- `valid-four-layers.json` (4 layers)
- `invalid-zero-layers.json` (0 layers — rejected)
- `invalid-too-many-layers.json` (>4 layers — rejected)
- `invalid-bad-color.json`