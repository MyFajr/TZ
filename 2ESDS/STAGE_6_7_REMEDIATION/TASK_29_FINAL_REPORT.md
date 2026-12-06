# Task 29 — Final Independent Re-audit and Gap-Closure Report

**Status:** EXECUTION COMPLETE / SOURCE-CI VERIFIED (не OWNER ACCEPTANCE — приёмка за владельцем)  
**Date:** 2026-12-06  
**Specification:** [TASK_29_INDEPENDENT_REAUDIT_AND_REMAINING_GAPS.md](./TASK_29_INDEPENDENT_REAUDIT_AND_REMAINING_GAPS.md)  
**Execution Log:** [TASK_29_EXECUTION_LOG.md](./TASK_29_EXECUTION_LOG.md)  
**Evidence Matrix:** [TASK_29_EVIDENCE_MATRIX.md](./TASK_29_EVIDENCE_MATRIX.md)

## 1. Baseline

- Code repo / branch / exact SHA: `MyFajr/2esds`, `work/aud-006-009-closure` @ `d39d63c28180f55db01036149f628d77f9d40486` (verified live, local = remote, same SHA on mirror `feature/aud-006-009-closure`, working tree clean).
- Docs repo / branch / exact SHA: `MyFajr/TZ`, `work/task-29-post-task28-gap-closure`, starting HEAD `0dbdba49e7ea2149de699d9f72a72623c7c2b6a8` (Task 28 final docs SHA); spec commit `19ae3c1058d7297460421514b12c18070cd9eb7b`.
- Baseline `npm run check` EXIT + counts: EXIT=0 — typecheck, lint (0 errors), format:check, **47 test files / 340 tests passed**, production build (re-run at baseline SHA before any changes).
- Baseline CI: run [47685552488 SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47685552488) on exact `d39d63c28180f55db01036149f628d77f9d40486` (from Task 28; re-verified as covering the baseline SHA).
- Working tree: clean in both repos at start; no uncommitted changes before each batch.

## 2. Finding results

- AUD-006: **CLOSED** — export cancellation is real (operation-scoped `activeExport` handle; cancel checked before encode and before the `saveZipFile` commit point; no-op cancel → honest warning); `action.import.background`/`action.import.bundle` execute a scoped pipeline (`runScopedImport`) instead of delegating to `action.import.palette` (replace-mode scope enforced structurally, merge-mode via scoped `selectedKeys`); `action.object.versions.open` and `action.operation.report.open` open real overlays (`object-versions`, `operation-report`) instead of toast summaries. Commit `b061b729cb3e9fe4d0b14f6e0bb77ee8ab7c1784`.
- AUD-007: **CLOSED** — `filterPanelOpen`, `validationDetailsOpen`, `previewScale` are consumed by the framework-free `MainViewRenderer` (filter panel with state attributes, validation details block with per-issue lines, preview surface resized by contract scales `PREVIEW_SCALES`); diagnostics copy report button added to settings-help. Commit `5ca13ade1a79ef5a3133d64e9dd3a49fc7f423aa`.
- AUD-008: **CLOSED** — new `activity-history` destination (13th) with a real durable Activity History screen from `library.listActivity()` per B10; `action.library.open.activity-log` / `action.activity-log.event.open` navigate instead of toast-only; `action.activity-log.filter` changes the rendered event list via nav-backed filters; clear (two-step armed) and rotate work with durable readback; independent reload via write → recreate repository → new session. Commit `8629c1fd0818f7b1ea5709247a94e029818be6d6`.
- AUD-009: **CLOSED** — `moveToCategory` and `updateTags` are captured (object version + undo entry with before/after payload, `contentHash` recompute, CAS revision, reversible durable activity with `undoRef`); rejections stay capture-free; retention drops now append durable meta-events (20 versions / 50 undo entries); bulk `action.category.move-items` returns warning tone on partial failure. ADR-003 addendum appended (append-only). Commit `2aeb7edc60166e08ea52bdd7a99518b1aceb2088`.
- Stage 6 scroll virtualization: **OPEN — owner decision, not implemented.** Measured evidence: 12 item cards in DOM independent of a 10000-item catalog (paging/search/filter/empty stable); no scroll/resize-driven loading exists; `computeLazyWindow` in `lazy-window.ts` is dead code (unreferenced in production). Contract conflict spec:281 (viewport lazy rendering) vs spec:2558 («pagination/virtualization») requires an owner decision; options A/B/C with criteria recorded in Execution Log Checkpoint 007. Commit `a8bd83bc7ac1611bda10aea52366156b9eb23c61`.
- Task 28 test-count discrepancy 8/9: **CLOSED (corrected)** — real run of `stage7-activity-history.test.ts` = **8 tests**, both at final HEAD and by `it(`-count in baseline `d39d63c`; the «9» in the Task 28 report summary was wrong. Historical Task 28 text left untouched (append-only policy); correction recorded here and in the Evidence Matrix. Other Task 28 counts (9/11/9/10) re-verified by real runs and match.

## 3. Implemented changes

All code changes on `MyFajr/2esds`, branch `work/task-29-post-task28-gaps` (6 commits over baseline `d39d63c`); base branch `feature/stage-7-persistence` untouched; no PR, no merge.

| Commit | Files | Behavior | Tests |
|---|---|---|---|
| `5ca13ad` (AUD-007) | new `src/features/navigation/main-view-renderer.ts`; `esds-main-view.ts` thin adapter; `plugin.ts` wiring | filter panel, validation details, preview scale surface, diagnostics copy — all state fields consumed by the real render path; view render made unit-testable without the `obsidian` package | new `tests/unit/aud007-view-renderer.test.ts` — 14 tests |
| `8629c1f` (AUD-008) | `navigation/types.ts` + `navigation-controller.ts` (new destination `activity-history`, filter/event state, `setOverlay`), `register-actions.ts`, `main-view-renderer.ts`, new `tests/helpers/ui-harness.ts` | durable Activity History screen (newest-first, B10 columns), nav-backed filters, event details overlay, two-step clear, rotate; home entry button | new `tests/unit/aud008-activity-history-ui.test.ts` — 18 tests |
| `b061b72` (AUD-006) | `register-actions.ts` (`activeExport`, `runScopedImport`, overlay-opening handlers), `main-view-renderer.ts` (`renderVersionsOverlay`, `renderOperationReportOverlay`, details/home buttons), harness `journal`/`fileIO` options | real export cancellation before the save commit point; scoped background/bundle imports; versions/report open actions open real overlays | new `tests/unit/aud006-open-actions-and-export.test.ts` — 12 tests |
| `2aeb7ed` (AUD-009) | `library-repository.ts` (`moveToCategory`/`updateTags` capture, retention meta-events), `register-actions.ts` (bulk warning tone), ADR-003 addendum | capture of category/tag mutations (versions + undo + reversible activity), capture-free rejections, durable retention indication, honest bulk feedback; one stale-revision test re-based on `trash()` | new `tests/unit/aud009-capture-and-bulk.test.ts` — 12 tests; `stage7-undo-redo.test.ts` updated (invariant preserved) |
| `a4e74ef` (Batch 5, tests only) | new `tests/integration/stage7-persistence-faults.test.ts` | host-backed round trip (write → recreate → load, undo in restored repo, generation continuation), transient/permanent save failure (rollback persisted; session unhealthy blocks retry), GENERATION_CONFLICT (session + dispatcher), malformed envelope (no overwrite), interrupted save (OUTCOME_UNKNOWN ×2), no-false-success ordering | new — 10 tests |
| `a8bd83b` (Batch 6, tests only) | new `tests/unit/stage6-catalog-dom-bound.test.ts` | DOM bound measurement: exactly 12 item cards at 10000 items, stable across paging/search/filter/empty — evidence for the scroll-virtualization owner decision; no production code changed | new — 2 tests |

Gate progression per batch: 47/340 → 52/354 (48 files) → 49/372 → 50/384 → 51/396 → 52/406 → **53 files / 408 tests** at final HEAD.

## 4. Verification

All rows executed at the exact final code SHA unless noted.

| Check | Command / run | Result | Exact SHA |
|---|---|---|---|
| TypeScript | `npm run check` (typecheck step) | EXIT=0, 0 errors | `a8bd83bc7ac1611bda10aea52366156b9eb23c61` |
| Lint | `npm run check` (lint step) | EXIT=0, 0 errors (39 pre-existing warnings) | `a8bd83bc7ac1611bda10aea52366156b9eb23c61` |
| Format | `npm run check` (format:check step) | EXIT=0 | `a8bd83bc7ac1611bda10aea52366156b9eb23c61` |
| Unit + integration + view tests | `npm run check` (test step) | EXIT=0, **53 test files / 408 tests passed** (baseline 47/340; +68 tests, +6 files) | `a8bd83bc7ac1611bda10aea52366156b9eb23c61` |
| Build | `npm run check` (build step) | EXIT=0, production build OK | `a8bd83bc7ac1611bda10aea52366156b9eb23c61` |
| GitHub Actions | [run 47692748732](https://github.com/MyFajr/2esds/actions/runs/47692748732) (`feature/**` trigger branch `feature/task-29-post-task28-gaps` with the same exact commit; `work/**` is not a `ci.yml` trigger — documented per §11) | **SUCCESS**, head SHA `a8bd83bc7ac1611bda10aea52366156b9eb23c61` | `a8bd83bc7ac1611bda10aea52366156b9eb23c61` |
| 27 Action ID re-pass | grep counts of registered handlers + referencing test files (Checkpoint 008 table); AUD-007/008/009 re-verified end-to-end by UI tests | 27/27 have handler + test file; 56 new UI/repository tests pass | `a8bd83bc7ac1611bda10aea52366156b9eb23c61` |
| Test-count recount | `npx vitest run tests/unit/stage7-activity-history.test.ts` → 8 passed; `git show d39d63c:... \| grep -c it(` → 8 | 8 (not 9); other counts 9/11/9/10 confirmed | `a8bd83bc7ac1611bda10aea52366156b9eb23c61` / `d39d63c28180f55db01036149f628d77f9d40486` |
| GitHub readback | `gh api` of both code branches and all changed TZ documents after push; re-check of CI head SHA | VERIFIED — results in Execution Log Checkpoint 008 readback addendum | see addendum |

## 5. Residuals

- Desktop/Android runtime: **NOT VERIFIED** — no real Obsidian host/device environment; host-only behaviors (clipboard bridge, real persistence, overlay focus) verified by mock harnesses only, which do not substitute host QA per §13.
- Performance/heap: **NOT MEASURED** — no device; the DOM-bound measurement (12 cards @ 10000 items) is not a performance claim.
- Owner-only decisions: scroll virtualization **OPEN** — options A/B/C with decision criteria in Execution Log Checkpoint 007; not implemented to avoid inventing an owner decision.
- Any remaining OPEN/PARTIAL findings: none besides the above. 19 matrix rows CLOSED, 1 OPEN (owner), 2 NOT VERIFIED/NOT MEASURED. Bundle/background-specific manifest differentiation beyond kind scoping remains a product decision if ever required (recorded in Evidence Matrix, not a regression).
- OWNER ACCEPTANCE, merge, PR creation, default-branch changes, and Stage 8: not claimed, not performed — owner decisions.

## 6. Publication

- Code branch + exact final SHA: `work/task-29-post-task28-gaps` @ `a8bd83bc7ac1611bda10aea52366156b9eb23c61`; mirror `feature/task-29-post-task28-gaps` @ the same exact commit (CI trigger branch, no merge, no rewrite).
- Matching CI: [run 47692748732 SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47692748732) on `a8bd83bc7ac1611bda10aea52366156b9eb23c61`.
- Docs branch + final commit: `work/task-29-post-task28-gap-closure`; closing documentation commit (Final Report + CURRENT_CONTEXT §9.84 + readback addendum) recorded in the Execution Log readback addendum after push.
- Readback: performed after push via `gh api` — both code branch heads, CI head SHA, and every changed TZ document on the pushed branch re-read from GitHub; results recorded in the Checkpoint 008 readback addendum (append-only).
- CURRENT_CONTEXT URL: [2ESDS/CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md), entry §9.84.

## 7. Conclusion

Task 29 independently re-verified Task 28's claims at the exact live code HEAD, confirmed the evidence leads, and closed the verified gaps with end-to-end UI/repository/host-mock evidence: AUD-006, AUD-007, AUD-008, AUD-009 re-closed with 56 new tests (408 total) and a full quality gate plus matching CI SUCCESS on the exact final SHA. The persistence durability claims were re-proven by fault-injection and write → recreate → load round-trip tests with no false success on failure. The Task 28 «9 tests» claim for `stage7-activity-history.test.ts` was corrected to 8 (append-only; historical text untouched).

Verified: gate EXIT=0 (typecheck, lint, format, 53 files / 408 tests, production build) and CI run 47692748732 SUCCESS, both at `a8bd83bc7ac1611bda10aea52366156b9eb23c61`; GitHub readback of code branches, CI SHA, and all changed documents — VERIFIED (see readback addendum).

Not verified / open: scroll virtualization remains OPEN pending the owner's choice among options A/B/C; Desktop/Android host QA NOT VERIFIED; performance/heap NOT MEASURED. All §13 DoD items applicable to the executor are satisfied; host/device QA and performance measurements are explicitly excluded from DoD per §13 for lack of a host environment.

OWNER ACCEPTANCE, merge, PR, and Stage 8 are not claimed and remain owner decisions. Next step: owner review of `work/task-29-post-task28-gaps` (+ `feature/task-29-post-task28-gaps` mirror), the scroll-virtualization decision, and then Stage 8 only by separate owner approval.
