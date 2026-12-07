# Final Grok request — Stage 6.7 owner evidence, recursive execution and final GitHub handoff

**Date:** 2026-12-04  
**Reviewed Wave 18 documentation commit:** `8eb165e24157c61e7aea1a01f5d319f7627c29af`  
**Wave 18 report readback blob:** `ddd607626ff96084d1276f80fb336bc121287451`  
**Reported implementation baseline:** `feature/stage-6-7-integration-qa` @ `48550143d09699f2059ad5811e64d21862952cc6`; CI #154 SUCCESS; 145 tests. Re-fetch live state before acting.

## 1. Owner's final instruction

This is the owner's final planned Grok request for the current Stage 6.7 closeout. The owner wants Grok to act on any available/newly supplied results immediately and continue all useful, logical, feasible and already-authorized work recursively—without asking the owner to formulate another task for each discovered issue or next step.

Do not interpret this as permission to begin Stage 7, expand scope, change accepted architecture, or perform prohibited operations. It is an instruction about execution continuity inside the existing Stage 6.7 authorization only.

## 2. Immediate intake and execution

At the start of this run:

1. Re-fetch the live implementation branch, HEAD, CI and Wave 18 report. Detect source drift before using the reported baseline.
2. Inspect all owner QA artifacts and every owner result supplied with this request or already available in the repository/conversation: completed checklists, screenshots, logs, reproducible steps, device/build metadata, performance measurements, defect reports and explicit owner decisions.
3. Do not assume there are results merely because templates exist. Distinguish filled evidence from blank checklists.
4. For every new result, establish provenance and applicability: exact plugin/build SHA, platform, device/OS, Obsidian version, test vault, date, and what was actually observed.
5. Immediately map the result to the Stage 6.7 acceptance matrix and evidence ledger. Do not wait for another task prompt.

## 3. Mandatory recursive READY loop

After every meaningful finding, result, decision or code fix, repeat this complete loop:

A. Update the evidence ledger and classify each affected requirement honestly: PASS, FAIL, BLOCKED, NOT RUN, NOT VERIFIED or NOT MEASURED.

B. Re-scan the entire Stage 6.7 scope and identify every newly READY action. READY means the task is explicitly specified, useful, technically feasible with available access, inside Stage 6.7, and already authorized.

C. Immediately execute every READY action. Do not stop after the first defect or first successful test. If one item is blocked by missing hardware/evidence/access, continue all independent READY tasks.

D. For each reproducible in-scope code defect:
- identify root cause and exact affected contract;
- fix it only on the already authorized isolated Stage 6.7 branch;
- add focused regression coverage;
- run the relevant checks and full required quality gate;
- verify the resulting exact HEAD and CI run/head SHA;
- inspect the diff to ensure no prohibited changes.

E. After each fix or completed task, update evidence and repeat A–D. Continue until the READY queue is genuinely empty or every remaining task requires owner-controlled hardware, new owner evidence, a new authorization, or an explicit owner decision.

F. Before stopping, perform one final source/evidence rescan so a consequence made READY by the last action is not missed.

Do not ask the owner what to do next when the next action is already clear, specified and authorized. Make the decision and continue. If a necessary choice is genuinely ambiguous or requires owner consent, isolate only that decision and continue independent work.

## 4. Owner QA evidence

Use the existing owner pack:
- `2ESDS/STAGE_6/OWNER_QA/README.md`
- `DESKTOP_RUNTIME_CHECKLIST.md`
- `ANDROID_RUNTIME_CHECKLIST.md`
- `ACCESSIBILITY_CHECKLIST.md`
- `PERFORMANCE_PROTOCOL.md`

The pack is a procedure/template, not proof of execution. Host-dependent checks remain NOT VERIFIED until actual results are supplied. Performance remains NOT MEASURED until actual measurements with reproducible methodology are recorded.

If the owner has supplied results, process them now. If not, do not fabricate them and do not claim background monitoring. Clearly list the exact owner-only evidence still needed, with the minimum safe information required. Do not request personal notes, secrets or production-vault contents.

## 5. Acceptance matrix and closeout

Maintain a complete, source-traceable Stage 6.7 matrix, including:
- unit, integration, lifecycle and invariant tests with exact code SHA and CI;
- Palette/Background separation and independent apply/unapply;
- G-07 metadata and actual host icon rendering;
- G-09/G-10/G-11 and write/capability boundaries;
- canonical Action IDs and feedback profiles;
- navigation, catalog paging/search/sorting/empty states;
- editor draft, validation, conflict, preview isolation and dirty-exit;
- selection, invert, stale-query and bulk outcomes;
- lifecycle cleanup and no leaked resources;
- Stage 7 actions disabled and incapable of durable writes;
- Desktop runtime, Android runtime, accessibility/TalkBack/focus/reduced motion/touch targets;
- true virtualization versus helper-only evidence;
- performance measurements with reproducible methodology;
- §36 traceability and evidence-ledger completeness.

Do not invent budgets, results, PASS status or acceptance. CI is not a substitute for host runtime QA. Desktop evidence does not prove Android, or vice versa.

Stage 6.7 and overall Stage 6 may be marked OWNER ACCEPTED/CLOSED only if the owner explicitly provides that decision. Grok must never self-accept or infer acceptance from silence. If the owner explicitly accepts residual host risk, record the exact decision and scope; do not rewrite historical test statuses as PASS.

## 6. Hard scope and safety boundaries

- Stage 6.1 and Stage 6.2–6.6 are OWNER ACCEPTED; do not reopen without concrete contradictory evidence.
- Stage 7 remains NOT AUTHORIZED / NOT STARTED. Do not begin it or prepare its implementation.
- No PR, merge, default-branch change, release, or unrelated refactor.
- No durable writes, user vault/notes/files, `data.json`, Obsidian settings or production user data.
- No dependency/build-system changes unless separately authorized.
- Preserve all accepted invariants: exactly 30 Semantic IDs and five groups; Palette/Background separation; no Light/Dark variants; no table cell/row/column backgrounds; no 32 decorative Callouts; no `:::` syntax; no production parser/CM6 semantic decorations before ADR-002 acceptance; preserve approved G-01/G-07/G-09/G-10/G-11 contracts, canonical Action IDs and feedback profiles.
- Do not invent tasks or change accepted decisions to make checks pass.

## 7. Execution continuity limitation

Continue recursively for as long as this active execution has new inputs, available access and useful authorized READY work. Do not stop merely because one requested item is complete if another consequence is READY.

However, do not claim that you can run in the background, monitor GitHub indefinitely, or resume after this execution has ended unless the environment actually provides such a persistent capability. If owner evidence is supplied later in a separate message/session, process it immediately when that new request arrives, using this protocol, without asking the owner to rewrite the task. Do not manufacture periodic waves or empty follow-up tasks.

## 8. Required GitHub deliverables

Publish one final report to:

`2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_7_FINAL_OWNER_EVIDENCE_RECURSIVE_CLOSEOUT_REPORT.md`

Update `2ESDS/CURRENT_CONTEXT.md` and append to `2ESDS/CONTEXT_CHANGELOG.md` with verified facts only. Do not rewrite prior Wave reports.

The report must include:
- live implementation branch, exact HEAD and CI/head SHA;
- evidence sources inspected and provenance of each owner result;
- recursive loop log: each meaningful input → READY tasks → actions → verification → next scan;
- fixes and regression results, or evidence-based reason no code changes were justified;
- complete acceptance matrix with honest statuses;
- remaining owner-only actions and minimum safe evidence required;
- why the READY loop stopped;
- explicit Stage 6.7 / overall Stage 6 owner acceptance status;
- confirmation Stage 7 was not started and prohibited operations were not performed;
- report/context/changelog commit IDs and blob SHAs.

After publishing, fetch each updated GitHub file back and verify the actual contents and identifiers. Do not claim publication until readback succeeds.

## 9. Grok response format — links only

In the Grok chat response, provide only:
1. final report GitHub URL;
2. full documentation commit SHA;
3. owner QA README URL (plus only changed checklist links, if any);
4. updated CURRENT_CONTEXT URL.

No report body, task details, summaries, logs, code excerpts or implementation narrative in chat. The detailed evidence belongs in GitHub. Never claim completion, testing, PASS or acceptance without actual verification.

**Final stop condition:** stop only when the recursive READY queue is exhausted or all remaining work is genuinely owner-only / blocked / outside authorization. This is the final planned Grok request for this closeout; do not create another wave solely to continue the numbering.