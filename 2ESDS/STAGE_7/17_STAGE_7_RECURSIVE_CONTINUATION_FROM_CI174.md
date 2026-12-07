# Stage 7 — Recursive continuation from CI #174; verify conflict/journal/reset paths and close authorized residuals

**Execution mode: CONTINUOUS, evidence-driven.** This is an execution task, not an audit-only handoff. After every meaningful result, continue to the next useful, logical, feasible, already-authorized Stage 7 action without waiting for another owner message or task number.

## 1. Handoff snapshot — re-read live state before acting

- Implementation repository: `MyFajr/2esds`
- Authorized branch: `feature/stage-7-persistence`
- Latest cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md)
- Reported implementation HEAD: `40acb8907fda9298c6a7f3c9120e52aeced6f712`
- Reported CI #174: [run 47498332073](https://github.com/MyFajr/2esds/actions/runs/47498332073), SUCCESS
- Report states 178 PASS; OWNER ACCEPTANCE: PENDING.
- Latest context: [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md)
- Previous instruction: [task 16](16_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI173.md)

The above is a handoff snapshot, not permission to overwrite newer work. Re-read the live branch ref, current HEAD, commit ancestry, CI run metadata and exact head SHA, cumulative report, CURRENT_CONTEXT, CONTEXT_CHANGELOG, canonical Stage 7 acceptance clauses, previous task history, and actual source/test diff. If the branch has advanced, preserve and assess the newer HEAD. Never reset, force-push, rewrite history or discard commits.

The owner-supplied SHA `63d655d37100c4d0268b250af9eb59a223e592d8` was not found in `MyFajr/2esds` when checked for this handoff. Do not attribute it to the implementation repository or treat it as an implementation commit unless a fresh lookup proves otherwise. Use the actual live branch ref and verified CI head SHA as source of truth.

## 2. Mandatory recursive execution loop — do not wait

After every meaningful finding, implementation, test, failure, fix, CI result, report update or checkpoint, repeat:

**read live GitHub state → verify exact HEAD and evidence → rescan every canonical Stage 7 acceptance clause and residual → classify next action → execute next useful/logical/feasible/already-authorized READY item → test → verify → publish GitHub evidence → rescan again.**

Do not stop after an audit, plan, one code change, passing tests, green CI, report update or discovery of a blocker. If one item is blocked, continue independent READY work. Do not wait for the owner to send task 18 or restate this instruction.

Do not invent work merely to keep the loop running. Stop only when a fresh, complete, evidence-backed scan proves that no useful, logical, feasible, already-authorized Stage 7 READY work remains. READY queue empty is not Stage 7 acceptance: OWNER ACCEPTANCE remains PENDING until the owner explicitly accepts.

If a real execution limit interrupts work while READY items remain, publish a resumable GitHub checkpoint with **READY QUEUE: NOT EMPTY**, exact HEAD, completed verified work, remaining READY items and one precise next action. Resume from that checkpoint on the next active invocation. Do not claim background execution after a session ends.

## 3. Audit CI #174 changes end-to-end

Inspect the complete diff from the preceding verified HEAD through the current live HEAD. Trace every changed behavior through repository/storage, service, action registration/handler, user-reachable UI, persistence/reload/recovery and focused tests.

Specifically audit the report's claims:
- `editor.save` revision conflict detection using `baseRevision`;
- operation journal behavior on save and import;
- `settings.reset` clearing recents/activity.

For each, verify:
- stale/base revision handling is correct, deterministic and does not silently overwrite newer data;
- successful save updates the intended record and revision; conflicts preserve the latest durable record and provide a truthful recoverable outcome;
- journal transitions are ordered and truthful for success, failure and unknown/partial outcomes; retries/duplicates are safe where required;
- import journaling does not claim success before durable completion and handles validation, cancellation, failure and rollback/recovery correctly;
- settings reset clears exactly the accepted recents/activity scope and does not delete unrelated settings, library records or user data;
- Palette and Background remain separate throughout;
- the actual registered action and user-reachable path invokes the implementation; methods or isolated unit tests alone are insufficient evidence;
- relevant positive, invalid, duplicate, stale/conflict, cancellation, persistence/reload and failure cases are tested.

Record exact source paths, action IDs, UI entry paths, test names, implementation commit and exact-HEAD CI. Fix every host-independent defect or missing accepted behavior that is READY and already authorized; add focused regression tests and continue recursively.

## 4. Resolve all remaining Stage 7.1–7.7 residuals with criterion-level evidence

The latest cumulative report still labels several sub-stages PARTIAL/improved, Stage 7.5 PARTIAL, import host-picker as a host residual, ZIP BLOCKED, and OWNER ACCEPTANCE PENDING, while stating that no independent host-independent READY item remains.

Do not repeat broad labels as an audit result. For every remaining PARTIAL, NOT VERIFIED, deferred or ambiguous Stage 7.1–7.7 acceptance clause, record:
1. Exact canonical clause and observable required behavior.
2. Actual implementation path, registered action and user-reachable path.
3. Persistence/reload and relevant negative, stale/conflict and failure behavior.
4. Focused test names and exact commit/CI evidence.
5. Status: VERIFIED, READY, BLOCKED, OUT OF SCOPE or NOT VERIFIED.
6. If READY and already authorized: implement immediately and recurse.
7. If BLOCKED: name the exact owner decision or unavailable prerequisite.
8. If OUT OF SCOPE: cite the governing scope boundary.
9. If NOT VERIFIED: state the missing evidence and whether obtaining it is an authorized READY action.

Explicitly separate host-independent work from real host/device requirements:
- package parsing, schema validation, preview/model, confirmation, cancellation, error handling, import/export services, repository logic, rollback/recovery and persistence;
- genuine Obsidian host file-picker integration;
- real Desktop/Android runtime QA and device performance measurements.

A host/device residual is not a blanket waiver for host-independent requirements. Do not fake a host picker or claim actual runtime QA from mocks.

## 5. Owner authorization and immutable boundaries

- Binary ZIP implementation and any dependency/package-policy change remain BLOCKED until explicit owner approval. Do not add/install/vendor/upgrade/replace dependencies, alter lockfiles or create a disguised archive format.
- Continue all independent already-authorized Stage 7 work.
- Stage 8 is OUT OF SCOPE. Do not start Stage 8 work.
- Work only on existing branch `feature/stage-7-persistence`; preserve valid commits.
- No reset, force-push, history rewrite, PR creation/update, merge, release or default-branch source changes.
- Do not inspect or modify live user vault, notes, Obsidian settings, plugin folder, user data or real `data.json`; use isolated fixtures only.
- Do not change approved Semantic IDs, definitions or groups.
- Keep Palette and Background strictly separate.
- Do not introduce Light/Dark variants.
- Do not add table cell/row/column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless explicitly accepted by the owner. Do not create a production parser, new note syntax or full CM6 semantic decorations before acceptance.
- Context-saving requirements do not grant permission to modify protected resources.
- Stage 7 OWNER ACCEPTANCE remains PENDING until explicit owner acceptance.

## 6. Verification and GitHub publication

After every implementation batch:
- Run focused tests and relevant regression tests.
- Run appropriate typecheck, lint, format, test and build checks.
- Record actual commands and outcomes; distinguish local checks from GitHub CI.
- Verify CI against the exact latest implementation HEAD; a green run for an earlier SHA does not validate later commits.
- Re-read live branch ref and commit ancestry.
- Update the cumulative report with criterion-level evidence, source/action/UI traces, test names, commits, exact CI links, residuals, blockers, owner decisions and a truthful READY queue.
- Append to CONTEXT_CHANGELOG and update CURRENT_CONTEXT without deleting history or silently rewriting prior decisions.
- Read every changed GitHub document back and verify the published contents before claiming success.
- If documentation exposes another independent READY item, return to implementation before closeout.

Preserve prior reports and task files. Do not overwrite task 16.

## 7. Grok owner-chat response contract — links only

The response to the owner in Grok chat must contain **GitHub links only**. No explanatory prose, summaries, test counts, status paragraphs or pasted report details.

Publish all detailed reports, criterion matrices, implementation details, tests, evidence, logs, blockers, decisions, checkpoints and next actions on GitHub. Then return only links to:
- updated cumulative execution report;
- updated CURRENT_CONTEXT;
- implementation branch;
- exact CI run(s) for the latest implementation HEAD;
- this task link when useful.

Use copyable links if supported by the chat client. Never claim a report or checkpoint was published unless GitHub readback confirms it.

## 8. Start now

Verify live branch and CI #174 exact-head metadata, inspect the complete CI #174 diff, and audit revision conflict, save/import journal and settings reset end-to-end. Reconcile all remaining Stage 7.1–7.7 clauses criterion by criterion. Immediately execute every useful, logical, feasible, already-authorized READY item and recurse after each meaningful result. If no such action remains, publish a complete evidence-backed residual/closure matrix and truthful READY-empty checkpoint without implying Stage 7 owner acceptance.

**Stage 7 OWNER ACCEPTANCE: PENDING.**
**Stage 8: OUT OF SCOPE.**
