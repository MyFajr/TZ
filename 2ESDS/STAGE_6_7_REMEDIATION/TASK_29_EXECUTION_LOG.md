# Task 29 — Execution Log

**Правило:** append-only. Старые checkpoints не переписывать; корректировки добавлять отдельной записью.

## Checkpoint 000 — specification published / implementation not started

- Дата: 2026-12-06
- Code repository: https://github.com/MyFajr/2esds
- Expected code baseline: `work/aud-006-009-closure` @ `d39d63c28180f55db01036149f628d77f9d40486` (REPORTED; executor must verify live).
- Docs repository: https://github.com/MyFajr/TZ
- Docs branch: `work/task-29-post-task28-gap-closure`
- Docs starting HEAD: `0dbdba49e7ea2149de699d9f72a72623c7c2b6a8` (verified before Task 29 branch creation).
- Task 29 specification commit: `19ae3c1058d7297460421514b12c18070cd9eb7b`.
- Implementation status: NOT STARTED.
- Baseline tests/CI: NOT RE-RUN for Task 29.
- Initial source observations are listed in Task 29 §0; they are evidence leads to re-check, not final closure decisions.
- Next step: Batch 0 — verify live refs, clean tree, current source, exact baseline quality gate and CI; create code branch from verified exact SHA.

## Subsequent checkpoints

Append each checkpoint with:
- UTC timestamp;
- batch and exact repo/branch/HEAD;
- files/symbols inspected or changed;
- engineering decision and rationale;
- commands and exact exit codes;
- test names/counts;
- CI URL and exact SHA;
- GitHub readback result;
- blockers/residuals;
- next READY action.

## Checkpoint 001 — Batch 0 complete: baseline verified, §4.6 behavior map, code branch created

- UTC: 2026-12-06T18:50:10Z
- Batch: 0 (baseline, behavior map, branch creation, checkpoint).

### Live refs verified

- Code repo `MyFajr/2esds`, branch `work/aud-006-009-closure`, local HEAD = `d39d63c28180f55db01036149f628d77f9d40486` = remote (same SHA on both `work/aud-006-009-closure` and mirror `feature/aud-006-009-closure`), working tree clean. Matches §4 expected baseline.
- Docs repo `MyFajr/TZ`, branch `work/task-29-post-task28-gap-closure`, local HEAD = `70cd99ad65814f5e068f79d78432439d2a69cbea` (spec commit `19ae3c1058d7297460421514b12c18070cd9eb7b`), working tree clean; parent = `0dbdba49e7ea2149de699d9f72a72623c7c2b6a8` (Task 28 final docs SHA).
- Baseline `npm run check` re-run at baseline SHA before any changes: command `npm run check` in `MyFajr/2esds`, EXIT=0; vitest: 47 test files passed (47), 340 tests passed (340); typecheck/lint/format:check/build all passed. Matches Task 28 reported gate (47 files / 340 tests).

### Code branch created

- `work/task-29-post-task28-gaps` created from verified exact `d39d63c28180f55db01036149f628d77f9d40486` (per §4.7). No commits yet at this checkpoint.

### §4.6 behavior map — canonical contract → registered action → handler → state/repository → view → test → actual outcome

Sources read: `src/features/navigation/types.ts` (84 lines, full), `src/platform/obsidian/view/esds-main-view.ts` (577 lines, full), `src/features/navigation/register-actions.ts` (2364 lines, full), product spec `2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md` (contract tables lines 1093–1209, feedback profiles 25.1.2 lines 1068–1082, traceability 25.1.4 lines 1230–1245, section B10 lines 2513–2520), AGENTS.md, package.json.

| # | Lead | Contract (product spec) | Handler (register-actions.ts) | State/repository | View (esds-main-view.ts) | Test (Task 28) | Actual outcome at `d39d63c` |
|---|------|--------------------------|-------------------------------|------------------|--------------------------|----------------|------------------------------|
| 1 | AUD-007 filter panel | View profile: filter controls visible and state-driven | `action.catalog.filter.*` mutate `filterPanelOpen`/`filterFavoritesOnly`/`filterRecentsOnly` in NavigationState | Navigation state only | `renderCatalog` reads only `filterFavoritesOnly`/`filterRecentsOnly`; `filterPanelOpen` never referenced; no visible filter panel | State-value tests only | CONFIRMED GAP: state fields consumed by view? NO (`filterPanelOpen` unused) |
| 2 | AUD-007 validation details | Editor shows validation issues | handlers set `validationDetailsOpen` | Navigation state only | `renderEditor` shows `issues=${draft.issues.length}` count only; `validationDetailsOpen` never referenced | State-value tests only | CONFIRMED GAP: no details surface |
| 3 | AUD-007 preview scale | `PREVIEW_SCALES = [0.5, 0.75, 1, 1.5, 2]`; preview controls | handlers set `previewScale` | Navigation state only | no preview surface; `previewScale` never referenced | State-value tests only | CONFIRMED GAP: no preview surface consumes scale |
| 4 | AUD-008 activity history | B10 (lines 2513–2520): журнал действий (дата/время, тип действия, тип объекта, название/ID, результат); фильтры по периоду, операции, типу объекта | `action.library.open.activity-log` → toast со счётчиком; `action.activity-log.filter` → вычисляет число; `action.activity-log.event.open` → toast по `listActivity().find(id===eventId)`; clear/rotate handlers с readback работают | `library.listActivity()` durable data, rotation limit 500 | NO destination in `types.ts` (12 destinations), no screen in view switch | stage7-activity-history.test.ts (Task 28 report: 8 vs 9 tests discrepancy) | CONFIRMED GAP: data + handlers exist, UI screen does not; 3 actions return notifications instead of opening views |
| 5 | AUD-006 export cancel | 25.1.2 EXPORT profile: cancel = удалить временный файл, до commit | `action.export.cancel` → always warn «No active export operation to cancel»; `exportRecordsToZip` uses `fileIO.saveZipFile` without cancel token | no export operation state | none | integration test asserts warning only | CONFIRMED GAP: no cancellable export state; handler cannot cancel anything |
| 6 | AUD-006 versions/report open | 25.1.3: `action.object.versions.open` = «Открыть доступные версии/снимки объекта»; `action.operation.report.open` = открыть отчёт | both return toast text summaries (`listObjectVersions` / `listActivity()[0]`) | repository read APIs exist | no versions/report screen in view switch | toast-level tests | CONFIRMED GAP: READ actions do not open views |
| 7 | AUD-006 import background/bundle | 25.1.3 separate Action IDs | `action.import.background` and `action.import.bundle` both `dispatcher.dispatch("action.import.palette", ctx)` | full palette pipeline (pickZipFile→…→commitPreparedImport→report) | shared | palette-level tests only | TO VERIFY in Batch 3: whether shared pipeline preserves kind/bundle semantics per manifest contracts |
| 8 | AUD-009 moveToCategory/updateTags capture | ADR-003: durable undo/redo via capture; DESTRUCTIVE undo only if reversibility confirmed | `action.object.move-category` → `library.moveToCategory(...)`; `action.selection.tags.add/remove` → `library.updateTags(...)` — both bypass capture; `action.category.move-items` loops `moveToCategory` | ADR-003 documents bypass | n/a | existing AUD-009 tests cover undo of captured ops only | CONFIRMED: bypass exists; Batch 4 must decide reversible → capture, or document exclusion in ADR-003 addendum |
| 9 | Scroll virtualization | Stage 6 contract TBD | n/a | `lazy-window.ts` + catalog paging (pageSize 12) | `renderCatalog` pages | lazy-window tests (2) | OPEN carried from Task 28; Batch 6 re-verification |
| 10 | Test count discrepancy 8/9 | n/a | n/a | n/a | n/a | Task 28 report inconsistency | To recount by actual run in Batch 7 |

### Decisions

- All 8 evidence leads from §0 confirmed by direct source reading at live baseline HEAD; none contradicted. They remain leads until Batch evidence is produced.
- Batch 1 will first survey the existing test infrastructure (`tests/` tree) to determine how view-level rendering can be tested before modifying `esds-main-view.ts`.
- Baseline gate result recorded above; no CI re-run for the unchanged baseline commit (Task 28 CI run 47685552488 SUCCESS already covers exact `d39d63c…`).

### Commands and exit codes

- `git rev-parse HEAD` in both repos — verified SHAs above.
- `npm run check` — EXIT=0 (47 test files / 340 tests, build production OK).
- `git checkout -b work/task-29-post-task28-gaps` — EXIT=0, HEAD `d39d63c28180f55db01036149f628d77f9d40486`.

### CI / readback / blockers

- CI: none new this checkpoint (baseline unchanged; Task 28 run 47685552488 SUCCESS covers exact baseline SHA).
- Readback: baseline SHAs verified against remotes via git fetch; no new pushes.
- Blockers: none.
- Next READY action: read remaining §3 sources (product spec §12.1–12.6/A10/B8/B15, ADR-003, Task 28 final report 8/9 discrepancy locations, stage audits 6/7), then start Batch 1 (AUD-007) with a survey of `tests/` infrastructure.

## Checkpoint 002 — Batch 1 (AUD-007) complete

Date: 2026-12-06. Code branch: `work/task-29-post-task28-gaps`, HEAD after Batch 1: `5ca13ad` (code repo).

### Sources read this batch

- `src/platform/obsidian/view/esds-main-view.ts` (577 lines, full), `src/features/navigation/types.ts` (full), `src/features/navigation/navigation-controller.ts` (full), `src/features/shared-ui/components.ts` + `contracts.ts` (component signatures), `src/features/editors/types.ts` (draft + validator shape), `tests/shared-ui-components.test.ts` (FakeEl harness), `tests/unit/aud007-placeholder-behavior.test.ts`, `tests/unit/stage7-activity-history.test.ts` (full), register-actions handler bodies for `action.filter.*`, `action.editor.validation.toggle-details`, `action.preview.scale.set`, `action.diagnostics.copy-report`.

### Infrastructure finding

- The `obsidian` npm package declares `"main": ""`, so importing `esds-main-view.ts` (which value-imports `ItemView`) is impossible under the node vitest environment. Decision: extract the full render surface into a new framework-free module `src/features/navigation/main-view-renderer.ts` (injected `Document` + `UiLifecycleOwner` + services), leaving `EsdsMainView` as a thin ItemView adapter. This makes the real render/interaction path unit-testable per §5.5.

### Implementation (code commit `5ca13ad`)

- New `src/features/navigation/main-view-renderer.ts`: full render switch (home/catalog/editor/details/categories/selection/settings-help) ported from the view; Obsidian DOM helpers replaced with `document.createElement` + `append` + manual child clearing; focus-restore preserved defensively (`isHTMLElement`/`isHTMLInputElement` guards for non-DOM test environments).
- AUD-007 filter panel (§5.1): `Filters` button → `action.filter.open`; panel with `data-esds-filter-panel` + `data-esds-filter-state` attributes, checkboxes `esds-filter-favorites`/`esds-filter-recents` → `action.filter.set`, `Reset filters` → `action.filter.reset`, `Close filters`. Checkboxes render from state; favoritesOnly/recentsOnly already feed `catalogs.query`, so the visible result set changes.
- AUD-007 validation details (§5.2): `Show/Hide validation details` button → `action.editor.validation.toggle-details`; block `data-esds-validation-details` renders `draft.issues` (severity · code · fieldPath · messageKey) or `No validation issues.` when empty.
- AUD-007 preview scale (§5.3): `esds-preview-scale` select with exactly the contract scales `PREVIEW_SCALES` → `action.preview.scale.set`; preview surface `data-esds-preview-scale` with width `Math.round(48*scale)px` and role/base swatches, so the scale really resizes the rendered surface.
- AUD-007 diagnostics (§5.4): settings-help screen now has `Copy diagnostics report` button → `action.diagnostics.copy-report` (handler unchanged: sanitized counts-only report, three clipboard outcome branches).
- `EsdsViewServices` extended with optional `library?: LibraryRepository`; `plugin.ts` passes `this.library` (needed by Batch 2/3 screens, wired once here).

### Tests

- New `tests/unit/aud007-view-renderer.test.ts`: extended FakeEl harness (textContent aggregation, firstChild/removeChild/contains, id lookup, aggregated append) + real NavigationController/MemoryCatalogRepository/EditorSession/SelectionModel/ActionDispatcher + real `registerNavigationActions` handlers. 14 tests: panel open/close, checkbox apply changing visible results (12→4 cards), reset, empty result message, validation details with issues / empty state / toggle-back, preview scale options + real surface resize 48px→96px, diagnostics copy success / unavailable clipboard / rejected clipboard promise / counts-only line format, chrome Home/Back regression, search focus revision.

### Gate on Batch 1 HEAD

- `npm run check` — EXIT=0: typecheck, lint (0 errors), format, **52 test files / 354 tests passed** (baseline 340 + 14 new), production build OK.

### Commands and exit codes

- `npx vitest run tests/unit/aud007-view-renderer.test.ts` — 14 passed.
- `npm run check` — EXIT=0 (354 tests).
- `git add -A && git commit` — `5ca13ad` on `work/task-29-post-task28-gaps`.

### CI / readback / blockers

- CI: not run yet for `5ca13ad` (will run via the feature/* trigger-branch mirror at Batch 7 with the same exact commit, per §11).
- Readback: not pushed yet.
- Blockers: none.
- §5.3 Desktop/Android layout QA and clipping/overflow measurement remain NOT VERIFIED (no host environment) — carried to the final report as-is, not claimed.
- Next READY action: Batch 2 (AUD-008) — `activity-history` destination, Activity History screen from `listActivity()`, nav-backed filters, event details overlay, host-backed readback tests.

## Checkpoint 003 — Batch 2 (AUD-008) complete

Date: 2026-12-06. Code branch: `work/task-29-post-task28-gaps`, HEAD after Batch 2: `8629c1f`.

Correction to Checkpoint 002: the Batch 1 gate was 48 test files / 354 tests (baseline 47/340 + 1 new file), not "52 files" as written there; the test count 354 was correct.

### Implementation (code commit `8629c1f`)

- `NavigationDestination` extended with `"activity-history"` (13 destinations); new `NavigationState` fields `activityResultFilter`/`activitySourceFilter`/`activityOperationFilter`/`activityRecordKindFilter`/`activityPeriodFilter`/`activityEventId` with `"all"`/`""`/`null` defaults. Literal unions mirror persistence `ActivityEvent` without an import cycle.
- `NavigationController`: new `setOverlay(id | null)`, `setActivityFilters(patch)`, `setActivityEventId(id)` — all bump `renderGeneration` and emit; `navigate()`/`goBack()` still reset `overlayId`.
- `register-actions.ts`: `action.library.open.activity-log` now navigates to the screen (message text unchanged); `action.activity-log.filter` validates result/source/operation/recordKind/period (`"all"` clears), writes nav filters and reports `N of M events` from the effective state; `action.activity-log.event.open` navigates (if needed) and sets `activityEventId` before returning the same message text.
- Renderer: new `activity-history` case — screen built from `library.listActivity()` (newest-first) with ISO date/time, operation, object kind/name/id, result, source per B10; filter controls (result/source/record-kind/period selects + operation text input + Reset); rotate select [50,100,250,500] → `action.activity-log.rotate`; clear with renderer-level two-step arming (`Clear history` → armed `Confirm clear history` → `action.activity-log.clear {confirmed:true}`); event details overlay `data-esds-activity-event-details` (or not-found warning for unknown ids); empty-history and filtered-empty messages; home screen gained an `Activity history` entry button. Diagnostics Log remains a separate volatile buffer (§6.11).
- Test harness extracted to `tests/helpers/ui-harness.ts` (shared by Batch 1 and Batch 2 suites).

### Tests

- New `tests/unit/aud008-activity-history-ui.test.ts` (18 tests): home entry opens screen; newest-first list matches `listActivity()` ids; result filter changes displayed list + nav state (`1 of 2 events`); reset restores; operation substring filter; record-kind and period filters; event details overlay open/close with durable fields; unknown eventId warning; empty history; filtered-empty; two-step clear (arm → confirm → `durable readback verified`, only `activity.clear` meta-event remains); rotate select shrinks list (`6 removed, 4 retained`); **host-backed readback** write → `session.persist()` → recreate `MemoryLibraryRepository` via `importSnapshot` → new session → identical list (§6.9 independent reload, not in-memory readback); corrupted persisted `activityEvents` do not crash the screen; host write failure during clear returns typed `Storage write failed` failure with data intact; stale async response after navigating away renders the current destination only; diagnostics log separation; rotation boundaries limit=1 and limit=500.
- Batch 1 suite refactored to the shared harness (14 tests unchanged in behavior).

### Gate on Batch 2 HEAD

- `npm run check` — EXIT=0: typecheck, lint (0 errors), format, **49 test files / 372 tests passed** (354 + 18 new), production build OK.

### Commands and exit codes

- `npx vitest run tests/unit/aud008-activity-history-ui.test.ts` — 18 passed.
- `npm run check` — EXIT=0 (372 tests).
- `git add -A && git commit` — `8629c1f`.

### CI / readback / blockers

- CI: deferred to Batch 7 (feature/* mirror with the same exact commit per §11).
- Blockers: none.
- Next READY action: Batch 3 (AUD-006) — real export cancellation, import background/bundle kind scoping, open actions (versions/report) as views, full 22-ID matrix.

## Checkpoint 004 — Batch 3 (AUD-006) complete

Batch: 3 of 7. Findings closed: AUD-006 (export cancellation, import kind scoping, open actions as views). Commit: code `b061b72` (branch `work/task-29-post-task28-gaps`).

### Implementation (code commit `b061b72`)

- **Export cancellation (AUD-006/§5.3)**: `register-actions.ts` now keeps an operation-scoped `activeExport: { cancelRequested: boolean } | null` handle. Both export pipelines register it — `exportRecordsToZip` (used by `action.object.export`/`action.category.export`) and the self-contained `action.library.export` pipeline — set it at start and clear it in `finally`. Cancellation is checked before encoding begins and after `encodeLibraryZip` immediately before the `saveZipFile` commit point; a cancel hit there yields `Export cancelled before save; no file was written` and `saveZipFile` is never called. `action.export.cancel` sets the flag on an active operation (`Export cancellation requested; no file will be saved`) or warns `No active export operation to cancel; nothing was changed`.
- **Import kind scoping (AUD-006/§5.3)**: the `action.import.palette` handler body was extracted into `runScopedImport(scope, ctx)`; `action.import.background`/`action.import.bundle` now invoke it with `background`/`bundle` instead of delegating to the palette action. After entry selection, keys are filtered by scope (objects match `kind === scope`; categories match `ownerKind === scope`; `bundle` admits all). Empty scope → `No ${scope} records in the package; nothing was imported`. Because replace-mode commit ignores `selectedKeys`, the scope is enforced structurally: a scoped `preview` is passed to `commitPreparedImport` whose snapshot is restricted to scoped records with dependent recents/trash/activity/versions filtered to the same ids and undo/redo entries dropped; `conflicts` are restricted to scoped keys. Merge mode additionally passes the scoped `selectedKeys`.
- **Open actions as views (AUD-006/§5.3)**: `action.object.versions.open` (with version history present) now opens a real `object-versions` overlay via `navigation.setOverlay` instead of only reporting; `action.operation.report.open` opens `operation-report`. Renderer: new `renderVersionsOverlay` (`data-esds-object-versions-overlay`, one `data-esds-object-version={id}` row per `listObjectVersions` entry newest-first with `r{revision} · {source} · ISO · {name}`, per-row `Restore this version` → `action.object.version.restore {versionId}`, `Close versions`) and `renderOperationReportOverlay` (`data-esds-operation-report`, newest durable event line, `Close report`). Details screen gained `Version history`/`Operation report` buttons; home gained `Operation report`.

### Tests

- New `tests/unit/aud006-open-actions-and-export.test.ts` (12 tests): cancel with no active export → warning; in-flight `action.object.export` cancelled before save (message, `saveZipFile` never called, late cancel warns); in-flight `action.library.export` cancelled before save; uninterrupted object export reaches the save commit point; background import of a palette-only package → `No background records in the package; nothing was imported`; background package imports via `action.import.background`; palette import of a mixed package admits only palette records + palette-owned categories (backgrounds and background categories excluded — replace-mode regression covered); bundle import admits both kinds; discrete pipeline `import.inspect → import.cancel → import.commit` stays cancellable (`Run import inspect first; nothing was committed`); versions overlay opens from details, row matches newest version (`r1`/`edit`), restore reverts the name, close clears `overlayId`; versions.open without history warns and opens nothing; operation report overlay opens from home and closes.
- Harness: `tests/helpers/ui-harness.ts` gained optional `journal`/`fileIO` options passed as 9th/10th arguments to `registerNavigationActions` (undefined preserves prior behavior for Batches 1–2 suites).

### Gate on Batch 3 HEAD

- `npm run check` — EXIT=0: typecheck, lint (0 errors), format, **50 test files / 384 tests passed** (372 + 12 new), production build OK.

### Commands and exit codes

- `npx tsc --noEmit` — 0 errors (after each sub-step).
- `npx vitest run tests/unit/aud006-open-actions-and-export.test.ts` — 12 passed.
- `npm run check` — EXIT=0 (384 tests).
- `git add -A && git commit` — `b061b72`.

### CI / readback / blockers

- CI: deferred to Batch 7 (feature/* mirror with the same exact commit per §11).
- Blockers: none.
- Next READY action: Batch 4 (AUD-009) — capture `moveToCategory`/`updateTags` object versions with durable activity `reversible`, bulk operation atomicity, retention indication, ADR-003 addendum.

## Checkpoint 005 — Batch 4 (AUD-009) complete

Batch: 4 of 7. Finding closed: AUD-009 (`moveToCategory`/`updateTags` bypass of version/undo capture, bulk atomicity, retention indication). Commit: code `2aeb7ed` (branch `work/task-29-post-task28-gaps`).

### Independent verification of the AUD-009 claim

- Read ADR-003 (`docs/architecture/decisions/003-durable-undo-redo-and-object-versions.md`) and the repository implementation: `MemoryLibraryRepository.moveToCategory` (library-repository.ts:1275) and `updateTags` (library-repository.ts:1307) mutated records directly — no `captureObjectMutation`, no `recordActivity`, no `contentHash` recompute. The Task 28 ADR statement "перемещение между категориями и массовое изменение тегов … должны подключаться к capture явно" was therefore still unfulfilled. Finding confirmed (not protected).
- Contract analysis: both operations are reversible in-place content mutations (category and tags are part of the before/after payload; tags are part of `libraryRecordContentHash`), so per §8.3 they must be captured, not documented as non-reversible.

### Implementation (code commit `2aeb7ed`)

- `moveToCategory` and `updateTags` now recompute `contentHash`, call `captureObjectMutation(..., "edit")` (object version + undo entry with before/after payload, CAS revision, per-record redo invalidation via the existing `(kind, recordId)` filter) and `recordActivity(..., reversible=true)` with operations `move-category` / `update-tags`. Undo/redo of both flows create new revisions; redo of other records is untouched.
- Rejections stay capture-free: `REVISION_CONFLICT`, `NOT_FOUND` (trashed), `CATEGORY_NOT_FOUND`, `KIND_MISMATCH` return before any mutation — no versions, no undo entries, no activity events.
- Retention indication: `captureObjectMutation` now appends durable meta-events (`operation: "retention"`, `source: "system"`, `reversible: false`) when history is dropped by the limits — `retention: N oldest version(s) dropped for {kind}: {name}` (20-per-record cap) and `retention: N oldest undo operation(s) discarded` (50-entry undo cap). Historical records are never rewritten; the events are visible in Activity History UI.
- Bulk honesty: `action.category.move-items` keeps the message text `Moved N, failed M` but returns warning tone when `failCount > 0` (previously unconditional success tone — a false-success risk per §8.5). `action.selection.tags.add/remove` already used warning tone with per-item results; each succeeded item carries its own undo entry, failed items none (no dangling undo entries).
- ADR-003 addendum appended (append-only, original decision text unchanged) documenting items 1–5 above.

### Tests

- New `tests/unit/aud009-capture-and-bulk.test.ts` (12 tests): move-category capture (version source `edit`, undo before/after categoryIds, reversible activity with `undoRef`); undo→redo round trip of a move (revisions 3/4); updateTags capture + undo/redo; stale revision / missing category / kind mismatch / trashed record rejected without any capture; palette/background history independence; retention events at both limits (20 versions kept, 50 undo entries kept); snapshot round trip preserves capture and undo (restart); `action.object.move-category` + `action.operation.undo` end-to-end; bulk `action.category.move-items` with a missing record → warning `Moved 2, failed 1`, undo entries only for the 2 succeeded, partial undo works; bulk tags add with a missing record → warning `Tags add bulk: 2 updated, 1 failed`, only reversible `update-tags` activity for succeeded items; successful bulk tags add → success tone, undoable; retention meta-event rendered on the Activity History screen.
- Existing `tests/unit/stage7-undo-redo.test.ts` "undo refuses a stale revision" test updated: it previously relied on `updateTags` NOT creating an undo entry (the audited gap itself) to make the top entry stale; staleness is now produced by `trash()` (revision bump without undo entry), preserving the tested invariant (REVISION_CONFLICT + stale entry discarded + no data change). Harness `UiRuntime` now exposes `selection` (previously internal).
- Harness: `UiRuntime` gained `selection: SelectionModel`.

### Gate on Batch 4 HEAD

- `npm run check` — EXIT=0: typecheck, lint (0 errors), format, **51 test files / 396 tests passed** (384 + 12 new), production build OK.

### Commands and exit codes

- `npx tsc --noEmit` — 0 errors after each sub-step.
- `npx vitest run tests/unit/aud009-capture-and-bulk.test.ts` — 12 passed.
- `npm run check` — EXIT=0 (396 tests).
- `git add -A && git commit` — `2aeb7ed`.

### CI / readback / blockers

- CI: deferred to Batch 7 (feature/* mirror with the same exact commit per §11).
- Blockers: none.
- Next READY action: Batch 5 — host-backed persistence fault injection (save rejection, malformed envelope, stale generation, interrupted save, concurrent mutation, rollback failure) and write → recreate → load tests.

## Checkpoint 006 — Batch 5 (persistence, readback, failure semantics) complete

Batch: 5 of 7. Scope: §9 — independent verification of «durable readback verified», dispatcher no-false-success and fail-closed semantics, host-backed write → recreate → load round trip, fault injection (save rejection, rollback failure, malformed envelope, stale generation, concurrent mutation, interrupted save). Code commit: `a4e74ef` (branch `work/task-29-post-task28-gaps`). No production code changed — audit + tests only.

### Independent verification of the persistence claims

- Read `library-session.ts` in full: `persist()` chains `pendingPersistence` (each new save waits for the previous), `persistNow()` calls `saveLibraryToPluginData(host, library, lastBackup, journal.list(), recoveryPoint, null, undefined, this.generation)`, updates `this.generation` only on a verified successful save, and post-save checks `persistenceHealthy` → `GENERATION_CONFLICT`.
- Read `plugin-data-adapter.ts` in full: `saveLibraryToPluginDataUnlocked` (a) validates backup/journal shapes before writing, (b) re-reads the existing envelope via `host.loadData()`, validates it (BACKUP_SHAPE / ENVELOPE_VERSION / GENERATION_INVALID / JOURNAL_SHAPE), (c) compares `expectedGeneration !== currentGeneration` → `GENERATION_CONFLICT` BEFORE any write, (d) writes `schemaVersion=2` envelope with `generation: currentGeneration + 1` and `generationHash: integrityHash(body)`, (e) performs an independent post-save readback (`host.loadData()`) and compares generation, generationHash, `serializeSnapshot` of the library, backups and journal → any mismatch returns `OUTCOME_UNKNOWN` («Save returned, but the committed generation did not pass readback verification»); success message is `Library generation saved and verified by readback`. Per-host write queue serializes concurrent saves.
- Read the `reg()` wrapper (register-actions.ts:119–183): persistent-write actions capture a before-snapshot, and on persistence failure roll back via `importSnapshot(before, "replace")` + catalog resync; `GENERATION_CONFLICT`/`GENERATION_INVALID`/`OUTCOME_UNKNOWN` mark the session unhealthy without attempting a rollback save (external change suspected); other codes attempt a rollback save, and if that also fails → `markUnhealthy` + «could not be verified» message. Every failure returns typed warning `Storage write failed: …`, never success.
- Conclusion: the adapter-level durable readback DOES exist (readback verification after every save) and the dispatcher does not report success before the durable write completes. These claims were confirmed by code and are now pinned by tests. `library.get()`/`listActivity()` immediately after a mutation are not treated as durable readback anywhere in the new tests; the round-trip test loads through a fresh repository from the host instead.

### New integration coverage (`tests/integration/stage7-persistence-faults.test.ts`, 10 tests, all on fake in-memory hosts; user `data.json` untouched)

- Round trip: library with create/update/updateTags/moveToCategory/trash + activity event + journal entry persisted via `session.persist()` → fresh `MemoryLibraryRepository` + `loadLibraryFromPluginData` → restored snapshot equals the baseline snapshot normalized through `importSnapshot(..., "replace")` (contentHash is a derived in-memory field and is compared via the same hydration path); restored journal equals `journal.list()`; undo entries restored and `undoLast()` works in the restored repo; a fresh session seeded with `load.generation` persists as generation 2. This is the write → dispose/recreate → load comparison required by §9.
- Transient save failure (dispatcher level): first `saveData` call throws → typed warning `Storage write failed: quota exceeded. The pre-action snapshot was restored and persisted.`, snapshot equals the before-state, session stays healthy, retry succeeds (`Tags add bulk: 1 updated`) and the third `saveData` lands in the host.
- Permanent save failure (rollback unverifiable): `saveData` always throws → `Storage write failed: disk offline. The in-memory snapshot was restored, but the rollback could not be verified: disk offline. Reload the plugin before editing.`, `session.isHealthy === false`, `healthFailureReason === "disk offline"`, snapshot restored; a subsequent persistent write is refused with `Persistent storage is unsafe; reload the plugin before editing. disk offline` and no data change.
- Concurrent mutation from another session (dispatcher level): host pre-seeded with a foreign library (generation 1), UI session starts at generation 0 → persistent write returns `GENERATION_CONFLICT`, warning includes «durable state may have changed externally», session marked unhealthy, foreign data survives untouched in the host.
- Stale generation (adapter/session level): session A persists (gen 1), an external writer saves a different library (gen 2), session A's next save returns `GENERATION_CONFLICT` with the exact adapter message; external writer's data is preserved.
- Malformed envelope: tampered `generationHash` → `loadLibraryFromPluginData` returns `GENERATION_INVALID` without touching the existing repository, and a healthy session's `persist()` over the corrupted host returns `GENERATION_INVALID` refusing to overwrite (stored bytes unchanged); `schemaVersion: 99` → `ENVELOPE_VERSION`.
- Interrupted save: `loadData` throws on the post-save readback → `OUTCOME_UNKNOWN` «Save completed but readback failed: readback boom» while the bytes were in fact written (honest unknown, no false success); readback returning a re-signed foreign envelope with a different generation → `OUTCOME_UNKNOWN` «Save returned, but the committed generation did not pass readback verification».
- No false success ordering: host call log for a successful persistent action is exactly `["loadData", "saveData", "loadData", "resolved"]` — the dispatcher resolves success only after the durable write AND its readback completed.

### Gate on Batch 5 HEAD

- `npm run check` — EXIT=0: typecheck, lint (0 errors, warnings only), format:check, **52 test files / 406 tests passed** (396 + 10 new), production build OK.

### Commands and exit codes

- `npx vitest run tests/integration/stage7-persistence-faults.test.ts` — 10 passed (after fixing the missing `operationId` in the appendActivity fixture, which `SCHEMA_V2_FIELDS` validation correctly rejected).
- `npm run check` — EXIT=0 (406 tests).
- `git add -A && git commit` — `a4e74ef`.

### CI / readback / blockers

- CI: deferred to Batch 7 (feature/* mirror with the same exact commit per §11).
- Blockers: none.
- Next READY action: Batch 6 — scroll virtualization / catalog paging: inspect `src/features/catalogs/lazy-window.ts`, renderer paging and product-spec Stage 6 contracts; determine the required contract (pagination vs viewport virtualization), measure the upper bound of DOM nodes; if the contract is owner-only/undefined, leave OPEN with options and acceptance criteria. Stage 8 remains out of scope.

## Checkpoint 007 — Batch 6 (Stage 6 scroll virtualization: boundary measured, contract kept OPEN) complete

Batch: 6 of 7. Code commit: `a8bd83b` (branch `work/task-29-post-task28-gaps`). Per §10.5 nothing was invented: the accepted contract does not settle viewport virtualization vs pagination, so the finding stays OPEN with options and decision criteria; Stage 8 was not started and no new Stage 5–7 feature was added.

### Contract analysis (§10.1–10.2)

- `src/features/catalogs/lazy-window.ts` (23 lines): pure `computeLazyWindow(totalCount, pageIndex, pageSize)` windowing helper with an honest header comment «Does not claim virtualization performance; only bounds DOM-bound page slices». Grep across `src/`: it is NOT referenced by any production module (only by `tests/unit/lazy-window.test.ts`) — a dormant helper, not an implementation.
- Actual catalog rendering (`main-view-renderer.ts:336–337, 441–455`): fixed `pageSize: 12`, explicit `Previous page`/`Next page` buttons wired to `navigation.setPageIndex`; `MemoryCatalogRepository.query` clamps the page index into range. Grep for `scroll|resize` in `main-view-renderer.ts` and `esds-main-view.ts`: no scroll/resize listeners — the renderer is a full-redraw model with no scroll-driven loading.
- Product spec sources: line 281 (Stage 5 rules) «Карточки рендерить лениво: видимые элементы и небольшой диапазон рядом с viewport, а не всю библиотеку в DOM»; line 1267 «Ленивая отрисовка/виртуализация больших списков и сеток, если объём это оправдывает» (conditional); line 2558 (Stage 6/7) «Для крупных библиотек: pagination/virtualization, lazy category loading, debounced search…» (disjunctive); line 2651 «Для больших библиотек — виртуализация, порционная загрузка…»; rule 11 (line 69) — no artificial total limits, lazy/portioned handling for large libraries.
- Stage 6 audit (`INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_6_AUDIT_2026-12-06.md`, items 16, 53, 245, 266): «DOM scroll-виртуализация НЕ подтверждена… пагинация тоже не является доказательством», decision assigned to the owner («подтвердить требование или снять»). Task 28 final report (line 119) kept it OPEN for the same reason.

Verdict: the two candidate contracts conflict — a scroll-driven viewport virtualization (spec:281, literal reading) vs pagination/virtualization as alternatives for large libraries (spec:2558). The implemented explicit pagination already keeps DOM bounded and library-size-independent, but it is button-driven, not viewport-driven; the Stage 6 audit explicitly rules out counting pagination as proof of scroll virtualization, and the owner decision required to pick (or drop) the viewport requirement has not been made. Therefore §10.4 does not apply and §10.5 does.

### Measurement (§10.3) — new `tests/unit/stage6-catalog-dom-bound.test.ts` (2 tests)

- 10000-item catalog rendered via the real renderer/harness: summary card shows `10000 items · page 1/834`; exactly **12** item cards in the DOM (`[data-esds-item-id]`), independent of library size. DOM upper bound ≈ 12 item cards + fixed chrome (search, filter panel, action buttons) per render.
- Behavior across interactions: Next/Previous page keep the count at 12; `action.search.query` resets `pageIndex` to 0 (navigation-controller.ts:127–139) and narrows the DOM to the matching cards; a Next click on a 1-item result is clamped by the query (page index 1 → clamped page, still 1 card, no empty viewport); `action.filter.set favoritesOnly` yields 12 cards from 1000 favorites (page 1/84); empty query renders 0 cards plus «No items match this query.»; the maximum observed item-card count across all recorded states is ≤ 12.
- Scroll/resize behavior: no scroll- or resize-driven loading exists (code fact above); every state change is a full redraw bounded by the same page slice.

### Gate on Batch 6 HEAD

- `npm run check` — EXIT=0: typecheck, lint (0 errors), format:check, **53 test files / 408 tests passed** (406 + 2 new), production build OK.

### Commands and exit codes

- `npx vitest run tests/unit/stage6-catalog-dom-bound.test.ts` — 2 passed.
- `npm run check` — EXIT=0 (408 tests).
- `git add -A && git commit` — `a8bd83b`.

### OPEN item — options and decision criteria (for the owner, not implemented)

- Option A — accept explicit pagination as the contract: spec:2558 allows «pagination/virtualization» for large libraries; DOM bound (12 cards) is already measured and library-size-independent. Criterion: owner confirms that button-driven paging satisfies «рендерить лениво… не всю библиотеку в DOM» (spec:281) and that scroll-driven loading is not required. Effort: none (status becomes CLOSED as satisfied-by-pagination with the measurement as evidence).
- Option B — require viewport-based virtualization (spec:281 literal): replace/augment paging with scroll-position windowing (visible range + buffer), reusing or removing the dormant `computeLazyWindow`. Criterion: owner confirms scroll-driven lazy rendering is required; measurable acceptance — DOM item-card count stays bounded while a synthetic scroll position advances, no full-library DOM at any scroll offset. Effort: renderer + navigation state changes (viewport source in real Obsidian host is HOST-ONLY verifiable). Not started here to avoid inventing an owner decision and new Stage 5–7 scope.
- Option C — drop the requirement as not justified by volume (spec:1267 «если объём это оправдывает»). Criterion: owner declares expected library sizes and accepts the measured pagination bound.

### CI / readback / blockers

- CI: deferred to Batch 7 (feature/* mirror with the same exact commit per §11).
- Blockers: none.
- Next READY action: Batch 7 — full gate at the final code SHA, re-audit of the 27 Action IDs + AUD-007/008/009, Task 28 test-count discrepancy (8 vs 9), Evidence Matrix, CI via feature/* mirror.

## Checkpoint 008 — Batch 7 (tests, CI, independent re-audit, docs) complete — Task 29 execution finished

Batch: 7 of 7 (final). Code: `work/task-29-post-task28-gaps` @ `a8bd83bc7ac1611bda10aea52366156b9eb23c61` (6 commits over baseline `d39d63c`: `5ca13ad` AUD-007, `8629c1f` AUD-008, `b061b72` AUD-006, `2aeb7ed` AUD-009, `a4e74ef` Batch 5, `a8bd83b` Batch 6). Docs: `work/task-29-post-task28-gap-closure`.

### Test-count discrepancy 8/9 (§11) — resolved by real runs

- `npx vitest run tests/unit/stage7-activity-history.test.ts` at final HEAD `a8bd83b` → **8 passed (8)**.
- Baseline truth: `git show d39d63c:tests/unit/stage7-activity-history.test.ts | grep -cE "^\s*(it|test)\("` → **8**. The Task 28 report summary «stage7-activity-history.test.ts (9)» was wrong; the true count is 8. Historical Task 28 text was not edited (append-only policy); the correction is recorded in the Task 29 Evidence Matrix and Final Report.
- The other four Task 28 counts re-verified by real runs at final HEAD and match: aud007-placeholder-behavior 9, stage7-command-pipeline 11, stage7-undo-redo 9, stage7-object-versions 10.

### Independent re-pass over all 27 Action IDs (§11)

- 22 Stage 7 + 5 Stage 6 IDs from the Task 28 Final Report tables: every ID has a registered handler in `src/features/navigation/register-actions.ts` (or an explicit delegation target) and at least one referencing test file. Per-ID handler/test grep counts (handler-refs / test-files): activity-log.event.open 1/1, activity-log.rotate 2/2, category.export 1/1, export.cancel 1/2, import.background 1/1, import.bundle 1/1, import.cancel 1/2, import.choose-entries 1/1, import.commit 5/2, import.inspect 1/2, import.resolve-conflict 1/1, library.open.activity-log 1/2, migration.run 2/1, object.export 2/2, object.version.restore 2/1, object.versions.open 1/2, operation.redo 2/1, operation.report.copy 1/1, operation.report.open 1/1, operation.undo 2/2, selection.export 1/1, trash.empty 2/1, filter.open 1/2, filter.set 1/2, editor.validation.toggle-details 1/1, preview.scale.set 1/1, diagnostics.copy-report 1/1.
- AUD-007/008/009 behavior was re-verified end-to-end in Batches 1–4 with UI-level tests (view renderer 14, activity history UI 18, open-actions/export 12, capture/bulk 12 tests, all passing at final HEAD).

### CI on the exact final SHA (§11)

- `work/**` is not a `ci.yml` trigger; the same exact commit `a8bd83bc7ac1611bda10aea52366156b9eb23c61` was pushed to the standard trigger branch `feature/task-29-post-task28-gaps` (no merge, no rewrite).
- Matching run: [47692748732](https://github.com/MyFajr/2esds/actions/runs/47692748732) — **SUCCESS**, head SHA `a8bd83bc7ac1611bda10aea52366156b9eb23c61` (verified via `gh run view`).

### Full gate at the exact final SHA

- `npm run check` — EXIT=0: typecheck, lint (0 errors, 39 pre-existing warnings), format:check, **53 test files / 408 tests passed**, production build. (Baseline at `d39d63c` was 47/340.)

### Documents

- Evidence Matrix: final evidence table appended (per-row contract, code path, tests, commits, CI, status; 19 CLOSED / 1 OPEN owner decision / NOT VERIFIED / NOT MEASURED).
- Final Report: filled from the template with actual values.
- CURRENT_CONTEXT.md: §9.84 appended (append-only; Task 28 re-check status recorded).

### Residuals (honest, not closed for status)

- Scroll virtualization: OPEN, owner decision (options A/B/C with criteria in Checkpoint 007). Evidence exists (DOM bound 12 cards @ 10000 items; no scroll-driven loading; `computeLazyWindow` unused in production), but the accepted contract does not settle the question.
- Obsidian Desktop/Android host QA: NOT VERIFIED (no host environment). Performance/heap: NOT MEASURED (no device). Mock tests do not substitute for these per §13.
- OWNER ACCEPTANCE, merge, PR and Stage 8 are owner decisions; none were performed.

### Commands and exit codes

- `npx vitest run <5 regression files>` — 8/9/11/9/10 passed.
- `git show d39d63c:... | grep -c it(` — 8 (activity-history baseline).
- `gh run list --branch feature/task-29-post-task28-gaps` / `gh run view 47692748732` — completed success, head SHA matches.
- `npm run check` — EXIT=0 (53 files / 408 tests).
- `git push` work + feature branches (2esds), docs branch (TZ) — success.

### Blockers / next

- Blockers: none.
- Next: owner review of `work/task-29-post-task28-gaps` (+ `feature/…` mirror), owner decision on scroll-virtualization options A/B/C, then Stage 8 by separate approval.

## Checkpoint 008 — readback addendum (append after push, §11/§13)

- UTC: 2026-12-06
- Closing documentation commit `1c397e4` («docs(task-29): fill final report with actual values and append CURRENT_CONTEXT 9.84 checkpoint») pushed to `work/task-29-post-task28-gap-closure` (remote range `cbd3579..1c397e4`); this commit introduced the filled `TASK_29_FINAL_REPORT.md` and `CURRENT_CONTEXT.md` §9.84. This readback addendum itself is a follow-up append-only commit (its SHA is reported in the Task 29 closing summary).
- Code branches via `gh api repos/MyFajr/2esds/branches/...`: `work/task-29-post-task28-gaps` @ `a8bd83bc7ac1611bda10aea52366156b9eb23c61`, `feature/task-29-post-task28-gaps` @ `a8bd83bc7ac1611bda10aea52366156b9eb23c61` — both VERIFIED, same exact commit.
- CI re-check via `gh run view 47692748732`: status `completed`, conclusion `success`, headSha `a8bd83bc7ac1611bda10aea52366156b9eb23c61` — VERIFIED.
- Changed TZ documents vs docs baseline `0dbdba49e7ea2149de699d9f72a72623c7c2b6a8` (5 files), read from GitHub at ref `work/task-29-post-task28-gap-closure` and compared by git blob SHA with local HEAD — all 5/5 VERIFIED identical:
  - `2ESDS/CURRENT_CONTEXT.md` — blob `3e21fe6faf179c83eec3ba01b29b375b06848fe0`;
  - `2ESDS/STAGE_6_7_REMEDIATION/TASK_29_EVIDENCE_MATRIX.md` — blob `76378d4b9cb063aafc08ed433932e759f3cace7f`;
  - `2ESDS/STAGE_6_7_REMEDIATION/TASK_29_EXECUTION_LOG.md` — blob `0c25bc2b742a5f085edfa23093d365826214724a`;
  - `2ESDS/STAGE_6_7_REMEDIATION/TASK_29_FINAL_REPORT.md` — blob `d8c56a44e9c0d92f24f63874b591a4cf606dc6c2`;
  - `2ESDS/STAGE_6_7_REMEDIATION/TASK_29_INDEPENDENT_REAUDIT_AND_REMAINING_GAPS.md` — blob `0a78bf9cde9e24e8c2eaaa4acac6ac2ef0e15378`.
- Result: GitHub readback VERIFIED — code branches, CI head SHA and all 5 changed documents confirmed on the remote. §11/§13 readback requirement satisfied.
- Blockers: none. Next: owner review (code branch + mirror), owner decision on scroll virtualization (options A/B/C), Stage 8 only by separate owner approval.
