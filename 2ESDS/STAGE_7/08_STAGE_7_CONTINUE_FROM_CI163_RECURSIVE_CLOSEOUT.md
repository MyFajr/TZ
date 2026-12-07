# Stage 7 — Continue from CI #163; recursively finish every remaining authorized READY item

**Owner instruction:** Resume Stage 7 immediately from the live implementation branch. This is an execution task, not a plan request. After every meaningful result, continue to the next useful, logical, feasible, already-authorized and unblocked task. Do not wait for another owner message, another task file or permission that has already been granted.

## 1. Verified handoff — independently confirmed

The owner supplied the cumulative report, CURRENT_CONTEXT, implementation branch, CI #163, documentation commit and previous task. GitHub readback confirms:

- Implementation repository: `MyFajr/2esds`
- Branch: `feature/stage-7-persistence`
- Exact branch HEAD: `3ab4ae3303da84fa4ebeb28127b1742c632eff79`
- CI #163: [47372022968](https://github.com/MyFajr/2esds/actions/runs/47372022968) — completed SUCCESS on that exact HEAD
- Cumulative report records 170 PASS. This is the report's automated test count; do not infer host runtime, accessibility or performance PASS.
- Owner-supplied documentation commit: `49671417ff044f968275eb24aef28beb39234b23` in `MyFajr/TZ`, not the implementation repository. It updates the cumulative report, CURRENT_CONTEXT and CONTEXT_CHANGELOG.
- Cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](../EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md)
- Current context: [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md)
- Previous task: [07 — continue from CI #162](./07_STAGE_7_CONTINUE_FROM_CI162_RECURSIVE_REMAINING_REQUIREMENTS.md)
- Canonical requirements: [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md), Part VII §§18–23, Part X §33, Part XI §37
- Governance: `MyFajr/2esds/AGENTS.md`, ADR-001 and ADR-002.

Never treat the handoff SHA as permission to reset. Re-read the live branch before each work session, preserve all commits made after this handoff, and never reset, force-push, discard or rewrite existing work.

## 2. Latest reported results — verify before changing status

The CI #163 cumulative report records:
- Category delete with explicit disposition (block / uncategorized): VERIFIED unit.
- `importLibraryPackage`: VERIFIED unit/integration.
- Stage 7 library integration path: VERIFIED integration.
- Category CRUD/merge/reorder/delete: PARTIAL→improved.
- Favorites/recents: PARTIAL→improved.
- Logical package/import/backup/restore: PARTIAL→improved.
- Migrations/data integrity (7.7): PARTIAL.
- Optional full UI binding for every category/package action: PARTIAL.
- Binary ZIP container: BLOCKED pending owner package-policy decision.
- OWNER ACCEPTANCE: PENDING.

Inspect actual source, UI wiring, tests and canonical criteria. Do not assume a reported unit/integration result closes the complete product requirement.

## 3. Mandatory recursive execution — do not wait for another prompt

After every meaningful result — audit, code change, integration, dependency research, test, failure, fix, CI result or newly discovered blocker:

1. Update the cumulative report and requirement/evidence matrix.
2. Re-scan the original Stage 7 task, continuation tasks 02–08, canonical §§18–23, §33 and §37, AGENTS.md, ADRs, current source/tests, package policy and live branch state.
3. Identify every remaining useful, logically justified, feasible, already-authorized and unblocked task.
4. Execute the next READY task immediately. Do not ask the owner to send another task or repeat this instruction.
5. After completion, scan again and continue recursively.
6. If one item is genuinely blocked by an owner-only decision, unavailable access or physical-device requirement, record the exact blocker and continue all independent READY items.
7. Run focused regression tests after fixes and the full available quality gate after meaningful integration milestones.

Do not stop after one commit, one passing test suite, green CI, dependency research, a report update, a plan or a list of next steps. A READY list is work to execute now. Continue until no useful, logical, feasible, already-authorized READY work remains. Do not invent artificial work or claim background execution after the active run ends.

## 4. Immediate remaining work

### 4.1 Complete Stage 7.7 — migrations and data integrity

Treat this as a priority, not an optional future item. Audit every supported historical schema and version marker. Implement only known sequential, idempotent migrations. Preserve stable IDs, ordering, categories, links, favorites, recents, trash and supported unknown optional fields. Create and verify recovery copies before migration changes. Unknown newer schemas must never be overwritten by older code. Failed/interrupted migrations must leave the original data recoverable.

Add isolated fixture tests for valid, malformed, partial, interrupted, repeated and already-migrated states, plus crash/restart recovery and readback. Never execute migrations against a real user profile.

### 4.2 Finish actual UI binding for category and package operations

The report still marks full UI binding PARTIAL. Trace every applicable canonical category/package action from screen/control → action registry/use case → repository → durable storage → user feedback. Determine which operations have only service/unit coverage and which are truly reachable in the accepted UI.

Complete the minimum required integration for category create/rename/reorder/move/merge/delete and package import/export/preview/conflict handling/backup/restore, as required by the accepted Stage 6 UI contracts and canonical specification. Ensure destructive operations have explicit confirmation and disposition, cancellation is non-mutating, errors and partial outcomes are visible, and keyboard/touch/accessibility names remain consistent with existing contracts. Do not redesign unrelated screens or change accepted Stage 6 UI contracts.

### 4.3 Complete Stage 7.3 category and CRUD invariants

Audit category ordering persistence, empty categories, duplicate names, stable IDs/references, move/merge preview, cancel and error handling. Verify same-kind-only merge, non-mutating preview, explicit confirmation, cancel-without-mutation, and no orphaned records, duplicate order positions or cross-type operations. Verify deletion disposition (block / uncategorized) against the canonical contract and all reference types. Complete any remaining required CRUD, duplicate, move, trash/restore and bulk operation paths.

Palette and Background must remain separate at every layer.

### 4.4 Complete Stage 7.4 favorites and recents

Verify persistent typed collections for Palette and Background separately: stable references, ordering, deduplication, bounded history behavior where specified, reload/restart persistence, missing/deleted/trashed/restored records, repeated operations and save failures. Recents must reflect real user actions, not synthetic/demo entries. Add isolated unit/integration tests and verify actual UI reachability.

### 4.5 Complete Stage 7.5 package exchange within approved policy

Audit the full logical package contract: manifest, schema/version compatibility, paths, sizes, integrity, payload validation, preview, duplicate detection, conflict choices, cancellation, partial failure and atomicity. Ensure import validates the complete package before writes and never silently overwrites. Verify the package import integration path beyond helper-level tests.

Binary ZIP remains a separate owner-policy blocker. Re-read `docs/stage-7/ZIP_DEPENDENCY_RESEARCH.md` and repository policy. Verify whether an already-approved dependency exists. If not, document the exact owner decision required (logical JSON only, approve a named library, or authorize a minimal STORE-only implementation). Do not add/install/vendor/upgrade dependencies, change lockfiles or package policy, or write an ad hoc ZIP parser without explicit required owner authorization. Continue all independent tasks meanwhile. Do not describe logical JSON as ZIP.

### 4.6 Complete Stage 7.6 backup/restore

Audit the complete canonical contract beyond a successful logical round-trip. Include versioning, manifest, integrity, validation, resource limits, precise restore plan/conflict outcomes, staging, atomic generation replacement, recoverable prior generation, cancellation, rollback, crash/restart recovery, idempotency and readback. Validate the entire backup before any restore writes. Never silently overwrite. Only library data may be included: never plugin-wide `data.json`, Obsidian settings, notes, vault content, secrets or unrelated user data.

### 4.7 Re-audit Stage 7.1 and 7.2

Map each canonical schema/compatibility and repository/storage requirement to exact implementation, tests and evidence. Verify schema evolution, typed boundaries, transaction semantics, revision conflicts, corruption handling, recovery, serialized durable writes, completion semantics and no lost/stale updates. Keep one storage adapter boundary; no scattered direct storage calls. Preserve all supported unknown optional fields where specified.

### 4.8 Full requirement audit and defect closure

Maintain a requirement → code path → test → evidence matrix for every applicable canonical requirement in §§18–23, §33 and §37. Do not infer completion from green CI. Complete every independent READY gap discovered during the audit, including error handling, cancellation, recovery, accessibility semantics and state consistency. Use NOT APPLICABLE only with precise justification and BLOCKED only with evidence-backed reason.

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

## 6. Cumulative report, context and GitHub-only response

Maintain `2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md` cumulatively; preserve historical evidence. At every meaningful milestone record exact branch/HEAD, commits, changed paths, commands actually run, test counts/results and CI tied to exact HEAD. Maintain precise status for each Stage 7.1–7.7 requirement and distinguish unit, integration, host runtime, accessibility and performance evidence. Desktop/Android host runtime, accessibility and performance must not be marked PASS unless actually tested/measured.

Update `2ESDS/CURRENT_CONTEXT.md` append-only and `2ESDS/CONTEXT_CHANGELOG.md`. Fetch all three back from GitHub and verify exact contents/blob SHAs before claiming publication. Do not replace the cumulative report with a short summary.

**Grok's chat response must contain GitHub links only** — cumulative report, CURRENT_CONTEXT, implementation branch, relevant CI run(s), and this task if useful. No prose summary, code details, logs, test details, copied report text or explanations in chat. Put all details, evidence, decisions and blockers in the GitHub report. Give the owner direct links to completed work only.

## 7. Completion and stop conditions

Stage 7 is not complete until every canonical 7.1–7.7 requirement is implemented and verified, or every remaining requirement has an evidence-backed owner-only/access/device blocker or explicit owner-approved deferral; all available quality gates are green on the exact final HEAD; and no known unresolved data-integrity/security blocker remains.

OWNER ACCEPTANCE remains PENDING until the owner explicitly reviews and accepts the final evidence. Green CI does not equal Stage 7 acceptance. Stage 8 remains outside this task.

**Start now:** verify the live branch, CI #163, cumulative report and context; inspect actual remaining partial requirements; then execute the highest-priority independent READY item. Continue recursively after each result without waiting for another owner prompt.
