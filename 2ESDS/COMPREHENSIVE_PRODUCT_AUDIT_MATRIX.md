# COMPREHENSIVE PRODUCT AUDIT MATRIX — 2ESDS

- **Task ID:** 2ESDS-OWNER-COMPREHENSIVE-AUDIT-02
- **Date:** 2026-12-07
- **Baseline:** MyFajr/2esds `foundation/phase-1-project-foundation` @ `427689db308ea70772d24e8c976bd7d477f9d648` (read-only)
- **Detail report:** [COMPREHENSIVE_PRODUCT_AUDIT_REPORT.md](COMPREHENSIVE_PRODUCT_AUDIT_REPORT.md) · **Backlog:** [COMPREHENSIVE_PRODUCT_REMEDIATION_BACKLOG.md](COMPREHENSIVE_PRODUCT_REMEDIATION_BACKLOG.md)
- Statuses: VERIFIED | PARTIAL | NOT VERIFIED | NOT IMPLEMENTED | NOT APPLICABLE | BLOCKED | NOT MEASURED
- Verification levels are kept distinct: **code-level** (source+tests here), **host-level** (real Obsidian Desktop), **device-level** (Android).

## A. Architecture, modularity, extensibility

| Requirement | Code / evidence | Tests | Status | Next step |
|---|---|---|---|---|
| No circular dependencies | `npx madge --circular --extensions ts src` → none, 68 files | — | VERIFIED (code) | — |
| Layered direction `main→app→features→core`, Obsidian behind adapters | only 5 files import `obsidian` (`plugin.ts`, 2 view adapters, `package-file-io.ts`, `esds-main-view.ts`) | architecture docs `docs/architecture/` | VERIFIED (code) | — |
| Composition root & lifecycle ownership | `src/app/lifecycle/plugin.ts` constructs all services; `libraryLoadOk` gates persistence | `tests/engines-and-session.test.ts` | VERIFIED (code) | — |
| No hidden global state / service locator | sweep: no module-level mutable singletons in features/core | — | VERIFIED (code) | — |
| Duplication of rules/IDs/validators | single canonical registry (`canonical-registry.ts`, 121 IDs), single validators reused by repo+package-format | registry tests | VERIFIED (code) | — |
| Extension points without premature abstraction | repository ports, capability probe in StylingController | seams tests (`catalog-query-seam.test.ts`) | VERIFIED (code) | — |
| Typed errors / cancellation / concurrency | typed results at IO boundaries; debounce cancellation; journal | operation-journal, search-debounce tests | VERIFIED (code) | — |
| Module size justified | `register-actions.ts` ~2500 lines — cohesive router; noted, not a defect | — | PARTIAL (note) | optional split — backlog R8 |

## B. Obsidian API correctness and compatibility

| Requirement | Code / evidence | Tests | Status | Next step |
|---|---|---|---|---|
| Public API only | official `eslint-plugin-obsidianmd` ruleset: 0 errors | lint in CI | VERIFIED (code) | — |
| API inventory concentrated | 5 platform files; adapters isolate post-processor / editor extension / view / IO | adapter tests (`aud007-view-renderer.test.ts`, package-file-io tests) | VERIFIED (code) | — |
| minAppVersion 1.5.0 justified | manifest 1.5.0; API usage consistent (post-processor, extensions, workspace) | — | PARTIAL | host-level confirmation — R3 |
| Reading/Live Preview contract | registerReadingViewProcessor + live-preview leaf handler | `aud007-view-renderer.test.ts` | VERIFIED (code) / host NOT VERIFIED | R3 |
| Popout-window safety | 16 informational warnings (prefer-instanceof ×4, prefer-active-doc ×3, setWarning deprecation ×2, other) after plugin 0.6.0 upgrade | lint (warnings, not failures) | PARTIAL | R7 fix + host verification |
| Null/stale/renamed-file handling | adapters guard null data/stale cache; typed IO failures | negative tests | VERIFIED (code) | — |

## C. Lifecycle, resource ownership, cleanup

| Requirement | Code / evidence | Tests | Status | Next step |
|---|---|---|---|---|
| Unload cleanup (DOM roots, listeners, extensions) | `onunload` `plugin.ts:281–300`: `clearAllEsdsRoots`, persist, deactivate, null all owners | engines-and-session tests | VERIFIED (code) | — |
| Obsidian-managed registration | registerEvent/registerEditorExtension/registerMarkdownPostProcessor in adapters | — | VERIFIED (code) | — |
| No orphaned timers/observers | only `search-debounce` (cancellable) + `view.setTimeout` for URL revoke (view-owned); 0 `setInterval` | debounce tests | VERIFIED (code) | — |
| Repeated enable/disable, double dispose | null-guards + re-registration on load | — | PARTIAL | double-dispose property test — R8 |
| Async completing after owner destroyed | view-owned setTimeout only; import journal supports resume | operation-journal tests | PARTIAL | host-level race tests — R6 |

## D. Security, privacy, supply chain

| Requirement | Code / evidence | Tests | Status | Next step |
|---|---|---|---|---|
| Safe DOM (no innerHTML/outerHTML/insertAdjacentHTML) | sweep = 0 hits | — | VERIFIED (code) | — |
| No eval / child_process / process / Buffer in src | sweep = 0 hits | — | VERIFIED (code) | — |
| No network/telemetry/remote assets | sweep (`fetch(`/`XMLHttpRequest`/`requestUrl`) = 0 | — | VERIFIED (code) | — |
| ZIP Slip / path traversal | `zip-container.ts:287–293` rejects absolute, backslash, `..`/`.`/empty segments | package-format/zip negative tests | VERIFIED (code) | — |
| Resource exhaustion (zip bombs, size caps) | declared-size enforcement during incremental inflate; entry count/size caps per ZIP policy | package-format tests | VERIFIED (code) | — |
| No secrets in source/fixtures | sweep; no credentials | — | VERIFIED | — |
| Dependency vulnerabilities | baseline `427689db`: 10 (2 critical, 8 moderate) → **PR #18: 0** (`npm audit` and `--omit=dev`) | check:full EXIT 0; CI 47721093831 | VERIFIED on PR #18 | merge (owner/next step) |
| Lockfile integrity/provenance | lockfile regenerated deterministically (npm 11; npm 10.9.9 arborist bug documented), `npm ci` verified | CI | VERIFIED | — |
| Third-party notices | no vendored code; MIT applies to project code only (README states) | — | VERIFIED | — |

## E. Data integrity, persistence, migration, recovery

| Requirement | Code / evidence | Tests | Status | Next step |
|---|---|---|---|---|
| Schema versioning + migrations | `schemaVersion` validation; `migrations.ts` chain applied in backup/restore/import | migration tests | VERIFIED (code) | — |
| Malformed/corrupt data handling | typed parse results (`JSON_PARSE`, `SHAPE`, …) | json-library-io, package-format negative tests | VERIFIED (code) | — |
| Atomicity / interrupted writes | startup `recoverInterruptedImport`; operation journal | operation-journal tests | PARTIAL | host kill-during-write matrix — R6 |
| Durable activity history / undo/redo / object versions | verified same day on same baseline (remainder audit): handlers `register-actions.ts:2349/2436/2456/2481`, `undoLast/redoNext` `library-repository.ts:78–79`, retention `:327–347` | aud008 18, aud009 12, stage7-undo-redo 9, stage7-object-versions 10 | VERIFIED (code) | — |
| Import/export round trip | package-format validation + round-trip tests | package-format, plugin-data-adapter tests | VERIFIED (code) | — |
| No user Markdown mutation outside approved actions | styling via render layer, not note edits | styling-controller tests | VERIFIED (code) | — |
| Concurrent operations/races | journal + confirmed-guard | unit-level | PARTIAL | host/device races — R6 |

## F. Performance, scalability, memory

| Requirement | Evidence | Status | Next step |
|---|---|---|---|
| Startup/onload cost | — | NOT MEASURED | R6 procedure (host) |
| Render/update costs, large notes/spans | — | NOT MEASURED | R6 |
| Library growth, search/filter/bulk | code: debounce, pagination, bounded stacks | NOT MEASURED | R6 |
| Memory across cycles | — | NOT MEASURED | R6 |
| Android low-memory | — | NOT MEASURED | R6 (device) |

## G. UI, interaction, accessibility

| Requirement | Code / evidence | Status | Next step |
|---|---|---|---|
| Empty/loading/error/partial states | navigation + package IO flows | VERIFIED (code) | — |
| Destructive action confirmation | confirmed-guard in durable ops (readback verified) | VERIFIED (code) | — |
| No false success | durable writes verified by read-back before success | aud008/009 tests | VERIFIED (code) |
| Accessible names/roles | `aria-label`/`aria-labelledby` in shared components (`components.ts:97,261`; 11 aria sites) | PARTIAL | full a11y pass — R5 |
| Keyboard/focus/contrast/touch | — | NOT VERIFIED | R5 (host) |
| Visual contracts unchanged | both PR diffs touch none of the 30 IDs/Palette/Background/callout contracts | VERIFIED | — |

## H. Desktop / Android / platform compatibility

| Requirement | Evidence | Status | Next step |
|---|---|---|---|
| `isDesktopOnly:false` justified | 0 Node/Electron constructs in `src/`; web-standard `DecompressionStream` | VERIFIED (code) | — |
| Desktop runtime | — | NOT VERIFIED | R3 (isolated temp vault) |
| Android runtime | — | NOT VERIFIED | R4 (device) |
| Suspend/resume, low-memory | — | NOT VERIFIED | R4 |

## I. Error handling, resilience, observability

| Requirement | Evidence | Status | Next step |
|---|---|---|---|
| Typed errors at boundaries | `{ok:false,code,message}` machine codes | VERIFIED (code) | — |
| No swallowed exceptions | audited bare catches return typed failures (`json-library-io.ts:34`, zip-container rethrows) | VERIFIED (code) | — |
| Local-only diagnostics | diagnostics copy-report is local; no telemetry | VERIFIED (code) | — |
| Recovery guidance | startup recovery + journal | VERIFIED (code) | — |
| Negative-path tests | persistence negative suites | VERIFIED | host kill-scenarios — R6 |

## J. Automated test quality

| Requirement | Evidence | Status | Next step |
|---|---|---|---|
| Full suite green after remediation | 55 files / 428 tests PASS on vitest 4.1.12 (PR #18); also PASS on baseline vitest 3.2.4 | VERIFIED | — |
| Behavior-based assertions | AUD-006–009 suites assert state transitions + durable read-back | VERIFIED | — |
| Negative tests for IO | malformed/corrupt suites | VERIFIED | — |
| Property/fuzz for ZIP parser | absent | PARTIAL | R8 (proportionate) |
| Real Obsidian runtime tests | absent (host) | BLOCKED | R3 |
| CI parity with local gate | workflow runs check:full equivalents; both PR CIs SUCCESS (47720659353, 47721093831) | VERIFIED | — |

## K. Documentation and maintainability

| Requirement | Evidence | Status | Next step |
|---|---|---|---|
| Docs match code | README layering matches `src/` layout; setup docs match scripts/engines | VERIFIED | — |
| One canonical definition per contract | single registry; ADR-002 single file in code repo | VERIFIED | — |
| ADR-002 status reconciled | code ADR: ACCEPTED (Task 32 addendum 2026-12-06); canonical context updated to ACCEPTED this task | VERIFIED | — |
| License docs | README updated on PR #17 | VERIFIED on PR #17 | merge |
| No stale contradictions | audited docs consistent with `427689db` + remainder audit | VERIFIED | — |

## Invariants check (ТЗ §4)

30 semantic IDs / 5 groups unchanged — VERIFIED (no diffs touch registry). Palette/Background separate — VERIFIED. No Light/Dark coupling — VERIFIED. No table cell/row/col fills — VERIFIED. 32 decorative callouts not implemented — VERIFIED. `:::` not used — VERIFIED. 12 native callout types unchanged — VERIFIED. No user Markdown mutation outside approved actions — VERIFIED. No vault/`data.json` access — VERIFIED (isolated environment, no vault present). No new product scope — VERIFIED. No runtime QA claimed without host evidence — VERIFIED (NOT VERIFIED kept). Release work excluded — VERIFIED.


## L. Post-merge status and open dependency PR review — 2026-12-07

**Current product baseline:** `foundation/phase-1-project-foundation` @ `052f647921a037ca94ae0654562bd43726296f8a`. This is distinct from the historical audit baseline `427689db` retained in sections above.

### L1. Final-head verification

- `npm ci`: EXIT 0.
- `npm audit`: 0 vulnerabilities in full tree and production-only tree.
- `npm run check:full`: EXIT 0; 57 test files / 440 tests.
- Production build and four-artifact SHA-256 inventory: verified.
- Synthetic isolated ZIP extraction/path safety smoke: PASS; actual Obsidian load/unload remains R3.
- Migration matrix: 10/10 synthetic PASS.
- Backup/restore/recovery matrix: 24/24 synthetic PASS.
- Post-merge product CI: [47750591800](https://github.com/MyFajr/2esds/actions/runs/47750591800) SUCCESS.
- Detailed evidence: [POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md](POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md) §§6.1–6.4.

### L2. Open Dependabot PRs

| PR | Change | CI | Classification |
|---|---|---|---|
| [#1](https://github.com/MyFajr/2esds/pull/1) | setup-node 4→7 | 46668832892 SUCCESS, stale | refresh/retest |
| [#2](https://github.com/MyFajr/2esds/pull/2) | checkout 4→7 | 46668828773 SUCCESS, stale | refresh/retest |
| [#5](https://github.com/MyFajr/2esds/pull/5) | ESLint 9→10 | 47750791379 FAILURE | peer compatibility + lint failures |
| [#6](https://github.com/MyFajr/2esds/pull/6) | TypeScript 5.8→7 | 47750794220 FAILURE | npm ERESOLVE / typescript-eslint peer range |
| [#7](https://github.com/MyFajr/2esds/pull/7) | Vitest 4→5 | 47750792734 SUCCESS | full review required |
| [#9](https://github.com/MyFajr/2esds/pull/9) | @types/node 22→26 | 47750794445 SUCCESS | full review required |

No future PR is authorized for automatic merge. R3–R6 remain NOT VERIFIED / NOT MEASURED until real host/device evidence.

### L3. Historical rows requiring reconciliation

The pre-merge matrix rows stating 55 files / 428 tests, ZIP fuzz absent/PARTIAL, license awaiting merge, or PR CI-only verification must not remain the active verdict. Preserve historical baseline context, but append corrected post-merge status with exact commit and evidence. Sections F, G, H and J remain subject to R3–R6 where host/device evidence is explicitly absent.

### L4. Corrected post-merge rows (authoritative; historical rows above preserved as baseline `427689db` / PR-branch evidence)

| Historical row | Corrected status on merged HEAD `052f647` (2026-12-07) | Evidence |
|---|---|---|
| §J "Full suite green after remediation — 55 files / 428 tests" (PR #18 branch) | Final-HEAD gate: **57 test files / 440 tests PASS**; fresh `npm audit` **0 vulnerabilities** on both full and production trees; `npm ci` clean | post-merge CI [47750591800](https://github.com/MyFajr/2esds/actions/runs/47750591800) SUCCESS; [POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md §6.1](POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md) |
| §J "Property/fuzz for ZIP parser — absent, PARTIAL" | **ZIP entry-name fuzz suite PRESENT and PASSING** (merged via PR #20, commit `c4df61c`; part of the 440 tests) | [POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md §6.1](POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md); matrix §L1 |
| §K "License docs — VERIFIED on PR #17, next step merge" | **License docs VERIFIED on merged default HEAD**: root LICENSE (MIT), package.json `MIT`, GitHub repository SPDX MIT | merge commit `012e51b`; readback in [POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md](POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md) |
| §D "Dependency vulnerabilities — VERIFIED on PR #18, next step merge" | **VERIFIED on merged default HEAD**: fresh audit 0/0 (full + prod) on `052f6479` | CI [47750591800](https://github.com/MyFajr/2esds/actions/runs/47750591800) SUCCESS |
| §B "Popout-window safety — PARTIAL, R7 fix + host verification" | Code fix MERGED (PR #19, commit `354faa3`); lint warnings resolved at code level; real popout behavior confirmation remains R3 | [POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md](POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md); register §H/§I |
| §C "Repeated enable/disable, double dispose — PARTIAL, R8" | Double-dispose idempotency property test MERGED (PR #20, part of 440 tests); host-level lifecycle cycles remain R6 | PR #20 CI 47749377347 SUCCESS; final-HEAD gate |
| §J "CI parity — both PR CIs SUCCESS (47720659353, 47721093831)" | Superseded by final-HEAD CI [47750591800](https://github.com/MyFajr/2esds/actions/runs/47750591800) SUCCESS plus per-PR-head runs in §L5 | this matrix §L1/§L5 |

The historical audit baseline `427689db` in sections A–K is retained unchanged as historical evidence; this §L4 (with §L1) is the distinct post-merge verification record for `052f6479`.

### L5. Open Dependabot PR review executed (2026-12-07) — supersedes the "full review required" classifications in L2

Full evidence per PR: [FOLLOWUP_PR_REVIEW_AND_EVIDENCE_RECONCILIATION_REPORT_2026-12-07.md](FOLLOWUP_PR_REVIEW_AND_EVIDENCE_RECONCILIATION_REPORT_2026-12-07.md).

| PR | Review outcome (exact heads, CI and local reproduction) | Decision |
|---|---|---|
| #1 setup-node v7 | node24 runtime, runner ≥ 2.327.1, no `pull_request_target` — compatible; base was stale (`cede5955`) → **rebased onto `052f6479`, new head `e3087aa2`, refreshed CI run [47753549504](https://github.com/MyFajr/2esds/actions/runs/47753549504) SUCCESS** | `@dependabot rebase` (comment 7472337712); OPEN for owner |
| #2 checkout v7 | same assessment; `allow-unsafe-pr-checkout` change irrelevant to this workflow → **rebased onto `052f6479`, new head `1600be9a`, refreshed CI run [47753549764](https://github.com/MyFajr/2esds/actions/runs/47753549764) SUCCESS** | `@dependabot rebase` (comment 7472338111); OPEN for owner |
| #5 ESLint 10 | head `cf1520d0`; CI 47750791379 FAILURE reproduced locally — same 6 `no-useless-assignment` errors; `eslint-plugin-react` 7.37.5 peer caps at `^9.7`; sdl/import plugins cap at `^9` | **DEFER major; keep ESLint 9.39.5**; no suppression/peer forcing/source edits; OPEN for owner |
| #6 TypeScript 7 | head `b8dd4348`; CI 47750794220 FAILURE reproduced locally — identical ERESOLVE; `typescript-eslint` latest caps `<6.1.0`; obsidianmd pins `typescript-eslint ^8.35.1` | **DEFER major; keep TypeScript 5.8.3**; OPEN for owner |
| #7 Vitest 5 | head `2ded12be`; CI 47750792734 SUCCESS; local gate at exact head: audit 0/0, `check:full` EXIT 0 / 57 files / 440 tests; lockfile delta strictly Vitest-toolchain (7 changed / 2 added / 11 removed, 0 runtime deps); engines compatible with Node 22/24 | Verified green; **OPEN for owner decision** (not merge-authorized) |
| #9 @types/node 26 | head `abb76c60`; CI 47750794445 SUCCESS; local gate at exact head: audit 0/0, `check:full` EXIT 0 / 57 files / 440 tests; lockfile delta exactly 2 entries; caveat: types major 26 ahead of `.nvmrc` runtime 24 | Verified green with alignment caveat; **OPEN for owner decision** |

No PR in this table is merge-authorized. R3–R6 remain NOT VERIFIED / NOT MEASURED.
