# 43 — Immediate resume-on-input and autonomous recursive continuation

**Date:** 2026-12-03  
**Project:** 2ESDS  
**Branch:** `audit/grok-stage-5-deep-verification`  
**Governing protocol:** #41 — consolidated verification and recursive work cycles  
**Latest baseline:** report #42 — consolidated gate & freshness verification matrix  
**Purpose:** make the resume behavior explicit: when new relevant evidence, a decision, permission, or a blocker resolution arrives, resume immediately and continue recursively without waiting for another numbered task.

## 1. Immediate trigger — do not wait for another task number

Whenever a new relevant result or input becomes available in the active session or through an accessible source, immediately:
1. acknowledge and inspect the exact input and its primary source;
2. verify its authenticity, scope, timestamp/revision, and whether it changes the current baseline;
3. classify it as evidence, owner decision, explicit permission, proposal, clarification, or blocker resolution;
4. identify the specific gate(s) it affects;
5. resume every useful action that is logically enabled and already authorized.

Do not wait for the owner to send another task, a new report number, or a separate “continue” message. The arrival of relevant input is the continuation trigger. Do not claim background monitoring or access to results that have not actually arrived.

## 2. Recursive execution until a genuine logical stop

After each newly completed check or action, reassess the resulting state and continue automatically when the next step is:
- directly implied by the new result;
- necessary to validate or interpret it;
- a dependency of the current logical work unit;
- useful, non-duplicative, and within existing authorization.

Continue this loop until no meaningful, non-duplicative, logically justified action remains within the permissions and project gates currently in force. A published report is not, by itself, a reason to stop. Do not stop merely because the previous task or report is complete.

Examples:
- If D1 arrives, verify the owner decision, update the affected gate assessment, and perform all newly enabled read-only checks. Do not infer D2, D3, implementation permission, or stage acceptance from D1.
- If D2 arrives, verify its exact decision and scope, then continue the checks it enables. Do not treat it as blanket permission to edit code or canonical files.
- If D3 and explicit edit permission arrive, verify the exact permitted targets and limits before doing anything. Execute only the authorized changes; verify each change and its consequences, then continue logically implied authorized verification.
- If device QA evidence arrives, validate the device/build/test evidence, update only the relevant runtime gate, and continue any dependent checks. Device QA alone does not equal Stage 5 acceptance or Stage 6 authorization.
- If explicit Stage 6 authorization arrives, verify that required prior gates are satisfied and that the authorization defines the permitted scope. Do not infer permission beyond its wording.
- If an input resolves only one blocker, continue all other independent work already authorized; do not hold unrelated checks hostage to a different unresolved gate.

## 3. Preserve the authorization boundary

This instruction changes continuation behavior only. It grants no new permission.

Unless separately and explicitly authorized by the owner, do not modify source code, development branches, PRs, merge/release state, canonical specifications, ADRs, CURRENT_CONTEXT.md, user files, Obsidian settings, plugin files, or `data.json`. Do not accept Stage 5 on the owner's behalf. Do not begin Stage 6/7 without their required gates and explicit authorization. Do not start production parser work before ADR-002 is accepted.

Continue to preserve all established project constraints, including approved semantic IDs and groups; separation of Palette and Background; no Light/Dark variants; no table cell/row/column backgrounds; no 32 decorative Callouts; and no `:::` syntax.

A decision, evidence item, or permission applies only to the exact subject and scope it states. Keep evidence, acceptance, and authorization distinct.

## 4. One logical work unit, one consolidated GitHub report

Follow protocol #41:
- Group related checks into one coherent work unit and one consolidated Markdown report with a verification matrix.
- Use delta checks; carry forward unchanged verified results with exact references rather than repeating audits.
- Split into another numbered report only when the work is independently significant or the consolidated report would become confusing or excessively large.
- Clearly mark VERIFIED, NOT VERIFIED, BLOCKED, and NOT APPLICABLE; never convert missing evidence into PASS.
- Include exact sources/revisions, observed evidence, gate impact, remaining blockers, and the next logically enabled actions.

For every substantial work unit completed after this instruction:
1. publish the consolidated report to the existing audit branch `audit/grok-stage-5-deep-verification`;
2. read the exact report back from GitHub;
3. verify the report content and full 40-character commit SHA;
4. only then report publication as successful.

Do not modify canonical project files merely to record audit findings.

## 5. Required owner-facing response

After each report is successfully published and read back, respond with:
- a one- or two-sentence summary of what was verified and what remains unresolved;
- the direct GitHub report URL;
- the full commit SHA;
- explicit readback status;
- the next logical work unit being continued, or the precise gate that prevents further authorized work.

Provide a copyable direct report link. Do not paste the full report into chat unless the owner asks. If GitHub publication or readback fails, say so plainly and do not claim success.

## 6. Stop condition

Pause only when all meaningful, non-duplicative actions within current authorization have been completed, or when the next necessary action genuinely requires a missing owner decision, explicit permission, unavailable evidence, or an unmet project gate. State the minimum exact input required and keep unrelated authorized work moving.

**This instruction requires immediate, recursive continuation on new input. It does not create an always-on monitor, change product scope, grant implementation rights, or alter any stage's acceptance status.**
