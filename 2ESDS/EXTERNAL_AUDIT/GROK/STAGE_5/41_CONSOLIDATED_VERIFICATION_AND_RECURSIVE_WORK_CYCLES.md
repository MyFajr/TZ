# 41 — Consolidated verification reports and recursive work-cycle policy

**Date:** 2026-12-03  
**Project:** 2ESDS  
**Branch:** `audit/grok-stage-5-deep-verification`  
**Applies with:** protocols #31, #34, #36, #38, #39 and report #40.  
**Purpose:** clarify the correct granularity of checks and reports. This is an execution/reporting clarification only; it does not change product scope, acceptance status, or authorization.

## 1. One logical work cycle, one consolidated report by default

Do not create a separate numbered Markdown report for every small check, command, file read, or repeated status lookup. That creates report noise, fragments evidence, increases maintenance cost, and makes the actual project state harder to understand.

Instead, group related checks that answer one coherent question or verify one logical work unit. Execute the full relevant check set, then publish one consolidated report containing a verification matrix.

Each matrix row must identify:
- check ID/name and the question it answers;
- exact source, file, commit, PR, CI run, device, or artifact examined;
- expected condition or acceptance criterion;
- observed result and concise evidence;
- status: VERIFIED / NOT VERIFIED / BLOCKED / NOT APPLICABLE (use project-defined meanings);
- any resulting dependency, risk, or next action.

Include a concise overall conclusion, but never let a summary hide a failed, missing, or contradictory individual check.

## 2. When a separate report is justified

Create a separate numbered report only when the result is independently significant, such as:
- a distinct audit or verification workstream with its own scope and evidence;
- a material owner decision, permission, or acceptance event;
- a substantial discrepancy or defect investigation;
- a completed logical phase whose evidence should remain independently reviewable;
- a new result that would otherwise make the consolidated report confusing or excessively large.

Do not split one coherent check set into multiple reports merely to increase the report count. Conversely, do not combine unrelated workstreams into one unreadable mega-report.

Number reports sequentially per published report, not per individual check. The verification matrix may contain any reasonable number of check rows.

## 3. Recursive continuation remains mandatory

After receiving any relevant new result, evidence, owner response, permission, commit, PR/CI update, or blocker resolution:
1. Verify the input and its primary source.
2. Re-read the current canonical context and only the governing sources needed for this workstream.
3. Classify the input correctly: evidence, decision, permission, proposal, or clarification.
4. Determine which checks are now relevant and group them into coherent work units.
5. Execute all useful checks already authorized; do not wait for another numbered task or a separate instruction to continue.
6. If a check reveals another logically implied and authorized check/action, perform it in the same recursive work cycle where practical.
7. Publish the consolidated report for that work unit and verify its GitHub readback and commit metadata.
8. Reassess whether another useful authorized work unit remains. If yes, continue; if not, stop with the exact blocker.

Continue until no meaningful, non-duplicative, logically justified action remains within current authorization. Do not stop merely because one report has been published.

## 4. Avoid duplicate audits; perform delta checks

Before repeating an audit, compare the proposed check set with the latest verified reports and source revisions.
- If the relevant source and evidence are unchanged, reuse the previous verified result and cite its report/source; do not repeat the same check without a reason.
- If a source changed, a new input arrived, a previous result was incomplete, or a contradiction appeared, perform a targeted delta check.
- If a prior report contains an unsupported claim or conflicts with a primary source, investigate and document the correction rather than copying the old conclusion.
- Clearly distinguish a fresh check from a carried-forward result.

## 5. Reconcile conflicting state before declaring a pause

Use the source-of-truth hierarchy in the project specification: actual GitHub state for code/PR/CI; owner-approved specifications and ADRs for requirements and decisions; latest canonical CURRENT_CONTEXT as the compact state map; historical reports and chat statements as history, not authority.

If report #40, an older uploaded context snapshot, a report on the audit branch, and CURRENT_CONTEXT on main differ, identify the exact conflicting claims and inspect the primary source that governs each claim. Do not silently choose one or copy a stale status forward.

Do not treat every missing device/runtime check as a universal blocker for all work. Determine whether that evidence is actually a prerequisite for the specific next action under the current approved gate. A missing runtime result may block a runtime acceptance claim while still allowing independent, authorized, read-only specification review or other work.

Likewise, do not infer acceptance, implementation permission, merge permission, or Stage 6/7 authorization from evidence alone. Follow the exact owner decision packet and current gate definitions. If a required owner decision or permission is missing, state precisely which one and continue unrelated authorized work.

## 6. Report publication and owner response

For each substantial logical work unit, publish one consolidated Markdown report in this audit branch unless Section 2 justifies a separate report. Re-open the exact report from GitHub, verify its contents, and verify the full 40-character commit SHA.

The owner-facing response must include:
- what logical work unit was completed;
- number of checks and a concise status summary;
- what was actually verified and what remains NOT VERIFIED/BLOCKED;
- direct URL to the GitHub report and a copyable direct link;
- full commit SHA and readback status;
- the next work unit being continued, or the exact blocker and minimum owner input.

Do not paste the full report into chat unless the owner asks. Do not claim publication, readback, testing, or PASS without direct evidence.

## 7. Authorization boundaries remain unchanged

This instruction authorizes only autonomous analysis, sequencing, read-only checks, verification, and reporting already permitted by existing project rules. It grants no new permission to change source code, development branches, PRs, merge/release state, canonical specifications, ADRs, CURRENT_CONTEXT.md, user files, Obsidian settings, plugin files, or data.json.

Continue to obey all owner constraints and stage gates. Stage 5 remains unaccepted unless the owner explicitly accepts it under the governing process. Stage 6/7 remain blocked until their required gates and separate explicit authorization are satisfied. ADR-002 must be accepted before production parser work. Preserve approved semantic IDs and groups; keep Palette and Background separate; do not add Light/Dark variants, table cell/row/column backgrounds, the 32 decorative Callouts, or `:::` syntax.

Do not claim always-on background monitoring. Resume when relevant information becomes available in an active session or through an actually accessible source/tool.

**This protocol clarifies efficient evidence/report organization and recursive continuation. It does not accept a stage, resolve a product gate, or grant implementation permissions.**