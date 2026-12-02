# Stage 4 Handoff

**Status:** Updated for Stage 3 Extension.  
See also `stage-4-handoff-extension.md` for the focused extension notes.

## What is delivered

Complete visual contract for 2ESDS:

- **Palette Schema v2.0** — content appearance only (no embedded background)
- **Background Schema v1.0** — independent note canvas
- **Effect Registry contract** — extensible providers, structured descriptors, safe CSS emission
- Semantic visual mapping 30/30
- Structural slots (headings, code, tables, lists, Mermaid, Callouts, …)
- Accessibility & contrast rules (evaluated on the Palette × Background pair)
- Theme-invariance guarantee
- CSS namespace `--esds-*` and scoping rules
- Runtime budget / progressive enhancement policy (ADR-009)
- Explicit Stage 4 adapter contract (inputs, outputs, lifecycle, cleanup, performance)
- Implementation backlog
- Test fixtures (palette, background, migration, negative) and acceptance criteria (PBE-01…PBE-25)

## What Stage 4 must implement

1. Pure validation & token resolution for both Palette and Background (no Obsidian dependency).
2. Independent Palette applicator and Background applicator.
3. Shared Effect Engine / Registry (at least `esds.core`; extension points for additional providers).
4. Reading View adapter and Live Preview / CodeMirror 6 adapter.
5. Clean switch and unload of palette and of background independently.
6. Mermaid & Callout styling within safe CSS limits.
7. Runtime budget enforcement and Android/Desktop progressive simplification.
8. Migration of legacy Palette Schema v1.0 (extract embedded background).
9. Tests against the fixtures and contrast matrix.

## What Stage 4 must NOT do

- Re-introduce background inside the palette schema.
- Restore a schema-level hard limit of 1–4 layers.
- Invent new semantic class IDs.
- Introduce Light/Dark auto-switching of palette or background values.
- Replace Mermaid renderer.
- Rewrite Markdown source.
- Add the 32 excluded decorative Callouts.
- Rely on Obsidian theme variables for palette or background colours.
- Accept raw CSS or executable code from imported effect data.

## Recommended first actions for Stage 4

1. Add `core/palette`, `core/background`, `core/effects` and `core/visual-model` pure modules matching the schemas and registry contract.
2. Implement validators + unit tests on the provided fixtures (including migration and negative cases).
3. Implement CSS variable / background-image applicator with full cleanup.
4. Wire Reading View adapter first, then Live Preview.
5. Run theme-invariance and real Android/Desktop checks early (currently NOT VERIFIED).

## Contact / continuation

All artifacts live under `docs/phase-3/` in the TZ repository (branch `docs/phase-3-effects-builder-spec`).  
WORKLOG contains the full execution history and residual limitations.
