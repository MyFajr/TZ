# 2ESDS — Owner Decision and Backlog Register

**ID:** OWNER_DECISION_AND_BACKLOG_REGISTER  
**Date:** 7 December 2026  
**Source TZ:** 2ESDS-GROK-FOLLOWUP-02  
**Evidence base:** GitHub readback of `MyFajr/2esds` @ `427689db308ea70772d24e8c976bd7d477f9d648` and published Release 0.1.0  

Statuses: **DONE** | **VERIFIED** | **NOT VERIFIED** | **NOT MEASURED** | **OWNER DECISION** | **BLOCKED** | **OUT OF SCOPE**

---

> **Owner decision update 2026-12-07:** The historical B1/B2/B3/B4/B6 and D7/D9 wording below is superseded where it conflicts with §G. The owner has now selected MIT, accepted the documented ADR-002 decision and existing design decisions, and authorized the comprehensive audit plus scoped remediation. Technical/runtime evidence statuses remain independent.

## A. Completed (evidence)

| ID | Item | Status | Evidence |
|----|------|--------|----------|
| A1 | Stage 1–7 code integration on default branch | DONE | HEAD `427689d`; merge history via PR #16 + release readiness commit |
| A2 | CI quality gate (typecheck, lint, format, tests, build) | VERIFIED | CI SUCCESS on release candidate and merge commit |
| A3 | Production build assets | VERIFIED | Release assets present |
| A4 | GitHub Release 0.1.0 | DONE | https://github.com/MyFajr/2esds/releases/tag/0.1.0 (not draft) |
| A5 | versions.json / CHANGELOG / release workflow | DONE | Present on default branch |
| A6 | Unit/integration automated tests | VERIFIED | 428 tests PASS at release time (see release report) |
| A7 | CURRENT_CONTEXT release contradictions | DONE | Fixed in v1.14 under FOLLOWUP-02 |
| A8 | AUD-006–009 closure verified on default HEAD `427689db` | **CLOSED 2026-12-07** | Verified by sources + UI wiring (not commit titles): 121 `reg()` handlers, AUD-007 handlers at `register-actions.ts:239/243/701/726/1149`, durable activity history (`library-repository.ts` + handlers 2349/2436/2456/2481), durable undo/redo + object versions (`undoLast/redoNext`, handlers 2161/2182/2217/2229); 90 AUD tests PASS; full `check:full` EXIT 0 (428 tests); delivery chain `feature/aud-006-009-closure` → PR #16 merge `138a46d8` → default; PR #14 confirmed CLOSED-not-merged; report: [AUTONOMOUS_REMAINDER_AUDIT_REPORT.md](./AUTONOMOUS_REMAINDER_AUDIT_REPORT.md) |

---

## B. Owner decisions required

| ID | Decision | Why blocked | Unblock condition | Independent of |
|----|----------|-------------|-------------------|----------------|
| B1 | **LICENSE** | No LICENSE file; `package.json` = UNLICENSED; community submission forbidden without license | Owner chooses license, adds `LICENSE`, updates package.json | Host QA, ADR |
| B2 | **Confirm ADR-002 status** | Code ADR file says ACCEPTED (Task 32 addendum); long-running CONTEXT text said PROPOSED; production parser/CM6 must not start on ambiguity | Owner confirms ACCEPTED or reverts to PROPOSED explicitly | LICENSE |
| B3 | **Authorize post-release Desktop smoke** | E-RT-DESKTOP NOT VERIFIED | Owner runs or authorizes Desktop checklist and records results | LICENSE |
| B4 | **Authorize Android / phone smoke** | E-RT-ANDROID NOT VERIFIED; prior TZ deferred phone until after release (release now published) | Owner runs phone checklist and records results | LICENSE |
| B5 | **Any new Stage / product scope** | Stages beyond integrated 1–7 need explicit authorization | Written owner authorization for the specific stage | — |
| B6 | **Authorize dev-dependency remediation** | npm audit FAIL (dev-only): 2 critical (tinypool RCE gadgets via vitest), 8 moderate; fix requires vitest@3.2.7 outside stated range = Dependabot PRs #5–#9. **Update 2026-12-07 (remainder audit):** Dependabot rebased — current proposals: #5 eslint 10.16.0 (clean), #6 typescript 7.0.2 (**unstable**, CI FAIL), #7 **vitest 5.1.2** (clean; no longer 3.2.7), #8 eslint-plugin-obsidianmd 0.6.0 (clean), #9 @types/node 26.6.11 (clean) | Owner authorizes a dedicated dependency-update task (merge/rebase Dependabot PRs or manual bump + full quality gate) | — |

---

## C. Evidence gaps (not owner product decisions, but need real runs)

| ID | Item | Status | Evidence today | Unblock |
|----|------|--------|----------------|---------|
| C1 | Obsidian Desktop runtime QA | NOT VERIFIED | Evidence ledger E-RT-DESKTOP: not run | C3 + B3 |
| C2 | Obsidian Android runtime QA | NOT VERIFIED | Evidence ledger E-RT-ANDROID: not run | C3 + B4 |
| C3 | Accessibility host QA | NOT VERIFIED | E-A11Y: not run | Host access |
| C4 | Performance measurements | NOT MEASURED | E-PERF: not run | Host + fixtures |
| C5 | ~~npm audit on public registry~~ | **CLOSED 2026-12-07**: audit выполнен на registry.npmjs.org — **FAIL** (10 уязвимостей: 8 moderate, 2 critical tinypool через vitest dev-цепочку); `--omit=dev` → 0 (runtime чист) | Полный вывод в [GROK_BRANCH_INTEGRATION_AND_RELEASE_REPORT.md §8](./GROK_BRANCH_INTEGRATION_AND_RELEASE_REPORT.md) | Заменён на B6 |
| C6 | Dev-dependency vulnerability remediation (vitest 3.x / tinypool / minimatch / moment) | Обновления вне заявленных диапазонов; пересекается с Dependabot PR #5–#9. **Update 2026-12-07:** актуальные предложения — #7 vitest 5.1.2, #6 typescript 7.0.2 (unstable), #5 eslint 10.16.0, #8 eslint-plugin-obsidianmd 0.6.0, #9 @types/node 26.6.11; остаток отслеживается в [AUTONOMOUS_REMAINDER_BACKLOG.md](./AUTONOMOUS_REMAINDER_BACKLOG.md) (R1) | Owner authorization to handle dependency updates in a dedicated task (B6) | — |

---

## D. Explicit non-goals / hard prohibitions (unchanged)

| ID | Rule | Status |
|----|------|--------|
| D1 | Do not change 30 Semantic IDs / 5 groups | IN FORCE |
| D2 | Do not mix Palette and Background | IN FORCE |
| D3 | No Light/Dark theme variants | IN FORCE |
| D4 | No table cell/row/column backgrounds | IN FORCE |
| D5 | No 32 decorative Callouts | IN FORCE |
| D6 | No `:::` as 2ESDS syntax | IN FORCE |
| D7 | No production parser / full CM6 decorations until ADR-002 confirmed | IN FORCE |
| D8 | No vault / data.json / Obsidian settings modification | IN FORCE |
| D9 | Grok must not choose LICENSE for the owner | IN FORCE |

---

## E. Recommended owner sequence (not automatic)

1. Decide **LICENSE** (B1) if community listing is desired.  
2. Confirm **ADR-002** (B2).  
3. Run **Desktop smoke** (B3/C1) and record results in TZ.  
4. Run **Android/phone smoke** (B4/C2).  
5. Optionally measure performance / a11y (C3–C4).  
6. Only then authorize next Stage work (B5).

---

## F. What Grok may still do without new authorization

- Documentation-only reconciliation in `MyFajr/TZ`
- Read-only audits of `MyFajr/2esds`
- Update CURRENT_CONTEXT / changelogs / reports with verified facts
- **Not:** code changes, new stages, LICENSE text, parser/CM6 implementation, vault access


## G. Owner approvals and delegated technical authority — 2026-12-07

| Item | Owner decision | Execution / evidence status |
|---|---|---|
| B1 — License | **CLOSED — MIT (SPDX: MIT) selected by owner** | Implementation OPEN until root LICENSE, package.json, README and third-party notices are verified in a code PR |
| B2 — ADR-002 | **ACCEPTED by owner** for the existing documented inline-markup contract | Executor must verify exact ADR scope and reconcile context; no syntax redesign and no `:::` |
| B3 — Desktop QA | **AUTHORIZED** in isolated test environments | Still NOT VERIFIED until a real Obsidian Desktop run is evidenced |
| B4 — Android QA | **AUTHORIZED** in isolated emulator/device test environments | Still NOT VERIFIED until a real Android run is evidenced; do not touch owner's personal vault/device setup |
| B5 — Existing design/stage decisions | **ACCEPTED** as currently documented; technical choices delegated | No new product scope; stages remain sequential and each technical DoD must be evidenced |
| B6/C6 — Dependency remediation | **AUTHORIZED** on a dedicated branch | OPEN until fresh npm audit, fixes, full quality gate and readback are evidenced |
| Comprehensive domains A–K | **AUTHORIZED** except Release/publishing | Audit all domains; implement verified gaps within existing product scope |
| Code branch / PR | **AUTHORIZED** | Focused branches and PRs allowed; direct default push and merge remain prohibited |
| User data | **NOT AUTHORIZED** | No personal vault, notes, installed plugin, Obsidian settings or actual data.json access/modification |

### G.1 License selection rationale

MIT was selected because the owner's stated priority is maximum practical flexibility: easy adoption, modification, extension, redistribution, forks and commercial reuse, without a requirement that downstream modifications remain open source. MIT requires preservation of copyright and license notices and disclaims warranty/liability. It does not provide an express patent grant; this trade-off is accepted for this project. The license applies only to 2ESDS-owned material; third-party licenses and notices must remain intact.

### G.2 Acceptance semantics

Owner/design acceptance is not evidence of implementation or runtime quality. Keep these separate:
- owner decision accepted;
- implementation verified against source and meaningful tests;
- real host/device runtime verified;
- performance measured.

No status may be promoted without its corresponding evidence.

### G.3 Active task

[ TZ_OWNER_AUTHORIZED_COMPREHENSIVE_PRODUCT_AUDIT_AND_REMEDIATION.md ](TZ_OWNER_AUTHORIZED_COMPREHENSIVE_PRODUCT_AUDIT_AND_REMEDIATION.md)

