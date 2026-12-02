# ADR-007: Independent Palette System and Background System

**Status:** Accepted  
**Date:** 2026-12-02  
**Supersedes:** parts of Palette Schema v1.0 that embedded `background` inside palette; related statements in architecture-visual-system.md and ADR-004 that treated background as a palette-owned 1–4 layer object.

## Context

Previous Stage 3 model treated note background as a nested field of a palette (`background.layers` 1–4). This created tight coupling: switching palette changed background, catalogues were mixed, and extensibility of visual effects was limited by the closed 1–4 layer contract.

Owner decision (Stage 3 Extension, 2026-12-02) requires two independent visual systems that share a common extensible Effect Engine.

## Decision

1. **Palette System** owns colours and visual parameters of content: text, 30 semantic classes, typography, surfaces, borders, standard Obsidian Callouts, code, structural slots (within existing constraints). Palette MUST NOT contain note background layers, gradient canvas definitions, or a mandatory link to a specific background.
2. **Background System** owns only the note canvas: baseColor, composition of layers/effects, fallback, capabilities, accessibility profile for pairing. Background MUST NOT contain semanticRoles, typography, callout styles or table fills.
3. Selection, versioning, catalogues, validation and lifecycle of Palette and Background are independent. Changing one MUST NOT reset or mutate the other.
4. Both systems consume a shared **Effect Registry / Effect Engine** for primitives and compositions.
5. Schema versions and object IDs are separate (`esds-palette` vs `esds-background`).
6. Migration path from legacy Palette Schema v1.0 (with embedded background) is mandatory; migrator extracts background into a standalone `esds-background` object.

## Consequences

- New schemas: Palette Schema v2.0 (no background field), Background Schema v1.0.
- ADR-004 (four-layer maximum) is marked **Superseded**.
- Architecture, Stage 4 handoff, fixtures and acceptance criteria must treat the two systems as first-class citizens.
- Runtime budget and progressive simplification apply primarily to Background composition; Palette remains relatively lightweight.

## Related

- ADR-008 (Effect Registry)
- ADR-009 (Runtime Budget)
- palette-schema-v2.md, background-schema-v1.md
- palette-background-effects-builder-spec.md §§4–5
