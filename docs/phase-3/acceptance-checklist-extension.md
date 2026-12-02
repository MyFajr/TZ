# Stage 3 Extension — Acceptance Checklist (PBE-01 … PBE-25)

**Date:** 2026-12-02  
**Branch target:** docs/phase-3-effects-builder-spec  
**Scope:** Documentation, schemas, ADRs, fixtures, contracts only. No production code of 2ESDS.

| ID | Requirement | Status | Evidence |
|----|-------------|--------|----------|
| PBE-01 | Palette and Background are independent systems | PASS | ADR-007; palette-schema-v2.md (no background field); background-schema-v1.md |
| PBE-02 | Palette does not embed note background / layers / backgroundId | PASS | palette-schema-v2.md §2 Forbidden fields; fixture valid-palette-v2-minimal.json |
| PBE-03 | Background does not contain semanticRoles / typography / callouts | PASS | background-schema-v1.md §6; fixture valid-background-multi-layer.json |
| PBE-04 | Selection of palette and background is independent | PASS | ADR-007 decision 3; WORKLOG 3.10 |
| PBE-05 | No dependency on Obsidian / OS theme | PASS | ADR-007 + existing ADR-003; schema colour rules forbid theme variables |
| PBE-06 | Linear / Radial / Conic supported | PASS | background-schema-v1.md §4; effect-registry-contract.md |
| PBE-07 | All three repeating variants provided for | PASS | background-schema-v1.md §4 (repeating-linear/radial/conic) |
| PBE-08 | 15 starter compositions per family documented | PASS | Main TZ §§8.1–8.3 (catalogue retained as non-closed list) |
| PBE-09 | Mesh / Aurora / Nebula treated as compositions, not new CSS primitives | PASS | background-schema-v1.md §5; ADR-008 |
| PBE-10 | Effects added via extensible Effect Registry | PASS | ADR-008; effect-registry-contract.md; fixtures/effects/valid-third-party-provider-mesh.json |
| PBE-11 | New preset does not require core schema major change | PASS | ADR-008 decision 4; effect-registry-contract.md §5 |
| PBE-12 | No raw CSS / no code execution from imported files | PASS | effect-registry-contract.md §4; fixtures/backgrounds/invalid-raw-css.json; fixtures/effects/invalid-unknown-provider.json |
| PBE-13 | Old 1–4 layer limit removed from active schema | PASS | ADR-004 marked Superseded; ADR-009; multi-layer fixture |
| PBE-14 | Catalogues not limited by fixed product numbers (25/50) | PASS | Main TZ §0; architecture statements in ADR-007/008 |
| PBE-15 | Performance controlled by runtime budget + fallback | PASS | ADR-009; valid-complex-budget-composition.json; expected-budget-simplification-low.md |
| PBE-16 | Layer order formally defined and testable | PASS | background-schema-v1.md LayerDescriptor.order; multi-layer fixture |
| PBE-17 | Contrast checked for Palette × Background pair | PASS | palette-schema-v2.md §7; background accessibilityProfile; accessibility-contrast-specification.md (retained) |
| PBE-18 | Migration path from Palette Schema v1.0 exists | PASS | palette-schema-v2.md §8; fixtures/migration/* (incl. legacy-v1-layer-limits/) |
| PBE-19 | Desktop / Android and both Obsidian modes considered | PASS | ADR-009; compatibility notes; real checks marked NOT VERIFIED |
| PBE-20 | All 30 semantic IDs preserved | PASS | palette-schema-v2.md §4; no changes to Stage 2 |
| PBE-21 | No new semantic IDs and no 32 decorative Callouts | PASS | palette-schema-v2.md §§4–5; search of new documents |
| PBE-22 | Tables still without cell/row/column background fills | PASS | palette-schema-v2.md §6; background-schema-v1.md §6 |
| PBE-23 | README, WORKLOG, ADR, schema, fixtures, handoff consistent | PASS | Cross-document review performed in 3.17–3.18 |
| PBE-24 | Stage 4 handoff uses two independent systems + shared Effect Engine | PASS | stage-4-handoff.md (updated); stage-4-handoff-extension.md; ADR-007/008 |
| PBE-25 | No production files of 2ESDS modified | PASS | Explicit scope; all work under docs/ only; no 2esds source in commits |

**Summary:** 25 / 25 criteria addressed with documentation evidence. Real device measurements remain NOT VERIFIED (expected for Stage 3). Consistency of related Stage 3 documents re-checked after integration.

**Delivery note:** Extension documents, schemas, ADRs, fixtures and this checklist are published on branch `docs/phase-3-effects-builder-spec`. Real Desktop/Android runtime measurements remain NOT VERIFIED.
