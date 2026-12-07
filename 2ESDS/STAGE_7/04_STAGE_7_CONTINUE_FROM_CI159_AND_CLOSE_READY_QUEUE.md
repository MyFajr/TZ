# Stage 7 — Continue from CI #159 and execute the remaining READY queue recursively

**Owner instruction:** Continue the existing Stage 7 work from the latest verified commit. Do not restart, do not produce another plan-only response, and do not wait for another owner message while useful, logical, feasible, already-authorized work remains.

## 1. Verified handoff

Recheck live GitHub state before editing:

- Repository: `MyFajr/2esds`
- Existing branch: `feature/stage-7-persistence`
- Handoff HEAD: `c8843297503508dc5cec5fd671967c55091e22b4`
- CI #159: [47365271696](https://github.com/MyFajr/2esds/actions/runs/47365271696) — SUCCESS on the exact HEAD
- Cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](../EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md)
- Previous mandatory continuation instructions: [02](./02_STAGE_7_CONTINUATION_RECURSIVE_GAP_CLOSURE.md), [03](./03_STAGE_7_CONTINUOUS_EXECUTION_NO_IDLE_STOP.md)
- Canonical specification: [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md), especially §§18–23 and Stage 7.1–7.7.
- Repository rules: `MyFajr/2esds/AGENTS.md`, ADR-001 and ADR-002.

The latest cumulative report records 159 PASS and CI #159 SUCCESS. Current report status:
- Plugin data load/save adapter: VERIFIED by unit tests and wired to onload/onunload.
- Migration v0→v1: VERIFIED by unit tests.
- Catalog bridge: VERIFIED by unit tests.
- Focused trash/duplicate: VERIFIED code.
- Live catalog UI: PARTIAL; demo seed still supplies UI lists.
- ZIP package §21: NOT STARTED.
- Post-mutation autosave: PARTIAL; save currently occurs on unload only.
- Bulk trash OperationReport integration: READY / incomplete.
- Stage 7 and owner acceptance: NOT COMPLETE / PENDING.

The handoff SHA is a reference only. Preserve later commits if the live branch has advanced. Never reset, force-push, discard, or rewrite existing work.

## 2. Mandatory recursive execution — no idle stop

This is authorization to continue implementation, not merely to describe next steps.

After every meaningful result (source audit, implementation, test, failure, fix, integration, dependency decision, CI result, or newly found blocker):

1. Update the cumulative requirements/evidence ledger and report.
2. Re-scan all original Stage 7 requirements, tasks 01–03, this task, canonical §§18–23, Stage 7.1–7.7, AGENTS.md, ADRs, code, tests and dependencies.
3. Identify all useful, logically justified, feasible tasks already authorized and unblocked.
4. Execute the next READY task immediately. Do not ask the owner to send another task or repeat this instruction.
5. After each task, repeat the scan and continue recursively.
6. If one item is blocked, record the exact blocker and continue all independent READY work.
7. Run focused regression tests after fixes and the full available quality gate after meaningful integration milestones.

Do not stop after one commit, a passing test suite, green CI, an updated report, a plan, or a list of next steps. A READY list is a queue to execute now, not a handoff to the owner. Continue until no useful, logical, feasible, already-authorized READY task remains. Stop only for a genuine owner-only, access, safety, or physical-device boundary. Do not invent artificial work or claim background execution after the active run ends.

## 3. Execute the latest READY items in priority order

### 3.1 Persist every successful mutation (not only on unload)
- Trace every repository mutation path and ensure a successful user-visible mutation is durably saved immediately or through a documented, bounded, serialized persistence queue.
- Avoid racing saves, stale snapshot overwrite, lost updates, or reporting success before durable persistence confirms success.
- Define behavior for save failure, revision conflict, cancellation and app shutdown.
- Keep the single Obsidian storage adapter boundary; do not scatter `loadData/saveData` calls.
- Add tests for create/update/duplicate/trash/restore/favorite/category changes, concurrent mutations, failed writes, retry/recovery and reload persistence.
- Test only with isolated fake host APIs and fixtures. Never touch the owner's live vault, real `data.json`, notes, plugin folder or Obsidian settings.

### 3.2 Bind the accepted catalog UI to repository data
- Remove demo-seed-only data from production catalog lists.
- Load actual Palette, Background and Category records through the existing bridge/repository, maintaining strict type separation.
- Connect relevant create/update/duplicate/move/trash/restore/favorite/search/sort/category operations to confirmed repository outcomes.
- Preserve the accepted Stage 6 UI and contracts; make minimal integration changes only.
- Verify loading, empty, error, conflict, cancellation, refresh/reopen and success states.
- Ensure UI state does not claim success or diverge from persisted state when a mutation fails.
- Add integration tests proving the catalog reads persisted records after reload and does not silently fall back to demo content in production.

### 3.3 Complete ZIP package import/export (§21)
- Implement the canonical package workflows, not only JSON snapshot import/export.
- Keep Palette and Background records, categories, selections and flows separate.
- Include a versioned manifest separate from Palette/Background payloads.
- Support one object, selected objects, category, selected categories, full Palette section, full Background section and full library where canonical requirements specify.
- Implement preflight/dry-run, complete preview, explicit conflict choices, no silent overwrite, idempotent operation IDs, cancellation/progress/cleanup and per-object atomicity.
- Enforce exact limits: 50 MiB per ZIP, 150 MiB total decompressed budget, 10,000 entries, maximum nested depth 3 including the original archive.
- Validate path traversal, absolute/drive/UNC paths, duplicate/ambiguous paths, entry types, CRC32, SHA-256, manifest, central/local header consistency, resource budgets and unsupported encryption/multivolume archives.
- Compare ZIP libraries for Obsidian Desktop + Android compatibility, security maintenance, memory/streaming, cancellation, nested archives, ZIP64 and license. Put the implementation behind an adapter and record the evidence-based selection.
- Never extract arbitrary archive paths into the filesystem. Do not include `data.json`, settings, notes, secrets or unrelated user data.
- Verify the completed archive and actual size before exposing export success. Do not implement automatic multivolume splitting.

### 3.4 Complete bulk trash and operation reporting
- Integrate bulk trash/move with the existing OperationReport contract.
- Keep operations scoped to one object type per operation; never mix Palette and Background.
- Report each item's success/failure/skip/conflict accurately.
- Preserve stable IDs, ordering, category links and timestamps.
- Prove partial-failure behavior and ensure a failed item does not corrupt successful independent items.

### 3.5 Re-audit all remaining Stage 7 requirements
Do not assume the list above is exhaustive. Re-check:
- 7.1 schema/compatibility and unknown optional-field preservation;
- 7.2 repository/storage, revisions, serialization and recovery;
- 7.3 CRUD, categories, ordering, trash, bulk actions;
- 7.4 persistent favorites and truthful recents;
- 7.5 package import/export and security;
- 7.6 library-only backup/restore with staging and rollback;
- 7.7 migrations, fixtures, idempotency and data integrity.

Implement every additional READY item that is already authorized. If backup/restore or migration work is blocked by a real dependency, document the precise reason and continue independent work.

## 4. Invariants and restrictions

All previous Stage 7 tasks and canonical specifications remain binding:

- Keep Palette and Background separate across schemas, validators, repositories, categories, UI, storage and exchange.
- Do not change the approved 30 Semantic IDs, their definitions or five groups.
- No Light/Dark variants; no table cell/row/column backgrounds; do not implement 32 decorative Callouts; do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless explicitly accepted by the owner. Do not implement a production parser, new note syntax or CM6 semantic decorations before acceptance.
- Preserve accepted Stage 6 UI and contracts.
- Do not inspect, edit, migrate, reset, overwrite or restore live user data, real `data.json`, vault, notes or Obsidian settings. Only code-level adapters and isolated test fixtures are authorized.
- No PR, merge, release, default-branch source changes or Stage 8 work.
- No Node/Electron/`fs` dependencies in Android runtime code.
- Do not weaken strict typing, lint, validation, security or tests. Do not fabricate tests or claim unrun checks as PASS.

## 5. Cumulative evidence and GitHub reporting

Maintain a requirement → code → test → evidence matrix for every Stage 7 requirement. Use precise statuses: NOT STARTED, PARTIAL, VERIFIED (with evidence), BLOCKED (exact reason), or NOT APPLICABLE (with justification).

At each meaningful milestone:
- update `2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md` cumulatively; preserve earlier evidence;
- record exact branch, HEAD, commits, changed paths, commands, test counts/results and CI run tied to exact HEAD;
- record storage durability, UI integration, import/export security, backup/restore, migration and data-integrity evidence separately;
- update `2ESDS/CURRENT_CONTEXT.md` append-only and `2ESDS/CONTEXT_CHANGELOG.md`;
- fetch all three files back from GitHub and verify exact contents/blob SHAs before claiming publication.

Do not label Desktop/Android host runtime, accessibility or performance checks PASS without actual evidence. Keep owner-device QA as a clearly marked residual if it cannot be performed by you.

## 6. Grok chat response contract

Your reply to the owner in Grok chat must contain **GitHub links only**: cumulative report, updated CURRENT_CONTEXT, implementation branch, relevant CI run, and this task link if useful. No prose summary, code details, logs, test details or report contents in chat. All detailed work and evidence belong in the GitHub report.

## 7. Completion

Stage 7 is not complete until all canonical 7.1–7.7 requirements are implemented and verified, or every remaining requirement has an evidence-backed blocker/deferment; available tests and CI are green on the exact final HEAD; and no known unresolved data-integrity/security blocker remains. Owner acceptance remains PENDING until the owner explicitly reviews and accepts the final evidence.

**Start now:** verify the live handoff, inspect source and tests, then execute the READY queue recursively. Do not stop at an interim report or wait for another owner message while READY work remains.