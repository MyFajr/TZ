# Wave 18 — Stage 6.7 final owner-evidence intake and conditional closeout

**Date:** 2026-12-04  
**Reviewed Wave 17 documentation commit:** `71fe9a0b6f4d64ca6c09ae802209e60693c9aeb6`  
**Wave 17 report readback blob:** `295f9c4bc7927affe5f97ec5e47949b3f36164eb`  
**Reported implementation baseline:** `feature/stage-6-7-integration-qa` @ `48550143d09699f2059ad5811e64d21862952cc6`; CI #154 SUCCESS; 145 tests. Re-fetch before relying on it.

## Purpose

This is a final, evidence-triggered Stage 6.7 handoff—not a request to manufacture another round of work. Wave 17 found no filled owner QA evidence, no reproducible host defect and no independent code task READY without host evidence. The remaining known work is owner-controlled Desktop/Android runtime, accessibility and performance QA, followed by explicit owner acceptance.

Perform one fresh, bounded check for new evidence or source drift. If new actionable evidence exists, process it fully and recursively under the already authorized Stage 6.7 scope. If nothing new exists, do not repeat unchanged audits, do not create speculative code work, and do not generate Wave 19 merely to keep the wave count increasing.

## Mandatory recursive execution when new evidence exists

Whenever this execution receives or discovers a new owner checklist, test result, screenshot, log, device record, build SHA, CI result, defect report or explicit owner decision:

1. Inspect the original artifact/source; establish provenance, timestamp, exact plugin/build SHA, platform/device/OS and Obsidian version where applicable.
2. Map it to the Stage 6.7 acceptance matrix and evidence ledger. Mark PASS, FAIL, BLOCKED, NOT RUN or NOT VERIFIED only where supported.
3. Identify every newly READY task. READY means explicit, useful, technically feasible, in scope and already authorized.
4. Immediately execute all independent READY tasks without waiting for another owner prompt. If one item is blocked, continue unrelated READY work.
5. For each in-scope reproducible FAIL, diagnose and fix on the existing isolated branch, add focused regression tests, run the affected checks and verify the exact resulting HEAD and CI.
6. After each meaningful result or fix, update the evidence ledger, rescan the entire acceptance matrix and execute every newly READY consequence.
7. Repeat until no useful, logical, feasible and authorized READY action remains.

Do not stop after the first artifact, defect, fix or green CI. Do not silently downgrade failures. Do not infer Desktop success from Android, Android success from Desktop, runtime success from CI, or accessibility/performance success from unit tests.

### Recursion boundary

- Continue recursively for the entire current execution while useful authorized work and the required inputs/access are available.
- If an artifact arrives only after this execution has ended, do not claim background monitoring or that it was processed. Record that the owner should supply the artifact/start the next authorized execution; resume directly from it without repeating completed work.
- Never poll indefinitely, create empty waves, repeat unchanged checks, or keep the process alive when the only remaining work requires owner-controlled hardware or a decision.
- If there is no new owner evidence and no source drift, stop after verifying that fact. This is a valid completion of this task, not a reason to invent Wave 19.

## Fresh bounded intake

1. Re-fetch the live implementation branch and CI. Confirm exact branch HEAD and CI head SHA; report any drift from Wave 17.
2. Re-read the Wave 17 report, CURRENT_CONTEXT, owner QA README and the four owner QA artifacts. Confirm whether any checklists have been filled or new evidence linked since Wave 17.
3. Search relevant TZ project artifacts/commits for new owner-provided Desktop, Android, accessibility or performance evidence, plus explicit acceptance/defect decisions.
4. If evidence exists, validate and recursively act on it as above.
5. If no evidence exists, record this precisely. Do not mark any owner-controlled check PASS or Stage 6.7 accepted.
6. Check for an independently actionable, explicitly specified Stage 6.7 task that can be performed without owner host evidence. Execute it only if genuinely READY and authorized. Do not repeat Wave 17's unchanged scan as pretend progress.

## Owner QA pack and exact outstanding inputs

Use the existing pack; update it only for a demonstrated omission or contradiction:
- `2ESDS/STAGE_6/OWNER_QA/README.md`
- `DESKTOP_RUNTIME_CHECKLIST.md`
- `ANDROID_RUNTIME_CHECKLIST.md`
- `ACCESSIBILITY_CHECKLIST.md`
- `PERFORMANCE_PROTOCOL.md`

The owner must run the relevant checks against the actual installed build and record:
- exact plugin/build SHA (target baseline `48550143d09699f2059ad5811e64d21862952cc6`, or the actual installed SHA);
- Desktop/Android device, OS and Obsidian version;
- PASS/FAIL/BLOCKED/N/A per item, reproducible steps and expected/actual result;
- screenshots/logs from a disposable test vault only, without personal note content;
- performance environment, fixture sizes, warm/cold state, sample count, method and raw timings.

Do not require the owner to send secrets or personal vault data. If a failure is reported, ask only for the minimum safe reproduction evidence necessary.

## Stage 6 acceptance matrix

Keep the complete matrix visible in the report, including:
- host-independent automated tests and exact CI/head SHA;
- G-01, Palette/Background independent apply/unapply;
- G-07 metadata and actual host icon rendering;
- G-09/G-10/G-11 and write/capability boundaries;
- 121 canonical Action IDs and 13 feedback profiles;
- navigation, catalog paging/search/sorting/empty states;
- editor draft/validation/conflict/preview isolation/dirty-exit;
- selection, invert, stale-query and bulk outcomes;
- lifecycle and cleanup;
- Stage 7 actions disabled and incapable of durable writes;
- Desktop runtime, Android runtime, accessibility/TalkBack/focus/reduced motion/touch targets;
- true virtualization versus helper-only evidence;
- performance measurements with reproducible methodology;
- §36 traceability and evidence-ledger completeness.

Never invent performance budgets or measured values. Keep NOT VERIFIED / NOT MEASURED where appropriate.

## Hard boundaries

- Stage 6.1 and Stage 6.2–6.6 are OWNER ACCEPTED; do not reopen without concrete contradictory evidence.
- Stage 6.7 and overall Stage 6 remain PENDING until evidence is reviewed and the owner explicitly accepts/closes the stage. Grok must not self-accept.
- Stage 7 is NOT AUTHORIZED / NOT STARTED. Do not begin it.
- No PR, merge, default-branch change, release, plugin-code publication, dependency/build-system change or unrelated refactor.
- No durable writes, user vault/notes/files, `data.json`, Obsidian settings or production user data.
- Preserve all accepted invariants: exactly 30 Semantic IDs and five groups; Palette/Background separation; no Light/Dark variants; no table cell/row/column backgrounds; no 32 decorative Callouts; no `:::` syntax; no production parser/CM6 semantic decorations before ADR-002 acceptance; preserve G-01/G-07/G-09/G-10/G-11, 121 canonical Action IDs and 13 feedback profiles.
- Do not change accepted decisions to make checks pass. No artificial work.

## GitHub deliverables and response contract

Publish the final report to:

`2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_7_WAVE_18_FINAL_OWNER_EVIDENCE_INTAKE_AND_CONDITIONAL_CLOSEOUT.md`

Update `2ESDS/CURRENT_CONTEXT.md` and append to `2ESDS/CONTEXT_CHANGELOG.md` only with verified facts. Do not rewrite historical reports.

The report must contain:
- exact live code branch HEAD and CI/head SHA;
- Wave 17 comparison and whether source drift occurred;
- sources/artifacts checked and whether new owner evidence exists;
- recursive iterations and all newly READY tasks/actions, or clear evidence-based reason none were READY;
- any fixes, regression checks and readback, or why no code edit was justified;
- full Stage 6.7 matrix with honest statuses;
- exact owner-only steps and minimum required evidence;
- exact reason the recursive loop stopped;
- Stage 6.7 / overall Stage 6 status and explicit owner acceptance status;
- confirmation Stage 7 was not started and prohibited operations were not performed;
- report/context/changelog commit and blob identifiers plus GitHub readback verification.

After publishing, fetch all updated files back from GitHub and verify the contents and identifiers.

**Grok chat response — links only, no report details:**
1. final Wave 18 report URL;
2. full documentation commit SHA;
3. owner QA README URL (and updated checklist URL only if changed);
4. updated CURRENT_CONTEXT URL.

Do not paste task/report text, summaries, logs or implementation notes into chat. Do not claim completion until GitHub readback succeeds.

**Stop rule:** if no new owner evidence, no source drift and no genuinely READY host-independent task exists, close this bounded wave with an evidence-backed owner handoff. Wait for actual owner QA input rather than inventing further waves.