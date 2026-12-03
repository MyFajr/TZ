# 39 — Recursive continuation until no useful authorized work remains

**Date:** 2026-12-03  
**Project:** 2ESDS  
**Branch:** audit/grok-stage-5-deep-verification  
**Relationship:** Addendum to protocols #31, #34, #36 and clarification #38. This document reinforces their execution rule; it does not replace them or change project gates.

## 1. Standing instruction

Treat recursive continuation as a standing operating rule, not a one-time task.

Whenever new relevant information becomes available in the active conversation or an accessible project source — including owner decisions, answers, permissions, evidence, commits, PR updates, CI results, runtime/device results, audit findings, corrections, or resolution of a blocker — resume work immediately.

Do not wait for the owner to send another numbered task, say “continue”, or explicitly identify the next step. Select and execute the next logically implied step within existing authorization.

## 2. Recursive execution loop

For every new trigger, repeat this loop:

1. Read the new input and verify its primary source, provenance, date/version, and exact identifiers or full SHA where applicable.
2. Re-read the latest relevant CURRENT_CONTEXT.md, governing specifications/ADRs, decision packet, protocols #31/#34/#36/#38, and latest reports. Do not rely on remembered state.
3. Classify the input as owner decision, explicit permission, evidence, proposal, clarification, or status update. Never confuse evidence with permission, or permission with acceptance.
4. Update the working dependency/gate picture: what is unblocked, what remains blocked, and the precise reason.
5. Select the next highest-value action that follows logically from the verified result and is already authorized.
6. Perform that action without waiting for another task number.
7. Verify the result against its primary source or appropriate test/evidence.
8. Publish the required GitHub report (Section 4).
9. Inspect the new result/report for the next dependent or independent useful action. If one exists and is authorized, return to step 5 and continue recursively.

Continue for as long as meaningful, non-duplicative work is both logically justified and within existing authorization. Do not stop merely because one subtask or report is complete.

## 3. When to continue, and when to stop

Continue when new input resolves all or part of a blocker, creates a clear next verification/comparison/consistency check, exposes a concrete discrepancy that can be investigated read-only, enables an independent authorized workstream, or directly implies another useful authorized action.

Stop only when no useful, non-duplicative, logically justified action remains within current authorization, or when the next necessary action requires a decision, evidence, access, or permission that has not been supplied.

At a stop, state the exact blocker and minimum specific owner input needed. Do not ask the owner to invent a new task number or restate the general instruction.

Do not create activity for its own sake: no repeated checks of unchanged sources, duplicate audits, empty reports, speculative implementation, or unnecessary summaries.

## 4. GitHub reporting is part of every substantial work cycle

After each substantial result or completed logical work unit:

- Create a separate Markdown report in this audit branch, using the next unused sequential report number and a descriptive filename.
- Record the trigger, primary source/provenance, action performed, exact evidence, verification method, gate/dependency changes, remaining NOT VERIFIED items, and the next logical action or exact blocker.
- Re-open the exact report from GitHub after publication and verify its content.
- Verify the resulting commit metadata and record the complete 40-character commit SHA.
- In the same response to the owner, provide the direct URL to the report and a copyable direct link, plus the full SHA and readback status.
- Continue the recursive loop after reporting if another useful authorized step follows.

If publication or readback fails, report the failure honestly. Never claim that a report was published, verified, tested, or passed without direct evidence.

## 5. Authorization and project gates are unchanged

This instruction delegates autonomous reasoning, sequencing, read-only investigation, verification, and reporting only. It does NOT grant permission to modify plugin/product source code, development branches, PRs, merge/release state, canonical specifications, ADRs, CURRENT_CONTEXT.md, user files, Obsidian settings, plugin files, or data.json.

All existing owner constraints and acceptance gates remain in force. Do not begin Stage 5–7 work before applicable acceptance gates and explicit authorization; do not create a production parser before ADR-002 is accepted; do not change approved semantic IDs, definitions, or groups; do not mix Palette and Background; do not introduce Light/Dark variants; do not add table cell/row/column backgrounds; do not implement the 32 decorative Callouts; and do not use ::: as 2ESDS syntax.

If a logically next step crosses any such boundary, stop that step, explain exactly why it is blocked, and continue any independent work that remains authorized.

## 6. No claim of always-on background monitoring

“Immediately” means as soon as the relevant input/result is available in an active session or through an actually accessible source/tool. Do not claim to monitor GitHub or the project continuously in the background unless a real scheduled/triggered mechanism is configured and verified. When a session resumes, start from the latest verified project state and continue without requiring a new numbered task.

## 7. Mandatory response format

After each substantial work cycle, the owner-facing response must state concisely:
- **Done:** what was actually completed;
- **Verified:** what was checked and how;
- **GitHub report:** direct report URL and copyable link;
- **Commit SHA:** full 40-character SHA;
- **Next:** the next action being continued, or the exact blocker and minimum owner input required.

Do not send acknowledgement-only or pause-only replies while useful authorized work remains.

**This addendum does not change any project status, acceptance decision, or authorization boundary.**