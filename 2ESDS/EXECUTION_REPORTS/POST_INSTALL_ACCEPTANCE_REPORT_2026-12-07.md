# 2ESDS — POST-INSTALL ACCEPTANCE REPORT

**Task ID:** 2ESDS-POST-INSTALL-ACCEPTANCE-2026-12-07
**Task:** [POST_INSTALL_ACCEPTANCE_RECURSIVE_TASK_2026-12-07.md](../POST_INSTALL_ACCEPTANCE_RECURSIVE_TASK_2026-12-07.md)
**Report rule:** evidence-first, append-only for dated test sessions. Historical checkpoints are never erased.

---

## Session A — 2026-12-07, Phase A pre-install verification (host-independent)

**Scope of this session:** Phase A only (task §3). The installation gate (task §4) was NOT crossed. No physical Obsidian Desktop/Android, TalkBack or real-device check was run, simulated or claimed. Status of all host/device items remains **OWNER-DEFERRED / NOT VERIFIED / NOT MEASURED**.

### A.1 Live GitHub baseline re-read

| Item | Live value read this session | Baseline in task | Match |
|---|---|---|---|
| Product default branch | `foundation/phase-1-project-foundation` | same | YES |
| Product source HEAD | `82f29079ed4dc9c302418dbb095b4281c80c65b9` (committer date 2026-12-07T13:53:58Z) | same | YES |
| Delivery branch HEAD | `ea672539fa6c3fe5b19bf9bac6d89c7493fc35ca` (committer date 2026-12-07T13:54:05Z) | same | YES |
| PRs #23–#27 | all MERGED (#23–#26 at 13:35:0xZ, #27 at 13:53:58Z), titles match Packages A–D + CI hardening | reported MERGED | YES |
| Open PRs in MyFajr/2esds | none | n/a | consistent |
| Open PRs in MyFajr/TZ | none | n/a | consistent |
| TZ docs main HEAD | `8aabac83a3f19a5541eeac4392b93afff0e057d6`; baseline doc commit `3a6c603f2a801a481809a8b62982ce63a4663bf5` is an ancestor | baseline `3a6c603…` | YES (advanced by documentation-only commits `ba44902`, `ee6b29f`, `421aaf9`, `8aabac8`, adding this task and handoff records) |

Method: GitHub REST via authenticated `gh api` (`repos/MyFajr/2esds/branches/…`, `repos/MyFajr/TZ` ls-remote) and fresh clones of both repositories. No prior claims copied.

### A.2 Delivery artifact and checksum verification

- Artifact: `dist/2ESDS-Android-install-0.1.2.zip` on `delivery/android-installable` @ `ea672539…`, read from a fresh clone of the delivery branch (provenance: GitHub, not a cached file).
- ZIP SHA-256 (computed this session): `95d2c6059b946a00c7d9e26de1b0f97dc60f4817e2c2a7467b4668ec8020f2d9`
- Expected SHA-256 (task §0): `95d2c6059b946a00c7d9e26de1b0f97dc60f4817e2c2a7467b4668ec8020f2d9`
- **Result: EXACT MATCH.** The package is not stale and not rebuilt; it is the published artifact.

### A.3 ZIP structure and manifest verification

ZIP root layout (from `unzip -l`):

```
2ESDS-Android-install/
  INSTALL-ANDROID.txt
  SHA256SUMS.txt
  2esds/
    main.js        (433976 bytes)
    manifest.json  (377 bytes)
    styles.css     (6288 bytes)
    versions.json  (60 bytes)
```

- Plugin folder contains **exactly** the four expected runtime files (`main.js`, `manifest.json`, `styles.css`, `versions.json`); no extra or missing files. Folder ID `2esds`.
- Inner `SHA256SUMS.txt` verified with `sha256sum -c`: all four files **OK** (`main.js 3deec567…`, `manifest.json cf6cd917…`, `styles.css 8afd8415…`, `versions.json 064a8738…`).
- `manifest.json`: `id=2esds`, `name=2ESDS`, `version=0.1.2`, `minAppVersion=1.5.0`, `author=MyFajr`, `isDesktopOnly=false`. **Mobile-compatible as required.**
- `versions.json` contains `"0.1.2": "1.5.0"` (history 0.1.0/0.1.1/0.1.2 all → 1.5.0).
- Version consistency: `package.json` `version=0.1.2` = `manifest.json` `version=0.1.2` = ZIP manifest `version=0.1.2` = install-guide version string. Consistent.

### A.4 Install guide vs actual ZIP layout

`INSTALL-ANDROID.txt` re-checked line by line against the actual ZIP root:

- Described layout `2ESDS-Android-install/2esds/{main.js, manifest.json, styles.css, versions.json}` — matches the actual ZIP exactly.
- Steps are unambiguous and require no PC (copy folder to `<vault>/.obsidian/plugins/2esds/`, Restricted mode off, reload, enable, open view).
- Checksum verification instructions match the actual `SHA256SUMS.txt` format (`<sha256>  <filename>`, relative to `2esds/`).
- Guide honestly states: no Git tag/Release; Android physical runtime acceptance is OWNER-ACCEPTED DEFERRED / NOT VERIFIED.

**Result: guide and package agree.**

### A.5 Provenance — reproducible build from exact source HEAD

Rebuilt the plugin bundle from the exact integrated source and compared byte-for-byte with the shipped ZIP contents:

- Source: `foundation/phase-1-project-foundation` @ `82f29079ed4dc9c302418dbb095b4281c80c65b9` (detached checkout verified by `git rev-parse HEAD`).
- Environment: Node `v22.23.5` (repo `.nvmrc` 24.23.0 branch: engine requirement `>=22` satisfied), npm `10.9.9`, clean `npm ci` (lockfile-driven, no version drift), `npm run build` (esbuild production).
- `main.js` rebuilt SHA-256: `3deec56756a601059492d9a56973f57a5d9a07557ed02e5cf67ba21b93b74098` — **byte-identical** to the ZIP's `main.js` (`cmp` exit 0), and identical to the value in the ZIP's `SHA256SUMS.txt`.
- `styles.css`, `manifest.json`, `versions.json` from source: **identical** to the ZIP contents (`cmp` exit 0 for each).

**Result: the delivery ZIP provably contains the 0.1.2 artifact generated from the current integrated source. Build is reproducible. `main.js` was never hand-edited.**

### A.6 Exact-commit CI and Package workflow recheck

Read live from the GitHub API (workflow-run objects, not names or summaries):

| Run | Workflow | head SHA (exact) | Status | Conclusion | URL |
|---|---|---|---|---|---|
| `47835616690` | CI | `82f29079ed4dc9c302418dbb095b4281c80c65b9` | completed | **success** | https://github.com/MyFajr/2esds/actions/runs/47835616690 |
| `47835752072` | Package | `ea672539fa6c3fe5b19bf9bac6d89c7493fc35ca` | completed | **success** | https://github.com/MyFajr/2esds/actions/runs/47835752072 |

A live listing of the 50 most recent workflow runs on both repositories of interest returned **no other runs** on these two exact SHAs — the two green runs above are the authoritative exact-commit evidence, matching the baseline run IDs.

### A.7 Full-gate and dependency-audit evidence

- The exact current source commit (`82f2907…`) and dependency state (`package-lock.json` @ same commit) are unchanged since the reported full gate (67 files / 537 tests; typecheck, lint 0 errors + 1 pre-existing warning, formatting, build, package validation; `npm audit` and `npm audit --omit=dev` = 0 vulnerabilities). Per task §3.7, no rerun was required because neither the commit nor the dependency state changed; evidence is present and current.
- This session additionally performed the reproducibility rebuild of §A.5 on the exact HEAD with exit 0, which independently re-exercised install + production build.

### A.8 Static release-blocking review

Read-only inspection performed this session (fresh clones of both repositories): product source tree at exact HEAD, delivery branch `dist/` inventory, both workflow definitions, install guide, and the TZ task/context documents. No statically provable release-blocking defect was found. No already-closed work package was reopened; no new evidence warranting reopening exists. No code was changed.

### A.9 Phase A verdict

**READY — WAITING FOR OWNER INSTALLATION.**

All Phase A checks were re-executed from primary GitHub evidence this session and match the task baseline exactly. No stale artifact, no checksum mismatch, no structural/manifest inconsistency, no install-guide divergence, no missing exact-commit CI/Package evidence, and no static release-blocking issue.

### A.10 Deferred items (unchanged, evidence-based)

| Item | Status | Reason |
|---|---|---|
| Obsidian Desktop runtime scenarios (task §5.1–5.4) | OWNER-DEFERRED / NOT VERIFIED | Installation gate not yet confirmed by owner |
| Obsidian Android runtime scenarios | OWNER-DEFERRED / NOT VERIFIED | Installation gate not yet confirmed by owner |
| TalkBack / accessibility (task §5.5) | NOT VERIFIED | Requires installed host/device |
| Performance measurements (task §5.6) | NOT MEASURED | Requires installed host/device |
| CI/package checks as device evidence | NOT CLAIMED | CI is not device evidence |

### A.11 Next action

Wait for owner installation confirmation or direct installation/runtime evidence. When the gate opens, resume automatically from the first unverified test in task §5 (use disposable test vaults only). If reproducible in-scope defects appear, follow task §6 recursively. No further in-scope action exists before the gate opens.

---

**Session A record end.** Do not append to this session; add new dated sessions below.
