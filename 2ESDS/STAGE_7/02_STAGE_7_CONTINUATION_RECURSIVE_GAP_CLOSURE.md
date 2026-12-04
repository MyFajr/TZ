# Stage 7 — Continue implementation and recursively close all READY gaps

**Owner instruction:** Continue the existing Stage 7 run from its verified current state. Do not stop at an interim report, do not restart the implementation, and do not wait for another owner message after producing a result.

## 1. Verified handoff state

The owner supplied and asked you to continue from these exact references:

- Prior report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](../EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md)
- Report/documentation commit: `832067872fcc98a222ece18028be06e853e63aaf`
- Code repository: `MyFajr/2esds`
- Existing implementation branch: `feature/stage-7-persistence`
- Verified branch HEAD at handoff: `e30d50f0f9665d2c1793d60a6e948eb0796a397c`
- CI run #156: [47359080101](https://github.com/MyFajr/2esds/actions/runs/47359080101), SUCCESS on the exact HEAD above
- Current context: [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md)

The report records 151 passing checks under `npm run check`, but Stage 7 is explicitly **PARTIAL / NOT COMPLETE** and owner acceptance is **PENDING**. Re-verify the live branch HEAD, report, CI and current context before editing; the listed HEAD is a handoff checkpoint, not permission to reset or force-push.

## 2. Mission and continuation rule

Continue Stage 7 implementation on the existing isolated branch `feature/stage-7-persistence`, preserving all valid work already present. Do not create a replacement branch unless the existing branch is genuinely unavailable and you document why. Never reset, force-push, discard, or rewrite existing commits.

This task is a direct continuation of [01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION.md](./01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION.md). The original task's full canonical requirements, architecture rules, safety boundaries, and all seven sub-stage exit criteria remain binding. This document supplements and prioritizes the known gaps; it does not weaken the original task.

**Mandatory recursive behavior:** after every meaningful result—source audit, code change, test, failure, fix, integration, documentation decision, or CI result—immediately:
1. Update the requirements/evidence ledger with exact status and evidence.
2. Re-scan all requirements in Stage 7.1–7.7, the original task, canonical specification, dependencies, regressions, and independent workstreams.
3. Build a READY queue containing only useful, logically justified, feasible tasks already authorized by the owner.
4. Execute every READY task now, without asking the owner to send another task or repeat the instruction.
5. After each task, repeat this scan and execute the next READY work.
6. If one item is blocked, record the precise blocker and continue all independent READY work.
7. Run focused regression tests after fixes and the full available quality gate after meaningful integration milestones.

Do not stop after making a plan, after a single sub-stage, after a successful CI run, or merely because you have published an interim report. Do not wait for a new prompt when the next task is already clear, feasible, and authorized.

Continue recursively until no useful, logical, feasible, already-authorized READY task remains. Stop only for a real boundary: owner-only decision or physical-device action, unavailable access/credentials, unsafe live-data operation, or work outside the explicit Stage 7 authorization. Do not claim background execution after the active run ends; while this run is active, however, keep working through the READY queue.

## 3. Prioritize the reported open gaps

Treat the following as an initial gap list, not a closed checklist. Re-audit the source and canonical specification; discover and address any additional gaps.

### 3.1 Persistent storage and recovery (reported NOT STARTED)

- Design and implement the production Obsidian platform storage adapter behind the existing repository/storage port and architecture boundaries.
- Use only the supported Obsidian plugin storage API where appropriate; do not introduce Node/Electron filesystem dependencies into Android runtime code.
- Provide safe serialization, version/revision checks, sequential mutation or equivalent concurrency control, atomicity/recovery appropriate to the actual API, and typed errors.
- Preserve unrelated and unknown fields in the plugin's existing data envelope where the adapter interacts with it.
- Add isolated adapter tests, fault-injection tests, interrupted-write/recovery tests, and contract tests.
- **Never inspect, modify, migrate, reset, overwrite, or restore against the owner's live vault, live plugin folder, real `data.json`, notes, or Obsidian settings.** Use fixtures and test adapters only. The existing authorization permits code-level adapter implementation and isolated tests, not live user-data operations.

### 3.2 Composition root and durable UI integration (reported PARTIAL)

- Trace the application composition root and wire the correct persistent repository adapter for the actual Obsidian runtime.
- Ensure `stageCeiling: 7` is used only where the accepted Stage 6 contracts require it.
- Replace demo-seed-only catalog behavior with repository-backed loading and mutation where the existing Stage 6 UI contract calls for it.
- Ensure UI state changes only after confirmed repository outcomes; loading, empty, error, conflict, cancellation and success states must be truthful.
- Preserve the accepted Stage 6 UI and contracts; make only minimal documented integration changes.

### 3.3 Complete CRUD, categories, and bulk operations (reported PARTIAL)

- Complete all required Palette, Background and Category operations independently, with explicit type separation and validator routing.
- Finish category reorder, move, merge preview/disposition, delete-with-explicit-child-disposition, and safe cover/reference handling.
- Implement bulk trash/move only within the same object type, with truthful per-item OperationReport and partial-failure semantics.
- Preserve stable IDs, ordering, category links and timestamps. Failed operations must leave the previous valid state intact.

### 3.4 Favorites and recents (reported in-memory only)

- Persist favorites independently for Palette and Background across plugin reload/restart.
- Persist truthful recent events with correct event type and timestamps; distinguish opening from applying/using.
- Keep recents as a compact event history, not copied payloads. Clearing history must not delete library records or Trash.
- Add reload, ordering, date, type-separation and history-isolation tests.

### 3.5 Import/export and ZIP package adapter (reported PARTIAL)

- Implement the full original task §21 and canonical specification, not only snapshot merge/replace.
- Keep Palette, Background, typed sets, typed categories, selected records and full library package flows distinct.
- Add a versioned package manifest separate from Palette/Background payloads; route every object only through its matching validator.
- Implement preflight/dry-run, complete preview, explicit conflict resolution, no silent overwrite, idempotent operation IDs, cancellation/progress/cleanup, per-object atomicity and readable per-object outcomes.
- Enforce the exact original limits and security controls: 50 MiB ZIP, 150 MiB total decompressed budget, 10,000 entries, maximum nested depth 3 including the original ZIP; traversal protection; central-directory/local-header consistency; CRC32; SHA-256; allowed file types; unsupported encryption/multivolume handling; bounded resources; and safe nested archive handling.
- Compare candidate ZIP libraries for Obsidian Desktop and Android compatibility, security maintenance, streaming, memory, cancellation, nested archives, CRC/hash, ZIP64 and license before choosing. Document the decision.
- Verify completed exports and actual archive size before reporting success. No automatic multi-volume splitting.

### 3.6 Backup/restore (re-audit status)

- Implement library-only backup and fully validated restore per the original task §7.6.
- Exclude whole `data.json`, settings, notes, secrets and unrelated user data.
- Validate the complete backup and show a restore plan before any staged change.
- Use isolated staging plus atomic generation switch or a proven equivalent; retain a verified recovery point; prove rollback and crash-boundary behavior with fixtures.
- Do not run restore against live user data.

### 3.7 Migrations and data integrity (reported NOT STARTED)

- Implement explicit version markers and sequential known-version migration chain.
- Ensure idempotency, rollback, preservation of unknown optional fields, and refusal to downgrade/overwrite unknown newer formats.
- Build a migration matrix and fixtures for old, malformed, corrupt, partial, missing/unknown fields, duplicate IDs, broken category links, hash mismatches, concurrency conflicts, interrupted import/restore and Stage 6 compatibility.
- Do not migrate a live user profile. Live migration requires a separate owner-approved plan and verified backup.

## 4. Invariants and exclusions

All restrictions in the original task and canonical documents remain binding. In particular:

- Palette and Background remain separate entities, schemas, validators, categories and operation paths.
- Do not change the approved 30 Semantic IDs, definitions or five groups.
- No Light/Dark variants.
- No table cell/row/column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless the owner explicitly accepts it: no production parser, new note syntax or CM6 semantic decorations before acceptance.
- Do not alter unrelated features or accepted Stage 6 contracts.
- No direct live-user data/settings changes, no live `data.json` operations, no vault/notes edits.
- No PR, merge, release, default-branch source changes, or Stage 8 work.
- No weakening of TypeScript, lint, test, security or validation rules; no fake tests or unsupported PASS claims.
- Do not silently overwrite conflicts or regenerate IDs during ordinary updates.

## 5. Evidence and reporting

Maintain a requirement-to-code-to-test evidence matrix for every applicable item in Stage 7.1–7.7 and the original task. For each item record exact source/spec reference, status, code commit, test command and real result, environment, links, limitations and residual risks.

After every meaningful milestone, update the report in `MyFajr/TZ` at:

`2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md`

The report must be a detailed, cumulative, truthful record—not a replacement that loses earlier evidence. Include:
- current implementation branch and exact HEAD;
- commits and changed paths;
- per-requirement status and evidence;
- exact test commands/counts/results and CI run on the exact HEAD;
- adapter, integration, import/export, backup/restore and migration test evidence;
- security and data-integrity checks;
- blockers, owner-only actions and residual risks;
- next READY tasks and why any remaining task is blocked.

Update `2ESDS/CURRENT_CONTEXT.md` append-only and `2ESDS/CONTEXT_CHANGELOG.md` after the work. Read all three files back from GitHub and verify their exact contents/blob SHAs. Do not claim a publication or readback unless it actually succeeded.

## 6. Grok chat response contract

Your chat reply to the owner must contain **GitHub links only**: the cumulative report, updated CURRENT_CONTEXT, implementation branch, and relevant CI run (plus task link if useful). Do not paste implementation details, task text, logs, summaries, or report contents into chat. Put all details in the GitHub report. Add copyable links in the GitHub response/report where appropriate; no prose details in chat.

## 7. Completion and acceptance

Stage 7 is not complete until the original task's full 7.1–7.7 criteria have been met or each remaining requirement has an evidence-backed, explicitly documented blocker/deferment, all available tests and CI are green on the exact final HEAD, and there is no unresolved known data-integrity/security blocker. Owner acceptance remains **PENDING** until the owner reviews the final report and explicitly accepts Stage 7.

**Start now:** verify the handoff, inspect the existing code and evidence, then immediately execute the recursive READY queue. Do not wait for another owner message.
