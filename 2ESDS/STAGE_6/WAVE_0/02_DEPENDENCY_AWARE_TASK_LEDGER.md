# Stage 6 — dependency-aware task ledger

**Status date:** 2026-12-03  
**Scope:** Wave 0 completion and future sequencing only. Wave 1 is not started.

## Wave 0 task status

| ID | Task | Dependencies | Result | Evidence / boundary |
|---|---|---|---|---|
| W0-01 | Verify current architecture map | Current Stage 4 HEAD | DONE — VERIFIED | Read src/main.ts, lifecycle plugin, core, styling controller and Obsidian adapters at the Stage 4 ref |
| W0-02 | Verify Stage 6 gap inventory | W0-01; Stage 6 specification | DONE — VERIFIED WITH SCOPE LIMIT | Compared actual Stage 4 architecture and changed-file inventory with Stage 6 deliverables; absence claims are limited to inspected source paths |
| W0-03 | Complete §36 traceability | Canonical Stage 5 §36 and Stage 6 spec | DONE | See 01_SECTION_36_TRACEABILITY.md; all 14 checklist items mapped |
| W0-04 | Dependency-aware task ledger | W0-01…W0-03 | DONE | This document; future waves remain plans, not authorization |
| W0-05 | G-04 spike plan and isolation boundary | Stage 4 HEAD, G-04 requirements | DONE | Disposable branch and source-only experiment created; execution evidence remains pending |
| W0-06 | Risk register | W0-01…W0-05 | DONE | See 05_RISK_REGISTER.md |
| W0-07 | Architecture-check design | W0-01 and accepted architecture constraints | DONE | See 04_ARCHITECTURE_CHECK_DESIGN.md; design only, no checker implementation |

## Verified architecture map

    src/main.ts
      └─ src/app/lifecycle/plugin.ts
           ├─ src/features/styling/styling-controller.ts
           ├─ src/platform/obsidian/reading-view/*
           └─ src/platform/obsidian/live-preview/*

    src/core/
      ├─ semantic-classes/
      ├─ palette/
      ├─ background/
      ├─ effects/
      └─ visualization/

The current Stage 4 lifecycle class wires the existing styling controller and platform adapters. The core contains the semantic registry, palette/background engines, effects and render-plan logic. The inspected Stage 4 source inventory does not contain the Stage 6 catalog UI, navigation shell, editors, typed catalog repositories, shared action dispatcher or feedback presenter. This is a bounded gap statement, not a claim that every possible repository path was exhaustively enumerated.

## Dependency-aware future execution waves

These waves are sequencing recommendations only. They are not authorization to start implementation.

| Wave | Work packages | Must follow | Can run in parallel | Gate |
|---|---|---|---|---|
| 1 | 6.1 UI Foundation; shared contract/capability implementation planning | Owner accepts G-04 decision and authorizes Wave 1 | UI token/primitives design and contract-level review can proceed independently if no shared files are edited concurrently | Owner authorization; G-07 icon/action record review remains required where relevant |
| 2 | 6.2 Navigation/lifecycle; application contracts and Composition Root | Wave 1 foundation and accepted architecture boundaries | Navigation shell and pure typed contract work can be developed independently behind stable interfaces | No storage implementation; no Stage 7 work |
| 3 | 6.3 Catalogs; 6.4 Actions/Preview/Feedback | Wave 2 navigation and typed contracts; Stage 4 G-01/G-11 contracts | Palette and Background catalog surfaces can be parallelized only with separate typed ownership; action/feedback contracts can proceed independently | Core-01/02/03/04/06/14 P0 coverage; no fake active Stage 7 actions |
| 4 | 6.5 Editors; 6.6 Selection/Bulk | Catalog view models, validators, action dispatcher, feedback contracts | Palette editor and Background editor can be parallelized as separate feature scopes; selection model can proceed against typed catalog contracts | No durable writes; P1 bulk actions remain priority P1 per §29.1 |
| 5 | 6.7 Integration, contract tests, accessibility automation, performance evidence and acceptance | Waves 1–4 | Independent test suites can run in parallel after interfaces stabilize | Owner acceptance; Android/Desktop runtime QA remains separately deferred |

## Dependency rules

- UI Foundation precedes reusable navigation/catalog/editor components.
- Typed contracts and Capability Map precede UI actions that depend on them.
- Catalog scope and typed object references precede Favorites/Recents and bulk selection UI.
- Action Dispatcher and feedback contracts precede any visible command integration.
- Editors depend on the correct type-specific validators and draft-state contracts.
- Preview isolation and G-01 independence must be tested before Apply/Unapply is exposed.
- Integration/acceptance follows implementation of all required P0 surfaces.
- Stage 7 persistence/import/export/backup work is outside these waves and remains NOT STARTED.

## Parallel execution constraints

- Parallelize only tasks with stable interfaces and disjoint file ownership.
- Do not let two agents edit the same file or canonical contract concurrently.
- Every task must record source, owner, dependencies, exact files, expected evidence and stop conditions.
- A blocked task must not stop unrelated authorized work; record the blocker and continue only with independent tasks.
- Do not repeat completed architecture/Stage 4/CI checks unless a relevant source changes.
- Maintain one authoritative ledger; do not create competing priority tables. §29.1 remains the sole P0/P1/P2 source.

## Current gates

- G-04: CI #116 SUCCESS for typecheck/lint/format/tests/build; technical recommendation ACCEPT WITH CONDITIONS; owner decision remains pending.
- G-07: Action visual/icon records still require review against the installed icon set.
- G-08: actual runtime/accessibility device checks NOT VERIFIED; performance NOT MEASURED.
- ADR-002: PROPOSED; production parser/CM6 semantic decorations remain blocked.
- Stage 7: NOT STARTED.
- Wave 1: NOT STARTED; requires a separate owner decision after this checkpoint.
