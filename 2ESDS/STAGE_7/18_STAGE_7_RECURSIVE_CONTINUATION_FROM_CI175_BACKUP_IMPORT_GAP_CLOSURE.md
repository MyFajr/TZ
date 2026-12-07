# Stage 7 — Recursive continuation from CI #175; close backup and package integrity gaps

**Execution mode: CONTINUOUS, evidence-driven.** This is an implementation and verification task, not an audit-only handoff. After every meaningful result, immediately continue with the next useful, logical, feasible, already-authorized Stage 7 action. Do not wait for another owner prompt or task number.

## 1. Live handoff — verify before acting

- Code repository: `MyFajr/2esds`
- Authorized branch: `feature/stage-7-persistence`
- Latest cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md)
- Reported HEAD after CI #175: `a085d398b9ea54655c07fe046248695f68afec47`
- CI #175: [47498704131](https://github.com/MyFajr/2esds/actions/runs/47498704131)
- Current context: [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md)
- Previous instruction: [task 17](17_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI174.md)

Re-read the live branch ref, commit ancestry, workflow run metadata and exact CI head SHA, cumulative report, CURRENT_CONTEXT, CONTEXT_CHANGELOG, canonical Stage 7 requirements and actual source/test diff. The handoff SHA above is a reported snapshot, not permission to overwrite newer work.

The owner-supplied SHA `fae7a7e923b88df8e4cd39b97580691bbd9b0dc8` was not found in `MyFajr/2esds` when checked for this handoff. Do not attribute it to the implementation repository unless a fresh lookup proves otherwise. Use the actual branch HEAD and exact CI head SHA as sources of truth.

The current report says CI #175 SUCCESS and 179 PASS. Independently verify the run and its exact head before treating it as validation of the current branch.

## 2. Important source-level findings to investigate — do not dismiss as READY-empty

The current GitHub source at the reported HEAD exposes concrete questions that must be reconciled against canonical Stage 7.5 and 7.6 criteria:

1. `src/features/navigation/register-actions.ts` holds `lastBackup` in a local closure. The backup action flow therefore appears session-held; verify whether an artifact can be exported, retained, re-opened and restored after plugin/application restart through an actual supported path.
2. `src/features/persistence/backup-restore.ts` currently builds a backup from `library.exportSnapshot()`, passing `snapshot.records` and `snapshot.recents` to `buildLibraryPackage`. Verify whether all required library-only content is included: typed Palette and Background records, categories, library preferences and Trash; history inclusion must follow the approved option/contract.
3. `src/features/persistence/package-format.ts` labels an entry field `sha256`, but its `integrityHash` implementation is explicitly FNV-1a 32-bit and emits an 8-character value. This is not SHA-256. Canonical Stage 7 requires SHA-256. Trace every producer/consumer and correct the algorithm/contract without adding an unapproved dependency or mislabelling a weaker hash.
4. `restoreBackup` currently validates/parses/migrates and calls `library.importSnapshot`. Verify whether this satisfies the canonical requirement for full validation, a visible restore plan, isolated staging, atomic generation switch (or proven equivalent), recovery point retention, rollback and crash-boundary safety. Do not infer atomicity from a successful happy-path round-trip test.
5. The existing CI #175 test described in the commit verifies a single in-memory create → mutate → restore path. Determine which required backup/export/import failure, restart, corruption, compatibility, atomicity and recovery cases are not covered.

These are audit triggers grounded in the current source, not permission to assume implementation details that have not been traced. Inspect the repository contract, adapters, composition root, UI/action path, all tests and canonical specification before deciding exact fixes.

## 3. Mandatory recursive execution loop

After every meaningful finding, implementation, test, failure, fix, CI result, report update or checkpoint, repeat:

**read live GitHub state → verify exact HEAD and evidence → rescan canonical Stage 7.1–7.7 clauses → classify each residual → execute the next useful/logical/feasible/already-authorized READY item → test → verify → publish evidence → rescan again.**

Do not stop after an audit, one fix, a passing test, green CI, report publication or identification of a blocker. If one item is blocked, continue independent READY work. Do not wait for task 19 or another owner message.

Do not invent work merely to keep the loop running. Stop only when a fresh, complete, evidence-backed scan proves no useful, logical, feasible, already-authorized Stage 7 READY work remains. READY queue empty is not Stage 7 acceptance; OWNER ACCEPTANCE remains PENDING until the owner explicitly accepts.

If a real execution limit interrupts work while READY items remain, publish a resumable checkpoint with READY QUEUE: NOT EMPTY, exact HEAD, verified work, remaining READY items and one precise next action. Do not claim background execution after the active run ends.

## 4. Canonical requirements to close or classify

Use [01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION.md](01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION.md) and the canonical [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md), especially Stage 7.5 import/export and 7.6 backup/restore requirements. Also re-read current AGENTS.md, ADR-001 and ADR-002.

### 4.1 Stage 7.5 — package/import/export

Audit each requirement independently, including:
- typed single-item, typed-set, category, selected-item and full-library flows;
- versioned manifest separated from Palette/Background payloads;
- stable IDs, schema markers, relative paths, sizes, and genuine SHA-256 hashes;
- dry-run/preflight and complete preview;
- explicit conflict choices; no silent overwrite;
- per-object atomicity, idempotent retry by operation ID, cancellation, progress, cleanup and truthful per-object outcomes;
- package validation, corruption handling, compatibility and unsupported formats;
- export validation before success is reported.

Binary ZIP and any compression dependency/package-policy change remain BLOCKED pending explicit owner approval. Do not add, install, vendor, upgrade or replace dependencies; do not alter lockfiles; do not create a disguised archive format. A logical JSON package may be improved only within the existing approved scope and must be described honestly as JSON, not ZIP. Do not fake the host file picker. Separate host-independent package logic from host-picker UX and real host QA.

### 4.2 Stage 7.6 — backup/restore

Audit and implement every host-independent READY requirement:
- library-only backup includes the exact approved content and excludes whole `data.json`, Obsidian settings, notes, secrets and unrelated user data;
- artifact is serializable and usable beyond a single in-memory action closure, within the approved logical package scope;
- complete structural/schema/hash validation before mutation;
- a restore plan previews additions, updates, replacements, preserved and skipped records;
- isolated staging and atomic generation switch or a proven equivalent;
- previous generation retained until restored data is verified readable and hashes match;
- cancellation before commit leaves active data unchanged; commit cannot leave a partial library;
- rollback/recovery works at every relevant failure boundary;
- no success is reported before final verification.

Add focused positive and negative tests: restart/reload or serialization round-trip where applicable, malformed/corrupt backup, hash mismatch, unknown/newer schema, duplicate IDs, missing category references, failed staging, failed commit, cancellation, rollback, recovery-point retention, and Palette/Background isolation. Use isolated fixtures and fault-injection adapters only.

### 4.3 Remaining Stage 7.1–7.7

Reconcile all remaining PARTIAL, NOT VERIFIED, deferred or ambiguous clauses—not just the two highlighted above. For each, record the exact canonical clause, observable behavior, source path, action/UI path, persistence/reload path, test names, exact commit/CI, status and reason. Execute every independent host-independent READY item now.

## 5. Owner authorization and immutable boundaries

- Work only on existing branch `feature/stage-7-persistence`; preserve all valid commits.
- No reset, force-push, history rewrite, PR creation/update, merge, release or default-branch source changes.
- No live vault, notes, Obsidian settings, plugin folder, user data or real `data.json`; use isolated fixtures only.
- Binary ZIP and dependency/package-policy changes remain BLOCKED pending explicit owner approval.
- Stage 8 is OUT OF SCOPE. Do not start Stage 8.
- Do not change approved Semantic IDs, definitions or groups.
- Keep Palette and Background strictly separate.
- Do not introduce Light/Dark variants.
- Do not add table cell/row/column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless explicitly accepted by the owner. Do not create a production parser, new note syntax or full CM6 semantic decorations before acceptance.
- Context-saving requirements do not grant permission to modify protected resources.

## 6. Verification and publication

After each implementation batch:
- run focused tests and relevant regression tests;
- run typecheck, lint, format, full test and build checks as applicable;
- record actual commands, results and environment; distinguish local checks from GitHub CI;
- verify CI against the exact latest implementation HEAD;
- re-read live branch ref and ancestry;
- update the cumulative report with criterion-level evidence, source/action/UI traces, test names, exact commits/CI, residuals, blockers, owner decisions and a truthful READY queue;
- append to CONTEXT_CHANGELOG and update CURRENT_CONTEXT without deleting history or silently rewriting decisions;
- read all changed GitHub documents back and verify published contents and blob SHAs;
- if the report exposes another independent READY item, return to implementation before closeout.

Preserve prior reports and task files. Do not overwrite task 17.

## 7. Grok owner-chat response contract — GitHub links only

The response to the owner in Grok chat must contain **GitHub links only**. No explanatory prose, summaries, test counts, status paragraphs, pasted report details or task text.

Publish all detailed reports, criterion matrices, implementation details, tests, evidence, logs, blockers, decisions, checkpoints and next actions on GitHub. After readback verification, return only links to:
- updated cumulative execution report;
- updated CURRENT_CONTEXT;
- implementation branch;
- exact CI run(s) for the latest implementation HEAD;
- this task link when useful.

Use copyable links if supported. Never claim publication/readback unless verified.

## 8. Start now

Verify live branch and CI #175 exact-head metadata. Inspect the full source/test diff and trace the backup and package flows end-to-end. Resolve every useful, logical, feasible, already-authorized host-independent Stage 7.5/7.6 gap, then recursively rescan all Stage 7.1–7.7 criteria. If a residual is genuinely blocked or out of scope, document its exact owner decision or scope boundary and continue independent READY work. If no READY work remains, publish a complete evidence-backed residual matrix and READY-empty checkpoint without implying Stage 7 acceptance.

**Stage 7 OWNER ACCEPTANCE: PENDING.**  
**Stage 8: OUT OF SCOPE.**