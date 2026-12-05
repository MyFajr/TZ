# Stage 7 — Recursive continuation from CI #173; prove closure or execute remaining authorized work

**Execution mode:** CONTINUOUS, evidence-driven. This is an execution task, not a report-only review. Do not wait for another owner message or task number after producing a result.

## 1. Handoff snapshot — verify live state before acting

- Implementation repository: `MyFajr/2esds`
- Authorized branch: `feature/stage-7-persistence`
- Latest cumulative report read at task preparation: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md)
- Reported implementation HEAD: `4275d8177893c62763af2e7f0a47b43ead10e5c7`
- Reported CI #173: [run 47497572668](https://github.com/MyFajr/2esds/actions/runs/47497572668), SUCCESS on the report's stated HEAD
- Report states 177 PASS; OWNER ACCEPTANCE: PENDING.
- Latest context: [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md)
- Previous instruction: [task 15](15_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI172.md)

These are handoff claims, not permission to overwrite newer work. Re-read the live branch, commit, CI metadata, report, context, changelog, task history, canonical Stage 7 requirements and actual changed source before acting. Preserve any newer HEAD. Never reset, force-push, rewrite history or discard commits.

The owner-supplied SHA `091b91f95446fd0815fde75bbe23f66af9f474f3` was not found in `MyFajr/2esds` when checked for this handoff. Do not treat it as an implementation commit unless a fresh lookup proves otherwise. Use the actual live branch ref as source of truth.

## 2. Required recursive loop — continue without waiting

At every meaningful result, immediately repeat:

**read live GitHub state → verify exact HEAD and evidence → rescan canonical Stage 7 acceptance clauses and all residuals → classify the next action → execute the next useful, logical, feasible, already-authorized READY item → test → verify → update GitHub report/context/changelog → rescan again.**

Do not stop after:
- an audit or plan;
- one implementation change;
- a passing focused test or full test suite;
- a green CI run;
- updating the report;
- finding one blocked item.

If an item is blocked, continue with independent READY work. Never wait for the owner to send task 17 or repeat this instruction.

Do not invent work merely to keep the loop running. Stop only after a fresh, complete, evidence-backed scan establishes that no useful, logical, feasible, already-authorized Stage 7 work remains. An empty READY queue does **not** mean Stage 7 is accepted or complete: OWNER ACCEPTANCE stays PENDING until explicit owner acceptance.

If execution is interrupted while READY work remains, publish a GitHub checkpoint with **READY QUEUE: NOT EMPTY**, exact HEAD, verified progress, remaining items and one precise next action. Resume from that checkpoint on the next active invocation. Do not claim background execution after the session ends.

## 3. Audit CI #173 end-to-end

Independently inspect the complete diff from the preceding verified HEAD through the current live HEAD. Trace each changed behavior through:
- durable record/repository and service logic;
- action/command registration and actual handler wiring;
- user-reachable UI entry point and feedback;
- persistence, reload and recovery behavior;
- positive, invalid, duplicate, stale/conflict, cancellation and failure cases;
- focused tests and regression coverage.

Specifically verify the reported:
- `object.edit` loading a durable library record into the editor;
- `editor.save-copy` creating a distinct durable library item;
- export operation journal state and truthful success/failure/unknown outcomes;
- preservation of unrelated fields and source records;
- correct object identity and deep-copy behavior where relevant;
- Palette/Background separation across all affected paths.

Do not mark behavior VERIFIED merely because a helper exists or an isolated unit test passes. Record exact paths, registered action IDs, user paths, test names, commit SHA and exact-HEAD CI evidence. Fix every host-independent defect or missing accepted behavior that is READY and already authorized; add focused regression tests and recurse.

## 4. Resolve every remaining Stage 7.1–7.7 residual

The latest cumulative report marks multiple sub-stages PARTIAL/improved, Stage 7.5 PARTIAL, import host-picker as a host residual, ZIP BLOCKED, and OWNER ACCEPTANCE PENDING, while stating there are no independent host-independent READY items.

Do not repeat those labels without evidence. Build or refresh a criterion-level matrix for **every** remaining PARTIAL, NOT VERIFIED, deferred or ambiguous acceptance clause:

1. Exact canonical acceptance clause and observable expected behavior.
2. Actual implementation path, registered action and user-reachable path.
3. Persistence/reload and relevant negative/error/stale cases.
4. Focused test names and exact commit/CI evidence.
5. Status: VERIFIED, READY, BLOCKED, OUT OF SCOPE or NOT VERIFIED.
6. If READY: implement immediately and recurse.
7. If BLOCKED: name the exact missing owner decision/prerequisite; do not disguise policy as technical impossibility.
8. If OUT OF SCOPE: cite the governing scope boundary.
9. If NOT VERIFIED: state precisely what evidence is missing and whether obtaining it is an authorized action.

Separate genuinely host-dependent requirements from work that can be completed without Obsidian runtime:
- host-independent package parsing, validation, preview/model, confirmation, cancellation, error handling, import/export service/repository logic, rollback/recovery and persistence;
- actual Obsidian host file-picker integration;
- real Desktop/Android runtime QA and device performance measurements.

A host/device residual is not a blanket reason to defer related host-independent behavior. Do not fake a host picker or claim real runtime QA from mocks.

## 5. Authorization and hard boundaries

- Binary ZIP implementation and any dependency/package-policy change remain BLOCKED until explicit owner approval. Do not add/install/vendor/upgrade/replace dependencies, alter lockfiles or implement a disguised archive format.
- Continue all independent, already-authorized Stage 7 work.
- Stage 8 is OUT OF SCOPE. Do not start Stage 8 work.
- Work only on the existing `feature/stage-7-persistence` branch. Preserve valid commits.
- No reset, force-push, history rewrite, PR creation/update, merge, release or default-branch source changes.
- Do not inspect or modify the live user vault, notes, Obsidian settings, plugin folder, user data or real `data.json`. Use isolated fixtures only.
- Do not change approved Semantic IDs, definitions or groups.
- Keep Palette and Background independent.
- Do not introduce Light/Dark variants.
- Do not add table cell/row/column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless explicitly accepted by the owner. Do not create a production parser, new note syntax or full CM6 semantic decorations before acceptance.
- Context-saving requirements do not grant permission to modify protected resources.
- Stage 7 OWNER ACCEPTANCE remains PENDING until explicit owner acceptance.

## 6. Verification and GitHub-only reporting

After every implementation batch:
- Run focused and relevant regression tests.
- Run the appropriate typecheck, lint, format, test and build checks.
- Record actual commands/results; distinguish local checks from GitHub CI.
- Verify CI against the exact latest implementation HEAD, not an earlier SHA.
- Re-read the live branch ref and commit ancestry.
- Update the cumulative report with criterion-level evidence, source/action/UI traces, tests, commits, exact CI links, residuals, blockers, owner decisions and a truthful READY queue.
- Append to CONTEXT_CHANGELOG and update CURRENT_CONTEXT without deleting history or silently rewriting prior decisions.
- Read every changed GitHub document back and verify the published contents before claiming success.
- If documentation work exposes another independent READY item, return to implementation before closeout.

Preserve prior task files and historical reports. Do not overwrite task 15.

## 7. Grok owner-chat response contract

The Grok response to the owner must contain **GitHub links only** — no summaries, explanations, test counts or report text.

Publish all detailed findings, criterion matrices, implementation details, test evidence, logs, blockers, decisions, checkpoints and next actions on GitHub. Then return links to:
- updated cumulative execution report;
- updated CURRENT_CONTEXT;
- implementation branch;
- exact CI run(s) for the latest implementation HEAD;
- this task, if useful.

Use copyable links if the chat client supports them. Never claim publication without GitHub readback.

## 8. Start now

Verify live branch/CI #173 and audit its complete diff. Reconcile every remaining Stage 7.1–7.7 criterion with evidence. Immediately execute every useful, logical, feasible, already-authorized READY action and recurse after each meaningful result. If no such action remains, publish a complete evidence-backed closure/residual matrix and a truthful READY-empty checkpoint; do not fabricate additional work or imply owner acceptance.

**Stage 7 OWNER ACCEPTANCE: PENDING.**
**Stage 8: OUT OF SCOPE.**
