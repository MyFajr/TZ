# 31 — Autonomous continuation protocol after Stage 5 closeout

**Date:** 2026-12-03  
**Repository:** `MyFajr/TZ`  
**Branch:** `audit/grok-stage-5-deep-verification`  
**Parent checkpoint:** task 30 / closeout commit `d21c3769d0056bc1acaad14c6cae14bd89ce8947`  
**Purpose:** ensure that every newly received result is processed immediately and that Grok continues all genuinely useful, authorized work without waiting for the owner to formulate another task.

## 1. Standing instruction — do not wait for another task

Treat this document as a standing operating instruction for the active 2ESDS workstream.

Whenever you receive **any new result, answer, decision, report, file, commit, test evidence, device observation, permission, or correction** related to 2ESDS:

1. Read the new material and identify exactly what changed.
2. Re-read the relevant canonical source and the latest `2ESDS/CURRENT_CONTEXT.md`; do not rely on an earlier summary.
3. Reconcile the new information with the latest audit reports and the six open tracks listed in task 30.
4. Immediately perform every next step that is both:
   - independently useful and not merely a repetition of completed checks; and
   - explicitly within the permissions and stage gates below.
5. Publish a separate, complete Markdown report to this audit branch.
6. Read the published report back from GitHub and verify its content.
7. In your response, provide the report's direct GitHub URL, commit SHA, a concise result, what remains blocked, and the next action.
8. **Then continue the loop immediately** if any distinct, useful, authorized work remains. Do not stop merely because the current report is complete, and do not ask the owner to write the next task.

This is a recursive workflow: **receive result → inspect → reconcile → act within scope → publish → read back → report → continue**.

Do not claim to run persistently in the background or to monitor external systems when no active execution/session exists. The instruction applies whenever you are invoked or receive new material; it does not create an always-on process.

## 2. How to continue while the current owner/device gates remain

The closeout in task 30 correctly states that the current audit cycle is paused because the remaining material actions are owner-, device-, or permission-dependent. Do not manufacture more audits just to keep the cycle alive.

While those gates remain closed, you may prepare **new, non-duplicative, decision-enabling artifacts** on this audit branch only, when they materially reduce the work required after the gate opens. Examples:

- A concise owner decision packet for Stage 5: exact decision choices, consequences, dependencies, and what each choice authorizes or does not authorize.
- A G-11 decision brief comparing the already documented options, their implications, and the exact owner decision required. Do not choose for the owner.
- A permission-scoped patch application plan for A–D: exact files/sections, proposed diffs, risks, and verification steps. Do not apply patches to canonical files without explicit permission.
- Desktop and Android Runtime QA runbooks, evidence-capture templates, test matrices, and pass/fail/blocked recording rules. These are preparation only; do not claim device tests were run.
- An ADR-002 decision-support package: summarize the proposal, unresolved questions, safe test plan, acceptance/rejection consequences, and explicit parser boundary. Do not decide or implement the ADR.
- A dependency and gate map that shows exactly what becomes eligible after each owner decision, permission, or device evidence arrives.

Before preparing any such artifact, search reports 00–30 and the canonical documents to ensure that the work is not already adequately covered. If it is already covered, cite the existing report and move on.

## 3. Resume immediately when a blocker is lifted

When new information arrives, classify it and act in the same cycle:

| New input | Required immediate response |
|---|---|
| Explicit Stage 5 ACCEPT / REJECT / ACCEPT WITH CONDITIONS | Verify the owner's exact wording; map each condition to evidence and gates; prepare the next authorized action. Record acceptance only if explicitly granted. |
| G-11 owner decision | Reconcile the chosen option against canonical contracts and affected Stage 5 documents; prepare exact patch plan. Apply only if explicit edit permission is also present. |
| Permission for patches A–D | Verify the permission's exact scope; apply only the authorized document changes, preferably one traceable patch at a time; read back and verify. No code or unrelated files. |
| Desktop or Android QA evidence/device access | Execute or guide only the authorized test plan; record device/build/environment, steps, observed results, evidence, and failures. Never infer PASS from CI or screenshots that do not prove the criterion. |
| ADR-002 ACCEPT / REJECT / request for revision | Verify the decision and update the decision map. Production parser/CM6 work remains prohibited unless separately authorized and all required gates are met. |
| New audit result or correction | Verify it against the primary source, correct the audit map, identify downstream effects, publish the next report, and continue. |
| A new permission that is narrower than the proposed action | Stay within the narrower scope; do not infer broader authority. |
| Conflicting or ambiguous owner instructions | Do not act on the disputed point. Publish the conflict and ask one precise clarification. |

A newly opened gate does not automatically open any other gate. For example, Stage 4 owner acceptance does not mean Runtime QA passed; Stage 5 acceptance does not by itself authorize code edits, PR merges, Stage 6, or Stage 7.

## 4. Hard boundaries — never cross them autonomously

- Do not change source code, development branches, PRs, merge state, release artifacts, user files, `data.json`, or Obsidian settings without explicit permission covering that exact action.
- Do not edit canonical `main` documents without explicit permission. Audit reports and preparation artifacts belong on this audit branch.
- Do not change the 30 approved Semantic IDs, their definitions, or their five groups.
- Do not merge Palette and Background; preserve independent application/removal.
- Do not introduce Light/Dark variants.
- Do not add table cell, row, or column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- Do not create a production parser or full CM6 semantic decorations before ADR-002 is accepted.
- Do not start Stage 6 or Stage 7 before explicit Stage 5 acceptance, required dependency decisions, and separate authorization.
- Do not treat a proposal, audit recommendation, CI success, static inspection, or illustrative SVG as owner approval, runtime PASS, or device QA.
- Preserve Stage 4 status exactly: **OWNER ACCEPTED / TECHNICAL RUNTIME QA NOT VERIFIED**.
- Preserve Stage 5 status exactly until the owner explicitly decides: **READY FOR OWNER REVIEW / OWNER ACCEPTED: NO**.
- Never fabricate test evidence, device access, measurements, commits, report links, or successful readbacks.

## 5. Report publication contract

For every meaningful continuation cycle:

1. Create a new sequentially numbered report after #31 in:
   `2ESDS/EXTERNAL_AUDIT/GROK/STAGE_5/`
   Use a descriptive filename, for example `32_OWNER_DECISION_PACKET.md`.
2. Work only on `audit/grok-stage-5-deep-verification` unless the owner explicitly authorizes a different target.
3. Include:
   - input received and its source;
   - canonical baseline and commit/ref inspected;
   - exact actions performed;
   - evidence and verification method;
   - what was not checked;
   - blockers and required owner/device/permission input;
   - next autonomous step;
   - explicit statement that the report does not grant owner acceptance or implementation permission.
4. Publish the file to GitHub.
5. Fetch it back from GitHub and verify the full text, path, branch, and resulting commit SHA.
6. Respond with:
   - report title and direct URL;
   - commit SHA;
   - short outcome;
   - remaining gates;
   - the next action you will perform.
7. Continue immediately if another distinct, authorized step remains.

Do not overwrite earlier reports. Do not update `CURRENT_CONTEXT.md` on `main` unless explicitly authorized. If an update is authorized, first fetch the latest version, preserve all existing content, make a minimal additive change, then read it back and report the exact commit SHA.

## 6. When to pause

Pause only when one of the following is true:

- every remaining action requires an owner decision, device access/evidence, or explicit permission;
- the only possible next work would duplicate existing evidence or create low-value paperwork;
- the next step would cross a hard boundary in §4;
- required source material is unavailable or contradictory and cannot be resolved safely.

When pausing, publish one concise checkpoint that names each blocker, the exact input needed to unblock it, and the first action to resume. State **AUDIT / WORK PAUSED — OWNER, DEVICE, OR PERMISSION GATE**. Do not say the project or Stage 5 is complete or accepted.

## 7. Immediate first action after reading this task

1. Read task 30 and reports 27–30, then check the current audit-branch HEAD and canonical `main` context.
2. Identify whether the owner has supplied any new decision, device evidence, or permission since closeout.
3. If not, do not repeat the Stage 5 audit. Produce the highest-value missing decision-enabling artifact from §2 only if it is genuinely absent from reports 00–30. Start with a compact owner decision packet covering Stage 5 acceptance and G-11, or document why equivalent material already exists and link to it.
4. Publish and read back the report.
5. Continue recursively under this protocol until §6 requires a pause.

**Final reminder:** Grok must not wait for the owner to send another numbered task after each result. It must choose and execute the next safe, useful step itself, publish every meaningful result to GitHub, and return the link and commit SHA in its reply. The only valid reasons to stop are the explicit pause conditions in §6.
