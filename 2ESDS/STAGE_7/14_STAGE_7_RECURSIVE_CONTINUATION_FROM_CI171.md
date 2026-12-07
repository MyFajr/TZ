# Stage 7 — Recursive continuation from CI #171; criterion-level audit of all remaining PARTIAL work

**This is an execution instruction. Do not stop at a plan, audit-only report, one commit, or green CI. Continue implementation recursively while useful, logical, feasible, already-authorized Stage 7 work remains.**

## 1. Verified handoff snapshot

- Implementation repository: `MyFajr/2esds`
- Existing authorized branch: `feature/stage-7-persistence`
- Live branch HEAD at handoff: `5c9ea4bec5a93548eb6506213317a881c3030cd5`
- CI #171: [run 47496650735](https://github.com/MyFajr/2esds/actions/runs/47496650735), SUCCESS on the exact HEAD `5c9ea4bec5a93548eb6506213317a881c3030cd5`.
- Quality gate steps observed successful: Typecheck, Lint, Format check, Test, Build.
- Latest cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md), reports 176 PASS.
- Current context: [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md).
- Previous instruction: [task 13](13_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI169.md).
- Owner-supplied SHA `ada92eb74a8f7ea318ad41f722c1d85e1eac5903` is a documentation commit in `MyFajr/TZ`, not an implementation commit. The live implementation branch points to `5c9ea4b...`; do not confuse repository SHAs.

This snapshot is a handoff, not permission to overwrite later work. Re-read live GitHub state before acting. If the branch has advanced, preserve and assess the newer HEAD. Never reset, force-push, rewrite history, discard commits, or use stale local state.

## 2. Immediate recursive continuation — do not wait for another owner task

At the start of this invocation:
1. Re-read the live cumulative report, CURRENT_CONTEXT, CONTEXT_CHANGELOG, tasks 01–13, all canonical Stage 7 acceptance requirements (7.1–7.7), relevant ADRs/decisions, implementation-branch instructions and the complete relevant source/test paths.
2. Verify the current branch HEAD, commit ancestry, CI #171 tested SHA, job results and test evidence. Recheck all facts against GitHub.
3. Build a criterion-level matrix: requirement → implementation/source → actual registered action and user-reachable path → persistence/data behavior → focused tests → exact CI evidence.
4. Identify every remaining PARTIAL, NOT VERIFIED, READY, BLOCKED and OUT OF SCOPE item. A previous report label is not proof.

After every meaningful finding, change, test, failure, fix, CI result or checkpoint, repeat:

**read live state → verify exact HEAD/evidence → rescan canonical criteria and backlog → select the next useful, logical, feasible, already-authorized READY item → implement → test → verify → repeat.**

Do not wait for another task number, owner message, or the owner to repeat this instruction. Do not stop after updating a report or declaring that a queue is empty. Continue independent READY work if another item is blocked. Stop only after a fresh full scan proves there is no remaining useful, logical, feasible, already-authorized Stage 7 READY work. Do not invent speculative work merely to continue.

If a real execution/runtime limit interrupts work while READY items remain, publish a resumable checkpoint: queue **NOT EMPTY**, exact current HEAD, completed evidence, blockers and the precise next action. Resume on the next active invocation without asking the owner to restate the request. Do not claim background work after a session ends.

## 3. Resolve the current report's central contradiction

The latest report says:
- Stage 7.1, 7.3, 7.4, 7.5, 7.6 and 7.7 remain PARTIAL/improved;
- import host-picker UX is PARTIAL / host residual;
- ZIP is BLOCKED by owner policy;
- Desktop/Android QA is a Stage 8 residual;
- yet the READY queue contains no implementation item and says no further host-independent READY work exists;
- it also says Stage 7 is incomplete until ZIP policy and residual PARTIAL items are closed or owner-deferred.

This is not yet a sufficient criterion-level closeout. Resolve it explicitly:
1. Trace every PARTIAL sub-stage to its canonical acceptance clauses. Name the exact criterion and required observable behavior.
2. For each PARTIAL criterion, determine whether it is:
   - already satisfied (then prove it and correct the status to VERIFIED);
   - required, host-independent and already authorized (READY — implement it now);
   - genuinely dependent on owner policy/decision (BLOCKED — cite the exact decision needed);
   - explicitly outside Stage 7 (OUT OF SCOPE — cite the governing scope); or
   - required but lacking evidence (NOT VERIFIED — do not treat as PASS or empty READY).
3. Do not treat a broad phrase such as “host residual” or “Stage 8 residual” as sufficient evidence that all related behavior is excluded. Separate the host-specific adapter/picker/device checks from host-independent package validation, preview, confirmation, cancellation, error handling, import/export service and repository behavior.
4. Reconcile the completion statement and READY queue. If Stage 7 is incomplete because required criteria remain PARTIAL, do not claim the READY queue is empty unless each criterion is proven blocked, owner-deferred or out of scope. An empty queue is not the same as a completed stage.
5. Produce a criterion-by-criterion decision table with evidence and next action, not merely a list of sub-stage labels.

## 4. Audit CI #171 changes and the recent tags/editor persistence chain

The report marks these paths VERIFIED:
- durable `tags` on Palette and Background records, including migration normalization;
- bulk tags add/remove through `updateTags`;
- `action.editor.save` writing draft name/notes to the focused record.

Independently audit the complete implementation chain, including commits after CI #169 (not only the final 5-line migration fix):
- correct independent Palette and Background handling;
- migration from every supported prior schema version, malformed/missing/non-string tags, immutability and idempotence;
- tag normalization, duplicate handling, empty values, ordering and persistence/reload;
- bulk add/remove selection scope, mixed kinds, stale IDs/revisions, partial failure reporting and durable writes;
- editor draft identity, focused record correctness, validation, name/notes mapping, async save completion/failure, dirty-state semantics and reload durability;
- user-reachable registered action path and honest success/error feedback;
- regression compatibility with older data and unrelated record fields.

A source-level method or unit test alone does not prove that the real action path is wired or that persistence is durable. Cite exact source files, handlers, tests and evidence. Fix any required host-independent Stage 7 defect that is already authorized.

## 5. Re-audit every Stage 7.1–7.7 PARTIAL

Do not limit the audit to tags. For each canonical requirement in 7.1–7.7:
- locate its exact governing clause;
- trace implementation and actual user-reachable action/UI path;
- inspect positive, negative, stale/conflict, persistence/reload and error cases where applicable;
- inspect focused tests and regression coverage;
- mark VERIFIED only when the complete criterion is supported by evidence;
- if a required behavior is missing and already authorized, implement it and test it now;
- if the criterion requires a new owner decision or excluded host/device verification, record the exact reason and do not invent scope.

Pay particular attention to Stage 7.5 logical import/export behavior and the import host-picker residual. A logical package service or “port ready” notification is not a complete user-facing import flow unless that is exactly what the accepted criterion requires. Do not fabricate a picker or mock a host runtime and call it real QA.

## 6. ZIP, host QA and authorization boundaries

- Binary ZIP/dependency work remains **BLOCKED** unless the owner explicitly approves the required dependency/package-policy change. Do not add, install, vendor, upgrade or replace dependencies; do not change lockfiles or create a disguised archive implementation.
- Continue all independent non-ZIP Stage 7 work already authorized.
- Stage 8 remains OUT OF SCOPE. Genuine Obsidian host file-picker integration and Desktop/Android runtime/device QA may remain outside this task only when the exact criterion requires host/device verification. Document that exact criterion and evidence.
- Do not use the Stage 8 exclusion as a blanket reason to skip host-independent Stage 7 behavior.
- Work only on the existing `feature/stage-7-persistence` branch. Preserve valid commits.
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
- Stage 7 OWNER ACCEPTANCE remains PENDING until the owner explicitly accepts it.

## 7. Verification and GitHub evidence

After each implementation batch:
- Run focused tests and relevant regression tests.
- Run required typecheck, lint, format, tests and build when appropriate.
- Record actual commands and results; distinguish local checks from GitHub CI.
- Verify CI against the exact implementation HEAD. A green run for an earlier SHA does not verify a later commit.
- Re-read the live branch and compare ancestry; do not rely on remembered SHAs.
- Update the cumulative report with criterion-level status, source paths, action/UI paths, test names, implementation commits, exact CI URL/SHA, residuals, blockers, owner decisions and truthful READY queue state.
- Append to CONTEXT_CHANGELOG and update CURRENT_CONTEXT without deleting history.
- Read every changed GitHub document back and verify actual contents and blob SHA before claiming publication success.
- If the report/context-writing pass reveals another independent READY item, return to the recursive loop and execute it before final closeout. Documentation is not a substitute for implementation.

## 8. Grok response to the owner

The Grok response in the owner chat must contain **GitHub links only**:
- updated cumulative report;
- updated CURRENT_CONTEXT;
- implementation branch;
- exact CI run(s);
- this task link when useful.

No summaries, explanations, test counts, logs, blockers, copied report text or implementation details in the chat. Put all details, evidence, decisions and checkpoints on GitHub. Include copyable links where the chat client supports them. Do not paste the report body into chat.

## 9. Start now

Verify live branch HEAD and CI #171 exact-SHA evidence. Independently audit the tags/editor persistence chain and every remaining PARTIAL Stage 7.1–7.7 criterion. Resolve the contradiction between PARTIAL/incomplete status and the claimed empty READY queue. Immediately implement all useful, logical, feasible, already-authorized Stage 7 READY work and repeat the recursive loop after every meaningful result.

Do not wait for another owner message or task. Stop only when the evidence-backed READY queue is genuinely empty because all remaining items are proven blocked, owner-decision-dependent or out of scope — and explain any still-incomplete acceptance criteria precisely in the GitHub report.

**Stage 7 OWNER ACCEPTANCE: PENDING.**  
**Stage 8: OUT OF SCOPE.**
