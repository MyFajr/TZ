# 5.8 — Проверка полноты и подготовка к приёмке

**Статус:** DESIGN PACKAGE READY FOR OWNER REVIEW — с явно перечисленными блокерами и открытыми решениями  
**Не является:** OWNER ACCEPTED, Stage 6 разрешением, runtime PASS или подтверждением реализации.

## 1. Объём фактической проверки

Проверено:
- canonical CURRENT_CONTEXT readback;
- full Stage5 execution brief and all headings;
- canonical Stage5-7 spec (2937 lines; relevant sections read in full);
- Stage4 code tree on explicitly named branch and commit;
- primary source modules, types, adapters, accepted ADR-001 and proposed ADR-002;
- count of unique Action IDs in canonical spec;
- skeleton publication and its Git tree.

Не проверено:
- building/running plugin or UI;
- real Obsidian Desktop / Android interaction;
- screenshot/layout comparison on device;
- accessibility tree/screen-reader/keyboard focus;
- actual memory/frame timing for large libraries;
- behavior of proposed contracts as code;
- final owner approval.

## 2. Аудит по 35 пунктам owner review checklist

Status meanings:
- DESIGN COVERED — конкретное решение и описание есть в Stage5 artifacts; owner approval and implementation still pending.
- PARTIAL — requirement is addressed but final per-action/per-device evidence remains.
- BLOCKED — cannot be safely completed until a contract/ADR/owner decision.
- NOT VERIFIED — requires real runtime/device testing.

| Item | Audit result | Evidence / remaining limitation |
|---|---|---|
| A1 | DESIGN COVERED | 03 flows + 05 layouts define non-modal navigation/search/sort/filter/preview |
| A2 | DESIGN COVERED | 04 visual + 06 command feedback rules |
| A3 | DESIGN COVERED | operation/error contract and report states in 03/07 |
| A4 | DESIGN COVERED | success only after confirmed operation; outcome-unknown separate |
| A5 | DESIGN COVERED | in-flight guard, operation ID and duplicate activation rules |
| A6 | DESIGN COVERED | Undo only with provable checkpoint and unchanged revision |
| B1 | DESIGN COVERED | Trash vs permanent delete separated; Stage7 gated |
| B2 | DESIGN COVERED | category delete requires explicit disposition of contained items |
| B3 | DESIGN COVERED | merge preview and affected relation plan described |
| B4 | DESIGN COVERED | Save / Discard / Stay, safe default Stay |
| B5 | DESIGN COVERED | no Undo on permanent delete without snapshot proof |
| B6 | DESIGN COVERED | aggregate and per-item bulk results |
| C1 | DESIGN COVERED | preflight/dry-run before commit; Stage7 future |
| C2 | DESIGN COVERED | typed strategies and explicit Replace confirmation |
| C3 | DESIGN COVERED | ZIP hard limits restated exactly from canonical spec |
| C4 | DESIGN COVERED | stop, delete temp package, never expose incomplete export |
| C5 | DESIGN COVERED | best-effort per-object import vs whole-library restore atomicity |
| C6 | DESIGN COVERED | safe cancellation boundary/rollback specified |
| D1 | DESIGN COVERED | unified dialog/sheet/report token system, runtime unverified |
| D2 | DESIGN COVERED | 48 dp target design rule, physical validation not done |
| D3 | DESIGN COVERED | non-colour state cues and accessible labels defined |
| D4 | DESIGN COVERED | Escape only closes safe layer; no destructive default focus |
| D5 | DESIGN COVERED | diagnostics privacy constraints specified |
| E1 | DESIGN COVERED | existing action.<domain>.<verb> naming preserved |
| E2 | DESIGN COVERED | 121 unique IDs checked; entry points/gestures are not new handlers |
| E3 | DESIGN COVERED | surface/labels/availability, 121 per-action icon proposals, accessible-name convention and deterministic message-key mapping exist; runtime icon presence remains to be verified in Stage 6 |
| E4 | DESIGN COVERED | same action ID/handler across entry points |
| E5 | DESIGN COVERED | Stage7 actions hidden or unavailable before implementation |
| E6 | DESIGN COVERED | strict typed scopes; mixed selection can't convert silently |
| E7 | DESIGN COVERED | all hard project prohibitions preserved |
| F1 | OWNER DECISION RECORDED | best-effort import with atomicity per object is explicitly owner-accepted in source spec |
| F2 | PROPOSED DEFAULT | Undo only with provable checkpoint and no conflicting update |
| F3 | PROPOSED DEFAULT | deterministic copy names and new IDs |
| F4 | PROPOSED DEFAULT | select-all/invert applies to full current query |
| F5 | PROPOSED DEFAULT | block dangerous retry/undo until outcome reconciliation |

## 3. Requirement-to-artifact traceability

| Requirement group | Canonical source | Stage5 artifact | Verification method |
|---|---|---|---|
| Existing product / source truth | CURRENT_CONTEXT, ADR-001/002, Stage4 contracts | 01 | source tree and exact files read |
| Type separation / entities | spec §§1–2, 18 | 01, 02, 07 | entity boundary review |
| Navigation / responsive IA | spec §§4–7, A3, A12, D | 02, 05 | screen-flow consistency |
| User scenarios | spec §§8–17, 21–23, A/B/C | 03 | scenario-to-action matrix |
| Visual UI | spec §§3–4, 29, D | 04, 05 | contrast math and visual design review |
| Screen coverage | spec §30 and §35 | 05 + SVGs | 21-screen inventory |
| Command IDs and feedback | spec §§12, 25.1, 29.2.10 | 06 | unique ID count + placement matrix |
| Data / application contracts | spec §§18–29 | 07 | typed boundary and error-state review |
| Full owner checklist | spec §29.2.11 | 08 | A1–F5 checklist mapping |
| Stage 6/7 restrictions | spec §§32–33 and CURRENT_CONTEXT 9.10 | all artifacts | gate audit |

## 4. Логические и архитектурные проверки

### 4.1. Palette / Background separation
**PASS at design-contract level.** Separate entity, scope, editors, validators, details views, preview semantics and command IDs. Shared UI components are generic presentation only.

### 4.2. Independent application
**RESOLVED — owner decision 2026-12-03.** Palette and Background apply/unapply independently. The session/application model uses optional branches, no placeholder objects; applying/removing one preserves the other. Keep schemas, repositories and commands separate. Stage6 implementation must conform to 07 §10/§14 and the accepted decision; do not merge the two types.

### 4.3. Reading View / Live Preview capability parity
**OPEN.** Source shows plugin composition with maxBackgroundLayers=8 and Live Preview capability reports 6 while one session is shared. Reconcile contract per adapter before claiming parity. This is a source-level config discrepancy, not proof of a runtime defect.

### 4.4. ADR-002
**BLOCKED by ADR.** No production parser, no new syntax, no source editor semantic UI, no CM6 decorations. Stage5 library UI may be designed independently of semantic markup editing.

### 4.5. UI / storage boundary
**PARTIAL.** Typed UI/application/repository boundaries are defined. The pre-Stage7 persistence transition was underspecified; the proposed test-only in-memory adapter and production write gate are now explicit in 07 §10.1. Owner approval remains required; no storage engine or user-data write is authorized.

### 4.11. Stage 6 до появления постоянного хранилища
**PROPOSED / OWNER REVIEW.** Stage6 UI and interaction tests use a fixture-backed in-memory adapter only in dev/test harness. Production durable-write commands remain unavailable until Stage7 storage is implemented and accepted. No silent fallback from storage failure to volatile state; no access to user data or `data.json` through the interim adapter. See 07 §10.1 and root spec §32.

### 4.6. Category / preferences / history model
**PASS at conceptual level.** Metadata is separate from visual payloads. Category type scope strict; preferences separated per library; Recent events distinguish open vs apply.

### 4.7. Selection + virtualization
**PASS at design-contract level.** Selection uses query snapshot and full result scope, not mounted DOM items. Reconciliation required if query changes.

### 4.8. Dates / sorting
**PASS at design-contract level.** ISO 8601 UTC storage concept; local display; separate created/updated/opened/applied/imported/deleted events; no invented dates.

### 4.9. ZIP and backup
**PASS at specification coverage level; runtime NOT VERIFIED.** ZIP policy and archive structure checks are defined. No ZIP library choice or performance budget has been made; Stage7 spike required. Never infer CPU/time limits without measurements.

### 4.10. Responsive and accessibility
**DESIGN COVERED / NOT VERIFIED on device.** Window-width-based adaptive model, keyboard/screen reader semantics, focus, touch targets and contrast reviewed conceptually. Needs actual device/Obsidian testing in later eligible QA.

## 5. Архитектурный gap register

| Gap ID | Problem | Severity | Proposed resolution | Gate |
|---|---|---|---|---|
| G-01 | Independent apply/unapply contract | RESOLVED — owner decision | optional Palette/Background branches; separate commands/use cases; no placeholders; one branch operation preserves the other | Stage6 implementation conformance tests |
| G-02 | ReadingView 8-layer vs LivePreview 6-layer config | P1 | reconcile adapter-specific render policies and add parity tests | before Stage6 integration |
| G-03 | Stage4 acceptance report stale vs CURRENT_CONTEXT owner state | P2 docs | canonical CURRENT_CONTEXT is source of current owner decision; reconcile docs when authorized | documentation hygiene |
| G-04 | UI framework not selected | P1 | run minimal vanilla/Obsidian API spike; only compare frameworks if measurable need | Stage6.1 |
| G-05 | Storage adapter physical design not pinned | P0 Stage7 | ADR/spike for mobile-safe persistence, transaction/recovery, migrations and data compatibility | Stage7.1 |
| G-06 | ZIP library not selected; CPU/memory/time limits unknown | P0 Stage7 | bounded prototype on target Android/Desktop; security and license review | Stage7.5 |
| G-07 | Owner approval of 121 per-action visual records | P1 | review proposed icons, labels, accessibility-name convention and message-key policy; verify actual icon package in later UI spike | Owner review / Stage6 validation |
| G-08 | Runtime accessibility/layout/performance lack proof | P1 | explicit verification protocol on device; no PASS until executed | Stage8 / QA |
| G-09 | Duplicate Trash semantics across two stable IDs | RESOLVED — owner decision | `action.trash.open` canonical; `action.library.open.trash` deprecated compatibility alias resolved before dispatch; one handler/registration; retain both IDs, no rename/delete | Stage6 registry implementation; verify alias resolver tests |
| G-10 | Stage6 UI before Stage7 persistence | RESOLVED — owner decision | typed repository ports + composition-root adapter selection; shared contract suite; memory adapter test-only; production write capability gated until Stage7 acceptance; typed storage errors, no silent fallback | Stage6/7 implementation; physical storage via Stage7 ADR |

## 6. Проверка границ этапов

### Stage 5 — допустимо в этом комплекте
- source reading and inventory;
- UX and product model;
- screen map and flows;
- visual tokens and static wireframes;
- action catalogue design;
- UI/application contracts;
- gap and consistency audit.

### Stage 6 — не начат
No plugin UI, command handler, view, editor, navigation, component, application use case or implementation code has been written.

### Stage 7 — не начат
No repository, storage adapter, persistence, CRUD, import/export, Trash, operation journal, backup/restore or migration code has been written. Stage7 flows exist only as future UX/contract examples inside Stage5.

## 7. Открытые решения владельца

1. Verify the accepted independent Palette/Background apply/unapply contract in Stage6 implementation and conformance tests.
2. Approve visual tokens or request color changes, especially muted text #8A8A94 and interactive outline #7A7A86.
3. Accept the fixed AMOLED UI namespace proposal --esds-ui-* separate from note styling --esds-*.
4. Choose medium-width navigation behavior (rail only vs rail + conditional details pane).
5. Confirm whether global search across both types is included in first UI version or deferred.
6. Confirm proposed 48 dp target and focus treatment.
7. Review final per-action registry visual records and message keys before Stage5 sign-off.
8. Confirm technical defaults F2–F5 or propose alternatives.
9. Verify the approved G-09 alias mapping in Stage6 registry implementation and single-dispatch tests.
10. Verify the approved G-10 repository-port contract, capability gating and adapter conformance in Stage6/7; select physical persistence only through Stage7 ADR.

## 8. READY FOR OWNER REVIEW criteria

This package is prepared for review as a coherent design proposal. Before final Stage5 acceptance:
- owner reviews open decisions in section 7;
- owner reviews the per-action record proposals in 06_ACTION_RECORDS.md (G-07);
- check all visual examples and responsive rules against owner's expectations;
- preserve the accepted G-01 independent Palette/Background contract in Stage6; do not introduce implicit coupling;
- preserve the approved G-09 alias/canonical mapping without duplicate handlers;
- preserve the G-10 port/adapter boundary and production persistence gate;
- verify all files and mockup assets on GitHub.

**Recommended current status:** READY FOR OWNER REVIEW — DESIGN PROPOSAL. G-01/G-09/G-10 owner decisions are resolved; remaining design review and unverified device QA limits remain. This does not mean Stage5 accepted.

## 9. Next gates

- Stage5: owner review and explicit acceptance only.
- Stage6: do not begin until Stage5 is accepted and prerequisite work is satisfied; implement the approved G-09/G-10 contracts without changing their semantics.
- Stage7: do not begin until Stage5 is accepted, Stage6 interfaces are stable and Stage7.1 storage/schema ADR is approved.
