# 2ESDS Phase 3 — Architecture of Palettes, Backgrounds and Visual Effects

**Status:** Stage 3 Extension (independent Palette / Background systems + extensible Effect Registry) integrated.  
**Next gate:** Owner review → explicit acceptance. Stage 4 must not start before acceptance.

## Contents

| Path | Purpose |
|------|---------|
| WORKLOG.md | Execution log, decisions, limitations (updated for 3.10–3.18) |
| baseline-report.md | 3.0 baseline |
| traceability-matrix.md | Requirement → artifact mapping |
| architecture-visual-system.md | Visual architecture (updated for independent Palette / Background systems) |
| **palette-background-effects-builder-spec.md** | **Authoritative extension** — independent systems, Effect Registry, budgets, migration, security |
| **schemas/palette-schema-v2.md** | Palette Schema v2.0 (no embedded background) |
| **schemas/background-schema-v1.md** | Independent Background Schema v1.0 |
| **schemas/effect-registry-contract.md** | Extensible Effect Provider / Registry contract |
| palette-schema-v1.md | Legacy schema (superseded; background was embedded) |
| token-dictionary.md | Token naming & meaning |
| semantic-visual-mapping-v1.md | 30/30 class → visual roles |
| structural-slots-specification.md | Headings, tables, lists, … |
| code-styling-and-syntax-tokens.md | Inline/block code + syntax roles |
| mermaid-styling-contract.md | Built-in Mermaid only |
| callout-mapping.md | Standard Obsidian Callouts |
| accessibility-contrast-specification.md | WCAG pairs & rules |
| background-and-effects-constraints.md | Background composition, effects, capabilities and performance |
| poc-report.md | POC results and compatibility |
| stage-4-adapter-contract.md | Binding interface for Stage 4 |
| **stage-4-handoff-extension.md** | Handoff notes for the extension (two systems + Effect Engine) |
| stage-4-handoff.md | Original handoff summary |
| acceptance-checklist.md | Original gate checklist |
| **acceptance-checklist-extension.md** | PBE-01…PBE-25 acceptance evidence for the extension |
| fixtures/palettes/ | Palette Schema v2 fixtures (exactly 30 `st-xx` roles) |
| fixtures/backgrounds/ | Independent background fixtures + budget simplification notes |
| fixtures/effects/ | Effect Registry fixtures (extension provider + unknown providerId) |
| fixtures/migration/ | Legacy Schema v1 fixtures and migration samples (not current layer-limit tests) |
| adr/ | Architecture Decision Records |

## ADRs (extension)

| ADR | Status | Summary |
|-----|--------|---------|
| ADR-003 | Accepted | Theme invariance |
| ADR-004 | **Superseded** | Old 1–4 layer model |
| ADR-005 | Accepted | CSS namespace |
| ADR-006 | Accepted | Reading vs Live Preview |
| **ADR-007** | Accepted | Independent Palette System and Background System |
| **ADR-008** | Accepted | Extensible Effect Registry |
| **ADR-009** | Accepted | Runtime Budget and Progressive Enhancement |

## Required reading order

1. Read this README and WORKLOG for the latest branch/status.
2. Read **palette-background-effects-builder-spec.md** first. Its explicit decisions supersede conflicting Stage 3 statements about an embedded palette background and a fixed 1–4 layer maximum.
3. Read ADR-007, ADR-008, ADR-009 and the new schemas.
4. Review fixtures (valid / invalid / migration) and `acceptance-checklist-extension.md`.
5. Use Stage 2 as the source of truth for the exact 30 semantic classes; do not redesign Stage 2.

## Execution boundary

Stage 3 remains documentation, schemas, fixtures, architectural decisions, compatibility evidence and handoff. Do not implement the production effect engine, Obsidian UI, storage/library or renderer in this stage. Do not modify the MyFajr/2esds production repository.

## Acceptance

Extension integrated (sub-stages 3.10–3.18). All 25 criteria PBE-01…PBE-25 have documentary evidence. Real Obsidian Desktop/Android runtime checks remain NOT VERIFIED until actually performed.
