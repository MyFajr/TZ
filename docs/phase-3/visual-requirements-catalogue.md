# Visual Requirements Catalogue (3.1)

Compiled from Product Specification v1.1 and Stage 3 TZ.

## Semantic visual roles
All 30 approved IDs must have a visual role (text, surface, accent, marker). See semantic-visual-mapping-v1.md.

## Structural slots (no semantic ID)
- H1–H6, body, muted
- Inline code, fenced code, indented code, syntax tokens
- Mermaid diagrams
- Tables (no cell fills)
- Lists, tasks/checkboxes
- Blockquote
- Links
- Math (inline/block)
- Images + captions
- Horizontal rules
- Standard Callouts
- Nested combinations

## Background
- Four color layers + mandatory fallback
- Distinct identity per palette
- Android simplified fallback

## Cross-cutting
- Theme invariance
- WCAG 2.2 AA contrast
- Scoped CSS
- No Markdown mutation
- Performance on Android
- Safe Mermaid and Callout integration

All items traced in traceability-matrix.md.