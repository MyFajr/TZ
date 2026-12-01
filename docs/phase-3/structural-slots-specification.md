# Structural Slots Specification

Structural elements of a note do **not** receive semantic class IDs. They are first-class visual slots.

## Covered slots

1. **Typography**
   - Paragraph / body text
   - Muted / secondary text
   - H1–H6 (size, weight, color, spacing, wrap behavior)

2. **Code**
   - Inline code
   - Fenced code blocks (with/without language)
   - Indented code blocks
   - Syntax token roles (see dedicated document)

3. **Mermaid**
   - Container, nodes, edges, labels, subgraphs (see mermaid-styling-contract.md)

4. **Tables**
   - Overall table surface (transparent or subtle)
   - Header text vs body text
   - **Prohibited:** background fill of individual cells, rows or columns
   - Horizontal scroll on narrow viewports

5. **Lists & tasks**
   - Unordered / ordered / nested
   - Checkbox checked / unchecked

6. **Blockquote** (Markdown)
   - Distinct from semantic `st-qt`

7. **Links**
   - Default, visited (if detectable), hover/focus states

8. **Math**
   - Inline and block (KaTeX/MathJax output styling within safe limits)

9. **Images & captions**

10. **Horizontal rules**

11. **Standard Obsidian Callouts** (see callout-mapping.md)

12. **Nested combinations**
    - Code inside Callout, list inside Callout, table inside Callout, etc.

13. **Unknown / unsupported**
    - Graceful degradation; content remains readable.

Each slot defines: required tokens, inheritance, fallback, and at least one test fixture example.