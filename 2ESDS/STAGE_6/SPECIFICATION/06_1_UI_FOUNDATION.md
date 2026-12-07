# 6.1 — UI Foundation

## 1. Цель

Создать минимальную повторно используемую UI-основу 2ESDS, соответствующую Stage 5 visual system, адаптивную к ширине Obsidian leaf и доступную с клавиатуры, touch и screen reader. Не вмешиваться в глобальный UI Obsidian и не менять note styling.

## 2. Входные документы

- Stage 5 §5.4 Visual System.
- Stage 5 §5.5 Wireframes.
- Stage 5 §5.6 Components & Commands и §5.6A Action Records.
- Stage 5 §5.7 contracts.
- Stage 6 SPECIFICATION/01 Architecture.
- G-04 decision record.

## 3. 6.1.1 — UI technology spike

До создания полного набора компонентов:
1. Инвентаризировать текущие UI helpers, CSS, build scripts, TypeScript settings и тестовый стек.
2. Зафиксировать baseline bundle size/build time и доступные Android/Desktop test environments.
3. Реализовать минимальный disposable spike: ItemView shell, карточка, input/validation, dialog, local state update.
4. Проверить mount/unmount/reopen, listener cleanup, keyboard focus, screen-reader labels, narrow leaf, landscape, virtual keyboard.
5. Проверить, можно ли обойтись Vanilla TypeScript + Obsidian API.
6. Сравнить альтернативу только при конкретном доказанном ограничении.
7. Опубликовать decision record: варианты, evidence, выбор, trade-offs, rejected options, review trigger.

Spike не должен превращаться в production feature и не должен менять build system/dependencies без отдельного обоснования и разрешения.

## 4. 6.1.2 — Design tokens

Использовать один namespaced token source для plugin-owned UI: base surfaces, text, borders, accent, status, focus, spacing, radius, typography, icon sizes, motion and responsive dimensions.

Сохранить фиксированный AMOLED UI shell и AMOLED Neon Gradient Outline. Никаких Light/Dark variants, theme switching или зависимости от Obsidian/OS theme.

Разделять:
- foundation tokens;
- component tokens;
- state tokens;
- feature tokens;
- responsive tokens.

Не дублировать HEX в компонентах. Не использовать брендовый градиент как единственный focus indicator или для длинного текста. Для focus и non-text boundaries проверять локальный контраст по всей области, включая реальные surfaces.

Stage 5 5.4 содержит рассчитанные исходные кандидаты. Они не являются измерением реального экрана. Muted text candidate и контуры требуют повторной проверки при реальном рендеринге; не объявлять NOT VERIFIED результаты как PASS.

## 5. 6.1.3 — Component primitives

Минимальный набор по реальным повторяющимся сценариям:
- Button, IconButton, OverflowMenuItem;
- Card, CategoryCard, typed ObjectCard;
- SearchField, Input, Select, FilterChip;
- Tabs, NavigationItem;
- Checkbox, SelectionControl;
- DialogShell, ConfirmDialog, BottomSheet;
- InlineMessage, StatusBanner, Toast;
- ProgressPanel, OperationReport;
- Loading, Empty, Error, Disabled states.

Не создавать wrapper, который лишь переименовывает один DOM element без повторного контракта, состояния или поведения. Не строить «универсальный компонент на все случаи».

## 6. 6.1.4 — Component contracts

Для каждого shared component зафиксировать:
- typed props / discriminated variants;
- required and optional fields;
- controlled state vs internally owned state;
- emitted callbacks and command boundary;
- disabled/loading/selected/error semantics;
- accessible name/description;
- keyboard and touch behavior;
- focus entry/return behavior;
- lifecycle owner and cleanup;
- visual tokens;
- unit tests and interaction tests.

Компонент не выполняет бизнес-операцию. Он вызывает typed callback/command entry point.

## 7. 6.1.5 — Responsive layout

Breakpoints определяются доступной шириной leaf, а не моделью телефона:
- Compact;
- Medium;
- Expanded.

Проверить узкий side pane, split panes, resize, landscape short height, открытие экранной клавиатуры и увеличение текста. Основные действия не должны требовать единственного горизонтального scroll. Карточки не должны становиться нечитаемыми ради фиксированного числа колонок.

## 8. 6.1.6 — Scoped styling

- Все UI selectors начинаются от одного plugin-owned root namespace.
- Никаких глобальных body/html/workspace/modal overrides.
- UI tokens отделены от note Palette/Background tokens.
- Никаких table cell/row/column backgrounds.
- Никакого воздействия на чужие заметки, frontmatter или сторонние плагины.
- Проверить CSS leakage между Palette и Background features.

## 9. 6.1.7 — Accessibility primitives

- Видимый keyboard focus; градиентный outline сам по себе не считается достаточным.
- Tab order соответствует визуальному и логическому порядку.
- Enter/Space activate expected controls; Escape закрывает только безопасный текущий слой.
- Состояния selected/disabled/error не передаются только цветом.
- Icon-only control имеет accessible name; tooltip лишь дополнение.
- Dialog имеет accessible name; focus входит в dialog и возвращается к trigger при закрытии; modal focus containment применяется только к действительно modal dialog.
- Validation message связана с соответствующим input.
- Screen-reader announcements агрегированы и не повторяются на каждое изменение списка.
- Учитывать reduced motion и увеличение текста.
- Android design target hit area — 48 dp; это продуктовый target 2ESDS, а не утверждение, что WCAG требует ровно 48 dp.

## 10. Тесты

- tokens: контрастные пары на всех базовых поверхностях;
- component: состояния, callbacks, accessible names;
- keyboard: tab order, activation, escape, focus return;
- dialog: initial focus, focus containment if modal, return focus;
- responsive: compact/medium/expanded widths;
- CSS isolation: no global leakage;
- lifecycle: repeated mount/unmount does not accumulate listeners;
- spike: record measured build/bundle impact where tooling supports it.

## 11. Deliverables

- G-04 decision record;
- token source and naming contract;
- primitive component inventory and typed contracts;
- scoped styling rules;
- responsive shell;
- accessibility primitive tests;
- evidence and known limitations.

## 12. Gate 6.1

Gate is met only when the spike evidence supports a technology decision, common primitives have explicit contracts, responsive and accessibility behavior has tests, CSS remains scoped, and no UI framework/dependency was selected by fashion. Runtime/device checks remain NOT VERIFIED until actually run.
