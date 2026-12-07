# COMPREHENSIVE PRODUCT AUDIT REPORT — 2ESDS

- **Task ID:** 2ESDS-OWNER-COMPREHENSIVE-AUDIT-02
- **Date:** 2026-12-07
- **Executor:** Grok (owner-authorized recursive execution)
- **Baseline (read-only):** MyFajr/2esds default branch `foundation/phase-1-project-foundation` @ `427689db308ea70772d24e8c976bd7d477f9d648` (verified fresh from GitHub 2026-12-07; not inferred from old reports)
- **Remediation branches:** [`task/mit-license-2esds-owner-audit-02`](https://github.com/MyFajr/2esds/tree/task/mit-license-2esds-owner-audit-02) @ `f1a894cdbd3e08ba3fdb9c879100db18072cf224`, [`task/dev-deps-remediation-2esds-owner-audit-02`](https://github.com/MyFajr/2esds/tree/task/dev-deps-remediation-2esds-owner-audit-02) @ `52aa4bf23f9f39661bd0a0aa8ae564380b2c19ac`
- **PRs (opened, not merged — merge not authorized):** [#17 MIT license](https://github.com/MyFajr/2esds/pull/17), [#18 dependency remediation](https://github.com/MyFajr/2esds/pull/18)
- **Companion:** [COMPREHENSIVE_PRODUCT_AUDIT_MATRIX.md](COMPREHENSIVE_PRODUCT_AUDIT_MATRIX.md), [COMPREHENSIVE_PRODUCT_REMEDIATION_BACKLOG.md](COMPREHENSIVE_PRODUCT_REMEDIATION_BACKLOG.md)
- **Release/publishing domain: excluded per ТЗ §2** — no release, tag, asset, release-notes or community-submission work performed.

---

## 0. Executive result

| Domain | Status | Summary |
|---|---|---|
| A Architecture | **VERIFIED (code-level)** | No circular dependencies (madge, 68 files); thin Obsidian boundary (5 files); composition root with startup recovery |
| B Obsidian API | **VERIFIED (code-level) / PARTIAL** | Only 5 files import `obsidian`; public-API plugins lint clean; 16 new informational warnings (cross-window safety hints) logged as findings, not suppressed |
| C Lifecycle/cleanup | **VERIFIED (code-level)** | `onunload` clears DOM roots, persists, nulls all owners; Obsidian-managed registration; debounce cancellable; no orphaned timers found (2 `setTimeout` sites are view-owned/cancellable) |
| D Security/supply chain | **VERIFIED (code-level)** after remediation | `innerHTML`/`eval`/network/process/Buffer: **0** occurrences; ZIP-slip guard present (`zip-container.ts:287–293`); npm audit **0 vulnerabilities** on remediation branch (was 10: 2 critical, 8 moderate) |
| E Data integrity | **VERIFIED (code-level)** | Schema versioning + migration chain (`migrations.ts`, `migrateSnapshot`); typed parse results; durable activity history + undo/redo + object versions (verified 2026-12-07 remainder audit); failure-injection partially covered by negative tests |
| F Performance | **NOT MEASURED** | No Obsidian host available in this environment; reproducible procedure provided (§F). No fabricated numbers |
| G UI/a11y | **PARTIAL / NOT VERIFIED (host)** | Code shows empty/error/confirm flows and aria usage (11 sites); host QA not run |
| H Platform compat | **VERIFIED (code-level) / NOT VERIFIED (runtime)** | `isDesktopOnly:false`; **0** Node/Electron constructs in `src/`; runtime Desktop/Android NOT VERIFIED (host/device required) |
| I Error handling | **VERIFIED (code-level)** | Typed result objects (`{ok:false,code,message}`) throughout persistence; no empty swallows found in audited paths; diagnostics local |
| J Test quality | **VERIFIED** | 55 files / 428 tests PASS on vitest 4.1.12; negative-path tests present for persistence; AUD-006–009 behavior-verified earlier same day |
| K Documentation | **PARTIAL** | README/docs match code; license statement updated on PR #17; no stale contradictions found in audited docs |

**Overall: PARTIALLY COMPLETE / BLOCKED for host/device items only** — Desktop runtime QA, Android runtime QA, and performance measurement require Obsidian host/device access that does not exist in this environment. Everything executable here was executed and verified.

---

## 1. Baseline and methodology

- Source documents re-read from GitHub at TZ main (per ТЗ §4) including CURRENT_CONTEXT, register, remainder audit/backlog, master audit, 7 detailed stage audits + evidence index, UX/UI product spec, ADR-002 + test note, README, manifest, package.json/lockfile, workflows.
- Code baseline: `427689db` (fresh `git fetch`; default HEAD unchanged since release).
- Verification commands (recorded per ТЗ §2): `npm audit --json`, `npm audit --omit=dev`, `npm ci` (npm 10.9.9 / Node 22.23.5), `npm run check:full` (typecheck, eslint, prettier, vitest, esbuild production build, package validation), `npx madge --circular --extensions ts src`, targeted `grep` sweeps for unsafe DOM/network/Node APIs, lifecycle and cleanup call inspection.
- Tooling: Node v22.23.5, npm 10.9.9 (lockfile generated with npm 11 due to an npm 10.9.9 arborist bug — see §D), no Obsidian host available.

## 2. Domain findings (detail)

### A. Architecture, modularity, extensibility

- **Dependency graph:** 68 source files; `src/core` (pure domain: palette, background, effects, semantic-classes, visualization), `src/features` (use cases), `src/platform/obsidian` (5 adapter files), `src/app/lifecycle/plugin.ts` (composition root). `npx madge --circular` → **No circular dependency found**.
- **Dependency direction:** only 5 files import `obsidian` (`plugin.ts`, `live-preview-adapter.ts`, `reading-view-adapter.ts`, `package-file-io.ts`, `esds-main-view.ts`) — domain and features are Obsidian-free; persistence is behind repository ports.
- **Lifecycle ownership:** single composition root in `plugin.ts`; `recoverInterruptedImport` runs at startup (interrupted-import recovery); `libraryLoadOk` flag gates persistence on load failure.
- **Risk register (low, documented):** `register-actions.ts` is a large file (~2500 lines) routing 121 actions — cohesive but a future split point; `plugin.ts` holds 13 nullable service fields — acceptable for a thin root; no service-locator/global mutable state found.
- **No changes made** — no concrete defect with user impact found; reorganization not justified (per ТЗ: do not reorganize for aesthetics).

### B. Obsidian API correctness

- API surface concentrated in 5 platform files (inventory in matrix). No internal/private API usage found; `eslint-plugin-obsidianmd` (official ruleset) reports **0 errors**.
- **New informational warnings (16) after upgrade to eslint-plugin-obsidianmd 0.6.0:** `prefer-instanceof` (cross-window safe type checks, 4 sites) and `prefer-active-doc` (popout window compatibility, 3 sites) in `reading-view-adapter.ts` / `esds-main-view.ts`, plus deprecated `setWarning` notices (2 sites) in `package-file-io.ts`. These are popout-window robustness hints; **addressed at code level on [PR #19](https://github.com/MyFajr/2esds/pull/19)** (cross-window `instanceOf`, `activeDocument` scoping, guarded `setDestructive` with `requireApiVersion("1.13.0")` fallback to `setWarning`, window-scoped timers, popout-aware `onunload` sweep); runtime popout confirmation remains host QA (R3).
- `manifest.json`: `minAppVersion 1.5.0`, `isDesktopOnly:false` — consistent with API usage found (post-processor, editor extensions, workspace views, vault/adapter IO); runtime confirmation remains host QA.

### C. Lifecycle, resource ownership, cleanup

- `onunload` (`plugin.ts:281`): clears all ESDS DOM roots (`clearAllEsdsRoots`), persists library session, deactivates styling controller, nulls all service references. `onExternalSettingsChange` handled.
- Timers: only `search-debounce.ts` (cancellable via injected scheduler with `clearTimeout`) and `package-file-io.ts:783` (`view.setTimeout` for `revokeObjectURL` — view-owned, auto-cleared on view close). No `setInterval`, no unowned observers found.
- Event/extension registration via Obsidian-managed APIs (registerEvent / registerEditorExtension / registerMarkdownPostProcessor paths in adapters).
- Repeated enable/disable and double-dispose: covered by null-guards; dedicated lifecycle tests exist for view/engine session (`tests/engines-and-session.test.ts`). Deeper double-dispose property tests listed as P3 backlog item.

### D. Security, privacy, supply chain

- **Static sweeps (0 hits each):** `innerHTML`/`outerHTML`/`insertAdjacentHTML`; `eval(`; `child_process`; `fetch(`/`XMLHttpRequest`/`requestUrl`; `require(`/`process.`/`Buffer.` in `src/`. No telemetry, no remote assets, no update/download behavior. No secrets in source or test fixtures.
- **ZIP hardening (`zip-container.ts:287–293`):** entry-name normalization rejects absolute paths, backslashes, and any path segment equal to `..`/`.`/empty (ZIP Slip); declared output sizes enforced during incremental inflate (resource-exhaustion guard); DEFLATE via runtime `DecompressionStream` (no native deps).
- **npm audit baseline (default `427689db`): 10 vulnerabilities** — 2 critical (tinypool RCE gadgets via vitest chain), 8 moderate (minimatch/moment/obsidian chain via eslint-plugin-obsidianmd 0.4.x). Runtime tree clean (`--omit=dev` → 0), but dev chain affects contributor/CI integrity (per ТЗ, not dismissible).
- **Remediation (PR #18, branch `task/dev-deps-remediation-2esds-owner-audit-02` @ `52aa4bf`):**
  - Advisories re-read fresh (GHSA-5gmw-xhrv-c9v3, GHSA-85c8-ppgw-ccpr, GHSA-82fw-gwwq-j7x9, GHSA-qxg6-89mg-rqv8, GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4): the vitest fixes now land in **4.1.11/4.1.12** — no fixed 3.x exists; `eslint-plugin-obsidianmd 0.6.0` is latest but still transitively pinned to vulnerable `eslint-plugin-n 17.10.3` (minimatch 9.x) via `@microsoft/eslint-plugin-sdl`.
  - Applied smallest set: `vitest 3.2.4→4.1.12` (lower major than Dependabot's 5.1.2; Node ^22 compatible), `eslint-plugin-obsidianmd ^0.4.0→0.6.0`, `overrides: eslint-plugin-n → 17.21.2` (same major; 17.21.2 removed the minimatch dependency entirely). No unrelated upgrades (eslint 10 / typescript 7 / @types/node 26 deliberately not taken — no advisory requires them; typescript 7.0.2 CI is unstable on PR #6).
  - **Result: `npm audit` → 0 vulnerabilities (full tree) and `npm audit --omit=dev` → 0. Findings resolved, not relocated** (no new advisories introduced).
  - npm 10.9.9 arborist bug (`Cannot read properties of null (reading 'edgesOut')` in `#loadPeerSet`) blocks `npm install` with these peer trees; lockfile generated with npm 11 (same lockfileVersion 3) and **verified with `npm ci` under npm 10** — the exact CI path.
  - **Quality gate on the branch: `npm run check:full` EXIT 0 — typecheck clean, eslint 0 errors, prettier clean, 55 files / 428 tests PASS on vitest 4.1.12, production build OK, package validation OK.** CI run 47721093831 SUCCESS.
- Third-party code inventory: no vendored/copied third-party code found in the repo tree; bundle inputs are project sources + npm dependencies (not redistributed as release assets in this task — release excluded).

### E. Data integrity, persistence, migration, recovery

- Schema versioning: `LibrarySnapshot.schemaVersion` validated on parse (`json-library-io.ts` typed result `{ok:false, code:"JSON_PARSE"|"SHAPE"|…}`); migration chain `migrations.ts` (`migrateSnapshot` used by backup-restore and import paths).
- Durable model (verified same day by remainder audit on the same baseline): activity history on `LibraryRepository.listActivity/clearActivity/rotateActivity` with read-back verification; durable undo/redo with bounded stacks; object versions with retention.
- Import/export: ZIP package format with manifest validation (`validate-package.mjs` at build; `package-format.ts` validation), interrupted-import recovery at startup (`recoverInterruptedImport`), operation journal for crash recovery.
- No mutation of user Markdown/frontmatter outside approved apply/unapply actions (styling applies via rendering layer, not note edits).
- Failure-injection: negative-path tests present for malformed JSON, invalid shapes, corrupt packages (`json-library-io.test.ts`, `package-format.test.ts`, `library-repository.test.ts`, `operation-journal.test.ts`, `plugin-data-adapter.test.ts`). Remaining injection matrix items (kill-during-write on real host, concurrent vault access) require host — listed in backlog, NOT VERIFIED (host).

### F. Performance, scalability, memory

- **NOT MEASURED** — no Obsidian host/device in this environment; no numbers fabricated.
- Code-level observations only: STORE/DEFLATE ZIP with incremental bounded inflate; debounced search; bounded undo/redo stacks; object-version retention cap; paginated lists (pageSize policy). Virtualization deliberately not added without measurements (per ТЗ: only where measurements justify).
- Reproducible procedure published in `COMPREHENSIVE_PRODUCT_REMEDIATION_BACKLOG.md` R6 (fixture sizes small/typical/large/stress, warm/cold, median/p95, DevTools/Android profiling, memory across open/close/reload cycles).

### G. UI, interaction, accessibility

- Code-level: shared UI components set `aria-label`/`aria-labelledby` (`shared-ui/components.ts:97,261`); empty/error/confirm flows in navigation and package-file-io (destructive actions guarded); no misleading success (durable writes verified with read-back before success states).
- Visual constraints untouched: 30 semantic IDs/5 groups, Palette/Background separation, no Light/Dark variants, no table cell/row/column fills, 12 native callouts, no `:::` syntax, no 32 decorative callouts — verified unchanged (diff scope of both PRs touches none of these).
- **Host QA (keyboard-only, screen reader, contrast on device, touch targets, Android text scaling): NOT VERIFIED** — owner checklist in backlog R5.

### H. Desktop / Android / platform compatibility

- `isDesktopOnly:false` justified at code level: no Node/Electron imports in `src/` (0 hits for `require(`/`process.`/`Buffer.`); ZIP DEFLATE uses standard `DecompressionStream`; file IO through Obsidian adapter APIs.
- Platform-specific dialogs/pickers abstracted in `package-file-io.ts`; popout-window warnings from the official linter logged as P3 findings (see §B).
- **Desktop runtime QA: NOT VERIFIED. Android runtime QA: NOT VERIFIED.** Requires isolated temp vault/device — outside this environment; owner steps in backlog R3/R4.

### I. Error handling, resilience, observability

- Typed result/errors at persistence boundaries (`{ok:false, code, message}` with machine codes: `JSON_PARSE`, `SHAPE`, …); editor/action layers propagate typed failures.
- No swallowed exceptions found in audited paths — bare `catch` blocks return typed failures (e.g., `json-library-io.ts:34` returns `code:"JSON_PARSE"`; `zip-container.ts` catches rethrow as typed errors or `null` handled upstream).
- Startup recovery for interrupted imports; user-safe messages; diagnostics copy action is local (no telemetry).
- Negative-path tests present (see §E); additional kill-during-write host scenarios in backlog (host-required).

### J. Automated test quality

- 55 test files / 428 tests, all PASS on vitest 4.1.12 (PR #18 gate) — previously PASS on vitest 3.2.4 at baseline (`427689db`, remainder audit 2026-12-07).
- Behavior-verification examples: AUD-006–009 suites assert real state transitions and durable read-back (not registration counts); `stage7-handler-wiring` asserts reachability from UI routing; persistence tests cover round-trips, malformed input, migration, journal.
- No vacuous tests found in audited suites; assertion removal would fail (handlers/read-back asserted).
- Gaps (documented, not inflated): no property/fuzz tests for ZIP parser; no Obsidian real-runtime tests (host); coverage % not used as a quality proxy.

### K. Documentation and maintainability

- README architecture section matches actual layering (`main → app → features → core`; platform adapters at the boundary) — verified against source layout.
- ADR-002 in code repo: **Status ACCEPTED** (delegated decision, Task 32, 2026-12-06 addendum; owner clarification 2026-12-02 recorded in the ADR body) — canonical context reconciled to **ADR-002 ACCEPTED** this task per owner §1.3 authority. The inline bracketed-span candidate remains a documented PROPOSED extension inside the ADR (production parser work still not started — no Stage 8 authorization).
- License documentation: README previously said **UNLICENSED** — updated on PR #17 (see §3).
- No stale/contradictory instructions found in audited docs; development setup docs match scripts/engines.

## 3. Remediation executed this task

| Change | Branch / PR | Evidence |
|---|---|---|
| MIT license: root `LICENSE` (standard text, © 2026 MyFajr), `package.json` license `MIT`, README License section aligned | `task/mit-license-2esds-owner-audit-02` → [PR #17](https://github.com/MyFajr/2esds/pull/17) | CI 47720659353 SUCCESS; `npm run validate` OK; no third-party vendored code found; no release/tag changes |
| B6/C6 dependency remediation (§ above) | `task/dev-deps-remediation-2esds-owner-audit-02` → [PR #18](https://github.com/MyFajr/2esds/pull/18) | 0 vulnerabilities (full + prod trees); check:full EXIT 0 / 428 tests; CI 47721093831 SUCCESS |
| R7 popout-window safety: cross-window `instanceOf`, `activeDocument` scoping, guarded destructive button (`requireApiVersion("1.13.0")` → `setDestructive()`), window-scoped debounce timers, popout-aware `onunload` document sweep | `task/popout-safety-obsidianmd-2esds-owner-audit-02` → [PR #19](https://github.com/MyFajr/2esds/pull/19) (stack on #18) | CI 47749364441 SUCCESS; independent re-verification 2026-12-07: local `npm ci` + `npm run check:full` EXIT 0 / 440 tests; final popout confirmation on host folds into R3 |
| R8 test hardening: double-dispose idempotency suite + ZIP entry-name fuzz suite (minimal STORE-only ZIP writer; `..`/absolute/backslash/unicode); 428 → 440 tests | `task/test-hardening-2esds-owner-audit-02` → [PR #20](https://github.com/MyFajr/2esds/pull/20) (stack on #19) | CI 47749377347 SUCCESS |
| R9 setup doc: npm 10.9.9 arborist bug + npm-11 lockfile workflow note in `docs/development/setup.md` | `task/setup-doc-npm-lockfile-2esds-owner-audit-02` → [PR #21](https://github.com/MyFajr/2esds/pull/21) (stack on #20) | CI 47749390974 SUCCESS |
| Canonical context reconciliation: ADR-002 ACCEPTED; B1/B6/C6/B2 status updates; audit links | TZ documents (this package) | readback recorded in CONTEXT_CHANGELOG |

## 4. Defects found → disposition

| # | Finding | Severity | Disposition |
|---|---|---|---|
| 1 | npm audit: 2 critical + 8 moderate in dev chain | P1 | **Fixed** on PR #18 (0 vulnerabilities, gate green); closes on merge |
| 2 | No LICENSE / `UNLICENSED` blocks community submission | P1 | **Fixed** on PR #17 per owner §1.1 (MIT); closes on merge |
| 3 | ADR-002 status contradiction (file ACCEPTED vs historical PROPOSED text) | P2 | **Reconciled** to ACCEPTED in canonical context per owner §1.3 |
| 4 | 16 eslint warnings from obsidianmd 0.6.0 (popout-window `instanceof`/`document` hints, deprecated `setWarning`) | P3 | **Fixed at code level** on [PR #19](https://github.com/MyFajr/2esds/pull/19) (CI SUCCESS); final popout-window behavior confirmation on host folds into R3 |
| 5 | Desktop/Android runtime QA, a11y host QA, perf measurement | P2 | **BLOCKED (owner host/device)** — exact checklists in backlog R3–R6 |
| 6 | `register-actions.ts` size / plugin.ts nullable fields | P3 | Documented architecture notes; no defect; refactor not justified now |

## 5. Readback and publication

This report, the matrix, the backlog, CURRENT_CONTEXT, the register and CONTEXT_CHANGELOG are published to `MyFajr/TZ` main; blob SHAs verified via `gh api` readback and recorded in `CONTEXT_CHANGELOG.md` (see §8 of the ТЗ procedure). Final TZ commit SHA and per-file blob SHAs are listed in the changelog checkpoint entry.

**Final task status: PARTIALLY COMPLETE — all environment-executable work done and verified; remaining items are owner host/device checks (R3–R6) and PR merges (owner/next-step).**

> Superseded status note (2026-12-07, later the same day): the "PR merges (owner/next-step)" clause is superseded by §6 and §7 below — PRs #17–#21 are merged; six open Dependabot PRs (#1, #2, #5, #6, #7, #9) are reviewed, all remain OPEN and none is merge-authorized. R3–R6 remain the only genuine owner host/device block.


## 6. Post-merge correction and follow-up repository audit (2026-12-07)

The earlier audit baseline and remediation PR evidence remain historical. On final merged product HEAD `052f647921a037ca94ae0654562bd43726296f8a`, the post-merge report records fresh npm audit 0/0, `npm ci` clean, 57 test files / 440 tests, build/package validation, synthetic ZIP smoke, migration 10/10 and recovery 24/24. See [POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md](POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md) §§6.1–6.4.

A fresh GitHub review also found six open Dependabot PRs #1, #2, #5, #6, #7 and #9. PR #5 fails lint with ESLint 10 incompatibilities; PR #6 fails npm ci due TypeScript 7 conflicting with typescript-eslint peer range. PR #1/#2 have only older CI runs; #7/#9 have green PR-head CI but remain unmerged. Detailed head SHAs, run IDs and required review are in [TZ_2ESDS_FOLLOWUP_OPEN_PR_AND_EVIDENCE_RECONCILIATION_04.md](TZ_2ESDS_FOLLOWUP_OPEN_PR_AND_EVIDENCE_RECONCILIATION_04.md). No future PR is authorized for merge.

R3–R6 remain real-host/device gates. Historical sections above are not silently rewritten; this section is the current post-merge supplement.

## 7. Follow-up PR review and reconciliation executed (2026-12-07, current supplement)

This section is the authoritative current supplement to §5 and §6. Full evidence: [FOLLOWUP_PR_REVIEW_AND_EVIDENCE_RECONCILIATION_REPORT_2026-12-07.md](FOLLOWUP_PR_REVIEW_AND_EVIDENCE_RECONCILIATION_REPORT_2026-12-07.md).

- All six open Dependabot PRs (#1, #2, #5, #6, #7, #9) were reviewed from GitHub diffs and CI logs. All six remain OPEN; none is merged; the historical 55 files / 428 tests figures above are preserved as PR-branch (pre-merge) evidence. The current final-HEAD figures are 57 test files / 440 tests with fresh `npm audit` 0/0 (full and production trees) on HEAD `052f647921a037ca94ae0654562bd43726296f8a` (CI [47750591800](https://github.com/MyFajr/2esds/actions/runs/47750591800) SUCCESS).
- PR #5 (ESLint 10): CI run 47750791379 FAILURE reproduced locally at exact head `cf1520d0` — same 6 `no-useless-assignment` errors; `eslint-plugin-react` latest 7.37.5 still declares ESLint peer only up to `^9.7`; `@microsoft/eslint-plugin-sdl` and `eslint-plugin-import` also cap at `^9`. No compatible upstream chain exists → **defer major, keep ESLint 9.39.5**, no rule suppression, no peer forcing, no source edits.
- PR #6 (TypeScript 7): CI run 47750794220 FAILURE reproduced locally at exact head `b8dd4348` — identical `npm ci` ERESOLVE; latest `typescript-eslint` 8.74.0 caps TypeScript at `<6.1.0` and `eslint-plugin-obsidianmd` pins `typescript-eslint ^8.35.1` → **defer major, keep TypeScript 5.8.3**, no `--force`/`--legacy-peer-deps`.
- PR #7 (Vitest 5) and PR #9 (@types/node 26): full local gates at exact heads — `npm ci` clean, audit 0/0 (full + prod), `check:full` EXIT 0 / 57 files / 440 tests; lockfile deltas strictly scoped to the declared toolchain; both **remain OPEN for owner decision** (green CI is not merge authorization; @types/node 26 also carries a types-ahead-of-runtime caveat vs `.nvmrc` 24.23.0).
- PR #1/#2 (setup-node v7, checkout v7): workflow-only single-line diffs; v7 requirements (node24 runtime, runner ≥ 2.327.1, `allow-unsafe-pr-checkout` limited to `pull_request_target`/`workflow_run`) assessed compatible with this workflow; no material risk; `@dependabot rebase` requested to refresh against base `052f6479` and rerun CI; both remain OPEN.
- R13 closed at review level; R14 closed at document level (this package). R3–R6 remain NOT VERIFIED / NOT MEASURED pending real host/device evidence.
