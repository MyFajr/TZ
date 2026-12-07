# COMPREHENSIVE PRODUCT REMEDIATION BACKLOG — 2ESDS

- **Task ID:** 2ESDS-OWNER-COMPREHENSIVE-AUDIT-02
- **Date:** 2026-12-07
- **Report:** [COMPREHENSIVE_PRODUCT_AUDIT_REPORT.md](COMPREHENSIVE_PRODUCT_AUDIT_REPORT.md) · **Matrix:** [COMPREHENSIVE_PRODUCT_AUDIT_MATRIX.md](COMPREHENSIVE_PRODUCT_AUDIT_MATRIX.md)
- Priorities: **P1** gate/compliance · **P2** acceptance-critical · **P3** quality

| ID | P | Item | Status | Owner | Dependency | Next step | Closure criterion |
|---|---|---|---|---|---|---|---|
| R1 | P1 | **Merge PR #18** — dependency remediation: 0 npm audit vulnerabilities (vitest 4.1.12, eslint-plugin-obsidianmd 0.6.0, eslint-plugin-n 17.21.2 override); check:full EXIT 0 / 428 tests; CI 47721093831 SUCCESS | OPEN (implemented, awaiting merge — executor not authorized to merge) | Owner / next authorized step | none | Review and merge [PR #18](https://github.com/MyFajr/2esds/pull/18); register B6/C6 → CLOSED | `npm audit` = 0 on default branch; gate green |
| R2 | P1 | **Merge PR #17** — MIT license: root `LICENSE` (© 2026 MyFajr), `package.json` MIT, README aligned; CI 47720659353 SUCCESS | OPEN (implemented, awaiting merge) | Owner / next authorized step | none | Review and merge [PR #17](https://github.com/MyFajr/2esds/pull/17); register B1 → CLOSED; GitHub license detection = MIT | LICENSE on default; community-submission license gate cleared |
| R3 | P2 | Desktop runtime QA (Obsidian stable, isolated temp vault): plugin load, settings, view open/close/repeat, Reading/Live Preview apply-remove, import/export round trip, undo/redo, object versions, popout windows (validates R7 fixes) | NOT VERIFIED (BLOCKED: host) | Owner | R1/R2 merged (test the fixed tree) | Run checklist, record results to evidence ledger E-RT-DESKTOP | E-RT-DESKTOP VERIFIED with dated run |
| R4 | P2 | Android runtime QA (device, isolated temp vault): install via manual copy, load time, touch flows, orientation change, suspend/resume, low-memory recovery, large-library behavior | NOT VERIFIED (BLOCKED: device) | Owner | R1/R2 merged | Run checklist → E-RT-ANDROID | E-RT-ANDROID VERIFIED |
| R5 | P2 | Accessibility host QA: keyboard-only operation, focus order/restoration, screen reader (aria-label/labelledby audit), contrast on device, touch targets, text scaling | NOT VERIFIED (BLOCKED: host) | Owner | can combine with R3 | Run a11y checklist → E-A11Y | E-A11Y VERIFIED |
| R6 | P2 | Performance measurement + failure-injection matrix on host: procedure — fixtures small/typical/large/stress (e.g., 10/100/1 000 items; note with 50/200/1 000 spans; ZIP 1/10/50 MiB); measure cold/warm onload, first render, update latency, import/export wall time; DevTools Performance + Memory across 10 open/close/reload cycles; median+p95; kill-during-write recovery runs; record Node/Obsidian/device | NOT MEASURED (BLOCKED: host) | Owner | R3 host session | Execute procedure → E-PERF | E-PERF MEASURED with dated numbers |
| R7 | P3 | Popout-window robustness: address 16 obsidianmd-0.6.0 warnings — `prefer-instanceof` (`.instanceOf(HTMLElement)`) in `reading-view-adapter.ts:43,45,70`, `prefer-active-doc` (`activeDocument`) in `reading-view-adapter.ts:62`, `esds-main-view.ts:25`, replace deprecated `setWarning` (`package-file-io.ts:147,597`) with `setDestructive()`; verify with popouts on host (R3) | OPEN (documented; fix requires runtime verification) | Executor after R3 | R3 | Dedicated branch + focused PR, gate + host popout check | lint warnings resolved; popout behavior verified on host |
| R8 | P3 | Internal quality: double-dispose property test for plugin/view; property-based tests for ZIP entry-name guard (fuzz `..`/absolute/backslash/unicode); optional split of `register-actions.ts` by action group; coverage not used as proxy | OPEN | Executor (proportionate, on demand) | R1/R2 | One focused PR per item after R1/R2 merge | tests merged; no behavior change |
| R9 | P3 | Documentation: keep CURRENT_CONTEXT as single current-status source; add development note about npm 10.9.9 arborist bug + lockfile generated with npm 11 in `docs/development/setup.md` on a future doc PR | OPEN | Executor | R1 merge (fact final) | small doc PR | setup doc updated |

## Immediate single next action

**Review and merge PR #17 and PR #18** (both green, minimal, behavior-preserving). After merge: re-run the quality gate on default once (expected green), then schedule the host/device sessions R3–R6.

## Explicitly out of scope (unchanged)

Release/publication work (excluded by ТЗ), Stage 8 / production parser / CM6 start, semantic contract changes, vault/`data.json` access.
