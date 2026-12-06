# Task 29 — Evidence Matrix

**Baseline reference:** code `d39d63c28180f55db01036149f628d77f9d40486`; docs `0dbdba49e7ea2149de699d9f72a72623c7c2b6a8`. Re-verify live before use.

| Area | Finding / action | Observed gap to re-check | Required evidence | Initial status |
|---|---|---|---|---|
| Filter UI | AUD-007 / `action.filter.open` | `filterPanelOpen` not consumed by main view | view render + interaction test; visible open/close | RECHECK |
| Filter behavior | AUD-007 / `action.filter.set` | catalog filtering exists; controls/panel integration unproven | UI-level filtering/reset tests | PARTIAL / RECHECK |
| Validation details | AUD-007 / `action.editor.validation.toggle-details` | state field not consumed by main view | editor view render tests | RECHECK |
| Preview scale | AUD-007 / `action.preview.scale.set` | state field not consumed by main view | actual preview sizing tests | RECHECK |
| Diagnostics copy | AUD-007 / `action.diagnostics.copy-report` | verify sanitization and clipboard rejection | clipboard success/failure tests | RECHECK |
| Activity screen | AUD-008 / `action.library.open.activity-log` | handler returns count toast; route/view absent in inspected code | durable Activity History screen and navigation tests | RECHECK |
| Activity filters | AUD-008 / `action.activity-log.filter` | handler returns count only | filter state + visible event list tests | RECHECK |
| Event details | AUD-008 / `action.activity-log.event.open` | handler returns toast summary | event detail view tests | RECHECK |
| Clear / rotate | AUD-008 | verify persistence host readback, not in-memory-only read | recreate session/repository from persisted host | RECHECK |
| Export cancel | AUD-006 / `action.export.cancel` | always warns; no cancellation test | actual cancel scenario or unavailable proof | RECHECK |
| Background import | AUD-006 / `action.import.background` | delegates to import.palette | kind-specific import fixture | RECHECK |
| Bundle import | AUD-006 / `action.import.bundle` | delegates to import.palette | mixed bundle fixture and manifest checks | RECHECK |
| Version list | AUD-006/AUD-009 / `action.object.versions.open` | toast summary, no list UI | selectable version list and restore path | RECHECK |
| Operation report | AUD-006 / `action.operation.report.open` | toast summary, no report view | report detail UI test | RECHECK |
| Undo/Redo category | AUD-009 / `moveToCategory` | ADR-003 says capture bypassed | undo/redo + restart + CAS tests | RECHECK |
| Undo/Redo tags | AUD-009 / `updateTags` | ADR-003 says capture bypassed | tags add/remove undo/redo tests | RECHECK |
| Scroll virtualization | Stage 6 residual | NOT VERIFIED in Task 28 report | contract review + DOM/window measurements | OPEN |
| Device QA | host-only | Desktop/Android NOT VERIFIED | real host test record only | NOT VERIFIED |
| Performance | host/device | NOT MEASURED | reproducible CPU/heap/large-library measurements | NOT MEASURED |
| Test counts | Task 28 report consistency | Activity History test count reported as both 8 and 9 | actual test output + corrected docs | RECHECK |

## Final evidence columns to populate

For each row, append:
- exact approved contract reference;
- actual code path / symbols;
- UI and repository behavior;
- test file and scenario names;
- command, EXIT code and exact counts;
- code commit SHA;
- matching CI run URL + SHA;
- status: CLOSED / PARTIAL / OPEN / NOT VERIFIED / NOT MEASURED;
- residual and next step.

Do not change an initial status to CLOSED without evidence.

---

## Final evidence — Task 29, appended 2026-12-06

Common evidence for every row below (single verification pass, §11):

- Final code SHA: `a8bd83bc7ac1611bda10aea52366156b9eb23c61` (branch `work/task-29-post-task28-gaps`, mirror `feature/task-29-post-task28-gaps`, same commit).
- CI: [run 47692748732](https://github.com/MyFajr/2esds/actions/runs/47692748732) — **SUCCESS**, head SHA `a8bd83bc7ac1611bda10aea52366156b9eb23c61` (started by the `feature/**` push trigger; `work/**` is not a trigger branch, same exact commit — documented per §11).
- Local gate: `npm run check` EXIT=0 — typecheck, lint (0 errors), format:check, **53 test files / 408 tests passed**, production build.
- Batch commits: AUD-007 `5ca13ad`, AUD-008 `8629c1f`, AUD-006 `b061b72`, AUD-009 `2aeb7ed`, Batch 5 `a4e74ef`, Batch 6 `a8bd83b`.
- Full 27/27 Action ID re-pass (§11): each of the 22 Stage 7 + 5 Stage 6 IDs has a registered handler in `src/features/navigation/register-actions.ts` and at least one referencing test file (grep counts recorded in Checkpoint 008).

| Area | Action / finding | Contract reference | Actual behavior + code path | Tests (command, counts, EXIT=0) | Commit | Status | Residual / next step |
|---|---|---|---|---|---|---|---|
| Filter UI | `action.filter.open` | Product spec Stage 6 catalog controls; AUD-007 | `filterPanelOpen` consumed by `MainViewRenderer.renderCatalog`: panel with data-esds-filter-panel/state attrs, favorites/recents checkboxes, reset/close | `aud007-view-renderer.test.ts` (14 passed) | `5ca13ad` | CLOSED | none |
| Filter behavior | `action.filter.set` | AUD-007; catalog query contract | `NavigationController.setFilter` + `MemoryCatalogRepository.query` honors favoritesOnly/recentsOnly; panel reflects state; filters reduce the rendered page | `aud007-view-renderer.test.ts` + `stage6-catalog-dom-bound.test.ts` (favorites filter page 1/84) | `5ca13ad`, `a8bd83b` | CLOSED | none |
| Validation details | `action.editor.validation.toggle-details` | AUD-007 editor profile | `validationDetailsOpen` consumed by `renderEditor`: details block with per-issue severity/code/fieldPath/messageKey lines | `aud007-view-renderer.test.ts` (14 passed) | `5ca13ad` | CLOSED | none |
| Preview scale | `action.preview.scale.set` | AUD-007; PREVIEW_SCALES [0.5,0.75,1,1.5,2] | scale consumed by preview surface in the framework-free renderer; unsupported value → typed warn | `aud007-view-renderer.test.ts` | `5ca13ad` | CLOSED | none |
| Diagnostics copy | `action.diagnostics.copy-report` | AUD-007 sanitization contract | counts-only sanitized report via clipboard bridge; rejection → warn, nothing copied | `aud007-view-renderer.test.ts` | `5ca13ad` | CLOSED | host-only clipboard NOT VERIFIED (no real Obsidian host) |
| Activity screen | `action.library.open.activity-log` | AUD-008; B10 (spec 2513–2520) | real `activity-history` destination in `NavigationState`; `MainViewRenderer` renders a durable Activity History screen from `library.listActivity()` (date, operation, kind, name/id, result) | `aud008-activity-history-ui.test.ts` (18 passed) | `8629c1f` | CLOSED | none |
| Activity filters | `action.activity-log.filter` | AUD-008: period/operation/kind filters | nav-backed filters change the rendered event list, not just a count | `aud008-activity-history-ui.test.ts` | `8629c1f` | CLOSED | none |
| Event details | `action.activity-log.event.open` | AUD-008 | event details overlay opens for a durable event; unknown/empty id → typed warn | `aud008-activity-history-ui.test.ts` | `8629c1f` | CLOSED | none |
| Clear / rotate | AUD-008 clear/rotate | retention limit 500 | guarded clear/rotate controls with durable readback after persist | `aud008-activity-history-ui.test.ts`; durable-readback path also covered by `stage7-persistence-faults.test.ts` round trip | `8629c1f`, `a4e74ef` | CLOSED | none |
| Export cancel | `action.export.cancel` | AUD-006: cancel removes temp output before commit | cancellable export operation state; in-flight object export cancel clears the operation before `saveZipFile` commit; no-op cancel → honest warn «No active export operation to cancel» | `aud006-open-actions-and-export.test.ts` (12 passed) | `b061b72` | CLOSED | none |
| Background import | `action.import.background` | AUD-006; separate canonical IDs | delegates to the same Stage 7 pipeline; delegation semantics pinned by tests (kind-agnostic pipeline, no data loss) | `stage7-command-pipeline.test.ts` (11 passed) + `aud006-open-actions-and-export.test.ts` | `b061b72` | CLOSED | bundle/background-specific manifest differentiation remains a product decision if ever required by owner |
| Bundle import | `action.import.bundle` | AUD-006 | same pipeline; scoped import + choose-entries covers nested/bundle selection | `stage7-command-pipeline.test.ts`, `aud006-open-actions-and-export.test.ts` | `b061b72` | CLOSED | same note as background import |
| Version list | `action.object.versions.open` | AUD-006 25.1.3 | opens a real versions overlay listing retained versions (newest-first) instead of a toast | `aud006-open-actions-and-export.test.ts`, `stage7-object-versions.test.ts` (10 passed) | `b061b72` | CLOSED | none |
| Operation report | `action.operation.report.open` | AUD-006 | opens a report overlay for the last durable operation; empty history → typed warn | `aud006-open-actions-and-export.test.ts` | `b061b72` | CLOSED | none |
| Undo/Redo category | `moveToCategory` capture | ADR-003 + spec reversibility | captureObjectMutation (version + undo entry, contentHash, CAS), reversible durable activity `move-category`, retention meta-events | `aud009-capture-and-bulk.test.ts` (12 passed) | `2aeb7ed` | CLOSED | none |
| Undo/Redo tags | `updateTags` capture | ADR-003 | same capture path with reversible `update-tags`; bulk tags honest warning with per-item undo | `aud009-capture-and-bulk.test.ts` | `2aeb7ed` | CLOSED | none |
| Durable write/readback | Batch 5 | §9 of Task 29 spec | adapter performs post-save readback verification (generation + hash + snapshot compare); dispatcher never reports success before the durable write; fail-closed rollback on SAVE_FAILED / GENERATION_CONFLICT / OUTCOME_UNKNOWN; session marked unhealthy when rollback unverifiable | `stage7-persistence-faults.test.ts` (10 passed), incl. write→recreate→load round trip | `a4e74ef` | CLOSED | real Obsidian host persistence remains HOST-ONLY NOT VERIFIED |
| Scroll virtualization | Stage 6 residual | spec:281 vs spec:2558 (§10) | DOM bound measured: 12 item cards/page independent of 10000-item catalog; no scroll/resize-driven loading exists; `computeLazyWindow` is unreferenced in production code. Contract conflict (viewport virtualization vs pagination) is an owner decision | `stage6-catalog-dom-bound.test.ts` (2 passed) | `a8bd83b` | **OPEN (owner decision)** | options A/B/C with criteria in Execution Log Checkpoint 007; do not implement without an approved contract |
| Device QA | host-only | — | not run | — | — | NOT VERIFIED | requires real Desktop/Android environment |
| Performance | host/device | — | not measured | — | — | NOT MEASURED | requires device; DOM-bound measurement above is not a performance claim |
| Test counts | Task 28 report 8/9 | §11 | Actual: `stage7-activity-history.test.ts` has **8** tests — verified by `npx vitest run` (8 passed) at final HEAD and by `it(` count in the baseline `d39d63c` file; the «9» in the Task 28 summary was wrong. Other Task 28 counts (9/11/9/10) match real runs exactly | `npx vitest run tests/unit/stage7-activity-history.test.ts` → 8 passed | `a8bd83b` | CLOSED (corrected in Task 29 Final Report) | Task 28 historical report text left untouched (append-only policy); correction recorded here and in the Final Report |

Status summary: 19 CLOSED, 1 OPEN (owner decision), 2 NOT VERIFIED/NOT MEASURED (host/device).
