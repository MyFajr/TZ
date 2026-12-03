# 52 — Dependency-aware batch execution, parallel workstreams, and autonomous continuation

**Date:** 2026-12-03  
**Repository:** MyFajr/TZ  
**Branch:** audit/grok-stage-5-deep-verification  
**Scope:** Additive execution-orchestration instruction. Apply together with protocols #43, #45, #47, #49, #50, and #51. This document does not change product requirements, acceptance gates, or owner permissions.

## Objective

Reduce owner-facing task fragmentation. Do not require the owner to send a separate instruction every few minutes for each small subtask. Organize the remaining work into coherent, larger execution packages, each containing multiple related tasks, and continue autonomously through all logically enabled work.

The goal is not to create one enormous unstructured task. The goal is to create a dependency-aware backlog and execute it in coordinated batches.

## 1. One coordinated backlog, not a stream of tiny assignments

Maintain one concise, current work-package ledger based on existing authoritative project records.

For each unfinished item, record:
- stable task/package identifier and concise outcome;
- status: READY, IN PROGRESS, BLOCKED, WAITING FOR OWNER, or DONE;
- dependencies and the exact condition that unlocks it;
- whether it can run in parallel with other work;
- permitted write scope and required permissions;
- expected evidence and Definition of Done;
- source document, decision, issue, PR, or commit that supports its status.

Reuse existing work packages and decisions. Do not create duplicate task IDs, duplicate reports, or new planning documents for work already adequately represented by protocols #45–#51.

## 2. Group tasks into execution batches (waves)

Group unfinished work into coherent batches, called execution waves.

A wave should:
- contain multiple tasks that contribute to one meaningful outcome;
- include all tasks that are currently READY and authorized, not only the first item in a list;
- place independent tasks in the same wave so they can proceed concurrently where safe;
- preserve prerequisite order for dependent tasks;
- define a clear completion condition and a consolidated report;
- leave blocked tasks visible in the ledger without allowing them to stall unrelated READY tasks.

Do not force unrelated work into one batch merely to make it look larger. Do not split one naturally connected outcome into many tiny owner-facing assignments.

## 3. Dependency-aware parallelism

Before starting a wave, build or update a simple dependency map.

Use these rules:
1. Independent research, read-only inspection, evidence collection, and separate analyses may run in parallel when their inputs are stable.
2. Independent implementation tasks may run in parallel only when write scopes do not overlap and the environment provides safe isolation (for example, separate worktrees/branches or equivalent isolated workspaces).
3. Tasks that modify the same files, depend on the same mutable state, or require another task's output must be serialized.
4. Integration, conflict resolution, and final verification of a batch happen after its parallel branches return.
5. If actual multi-agent delegation is unavailable, do not claim parallel execution. Execute a safe sequence or interleave independent read-only work and report the limitation honestly.
6. Never create competing commits or merge branches automatically merely to combine parallel work. Follow existing branch/PR and owner-approval rules.

Parallelism is a means to reduce elapsed time, not a reason to weaken review, tests, evidence, or architectural consistency.

## 4. Autonomous continuation after every result

When any result arrives—from a subtask, another agent, a tool, a CI event, a PR update, or the owner—do not stop at summarizing it.

Immediately:
1. classify the result as evidence, implementation output, owner decision, explicit permission, clarification, proposal, failure, or blocker resolution;
2. update the relevant package statuses and dependency map;
3. identify every unfinished task newly made READY;
4. start all newly enabled and authorized tasks, in parallel where safe and sequentially where required;
5. after each completed task, repeat the dependency assessment;
6. continue recursively until no useful authorized task remains.

Do not wait for the owner to send another task number when the next action is already clear and permitted. Do not ask the owner to relay an internal subtask result if the agent can access it directly.

If a task needs a new owner decision or permission, mark only that task WAITING FOR OWNER. Continue all unrelated READY work.

## 5. Owner interaction: batch questions and decisions

Do not interrupt the owner for every small uncertainty.

- Collect independent owner decisions into one concise decision request when they are genuinely ready to be decided together.
- Ask only questions that cannot be safely resolved from existing requirements or evidence.
- Keep proposals clearly separate from accepted decisions.
- Never infer permission from silence, an earlier unrelated approval, a technical recommendation, or the existence of a work package.
- If a decision blocks only one branch, continue the other branches.
- Present the owner with a small number of meaningful decision groups, not a sequence of fragmented messages.

## 6. Reporting: one consolidated GitHub report per meaningful wave

Publish one consolidated report to the designated audit branch for each materially meaningful execution wave, rather than one tiny report per subtask.

The report should include:
- wave identifier and overall objective;
- tasks included and why they belong together;
- which tasks ran in parallel and which were serialized, with the reason;
- results for each task and links to primary evidence;
- exact commits/PRs/CI runs where applicable;
- checks intentionally not repeated, with a short reason;
- blockers and owner decisions still required;
- newly unlocked work and the next execution wave;
- precise status labels; never overstate completion.

After publishing, read the report back from GitHub, verify the content, and record the full commit SHA. In the response to the owner, provide a short summary, the GitHub report URL, the full SHA, and a copyable link. Do not paste the full report into chat unless the owner asks.

If no meaningful result occurred, do not publish an empty report. If work is paused, retain the existing ledger and wait for a real trigger.

## 7. One-time backlog consolidation requested by this instruction

On receipt of this instruction, perform a bounded, read-only consolidation of the currently known unfinished backlog:

1. Read the existing authoritative work-package plan and operational protocols, especially #45–#51, plus the current authoritative project status and decision records.
2. Reuse existing packages such as WP-A through WP-F; do not rename or duplicate them unless the source records prove that a correction is necessary.
3. Identify which tasks are READY, BLOCKED, WAITING FOR OWNER, or already DONE based on existing evidence only.
4. Group the unfinished tasks into proposed execution waves and show their dependencies, parallelism opportunities, required owner decisions, and exact blockers.
5. Do not repeat Stage 2 or Stage 4 audits, re-run CI, repeat PR reviews, or re-check completed evidence. Read existing records only, except for a specific new contradiction or drift that directly affects the plan.
6. Do not execute blocked work or treat this planning request as permission to edit code, branches, PRs, merge commits, user files, `data.json`, or Obsidian settings.
7. Publish one concise GitHub report containing the consolidated wave plan, then read it back and provide its URL and full commit SHA to the owner.

This one-time consolidation is a planning task only. Once it is complete, future work should be trigger-driven and execution-oriented; do not repeatedly regenerate the same plan.

## 8. Non-negotiable project boundaries

All prior owner instructions and project constraints remain in force. In particular:
- No source-code, development-branch, PR, merge, user-file, `data.json`, or Obsidian-settings changes without the separate explicit permission required by the owner.
- Do not change approved semantic IDs, definitions, or groups.
- Keep Palette and Background separate.
- Do not introduce Light/Dark variants.
- Do not set table cell, row, or column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- Do not create a production parser before ADR-002 is accepted.
- Do not start Stage 5–7 implementation before the applicable prior-stage acceptance gates and explicit owner authorization.
- Do not repeat completed checks or perform the full comprehensive audit before the owner declares implementation and assembly complete. The full final audit is performed once, at the end, under protocol #51.

A result is not an approval. A proposed wave is not permission to execute its blocked tasks. Process autonomy never expands product authority.

## Acceptance

Acknowledge and apply this batching model. Complete the one-time read-only backlog consolidation described in section 7 and publish one verified GitHub report. Thereafter, group eligible work into meaningful waves and continue recursively without requiring the owner to issue a separate instruction for every subtask.