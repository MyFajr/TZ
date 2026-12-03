# Stage 5 — Consolidated Recommendations

**Auditor:** Grok  
**Date:** 2026-12-03  
**Nature:** Advisory. No Stage 5 acceptance. No code changes.

## P0 — Critical

*None identified in the Stage 5 **documentation package** itself.*

Conditional product P0 (outside Stage 5 docs, sequencing):

| ID | Item | Notes |
|---|---|---|
| P0-SEQ-01 | Do not claim apply/preview UX complete until Stage 4 Reading View Runtime QA is VERIFIED | Independent of Stage 5 design accept |
| P0-SEQ-02 | Preview/apply must never mutate user note files | Enforce in Stage 6; already design intent |

## P1 — High (before or at Stage 5 acceptance)

| ID | Recommendation | Target docs | Verification |
|---|---|---|---|
| P1-S02 | Publish explicit **source-of-truth hierarchy**: parent SPEC §25.1 → 5.6/5.6A projections; forbid ID minting in Stage 5 | README, 06_*, 08 | Reviewer checklist item |
| P1-C01 | Plan Stage 6 **single registry module** + test that ID set matches SPEC | 07 notes / future Stage 6 brief | Unit test count == 121 |
| P1-R01 | Keep **production write capability closed** in any pre-Stage-7 build (G-10) | 07 §10.1 already; reinforce in README | Build flavor / capability flag test |
| P1-R04 | Add Stage 6 entry criteria: library **virtualization + preview budgets** on Android | 04 § performance, 08 | Spike checklist |
| P1-R07 | Cross-type category/item operations rejected at **use-case** layer | 07 | Contract tests |
| P1-R10 | Track Stage 4 Runtime QA separately from Stage 5 design status in CURRENT_CONTEXT | CURRENT_CONTEXT | Status fields |

## P2 — Medium (should fix during Stage 5 polish or early Stage 6)

| ID | Recommendation | Target |
|---|---|---|
| P2-S01 | Optional `00_BASELINE.md` pin (SPEC blob, code HEAD, G-decisions) | STAGE_5/ |
| P2-S03 | One-page “platform kit” summary: command dispatch, operation lifecycle, style apply ports | 07 or README |
| P2-I01 / CA01 | Named decision for maxBackgroundLayers 8 vs 6 (suggested G-11) | 08, CURRENT_CONTEXT |
| P2-IA01 | Distinguish **routes vs transient states** for the “21 screens” list | 02, 05 |
| P2-F01 | Flow-level invariant: preview sandbox non-mutating | 03 |
| P2-V01 | Numeric performance budgets as Stage 6 spike inputs | 04 |
| P2-W02 | Per-screen focus order matrices (Compact first) | 05 / Stage 6 a11y |
| P2-C02 | Label design-local component IDs as non-code identifiers | 06 |
| P2-R02 | Default page size / max page size for library queries | 07 |
| P2-R03 | Wireframes for import success only as “Stage 7 enabled” surfaces | 05, 06 availability |
| P2-R06 | Confirm destructive Action profiles all include in-flight guard | 06A, 07 |

## P3 — Low

| ID | Item |
|---|---|
| P3-I02 | Duplicate layers mismatch row into 5.1 inventory table |
| P3-IA02 | Avoid ranking policy fork between IA and contracts |
| P3-V02 | Keep visual gradient language out of Background schema |
| P3-W01 | SVG remains illustrative |
| P3-A02 | Later extract action records to structured data |
| P3-CA02 | One-page owner sign-off extract from 35-point list |

## Sub-stages needing no structural change

- **5.2 IA, 5.3 Flows, 5.4 Visual, 5.5 Wireframes, 5.7 Contracts, 5.8 Completeness** — content-complete for design review; only polish items above.  
- **5.1 Inventory** — adequate; pin hygiene only.  
- **5.6 / 5.6A** — keep split; improve SoT labeling.

## Documents suggested for *optional* owner-approved edits

1. `2ESDS/STAGE_5/README.md` — SoT hierarchy + 5.6/5.6A clarification  
2. `2ESDS/STAGE_5/08_COMPLETENESS_AUDIT.md` — G-11 placeholder for layer caps  
3. `2ESDS/STAGE_5/07_INTERACTION_DATA_CONTRACTS.md` — numeric pagination defaults (proposal)  
4. `2ESDS/CURRENT_CONTEXT.md` — only after owner accepts audit conclusions worth pinning  

**Do not edit** parent SPEC in-place as part of this audit; any SPEC change is a separate owner-controlled revision.

## Architectural improvements (when implementing Stage 6+)

1. **Ports & Adapters** as already chosen (G-10) — implement faithfully; no ambient service locators.  
2. **Single command dispatcher** with alias map (generalize G-09).  
3. **Capability flags** per build (Stage7 writes, ADR002 parser).  
4. **Deterministic operation IDs** and report model from 5.7 — shared by UI and tests.  
5. **Style apply** only via existing Stage 4 session/engines — no parallel CSS path.  
6. **Test pyramid:** contract tests on ports with in-memory adapter; thin Obsidian smoke later.

Each serves a concrete risk in `02_DEPENDENCIES_AND_RISKS.md` (drift, early writes, scale, note safety).

## Final independent opinion

The Stage 5 design package is **coherent, constraint-aware, and ready for owner review** as a **design proposal**. It is **not** an accepted stage and **not** authorization for Stage 6/7 implementation. Highest leverage doc fixes are SoT labeling for Action IDs and tracking the layer-cap discrepancy as an explicit decision. Highest leverage sequencing item remains Stage 4 Desktop Runtime QA in parallel with design acceptance.
