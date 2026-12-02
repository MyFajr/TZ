# 2ESDS Phase 3 — Architecture of Palettes, Backgrounds and Visual Effects

**Status:** Original visual specification is under owner review; the independent palette/background and extensible-effects extension is now required before Stage 3 can be accepted.  
**Next gate:** Integrate and verify the Stage 3 Extension → owner review → explicit acceptance. Stage 4 must not start before acceptance.

## Contents

| Path | Purpose |
|------|---------|
| WORKLOG.md | Execution log, decisions, limitations |
| baseline-report.md | 3.0 baseline |
| traceability-matrix.md | Requirement → artifact mapping |
| architecture-visual-system.md | Visual architecture; update to the independent-system model |
| palette-schema-v1.md | Legacy schema; background is embedded and this format is superseded by the extension |
| palette-background-effects-builder-spec.md | **New authoritative extension:** independent palette/background systems, extensible effect constructor, schemas, migration, compatibility, security, Stage 4 contract and Grok execution instructions |
| token-dictionary.md | Token naming & meaning |
| semantic-visual-mapping-v1.md | 30/30 class → visual roles |
| structural-slots-specification.md | Headings, tables, lists, … |
| code-styling-and-syntax-tokens.md | Inline/block code + syntax roles |
| mermaid-styling-contract.md | Built-in Mermaid only |
| callout-mapping.md | Standard Obsidian Callouts |
| accessibility-contrast-specification.md | WCAG pairs & rules |
| background-and-effects-constraints.md | Background composition, effects, capabilities and performance; update per extension |
| poc-report.md | POC results and compatibility |
| stage-4-adapter-contract.md | Binding interface for Stage 4; update for separate renderers |
| stage-4-handoff.md | Handoff summary; update after extension integration |
| acceptance-checklist.md | Gate 3.9 plus new extension acceptance criteria |
| fixtures/palettes/ | Legacy and new palette fixtures; separate from background fixtures |
| fixtures/backgrounds/ | Independent background and effects fixtures; to be added during extension integration |

## Required reading order

1. Read this README and WORKLOG for the latest branch/status.
2. Read **palette-background-effects-builder-spec.md** first. Its explicit decisions supersede conflicting Stage 3 statements about an embedded palette background and a fixed 1–4 layer maximum.
3. Read the updated architecture, ADRs, schemas, fixtures and Stage 4 adapter contract after the extension is integrated.
4. Use Stage 2 as the source of truth for the exact 30 semantic classes; do not redesign Stage 2.

## Execution boundary

Stage 3 remains documentation, schemas, fixtures, architectural decisions, compatibility evidence and handoff. Do not implement the production effect engine, Obsidian UI, storage/library or renderer in this stage. Do not modify the MyFajr/2esds production repository.

## Acceptance

The original Stage 3 documentation is not sufficient by itself after the owner's new decision. The independent systems, extensibility contract, migration path, adaptive runtime budgets, security requirements and new acceptance checklist must be integrated and reviewed. Real Obsidian Desktop/Android runtime checks remain NOT VERIFIED until actually performed.