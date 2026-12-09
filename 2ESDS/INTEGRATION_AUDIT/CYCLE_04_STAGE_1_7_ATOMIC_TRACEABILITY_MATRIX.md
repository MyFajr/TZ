# Cycle 04 — Stage 1–7 Atomic Traceability Matrix

**Status:** IN PROGRESS — partial checkpoint only; exhaustive Stage 1–7 atomic coverage NOT COMPLETE  
**Baseline HEAD at matrix start:** `4bba290`  
**Current HEAD:** [`5d900e6`](https://github.com/MyFajr/2esds/commit/5d900e67b475e5b6ae44607b677653cd153249ca) on `feature/android-gallery-ux` (CI + Package SUCCESS on exact SHA; 96 files / 916 tests) 
**Last pushed/CI-verified HEAD:** [`5d900e67b475e5b6ae44607b677653cd153249ca`](https://github.com/MyFajr/2esds/commit/5d900e67b475e5b6ae44607b677653cd153249ca) ([CI](https://github.com/MyFajr/2esds/actions/runs/48282341021) / [Package](https://github.com/MyFajr/2esds/actions/runs/48282355815) SUCCESS; raw log 96 files / 916 tests)  
**Date opened:** 2026-12-08

One row = one atomic requirement from primary sources. Statuses only:
`VERIFIED` | `PARTIAL` | `MISSING` | `FAIL` | `NOT VERIFIED` | `NOT MEASURED` | `OWNER-WAIVED` | `DEFERRED-BY-ACCEPTED-ADR` | `NOT APPLICABLE`

## Stage 3 / Callout v1.2 (F01–F02 focus)

| Req ID | Source | Requirement (normalized) | Implementation | Test | Status | Residual |
|--------|--------|--------------------------|----------------|------|--------|----------|
| C3-CAL-01 | Callout v1.2 §3–4 | Exactly 12 visual families + aliases, case-insensitive | `callout-styles.ts` CALLOUT_FAMILIES + ALIAS map | callout-v12-contract | VERIFIED | |
| C3-CAL-02 | Callout v1.2 | failure/fail/missing → danger, Markdown unchanged | alias map | callout-v12-contract | VERIFIED | |
| C3-CAL-03 | Callout v1.2 | Unknown/custom types not forced | isSupportedCalloutType + no CSS | callout-v12-contract | VERIFIED | |
| C3-CAL-04 | Callout v1.2 §§3–8 | Independent header/content surfaces | CalloutFamilyStyle headerSurface/contentSurface | contract tests + Cycle04 emission sweep | VERIFIED | 12-family header/content surface emission sweep closed f856d…/e9d63d4 unit (commit f856de1) |
| C3-CAL-05 | Callout v1.2 | titleAlign start/center/end | typography.titleAlign + CSS | callout-v12-contract Cycle04 | VERIFIED | added 6c1cc7d |
| C3-CAL-06 | Callout v1.2 | bodyLineHeight | typography.bodyLineHeight + CSS | callout-v12-contract Cycle04 | VERIFIED | added 6c1cc7d |
| C3-CAL-07 | Callout v1.2 | Extended spacing (header/content padding, margin) | spacing.*Px fields | callout-v12-contract Cycle04 | VERIFIED | added 6c1cc7d |
| C3-CAL-08 | Callout v1.2 | Independent per-side borders | border.mode sides/logical + per-side widthPx/style/color/opacity objects | callout-v12-contract Cycle04 F01 | VERIFIED | per-side objects + emission + fallbacks closed d3f22c8 |
| C3-CAL-09 | Callout v1.2 | Density presets compact/standard/spacious | CalloutDensity + padding/font emission | callout-v12-contract Cycle04 density | VERIFIED | closed in Cycle04 (F01 density report) |
| C3-CAL-10 | Callout v1.2 | Nested depth visual distinction | .callout .callout depth rules (indent width + opacity steps) | callout-v12-contract nested | VERIFIED | depth 2/3+ distinct border width and opacity |
| C3-CAL-11 | Callout v1.2 / F02 | Contrast title vs header surface, body vs content, links, icons, borders | callout-contrast.ts + border check + icon check | callout-contrast.test.ts Cycle04 | VERIFIED | icons/borders/gradient d3f22c8; separator-color contrast closed e9d63d4 (4 tests, path callouts.<family>.separatorColor) |
| C3-CAL-12 | Callout v1.2 | Gradients + alpha compositing diagnostics | gradient continuous sampling (stops + 25/50/75% interpolants, both page bounds) | callout-contrast.test.ts Cycle04 F02 | VERIFIED | conservative sRGB interpolation documented in code |

## Stage 5 Core-03 Sort/Filter (F03)

| Req ID | Source | Requirement | Implementation | Test | Status | Residual |
|--------|--------|-------------|----------------|------|--------|----------|
| S5-C03-01 | Stage5 §9 | 9 sort choices (default, name↑↓, modified recent/old, created recent/old, used recent/old) | CatalogSortKey nine values | catalog tests | VERIFIED | 104ede5 |
| S5-C03-02 | Stage5 §9 | lastUsedAt not lastOpenedAt for "used" | lastUsedAt field + sort | catalog tests | VERIFIED | 104ede5 |
| S5-C03-03 | Stage5 §10 | Filters: category, favorite, date ranges | favorites/recents + modifiedWithinDays 1/7/30 + custom absolute modifiedFromMs/modifiedToMs with preset exclusivity | catalog-repository.test.ts Cycle04 F03 | VERIFIED | custom range closed (F03 commit); source/provenance filter NOT APPLICABLE (provenance not user-filterable per schema) |

## Stage 6 Actions / Icons (F04–F05)

| Req ID | Source | Requirement | Implementation | Test | Status | Residual |
|--------|--------|-------------|----------------|------|--------|----------|
| S6-ACT-ICON | Stage6 6.4 / F05 | iconKey rendered in buttons | createButton → UiLifecycleOwner.renderIcon → Obsidian setIcon adapter; visible text and aria-label retained | button-icon.test | VERIFIED | full icon/minimum-host-version compatibility matrix remains open |
| S6-ACT-REFRESH | Stage5 Action Record | library.refresh real re-read or unavailable | LibrarySession.reloadFromHost() authoritative readback + catalog sync | Cycle04 F04 handler/test audit | VERIFIED | |
| S6-ACT-HIST | Stage5 | search.history.clear real or unavailable | hidden by action capability registry; history is not persisted | action-registry.test + current registry code | VERIFIED | not exposed as an enabled no-op |
| S6-ACT-META | Stage5 | object/category update-metadata real fields or hide | object: typed description/tags, revision CAS and persistent update; category: hidden because the model has no description/icon fields; cover has separate action | F07 behavior tests + metadata editor + action-registry.test | VERIFIED for the named paths | full all-action UI/use-case/persistence trace remains in progress |

## Host QA

| Req ID | Source | Requirement | Status |
|--------|--------|-------------|--------|
| HOST-ANDROID | Task §10 | Physical Android runtime | OWNER-WAIVED |
| HOST-DESKTOP | Task §10 | Desktop Obsidian manual QA | OWNER-WAIVED |

---

Matrix will be expanded continuously as source intake and findings close. Do not treat PARTIAL/MISSING rows as closed.

## Stage 1 Foundation (sample rows — expand continuously)

| Req ID | Source | Requirement | Status | Notes |
|--------|--------|-------------|--------|-------|
| S1-MOD | Stage1 / AGENTS | Modular monolith, pure core, platform adapters | VERIFIED | architecture overview + import graph |
| S1-CI | package scripts | typecheck/lint/format/test/build/validate | VERIFIED | exact HEAD `eb0984b`: CI 48279451714, all steps PASS, 96 files / 914 tests; Package 48279465769 all steps PASS |
| S1-HOST | Task §10 | Android/Desktop host QA | OWNER-WAIVED | non-blocking |

## Stage 2 Semantic (sample)

| Req ID | Source | Requirement | Status |
|--------|--------|-------------|--------|
| S2-30 | Stage2 | Exactly 30 semantic IDs | VERIFIED |
| S2-435 | Stage2 | 435 pair matrix distribution preserved | VERIFIED (registry) |
| S2-STLT | Stage2 | st-lt single grapheme | VERIFIED (tests) |

## Stage 7 Persistence (sample)

| Req ID | Source | Requirement | Status | Residual |
|--------|--------|-------------|--------|----------|
| S7-REPO | 7.2 | Single repository/session boundary | VERIFIED | |
| S7-ZIP | 7.5/7.7 | ZIP limits, integrity, path safety | VERIFIED | fuzz corpus expand open |
| S7-BACKUP | 7.6 | Library-only backup, atomic restore | VERIFIED | host not measured |

## Action registry (F07 pointer)

Full 121-ID per-action table: [CYCLE_04_ACTION_REGISTRY_TRACE_F07.md](./CYCLE_04_ACTION_REGISTRY_TRACE_F07.md) — exhaustive, generated from canonical registry + visual metadata + handler registration + test scan at HEAD `f83e020`. 121 IDs / 13 profiles / 121 visual records / 120 direct handlers (1 deprecated alias resolved to `action.trash.open`).



---

## Cycle 04 checkpoint — 2026-12-09 test/package recovery (not full audit)

**Exact product evidence:** `MyFajr/2esds` `feature/android-gallery-ux` @ `46f4092494af7c935e4cd667354ea79a0a4733b2`.

- [CI run 48276095442](https://github.com/MyFajr/2esds/actions/runs/48276095442): SUCCESS. Raw Vitest: 96/96 files and 909/909 tests passed; typecheck, lint, format, tests, build and package validation completed.
- [Package run 48276103300](https://github.com/MyFajr/2esds/actions/runs/48276103300): SUCCESS on the same SHA. Fresh build, manifest/version, exact inventory, source reproducibility, SHA-256 and ZIP structure/integrity all completed.
- Android installable 0.1.3 ZIP blob: `02fa3fcd327fa0d6f74dab909a5b1c0893da2102`.
- PR #28 remains OPEN / NOT MERGED. Host QA remains OWNER-WAIVED / NOT VERIFIED.

| Req ID | Source | Requirement / behavior verified in this checkpoint | Implementation / test evidence | Exact run | Status | Residual |
|--------|--------|-----------------------------------------------------|---------------------------------|-----------|--------|----------|
| C4-S7-RESTORE-ROLLBACK | Stage7 restore / operation journal | A failed durable restore commit marker returns library to pre-restore snapshot and records rolled-back operation; no incomplete journal entry remains | `tests/integration/stage7-package-actions.test.ts`; restore action + LibrarySession durable boundary | CI 48276095442 | VERIFIED | Test-level behavior verified; broader fault-injection matrix remains under S7 audit |
| C4-S7-READBACK-FAIL-CLOSED | Stage7 persistence failure contract | When write and authoritative readback both fail, session reports unsafe storage and blocks subsequent persistent edits | `tests/integration/stage7-persistence-faults.test.ts`; LibrarySession reconciliation path | CI 48276095442 | VERIFIED | Does not replace full Stage7 fault-boundary coverage |
| C4-S6-FILTER-INTERACTION | Stage6 catalog/filter interaction | Removing a filter uses accessible label; reset clears applied filters without clearing search; rendered DOM is checked after async redraw | `tests/unit/catalog-query-seam.test.ts`, test DOM harness | CI 48276095442 | VERIFIED | Other Stage5 filter/source atoms still need full source-to-code matrix rows |
| C4-S6-SORT-PREFERENCE | Stage5 §9 / Stage6 catalog preferences | Sort preference round-trip is tested against the re-rendered control and rehydrated view state | `tests/unit/gallery/albums-and-selection.test.ts` | CI 48276095442 | VERIFIED | Nine-sort mapping, timestamps and tie-break source atoms require exhaustive row-level audit |
| C4-S3-CALLOUT-CSS-LOGICAL | Callout v1.2 §§4–8 | CSS assertions cover logical inline/block padding and responsive layout, not obsolete physical shorthand | `tests/unit/visualization/callout-v12-contract.test.ts` | CI 48276095442 | VERIFIED | Full end-to-end Callout source/schema/parser/renderer/contrast mapping remains part of F01/F02 audit |
| C4-S1-QUALITY-GATE | Cycle04 task §7.5 | Exact final SHA passes full quality gate with no skipped required step | CI job 148206181777; 96 files / 909 tests | [48276095442](https://github.com/MyFajr/2esds/actions/runs/48276095442) | VERIFIED | Performance and host measurements are not implied |
| C4-S7-PACKAGE-REPRO | Cycle04 task §7.4–7.5 | Production dist matches fresh source build; manifest/version, four-file install payload, SHA-256 and six-entry ZIP integrity verified | Package job 148206220663; `dist/SHA256SUMS.txt`; install ZIP blob `02fa3fcd327fa0d6f74dab909a5b1c0893da2102` | [48276103300](https://github.com/MyFajr/2esds/actions/runs/48276103300) | VERIFIED | Archive verification does not establish physical Android runtime behavior |
| C4-F06-SCHEMA-CONFORMANCE | Cycle04 F06 / ADR-014 | Real Draft 2020-12 meta-schema validation, schema compile and selected valid/invalid parity with runtime | Ajv2020 8.20.0 devDependency; three canonical schemas + shared fixture tests | CI 48279451714 / Package 48279465769 | PARTIAL | Three visual schemas verified; package-manifest/library-storage schemas and exhaustive accepted/invalid field corpus still need source-to-schema mapping |

### Coverage boundary

This addendum records only behaviors and CI/package evidence actually checked at the exact SHA above. It does **not** make this matrix exhaustive. The matrix still lacks one row for every paragraph, nested bullet, table row, action, command, source decision and acceptance criterion across Stage 1–7. F01–F13 must continue to be reconciled against primary source files, implementation symbols, exact tests and evidence. Do not mark Stage 1–7 complete while that coverage remains incomplete.

### Current global state

- CI: VERIFIED / PASS on exact `46f4092`.
- Package and Android ZIP: VERIFIED / PASS on exact `46f4092`.
- F06 schema conformance: PARTIAL.
- Full Stage 1–7 atomic matrix: IN PROGRESS / NOT COMPLETE.
- PR #28: OPEN / NOT MERGED.
- Android/Desktop host QA: OWNER-WAIVED / NOT VERIFIED / NON-BLOCKING.
- No merge, release, tag or Stage 8 work.


---

## Final clean Cycle 04 checkpoint — 2026-12-09

**Exact product state:** `MyFajr/2esds` `feature/android-gallery-ux` @ `eb0984b16a613715fbd8eb718aafdc4d96bc9721`. No temporary one-shot workflows remain in the product tree.

- CI [48279451714](https://github.com/MyFajr/2esds/actions/runs/48279451714): SUCCESS — Typecheck, Lint, Format, Test, Build, Validate all completed; raw log: **96/96 files, 914/914 tests**.
- Package [48279465769](https://github.com/MyFajr/2esds/actions/runs/48279465769): SUCCESS on the same SHA — fresh build, quality gate, manifest/version, exact inventory, source reproducibility, SHA-256 and six-entry ZIP integrity all passed.
- Android installable 0.1.3 ZIP blob: `02fa3fcd327fa0d6f74dab909a5b1c0893da2102`.
- Production `main.js` blob: `72f2e17c9e9ea40312e0f4fbc9ece5b02d99176f`; no Ajv reference; Ajv 8.20.0 exists only in devDependencies.
- PR #28: OPEN / NOT MERGED, base `delivery/android-installable`, current head matches above; GitHub mergeability metadata is `clean`. This does not imply merge approval.

### Additional targeted audit results on current code

| Req ID | Source | Current behavior verified | Evidence | Status | Residual |
|--------|--------|---------------------------|----------|--------|----------|
| C4-F03-NINE-SORTS | Stage5 §9 / Stage6 catalog | UI exposes all nine specified sort values; “used” uses `lastUsedAt`; exact sort key persists and is rehydrated after redraw | `main-view-renderer.ts`, `memory-catalog-repository.ts`, `albums-and-selection.test.ts`; CI 48279451714 | VERIFIED for the nine sort choices | Exhaustive source atom/tie-break/filter row trace still required |
| C4-F03-CURSOR | Stage6 6.3 | Catalog cursor continuation has 50-item pages; tests assert no gaps/duplicates and safe insertion between pages | `catalog-cursor-continuation.test.ts`, `catalog-query-seam.test.ts`; CI 48279451714 | VERIFIED for tested cases | Full cancellation/stale-response/cache-invalidation trace remains part of Stage6 audit |
| C4-F04-REFRESH | Stage5 action record / F04 | Refresh performs authoritative `reloadFromHost()`, then catalog sync; unavailable host/failure returns warning | `register-actions.ts`, LibrarySession; CI 48279451714 | VERIFIED | Broad remaining 121 action audit continues |
| C4-F04-OBJECT-META | Stage5 action record / F04 | Object metadata editor writes description/tags with validation and revision compare-and-set | `main-view-renderer.ts`, `register-actions.ts`, F07 behavioral tests; CI 48279451714 | VERIFIED for object description/tags flow | Full per-action trace continues |
| C4-F04-UNSUPPORTED-META | Stage5 action record / F04 | Category metadata and search-history-clear actions are hidden because the required model/history does not exist; not exposed as enabled no-ops | `actions/registry.ts`, `action-registry.test.ts`; CI 48279451714 | VERIFIED for availability disposition | Reconcile every remaining action capability and visible entrypoint |
| C4-F05-ICON-RENDER | Stage6 6.4 / F05 | Shared buttons render icon span; host adapter delegates to Obsidian `setIcon`; text/accessible name remain on fallback | `shared-ui/components.ts`, `esds-main-view.ts`, `button-icon.test.ts`; CI 48279451714 | VERIFIED for render path | Exhaustive icon key ↔ minimum supported Obsidian version matrix still open |
| C4-F06-SCHEMA | Cycle04 F06 / ADR-014 | Palette v2, Background v1 and Callout v1.2 schemas pass actual Draft 2020-12 meta-schema validation and compilation; selected valid/invalid schema/runtime fixtures agree; Palette external Callout ref compiles | Ajv 8.20.0 dev-only; `schema-documents.test.ts`; ADR-014 addendum; CI 48279451714 | VERIFIED for the three visual schemas and tested corpus | Overall F06 remains PARTIAL until package-manifest/library-storage source-to-schema coverage and exhaustive corpus are accounted for |
| C4-S1-PACKAGE | Cycle04 §7.5 | Exact-SHA production build and install archive are reproducible, checksummed and structurally verified | Package 48279465769 | VERIFIED | No physical host behavior implied |

### Coverage boundary

This matrix is still **IN PROGRESS / NOT COMPLETE**. It is not yet a full row-per-paragraph/bullet/table/action/acceptance-criterion trace for every Stage 1–7 primary source. The Action Registry trace linked below was last generated at an earlier SHA and must be rebound/re-audited at `eb0984b`. Do not claim all Stage1–7 findings or all 121 action behaviors are closed from the sampled evidence above.

### Current global state

- Exact-SHA CI: PASS, 96 files / 914 tests.
- Exact-SHA Package and installable ZIP: PASS.
- F03 nine-sort behavior: VERIFIED for implemented choices.
- F04 named refresh/object metadata/unavailable-command paths: VERIFIED.
- F05 icon render path: VERIFIED; exhaustive host-version matrix PARTIAL.
- F06 three visual schema documents: VERIFIED for meta-schema/compile and selected parity; broader F06 PARTIAL.
- Full Stage 1–7 atomic matrix: IN PROGRESS / NOT COMPLETE.
- PR #28: OPEN / NOT MERGED.
- Android/Desktop host QA: OWNER-WAIVED / NOT VERIFIED / NON-BLOCKING.
- No merge, release, tag or Stage 8 work.


---

## Superseding final checkpoint — exact HEAD 5d900e6 (2026-12-09)

**Product state:** `MyFajr/2esds` `feature/android-gallery-ux` @ [`5d900e67b475e5b6ae44607b677653cd153249ca`](https://github.com/MyFajr/2esds/commit/5d900e67b475e5b6ae44607b677653cd153249ca).

- CI [48282341021](https://github.com/MyFajr/2esds/actions/runs/48282341021): SUCCESS; Typecheck, Lint, Format, Test, Build, Validate all passed; raw Vitest **96/96 files, 916/916 tests**.
- Package [48282355815](https://github.com/MyFajr/2esds/actions/runs/48282355815): SUCCESS on same SHA; source rebuild, quality gate, manifest/version, exact inventory, reproducibility, SHA-256, ZIP structure and entry integrity all passed.
- Final Android ZIP blob: `11874e33ba446e9e1f94c15e5278aefd4f0c0a4f`.
- Final production bundle blob: `0d59571919fdf900a9e4d2708b871c3b6ee2bdf7`; SHA256 manifest blob: `d21e4f8b8cc6a8c37c5a5ed9aa32189fdf08ad4e`.
- PR #28 remains OPEN / NOT MERGED; no merge/release/tag. Android/Desktop host QA remains OWNER-WAIVED / NOT VERIFIED.

### F07 Stage 5 action contract — exact 121-row parity

The primary source `2ESDS/STAGE_5/06_ACTION_RECORDS.md` has 121 unique action rows and 13 distinct feedback profiles. Final feature-branch reconciliation corrected 56 stale canonical `feedbackProfile` values and completed all 121 visual `messageOutcomes` arrays. A checked-in Stage 5 fixture is now the regression source for:
- all 121 `ACTION_RECORDS.feedbackProfile` values;
- all 121 visual metadata `feedbackProfile` values;
- all 121 visual metadata `messageOutcomes` arrays;
- equality between canonical and visual profile fields.

Post-publication parity audit: **121 Stage 5 rows / 121 canonical records / 121 visual records / 0 mismatches**. Regression tests `tests/unit/action-registry.test.ts` and `tests/unit/action-visual-metadata.test.ts` pass in CI 48282341021.

| Req ID | Source | Requirement / behavior verified | Implementation / test evidence | Exact run | Status | Residual |
|--------|--------|-------------------------------|---------------------------------|-----------|--------|----------|
| C4-F07-PROFILE-PARITY | Stage5 §25.1.3 + `06_ACTION_RECORDS.md` | All 121 canonical ActionRecord profiles match the Stage5 primary source and visual metadata | `tests/fixtures/actions/stage5-action-contracts.json`; `canonical-registry.ts`; `action-registry.test.ts` | CI 48282341021 | VERIFIED | Per-action handler/UI/persistence/feedback audit remains partial |
| C4-F07-OUTCOME-PARITY | Stage5 `06_ACTION_RECORDS.md` | All 121 visual message-outcome arrays exactly match the source, using the 16 declared outcome keys | Stage5 fixture; `action-visual-metadata.ts`; `action-visual-metadata.test.ts` | CI 48282341021 | VERIFIED | Translation catalog completeness and actual rendered outcome behavior remain to be traced per action |
| C4-S1-CI-FINAL | Cycle04 §7.5 | Final exact SHA passes every required quality step | CI job 148227957797; 96 files / 916 tests | [48282341021](https://github.com/MyFajr/2esds/actions/runs/48282341021) | VERIFIED | No physical-host behavior implied |
| C4-S7-PACKAGE-FINAL | Cycle04 §7.4–7.5 | Final bundle is reproducible and exact install ZIP passes manifest, inventory, SHA256 and entry integrity | Package job 148228015180; ZIP blob `11874e33ba446e9e1f94c15e5278aefd4f0c0a4f` | [48282355815](https://github.com/MyFajr/2esds/actions/runs/48282355815) | VERIFIED | Android device installation/operation remains not verified |

### Final residual boundary

This superseding checkpoint does **not** close the full Stage 1–7 audit. The matrix remains **IN PROGRESS / NOT COMPLETE**. F07 profile/outcome parity is now verified for all 121 IDs, but per-action placement, availability/enabled reason, handler behavior, persistence, real feedback rendering, translation-key coverage, confirmation, undo, retry/cancel and accessibility still need exhaustive row-level audit. F06 remains PARTIAL globally; F05 still lacks the exhaustive minimum-host-version icon matrix. F01–F13 and every Stage 1–7 primary-source paragraph/bullet/table/action/acceptance criterion still require full traceability.

The prior F07 detailed trace at `f83e020` is a historical snapshot; use the dated parity addendum in `CYCLE_04_ACTION_REGISTRY_TRACE_F07.md` for current profile/outcome truth. The current trace must be fully rebound to the exact HEAD before treating its per-action handler/test columns as current.

**Global state:** CI PASS; Package PASS; 96 files / 916 tests PASS; Stage 5 profile/outcome parity 121/121 PASS; full F07 behavior audit PARTIAL; F06 global PARTIAL; full Stage 1–7 matrix NOT COMPLETE; PR #28 OPEN / NOT MERGED; host QA OWNER-WAIVED / NOT VERIFIED; no merge/release/tag.

---

## Live revalidation checkpoint — 2026-12-09 (HEAD a1f6ef9)

**Exact product HEAD:** [`a1f6ef9d6f5498e2c1c6d84e15c6f4893b8e45d9`](https://github.com/MyFajr/2esds/commit/a1f6ef9d6f5498e2c1c6d84e15c6f4893b8e45d9) on `feature/android-gallery-ux`.

- CI [48320328053](https://github.com/MyFajr/2esds/actions/runs/48320328053): SUCCESS (workflow_dispatch). Typecheck, Lint, Format, Test, Build, Validate all completed.
- Package [48320303984](https://github.com/MyFajr/2esds/actions/runs/48320303984): SUCCESS (workflow_dispatch). Rebuild, quality gate, manifest, inventory, reproducibility, SHA-256, ZIP integrity all completed.
- Evidence report: [CYCLE_04_CHECKPOINT_A1F6EF9_2026-12-09.md](../EXECUTION_REPORTS/CYCLE_04_CHECKPOINT_A1F6EF9_2026-12-09.md)

| Req ID | Source | Requirement / behavior | Implementation / test evidence | Exact run | Status | Residual |
|--------|--------|------------------------|--------------------------------|-----------|--------|----------|
| C4-LIVE-CI | Task §1.3 / quality gate | Exact HEAD passes full CI quality gate | CI job on a1f6ef9 | 48320328053 | VERIFIED | |
| C4-LIVE-PKG | Task §1.3 / package | Exact HEAD passes Package verification | Package job on a1f6ef9 | 48320303984 | VERIFIED | |
| GAL-ALBUMS-01 | Gallery UX / Stage 6 | Albums destination with category cards | `main-view-renderer` category destination + `data-esds-albums` | albums-and-selection.test | VERIFIED | full cover/count edge states still expand |
| GAL-ALBUMS-02 | Gallery UX | Category covers from real content | `category-cover.ts` resolveCoverItemId + renderCategoryCover (palette canvas / background preview) | category-cover path + albums test | VERIFIED | empty/hidden/multi-page residual |
| GAL-ALBUMS-03 | Gallery UX | Create category from albums screen | createTextInput + `action.category.create.palette/background` | albums-and-selection.test | VERIFIED | |
| GAL-ALBUMS-04 | Gallery UX | Pin / hide / show / rename / delete controls on album card | album actions + disposition panel | albums-and-selection.test | PARTIAL | delete disposition three choices asserted partially; full durable path residual |
| GAL-SEL-01 | Gallery UX / Stage 5–6 | Selection mode + bulk toolbar | `renderSelectionMode` + SelectionModel | albums-and-selection.test | VERIFIED | |
| GAL-SEL-02 | Gallery UX | Bulk favorite / unfavorite / trash / move-category | action.selection.* wired in bulk bar | albums-and-selection + action registry | PARTIAL | durable storage fault + multi-page select-all residual |
| GAL-DENSITY-01 | Gallery UX | Density large / comfortable / compact + layout grid/list | CatalogDensity + NavigationController.setDensity + data-esds-density | albums-and-selection.test | VERIFIED | product uses these three names (not medium/small); confirm against primary wireframe wording |
| GAL-PREVIEW-01 | Gallery UX | Large details preview | details-preview destination + data-esds-large-preview | albums-and-selection.test | PARTIAL | Background multi-layer full parity residual |
| GAL-STRIP-01 | Gallery UX | Category chip strip not hard-capped at 12 | chip strip render from summaries | albums-and-selection.test | VERIFIED | |
| F07-PARITY | Stage 5 06_ACTION_RECORDS | 121 profile + outcome parity | fixture + action-registry + action-visual-metadata tests | carried | VERIFIED | full per-action behavior still PARTIAL |

### Coverage boundary (unchanged rule)

This addendum only records behaviors and CI/Package evidence checked at exact `a1f6ef9`. The matrix remains **NOT COMPLETE** as a full paragraph-by-paragraph Stage 1–7 trace. Do not treat PARTIAL/MISSING rows as closed.

**Global state at this checkpoint:** CI PASS; Package PASS; F07 profile/outcome 121/121 PASS; Gallery core albums/selection/density VERIFIED or PARTIAL as tabled; full Stage 1–7 matrix NOT COMPLETE; PR #28 OPEN / NOT MERGED; host QA OWNER-WAIVED.

### Gallery / F07 continuation — HEAD 860fc3e

| Req ID | Source | Requirement | Evidence | Status | Residual |
|--------|--------|-------------|----------|--------|----------|
| GAL-PREF-DENSITY | Gallery / Stage 6 | Density chip → storage density → rehydrate | albums-and-selection density round-trip test; CI 48322339086 | VERIFIED | |
| GAL-SEL-TRASH-CONFIRM | Stage 5/7 bulk | selection.trash requires explicit confirmed | unconfirmed rejected test; CI 48323138681 | VERIFIED | |
| GAL-SEL-TRASH-DURABLE | Stage 7 | confirmed selection.trash trashes + clears selection | confirmed path test; CI 48323138681 | VERIFIED | multi-page select-all under load residual |
| F07-ALIAS-TRASH | Stage 5 | library.open.trash alias → trash.open | action-registry resolveActionId + availability hidden | VERIFIED | |

**HEAD 860fc3e:** CI PASS, Package PASS.

### F06 / Gallery continuation — HEAD e819abe

| Req ID | Source | Requirement | Evidence | Status | Residual |
|--------|--------|-------------|----------|--------|----------|
| F06-MANIFEST-SCHEMA | F06 / package-format | PackageManifest Draft 2020-12 schema | schemas/package-manifest.schema.json + schema-documents tests | VERIFIED | full EsdsLibraryPackage envelope residual |
| F06-PREFS-SCHEMA | F06 / LibraryPreferences | preferences structural schema | schemas/library-preferences.schema.json + tests | VERIFIED | |
| GAL-BG-PREVIEW-01 | Gallery UX | Background large-preview + layer count | albums-and-selection bg details-preview test | VERIFIED | multi-layer payload geometry residual |
| C4-LIVE-e819abe | quality gate | CI+Package on e819abe | 48326211347 / 48326216158 | VERIFIED | |

**HEAD e819abe:** CI PASS, Package PASS.
