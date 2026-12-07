# Stage 7 — recursive continuation from CI #178: full criterion gap closure

**Date:** 5 December 2026  
**Implementation branch:** `feature/stage-7-persistence`  
**Starting HEAD:** `ba55d21888c047ff6aacb0af7039b4649998e91a`  
**Starting CI:** [#178](https://github.com/MyFajr/2esds/actions/runs/47521430692) — SUCCESS, exact HEAD match, 184 tests reported  
**Previous instruction:** [Task 20](./20_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI177_JOURNAL_AND_CRITERION_CLOSURE.md)  
**Cumulative report:** [Grok Stage 7 recursive execution report](./EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md)

## 1. Mission

Continue Stage 7 work immediately from the live GitHub state. Do not wait for another owner message or another task after producing a result. This task supersedes only the starting checkpoint in task 20; all previously established owner boundaries remain unchanged.

CI #178 and 184 reported passing tests are useful evidence, not proof that Stage 7 is complete. The current cumulative report still marks multiple criterion areas PARTIAL/improved and provides only a condensed matrix. Its assertion that no independent host-independent READY items remain is not accepted until supported by a complete clause-level matrix and source-to-action-to-persistence evidence.

## 2. First actions — verify before changing anything

1. Fetch the live `feature/stage-7-persistence` branch and verify its exact HEAD.
2. Fetch CI #178 and verify branch, conclusion, exact `head_sha`, jobs and steps. Confirm the run belongs to the current implementation HEAD; if the branch has advanced, audit the newer HEAD and its CI instead.
3. Inspect the complete diff from parent `ca63a7eee327863896332e548fa1d49550fe357d` to `ba55d21888c047ff6aacb0af7039b4649998e91a`, including all source, tests and relevant documentation.
4. Re-read the canonical Stage 7 requirements in `STAGE_5_7_UX_UI_PRODUCT_SPEC.md` (sections 18, 20–22, 33 and 37), accepted ADRs, repository `AGENTS.md`, and the complete cumulative execution report.
5. Reconcile every task 20 finding with live code and tests. Do not treat the task 20 checklist or previous report as proof that an item remains open or is closed.

## 3. Mandatory full criterion matrix

Publish a clause-level matrix for every applicable Stage 7 requirement, not a condensed area-level summary. For each clause include:
- exact canonical section/clause ID and requirement wording or a precise short paraphrase;
- status: VERIFIED / PARTIAL / NOT VERIFIED / BLOCKED / OUT OF SCOPE;
- source path, relevant function/type and data ownership;
- actual registered command/action and user-reachable flow;
- persistence, reload, failure and recovery behavior;
- exact test file/test name and what behavior it proves (or does not prove);
- implementation commit and CI run tied to the exact HEAD;
- residual, blocker, and next concrete action.

Cover at minimum:
- **7.1:** schema, version compatibility, validation, migration, malformed/unknown-newer data;
- **7.2:** repository/storage contract, adapters, lifecycle, revision conflicts, write failures and surfaced errors;
- **7.3:** Palette and Background CRUD separately, categories, ownership/type safety, Trash, bulk operations, restore and referential integrity;
- **7.4:** favorites and recents, per-type isolation, ordering, persistence and reload;
- **7.5:** logical package and import/export, manifest/payload bijection, integrity semantics, path safety, size/encoding, preview/conflicts, cancellation, partial failure, journal and restart recovery;
- **7.6:** backup scope, durable metadata, inspection, restore preview/confirmation, staging, recovery point, whole-library replacement, verification and rollback;
- **7.7:** migration and corruption recovery, interrupted writes, restart regression and data preservation.

A passing test count, a green CI badge, or a label such as “PARTIAL→improved” is not clause-level evidence. Explicitly identify tests that are missing, too shallow, or prove only an in-memory/unit behavior.

## 4. Execute the next useful work immediately — recursive rule

After **every** meaningful finding, source change, test, failure, fix, CI result, report update or checkpoint, perform this loop:

**fetch live GitHub state → verify exact HEAD → rescan the entire Stage 7 clause matrix → classify all residuals → select the next useful, logical, feasible, already-authorized READY item → implement it now → run focused and regression checks → verify the result → publish evidence → rescan again.**

Do not stop after:
- a successful CI run or a test-count increase;
- a single code commit;
- completing only the journal or import-pipeline tests;
- writing the matrix or updating the report;
- encountering one blocked item;
- claiming that READY is empty without clause-level evidence.

Continue through all independent READY items. Do not ask the owner to authorize work that is already within the approved scope. Do not create artificial tasks or make unrelated changes merely to continue.

Stop only when a fresh complete matrix demonstrates that no useful, logical, feasible, already-authorized Stage 7 work remains, or when a genuine owner-only/access/safety boundary prevents further progress. An empty READY queue is not Stage 7 acceptance. Stage 7 OWNER ACCEPTANCE remains PENDING until the owner explicitly accepts it.

If execution limits interrupt work while READY items remain, publish a checkpoint stating **READY QUEUE: NOT EMPTY**, exact HEAD, exact CI state, verified progress, remaining READY items and one precise next action. Do not claim that work continues in the background after the active run ends.

## 5. Priority audit questions

Resolve with source and test evidence, not assumptions:
1. Does journal recovery only mark incomplete operations as failed, or is any safe replay/reconciliation actually implemented? What is the documented contract?
2. Does the logical import parser reject missing, extra, duplicate, reordered, wrong-type and mismatched manifest/payload entries? Are integrity tokens checked consistently and described honestly as FNV-1a rather than cryptographic SHA-256?
3. Is the backup artifact complete against the canonical library-only backup contract, including all required categories, preferences, Trash and per-type records?
4. Does restore provide the required preview/confirmation, isolated staging, recovery point, replacement semantics, post-restore verification and rollback? If any behavior is unsupported, report it explicitly and implement every feasible authorized host-independent part.
5. Are migration versions and unknown/corrupt data handled safely without inventing unsupported historical schemas?
6. Are all user-facing actions registered and wired to durable storage, with errors and partial outcomes visible rather than silently swallowed?
7. Do tests exercise persistence across reload/restart boundaries and failure paths, or only mocks/in-memory state?

## 6. Immutable owner boundaries

- Work only on existing branch `feature/stage-7-persistence`; preserve valid commit history.
- No reset, force-push, history rewrite, PR creation/update, merge, release or default-branch source changes.
- No live vault, notes, Obsidian settings, plugin folder, user data or real `data.json`; use isolated fixtures only.
- Binary ZIP implementation and compression/dependency/package-policy changes remain **BLOCKED** pending explicit owner approval. Do not add, vendor, upgrade or replace dependencies or edit lockfiles. Do not disguise JSON as ZIP.
- Host file-picker UX requiring actual Obsidian host integration remains a host residual; complete independent host-agnostic work now.
- Stage 8 Desktop/Android QA is **OUT OF SCOPE**. Do not start Stage 8.
- Do not change approved Semantic IDs, definitions or groups.
- Keep Palette and Background strictly separate.
- No Light/Dark variants; no table cell/row/column backgrounds; do not implement the 32 decorative Callouts; do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless explicitly accepted. Do not create a production parser, new note syntax or full CM6 semantic decorations before acceptance.
- Context saving does not authorize changes to protected resources.

## 7. GitHub publication and owner-chat contract

After each meaningful batch, cumulatively update:
- `2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md` — full matrix, source/action/storage traces, tests, exact commits/CI, blockers, residuals and READY queue;
- `2ESDS/CURRENT_CONTEXT.md` — append-only; preserve historical records and owner decisions;
- `2ESDS/CONTEXT_CHANGELOG.md` — append the checkpoint.

Read every changed file back from GitHub and verify its content/blob SHA. Never claim publication, testing, verification or PASS without direct evidence.

Grok's reply to the owner in chat must contain **GitHub links only**. No prose, summaries, test counts, pasted task text, code or detailed report in chat. Publish all details on GitHub. Return links to the updated cumulative report, CURRENT_CONTEXT, implementation branch, exact CI run(s) for the latest HEAD, and this task where useful. Provide the URLs as the entire owner-chat response.

## 8. Start now

Start with the exact CI #178 and live HEAD audit above. Then execute the highest-value authorized host-independent READY item and continue the recursive loop until the queue is genuinely empty or a real boundary blocks it.

**STAGE 7 OWNER ACCEPTANCE: PENDING.**  
**STAGE 8: OUT OF SCOPE.**
