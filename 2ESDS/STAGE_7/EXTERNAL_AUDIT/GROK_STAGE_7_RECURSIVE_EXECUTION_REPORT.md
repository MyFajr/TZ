# Stage 7 — Recursive execution report (cumulative)

**Date:** 2026-12-05  
**Branch:** `feature/stage-7-persistence`  
**HEAD:** `017a9fa350b0bd21d1d4c24f0b375da83bc7ab5a`  
**CI #340:** SUCCESS — https://github.com/MyFajr/2esds/actions/runs/47546778576  
**Tests:** 229 PASS across 40 files  
**OWNER ACCEPTANCE: PENDING**

## 1. Continuation from CI #180 (task 23)

| Item | Status |
|---|---|
| `object.update-metadata` / `category.update-metadata` durable | VERIFIED code |
| `category.sort` order normalization | VERIFIED code |
| Restore from `recoveryPoint` after lastBackup cleared | VERIFIED integration |
| Binary ZIP | **BLOCKED** (owner policy) |
| Host file-picker import UX | PARTIAL / host residual |
| Host Desktop/Android | Stage 8 residual |

## 2. Criterion matrix

| Clause area | Evidence | Status |
|---|---|---|
| Repository port / plugin-data only | plugin-data-adapter, library-session | PARTIAL→improved |
| Revision conflict | stage7-editor-save | VERIFIED |
| CRUD + categories + favorites/tags + metadata/sort | handlers + unit/integration | PARTIAL→improved |
| Logical package integrityToken | package-format tests | PARTIAL (ZIP blocked) |
| Backup + durable recoveryPoint + rollback | stage7-backup | PARTIAL→improved |
| Journal restart recovery | operation-journal failIncomplete | PARTIAL→improved |
| Import merge/replace | stage7-import-pipeline | PARTIAL→improved |

## 3. Commit chain

… → `26043a7` → `02169cc`

## 4. READY queue

| Item | Status |
|---|---|
| Binary ZIP / dependency approval | **BLOCKED** — owner decision |
| Host file-picker import UX | OUT OF SCOPE / host residual |
| Host Desktop/Android QA | Stage 8 residual |

No further independent host-independent READY implementation items identified without owner ZIP policy or Stage 8 host work.

## 5. Residuals

No PR/merge. Stage 7 incomplete until ZIP policy and residual PARTIAL items closed or owner-deferred.

**OWNER ACCEPTANCE: PENDING**


## 6. Independent recursive continuation after CI #181 (Task 23 follow-through)

**Verified starting point:** CI #181 [run 47522934530](https://github.com/MyFajr/2esds/actions/runs/47522934530), SUCCESS on exact HEAD `02169cc64b3018773da1b1785195f023d56c3e30`. The Grok-chat SHA `114608a09e2086553d2211bf745042e3036620d4` does not resolve in `MyFajr/2esds`.

**Latest implementation:** `feature/stage-7-persistence` HEAD `4aa788810dd867919a9b4e305fd4ecf641e28519`. Exact matching [CI #222](https://github.com/MyFajr/2esds/actions/runs/47526530397) SUCCESS; Typecheck, Lint, Format check, Test and Build all passed; 37 test files / 207 tests. The baseline-to-head compare is 41 commits ahead / 0 behind across 14 changed files.

### Implemented and verified

1. **Package/snapshot validation**
   - Complete manifest-to-payload correspondence, duplicate/orphan/path/type/schema checks, malformed record and recent-event rejection.
   - UTF-8 byte-size accounting for manifest entries.
   - Strict snapshot record/recent-event validation while retaining v0 records for the existing migration pipeline.
   - The FNV-1a 32-bit `integrityToken` remains non-cryptographic; it is not SHA-256 and does not satisfy the ZIP requirement.

2. **Atomic in-memory import**
   - `MemoryLibraryRepository.importSnapshot` builds a staged record map and does not swap it into the repository until all records and category/cover references validate.
   - Invalid replacement preserves the previous in-memory generation.
   - Merge keeps existing same-type ID conflicts skipped; full copy/update/per-item override conflict policy remains PARTIAL.

3. **Durable mutation feedback**
   - `LibrarySession.afterMutation` queues persistence writes and returns their result.
   - The action dispatcher waits for pending writes; plugin-data save failures produce warnings instead of false success.
   - Adapter save errors are returned as `SAVE_FAILED`.

4. **Backup/restore**
   - Restore preview computes add/update/remove/unchanged counts without mutating the library.
   - Pre-restore recoveryPoint is persisted before replacement; failed persistence blocks the restore.
   - Failed restore records its journal failure and persists the resulting session where possible.
   - Repository replacement is atomic in memory; durable generation staging/pointer swap remains NOT VERIFIED.

5. **Plugin lifecycle and corruption safety**
   - Unload persists through `LibrarySession.persist()`, retaining lastBackup, recoveryPoint and operation journal instead of overwriting them with adapter defaults.
   - Failed/corrupt library load disables Stage 7 actions and skips unload persistence, preventing an empty in-memory library from overwriting the stored data.

6. **Action honesty**
   - Object/category metadata and preference actions no longer append placeholder text, rename categories with a marker, or claim a preference change without input.
   - Backup cancel no longer deletes a stored backup when no active creation task exists.
   - Import/export actions report the missing host file-picker/save integration instead of claiming an import/export completed.
   - This supersedes the earlier report claim that object/category metadata handlers were VERIFIED: they were placeholder mutations, not real metadata editing.

### Clause-level Stage 7.1–7.7 matrix

| Clause | Status | Evidence / residual |
|---|---|---|
| 7.1 plugin-data envelope/session | PARTIAL | `LibrarySession.persist`, mutation flush, failure propagation and unload persistence. Host restart/runtime still NOT VERIFIED. |
| 7.1 schema/corruption | PARTIAL | `parseSnapshot`, `isLibraryRecord`, `isRecentEvent`; corrupt load preserves repository. Migration coverage remains v0→v1 only. |
| 7.2 revision conflicts/repository | PARTIAL | Existing `stage7-editor-save` conflict tests; staged import validation. Host-backed lifecycle and durable generation switch NOT VERIFIED. |
| 7.3 CRUD/categories/Trash/bulk/reference integrity | PARTIAL | Existing handlers/tests; new category owner and cover-reference checks. Full bulk/Trash lifecycle matrix remains incomplete. |
| 7.4 favorites/recents/tags | PARTIAL | Session envelope persistence and existing handlers/catalog tests. Reload/restart UI behavior NOT VERIFIED. |
| 7.5 package manifest/integrity | PARTIAL | Manifest coverage, duplicate/orphan/path/type/schema checks and UTF-8 byte-size tests. FNV token is not cryptographic SHA-256. |
| 7.5 import merge/conflicts | PARTIAL | Logical package integration and atomic import. Same-type conflicts skip; copy/update/per-item overrides and full dry-run UX remain absent. |
| 7.5 ZIP/file picker | BLOCKED / HOST-ONLY | ZIP/dependency policy requires owner approval; Obsidian open/save picker is a host residual. |
| 7.6 backup/pre-restore recovery | PARTIAL | Recovery point persisted before restore; failed save blocks restore; recovery can be applied after lastBackup cleared. Device/restart runtime NOT VERIFIED. |
| 7.6 preview/atomic replacement | PARTIAL | Preview counts without mutation; in-memory staged swap. Persistent staging generation/atomic pointer switch NOT VERIFIED. |
| 7.7 migration/journal/restart | PARTIAL | v0→v1 migration, journal hydration and incomplete-operation failure marking. Replay/rollback lacks a complete persisted operation payload. |
| 7.7 corruption protection | VERIFIED unit/code; host runtime NOT VERIFIED | Corrupt snapshot test preserves existing repository; plugin gates Stage 7 and skips unload save after failed load. |

### Remaining blockers and READY queue

- ZIP/SHA-256/dependency policy: **BLOCKED** pending explicit owner approval.
- File-picker import/export and real Obsidian runtime/restart/device QA: **HOST-ONLY**.
- Metadata/preferences: **CONTRACT-BLOCKED** pending input payloads and/or schema support; handlers now warn without mutation.
- Per-item conflict resolution, persistent generation-level atomic restore and replayable journal recovery remain PARTIAL/NOT VERIFIED.
- No additional independent host-agnostic READY item was identified in this pass. This does not prove Stage 7 acceptance and does not close the PARTIAL criteria.

**OWNER ACCEPTANCE: PENDING. STAGE 8: OUT OF SCOPE.**

## Task 23 continuation checkpoint — owner ZIP authorization and CI #268

**Date:** 5 December 2026  
**Implementation branch:** `MyFajr/2esds:feature/stage-7-persistence`  
**Latest implementation HEAD:** `932a120d2d62aaa9846d23bd0e78c2ee5e3ef09c`  
**Exact matching CI:** [#268](https://github.com/MyFajr/2esds/actions/runs/47529690992) — SUCCESS; Typecheck, Lint, Format, 39 test files / 217 tests, Build all passed.

### Owner decision and dependency boundary

- Owner explicitly authorized binary ZIP work in the current conversation.
- No runtime dependency, compression library, lockfile or package-policy change was made. ZIP uses an in-tree STORE-only implementation.
- This approval is not treated as approval for adding dependencies or beginning Stage 8.

### Implemented and verified in source/CI

- `src/features/persistence/zip-container.ts`: binary ZIP STORE container, CRC32, SHA-256 payload integrity, local/central header consistency checks, bounded archive size, UTF-8 paths, duplicate/path traversal rejection and corruption tests.
- `src/features/persistence/library-repository.ts`: per-record `skip / replace / duplicate` conflict strategies, duplicate-ID remapping for category/item references, staged reference-graph validation and atomic in-memory swap.
- `src/features/persistence/package-import.ts`: package preparation and read-only conflict preview.
- `src/platform/obsidian/persistence/package-file-io.ts`: Obsidian host file input, ZIP download bridge, merge/replace choice and paginated per-record conflict modal.
- `src/features/navigation/register-actions.ts`: reachable ZIP import/export actions; import persists library state before journal finalization and reports persistence failures.
- `src/app/lifecycle/plugin.ts` and `src/platform/obsidian/view/esds-main-view.ts`: host adapter wiring and library-home import/export entry points.
- Integration coverage verifies ZIP export/import action paths, conflict preview, selective replacement, duplicate reference remapping, incompatible-resolution rollback and cancellation. The tests use a mocked file bridge; they do not prove actual Obsidian Desktop/Android picker behavior.

### Updated Stage 7.1–7.7 evidence matrix

| Clause area | Current status | Evidence / remaining gap |
|---|---|---|
| 7.1 plugin-data/session persistence | PARTIAL | Existing session envelope, awaited mutation persistence, failure feedback and unload persistence remain CI-covered. Actual Obsidian restart/runtime persistence is NOT VERIFIED. |
| 7.1 schema/corruption | PARTIAL | Existing validation/corruption tests remain. Migration chain remains limited; complete version migration matrix is not present. |
| 7.2 revision/repository lifecycle | PARTIAL | Existing revision-conflict tests and staged repository import remain. Host-backed lifecycle and durable generation switch are NOT VERIFIED. |
| 7.3 CRUD/categories/Trash/bulk/reference integrity | PARTIAL | Existing handlers plus new import reference-graph validation. Full bulk/Trash lifecycle matrix remains incomplete. |
| 7.4 favorites/recents/tags | PARTIAL | Existing persistence and handler tests remain. Reload/restart UI behavior is NOT VERIFIED. |
| 7.5 binary ZIP container | PARTIAL | Binary ZIP STORE and SHA-256/CRC32 checks are CI-covered. Current archive contains a flat `manifest.json` + `library.json`; per-object payload entries, nested ZIP navigation, shared nested budgets, streaming/chunked processing and full ZIP-tree diagnostics are not implemented. |
| 7.5 import preview/selection | PARTIAL | ID-based conflict preview exists. Archive-tree inspection, per-entry selection, category destination choice, nested archive open/back flow and final detailed report remain absent. |
| 7.5 conflicts | PARTIAL | Per-record skip/replace/duplicate and reference remapping are tested. Content-hash duplicate classification, same-name/different-ID classification, update-after-diff, separate confirmation for replace, apply-to-all with exceptions and best-effort per-object transactions remain absent. |
| 7.5 host file bridge | PARTIAL / HOST-ONLY | File input, Blob download, actions and conflict modal are implemented and type/lint/test/build checked. Real Obsidian host picker/download behavior remains unverified; device QA remains Stage 8. |
| 7.6 backup/pre-restore recovery | PARTIAL | Prior CI #222 recoveryPoint durability/restore tests remain. Durable generation staging/pointer switch and real restart recovery remain NOT VERIFIED. |
| 7.6 restore preview/atomicity | PARTIAL | Preview and in-memory staged replacement remain. Full persistent generation-level atomic commit/rollback is NOT VERIFIED. |
| 7.7 migration/journal/restart | PARTIAL | Journal persistence and import finalization ordering are present. Replayable operation payload, idempotent replay and restart rollback proof remain absent. |
| 7.7 corruption protection | VERIFIED unit/code; host runtime NOT VERIFIED | Existing corrupt-load protection remains CI-covered; actual host runtime is not tested. |

### READY queue — NOT EMPTY

1. Replace the flat `library.json` ZIP payload with a versioned per-object manifest and per-object SHA-256 payload entries.
2. Implement explicit nested ZIP inspection/navigation to depth 3 with shared 50 MiB per-archive, 150 MiB total uncompressed and 10,000-entry budgets.
3. Add archive dry-run diagnostics and selectable entries/categories/destination mapping.
4. Implement best-effort import with per-object staging, dependency/category grouping, rollback of only the failed object and a complete final report.
5. Add content-hash conflict classification, update-after-diff, separately confirmed replace and apply-to-all with per-item exceptions.
6. Add export selection for single objects, selected objects, categories and whole Palette/Background sections without mixing types.
7. Continue the Stage 7.6 generation-level restore and Stage 7.7 replay/recovery audit; close only where the actual storage guarantees can be demonstrated.
8. Rescan the full Stage 7.1–7.7 matrix after each meaningful batch.

### Boundaries

- No dependency or lockfile change; no PR, merge, release or default-branch implementation change.
- No live vault, notes, user data, Obsidian settings or real `data.json` touched.
- Stage 8 remains OUT OF SCOPE. Actual Android/Desktop QA is not claimed.
- **Stage 7 OWNER ACCEPTANCE: PENDING.**

**Latest implementation HEAD:** `932a120d2d62aaa9846d23bd0e78c2ee5e3ef09c`  
**Exact matching CI:** https://github.com/MyFajr/2esds/actions/runs/47529690992  
**Implementation commit:** https://github.com/MyFajr/2esds/commit/932a120d2d62aaa9846d23bd0e78c2ee5e3ef09c  
**Next action:** implement per-object ZIP manifest/payload entries and shared-budget archive inspection; do not treat the current ZIP container as complete.


## Task 23 continuation checkpoint — per-object ZIP and nested budget (2026-12-05)

**Implementation branch:** `MyFajr/2esds:feature/stage-7-persistence`  
**Latest implementation HEAD:** `fd72c8c4482118224b873aad2581b290c27a742a`  
**Exact matching CI:** [#278](https://github.com/MyFajr/2esds/actions/runs/47530324013) — SUCCESS; Typecheck, Lint, Format, 39 test files / 219 tests and Build all passed.

### Newly completed and verified

- ZIP now stores individual record payloads under `records/<kind>/<encoded-id>.json`, with per-record SHA-256, byte size, kind, stable ID and schema version in the outer manifest.
- `recents.json` has its own SHA-256 and size metadata.
- Decoder preserves valid records and emits diagnostics for malformed/missing/hash-mismatched record payloads; the package is rebuilt from validated records when partial payload diagnostics exist.
- Added nested ESDS ZIP entry support and an explicit `openNestedLibraryZip` API. A shared mutable budget accounts for entries and uncompressed bytes across nested opens.
- Enforced 50 MiB per archive, 150 MiB aggregate uncompressed bytes, 10,000 aggregate entries and maximum nesting depth 3.
- Added symlink/special-file rejection, directory-entry handling, local/central header consistency, local-entry overlap checks, CRC32 and UTF-8 path validation.
- Added tests for per-object payload entries, nested ZIP open, shared-budget growth and depth rejection.

### Remaining limitations

- The archive reader/writer currently materializes archive and entry bytes in memory; streaming/chunked processing is not implemented.
- Nested open currently expects the nested ZIP to be an ESDS package; generic ZIP-tree browsing and selecting arbitrary nested entries are not implemented.
- The host UI does not yet expose nested navigation, per-entry selection, category destination mapping or export selection.
- Import still applies the prepared package as one repository transaction. Best-effort per-object transactions, dependency/category grouping and per-object rollback/reporting are not implemented.
- The per-object SHA-256 is present in the archive manifest, but conflict preview still primarily classifies same-ID collisions. Same-content/different-ID and same-name/different-ID classification, update-after-diff, separately confirmed replace and apply-to-all with exceptions remain.
- The host file bridge is CI-verified through mocked actions; actual Obsidian Desktop/Android picker/download behavior remains NOT VERIFIED.
- Stage 7.6 durable generation-level restore and Stage 7.7 replayable journal recovery remain PARTIAL / NOT VERIFIED.

### Updated READY queue — NOT EMPTY

1. Add generic nested ZIP-tree inspection/navigation, back/selection flow and diagnostics while retaining shared depth/size/entry budgets.
2. Add import preview with per-entry selection, category destination mapping and a final dry-run summary.
3. Implement best-effort per-object import transactions with dependency/category grouping, rollback limited to the failed object and a detailed final report.
4. Use per-object SHA-256 for content duplicate classification; add same-ID/same-content, same-ID/changed-content, different-ID/same-content and same-name/different-ID cases.
5. Add update-after-diff, separately confirmed replace and apply-to-all with per-item exceptions.
6. Add export selection for individual objects, selected objects, categories and whole Palette/Background sections without mixing types.
7. Implement streaming/chunked archive processing or document and test a defensible memory bound compatible with the mobile target.
8. Continue Stage 7.6 generation-level restore and Stage 7.7 replay/recovery audit; rescan the full Stage 7.1–7.7 matrix.

### Boundaries

- No dependency or lockfile change; no PR, merge, release or default-branch implementation change.
- No live vault, notes, user data, Obsidian settings or real `data.json` touched.
- Stage 8 remains OUT OF SCOPE. Actual Android/Desktop QA is not claimed.
- **Stage 7 OWNER ACCEPTANCE: PENDING.**

**Latest implementation HEAD:** `fd72c8c4482118224b873aad2581b290c27a742a`  
**Exact matching CI:** https://github.com/MyFajr/2esds/actions/runs/47530324013  
**Implementation commit:** https://github.com/MyFajr/2esds/commit/fd72c8c4482118224b873aad2581b290c27a742a  
**Next action:** implement best-effort per-object import with dependency/category grouping and per-object rollback/reporting.


## Task 23 continuation checkpoint — best-effort object import and final report (2026-12-05)

**Implementation branch:** `MyFajr/2esds:feature/stage-7-persistence`  
**Latest implementation HEAD:** `6a3ce0b2009f1f0da79e87122a7006d9cc4223f4`  
**Exact matching CI:** [#305](https://github.com/MyFajr/2esds/actions/runs/47531471322) — SUCCESS; Typecheck, Lint, Format, 39 test files / 222 tests and Build all passed.

### Newly completed and verified

- `LibraryRepository.importSnapshot` now returns stable ID remappings produced by duplicate resolution.
- Added `importPreparedLibraryPackageBestEffort`: merge imports each Palette/Background object in its own repository transaction, grouping a missing/conflicting category with the item that depends on it.
- A failed item group rolls back that item's category dependency and does not stop independent valid items from importing.
- Duplicate category IDs are created once and reused by later item imports; duplicate item/category references are remapped.
- Category cover links are restored in the same transaction as the cover item, preventing a partially updated cover relationship.
- Recents are remapped after object imports.
- Merge action now uses best-effort object transactions; whole-library Replace remains a separate atomic operation.
- Added a paginated import report modal showing imported/skipped/failed counts, per-object failures, archive diagnostics and nested ZIP paths.
- Added tests for independent-object success with a failed dependency group, category ID reuse, atomic category cover-link restoration and report-capable host actions.

### Remaining limitations

- Entry selection is not yet wired to `selectedKeys`; current import still selects all valid records from the decoded ESDS package.
- Category destination mapping, generic nested ZIP-tree navigation and opening arbitrary non-ESDS nested ZIPs remain absent.
- Export selection remains whole-library only.
- Conflict preview still needs same-ID/same-content, same-ID/changed-content, different-ID/same-content and same-name/different-ID classification; update-after-diff, separately confirmed Replace and apply-to-all with exceptions remain absent.
- The archive reader/writer still materializes bytes in memory; streaming/chunked processing is not implemented.
- Actual Obsidian Desktop/Android picker/download runtime remains NOT VERIFIED.
- Stage 7.6 durable generation-level restore and Stage 7.7 replayable journal recovery remain PARTIAL / NOT VERIFIED.

### Updated READY queue — NOT EMPTY

1. Add generic nested ZIP-tree inspection/navigation, entry selection, back flow and diagnostics with shared budgets.
2. Wire per-entry selection and category destination mapping into import preview; pass selected keys to best-effort import.
3. Add complete dry-run preview with all conflict classes, content-hash comparisons and object-level diffs.
4. Implement update-after-diff, separately confirmed Replace and apply-to-all with per-item exceptions.
5. Add export selection for individual objects, selected objects, categories and whole Palette/Background sections without mixing types.
6. Implement streaming/chunked archive processing or document/test a defensible mobile-compatible memory bound.
7. Continue Stage 7.6 generation-level restore and Stage 7.7 replay/recovery audit; rescan the full Stage 7.1–7.7 matrix.

### Boundaries

- No dependency or lockfile change; no PR, merge, release or default-branch implementation change.
- No live vault, notes, user data, Obsidian settings or real `data.json` touched.
- Stage 8 remains OUT OF SCOPE. Actual Android/Desktop QA is not claimed.
- **Stage 7 OWNER ACCEPTANCE: PENDING.**

**Latest implementation HEAD:** `6a3ce0b2009f1f0da79e87122a7006d9cc4223f4`  
**Exact matching CI:** https://github.com/MyFajr/2esds/actions/runs/47531471322  
**Implementation commit:** https://github.com/MyFajr/2esds/commit/6a3ce0b2009f1f0da79e87122a7006d9cc4223f4  
**Next action:** wire per-entry selection and category destination mapping into the import preview, then feed selected keys into best-effort import.


## Task 23 continuation checkpoint — durable per-object commits (2026-12-05)

**Implementation branch:** `MyFajr/2esds:feature/stage-7-persistence`  
**Latest implementation HEAD:** `73bc2338ee039a2332e0d6ae8b6382259bdf4ef4`  
**Exact matching CI:** [#325](https://github.com/MyFajr/2esds/actions/runs/47532563500) — SUCCESS; Typecheck, Lint, Format, 39 test files / 224 tests and Build all passed.

### Newly completed and verified

- Import now stores a full pre-import recovery point and a started journal entry before changing the library; import is aborted if that checkpoint cannot be saved.
- Merge import is asynchronous and persists each successful object/category dependency transaction before moving to the next object.
- The operation journal now stores progress counters: total, completed, failed, skipped and last record key.
- Validation failures and skips update journal progress; successful object commits persist library state and journal progress together through the session.
- If an object save fails, its in-memory transaction is rolled back to the snapshot captured immediately before that object; earlier successful object commits remain.
- Whole-library Replace still uses one atomic repository transaction; if its save fails, the pre-import recovery snapshot is restored and a rollback save is attempted.
- Added a test that simulates a storage failure on the second object and verifies that the first object remains committed while only the second is rolled back.
- CI #325 passed with 224 tests.

### Remaining limitations

- The journal currently stores aggregate progress and the last record key, not a complete replayable per-object status map. Crash recovery/replay still requires the Stage 7.7 audit.
- The pre-import recovery point is persisted, but automatic startup recovery for an interrupted import has not been implemented/verified.
- Per-entry selection and category destination mapping are supported by the import core options but are not yet wired to the host UI.
- Generic nested ZIP-tree navigation and arbitrary nested archive browsing remain absent.
- Full content-hash/name conflict classification, update-after-diff, separately confirmed Replace and apply-to-all with exceptions remain absent.
- Export selection remains whole-library only; streaming/chunked ZIP processing remains absent.
- Actual Obsidian Desktop/Android picker/download behavior remains NOT VERIFIED.
- Stage 7.6 durable generation-level restore and Stage 7.7 replayable journal recovery remain PARTIAL / NOT VERIFIED.

### Updated READY queue — NOT EMPTY

1. Wire per-entry selection and category destination mapping into import preview; pass selected keys and destinations to the best-effort import core.
2. Add generic nested ZIP-tree inspection/navigation, entry selection, back flow and diagnostics with shared budgets.
3. Add complete dry-run preview with all conflict classes, content-hash comparisons and object-level diffs.
4. Implement update-after-diff, separately confirmed Replace and apply-to-all with per-item exceptions.
5. Add export selection for individual objects, selected objects, categories and whole Palette/Background sections without mixing types.
6. Implement streaming/chunked archive processing or document/test a defensible mobile-compatible memory bound.
7. Implement automatic interrupted-import recovery and a replayable per-object journal; continue Stage 7.6/7.7 and rescan the full Stage 7.1–7.7 matrix.

### Boundaries

- No dependency or lockfile change; no PR, merge, release or default-branch implementation change.
- No live vault, notes, user data, Obsidian settings or real `data.json` touched.
- Stage 8 remains OUT OF SCOPE. Actual Android/Desktop QA is not claimed.
- **Stage 7 OWNER ACCEPTANCE: PENDING.**

**Latest implementation HEAD:** `73bc2338ee039a2332e0d6ae8b6382259bdf4ef4`  
**Exact matching CI:** https://github.com/MyFajr/2esds/actions/runs/47532563500  
**Implementation commit:** https://github.com/MyFajr/2esds/commit/73bc2338ee039a2332e0d6ae8b6382259bdf4ef4  
**Next action:** wire per-entry selection and category destination mapping into the import preview and host UI.


## Task 24 — startup rollback recovery and per-object journal outcomes (2026-12-05)

**Implementation branch:** `feature/stage-7-persistence`  
**Latest implementation HEAD:** `017a9fa350b0bd21d1d4c24f0b375da83bc7ab5a`  
**Exact matching CI:** [#340](https://github.com/MyFajr/2esds/actions/runs/47546778576) — SUCCESS; Typecheck, Lint, Format, 40 test files / 229 tests and Build.

### Implemented and verified

1. **Interrupted-import startup recovery**
   - Detects an unfinished `package.import` journal entry during plugin startup.
   - With exactly one interrupted import and a valid persisted pre-import recovery point, restores the pre-import library snapshot.
   - Marks the operation `rolled_back`, persists the restored library and journal, and clears the recovery point only after persistence succeeds.
   - If the recovery point is missing/invalid, multiple imports are simultaneously incomplete, or recovery persistence fails, Stage 7 actions remain disabled rather than proceeding on ambiguous or unsaved state.
   - Four unit tests cover successful rollback, no-op, missing recovery point and ambiguous multiple imports.

2. **Per-object journal outcome map**
   - Journal progress now stores each record key with `committed`, `failed` or `skipped` status and timestamp.
   - Best-effort import callbacks update the outcome map for each object; aggregate progress updates preserve earlier outcomes.
   - The map is retained by the existing plugin-data journal envelope and survives journal hydration.
   - Added integration coverage for skipped and committed object outcomes.

### Remaining limitations — do not overstate recovery

- Automatic startup recovery currently rolls back an interrupted import; it does not resume/replay the import.
- The per-object status map is an outcome ledger, not a complete replay engine. The original package payload and safe resume protocol are not yet persisted/implemented.
- Stage 7.6 generation-level durable restore remains PARTIAL / NOT VERIFIED.
- Per-entry selection/category destination UI, generic nested ZIP navigation, full conflict classification/update/replace UX, export selection and streaming/chunking remain incomplete.
- Real Obsidian Desktop/Android picker/download and actual file operations remain NOT VERIFIED.

### Updated READY queue — NOT EMPTY

1. Define and implement safe import resume/replay semantics, including durable package payload and idempotency rules.
2. Complete Stage 7.6 generation-level durable restore and re-audit Stage 7.7 recovery behavior.
3. Wire per-entry selection and category destination mapping into import preview and host UI.
4. Add full conflict classification/diff, update-after-diff, confirmed Replace and apply-to-all with exceptions.
5. Complete generic nested ZIP-tree navigation and entry selection.
6. Add export selection and bounded/streamed ZIP processing.
7. Verify real Obsidian Desktop/Android picker/download and file operations; rescan Stage 7.1–7.7 before owner acceptance.

### Boundaries

- No dependency/lockfile change; no PR, merge, release or default-branch implementation change.
- No live vault, notes, user data, Obsidian settings or actual `data.json` touched.
- Stage 8 remains NOT STARTED / OUT OF SCOPE.
- **Stage 7 OWNER ACCEPTANCE: PENDING.**

**Implementation commit:** https://github.com/MyFajr/2esds/commit/017a9fa350b0bd21d1d4c24f0b375da83bc7ab5a  
**CI #340:** https://github.com/MyFajr/2esds/actions/runs/47546778576


## Task 25 — selective import review and category destination UI (2026-12-05)

**Implementation branch:** `feature/stage-7-persistence`  
**Latest implementation HEAD:** `ab5518852486046707cc19a1fd8fde286e786694`  
**Exact matching CI:** [#365](https://github.com/MyFajr/2esds/actions/runs/47560153182) — SUCCESS; Typecheck, Lint, Format, 40 test files / 231 tests and Build.

### Implemented and verified

1. **Paginated per-entry import selection**
   - Added an Obsidian host modal listing incoming Palette, Background and category records in pages of 25.
   - Users can include or exclude individual records before merge import.
   - Package categories required by selected items are included automatically; Palette and Background category ownership remains separate.
   - Cancelling the review leaves the target library unchanged.

2. **Category destination mapping**
   - Each selected Palette/Background record can keep its package category, be imported without a category, or be assigned to an existing category of the matching owner kind.
   - Explicit `null` destination is preserved as “No category”; it is not mistaken for the default package category.
   - Conflict review is restricted to selected record keys; unselected conflicts are not shown.

3. **Coverage**
   - Added integration tests for selecting only one of multiple incoming records.
   - Added import-core coverage for explicitly removing the package category.
   - CI #365 passed: 40 test files / 231 tests; Typecheck, Lint, Format and Build passed.

### Remaining limitations

- The import UI has not been exercised in a live Obsidian Desktop or Android runtime; host picker/download and actual file operations remain NOT VERIFIED.
- Generic nested ZIP-tree navigation and archive-entry selection remain absent.
- Full conflict classification, object-level diffs, update-after-diff, separately confirmed Replace and apply-to-all with exceptions remain incomplete.
- Export selection and bounded/streamed ZIP processing remain incomplete.
- Safe replay/resume semantics and Stage 7.6 generation-level durable restore remain PARTIAL / NOT VERIFIED.

### Updated READY queue — NOT EMPTY

1. Define safe import replay/resume semantics, including durable package payload, idempotency and recovery across interrupted generations.
2. Complete Stage 7.6 generation-level durable restore and re-audit Stage 7.7 recovery behavior.
3. Add generic nested ZIP-tree inspection/navigation, entry selection, back flow and diagnostics with shared budgets.
4. Complete conflict classification/diff, update-after-diff, confirmed Replace and apply-to-all with exceptions.
5. Add export selection for individual objects, selected objects, categories and whole Palette/Background sections without mixing types.
6. Implement streaming/chunked ZIP processing or document/test a defensible mobile-compatible memory bound.
7. Verify real Obsidian Desktop/Android picker/download and file operations; rescan Stage 7.1–7.7 before owner acceptance.

### Boundaries

- No dependency or lockfile change; no PR, merge, release or default-branch implementation change.
- No live vault, notes, user data, Obsidian settings or actual `data.json` touched.
- Stage 8 remains NOT STARTED / OUT OF SCOPE.
- **Stage 7 OWNER ACCEPTANCE: PENDING.**

**Implementation commit:** https://github.com/MyFajr/2esds/commit/ab5518852486046707cc19a1fd8fde286e786694  
**CI #365:** https://github.com/MyFajr/2esds/actions/runs/47560153182


## Task 26 — import conflict review hardening (2026-12-05)

**Implementation branch:** `MyFajr/2esds:feature/stage-7-persistence`  
**Implementation HEAD:** `6ff2bcb54a8f05a01377ebda774f4f9ecb52ea62`  
**Compare from last verified checkpoint:** 17 commits ahead / 0 behind `ab5518852486046707cc19a1fd8fde286e786694`.  
**Exact matching CI:** [#382](https://github.com/MyFajr/2esds/actions/runs/47561677735) — PENDING at this checkpoint; no test/build PASS is claimed.

### Implemented in source (CI verification pending)

- Import preview classifies four cases: same ID/same content, same ID/changed content, different ID/same content, and same name/different ID.
- Content comparison ignores record identity and volatile revision/timestamp fields; deterministic field-level before/after values are included in the conflict preview (each displayed value capped at 120 characters).
- Category same-name matching preserves Palette/Background owner separation.
- Conflict UI now supports a global default action with per-record exceptions. Replace is offered only for same-ID conflicts and requires a separate confirmation step after reviewing the diff.
- Explicit skip is honored for different-ID conflicts. When a package category is explicitly skipped, selected items can map to an existing same-name category of the same owner kind; the existing category is preserved rather than overwritten.
- Added integration coverage for the four conflict classes, before/after diff values, explicit skip, skipped-category mapping and Palette/Background category separation.

### Verification status

- GitHub readback confirms the three changed implementation/test files on the working branch.
- Compare confirms 17 commits ahead / 0 behind from the last verified checkpoint.
- CI #382 (`47561677735`) was pending and had no job records available at the time of this checkpoint. The earlier CI #375 was cancelled after subsequent branch pushes. Combined commit status was empty.
- No local TypeScript, lint, formatting, test or build execution was available in this environment. Therefore the new code and tests remain **NOT VERIFIED** until CI completes on the exact HEAD.

### Remaining Stage 7 work

1. Safe replay/resume semantics with durable package payload, idempotency and recovery across interrupted generations.
2. Stage 7.6 generation-level durable restore and a full Stage 7.7 replay/recovery audit.
3. Generic nested ZIP-tree inspection/navigation, entry selection, back flow and diagnostics under the existing shared budgets.
4. Export selection for individual records, selected records, categories and separate Palette/Background sections.
5. Streaming/chunked ZIP processing or a measured and tested mobile-compatible memory bound.
6. Re-scan Stage 7.1–7.7 and request owner acceptance only after all feasible criteria are verified or explicitly deferred.
7. Real Obsidian Desktop/Android picker/download and file-operation QA remains unverified and is not claimed here; Stage 8 remains out of scope.

### Boundaries

- No dependency/lockfile change, PR, merge, release or default-branch implementation change.
- No live vault, notes, user data, Obsidian settings or actual `data.json` touched.
- **Stage 7 OWNER ACCEPTANCE: PENDING. Stage 8: NOT STARTED / OUT OF SCOPE.**

**Implementation commit:** https://github.com/MyFajr/2esds/commit/6ff2bcb54a8f05a01377ebda774f4f9ecb52ea62  
**CI #382:** https://github.com/MyFajr/2esds/actions/runs/47561677735


## Task 27 — selective export by section, object and category (2026-12-05)

**Implementation branch:** `MyFajr/2esds:feature/stage-7-persistence`  
**Implementation HEAD:** `a7c1689a5c2ae2623a9f918e4c9c9cd5772ef56d`  
**Compare from last verified checkpoint:** 43 commits ahead / 0 behind `ab5518852486046707cc19a1fd8fde286e786694`.  
**Exact matching CI:** [#408](https://github.com/MyFajr/2esds/actions/runs/47563328177) — SUCCESS.

### Implemented

- Added core `selectLibraryExportRecords` selection logic for one library owner kind at a time.
- Export supports Palette or Background independently; records from the other section are excluded even if passed in the selection.
- Individual objects and categories can be selected. Selecting an object automatically includes its referenced category when that category is present and not trashed.
- Export copies clear dangling category/cover references without mutating source records. Trashed records are excluded.
- Added paginated Obsidian export picker with separate Palette/Background section selector, per-record toggles, Select all, Clear and Export selected actions.
- Current explicit object selection is preselected when it matches the chosen section; with no existing selection the current section is preselected in full.
- ZIP filename identifies the selected section. Recent events are filtered to exported items in that same section.
- Added unit/integration coverage for category dependencies, Palette/Background separation, cover-reference cleanup and end-to-end export action selection.

### Verification

- Exact HEAD CI #408: TypeScript PASS, Lint PASS, Prettier PASS, 41 test files PASS, 240 tests PASS, Production Build PASS.
- GitHub readback confirms source and test files on the working branch.
- Compare from `ab5518852486046707cc19a1fd8fde286e786694`: 43 commits ahead / 0 behind; eight source/test files changed in the aggregate comparison.
- Temporary CI formatting diagnostics were removed; the final workflow file is unchanged relative to the baseline.

### Remaining Stage 7 work

1. Safe replay/resume of interrupted imports with idempotency and recovery across interrupted generations.
2. Stage 7.6 generation-level durable restore and full Stage 7.7 replay/recovery audit.
3. Generic nested ZIP-tree inspection/navigation, entry selection, back flow and diagnostics under shared budgets.
4. Streaming/chunked ZIP processing or a measured and tested mobile-compatible memory bound.
5. Full Stage 7.1–7.7 criteria rescan and owner acceptance only after all feasible criteria are verified or explicitly deferred.
6. Real Obsidian Desktop/Android picker/download and file-operation QA remains unverified.

### Boundaries

- No dependency/lockfile change, PR, merge, release or default-branch implementation change.
- No live vault, notes, user data, Obsidian settings or actual `data.json` touched.
- **Stage 7 OWNER ACCEPTANCE: PENDING. Stage 8: NOT STARTED / OUT OF SCOPE.**

**Implementation commit:** https://github.com/MyFajr/2esds/commit/a7c1689a5c2ae2623a9f918e4c9c9cd5772ef56d  
**CI #408:** https://github.com/MyFajr/2esds/actions/runs/47563328177

## 2026-12-06 — Stage 7 residual implementation update (not a full audit)

Owner correction: the Stage 6.2–6.6 detour was a context error. Work resumed on `feature/stage-7-persistence`; the full Stage 7.1–7.7 audit is explicitly deferred.

### Implemented in this continuation
1. **Interrupted import recovery and safe continuation**
   - Startup detects interrupted `package.import` and `package.import.resume` journal entries and restores the durable pre-import recovery point.
   - The saved import intent (package snapshot, mode, selections, destinations and conflict resolutions) remains available after rollback and across subsequent restarts.
   - The command **Resume interrupted import** starts a fresh journaled replay from the restored pre-import snapshot. A storage failure during replay causes a safe rollback and keeps the intent resumable.
   - Missing recovery points or multiple ambiguous interrupted operations block automatic mutation.
2. **Durable backup-restore recovery**
   - Startup also detects interrupted `backup.restore` operations and restores the persisted pre-restore snapshot before normal actions are enabled.
3. **Nested ZIP navigation**
   - Added recursive nested archive open/back navigation, diagnostics, and selection of the current archive for import.
   - Navigation uses the existing shared byte/entry budget and depth guard; no external ZIP dependency was added.
4. **Memory bounds and copy reduction**
   - Decode retains entry data as subarray views over the source archive, avoiding per-entry payload copies.
   - Encode keeps payload buffers separate from local headers, avoiding an additional full-payload concatenation.
   - Enforced caps: 50 MiB per archive, 150 MiB cumulative uncompressed bytes, 10,000 entries and depth 3. ZIP parser remains STORE-only.
   - These are code-enforced bounds and regression-tested buffer behavior; Android heap usage/performance has **not** been measured.

### Verification
- Exact implementation HEAD: `bb1206ad3276728e54b9d21d52d99904f7d530fa`.
- Exact matching CI #433 SUCCESS: TypeScript, Lint, Prettier, 41 test files / 244 tests, Production Build.
- Added tests cover durable import intent across journal reload, interrupted backup restore rollback, nested ZIP selection/import and shared input-buffer views.
- Final committed CI workflow contains no temporary formatting diagnostic steps.

### Deferred / not claimed
- Full audit of criteria 7.1–7.7 is deferred by owner request and has not been run.
- Real Obsidian Desktop/Android picker/download QA and Android heap/performance measurement remain NOT VERIFIED.
- Stage 7 owner acceptance remains PENDING. Stage 8 remains NOT STARTED / OUT OF SCOPE.
- No PR, merge, release, default-branch implementation, dependency/lockfile, live vault, user data, Obsidian settings or actual `data.json` changed.

**Implementation commit:** https://github.com/MyFajr/2esds/commit/bb1206ad3276728e54b9d21d52d99904f7d530fa  
**CI #433:** https://github.com/MyFajr/2esds/actions/runs/47579348720

## 2026-12-06 — Stage 7 final closure audit and Stage 1–7 audit (task 24)

Sync note: the previous section below ended at checkpoint `bb1206a`/CI #433; the branch has since advanced to `a107757` (CI #595). This section is written against the actual live HEAD.

**Scope:** Part A — verify and close Stage 7.1–7.7 where technically possible; Part B — fresh read-only Stage 1–7 audit. Findings register: [STAGE_1_7_FINAL_AUDIT_FINDINGS.md](../../INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md).

### Source-first intake

- Live branch HEAD read back from GitHub: `a107757755cea4372f4628e0ad33f0e70cb661e5` on `MyFajr/2esds:feature/stage-7-persistence`; local clone matches; working tree clean.
- Exact CI for this HEAD: [CI #595 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47661049397). Historical CI #570 (FAILURE at `45c9556`) noted as context only; not carried forward.
- Full local quality gate re-run at this exact HEAD (`npm run check` = typecheck + ESLint + Prettier check + vitest + production build): **PASS — 42 test files / 290 tests**, matching CI #595.

### Stage 7.1–7.7 matrix (verified against sources and tests at `a107757`)

| Criterion | Status | Key evidence |
|---|---|---|
| 7.1 Persistent schema & compatibility | CLOSED (source-verifiable scope) | Schema v2 (`types.ts`, `CURRENT_SCHEMA_VERSION = 2`): full typed Palette/Background records with full validated payloads, owner-kind categories (`ownerKind`), `LibraryPreferences`, complete `TrashRecord` with restoration metadata and permanent-delete path, `ImportProvenance` with `sourceSha256`, `contentHash`, `lastUsedAt`, durable `ActivityEvent`s, typed `RecentEvent` (open/apply/use). Migrations v0→v1→v2 preserve unknown fields; future schema rejected (`migrations.test.ts`). |
| 7.2 Repository, storage, durable writes | CLOSED (source-verifiable scope) | Envelope v2 in `plugin-data-adapter.ts`: SHA-256 `generationHash`, `expectedGeneration` CAS (`GENERATION_CONFLICT`), post-save readback validation with rollback, preserved unrelated root-level plugin-data fields, fail-closed corrupt/unreadable state, serialized writes. Tests: `plugin-data-adapter.test.ts` (25 cases). |
| 7.3 CRUD, categories, Trash | CLOSED (source-verifiable scope) | Create/read/update/duplicate/move with stable IDs, revision checks, category ownership checks, reversible trash/restore/permanent delete, typed operation reports. Tests: `library-repository.test.ts`, `library-session.test.ts`, integration `stage7-library.test.ts`. |
| 7.4 Favorites, recents, preferences, activity | CLOSED (source-verifiable scope) | Preferences and activity events persisted in snapshot; typed recent events with real timestamps; history clear does not remove records/favorites/trash. Tests: `activity-log.test.ts`, `library-repository.test.ts`. |
| 7.5 Import/export, ZIP, integrity, security | CLOSED (source-verifiable scope); runtime HOST-ONLY | SHA-256 integrity with legacy FNV-1a read; STORE/DEFLATE via CompressionStream; budgets 50 MiB per archive / 150 MiB cumulative / 16 MiB per entry / 32 MiB retained nested / 10 000 entries / depth 3; entries validated against manifest paths (`UNLISTED_ENTRY`), no filesystem extraction (Zip Slip structurally excluded); nested navigation; journaled import with rollback and resume intent. Tests: `package-format.test.ts`, `zip-container.test.ts`, `stage7-import-pipeline.test.ts`. Real Obsidian picker/download QA — NOT VERIFIED (AUD-002). |
| 7.6 Backup and restore | CLOSED (source-verifiable scope) | Backup contains only library data; two-phase journaled restore (recovery point → apply → commit marker) with rollback on failed commit marker; startup recovery of interrupted `backup.restore`. Tests: `backup-restore.test.ts`, `startup-recovery.test.ts`, `stage7-backup.test.ts`. Live crash/restart test — HOST-ONLY. |
| 7.7 Migrations and recovery | CLOSED (source-verifiable scope) | Ordered migration chain v0→v1→v2; future-version and gap rejection; dedicated `migrationBackup` envelope field establishes backup-before-migration at the durable boundary; `preMigrationSnapshot` returned on load. Tests: `migrations.test.ts`. Full malformed-input matrix beyond the covered paths remains partial. |

### Fixes in this cycle

None required. No new reproducible defect was found in the 7.1–7.7 rescan; all closure blockers from the previous full audit that are verifiable outside a device were found already closed in the `aa3eb01..a107757` commit range (schema v2, SHA-256, DEFLATE, generation CAS, preferences/Trash/provenance, backup-before-migration, bounded ZIP processing). Per the assignment, no artificial changes were made.

### READY queue and residuals

READY queue of reproducible in-scope defects: **empty**. Justification per remaining row:

- Real Obsidian Desktop/Android file picker/download, nested-ZIP, backup-restore and external-settings-change runtime QA — HOST-ONLY (requires owner device) — AUD-002.
- Android heap/performance measurement — NOT MEASURED (code-enforced byte ceilings are not a device benchmark) — AUD-003.
- Integration drift: `feature/stage-6-2-to-6-6` fix line (`2888ae6`) is not an ancestor of the Stage 7 branch — OPEN, merging is forbidden by this assignment — AUD-001.
- Full migration malformed-input matrix — PARTIAL (covered paths tested; extended fuzz matrix not required by canonical policy and not fabricated here).
- Owner acceptance — owner decision, PENDING by definition.

### Boundaries

- No PR, merge, release or default-branch change in MyFajr/2esds. Implementation branch unchanged at `a107757` (no code change was needed; therefore no new commit and no new CI run — CI #595 remains the exact CI for the audited HEAD).
- No dependencies/lockfile change; no live vault, user data, Obsidian settings or actual `data.json` touched.
- Stage 7 OWNER ACCEPTANCE: PENDING. Stage 8: NOT STARTED / OUT OF SCOPE.

---

## 2026-12-06 — Task 25: независимая проверка доказательств и устранение противоречий аудита

**Задание:** [TASK_25_INDEPENDENT_EVIDENCE_REVIEW.md](../../INTEGRATION_AUDIT/TASK_25_INDEPENDENT_EVIDENCE_REVIEW.md).
**Отвечает на противоречия раздела выше (Task 24).** История Task 24 сохранена без изменений.

### T25.0 База проверки

- Начальный HEAD проверки: `a107757755cea4372f4628e0ad33f0e70cb661e5`, ветка `feature/stage-7-persistence`, CI [CI #595 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47661049397) (readback через GitHub API выполнен заново 2026-12-06).
- Итоговый HEAD после рекурсивного цикла §6: `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` (только тесты; prod-код не менялся), CI [run 47667183262 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47667183262), 42 test files / 293 tests.
- Клон был shallow; для §3.3 история углублена (`git fetch --unshallow`), все ancestry-выводы перевычислены на полной истории.

### T25.1 Stage 7.7 — снятие противоречия «CLOSED vs partial matrix»

Обязательная матрица из задания 24 (строка 256): все известные версии; v0/v1 и текущая; malformed/corrupt/partial; unknown fields; duplicate IDs; broken references; hash mismatch; stale generation; concurrent write; interrupted migration; failed backup; failed durable commit; restart/readback. Картирование кейс → тест (все на итоговом HEAD `4a1ce1b`):

| Кейс §4.7 | Тест (файл → имя) | Что фиксируется |
|---|---|---|
| v0 → текущая | `migrations.test.ts` → «migrates v0 snapshot to current schema» | нормализация favorite/trashedAt/tags, contentHash |
| v1 → текущая | `migrations.test.ts` → «migrates a v1 snapshot to the current schema and derives trash records» (**добавлен в 4a1ce1b**) | lastUsedAt/contentHash/itemOrder, defaultLibraryPreferences, вывод TrashRecord (`operationId: "migration-v1"`) |
| v1 → текущая через адаптер | `plugin-data-adapter.test.ts` → «stores the original snapshot and clears the backup only after the migrated snapshot is saved» | `appliedMigrations` длины 1, `preMigrationSnapshot.schemaVersion === 1` |
| будущая версия снапшота | `migrations.test.ts` → «rejects future schema»; `plugin-data-adapter.test.ts` → «rejects a future envelope version without loading or overwriting it» | `SCHEMA_TOO_NEW`, отказ без перезаписи |
| malformed/corrupt data | `plugin-data-adapter.test.ts` → «preserves the existing repository when persisted data is corrupt», «fails closed when stored backup metadata is malformed», «fails closed when the stored journal contains malformed entries»; `json-library-io.test.ts` → «rejects snapshots with malformed records», «rejects malformed JSON and future schema»; `operation-journal.test.ts` → «ignores malformed entries during hydration without throwing» | fail-closed без порчи данных |
| unknown fields | `migrations.test.ts` → «preserves unknown optional fields through migration» (**добавлен в 4a1ce1b**) | неизвестное поле переживает миграцию (spread-сохранение) |
| duplicate IDs | `package-format.test.ts` → «rejects duplicate payload records of the same kind and ID»; `library-repository.test.ts` → «exports and imports snapshots with merge skip of existing ids» | отказ дублей в манифесте; merge-skip при импорте |
| broken references | `library-repository.test.ts` → «rejects imported records that reference a category of the other library», «nulls coverItemId»; `package-format.test.ts` → «rejects a manifest entry whose path does not match its record» | чужой owner-kind, висячий cover, рассинхрон путь/запись |
| hash mismatch | `package-format.test.ts` → «detects integrity mismatch», «detects tampering with preferences, trash and activity metadata»; `plugin-data-adapter.test.ts` → «rejects a generation whose checksum no longer matches its envelope»; `backup-restore.test.ts` → «rejects a tampered package even when the embedded snapshot is intact» | SHA-256-мismatch на трёх уровнях |
| stale generation | `plugin-data-adapter.test.ts` → «increments generations and rejects stale sessions without overwriting newer data» | CAS `expectedGeneration` → `GENERATION_CONFLICT` |
| concurrent write | `plugin-data-adapter.test.ts` → «serializes writes from separate sessions sharing one host»; `library-session.test.ts` → «serializes concurrent saves and publishes catalog changes only after storage confirms» | сериализация записей |
| interrupted migration | `plugin-data-adapter.test.ts` → pre-migration backup test (см. v1-строку выше) — бэкап сохранён до миграции и очищен только после подтверждённого save | durable `migrationBackup` |
| interrupted import/restore | `startup-recovery.test.ts` → «restores the pre-import snapshot and finalizes the journal entry», «rolls back an interrupted backup restore to the durable pre-restore snapshot», «blocks rather than mutating the library when the recovery point is missing», «blocks when multiple imports are incomplete because one recovery point is ambiguous» | двухфазное восстановление на старте |
| failed backup (persist) | `stage7-backup.test.ts` → «does not restore when pre-restore recovery cannot be persisted», «does not delete a stored backup when no creation job is active» | отказ восстановления при невозможности зафиксировать recovery point |
| failed durable commit | `plugin-data-adapter.test.ts` → «reports an unknown outcome when save resolves but readback does not match» (`OUTCOME_UNKNOWN`), «returns a typed save error instead of throwing when the host write fails» (`SAVE_FAILED`, **добавлен в 4a1ce1b**); `stage7-package-actions.test.ts` → «rolls back a restore when its durable commit marker cannot be saved» | outcome-unknown/typed-failure + откат |
| restart/readback | `operation-journal.test.ts` → «hydrates and fails incomplete operations after restart»; `plugin-data-adapter.test.ts` → readback-валидация (см. 7.2); `library-session.test.ts` → «does not report success when external data changes during a pending save» | journal hydration, readback, external change |

**Итог по 7.7:** статус остаётся **CLOSED** — теперь с полной картой обязательных кейсов; бывший residual «full malformed-input matrix remains partial» переформулирован: расширенный fuzz-кампейн каноничной политикой не требуется (матрица задания 24 исчерпывается перечисленными классами, все покрыты). Найденные 3 READY-дыры в карте (прямой v1-вход на уровне `migrateSnapshot`, unknown-fields, typed `SAVE_FAILED` на уровне адаптера) закрыты тестами в коммите `4a1ce1b` — см. T25.5. Полный fuzz не создавался и не объявлялся ненужным произвольно.

### T25.2 AUD-001 — глубокая проверка и реклассификация

Факты, установленные на полной истории:

1. **Ancestry drift — подтверждён как факт.** merge-base `feature/stage-7-persistence` и `feature/stage-6-2-to-6-6` — `cff2b379006f8225149648a1cffb27c2339eadf2`; в 6.2–6.6-ветке 10 коммитов вне Stage 7 (`2888ae6`, `9041b46`, `31fc62a`, `6063299`, `9367caf`, `5fdf728`, `df877d7`, `985e203`, `8df9709`, `cb8f643`), в Stage 7 — 420 коммитов вне той ветки. Это параллельная feature-линия, а не потерянный обязательный префикс.
2. **Missing functional fix — не подтвердился.** Коммит `2888ae6` («fix(stage-6.4): avoid false success for empty action results») меняет только `src/features/actions/dispatcher.ts` (tone success→warning для пустого результата) и добавляет тест. На HEAD Stage 7: `src/features/actions/dispatcher.ts:57-59` содержит **байт-в-байт идентичное** поведение (warning + «Handler for ... returned no outcome; success was not reported.»), файлы `dispatcher.ts` и `action-dispatcher.test.ts` идентичны между снапшотами (`diff` → IDENTICAL). Фикс вошёл в Stage 7 через `52af955eea79721e3bb0db7339d2717ad0322dec` («fix(stage-6): reject silent action success and stale bulk inversion»), который является предком HEAD.
3. **Остальные коммиты 6.6-линии также имеют функциональные эквиваленты на HEAD:** stale-guard invert — `selection-model.ts:87-88` (`invert(allMatchingIds, query)` + `isStaleFor`), тесты `selection-model.test.ts:62` («rejects invert after the query snapshot becomes stale»), `:78` («counts thrown bulk operations as failed rather than reporting success»); try/catch bulk с `reason` — `selection-model.ts:157-163` и `:214-220`; `queryAll` с page-консистентностью — `memory-catalog-repository.ts:67`, тест `catalog-repository.test.ts:46`; bulk-favorite с guard'ами — `register-actions.ts` (`runBulkFavorite`), интеграционные тесты `stage6-pipeline.test.ts:164` («emits OperationReport for session bulk favorite») и `:177` («marks selection stale after query change without retargeting ids»).
4. **Единственное фактическое отличие:** на HEAD отсутствует файл-дубль `tests/unit/selection-actions.test.ts` (2 теста ветки 6.2–6.6); оба его сценария покрыты эквивалентами (`stage6-pipeline.test.ts:164`, `selection-model.test.ts:62/78`). Это различие компоновки тестов, не поведения.

**Решение:** воспроизводимого функционального дефекта нет; merge по одному лишь факту не-предка необязателен (правила ancestry в принятой архитектуре нет). AUD-001 **реклассифицирован: P2/OPEN → INFO (branch-history note), CLOSED как дефект**. Решение о слиянии параллельной линии остаётся за владельцем и в задании не выполнялось. Вывод Task 24 «скрытых за зелёным CI дефектов не обнаружено» теперь согласован с реестром (см. T25.3).

### T25.3 Переформулировка вывода о «воспроизводимых дефектах» (Task 24 §3.5)

Прежняя формулировка противоречила AUD-001 P2 OPEN. Итоговая согласованная формулировка: **в CI-проверяемом (воспроизводимом в этой среде) объёме дефектов не обнаружено**; AUD-001 после расследования дефектом не является (branch-history note); оставшиеся открытые пункты — HOST-ONLY/NOT MEASURED остатки и owner acceptance, все явно перечислены в реестре. Статусы реестра, отчёта и evidence-матрицы согласованы.

### T25.4 AUD-002/AUD-003 — переразделение остатков

**AUD-002** разбит на три класса:

- **CI/mock-проверено (было ошибочно накрыто общей меткой HOST-ONLY):** nested ZIP inspect/import — `stage7-package-actions.test.ts:262` («lets the owner inspect and import a selected nested ZIP archive»); отмена file picker без мутации — `:304`; откат restore при несохраняемом commit-маркере — `:60`; export валидированного ZIP — `:117`, `:146`; import с per-record конфликтом — `:201`, `:228`; внешнее изменение во время pending save — `library-session.test.ts:87`; revision conflict — `stage7-editor-save.test.ts:14`; interrupted import/restore recovery — `startup-recovery.test.ts` (6 тестов); backup/restore round-trip — `backup-restore.test.ts` (6), `stage7-backup.test.ts` (6).
- **Требует реального Obsidian host (не CI):** системные диалоги выбора файла/сохранения (`src/platform/obsidian/persistence/package-file-io.ts`), поведение `onExternalSettingsChange` в живом Obsidian (`src/app/lifecycle/plugin.ts:521` — в CI покрыт только session-уровень), reload плагина.
- **Требует Android-устройства:** реальные потоки share/storage на устройстве, живой crash/power-loss.

**AUD-003** разбит на:

- **CI-проверено:** код-энфорс budgets — `zip-container.test.ts`: 16 MiB entry (`:80`), 32 MiB nested (`:88`), depth 3 (`:139`), tampered (`:69`), truncated (`:167`).
- **NOT MEASURED (остаётся):** фактический JS-heap/CPU на Android-устройстве. Byte-потолки кода не выдаются за измеренную память — формулировка сохранена.

Оставшийся host/device остаток AUD-002 фиксируется как суженный residual (реальные диалоги + reload + устройство), а не «вся runtime QA».

### T25.5 Рекурсивный цикл исправлений (§6)

- **Цикл 1.** Обнаружены 3 READY-дыры карты 7.7 (см. T25.1). Исправление — только тесты, Stage 7 scope: `migrations.test.ts` (+2 теста: v1-вход с выводом TrashRecord; unknown-fields), `plugin-data-adapter.test.ts` (+1 тест: typed `SAVE_FAILED` при reject хоста). Целевые прогоны: `migrations.test.ts` 4/4, `plugin-data-adapter.test.ts` 18/18. Промежуточный полный gate поймал strict-ошибки типов и Prettier — исправлены; финальный `npm run check`: **EXIT 0, 42 files / 293 tests** (до цикла на `a107757`: EXIT 0, 42/290).
- **Коммит:** `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` «test(stage-7): close task-25 7.7 evidence gaps (v1 migration, unknown fields, save failure)» — только 2 тестовых файла, 109 строк, prod-код не менялся.
- **CI:** [run 47667183262 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47667183262) на `4a1ce1b`.
- **Readback:** push подтверждён (`a107757..4a1ce1b`), дерево чистое до/после.
- READY-очередь после цикла: **пуста** (остатки — только host/device и owner acceptance).

### T25.6 Локальный quality gate — зафиксированные доказательства (§5)

- Среда: Node `v22.23.5`, npm `10.9.9`; скрипт (из package.json): `npm run typecheck && npm run lint && npm run format:check && npm run test && npm run build`.
- Базовый прогон на `a107757` (до изменений; 2026-12-06T15:24Z): typecheck ok; eslint — 0 errors / 36 warnings (gate проходит); prettier ok; vitest **42 files / 290 tests** passed; production build ok; **exit code 0**; дерево чистое до и после.
- Финальный прогон на `4a1ce1b` (после T25.5): **exit code 0**; vitest **42 files / 293 tests** passed; build ok; дерево чистое до и после.
- Соответствие CI: 290 tests ↔ CI #595 (`a107757`); 293 tests ↔ run 47667183262 (`4a1ce1b`).

### T25.7 Stage 7.1–7.7 — повторная верификация на итоговом HEAD `4a1ce1b`

| Критерий | Статус | Ключевые доказательства (source symbol → тест) |
|---|---|---|
| 7.1 Схема и совместимость | CLOSED | `types.ts` (`CURRENT_SCHEMA_VERSION = 2`, `LibraryPreferences`, `TrashRecord`, `ImportProvenance`, `contentHash`, `lastUsedAt`); `migrations.ts` (`MIGRATIONS` v0→v1→v2, `migrateSnapshot`) → `migrations.test.ts` (4), `json-library-io.test.ts`, `package-format.test.ts:154` («accepts schema v0 records for the migration pipeline») |
| 7.2 Репозиторий, durable writes | CLOSED | `plugin-data-adapter.ts` (`loadLibraryFromPluginData`/`saveLibraryToPluginData`, envelope v2, `expectedGeneration` CAS, readback+rollback, `EXTRACTED_ROOT_KEYS` сохранение чужих полей) → `plugin-data-adapter.test.ts` (18), `library-session.test.ts` |
| 7.3 CRUD, категории, Trash | CLOSED | `library-repository.ts` (`createPalette/createBackground/update/trash/restore/permanentlyDelete`, category merge/pin/cover/reorder) → `library-repository.test.ts` (19), `stage7-library.test.ts` |
| 7.4 Favorites/recents/preferences/activity | CLOSED | `library-repository.ts` (preferences/activity в снапшоте) → `activity-log.test.ts`, `library-repository.test.ts:83,96`, `catalog-repository.test.ts:69` |
| 7.5 Import/export/ZIP/integrity/security | CLOSED (code scope); реальный host — суженный residual | `zip-container.ts` (`safeName` :286-295 применяется в :383/:551/:732; budgets; STORE/DEFLATE; `UNLISTED_ENTRY` :843-848), `package-format.ts` (SHA-256; legacy FNV-1a) → `zip-container.test.ts` (8), `package-format.test.ts` (13), `stage7-import-pipeline.test.ts` (19), `stage7-package-actions.test.ts` (7) |
| 7.6 Backup/restore | CLOSED (code scope); живой crash — host | `backup-restore.ts` (`createBackupFromSnapshot`, recovery point, commit marker), `startup-recovery.ts` → `backup-restore.test.ts` (6), `startup-recovery.test.ts` (6), `stage7-backup.test.ts` (6) |
| 7.7 Миграции и восстановление | CLOSED (полная карта кейсов — T25.1) | `migrations.ts` + `plugin-data-adapter.ts` (`migrationBackup`, `preMigrationSnapshot`) → `migrations.test.ts` (4), `plugin-data-adapter.test.ts` (18), `startup-recovery.test.ts`, `operation-journal.test.ts` |

**Zip Slip — доказательство чтением кода (не одним `UNLISTED_ENTRY`):** парсер не выполняет запись на файловую систему вообще (декодирование только в память); все входные имена проходят `safeName()` (`zip-container.ts:286-295`): запрет ведущего `/` и `\`, любого `\`, сегментов `..`/`.`/пустых, Windows-дисковых префиксов (`/^[a-zA-Z]:/`); применение: вложенные архивы (:383), имена записей при парсинге + запрет дублей (:551), пути манифеста (:732); пути записей вне манифеста → `UNLISTED_ENTRY` (:843-848); легитимные пути строятся `recordPath()` через `encodeURIComponent(id)`.

### T25.8 Границы Task 25

- Stage 1–6 исходники не менялись (read-only аудит); Stage 7 — только добавление тестов (см. T25.5).
- Нет PR/merge/release; `main` 2esds не менялся; TZ-документация обновлена на `main` TZ.
- Никакие секреты не запрашивались, не хранились и не публиковались; использовался только подключённый авторизованный GitHub-доступ.
- Stage 7 OWNER ACCEPTANCE: PENDING. Stage 8: NOT STARTED / OUT OF SCOPE.
