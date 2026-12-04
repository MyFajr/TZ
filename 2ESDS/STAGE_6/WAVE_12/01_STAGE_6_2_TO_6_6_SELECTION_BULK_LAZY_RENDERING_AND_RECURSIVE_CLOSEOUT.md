# Wave 12 — Stage 6.2–6.6 remaining functional work and autonomous recursive closeout

**Baseline report:** `STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_WAVE_11_REMAINING_GAPS_AND_6_7_READINESS_REPORT.md`  
**Baseline documentation commit:** `cf01640c485bdd507f4e062079690c2a163cfee3`  
**Verified implementation branch at task preparation:** `feature/stage-6-2-to-6-6`  
**Verified code HEAD:** `dcf5f98f398860efa7cc9df11858606298d6effe`  
**Verified CI:** #150 SUCCESS on the exact code HEAD.  
**Canonical sources:** `STAGE_6/SPECIFICATION/06_3_CATALOGS.md`, `06_6_SELECTION_BULK.md`, `06_7_INTEGRATION_QA_ACCEPTANCE.md`, accepted Stage 5 contracts and current project governance.

## 1. Purpose and authorization

Continue the already owner-authorized implementation work on Stage 6.2–6.6. Wave 11 closed several host-independent catalog/navigation gaps, but its own report still marks 6.6 PARTIAL, catalog lazy/virtualized rendering NOT VERIFIED, and host runtime/performance NOT VERIFIED.

This wave prioritizes the remaining explicit, code-level Stage 6.6 selection/bulk contracts and the mandatory Stage 6.3 lazy-rendering contract. Re-audit all Stage 6.2–6.6 requirements first; implement every remaining deterministic, specified, feasible and authorized gap. Do not invent requirements or cosmetic work.

**This task does not authorize Stage 6.7 or Stage 7.** Stage 6.7 remains NOT STARTED / NOT AUTHORIZED and requires a separate explicit owner approval. Its readiness inventory may be updated, but no 6.7 test campaign or acceptance work may begin.

## 2. Source-first baseline

1. Re-fetch the live implementation branch and current HEAD before editing. Preserve all newer commits; never reset or overwrite work.
2. Read current `CURRENT_CONTEXT.md`, Wave 11 report, this task's canonical specifications and relevant Stage 5 contracts.
3. Inspect the complete current source tree and tests on the live branch. Trace each requirement to actual behavior; distinguish implementation from type-only scaffolding, mock behavior and test-only behavior.
4. Build a compact matrix: requirement ID/source section → source path/symbol → existing test → status (VERIFIED / READY / BLOCKED / NOT APPLICABLE) → evidence.
5. Keep all work on `feature/stage-6-2-to-6-6`. Do not create a PR or merge.

## 3. Priority A — Stage 6.6 Selection & Bulk

Use `06_6_SELECTION_BULK.md` as normative source. The currently inspected `SelectionModel` is a small in-memory model; do not assume it fulfills the complete UX and behavior contract.

Audit and implement, where explicitly specified and feasible:

- Complete typed selection snapshot: library kind, typed category scope, query text/revision, filters, deterministic sort/snapshot policy, and selected refs/query-wide descriptor as required by the accepted contract.
- Scope changes: selection must be preserved only when the contract explicitly allows it; otherwise clear or request a decision. Never silently retarget selection to new query results.
- Select-all across the complete current query snapshot, including unloaded pages; count must represent the real query scope, not only mounted/visible cards.
- Invert only when the full result scope is known; otherwise disable it with an accessible explanation.
- Explicit selection-mode entry and keyboard/checkbox equivalent; long-press must not be the only entry path.
- Bulk toolbar state and eligibility must derive from the canonical Action Registry and Capability Map. Keep the toolbar accessible and avoid obscuring navigation/focus.
- Palette and Background selection/mutation boundaries remain strictly typed. Unsupported mixed mutations must reject safely.
- Aggregate `OperationReport`: attempted, succeeded, unchanged, skipped, failed, cancelled, per-item typed outcomes/reasons, operation ID and safe diagnostics. Preserve partial success rather than flattening it.
- Cancellation stops scheduling new items; outcome-unknown blocks unsafe retry/undo until reconciliation.
- Fixture-backed in-memory flows only. No durable writes or Stage 7 persistence.
- Teardown clears selection and subscriptions without leaks.

Add regression tests for all applicable canonical cases: unloaded query results, select-all snapshot, invert without complete scope, query changes, Palette/Background separation, unsupported mixed selection, partial results, cancellation, outcome-unknown, and teardown. Tests must exercise real production code paths, not duplicate the algorithm in mocks.

## 4. Priority B — Stage 6.3 Catalog lazy rendering

Use `06_3_CATALOGS.md` as normative source.

- Verify initial page size 50, deterministic paging, stale-response protection, bounded query/thumbnail jobs, cache revision behavior and typed Palette/Background separation.
- Verify that the UI does not load and mount the entire library or create unbounded DOM.
- Implement/complete **lazy rendering** where a source-backed gap exists. Keep selection independent of mounted DOM nodes.
- Do not claim virtualization unless actual virtualization is implemented and proven.
- The canonical specification says virtualization is considered only after measurements and checks of accessibility, focus behavior and selection semantics. Do not add virtualization merely to close a status label; if those prerequisites are unavailable, record it as deferred/BLOCKED with evidence.
- Do not invent performance thresholds or claim measured performance without a reproducible measurement.

## 5. Priority C — Re-audit other Stage 6.2–6.6 areas

Reopen Navigation, Catalogs, Actions/G-07, Editors and Selection only where the source-first matrix finds a concrete requirement gap or regression. Fix independent READY items in the same execution session. Preserve the 121 Action IDs and 13 feedback profiles. Do not rewrite accepted contracts to make the code appear compliant.

## 6. Mandatory autonomous recursion — do not wait for another owner prompt

This is a binding execution rule for the entire current Grok task session:

After **every meaningful result** (audit finding, implementation change, test result, CI result, resolved blocker, or newly available dependency):

1. Record the evidence and update the requirement matrix.
2. Re-scan all remaining authorized Stage 6.2–6.6 requirements, not only the item just completed.
3. Identify every newly READY item whose behavior is specified, useful, feasible and within the existing authorization.
4. **Immediately execute all such READY items in dependency order. Do not stop to ask the owner for another task, do not wait for the owner to send another prompt, and do not merely propose the next step.**
5. If one item is blocked, record the exact blocker and continue all independent READY workstreams.
6. Add regression tests, run focused checks, run the full project quality gate when appropriate, then re-evaluate affected earlier requirements.
7. Repeat this loop until no logically useful, specified, feasible and authorized READY work remains, or until a real owner/environment/dependency gate blocks all remaining work.
8. Do not create artificial tasks, cosmetic churn, unapproved scope or background work after the current execution session ends.

**A successful test or code change is a checkpoint, not an automatic stopping point.** Continue recursively while useful authorized READY work remains.

## 7. Hard boundaries

- No Stage 6.7 execution, integration campaign, runtime/device acceptance campaign or acceptance decision. Readiness preparation only.
- No Stage 7 work, persistence implementation, durable writes, import/export, migration or real destructive mutations.
- No PR, merge, force-push, reset, history rewrite or branch deletion.
- No package/dependency/lockfile/build configuration changes without separate approval.
- No production parser or CM6 semantic decorations before ADR-002 acceptance.
- No edits to user vault files, plugin installation folder, `data.json`, Obsidian settings or personal data.
- Do not change the 30 approved Semantic IDs, definitions or five groups.
- Do not mix Palette and Background; no Light/Dark variants.
- No table cell/row/column backgrounds; no 32 decorative Callouts; no `:::` syntax.
- Never claim runtime/device verification or performance measurement without real evidence.
- CI success and unit tests do not imply owner acceptance.

## 8. Required closeout and GitHub-only reporting

Publish the final report to:

`2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_WAVE_12_RECURSIVE_SELECTION_BULK_CLOSEOUT_REPORT.md`

The report must include:
- verified start/final code HEAD and branch;
- source-backed requirement matrix for 6.2–6.6;
- exact implementation changes and behavior;
- test commands, exit codes, test counts and tested SHA;
- CI URL and exact CI head SHA;
- lazy-rendering evidence and explicit virtualization status;
- all blockers, READY items completed, and precise recursion stop reason;
- Desktop/Android runtime status, accessibility status and performance status without overclaiming;
- 6.7 readiness-only status: NOT STARTED / NOT AUTHORIZED; Stage 7 not started; owner acceptance not assumed.

Read the report back from GitHub. Append concise factual updates to `CURRENT_CONTEXT.md` and `CONTEXT_CHANGELOG.md`; read both back and record exact commit/blob SHAs.

**Grok's chat response must contain only:**
1. final report GitHub URL;
2. full MyFajr/TZ documentation commit SHA;
3. updated CURRENT_CONTEXT URL.

Do not paste task details, report contents, logs, test output or a summary into chat. Begin by verifying the live branch and immediately run the recursive READY loop within these boundaries.
