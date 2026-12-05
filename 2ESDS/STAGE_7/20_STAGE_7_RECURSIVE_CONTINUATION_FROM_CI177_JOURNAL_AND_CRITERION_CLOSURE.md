# Stage 7 — Recursive continuation from CI #177; evidence closure and next READY execution

**Execution mode: CONTINUOUS, recursive, evidence-driven.** This task continues task 19 from the latest reported implementation state. It is an active execution instruction, not a request for another plan. After every meaningful result, immediately rescan the remaining authorized scope and execute the next useful, logical, feasible, already-authorized item. Do not wait for another owner message or task number.

## 1. Latest handoff — verify live before acting

- Code repository: `MyFajr/2esds`
- Authorized branch: `feature/stage-7-persistence`
- Reported HEAD: `ca63a7eee327863896332e548fa1d49550fe357d`
- CI #177: https://github.com/MyFajr/2esds/actions/runs/47520186635
- Cumulative report: https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md
- Current context: https://github.com/MyFajr/TZ/blob/main/2ESDS/CURRENT_CONTEXT.md
- Previous instruction: task 19, linked below.

Independently fetch the live branch ref, commit, CI run metadata and jobs. CI #177 metadata reports SUCCESS on `feature/stage-7-persistence` at exact HEAD `ca63a7eee327863896332e548fa1d49550fe357d`; the Quality gate's Typecheck, Lint, Format check, Test and Build steps are reported successful. The cumulative report says 181 PASS. Verify these facts directly; automated CI is not Stage 7 acceptance.

Previous task 19's reported HEAD `2e465cdb01339d8b5bb907005e4b9b00a27d4828` is superseded by CI #177's reported HEAD. Never reset, overwrite or discard newer work.

## 2. What CI #177 claims — verify against source and tests

The CI #177 commit message says:
- rename the misleading package field from `sha256` to `integrityToken`, acknowledging that the algorithm is FNV-1a;
- persist and hydrate the operation journal through the plugin-data envelope.

The cumulative report currently labels these as “VERIFIED code”, but it still gives only a short sub-stage summary:
- 7.1 PARTIAL → improved
- 7.2 VERIFIED unit
- 7.3 PARTIAL → improved
- 7.4 PARTIAL → improved
- 7.5 PARTIAL
- 7.6 PARTIAL → improved
- 7.7 PARTIAL → improved

The report still says there are no further independent host-independent READY items, without publishing the mandatory clause-by-clause evidence matrix. This is not sufficient proof that the READY queue is empty or that the remaining PARTIAL criteria are resolved.

Audit the exact CI #177 diff and full current source, not only the commit message or report.

### 2.1 Operation journal: persistence is not automatically crash recovery

Trace every journal producer and consumer, the plugin-data serialization envelope, startup hydration, mutation/save ordering and error propagation.

Verify with isolated tests:
- journal records survive serialize → unload/recreate → hydrate;
- sequence/order and IDs remain stable, with malformed/unknown records handled safely;
- journal persistence failure is surfaced and cannot be reported as a successful durable operation;
- operation intent/result semantics are accurate;
- restart boundaries and interrupted operations are either reconciled/replayed safely or explicitly marked unsupported;
- journal scope contains only approved 2ESDS library operations.

Do not claim crash recovery, replay or durable intent semantics unless code and tests prove them. Correct misleading comments/report wording if needed.

### 2.2 Package integrity and manifest validation

Verify the `integrityToken` name and FNV-1a behavior consistently across producers, consumers, schemas, tests and docs. Do not call it cryptographic integrity or SHA-256.

Re-audit the complete manifest/payload relationship: missing, extra, duplicate, reordered, wrong-type and mismatched entries; UTF-8 byte-size semantics; stable IDs; path safety; schema versions; corrupted manifest versus corrupted payload. Implement every feasible host-independent correction that is already authorized and requires no dependency/package-policy change.

### 2.3 Backup/restore, migration and repository lifecycle

Re-check task 19's findings against live HEAD; do not assume they remain unchanged:
- backup coverage must be compared with the canonical library-only backup contract (including categories, preferences and Trash where required);
- restore must be assessed for preview/confirmation, staging, recovery point, whole-library replacement, post-restore verification and rollback;
- migration behavior must be assessed for every actually supported schema, malformed and unknown-newer data, backup/rollback and restart boundaries;
- repository writes, plugin-data envelope preservation, startup/load/save lifecycle and persistence-error reporting must be traced end-to-end.

Do not invent historical schemas or claim atomicity/recovery from happy-path unit tests. Use isolated fixtures only.

## 3. Mandatory criterion-level Stage 7.1–7.7 evidence matrix

Re-read the canonical `STAGE_5_7_UX_UI_PRODUCT_SPEC.md` sections 18, 20–22, 33 and 37, accepted ADRs and repository `AGENTS.md`. Build a clause-level matrix for every applicable Stage 7 requirement. For each clause record:
- exact canonical clause/reference;
- status: VERIFIED / PARTIAL / NOT VERIFIED / BLOCKED / OUT OF SCOPE;
- source path and function;
- actual user/action path;
- persistence, reload and recovery path;
- exact test names and results;
- implementation commit and CI run tied to that exact HEAD;
- residual, blocker and next action.

Cover all areas, not just CI #177:
- 7.1 schemas, compatibility and migrations;
- 7.2 repository/storage, lifecycle, conflicts and surfaced failures;
- 7.3 Palette and Background CRUD, categories, typed ownership, Trash, bulk operations and referential integrity;
- 7.4 favorites and recents, per-type isolation and reload;
- 7.5 import/export, manifests, integrity, validation, preview/conflicts, cancellation, partial failure, journal and recovery;
- 7.6 library-only backup/restore, staging, recovery point, verification and rollback;
- 7.7 migrations, corrupt/partial data and restart regression.

A summary label such as “PARTIAL→improved” is not criterion-level evidence. A passing test count does not replace the matrix.

## 4. Recursive execution rule — mandatory

After every meaningful finding, code change, test, failure, fix, CI result, report update or checkpoint:

**fetch live GitHub state → verify exact HEAD → rescan the full canonical Stage 7 matrix → classify every residual → select the next useful/logical/feasible/already-authorized READY item → execute it now → test → verify → publish evidence → rescan again.**

Do not stop after:
- a green CI run;
- one implementation commit;
- correcting the integrity field name;
- persisting the journal;
- producing the matrix or a report;
- writing a READY queue.

If one item is blocked, continue independent READY work. Do not ask the owner to approve work already authorized. Do not invent tasks merely to keep working.

Stop only when a fresh full matrix proves that no useful, logical, feasible, already-authorized Stage 7 READY work remains, or a genuine owner-only/access/safety boundary prevents further progress. An empty READY queue is not Stage 7 owner acceptance.

If execution limits interrupt work while READY items remain, publish a checkpoint with **READY QUEUE: NOT EMPTY**, exact HEAD, verified progress, remaining READY items and one precise next action. Do not claim background execution after the active run ends.

## 5. Immutable owner boundaries

- Work only on existing branch `feature/stage-7-persistence`; preserve valid commit history.
- No reset, force-push, history rewrite, PR creation/update, merge, release or default-branch source changes.
- No live vault, notes, Obsidian settings, plugin folder, user data or real `data.json`; isolated fixtures only.
- Binary ZIP implementation and compression/dependency/package-policy changes remain BLOCKED pending explicit owner approval. Do not add, vendor, upgrade or replace dependencies or edit lockfiles. Do not disguise JSON as ZIP.
- Host file-picker UX requiring actual Obsidian host integration remains a host residual; complete independent host-agnostic import pipeline work now.
- Stage 8 Desktop/Android QA is OUT OF SCOPE. Do not start Stage 8.
- Do not change approved Semantic IDs, definitions or groups.
- Keep Palette and Background strictly separate.
- No Light/Dark variants; no table cell/row/column backgrounds; do not implement the 32 decorative Callouts; do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless explicitly accepted. Do not create a production parser, new note syntax or full CM6 semantic decorations before acceptance.
- Context saving does not authorize changes to protected resources.

## 6. GitHub evidence and publication

For each implementation batch, run focused and regression tests plus typecheck, lint, format, full tests and build as applicable. Record actual commands/results and distinguish local checks from GitHub CI. Verify the exact latest implementation HEAD and CI association.

Update cumulatively:
- `2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md` — full matrix, source/action/storage traces, tests, commits, exact CI, residuals and READY queue;
- `2ESDS/CURRENT_CONTEXT.md` — append-only, preserve history and owner decisions;
- `2ESDS/CONTEXT_CHANGELOG.md` — append the new checkpoint.

Read the published files back from GitHub and verify their contents/blob SHAs. Preserve tasks 18 and 19; do not overwrite them.

## 7. Grok owner-chat response contract

The reply to the owner in Grok chat must contain **GitHub links only**. No explanatory prose, summaries, test counts, status paragraphs, pasted task text, report details or code.

Publish all detailed work, criterion matrices, test evidence, blockers, decisions, checkpoints and next actions on GitHub. After successful publication and readback verification, return only links to:
- updated cumulative execution report;
- updated CURRENT_CONTEXT;
- implementation branch;
- exact CI run(s) for the latest implementation HEAD;
- this task link when useful.

Never claim publication, verification, test success or completion unless directly confirmed.

## 8. Start now

Verify live branch and CI #177 exact-head metadata, inspect the complete CI #177 diff and current source/tests, then execute the highest-value already-authorized host-independent READY gap. Continue the recursive loop until the READY queue is genuinely empty or a real boundary blocks it.

**Stage 7 OWNER ACCEPTANCE: PENDING.**  
**Stage 8: OUT OF SCOPE.**
