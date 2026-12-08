# Cycle 04 — Stage 1–7 Atomic Traceability Matrix

**Status:** IN PROGRESS  
**Baseline HEAD at matrix start:** `4bba290`  
**Current HEAD:** `7df3133`  
**Date opened:** 2026-12-08

One row = one atomic requirement from primary sources. Statuses only:
`VERIFIED` | `PARTIAL` | `MISSING` | `FAIL` | `NOT VERIFIED` | `NOT MEASURED` | `OWNER-WAIVED` | `DEFERRED-BY-ACCEPTED-ADR` | `NOT APPLICABLE`

## Stage 3 / Callout v1.2 (F01–F02 focus)

| Req ID | Source | Requirement (normalized) | Implementation | Test | Status | Residual |
|--------|--------|--------------------------|----------------|------|--------|----------|
| C3-CAL-01 | Callout v1.2 §3–4 | Exactly 12 visual families + aliases, case-insensitive | `callout-styles.ts` CALLOUT_FAMILIES + ALIAS map | callout-v12-contract | VERIFIED | |
| C3-CAL-02 | Callout v1.2 | failure/fail/missing → danger, Markdown unchanged | alias map | callout-v12-contract | VERIFIED | |
| C3-CAL-03 | Callout v1.2 | Unknown/custom types not forced | isSupportedCalloutType + no CSS | callout-v12-contract | VERIFIED | |
| C3-CAL-04 | Callout v1.2 §§3–8 | Independent header/content surfaces | CalloutFamilyStyle headerSurface/contentSurface | contract tests | PARTIAL | emission paths need full audit |
| C3-CAL-05 | Callout v1.2 | titleAlign start/center/end | typography.titleAlign + CSS | callout-v12-contract Cycle04 | VERIFIED | added 6c1cc7d |
| C3-CAL-06 | Callout v1.2 | bodyLineHeight | typography.bodyLineHeight + CSS | callout-v12-contract Cycle04 | VERIFIED | added 6c1cc7d |
| C3-CAL-07 | Callout v1.2 | Extended spacing (header/content padding, margin) | spacing.*Px fields | callout-v12-contract Cycle04 | VERIFIED | added 6c1cc7d |
| C3-CAL-08 | Callout v1.2 | Independent per-side borders | border.mode sides + top/bottom/start/end | callout-v12-contract | PARTIAL | sides mode added 031eee1; independent per-side width/style/color still open |
| C3-CAL-09 | Callout v1.2 | Density presets compact/standard/spacious | — | — | MISSING | |
| C3-CAL-10 | Callout v1.2 | Nested depth visual distinction | — | — | MISSING | |
| C3-CAL-11 | Callout v1.2 / F02 | Contrast title vs header surface, body vs content, links, icons, borders | callout-contrast.ts | visualization suite | PARTIAL | header/content/links + UNKNOWN 0eeed78; icons/borders/gradient continuous min open |
| C3-CAL-12 | Callout v1.2 | Gradients + alpha compositing diagnostics | surface types + contrast | — | PARTIAL | |

## Stage 5 Core-03 Sort/Filter (F03)

| Req ID | Source | Requirement | Implementation | Test | Status | Residual |
|--------|--------|-------------|----------------|------|--------|----------|
| S5-C03-01 | Stage5 §9 | 9 sort choices (default, name↑↓, modified recent/old, created recent/old, used recent/old) | CatalogSortKey nine values | catalog tests | VERIFIED | 104ede5 |
| S5-C03-02 | Stage5 §9 | lastUsedAt not lastOpenedAt for "used" | lastUsedAt field + sort | catalog tests | VERIFIED | 104ede5 |
| S5-C03-03 | Stage5 §10 | Filters: category, favorite, date ranges, … | favorites/recents + modifiedWithinDays 1/7/30 | catalog tests | PARTIAL | custom range still open; 7df3133 |

## Stage 6 Actions / Icons (F04–F05)

| Req ID | Source | Requirement | Implementation | Test | Status | Residual |
|--------|--------|-------------|----------------|------|--------|----------|
| S6-ACT-ICON | Stage6 6.4 / F05 | iconKey rendered in buttons | createButton + setIcon | button-icon.test | VERIFIED | host version matrix open |
| S6-ACT-REFRESH | Stage5 Action Record | library.refresh real re-read or unavailable | catalogItemsFromLibrary + replaceAll | 247d42d | VERIFIED | |
| S6-ACT-HIST | Stage5 | search.history.clear real or unavailable | honest warn | — | PARTIAL | history not persisted |
| S6-ACT-META | Stage5 | object/category update-metadata real fields or hide | honest warn | — | PARTIAL | schema fields absent |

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
| S1-CI | package scripts | typecheck/lint/format/test/build/validate | VERIFIED | local 815 tests @ 0f0ffd6 |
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

Full 121-ID per-action table is a separate deliverable under this matrix or companion CSV. Status: NOT STARTED as exhaustive table; individual handlers audited ad-hoc in F04/F05.

