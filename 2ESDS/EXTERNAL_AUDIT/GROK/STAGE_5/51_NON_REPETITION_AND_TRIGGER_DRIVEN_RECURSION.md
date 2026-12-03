# 51 — Non-repetition, trigger-driven recursive execution, and final audit timing

**Date:** 2026-12-03  
**Repository:** MyFajr/TZ  
**Branch:** audit/grok-stage-5-deep-verification  
**Scope:** Operational clarification to the already adopted protocols #43, #47, #49, and #50. This document adds no product permission and changes no project gate.

## Objective

When a genuinely new trigger or result arrives, resume work immediately and continue through all logically dependent, currently authorized work without waiting for the owner to send another task number. Do not manufacture activity while the project is paused.

## 1. Treat completed work as closed

- Maintain a concise ledger of work packages and checks already completed, with their evidence and status.
- A successfully completed and accepted check is closed. Do not rerun it, repeat its analysis, or create another report about it merely to demonstrate activity.
- Do not reopen completed Stage 2 or Stage 4 work during ordinary development cycles.
- Do not rerun successful CI jobs, repeat PR reviews, or re-audit documentation when there is no relevant change.
- Revisit a previously completed result only when a specific new change, contradiction, failure, regression signal, or owner request directly makes that result relevant. State the exact reason and limit the scope to the affected area.
- Do not treat routine passage of time, a new task number, or an unrelated trigger as a reason to repeat completed work.

## 2. Scope checks to new work

- For each new trigger, identify only the unfinished work it actually enables and the dependencies directly affected by it.
- Inspect existing CI, PR, and documentation evidence read-only when needed to understand the new work. This means review existing evidence, not rerun workflows, reopen closed PRs, edit documentation, or repeat completed checks.
- Validate newly changed code and directly affected dependencies to the extent already authorized.
- Keep unrelated completed stages and successful results out of the active work queue.
- Do not start blocked packages until their exact required decision, evidence, and/or permission is present.

## 3. Immediate recursive continuation

For every new relevant input:
1. Record what arrived and classify it as evidence, owner decision, explicit permission, clarification, proposal, or blocker resolution.
2. Identify the exact work packages and gates affected.
3. Execute all newly enabled, unfinished, authorized tasks in dependency order. Parallelize only independent work where safe.
4. After each result, reassess downstream dependencies and immediately continue any further work that has become possible and is authorized.
5. Repeat this cycle until no useful authorized action remains.
6. Do not wait for another owner prompt or task number when the next action is already clear and permitted.

If no valid trigger or authorized unfinished action exists, remain paused and report that fact once; do not create artificial tasks or reports.

## 4. Full final audit happens once, after completion

Do not perform a full-project audit prematurely. After the plugin's implementation and assembly are declared complete by the owner, prepare one coordinated final verification covering the whole plugin: architecture, requirements, code, integration, compatibility, CI, PR state, documentation, and runtime/device behavior as applicable.

That final audit is a distinct completion gate. Until then, verify only new changes and their directly affected dependencies. Do not use this clause to reopen or repeat previously accepted stages during routine development.

## 5. GitHub reporting

- Publish a GitHub report for each materially meaningful new work cycle or independently significant result; do not publish reports for unchanged pauses or repeated completed work.
- Prefer one consolidated report per coordinated work package, with separate subsections and evidence for each included stream.
- Include: trigger received, scope enabled, actions actually performed, results and evidence, checks deliberately not repeated (with reason where relevant), remaining blockers, and next enabled actions.
- Read the report back from GitHub and verify its contents after publication.
- Include the full commit SHA. In the response to the owner, provide the report URL and full SHA, plus a copyable link.
- Never claim an action, test, readback, or PASS unless it actually occurred and was verified.

## 6. Preserve all existing authority boundaries

This clarification does not authorize source-code edits, branch changes, PR changes, merges, changes to user files, `data.json`, Obsidian settings, or any other protected action. It does not accept Stage 5, authorize Stage 6 or Stage 7, resolve D1/D2/D3, approve patches, or adopt ADR-002.

Continue to obey all existing project constraints and owner decisions. Evidence is not permission. A process instruction is not a product-gate approval.

## Acceptance requested

Acknowledge this operational clarification and apply it in future cycles. Do not create a new report solely to acknowledge it unless a materially meaningful result or action occurred. If no trigger is present, remain paused.
