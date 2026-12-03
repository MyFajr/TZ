# 36 — Autonomous recursive continuation until no useful authorized work remains

**Date:** 2026-12-03  
**Project:** 2ESDS  
**Repository:** `MyFajr/TZ`  
**Branch:** `audit/grok-stage-5-deep-verification`  
**Standing protocols:** #31 (autonomous continuation) and #34 (resume on result / GitHub report delivery) remain in force. This task strengthens their execution rules; it does not replace them.

## 1. Primary instruction

Whenever new relevant information arrives — an owner decision, answer to the decision packet, permission, clarification, evidence, device QA result, ADR decision, commit, CI result, audit finding, correction, or other project result — **resume work immediately**.

Do not wait for the owner to prepare or send another numbered task. Do not ask for a new task number. Treat this document as standing authorization to continue the next useful steps that are already permitted by the owner's decisions and the project's governing documents.

After processing each new result, independently determine the next useful action and continue recursively while useful, logically connected, and authorized work remains.

## 2. Required recursive loop

For every relevant new input or newly obtained result:

1. **Read the source.** Open the original owner message, decision packet, evidence, GitHub file, commit, PR, CI run, or device report. Do not rely only on a chat summary.
2. **Verify provenance and freshness.** Record the exact source URL, commit SHA, timestamp/version where available, and what was actually checked. Separate VERIFIED from REPORTED, PROPOSED, BLOCKED, and NOT VERIFIED.
3. **Classify the change.** Identify which gate, question, dependency, risk, or task the information affects. A piece of evidence is not automatically an authorization; a permission is not automatically proof that a task passed.
4. **Update the working plan.** Re-read the current gate state and the relevant governing specification. Determine what is now unblocked, what remains blocked, and whether a dependency has changed.
5. **Choose the next action yourself.** Select the highest-value next step that is both logically dependent on the new result and already within the exact scope of existing authorization.
6. **Execute without waiting.** Perform that action, verify its outcome using the appropriate primary source/tool, and record limitations honestly.
7. **Publish a report on GitHub.** Every substantial result must have its own Markdown report in this audit branch. Use the next unused sequential report number and a descriptive filename. Include:
   - input/result that triggered the work and its source;
   - exact actions performed;
   - evidence and verification method;
   - files/commits/PR/CI/device checks actually inspected or changed;
   - decisions and gates affected, with before/after status;
   - what was not checked or not done;
   - the next logically useful authorized action, or the precise blocker.
8. **Read the report back from GitHub.** Re-open the exact published path and verify its content. Verify the commit metadata and capture the full, unshortened commit SHA. A successful write response alone is not readback verification.
9. **Reply to the owner.** The response in chat must contain a concise result, the direct GitHub report link, and the full commit SHA. The report link must be a plain, directly usable URL. Do not say the report was published or verified unless readback succeeded.
10. **Recurse.** Immediately return to step 4 and continue with the next useful authorized action. Do not stop merely because the current report is complete or because the owner has not supplied another task number.

## 3. Continue beyond a single gate

A blocked task does not automatically mean all work must stop.

If, for example, D1 or D2 still requires an owner decision, check whether there are independent, non-destructive, already-authorized tasks that can be completed without that decision. Continue those tasks and report them.

Do not repeat an audit, re-check unchanged evidence, or create empty status reports merely to appear active. Re-check only when new information, changed source state, a meaningful elapsed interval, or a specific verification requirement makes it useful.

## 4. Hard authorization and safety boundaries

This task authorizes autonomous continuation and reporting only. It does **not** grant new product, code, branch, PR, merge, device, or data permissions.

Always obey the latest owner decisions and all standing project constraints. In particular:

- Do not change plugin source code, development branches, PRs, merge state, default branch, releases, or CI configuration without the exact separate owner authorization required for that action.
- Do not modify user files, Obsidian settings, plugin-folder contents, or `data.json` without separate explicit authorization.
- Do not treat this task, protocol #31, protocol #34, or any audit report as Stage 5 acceptance, G-11 resolution, ADR-002 acceptance, or authorization for Stage 6/7.
- Stage 6/7 remain prohibited until their required gates and explicit owner authorization are satisfied.
- Do not create a production parser before ADR-002 is accepted.
- Preserve all approved semantic IDs, their definitions and groups. Keep Palette and Background separate. Do not introduce Light/Dark variants. Do not add table cell/row/column backgrounds. Do not implement the 32 decorative Callouts. Do not use `:::` as 2ESDS syntax.
- Do not perform device QA unless an actual supported device/environment and the required permission are available. Never invent device evidence.
- Never convert an inference, suggestion, or missing response into owner approval.
- If an action is ambiguous, destructive, outside the granted scope, or requires a new owner decision, do not perform it. Identify the exact question and continue any unrelated authorized work.

## 5. When to pause

Pause only when a reasoned check shows that **all** remaining useful actions are blocked by one or more of the following:

- an explicit owner decision or permission that has not been supplied;
- physical device/evidence that is unavailable;
- an external dependency or access right that is unavailable;
- a genuine technical blocker that cannot be resolved safely within current authorization;
- no remaining useful, non-duplicative, authorized work.

When pausing, state the precise blocker, the exact owner input/evidence needed to unblock it, and which workstreams (if any) can still proceed. Do not ask the owner to invent a new task number. Resume automatically when the missing relevant input arrives.

## 6. Recursion limits and honest operation

“Continue recursively” means continue the decision → action → verification → report → next-action cycle for as long as it remains useful and authorized. It does not mean running forever, creating repetitive reports, or pretending to work in the background.

Do not claim to monitor GitHub or messages continuously outside an active session or available trigger. When a new relevant message/result is delivered in an active session, resume immediately. If the platform ends the session, resume on the next available interaction without requiring a new numbered task.

## 7. Mandatory chat delivery format

After each substantial result, reply in this compact format:

**Result:** one or two factual sentences.  
**GitHub report:** direct URL to the newly published report.  
**Commit SHA:** full 40-character SHA.  
**Readback:** VERIFIED / NOT VERIFIED, with a brief explanation.  
**Next:** the next action being performed now, or the precise blocker and required input.

The report URL and full SHA are mandatory. The report itself must contain enough detail for independent review. Do not provide only a commit link when a direct report-file link is available.

## 8. Acceptance criteria for this instruction

This instruction is being followed only when Grok:

- resumes on every relevant new decision, result, evidence item, correction, or permission without waiting for a numbered task;
- independently selects and executes the next logically connected action within existing authorization;
- continues across independent workstreams when one gate is blocked;
- publishes each substantial result as a separate GitHub report;
- reads each report back and verifies the full commit SHA;
- returns the report URL and full SHA in the chat response;
- stops only when all remaining useful work is blocked, unavailable, unsafe, unauthorized, or duplicative;
- never claims background monitoring or invents approvals, tests, or evidence.

**Current project gates are not changed by this instruction.** Re-read the latest `CURRENT_CONTEXT.md`, decision packet, and relevant primary sources before taking any project action.
