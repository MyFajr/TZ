# Stage 4 Adapter Contract (Handoff)

## Purpose

This document is the binding interface between the Phase 3 visual model and the Phase 4 appearance engine.

## Inputs to the renderer

1. Active palette object (validated against schema v1).
2. Semantic markup already present in the note (the 30 class IDs).
3. Structural DOM context (Reading View HTML or Live Preview CodeMirror state).

## Outputs

- Scoped CSS custom properties (`--esds-*`) and/or CSS classes applied only inside ESDS-managed containers.
- Optional CodeMirror decorations for Live Preview.
- **Never** modification of the underlying Markdown source or frontmatter.

## Lifecycle (must be implemented)

1. Plugin load → prepare adapters.
2. Palette activation / change → compute token values → apply to open notes → clear previous values.
3. Note open / become active → apply current palette.
4. View mode switch (Reading ↔ Live Preview) → re-apply via correct adapter.
5. Note close / plugin unload → full cleanup of styles, listeners, decorations.
6. Failure / invalid palette → safe fallback (readable default, no crash).

## Adapters

- **ReadingViewAdapter**: post-processor or equivalent official API.
- **LivePreviewAdapter**: CodeMirror 6 extension / decoration set.
- Shared pure functions: palette → token map, token map → CSS variable declarations.

## Performance budgets (initial)

- Palette switch on a typical educational note < 100 ms perceived.
- No jank while typing in Live Preview.
- Memory: no unbounded accumulation of style elements or observers.

## Diagnostics

- Optional debug flag to log applied palette id, schema version, and any fallback activations.
- Never log note content.

## Implementation backlog (Stage 4)

1. Pure palette validator + token resolver (unit-testable).
2. CSS variable applicator with clean remove.
3. Reading View adapter.
4. Live Preview adapter.
5. Mermaid & Callout post-style hooks (within safe CSS).
6. Theme-invariance automated or manual test suite.
7. Android performance pass with runtime-budget simplification and mandatory fallback (ADR-009).
8. Integration tests against the visual fixtures produced in Stage 3.

## Acceptance for Stage 4 start

Stage 4 may begin when this contract + all Phase 3 artifacts are accepted by the owner. No further invention of token names, independent system boundaries, Effect Registry contract, or semantic mapping is required.