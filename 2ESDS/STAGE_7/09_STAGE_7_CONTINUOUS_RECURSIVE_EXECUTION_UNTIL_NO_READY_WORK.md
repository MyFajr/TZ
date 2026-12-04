# Stage 7 — Continuous recursive execution until no authorized READY work remains

**Owner instruction:** Continue Stage 7 from the live implementation branch. This task strengthens and makes operational the recursive-execution requirement from tasks 01–08. It is an execution instruction, not a request for another plan.

## 1. Verified starting point

At task creation, GitHub readback confirms:

- Repository: `MyFajr/2esds`
- Branch: `feature/stage-7-persistence`
- HEAD: `7bed329e65df1d93867e4daab91491cb15b298d8`
- CI #165: [47392116529](https://github.com/MyFajr/2esds/actions/runs/47392116529) — SUCCESS on that exact HEAD
- Cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md), records 172 PASS.
- Previous continuation: [task 08](08_STAGE_7_CONTINUE_FROM_CI163_RECURSIVE_CLOSEOUT.md)
- Canonical requirements: [Stage 5–7 UX/UI product specification](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md), Part VII §§18–23, Part X §33 (Stage 7.1–7.7), Part XI §37; repository `AGENTS.md`; accepted ADRs.

These are a starting snapshot only. Re-read live GitHub state before acting. Never reset to this SHA or discard later commits.

## 2. Mandatory recursive loop — repeat until the READY queue is empty

For every meaningful result (audit finding, code change, test, failure, fix, dependency/policy research, CI result, report update, or newly discovered blocker), execute this loop immediately:

1. **Verify:** inspect the actual live branch/HEAD, relevant source, tests, canonical requirement and current cumulative report. Do not rely on an old chat response or stale task snapshot.
2. **Record:** update the cumulative GitHub report with the result, exact commit/HEAD, changed paths, commands actually run, test evidence, CI URL and precise status. Preserve historical evidence.
3. **Re-evaluate:** rescan the complete Stage 7.1–7.7 requirement/evidence matrix and the remaining task backlog. Identify every next action that is useful, logically necessary, feasible, already authorized, and not blocked.
4. **Prioritize:** select the highest-value READY action, considering dependencies, data integrity, security and avoiding duplicate/repeated work.
5. **Execute now:** start that action in the same active work session. Do not wait for the owner to send another task, repeat an instruction, approve something already authorized, or acknowledge an interim report.
6. **Verify the result:** run focused tests, relevant regression tests and the available full quality gate at meaningful milestones. Tie every result to the exact HEAD.
7. **Loop again:** return to step 1 after the result. A new READY item discovered by a test, audit, fix or completed dependency becomes the next work; do not merely list it for the owner.

**This is recursive execution, not a one-result handoff.** Do not stop merely because one commit was created, one test suite passed, CI is green, a report was published, a dependency was researched, or an interim summary looks complete.

Continue while there is at least one independent READY item. When one item is blocked, record the exact evidence and reason, then immediately continue all other independent READY items. Do not let one owner-only or external blocker idle the whole workstream.

## 3. What counts as a valid stopping point

Stop the current execution only when a fresh full scan demonstrates that:

- every applicable Stage 7.1–7.7 requirement is VERIFIED with appropriate evidence; **or**
- every remaining item is explicitly BLOCKED by a specific owner-only decision, unavailable permission/access, or genuinely required physical-host/device action; **and**
- there is no other useful, logical, feasible, already-authorized independent READY work remaining.

A list of future ideas is not a valid blocker. Do not invent artificial tasks to keep the loop running. Do not repeat completed checks without new evidence or material drift.

If no READY work remains, publish a final evidence-based closeout in the cumulative report, clearly separating VERIFIED, PARTIAL, BLOCKED, NOT VERIFIED and NOT MEASURED. Stage 7 OWNER ACCEPTANCE remains PENDING until the owner explicitly accepts the evidence. A green CI or a high PASS count is not owner acceptance.

## 4. Execution continuity and platform limits

- Do not claim to run in the background, monitor GitHub continuously, or continue after the active execution has ended unless the environment actually provides that capability.
- Within each active execution, keep following the recursive loop until the valid stopping point or a real execution/runtime limit.
- If an execution/runtime limit interrupts the work while READY items remain, publish a resumable checkpoint: exact HEAD, completed work, active operation status, next READY item, remaining READY queue, blockers, test/CI evidence and report link. Mark the queue **NOT EMPTY**. Do not describe the task as complete.
- On the next invocation or resumed session, read that checkpoint and immediately continue with the first READY item. Do not ask the owner to restate this instruction.
- Never wait for a new owner message when the next action is already authorized and unblocked.

## 5. Current areas to revalidate — not assumptions of completion

The latest cumulative report records 172 PASS and CI #165 SUCCESS. It describes move-to-category, activity-log wiring and export action-summary work as verified, while binary ZIP remains owner-policy blocked and optional full UI binding remains partial. Recheck the live code and all canonical requirements; do not assume these report labels close end-to-end product acceptance.

At minimum, re-evaluate:

- Full user-reachable UI binding for each required Stage 7 category/package action; distinguish actual UI integration from service/unit coverage.
- Stage 7.1–7.7 schema, persistence adapter, repository/storage invariants, CRUD/category behavior, favorites/recents, package exchange, backup/restore, migrations and data integrity.
- Error paths, cancellation, conflict handling, crash/restart recovery, atomicity, revision conflicts, stable IDs, ordering and no orphaned records.
- Binary ZIP policy: inspect the latest approved package policy and dependency research. If owner approval or an unapproved dependency is required, leave it BLOCKED with the exact decision requested; do not add/install/vendor/upgrade dependencies, change lockfiles, or implement an ad hoc ZIP parser. Continue all independent work.
- Requirement → implementation path → test → evidence traceability across every applicable canonical criterion.

Do not repeat work already conclusively verified unless new changes or evidence make revalidation necessary.

## 6. Cumulative GitHub reporting and chat response contract

Maintain these files cumulatively and append-only where specified:

- `2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md`
- `2ESDS/CURRENT_CONTEXT.md`
- `2ESDS/CONTEXT_CHANGELOG.md`

After each meaningful milestone:
- Record the actual result and evidence in the cumulative report; do not replace it with a short summary.
- Update CURRENT_CONTEXT and CONTEXT_CHANGELOG without deleting prior decisions or history.
- Read all updated files back from GitHub and verify their exact content and commit/blob SHAs.
- Report only facts that were actually verified. Never invent PASS, test counts, CI status, publication, or completion.

**Grok's response in the owner chat must contain GitHub links only.** Include direct links to:
1. the updated cumulative execution report;
2. the updated CURRENT_CONTEXT;
3. the live implementation branch;
4. the exact relevant CI run(s);
5. this task when useful.

Do not put explanations, summaries, logs, test details, code excerpts, blockers or copied report text in the chat. Put all details and evidence in the GitHub report. The owner wants links only.

## 7. Binding scope and safety restrictions

All restrictions from tasks 01–08 and the canonical documents remain unchanged:

- Work only on the existing authorized Stage 7 implementation branch; preserve all later commits. No reset, force-push, history rewrite or destructive rollback.
- No PR creation/update, merge, release, default-branch source changes or Stage 8 work.
- Never inspect, edit, migrate, reset, overwrite or restore live user vault data, notes, Obsidian settings, plugin folder or real `data.json`. Use isolated test fixtures only.
- Keep Palette and Background independent at every layer.
- Do not change the approved 30 Semantic IDs, their definitions or five groups.
- No Light/Dark variants; no table cell/row/column backgrounds; do not implement 32 decorative Callouts; do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless explicitly accepted by the owner. Do not implement a production parser, new note syntax or CM6 semantic decorations before acceptance.
- Preserve accepted Stage 6 UI contracts and architecture boundaries. No unrelated features or broad rewrites without evidence.
- No Node.js, Electron or `fs` dependencies in Android runtime code; preserve `isDesktopOnly: false`.
- Do not weaken strict typing, validation, security, lint or tests.
- Host Desktop/Android runtime, accessibility and performance must retain NOT VERIFIED / NOT MEASURED unless actually tested and measured. Do not mislabel these as PASS.
- Do not add a dependency or alter package policy without the explicit owner authorization required by the existing policy.

## 8. Start now

Immediately read this task, tasks 01–08, the latest cumulative report, CURRENT_CONTEXT, CONTEXT_CHANGELOG, canonical Stage 7 requirements, AGENTS.md, ADRs, live source/tests, live branch and latest CI. Verify current state, identify the highest-priority READY item and execute it. Then repeat the recursive loop above until the READY queue is empty or the active execution reaches a real limit, in which case publish a precise resumable checkpoint.

**Owner acceptance:** PENDING until explicit owner review.  
**Stage 8:** OUT OF SCOPE.
