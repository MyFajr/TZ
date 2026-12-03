# 6.7 — Integration, QA и Acceptance

## 1. Цель

Доказать, что все Stage 6 features согласованы между собой и выполняют Stage 5 contracts. Макет, typecheck или unit test не выдаётся за полную runtime/device acceptance.

## 2. Тестовая пирамида

### 2.1 Contract tests
- Shared repository-port contract suite.
- Fixture-backed in-memory adapter passes this suite in Stage 6.
- Stage 7 durable adapter must later run the same suite.
- Typed errors, revision conflict, capabilities, paging, idempotency, cancellation and operation outcomes covered.

### 2.2 Unit tests
- pure domain policies and validators;
- query ranking/tie-break;
- capability resolver;
- alias resolver;
- operation state transitions;
- selection snapshot;
- editor draft/validation;
- G-11 RenderPlan and diagnostics.

### 2.3 Integration tests
- UI -> dispatcher -> use case -> repository port -> presenter;
- Palette and Background independent apply/unapply;
- catalog query and stale response handling;
- editor preview isolation;
- selection and bulk result reporting;
- hidden Stage 7 actions.

### 2.4 Lifecycle tests
- view open/close/reopen;
- duplicate leaf behavior;
- modal open/close and focus return;
- plugin unload/reload;
- no orphan DOM/Obsidian listeners, observers, timers, subscriptions or async jobs.

### 2.5 Accessibility checks
- keyboard navigation;
- visible focus and focus not obscured;
- modal dialog focus behavior;
- accessible names/descriptions;
- status not color-only;
- text scaling and narrow pane;
- touch hit areas against 48 dp product target;
- screen-reader labels and restrained announcements;
- reduced motion.

### 2.6 Performance checks
Measure user-visible interactions: initial catalog render, search response, filter/sort, grid/list switch, scrolling, thumbnail work, details open, paging and memory after repeated open/close. Use same fixture sizes and device/runtime conditions for comparisons. Record device, Obsidian version, plugin build, library size, warm/cold state, sample count and methodology.

Do not invent numeric budgets. Derive budgets from product requirements and target-device measurements; if none exist, report measurements and propose thresholds for owner approval. Do not treat web INP thresholds as direct Obsidian plugin acceptance without validating instrumentation and applicability.

## 3. Cross-cutting invariant suite

Required conformance checks:
- 30 Semantic IDs and five groups unchanged;
- Palette/Background schemas, validators, repositories and apply state separate;
- G-01 independent apply/unapply;
- G-09 alias canonicalization and one handler;
- G-10 typed ports, explicit adapter selection, test-only memory, production write gate;
- G-11 full source plan, surface-specific capabilities, deterministic plans, omitted-layer diagnostics;
- Preview non-mutation;
- no table cell/row/column backgrounds;
- no Light/Dark variants;
- no 32 decorative Callouts or ::: syntax;
- ADR-002 parser gate preserved;
- 121 Action IDs and 13 feedback profiles retained.

## 4. Traceability

Каждое §36 acceptance criterion должно быть связано с:
1. Stage 5 source section;
2. Stage 6 substage/task ID;
3. UI component/use case/port boundary;
4. test case;
5. evidence artifact;
6. status and blocker.

Не создавать альтернативный список требований, который расходится с §36. Использовать matrix as a view of canonical requirements, not replacement.

## 5. Evidence ledger

Каждая проверка записывает:
- evidence ID;
- exact requirement/test ID;
- commit/build SHA where relevant;
- environment (OS/device, Obsidian version);
- command or repeatable steps;
- expected result;
- actual result;
- date;
- log/screenshot/report link;
- status;
- known limitations.

Не включать личные данные, содержимое пользовательских заметок или секреты. Скриншот без описания окружения и повторяемых шагов не является достаточным доказательством для сложного поведения.

## 6. Defect severity and work continuation

Block only the affected workstream for:
- data integrity/safety;
- stable ID or schema violation;
- Palette/Background type crossing;
- API contract break;
- irreversible or ambiguous mutation;
- security issue;
- unresolvable dependency.

Non-critical visual polish, unmeasured defaults and independent P1/P2 improvements enter one consolidated backlog and do not repeatedly stop unrelated work. This preserves Stage 5 owner execution principle.

## 7. Final acceptance report

Report:
- Stage 6 P0 criteria status;
- §36 traceability coverage;
- tests executed and results;
- runtime/device/accessibility/performance evidence;
- unresolved issues and severity;
- P1/P2 carry-over;
- G-04/G-07/G-08 status;
- G-01/G-09/G-10/G-11 conformance;
- explicit owner decision.

Stage 6 cannot be marked complete solely because all substage documents exist or CI is green.

## 8. Gate 6.7

All Stage 6 P0 criteria have evidence or a clearly stated owner-visible blocker. No critical contract regression. Runtime/device/performance claims match evidence. Stage 7 persistent write capability remains disabled until its own acceptance.
