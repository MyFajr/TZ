# 2ESDS — POST-MERGE VALIDATION AND REMAINING WORK

**Date:** 2026-12-07  
**Task:** 2ESDS-OWNER-COMPREHENSIVE-AUDIT-02 / Addendum C  
**Repositories:** [MyFajr/2esds](https://github.com/MyFajr/2esds) · [MyFajr/TZ](https://github.com/MyFajr/TZ)

## 1. Verified merge result

The owner explicitly authorized merging the existing remediation PR stack. All five PRs were merged with squash; GitHub readback confirms state=closed and merged=true:

| PR | Scope | Merge commit |
|---|---|---|
| [#18](https://github.com/MyFajr/2esds/pull/18) | Dependency remediation | 304ab00deb6f94d4ecc4e20e521dfba70648ed12 |
| [#17](https://github.com/MyFajr/2esds/pull/17) | MIT license | 012e51b9148c92a3dc4e9bd33dfba64d616925ea |
| [#19](https://github.com/MyFajr/2esds/pull/19) | Popout-window safety | 354faa33fa7a348ae7f43fa8dbcc54c18da180a4 |
| [#20](https://github.com/MyFajr/2esds/pull/20) | Double-dispose + ZIP fuzz tests | c4df61c99eab6c6ab4d25fd33231647ca23e55da |
| [#21](https://github.com/MyFajr/2esds/pull/21) | npm setup documentation | 052f647921a037ca94ae0654562bd43726296f8a |

**Default branch:** foundation/phase-1-project-foundation  
**Verified HEAD:** 052f647921a037ca94ae0654562bd43726296f8a  
**Post-merge CI:** [run 47750591800](https://github.com/MyFajr/2esds/actions/runs/47750591800) — SUCCESS on the exact HEAD above.

## 2. Read-only GitHub metadata checks

- Repository SPDX license: MIT.
- Default-branch package.json: license=MIT, version=0.1.0.
- manifest.json: id=2esds, version=0.1.0, minAppVersion=1.5.0, isDesktopOnly=false.
- versions.json: 0.1.0 → 1.5.0.

These metadata checks do not replace a fresh dependency audit, exact-HEAD clean install, ZIP inventory or isolated installation.

## 3. What is complete

- Existing PRs #17–#21 are merged.
- Post-merge CI quality gate on the resulting default HEAD succeeded.
- GitHub reports MIT; package and manifest metadata read back from the default branch.
- The existing audit's code-level findings remain historical evidence on baseline 427689db; they must be reconciled against merged HEAD before being promoted to current verified status.
- The owner's personal vault, notes, installed plugin, actual data.json and Obsidian settings were not accessed or changed.

## 4. What remains

| ID | Area | Status after merge | Required closure |
|---|---|---|---|
| R3 | Obsidian Desktop runtime | NOT VERIFIED | Real isolated-vault run, including Reading/Live Preview, lifecycle and popout |
| R4 | Android runtime | NOT VERIFIED | Real Android device or genuine Android emulator run |
| R5 | Accessibility | NOT VERIFIED | Keyboard, focus, screen reader, contrast, touch and scaling host checks |
| R6 | Performance / failure injection | NOT MEASURED | Reproducible host/device measurements and recovery matrix |
| R10 | Production ZIP / isolated installation | VERIFIED at code/build level on merged HEAD (2026-12-07); real Obsidian-host load/unload remains R3 | Exact artifact provenance, inventory/hash and isolated install smoke |
| R11 | Upgrade/migration compatibility | VERIFIED at synthetic/code level on merged HEAD (2026-12-07) | Supported version/schema matrix, synthetic preservation and fault-injection tests |
| R12 | Rollback/downgrade/recovery | VERIFIED at synthetic/code level on merged HEAD (2026-12-07); real binary downgrade of an older plugin build remains untestable without old artifacts | Synthetic downgrade, restore, interruption and re-upgrade scenarios |

Also required immediately: fresh npm ci, npm audit (full and production trees) and npm run check:full on exact HEAD 052f647. The post-merge CI is green, but a separate fresh dependency audit on the final HEAD has not yet been evidenced in this checkpoint.

## 5. Recursive next actions

Executed 2026-12-07 — see §6 below; final status in §7.

## 6. Post-merge validation executed (2026-12-07, executor)

Environment: Node v22.23.5, npm 10.9.9, clean `npm ci` from lockfile (lockfileVersion 3, generated with npm 11 per [PR #21](https://github.com/MyFajr/2esds/pull/21)). All fixtures synthetic and isolated; no real vault, user notes, installed plugin, `data.json` or Obsidian settings accessed.

### 6.1 Fresh dependency audit and quality gate on exact HEAD 052f647

- `npm ci`: EXIT 0, "found 0 vulnerabilities".
- `npm audit --json` (full tree): EXIT 0, `{info:0, low:0, moderate:0, high:0, critical:0, total:0}`.
- `npm audit --omit=dev --json` (production tree): EXIT 0, same zero counters.
- `npm run check:full`: EXIT 0; vitest **57 test files / 440 tests passed**; production build OK; `validate-package.mjs` → "Package OK: 2esds@0.1.0 (minApp 1.5.0)".
- B6/C6 closure criteria ("npm audit = 0 on default branch; gate green") are now evidenced on the final merged default HEAD, not only on the PR branch.

### 6.2 R10 — production build, artifact inventory, isolated install smoke

`npm run build` (esbuild production) EXIT 0. Inventory of the four produced artifacts, built from source at HEAD `052f647` (they are newer than the published 0.1.0 release assets because PRs #17–#21 changed code; no re-release was made — release domain excluded):

| Artifact | Bytes | SHA-256 | git blob SHA |
|---|---|---|---|
| main.js | 417351 | 5634a5b93f75a50428d2c510eb92c1fb3e8552896c51526d9ed03783a2d7e9cf | ffe024a3feacb61c4dafb2d52a0cece421263deb |
| manifest.json | 374 | 69e2e206e984b34148f538062636779707bd373ae674dad074adf5c13cbab28b | 2cc8533ec6ebf5f260f37cf88343d65baa8e6b00 |
| styles.css | 6176 | d147210353996e3ca4da08c89418c0a01ccafd4836078cfac0e2d480a947158c | 93862b84bcdeac9881309885036c7a31f7b29c2f |
| versions.json | 22 | 0c728dbae6a74d8eb6514f17f74083179337c31f15c9b554cacd13a7246dff30 | 3c0826560963b580445d9527a4c1b0eeb1055f94 |

- manifest.json: id=2esds, version=0.1.0, minAppVersion=1.5.0, isDesktopOnly=false, author=MyFajr; versions.json: `{"0.1.0": "1.5.0"}` — consistent.
- Bundle audit of main.js: the only `require()` target is `obsidian` (3 occurrences); zero matches for `XMLHttpRequest`, `fetch(`, `WebSocket`, `eval(`, `new Function`, `innerHTML`, `document.write`.
- Isolated install smoke (synthetic temp directory only): a ZIP containing exactly the four artifacts (80927 bytes, SHA-256 `1bfaf365fbcf48d0e671c40ac664ad012caede8d24332ad0d0e387b475861d99`) was created, checked for path-traversal entries (none), extracted into a synthetic `<tmp-vault>/.obsidian/plugins/2esds/` layout; all four extracted SHA-256 values matched the build outputs; installed manifest/versions.json parsed and matched. **PASS.** Actual in-host load/unload/reload in Obsidian remains R3 (owner/real-host gated).

### 6.3 R11 — upgrade/migration matrix (synthetic, 10/10 PASS)

Exercised `migrateSnapshot` (`src/features/persistence/migrations.ts`, chain `2026-12-04-normalize-meta` → `2026-12-06-library-schema-v2`, CURRENT_SCHEMA_VERSION=2) with synthetic snapshots:

1. v0 → v2: both chain steps applied in order, `schemaVersion=2`.
2. v0 → v2: record fields normalized (`favorite=false` default).
3. v1 → v2: single step applied, trash/preferences/activity handling intact.
4. v2 identity: no migrations applied.
5. schemaVersion 3 on v2 runtime → rejected `SCHEMA_TOO_NEW` (forward-compatibility guard).
6. schemaVersion 99 → rejected `SCHEMA_TOO_NEW`.
7. Unknown future fields preserved through v0 → v2 (no silent data loss).
8. Non-string tags filtered during normalization, string tags kept.
9. v1 trashed records derive `trashRecords` with provenance fields.
10. v2 snapshot with existing `trashRecords` passed through untouched.

Complemented by the in-repo suites (part of the 440): `tests/unit/persistence/migrations.test.ts`, `plugin-data-adapter.test.ts`, `startup-recovery.test.ts`, `json-library-io.test.ts`. **PASS.**

### 6.4 R12 — rollback/downgrade/recovery matrix (synthetic, 24/24 PASS)

Exercised `backup-restore.ts`, `json-library-io.ts`, `operation-journal.ts`, `library-repository.ts`:

- Backup → destructive edit → `restoreBackup` replace: full record recovery, palette readable.
- Delete of non-empty category correctly refused (`NOT_EMPTY`), then `uncategorized` policy succeeds; restore replace recovers everything.
- Restore into non-empty library in `merge` mode: existing + backup records coexist.
- Tampered backup (snapshot diverging from integrity-verified package) rejected with `BACKUP_SNAPSHOT_MISMATCH`.
- Non-ESDS artifact rejected (`KIND`).
- Legacy v1 snapshot via `createBackupFromSnapshot`: package migrated to v2, exact pre-migration snapshot retained; restore of that v1 backup lands on v2.
- Future-schema backup package rejected (`SCHEMA_TOO_NEW`); direct `importSnapshot` with future schema rejected too — unsafe downgrade/newer-data refusal enforced at three layers (`migrateSnapshot`, `parseSnapshot`, `importSnapshot`).
- `parseSnapshot`: invalid JSON, future schema, v2-with-missing-mandatory-fields (`SCHEMA_V2_FIELDS`) all rejected; live-repo serialize/parse round trip lossless.
- `atomicWriteText`: failed rename leaves target file intact and removes temp residue; success path swaps content atomically, no `.tmp` residue.
- `OperationJournal`: incomplete entries flagged; restart `failIncomplete` marks started → failed (no blind retry); rolled-back import intent resumable via `latestResumableImport`; `hydrate` filters invalid entries, continues sequence, caps size.

Complemented by `tests/unit/persistence/backup-restore.test.ts`, `operation-journal.test.ts`, `startup-recovery.test.ts` (part of the 440). **PASS.**

### 6.5 Honest limits remaining

- Real Obsidian Desktop host load/unload/reload, Reading/Live Preview behavior, popout, import/export in-host → R3 NOT VERIFIED (owner/real-host gated).
- Android runtime → R4 NOT VERIFIED; accessibility host checks → R5 NOT VERIFIED; performance/failure-injection measurements → R6 NOT MEASURED.
- Downgrade to a genuinely older plugin binary cannot be exercised without old build artifacts; the product's protection (refusing newer-than-runtime data) is verified at all three read layers above.

## 7. Recursive next actions (status)

The active task [TZ_OWNER_AUTHORIZED_COMPREHENSIVE_PRODUCT_AUDIT_AND_REMEDIATION.md](TZ_OWNER_AUTHORIZED_COMPREHENSIVE_PRODUCT_AUDIT_AND_REMEDIATION.md) contains Addendum C. Independent executor-runnable work on merged HEAD is complete as of 2026-12-07 (§6). Remaining items require a real Obsidian host or device: R3 Desktop runtime, R4 Android runtime, R5 accessibility, R6 performance/failure-injection.

The one-time merge authorization applied only to PRs #17–#21. Future PRs must remain open unless separately authorized. No new release, tags, Stage 5–7 implementation, production parser/CM6, semantic contract changes or user-vault access are authorized.

## 8. Follow-up audit — open PRs and document consistency (2026-12-07)

A fresh GitHub repository review after the post-merge validation found six additional open Dependabot PRs. These were not included in the previous "only R3–R6 remain" conclusion:

| PR | Update | Head SHA | CI | Result |
|---|---|---|---|---|
| [#1](https://github.com/MyFajr/2esds/pull/1) | actions/setup-node 4 → 7 | `f88e7aef82edef5d3988b62b6fcf2e768e231506` | [46668832892](https://github.com/MyFajr/2esds/actions/runs/46668832892) | SUCCESS, but stale run dated 2026-12-01; refresh/retest |
| [#2](https://github.com/MyFajr/2esds/pull/2) | actions/checkout 4 → 7 | `62e86958d5684656bc815ab76166ef1cda989ace` | [46668828773](https://github.com/MyFajr/2esds/actions/runs/46668828773) | SUCCESS, but stale run dated 2026-12-01; refresh/retest |
| [#5](https://github.com/MyFajr/2esds/pull/5) | ESLint 9 → 10 | `cf1520d0f55ab4575a859b311962ef14ceec2c49` | [47750791379](https://github.com/MyFajr/2esds/actions/runs/47750791379) | FAILURE: lint step; six no-useless-assignment errors; peer warning from eslint-plugin-react |
| [#6](https://github.com/MyFajr/2esds/pull/6) | TypeScript 5.8 → 7 | `b8dd43488ce16d4aedd454813b22a56cff298723` | [47750794220](https://github.com/MyFajr/2esds/actions/runs/47750794220) | FAILURE: npm ci ERESOLVE; typescript-eslint peer range is <6.1.0 |
| [#7](https://github.com/MyFajr/2esds/pull/7) | Vitest 4 → 5 | `2ded12be4f2f3a8438673fcf1f18f0102717d69f` | [47750792734](https://github.com/MyFajr/2esds/actions/runs/47750792734) | SUCCESS: install, typecheck, lint, format, tests and build |
| [#9](https://github.com/MyFajr/2esds/pull/9) | @types/node 22 → 26 | `abb76c60d58ff471c8fe836e4ea0cd8b88c86a41` | [47750794445](https://github.com/MyFajr/2esds/actions/runs/47750794445) | SUCCESS: all quality-gate steps |

PR #5's job log shows install and typecheck succeeded, then lint failed at six assignments in `plugin.ts`, `register-actions.ts`, `package-import.ts` and `plugin-data-adapter.ts`; the log also shows ESLint 10 peer incompatibility with transitive `eslint-plugin-react@7.37.3`. PR #6 failed before tests because `typescript-eslint@8.74.0` declares TypeScript peer range `>=4.8.4 <6.1.0`; no force/legacy-peer-deps workaround is acceptable.

PRs #7 and #9 have green PR-head CI, but remain open and are not authorized for automatic merge. PRs #1 and #2 require fresh CI after branch refresh because their observed successful runs predate the final remediation merge. All six must be fully reviewed; future merges require a separate owner instruction.

The audit matrix, main audit report, owner register and historical context still contain pre-merge values or statements. Preserve those as history, but publish a clearly dated post-merge correction and make the active summary consistent. Detailed instructions: [TZ_2ESDS_FOLLOWUP_OPEN_PR_AND_EVIDENCE_RECONCILIATION_04.md](TZ_2ESDS_FOLLOWUP_OPEN_PR_AND_EVIDENCE_RECONCILIATION_04.md).

**Current conclusion:** R1 and R10–R12 are evidenced closed at code/build/synthetic level; R3–R6 remain host/device gated; six open Dependabot PRs and document reconciliation are additional active repository tasks. No new PR has been merged.
