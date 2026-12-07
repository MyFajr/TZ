# Master execution package — Stage 6.2 → 6.6

**Status:** READY FOR IMPLEMENTATION — blocked until owner batch authorization  
**Prerequisite:** Stage 6.1 **OWNER ACCEPTED** (see `02_STAGE_6_1_OWNER_DECISION_PACKET.md`)  
**Code branch (proposed):** continue `feature/stage-6-ui-foundation` or owner-named Stage 6 branch based on 6.1 tip  
**Specs:** `STAGE_6/SPECIFICATION/06_2_*.md` … `06_6_*.md`  
**Priority source:** Stage 5 §29.1 only (no parallel P-matrix)

## 1. Substage ledger

| ID | Objective | Depends on | Parallel with | Write scope (when authorized) | Definition of Done (code-level) |
|---|---|---|---|---|---|
| **6.2** Navigation | Single Obsidian ItemView host, typed nav state, leaf reuse, focus/draft safety, Command Palette entry | 6.1 accepted | — | `src/app`, `src/platform/obsidian`, shared-ui mount | No duplicate leaves/listeners; Back/Close preserves draft contract; tests for register/open/reuse/detach |
| **6.3** Catalogs | Separate Palette & Background libraries, query, paging, bounded render | 6.2 nav destinations | After 6.2 shell exists | features/catalog*, ports | Typed scopes; pageSize policy; no cross-type mix; unit tests for query determinism |
| **6.4** Actions / preview / feedback | Action routing, capability gating, preview/apply feedback, G-01/09/10/11 | 6.2 entry + 6.3 selection targets | Partial parallel with 6.5 after contracts frozen | features/actions*, styling bridge | Stable Action IDs; single dispatcher; no silent writes; unit tests |
| **6.5** Editors | Separate Palette vs Background editors, draft/validate/preview | 6.2 routes; 6.4 feedback optional | Partial with 6.4 | features/editors* | No cross-type validation; no Stage 7 persistence; validator-backed errors |
| **6.6** Selection / bulk | Query-snapshot selection, select-all beyond DOM, bulk toolbar | 6.3 catalogs | After 6.3 snapshot API | features/selection* | Selection not DOM-backed; library-kind safe; bulk uses Action registry |

**6.7** is **excluded** from this package (separate integration/QA phase).

## 2. Dependency waves

1. **Wave A — 6.2 only:** view registration, nav state, mount `buildUiStylesheet` under owned root, open Library Home stub.  
2. **Wave B — 6.3:** dual catalogs on top of nav destinations.  
3. **Wave C — 6.4 + 6.5:** parallel where file ownership disjoint; serialize shared Action ID / feedback contracts.  
4. **Wave D — 6.6:** selection model on catalog query snapshots.  
5. **Wave E — consolidated checks:** typecheck, lint, format, tests, build on final SHA; no full 6.7 device matrix.

## 3. Architecture constraints (all substages)

- Vanilla TS + native Obsidian API (G-04).  
- Palette ⟂ Background (models, repos, UI surfaces, validators).  
- No Light/Dark product variants; fixed AMOLED shell.  
- No production parser / CM6 decorations before ADR-002.  
- No Stage 7 durable writes; in-memory/fixture adapters only if needed.  
- No merge of PR #10/#14; no force-push; no user `data.json`.  
- Approved 30 Semantic IDs unchanged.

## 4. Test & evidence policy

- Each substage: unit tests for new modules + `npm run check` when interfaces stabilize.  
- VERIFIED = automated evidence on exact SHA.  
- NOT VERIFIED = Obsidian Desktop/Android runtime, TalkBack.  
- NOT MEASURED = performance unless harness run.  
- Do not mark 6.7-style integration PASS inside 6.2–6.6.

## 5. Stop conditions

Stop for owner only on: missing batch auth; undetermined product choice; device-only check; Palette/Background boundary defect; tool/permission failure; scope creep into 6.7/7.

## 6. Deliverable after authorized implementation

Single consolidated report:  
`STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_EXECUTION_REPORT.md`  
with **separate sections 6.2–6.6**, SHAs, CI, VERIFIED/NOT VERIFIED matrix.
