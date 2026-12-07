# Wave 11 — Remaining Stage 6.2–6.6 gaps and 6.7 readiness preparation

**Evidence baseline:** Wave 10 report supplied with TZ documentation commit `4dbeaec58ae7f2b07aab8ccbf80815785ee7dc4a`; report readback blob `830cd39d62bbb59c61f3d8e2c4b516790d514e2d`.
**Implementation branch:** `MyFajr/2esds:feature/stage-6-2-to-6-6`.
**Wave 10 reported final code HEAD:** `01156bc90166eeefe1c710a2d06850a39778bb61`.
**Wave 10 reported CI:** #149 SUCCESS, `npm run check` PASS, 127 tests. Re-verify the live branch tip and CI exact-head relation before editing; the documentation SHA is not the code HEAD.

## 1. Purpose

Wave 10 improved Stage 6.5 editor contracts: separate Palette/Background session guards, 30 Semantic IDs, validation issue fields, invalid draft preservation, dirty/invalid/conflict status and disabled save warnings. Its report still says 6.2 PARTIAL, 6.3 PARTIAL, 6.6 PARTIAL; runtime is NOT VERIFIED, performance NOT MEASURED, and preview isolation has remaining host-dependent depth.

Continue only the already authorized Stage 6.2–6.6 implementation. Close remaining deterministic, explicit and feasible code-level gaps. In parallel, prepare an evidence-based **readiness packet** for a future Stage 6.7 owner decision. Preparing that packet is not starting Stage 6.7.

## 2. Source-first procedure

1. Re-fetch the live implementation branch tip; preserve newer commits and shared history.
2. Read current CURRENT_CONTEXT, Wave 10 report, canonical 6.2–6.6 specs, Stage 5 product contracts and `06_7_INTEGRATION_QA_ACCEPTANCE.md`.
3. Produce a requirement → exact source section → code path → test/evidence matrix.
4. Distinguish real behavior from scaffolds, types, mocks and handler registration.
5. Classify each row READY / BLOCKED / VERIFIED / NOT APPLICABLE and state its dependency.

## 3. Authorized implementation work

### 6.2 Navigation
- Verify independent leaf/view state and route context.
- Verify lifecycle disposal, listener/observer cleanup and stale async cancellation.
- Verify back/focus behavior and responsive transitions where contracts define them.
- Add deterministic tests for all host-independent behavior.
- Keep real Obsidian host behavior NOT VERIFIED if no host is available.

### 6.3 Catalogs
- Verify deterministic search/filter/sort and tie-breaks.
- Verify cursor/page boundaries, stale response protection and cache invalidation.
- Verify loading/empty/error/recovery behavior and Palette/Background typed separation.
- Verify bounded/lazy rendering behavior from code and tests; do not call it virtualization unless actual virtualization exists.
- Do not claim performance without reproducible measurement.

### 6.5 Editors — remaining preview and lifecycle depth
- Trace the full accepted editor field matrix again; do not assume "largely verified" means every field is covered.
- Complete preview snapshot isolation and non-mutation using fixture-backed integration tests.
- Verify cancellation, draft preservation, dirty-exit and revision-conflict behavior.
- If an item requires a real Obsidian host or production persistence, mark it BLOCKED/NOT VERIFIED; do not bypass the boundary.

### 6.6 Selection and bulk
- Verify query-snapshot semantics, unloaded-result handling and scope changes.
- Verify typed Palette/Background selections, selection consistency during catalog changes and eligible action states.
- Verify partial results, cancellation and safe error reporting.
- Implement only explicitly specified non-persistent behavior.

### 6.4 / G-07
- Preserve Wave 8 metadata. Reopen only on concrete regression or evidence-backed contract defect.
- Verify canonical Action IDs and feedback profiles remain intact after changes.

## 4. Recursive autonomous execution

After every meaningful result:
1. Update the evidence ledger.
2. Re-evaluate all remaining authorized Stage 6.2–6.6 requirements.
3. Immediately perform every newly READY, logically useful, specified, feasible and testable item; do not wait for another owner prompt.
4. If one item is blocked, continue independent READY workstreams.
5. Add regression tests, run focused checks, then reassess impacted earlier work.
6. Repeat until no useful authorized READY code-level work remains or a concrete environment/owner gate prevents progress.
7. This recursion is within the current execution session, not background work after it ends. Do not invent cosmetic tasks.

## 5. Stage 6.7 — readiness preparation ONLY; NOT AUTHORIZED

Read `STAGE_6/SPECIFICATION/06_7_INTEGRATION_QA_ACCEPTANCE.md` carefully. Stage 6.7 is the cross-feature integration, QA and acceptance phase. Its scope includes:
- shared repository-port contract tests and typed errors/revision/capability/paging/idempotency/cancellation outcomes;
- UI → dispatcher → use case → repository port → presenter integration;
- independent Palette/Background apply/unapply and preview isolation;
- lifecycle tests (open/close/reopen, duplicate leaves, modal focus return, unload/reload and leak checks);
- accessibility checks (keyboard, focus, accessible names, screen readers, scaling/narrow panes, touch target and reduced motion);
- measured performance under documented device/runtime/fixture conditions;
- cross-cutting invariant suite and §36 source traceability;
- evidence ledger with exact commit/build, environment, repeatable steps, expected/actual results and links;
- final acceptance report and explicit owner decision.

**This wave may only prepare a readiness matrix**: prerequisites, evidence already available, missing evidence, environment/device requirements, blockers, and a proposed sequence for a future 6.7 run. It may add links to existing evidence and identify missing tests, but must not execute a 6.7 test campaign, mark 6.7 started, claim acceptance, or change stage status.

**Stage 6.7 remains NOT AUTHORIZED. Do not start it.** A separate explicit owner authorization is required.
**Stage 7 remains NOT AUTHORIZED. Do not start it.**

## 6. Hard boundaries

- Work only on `feature/stage-6-2-to-6-6`; no PR/merge, force-push, reset, shared-history rewrite or branch deletion.
- No package/dependency/lockfile/build configuration changes without separate approval.
- No edits to normative Stage 5 specifications or ADRs to manufacture compliance.
- No production parser/CM6 semantic decorations before ADR-002 acceptance.
- No durable persistence or production writes; no user vault files, plugin installation folder, `data.json`, Obsidian settings or personal data.
- Do not change 30 Semantic IDs, definitions or five groups.
- Do not mix Palette and Background; no Light/Dark variants.
- No table cell/row/column backgrounds; no 32 decorative Callouts; no `:::` syntax.
- No Stage 6.7 execution and no Stage 7 work.
- Runtime/device QA remains NOT VERIFIED without actual host/device evidence. Performance remains NOT MEASURED without actual measurement.
- Owner acceptance is never inferred from CI success.

## 7. Required GitHub deliverables

Publish:
`2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_WAVE_11_REMAINING_GAPS_AND_6_7_READINESS_REPORT.md`

Include:
- verified start/final code HEAD and branch;
- per-substage requirement matrix and evidence;
- exact changes and behavior;
- tests, commands, exit codes, test counts and tested SHA;
- CI URL and exact CI head SHA;
- remaining blockers and recursion stop reason;
- runtime/performance status without overclaiming;
- 6.7 readiness matrix only, explicitly NOT STARTED / NOT AUTHORIZED;
- Stage 7 not started; owner acceptance not assumed.

Read report back from GitHub. Append concise factual updates to CURRENT_CONTEXT and CONTEXT_CHANGELOG, then read both back and record exact commit/blob SHAs.

## 8. Grok chat response — strict

Reply only with:
1. GitHub URL of the final Wave 11 report;
2. full MyFajr/TZ documentation commit SHA publishing report/context;
3. updated CURRENT_CONTEXT URL.

No report details, task text, logs, test output, summaries or commentary in chat.

**Begin immediately:** verify the live branch, inspect sources and execute the recursive READY loop within the stated boundaries.
