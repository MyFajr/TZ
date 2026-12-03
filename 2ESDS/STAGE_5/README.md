# 2ESDS — Stage 5: UX/UI и продуктовая спецификация

**Статус комплекта:** SKELETON CREATED → IN PROGRESS  
**Статус канонической спецификации Stage 5–7:** DRAFT / PROPOSED  
**Статус Stage 5:** проектирование и документальная проверка; не OWNER ACCEPTED  
**Разрешённая область:** анализ, чтение кода, исследования, проектирование, документация и статические wireframes  
**Запреты:** изменения кода, веток разработки, PR, data.json, настроек Obsidian; реализация Stage 6/7; production parser до принятия ADR-002.

## Назначение

Единый комплект Stage 5. Сначала создан полный каркас всех подэтапов, затем он наполняется в порядке зависимостей 5.1 → 5.8. Источники и степень доказанности отмечаются явно. Предложенные решения не выдаются за решения владельца.

## Состав

| Подэтап | Документ | Результат |
|---|---|---|
| 5.1 | [Инвентаризация](01_PRODUCT_INVENTORY.md) | Фактическое состояние продукта, код, ограничения, зависимости |
| 5.2 | [Информационная архитектура](02_INFORMATION_ARCHITECTURE.md) | Сущности, навигация, экранная карта, адаптация |
| 5.3 | [Сценарии](03_USER_FLOWS.md) | Основные и альтернативные потоки, ошибки и отмена |
| 5.4 | [Визуальная система](04_VISUAL_SYSTEM.md) | Токены, контраст, типографика, компоненты, адаптивность |
| 5.5 | [Wireframes](05_WIREFRAMES.md) | 21 обязательный экран/состояние и макеты размеров |
| 5.6 | [Компоненты и команды](06_COMPONENTS_COMMANDS.md) | Реестр 121 Action ID, placement, availability, feedback |
| 5.7 | [Контракты](07_INTERACTION_DATA_CONTRACTS.md) | UI/application contracts и будущие repository boundaries |
| 5.8 | [Аудит и приёмка](08_COMPLETENESS_AUDIT.md) | Трассировка, gap-audit, критерии, owner review |

Визуальные артефакты: папка [wireframes](wireframes/README.md).

## Принципы работы

1. Сначала первичные источники: CURRENT_CONTEXT, каноническая спецификация, ADR, действующая ветка кода и контракты Stage 2/4.
2. Статусы доказательств: VERIFIED, PARTIAL, ABSENT, BLOCKED, NOT VERIFIED, REPORTED.
3. Для каждой рекомендации: проблема → последствия → решение → trade-offs → этап реализации → критерий проверки.
4. Palette, Background, Category, UI preferences, import manifest и activity journal имеют раздельные границы.
5. Не меняются 30 Semantic IDs и их 5 групп; не добавляются Light/Dark; не окрашиваются фоны ячеек/строк/колонок таблиц; не реализуются 32 декоративных Callout; не используется `:::`.
6. Stage 5 описывает Stage 6/7 сценарии, но не реализует их.
7. Stage 5 завершается статусом READY FOR OWNER REVIEW. Только владелец может принять комплект.

## Источники, зафиксированные при старте

- CURRENT_CONTEXT: https://github.com/MyFajr/TZ/blob/main/2ESDS/CURRENT_CONTEXT.md
- Каноническая спецификация: https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md
- Задание исполнителю: https://github.com/MyFajr/TZ/blob/main/2ESDS/GROK_STAGE_5_EXECUTION_BRIEF.md
- Код (только чтение): https://github.com/MyFajr/2esds/tree/feature/phase-4-rendering-engine
- ADR-001 / ADR-002: https://github.com/MyFajr/2esds/tree/feature/phase-4-rendering-engine/docs/architecture/decisions

## Текущее решение по статусу спецификации

Прямая инструкция владельца разрешает проработать Stage 5 и исследовать/обосновать лучшие решения при пробелах. Это **не означает**, что вся каноническая спецификация Stage 5–7 автоматически принята. Неясные решения остаются PROPOSED и выносятся на owner review. Stage 6/7 не начинаются.
