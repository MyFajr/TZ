# Stage 7 — Continue from CI #162; recursively close every remaining READY requirement

**Owner instruction:** Continue the existing Stage 7 implementation immediately. This is an execution task, not a request for a plan. After every meaningful result, continue autonomously through the remaining useful, logical, feasible, already-authorized and unblocked work. Do not wait for another owner message or another task file.

## 1. Verified handoff — re-read before acting

Owner supplied the cumulative report, CURRENT_CONTEXT, implementation branch, CI #162, implementation HEAD and TZ documentation commit. Independent GitHub readback confirms:

- Implementation repository: `MyFajr/2esds`
- Branch: `feature/stage-7-persistence`
- Exact branch HEAD: `24502e35b1bffe061e1a2cb110ce53d6b95a2a72`
- CI #162: [47371141360](https://github.com/MyFajr/2esds/actions/runs/47371141360) — completed SUCCESS on that exact HEAD
- Cumulative report records 167 PASS; do not infer host runtime, accessibility or performance PASS.
- Owner-supplied documentation commit: `e42058f94d35d9e9981757b71282beab17409224` in `MyFajr/TZ` (not the implementation repository); it updates the cumulative report, CURRENT_CONTEXT and CONTEXT_CHANGELOG.
- Cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](../EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md)
- Current context: [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md)
- Previous task: [06 — continue from CI #161](./06_STAGE_7_CONTINUE_FROM_CI161_AND_UNBLOCK_INDEPENDENT_WORK.md)
- Canonical requirements: [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md), Part VII §§18–23, Part X §33, Part XI §37
- Governance: `MyFajr/2esds/AGENTS.md`, ADR-001 and ADR-002.

The handoff SHA is a starting reference, not permission to reset. Re-read the live branch before work; preserve all later commits. Never reset, force-push, discard or rewrite existing work.

## 2. Latest verified results — do not redo blindly

The current cumulative report records:
- Category reorder + rename + ordered list: VERIFIED by unit tests.
- Backup/restore logical artifact round-trip: VERIFIED by unit tests.
- Favorites/recents surviving restore: VERIFIED by unit tests.
- ZIP dependency research: documented in `docs/stage-7/ZIP_DEPENDENCY_RESEARCH.md`.
- Binary ZIP container: BLOCKED pending owner package-policy decision.
- Stage 7.2: VERIFIED unit; 7.1, 7.3, 7.4, 7.5, 7.6 and 7.7 remain PARTIAL/improved to varying degrees.
- Optional deeper category-management UI remains PARTIAL.
- OWNER ACCEPTANCE: PENDING.

Verify source, tests and exact evidence before relying on these statuses. Upgrade status only when the complete canonical requirement is actually met.

## 3. Mandatory recursive execution — keep working without another prompt

After every meaningful result (audit, implementation, dependency research, test, failure, fix, integration, CI result or newly discovered blocker):

1. Update the cumulative report and requirement/evidence matrix.
2. Re-scan the original Stage 7 task, continuation tasks 02–07, canonical §§18–23, §33 and §37, AGENTS.md, ADRs, current source/tests, package policy and live branch state.
3. Identify all remaining useful, logically justified, feasible, already-authorized and unblocked tasks.
4. Execute the next READY task immediately. Do not ask the owner to send another task or repeat this instruction.
5. After completion, re-scan and continue recursively.
6. If one item is blocked by an owner-only decision, unavailable access or physical-device requirement, record the exact evidence-backed blocker and continue every independent READY item.
7. Run focused regression tests after fixes and the full available quality gate after meaningful integration milestones.

Do not stop after one commit, one passing test suite, green CI, dependency research, a report update, a plan or a list of next steps. A READY list is work to execute now. Continue until no useful, logical, feasible, already-authorized READY work remains. Do not invent artificial work or claim background execution after the active run ends.

## 4. Immediate work queue

### 4.1 Complete Stage 7.7 — migrations and data integrity

Audit every supported historical schema and version marker. Implement only known sequential, idempotent migrations. Preserve stable IDs, ordering, categories, links, favorites, recents, trash and supported unknown optional fields. Create and verify recovery copies before migration changes. Never overwrite unknown newer schemas. Test valid, malformed, partial, interrupted, repeated and already-migrated fixtures, including crash/restart recovery. Use isolated fixtures and fake host APIs only.

### 4.2 Close remaining Stage 7.1 / 7.2 / 7.3 gaps

Build a requirement-by-requirement map to exact source, tests and evidence. Verify schema compatibility, repository/storage contracts, transaction boundaries, revision conflicts, corruption handling, recovery, CRUD, move/duplicate/trash/restore, category operations, stable references and ordering. Verify same-kind-only category merge, non-mutating preview, explicit confirmation, cancel-without-mutation, and no orphaned records or cross-type operations. Do not call a sub-stage complete based on CI alone.

### 4.3 Complete Stage 7.4 favorites and recents

Verify persistent typed collections for Palette and Background separately: stable references, ordering, deduplication, bounded history where specified, reload/restart persistence, missing/deleted/trashed/restored records, repeated operations and save failures. Recents must reflect actual user actions, not synthetic/demo entries. Add isolated unit/integration tests.

### 4.4 Strengthen Stage 7.6 backup/restore

Audit the full canonical contract beyond the already verified logical round-trip. Include versioning, manifest, integrity, validation, resource limits, precise restore plan/conflict outcomes, staging, atomic generation replacement, recoverable prior generation, cancellation, rollback, crash/restart recovery, idempotency and readback. Validate the entire backup before any restore writes. Never silently overwrite. Do not misrepresent logical JSON as ZIP.

### 4.5 Finish repository-backed catalog and mutation durability

Verify all catalog lists are repository-backed and no production demo-seeded data remains. Verify every mutation path persists durably with serialized writes, correct completion semantics and no lost/stale updates. Test loading/empty/error/conflict/cancel/success states, partial bulk-operation failures and per-item OperationReport outcomes. Keep one storage adapter boundary; no scattered direct storage calls.

### 4.6 Category-management UI

Inspect accepted Stage 6 UI contracts and determine exactly which required category operations still lack real UI wiring. Complete only in-scope, minimum necessary integration, including reorder persistence and CRUD/move/merge flows as required. Preserve accepted UI contracts; do not redesign unrelated screens.

### 4.7 Binary ZIP owner-policy blocker

Re-read `docs/stage-7/ZIP_DEPENDENCY_RESEARCH.md` and actual repository policy. Verify whether an already-approved dependency exists. If not, keep binary ZIP BLOCKED and present the owner with the exact decision needed: retain logical JSON package, approve a named ZIP library, or authorize a minimal STORE-only implementation. Do not add/install/vendor/upgrade dependencies, alter package policy or lockfiles, or create an ad hoc ZIP parser without explicit required owner authorization. Do not let this blocker idle independent Stage 7 work.

### 4.8 Full Stage 7.1–7.7 compliance audit

Maintain a matrix for every applicable canonical requirement in §§18–23, §33 and §37: requirement → implementation path → tests → evidence → status. Use only NOT STARTED, PARTIAL, VERIFIED (with evidence), BLOCKED (exact reason) or NOT APPLICABLE (with justification). Separate unit, integration, host runtime, accessibility and performance evidence. Do not mark Desktop/Android runtime, TalkBack/accessibility or performance PASS unless actually tested/measured.

## 5. Invariants and restrictions — unchanged

- Keep Palette and Background separate across schemas, validators, repositories, categories, UI, storage, import/export, backup/restore and operations.
- Do not change the approved 30 Semantic IDs, definitions or five groups.
- No Light/Dark variants; no table cell/row/column backgrounds; do not implement 32 decorative Callouts; do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless explicitly accepted by the owner. Do not implement production parser, new note syntax or CM6 semantic decorations before acceptance.
- Preserve accepted Stage 6 UI and contracts.
- Do not inspect, edit, migrate, reset, overwrite or restore live user data, real `data.json`, vault, notes, plugin folder or Obsidian settings. Only code-level adapters and isolated test fixtures are authorized.
- No PR, merge, release, default-branch source changes or Stage 8 work.
- No Node.js, Electron or `fs` dependencies in Android runtime code; preserve `isDesktopOnly: false`.
- Do not weaken strict typing, lint, validation, security or tests. Never fabricate results or claim unrun checks as PASS.
- Follow AGENTS.md, ADR-001 and existing architecture boundaries. Keep core pure and infrastructure behind adapters.
- No unrelated features or broad rewrites without evidence.

## 6. Cumulative report and context are the deliverables

Maintain `2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md` cumulatively; preserve historical evidence. At every meaningful milestone record exact branch/HEAD, commits, changed paths, commands actually run, test counts/results and CI tied to exact HEAD. Update the full requirement/evidence matrix and accurately distinguish completed, partial and blocked work.

Update `2ESDS/CURRENT_CONTEXT.md` append-only and `2ESDS/CONTEXT_CHANGELOG.md`. Fetch all three back from GitHub and verify exact contents/blob SHAs before claiming publication. Keep the report detailed; do not put implementation details into the chat.

**Grok's reply in chat must contain GitHub links only**: cumulative report, CURRENT_CONTEXT, implementation branch, relevant CI run(s), and this task if useful. No prose summary, code details, logs, test details, copied report text or explanations in chat. Put every detail, result, evidence and blocker in the GitHub report. Give the owner direct links to the completed work only.

## 7. Completion and stop conditions

Stage 7 is not complete until every canonical 7.1–7.7 requirement is implemented and verified, or every remaining requirement has an evidence-backed owner-only/access/device blocker or explicit owner-approved deferral; all available quality gates are green on the exact final HEAD; and no known unresolved data-integrity/security blocker remains.

OWNER ACCEPTANCE remains PENDING until the owner explicitly reviews and accepts the final evidence. Green CI does not equal Stage 7 acceptance. Stage 8 remains outside this task.

**Start now:** verify the live branch, CI #162, report and context; inspect the actual remaining partial requirements; then execute the highest-priority independent READY item. Continue recursively after each result without waiting for another owner prompt.
