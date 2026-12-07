# COMPREHENSIVE PRODUCT REMEDIATION BACKLOG — 2ESDS

- **Task ID:** 2ESDS-OWNER-COMPREHENSIVE-AUDIT-02
- **Date:** 2026-12-07
- **Report:** [COMPREHENSIVE_PRODUCT_AUDIT_REPORT.md](COMPREHENSIVE_PRODUCT_AUDIT_REPORT.md) · **Matrix:** [COMPREHENSIVE_PRODUCT_AUDIT_MATRIX.md](COMPREHENSIVE_PRODUCT_AUDIT_MATRIX.md)
- Priorities: **P1** gate/compliance · **P2** acceptance-critical · **P3** quality

| ID | P | Item | Status | Owner | Dependency | Next step | Closure criterion |
|---|---|---|---|---|---|---|---|
| R1 | P1 | Dependency remediation merged via [PR #18](https://github.com/MyFajr/2esds/pull/18); vitest 4.1.12, eslint-plugin-obsidianmd 0.6.0, eslint-plugin-n 17.21.2 override | MERGED — merge commit 304ab00; final default-branch CI SUCCESS at 052f647 | Executor | merged | Run fresh npm audit on exact default HEAD and record result | Full-tree and production-tree audit = 0 on default HEAD; full quality gate green |
| R2 | P1 | MIT license merged via [PR #17](https://github.com/MyFajr/2esds/pull/17); GitHub repository metadata and default-branch package.json both report SPDX MIT | MERGED — merge commit 012e51b | Executor | merged | Keep third-party notices intact; no further license change unless evidence requires it | LICENSE, package metadata, README and GitHub license detection agree |
| R3 | P2 | Desktop runtime QA in isolated temporary vault: install/load, settings, view lifecycle, Reading/Live Preview apply-remove, import/export, undo/redo, object versions, popout windows, error paths, unload/reload | NOT VERIFIED — attempt available host/runtime options; do not substitute source tests for host QA | Executor if real host available; otherwise owner | merged HEAD 052f647 | Execute checklist and record environment, artifact hash, steps and evidence in E-RT-DESKTOP | E-RT-DESKTOP VERIFIED with dated reproducible run |
| R4 | P2 | Android runtime QA on real Android device or genuine Android emulator: install/load, touch-only flows, orientation, suspend/resume, low-memory recovery, large library/note, import/export, unload/reload | NOT VERIFIED — desktop emulation is not Android acceptance | Executor if real Android environment available; otherwise owner | merged HEAD 052f647 | Execute checklist and record Android/WebView/Obsidian versions and artifact hash in E-RT-ANDROID | E-RT-ANDROID VERIFIED with dated run |
| R5 | P2 | Accessibility: keyboard-only, focus order/restoration, screen reader, contrast, touch targets, text scaling, narrow panes and long labels | NOT VERIFIED — combine with real host/device sessions; automated scan is not sufficient | Executor if host available; otherwise owner | R3/R4 | Execute manual + automated checklist and record evidence in E-A11Y | E-A11Y VERIFIED with dated host/device evidence |
| R6 | P2 | Performance + failure injection: synthetic fixtures at small/typical/large/stress sizes; cold/warm startup, first render, update, search/filter, bulk operations, import/export, CPU/memory, repeated lifecycle cycles, interrupted writes/cancellation/retry/recovery; report median/p95 where meaningful | NOT MEASURED — run source-level benchmarks independently, then host/device measurements where available | Executor if measurable environment available; otherwise owner | R3/R4 for host/device figures | Record versions, fixture sizes, repetitions and results in E-PERF | E-PERF contains reproducible measurements; host/device status separately classified |
| R7 | P3 | Popout-window safety changes merged via [PR #19](https://github.com/MyFajr/2esds/pull/19) | MERGED — merge commit 354faa3; host behavior remains part of R3 | Executor | merged | Verify lint/API compatibility on final default HEAD; include popout scenarios in R3 | Code-level warnings addressed and real popout behavior verified in R3 |
| R8 | P3 | Double-dispose idempotency and ZIP entry-name fuzz tests merged via [PR #20](https://github.com/MyFajr/2esds/pull/20) | MERGED — merge commit c4df61c | Executor | merged | Re-run full gate on merged default HEAD; add tests only for newly evidenced gaps | Tests present and passing on final default HEAD |
| R9 | P3 | npm 10.9.9 arborist / npm-11 lockfile workflow note merged via [PR #21](https://github.com/MyFajr/2esds/pull/21) | MERGED — merge commit 052f647 | Executor | merged | Keep developer setup instructions aligned with supported tooling | Documentation readback matches final default HEAD |

## Immediate next actions

1. Reconcile the exact merged default HEAD 052f647921a037ca94ae0654562bd43726296f8a; post-merge CI run [47750591800](https://github.com/MyFajr/2esds/actions/runs/47750591800) is SUCCESS.
2. Run fresh npm ci, npm audit (full + production), and npm run check:full on this exact HEAD; publish command output/evidence.
3. Close Addendum A1–A3: production artifact/ZIP + isolated install, supported upgrade/migration matrix, rollback/downgrade/restore safety.
4. Continue R3–R6 (Desktop, Android, accessibility, performance/failure injection) wherever real environments are available. If unavailable, finish all independent work and leave exact host/device gaps NOT VERIFIED/NOT MEASURED.

The one-time merge authorization covered only existing PRs #17–#21, all now merged. Future PRs remain open for owner review unless separately authorized.

## Explicitly out of scope (unchanged)

Release/publication work (excluded by ТЗ), Stage 8 / production parser / CM6 start, semantic contract changes, vault/`data.json` access.

## R10–R12 — Additional engineering gates from Addendum A (mandatory)

| ID | P | Item | Status | Owner | Dependency | Next step | Closure criterion |
|---|---|---|---|---|---|---|---|
| R10 | P1 | Production artifact and installable ZIP: exact source provenance, clean production build, manifest/package/version consistency, ZIP inventory/path/size/hash, exclude secrets/test files/backups/data.json, isolated install/load/unload/reload | NOT VERIFIED on merged HEAD — post-merge CI is green, but CI alone does not prove installable ZIP integrity or actual installation | Executor | merged HEAD 052f647 | Build and inspect exact artifact; install in isolated Obsidian host if available | Artifact hashes/inventory and install evidence published; otherwise installation explicitly NOT VERIFIED |
| R11 | P1 | Upgrade compatibility and data preservation: derive supported old versions/schemas, synthetic fixtures, settings/library preservation, idempotency, interrupted migration, retry, malformed input and write-failure recovery | PARTIAL / NOT VERIFIED across full supported matrix | Executor | R10 build + schema/history inventory | Create compatibility matrix and before/after hash evidence; add regression tests for gaps | Every supported path has passing synthetic migration evidence and no silent data loss |
| R12 | P1 | Rollback/downgrade/recovery: old→current→old, edits after upgrade, interrupted upgrade, backup restore, unknown/newer schema refusal, re-upgrade after rollback | NOT VERIFIED | Executor | R11 migration matrix | Establish real rollback contract; test synthetic scenarios and restore backups in disposable environment | Unsafe downgrade prevented or documented safe recovery proven; no unsupported rollback claim |