# Stage 7 — Recursive continuation from CI #169; verify new persistence paths and close every authorized gap

**This is an execution instruction, not a request for a plan, status-only response, or another interim closeout. Continue the existing Stage 7 work immediately.**

## 1. Verified handoff snapshot

- Implementation repository: `MyFajr/2esds`
- Authorized implementation branch: `feature/stage-7-persistence`
- Latest reported implementation HEAD: `d2640eaf14283ce11d3277d2a14631c9afd58867`
- CI #169: [run 47495607065](https://github.com/MyFajr/2esds/actions/runs/47495607065), completed SUCCESS; verify that it ran against the exact implementation HEAD before relying on it.
- Latest cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md), currently reports 176 PASS.
- Current context: [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md).
- Previous instruction: [task 12](12_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI168.md).
- Owner-supplied SHA `6d27ffb4211e3aeca887f1cc5d8703b1c4ac167c` is a documentation commit in `MyFajr/TZ`, not an implementation commit. Do not confuse the two repositories or SHAs.

This snapshot is a handoff, not permission to overwrite later work. Re-read live GitHub state first. Never reset, force-push, rewrite history, discard commits, or work from a stale local checkout.

## 2. Resume automatically; never wait for another task number

The result of task 12 and CI #169 is a checkpoint. Do not stop after reading this file, writing a plan, producing a report, making one fix, or obtaining green CI.

At the start of this invocation:
1. Read the latest live cumulative report, CURRENT_CONTEXT, CONTEXT_CHANGELOG, tasks 01–12, the canonical Stage 7 acceptance specification (especially every applicable 7.1–7.7 criterion), implementation-branch instructions/AGENTS.md and accepted decisions.
2. Verify the current branch HEAD, commit ancestry, CI run #169's tested SHA, job results and test evidence. If the branch has advanced, preserve and assess the newer HEAD instead of reverting to this snapshot.
3. Build/update a criterion → source → registered action/UI entry point → persistence behavior → focused test → CI evidence matrix.
4. Identify every remaining READY, PARTIAL, NOT VERIFIED, BLOCKED and OUT OF SCOPE item. A label in the previous report is not proof.

For each meaningful finding, change, test, failure, fix, CI result or checkpoint, repeat this loop immediately:

**read live state → verify exact HEAD/evidence → compare against canonical acceptance criteria → update the backlog → choose the next useful, logical, feasible, already-authorized READY item → implement it → run focused and regression checks → verify the result → repeat.**

Do not ask the owner to send another task, repeat this instruction, or approve work already authorized within Stage 7. If one item is blocked, continue independent READY work. Continue recursively for as long as meaningful, in-scope, authorized work remains. Stop only after a fresh full scan proves that no such READY item remains. Do not invent work, speculative polish, or scope expansion just to keep the loop running.

If a real execution/runtime limit interrupts work while READY items remain, publish a resumable checkpoint with READY queue **NOT EMPTY**, exact current HEAD, completed evidence, and the precise next action. Resume on the next active invocation without asking the owner to restate the request. Do not claim background execution after a session ends.

## 3. Independently audit the changes introduced at CI #169

Do not treat the reported 176 PASS or source-level presence as sufficient proof of user-visible, durable behavior. Inspect the complete diff and trace each new path end to end.

At minimum verify:

- `action.category.move-items`: correct target category, selection scoping, Palette/Background isolation, missing/stale IDs, revision conflicts, partial failures, empty selection, and durable persistence.
- `action.selection.duplicate`: each selected item is duplicated exactly once, correct kind/category and references, collision/ID generation, failure reporting, selection state, and durable persistence. Check whether using a helper named for bulk favorite has unintended semantics.
- `action.editor.save`: validation, active-draft identity, asynchronous persistence completion/failure, truthful success feedback, dirty-state clearing, and restart/reload durability. A fire-and-forget call must not be reported as a confirmed durable save unless the persistence contract and tests prove it.
- Trash/cover integrity: category cover references are cleared only for the correct owner kind/item, revisions and timestamps remain coherent, and the behavior is covered for relevant edge cases.
- Import action: distinguish a real user-reachable workflow from a service port or informational success message. Verify validation, preview/confirmation, cancellation/error paths and repository commit against the canonical Stage 7 contract. Do not claim a file-picker UI exists unless it is implemented and evidenced.

For every gap required by Stage 7 that is host-independent and already authorized, implement it now and add focused tests. Fix defects discovered in the new paths before moving on. If a concern is already correctly handled, record exact source files, actual action/UI path, test names and evidence.

## 4. Resolve all remaining PARTIAL items, especially bulk tags

The latest report still lists:
- Stage 7.1, 7.3, 7.4, 7.6 and 7.7 as PARTIAL/improved;
- Stage 7.5 as PARTIAL due to logical package/import and host-picker residuals;
- bulk tags add/remove as PARTIAL because no durable tags model exists;
- binary ZIP as BLOCKED by owner policy;
- Desktop/Android host QA as Stage 8 residual.

Re-evaluate every item against the actual canonical acceptance criteria; do not simply copy these labels forward.

For bulk tags specifically:
1. Determine whether durable bulk tag add/remove is explicitly required by the accepted Stage 7 scope and whether an authorized data model/contract already exists.
2. If required and the model/contract is already defined and authorized, implement and test the durable behavior.
3. If the requirement is optional, not part of Stage 7 acceptance, or depends on a genuinely new owner decision/schema change, do not invent a model or change the schema. Cite the controlling requirement and classify the item accurately as NOT REQUIRED or OWNER DECISION/BLOCKED, with the exact reason.
4. Do not mark the READY queue EMPTY while a required, feasible, authorized Stage 7 behavior remains incomplete.

Apply the same criterion-based treatment to every remaining PARTIAL/NOT VERIFIED item. Distinguish:
- VERIFIED — criterion met with source, real action path, tests and evidence;
- READY — required, incomplete and feasible within existing authorization;
- BLOCKED — precise owner/dependency/access decision required;
- OUT OF SCOPE — explicitly excluded by the governing scope;
- NOT VERIFIED — evidence is missing; this is not equivalent to PASS.

## 5. Import/export, ZIP and host boundary

- Binary ZIP/dependency work remains **BLOCKED** unless the owner explicitly approves the required dependency/package-policy change. Do not add, install, vendor, upgrade or replace dependencies; do not change lockfiles or create a disguised archive implementation.
- Continue all independent non-ZIP Stage 7 work that is already authorized.
- For import/export, prove the exact host-independent service, validation, package, preview, confirmation, cancellation, error and repository behaviors required by the canonical criteria.
- Do not use the Stage 8 exclusion as a blanket reason to skip host-independent Stage 7 behavior.
- Genuine Obsidian host file-picker integration and Desktop/Android runtime/device QA may remain outside this task only when the exact criterion truly requires Stage 8 host verification. Document the criterion and evidence.
- Never fabricate a picker, mock a host runtime and call it real QA, or claim Desktop/Android PASS without actually performing those checks.

## 6. Authorization boundaries — unchanged and mandatory

- Work only on the existing `feature/stage-7-persistence` branch. Preserve all valid commits.
- No reset, force-push, history rewrite, PR creation/update, merge, release, default-branch source changes, or Stage 8 work.
- Do not inspect or alter the live user vault, notes, Obsidian settings, plugin folder, user data or real `data.json`. Use isolated fixtures only.
- Do not change approved Semantic IDs, their definitions or groups.
- Keep Palette and Background independent.
- Do not introduce Light/Dark variants.
- Do not add table cell/row/column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless the owner explicitly accepts it. Do not create a production parser, new note syntax or full CM6 semantic decorations before acceptance.
- Do not infer new permissions from automatic context saving or this task.
- Stage 7 OWNER ACCEPTANCE remains PENDING until the owner explicitly accepts it.
- Stage 8 remains OUT OF SCOPE.

## 7. Verification and durable GitHub reporting

After every implementation batch:
- Run focused tests for the changed behavior and the relevant regression suite.
- Run the repository's required quality checks when appropriate: typecheck, lint, format, tests and build.
- Record the actual commands and outcomes; distinguish local checks from GitHub CI.
- Verify CI against the exact implementation HEAD. A green run for an earlier SHA does not verify a later commit.
- Re-read the live branch and compare ancestry; do not rely on a locally remembered SHA.
- Update the cumulative report with criterion-level status, source paths, action/UI paths, test names, implementation commits, exact CI URL/SHA, residuals, blockers, owner decisions and truthful READY queue state.
- Append to CONTEXT_CHANGELOG and update CURRENT_CONTEXT without deleting historical records.
- Read every changed GitHub document back and verify the actual contents and blob SHA before claiming publication success.

If the audit finds a new independent READY item while writing the report/context, return to the recursive loop and execute it before final closeout. Do not use documentation updates as a substitute for implementation.

## 8. Grok response format to the owner

The Grok response in the owner chat must contain **GitHub links only**:
- updated cumulative report;
- updated CURRENT_CONTEXT;
- implementation branch;
- exact CI run(s);
- this task link when useful.

Do not put summaries, explanations, test counts, logs, blockers, copied report text or implementation details in the chat. Put all details, evidence, decisions and checkpoints in GitHub. Include a copyable GitHub link where the chat client supports it; never paste the report body into chat.

## 9. Start now

Verify live state and CI #169 against the exact implementation HEAD. Audit the full CI #169 diff, especially durable editor save, bulk move/duplicate, cover integrity, import path and bulk tags. Reconcile all PARTIAL/NOT VERIFIED entries with the canonical Stage 7 criteria, then immediately execute every remaining useful, logical, feasible, already-authorized READY item using the recursive loop above.

Do not wait for another owner message or another task. Stop only when the evidence-backed READY queue is genuinely empty or every remaining item is precisely demonstrated to be blocked, owner-decision-dependent, or out of scope.

**Stage 7 OWNER ACCEPTANCE: PENDING.**  
**Stage 8: OUT OF SCOPE.**
