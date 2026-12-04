# Stage 7 — Continue from CI #161; execute all independent READY work recursively

**Owner instruction:** Resume from the latest verified Stage 7 branch. Do not stop at an interim report or wait for another owner message. After every meaningful result, immediately inspect the remaining requirements and execute the next useful, logical, feasible, already-authorized and unblocked task. Repeat recursively for as long as such work remains.

## 1. Verified handoff

The owner supplied the cumulative report, CURRENT_CONTEXT, implementation branch, CI #161 and TZ documentation commit. Independently verified:

- Implementation repository: `MyFajr/2esds`
- Branch: `feature/stage-7-persistence`
- Exact branch HEAD: `257a422c17400762d4df90a488017ed905b69b1a`
- CI #161: [47369755818](https://github.com/MyFajr/2esds/actions/runs/47369755818) — completed SUCCESS on that exact HEAD
- Reported automated checks: 165 PASS (as stated in the cumulative report; do not infer host runtime or performance PASS)
- Cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](../EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md)
- Current context: [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md)
- Previous task: [05 — continue from CI #160](./05_STAGE_7_CONTINUE_FROM_CI160_AND_CLOSE_REMAINING_READY_QUEUE.md)
- Owner-supplied TZ documentation commit: `acc8a29d486e058553bbce086a01fd18ebb06a6d`; this SHA belongs to `MyFajr/TZ`, not the implementation repository.
- Canonical requirements: [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md), Part VII §§18–23, Part X §33, Part XI §37
- Governance: `MyFajr/2esds/AGENTS.md`, ADR-001 and ADR-002

Latest report facts:
- Logical library package payload/manifest/integrity: VERIFIED by unit tests.
- Binary ZIP container / ZipPackageAdapter: BLOCKED — no approved ZIP dependency; current code documents deferral via `zipContainerStatus()`.
- Category merge preview and same-kind merge: VERIFIED by unit tests.
- Deeper category reorder UX: PARTIAL.
- Catalog sync/autosave/bulk trash and plugin data load/save: reported VERIFIED in prior evidence.
- Stage 7.4 favorites/recents: PARTIAL.
- Stage 7.5: PARTIAL (logical package; binary ZIP blocked).
- Stage 7.6 backup/restore: PARTIAL.
- Stage 7.7 migrations/data integrity: PARTIAL.
- Stage 7.1 and 7.3: PARTIAL/improved, not accepted as complete.
- Stage 7 is NOT COMPLETE. OWNER ACCEPTANCE remains PENDING.

The TZ commit `acc8a29...` updated the cumulative report, CURRENT_CONTEXT and CONTEXT_CHANGELOG to record implementation HEAD `257a422...`, CI #161 SUCCESS and 165 PASS. Re-fetch live files and verify before relying on them.

The handoff SHA is not permission to reset. Always re-read the live branch before work, preserve all commits made after the handoff, and never reset, force-push, discard or rewrite existing work.

## 2. Mandatory recursive execution — do not wait for another prompt

This task continues the already-authorized Stage 7 work on the existing feature branch. It is not a request for a plan-only report.

After each meaningful result — audit, implementation, dependency research, test, failure, fix, integration, CI result, or newly discovered blocker — do all of the following:

1. Update the cumulative report and requirement/evidence matrix.
2. Re-scan the original Stage 7 task, continuation tasks 02–06, canonical §§18–23, §33 and §37, AGENTS.md, ADRs, current source, tests, package policy and current branch state.
3. Identify every remaining useful, logically justified, feasible, already-authorized and unblocked task.
4. Execute the next READY task immediately. Do not ask the owner to send another task or repeat this instruction.
5. After completion, repeat the scan and continue recursively.
6. If one item is genuinely blocked by an owner-only decision, unavailable access or physical-device requirement, record the exact blocker and continue every independent READY item.
7. Run focused regression tests after fixes and the full available quality gate after meaningful integration milestones.

Do not stop after one commit, one passing test suite, green CI, dependency research, a report update, a plan, or a list of next steps. A READY list is work to execute now. Continue until no useful, logical, feasible, already-authorized READY work remains. Do not invent artificial work or claim background execution after the active run ends.

## 3. First resolve the ZIP blocker without unauthorized dependency changes

The report says binary ZIP is blocked by the absence of an approved dependency / package policy. Do not treat this as a reason to stop all of Stage 7.

1. Inspect the repository's actual dependency policy, package manager/lockfile, AGENTS.md, supported Obsidian Desktop/Android runtime constraints, bundle/build constraints and existing dependency inventory.
2. Research a small, evidence-based set of ZIP library candidates. Compare maintenance/security posture, license, browser/Obsidian compatibility, Android WebView behavior, memory/streaming characteristics, ZIP64 support, cancellation, nested archives, decompression limits, API suitability and bundle impact. Use current primary documentation/release notes and preserve links/evidence in the report.
3. Inspect whether a suitable already-approved dependency or existing implementation can be used without adding a new package. Do not invent an in-house ZIP parser or use unsafe ad hoc archive extraction.
4. Produce a concise owner decision record in the GitHub report: recommended candidate, alternatives, risks, license, compatibility evidence, expected package impact and the exact decision/permission needed.
5. **Do not add, install, upgrade, vendor or change any dependency, lockfile or package policy without explicit owner approval if the repository policy requires that approval.** Do not bypass the block by silently introducing a dependency. Do not leave independent Stage 7 work idle while awaiting this decision.
6. Keep the existing logical package format and adapter boundary. Prepare adapter contracts and isolated tests only where this can be done without pretending binary ZIP support exists. Mark ZIP accurately as BLOCKED pending the precise owner decision.
7. If repository policy clearly authorizes a compatible dependency already present in the lockfile, document the evidence and use it; otherwise do not assume approval.

## 4. Execute all independent remaining Stage 7 work

### 4.1 Category reorder and complete category operations — §§18–20 / Stage 7.3

- Audit the current category merge implementation and accepted Stage 6 UI contracts.
- Complete reorder UX and ordering persistence, including stable ordering after reload, empty categories, duplicate names, move/merge preview, cancel and error handling.
- Verify category merge is same-kind only, preview is non-mutating, confirmation is explicit, cancellation leaves state unchanged, and commit preserves stable object/category IDs and references.
- Complete remaining category CRUD, move, duplicate, trash/restore and bulk operation paths where required.
- Ensure no orphaned records, broken references, duplicate order positions or cross-type operations.
- Keep Palette and Background categories strictly separate.
- Preserve the accepted Stage 6 UI; implement minimum necessary integration only.

### 4.2 Favorites and recents — Stage 7.4

- Complete persistent favorites and recents for both Palette and Background as distinct typed collections.
- Verify stable references, ordering, deduplication, bounded history behavior where specified, reload/restart persistence, missing/deleted/trash/restored records, repeated operations and save failures.
- Recents must reflect actual user actions, not synthetic/demo entries.
- Verify removal/trash/restore behavior and prevent stale/orphaned references.
- Add unit/integration tests using isolated fixtures and fake host APIs.

### 4.3 Backup and restore — §22 / Stage 7.6

- Complete library-only backup and restore. Never include plugin-wide `data.json`, Obsidian settings, notes, vault content, secrets or unrelated user data.
- Include explicit versioning, manifest, integrity checks and validation.
- Validate the entire backup and resource budget before any restore writes.
- Show a precise restore plan and conflict outcomes; do not silently overwrite.
- Use isolated staging and atomic whole-library generation replacement. A cancelled/failed pre-commit restore must leave the previous active generation unchanged.
- Preserve a recoverable prior generation until post-restore verification succeeds.
- Test checksum/schema failures, malformed/partial backups, cancellation, rollback, crash/restart recovery, idempotency and readback.
- Reuse the logical package layer only where the canonical specification permits; do not misrepresent JSON/logical backup as ZIP archive support.

### 4.4 Migrations and data integrity — §23 / Stage 7.7

- Audit every supported historical version and define explicit version markers.
- Implement only known sequential migrations; make them idempotent.
- Preserve stable IDs, ordering, categories, links, favorites, recents, trash and unknown supported optional fields.
- Create and verify recovery copies before migration changes.
- Unknown newer schemas must never be overwritten by older code.
- Failed/interrupted migrations must leave original data recoverable.
- Test valid, malformed, partial, interrupted, repeated and already-migrated fixtures.
- Keep all work on isolated test fixtures/fake host APIs. Never run migration against a real user profile.

### 4.5 Re-audit Stage 7.1, 7.2, 7.3, persistence and catalog integration

- Do not infer completion from a green CI or previous summary. Map every canonical requirement to exact source, tests and evidence.
- Verify schema compatibility, repository/storage contracts, transaction boundaries, revision conflicts, corruption handling and recovery behavior.
- Verify all mutation paths persist durably with serialized writes, correct completion semantics and no lost/stale updates.
- Verify catalog views are repository-backed and not production demo-seeded; verify reload, empty/loading/error/conflict/cancel/success states.
- Verify bulk operations report per-item success/failure and recover correctly from partial failure.
- Keep a single storage adapter boundary; no scattered direct storage calls.
- Preserve all accepted Stage 6 contracts.

### 4.6 Complete all other applicable Stage 7 requirements

The list above is not exhaustive. Build and maintain a requirement → code → test → evidence matrix for every applicable canonical requirement in §§18–23, §33 and §37. Implement all independent READY items. Use NOT APPLICABLE only with precise justification and BLOCKED only with evidence-backed reason.

## 5. Invariants and restrictions — unchanged

- Keep Palette and Background separate across schemas, validators, repositories, categories, UI, storage, import/export, backup/restore and operations.
- Do not change the approved 30 Semantic IDs, definitions or five groups.
- No Light/Dark variants; no table cell/row/column backgrounds; do not implement the 32 decorative Callouts; do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless explicitly accepted by the owner. Do not implement production parser, new note syntax or CM6 semantic decorations before acceptance.
- Preserve accepted Stage 6 UI and contracts.
- Do not inspect, edit, migrate, reset, overwrite or restore live user data, real `data.json`, vault, notes, plugin folder or Obsidian settings. Only code-level adapters and isolated test fixtures are authorized.
- No PR, merge, release, default-branch source changes or Stage 8 work.
- No Node.js, Electron or `fs` dependencies in Android runtime code; preserve `isDesktopOnly: false`.
- Do not weaken strict typing, lint, validation, security or tests. Never fabricate results or claim unrun checks as PASS.
- Follow AGENTS.md, ADR-001 and existing architecture boundaries. Keep core pure and infrastructure behind adapters.
- No unrelated features or broad rewrites without evidence.

## 6. Cumulative report, evidence and GitHub-only chat response

Maintain the cumulative report at `2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md`. Preserve historical evidence; do not replace it with a short report.

At every meaningful milestone:
- record exact branch, HEAD, commit(s), changed paths, commands actually run, test counts/results and CI run tied to exact HEAD;
- maintain the Stage 7.1–7.7 requirement → code → test → evidence matrix and precise status: NOT STARTED, PARTIAL, VERIFIED (with evidence), BLOCKED (exact reason), or NOT APPLICABLE (with justification);
- keep binary ZIP blocker and owner decision request distinct from completed logical package work;
- record dependency research and primary-source links without claiming approval;
- report category reorder/CRUD, favorites/recents, backup/restore, migrations, persistence/catalog and data-integrity evidence separately;
- distinguish unit, integration, host runtime and performance evidence. Desktop/Android host runtime, accessibility and performance must not be marked PASS unless actually measured;
- update `2ESDS/CURRENT_CONTEXT.md` append-only and `2ESDS/CONTEXT_CHANGELOG.md`;
- fetch the report, CURRENT_CONTEXT and CONTEXT_CHANGELOG back from GitHub and verify exact contents/blob SHAs before claiming publication.

**Grok's chat response must contain GitHub links only** — cumulative report, CURRENT_CONTEXT, implementation branch, relevant CI run(s), and this task if useful. No prose summary, code details, logs, test details or report contents in chat. Put all details and evidence on GitHub.

## 7. Completion and stop conditions

Stage 7 is not complete until all canonical 7.1–7.7 requirements are implemented and verified, or every remaining requirement has an evidence-backed owner-only/access/device blocker or explicit owner-approved deferral; all available quality gates are green on the exact final HEAD; and no known unresolved data-integrity/security blocker remains.

Owner acceptance remains PENDING until the owner explicitly reviews and accepts the final evidence. Green CI does not equal Stage 7 acceptance. Stage 8 remains outside this task.

**Start now:** verify the live branch/CI and current report, audit the ZIP dependency policy, then execute category reorder and the independent Stage 7.4/7.6/7.7 READY work. Continue recursively after each result; do not wait for another owner prompt while useful, logical, feasible, already-authorized work remains.
