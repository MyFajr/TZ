# 2ESDS — FOLLOW-UP PR REVIEW AND EVIDENCE RECONCILIATION REPORT (2026-12-07)

- **Task ID:** 2ESDS-OWNER-COMPREHENSIVE-AUDIT-03 (execution of [TZ_2ESDS_FOLLOWUP_OPEN_PR_AND_EVIDENCE_RECONCILIATION_04.md](TZ_2ESDS_FOLLOWUP_OPEN_PR_AND_EVIDENCE_RECONCILIATION_04.md))
- **Product baseline reviewed:** `MyFajr/2esds` `foundation/phase-1-project-foundation` @ `052f647921a037ca94ae0654562bd43726296f8a`
- **Method:** every PR diff and CI run read from GitHub; failures additionally reproduced locally in isolated worktrees at the exact PR-head SHAs; no PR merged; no source edits made on PR heads; no release/tag work.
- **Local toolchain used for reproduction:** Node v22.23.5, npm 10.9.9 (satisfies package `engines: >=22`; CI runners use Node from `.nvmrc` 24.23.0). All synthetic/isolated; no vault, `data.json`, installed plugin or Obsidian settings touched.

---

## 1. Executive decisions (all six PRs remain OPEN; none merged)

| PR | Change | Head SHA | Latest CI (observed 2026-12-07) | Local reproduction | Decision |
|---|---|---|---|---|---|
| [#1](https://github.com/MyFajr/2esds/pull/1) | actions/setup-node v4→v7 | rebased: `e3087aa2e2782310b461313a1c1a53405528d2a5` (was `f88e7aef`) | refreshed CI run [47753549504](https://github.com/MyFajr/2esds/actions/runs/47753549504) SUCCESS on base `052f6479` (old stale run 46668832892 on base `cede5955`) | n/a (workflow-only) | Compatibility assessed as SAFE (see §2); rebased onto `052f6479` and CI re-run SUCCESS; keep OPEN for owner |
| [#2](https://github.com/MyFajr/2esds/pull/2) | actions/checkout v4→v7 | rebased: `1600be9a4a0a1b7eff7bcae3501557f7bfa529c4` (was `62e86958`) | refreshed CI run [47753549764](https://github.com/MyFajr/2esds/actions/runs/47753549764) SUCCESS on base `052f6479` (old stale run 46668828773 on base `cede5955`) | n/a (workflow-only) | Compatibility assessed as SAFE (see §2); rebased and CI re-run SUCCESS; keep OPEN for owner |
| [#5](https://github.com/MyFajr/2esds/pull/5) | ESLint 9.39.5→10.16.0 | `cf1520d0f55ab4575a859b311962ef14ceec2c49` | run [47750791379](https://github.com/MyFajr/2esds/actions/runs/47750791379) FAILURE | **Reproduced exactly**: `npm ci` EXIT 0, `eslint .` EXIT 1 with the same 6 errors (see §3) | **DEFER the major bump. Keep ESLint 9.39.5.** No compatible upstream plugin chain exists; do not merge |
| [#6](https://github.com/MyFajr/2esds/pull/6) | TypeScript 5.8.3→7.0.2 | `b8dd43488ce16d4aedd454813b22a56cff298723` | run [47750794220](https://github.com/MyFajr/2esds/actions/runs/47750794220) FAILURE | **Reproduced exactly**: `npm ci` EXIT 1 `ERESOLVE` (see §4) | **DEFER the major bump. Keep TypeScript 5.8.3.** No compatible typescript-eslint chain exists; do not merge |
| [#7](https://github.com/MyFajr/2esds/pull/7) | Vitest 4.1.12→5.1.2 | `2ded12be4f2f3a8438673fcf1f18f0102717d69f` | run [47750792734](https://github.com/MyFajr/2esds/actions/runs/47750792734) SUCCESS | Full gate reproduced: `npm ci` clean, audit 0/0, `check:full` EXIT 0, 57 files / 440 tests (see §5) | Technically green and verified; **keep OPEN for owner** — green CI is not merge authorization; no merge without new owner instruction |
| [#9](https://github.com/MyFajr/2esds/pull/9) | @types/node 22.20.7→26.6.11 | `abb76c60d58ff471c8fe836e4ea0cd8b88c86a41` | run [47750794445](https://github.com/MyFajr/2esds/actions/runs/47750794445) SUCCESS | Full gate reproduced: `npm ci` clean, audit 0/0, `check:full` EXIT 0, 57 files / 440 tests (see §6) | Technically green and verified; **keep OPEN for owner**, with a types/runtime alignment caveat (§6) |

Merge authorization for future PRs does not exist. The one-time authorization for #17–#21 is consumed.

## 2. PRs #1 and #2 — GitHub Actions majors: compatibility assessment and refresh

**Diff scope (both):** single-line `uses:` change in `.github/workflows/ci.yml` only; no other file touched; triggers remain `push`/`pull_request`/`workflow_dispatch` on the same branches; no `pull_request_target` introduced.

**Upstream requirements (verified from official action documentation):**
- Both `actions/checkout@v7` and `actions/setup-node@v7` run on the node24 runtime and require Actions Runner ≥ v2.327.1. GitHub-hosted `ubuntu-latest` runners are far above this minimum, so this workflow's `runs-on: ubuntu-latest` is compatible.
- `checkout` v7's new `allow-unsafe-pr-checkout` refusal applies only to `pull_request_target`/`workflow_run` fork-PR execution. This workflow has neither trigger, so the new default behavior changes nothing here.
- `setup-node` v7 removed the dummy `NODE_AUTH_TOKEN` fallback (only relevant with `registry-url`, which this workflow does not use) and removed deprecated `always-auth` handling (not used). The `cache: "npm"` input and `node-version-file: ".nvmrc"` resolution remain supported in v7.
- Material benefit exists: the v4 actions are built for the Node 20 action runtime, which GitHub-hosted runners have deprecated; v7 removes the forced-node24-compatibility warning and future-proofs the gate.
- Workflow permissions are already least-privilege (`contents: read`, `actions: write`); no persisted-credential or fork-PR surface changes.

**Refresh action taken:** because the PRs are pinned to base SHA `cede595549bf617fd1ea77ed744bc0f9dcbffa33` (current base head is `052f647921a037ca94ae0654562bd43726296f8a`), `@dependabot rebase` was requested on both PRs (the Dependabot-sanctioned way to rebase its own branches; no direct push to any default branch, no merge):
- PR #1: comment [7472337712](https://github.com/MyFajr/2esds/pull/1#issuecomment-7472337712)
- PR #2: comment [7472338111](https://github.com/MyFajr/2esds/pull/2#issuecomment-7472338111)

Fresh CI on the refreshed heads (observed 2026-12-07): PR #1 run [47753549504](https://github.com/MyFajr/2esds/actions/runs/47753549504) SUCCESS at head `e3087aa2e2782310b461313a1c1a53405528d2a5`; PR #2 run [47753549764](https://github.com/MyFajr/2esds/actions/runs/47753549764) SUCCESS at head `1600be9a4a0a1b7eff7bcae3501557f7bfa529c4`. Both PRs remain OPEN for owner review.

## 3. PR #5 — ESLint 10: reproduced failure and plugin-chain verdict

**GitHub CI run 47750791379 (log read back):** install OK; typecheck OK; lint FAILED; format/tests/build skipped. Six `no-useless-assignment` errors: `src/app/lifecycle/plugin.ts:183:8`, `:204:8` (`migrationBackup`), `src/features/navigation/register-actions.ts:1477:7` (`resultCode`), `:1478:7` (`resultMessage`), `src/features/persistence/package-import.ts:715:6` (`stop`), `src/features/persistence/plugin-data-adapter.ts:450:6` (`currentGeneration`).

**Local reproduction at exact head `cf1520d0` (isolated worktree):**
- `npm ci` EXIT 0 (ESLint 10.16.0 installed);
- `npx eslint .` EXIT 1 with exactly the same 6 `no-useless-assignment` errors at the same file:line positions — local↔CI equivalence established.

**Peer-dependency compatibility verdict (npm registry readback 2026-12-07):**
- `eslint-plugin-react` latest 7.37.5 peer range: `^3 || ^4 || ^5 || ^6 || ^7 || ^8 || ^9.7` — **no ESLint 10 support** at the latest upstream release; the transitive user via `eslint-plugin-obsidianmd@0.6.0` (7.37.3) is therefore not fixable by a version bump today.
- `@microsoft/eslint-plugin-sdl@1.1.0` peer: `eslint@^9`; `eslint-plugin-import@2.32.0` peer: up to `^9`. Local `npm ci` on the PR head already required npm to override these peer declarations (captured warnings), i.e. the ESLint 10 chain is only installable by overriding peers.
- `eslint-plugin-obsidianmd@0.6.0` (project-mandated, `^0.6.0`) declares `eslint >=9.19.0` (unbounded above) but pins `typescript-eslint ^8.35.1`, whose current latest (8.74.0) declares `eslint ^8.57.0 || ^9.0.0 || ^10.0.0` — ESLint 10 itself is tolerated there, but the wider ecosystem (react/sdl/import) is not.

**Decision:** the TZ explicitly forbids suppressing `no-useless-assignment` or forcing peer resolution merely to make CI green, and conditions any source edit on behavior-preserving proof + regression tests. Since no compatible upstream plugin version exists for two independent ecosystem plugins, the authorized path is: **keep ESLint 9.39.5 (known-good), defer the ESLint 10 major, leave PR #5 open** for owner decision with this evidence. No source edits were made.

## 4. PR #6 — TypeScript 7: reproduced ERESOLVE and dependency-chain verdict

**GitHub CI run 47750794220 (log read back):** `npm ci` failed before typecheck/lint/tests/build with `ERESOLVE`: `typescript-eslint@8.74.0` peer `typescript >=4.8.4 <6.1.0`; found `typescript@7.0.2`; npm identified `typescript@6.0.3` as the conflicting peer candidate; `eslint-plugin-obsidianmd@0.6.0` requires `typescript >=4.8.4` and `typescript-eslint ^8.35.1`.

**Local reproduction at exact head `b8dd4348` (isolated worktree):** `npm ci` EXIT 1 with the identical `ERESOLVE while resolving: typescript-eslint@8.74.0 — Found: typescript@7.0.2` report. Local↔CI equivalence established.

**Compatibility verdict (npm registry readback 2026-12-07):** the latest `typescript-eslint` release (8.74.0) still caps TypeScript at `<6.1.0`, and the Obsidian lint plugin chain hard-depends on `typescript-eslint ^8.35.1`. There is **no officially compatible typescript-eslint → TypeScript 7 chain today**. Using `--force`/`--legacy-peer-deps` is explicitly forbidden by the TZ.

**Decision:** **defer the TypeScript 7 major, keep the known-good TypeScript 5.8.3, leave PR #6 open** with this evidence. No coordinated dependency change was attempted, so no re-gate was required; the standing final-HEAD gate evidence (57 files / 440 tests, audit 0/0, CI 47750591800 SUCCESS) remains the current baseline.

## 5. PR #7 — Vitest 4.1.12→5.1.2: full review and local verification

**Diff audit (exact head `2ded12be` vs base):** only `package.json` + `package-lock.json`; devDependency `vitest 4.1.12 → 5.1.2`; license field flip `UNLICENSED → MIT` in the root lock header (a mechanical consequence of the merged MIT PR #17, present in all current Dependabot branches' regenerated lockfiles). Package-level lockfile delta vs base:
- version-changed (7, all in the Vitest toolchain): `vitest 4.1.12→5.1.2`, `@vitest/mocker`, `@vitest/spy`, `magic-string 0.30.21→1.4.5`, `obug 2.2.1→3.0.0`, `tinybench 2.9.0→6.2.5`, `why-is-node-running 2.3.0→3.2.1`;
- added (2): `@jridgewell/resolve-uri 3.1.3`, `@jridgewell/trace-mapping 0.3.31` (new transitive deps of the Vitest 5 toolchain);
- removed (11): obsolete Vitest 4 internals (`@vitest/expect`, `@vitest/pretty-format`, `@vitest/runner`, `@vitest/snapshot`, `@vitest/utils`, `@standard-schema/spec`, `convert-source-map`, `pathe`, `siginfo`, `stackback`, `tinyrainbow`);
- **zero runtime (non-dev) dependency changes** — production bundle surface untouched.

**Engines/security:** `vitest 5.1.2` engines `^22.12.0 || ^24.0.0 || >=26.0.0` — compatible with `.nvmrc` 24.23.0 and `engines: >=22`. No security advisory drives this upgrade.

**Local full gate at exact head (isolated worktree):** `npm ci` clean (deterministic lockfile, no drift); `npm audit` full tree **0 vulnerabilities**, production-only tree **0 vulnerabilities**; `npm run check:full` **EXIT 0 — typecheck clean, lint 0 errors, prettier clean, 57 test files / 440 tests PASS, production build OK, package validation OK**. Matches PR-head CI run 47750792734 SUCCESS.

**Assessment:** the update is technically sound and fully verified, and Vitest 5 is the current supported major with matching Node-24 engines. There is no vulnerability or correctness defect forcing it, so per the TZ ("a green Dependabot PR is not an instruction to merge"; "do not churn stable dev tooling" without material benefit) the PR **remains OPEN for the owner's decision**, with this record as the review evidence.

## 6. PR #9 — @types/node 22.20.7→26.6.11: full review and local verification

**Diff audit (exact head `abb76c60` vs base):** only `package.json` + `package-lock.json`; devDependency `@types/node ^22.15.17 → ^26.6.11`; package-level lockfile delta is exactly **2 entries**: `@types/node 22.20.7→26.6.11` and `undici-types 6.21.0→8.9.0` (its type-only transitive). Zero other changes; zero runtime dependency changes.

**Local full gate at exact head (isolated worktree):** `npm ci` clean; `npm audit` full **0** / production **0**; `npm run check:full` **EXIT 0 — 57 test files / 440 tests PASS**, production build OK, package validation OK. Matches PR-head CI run 47750794445 SUCCESS.

**Caveat recorded for the owner:** `.nvmrc` pins runtime Node **24.23.0** while this PR moves type definitions to the Node **26** API surface. Types-ahead-of-runtime can make non-existent Node 26 APIs type-check as available. The current typecheck/tests/build all pass, and no runtime code changes, but the safer alignment is types major ≤ runtime major (Node 24 types) unless the owner also plans a Node 26 runtime bump. This is a deliberate-alignment decision reserved to the owner; the PR stays OPEN.

## 7. Host/device acceptance block — unchanged, not closed

- **R3 Desktop runtime:** NOT VERIFIED — real Obsidian Desktop, isolated temp vault, load/unload/reload, settings, Reading/Live Preview, popout, import/export, undo/redo, object versions, error paths. R7 popout fix is code-merged; its runtime confirmation stays under R3.
- **R4 Android runtime:** NOT VERIFIED — real device or genuine emulator; touch, narrow screens, orientation, suspend/resume, low memory, large libraries, import/export.
- **R5 Accessibility:** NOT VERIFIED — keyboard-only, focus order/restoration, screen-reader announcements/labels, contrast, touch targets, text scaling, narrow panes.
- **R6 Performance/failure injection:** NOT MEASURED — reproducible measurements; startup, render, search/filter, bulk operations, memory, repeated lifecycle cycles, interrupted writes/cancellation/retry/recovery.

No host or device is available in this environment; nothing was promoted to PASS. Synthetic/isolated data only; the owner's personal vault, device profile, installed plugin, notes, settings and actual `data.json` were never accessed.

## 8. R13/R14 closure status

- **R13 (PR review):** CLOSED at review level — all six PRs inspected (full diffs + CI readback), #5/#6 failures reproduced locally at exact head SHAs, #7/#9 fully gated locally, #1/#2 compatibility assessed and refresh requested. All remain OPEN/UNMERGED pending owner decisions.
- **R14 (document reconciliation):** CLOSED at document level — COMPREHENSIVE_PRODUCT_AUDIT_REPORT.md (§7 addendum), COMPREHENSIVE_PRODUCT_AUDIT_MATRIX.md (§L4/L5), OWNER_DECISION_AND_BACKLOG_REGISTER.md (§H supersession markers + §I update), COMPREHENSIVE_PRODUCT_REMEDIATION_BACKLOG.md (R13/R14 rows), CURRENT_CONTEXT.md (top checkpoint) and CONTEXT_CHANGELOG.md (new entry) updated this day; historical sections preserved without silent rewriting. Readback blob SHAs are recorded in CONTEXT_CHANGELOG.md.

## 9. Readback and publication

This report and all reconciled documents are published to `MyFajr/TZ` `2ESDS/`. Every published file is read back from GitHub and its blob SHA recorded in [CONTEXT_CHANGELOG.md](CONTEXT_CHANGELOG.md). The chat report contains only GitHub links.

**Publication record (GitHub readback 2026-12-07):**
- Content commit: `cde1816ae05638a441ddb1a7ec1be88b53be4666` — 7 files, 186 insertions, 15 deletions; all seven blob SHAs verified identical local↔GitHub (7/7 PASS; full list in CONTEXT_CHANGELOG.md).
- Readback-checkpoint commit: `fa7d15479624facad5ed17c7895767f9897b2ac2` (CONTEXT_CHANGELOG.md blob `a128af44d05280048b9074be1ea993bd22fb8f62`, FOLLOWUP_PR_REVIEW_AND_EVIDENCE_RECONCILIATION_REPORT_2026-12-07.md blob `ebf5dc8fbef7755da4a92bc8f4bf6c91204dcfdb` — both verified via GitHub API).

**Active follow-up task:** [TZ_2ESDS_FOLLOWUP_OPEN_PR_AND_EVIDENCE_RECONCILIATION_04.md](TZ_2ESDS_FOLLOWUP_OPEN_PR_AND_EVIDENCE_RECONCILIATION_04.md). **No PR merged, no release/tag/asset/marketplace action, no Stage 5–7 implementation, no production parser/CM6 work, no semantic contract changes.**
