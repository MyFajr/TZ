# Stage 7 — implementation, recursive execution and GitHub-only handoff

**Status:** OWNER AUTHORIZED — implementation may begin.  
**Owner decision:** On 2026-12-04 the owner explicitly accepted Stage 6 and authorized Stage 7. This supersedes the earlier overall Stage 6 acceptance-pending status. It does **not** convert missing host QA into PASS: Desktop/Android runtime and host accessibility remain NOT VERIFIED; performance remains NOT MEASURED. Preserve these as known residuals for the separate Stage 8 final QA.  
**Code baseline:** `MyFajr/2esds`, branch `feature/stage-6-7-integration-qa`, HEAD `48550143d09699f2059ad5811e64d21862952cc6`. CI run #154 was SUCCESS on that exact SHA; the recorded suite had 145 tests. Recheck live branch/CI before work; if the branch has moved, inspect the delta and use the actual verified HEAD.  
**Canonical product specification:** [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md), especially Part VII (sections 18–23), Part X §33, and Part XI §37.  
**Source governance:** [AGENTS.md](https://github.com/MyFajr/2esds/blob/feature/stage-6-7-integration-qa/AGENTS.md), [ADR-001](https://github.com/MyFajr/2esds/blob/feature/stage-6-7-integration-qa/docs/architecture/decisions/001-modular-monolith-and-toolchain.md), [ADR-002](https://github.com/MyFajr/2esds/blob/feature/stage-6-7-integration-qa/docs/architecture/decisions/002-semantic-markup-format.md).

---

## 1. Mission and authorization

Implement Stage 7 — the persistent data library and safe exchange layer for 2ESDS — in the existing Obsidian plugin. Work through all seven specified sub-stages (7.1–7.7), in dependency order where required, while continuing independent READY work in parallel when safe.

The owner authorizes:
- source-code and test changes required for Stage 7;
- creation/use of an isolated Stage 7 feature branch based on the verified Stage 6 implementation;
- Stage 7 technical documentation, schemas, tests, and evidence reports;
- implementation of the complete Stage 7 scope described below and in the canonical specification.

This is **not** authorization to merge, release, publish a production build, alter the default branch, open a PR, or change live user data/settings. Do not create a PR or merge unless separately requested.

## 2. Mandatory source-first intake

Before editing:
1. Read the full canonical Stage 7 specification, not only this task summary.
2. Read current `AGENTS.md`, ADR-001 and ADR-002, package scripts, existing source architecture, current Palette/Background types and validators, current repository/storage ports, Stage 6 UI/application contracts, tests, and the latest evidence ledger.
3. Inspect the exact verified Stage 6 branch/HEAD and CI status. Do not assume a prior SHA is still current.
4. Inventory what is already implemented, what is scaffold-only, what is missing, and what is unsafe. Do not duplicate existing code or replace working architecture.
5. Record a traceable Stage 7 requirements matrix mapping each specification requirement to source modules, implementation tasks, tests, and evidence.

If the repository's current state contradicts a specification or accepted decision, do not silently reinterpret it. Record the discrepancy, identify affected work, continue independent tasks, and request owner input only for the blocked decision.

## 3. Work branch and code safety

- Create an isolated branch such as `feature/stage-7-data-storage-exchange` from the exact verified Stage 6 HEAD. Never work directly on `main`.
- Preserve all accepted Stage 6 code and contracts unless a concrete Stage 7 integration defect requires a minimal, documented compatibility change.
- Follow modular-monolith boundaries in AGENTS.md and ADR-001: pure domain/core code has no Obsidian, DOM, UI, or storage imports; platform and infrastructure adapters are wired through the application composition root; UI never writes directly to storage.
- Use strict TypeScript and existing toolchain. No `any`, ts-ignore, expect-error, weakened lint/TS rules, Node/Electron/fs dependencies in Android runtime code, or invented test results.
- All persistent access must go through one repository/storage abstraction. Do not scatter `Plugin.loadData`/`Plugin.saveData` calls through features or UI.
- Do not directly edit, delete, reset, overwrite, or migrate a real user's existing `data.json`, vault, notes, or Obsidian settings. Do not run migration or restore against a live user profile. Implement and test using isolated fixtures and test adapters. If the official Obsidian plugin storage API is the correct backing store, it may be used only behind the single adapter, with preservation of unrelated/unknown existing fields and explicit recovery guarantees. No destructive live-data operation is authorized.
- Do not change Palette/Background into one entity or share their payload validators. Every record, operation, import path, export entry, and category must retain an explicit type boundary.
- Never silently overwrite conflicting data. Preserve stable IDs and unknown optional fields where supported.
- No PR, merge, release, default-branch write, or Stage 8 execution.

## 4. Immutable project constraints

These constraints apply throughout Stage 7:
- Do not change the approved 30 Semantic IDs, their definitions, or their five groups.
- Keep Palette and Background separate.
- Do not introduce Light/Dark variants.
- Do not define table cell, row, or column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED: do not create a production parser, new note syntax, or CM6 semantic decorations until ADR-002 is accepted by the owner.
- Do not invent, rename, or repurpose approved semantic/action identifiers. Reuse the current contracts and IDs.
- Do not add unrelated product features or refactor unrelated files.

## 5. Stage 7 sub-stages and required outcomes

### 7.1 — Final schema and compatibility

- Reconcile the conceptual records in specification §18 with actual Palette/Background schemas, validators, ADR-001, current code and storage capabilities.
- Define and document the physical storage schema, version markers, record boundaries, stable IDs, timestamps, content hashes, category links, preferences, trash, activity events, import provenance, operation records, and backup manifest metadata.
- Keep library metadata separate from Palette/Background payloads unless an existing accepted contract explicitly requires otherwise.
- Preserve unknown optional fields during read-modify-write when the adapter supports it. Unknown required capabilities must be reported as unsupported, never guessed.
- Define defaults, nullability, date rules, indexing/order strategy, compatibility rules, and validation/error behavior.
- Produce a versioned schema document and a migration plan before enabling persistent writes. Record any unresolved owner-level decisions rather than inventing answers.

**Exit evidence:** schema document, compatibility matrix, decision log, and tests for schema validation/defaults/unknown fields.

### 7.2 — Repository/storage

- Implement one repository/storage adapter consistent with ADR-001 and current application ports.
- Support safe reads/writes, sequential mutation or equivalent concurrency control, revision/version checks, and conflict detection.
- Avoid rewriting the entire library for a single-record change unless the actual backend requires it and evidence justifies the design.
- Expose typed operation outcomes/errors; UI must only update after storage confirms success.
- Support clean reload after Obsidian restart and recovery from interrupted/incomplete operations.
- Keep core/domain pure. Provide isolated in-memory/fault-injection adapters for tests and an Obsidian platform adapter for production.
- Verify lifecycle/unload behavior and avoid leaked async work, listeners, timers, or subscriptions.

**Exit evidence:** repository contract tests, adapter tests, concurrency/revision tests, interrupted-write/recovery tests, and integration tests through the application composition root.

### 7.3 — CRUD and categories

Implement the specification's complete safe CRUD for separate Palette, Background, and Category records:
- create from scratch and duplicate/copy with a new stable ID;
- read/list/detail/search through repository ports;
- update supported metadata and only validator-approved payload fields;
- safe delete/trash flow and explicit permanent-delete confirmation;
- create, rename, reorder, update supported metadata, move items, merge categories after preview, and delete categories with an explicit disposition for contained items;
- bulk move only within the same type (Palette-to-Palette, Background-to-Background);
- preserve stable IDs, category links, order, counts, and timestamps transactionally;
- handle category cover references safely when items are moved/deleted.

Do not infer that same-name records are duplicates. Do not delete child objects implicitly. A failed operation must leave the previous valid state intact.

**Exit evidence:** CRUD/category unit and integration tests, identity/link invariants, bulk partial-failure tests, and UI-to-repository integration evidence.

### 7.4 — Favorites and recents

- Persist favorite state independently for Palette and Background.
- Persist recent open/use/apply events with truthful event type and timestamps.
- Distinguish opening from applying/using; do not fabricate last-used dates.
- Preserve data across plugin reload/restart.
- Ensure history is an event log and does not become a duplicate copy of every full payload.
- Clearing history must not delete active library records or silently empty Trash.

**Exit evidence:** persistence/reload tests, ordering/date tests, type-separation tests, and history/trash isolation tests.

### 7.5 — Import/export

Implement complete safe import/export per specification §21:
- Separate single Palette, single Background, typed sets, typed categories, selected items, and full library package/backup flows.
- ZIP manifest is a separate versioned metadata entity, never a Palette or Background payload. Route each payload only to its matching validator.
- Include stable IDs, type, schemaVersion, relative path, byte size, SHA-256, package identity/version, and import provenance as specified.
- Import must have preflight/dry-run preview before writes; show new, updated, unchanged, duplicate, conflict, invalid, unsupported, suspicious, and skipped entries.
- Conflict resolution is P0: skip, import as new ID, update after comparison, or replace only after explicit confirmation; support batch defaults with per-item exceptions. Same ID + same content hash defaults to unchanged/skip. Never overwrite silently.
- Use the exact ZIP limits: **50 MiB per ZIP**, **150 MiB total decompressed budget**, **10,000 entries**, **maximum nested depth 3 including the original ZIP**. There is no separate per-Palette/Background payload size limit.
- Enforce ZIP path traversal protection, central-directory/local-header consistency, CRC32, manifest validation, SHA-256, allowed file types, unsupported encryption/multivolume handling, safe nested archive budgets, bounded CPU/memory/time through centralized policy, cancellation, progress, and cleanup. Do not extract arbitrary archive paths into the user's filesystem.
- Use best-effort import with atomicity per object: one failed object rolls back only itself; independent valid objects may continue. Persist operation journal and per-object outcomes; retry by operation ID must be idempotent.
- Corrupt/unsupported individual entries should be reported and skipped where the manifest/central directory remains trustworthy. If the manifest or archive structure is too damaged to determine package contents safely, reject the whole package before any write.
- Export must validate the completed archive and actual size before exposing it; incomplete archives must never be reported as successful. Do not implement automatic multi-volume ZIP splitting.
- Compare ZIP libraries for Obsidian Desktop/Android compatibility, memory, streaming, cancellation, nested archives, CRC/hash, ZIP64 support, security maintenance, and license. Do not select a library merely because it is familiar.

**Exit evidence:** archive security test matrix, import dry-run/conflict tests, partial-failure/idempotency/cancel tests, export verification and size-limit tests, and a readable operation report with per-object outcomes.

### 7.6 — Backup/restore

- Implement library-only backup containing typed Palette/Background records, categories, library preferences and Trash; history inclusion may be an explicit option.
- Do not back up the entire `data.json`, Obsidian settings, notes, secrets, or unrelated user data.
- Include versioned manifest, hashes, sizes, schema markers and validated structure.
- Restore must first validate the entire backup and show a plan of additions, updates, replacements, preserved and skipped records.
- Full restore uses isolated staging plus atomic generation switch (or a proven equivalent). The active library must remain unchanged if staging/validation/commit fails.
- Keep the previous generation as a recovery point until the restored generation is verified readable and hashes match.
- Cancellation before commit must leave active data unchanged. During commit, cancellation must not leave a partial library.
- Never show success before the final verification is complete.

**Exit evidence:** backup/restore round-trip, corruption, compatibility, crash-at-each-boundary, atomicity, recovery-point and rollback tests.

### 7.7 — Migrations and data tests

- Every persisted format has an explicit version marker.
- Migrate sequentially from known version to known version; do not skip unknown versions.
- Migration must be idempotent or detect an already-completed migration.
- Before any live-data migration, require a verified backup and a reviewed migration plan; do not run it against a real user profile during this task.
- Unknown newer data versions must never be overwritten by older code.
- A failed migration must leave the original data accessible.
- Test old versions, malformed/corrupt data, partial writes, missing/unknown fields, duplicate IDs, broken category links, hash mismatches, concurrency conflicts, interrupted imports/restores, and compatibility with the Stage 6 UI/application contracts.
- Add regression tests for all invariants and all previously working Stage 6 flows.

**Exit evidence:** migration matrix, fixture set, idempotency/rollback tests, data-integrity invariant suite, and full CI.

## 6. Architecture and data integrity invariants

At all times enforce:
1. Palette and Background are separate types and separate validator routes.
2. Category type matches every contained object; cross-type moves/merges are impossible.
3. Stable IDs are never regenerated during ordinary updates or migrations.
4. Duplicate/copy creates a new ID.
5. Same-name alone is not a duplicate.
6. No silent overwrite; conflicts require explicit resolution.
7. Dates reflect actual events; unknown dates stay unknown.
8. Failed writes never produce success UI or corrupt prior valid state.
9. UI never accesses low-level storage directly.
10. Repository operations are typed, cancellable where applicable, revision-aware, and testable.
11. Import/restore never execute archive content or write arbitrary archive paths.
12. Backups contain only 2ESDS library data, not unrelated user data.
13. Unknown newer formats are not downgraded or overwritten.
14. No Stage 7 operation may activate Stage 8 or bypass owner acceptance.

Create an automated invariant suite where possible and map every invariant to tests.

## 7. Recursive execution protocol — mandatory

This is a recursive work instruction, not a request to stop after producing a plan.

After **every meaningful result** (audit, implementation, test, defect, documentation decision, CI result, integration result):
1. Update the requirements/evidence ledger with exact status and evidence.
2. Re-scan all Stage 7 requirements, dependencies, open defects, failed tests, and independent workstreams.
3. Build a READY queue containing only tasks that are useful, logically justified, feasible with available access, and already authorized by this task.
4. Immediately execute every READY task; do not wait for the owner to send another task or repeat the instruction.
5. After each completion, re-run the scan and continue recursively.
6. If one task is blocked, record the exact blocker and continue all independent READY tasks.
7. Fix reproducible in-scope defects, add regression coverage, run the relevant tests, then run the full available quality gate.
8. Do not create artificial waves, filler tasks, speculative refactors, or repeat unchanged audits just to appear active.

**Stop only when**:
- no useful, logical, feasible, already-authorized READY work remains; or
- remaining work requires owner-only live-device testing, unavailable credentials/access, an unresolved owner decision, or permission outside this task.

If owner evidence or a new result is provided during the active run, ingest it immediately and resume the same recursive loop. Do not wait for a new task. This does not imply background monitoring or continued execution after the current Grok run ends; if new evidence arrives later, process it immediately when the next active request provides it.

## 8. Stage boundaries and acceptance

- Stage 7 must remain isolated from Stage 8. Do not begin final product release/Stage 8.
- Stage 6 is owner-accepted by the explicit owner decision dated 2026-12-04. Its known host QA gaps remain factually NOT VERIFIED / NOT MEASURED and must be carried into the Stage 8 checklist; do not silently close or relabel them.
- Stage 7 sub-stage completion is evidence-based. Do not mark a sub-stage complete because a document exists or CI is green alone.
- Stage 7 final completion requires: all 7.1–7.7 requirements mapped and implemented or explicitly documented as blocked/deferred; all automated checks run; CI green on exact final Stage 7 HEAD; no known data-integrity/security blocker; migration/import/restore recovery evidence; a complete evidence ledger; and a final report with residual risks.
- Stage 7 is not owner-accepted until the owner reviews the final report and explicitly accepts it.
- Do not claim real Obsidian Desktop/Android runtime, screen-reader, or performance PASS unless directly tested in those environments. Mark unavailable checks NOT VERIFIED / NOT MEASURED and preserve them for Stage 8.

## 9. Evidence and GitHub publication requirements

Maintain a live evidence ledger with:
- requirement/sub-stage ID;
- exact source/spec reference;
- status (READY / IN PROGRESS / PASS / FAIL / BLOCKED / NOT VERIFIED / NOT MEASURED);
- implementation commit SHA and build SHA;
- exact test/command and actual result;
- environment and versions;
- reproducible steps and expected/actual behavior;
- links to CI runs, logs, test artifacts, screenshots where available;
- limitations, owner-only dependencies, and residual risks.

At completion, publish to `MyFajr/TZ` on `main`:
1. `2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md` — full detailed report, requirements matrix, commits, CI, test results, evidence, remaining blockers and next owner actions.
2. Update `2ESDS/CURRENT_CONTEXT.md` with an append-only dated Stage 7 status entry and exact task/report/code SHAs.
3. Update `2ESDS/CONTEXT_CHANGELOG.md` with the publication.
4. Read all three files back from GitHub and verify the exact contents and blob SHAs. Do not claim publication/readback until verified.

**Grok chat response contract:** respond with GitHub links only — task/report/context (and code branch/CI links if useful). Do not paste report details, implementation summaries, logs, or task text into chat. Put all details in the GitHub report. If the run stops early, still publish a truthful interim/final report and state blockers there; never claim unfinished work as complete.

## 10. Definition of success

Stage 7 delivers a reliable, type-safe, recoverable, versioned persistent library and safe data exchange system, integrated with the accepted Stage 6 UI without changing its approved semantics or design boundaries. Every operation must preserve data integrity, report its true outcome, and remain testable on Android and Desktop-compatible architecture.

**Begin now:** perform the source-first intake, verify the baseline, create the isolated Stage 7 branch, then execute the READY queue recursively through all feasible authorized Stage 7 work.
