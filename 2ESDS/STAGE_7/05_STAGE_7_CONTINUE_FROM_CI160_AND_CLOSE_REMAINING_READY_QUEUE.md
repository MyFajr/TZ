# Stage 7 — Continue from CI #160 and close the remaining READY queue recursively

**Owner instruction:** Resume the existing Stage 7 implementation from the latest live branch state. Continue implementation, not just planning. After each meaningful result, immediately identify and execute the next useful, logical, feasible, already-authorized task. Do not wait for another owner message or a new task while such work remains.

## 1. Verified handoff

The owner supplied the latest cumulative report, context, implementation branch, CI run and documentation commit. Independently rechecked:

- Code repository: `MyFajr/2esds`
- Existing implementation branch: `feature/stage-7-persistence`
- Verified branch HEAD: `5417d5423458eb5f53eef42e7e371f8a18043bd0`
- CI #160: [47366417677](https://github.com/MyFajr/2esds/actions/runs/47366417677) — completed SUCCESS on that exact HEAD
- Cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](../EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md)
- Current context: [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md)
- Previous continuation: [04 — continue from CI #159](./04_STAGE_7_CONTINUE_FROM_CI159_AND_CLOSE_READY_QUEUE.md)
- Owner-supplied documentation checkpoint: TZ commit `445f2310f7f368457ef3eca19c4f8dcfdba899a4` (this SHA belongs to `MyFajr/TZ`, not the implementation repository)
- Canonical product specification: [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md), especially Part VII §§18–23, Part X §33, Part XI §37
- Repository rules: `MyFajr/2esds/AGENTS.md`, ADR-001 and ADR-002

The cumulative report currently records:
- Catalog projection from LibrarySession to catalog: VERIFIED by reported unit path.
- Post-mutation autosave: VERIFIED unit path (`afterMutation` → plugin data); re-audit every mutation path, durable completion/error behavior and reload persistence.
- Bulk trash OperationReport: VERIFIED unit + action handler; verify remaining bulk-operation semantics and partial failures.
- Plugin data load/save and migration v0→v1: prior verification reported.
- ZIP package import/export (§21): NOT STARTED.
- Full category merge/reorder UX: PARTIAL; category merge preview identified as READY.
- Stage 7.1–7.7 remain mixed PARTIAL/VERIFIED; Stage 7 is NOT COMPLETE and OWNER ACCEPTANCE is PENDING.
- Report records 161 PASS; CI #160 is SUCCESS. Do not infer more than the exact checks and evidence actually available.

The handoff SHA is a reference, not permission to reset. Re-read the live branch before each work session and preserve all commits made after this handoff. Never reset, force-push, discard, or rewrite existing work.

## 2. Mandatory recursive execution — no idle stop

This is authorization to continue the existing Stage 7 implementation on its existing feature branch. It is not a request for another plan-only response.

After every meaningful result (source audit, implementation, test, failure, fix, integration, dependency decision, CI result, or newly found blocker):

1. Update the cumulative requirements/evidence ledger and report.
2. Re-scan the original Stage 7 task, continuation tasks 02–04, this task, canonical §§18–23 and §33/§37, AGENTS.md, ADRs, code, tests, dependencies and current branch state.
3. Identify every useful, logically justified, feasible, already-authorized and unblocked task.
4. Execute the next READY task immediately. Do not ask the owner to send another task or repeat this instruction.
5. After each task, repeat the scan and continue recursively.
6. If one item is blocked by a genuine owner-only decision, missing access, safety boundary or unavailable physical device, record the precise blocker and continue all independent READY work.
7. Run focused regression tests after fixes and the full available quality gate after meaningful integration milestones.

Do not stop after one commit, a passing test suite, green CI, an updated report, a plan, or a list of next steps. A READY list is a queue to execute now, not a handoff to the owner. Continue until no useful, logical, feasible, already-authorized READY task remains. Do not invent artificial work, wait idly for another prompt, or claim background execution after the active run ends.

## 3. Execute the remaining READY queue

Re-audit the source first; the report's READY labels are leads, not substitutes for inspecting current code and canonical requirements. Prioritize as follows, then continue through all other independent READY items.

### 3.1 Complete secure ZIP package import/export — canonical §21

Implement the real package workflow, not merely JSON snapshot import/export.

- Keep Palette and Background records, categories, selections, validators and flows strictly separate.
- Use a versioned manifest separate from Palette/Background payloads.
- Support every canonical export/import scope: one object, selected objects, category, selected categories, full Palette section, full Background section and full library where specified.
- Implement preflight/dry-run, complete preview, explicit conflict choices, no silent overwrite, idempotent operation IDs, cancellation/progress/cleanup and per-object atomicity.
- Enforce canonical limits: 50 MiB per ZIP, 150 MiB total decompressed budget, 10,000 entries, maximum nested depth 3 including the original archive.
- Validate ZIP signatures and central directory; CRC32; SHA-256 against manifest; manifest/schema/required fields; allowed entry types; Central Directory/Local File Header consistency; offsets, sizes and overlapping records; actual compressed/decompressed lengths; duplicate/ambiguous paths; path traversal; absolute, drive and UNC paths; unsupported encryption and multivolume archives; symlinks and special files.
- Never extract arbitrary archive paths into the filesystem. Read into an isolated staging/virtual namespace. Never execute archive content.
- Compare candidate ZIP libraries for Obsidian Desktop and Android compatibility, maintenance/security, memory and streaming, cancellation, nested archives, ZIP64 support, and license. Keep the implementation behind an adapter; document the evidence-based choice. Do not assume JSZip is mandatory.
- Account for CPU/time and temporary memory budgets as well as bytes/entry count. Centralize policy. Do not invent universal device limits before measurements; fail safely when configured budgets are exceeded.
- Use per-object transaction semantics for ordinary import, with revision checks, staging, rollback and recovery. A failed object must not corrupt already committed independent objects. A corrupt central directory or untrustworthy manifest/global structure must block the whole package before writes.
- Preserve operation ID/idempotency and recovery behavior across retries/restarts. Add adversarial fixtures for malformed headers, zip slip, duplicate paths, CRC/hash mismatch, bombs, excessive depth, unsupported features, cancellation and partial failures.
- Export must verify the completed archive, manifest, entries and actual size before exposing success. Enforce 50 MiB and 10,000-entry limits. Do not implement automatic multivolume splitting. Never include `data.json`, Obsidian settings, notes, secrets or unrelated user data.

### 3.2 Category merge, reorder and remaining CRUD depth — canonical §§18–20

- Inspect the accepted Stage 6 contracts and current Stage 7 repository/UI before changing anything.
- Complete category merge preview and explicit confirmation, preserving stable IDs, ordering, object links, timestamps and type boundaries.
- Complete category reorder and move semantics, including empty/duplicate-name handling and conflict/error states required by the canonical spec.
- Keep operations scoped to one object type. Never merge Palette and Background categories or records.
- Verify preview is non-mutating; cancellation leaves data unchanged; commit is durable; failures are reported accurately and do not leave orphaned records or broken links.
- Complete remaining create/update/duplicate/move/trash/restore and bulk operation paths where canonical requirements are still unmet.
- Do not redesign or replace the accepted Stage 6 UI. Make only the minimum integration changes required by Stage 7 contracts.

### 3.3 Favorites and recents — canonical Stage 7.4

- Audit persistence, ordering, deduplication, stable references, deletion/trash/restore behavior and reload behavior.
- Ensure recents represent actual user activity, not demo or synthetic entries.
- Verify favorites and recents remain separated by Palette/Background type.
- Add tests for restart/reload, missing/deleted objects, repeated operations, sorting and storage failure.

### 3.4 Backup and restore — canonical §22 / Stage 7.6

- Backup only the 2ESDS library data. Never include the whole plugin `data.json`, Obsidian settings, notes, secrets or unrelated user data.
- Include explicit format versions, manifest and checksums; validate the backup before offering it as successful.
- Before restore, validate the entire package, all objects, schemas and resource budgets, then show an accurate plan of add/update/remove/replace/keep/skip.
- Full restore must use staging and atomic whole-library generation replacement. A failed or cancelled pre-commit restore leaves the previous active generation unchanged.
- Preserve the previous generation as a recovery point until the restored generation is verified. Do not expose partial restore state.
- Test crash/restart recovery, checksum/schema failure, cancellation, rollback and post-restore readback.

### 3.5 Migrations and data integrity — canonical §23 / Stage 7.7

- Audit all supported historical data versions and define explicit version markers.
- Implement sequential, idempotent migrations only for known versions.
- Create and verify a recovery copy before any migration that changes persisted data.
- Unknown newer versions must not be overwritten by older code.
- A failed migration must leave original data available and recoverable.
- Test valid, partial, malformed, interrupted and already-migrated fixtures; verify stable IDs, ordering, categories, references, favorites, recents and trash invariants.
- Keep migration logic separate from live-user-data operations. Use isolated fixtures and fake host APIs only.

### 3.6 Re-audit persistence adapter and catalog integration

Although the latest report upgrades these items, verify the real integration rather than relying only on unit-level claims:

- Every successful mutation is durably persisted immediately or through a bounded, serialized queue with explicit completion semantics.
- Prevent racing writes, stale snapshot overwrite, lost updates and success UI before durable save confirmation.
- Define and test save failure, revision conflict, retry/recovery, cancellation and app shutdown behavior.
- Keep a single Obsidian storage adapter boundary; no scattered `loadData/saveData` calls.
- Production catalog lists must be repository-backed, not silently demo-seeded. Verify reload/reopen, empty/loading/error/conflict/cancel/success states and no divergence when persistence fails.
- Keep the Stage 6 accepted UI/contracts intact.

### 3.7 Remaining requirements in all Stage 7.1–7.7

Do not assume the sections above are exhaustive. Build and maintain a requirement → code → test → evidence matrix for every applicable canonical requirement. Implement every additional READY item already authorized. Mark NOT APPLICABLE only with a precise justification; mark BLOCKED only with a genuine, evidence-backed blocker.

## 4. Invariants and restrictions

All previous Stage 7 tasks, owner instructions and canonical specifications remain binding:

- Keep Palette and Background separate across schemas, validators, repositories, categories, UI, storage, import/export and backup/restore.
- Do not change the approved 30 Semantic IDs, their definitions or five groups.
- No Light/Dark variants; no table cell/row/column backgrounds; do not implement 32 decorative Callouts; do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless explicitly accepted by the owner. Do not implement a production parser, new note syntax or CM6 semantic decorations before acceptance.
- Preserve accepted Stage 6 UI and contracts.
- Do not inspect, edit, migrate, reset, overwrite or restore live user data, real `data.json`, vault, notes, plugin folder or Obsidian settings. Only code-level adapters and isolated test fixtures are authorized.
- No PR, merge, release, default-branch source changes or Stage 8 work.
- No Node.js, Electron or `fs` dependencies in Android runtime code; preserve `isDesktopOnly: false`.
- Do not weaken strict typing, lint, validation, security or tests. Do not fabricate tests or claim unrun checks as PASS.
- Follow `AGENTS.md` and existing architecture boundaries. Keep core pure; wire platform/infrastructure implementations through the app composition root.
- Do not expand scope to unrelated features or rewrite working subsystems without evidence.

## 5. Cumulative evidence and GitHub reporting

Maintain the cumulative report at `2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md`. Preserve earlier evidence; do not replace history with a short summary.

At each meaningful milestone:
- record exact branch, HEAD, commit(s), changed paths, commands actually run, test counts/results and CI run tied to exact HEAD;
- maintain the Stage 7.1–7.7 requirement → code → test → evidence matrix with precise statuses: NOT STARTED, PARTIAL, VERIFIED (with evidence), BLOCKED (exact reason), or NOT APPLICABLE (with justification);
- report ZIP adapter selection and compatibility/security evidence, import/export test matrix and actual size/limit behavior;
- report persistence durability, catalog UI binding, category operations, favorites/recents, backup/restore, migration and data-integrity evidence separately;
- distinguish unit tests, integration tests, host runtime checks and performance measurements. Do not infer Desktop/Android runtime, accessibility or performance PASS from CI;
- update `2ESDS/CURRENT_CONTEXT.md` append-only and `2ESDS/CONTEXT_CHANGELOG.md`;
- fetch all three updated documentation files back from GitHub and verify exact contents/blob SHAs before claiming publication.

The Grok response in chat must contain **GitHub links only**: cumulative report, updated CURRENT_CONTEXT, implementation branch, relevant CI run(s), and this task link if useful. No prose summary, code details, logs, test details or report contents in Grok chat. Put all details and evidence in the GitHub report.

## 6. Completion and stop conditions

Stage 7 is not complete until all canonical 7.1–7.7 requirements are implemented and verified, or every remaining requirement has an evidence-backed owner-only/access/device blocker or explicit deferral; all available quality gates are green on the exact final HEAD; and no known unresolved data-integrity/security blocker remains.

Owner acceptance remains PENDING until the owner explicitly reviews and accepts the final evidence. A green CI does not equal Stage 7 acceptance. Stage 8 remains outside this task.

**Start now:** verify the live branch and CI handoff, inspect source/tests against the canonical requirements, execute the next READY item, and continue the recursive cycle. Do not wait for another owner prompt while useful, logical, feasible, already-authorized work remains.
