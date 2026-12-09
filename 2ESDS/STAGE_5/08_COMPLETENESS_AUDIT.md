# 5.8 — Проверка полноты и подготовка к приёмке

**Статус:** OWNER ACCEPTED WITH CONDITIONS — 2026-12-03 (documentation conditions recorded; implementation and runtime evidence remain separate)  
**Не является:** Stage 6 authorization, runtime PASS или подтверждением реализации.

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
- separate Stage 6 start authorization and implementation/runtime evidence.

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

### 4.3. Reading View / Live Preview capability parity — G-11
**OWNER DECISION RECORDED: G11-C (2026-12-03).** Keep surface-specific limits. Preserve the complete Background layer plan in the session; resolve `AdapterCapabilities` for each surface; build a separate deterministic Render Plan per adapter; report every omitted layer by stable layer ID and reason. The currently observed source values (Reading View/controller 8; Live Preview 6) are surface-specific starting values, not a promise of identical output and not measured performance limits. Do not silently raise either cap. This resolves the design decision; implementation and adapter conformance tests remain future work.

### 4.4. ADR-002
**SEPARATE DEPENDENCY — not a blocker for independent library work.** ADR-002 remains PROPOSED. No production parser, new syntax, source-editor semantic UI or CM6 decorations until ADR-002 is accepted. Library UI and other independent Stage 6 work may be planned without semantic-markup editing.

### 4.5. UI / storage boundary
**OWNER DECISION RECORDED — G-10.** Typed UI/application/repository boundaries, explicit composition-root adapter selection, shared contract suite, dev/test-only in-memory adapter and production write gate are accepted in 07 §10.1. Physical storage remains a Stage 7 ADR/spike. No user-data write is authorized by this design decision.

### 4.11. Stage 6 до появления постоянного хранилища
**ACCEPTED DESIGN — G-10.** Stage 6 UI and interaction tests use a fixture-backed in-memory adapter only in dev/test harness. Production durable-write commands remain unavailable until Stage 7 storage is implemented and accepted. No silent fallback from storage failure to volatile state; no access to user data or `data.json` through the interim adapter. See 07 §10.1 and root spec §32.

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
| G-02 | ReadingView 8-layer vs LivePreview 6-layer config (G-11) | RESOLVED AT DESIGN LEVEL — G11-C | keep per-surface AdapterCapabilities; preserve full plan; adapter-specific clipping/Render Plan; diagnostics for omitted layer IDs and reasons | Stage6 adapter implementation and conformance tests |
| G-03 | Stage4 acceptance report stale vs CURRENT_CONTEXT owner state | P2 docs | canonical CURRENT_CONTEXT is source of current owner decision; reconcile docs when authorized | documentation hygiene |
| G-04 | UI framework not selected | P1 | run minimal vanilla/Obsidian API spike; only compare frameworks if measurable need | Stage6.1 |
| G-05 | Storage adapter physical design not pinned | P0 Stage7 | ADR/spike for mobile-safe persistence, transaction/recovery, migrations and data compatibility | Stage7.1 |
| G-06 | ZIP library not selected; CPU/memory/time limits unknown | P0 Stage7 | bounded prototype on target Android/Desktop; security and license review | Stage7.5 |
| G-07 | Owner approval of 121 per-action visual records | P1 | review proposed icons, labels, accessibility-name convention and message-key policy; verify actual icon package in later UI spike | Owner review / Stage6 validation |
| G-08 | Runtime accessibility/layout/performance lack proof | FINAL QA — NOT VERIFIED | retain verification protocol; do not claim PASS before actual Desktop/Android evidence | Stage8 / final QA; not a blocker for independent work |
| G-09 | Duplicate Trash semantics across two stable IDs | RESOLVED — owner decision | `action.trash.open` canonical; `action.library.open.trash` deprecated compatibility alias resolved before dispatch; one handler/registration; retain both IDs, no rename/delete | Stage6 registry implementation; verify alias resolver tests |
| G-10 | Stage6 UI before Stage7 persistence | RESOLVED — owner decision | typed repository ports + composition-root adapter selection; shared contract suite; memory adapter test-only; production write capability gated until Stage7 acceptance; typed storage errors, no silent fallback | Stage6/7 implementation; physical storage via Stage7 ADR |
| G-11 | Surface-specific Background layer caps and omitted-layer transparency | RESOLVED AT DESIGN LEVEL — G11-C | per-surface AdapterCapabilities; full session plan; adapter-specific Render Plan; deterministic clipping and diagnostics by layer ID/reason; retain observed 8/6 until measured evidence justifies change | Stage6 adapter implementation and conformance tests |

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

## 7. Non-blocking follow-up backlog

The owner has directed that non-critical visual, interaction-polish and default-selection details must not repeatedly stop independent development. Carry these items forward and review them once in the consolidated integration pass:

1. Verify the accepted independent Palette/Background apply/unapply contract in implementation and conformance tests.
2. Review visual tokens (including muted text and outline) against actual UI rendering.
3. Finalize the fixed UI token namespace and medium-width navigation details.
4. Decide first-release global-search scope if it affects the implementation plan.
5. Verify touch-target and focus treatment during final device QA.
6. Review per-action visual records and message keys during integration; preserve all stable Action IDs.
7. Confirm F2–F5 operational defaults when implementing those workflows.
8. Verify G-09 alias mapping and G-10 repository-port/capability-gating conformance in implementation.
9. Implement and verify G-11 per-surface adapter capability behavior.

These are not blanket waivers: a concrete safety, data-integrity, semantic-ID, type-boundary, API-contract or compatibility defect remains a blocker for the affected workstream only. Unrelated work should continue.

## 8. Stage 5 owner decision and conditions

**Owner decision (2026-12-03): ACCEPT WITH CONDITIONS.** The accepted conditions are recorded in this documentation update: Action ID source-of-truth clarification (A), G-11 decision and contract (B), Preview non-mutation invariant (C), and revised policy-driven pagination defaults (D). The conditions are documentation/contract clarifications; they do not authorize plugin-code changes or Stage 6.

The following remain explicitly NOT VERIFIED and are deferred to final QA: Desktop/Android rendering and interaction, accessibility behavior, real memory/frame timing and large-library performance. They are not blockers for independent design/implementation work, but no PASS may be claimed without evidence.

Preserve G-01 independent Palette/Background behavior, G-09 canonical Trash ID + deprecated alias, G-10 typed repository ports and production write gate, and G-11 per-surface render capabilities. Verify these in the relevant implementation stages. Check all files and mockup assets on GitHub as part of this documentation delivery.

## 9. Next gates

- Stage 5 owner decision is recorded as **ACCEPT WITH CONDITIONS**; documentation conditions are captured in this branch.
- Stage 6 remains **NOT STARTED / NOT AUTHORIZED**. It requires separate explicit owner authorization; when authorized, proceed with independent ready work and do not let final device QA or non-critical polish stall unrelated tasks.
- Stage 7 remains **NOT STARTED**; it depends on stable Stage 6 interfaces and an approved Stage7.1 storage/schema ADR.
- ADR-002 remains PROPOSED; production parser and new note syntax remain prohibited.


## Cycle 04 implementation reconciliation — 2026-12-09

The earlier "Stage 6 not started/authorized" and "Stage 7 not started" statements
are historical snapshots and are superseded by later owner-authorized Stage 6
and Stage 7 execution tasks. They are not current project status.

### F03 catalog implementation

The current 2ESDS branch implements all nine canonical sort choices, persists
canonical keys while accepting legacy preference values, and uses
`updatedAt` descending as the default with normalized-name/stable-ID ties.
Unknown `lastUsedAt` values remain a separate bucket. Recents use
`lastOpenedAt`; opening an item does not update `lastUsedAt`, while a
successful saved-object apply/use does.

Gallery rendering uses cursor continuation with a 50-item maximum, query-bound
cursor tokens, a bounded sorted-query cache, cached category summaries and
binary-search continuation. The library bridge indexes open events in one
pass. Search relevance is ordered by exact name, exact category, exact tag,
word prefix, partial name and payload description; user-selected sort is the
tie-break. Filter chips are removable, Reset preserves the query, and custom
date bounds are supported.

**F03 remains PARTIAL** for two evidence-backed reasons: the durable
`LibraryRecord` has tags and payload description but no separate keyword
field, so exact keyword matching is not yet a persisted search dimension; and
large-library Android memory/frame-time measurements have not been performed.
The optional `CatalogItem.keywords` projection is supported, but the current
Library bridge does not fabricate keywords from unrelated fields. Virtualization
remains deferred until measured evidence justifies it.

### Current gate status

Automated CI for the exact Cycle 04 head is pending. Source-level changes are
not called verified until typecheck, lint, formatting, unit tests and production
build pass on that exact head. Desktop/Android host QA and large-library
performance remain NOT VERIFIED; owner-waived host checks do not become PASS.
