# 2ESDS — OWNER-AUTHORIZED COMPREHENSIVE PRODUCT AUDIT & REMEDIATION

- **Task ID:** 2ESDS-OWNER-COMPREHENSIVE-AUDIT-02
- **Executor:** Grok (autonomous execution)
- **Repositories:** `MyFajr/2esds` (implementation), `MyFajr/TZ` (specifications, evidence and canonical context)
- **Priority:** P0 — establish actual product readiness and close verified gaps
- **Date authorized:** 2026-12-07
- **Status:** AUTHORIZED — execute recursively within the boundaries below
- **Canonical context:** [CURRENT_CONTEXT.md](CURRENT_CONTEXT.md)
- **Existing audit/backlog:** [AUTONOMOUS_REMAINDER_AUDIT_REPORT.md](AUTONOMOUS_REMAINDER_AUDIT_REPORT.md), [AUTONOMOUS_REMAINDER_BACKLOG.md](AUTONOMOUS_REMAINDER_BACKLOG.md), [OWNER_DECISION_AND_BACKLOG_REGISTER.md](OWNER_DECISION_AND_BACKLOG_REGISTER.md)

---

## 1. Owner instruction and authority

The owner delegates technical research, selection of implementation approaches, architecture decisions within the existing product scope, detailed audit, and authorized remediation to the executor. The owner accepts the currently documented product/design decisions and gives the following explicit decisions and permissions.

### 1.1 License decision — APPROVED: MIT

Use the **MIT License (SPDX: MIT)** for the 2ESDS project.

Reason: the project owner prioritizes broad reuse, modification, extension, forks, integrations and low-friction adoption. MIT is a short, permissive, widely recognized license. It allows commercial and private use, modification, distribution and sublicensing, subject to retaining copyright and license notices. It does not require downstream modifications to be published under MIT. This is the best fit for the stated flexibility goal.

Known trade-off: MIT does not contain the express patent grant found in Apache-2.0. Do not silently substitute Apache-2.0 or a copyleft license. If source inspection discovers a material patent/licensing issue, document it as a risk; do not change the selected license without a new owner decision.

Authorized implementation:
- Add the standard, unmodified MIT license text as root `LICENSE`.
- Use the verified project copyright holder from repository ownership/maintainer records; do not invent a person's legal name. If the repository does not establish a safe copyright-holder string, use the project owner/organization identifier `MyFajr` and record that choice.
- Set `package.json` `license` to `MIT`.
- Align README license statement and any project metadata that currently says `UNLICENSED`.
- Inventory bundled/copied third-party code and retain its original notices/licenses. MIT applies to the 2ESDS-owned project code only to the extent the project has the rights to license it. Do not relicense third-party code or Obsidian itself.
- Verify SPDX identifier and license-file detection.
- Do not publish a new release as part of this task.

### 1.2 Dependency security decision — APPROVED

The owner authorizes a dedicated remediation of the previously reported dev-dependency audit findings B6/C6, including changes to `package.json` and the lockfile on a dedicated working branch, if fresh evidence confirms the findings still exist.

Do not blindly merge Dependabot PRs or run `npm audit fix --force`. Re-read current PRs, advisories, package ranges, lockfile, Node/npm requirements and CI. Choose the smallest maintainable supported update set. Major-version updates are allowed only after changelog/API/engine compatibility review and targeted regression testing. Do not update unrelated dependencies just to make version numbers newer.

### 1.3 Product/design decisions — OWNER ACCEPTANCE

The owner confirms acceptance of the currently documented product/design decisions and delegates selection of unresolved technical options to the executor, prioritizing extensibility, maintainability, compatibility, safe data handling and mobile performance.

This acceptance:
- resolves owner-choice blockers for existing, already documented design proposals, including the ADR-002 decision recorded in the code repository; the executor must verify the exact ADR text and reconcile the canonical context to **ADR-002 ACCEPTED** if the repository's current ADR and its acceptance evidence support that status;
- authorizes the executor to apply the already approved Stage specifications in their intended order after verifying their dependencies and acceptance criteria;
- does **not** make unrun tests pass, turn NOT VERIFIED into VERIFIED, or turn NOT MEASURED into MEASURED;
- does not authorize inventing new product scope, changing fixed semantic contracts, or bypassing a technical acceptance gate.

Do not ask the owner to reconfirm decisions already delegated here. Ask only if a genuinely new legal ownership fact, irreversible product-scope expansion, or destructive/ambiguous data operation cannot be resolved from project sources.

### 1.4 Implementation authority

The owner authorizes:
- source, test, documentation and configuration changes required to close gaps found in this audit;
- dependency and lockfile remediation described in §1.2;
- the MIT license changes described in §1.1;
- new feature branches, commits and focused pull requests in `MyFajr/2esds`;
- test infrastructure or scripts only when the audit demonstrates a real need and the solution is proportionate.

The owner does **not** authorize:
- direct pushes to the code repository default branch;
- merging PRs into the default branch;
- publishing releases, tags or release assets;
- changing the user's vault, notes, Obsidian settings, plugin installation or `data.json`;
- changing approved semantic IDs, their definitions or groups;
- redefining Palette/Background boundaries or table styling constraints;
- adding the 32 decorative Callouts;
- using `:::` as 2ESDS syntax;
- changing the accepted product scope without documenting the reason and obtaining a separate decision.

All code changes must be on dedicated task branches and submitted as focused PRs. Do not merge them. If a PR is already open for the exact task, update that branch only after verifying its ancestry and ownership.

---

## 2. Mission

Perform a **deep, source-based, clause-by-clause audit** of the complete 2ESDS plugin and its engineering process, using the following quality domains. The user explicitly excludes the separate **Release / publishing** domain; do not audit or execute release publication, release assets, release notes, tags, community submission workflow or release automation in this task. The MIT license decision remains in scope as a separate legal/compliance requirement.

Do not assume that a feature exists because a stage report says it exists, a test name mentions it, a handler is registered, a build succeeds, or a checklist was written. Verify actual source implementation, call paths, UI wiring, runtime behavior where possible, tests and evidence.

For every requirement, record:
- exact requirement and source/spec reference;
- actual code location(s), data flow and UI entry point;
- test file and test name(s), or explicit absence;
- whether the test is meaningful and asserts observable behavior;
- exact command / environment / version / commit used;
- result and evidence link;
- status: **VERIFIED**, **PARTIAL**, **NOT VERIFIED**, **NOT IMPLEMENTED**, **NOT APPLICABLE**, **BLOCKED** or **NOT MEASURED**;
- risk/severity and user impact;
- remediation, owner and closure criterion.

Use the default branch HEAD as a read-only baseline. Never infer the current HEAD from old reports. Record exact SHA and date before inspection.

---

## 3. Mandatory audit domains (Release excluded)

### A. Architecture, modularity and extensibility

Inspect:
- module boundaries, responsibility cohesion and dependency direction;
- circular dependencies, hidden global state, service-locator patterns and excessive coupling;
- separation of pure domain logic from Obsidian API, DOM, UI and persistence;
- composition root and lifecycle ownership;
- duplication of business rules, schema definitions, IDs, constants and validators;
- public/internal contracts and compatibility boundaries;
- extension points for future features without premature abstractions;
- error model, typed results, cancellation and concurrency handling;
- source-map/debuggability and maintainability of generated code;
- whether module size and abstraction complexity are justified by actual change boundaries.

Preserve the Stage 1 architecture intent: thin entry point; pure core; feature-oriented modules; Obsidian platform adapters; infrastructure behind explicit contracts; UI separated from persistence. Do not reorganize code for aesthetics alone.

Deliver a dependency graph and a concise architecture risk register. Fix only concrete defects with a focused diff.

### B. Obsidian API correctness and compatibility

Inspect every Obsidian API usage and plugin integration:
- correct public API usage; no unnecessary reliance on internal/private APIs;
- minimum app version justified by APIs actually used;
- manifest fields consistent with real supported behavior;
- Reading View, Live Preview and editor behavior match the accepted contract;
- workspace/view registration, state restoration, command and settings integration;
- metadata cache and vault events, file operations and Markdown rendering;
- theme/style integration without hardcoded assumptions;
- platform checks use Obsidian abstractions where appropriate;
- no assumptions about fixed `.obsidian` path or desktop-only Node/Electron APIs;
- no unsafe casts or unguarded platform-specific behavior;
- behavior when APIs return null, stale cache data, closed views or renamed/deleted files.

Build an API inventory: API, call site, purpose, platform support, lifecycle owner, test coverage, risk.

### C. Lifecycle, resource ownership and cleanup

Trace the complete lifecycle:
- plugin load, partial initialization failure, unload, reload and repeated enable/disable;
- views, modals, components, DOM nodes, observers, event handlers, intervals/timeouts;
- workspace/vault listeners, editor extensions, decorations, CSS/style elements;
- workers, subscriptions, promises and external connections if any;
- cleanup after view close, navigation, file rename/delete, workspace change and plugin unload;
- idempotency and double-dispose behavior;
- orphaned event handlers, duplicate registrations, stale references and memory leaks;
- async tasks completing after their owner/view has been destroyed.

Create tests for lifecycle behavior where missing. Use Obsidian-managed registration/Component lifecycle APIs where appropriate. Every resource must have a clear owner and deterministic cleanup.

### D. Security, privacy and dependency supply chain

Inspect actual executable paths and dependencies for:
- unsafe DOM construction (`innerHTML`, `outerHTML`, `insertAdjacentHTML`) and untrusted input handling;
- path traversal, ZIP Slip, unsafe archive extraction, arbitrary file writes and file overwrite risks;
- prototype pollution, injection, unsafe deserialization, regex denial-of-service and resource exhaustion;
- external network calls, telemetry, remote assets, analytics, tracking, update/download behavior;
- secrets, tokens, credentials or sensitive vault content in logs, errors, test fixtures or source;
- permission boundaries and access outside the vault;
- dependency vulnerabilities, transitive dependency paths, package provenance, lockfile integrity and unnecessary packages;
- license compatibility and retained notices for third-party code;
- security of import/export, backup, restore, undo/redo and persistence boundaries;
- denial-of-service from large/untrusted input, malformed JSON/ZIP/CSS or deeply nested content.

Run current `npm audit` and, where available, GitHub dependency/security checks and OSV/SCA checks. Distinguish runtime dependencies from devDependencies, but do not dismiss dev-chain vulnerabilities: they affect contributor/CI build integrity. Record direct and transitive paths and severity. No telemetry or remote behavior may be added.

Remediate B6/C6 using the approved approach in §1.2. Re-run the audit on the resulting branch and prove that the finding is resolved, not merely moved to a different package.

### E. Data integrity, persistence, migration and recovery

Inspect all data read/write flows, including plugin settings, library data, palettes/backgrounds, imports/exports, history, undo/redo and object versions:
- schema versioning and migration chains;
- backward compatibility and forward/unknown-field handling;
- atomicity or safe write strategy;
- interrupted writes, partial failures, retries and duplicate operations;
- malformed/corrupt/missing data and recovery behavior;
- backup/restore correctness and retention boundaries;
- undo/redo semantic correctness, ordering, branching and stale snapshots;
- durable activity history versus transient diagnostics;
- object-version restore integrity;
- concurrent operations and race conditions;
- ID uniqueness, reference integrity and orphan cleanup;
- import/export round trips and preservation of unknown compatible fields;
- safe cancellation and rollback after partial completion;
- no mutation of user Markdown/frontmatter unless explicitly part of an approved user action.

Use synthetic isolated fixtures only. Do not access or modify the owner's real vault or `data.json`.

Build a failure-injection matrix: failure point, expected state, observed state, recovery result, test evidence.

### F. Performance, scalability and memory

Do not use subjective statements such as “fast” or “lightweight.” Measure:
- plugin startup and `onload` work;
- first render and subsequent render/update costs;
- large notes, many semantic spans, large palettes/backgrounds;
- library growth across categories/items (including the intended expansion beyond the initial batch size);
- search, filtering, sorting, selection and bulk actions;
- import/export of large and malformed archives;
- repeated apply/remove/switch operations;
- memory growth across open/close/reload cycles;
- DOM node counts, listener counts, CPU work and layout/reflow hotspots;
- caching effectiveness, invalidation and stale-cache risk;
- lazy loading, batching, virtualization only where measurements justify it;
- Android low-memory and lower-performance constraints.

Use reproducible fixture sizes (small/typical/large/stress), repeated runs, warm/cold distinction, median and p95 where meaningful. Record device/runtime details. If hardware is unavailable, mark NOT MEASURED and provide a reproducible procedure; do not fabricate measurements.

### G. User interface, interaction and accessibility

Inspect every primary screen, dialog, menu, settings view and action flow:
- information architecture and discoverability;
- empty/loading/error/success/partial-success states;
- progress, cancellation, retry and conflict resolution;
- destructive action confirmation and safe defaults;
- keyboard navigation, focus order, focus restoration and escape behavior;
- accessible names, roles, labels and screen-reader semantics;
- contrast, text scaling, zoom, touch target size and responsive layout;
- keyboard-only and touch-only operation;
- small screens, orientation and narrow panes;
- long names, localized text, truncation and overflow;
- consistent feedback for success, failure and unknown outcome;
- bulk selection boundaries and prevention of accidental mass operations;
- no misleading “success” when persistence/readback failed.

Check the accepted 2ESDS visual constraints. Do not redesign approved semantics or color contracts during this audit.

### H. Desktop, Android and platform compatibility

Verify support declared by `manifest.json` against actual source:
- Desktop supported baseline and current stable Obsidian;
- Android actual runtime, WebView differences and constrained resources;
- mobile-safe dependencies and absence of top-level Node/Electron imports;
- file adapter assumptions and path handling;
- platform-specific dialogs, pickers, drag/drop, clipboard and keyboard behavior;
- app suspend/resume, orientation changes and low-memory recovery;
- behavior under different vault locations/config directories;
- minimum supported Obsidian version and a newer version where practical.

Use real Obsidian runtime/E2E tooling where feasible. Desktop mobile emulation is supplementary, never a substitute for Android. Do not touch the owner's installed Obsidian or personal vault; use an isolated temporary test vault/device/emulator.

### I. Error handling, resilience and observability

Inspect:
- typed and actionable errors;
- error boundaries at UI/application/infrastructure edges;
- no swallowed exceptions or false-positive success;
- user-safe messages without leaking sensitive content;
- logging levels and redaction;
- network/storage failures and timeout behavior if applicable;
- cancellation, retry, idempotency and unknown outcome;
- partial completion and reconciliation;
- corrupted input and unsupported versions;
- recovery guidance and support diagnostics.

Add tests for negative paths, not only happy paths. Diagnostics must be opt-in or local and must not collect telemetry.

### J. Automated test quality and coverage

Audit existing tests for behavior, not just quantity:
- unit tests for pure rules and validators;
- integration tests for repositories, services, handlers and UI wiring;
- real Obsidian runtime tests for host APIs and editor/view integration where feasible;
- end-to-end flows for critical user journeys;
- regression tests for every confirmed defect;
- property/fuzz tests for parsers, schemas, import/export and untrusted input where proportionate;
- deterministic fixtures, isolated temporary vault and cleanup;
- race/concurrency tests for async persistence and repeated actions;
- negative tests for errors, cancellation, malformed input and rollback;
- test assertions that fail when the implementation is removed or replaced by a stub;
- coverage gaps around high-risk code, not only aggregate percentage;
- CI parity with local quality checks.

Report meaningful coverage by critical subsystem and identify tests that are brittle, redundant or vacuous. Do not inflate test counts to create a false sense of quality.

### K. Documentation and maintainability (not release documentation)

Inspect internal architecture docs, ADRs, code comments, testing instructions, data schemas, migration notes and contributor/developer guidance:
- documentation matches actual code and current branch;
- one canonical definition per contract;
- decisions have rationale, alternatives and consequences;
- no stale or contradictory instructions;
- reproducible local test and isolated runtime setup;
- clear module ownership and extension guidance;
- explicit platform constraints and failure semantics.

Do not audit release notes, release automation or publication process.

---

## 4. Required source documents and project-specific invariants

Before any change, read from GitHub the current versions of:
- `CURRENT_CONTEXT.md`;
- `OWNER_DECISION_AND_BACKLOG_REGISTER.md`;
- `AUTONOMOUS_REMAINDER_AUDIT_REPORT.md`;
- `AUTONOMOUS_REMAINDER_BACKLOG.md`;
- `STAGE_1_7_MASTER_AUDIT_2026-12-06.md`;
- all seven detailed Stage audits and evidence index;
- `STAGE_5_7_UX_UI_PRODUCT_SPEC.md`;
- ADR-002 and its test note;
- the relevant Stage 1–4 specifications and approved semantic-class/callout contracts;
- existing security/performance/runtime evidence ledgers;
- the current code repository README, architecture docs, manifest, package manifest/lockfile and workflows.

The latest GitHub file content and code HEAD supersede old chat summaries. Resolve contradictions explicitly; never silently choose whichever statement is convenient.

### Hard invariants — must remain unchanged

1. Exactly 30 approved semantic IDs and their definitions and five groups.
2. Palette and Background remain separate systems.
3. No Light/Dark variants and no coupling to Obsidian/OS/device theme.
4. No table cell, row or column background fills; text-role styling only.
5. Do not implement the 32 decorative Callouts.
6. Do not use `:::` as 2ESDS syntax.
7. Only the agreed 12 native Obsidian Callout types remain in the existing contract.
8. No mutation of user Markdown/YAML/frontmatter outside explicit approved user actions.
9. No access to personal vault, notes, actual `data.json`, installed plugin folder or Obsidian settings.
10. No new product feature or semantic contract without a documented decision.
11. Do not claim runtime QA or performance PASS without actual host/device evidence.
12. Release/publication work is excluded from this task.

---

## 5. Stage acceptance and execution order

The owner now accepts the currently documented product/design decisions and delegates technical choices. The executor must distinguish three different things:

- **Owner design acceptance:** a product decision or specification is accepted by the owner.
- **Technical implementation verification:** source and tests demonstrate the requirement is implemented.
- **Host/device verification:** the plugin actually behaves correctly in Obsidian Desktop/Android.

Never collapse these into one status.

Reconcile the apparent contradictions among the current canonical context, historical sections, Stage reports and backlog:
- whether Stages 1–7 are integrated on the current default HEAD;
- which stages have owner acceptance recorded;
- whether Stage 5 is accepted with conditions or still awaiting a formal record;
- whether Stage 6/7 technical acceptance criteria are met;
- whether ADR-002 is ACCEPTED and exactly which parser/editor work it unlocks;
- which Desktop/Android/runtime checks are deferred, NOT VERIFIED or NOT MEASURED.

Record the owner's current acceptance of existing documented design decisions. Preserve technical evidence gaps as open. Do not mark a stage technically complete solely because the owner accepts its design.

Execution order:
1. Baseline and document reconciliation.
2. Deep audit of the current integrated product and all domains in §3.
3. Close P0/P1 correctness, security, persistence and dependency defects on a dedicated branch.
4. Close high-impact UI, lifecycle, compatibility and test gaps.
5. Verify the acceptance criteria of each current stage against source and evidence.
6. Only after the preceding stage's technical DoD is met, proceed sequentially to the next already specified/owner-accepted stage. Do not skip stage gates or start multiple dependent stages in parallel.
7. If real hardware or owner-only interaction is required, complete all independent work first and leave a precise blocked checklist.

No Stage 8 or unrelated product expansion is authorized.

---

## 6. Dependency remediation procedure (B6/C6)

1. Re-query current open Dependabot PRs and exact default-branch dependency tree; the previously reported PR versions may have changed.
2. Capture baseline `npm audit --json`, `npm ls --all`, Node/npm versions, package.json and lockfile SHA.
3. Map each advisory to direct/transitive dependency, vulnerable range, severity, exploitability context, fixed version and SemVer impact.
4. Evaluate PRs individually; do not merge PRs merely because their CI is green.
5. Prefer supported non-breaking upgrades. For major upgrades, read official migration notes, update code/config as needed and run targeted tests.
6. Do not use `--force` without a written compatibility analysis and explicit evidence that safer paths are unavailable.
7. Update lockfile reproducibly using the repository's package manager and pinned runtime.
8. Run full quality gate, targeted regression suite, production build and fresh audit.
9. Confirm both full dependency tree and production dependency tree. Report dev-only findings separately, but target zero known exploitable vulnerabilities in the full development tree where supported fixes exist.
10. If an advisory has no fix, document mitigation, exposure and a dated recheck plan. Do not call it closed.
11. Commit changes on a dedicated branch and open a focused PR; do not merge.

---

## 7. MIT implementation and verification

1. Verify current repository ownership and existing contributor/copyright notices.
2. Check for third-party copied code/assets and their license compatibility before adding the project license.
3. Add standard MIT text to root `LICENSE`; do not paraphrase or alter license clauses.
4. Set `package.json` license to `MIT`; align README and applicable metadata.
5. Preserve third-party license notices and attribution obligations.
6. Validate that the file is detected as MIT by GitHub/SPDX tooling or an equivalent license checker.
7. Document that MIT permits broad modification/distribution but does not force downstream forks to publish their modifications; it does not grant Obsidian trademark rights.
8. Do not change any release or community-submission settings in this task.

---

## 8. Required deliverables in MyFajr/TZ

Create and publish:
1. `2ESDS/COMPREHENSIVE_PRODUCT_AUDIT_REPORT.md` — detailed audit with baseline SHAs, methodology, evidence, status by requirement, risks, confirmed gaps, fixes and test results.
2. `2ESDS/COMPREHENSIVE_PRODUCT_AUDIT_MATRIX.md` — requirement-by-requirement matrix for domains A–K, each mapped to code/tests/evidence/status/next step.
3. `2ESDS/COMPREHENSIVE_PRODUCT_REMEDIATION_BACKLOG.md` — prioritized actionable remaining work with owner, dependencies, risk, acceptance criteria and status.
4. Update `2ESDS/CURRENT_CONTEXT.md` — canonical short status only: decisions, current code HEAD/working branches/PRs, stage acceptance distinctions, top blockers, links to report/matrix/backlog, next single action.
5. Update `2ESDS/OWNER_DECISION_AND_BACKLOG_REGISTER.md` — close B1 and B6/C6 only after evidence; record owner-approved MIT and design decisions; preserve open host/device evidence gaps.
6. Append a dated entry to `2ESDS/CONTEXT_CHANGELOG.md` with exact commit and verification evidence.
7. Update the existing Stage findings/evidence index only where a new finding or closure is evidenced. Do not duplicate the whole report into several documents.

Use CURRENT_CONTEXT as the single concise source of current status. The report and matrix hold detail. The register tracks decisions and outstanding owner-only actions. The changelog records history. If a fact changes, update the canonical context and the one relevant detailed ledger; do not scatter duplicate summaries across unrelated documents.

After each document write:
- fetch the published file back from GitHub;
- verify exact expected content and blob SHA;
- record the commit SHA and file blob SHAs in the changelog;
- do not claim readback PASS until performed.

---

## 9. Recursive autonomous execution protocol — mandatory

The executor must work as a recursive agent, not as a one-shot report generator.

After **every** result, discovery, test run, audit finding, PR update or document publication:

1. Interpret the result.
2. Identify the next logically dependent action.
3. Check that the action is within the authority in §1 and preserves §4.
4. Execute it immediately if possible.
5. Verify the result.
6. Update the relevant working notes/evidence.
7. Repeat.

Do not stop after:
- reading the task;
- producing a plan;
- discovering a vulnerability;
- writing an audit report;
- creating a backlog;
- running one test suite;
- opening a PR;
- receiving a CI result;
- encountering a fixable failure.

If CI fails, inspect the failure, fix it on the authorized task branch, rerun the narrow test, then the full gate. If a test exposes a defect, trace it to source, fix it, add a regression test and rerun. If a fix changes an assumption, re-audit dependent areas. If a document is stale, update it and read it back.

Continue until one of these conditions is reached:
- all authorized work is verified complete;
- remaining tasks require the owner's physical device, credentials, legal identity/copyright fact, or a decision outside this authorization;
- a destructive or ambiguous action would risk user data or approved project contracts;
- a genuine external service/tool limitation blocks progress after reasonable alternatives are tried.

When blocked, do not simply stop. Complete all independent authorized tasks, document exact blocker and evidence, and provide the smallest actionable owner checklist.

Do not repeatedly ask for confirmation of decisions already given here. Do not wait for the user to send a new prompt between logically connected steps.

---

## 10. Verification and Definition of Done

This task is complete only when:

- [ ] Baseline HEAD and all relevant source documents were re-read from GitHub.
- [ ] All domains A–K were audited at source/test/evidence level; Release domain was excluded.
- [ ] Each matrix row has a grounded status, code references, test evidence or explicit gap.
- [ ] No test count or handler registration is used as a substitute for behavior verification.
- [ ] MIT decision implemented correctly with third-party notices preserved, or a concrete legal ownership blocker documented.
- [ ] B6/C6 freshly re-audited and remediated where fixes exist; full audit and quality gate rerun.
- [ ] Regression tests added for each confirmed code defect.
- [ ] Architecture, lifecycle, data integrity, security, performance, UI/accessibility, platform compatibility, resilience and test quality gaps are addressed or precisely classified.
- [ ] Desktop and Android checks are performed in isolated environments where available; otherwise remain NOT VERIFIED with exact owner steps.
- [ ] Performance is measured on real host/device where available; otherwise remains NOT MEASURED.
- [ ] Stage/design owner acceptance is separated from technical and host/device verification.
- [ ] No prohibited semantic or visual contract changed.
- [ ] All code changes are on task branches with focused PRs; no default-branch merge.
- [ ] No vault, user notes, Obsidian settings or actual `data.json` accessed/modified.
- [ ] Report, matrix, backlog, CURRENT_CONTEXT, register and changelog are published and read back.
- [ ] Exact code branch/commit/PR, CI run IDs, TZ commit SHA and file blob SHAs are reported.

A task can be **PARTIALLY COMPLETE / BLOCKED** if owner-only runtime/device checks remain. Never label the entire plugin fully verified while any critical domain remains NOT VERIFIED or NOT MEASURED.

---

## 11. Final response contract

The executor's final chat response must contain **only**:
- links to the published report;
- links to the audit matrix and remediation backlog;
- link to the updated CURRENT_CONTEXT;
- link to the relevant PR(s), if any;
- copyable URL(s) or a short link list.

Do not paste report details, long summaries, raw logs or task text into chat. Do not claim completion unless all applicable Definition of Done checks are evidenced. Include exact final commit SHA in the GitHub report and CURRENT_CONTEXT.

---

## 12. Research references used to define this task

Official Obsidian documentation:
- [Developer policies](https://docs.obsidian.md/community-directory/developer-policies) — privacy, no client-side telemetry, network/external-file disclosures, licensing and code transparency.
- [Submission requirements](https://docs.obsidian.md/community-directory/submission-requirements-for-plugins) — manifest and compatibility requirements.
- [Plugin guidelines](https://docs.obsidian.md/plugins/releasing/guidelines) — safe DOM construction and lifecycle cleanup.
- [Lifecycle management](https://docs.obsidian.md/plugins/guides/lifecycle-management) — listeners, intervals, components and cleanup.
- [Mobile development](https://docs.obsidian.md/Plugins/Getting%20started/Mobile-development) — Node/Electron restrictions and platform-specific behavior.
- [Plugin load time](https://docs.obsidian.md/plugins/guides/load-time) — startup and production-build performance.
- [Plugin security](https://obsidian.md/help/Extending%2BObsidian/Plugin%2Bsecurity) — broad plugin capabilities and independent security audit.
- [Plugin self-critique checklist](https://docs.obsidian.md/oo/plugin) — mobile, security, API and dependency review.
- [Obsidian CLI](https://obsidian.md/help/cli) — agent-oriented real-app debugging/testing support.

Security and licensing references:
- [npm dependency security audit](https://docs.npmjs.com/getting-started/running-a-security-audit/) — audit interpretation and SemVer warnings.
- [npm audit command](https://docs.npmjs.com/cli/audit.html) — fix behavior and the risks of `--force`.
- [MIT License](https://choosealicense.com/licenses/mit/) — permissions, conditions and limitations.
- [SPDX MIT identifier and text](https://spdx.org/licenses/MIT.html).

Use current official docs and actual repository evidence if these references change.

---

**Execution instruction:** Start now. Do not send the owner a plan and wait. Execute the full recursive task within the permissions above.


---

# ADDENDUM A — EXPANDED BUILD PACKAGE, UPGRADE AND ROLLBACK VERIFICATION
- **Added:** 2026-12-07
- **Status:** OWNER-APPROVED SCOPE CLARIFICATION
- **Purpose:** Close the explicitly identified audit gaps without authorizing release publication.
- **Precedence:** This addendum expands §§3, 8 and 10. It does not override the Release/publishing exclusion or any hard invariant in §4.

The owner confirmed that this task must be executed in detail and thoroughly. The following three areas are mandatory audit work, not optional suggestions.

## A1. Production build and installable ZIP — engineering verification only

Audit the actual production build pipeline and the installable plugin archive as an artifact that can be installed into an isolated test vault. This is **not** release publication.

### A1.1 Build provenance and reproducibility
- Record exact source repository, branch, commit SHA, working-tree state and timestamp.
- Record Node.js and package-manager versions, lockfile type/hash and install command.
- Start from a clean checkout/worktree and use the repository's documented deterministic install procedure (normally `npm ci` when a valid npm lockfile is authoritative).
- Inspect all build scripts and their dependency chain; identify development-only and production-only steps.
- Run the documented typecheck, lint, formatting check, unit/integration tests and production build. Do not silently omit a failing or unavailable script.
- Verify the production build is generated from the audited commit, not a stale local `main.js` or artifact from another branch.
- Record build exit codes, logs, output paths, file sizes and SHA-256 hashes for generated artifacts.
- Repeat the build when practical and compare outputs. If byte-for-byte reproducibility is not expected, explain the nondeterministic inputs and verify semantic equivalence.
- Inspect source maps, debug output, development flags, test fixtures and accidental source inclusion; do not remove useful debugging support without evidence or change approved build behavior unnecessarily.

### A1.2 Manifest, package and version consistency
Compare the actual `manifest.json`, `package.json`, lockfile metadata, build configuration and generated bundle:
- plugin ID/name, version, minimum Obsidian version, desktop/mobile declarations and other manifest fields;
- package version and any version injection/update script;
- declared runtime entry points and actual emitted filenames;
- minimum app version against APIs actually used;
- dependency declarations against modules included in the production bundle;
- no stale manifest copied from another branch or generated before the final version change;
- no contradictory version strings in docs/config that are intended to describe the current implementation.

For each mismatch, state which file is authoritative and why. Do not invent a new versioning policy or bump a release version merely to make values match. Version changes are allowed only when required by an approved implementation/compatibility fix and must remain on the task branch.

### A1.3 ZIP content and archive safety
Inspect the exact ZIP that the plugin build/package process would provide for installation. Produce an explicit inventory with path, size, hash and classification for every entry.

Verify:
- required runtime files are present (including the actual manifest and entry bundle, plus styles/assets only where referenced by the plugin);
- no required file is omitted by ignore rules or packaging scripts;
- no duplicate, stale or conflicting manifest/bundle files;
- no nested unexpected directory level that would break installation;
- no development-only dependencies, source repositories, local caches, test output, coverage, temporary files, editor metadata or unrelated documentation unless intentionally required;
- no secrets, tokens, private URLs, user data, vault files, real `data.json`, settings, logs or machine-specific paths;
- no unexpected executable/binary payloads or unreviewed third-party code;
- archive paths are normalized and safe; reject absolute paths, parent traversal (`..`), symlink surprises and duplicate normalized paths;
- extraction/install logic cannot overwrite files outside its intended isolated plugin destination;
- ZIP opens and passes integrity checks, and its contents match the audited build outputs;
- file names and casing work on case-sensitive and case-insensitive filesystems where applicable.

Test the archive by installing it only into a disposable isolated test vault/profile. Verify Obsidian can load it, the plugin ID is recognized, startup succeeds, core UI appears, and unload/reload works. A successful ZIP creation alone is not an install test.

### A1.4 Required evidence
Publish:
1. build pipeline map and exact commands;
2. manifest/package/version consistency table;
3. ZIP file inventory and hash manifest;
4. packaging allowlist/denylist and any discovered risk;
5. isolated install smoke-test evidence;
6. exact commit, CI run and artifact identity.

If no suitable isolated Obsidian runtime is available, mark install behavior `NOT VERIFIED`; do not infer it from compilation.

## A2. Upgrade compatibility and settings/data preservation

Audit real upgrade paths across supported historical plugin versions and persisted schema versions. Treat an upgrade as a user-data safety operation.

### A2.1 Supported upgrade matrix
First discover from repository history, manifests, migrations, schemas and documented support what versions are genuinely supported. Do not invent a support range.

Create a matrix for:
- each persisted schema version with a migration path;
- each materially different released/plugin version that changed settings, library formats, palette/background records, history or other persistent data;
- upgrade from the oldest explicitly supported version to current;
- sequential upgrade through intermediate versions where migrations require it;
- upgrade from an already-current installation;
- unknown future schema/version;
- missing, malformed, truncated or partially written old data.

For each path, record source fixture, expected result, actual result, data-loss risk and evidence.

### A2.2 Preservation invariants
Using synthetic fixtures only, prove that upgrade preserves:
- user settings and supported unknown/extension fields;
- library categories and item identity/order where contractually meaningful;
- palettes and backgrounds as separate data types;
- semantic IDs and their exact approved definitions/groups;
- references, stable IDs, metadata and user-created content;
- history/undo/version records where the existing contract promises persistence;
- settings defaults only for genuinely absent fields, not by overwriting valid existing values.

Do not rewrite user Markdown, YAML/frontmatter, notes or unrelated vault files. Do not access the owner's actual vault or actual `data.json`.

### A2.3 Migration correctness and failure handling
Test:
- migration idempotency (re-running does not duplicate or corrupt data);
- atomicity or the documented safe-write guarantee;
- interrupted migration at each meaningful write boundary;
- process termination, storage-full/write failure, malformed input and permission failure;
- retry after failure and recovery from backup/staging data;
- concurrent or repeated startup/migration attempts;
- unknown fields and unknown newer schema versions;
- validation before commit and readback after commit;
- no false success notification when persistence or verification fails.

A failed migration must leave either the original data intact or a recoverable, clearly identified state. Never silently reset or discard user data to make startup succeed.

### A2.4 Upgrade test procedure
- Create isolated disposable vault/profile fixtures from synthetic old-version data.
- Preserve immutable pre-upgrade snapshots and hashes.
- Install the target build/ZIP into the isolated environment using a documented upgrade procedure.
- Start Obsidian, allow migration, close/reopen, then read back persisted state.
- Compare normalized before/after structures and hashes, accounting only for explicitly expected schema transformations.
- Repeat the same upgrade to test idempotency.
- Include negative and interrupted-upgrade tests using controlled fault injection where possible.
- Record Obsidian version, OS, platform, plugin version, schema version and exact artifact SHA.

## A3. Rollback and downgrade safety

Rollback is a separate scenario from a successful forward migration. Do not assume replacing the plugin binary with an older build is safe after the newer build has modified persistent data.

### A3.1 Rollback contract discovery
Inspect and document:
- what the current plugin actually persists and where;
- whether plugin settings are stored by Obsidian separately from plugin-managed library/history files;
- whether a migration is reversible, forward-compatible or destructive;
- whether the plugin has backup, snapshot, export or restore capabilities already implemented;
- which data formats an older plugin version can safely read;
- which operations after upgrade make downgrade unsafe;
- what the user-facing recovery path currently promises.

Do not claim rollback support if only the plugin binary can be replaced.

### A3.2 Required rollback scenarios
Test with synthetic data:
1. Install old version, upgrade to current, then roll back before any user edits.
2. Upgrade, make representative supported edits, then attempt rollback.
3. Upgrade where schema migration is reversible.
4. Upgrade where schema migration is not safely reversible.
5. Interrupt upgrade and recover to the last known-good state.
6. Restore a pre-upgrade snapshot/backup into an isolated environment.
7. Attempt downgrade with unknown/newer schema and verify the older build refuses safely or provides a documented recovery path rather than overwriting data.
8. Re-upgrade after rollback and verify data integrity.

For each scenario define expected behavior before running it. Compare settings, library records, palette/background records, stable IDs, history and references.

### A3.3 Safety requirements
- Never automatically downgrade or destructively rewrite a newer schema merely because an older plugin binary is installed.
- Never delete the only known-good backup until a verified replacement exists and retention policy permits it.
- Do not silently reset settings or library data on parse/migration failure.
- If safe in-place rollback is impossible, document a safe recovery procedure based on a verified pre-upgrade backup/export and clearly state what changes made after upgrade would be lost.
- Any new backup/restore behavior must be narrowly scoped, tested, and must not expand into an unapproved product feature.
- No changes to the owner's real vault, notes, installed plugin or `data.json`.

### A3.4 Required evidence
Publish:
- upgrade and rollback compatibility matrix;
- data preservation assertions and before/after comparison results;
- fault-injection outcomes;
- exact backup/restore procedure and limitations;
- known unsafe downgrade paths and protective behavior;
- regression tests and their commands/results.

## A4. Acceptance criteria added to Definition of Done

Add the following to §10:
- [ ] Production build is traced to an exact clean source commit and its commands/environment are recorded.
- [ ] Manifest, package version, build output and runtime entry-point consistency is verified.
- [ ] Installable ZIP has a complete path/size/hash inventory and passes archive-safety checks.
- [ ] ZIP is installed and smoke-tested in an isolated disposable Obsidian vault/profile, or explicitly remains NOT VERIFIED with a precise blocker.
- [ ] Upgrade compatibility matrix covers every supported persisted schema and materially different supported prior plugin version.
- [ ] Synthetic old-version fixtures prove preservation of settings, library data, palette/background separation, stable IDs and supported history.
- [ ] Migration idempotency, interruption, retry, malformed input and storage/write failures are tested.
- [ ] Rollback/downgrade scenarios are tested; unsafe downgrade is prevented or explicitly documented with a safe recovery procedure.
- [ ] Backup/restore claims are supported by actual source and round-trip/failure tests, not inferred from export or file copying.
- [ ] All upgrade/rollback tests use isolated synthetic data; no real user vault, notes, installed plugin or actual `data.json` is accessed.
- [ ] No release is published, no tag/release asset is created and no release workflow is modified.

## A5. Scope boundary clarification

The following distinction is mandatory:
- **Included:** compile/build verification, manifest and version consistency, ZIP packaging correctness and safety, isolated installation smoke tests, upgrade compatibility, migration, settings/data preservation, rollback and recovery engineering.
- **Excluded:** publishing a release, creating release tags/assets, release notes, marketplace/community submission, release announcements and release automation.

The task's existing Release/publishing exclusion remains in force. The three areas above are engineering quality and data-safety checks, not authorization to publish or distribute a release.



---

# ADDENDUM B — OWNER CHECKLIST RECONCILIATION AND MODERN ENGINEERING VERIFICATION

- **Added:** 2026-12-07
- **Status:** OWNER-AUTHORIZED SCOPE CLARIFICATION
- **Purpose:** Map the owner's explicit checklist to the existing A–K audit, identify gaps that must not be assumed complete, and delegate reasonable technical choices to the executor.
- **Precedence:** This addendum supplements the main task and Addendum A. It does not relax any safety invariant, stage gate, or exclusion.

## B1. Owner's checklist — mandatory evidence mapping

The following domains must each have explicit rows in the audit matrix. A broad statement such as "security reviewed" or "tests pass" is insufficient.

| Owner domain | Required evidence | Existing task mapping | Completion rule |
|---|---|---|---|
| Security | DOM injection sinks and tainted data flow; external requests/hosts; filesystem/vault access; secrets/logging; dependency and transitive supply-chain risks; unsafe deserialization; ZIP/path traversal; resource exhaustion | D, I, J, A, B | Source-level trace + meaningful negative tests + dependency evidence. Any unverified runtime behavior remains NOT VERIFIED |
| Data integrity | Corrupt/missing/truncated data; schema migration; unknown fields; atomicity; backup/restore; interrupted writes; undo/redo; object versions; import/export round trips; preservation of user data | E, Addendum A2/A3 | Synthetic before/after snapshots and hashes, failure injection, recovery verification, migration matrix |
| Performance | Startup, memory, CPU, DOM growth, large notes, long lists, large libraries, bulk actions, ZIP import/export, repeated open/close | F, H, Addendum A1 | Reproducible measurements with environment, fixtures, repetitions, median/p95 where meaningful. Otherwise NOT MEASURED |
| Interface | Small screens, narrow panes, touch-only, keyboard-only, focus, screen reader, contrast, scaling, long labels, orientation, empty/error/progress/cancel states | G, H | Automated checks plus real host/device tests where needed. Emulation is not Android acceptance |
| Build/package | Clean production build; manifest; versions; output files; ZIP inventory/hash; safe paths; no secrets/test files; isolated install/unload/reload | Addendum A1 | Exact source commit and artifact hashes; actual install smoke test or NOT VERIFIED |
| Upgrade/rollback | Old-to-current schema/version matrix; settings and library preservation; idempotency; interrupted migration; backup restore; downgrade safety; re-upgrade | E, Addendum A2/A3 | Synthetic historical fixtures, failure injection, before/after comparisons, explicit unsafe downgrade behavior |
| Error handling | Network failure if network exists; missing/unavailable resources; malformed files; permission/storage failures; cancellation; partial completion; retry; rollback; unknown outcomes | I, D, E, J | Negative-path tests and truthful UI outcome; no false success |
| License/documentation | Project license correctness; third-party notices; internal architecture/ADR/testing/setup docs match implementation; user-facing disclosure of network/external access if any | K, D, §1.1 | Readback of source and docs. License choice is MIT as approved; third-party code is not relicensed |
| Release-related engineering | Production artifact and ZIP correctness, manifest/version consistency, installability | Addendum A1 | INCLUDED as engineering verification |
| Release/publishing | New release, tags, assets publication, release notes, marketplace submission, announcements or release automation | Explicit exclusion in §2 | DO NOT perform |

## B2. Additional checks that are easy for AI agents to overlook

These checks are mandatory where applicable; they are not permission to invent features or add unnecessary dependencies.

### B2.1 Trust boundaries and threat model
- Identify all untrusted inputs: imported JSON/ZIP, filenames, palette/background definitions, Markdown-derived text, settings, external plugin data and persisted records.
- Draw a compact data-flow/trust-boundary map from input to parser/validator, domain model, persistence, DOM/CSS and export.
- Identify which inputs can cause DOM creation, CSS application, path selection, file writes or bulk operations.
- Verify validation happens at the boundary and that internal code does not repeatedly trust unchecked objects.
- Use allowlists and bounded resource limits for archive entries, nesting, text lengths, collection sizes and expensive operations.
- Document realistic attacker capabilities and impact. Do not claim a threat is exploitable without a source path or reproducible test.

### B2.2 Dependency and build supply chain
- Review direct and transitive dependencies, install scripts, postinstall behavior, package provenance where available, lockfile consistency and dependency update policy.
- Check whether a production bundle accidentally includes development/test code or unexpected runtime dependencies.
- Generate an SBOM (CycloneDX or SPDX) only if it can be produced reliably from the actual lockfile/build and maintained without adding unnecessary runtime dependencies. Prefer a CI artifact or documentation evidence over committing generated noise.
- Consider OSV/npm audit and GitHub dependency alerts. Record database/tool date and distinguish known vulnerabilities from unsupported speculative findings.
- Do not automatically upgrade everything. Choose the smallest supported patch/minor set; major upgrades require compatibility review and regression tests.

### B2.3 Data safety and operation semantics
- For every destructive or bulk operation, verify confirmation, scope preview, cancellation, idempotency and partial-failure behavior.
- Verify the user can distinguish "saved", "queued", "cancelled", "partially completed" and "unknown outcome".
- Ensure retries cannot duplicate records or corrupt ordering/references.
- Verify backup validity by restoring it in a disposable environment; merely creating a backup file is not proof.
- Check retention/cleanup cannot delete the only valid recovery point.
- Verify stale UI state and concurrent operations cannot overwrite newer persisted data.

### B2.4 Accessibility and usability
- Check keyboard focus visibility and restoration after dialogs close or actions finish.
- Check screen-reader names and state announcements for progress, errors, selection counts and destructive confirmation.
- Ensure meaning is not conveyed by color alone.
- Check reduced motion and text scaling; avoid mandatory animation.
- Check touch targets and gestures on actual mobile hardware where available.
- Test long localized strings and large accessibility font settings.
- Do not treat an automated accessibility scanner as proof of screen-reader usability.

### B2.5 Compatibility and upgrade resilience
- Maintain an explicit compatibility table: Obsidian minAppVersion, tested stable version, Desktop OS, Android version/WebView, Node/npm used for development, persisted schema versions.
- Distinguish declared compatibility from tested compatibility.
- Verify unsupported/newer API paths fail safely or use documented fallbacks.
- Verify plugin reload, app restart, workspace restoration, vault rename/relocation and missing optional resources.
- Test the oldest actually supported persisted schema and current schema; do not invent support for undocumented historical versions.

### B2.6 Observability and supportability without telemetry
- Provide useful local error context and safe diagnostic export only if already in scope and privacy-preserving.
- Redact note content, file contents, credentials, paths that reveal private information and imported payloads from logs.
- Do not add analytics, telemetry, remote logging, tracking pixels or background network calls.
- Ensure diagnostics never imply success when durable persistence/readback failed.

## B3. Modern, flexible and maintainable technical decision policy

The owner explicitly delegates technical choices to the executor and accepts a modern, flexible, easily changeable solution when a real ambiguity exists. Apply this policy:

1. Prefer the smallest design that solves a demonstrated requirement and can evolve without breaking persisted data or public contracts.
2. Prefer explicit typed contracts, schema validation at boundaries, feature-oriented modules, dependency inversion at real integration boundaries, and a single source of truth for IDs/schemas.
3. Prefer additive, versioned schema evolution with explicit migrations and preservation of supported unknown fields. Never silently reset or discard user data.
4. Prefer capability detection and narrow adapters over scattered platform checks or assumptions about Desktop-only APIs.
5. Prefer deterministic lifecycle ownership and Obsidian-managed cleanup APIs where applicable.
6. Prefer allowlists, safe DOM APIs, bounded input processing and fail-closed behavior for untrusted or ambiguous data.
7. Prefer measurable performance improvements and lazy work only where evidence justifies them; avoid premature abstractions, unnecessary frameworks and runtime dependencies.
8. Prefer stable, boring, well-supported dependencies over fashionable or abandoned packages. Review maintenance activity, license, security history, platform compatibility and bundle impact.
9. Prefer focused changes with regression tests and small PRs over broad refactors.
10. Record non-obvious decisions in an ADR with context, options considered, chosen option, trade-offs and migration/rollback implications.
11. Do not modify accepted semantic IDs, group definitions, Palette/Background separation, table-background prohibition, Callout exclusions, inline syntax or stage sequencing to make implementation easier.
12. If two safe approaches meet requirements, choose the one with lower long-term coupling, clearer migration path and better Android behavior. Do not ask the owner to choose between routine engineering alternatives already delegated here.
13. If a choice changes product behavior, data-loss risk, legal ownership, external network behavior, or a hard project invariant, do not treat it as a routine technical choice; document the risk and stop that specific action while continuing independent work.

## B4. Standards and references

Use current official documentation at execution time; do not freeze the project to a tool version simply because it appears in this addendum.

- Obsidian Developer Policies: https://docs.obsidian.md/community-directory/developer-policies
- Obsidian Plugin Guidelines (safe DOM and cleanup): https://docs.obsidian.md/plugins/releasing/guidelines
- Obsidian Lifecycle Management: https://docs.obsidian.md/plugins/guides/lifecycle-management
- Obsidian Mobile Development: https://docs.obsidian.md/Plugins/Getting%20started/Mobile-development
- Obsidian Plugin Load Time: https://docs.obsidian.md/plugins/guides/load-time
- Obsidian Plugin Security: https://obsidian.md/help/Extending%2BObsidian/Plugin%2Bsecurity
- Obsidian Plugin Self-Critique Checklist: https://docs.obsidian.md/oo/plugin
- OWASP Top 10:2025: https://top10.owasp.org/2025/
- OWASP Application Security Verification Standard (ASVS): https://owasp.org/www-project-application-security-verification-standard/
- OWASP Software Assurance Maturity Model (SAMM): https://owaspsamm.org/
- npm audit documentation: https://docs.npmjs.com/cli/audit
- OSV vulnerability database: https://osv.dev/
- CycloneDX specification: https://cyclonedx.org/specification/overview/

Use OWASP Top 10:2025 as an awareness map, not as a claim of complete security verification. For security-sensitive code paths, select proportionate verifiable controls from ASVS and relevant OWASP cheat sheets. Do not claim "OWASP compliant" without a defined scope, version, level and evidence.

## B5. Required audit-matrix fields and final verdict

For every row in the owner's checklist and B2:
- unique finding/check ID;
- requirement and source reference;
- affected feature/data flow;
- threat or failure scenario;
- source files and functions;
- test names and assertion quality;
- exact commit and environment;
- evidence link;
- status using the main task's allowed vocabulary;
- severity and user impact;
- remediation or reason for deferral;
- dependency and owner;
- exact closure criterion.

Final verdict must be split into:
- **Implemented:** code exists and is connected to the user flow;
- **Automated verification:** meaningful tests/CI passed at an exact SHA;
- **Host/device verification:** actual Obsidian Desktop/Android evidence;
- **Data safety verification:** synthetic migration/backup/restore/failure tests;
- **Performance verification:** measured results on named hardware/runtime;
- **Documentation/compliance:** current, accurate and read back.

Never collapse these into one green "PASS". A feature can be implemented while host behavior remains NOT VERIFIED. A migration test can pass while rollback remains PARTIAL. A ZIP can be generated while installability remains NOT VERIFIED.

## B6. Execution instruction

The owner has explicitly authorized the executor to make routine technical decisions and proceed without asking for confirmation. Reconcile this checklist with the existing A–K matrix; do not duplicate already adequate requirements. Add rows only where the existing matrix lacks traceable evidence or a clear closure criterion. Then continue the recursive execution protocol in §9, fix every in-scope reproducible defect, and publish updated evidence. Do not stop after adding this addendum.

---

# ADDENDUM C — POST-MERGE EXECUTION AUTHORIZATION AND REMAINDER CLOSURE

**Owner instruction date:** 2026-12-07
**Purpose:** continue the comprehensive audit after the owner-authorized merge of the existing remediation stack. This addendum is normative for the remaining work and supersedes stale statements in earlier sections that PRs #17–#21 were awaiting owner merge.

## C1. One-time merge authorization — completed

The owner explicitly authorized merging all necessary existing PRs in the current remediation stack. This authorization applied to PRs #17–#21 only. All five were checked against current GitHub state, had successful PR-head Quality gate runs, were mergeable/clean immediately before merge, and were merged using squash in this order:

| PR | Scope | Merge commit |
|---|---|---|
| #18 | dependency remediation | 304ab00deb6f94d4ecc4e20e521dfba70648ed12 |
| #17 | MIT license | 012e51b9148c92a3dc4e9bd33dfba64d616925ea |
| #19 | popout-window safety | 354faa33fa7a348ae7f43fa8dbcc54c18da180a4 |
| #20 | test hardening | c4df61c99eab6c6ab4d25fd33231647ca23e55da |
| #21 | setup documentation | 052f647921a037ca94ae0654562bd43726296f8a |

GitHub readback confirmed all five PRs CLOSED with merged=true. Current default branch: foundation/phase-1-project-foundation; HEAD 052f647921a037ca94ae0654562bd43726296f8a. Post-merge CI run 47750591800 for that exact HEAD completed SUCCESS. GitHub repository metadata reports SPDX MIT; default-branch package.json reports license MIT; manifest.json and versions.json report version 0.1.0, minimum Obsidian 1.5.0, and isDesktopOnly false.

**Important:** this was a one-time authorization for PRs #17–#21. It does not authorize merging any future PR. Future implementation fixes must use dedicated branches and focused PRs; leave them open for owner review unless the owner explicitly authorizes another merge.

## C2. Immediate post-merge verification — mandatory

Do not treat PR-head CI as a substitute for validating the merged default branch. Against the exact current HEAD, independently perform and publish:

1. Fresh checkout/fetch and clean dependency installation using the documented supported Node/npm combination.
2. Full quality gate: formatting, typecheck, lint, all tests, production build and package validation.
3. Fresh npm audit for the full dependency tree and production-only tree; inspect any new Dependabot/advisory signal. Do not blindly upgrade dependencies.
4. Verify the MIT license file, package metadata, README notice and GitHub license detection; preserve third-party notices.
5. Read back the final commit, relevant source files, generated outputs and CI evidence. If any check fails, diagnose and repair on a focused branch, add regression coverage, rerun the full gate, and publish a PR.

## C3. Remaining engineering verification — close every feasible item

### C3.1 Production build, manifest and installable ZIP (Addendum A1)
- Trace the production bundle to the exact clean source commit.
- Verify manifest/package/lockfile/build version consistency, required files, entry point and mobile declaration.
- Produce an installable ZIP as an engineering test artifact only; record complete path/size/hash inventory.
- Check for duplicate/stale manifests, stale bundles, unsafe paths, secrets, test fixtures, data.json, backups and unrelated files.
- Install, load, unload, reload and remove the exact artifact in an isolated temporary Obsidian vault if a real host is available.
- A successful build or package validator alone does not prove ZIP installability. If no host is available, mark installation NOT VERIFIED and provide exact owner steps.

### C3.2 Upgrade and migration compatibility (Addendum A2)
- Derive supported historical plugin and persisted-schema versions from repository history, manifests, migrations and documentation; do not invent a support range.
- Build a compatibility matrix for every supported persisted schema and materially different supported prior plugin version.
- Use synthetic fixtures only. Compare immutable before/after snapshots and hashes for settings, library items/categories, palette/background data, history, versions and supported unknown fields.
- Test sequential migration, current-version restart, idempotency, malformed/truncated data, interrupted migration, retry, repeated startup and controlled storage/write failures.
- Verify a failed migration leaves original data intact or a clearly recoverable state. Never silently reset or discard data.
- Add focused regression tests for any gap and rerun the full gate.

### C3.3 Rollback, downgrade and recovery (Addendum A3)
- Establish from actual code/schema history whether each migration is reversible, forward-compatible or destructive.
- Test synthetic scenarios: upgrade then immediate rollback; upgrade plus representative edits then downgrade; interrupted upgrade; backup restore; re-upgrade after rollback; older build encountering a newer/unknown schema.
- Verify that unsafe downgrade is refused safely or accompanied by a truthful recovery path. Do not claim rollback support merely because an older plugin binary can be copied back.
- Verify backup restore by actually restoring into a disposable environment. Do not delete the only known-good recovery point.
- Document data-loss boundaries and exact recovery procedure where in-place rollback is not safe.

### C3.4 Desktop runtime QA (R3)
Run the full isolated-vault checklist: install/load, settings, view lifecycle, Reading View and Live Preview apply/remove, repeated open/close, import/export round trip, undo/redo, object versions, popout windows, error handling, unload and reload. Record Obsidian version, OS, plugin commit/artifact hash, steps, expected/observed results and evidence.

### C3.5 Android runtime QA (R4)
Use a real Android device or a genuine Android emulator running Obsidian; desktop emulation is not Android acceptance. Test manual installation, load, touch-only flows, narrow screens, orientation, suspend/resume, low-memory recovery, large libraries/notes, import/export, unload/reload and errors. Record Android/WebView/Obsidian versions and artifact hash. Never access the owner's personal vault or installed plugin.

### C3.6 Accessibility (R5)
Combine automated checks with manual host tests: keyboard-only navigation, focus order and restoration, screen reader labels/announcements, touch target size, contrast, text scaling, narrow panes, long/localized labels, empty/loading/error/progress/cancel states. Automated scans alone do not prove screen-reader usability.

### C3.7 Performance and failure injection (R6)
Use reproducible small/typical/large/stress synthetic fixtures. Measure cold/warm startup, first render, update latency, large note rendering, search/filter, bulk operations, import/export, CPU/memory and repeated open/close/reload cycles. Report environment, repetitions, median/p95 where meaningful. Exercise interrupted writes, cancellation, retry, partial completion and recovery. Separate Node/unit microbenchmarks from real Obsidian Desktop/Android measurements; never substitute one for the other.

## C4. Recursive execution rule — continue without waiting

After every completed check, failure, fix, CI result, PR, readback or newly discovered gap:
1. Reconcile the result with the audit matrix and backlog.
2. Identify all newly unblocked, logically dependent actions.
3. Execute every independent authorized action immediately.
4. For a reproducible defect, identify root cause, implement the smallest maintainable fix on a dedicated branch, add regression tests, run targeted and full quality gates, open/update a focused PR, and read it back.
5. Re-audit affected dependencies and adjacent failure paths after each fix.
6. Publish one consolidated GitHub report per meaningful execution wave, with evidence links and exact SHAs; update backlog, matrix, register, CURRENT_CONTEXT and changelog.
7. Read back every published document and verify its content/commit SHA.
8. Repeat until all in-scope work is verified or only genuine host/device/credential/owner-only blockers remain.

Do not stop after a plan, one successful CI, one report, opening a PR or discovering a blocker. A blocker in one environment must not stop independent source, test, packaging, migration-fixture, documentation or static-analysis work.

## C5. Authority boundaries
- Existing comprehensive audit and scoped remediation authority remains active for code fixes on dedicated branches and focused PRs.
- The one-time merge permission above applies only to PRs #17–#21. Do not merge future PRs without another explicit owner instruction.
- No direct push to the default branch.
- No release/tag/asset publication, marketplace submission or release automation; Release remains excluded.
- Do not begin Stage 5–7 implementation or unrelated future-stage work. Respect current stage gates.
- Do not change approved semantic IDs/definitions/groups, Palette/Background separation, fixed appearance rules, table-background prohibition or Callout contract.
- No production parser/CM6 implementation; no ::: syntax; no 32 decorative Callouts.
- Never access or modify the owner's personal vault, notes, installed plugin, actual data.json or Obsidian settings.
- Do not invent host/device results. If an environment is unavailable after reasonable alternatives, mark the item NOT VERIFIED/NOT MEASURED, publish exact evidence gap and concise owner procedure, then continue every other possible task.

## C6. GitHub-only reporting contract

All detailed reports, test evidence, matrices, remediation notes and context updates must be committed to MyFajr/TZ and read back. In the chat, return only GitHub links to the updated task/report/context (no long explanation or pasted report text). Provide a copyable link for each relevant deliverable. Never claim a task or check is complete without matching GitHub evidence.

**Start from merged HEAD 052f647921a037ca94ae0654562bd43726296f8a and continue now. Do not wait for another owner message between authorized steps.**

# ADDENDUM D — FOLLOW-UP REPOSITORY AUDIT AND EVIDENCE RECONCILIATION

The owner has requested a detailed follow-up after the post-merge validation report. Execute [TZ_2ESDS_FOLLOWUP_OPEN_PR_AND_EVIDENCE_RECONCILIATION_04.md](TZ_2ESDS_FOLLOWUP_OPEN_PR_AND_EVIDENCE_RECONCILIATION_04.md) immediately. Its open Dependabot PR inventory, CI failures, stale-report corrections and recursive execution rules are mandatory additions to this task. The previous statement that only R3–R6 remain is superseded until R13 and R14 are closed. Do not merge any future PR without a new explicit owner instruction.
