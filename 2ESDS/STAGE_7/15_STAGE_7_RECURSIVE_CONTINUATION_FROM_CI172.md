# Stage 7 — Recursive continuation from CI #172; close every remaining authorized READY criterion

**Execution instruction:** this is not an audit-only task. After each meaningful result, continue to the next useful, logical, feasible, already-authorized Stage 7 action without waiting for another owner message or task number. Repeat until a fresh evidence-based scan proves no such work remains.

## 1. Verified handoff snapshot (re-read before acting)

- Implementation repository: `MyFajr/2esds`
- Existing authorized branch: `feature/stage-7-persistence`
- Live branch HEAD at task creation: `fb4b49bead131862083ca7aebbd212b1e394d68e`
- CI #172: [run 47497091420](https://github.com/MyFajr/2esds/actions/runs/47497091420), completed SUCCESS on the exact same HEAD.
- Quality gate: Typecheck, Lint, Format check, Test and Build all SUCCESS.
- Latest cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md), reports 177 PASS and OWNER ACCEPTANCE: PENDING.
- Current context: [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md).
- Previous instruction: [task 14](14_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI171.md).
- The owner-supplied SHA `920fcaec011e89082c1a7ceac0890c50504f2409` was not found in `MyFajr/2esds` (GitHub API returned “No commit found”). Do not attribute it to the implementation repository or infer what repository it belongs to without checking. The verified implementation HEAD is the branch ref above.

This is a handoff snapshot, not permission to overwrite later work. Re-read all live GitHub state before acting. If the branch has advanced, preserve and assess the newer HEAD. Never reset, force-push, rewrite history or discard commits.

## 2. Immediate recursive execution — no waiting for another task

At the start:
1. Re-read the live cumulative report, CURRENT_CONTEXT, CONTEXT_CHANGELOG, tasks 01–14, canonical Stage 7 acceptance requirements 7.1–7.7, relevant ADRs/owner decisions, branch instructions and all relevant source/test paths.
2. Re-verify branch HEAD, ancestry, CI #172 head SHA, job/step results and actual test evidence.
3. Review the complete diff introduced by CI #172 and trace every changed behavior through repository/service, registered action/handler, user-reachable UI path, persistence/reload and focused tests.
4. Build or refresh a criterion-level matrix for every Stage 7.1–7.7 acceptance clause: exact clause → source implementation → registered action and user path → data/persistence behavior → positive/negative/error/stale cases → focused tests → exact commit/CI evidence → status and next action.
5. Identify the next useful, logical, feasible, already-authorized READY item and execute it immediately.

After every meaningful finding, implementation change, test, failure, fix, CI result or checkpoint, repeat this loop:

**read live state → verify exact HEAD/evidence → rescan canonical acceptance clauses and backlog → choose the next authorized READY item → implement → test → verify → repeat.**

Do not stop after a plan, audit, report update, single implementation commit, passing test suite or green CI. If one item is blocked, continue independent READY work. Do not wait for the owner to send task 16 or restate the recursive instruction. Do not invent speculative work just to keep the loop running.

Stop only when a fresh full scan proves that no useful, logical, feasible, already-authorized Stage 7 READY work remains. The report must distinguish “READY queue empty” from “Stage 7 accepted/complete”: Stage 7 OWNER ACCEPTANCE remains PENDING until the owner explicitly accepts it.

If a real execution/runtime limit interrupts work while READY items remain, publish a resumable checkpoint on GitHub with **READY QUEUE: NOT EMPTY**, exact HEAD, verified completed work, remaining READY items and the single precise next action. Resume on the next active invocation without asking the owner to restate the request. Do not claim background execution after a session ends.

## 3. Audit CI #172 changes end-to-end

The latest report describes:
- durable `object.create` → library record;
- `object.rename` and `object.create-from`;
- operation journal states started/committed/failed;
- 177 PASS and CI #172 SUCCESS.

Independently verify these claims in the actual diff and runtime-independent code paths:
- object creation persists the correct object type and fields, handles validation and duplicate/invalid inputs, and survives reload;
- rename targets the correct record, preserves unrelated fields and handles missing/stale IDs, conflicts and persistence failures;
- create-from creates a distinct durable record with correct copied fields and identity, without mutating the source or accidentally sharing mutable nested data;
- Palette and Background remain strictly separate in every operation;
- operation journal transitions are truthful and ordered; failed/unknown outcomes are recoverable and do not falsely report success; duplicate/retried operations are safe where required;
- repository/service errors propagate to the registered action and user-visible feedback honestly;
- action registration, command IDs, handler invocation and UI entry points are genuinely connected, not merely exported methods or isolated unit tests;
- persistence/reload, malformed input, stale revision, partial failure, cancellation and regression behavior are covered where applicable.

Record exact source paths, handler/action registration, test names and CI evidence. If a required host-independent defect or missing behavior is found and already authorized, fix it now and add focused regression tests. Do not mark a criterion VERIFIED solely because a method exists or a unit test covers a lower-level helper.

## 4. Resolve all remaining Stage 7.1–7.7 residuals

The current cumulative report still labels several sub-stages PARTIAL/improved, describes Stage 7.5 as PARTIAL, leaves import host-picker UX as a host residual, and simultaneously claims there is no further host-independent READY work. It also says Stage 7 remains incomplete until residual PARTIAL items are closed or owner-deferred.

Task 14 required this contradiction to be resolved criterion by criterion. Do not repeat its summary as if it were the audit result. For every remaining PARTIAL or NOT VERIFIED clause:
1. Quote or precisely identify the canonical acceptance clause and its required observable behavior.
2. Trace the implementation, registered action and user-reachable path.
3. Inspect positive, negative, stale/conflict, persistence/reload and failure cases as relevant.
4. Decide with evidence: **VERIFIED**, **READY**, **BLOCKED**, **OUT OF SCOPE**, or **NOT VERIFIED**.
5. If READY and already authorized, implement it now and recurse.
6. If BLOCKED, identify the exact owner decision or unavailable prerequisite; do not disguise an owner-policy dependency as technical impossibility.
7. If OUT OF SCOPE, cite the governing scope boundary and explain why the criterion does not belong to Stage 7.
8. If NOT VERIFIED, state the missing evidence and whether obtaining it is an authorized READY action.

A sub-stage label such as “PARTIAL→improved” is not a criterion-level result. A broad label such as “host residual” or “Stage 8 residual” is not sufficient to defer all related work.

Specifically separate:
- host-independent package parsing, schema validation, preview/model, confirmation state, cancellation, error handling, import/export service/repository logic, rollback/recovery and persistence;
- genuine Obsidian host file-picker integration and host-runtime behavior;
- genuine Desktop/Android device QA and performance measurements.

Do not fabricate a host picker, mock host runtime and call it real QA, or treat a “port ready” notice as a complete import workflow unless that exactly satisfies the accepted requirement.

## 5. ZIP, host and owner authorization boundaries

- Binary ZIP implementation and any dependency/package-policy change remain **BLOCKED** unless the owner explicitly approves the required dependency/package-policy decision. Do not add, install, vendor, upgrade or replace dependencies; do not alter lockfiles or create a disguised archive implementation.
- Continue all independent non-ZIP Stage 7 work that is already authorized.
- Stage 8 remains **OUT OF SCOPE**. Genuine Desktop/Android runtime/device QA and performance measurements may be deferred only when the exact acceptance clause requires those host/device checks. This exclusion is not a blanket waiver for host-independent Stage 7 behavior.
- Work only on the existing `feature/stage-7-persistence` branch. Preserve all valid commits.
- No reset, force-push, history rewrite, PR creation/update, merge, release, default-branch source changes or Stage 8 work.
- Do not inspect or alter the live user vault, notes, Obsidian settings, plugin folder, user data or real `data.json`. Use isolated fixtures only.
- Do not change approved Semantic IDs, their definitions or groups.
- Keep Palette and Background independent.
- Do not introduce Light/Dark variants.
- Do not add table cell/row/column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless explicitly accepted by the owner. Do not create a production parser, new note syntax or full CM6 semantic decorations before acceptance.
- Automatic context saving does not grant permission to modify protected resources.
- Stage 7 OWNER ACCEPTANCE remains PENDING until explicit owner acceptance.

## 6. Verification and durable GitHub reporting

After each implementation batch:
- Run focused tests and relevant regression tests.
- Run required typecheck, lint, format, tests and build when appropriate.
- Record actual commands and outcomes; distinguish local checks from GitHub CI.
- Verify CI against the exact implementation HEAD. A green run for an earlier SHA does not verify a later commit.
- Re-read live branch ref and commit ancestry.
- Update the cumulative report with criterion-level statuses, source paths, registered action/UI paths, test names, implementation commits, exact CI URL and SHA, residuals, blockers, owner decisions and a truthful READY queue.
- Append to CONTEXT_CHANGELOG and update CURRENT_CONTEXT without deleting history or silently rewriting older decisions.
- Read every changed GitHub document back and verify the published contents and blob SHA before claiming success.
- If report/context writing reveals another independent READY item, return to implementation and recursive execution before closeout. Documentation is not a substitute for implementation.
- Preserve historical reports and task files; do not overwrite task 14.

## 7. Grok response format — GitHub links only

The response to the owner in the Grok chat must contain **only GitHub links**, with no explanatory prose:
- updated cumulative execution report;
- updated CURRENT_CONTEXT;
- implementation branch;
- exact CI run(s) for the latest implementation HEAD;
- this task link when useful.

All detailed reports, criterion matrices, implementation details, test evidence, logs, blockers, decisions, checkpoints and next actions must be written to GitHub. Do not paste summaries or report text into the owner chat. Use copyable links if the chat client supports them. Never claim a file/report was published unless GitHub readback confirms it.

## 8. Start now

Verify the live branch and CI #172 exact-SHA evidence, inspect the CI #172 diff and complete task 14's unresolved criterion-level audit. Immediately implement every useful, logical, feasible, already-authorized Stage 7 READY item. Continue recursively after each meaningful result until the evidence-backed READY queue is genuinely empty.

**Stage 7 OWNER ACCEPTANCE: PENDING.**  
**Stage 8: OUT OF SCOPE.**
