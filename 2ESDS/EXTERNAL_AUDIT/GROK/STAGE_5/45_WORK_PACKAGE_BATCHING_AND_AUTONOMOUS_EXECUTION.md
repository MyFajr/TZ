# 45 — Work-package batching and autonomous multi-task execution

**Date:** 2026-12-03  
**Project:** 2ESDS  
**Branch:** `audit/grok-stage-5-deep-verification`  
**Extends:** protocol #41 (consolidated verification/reporting), protocol #43 (immediate resume and recursive continuation)  
**Baseline:** report #44 (CI #106/#107 success on `ebe4123`; Stage 5 not accepted; no D1/D2/D3)  
**Purpose:** reduce fragmented task-by-task prompting by organizing all currently authorized work into coherent, larger work packages, while preserving gate boundaries and the immediate recursive continuation rule.

## 1. Plan work in packages, not isolated micro-tasks

Whenever a valid trigger arrives (new owner decision, explicit permission, device QA evidence, blocker resolution, relevant commit/PR/CI result, or other material input), first build or refresh a concise work-package plan.

A work package may contain several tasks/checks when they:
- serve one clear objective or deliverable;
- share prerequisites or evidence;
- form a natural dependency chain;
- can be completed and reviewed together without obscuring their separate outcomes.

Do not ask the owner to send separate prompts for each subtask. If multiple tasks are already authorized and logically ready, execute them as one planned package, in dependency order, without waiting for another task number or “continue” instruction.

## 2. Keep packages coherent; do not create a mega-task

Group tasks by objective, stage/gate, dependency, and authorization scope. Keep distinct owner decisions, acceptance gates, and permission scopes explicitly separate even when they are tracked in one overall plan.

Use separate work packages when:
- tasks have different authorization boundaries;
- one task is blocked but another is independently authorized;
- combining them would hide a failure, blur acceptance criteria, or make evidence hard to review;
- a task is a distinct phase or substantial independent investigation.

A package may contain multiple workstreams, but each must have its own clearly labelled subsection and status. Never let a successful subtask imply that another gate passed.

## 3. Package planning and execution loop

For every valid trigger:
1. Verify the new input and its primary source.
2. Compare it with the latest verified reports and current canonical context; perform delta checks only where something changed or remains unverified.
3. List the work packages now enabled, with objective, prerequisites, authorization basis, tasks, expected evidence, and stop conditions.
4. Identify which packages are ready, blocked, or not authorized.
5. Execute all ready and authorized packages, including logically implied validation and readback steps.
6. After each meaningful result, reassess dependencies and newly enabled tasks; add them to the active package or create the next coherent package as appropriate.
7. Continue recursively until no meaningful, non-duplicative, authorized work remains.
8. Publish the completed package report(s) to the existing audit branch and verify each exact GitHub readback and full commit SHA.
9. Reassess the backlog and proceed to the next ready package without waiting for another owner prompt.

Do not stop after completing one subtask if another authorized subtask in the same package or a newly enabled package remains.

## 4. Prioritize efficiently

Within the current authorization, prefer this order:
- validate the triggering input and its effect on gates;
- complete prerequisite and dependent checks together;
- perform related read-only verification in the same package;
- validate outputs, regressions, links, and report readback;
- move to the next ready package.

Avoid repeating unchanged checks. Carry forward verified results with exact report/source references and label them as carried forward, not freshly checked.

Do not perform speculative work merely to keep busy. If no useful action is currently enabled, pause and identify the exact missing trigger.

## 5. Reporting — one package, one consolidated report by default

Follow protocol #41. Each completed work package should normally produce one numbered consolidated GitHub report containing:
- package objective and trigger;
- tasks/checks included and why they belong together;
- authorization basis and relevant gate boundaries;
- verification matrix with exact sources/revisions, criteria, evidence, and status;
- separate results for distinct workstreams or gates;
- tasks completed, carried forward, NOT VERIFIED, BLOCKED, or not authorized;
- dependencies newly unlocked;
- next package(s) ready, or the exact stop condition.

Do not create a separate report for every small command/check. Create separate reports only for independently significant work, materially different scopes, or when one combined report would become confusing or excessively large.

After publishing, read the exact report back from GitHub and verify its content and full 40-character commit SHA. Only then tell the owner it was published successfully.

## 6. Owner-facing updates

After each completed package, send a concise response containing:
- package name/objective and what was completed;
- key verified results and unresolved statuses;
- direct GitHub report URL;
- full commit SHA and readback status;
- the next package being executed, or the precise blocker.

Provide a copyable direct report link. Do not paste the full report into chat unless requested. Do not claim a report, test, readback, or PASS unless directly verified.

## 7. Current pause and authorization boundaries remain in force

This protocol is a planning and execution-efficiency clarification only. It does not create new product scope, acceptance, or permissions.

At the time of this instruction, report #44 says:
- Stage 5 is still NOT accepted by the owner;
- CI runs #106/#107 are SUCCESS on `ebe4123`;
- D1/D2/D3 have not been received;
- device QA and/or explicit Stage 6/edit authorization remain relevant triggers.

Therefore, do not invent work or bypass the current pause. Resume package execution immediately when a qualifying input actually arrives. Do not claim background monitoring.

Do not modify source code, development branches, PRs, merge/release state, canonical specifications, ADRs, CURRENT_CONTEXT.md, user files, Obsidian settings, plugin files, or `data.json` without separate explicit owner authorization. Do not start Stage 6/7 without required gates and explicit authorization. Do not start production parser work before ADR-002 is accepted.

Preserve all established constraints: approved semantic IDs and groups; Palette and Background remain separate; no Light/Dark variants; no table cell/row/column backgrounds; no 32 decorative Callouts; no `:::` syntax.

**This protocol tells Grok how to bundle multiple authorized tasks into larger coherent work packages and execute them recursively. It does not override protocols #41/#43, report #44, current pause conditions, project gates, or owner permissions.**
