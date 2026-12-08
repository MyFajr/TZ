# Cycle 04 — Stage 1–7 Atomic Traceability Matrix

**Status:** IN PROGRESS  
**Baseline HEAD at matrix start:** `4bba290`  
**Current HEAD:** [`5a44d99`](https://github.com/MyFajr/2esds/commit/5a44d99) on `feature/android-gallery-ux` (CI + Package SUCCESS at 5a44d99, 859 tests — see checkpoint report) 
**Last pushed/CI-verified HEAD:** `1a036a3` ([CI](https://github.com/MyFajr/2esds/actions/runs/48133943439) / [Package](https://github.com/MyFajr/2esds/actions/runs/48133973176) SUCCESS)  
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
| S6-ACT-ICON | Stage6 6.4 / F05 | iconKey rendered in buttons | createButton + setIcon | button-icon.test | VERIFIED | host version matrix open |
| S6-ACT-REFRESH | Stage5 Action Record | library.refresh real re-read or unavailable | catalogItemsFromLibrary + replaceAll | 247d42d | VERIFIED | |
| S6-ACT-HIST | Stage5 | search.history.clear real or unavailable | honest unavailable (history optional per Stage5, not persisted) | F07 trace disposition table | VERIFIED | truthful reason; no UI fake-clear |
| S6-ACT-META | Stage5 | object/category update-metadata real fields or hide | object: real typed tags via updateTags + CAS; category: honest unavailable (no schema fields, cover.set exists) | aud009-capture-and-bulk.test.ts Cycle04 F04 | VERIFIED | object tags closed f83e020; category disposition documented in F07 trace |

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
| S1-CI | package scripts | typecheck/lint/format/test/build/validate | VERIFIED | 859 tests @ 5a44d99 (local + CI raw-log) |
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

