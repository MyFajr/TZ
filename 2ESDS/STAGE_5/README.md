# 2ESDS — Stage 5 Design Package

**Комплект:** 2ESDS/STAGE_5  
**Статус:** READY FOR OWNER REVIEW — DESIGN PROPOSAL  
**Stage 5 accepted:** NO — awaiting owner review and explicit decision  
**Canonical Stage 5–7 specification:** DRAFT / PROPOSED  
**Code changes:** NONE  
**Stage 6/7 implementation:** NOT STARTED

## Что сделано

Весь комплект сформирован по последовательности 5.1 → 5.8. Сначала был создан полный каркас всех результатов, затем он наполнен на основе CURRENT_CONTEXT, канонической спецификации, ADR-001/002 и реального дерева кода ветки Stage 4. Все спорные решения отделены как PROPOSED. Статические SVG-макеты являются иллюстрациями проектного решения, а не работающим UI.

## Индекс

| Подэтап | Документ | Краткое содержание |
|---|---|---|
| 5.1 | [Инвентаризация](01_PRODUCT_INVENTORY.md) | Реальные модули, отсутствующие функции, evidence status, несовпадения core contracts |
| 5.2 | [Информационная архитектура](02_INFORMATION_ARCHITECTURE.md) | Сущности, type scopes, 21 экран, навигация и responsive rules |
| 5.3 | [Пользовательские сценарии](03_USER_FLOWS.md) | Основные и альтернативные потоки, ошибки, отмена, unknown outcome |
| 5.4 | [Визуальная система](04_VISUAL_SYSTEM.md) | AMOLED tokens, контраст, gradient, accessibility, responsive/performance |
| 5.5 | [Wireframes](05_WIREFRAMES.md) | Все 21 обязательный экран/состояние + четыре статических SVG |
| 5.6 | [Компоненты и команды](06_COMPONENTS_COMMANDS.md) | Компоненты, placement всех команд, 13 feedback profiles |
| 5.6A | [Поэлементные записи Action ID](06_ACTION_RECORDS.md) | 121 стабильный ID с label, icon candidate, placement, feedback, message outcomes |
| 5.7 | [Контракты](07_INTERACTION_DATA_CONTRACTS.md) | Typed UI/application contracts, operation lifecycle, repository ports |
| 5.8 | [Сквозной аудит](08_COMPLETENESS_AUDIT.md) | 35 пунктов owner checklist, traceability, gap register, owner decisions |

## Статические макеты

- [Compact / Android](wireframes/compact.svg)
- [Medium](wireframes/medium.svg)
- [Expanded / Desktop](wireframes/expanded.svg)
- [Editors / Preview](wireframes/editor-preview.svg)
- [Атлас 21 экрана](wireframes/screen-atlas.svg)

## Ключевые находки

1. В исследованной ветке Stage 4 есть domain/core, validators, render plan, scoped style adapters, но нет библиотеки UI, редакторов, команд и постоянного хранилища. Поэтому Stage 5 проектирует новый UI feature layer, не предполагая существующую реализацию.
2. Требование независимого первого применения Palette и Background конфликтует с текущим createStyleSession/StylingController: в API оба payload обязательны. Это блокирующая контрактная зависимость для Stage 6. Предложено optional composition state без фиктивных placeholder objects.
3. В plugin composition задан maxBackgroundLayers=8, а Live Preview capability заявляет 6, при общей session. Это source-level mismatch, runtime defect не доказан; требуется reconciliation and QA.
4. ADR-002 остаётся PROPOSED. Parser and CM6 semantic decorations не проектируются как готовые функции.
5. Расчёт исходных UI HEX показал, что #777782 недостаточно контрастен как normal text на части поверхностей, а исходные outline tokens слишком слабые как единственная граница контрола. Предложены #8A8A94 для muted text и #7A7A86 для non-text boundaries; owner approval требуется.
6. 121 Action ID проверены на уникальность; ID не изменялись. Per-action visual records дополняют canonical registry.
7. Stage 7 archive limits и atomicity rules сохранены; ZIP library и реальные CPU/time/memory budgets не выбраны без device measurements.

## Принципы и ограничения

- 30 Semantic IDs и их 5 групп не меняются.
- Palette и Background не смешиваются.
- Нет Light/Dark variants.
- Нет фонов ячеек/строк/колонок таблиц.
- Нет 32 декоративных Callout.
- Нет ::: syntax.
- Нет production parser до принятия ADR-002.
- Не затрагиваются plugin source code, development branches, PRs, data.json или Obsidian settings.
- Stage 6/7 не начинаются до явной приёмки Stage 5 и выполнения зависимостей.

## Источники

- [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md)
- [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md)
- [GROK_STAGE_5_EXECUTION_BRIEF.md](../GROK_STAGE_5_EXECUTION_BRIEF.md)
- Code snapshot: [feature/phase-4-rendering-engine](https://github.com/MyFajr/2esds/tree/feature/phase-4-rendering-engine)

## Что реально проверено

- Readback of canonical context/spec/brief and source files from GitHub.
- Recursive tree of code branch and specific source files.
- 121 unique action IDs.
- WCAG contrast math for initial base colors.
- Static SVG files were created as source artifacts. They are not runtime-tested.
- No build, tests, device QA or plugin runtime executed as part of this design task.

## Следующий шаг

Owner review: focus first on independent apply/unapply contract, AMOLED token adjustments, responsive medium layout, global search scope and action visual registry. After owner comments, update this same package; Stage 5 acceptance remains exclusively an owner decision.
