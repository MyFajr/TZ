# Wave 10 — Stage 6.5 editor contract completion and Stage 6.2–6.6 conformance

**Baseline:** Wave 9 report documentation commit `19f5c5b89bb5496d4a1f3be300c68b223960ff31`; report readback blob `5544336de3aba628d05c0a1c7af652a1f5686b2b`.
**Implementation branch:** `MyFajr/2esds:feature/stage-6-2-to-6-6`.
**Verified starting HEAD:** `1a8c937652d53b7e443fdbd786282f79cb29c892`.
**Verified CI:** #148 SUCCESS, exact head SHA `1a8c937652d53b7e443fdbd786282f79cb29c892`.

## 1. Current evidence and purpose

Wave 9 improved navigation destinations, focused details, category filtering and selection-mode UI. Its own report still marks 6.5 Editors PARTIAL; 6.2/6.3/6.6 improved but not accepted; host runtime NOT VERIFIED; virtualization NOT VERIFIED; performance NOT MEASURED.

The canonical Stage 6.5 specification is `STAGE_6/SPECIFICATION/06_5_EDITORS.md`. It requires separate Palette and Background editors on shared presentation infrastructure, complete typed draft/validation/preview behavior, revision/conflict handling, unsaved-change flow, and strict absence of production writes. Stage 6.3 and 6.6 specifications remain authoritative for catalog and selection contracts.

**Objective:** complete every remaining feasible, explicitly specified, authorized code-level editor requirement; independently re-audit the 6.2–6.6 implementation against canonical contracts and close any newly confirmed READY code-level gaps. Do not treat this task as permission to begin 6.7 or Stage 7.

## 2. Mandatory source-first audit

Before editing:
1. Re-fetch the live implementation branch tip and confirm it is a descendant of the verified Wave 9 HEAD. Preserve newer commits; never reset, force-push, rewrite shared history or discard work.
2. Read current `CURRENT_CONTEXT.md`, Wave 9 report, Stage 5 product specification and relevant Stage 5 schemas/contracts, plus Stage 6.2–6.6 specifications.
3. Build a requirement-to-code-to-test matrix. Every row must cite exact source section and implementation/test path. Mark READY / VERIFIED / BLOCKED / NOT APPLICABLE with evidence.
4. Distinguish an actually working user-visible behavior from a type, placeholder, registered handler, mock or scaffold.

## 3. Primary workstream — 6.5 Editors

Audit and implement, where specified and feasible:

- Two distinct typed editor models and routes: Palette Editor and Background Editor. Shared shell is allowed; domain models, validators and field namespaces must remain separate.
- Complete traceability for every accepted schema field: presence, type, default/optional semantics, nested paths and validation mapping. Do not invent fields or modify normative schemas/specifications to manufacture parity.
- Palette editor must preserve exactly the 30 approved Semantic IDs and five groups; Background editor must preserve its own complete source plan and G-11 per-surface diagnostics.
- Structural/schema/cross-field/capability validation pipeline with stable issue codes, exact fieldPath, severity and messageKey.
- Invalid drafts remain intact; edits to one field do not erase unrelated supported fields.
- Explicit pristine/dirty/validating/valid/invalid/conflict/outcome-unknown/closed states where applicable.
- Draft owner/base revision and stale-revision conflict behavior; no silent overwrite.
- Immutable preview snapshots, neutral sample data, preview isolation, error recovery and cancellation without mutating source/applied state or user notes.
- Dirty-exit Save / Discard / Stay behavior. Default Stay. If save capability is unavailable, do not show fake Save; preserve draft and explain the boundary.
- Local undo/redo only for draft editing if supported by the accepted contract.
- Fixture-backed in-memory flows only. Production create/update/save-as-copy remains disabled; no durable writes, Vault, loadData/saveData, data.json, user notes or Obsidian settings.

Add focused regression tests for every completed behavior and negative tests for cross-domain fields, lost draft, silent revision overwrite, preview mutation and accidental production writes.

## 4. Cross-workstream conformance audit — 6.2, 6.3, 6.4, 6.6

Reassess all still-open rows from Wave 9 against canonical specifications. Continue only where the requirement is explicit, in-scope, feasible and testable.

- **6.2 Navigation:** independent leaves/state, lifecycle cleanup, route/focus/back behavior, stale async work and responsive state transitions. Host-specific behavior remains NOT VERIFIED without the real Obsidian host.
- **6.3 Catalogs:** strict Palette/Background separation; deterministic search/filter/sort; paging/cursor correctness; stale-response protection; lazy/bounded rendering; empty/error/recovery states; cache invalidation; selection independence from mounted DOM. Do not implement virtualization until its prerequisites and real measurements/accessibility/focus checks justify it.
- **6.4 Actions/preview/feedback:** verify behavior, not handler registration; preserve all canonical Action IDs and feedback profiles; stage/capability boundaries; idempotency, cancellation, outcome-unknown and preview isolation. Preserve Wave 8 G-07 work unless a concrete regression is found.
- **6.6 Selection/bulk:** query snapshot and unloaded-result semantics, scope changes, typed refs, selection counts, select-all/invert eligibility, partial results and cancellation. Persistent mutations remain unavailable.

Do not reopen already VERIFIED work merely for cosmetic refactoring. Do not create speculative abstractions or endless cleanup.

## 5. Recursive autonomous execution — required

After every meaningful result:
1. Update the evidence ledger and classify every remaining requirement READY / BLOCKED / VERIFIED / NOT APPLICABLE.
2. Immediately execute all newly READY tasks that are logically useful, explicitly specified, feasible, testable and authorized. Do not wait for another owner prompt.
3. If one item is blocked, continue independent READY workstreams.
4. Add regression tests, rerun focused checks, then reassess earlier assumptions affected by the changes.
5. Repeat recursively until no useful authorized READY code-level work remains or a concrete environment/owner gate blocks progress.
6. Recursion is within this execution session, not background work after it ends. Do not invent cosmetic work to keep the loop running.

## 6. Hard boundaries

- Work only on `feature/stage-6-2-to-6-6`; verify and preserve the live tip.
- No PR, merge, force-push, branch deletion, rebase of shared history or default-branch change.
- No package/dependency/lockfile/build configuration changes without separate approval.
- No edits to normative Stage 5 specifications or ADRs to manufacture compliance.
- No production parser/CM6 semantic decorations before ADR-002 acceptance.
- No durable persistence or production writes; no user vault files, plugin installation folder, `data.json`, Obsidian settings or personal data.
- Do not change the 30 Semantic IDs, definitions or five groups.
- Do not mix Palette and Background; no Light/Dark variants.
- No table cell/row/column backgrounds; no 32 decorative Callouts; no `:::` syntax.
- **Stage 6.7 and Stage 7 are NOT AUTHORIZED. Do not start them.**
- Runtime/device QA must remain NOT VERIFIED without real host/device evidence. Performance must remain NOT MEASURED without reproducible measurements.
- Do not claim owner acceptance.

## 7. Verification and GitHub deliverables

Run the repository's documented quality gate on the exact final code SHA. Record commands, exit codes, test counts and CI URL/head SHA. Verify CI refers to the exact final implementation commit.

Publish final report:
`2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_WAVE_10_EDITOR_AND_CONFORMANCE_CLOSEOUT_REPORT.md`

The report must include:
- start/final implementation HEAD and branch;
- complete requirement matrix with canonical source section, code/test evidence and status;
- exact behaviors implemented and changed paths;
- tests, commands, exit codes, counts and tested SHA;
- CI URL and exact head SHA;
- G-07 disposition;
- runtime/device QA status and manual probe if blocked;
- virtualization/performance status and evidence, or NOT VERIFIED / NOT MEASURED;
- residual blockers and why recursion stopped;
- explicit statement that 6.7/Stage 7 were not started and owner acceptance is not assumed.

Read the report back from GitHub. Append concise, factual updates to `2ESDS/CURRENT_CONTEXT.md` and `2ESDS/CONTEXT_CHANGELOG.md`, then read both back and record exact commit/blob SHAs. Preserve historical reports.

## 8. Grok chat response — strict

Reply to the owner with only:
1. final Wave 10 report GitHub URL;
2. full MyFajr/TZ documentation commit SHA publishing report/context;
3. updated CURRENT_CONTEXT GitHub URL.

No report details, task text, logs, test output, summaries or commentary in chat.

**Start now:** verify live branch HEAD, read the current source contracts and evidence, then execute the recursive loop.
