# 2ESDS — Stage 6: подробное техническое задание

**Версия:** 1.0  
**Дата:** 3 декабря 2026  
**Статус:** DESIGN SPECIFICATION / TECHNICAL REVIEW ACCEPT WITH CONDITIONS  
**Область:** только проектирование и документальная фиксация Stage 6  
**Кодовая реализация:** NOT AUTHORIZED этим документом; требуется отдельное явное разрешение владельца.

## 1. Назначение

Этот комплект переводит принятый продуктовый и архитектурный baseline Stage 5 в проверяемое инженерное задание для реализации UI Stage 6. Он уточняет границы модулей, контракты, поведение, состояния, обработку ошибок, критерии приёмки, последовательность выполнения и правила автономной работы ИИ-исполнителя.

Семь подэтапов 6.1–6.7 сохранены без изменения смысла и нумерации. Stage 7 не включён в реализацию Stage 6: его постоянное хранение и операции записи остаются отдельным этапом.

## 2. Как читать комплект и где находится истина

Читайте в таком порядке:

1. [00 — Область, правила и управление требованиями](00_SCOPE_AND_GOVERNANCE.md)
2. [01 — Архитектура и границы модулей](01_ARCHITECTURE_AND_BOUNDARIES.md)
3. [02 — Общие контракты, capabilities и операции](02_SHARED_CONTRACTS_AND_CAPABILITIES.md)
4. [6.1 — UI Foundation](06_1_UI_FOUNDATION.md)
5. [6.2 — Navigation](06_2_NAVIGATION.md)
6. [6.3 — Catalogs](06_3_CATALOGS.md)
7. [6.4 — Actions, Preview и Feedback](06_4_ACTIONS_PREVIEW_FEEDBACK.md)
8. [6.5 — Editors](06_5_EDITORS.md)
9. [6.6 — Selection и Bulk Actions](06_6_SELECTION_BULK.md)
10. [6.7 — Integration, QA и Acceptance](06_7_INTEGRATION_QA_ACCEPTANCE.md)
11. [09 — Протокол исполнения для ИИ](09_AI_EXECUTION_PROTOCOL.md)
12. [10 — Исследования и реестр решений](10_RESEARCH_AND_DECISIONS.md)

Исходный план 1.0 сохранён отдельно: [PLAN_V1.md](../PLAN_V1.md). Он полезен для истории и общей карты, но подробные задачи и критерии этого комплекта раскрывают его на инженерном уровне.

## 3. Приоритет источников и разрешение противоречий

1. Утверждённые владельцем решения и ограничения в каноническом CURRENT_CONTEXT и Stage 5.
2. Нормативная продуктовая спецификация Stage 5–7 и её §36 acceptance checklist.
3. Stage 5 contracts: 5.4, 5.6, 5.6A, 5.7, 5.8.
4. Этот Stage 6 specification — детализация требований в границах Stage 6.
5. PLAN_V1 — обзорный план и исторический контекст.
6. Внешние исследования — рекомендации, но не разрешение менять продуктовые решения.

При конфликте Stage 6 не переопределяет Stage 5. Нужна запись расхождения и решение владельца; нельзя самостоятельно выбирать удобный вариант.

## 4. Обязательные инварианты

- Feature-oriented modular monolith, один Obsidian plugin package/build, без микросервисов, тяжёлого DI, service locator и внутренней plugin platform.
- Palette и Background — разные типы, библиотеки, validators, repositories, editor models и независимые Apply/Unapply.
- Сохранить все 121 Action ID, 13 feedback profiles и правила G-09 alias.
- UI и use cases работают через typed repository ports; Composition Root явно выбирает adapter/capabilities.
- In-memory adapter — только dev/test. Production durable writes выключены до реализации и приёмки Stage 7. Silent fallback запрещён.
- G-11: сохранять полный Background plan; каждый rendering adapter имеет собственные capabilities и deterministic RenderPlan; каждый исключённый слой диагностируется по ID и причине.
- Preview — нейтральная sandbox; не менять заметки, Markdown, YAML/frontmatter или applied state.
- Сохранять ровно 30 Semantic IDs и 5 групп. Не смешивать смысловые группы с категориями библиотеки.
- Не вводить Light/Dark варианты. Не смешивать Palette и Background.
- Не задавать фоны ячеек/строк/колонок таблиц.
- Не создавать 32 декоративных Callout; не использовать :::; не создавать production parser или полноценные CM6 semantic decorations до принятия ADR-002.
- Не менять пользовательские данные, data.json, настройки Obsidian и файлы плагина в рамках документального этапа.

## 5. Приоритеты и объём

Единственный источник P0/P1/P2 — каноническая спецификация Stage 5–7 §29.1. Этот комплект не создаёт вторую матрицу приоритетов и не повышает P1/P2 до P0.

P0 выполняется в пределах согласованного Stage 6 и его acceptance criteria. P1/P2 сохраняются в backlog и могут быть подготовлены в контрактах только без спекулятивной сложности и задержки P0.

## 6. Этапы, результаты и gates

| Подэтап | Главный результат | Gate |
|---|---|---|
| 6.1 | UI primitives, tokens, responsive shell, G-04 decision | Spike evidence, component/accessibility contracts, scoped CSS |
| 6.2 | Obsidian view, navigation state, lifecycle ownership | No duplicate leaves/listeners; focus and draft safety |
| 6.3 | Separate Palette/Background catalogs, query, paging | Typed scopes, deterministic query, pageSize policy, bounded rendering |
| 6.4 | Action routing, capability gating, feedback, preview/apply | Stable IDs, single dispatch, G-01/G-09/G-10/G-11 |
| 6.5 | Separate editors, draft/validation/preview | No cross-type validation; no real persistence before Stage 7 |
| 6.6 | Query-snapshot selection and safe bulk UX | Correct selection beyond rendered DOM; typed results |
| 6.7 | Integrated test evidence and acceptance report | Stage 5 §36 traceability; no unsupported PASS |

## 7. Разделение Stage 6 и Stage 7

Stage 6 создаёт UI, navigation, application workflows and typed boundaries. В dev/test допускается fixture-backed in-memory adapter. Это не production storage.

Stage 7 отдельно исследует и утверждает физическое хранение, формат данных, сериализацию, миграции, транзакции/восстановление, CRUD и постоянные операции, импорт/экспорт, Trash, backup/restore. Stage 6 не выбирает storage engine и не реализует эти записи.

## 8. Состояние открытых gates

- G-04: OPEN — минимальный vanilla TypeScript + Obsidian API spike; framework не выбран заранее.
- G-07: REVIEW REQUIRED — визуальные записи 121 команд и иконки сверяются с реально доступным набором.
- G-08: NOT VERIFIED / NOT MEASURED — runtime, accessibility и performance требуют фактических проверок.
- G-01/G-09/G-10/G-11: принятые проектные решения; Stage 6 обязан доказать соответствие.
- ADR-002: PROPOSED; parser/CM6 semantic decorations остаются заблокированы.

## 9. Условия завершения Stage 6

Stage 6 не считается завершённым по факту наличия экранов или успешной сборки. Необходимо:
- закрыть все Stage 6 P0 acceptance criteria из §36;
- показать трассировку требований к компонентам, use cases и тестам;
- выполнить контрактные, unit, integration и lifecycle checks;
- подтвердить корректные состояния ошибок, отмены, partial и outcome-unknown;
- подтвердить отсутствие нарушения инвариантов;
- представить реальные Desktop/Android, accessibility и performance evidence либо явно оставить соответствующие проверки NOT VERIFIED / NOT MEASURED с обоснованным gate;
- получить решение владельца о приёмке этапа.

## 10. Источники и внешняя методология

Нормативные внутренние источники перечислены в [00_SCOPE_AND_GOVERNANCE.md](00_SCOPE_AND_GOVERNANCE.md). Внешние источники и конкретные выводы по применению собраны в [10_RESEARCH_AND_DECISIONS.md](10_RESEARCH_AND_DECISIONS.md).

## 11. Важное о выполнении

Требование «не останавливаться и не тратить токены впустую» трактуется как дисциплина выполнения: не делать лишние промежуточные отчёты, не повторять уже проверенное, читать точные нужные разделы, параллелить независимые задачи и продолжать следующую разрешённую задачу после завершения предыдущей. Оно не отменяет лимиты платформы, контекстного окна, доступности инструментов или обязательные разрешения владельца. Подробный протокол — в [09_AI_EXECUTION_PROTOCOL.md](09_AI_EXECUTION_PROTOCOL.md).

## 12. Текущий checkpoint подготовки

- **Техническая оценка направления:** ACCEPT WITH CONDITIONS по делегированному review; архитектурные инварианты и критерии зафиксированы в [CURRENT_CONTEXT §9.23](../../CURRENT_CONTEXT.md#923-техническое-согласование-stage-6-и-отчёт-grok--3-декабря-2026).
- **Отчёт Grok:** [открыть структурированную запись отчёта](../EXTERNAL_AUDIT/GROK_PREPARATION_REPORT_2026-12-03.md). Статус REPORTED до независимой проверки кода.
- **Android/Desktop QA:** отложены владельцем, остаются NOT VERIFIED; performance NOT MEASURED. Остальные доступные автоматизированные и инженерные проверки сохраняются.
- **Wave 0:** частично подготовлена по отчёту, но W0-03/W0-04/W0-05/W0-07 OPEN; не завершена.
- **G-04:** OPEN; Vanilla TypeScript + Obsidian API — кандидат, не окончательный выбор.
- **Разрешение:** Wave 0, G-04 spike и production UI implementation не начаты и не разрешены этим checkpoint. Нужен отдельный явный scope approval владельца.
