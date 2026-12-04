# Wave 13 — Stage 6.7 Integration, QA & Acceptance

**Owner authorization:** explicit owner message on 4 December 2026: “6.7 начинай”.  
**Scope:** Stage 6.7 only. This task authorizes implementation-side integration, QA, evidence collection and in-scope defect fixes required to satisfy the canonical Stage 6.7 specification.  
**Baseline:** `MyFajr/2esds`, branch `feature/stage-6-2-to-6-6`, HEAD `cff2b379006f8225149648a1cffb27c2339eadf2`; CI #151 SUCCESS on that exact SHA. Re-verify live state before acting.  
**Wave 12 report:** [GROK_STAGE_6_2_TO_6_6_WAVE_12_SELECTION_BULK_AND_CLOSEOUT_REPORT.md](../EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_WAVE_12_SELECTION_BULK_AND_CLOSEOUT_REPORT.md).  
**Normative specification:** [06_7_INTEGRATION_QA_ACCEPTANCE.md](../SPECIFICATION/06_7_INTEGRATION_QA_ACCEPTANCE.md), plus [00_SCOPE_AND_GOVERNANCE.md](../SPECIFICATION/00_SCOPE_AND_GOVERNANCE.md), [06_3_CATALOGS.md](../SPECIFICATION/06_3_CATALOGS.md), [06_6_SELECTION_BULK.md](../SPECIFICATION/06_6_SELECTION_BULK.md), [09_AI_EXECUTION_PROTOCOL.md](../SPECIFICATION/09_AI_EXECUTION_PROTOCOL.md), Stage 6 plan and Stage 5 §§29.1, 32, 36.

## 1. Authorization and stage boundary

The owner has now explicitly authorized Stage 6.7. Proceed with Stage 6.7; do not treat earlier “not authorized” statements in historical Wave 11/12 documents as current restrictions.

Stage 7 is **not part of this task**. The owner's sequencing decision is:
- complete Stage 6.7 and obtain explicit Stage 6 owner acceptance/closure first;
- only after Stage 6 is formally closed may Stage 7 become the next development stage;
- do not begin Stage 7 design execution, implementation, persistence, CRUD, import/export, backup/restore, migrations or durable writes in this Wave;
- production persistent-write capability remains disabled. Stage 6 uses fixture-backed/in-memory test flows only.

This task does not authorize PR creation, PR merge, merging to default branch, force-push, reset, history rewriting, dependency/package changes, edits to user vault content, `data.json`, the installed plugin folder or Obsidian settings. Do not access or modify real user notes. Keep work on an isolated development branch. Prefer a new branch `feature/stage-6-7-integration-qa` based on the re-verified Wave 12 HEAD; if branch creation is unavailable, stop only that branch-dependent stream and report the blocker. Do not silently repurpose another branch.

## 2. Mandatory source-first baseline audit

Before changes:
1. Re-read CURRENT_CONTEXT and the exact normative documents above.
2. Verify the live code branch, HEAD, commit ancestry and CI run #151; confirm the supplied Wave 12 report corresponds to the same code HEAD.
3. Inspect the actual source tree, test suite, build scripts, host integration and existing evidence. Do not assume a report statement means runtime behavior is verified.
4. Build a requirement-to-evidence matrix for every applicable Stage 6.7 item and canonical Stage 5 §36 acceptance criterion. Preserve the canonical requirement IDs and wording; do not create a competing requirements list.
5. For each item classify: READY, BLOCKED (with exact reason), VERIFIED (with evidence), NOT VERIFIED, or NOT APPLICABLE (with rationale). Keep design/static/unit/integration/runtime/device evidence distinct.

Do not rewrite historical reports. Add a new Wave 13 report and append a concise, dated checkpoint to CURRENT_CONTEXT and CONTEXT_CHANGELOG.

## 3. Required Stage 6.7 workstreams

Execute all workstreams that are feasible and authorized. A blocked device/runtime stream must not stop independent automated, integration, accessibility or performance work.

### 3.1 Shared repository-port contract tests
Verify the fixture-backed in-memory adapter against the shared contract suite:
- typed errors;
- revision conflicts;
- capability reporting;
- deterministic paging;
- idempotency;
- cancellation;
- per-item and aggregate operation outcomes;
- safe behavior for partial completion and unknown outcomes.

Keep production durable writes disabled. Do not create a fake durable adapter or silently fall back to memory in production. Record which parts are Stage 6 fixture behavior and which remain Stage 7.

### 3.2 Unit and integration coverage
Run and extend tests for the actual contracts, including:
- domain policies, validators, query ranking/tie-break, capability and alias resolution;
- operation state transitions and error outcomes;
- selection query snapshots and selection independence from mounted DOM;
- editor drafts, validation, conflicts and dirty-state behavior;
- G-11 RenderPlan, surface-specific capabilities and omitted-layer diagnostics;
- end-to-end UI → dispatcher → use case → repository port → presenter;
- Palette and Background independent apply/unapply;
- catalog query, paging and stale-response protection;
- editor preview isolation and non-mutation;
- selection/bulk result reporting, cancellation and per-item outcomes;
- Stage 7 actions hidden/disabled and incapable of durable writes.

Do not weaken or delete failing tests to obtain a green result. Diagnose and fix the underlying in-scope defect, or record a specific blocker.

### 3.3 Lifecycle and cleanup
Verify open/close/reopen, duplicate leaf behavior, modal open/close and focus return, plugin unload/reload, and absence of leaked DOM, Obsidian listeners, observers, timers, subscriptions or asynchronous jobs. Add repeatable regression tests where feasible.

### 3.4 Accessibility
Verify:
- keyboard navigation and equivalent non-gesture actions;
- visible, unobscured focus and predictable focus order;
- modal focus entry, containment and return;
- accessible names/descriptions for icon-only controls;
- statuses not communicated by color alone;
- text scaling and narrow-pane behavior;
- Android touch targets against the product's 48 dp target;
- screen-reader labels and restrained announcements;
- reduced-motion behavior;
- grid/list navigation and focus retention during catalog updates or virtualization.

Record actual host/device and test method. Static inspection is not a substitute for screen-reader or device testing.

### 3.5 Obsidian Desktop runtime QA
If a real Desktop Obsidian host is available, install/run the exact candidate build in a controlled test vault and exercise the complete Stage 6 workflows:
- plugin load/unload and view lifecycle;
- navigation, Palette and Background catalogs, categories, search, filters, sorting, paging and Grid/List;
- preview and editors, including preview isolation;
- selection and bulk flows using fixtures only;
- apply/unapply separation;
- errors, empty states, stale results and recovery;
- keyboard and accessibility checks;
- no writes to real user notes or user data.

Record OS, Obsidian version, plugin build SHA, test vault/fixture identity (no personal data), repeatable steps, expected/actual results, logs and screenshots where useful. If a real host is unavailable, mark Desktop runtime NOT VERIFIED and provide exact owner-run steps. Do not infer runtime success from CI, mocks, jsdom or unit tests.

### 3.6 Obsidian Android runtime QA
If a real Android host/device is available, install/run the exact candidate build and test the same core workflows with touch-specific coverage:
- navigation and responsive layout;
- long-press plus explicit non-gesture selection entry;
- scrolling, paging, grid/list, touch targets and focus;
- modal/sheet behavior and keyboard visibility;
- preview/editor, apply/unapply and cleanup;
- orientation/window changes where applicable;
- memory/lifecycle behavior after repeated open/close.

Record exact device model, Android version, Obsidian version, plugin build SHA, fixture size, steps and results. If no real device is available, mark Android runtime NOT VERIFIED / BLOCKED and publish a concise repeatable test protocol for the owner. Never claim Android PASS from Desktop or emulator-only evidence; identify emulator evidence as such.

### 3.7 Large-list rendering, virtualization and selection
Wave 12 verified only the `computeLazyWindow` helper at unit level; true virtualization and its runtime/performance impact were NOT VERIFIED / NOT MEASURED.

Follow canonical 06_3 and 06_6 requirements:
- initial page size 50 and deterministic cursor paging;
- lazy rendering is required;
- never load/mount the entire library DOM at once;
- bound concurrent query and thumbnail work;
- stale-response protection and revision-aware cache invalidation;
- selection remains independent of mounted DOM and includes unloaded query results;
- no infinite-scroll-only access path;
- keyboard, focus, screen-reader and 48 dp touch behavior remain correct.

First measure the current lazy-window implementation on representative, documented fixture sizes and target environments. **Implement true virtualization only if measured results justify it and it can preserve accessibility, keyboard focus, scroll behavior and selection semantics.** Do not add virtualization merely to check a box. If the measured implementation is already adequate, document the evidence and recommendation instead. If virtualization is justified, implement it on the isolated Stage 6.7 branch, add tests for paging/selection/focus/teardown and measure before/after under the same conditions.

### 3.8 Performance measurements
Measure real user-visible interactions:
- initial catalog render;
- search response while typing;
- filter and sort;
- Grid/List switch;
- scrolling and page loading;
- thumbnail scheduling/rendering;
- opening details and editors;
- repeated view open/close and memory/resource cleanup.

Use repeatable fixture sizes and comparable warm/cold conditions. Record for every run:
- device/OS and Desktop or Android;
- Obsidian version;
- plugin build/commit SHA;
- library and category fixture sizes;
- warm/cold state;
- sample count;
- exact methodology/tooling;
- measured values and variability;
- known limitations.

Do not invent budgets or declare arbitrary thresholds as accepted. Derive proposed budgets from product requirements and target-device measurements; if no accepted threshold exists, report measured results and propose a threshold for owner approval. Do not apply web INP thresholds to Obsidian without validating the instrumentation and relevance.

### 3.9 Cross-cutting invariant suite
Re-run and add evidence for:
- exactly 30 approved Semantic IDs and five groups unchanged;
- Palette and Background schemas, validators, repositories, categories, previews and applied states remain separate;
- G-01 independent apply/unapply;
- G-09 canonical alias resolution and one handler;
- G-10 typed repository ports, explicit adapter selection, test-only in-memory adapter and production write gate;
- G-11 full source Background plan, surface-specific capabilities, deterministic render plans and omitted-layer diagnostics;
- preview never mutates Markdown, YAML/frontmatter, notes or applied state;
- no table cell/row/column backgrounds;
- no Light/Dark variants;
- no 32 decorative Callouts and no `:::` syntax;
- ADR-002 parser/CM6 gate remains intact;
- all 121 canonical Action IDs and 13 feedback profiles remain intact.

Any violation is a defect to fix only within this authorization and without changing owner-approved semantics. Do not create new product IDs or alter canonical registries.

## 4. Performance/virtualization decision rule

Use evidence, not preference:
1. establish baseline before optimizing;
2. identify the actual bottleneck and its user-visible impact;
3. compare candidate changes using the same fixtures, device, build conditions and methodology;
4. verify focus, keyboard, screen-reader, selection and lifecycle behavior;
5. implement only the smallest justified change;
6. repeat measurements and retain before/after evidence.

If no target device is accessible, do not fabricate measurements. Complete independent automated work and prepare the exact device test procedure, while marking the relevant runtime/performance claims NOT VERIFIED / NOT MEASURED.

## 5. Evidence ledger — mandatory format

Every verification entry must include:
- unique evidence ID;
- exact canonical requirement/test ID and source section;
- code commit/build SHA;
- environment (OS/device, Obsidian version);
- command or repeatable manual steps;
- expected result;
- actual result;
- date/time;
- log/screenshot/report link;
- status;
- limitations/blocker.

No personal notes, user data, secrets, access tokens or private vault contents may appear in evidence. A screenshot without environment and repeatable steps is insufficient for complex behavior.

## 6. Mandatory recursive READY loop — do not wait for another owner prompt

This instruction is part of the task and is mandatory.

After **every meaningful result** (audit finding, code change, test result, CI run, runtime check, measurement, accessibility finding, blocker resolution or report update):
1. update the internal task ledger and attach evidence;
2. re-scan the entire Stage 6.7 requirement matrix and dependency graph;
3. identify all newly READY tasks;
4. immediately execute every useful, logical, feasible and explicitly authorized READY task without waiting for another message or a new task from the owner;
5. after each result, repeat this loop;
6. if one workstream is BLOCKED, continue every independent READY workstream;
7. fix in-scope defects, add regression tests, rerun affected checks and repeat until no useful authorized READY work remains or a genuine owner/tool/environment gate is reached.

Do not stop merely because one test suite or CI run is green, one workstream is complete, or a report has been drafted. A green CI is a checkpoint, not Stage 6 acceptance.

For a BLOCKED item, record the exact missing capability/access/decision, the evidence already gathered, and the smallest owner action needed. Do not ask the owner routine questions whose answer is already specified. Do not make product decisions that the canonical specification reserves for the owner.

This recursive rule applies continuously within the active Grok execution session and available tool/runtime limits. It does not imply infinite execution, background work after the session ends, or permission to bypass a real gate.

## 7. Defect severity and stop conditions

Block only the affected workstream for data integrity/safety, stable ID/schema violation, Palette/Background crossing, API contract break, irreversible/ambiguous mutation, security issue or unresolvable dependency. Continue unrelated work.

Stop and request owner decision only when the canonical sources conflict, a product/UX choice is genuinely unspecified, an irreversible action lacks a contract, or the next action requires permission outside this task. Keep Stage 7 and all user-data operations out of scope.

## 8. Stage 6.7 final gate

Stage 6.7 may be proposed for owner acceptance only when:
- every Stage 6 P0 criterion has evidence or a clearly stated owner-visible blocker;
- §36 traceability is complete and no critical acceptance criterion is silently omitted;
- there is no critical contract regression;
- contract, unit, integration and lifecycle checks have actual recorded outcomes;
- Desktop/Android runtime, accessibility and performance claims exactly match available evidence;
- virtualization has either been implemented and verified when justified, or explicitly shown unnecessary/not yet justified by measurements;
- G-01/G-09/G-10/G-11 and all cross-cutting invariants are verified or explicitly blocked;
- Stage 7 persistent writes remain disabled;
- P1/P2 carry-over and known limitations are preserved;
- the report includes an explicit **OWNER ACCEPTANCE: PENDING** field.

Do not mark Stage 6 complete or accepted on Grok's own authority. Only the owner can close Stage 6.

## 9. Required GitHub deliverables and response format

Publish the final report to:

`2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_7_INTEGRATION_QA_ACCEPTANCE_REPORT.md`

The report must contain:
- baseline and final code branch/HEAD;
- all changed paths and rationale;
- exact commands/tests/CI and outcomes;
- requirement-to-evidence matrix and evidence ledger;
- Desktop and Android evidence separately;
- virtualization decision with before/after measurements if implemented;
- performance methodology and results;
- accessibility and lifecycle results;
- defects fixed, unresolved blockers and P1/P2 carry-over;
- G-01/G-09/G-10/G-11 and §36 traceability;
- Stage 7 boundary confirmation;
- explicit OWNER ACCEPTANCE: PENDING.

After meaningful completion:
1. publish the report to MyFajr/TZ;
2. read it back from GitHub and verify its contents;
3. update CURRENT_CONTEXT.md and CONTEXT_CHANGELOG.md with the verified branch/HEAD/CI, actual evidence statuses, report URL and report/documentation commit SHA;
4. read both context files back and verify the updates;
5. never claim a runtime/device/performance result that was not actually obtained.

**Grok's chat response must contain only:**
- the final report GitHub URL;
- the full MyFajr/TZ documentation commit SHA;
- the updated CURRENT_CONTEXT.md URL.

Do not paste report details or task text into chat. Do not claim completion until the GitHub readback is verified.
