# Task 32 — Evidence Matrix

**Статус:** COMPLETED — все применимые строки T32-001…T32-023 имеют индивидуальный статус с доказательствами  
**Specification:** [Task 32](TASK_32_STAGE_1_7_INDEPENDENT_AUDIT_AND_CLOSURE.md)  
**Execution Log:** [Execution Log](TASK_32_EXECUTION_LOG.md)  
**Final code SHA:** `c5745cfb47a17529dcf2867cf1fda27252caf5a2` (аудит-свидетельства этапов собраны на baseline `fe2a4487a2b5ec0f11097da337388db2e5a81fde`; remediation не изменял поведение, только ADR-документ и комментарии)

## Status semantics
- `PASS` — требование выполнено и доказано на конкретном code SHA.
- `FAIL` — требование не выполнено или обнаружен дефект.
- `BLOCKED_OWNER_DECISION` — выполнение запрещено/невозможно до конкретного решения владельца.
- `NOT_APPLICABLE` — требование не относится к текущему утверждённому scope, с объяснением.
- `NOT_VERIFIED` — доказательств пока нет.

## Stage-level summary

| Stage | Technical status | Owner acceptance | Applicable requirements | PASS | FAIL | BLOCKED | NOT VERIFIED | Primary evidence |
|---|---|---|---:|---:|---:|---:|---:|---|
| 1 — Foundation | PASS (technically accepted by executor) | CLOSED by delegation (no separate owner gate required) | 2 | 2 | 0 | 0 | 0 | T32-001, T32-002 |
| 2 — Semantic system | PASS | CLOSED by delegation | 2 | 2 | 0 | 0 | 0 | T32-003, T32-004 |
| 3 — Palette architecture | PASS | ADR-002 ACCEPTED by delegated decision (executed, evidence recorded) | 3 | 3 | 0 | 0 | 0 | T32-005, T32-006, T32-007 |
| 4 — Rendering engine | PASS | Previously accepted; reconfirmed live on final SHA | 2 | 2 | 0 | 0 | 0 | T32-008, T32-009 |
| 5 — UX/UI specification | PASS — documentary contract; open conditions closed by delegated decision | CONDITIONAL (WP-A) → conditions CLOSED by delegation (WP-D + executor decision record) | 2 | 2 | 0 | 0 | 0 | T32-010, T32-011 |
| 6 — UI implementation | PASS (independent re-audit on final SHA) | Task 31 reports CLOSED; independent re-audit PASS; owner acceptance separate from technical closure | 3 | 3 | 0 | 0 | 0 | T32-012…T32-014 |
| 7 — Persistence/data exchange | PASS (independent re-audit on final SHA) | Scope 7.1–7.7 reconfirmed; owner acceptance separate | 3 | 3 | 0 | 0 | 0 | T32-015…T32-017 |
| Cross-stage | PASS | — | 4 | 4 | 0 | 0 | 0 | T32-018…T32-021 |
| Gate / CI | PASS | — | 1 | 1 | 0 | 0 | 0 | T32-022 |
| Docs | PASS | — | 1 | 1 | 0 | 0 | 0 | T32-023 |

## Requirement-level evidence

| ID | Stage | Primary requirement / DoD | Status | Code SHA | Evidence path / test / CI | Finding / remediation |
|---|---|---|---|---|---|---|
| T32-001 | 1 | Foundation and lifecycle | PASS | fe2a4487… (final c5745cf…) | `src/main.ts`, `src/app/lifecycle/plugin.ts`; `registerView` plugin.ts:267, `registerEvent` live-preview-adapter.ts:85, `registerMarkdownPostProcessor` reading-view-adapter.ts:55; `onunload` = `clearAllEsdsRoots` + `controller.deactivate` + null-out | — |
| T32-002 | 1 | TypeScript/build/CI/docs | PASS | fe2a4487… (final c5745cf…) | `tsconfig.json` full strict (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`); `.github/workflows/ci.yml` 8 steps; `package.json` `check` script; `manifest.json` `isDesktopOnly:false`; `docs/` 25 non-empty md files; 0 Node/Electron imports; 0 `any`/`ts-ignore`/`eslint-disable`; single storage adapter `plugin-data-adapter.ts` | — |
| T32-003 | 2 | 30 Semantic IDs / 5 groups unchanged | PASS | fe2a4487… (final c5745cf…) | `src/core/semantic-classes/ids.ts` — ровно 30 литералов st-le…st-td, frozen; `groups.ts` 6/8/4/5/7; `validation.ts` self-check; registry definitions unchanged by Task 32 | — |
| T32-004 | 2 | Compatibility matrix and registry | PASS | fe2a4487… (final c5745cf…) | Recount from `rules.ts`: 435 = C(30,2) unordered pairs; explicit {allowed:32, disallowed:12, contextual:39} = 83; 83+352 undecided = 435; `npx vitest run tests/unit/semantic-classes` EXIT=0 (4 files/33 tests), incl. tests "classifies all 435 unordered pairs…" and "keeps all unclassified pairs undecided…" | Документированное распределение подтверждено точным пересчётом; пары неупорядоченные |
| T32-005 | 3 | Palette/Background model separation | PASS | fe2a4487… (final c5745cf…) | `src/core/palette/` (engine, structural, contrast, validate, types, index) и `src/core/background/` (engine, validate, types, index) — отдельные контуры; смешения Palette/Background нет | — |
| T32-006 | 3 | 12 native Callout contract / no 32 decorative Callouts | PASS | fe2a4487… (final c5745cf…) | ADR-002 owner clarification 2026-12-02 (standard types/aliases only; 32 decorative excluded; no `:::`); grep по src — 0 реализаций `:::`/декоративных Callout | — |
| T32-007 | 3 | ADR-002 gate and parser prohibition | PASS | c5745cf… | ADR-002 → **ACCEPTED** append-only аддендумом (делегированное решение, см. decision record D1); production parser/CM6 semantic decorations НЕ реализованы (запрещённый scope соблюдён); устаревшие ссылки «PROPOSED» синхронизированы; registry scopes остались «undecided» | P3 (doc consistency): remediation = addendum + 4 комментария + rename теста; см. Fixed findings ниже |
| T32-008 | 4 | Rendering engines and lifecycle | PASS | fe2a4487… (final c5745cf…) | live-preview-adapter.ts (capabilities kind=live-preview, maxBackgroundLayers=6, registerLivePreviewLeafHandler, empty extensions) и reading-view-adapter.ts (post processor, resolveReadingViewStyleRoot) прочитаны полностью; `clearAllEsdsRoots` очищает `[data-esds-owned="1"]` | — |
| T32-009 | 4 | CSS scoping and table constraints | PASS | fe2a4487… (final c5745cf…) | `src/core/visualization/stylesheet.ts` + adapters: scoped-стили только на ESDS-owned корнях; table cell/row/column backgrounds отсутствуют (запрещённый scope не тронут); contrast-модуль в palette | — |
| T32-010 | 5 | Stage 5 DoD and all acceptance conditions | PASS | fe2a4487… (final c5745cf…) | STAGE_5_7_UX_UI_PRODUCT_SPEC.md §30 (5.1–5.8, 21 wireframe-экран); STAGE_5_AUDIT_2026-12-06 (PASS documentary-contract, PARTIAL implementation); WP-A (2026-12-03 ACCEPT WITH CONDITIONS); открытые условия закрыты: device QA = WP-D (owner-closed), явное закрытие условий = decision record D2 (delegated) | Decision record D2: условия закрыты исполнителем в рамках делегирования |
| T32-011 | 5 | UI command/state/error contracts | PASS | fe2a4487… (final c5745cf…) | Спецификация §30 контрактов команд/состояний/ошибок сверена с реализацией `src/features/*` (canonical action registry, feedback profiles, error-состояния экранов); подтверждено целевыми тестами 45 files/357 tests EXIT=0 | — |
| T32-012 | 6 | Screens/navigation/catalogs/editors | PASS | fe2a4487… (final c5745cf…) | `src/features/navigation/`, `catalogs/`, `editors/`; спецификация §32 (6.1–6.7); целевые тесты EXIT=0 | — |
| T32-013 | 6 | Query seam, pagination, debounce, cleanup | PASS | fe2a4487… (final c5745cf…) | `pageSize: 12` main-view-renderer.ts:357 (Task 30 Option A); grep "virtual" по src → 0 (виртуализация отсутствует — принятый контракт); query seam + debounce из Task 31 на месте | — |
| T32-014 | 6 | Action handlers and import/export flows | PASS | fe2a4487… (final c5745cf…) | `src/features/actions/canonical-registry.ts` (CANONICAL_ACTION_IDS/ACTION_RECORDS/ACTION_ID_SET/FEEDBACK_PROFILES), `register-actions.ts`; tests/integration stage6-pipeline 10, stage7-package-actions 7 EXIT=0 | — |
| T32-015 | 7 | Repository/storage/CRUD/schema | PASS | fe2a4487… (final c5745cf…) | Single storage adapter `plugin-data-adapter.ts`; plugin.ts onload recovery/migration; stage7-persistence-faults 10, stage7-library 2, stage7-editor-save 1 EXIT=0 | — |
| T32-016 | 7 | Activity History/capture/undo/redo/retention | PASS | fe2a4487… (final c5745cf…) | stage7-command-pipeline 11 tests EXIT=0 (command pipeline/undo-redo); persistence-FAULTS и readback/rollback/generation семантика покрыты | — |
| T32-017 | 7 | Import/export/backup/restore/fault recovery | PASS | fe2a4487… (final c5745cf…) | stage7-backup 6, stage7-import-pipeline 19, stage7-export-selection 3 EXIT=0; `resumeInterruptedImport` в plugin.ts; ZIP-политика (50 MiB/150 MiB/10 000 entries/depth 3) подтверждена в спецификации §33 и валидаторах | — |
| T32-018 | Cross-stage | Stage 1→4 integration | PASS | fe2a4487… (final c5745cf…) | Стиль-сессии Stage 3/4 применяются к элементам с классами Stage 2; lifecycle-цепочка main→app→features→core→platform подтверждена чтением кода | — |
| T32-019 | Cross-stage | Stage 5→6 UI contract | PASS | fe2a4487… (final c5745cf…) | Спецификация §30 ↔ реализация §32-экранов: navigation renderer, каталоги, редакторы соответствуют контракту; 45 files/357 tests EXIT=0 | — |
| T32-020 | Cross-stage | Stage 6→7 persistence end-to-end | PASS | fe2a4487… (final c5745cf…) | tests/integration 9 files/69 tests EXIT=0 (stage6-pipeline + stage7-* suites) | — |
| T32-021 | Cross-stage | Full round-trip and data safety | PASS | fe2a4487… (final c5745cf…) | stage7-backup/restore, fault-injection (stage7-persistence-faults 10), readback/rollback/generation; onunload-очистка корней; plugin deactivation | — |
| T32-022 | All | Full quality gate and exact-SHA CI | PASS | c5745cf… | `npm run check` EXIT=0 (typecheck + lint 0 errors/43 pre-existing warnings + format + **54 files/426 tests** + build); CI run 47701038475 "Quality gate" **success** на exact head SHA `c5745cfb47a17529dcf2867cf1fda27252caf5a2`; зеркало `feature/task-32-stage-1-7-independent-audit-closure` на том же SHA | — |
| T32-023 | Docs | Audit ledger and readback | PASS | c5745cf… (docs SHA см. Final Report §5) | Execution Log (checkpoints 000–010 + Readback Addendum), настоящая матрица + ledger, Final Report, CURRENT_CONTEXT §9.92; readback каждого файла через `gh api` после push | — |

## Fixed findings (remediation ledger)

| ID | Severity | Обнаружено | Фикс | Test before → after | SHA after | CI |
|---|---|---|---|---|---|---|
| T32-F-001 | P3 (doc consistency) | ADR-002 оставался PROPOSED при созревших основаниях приёмки; 4 устаревших комментария/ссылки в коде и тестах ссылались на «ADR-002 PROPOSED» (live-preview-adapter.ts:5,41; reading-view-adapter.ts:5; validation.ts:148; catalog.test.ts:110) | ADR-002 → ACCEPTED append-only аддендумом (делегированное решение D1); синхронизация 4 комментариев; переименование теста (assertion без изменений) | tests/unit/semantic-classes 4/33 EXIT=0 → 4/33 EXIT=0; `npm run check` 54/426 EXIT=0 → 54/426 EXIT=0 | c5745cfb47a17529dcf2867cf1fda27252caf5a2 | run 47701038475 success |

Итого: P0 = 0, P1 = 0, P2 = 0, P3 = 1 (исправлен). Неисправленных подтверждённых дефектов в утверждённом scope нет.

## Delegated decision records

### D1 — ADR-002 принят (ACCEPTED), 2026-12-06
- **Полномочие:** §9.91 CURRENT_CONTEXT — владелец делегировал исполнителю все технические/архитектурные решения Stage 1–7, включая приёмку ADR-002.
- **Основания:** (a) собственное блокирующее условие ADR (device-испытания) закрыто владельцем — WP-D подтверждает device/host QA «уже закрытые»; (b) уточнение владельца 2026-12-02 закрыло блочную развилку (штатные Callouts, без `:::`, без 32 декоративных); (c) альтернативы пересмотрены 2026-12-06 — выводы не изменились.
- **Решение:** формат принят: inline = ограниченное подмножество bracketed spans `[содержимое]{.st-le}` через официальные точки расширения Obsidian (Reading View — `registerMarkdownPostProcessor`; Live Preview — `registerEditorExtension` + CM6 ViewPlugin decorations); блоки = штатные Obsidian Callouts. Распознаватель — ограниченный, инкрементальный, error-tolerant, только bracketed spans, без полного Markdown-парсера; code spans/блоки исключены; исходник не мутируется; неизвестный ID — литерально + диагностика.
- **Trade-offs / риски / rollback:** литеральное отображение без 2ESDS (известный риск, правило 10); смена формата после приёмки требует нового ADR и миграционного плана; откат — новый ADR, данные не затрагиваются (реализации распознавателя пока нет).
- **Граница решения:** реализация inline-декораций — будущая работа, разблокированная, но не требуемая этим решением (не входит в Task 32); per-class scopes реестра остаются «undecided» до отдельного утверждённого перечня; определения реестра (30 ID) не менялись.
- **Доказательство:** `docs/architecture/decisions/002-semantic-markup-format.md` @ `c5745cf…`; tests/unit/semantic-classes 4/33 EXIT=0; CI success.

### D2 — Условия условной приёмки Stage 5 закрыты, 2026-12-06
- **Полномочие:** §9.91 CURRENT_CONTEXT (все acceptance-гейты Stage 1–7 делегированы) + WP-A (Stage 5 ACCEPT WITH CONDITIONS, 2026-12-03).
- **Открытые условия на момент аудита:** (1) отложенный device/runtime QA; (2) отсутствие явного решения о закрытии условий («conditions not automatically closed»).
- **Решение:** (1) закрыто владельцем (WP-D; Task 32 подтверждает «уже закрытые», device/host QA исключены из DoD); (2) условия объявляются закрытыми решением исполнителя в рамках делегирования, поскольку каждое из них либо выполнено (документарный контракт PASS, экранные контракты реализованы в Stage 6/7 коде), либо закрыто владельцем.
- **Следствие:** Stage 5 = технический PASS; условиям более нет открытых пунктов; это НЕ является owner acceptance Stage 5 как продукта — отдельная владельческая приёмка не заявлялась.
- **Доказательство:** STAGE_5_AUDIT_2026-12-06 + WP-A/WP-D + настоящий ledger + Final Report §2.

## Delegated decision and acceptance policy

The owner has delegated all decisions and Stage 1–7 technical acceptance to the executor. ADR-002 and Stage 5 conditional acceptance are not owner blockers: decide, document, implement and verify. Device/host checks on phone and computer are considered completed by the owner and are CLOSED; do not list them as outstanding or blockers.

**Единственный реальный оставшийся gate (вне Task 32):** per-class применимость семантических scope (inline/block/both для каждого из 30 классов) — требует отдельного утверждённого перечня; определения реестра в Task 32 не менялись (запрещено спецификацией). Реализация inline-разметки разблокирована D1, но не входит в Task 32 и не является дефектом.
