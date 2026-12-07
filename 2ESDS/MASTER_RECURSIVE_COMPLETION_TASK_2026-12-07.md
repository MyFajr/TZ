# 2ESDS — MASTER RECURSIVE COMPLETION TASK
**Task ID:** 2ESDS-MASTER-COMPLETION-2026-12-07  
**Date:** 2026-12-07  
**Status:** OWNER-AUTHORIZED — EXECUTE WITHOUT PER-PACKAGE CONFIRMATION  
**Target repositories:** `MyFajr/2esds` (product code), `MyFajr/TZ` (specifications, evidence and reports)  
**Target deliverable:** verified, installable Obsidian plugin package, with all CI-verifiable product gaps in the accepted scope closed  
**Execution agent:** Grok or another capable coding agent  
**Owner communication preference:** short status; links only for task/report artifacts; do not paste long task/report bodies into chat.

---

## 0. Executive instruction — do the work, do not merely plan it

The owner delegates technical decisions, sequencing, integration strategy, code changes, branch/PR work, merges, tests, CI repair, packaging and documentation to the execution agent. The agent must use engineering judgement and continue autonomously.

This is an execution task, not a request for another audit-only report or a proposal. Start by inspecting the live repositories and the exact current branch/PR state. Then implement, integrate, verify, package, publish the evidence and continue recursively until the completion criteria below are met or a genuine external blocker makes further progress impossible.

**Do not stop after producing a plan, after opening a PR, after one package, after a failed test, or after receiving a tool result.** Every result must feed the next logical action. Fix ordinary defects, rerun the relevant checks, and continue. Do not wait for the owner to send another instruction.

The owner explicitly excludes physical Obsidian Desktop and Android runtime testing before personally installing the plugin. These checks are deferred and must not block this delivery. Automated tests, static checks, build validation, package verification and CI remain mandatory.

## 1. Owner authorization and boundaries

### 1.1 Authorized without further confirmation
The agent may:
- inspect all relevant branches, commits, files, PRs, reviews, CI runs, workflow definitions, dependency manifests and project documents;
- create task branches and integration branches;
- update implementation code, tests, package configuration and project documentation in `MyFajr/2esds`;
- repair existing branches and PRs, open or update PRs, mark completed drafts ready for review, merge approved-by-evidence PRs, and create a delivery branch;
- choose merge order and merge strategy based on the actual dependency graph;
- update version metadata when shipped functionality changes;
- create reproducible installation artifacts and checksums;
- update the canonical context and changelog in `MyFajr/TZ`, where repository permissions allow;
- create a detailed execution report in GitHub and update it after each substantial work package;
- continue with follow-up tasks discovered during implementation when they are necessary for the target product to work correctly.

### 1.2 Still prohibited
Do not:
- change the approved 30 Semantic IDs, their definitions, or their five semantic groups;
- mix Palette and Background into one subsystem or make one depend on the other's selection state;
- introduce Light/Dark palette variants or theme-dependent appearance;
- add backgrounds to table cells, rows or columns; table styling is text-color/role based only;
- implement the 32 decorative Callouts;
- use `:::` as 2ESDS syntax;
- change user notes, YAML/frontmatter, vault content, Obsidian settings, or any live user `data.json`;
- add runtime dependencies on Node.js, Electron or filesystem APIs unavailable on Obsidian Mobile;
- claim physical-device compatibility, accessibility, performance or runtime success without the relevant real test;
- create a GitHub Release or tag unless a separate release requirement is discovered and justified. The target here is a verifiable installable package and delivery branch, not an unnecessary public release.
- force-push, reset shared branches, delete existing branches, or overwrite unrelated work. Prefer additive commits and safe fast-forward operations.

### 1.3 Stage gates
Respect the project's accepted stage gates and the latest accepted product specification. Do not start Stage 8 or unrelated future scope. A gap in Stage 5/6/7 may be implemented only when it is an identified blocker or required part of the accepted product scope and is handled as a bounded work package with tests and evidence. Do not relabel an unimplemented feature as complete merely because its design document is accepted.

## 2. Source-of-truth hierarchy and mandatory preflight

The previous local `CURRENT_CONTEXT.md` supplied with the task is dated 2026-12-03 and contains stale statements (including the old ADR-002 status, older branch/PR state and old merge restrictions). It is historical input, not a live truth source.

Use this hierarchy:
1. Current GitHub repository contents, branch heads, commit ancestry, PR metadata, checks and workflow runs.
2. Accepted ADRs and owner-accepted product specifications in `MyFajr/TZ`.
3. Current canonical `2ESDS/CURRENT_CONTEXT.md`, after live readback.
4. Prior chat summaries and reports, treated as historical claims until re-verified.

Before modifying code:
1. Read the current default branch and its HEAD in both repositories.
2. Enumerate all active branches and open/closed PRs related to Stage 1–7, packages A–G, delivery, and the 0.1.2 build.
3. For PRs #23–#26, inspect the complete diff, base/head branches, exact head SHAs, commit history, required checks, latest CI runs, review comments, and branch ancestry. Do not rely on PR descriptions alone.
4. Read ADR-004 and confirm its accepted status and exact grammar/scope. Reconcile all stale ADR-002 references in docs/tests/context without rewriting historical records.
5. Read the accepted Stage 5–7 UX/UI product specification and the latest Stage 1–7 audit/finding registers, especially AUD-006 through AUD-009 and any later updates.
6. Verify the delivery branch and its exact artifact contents, including ZIP layout, manifest, versions, checksum and build reproducibility.
7. Record exact commit SHAs and timestamp in the report before making changes.

If GitHub metadata is not exposed by a connector action, use the repository's own GitHub UI/API through an available authorized mechanism. Never infer a PR head SHA from a short hash or stale report.

## 3. Known starting evidence — claims to verify, not facts to blindly trust

The following was reported by the previous execution agent and is visible in the GitHub PR descriptions. Independently validate it against source, tests and CI:

- PR #23: Package A — ADR-004 accepted inline semantic-markup grammar and parser core; all 30 IDs; deterministic scanner; code/fence exclusion; diagnostics; compatibility-matrix integration; property/fuzz tests.
- PR #24: Package B — Reading View DOM Range post-processor; idempotency; safe inline scopes; no `innerHTML`; preserve nested formatting, tables and native Callouts.
- PR #25: Package C — CM6 ViewPlugin using visible ranges and syntax tree; mark-only decorations; no full-document rescans; code exclusions; editor lifecycle cleanup.
- PR #26: Package D–G — note-level Palette/Background assignments through StylingController; persistence and restore fixes; UI/action reconciliation; regression tests; production package 0.1.2 and delivery workflow.
- PR #23–#26 were reported OPEN and Draft, with no review submissions or inline review threads at the last connector inspection. Recheck live state.
- The delivery branch `delivery/android-installable` exists. Its `package.json` and `manifest.json` were read and both reported version `0.1.2`. This alone does not prove that the branch is based on the final integrated source or that its ZIP is current.
- The prior report claimed `npm ci`, `npm audit`, `npm audit --omit=dev`, `npm run check:full`, 535 tests, PR CI success and Package workflow success. Re-run or verify exact commit-bound CI evidence; do not copy these claims forward without exact SHAs and run URLs.

## 4. Architecture decisions — choose maintainable, extensible solutions

Prefer small, typed, independently testable modules with explicit contracts. Keep business logic pure where possible; isolate Obsidian and CodeMirror adapters at integration boundaries. Avoid large rewrites when a focused adapter or service resolves the defect.

### 4.1 Semantic markup
- ADR-004 is the current accepted inline syntax baseline if confirmed in the live repository.
- Keep parsing deterministic and side-effect free. Preserve malformed/unknown source literally and provide diagnostics rather than destructive rewriting.
- Use the existing semantic registry and compatibility matrix as the single source of truth.
- Do not duplicate the 30-ID catalogue in parser-specific code.
- Explicitly test escaped syntax, malformed delimiters, duplicate/unknown/disallowed/contextual/undecided combinations, nested formatting, code spans and fenced code blocks.
- Keep grammar versioning and diagnostics extensible without changing existing IDs.

### 4.2 Reading View
- Use Obsidian's supported Markdown post-processing extension point.
- Use safe DOM APIs and Range-based wrapping; do not use `innerHTML` for untrusted note content.
- Preserve links, emphasis, code, lists, tables, blockquotes and native Callouts.
- Make post-processing idempotent and cleanup/reprocessing safe.
- Never mutate the saved Markdown source or frontmatter.

### 4.3 Live Preview
- Use supported CodeMirror 6 extensions registered through Obsidian's editor-extension API.
- For viewport-dependent inline marks, prefer a ViewPlugin and limit parsing to `visibleRanges`; use the syntax tree to exclude code contexts.
- Do not perform full-document scans on each keystroke.
- Use StateField only where the state must exist outside the viewport or can affect layout; do not force all decorations into one mechanism.
- Keep decorations mark-only if the feature does not need layout-changing widgets. Preserve editor text, cursor, selection, undo/redo and normal editing.
- Ensure all extension resources have explicit lifecycle ownership and are disposed on view close/plugin unload.

### 4.4 Palette / Background and per-note styling
- Keep Palette and Background independent at every layer: selection, validation, storage, assignment, preview, apply/unapply and restore.
- Store note assignments in plugin data, not YAML/frontmatter.
- Use vault-relative normalized paths and handle rename/delete/move events without cross-note leakage.
- Persist only validated references/records; restore must revalidate IDs and full payloads.
- Draft preview must not mutate durable assignments until the user commits Save/Apply.
- Define explicit behavior for deleted records, missing assignments, duplicate paths, vault rename, restore, conflict and rollback.
- Preserve unrelated root-level plugin-data keys.
- Use serialized writes or a proven transaction/CAS approach. A successful UI response must follow durable persistence/readback, not precede it.

### 4.5 UI and action system
- Keep the existing Vanilla TypeScript + native DOM direction unless a measured, documented limitation justifies a change. Do not add React or a heavy UI framework by default.
- Keep action IDs canonical and centrally registered. Every visible control must map to a real handler and a test.
- No silent success: unsupported/deferred actions must report a clear unavailable result.
- Keep the UI responsive on narrow/mobile layouts, with accessible focus handling, keyboard operation, touch targets, safe-area handling and bounded DOM rendering.
- Keep selection, filters, search, bulk actions, undo and persistence behavior consistent with the accepted Stage 5–7 specification.
- Any action that mutates state must have explicit success/failure outcomes and recovery behavior.

### 4.6 Persistence, backup and ZIP
- Reuse the current versioned envelope, generation/hash validation, write queue, journal and recovery model where correct; do not replace them with a second persistence system.
- Preserve unknown fields during migrations and round trips.
- Validate ZIP paths, manifests, entry counts, nesting, decompressed-size limits, hashes and unsupported versions before committing imported state.
- Import/restore must be recoverable after partial failure. Never silently lose the previous persisted state.
- Keep portable ZIP data separate from vault-specific note assignments and private local state unless the accepted specification explicitly says otherwise.
- Avoid unbounded in-memory expansion and filesystem extraction of untrusted archive paths.

### 4.7 Delivery and supply chain
- Build distributable files from source in CI; never hand-edit generated `main.js`.
- Verify that `manifest.json`, `versions.json`, package version, build output and ZIP agree.
- Make the ZIP structure directly installable and document exact folder placement.
- Include SHA-256 checksums and verify them in CI.
- Use lockfiles and reproducible dependency installation.
- Give workflows least-privilege token permissions. Review third-party GitHub Actions and pin them to immutable commit SHAs or use a verified workflow dependency lockfile where practical.
- Add dependency review/security checks where supported; fix actionable vulnerabilities rather than suppressing them.
- Keep Node/Electron use in build/test tooling only, never runtime bundle dependencies.

## 5. Work packages — execute in dependency order

### WP-0 — Baseline and integration map
Deliver:
- verified branch/PR/HEAD map;
- dependency graph of PRs #23–#26 and delivery branch;
- exact CI and artifact evidence;
- stale-document contradictions register;
- safe integration plan and backup references.

Gate: no code changes until exact bases/heads and merge dependencies are known.

### WP-1 — Independent audit of Packages A–C (PR #23, #24, #25)
Inspect source diffs, not just descriptions. Verify parser grammar against ADR-004, all semantic IDs and combination statuses, Reading View DOM safety/idempotency, CM6 visible-range behavior, code exclusion, lifecycle cleanup, source preservation and test adequacy.

Add/fix tests for missing edge cases. Verify that PRs do not conflict with current accepted IDs/groups, table rules, native Callouts or Markdown behavior.

Gate: typecheck, lint, formatting, all tests and production build pass on the exact candidate integration commit. Document any residuals.

### WP-2 — Independent audit of Package D (PR #26)
Verify:
- apply/unapply wiring reaches the real StylingController and active note surface;
- preview is isolated from persisted state until commit;
- Palette and Background can be selected/applied independently;
- note assignments survive restart/backup/restore and do not leak across notes;
- rename/delete/move events are handled;
- full validated record payload and required record IDs reach validators/restore;
- empty pending state and failed writes behave correctly;
- persistence readback, generation/hash and rollback semantics are sound;
- action handlers do not report false success.

Add/fix integration and regression tests. Verify all assignment paths are vault-relative and normalized.

Gate: all targeted tests plus full check pass on exact candidate commit.

### WP-3 — UI/action workflow completion
Reconcile canonical Action ID registry against every rendered control and all documented user workflows. Inspect the remaining Stage 6/7 findings (including AUD-006, AUD-007, AUD-008 and AUD-009) against the current code, because later work may already have closed some.

For each finding:
1. Reproduce it or prove it already closed at exact HEAD.
2. If open and in accepted scope, implement the smallest maintainable fix.
3. Add a regression test that fails before the fix.
4. Update the finding register and report with exact evidence.
5. Continue to the next finding without waiting for the owner.

Do not claim a feature is complete because an Action ID exists. Verify end-to-end UI → handler → service → persistence → readback → visible result.

Gate: no rendered dead buttons, no false-success handlers, no lost durable events, and no missing required user workflow within the accepted specification.

### WP-4 — Data integrity, migrations, backup and import/export
Perform a focused adversarial review of:
- current and legacy data schema migration;
- backup-before-migration;
- unknown-field preservation;
- generation mismatch and concurrent writes;
- corrupt/truncated/unsupported data;
- ZIP path traversal, nested archives, decompression limits, manifest tampering, duplicate/unlisted entries and checksum mismatch;
- rollback on each failure boundary;
- restore after a simulated interrupted commit;
- portable package separation from note assignments and local-only state.

Extend property/fuzz tests where they provide meaningful coverage. Do not inflate test counts with redundant assertions. Report what is tested versus what remains host-only.

Gate: deterministic tests prove no silent data loss on tested failure paths.

### WP-5 — Integration and merge
After WP-1 through WP-4 gates pass:
1. Choose an integration strategy from the verified graph. Prefer a dedicated integration/release branch from the current intended base when multiple stacked PRs make direct merging risky.
2. Preserve each PR's authorship and history where practical. Do not rebase already-published shared branches or force-push.
3. Merge only after exact head SHA and required checks are green. Use expected-head SHA on merge to prevent stale-head merges.
4. Merge in dependency order (parser → Reading View → Live Preview → styling/persistence/UI), adjusting to the actual base graph.
5. Re-run the full quality gate after each integration boundary and after the final merge.
6. Resolve conflicts semantically, not mechanically. Never drop one side's behavior just to obtain a clean merge.
7. Keep a recoverable backup ref before high-impact integration.
8. Update PR descriptions and mark completed PRs ready for review before merging if required by repository policy.
9. Do not merge unrelated Dependabot or maintenance PRs unless they are necessary for the build/security gate; if needed, review and integrate them separately.

Gate: integrated branch has a coherent commit history, all required PRs are merged or explicitly superseded with rationale, and exact CI is green.

### WP-6 — Production build and installation package 0.1.2+
Verify whether 0.1.2 is still the correct next distributable version after integration. If the integrated source contains new shipped functionality beyond the current 0.1.2 package, bump patch/minor version appropriately and update all versioned files consistently. Never reuse a published version.

Required deliverables:
- `dist/2esds/main.js`
- `dist/2esds/manifest.json`
- `dist/2esds/styles.css`
- `dist/2esds/versions.json`
- versioned installation ZIP with one clearly named plugin folder;
- `INSTALL-ANDROID.txt` (simple steps, no PC required);
- `SHA256SUMS.txt`;
- machine-verifiable package inventory and build provenance.

Verify:
- exactly the expected four runtime files are in the plugin folder;
- no source maps, secrets, dev dependencies or accidental repository files are packaged;
- plugin folder name matches manifest ID `2esds`;
- `isDesktopOnly=false` remains correct only if runtime code and bundled dependencies are mobile-safe;
- manifest `minAppVersion` is justified by APIs actually used;
- ZIP root/folder structure matches installation instructions;
- ZIP checksum matches the uploaded artifact;
- fresh build is byte-identical where the build is designed to be reproducible;
- package workflow rebuilds from source and verifies the artifact, rather than trusting a committed ZIP blindly.

Gate: clean installable artifact and exact GitHub CI evidence on the final delivery commit.

### WP-7 — Final independent acceptance audit
Run the full automated quality gate from a clean checkout/install:
- clean dependency install from lockfile;
- typecheck;
- lint (no errors; explain any remaining warnings);
- formatting check;
- all unit, integration, property and fuzz tests;
- production build;
- package validator;
- npm audit and production-only audit;
- package rebuild and checksum/ZIP verification;
- runtime dependency scan for Node/Electron/fs leakage;
- CI workflow validation and least-privilege permissions review.

Verify that all changed files are in scope and no user vault/data files were touched.

Physical Obsidian Desktop/Android testing, TalkBack and real-device performance measurements are **OWNER-DEFERRED / NOT VERIFIED** until the owner installs the plugin. Do not fabricate these results and do not block the current handoff on them.

Gate: every automated check has a reproducible result and exact commit/run reference. Any failed check returns to implementation; repeat until green or a genuine external blocker is recorded.

### WP-8 — Documentation, context and handoff
Update:
- accepted ADR/spec links if implementation reveals a required correction (never silently rewrite accepted decisions);
- task/backlog/finding registers;
- `2ESDS/CURRENT_CONTEXT.md`;
- `2ESDS/CONTEXT_CHANGELOG.md`;
- a full execution report in `2ESDS/EXECUTION_REPORTS/`.

The report must include:
- starting and final HEAD SHAs;
- branch/PR merge table;
- each work package result and exact changed files;
- decisions made and why;
- tests with exact commands, counts and exit codes;
- exact CI run URLs and statuses;
- npm audit results;
- package version, ZIP URL, checksum and install steps;
- known limitations, owner-deferred checks and NOT VERIFIED items;
- every discovered issue closed, deferred or blocked with reason;
- next action, if any.

If the agent cannot write to `MyFajr/TZ` because of permissions, do not claim publication. Publish the report in the product repository if possible, include the exact link, and record the TZ permission blocker in the report. Continue product work; do not let documentation permissions block code completion.

## 6. Mandatory recursive execution loop

After every tool result, commit, test run, PR review, merge, CI result or report update, perform this loop:

1. **Read the result:** identify what actually changed and what the output proves.
2. **Update the state map:** mark each criterion VERIFIED, REPORTED, PROPOSED, BLOCKED or NOT VERIFIED.
3. **Find the next dependency:** identify the next uncompleted action that is logically enabled.
4. **Continue immediately:** implement, inspect, test, repair, merge or publish the next step without asking the owner.
5. **Repeat failures:** a failed test is a work item, not a reason to stop. Diagnose, fix, add regression coverage and rerun.
6. **Re-audit after changes:** re-run affected tests and then the full gate at integration boundaries.
7. **Checkpoint:** after each meaningful package, commit a concise report/context update to GitHub and preserve exact SHAs.
8. **Do not loop pointlessly:** stop only when the completion criteria are met, no further in-scope action exists, or an external blocker genuinely prevents progress.

### 6.1 What counts as a genuine blocker
Stop and report only if:
- repository permissions deny the required write/merge and no permitted alternate path exists;
- a required secret, credential, license decision or external service is unavailable;
- the live accepted specifications contradict each other and cannot be reconciled without changing owner-approved product behavior;
- a destructive or irreversible operation would risk user data and no safe recovery path exists;
- a required external test cannot be simulated or validated by any available automated means.

Do not stop for:
- ordinary merge conflicts;
- TypeScript/test/lint/build failures;
- stale documentation;
- missing regression tests;
- an incomplete PR description;
- a failed CI run that can be diagnosed;
- a missing report file;
- normal architectural trade-offs covered by the delegated decision authority.

## 7. Modern engineering references

Use current official references, and verify APIs against the project's pinned dependency versions before implementation:

- Obsidian editor decorations: https://docs.obsidian.md/Plugins/Editor/Decorations
- Obsidian editor extensions: https://docs.obsidian.md/Plugins/Editor/Editor%20extensions
- CodeMirror 6 reference: https://codemirror.net/docs/ref/
- CodeMirror 6 guide: https://codemirror.net/docs/guide/
- Obsidian mobile development and Node/Electron restrictions: https://docs.obsidian.md/Plugins/Getting%20started/Mobile%20development
- Obsidian manifest schema: https://docs.obsidian.md/Reference/Manifest
- Obsidian versions compatibility: https://docs.obsidian.md/Reference/Versions
- Obsidian lifecycle/resource cleanup: https://docs.obsidian.md/plugins/guides/lifecycle-management
- GitHub Actions security and secure use: https://docs.github.com/en/actions/reference/security/secure-use
- GitHub Actions workflow dependency lockfiles: https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles
- GitHub dependency review: https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/manage-your-dependency-security/configure-dependency-review-action

Design guidance grounded in these sources:
- Obsidian recommends ViewPlugin decorations when the result depends on the visible viewport; state fields are for state beyond the viewport or layout-changing decorations.
- Obsidian Mobile does not provide Node.js/Electron APIs; runtime code and transitive runtime dependencies must remain browser-compatible.
- Obsidian manifest and versions metadata must accurately reflect the APIs and minimum supported app version.
- Obsidian lifecycle helpers should own event listeners, intervals, DOM events and component resources to avoid leaks.
- GitHub recommends least-privilege workflow permissions and immutable action references/workflow dependency locks to reduce supply-chain risk.

Do not add a new framework or abstraction merely because it is fashionable. Modern means supported, maintainable, testable, secure and appropriate to the plugin's constraints.

## 8. Acceptance criteria — completion definition

The task is complete only when all applicable items are verified:

- [ ] Live source-of-truth and branch/PR graph reconciled.
- [ ] ADR-004 status and grammar verified; stale ADR-002 references reconciled.
- [ ] Parser behavior correct and covered by deterministic/property/fuzz tests.
- [ ] Reading View processing safe, idempotent and non-destructive.
- [ ] Live Preview decorations are viewport-bounded and lifecycle-safe.
- [ ] Palette and Background remain independent and apply to the active note correctly.
- [ ] Assignments persist, restore and follow note rename/delete safely.
- [ ] UI controls map to real actions; no false-success handlers.
- [ ] Accepted Stage 5–7 workflows in delivery scope work end-to-end.
- [ ] AUD-006…AUD-009 and any newer findings are either closed with evidence or explicitly owner-deferred/out-of-scope with rationale.
- [ ] Data migrations, backup/restore and ZIP import/export have regression coverage for failure paths.
- [ ] Integrated source is merged or clearly represented by the agreed final integration branch; no required change is stranded in an unmerged Draft PR.
- [ ] Full automated quality gate is green on the final source commit.
- [ ] Production package is rebuilt from that exact source commit.
- [ ] Install ZIP structure, manifest, version, inventory and SHA-256 are verified.
- [ ] GitHub CI and package workflow are green on exact final commits.
- [ ] Final report and CURRENT_CONTEXT are published and read back from GitHub, or a specific permissions blocker is documented.
- [ ] No user vault, notes, settings or live `data.json` were changed.
- [ ] Desktop/Android physical runtime and TalkBack are explicitly recorded as OWNER-DEFERRED / NOT VERIFIED, not as a failed release gate.

## 9. Required GitHub reporting and response format

Create and maintain:
- `MyFajr/TZ/2ESDS/EXECUTION_REPORTS/GROK_MASTER_COMPLETION_REPORT_2026-12-07.md`
- `MyFajr/TZ/2ESDS/CURRENT_CONTEXT.md`
- `MyFajr/TZ/2ESDS/CONTEXT_CHANGELOG.md`

The report must be updated after each substantial work package, not only at the end. Use append-only dated sections for history; do not erase earlier evidence. Verify every published file by reading it back from GitHub and record the commit SHA.

If a report file already exists, fetch it and append/update safely using its current blob SHA. Never overwrite newer content based on a stale SHA.

**Final response to the owner must contain only:**
1. link to the final GitHub execution report;
2. link to the final installable package or delivery branch;
3. link to CURRENT_CONTEXT;
4. commit SHA for the final report/context checkpoint.

Do not paste the technical report or a long summary into chat. Provide copyable direct URLs. If the chat client supports a copy-link button, expose the URL as a single easy-to-copy item; otherwise use the plain GitHub URL. Never claim a file was published unless GitHub readback confirms it.

## 10. First action

Start with WP-0 immediately. Then continue through the work packages in order, updating this report and CURRENT_CONTEXT at checkpoints. The owner has already delegated the decisions and authorized implementation/integration. Do not ask for approval for ordinary technical choices or for each PR merge once the exact candidate has passed its evidence gates.
