# 49 — Multi-trigger batch execution and parallel workstream handling

**Date:** 2026-12-03  
**Project:** 2ESDS  
**Branch:** `audit/grok-stage-5-deep-verification`  
**Extends:** #41 consolidated reporting, #43 immediate recursive continuation, #45 work-package batching, #47 operational adoption of WP-A…F  
**Active backlog:** report #46, adoption confirmed by report #48  
**Purpose:** clarify how to execute several simultaneously enabled work packages efficiently, including independent parallel workstreams, without creating another task-by-task workflow.

## 1. Existing backlog and protocols remain authoritative

Treat WP-A…F in report #46 as the active package catalog. Report #48 confirms adoption. Do not recreate the package plan or ask the owner to issue another task number.

This protocol adds only the execution detail below: when multiple valid triggers are present, handle the full set in one coordinated work cycle, parallelizing independent read-only work where safe and respecting dependencies and authorization boundaries.

## 2. Batch all triggers actually received

Whenever one or more relevant inputs arrive:
1. Verify each input against its primary source.
2. Identify all distinct triggers present, including D1, D2, D3 plus edit permission, device QA evidence, explicit Stage 6 authorization, and material repository/PR/CI drift.
3. Map each trigger to the corresponding WP-A…F package.
4. Execute every package that is both enabled and authorized; do not process only the first trigger and overlook the others.
5. Keep separate gate decisions and permission scopes distinct in the work plan and report.

If multiple triggers arrive in the same owner message or become available in the same active work cycle, process them together. If a later result arrives while work is ongoing, incorporate it immediately, reassess dependencies, and add newly enabled work to the active cycle when practical.

Do not claim to receive or monitor future inputs that have not actually arrived.

## 3. Parallelize independent tasks; serialize dependencies

Within a package or across packages:
- Run independent read-only checks in parallel when they do not depend on one another and the tools/sources permit it.
- Run dependent tasks in the required order; never parallelize an action before its prerequisite decision, evidence, or permission has been verified.
- Keep edits, if ever separately authorized, isolated to their exact approved scope; verify authorization before editing.
- Do not let a blocked package prevent execution of an unrelated package that is already enabled and authorized.
- Do not let a successful parallel workstream imply another workstream or gate has passed.

For example, WP-A and WP-B may be evaluated in the same cycle if both D1 and D2 are actually supplied. WP-C remains blocked until both D3 patch selection and explicit edit permission for the exact target are verified. WP-D evaluates actual supplied device artifacts. WP-E remains subject to explicit Stage 6 authorization and applicable prior gates. WP-F runs only on material drift.

## 4. Recursive continuation across the batch

After each meaningful result:
1. Update the package dependency map.
2. Identify downstream tasks newly enabled by that result.
3. Execute those tasks immediately if authorized and useful.
4. Re-check whether any other package in the active batch is ready.
5. Continue until no non-duplicative, logically justified, authorized action remains.

Do not wait for a new task number, a new prompt, or a separate “continue” instruction. Do not stop merely because one package or one report is complete.

When the remaining next step requires owner input, state the exact missing decision/permission/evidence. Continue unrelated authorized work instead of unnecessarily freezing the whole batch.

## 5. One coordinated report for one coordinated cycle

Follow #41/#45:
- Prefer one consolidated report for a coordinated batch when it remains readable.
- Give every package/workstream its own labelled subsection and status.
- Use one verification matrix with package ID, trigger, authorization basis, dependencies, source/revision, criterion, evidence, result, and status.
- Separate VERIFIED, NOT VERIFIED, BLOCKED, and NOT APPLICABLE outcomes.
- If the batch becomes too large or contains independently significant audits, split reports by logical work unit, not by individual command.
- Publish to the existing audit branch; read back the exact report and verify its content and full commit SHA before claiming success.

The owner-facing reply must provide a concise batch summary, direct GitHub report link, full SHA, readback status, and a copyable link. Do not paste the report body unless asked.

## 6. Current gate state is unchanged

The latest supplied report #48 confirms no product trigger was present in that cycle:
- Stage 5 remains not owner-accepted;
- CI #106/#107 remain recorded as SUCCESS on `ebe4123`;
- WP-A…E await their respective triggers;
- WP-F is not applicable absent material drift.

This protocol itself is process-only. It does not activate any package, accept Stage 5, resolve G-11, authorize edits, establish device QA, or grant Stage 6/7 permission.

All existing authorization boundaries and project constraints remain in force. No source code, development branches, PRs, merge/release state, canonical specifications, ADRs, CURRENT_CONTEXT.md, user files, Obsidian settings, plugin files, or `data.json` may be changed without separate explicit owner authorization. Production parser work remains blocked until ADR-002 is accepted. Preserve approved semantic IDs/groups, Palette/Background separation, no Light/Dark variants, no table cell/row/column backgrounds, no 32 decorative Callouts, and no `:::` syntax.

**This addendum clarifies coordinated multi-trigger execution and safe parallelism. It does not supersede #41/#43/#45/#47, report #46/#48, current gates, or owner permissions.**
