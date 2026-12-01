# Mermaid Styling Contract

## Boundary (non-negotiable)

- Style only the SVG/HTML produced by Obsidian’s built-in Mermaid renderer.
- Do **not** register a competing Markdown processor for `mermaid`.
- Do **not** call global `mermaid.initialize()` or replace the renderer.
- Do **not** rewrite the source Mermaid code inside the note.

## Visual roles to support

- Diagram container / surface
- Background
- Text (general)
- Node fill, node text, node border
- Edge / line (primary & secondary)
- Arrow heads
- Edge labels
- Subgraph / cluster
- Accent / state (if exposed)

## Diagram types to verify
flowchart, sequence, class, state, ER, gantt, pie, mindmap (if available in the Obsidian Mermaid version under test).

## Technical notes

- Prefer CSS custom properties and selectors on the rendered SVG.
- Inline styles set by Mermaid may have higher specificity; document limitations.
- Overflow and scaling on Android must remain usable.
- Syntax errors in Mermaid source must not crash the note or the plugin.

## Fallback
If a visual parameter cannot be safely applied, leave the built-in appearance and record the limitation.