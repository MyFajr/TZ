# 2ESDS — Stage 6

**Статус:** DETAILED DESIGN SPECIFICATION PUBLISHED / TECHNICAL REVIEW ACCEPT WITH CONDITIONS  
**Версия комплекта:** 1.0  
**Дата:** 3 декабря 2026  
**Production Stage 6 implementation:** NOT AUTHORIZED. Wave 0 documentation and the isolated G-04 spike were explicitly authorized by the owner on 3 December 2026; Wave 1 still requires a separate decision.

## Главная точка входа

**[Открыть подробное техническое задание Stage 6](SPECIFICATION/README.md)**

Внутри:
- область, ограничения и управление требованиями;
- архитектура модулей и G-04 UI technology spike;
- typed contracts, Capability Map, G-01/G-09/G-10/G-11;
- подробные задания 6.1–6.7 с deliverables, tests и gates;
- интеграционная QA, evidence ledger и трассировка к Stage 5 §36;
- протокол эффективной работы ИИ без повторных чтений и пустых остановок;
- современные исследования и реестр решений.

## Структура

| Документ | Назначение |
|---|---|
| [SPECIFICATION/README.md](SPECIFICATION/README.md) | Навигация и нормативная карта подробного ТЗ |
| [00 — Scope & Governance](SPECIFICATION/00_SCOPE_AND_GOVERNANCE.md) | Границы, статусы, источники истины, ограничения |
| [01 — Architecture](SPECIFICATION/01_ARCHITECTURE_AND_BOUNDARIES.md) | Слои, модули, зависимости, G-04 |
| [02 — Shared Contracts](SPECIFICATION/02_SHARED_CONTRACTS_AND_CAPABILITIES.md) | Ports, capabilities, operations, async, cache, G-01/G-09/G-10/G-11 |
| [6.1 — UI Foundation](SPECIFICATION/06_1_UI_FOUNDATION.md) | UI primitives, tokens, responsive, accessibility |
| [6.2 — Navigation](SPECIFICATION/06_2_NAVIGATION.md) | ItemView, routes, state, lifecycle |
| [6.3 — Catalogs](SPECIFICATION/06_3_CATALOGS.md) | Palette/Background catalogs, query, paging |
| [6.4 — Actions](SPECIFICATION/06_4_ACTIONS_PREVIEW_FEEDBACK.md) | Action Registry, dispatch, feedback, Preview/Apply |
| [6.5 — Editors](SPECIFICATION/06_5_EDITORS.md) | Separate editors, draft, validation, save gate |
| [6.6 — Selection & Bulk](SPECIFICATION/06_6_SELECTION_BULK.md) | Typed selection, query snapshot, bulk results |
| [6.7 — Integration & QA](SPECIFICATION/06_7_INTEGRATION_QA_ACCEPTANCE.md) | Contract/unit/integration/accessibility/performance evidence |
| [09 — AI Execution Protocol](SPECIFICATION/09_AI_EXECUTION_PROTOCOL.md) | Task waves, parallelism, token/context efficiency, stop rules |
| [10 — Research & Decisions](SPECIFICATION/10_RESEARCH_AND_DECISIONS.md) | Источники, выводы и открытые gates |
| [WAVE_0/README.md](WAVE_0/README.md) | Завершение Wave 0, §36 traceability, task ledger, G-04 evidence, architecture checks and risks |
| [PLAN_V1.md](PLAN_V1.md) | Неизменённая архивная копия первоначального плана 1.0 |

## Как устроено ТЗ

README — входная карта, а не место для дублирования всей спецификации. Каждый файл SPECIFICATION отвечает за отдельную область и является основным местом для требований этой области. Общие правила находятся в 00–02; подэтапные требования — в 6.1–6.7; метод работы — в 09; источники — в 10.

При конфликте действует утверждённый Stage 5 и решения владельца. Подробное ТЗ Stage 6 уточняет их, но не меняет. PLAN_V1 сохранён для истории и общего контекста.

## Границы этапов

- Stage 6: UI, navigation, catalogs, actions, editors, selection and UI integration/QA.
- Stage 7: физическое хранение, durable writes, migrations, CRUD persistence, import/export, Trash, backup/restore. Не входит в Stage 6.
- ADR-002: production parser/CM6 semantic decorations запрещены до принятия ADR.
- Wave 0 and the limited isolated G-04 spike are authorized and recorded in WAVE_0/. Wave 1 and production Stage 6 implementation remain gated by a separate owner decision.

## Основные источники

- [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md)
- [Stage 5](../STAGE_5/README.md)
- [Stage 5 contracts 5.7](../STAGE_5/07_INTERACTION_DATA_CONTRACTS.md)
- [Stage 5 completeness audit 5.8](../STAGE_5/08_COMPLETENESS_AUDIT.md)
- [Основная спецификация Stage 5–7](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md)

## Последний checkpoint — Grok preparation / Stage 6

- Техническое направление Stage 6: **ACCEPT WITH CONDITIONS** по делегированному review; подробности и границы — в [отчёте Grok](EXTERNAL_AUDIT/GROK_PREPARATION_REPORT_2026-12-03.md) и [CURRENT_CONTEXT](../CURRENT_CONTEXT.md#923-техническое-согласование-stage-6-и-отчёт-grok--3-декабря-2026).
- Android/Desktop device/runtime QA отложены; NOT VERIFIED. Performance NOT MEASURED. Доступные автоматизированные проверки не отменены.
- Отчёт Grok сохранён со статусом REPORTED, не независимо подтверждённый аудит.
- Wave 0 documentation is complete: §36 traceability, dependency-aware ledger, G-04 plan/results, architecture-check design and risk register are published in WAVE_0/.
- G-04 disposable branch was created from Stage 4 HEAD ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec. Source diff is limited to four files under src/spikes/g04 and tests/spikes/g04. CI #116 on the tested source state completed SUCCESS: typecheck, lint, format, tests and build all passed. A later branch commit only updated the spike README evidence note. Technical recommendation: ACCEPT WITH CONDITIONS for Vanilla TypeScript + native Obsidian API; owner decision remains pending.
- Android/Desktop runtime QA was not performed. Accessibility runtime is NOT VERIFIED; performance is NOT MEASURED.
- Wave 1 and production Stage 6 implementation have not started and require a separate owner decision. Stage 7 remains NOT STARTED; ADR-002 remains PROPOSED.
- Следующий шаг: owner review and decision on the G-04 recommendation. Do not start Wave 1 or production Stage 6 before explicit approval.
