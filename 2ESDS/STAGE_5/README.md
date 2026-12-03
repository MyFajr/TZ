# 2ESDS — Stage 5 Design Package

**Комплект:** 2ESDS/STAGE_5  
**Статус:** OWNER ACCEPTED WITH CONDITIONS — 2026-12-03  
**Stage 5 accepted:** ACCEPT WITH CONDITIONS — owner decision recorded; documentation conditions applied in this branch  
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
| 5.5 | [Wireframes](05_WIREFRAMES.md) | Все 21 обязательный экран/состояние + пять статических SVG |
| 5.6 | [Компоненты и команды](06_COMPONENTS_COMMANDS.md) | Компоненты, placement 121 ID, 13 feedback profiles; Trash alias отмечен G-09 |
| 5.6A | [Поэлементные записи Action ID](06_ACTION_RECORDS.md) | Same sub-stage as 5.6; second artifact (per-action records), 121 stable IDs |
| 5.7 | [Контракты](07_INTERACTION_DATA_CONTRACTS.md) | Typed UI/application contracts, operation lifecycle, repository ports, Stage 6 test-only adapter boundary |
| 5.8 | [Сквозной аудит](08_COMPLETENESS_AUDIT.md) | 35 пунктов owner checklist, traceability, 10 gaps, owner decisions |

## Статические макеты

- [Compact / Android](wireframes/compact.svg)
- [Medium](wireframes/medium.svg)
- [Expanded / Desktop](wireframes/expanded.svg)
- [Editors / Preview](wireframes/editor-preview.svg)
- [Атлас 21 экрана](wireframes/screen-atlas.svg)

## Ключевые находки

1. В исследованной ветке Stage 4 есть domain/core, validators, render plan, scoped style adapters, но нет библиотеки UI, редакторов, команд и постоянного хранилища. Поэтому Stage 5 проектирует новый UI feature layer, не предполагая существующую реализацию.
2. Независимое применение Palette и Background принято владельцем: optional composition branches, без placeholder objects; каждая операция сохраняет вторую составляющую. Реализация должна соответствовать контракту 5.7.
3. G-11 принят по варианту C: полный Background plan сохраняется, а Reading View и Live Preview получают отдельные AdapterCapabilities и Render Plan; текущие source значения 8/6 остаются surface-specific до измерений. Обрезанные слои должны иметь диагностику по ID и причине. Это source-level difference, не доказанный runtime defect.
4. ADR-002 остаётся PROPOSED. Parser and CM6 semantic decorations не проектируются как готовые функции.
5. Расчёт исходных UI HEX показал, что #777782 недостаточно контрастен как normal text на части поверхностей, а исходные outline tokens слишком слабые как единственная граница контрола. Предложены #8A8A94 для muted text и #7A7A86 для non-text boundaries; owner approval требуется.
6. 121 строковый Action ID присутствует в canonical registry и per-action records; найдено дублирование семантики Trash между двумя разными ID (G-09), поэтому предложен alias, не отдельный handler.
7. Отдельный 15 MiB payload cap снят из действующей ZIP policy; сохранены лимиты 50 MiB на ZIP, 150 MiB распакованного бюджета, 10 000 entries и глубина 3.
8. G-09/G-10 решения владельца приняты: Trash alias разрешается до dispatch; typed repository ports и composition-root adapters, in-memory только dev/test, production writes gated до Stage 7.
9. ZIP library и реальные CPU/time/memory budgets не выбраны без device measurements.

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

## Source of truth for Action IDs

- Normative registry: `STAGE_5_7_UX_UI_PRODUCT_SPEC.md` §25.1.3.
- `06_COMPONENTS_COMMANDS.md` and `06_ACTION_RECORDS.md` are review projections.
- Stage 5 artifacts must not mint, rename, or delete Action IDs.
- Snapshot check (2026-12-03): 121 unique IDs; SPEC, Records and Components placement rows are aligned.

## Источники

- [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md)
- [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md)
- [GROK_STAGE_5_EXECUTION_BRIEF.md](../GROK_STAGE_5_EXECUTION_BRIEF.md)
- Code snapshot: [feature/phase-4-rendering-engine](https://github.com/MyFajr/2esds/tree/feature/phase-4-rendering-engine)

## Что реально проверено

- Readback of canonical context/spec and all 9 Stage 5 Markdown substage files.
- 121 unique Action ID strings in canonical/per-action/component records. Duplicate Trash semantics resolved by canonical ID + deprecated alias (G-09); no IDs renamed or removed.
- 35 checklist IDs A1–F5 are present exactly once.
- 21 screen/state entries and five SVG references are present.
- WCAG relative-luminance contrast calculations were independently repeated for the initial surface/text tokens.
- SVGs are static source artifacts, not running UI; no device rendering claim is made.
- No plugin build, tests, device QA or runtime verification was performed as part of Stage 5 design.

## Решение владельца и следующий шаг

- Stage 5: **ACCEPT WITH CONDITIONS** (2026-12-03); the requested documentation conditions are recorded in this package.
- G-11: **G11-C accepted** — per-surface capabilities, full source plan, adapter-specific clipping and explicit diagnostics.
- Patch A–C applied; Patch D revised to a policy-driven page-size contract (50 initial; 100/200 remain unmeasured profile candidates, not fixed limits).
- Desktop/Android device QA is deferred to final QA and is **NOT VERIFIED**; it does not block independent implementation work.
- Remaining visual polish and non-critical defaults are backlog items for one consolidated integration review, not repeated stop conditions.
- Stage 6 has **not** started and still requires separate explicit authorization. ADR-002 remains PROPOSED; no production parser or new syntax is authorized.
