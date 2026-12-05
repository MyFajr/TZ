# Stage 7 — Recursive continuation from CI #176; criterion-level closure

**Execution mode: CONTINUOUS, recursive, evidence-driven.** Continue implementing and verifying the remaining authorized Stage 7 work. After every meaningful result, immediately rescan and execute the next useful, logical, feasible, already-authorized item. Do not wait for another owner prompt or task number.

## 1. Live state to verify first

- Code repository: `MyFajr/2esds`
- Authorized branch: `feature/stage-7-persistence`
- Latest reported implementation HEAD: `2e465cdb01339d8b5bb907005e4b9b00a27d4828`
- CI #176: [47499348310](https://github.com/MyFajr/2esds/actions/runs/47499348310)
- Cumulative report: [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md)
- Current context: [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md)
- Previous instruction: [task 18](18_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI175_BACKUP_IMPORT_GAP_CLOSURE.md)
- Canonical Stage 7 specification: [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md), especially sections 18, 20–22, 33 and 37, plus accepted ADRs and repository AGENTS.md.

Re-read live branch ref, commit ancestry, exact workflow run head SHA and jobs, cumulative report/context/changelog, canonical requirements, actual source/test diff and prior task evidence. The reported HEAD is a handoff hint only; never overwrite newer work.

The owner-supplied SHA `df6b62978d6f4477575ea20fb631c4e78628519d` was not found in `MyFajr/2esds` when checked for this handoff. Do not treat it as an implementation commit unless a fresh lookup proves otherwise. CI #176 metadata identifies exact HEAD `2e465cdb01339d8b5bb907005e4b9b00a27d4828`; independently verify it.

CI #176 was independently read as SUCCESS on `feature/stage-7-persistence` at `2e465cdb01339d8b5bb907005e4b9b00a27d4828`; Quality gate, Typecheck, Lint, Format check, Test and Build steps succeeded. The cumulative report says 181 PASS. This is automated validation only, not Stage 7 acceptance or host/device QA.

## 2. Current evidence and concrete gaps — recheck against live HEAD

The latest cumulative report currently says:
- 7.1 PARTIAL → improved
- 7.2 VERIFIED unit
- 7.3 PARTIAL → improved
- 7.4 PARTIAL → improved
- 7.5 PARTIAL (logical package; binary ZIP blocked; host picker residual)
- 7.6 PARTIAL → improved
- 7.7 PARTIAL → improved
- OWNER ACCEPTANCE: PENDING

The report's READY queue lists ZIP policy, host file-picker and Stage 8 Desktop/Android QA, then concludes no further independent host-independent READY items. That conclusion is not sufficient while multiple sub-stages remain PARTIAL and no clause-by-clause evidence matrix is supplied. Reconcile every PARTIAL clause, not merely the examples below.

### 2.1 Package integrity — confirmed source-level concern at reported HEAD

The current `src/features/persistence/package-format.ts` implementation names the manifest field `sha256`, but `integrityHash()` is FNV-1a 32-bit and emits an 8-character hex value. It is not SHA-256. The package parser also skips a manifest entry when its matching record is absent and does not establish a complete one-to-one manifest/payload correspondence. The `byteSize` is based on JavaScript string length, not encoded UTF-8 bytes.

Trace all producers/consumers and the accepted contract. Implement actual SHA-256 using an already available, approved platform primitive if feasible without changing dependency/package policy. If no approved host-independent primitive exists, document the precise blocker and do not mislabel a weaker checksum as SHA-256. Validate missing, extra, duplicate, reordered, wrong-type and mismatched entries, stable IDs, path safety, schema versions and encoded byte sizes.

### 2.2 Backup/restore — confirmed source-level concern at reported HEAD

The current `src/features/persistence/backup-restore.ts` creates a package from `snapshot.records` and `snapshot.recents`; verify the canonical full-backup requirement to include categories, library preferences and Trash, with journal inclusion only according to the approved option/contract. Ensure no whole `data.json`, Obsidian settings, notes, secrets or unrelated user data are included.

The current `restoreBackup()` validates/parses/migrates and calls `library.importSnapshot(..., mode)`. This does not by itself prove a visible restore plan, isolated staging generation, atomic whole-library switch, retained recovery point, verified post-restore read/hash checks or rollback after failure. Implement only what the existing approved repository/adapter architecture can support; do not claim atomicity from a happy-path in-memory test.

The latest CI #176 commit persists `lastBackup` inside the plugin-data envelope and restores it through the load path. The current source still uses an in-memory `MemoryLibraryRepository` with plugin-data serialization/load-save; trace the full startup, mutation, backup, reload and recovery lifecycle. Confirm persistence failures are surfaced and never silently reported as success.

### 2.3 Operation journal and migration recovery

Inspect `src/features/persistence/operation-journal.ts` and every call site. The current implementation is an in-process array with a sequence counter, not durable across restart. The interface comment says “durable intent log”; reconcile that claim with actual persistence and the canonical operation-journal requirement. Do not report durable crash recovery unless journal records are actually persisted and replay/reconciliation is implemented and tested. Keep journal scope limited to 2ESDS library operations.

Inspect `migrations.ts` and all schema fixtures. The current migration chain contains v0 → v1 only. Verify older supported formats, missing migration edges, malformed records, unknown newer schema, failed migration, backup-before-migration, rollback and restart boundaries. Add only migrations supported by canonical schemas; do not invent old schemas or claim compatibility without fixtures.

## 3. Mandatory Stage 7.1–7.7 clause matrix

Create and maintain an evidence matrix for every canonical requirement in sections 18, 20–22, 33 and 37. For each clause record: exact clause/reference, status (VERIFIED / PARTIAL / NOT VERIFIED / BLOCKED / OUT OF SCOPE), source path and function, user/action path, storage/reload path, test names and result, exact commit and exact-HEAD CI, residual, blocker and next action.

Minimum areas:

- **7.1 Schema and compatibility:** reconcile Palette/Background/category schemas with approved model contracts; schema versioning; migration chain; old/current/newer schema behavior; no semantic-ID or group changes.
- **7.2 Repository/storage:** actual production adapter and capabilities; safe read/write; concurrency/revision conflicts; plugin lifecycle; restart/reload; persistence error reporting; no volatile fallback presented as durable.
- **7.3 CRUD and categories:** create/read/update/delete for Palette and Background; category create/rename/reorder/delete; typed category ownership; move and bulk move; stable IDs/timestamps; trash/restore/permanent delete; duplicate and idempotent retry; conflicts and referential integrity.
- **7.4 Favorites and recents:** durable favorites and recent events; accurate timestamps; per-type isolation; clearing behavior; restart/reload; no fabricated dates.
- **7.5 Import/export:** Palette/Background separation; object/selection/category/full-library flows; manifest separate from payload; real SHA-256; provenance; preflight/dry-run; path/size/schema/validator checks; conflict preview and resolution; per-object atomicity; best-effort partial import; operation journal; idempotent retry; cancellation; corrupted entry vs corrupted manifest handling; export validation; crash recovery; final operation report.
- **7.6 Backup/restore:** approved library-only content; serializable backup; manifest and real hashes; inspect/validate; restore preview and explicit confirmation; staging; atomic whole-library replacement; previous generation recovery point; verify before success; cancellation and rollback at failure boundaries.
- **7.7 Migrations/data tests:** supported version-by-version migrations; backup/rollback strategy; malformed/corrupt data; old and newer schema behavior; partial/conflict cases; recovery after restart; UI compatibility.

Do not silently reclassify unresolved clauses as Stage 8. Stage 8 covers later real Desktop/Android host QA, target-device performance and final regression. Host-independent logic, tests, error handling and adapter contracts that can be completed in Stage 7 must be completed now.

## 4. Execute the recursive loop — do not stop at the report

After every meaningful finding, implementation, test, failure, fix, CI result, report update or checkpoint:

**read live GitHub state → verify exact HEAD → rescan every canonical Stage 7 clause → classify residuals → execute next useful/logical/feasible/already-authorized READY item → test → verify → publish evidence → rescan again.**

The report's present READY-empty claim is not accepted as proof. First resolve or precisely classify the PARTIAL items above and any other gaps revealed by the full matrix. If one item is blocked, continue independent READY work. Do not wait for another owner task.

Do not invent work merely to continue. Stop only when a fresh full matrix proves no useful, logical, feasible, already-authorized Stage 7 READY work remains. READY queue empty is not owner acceptance.

If execution limits interrupt work while READY items remain, publish a checkpoint with READY QUEUE: NOT EMPTY, exact HEAD, verified progress, remaining READY items and one precise next action. Do not claim background execution after the active run ends.

## 5. Immutable owner boundaries

- Work only on existing branch `feature/stage-7-persistence`; preserve valid commit history.
- No reset, force-push, history rewrite, PR creation/update, merge, release or default-branch source changes.
- No live vault, notes, Obsidian settings, plugin folder, user data or real `data.json`; use isolated fixtures only.
- Binary ZIP and any compression/dependency/package-policy changes remain BLOCKED pending explicit owner approval. Do not install, add, vendor, upgrade or replace dependencies or edit lockfiles. Do not disguise JSON as ZIP.
- Host file-picker UX requiring actual Obsidian host integration must be marked host residual; complete independent host-agnostic import pipeline work now.
- Stage 8 is OUT OF SCOPE. Do not start Stage 8.
- Do not change approved Semantic IDs, definitions or groups.
- Keep Palette and Background strictly separate.
- No Light/Dark variants.
- No table cell/row/column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- ADR-002 remains PROPOSED unless explicitly accepted. Do not create a production parser, new note syntax or full CM6 semantic decorations before acceptance.
- Context saving does not grant permission to modify protected resources.

## 6. Verification and GitHub publication

For each implementation batch:
- run focused tests and regression tests;
- run typecheck, lint, format, full tests and build as applicable;
- record actual commands and results; distinguish local checks from GitHub CI;
- verify CI against exact latest implementation HEAD;
- verify branch HEAD and ancestry after every push;
- update the cumulative report with the full Stage 7 clause matrix, exact source/action/storage traces, test names, commits, CI, residuals and READY queue;
- append to CONTEXT_CHANGELOG and update CURRENT_CONTEXT without deleting history or rewriting owner decisions;
- read changed files back from GitHub and verify blob SHAs/content;
- if report or audit exposes another independent READY item, continue implementation before closeout.

Preserve prior reports and task files. Do not overwrite task 18.

## 7. Grok owner-chat response — GitHub links only

The response to the owner in Grok chat must contain **GitHub links only**. No explanatory prose, summaries, test counts, status paragraphs, pasted report details, task text or code.

Publish all detailed reports, criterion matrices, source/test evidence, logs, blockers, decisions, checkpoints and next actions on GitHub. After readback verification, return only links to:
- updated cumulative execution report;
- updated CURRENT_CONTEXT;
- implementation branch;
- exact CI run(s) for latest implementation HEAD;
- task 19 link when useful.

Never claim publication/readback unless verified.

## 8. Start now

Verify live branch and CI #176 exact-head metadata. Re-read all current Stage 7 source and tests, then produce the clause matrix and execute the highest-value host-independent READY gap. Prioritize correcting the false SHA-256 contract, backup content/restore safety, durable operation journaling and migration recovery if the live source still confirms these gaps. Continue through CRUD, categories, favorites/recents and import/export tests until the full scan proves READY empty. Publish a GitHub-only handoff link set to the owner.

**Stage 7 OWNER ACCEPTANCE: PENDING.**  
**Stage 8: OUT OF SCOPE.**