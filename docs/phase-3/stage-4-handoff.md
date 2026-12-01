# Stage 4 Handoff

## What is delivered

Complete visual contract for 2ESDS:

- Palette Schema v1 (structure, tokens, validation, four-layer background)
- Semantic visual mapping 30/30
- Structural slots (headings, code, tables, lists, Mermaid, Callouts, …)
- Accessibility & contrast rules
- Theme-invariance guarantee
- CSS namespace `--esds-*` and scoping rules
- Explicit Stage 4 adapter contract (inputs, outputs, lifecycle, cleanup, performance)
- Implementation backlog
- Test fixtures and acceptance criteria

## What Stage 4 must implement

1. Pure validation & token resolution (no Obsidian dependency).
2. Reading View adapter.
3. Live Preview / CodeMirror 6 adapter.
4. Clean palette switch and unload.
5. Mermaid & Callout styling within safe CSS limits.
6. Android layer fallback and performance verification.
7. Tests against the fixtures and contrast matrix.

## What Stage 4 must NOT do

- Invent new semantic class IDs.
- Introduce Light/Dark auto-switching.
- Replace Mermaid renderer.
- Rewrite Markdown source.
- Add the 32 excluded decorative Callouts.
- Rely on Obsidian theme variables for palette colors.

## Recommended first actions for Stage 4

1. Add `core/palette` and `core/visual-model` pure modules matching the schema.
2. Implement JSON Schema (or equivalent) validator + unit tests on the provided fixtures.
3. Implement CSS variable applicator with full cleanup.
4. Wire Reading View adapter first (simpler DOM), then Live Preview.
5. Run theme-invariance and Android checks early.

## Contact / continuation

All artifacts live under `docs/phase-3/` in the TZ repository (branch `docs/phase-3-visual-system-spec` or successor).  
WORKLOG contains the full execution history and residual limitations.