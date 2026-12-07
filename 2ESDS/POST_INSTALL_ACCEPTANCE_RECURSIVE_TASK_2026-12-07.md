# 2ESDS — POST-INSTALL ACCEPTANCE AND RECURSIVE CLOSEOUT

**Task ID:** 2ESDS-POST-INSTALL-ACCEPTANCE-2026-12-07  
**Status:** OWNER-AUTHORIZED — PREPARE NOW; DEVICE/HOST QA IS GATED UNTIL OWNER INSTALLATION  
**Product repository:** MyFajr/2esds  
**Documentation repository:** MyFajr/TZ  
**Current product source:** foundation/phase-1-project-foundation @ 82f29079ed4dc9c302418dbb095b4281c80c65b9  
**Current delivery:** delivery/android-installable @ ea672539fa6c3fe5b19bf9bac6d89c7493fc35ca  
**Install package:** 2ESDS-Android-install-0.1.2.zip  
**Expected ZIP SHA-256:** 95d2c6059b946a00c7d9e26de1b0f97dc60f4817e2c2a7467b4668ec8020f2d9

---

## 0. Mission

Complete the remaining acceptance work for the already-built 2ESDS 0.1.2 plugin. The implementation and automated delivery gates have been reported complete and independently rechecked at the repository/commit level. The remaining work is host/runtime acceptance after the owner installs the plugin.

This is an execution mandate, not a request for another plan. Make all safe, logically enabled progress without waiting for per-step instructions. After each result, decide and perform the next in-scope action. Continue recursively through diagnosis, correction, regression tests, CI, packaging, readback and documentation until the work is complete or a genuine external blocker is reached.

**Important timing boundary:** do not run, claim, simulate as real, or require physical Obsidian Desktop/Android tests before the owner has installed the plugin. These checks are deliberately deferred. Do not treat them as current failures or start device testing now. The owner will install the package first; resume the gated checks when the owner confirms installation or provides an installation/runtime result.

## 1. Owner authorization

The owner delegates technical decisions, test sequencing, defect diagnosis, implementation strategy, branch/PR handling, merges, CI repair, package rebuilding and documentation updates. Choose solutions that are supported, maintainable, extensible, secure and easy to change. Research current official documentation when a material API/architecture decision arises; do not introduce a framework or abstraction merely because it is fashionable.

The owner does not need to approve every ordinary fix or every work package. Do not stop after a plan, test failure, opened PR or tool result. Continue to the next logical step.

### 1.1 Allowed within this task

- Read current GitHub state and all relevant source, tests, CI, package and specification files.
- Perform read-only static review and automated checks that do not require a physical host, including re-verifying the exact delivery artifact and its provenance.
- After the installation gate opens, run available isolated host/runtime checks on Obsidian Desktop and Android/emulator environments, and accessibility/performance checks where the environment supports them.
- Fix reproducible defects in the shipped 0.1.2 scope, add regression tests, create focused branches/PRs, merge after evidence gates, rebuild the install package and update the report.
- Update MyFajr/TZ task report, CURRENT_CONTEXT.md, CONTEXT_CHANGELOG.md and relevant evidence registers.
- Make safe technical decisions and continue recursively without asking for approval for each ordinary step.

### 1.2 Prohibited / unchanged constraints

- Do not change the 30 approved Semantic IDs, their definitions or their five groups.
- Do not combine Palette and Background or couple their selection/apply/unapply state.
- Do not add Light/Dark variants or theme-dependent appearance.
- Do not add backgrounds to table cells, rows or columns.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- Do not begin new Stage 5–7 scope or Stage 8. This task is acceptance/bug-fix closure for the already-delivered 0.1.2 scope only. A newly proposed feature is not a defect.
- Do not modify the owner's personal vault, notes, YAML/frontmatter, Obsidian settings or live `data.json`. Use disposable test vaults and isolated fixtures only.
- Do not claim physical compatibility, TalkBack success or real-device performance without direct evidence from the relevant environment.
- Do not create a GitHub Release/tag or submit to the Community directory; this delivery intentionally uses a ZIP on the dedicated branch.
- Do not force-push, reset shared branches, delete branches or overwrite unrelated work.
- Never hand-edit generated `main.js`; rebuild from source.

## 2. Live baseline and source of truth

Before any write, refresh live GitHub state. The values below are the last verified checkpoint, not a substitute for re-reading current heads:

- Product repository: https://github.com/MyFajr/2esds
- Product default branch: `foundation/phase-1-project-foundation`
- Product source HEAD: `82f29079ed4dc9c302418dbb095b4281c80c65b9`
- Delivery branch: `delivery/android-installable`
- Delivery HEAD: `ea672539fa6c3fe5b19bf9bac6d89c7493fc35ca`
- Delivery ZIP: https://github.com/MyFajr/2esds/blob/delivery/android-installable/dist/2ESDS-Android-install-0.1.2.zip
- Install guide: https://github.com/MyFajr/2esds/blob/delivery/android-installable/dist/INSTALL-ANDROID.txt
- Product exact-HEAD CI: https://github.com/MyFajr/2esds/actions/runs/47835616690 — reported SUCCESS; recheck current GitHub state.
- Package workflow: https://github.com/MyFajr/2esds/actions/runs/47835752072 — reported SUCCESS; recheck current GitHub state.
- Full automated gate reported: 67 files / 537 tests; typecheck, lint (0 errors, one pre-existing warning), formatting, build, package validation passed; npm audit and production audit reported 0 vulnerabilities.
- PRs #23–#27 reported MERGED. Recheck if a new fix changes the branch state.
- Documentation baseline commit: 3a6c603f2a801a481809a8b62982ce63a4663bf5 in MyFajr/TZ main.

Canonical context and detailed evidence:
- https://github.com/MyFajr/TZ/blob/main/2ESDS/CURRENT_CONTEXT.md
- https://github.com/MyFajr/TZ/blob/main/2ESDS/EXECUTION_REPORTS/GROK_MASTER_COMPLETION_REPORT_2026-12-07.md
- https://github.com/MyFajr/TZ/blob/main/2ESDS/CONTEXT_CHANGELOG.md

Authority order:
1. Current product source, commit/branch/PR state, CI and package bytes from GitHub.
2. Accepted ADRs and owner-approved specifications in MyFajr/TZ.
3. Latest CURRENT_CONTEXT.md and evidence reports.
4. Historical chats/reports, only as historical evidence.

If any live state differs, reconcile from primary evidence and document the difference. Never copy a prior PASS claim onto a different commit.

## 3. Phase A — pre-install work (permitted now)

Complete only work that can be proven without physical host installation:

1. Re-read the current product and delivery branch heads.
2. Confirm the delivery branch contains the intended 0.1.2 artifact generated from the current integrated source.
3. Verify the ZIP SHA-256 against the published expected value. If the current package differs, inspect provenance before deciding whether it is stale or intentionally rebuilt.
4. Verify ZIP structure and that the plugin folder contains exactly the expected runtime files: main.js, manifest.json, styles.css, versions.json. Verify folder ID `2esds`, manifest/package/version consistency and `isDesktopOnly=false`.
5. Recheck the install guide against the actual ZIP root layout; it must give unambiguous no-PC installation steps.
6. Recheck exact-commit CI and Package workflow statuses, not merely workflow names or old run summaries.
7. Recheck the existing full-gate and dependency-audit evidence. Rerun safe automated checks only if the exact current commit or dependency state has changed, or evidence is missing.
8. Inspect only for release-blocking issues that can be proven statically or by automated tests. Do not reopen already-closed work packages without new evidence.
9. Publish a concise pre-install checkpoint in the GitHub report and context.

If all pre-install checks still match and no static defect is found, record **READY — WAITING FOR OWNER INSTALLATION**. This is a legitimate external gate, not a reason to invent more implementation work.

## 4. Installation gate — do not cross prematurely

The runtime test phase begins only after the owner confirms that the package has been installed in the target Obsidian environment, or provides direct installation/runtime evidence.

Do not infer installation from a ZIP download, a message that the package is ready, or a successful CI run. If the owner has not confirmed installation, leave Desktop, Android, TalkBack and real-device performance as **OWNER-DEFERRED / NOT VERIFIED / NOT MEASURED**.

When the owner confirms installation, resume this task automatically from the first unverified test. Do not ask the owner to restate the project, repeat completed automated tests, or send a new technical assignment. Ask only for a genuinely missing external artifact or access that cannot be obtained through authorized tools.

## 5. Phase B — post-install runtime acceptance

Use disposable test vaults and non-sensitive fixtures. Do not access or modify the owner's personal vault or live plugin data. Test each supported host separately and record exact app/plugin versions, OS/device/emulator details, steps, expected result, actual result, logs and evidence references.

### 5.1 Installation and lifecycle

- Install the ZIP using the published folder layout.
- Confirm Obsidian recognizes plugin ID `2esds` and version 0.1.2.
- Enable, disable, reload and restart Obsidian.
- Confirm no startup exception, unhandled rejection, repeated console error, stale listener, orphaned DOM element or duplicate registration.
- Open/close relevant views and switch workspaces; confirm resources are cleaned up.
- Test multiple notes and, where supported, multiple leaves/popout windows for state isolation.

### 5.2 Semantic markup

Use a fixture covering all 30 canonical IDs and representative combinations. Verify:
- accepted inline grammar from ADR-004, including single and multiple classes;
- known/unknown IDs, malformed delimiters, duplicate IDs and empty content;
- escaped delimiters;
- inline code and fenced code exclusion;
- nested Markdown formatting, links, emphasis, lists, tables, blockquotes and native Callouts;
- one-line grammar/boundary behavior;
- source Markdown remains unchanged by rendering;
- Reading View and Live Preview produce consistent semantic meaning;
- malformed input remains safe and readable and is not destructively rewritten.

Do not reinterpret UNDECIDED matrix combinations as ALLOWED. Keep the matrix's actual status semantics.

### 5.3 Palette and Background

Test independently, not only as a combined scenario:
- select, preview, apply and unapply Palette without changing Background;
- select, preview, apply and unapply Background without changing Palette;
- cancel/discard draft preview and confirm persisted assignment is unchanged;
- save/commit and confirm the assignment is durable;
- switch between notes and verify there is no cross-note style leakage;
- close/reopen note, switch leaf, reload Obsidian and verify correct restoration;
- rename, move and delete notes; verify assignments follow or are cleaned according to the accepted contract;
- delete a referenced library record and verify safe, honest recovery;
- restore a backup and verify assignment references are revalidated;
- test missing/corrupt references and persistence failures without false success.

### 5.4 UI and data workflows

Exercise each relevant visible workflow end-to-end: UI control → action ID → handler → service → persistence/readback → visible state. Verify:
- no dead controls or false-success outcomes;
- search/filter/selection and bulk operations remain coherent;
- import/export/backup/restore preserve unrelated fields and do not leak note assignments into portable packages;
- malformed, truncated, unsupported or hostile ZIP inputs fail safely;
- undo/redo and activity history behave as documented;
- failure messages are actionable and no partial mutation is silently presented as success.

### 5.5 Accessibility

Where host access permits:
- keyboard-only navigation and focus order on Desktop;
- visible focus indicators and dialog focus restoration;
- accessible names/roles for interactive controls;
- touch target usability on Android;
- TalkBack announcements, focus traversal, modal/sheet behavior and state changes;
- no reliance on color alone for meaning.

If TalkBack or a host accessibility environment is unavailable, record the exact limitation as NOT VERIFIED; do not substitute a code inspection for an accessibility test.

### 5.6 Performance and stability

Measure rather than estimate:
- startup and view-open latency;
- editor update/decorations cost on short, medium and long notes;
- scroll responsiveness and viewport-bounded behavior;
- library search/filter responsiveness with representative data volumes;
- memory/DOM growth after repeated open/close and note switching;
- persistence/import/export latency for representative and boundary-sized datasets;
- long-session stability and cleanup.

Record device/host, test fixture size, method, repetitions, median and relevant worst-case values. Do not use synthetic benchmark figures as real-device measurements. Compare against an explicit baseline/threshold only when the project specification defines one; otherwise report raw measurements and explain observed regressions without inventing a pass threshold.

## 6. Defect handling and recursive remediation

For every reproducible defect:

1. Record a minimal reproduction, host/version, severity and expected/actual result.
2. Determine whether it is a regression, an accepted limitation or a new feature request.
3. If it is a defect in the shipped 0.1.2 scope, create a focused branch from the current intended source branch.
4. Add a regression test that fails before the fix wherever automation can represent the defect.
5. Implement the smallest maintainable fix consistent with accepted architecture and owner constraints.
6. Run targeted tests, then the full automated quality gate.
7. Open/update a focused PR with exact evidence. Re-read current PR head and required checks immediately before merge; use expected-head protection where supported.
8. Merge using a history-preserving strategy appropriate to the branch graph; never force-push or overwrite unrelated work.
9. Rebuild the install package from the integrated source; update version metadata only when a new shipped version is required. Never reuse a version that has actually been published.
10. Verify ZIP inventory, checksum, install instructions and Package workflow on the exact delivery commit.
11. Install/test the corrected build in the available isolated host environment and rerun affected regression scenarios.
12. Update report, CURRENT_CONTEXT and changelog, then return to step 1 to identify the next open defect.

Do not stop after one defect. Continue until all discovered in-scope defects are closed or a genuine external blocker remains. Do not turn new features or unrelated refactors into defects.

## 7. Modern technical decision rules

Use official documentation and version-pinned APIs. Current reference points:
- Obsidian mobile development: https://docs.obsidian.md/Plugins/Getting%20started/Mobile%20development
- Obsidian decorations: https://docs.obsidian.md/Plugins/Editor/Decorations
- Obsidian lifecycle management: https://docs.obsidian.md/plugins/guides/lifecycle-management
- CodeMirror 6 reference: https://codemirror.net/docs/ref/
- GitHub Actions secure use: https://docs.github.com/en/actions/reference/security/secure-use

Decision principles:
- Prefer official Obsidian APIs and supported extension points.
- Keep viewport-dependent Live Preview work bounded to visible ranges; use syntax-tree context to exclude code.
- Prefer mark decorations where layout does not need to change.
- Give every listener, component, editor extension and DOM resource an explicit owner and lifecycle cleanup.
- Keep core logic typed, deterministic and independently testable; isolate host APIs in adapters.
- Preserve mobile compatibility: no runtime Node.js/Electron/filesystem dependency.
- Use small changes, explicit contracts and regression tests; avoid broad rewrites.
- Use least-privilege CI permissions and immutable action references.
- Research before adopting a new dependency or framework; justify ongoing maintenance cost and mobile compatibility.

## 8. Acceptance criteria

The task is complete when:
- [ ] Pre-install artifact/provenance checks are current and read back from GitHub.
- [ ] Owner installation gate was respected; no premature device-test claims.
- [ ] Desktop runtime scenarios are VERIFIED or explicitly blocked with exact evidence.
- [ ] Android runtime scenarios are VERIFIED or explicitly blocked with exact evidence.
- [ ] Semantic markup works in Reading View and Live Preview without modifying source.
- [ ] Palette and Background independently apply, persist, restore and unapply per note.
- [ ] Lifecycle cleanup and note isolation are verified.
- [ ] Relevant UI/data/ZIP workflows are verified end-to-end.
- [ ] Accessibility/TalkBack status is evidence-based.
- [ ] Performance is measured on actual available hosts/devices, or explicitly NOT MEASURED with reason.
- [ ] Every reproducible in-scope defect is fixed with regression coverage and reverified, or recorded as BLOCKED with a specific external cause.
- [ ] Final source and delivery commits have green exact-commit CI/package evidence.
- [ ] Install artifact, version, inventory, checksum and instructions agree.
- [ ] No user vault, notes, frontmatter, settings or live data.json were modified.
- [ ] No prohibited scope or semantic-contract changes were introduced.
- [ ] Final report, CURRENT_CONTEXT and changelog are published and read back from GitHub.

## 9. Required reporting and owner communication

Maintain:
- `2ESDS/EXECUTION_REPORTS/POST_INSTALL_ACCEPTANCE_REPORT_2026-12-07.md`
- `2ESDS/CURRENT_CONTEXT.md`
- `2ESDS/CONTEXT_CHANGELOG.md`

The report must be evidence-first and append-only for dated test sessions. Include:
- baseline/final SHAs and branch/PR state;
- installation gate status and exact confirmation evidence;
- host/device/OS/Obsidian/plugin versions;
- test fixtures and exact test cases;
- expected vs actual results;
- screenshots/log references when available;
- defects, severity, reproductions, fixes and regression tests;
- exact commands, test counts, exit codes and CI URLs;
- accessibility and performance methods/results;
- package version, ZIP URL, SHA-256 and install instructions;
- all deferred, blocked and NOT VERIFIED items with reasons;
- the next logical action, or a clear statement that no in-scope action remains.

After each substantial work package, publish the checkpoint and read it back from GitHub. Never claim publication without readback. Do not erase historical checkpoints.

**Chat response format:** provide only the GitHub links to the current report, install package (if rebuilt), and CURRENT_CONTEXT, plus the checkpoint commit SHA. Keep explanations and long report details out of chat. Make each URL easy to copy. If the task is blocked on owner installation, state only that the task is waiting for installation and provide the relevant links; do not ask for unrelated instructions.

## 10. Stop conditions

Stop only when:
- all applicable acceptance criteria are verified and no further in-scope action remains; or
- the next action requires owner installation/physical access that has not yet occurred; or
- a genuine external blocker (missing credentials, unavailable host/device, permission denial, inaccessible test environment) prevents further safe progress.

When waiting for owner installation, do not manufacture work, change code without evidence, or reopen completed packages. Preserve the exact checkpoint so a new chat/agent can resume immediately.
