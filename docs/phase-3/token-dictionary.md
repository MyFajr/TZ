# Token Dictionary (Phase 3)

Tokens are the single source of visual values. Naming is semantic, not color-name based.

## Primitive tokens
Raw values defined inside a palette (colors, sizes, radii, opacities).

## Semantic / design tokens
- `color.text.primary`
- `color.text.secondary`
- `color.text.muted`
- `color.bg.note` (resolved from the active independent Background object; not from the palette)
- `color.surface.block`
- `color.surface.code`
- `color.surface.callout`
- `color.border.default`
- `color.accent.warning`
- `color.accent.success`
- … (full set in schema)

## Slot / component tokens
- `slot.heading.h1.size`
- `slot.heading.h1.weight`
- `slot.code.inline.bg`
- `slot.code.syntax.keyword`
- `slot.mermaid.node.fill`
- `slot.callout.note.bg`
- etc.

## CSS variable mapping (Stage 4 contract)

| Token path | CSS custom property |
|------------|---------------------|
| color.text.primary | `--esds-text-primary` |
| color.bg.note | `--esds-bg-note` |
| color.surface.block | `--esds-surface-block` |
| slot.code.syntax.keyword | `--esds-code-keyword` |
| … | `--esds-*` |

Exact mapping table is part of Stage 4 adapter contract; Stage 3 defines the token names and meaning.