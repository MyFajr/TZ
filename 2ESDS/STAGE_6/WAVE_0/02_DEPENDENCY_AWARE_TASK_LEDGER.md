# Stage 6 — dependency-aware task ledger

**Status date:** 2026-12-03  
**Scope:** Wave 0 complete; Wave 1 implementation in progress under separate owner authorization.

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
| 1 | 6.1 UI Foundation; shared contract/capability implementation planning | G-04 accepted; Wave 1 owner authorization received 2026-12-03 | UI tokens/styles and pure accessibility contracts can proceed independently with disjoint files | G-07 icon/action record review remains required before icon work |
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

- G-04: OWNER ACCEPTED WITH CONDITIONS — Vanilla TypeScript + native Obsidian API; CI #116 SUCCESS for the disposable spike.
- G-07: Action visual/icon records still require review against the installed icon set.
- G-08: actual runtime/accessibility device checks NOT VERIFIED; performance NOT MEASURED.
- ADR-002: PROPOSED; production parser/CM6 semantic decorations remain blocked.
- Stage 7: NOT STARTED.
- Wave 1: IN PROGRESS; owner authorization received 2026-12-03. 6.1 UI Foundation initial package implemented on feature/stage-6-ui-foundation; CI #136 SUCCESS on ae40d7421073118a7aa5487ba9c13e420c658292. Runtime/device QA remains NOT VERIFIED; performance NOT MEASURED.


## Wave 1 implementation status — 2026-12-03

| Task | Status | Evidence |
|---|---|---|
| W1-01 Create isolated implementation branch from Stage 4 | DONE — VERIFIED | feature/stage-6-ui-foundation; base ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec |
| W1-02 UI foundation tokens | DONE — CI VERIFIED | src/features/shared-ui/tokens.ts; fixed AMOLED profile, UI namespace separate from note Palette/Background |
| W1-03 Scoped UI stylesheet | DONE — CI VERIFIED | src/features/shared-ui/stylesheet.ts; root-scoped selectors, container queries, reduced-motion support |
| W1-04 Native presentation primitives | PARTIAL — CI VERIFIED | button, card, text input, select, checkbox, inline message, dialog shell; no production wiring |
| W1-05 Accessibility contracts/lifecycle cleanup | PARTIAL — CI VERIFIED | accessible name/description helpers, listener cleanup test; full keyboard/screen-reader runtime still unverified |
| W1-06 Icon/action visual records | OPEN — G-07 | No icon keys added or guessed |
| W1-07 Runtime/device and performance evidence | DEFERRED | NOT VERIFIED / NOT MEASURED |

**CI #136:** SUCCESS on ae40d7421073118a7aa5487ba9c13e420c658292; TypeScript, ESLint, Prettier, unit tests and build passed. CI #135 failure was a type-only footer mismatch and was corrected before #136.

**Branch comparison:** 17 ahead / 0 behind relative to feature/phase-4-rendering-engine; six added files. No production entry wiring, dependencies, build config, PR, merge, default branch, user data or Obsidian settings changed.
