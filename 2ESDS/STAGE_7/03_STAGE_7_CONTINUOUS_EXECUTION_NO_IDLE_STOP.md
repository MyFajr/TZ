# Stage 7 — Continuous recursive execution; do not stop at an interim checkpoint

**Owner instruction:** Continue the existing Stage 7 implementation immediately. A report, successful CI run, passing unit tests, or one small commit is an intermediate checkpoint—not a reason to stop while authorized READY work remains.

## 1. Verified handoff (recheck live before editing)

- Code repository: `MyFajr/2esds`
- Existing branch: `feature/stage-7-persistence`
- Verified HEAD at this handoff: `2a66670af6a2d7c2340065db25da49e4653b9fb0`
- CI #157: `47363619924`, SUCCESS on that exact HEAD
- Report records: `npm run check`, 154 PASS
- Cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](../EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md)
- Previous continuation: [02_STAGE_7_CONTINUATION_RECURSIVE_GAP_CLOSURE.md](./02_STAGE_7_CONTINUATION_RECURSIVE_GAP_CLOSURE.md)
- Canonical requirements: [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md), especially Part VII §§18–23, Part X §33 and Stage 7 acceptance criteria.
- Repository rules: `MyFajr/2esds/AGENTS.md`, ADR-001 and ADR-002.

The report explicitly says Stage 7 is incomplete. It records the following open work: production Obsidian data adapter NOT STARTED; catalog still demo-seeded and not repository-bound; full ZIP packages NOT STARTED; migrations NOT STARTED. Other Stage 7 capabilities are partial or only unit/in-process verified. Owner acceptance remains PENDING.

Re-fetch the branch, report, CI and context before editing. Treat the HEAD above as a handoff reference, not permission to reset, force-push, or discard later commits. Preserve all valid work.

## 2. Non-negotiable recursive execution protocol

This is an active execution task, not a request for another plan.

After **every meaningful result** (audit, implementation, test, failure, fix, integration, dependency decision, CI result, or newly discovered blocker), do all of the following immediately:

1. Record the result in the cumulative evidence ledger and report.
2. Re-scan the complete original Stage 7 task, this continuation, canonical spec §§18–23, Stage 7.1–7.7, AGENTS.md, ADRs, code, tests, and dependency graph.
3. Identify every useful, logically justified, feasible task that is already authorized and unblocked.
4. Execute the next READY task immediately. Do not ask the owner to send another task, approve an already-authorized step, or repeat this instruction.
5. After that task, repeat the scan and continue the queue. Parallelize only independent work where safe; serialize shared-state edits and commits.
6. If one item is blocked, document the exact blocker and continue all independent READY work.
7. Run focused tests after each fix and the full available quality gate after meaningful integration milestones.

**Do not stop** merely because:
- one commit or sub-stage is complete;
- CI is green;
- tests pass;
- the report or context has been updated;
- you have listed a “Next READY” queue;
- a convenient stopping point or response token boundary is reached.

A “Next READY” list means execute it now, not hand it back to the owner. Keep working recursively until the READY queue is genuinely empty. Stop only when no useful, logical, feasible, already-authorized task remains, or a real owner-only/access/safety/physical-device boundary prevents further progress. Do not invent work or artificial waves. Do not claim background execution after the active run ends.

## 3. Execute the concrete READY items from the latest report first

Re-audit each item against source before implementation; the list is a priority, not an exhaustive limit.

### A. Production Obsidian storage adapter
- Implement the real adapter under the existing platform/infrastructure boundary and behind the repository port.
- Use the supported Obsidian plugin storage API; keep `loadData/saveData` access centralized in one adapter.
- Wire the adapter in the composition root; ensure startup loads the library and confirmed mutations persist.
- Preserve unrelated and unknown fields in the plugin data envelope.
- Provide revision/conflict handling, safe serialization, recovery behavior and typed errors appropriate to the actual Obsidian API.
- Do not use Node/Electron/`fs` dependencies in Android runtime code.
- Test with isolated fixtures, fake Obfuscated/Obsidian host APIs and fault injection. Never access or modify the owner's live vault, live plugin folder, real `data.json`, notes or Obsidian settings.

### B. Repository-backed catalog integration
- Replace demo-seed-only behavior with repository-backed loading for the accepted Stage 6 catalog.
- Connect create/update/duplicate/trash/restore/favorite/category actions to repository outcomes where specified.
- UI must not display success or mutate durable state before the adapter confirms success.
- Verify loading, empty, error, conflict, cancellation and success states.
- Preserve accepted Stage 6 UI and contracts; make only minimal, documented changes.

### C. Complete Stage 7 operations
- Audit and close remaining Palette, Background and Category CRUD independently.
- Complete category ordering, move, merge preview/disposition, delete-with-explicit-child-disposition and safe cover/reference handling.
- Complete same-type bulk move/trash with per-item results and partial-failure semantics.
- Persist favorites and recent activity across reload; keep Palette and Background independent.
- Ensure history stores events, not duplicate full payloads; clearing history must not delete library records or Trash.

### D. Full import/export package support
- Implement the canonical ZIP package workflows, not only JSON snapshots.
- Keep Palette, Background, their categories, typed selections and full-library packages separate.
- Add a versioned manifest, preflight/dry-run, complete preview, explicit conflict decisions, no silent overwrite, idempotency, cancellation/progress, cleanup and per-object atomicity.
- Enforce canonical limits: 50 MiB per ZIP, 150 MiB total decompressed data, 10,000 entries, maximum nested depth 3 including the original archive.
- Validate paths against traversal, entry types, CRC32, SHA-256, manifest, central/local header consistency, resource budgets and unsupported encryption/multivolume archives.
- Compare ZIP libraries for Obsidian Desktop and Android compatibility, security maintenance, memory/streaming, cancellation, nested archives, ZIP64 and license; document evidence-based choice behind an adapter.
- Never extract arbitrary archive paths into the filesystem. Do not include `data.json`, settings, notes, secrets or unrelated user data.

### E. Backup/restore and migrations
- Implement library-only backup and validated restore with staging, verified recovery point, atomic generation switch or proven equivalent, rollback and crash-boundary tests.
- Implement explicit version markers and sequential migrations, idempotency, rollback, preservation of unknown optional fields and refusal to overwrite unknown newer formats.
- Build realistic versioned/corrupt/partial fixtures and migration regression tests.
- No live-profile migration or restore. Live migration requires a separate owner-approved plan and verified backup.

## 4. Architecture, ownership and safety boundaries

The original Stage 7 task and canonical spec remain authoritative. In particular:

- Keep Palette and Background separate in schemas, validators, repositories, categories, UI flows, import/export and storage.
- Do not change the approved 30 Semantic IDs, definitions or five groups.
- No Light/Dark variants; no table cell/row/column backgrounds; do not implement the 32 decorative Callouts; do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless the owner explicitly accepts it. Do not create a production parser, new note syntax or CM6 semantic decorations before acceptance.
- Do not change unrelated functionality or accepted Stage 6 contracts.
- Do not inspect, edit, migrate, reset, overwrite or restore live user data, real `data.json`, vault, notes or Obsidian settings. Only code-level adapters and isolated test fixtures are authorized.
- No PR, merge, release, default-branch source changes or Stage 8 work.
- Do not weaken strict typing, lint, validation, security or tests. Do not fabricate tests or claim unrun checks as PASS.

## 5. Evidence, report and context are part of the work

Maintain a cumulative requirement → code → test → evidence matrix for every applicable Stage 7 requirement. Mark each item precisely: NOT STARTED, PARTIAL, VERIFIED (with evidence), BLOCKED (with exact reason), or NOT APPLICABLE (with justification).

For each meaningful milestone:
- update `2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md` cumulatively; preserve earlier evidence;
- record exact branch, HEAD, commit(s), changed paths, command, test count/result, CI run tied to exact HEAD, and remaining gaps;
- record security, recovery, migration, import/export and data-integrity evidence separately;
- update `2ESDS/CURRENT_CONTEXT.md` append-only and `2ESDS/CONTEXT_CHANGELOG.md`;
- fetch all three files back from GitHub and verify their contents/blob SHAs before claiming publication.

Do not turn unverified Desktop/Android runtime or performance checks into PASS. Record them as residuals if they require owner hardware or a separate QA stage.

## 6. Grok chat response contract

The reply to the owner in Grok chat must contain **only GitHub links**: cumulative report, updated CURRENT_CONTEXT, implementation branch, relevant CI run, and this task link if useful. No prose summary, code details, logs, test details or report text in chat. Put all details in the GitHub report. The report itself must be complete and cumulative.

## 7. Completion rule

Stage 7 remains incomplete until all canonical 7.1–7.7 requirements are implemented and verified, or every remaining requirement has an evidence-backed blocker/deferment; available tests and CI are green on the exact final HEAD; and no known unresolved data-integrity/security blocker remains. Owner acceptance remains PENDING until the owner explicitly reviews and accepts the final evidence.

**Start now:** verify current state, inspect the source, then execute the READY queue. Do not stop after producing an interim report.