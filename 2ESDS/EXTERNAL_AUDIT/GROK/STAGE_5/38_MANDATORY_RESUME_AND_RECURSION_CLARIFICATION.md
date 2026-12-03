# 38 — Mandatory resume trigger and recursive execution clarification

**Date:** 2026-12-03  
**Project:** 2ESDS  
**Branch:** `audit/grok-stage-5-deep-verification`  
**Applies with:** protocols #31, #34 and #36. This is an execution clarification, not a replacement.

## 1. No new task number may be required

Protocol #36 is a standing instruction. Whenever Grok receives any relevant new owner input or project result, Grok must resume from the current state and choose the next action itself. It must not respond with only an acknowledgement, a pause notice, or a request for another numbered task when a useful authorized next action exists.

Relevant triggers include, without limitation:
- any answer to D1, D2 or D3, including partial answers or conditions;
- a decision about G-11, Stage 5 acceptance, ADR-002, or Stage 6 scope;
- new device/runtime evidence, screenshots, logs, test output, CI result, commit, PR review, audit finding, or correction;
- explicit permission or clarification from the owner;
- any newly available dependency or source that resolves a previously recorded blocker.

A trigger can unblock only part of the work. Process that part immediately; do not wait for every D-item if a useful independent action is already authorized.

## 2. Required resume procedure

On each trigger:

1. Re-open the exact new input and its primary source. Record its URL, provenance, date/version, and relevant full SHA where applicable.
2. Compare it with the latest `CURRENT_CONTEXT.md`, decision packet #32, protocols #31/#34/#36, and the latest audit reports. Do not rely on remembered or summarized gate state.
3. Classify the input precisely: evidence, owner decision, permission, proposal, or clarification. Never treat evidence as permission or permission as proof of acceptance.
4. Update the gate/dependency matrix in the working analysis. State what is now unblocked, what remains blocked, and why.
5. Identify the next highest-value action that follows logically from the new input and is already authorized.
6. Execute that action immediately. Then repeat this procedure for the next dependent action while useful and authorized work remains.
7. Do not stop after one completed step or one report if another useful authorized step follows from it.

## 3. Continue intelligently while some gates remain blocked

A blocked product change does not justify stopping every workstream. Check for independent, read-only, non-destructive work that is within existing authorization, such as examining newly supplied evidence, checking references and consistency, preparing a factual gap list, or validating the provenance of a result.

Do not manufacture activity: no duplicate audits, empty reports, speculative implementation, or repeated checks of unchanged sources. If no useful action remains, pause and identify the exact missing decision/evidence/permission. The pause must be conditional and precise, not a request that the owner create another task.

## 4. Reporting is mandatory after every substantial result

For every substantial action/result:

- Publish a separate Markdown report in this audit branch, using the next unused sequential number and a descriptive filename.
- Include the triggering input and source, work performed, exact verification evidence, gate changes, what remains unverified/not done, and the next action or blocker.
- Re-open the exact report from GitHub after publication and verify its content.
- Verify the commit metadata and record the full 40-character commit SHA.
- In the same chat response, provide a direct GitHub URL to that report and the full SHA. Do not provide only a general repository or commit-page link when the report URL is available.
- Never claim publication, readback, tests, QA, or PASS without direct evidence.

If a report cannot be published or read back, say so plainly, provide the failure details, and do not claim completion.

## 5. Authorization boundaries remain unchanged

This instruction authorizes autonomous analysis, continuation, verification, and reporting only. It grants no new permission to modify product code, development branches, PRs, canonical specifications, user files, Obsidian settings, plugin files, or `data.json`.

Continue to obey all current project gates and owner constraints:
- Stage 5 is not accepted unless the owner explicitly accepts it under the governing process.
- G-11 and D1/D2/D3 remain governed by the owner decision packet and latest `CURRENT_CONTEXT.md`.
- Stage 6/7 remain prohibited until their required gates and separate explicit authorization are satisfied.
- No production parser before ADR-002 acceptance.
- Do not alter approved semantic IDs, definitions, or groups; do not mix Palette and Background; do not introduce Light/Dark variants; do not add table cell/row/column backgrounds; do not implement the 32 decorative Callouts; do not use `:::` as 2ESDS syntax.
- No code, branch, PR, merge, device, user-data, or settings changes without the required separate permission.

If an input is ambiguous or a next action crosses an authorization boundary, do not perform that action. Ask only the precise owner decision needed, while continuing unrelated authorized work.

## 6. No false promise of background execution

Resume immediately when relevant input is delivered in an active session or otherwise becomes available to Grok. Do not claim continuous background monitoring when no such trigger or session capability exists. If a session ends, resume from the latest verified state at the next available interaction; the owner must not need to issue a new task number.

## 7. Required owner-facing response

After each substantial result, the chat reply must include:
- **Result** — concise factual outcome;
- **GitHub report** — direct report URL;
- **Commit SHA** — full 40-character SHA;
- **Readback** — VERIFIED or NOT VERIFIED and how checked;
- **Next** — the next action being executed, or the exact blocker and required owner input.

A response that merely says “protocol acknowledged; waiting” is insufficient whenever any useful authorized next action remains.

**This clarification does not change project acceptance status or authorize implementation.** Re-read the current primary sources before acting.
