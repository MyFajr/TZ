# AUTONOMOUS REMAINDER BACKLOG — 2ESDS

- **Task ID:** 2ESDS-AUTONOMOUS-REMAINDER-01
- **Date:** 2026-12-07
- **Evidence base:** MyFajr/2esds default branch `foundation/phase-1-project-foundation` @ `427689db308ea70772d24e8c976bd7d477f9d648` (read-only verification), GitHub PRs/Release/CI readback 2026-12-07
- **Companion report:** [AUTONOMOUS_REMAINDER_AUDIT_REPORT.md](AUTONOMOUS_REMAINDER_AUDIT_REPORT.md)
- **Register:** [OWNER_DECISION_AND_BACKLOG_REGISTER.md](OWNER_DECISION_AND_BACKLOG_REGISTER.md)

Statuses: CLOSED | PARTIAL | OPEN | BLOCKED | DEFERRED | NOT VERIFIED | NOT MEASURED

---

## Priority legend

- **P1** — security/compliance gate: blocks community submission and closes the only known audit FAIL.
- **P2** — acceptance-critical confirmations and runtime QA.
- **P3** — quality improvements and scope decisions without a hard gate.

---

## R1 — P1 — Dev-dependency remediation (register B6/C6)

| Field | Value |
|---|---|
| Requirement | Close npm audit FAIL (dev-only): 2 critical (tinypool via vitest), 8 moderate. Register B6/C6 |
| Primary source | [GROK_BRANCH_INTEGRATION_AND_RELEASE_REPORT.md §8](GROK_BRANCH_INTEGRATION_AND_RELEASE_REPORT.md); npm audit on registry.npmjs.org 2026-12-07 |
| Current state | Runtime clean (`--omit=dev` → 0). Dev-chain FAIL unresolved on default HEAD `427689db` |
| Evidence | Open Dependabot PRs on 2esds: **#5 eslint 10.16.0 (clean), #6 typescript 7.0.2 (unstable — CI status FAIL), #7 vitest 5.1.2 (clean), #8 eslint-plugin-obsidianmd 0.6.0 (clean), #9 @types/node 26.6.11 (clean)**. Note: earlier register text said «vitest@3.2.7»; Dependabot has since rebased to vitest 5.1.2 |
| Status | OPEN / BLOCKED (owner decision) |
| Remainder | owner decision on #5–#9; merge/rebase or manual bump; full quality gate after each step |
| Dependency | Owner decision (B6). PR #6 additionally depends on typescript 7.0.2 CI stability |
| Owner / executor | Decision: owner. Execution: Grok in a dedicated authorized task |
| Next step | Owner approves merging #5/#7/#8/#9 and rules on #6 (or orders manual bump) |
| Closure criterion | `npm audit` = 0 vulnerabilities incl. dev; full `check:full` EXIT 0 on default; register B6/C6 CLOSED |

## R2 — P1 — LICENSE (register B1)

| Field | Value |
|---|---|
| Requirement | Repository has no LICENSE; `package.json` license = UNLICENSED; community directory submission forbidden |
| Primary source | CURRENT_CONTEXT §1.0 row «LICENSE file: absent»; register B1 |
| Current state | Unchanged on default HEAD `427689db` |
| Evidence | GitHub tree of default branch: no LICENSE file |
| Status | OPEN / BLOCKED (owner decision) |
| Remainder | owner selects a license; add LICENSE; update package.json |
| Dependency | None outside owner decision |
| Owner / executor | Decision: owner. Execution: Grok (documentary) or owner |
| Next step | Owner names the license |
| Closure criterion | LICENSE present on default; package.json updated; community submission unblocked |

## R3 — P2 — ADR-002 status confirmation (register B2)

| Field | Value |
|---|---|
| Requirement | Resolve contradiction: ADR file in code repo says ACCEPTED (Task 32 addendum); long-running CONTEXT text said PROPOSED |
| Primary source | [ADR-002_Test_Note.md](ADR-002_Test_Note.md); CURRENT_CONTEXT §1.0 row ADR-002 |
| Current state | File ACCEPTED; owner confirmation not recorded |
| Evidence | Blob `9412e065…` @ TZ `a5fa23c` (readback PASS) |
| Status | OPEN / BLOCKED (owner decision) |
| Remainder | explicit owner confirmation ACCEPTED or revert to PROPOSED |
| Dependency | — |
| Owner / executor | Owner |
| Next step | Owner states the decision |
| Closure criterion | CURRENT_CONTEXT + register reflect one unambiguous status; ambiguity for production parser/CM6 removed |

## R4 — P2 — Desktop runtime QA (register B3/C1)

| Field | Value |
|---|---|
| Requirement | Post-release Obsidian Desktop smoke (1.5.0+) with recorded results |
| Primary source | Evidence ledger E-RT-DESKTOP; register B3/C1 |
| Current state | NOT VERIFIED |
| Evidence | No run recorded on ledger |
| Status | NOT VERIFIED / BLOCKED (owner authorization + host) |
| Remainder | full Desktop checklist run and evidence recording |
| Dependency | Owner authorization (B3); host access |
| Owner / executor | Run: owner (or owner-authorized executor). Record: Grok |
| Next step | Owner runs or authorizes the Desktop checklist |
| Closure criterion | E-RT-DESKTOP VERIFIED with dated results on ledger |

## R5 — P2 — Android runtime QA (register B4/C2)

| Field | Value |
|---|---|
| Requirement | Post-release Android/phone smoke; prior TZ deferred phone until after release — release now published |
| Primary source | Evidence ledger E-RT-ANDROID; register B4/C2 |
| Current state | NOT VERIFIED |
| Evidence | No run recorded on ledger |
| Status | NOT VERIFIED / BLOCKED (owner authorization + device) |
| Remainder | full Android checklist run (incl. heap/CPU watch) and evidence recording |
| Dependency | Owner authorization (B4); device access |
| Owner / executor | Run: owner. Record: Grok |
| Next step | Owner runs the phone checklist |
| Closure criterion | E-RT-ANDROID VERIFIED with dated results on ledger |

## R6 — P3 — Accessibility host QA (register C3)

| Field | Value |
|---|---|
| Requirement | Accessibility host QA run |
| Primary source | Evidence ledger E-A11Y; register C3 |
| Current state | NOT VERIFIED |
| Evidence | No run recorded on ledger |
| Status | NOT VERIFIED / BLOCKED (host access) |
| Remainder | a11y checklist on real host |
| Dependency | Host access (can combine with R4) |
| Owner / executor | Run: owner. Record: Grok |
| Next step | Combine with Desktop smoke session |
| Closure criterion | E-A11Y VERIFIED with dated results |

## R7 — P3 — Performance measurements (register C4)

| Field | Value |
|---|---|
| Requirement | Performance measurements on real host/fixtures |
| Primary source | Evidence ledger E-PERF; register C4 |
| Current state | NOT MEASURED |
| Evidence | No run recorded on ledger |
| Status | NOT MEASURED / BLOCKED (host + fixtures) |
| Remainder | perf run per ledger plan |
| Dependency | Host access + fixtures (can combine with R4) |
| Owner / executor | Run: owner. Record: Grok |
| Next step | Combine with Desktop smoke session |
| Closure criterion | E-PERF MEASURED with dated numbers |

## R8 — P3 — Scroll virtualization of long lists (owner decision)

| Field | Value |
|---|---|
| Requirement | Decide whether long-list rendering needs virtualization (UX/product scope) |
| Primary source | [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](STAGE_5_7_UX_UI_PRODUCT_SPEC.md); prior audit notes on large-list rendering |
| Current state | Not implemented; owner decision pending |
| Evidence | CURRENT_CONTEXT open-decision lists; no virtualization code on default |
| Status | OPEN / BLOCKED (owner decision) |
| Remainder | decision → if accepted, separate TZ (no source work authorized now) |
| Dependency | Owner decision; would follow Stage 5 conditions confirmation |
| Owner / executor | Decision: owner. Execution: Grok after authorization (new TZ) |
| Next step | Owner accepts or declines virtualization scope |
| Closure criterion | Decision recorded in register; if accepted — separate stage TZ published |

## R9 — P3 — Stage 5 ACCEPT WITH CONDITIONS confirmation (owner)

| Field | Value |
|---|---|
| Requirement | Stage 5 remains READY FOR OWNER REVIEW / ACCEPT WITH CONDITIONS — conditions need explicit owner confirmation |
| Primary source | [STAGE_5/](STAGE_5/) acceptance record; CURRENT_CONTEXT historical sections |
| Current state | Conditions not formally confirmed |
| Evidence | TZ Stage 5 index @ `a5fa23c` |
| Status | OPEN / BLOCKED (owner decision) |
| Remainder | owner confirms conditions or amends them |
| Dependency | — |
| Owner / executor | Owner |
| Next step | Owner confirms or amends the conditions |
| Closure criterion | Stage 5 status updated to OWNER ACCEPTED with conditions recorded |

## R10 — P3 — New stage / product scope (register B5)

| Field | Value |
|---|---|
| Requirement | Any stage beyond integrated Stages 1–7 (incl. Stage 8) requires explicit written owner authorization |
| Primary source | Register B5; CURRENT_CONTEXT §1.0 |
| Current state | Not authorized; D7 prohibition (no production parser / CM6 start) in force |
| Evidence | Register D-section and B5 |
| Status | OPEN / BLOCKED (owner decision) |
| Remainder | written authorization for a specific stage |
| Dependency | Preferably after R3 (ADR-002) and R1 (dev-deps) |
| Owner / executor | Owner |
| Next step | Owner names the next stage scope or defers |
| Closure criterion | Authorization (or explicit deferral) recorded in register |

## R11 — P3 — Follow-up documentation updates (executor)

| Field | Value |
|---|---|
| Requirement | After each owner decision (R1–R10), update register/CURRENT_CONTEXT with facts, dated, additively |
| Primary source | ТЗ 2ESDS-AUTONOMOUS-REMAINDER-01 §4; register conventions |
| Current state | Ongoing duty |
| Evidence | This backlog + report published 2026-12-07 |
| Status | OPEN (continuous) |
| Remainder | one documentation pass per decision |
| Dependency | Respective decision |
| Owner / executor | Grok |
| Next step | Await first owner decision |
| Closure criterion | Each decision reflected in register + CURRENT_CONTEXT with commit-SHA readback |

---

## Ordering and dependencies

```
R1 (B6/C6 dev-deps)  ── owner decision ──► dedicated dependency task ──► npm audit 0
R2 (B1 LICENSE)      ── owner decision ──► LICENSE on default ──────────► community unblocked
R3 (B2 ADR-002)      ── owner decision ──► single ADR status
R4/R5 (QA smoke)     ── owner authorization + host/device ──► ledgers VERIFIED (R6/R7 piggyback)
R8–R10               ── owner decisions (P3)
R11                  ── continuous, after each decision
```

## Prohibitions still in force (unchanged)

No changes to 2esds sources/tests/manifests/lockfiles/workflows from this task; no PR/merge/rebase/force-push/branch deletion; no releases/tags/assets; no `data.json`/vault/Obsidian access; no license selection by executor; no ADR-002 acceptance by executor; no Stage 8 / production parser / CM6 start; no changes to 30 Semantic IDs.
