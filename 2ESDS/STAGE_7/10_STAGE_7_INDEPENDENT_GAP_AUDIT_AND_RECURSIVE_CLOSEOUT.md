# Stage 7 — Independent gap audit and recursive closeout

**Continuation of tasks 01–09. This is an execution task, not a request for another plan.**

## Verified starting evidence (5 December 2026)

- Implementation repository: `MyFajr/2esds`
- Authorized branch: `feature/stage-7-persistence`
- Verified implementation HEAD: `27b31b38016ae642e8151029bd60d09f1ba08c50`
- CI #166: [run 47491244416](https://github.com/MyFajr/2esds/actions/runs/47491244416), SUCCESS on that exact HEAD.
- Latest cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md), reports 172 PASS and OWNER ACCEPTANCE PENDING.
- Owner-supplied SHA `8f4a701d95c2d32097705a28f105846028592c9f` is a documentation commit in `MyFajr/TZ`, not the implementation branch HEAD.
- The latest report marks 7.1, 7.3, 7.4, 7.5, 7.6 and 7.7 PARTIAL/improved; ZIP BLOCKED by owner package policy; richer import file-picker UX PARTIAL; host Desktop/Android QA is explicitly Stage 8 residual and out of scope.

Re-read live GitHub state before any action. These values are a starting snapshot, not permission to reset or overwrite later commits.

## 1. Independently prove whether the READY queue is actually empty

The latest report claims no further independent host-independent READY implementation items. Do not accept that conclusion solely because it appears in the report.

Perform a fresh, evidence-backed Stage 7 requirements-to-implementation-to-test audit:

1. Read the canonical Stage 7 requirements and acceptance criteria, repository `AGENTS.md`, accepted ADRs, relevant tasks 01–09, complete cumulative report, CURRENT_CONTEXT and CONTEXT_CHANGELOG.
2. Build or refresh a traceability matrix for every applicable Stage 7.1–7.7 criterion. For each criterion identify the actual implementation path, user-reachable action/UI path where required, test path and exact evidence.
3. Reinspect live source and tests at the current branch HEAD. Distinguish unit/service coverage from integration coverage and actual user-reachable UI wiring.
4. Revalidate every PARTIAL/improved item, including richer import file-picker UX, category/package UI actions, persistence and migration/data-integrity paths. A status label is not evidence.
5. Search for untested error paths, cancellation, stale/revision conflicts, partial writes, duplicate/orphan records, ordering, restore/delete lifecycle, restart persistence and backward compatibility wherever required by the canonical criteria.
6. Classify each gap strictly as READY, BLOCKED, OUT OF SCOPE, VERIFIED or NOT VERIFIED, with a reason and evidence. Do not mark something READY merely because it is imaginable; it must be required or clearly necessary for an accepted Stage 7 criterion and already authorized.

## 2. Recursive execution is mandatory

After each audit finding, code change, test result, fix, CI result or report update, immediately:

**verify live state → record evidence → rescan the traceability matrix/backlog → choose the next useful, logical, feasible, already-authorized READY item → execute it → verify → repeat.**

Do not wait for a new owner prompt or another numbered task when the next action is already authorized. Do not stop after publishing the audit, finding a green CI, or closing only one gap.

If a newly exposed READY item is independent of a blocked item, execute it immediately. Continue until the full scan proves there is no remaining Stage 7 READY work. Do not create speculative polish or unrelated scope just to keep working.

If the audit finds an authorized READY gap, implement it on the existing authorized branch, add focused tests, run relevant regression/quality gates, and continue the loop. Never change the approved architecture or owner constraints to make a test pass.

## 3. Handle known blockers correctly

- **Binary ZIP / dependency policy:** remain BLOCKED if the current owner policy requires a decision or dependency authorization. Do not add, install, vendor or upgrade dependencies, alter lockfiles, or invent an ad hoc ZIP parser. Record the exact decision needed and continue independent READY work.
- **Richer import file-picker UX:** determine from canonical Stage 7 criteria whether the remaining work is required Stage 7 scope or genuinely host/device-dependent residual. If it is required, host-independent and already authorized, it is READY and must be completed. If it requires an owner decision, unsupported host capability or Stage 8 QA, provide concrete evidence and classify it accordingly. Do not silently relabel PARTIAL as complete.
- **Desktop/Android runtime, accessibility and performance QA:** Stage 8 remains OUT OF SCOPE. Do not start Stage 8 or claim host/device QA PASS.
- **Owner acceptance:** remains PENDING until the owner explicitly accepts Stage 7 evidence.

## 4. Strict scope restrictions

All restrictions from tasks 01–09 and canonical project instructions remain binding:

- Work only on `feature/stage-7-persistence`; preserve all later commits. No reset, force-push, history rewrite or destructive rollback.
- No PR creation/update, merge, release, default-branch source changes or Stage 8 work.
- Do not inspect or alter live user vault data, notes, Obsidian settings, plugin folder or real `data.json`; use isolated fixtures only.
- Do not change approved Semantic IDs, definitions or groups.
- Keep Palette and Background independent. No Light/Dark variants, table cell/row/column backgrounds, 32 decorative Callouts or `:::` syntax.
- ADR-002 remains PROPOSED unless explicitly accepted. No production parser, new note syntax or CM6 semantic decorations before acceptance.
- No unapproved dependencies, unrelated features, broad rewrites or weakening of types, validation, security, lint or tests.
- Host runtime/performance evidence must remain NOT VERIFIED / NOT MEASURED unless actually tested and measured.

## 5. Required GitHub reporting and owner-chat format

Update the cumulative report with:
- complete criterion-by-criterion traceability and evidence;
- each gap, classification and rationale;
- exact commit SHA, changed paths, actual commands, test results and exact-HEAD CI URL;
- all blockers and owner decisions required;
- the final READY queue, including an explicit statement whether it is EMPTY or NOT EMPTY.

Keep `CURRENT_CONTEXT.md` and `CONTEXT_CHANGELOG.md` current without deleting prior decisions/history. Read all updated files back from GitHub and verify their content and SHAs.

**Grok's owner-chat response must contain GitHub links only.** Link the updated cumulative report, CURRENT_CONTEXT, implementation branch, exact CI run(s), and this task if useful. No summaries, explanations, test counts, logs, blockers or copied report details in chat. Put all details on GitHub.

If an actual execution/runtime limit interrupts work while READY items remain, publish a resumable checkpoint, mark READY queue **NOT EMPTY**, identify the next action and resume on the next active invocation without asking the owner to restate the request. Do not claim background execution after a session ends.

## 6. Start immediately

Start by verifying the live branch, CI #166, current cumulative report and canonical requirements. Independently audit the claimed empty READY queue. Execute every authorized READY item found, recursively, until no Stage 7 READY work remains. If the queue is genuinely empty, publish a rigorous evidence-based closeout that keeps unresolved PARTIAL/BLOCKED/NOT VERIFIED items visible and requests only the specific owner decisions that are truly necessary.

**Stage 7 OWNER ACCEPTANCE: PENDING until explicit owner approval.**  
**Stage 8: OUT OF SCOPE.**
