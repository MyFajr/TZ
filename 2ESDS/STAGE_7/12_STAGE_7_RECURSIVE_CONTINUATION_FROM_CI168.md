# Stage 7 — Recursive continuation from CI #168; resolve remaining acceptance gaps

**This is the next execution instruction after task 11. It is not a request for a plan or another interim closeout.**

## 1. Live handoff verified on 5 December 2026

- Implementation repository: `MyFajr/2esds`
- Authorized branch: `feature/stage-7-persistence`
- Live branch HEAD: `7ca8bf0bfb472b9f941373958227ac47d007b8aa`
- CI #168: [run 47494955184](https://github.com/MyFajr/2esds/actions/runs/47494955184), completed SUCCESS on that exact HEAD.
- Latest cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md), blob SHA `c40dfed3e54d07ee4d7b6474946fe49588966326`; it reports 175 PASS.
- Task 11: [Stage 7 recursive continuation after gap audit](11_STAGE_7_RECURSIVE_CONTINUATION_AFTER_GAP_AUDIT.md).
- Owner-supplied SHA `148e35501889795137847d1315038e473acc92c8` is the current `MyFajr/TZ` main documentation commit, **not** an implementation commit.
- Current report says category pin/hide/show/cover and bulk favorite are VERIFIED, import host file-picker UX is PARTIAL / host residual, ZIP is BLOCKED by owner policy, and Desktop/Android QA is Stage 8 residual. It also says no further host-independent READY item was identified, while its residual section still says Stage 7 is incomplete until ZIP policy and remaining PARTIAL items are closed or owner-deferred. Reconcile this distinction with the canonical criteria; do not silently treat contradictory wording as proof of completion.

These are a handoff snapshot only. Re-read all live GitHub sources and preserve every later commit. Never reset, force-push, rewrite history or discard work.

## 2. Continue recursively; do not wait for another owner task

Task 11 produced a new implementation result and CI #168. That result is a checkpoint, not an instruction to stop.

Immediately re-read:
- full canonical Stage 7 requirements in `STAGE_5_7_UX_UI_PRODUCT_SPEC.md`, especially Part VII §§18–23, Part X §33 (7.1–7.7), and Part XI §37;
- Stage 7 tasks 01–11, especially task 01 full scope and task 02 recursive gap-closure rules;
- current implementation-branch `AGENTS.md`, accepted ADRs and relevant architecture decisions;
- complete cumulative report, CURRENT_CONTEXT and CONTEXT_CHANGELOG;
- live source, action registration, UI wiring, repository ports/adapters, tests and CI.

Update the criterion-to-code-to-user-action-to-test evidence matrix. Audit every remaining PARTIAL or NOT VERIFIED item, not just the two highlighted below. At minimum examine 7.1, 7.3, 7.4, 7.5, 7.6 and 7.7 for required behavior, missing wiring, persistence/data integrity, migration, error handling, recovery, cancellation, conflict/revision behavior, import/export correctness, backup/restore and restart behavior.

## 3. Resolve the import residual by exact scope, not assumption

The latest report labels import host file-picker UX PARTIAL / host residual, then classifies it OUT OF SCOPE / host residual without Stage 8 in the READY table. Do not accept either label without tracing the exact canonical Stage 7 acceptance criterion.

Determine separately:
1. what Stage 7 requires of the import service/port, validation, package reading, preview, confirmation, error/cancel handling and repository commit;
2. what requires an Obsidian host file-picker or Desktop/Android runtime integration;
3. whether the host-independent Stage 7 contract and user-reachable application path are already implemented and tested;
4. whether any missing part is genuinely Stage 8-only, or is an already-authorized host-independent Stage 7 READY gap.

If a missing behavior is required by Stage 7, host-independent and already authorized, implement it now on the existing branch and add focused tests. If the remaining piece truly requires Stage 8 host runtime/device QA, leave it OUT OF SCOPE and state the exact criterion and evidence. Do not use the Stage 8 exclusion as a blanket excuse to skip host-independent Stage 7 work. Do not invent a fake picker or claim user-reachable UI coverage without evidence.

## 4. Reconcile the READY queue and Stage 7 completion statement

The cumulative report must distinguish:
- VERIFIED criteria;
- required but incomplete READY work;
- BLOCKED owner decisions;
- genuinely OUT OF SCOPE Stage 8 work;
- NOT VERIFIED behavior lacking evidence.

Do not say the READY queue is EMPTY if a required Stage 7 criterion remains unimplemented or untested and is feasible within the existing authorization. Do not label optional or host-only features READY merely because they appear in a historical PARTIAL note.

Binary ZIP/dependency policy remains BLOCKED unless the owner explicitly approves the required dependency/policy change. Do not add a package, install/vendor/upgrade dependencies, change lockfiles, or invent an archive implementation to bypass this blocker. Record whether the remaining non-ZIP import/export path meets the exact currently authorized criteria.

If a criterion is already satisfied, provide exact source path, actual user/action path, test path and evidence. If it is not required by the accepted Stage 7 scope, cite the controlling requirement and classify it accordingly. If it requires an owner decision, identify the precise decision; do not ask for decisions that are not actually necessary.

## 5. Mandatory recursive execution loop

After every audit finding, code change, test result, failure, fix, CI result, checkpoint or report update, immediately:

**read live state → verify exact HEAD and evidence → update traceability/backlog → select the next useful, logical, feasible, already-authorized READY item → execute it now → run focused/regression checks → verify → repeat.**

Do not wait for another owner message, another task number, a repeated instruction or approval for work already within Stage 7 authorization. If a READY item is independent of a BLOCKED item, continue the READY item. Do not stop after one fix, a green CI, or a published report.

Continue until a fresh full scan proves there is no remaining useful, logical, feasible, already-authorized Stage 7 READY work. Do not manufacture work, add speculative polish, broaden scope or make unrelated changes merely to continue.

## 6. Authorization boundaries remain unchanged

- Work only on `feature/stage-7-persistence`; preserve all valid commits.
- No reset, force-push, history rewrite, PR creation/update, merge, release, default-branch source changes or Stage 8 work.
- ZIP remains BLOCKED by owner package policy.
- Do not inspect or alter live user vault data, notes, Obsidian settings, plugin folder or real `data.json`; isolated fixtures only.
- Do not change approved Semantic IDs, definitions or groups; keep Palette and Background independent.
- No Light/Dark variants, table cell/row/column backgrounds, 32 decorative Callouts, or `:::` syntax.
- ADR-002 remains PROPOSED unless explicitly accepted. No production parser, new note syntax or full CM6 semantic decorations before acceptance.
- Desktop/Android runtime, accessibility and performance QA must remain NOT VERIFIED / NOT MEASURED unless actually performed; these remain Stage 8, OUT OF SCOPE here.
- Stage 7 OWNER ACCEPTANCE remains PENDING until the owner explicitly accepts it.

## 7. GitHub evidence, checkpoint and owner-chat contract

Maintain the cumulative report with criterion-level traceability, exact changed paths, implementation commit(s), commands actually run, test evidence, exact-HEAD CI URL, blockers, owner decisions and a truthful READY queue state (EMPTY / NOT EMPTY).

Update CURRENT_CONTEXT and append CONTEXT_CHANGELOG without erasing history. Read every changed document back from GitHub and verify its content and blob SHA. Do not claim tests, CI, readback or completion without evidence.

If a real runtime limit interrupts execution while READY work remains, publish a resumable checkpoint stating READY queue **NOT EMPTY**, the exact next action and exact current HEAD. Resume on the next active invocation without asking the owner to restate this instruction. Never claim background execution after a session ends.

**Grok's owner-chat response must contain GitHub links only.** Link the updated cumulative report, CURRENT_CONTEXT, implementation branch, exact CI run(s), and this task where useful. No summaries, explanations, test counts, logs, blockers or copied report details in chat; put all details in GitHub.

## 8. Start now

Verify live state and exact-HEAD CI #168, then continue the independent criterion-level audit and recursively execute all remaining required, feasible, authorized Stage 7 READY work. Resolve the import residual against the canonical spec, reconcile the report's completion wording, and stop only when the evidence-backed READY queue is genuinely empty or all remaining work is truly blocked / out of scope / owner-decision-dependent.

**Stage 7 OWNER ACCEPTANCE: PENDING.**  
**Stage 8: OUT OF SCOPE.**
