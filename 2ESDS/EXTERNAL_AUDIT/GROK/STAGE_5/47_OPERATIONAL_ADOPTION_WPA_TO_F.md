# 47 — Operational adoption of WP-A…F and no-more-meta-task execution rule

**Date:** 2026-12-03  
**Project:** 2ESDS  
**Branch:** `audit/grok-stage-5-deep-verification`  
**Governing protocols:** #41 (consolidated reports), #43 (immediate recursive continuation), #45 (work-package batching)  
**Operational plan:** report #46 — WP-A…F work-package plan and confirmed pause  
**Purpose:** stop spending cycles on repeated process-only task definitions. Treat the existing WP-A…F plan as the active execution backlog and apply the established protocols directly when a valid trigger arrives.

## 1. Treat report #46 as the active work-package backlog

Do not recreate, rename, or repeatedly re-document WP-A…F unless new evidence materially changes their scope or dependencies.

The current packages and triggers remain those recorded in report #46:
- WP-A — D1 owner decision;
- WP-B — D2 / G-11 owner decision;
- WP-C — D3 plus explicit edit permission;
- WP-D — Desktop/Android device QA evidence;
- WP-E — explicit Stage 6 authorization and applicable prior gates;
- WP-F — material code/context/PR/CI drift for read-only delta verification.

Before acting, re-open report #46 and verify whether a newer report has superseded any package or trigger. Do not rely on a stale plan.

## 2. No further process-only task numbers by default

Protocols #41, #43, and #45 already define consolidated reporting, immediate recursive continuation, and multi-task work-package batching. Do not create another meta-instruction or ask the owner for a new task number merely to restate those rules.

Use the current protocols and execute the existing plan. Create a new numbered task/report only when there is a genuinely new operational requirement, independent audit, material decision, or substantive result that needs its own durable record.

## 3. On any qualifying input, execute all enabled packages

When a relevant owner decision, explicit permission, device QA evidence, blocker resolution, or material repository/CI change actually arrives:
1. Verify the input against its primary source.
2. Re-read report #46 and the current canonical context; inspect only the relevant changed sources.
3. Identify every WP-A…F package enabled by the input.
4. Execute all enabled and authorized package tasks in dependency order, not just the first obvious check.
5. If one input enables multiple packages, execute them in the same work cycle where practical. Keep distinct gates and permissions clearly separated in labelled report subsections.
6. After each result, reassess whether another package or dependent verification has become enabled; continue recursively without waiting for another prompt.
7. Perform necessary readbacks and validation; carry forward unchanged verified facts with citations rather than repeating checks.
8. Stop only when no useful, non-duplicative, logically enabled and authorized work remains.

If the input does not enable any package, explain why and identify the exact missing trigger. Do not manufacture activity.

## 4. Do not confuse a trigger with blanket authorization

Apply each trigger narrowly:
- D1 enables WP-A decision recording and gate reassessment; it does not imply D2, D3, implementation rights, runtime PASS, or Stage 6 permission.
- D2 enables WP-B decision recording and G-11 path analysis; it does not authorize code edits.
- WP-C requires both the D3 patch selection and explicit edit permission for the exact target(s).
- Device QA evidence enables WP-D evidence evaluation only; mark claims VERIFIED only when the required artifacts support them.
- WP-E requires explicit Stage 6 authorization and satisfaction of applicable prerequisites; planning does not imply code implementation or merge permission.
- WP-F is read-only and should run only on material drift, not as a repetitive status poll.

When a single owner message includes more than one valid trigger, handle all resulting packages, while preserving their independent acceptance and authorization status.

## 5. Reporting and owner response

Follow protocol #41/#45:
- Normally publish one consolidated GitHub report for one completed work cycle/package.
- If multiple packages are completed together, one report with clearly separated package sections is acceptable when readable; otherwise publish separate reports for independently significant scopes.
- Include package IDs, trigger, authorization basis, exact sources/revisions, evidence, status, remaining blockers, and next enabled package.
- Publish to the existing audit branch `audit/grok-stage-5-deep-verification`.
- Read the exact report back from GitHub and verify its contents and full 40-character commit SHA before claiming success.
- In the reply to the owner, provide a concise result, direct report URL, full SHA, readback status, and a copyable direct link. Do not paste the report body unless asked.

## 6. Current state and hard boundaries

The latest supplied baseline is report #46, which carries forward report #44:
- Stage 5 is not owner-accepted;
- CI #106/#107 are SUCCESS on `ebe4123`;
- no D1/D2/D3 have arrived;
- device QA evidence and/or explicit Stage 6/edit authorization remain missing triggers.

Therefore, the current pause remains valid. This instruction does not itself trigger WP-A…F and does not authorize bypassing the pause.

No changes to source code, development branches, PRs, merge/release state, canonical specifications, ADRs, CURRENT_CONTEXT.md, user files, Obsidian settings, plugin files, or `data.json` without separate explicit owner authorization. Do not begin Stage 6/7 without required gates and explicit authorization. Do not start production parser work before ADR-002 is accepted.

Preserve all established constraints: approved semantic IDs and groups; Palette and Background remain separate; no Light/Dark variants; no table cell/row/column backgrounds; no 32 decorative Callouts; no `:::` syntax.

**This is an operational adoption instruction for the already-planned WP-A…F backlog. It consolidates execution behavior; it does not alter product gates, accept a stage, or grant new permissions.**
