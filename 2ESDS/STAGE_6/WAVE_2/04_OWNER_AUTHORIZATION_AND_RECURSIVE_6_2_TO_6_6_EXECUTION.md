# Owner authorization — autonomous Stage 6.2–6.6 execution

**Date:** 2026-12-04  
**Owner decision:** Stage 6.1 ACCEPTED. The owner now explicitly authorizes implementation of **Stage 6.2, 6.3, 6.4, 6.5 and 6.6 as one autonomous batch**, using the master execution package below.  
**Master package:** [03_MASTER_6_2_TO_6_6_EXECUTION_PACKAGE.md](./03_MASTER_6_2_TO_6_6_EXECUTION_PACKAGE.md)  
**Preparation evidence:** [GROK_STAGE_6_WAVE2_PREPARATION_REPORT.md](../EXTERNAL_AUDIT/GROK_STAGE_6_WAVE2_PREPARATION_REPORT.md)

## 1. Authorization and implementation baseline

This document is the owner's explicit batch authorization. Do not stop merely to ask for a second authorization for 6.2, 6.3, 6.4, 6.5 or 6.6.

Before writing code:
1. Re-read the current Stage 6 specification files 6.2–6.6, the master package, Stage 5 §29.1 and relevant architecture/acceptance records.
2. Verify the current code repository state and the exact implementation tip. The preparation report records `feature/stage-6-ui-foundation` at `dd78a96a1215ed8312b1cf9fba86cca7f39b6d41`; verify this still matches before proceeding.
3. Create and use one isolated implementation branch named `feature/stage-6-2-to-6-6` from the verified accepted 6.1 tip. Branch creation and commits on this dedicated branch are explicitly authorized by this task. Do not rewrite or force-push existing branches.
4. Preserve the accepted 6.1 baseline; do not amend its commits.

## 2. Required autonomous sequence

Execute the full batch without waiting for the owner between substages:

- **6.2 Navigation** — implement and verify its own contracts first.
- **6.3 Catalogs** — implement after 6.2 navigation destinations/contracts are stable.
- **6.4 Actions, Preview and Feedback** and **6.5 Editors** — work in parallel only where file ownership and contracts are genuinely disjoint; otherwise serialize. Freeze shared Action ID, capability and feedback contracts before dependent implementation.
- **6.6 Selection & Bulk** — implement after the 6.3 query-snapshot/catalog contract is stable and integrate with the approved action registry.

Keep the boundaries, requirements, dependencies and definitions of done of all five substages distinct. “One batch” means one owner authorization and one autonomous execution flow, not one blended implementation.

## 3. Mandatory recursive continuation loop

After **every meaningful result** (completed task, test run, review finding, CI result, interface change, defect fix or newly unblocked dependency), immediately:

1. Record the evidence and status in the working task ledger/report.
2. Re-evaluate all unfinished tasks in 6.2–6.6 against dependencies, owner constraints and available evidence.
3. Select every task that is READY, authorized and within scope; continue it in the same execution session without asking the owner to send another task.
4. If a finding reveals a defect, fix it when the correction is within the approved scope, add/adjust regression tests, and rerun all affected checks.
5. After a fix or new result, repeat this loop. Continue until no authorized READY task remains, all 6.2–6.6 code-level DoD criteria are met, or a genuine stop condition below is reached.
6. A blocked task does not automatically stop independent work. Record its blocker and continue all other tasks whose dependencies are satisfied.
7. Do not wait for a chat reply, a new prompt, or owner confirmation for decisions already settled by the canonical specifications and this authorization.

This is recursive continuation within the current available execution session; it does not imply perpetual background execution, scheduled wake-ups, or work after the session/tool execution ends.

## 4. Per-substage evidence and reporting

For **each** of 6.2, 6.3, 6.4, 6.5 and 6.6, maintain a separate report section containing:
- scope and specification references;
- implementation commits and exact tested SHA;
- changed files and architectural boundaries;
- tests added/changed and exact commands/results;
- CI run links and status;
- defects found, fixes made and regression evidence;
- VERIFIED / NOT VERIFIED / NOT MEASURED distinctions;
- remaining blockers and explicit DoD disposition.

Publish a progress report to GitHub after each substage reaches a meaningful checkpoint, then continue autonomously. At the end, publish one consolidated report at:
`2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_EXECUTION_REPORT.md`

Read back every report after publication. Then update and read back `2ESDS/CURRENT_CONTEXT.md` and `2ESDS/CONTEXT_CHANGELOG.md`. The final report must link all per-substage evidence and identify the final code branch/HEAD and CI.

## 5. Stop conditions

Stop and report a concrete blocker only when:
- a required product/architecture decision is genuinely absent from the accepted specifications and cannot be safely inferred;
- a dependency or contract conflict cannot be resolved within the approved scope;
- a Palette/Background boundary or other owner invariant would be violated;
- required permissions/tools are unavailable;
- a task requires real device/host interaction that cannot be performed in the available environment;
- continuing would enter Stage 6.7, Stage 7, or another explicitly excluded scope.

When blocked, do not discard progress: publish evidence, state the precise decision/evidence needed, and continue any independent READY work. Never invent PASS or claim unperformed runtime/device QA.

## 6. Non-negotiable project constraints

- Vanilla TypeScript + native Obsidian API; no React/Vue or new state/DI framework without separate owner approval.
- Keep Palette and Background strictly separate: models, repositories, validators, UI surfaces, selection scopes and actions.
- Do not change the approved 30 Semantic IDs, their definitions or groups.
- No Light/Dark variants; preserve the fixed AMOLED UI contract.
- No table cell/row/column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- Do not create a production parser or CM6 semantic decorations before ADR-002 is accepted.
- No Stage 7 durable persistence, CRUD/storage implementation, migrations or import/export. Use only in-memory/fixture adapters if the 6.2–6.6 contracts require them.
- Do not touch user vault files, `data.json`, the installed plugin folder or Obsidian settings.
- Do not add dependencies or change package/build configuration unless an explicit requirement is demonstrated and separately approved.
- Do not create or merge a PR, merge branches, change the default branch, rewrite history or force-push.
- Do not begin **Stage 6.7**. It remains a separate final integration/QA/acceptance phase after 6.2–6.6 and requires its own owner authorization.
- Do not begin Stage 7.

## 7. Chat response contract

The owner does not want implementation details in chat. After the autonomous batch reaches its stopping point:
- publish the consolidated report and all required context updates on GitHub;
- read them back and verify the exact URLs/SHAs;
- respond in chat with **only** the GitHub report link, the full report-publication commit SHA, and the CURRENT_CONTEXT link (plus a separate per-substage link only if needed to access evidence).
- Do not paste report details, summaries, logs or code into chat.

**Execution rule:** start now. The owner has accepted 6.1 and explicitly authorized the complete 6.2–6.6 batch in this document. Do not stop at the preparation stage.
