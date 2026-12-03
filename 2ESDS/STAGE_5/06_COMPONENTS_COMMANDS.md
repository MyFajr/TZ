# 5.6 — Спецификация компонентов и команд

**Статус:** COMPLETED — систематизированы компоненты и размещение 121 Action ID  
**Нормативный источник ID:** канонический раздел 25.1 спецификации. Новые Action ID не добавлены, значения существующих не изменены.

## 1. Инвентарь UI-компонентов

| Component ID (design-local) | Responsibility | Reused by |
|---|---|---|
| AppShell | root view, responsive layout, focus/back boundaries | all screens |
| PrimaryNavigation | 5 destinations, selected destination | all library views |
| TopBar | title, search, overflow, primary create | libraries/details |
| SearchField | query, clear, scope label, progress | libraries/search |
| QuickCategoryStrip | pinned category shortcuts | library/category |
| CategoryListItem | typed category, count, pin/hide/cover | category index |
| ObjectCard<T> | typed preview, title, dates, status | Palette/Background lists |
| PalettePreview | sample semantic roles | Palette cards/details |
| BackgroundPreview | real background composition | Background cards/details |
| ObjectDetails<T> | metadata, apply, preview, edit | Palette/Background |
| SelectionToolbar<T> | count, compatible bulk actions | grid/list |
| SortFilterSheet | valid fields, active filters, reset/apply | catalogs |
| EmptyState / ErrorState | actionable and accessible recovery state | all views |
| ConfirmDialog | consequences, safe cancel, typed target | destructive actions |
| EditorShell<T> | dirty state, field rail, preview, save | two editors |
| PaletteRoleEditor | fixed Semantic ID roles only | Palette editor |
| BackgroundLayerEditor | supported layer fields only | Background editor |
| PreviewCanvas | neutral sample note, independent layers | details/editor |
| ProgressPanel | current stage, counters, cancel boundary | long actions |
| OperationReport | aggregate + per-item statuses | bulk/import/export |
| ConflictCompare | current/proposed object | conflict workflow |
| AccessibilityAnnouncer | restrained status announcements | all stateful views |

Shared components accept typed input and explicit callbacks. A common generic ObjectCard is permitted only as presentation reuse: its generic parameter remains Palette or Background and the child-specific preview/action contract is not erased.

## 2. Командная архитектура

**Правило:** UI control is a command entry point, not business logic. Every command routes to one registry entry and one application handler. Card menu, details, context menu, Command Palette, Ribbon and hotkey reuse the same Action ID when semantics are identical.

Proposed boundary:
1. UI component creates typed command input.
2. Command dispatcher checks context and availability.
3. Application use case validates preconditions and performs domain operation.
4. Repository/application port is called by the use case, never by the component.
5. Result is normalized into success/partial/failed/cancelled/outcome-unknown.
6. Feedback presenter uses the shared profile and per-action message mapping.

No heavy DI container, separate service microservices, or plugin-within-plugin extension model. Compose services in app root in accordance with accepted ADR-001.

## 3. Реестр: 121 стабильный Action ID

Каноническая таблица 25.1.3 содержит 121 уникальный ID. Проверка полного текста спецификации подсчитала 121 distinct identifier; дубликаты occurrence являются ссылками/упоминаниями, а не новым ID. Ниже тот же нормативный набор сгруппирован по фактическому UI placement, а не переопределён. Порядок и значения IDs не меняются.

### 3.1. Навигация, библиотека и запросы

| Action ID | Label | Placement | Availability |
|---|---|---|---|
| action.library.open.palette | Палитры | bottom nav / navigation rail | Stage 6 |
| action.library.open.background | Фоны | bottom nav / navigation rail | Stage 6 |
| action.library.open.favorites | Избранное | bottom nav / navigation rail | Stage 6 |
| action.library.open.recents | Недавние | bottom nav / navigation rail | Stage 6 |
| action.library.open.categories | Категории | Menu | Stage 6 |
| action.library.open.settings | Настройки библиотеки | Menu | Stage 6 |
| action.library.open.help | Справка | Menu | Stage 6 |
| action.library.open.activity-log | Журнал операций | Menu / diagnostics | Stage 7, hidden until ready |
| action.library.refresh | Обновить библиотеку | overflow / error recovery | Stage 6–7 |
| action.search.open | Открыть поиск | top bar | Stage 6 |
| action.search.query | Ввести запрос | SearchField input | Stage 6 |
| action.search.clear | Очистить поиск | SearchField trailing button | Stage 6 |
| action.search.history.clear | Очистить историю запросов | search prefs | Stage 6, only if history enabled |
| action.sort.set | Выбрать сортировку | Sort sheet | Stage 6 |
| action.filter.open | Открыть фильтры | top bar / overflow | Stage 6 |
| action.filter.set | Применить фильтр | Filter sheet/chip | Stage 6 |
| action.filter.reset | Сбросить фильтры | Filter sheet | Stage 6 |
| action.view.set-grid | Вид сеткой | View menu | Stage 6 |
| action.view.set-list | Вид списком | View menu | Stage 6 |
| action.view.set-density | Плотность элементов | View/preferences | Stage 6 |
| action.view.toggle-metadata | Показать метаданные | View/preferences | Stage 6 |

### 3.2. Selection and objects

| Action ID | Label | Placement | Availability |
|---|---|---|---|
| action.selection.enter | Выбрать элементы | overflow; long press is an alternative entry | Stage 6 |
| action.selection.toggle-item | Выбрать элемент | card checkbox / row selection | Stage 6 |
| action.selection.select-all-results | Выбрать все результаты | selection toolbar | Stage 6 |
| action.selection.clear | Снять выделение | selection toolbar | Stage 6 |
| action.selection.invert | Инвертировать выбор | selection overflow | Stage 6 |
| action.selection.exit | Завершить выбор | selection top bar | Stage 6 |
| action.object.open | Открыть | card tap | Stage 6 |
| action.object.open-details | Сведения | card overflow / details entry | Stage 6 |
| action.object.preview | Предпросмотр | details / card overflow | Stage 6 |
| action.palette.apply | Применить палитру | Palette details primary button | Stage 6; blocked by core contract gap |
| action.background.apply | Применить фон | Background details primary button | Stage 6; blocked by core contract gap |
| action.palette.unapply | Снять палитру | Palette details applied-state action | Stage 6; blocked by core contract gap |
| action.background.unapply | Снять фон | Background details applied-state action | Stage 6; blocked by core contract gap |
| action.object.favorite.add | В избранное | card/details favorite control | Stage 6 |
| action.object.favorite.remove | Убрать из избранного | card/details favorite control | Stage 6 |
| action.object.create | Создать объект | primary action in current typed library | Stage 6 |
| action.object.create-from | Создать на основе | details overflow | Stage 6 |
| action.object.edit | Изменить | details secondary action | Stage 6 |
| action.object.duplicate | Дублировать | card/details overflow | Stage 6–7, persistent result needs Stage 7 |
| action.object.rename | Переименовать | card/details overflow | Stage 6–7, persistent result needs Stage 7 |
| action.object.update-metadata | Изменить сведения | details overflow | Stage 6–7 |
| action.object.move-category | Переместить в категорию | card/details overflow | Stage 6–7 |
| action.object.trash | В корзину | destructive overflow | Stage 7, hidden until ready |
| action.object.copy-id | Копировать ID | details diagnostics menu | Stage 6 |
| action.object.inspect-json | Посмотреть JSON | read-only diagnostics | Stage 6, optional advanced access |

### 3.3. Bulk actions and categories

| Action ID | Label | Placement | Availability |
|---|---|---|---|
| action.selection.move-category | Переместить выбранные | selection toolbar | Stage 6 UI / Stage 7 persistence |
| action.selection.favorite.add | В избранное | selection toolbar | Stage 6 UI / Stage 7 persistence |
| action.selection.favorite.remove | Убрать из избранного | selection toolbar | Stage 6 UI / Stage 7 persistence |
| action.selection.tags.add | Добавить теги | selection overflow | Stage 7 |
| action.selection.tags.remove | Убрать теги | selection overflow | Stage 7 |
| action.selection.duplicate | Дублировать выбранные | selection overflow | Stage 7 |
| action.selection.trash | Удалить выбранные | selection toolbar overflow | Stage 7 |
| action.category.create.palette | Создать категорию Palette | Palette category index | Stage 7 |
| action.category.create.background | Создать категорию Background | Background category index | Stage 7 |
| action.category.open | Открыть категорию | category row/chip | Stage 6 |
| action.category.rename | Переименовать категорию | category overflow | Stage 7 |
| action.category.update-metadata | Изменить сведения/обложку | category overflow | Stage 7 |
| action.category.reorder | Изменить порядок | category list drag/keyboard menu | Stage 7 |
| action.category.sort | Сортировать категории | category index toolbar | Stage 6 |
| action.category.move-items | Переместить элементы категории | category overflow | Stage 7 |
| action.category.merge | Объединить категории | category overflow | Stage 7, destructive preview |
| action.category.trash | Удалить категорию | category overflow | Stage 7, explicit disposition |
| action.category.pin | Закрепить категорию | category chip/overflow | Stage 6 UI / Stage 7 persistence |
| action.category.hide | Скрыть из быстрой полосы | category overflow | Stage 6 UI / Stage 7 persistence |
| action.category.show | Вернуть в быструю полосу | full category index | Stage 6 UI / Stage 7 persistence |

### 3.4. Editor and preview

| Action ID | Label | Placement | Availability |
|---|---|---|---|
| action.editor.save | Сохранить | editor primary footer | Stage 6 UI / Stage 7 persistence |
| action.editor.save-copy | Сохранить как копию | editor overflow | Stage 6 UI / Stage 7 persistence |
| action.editor.discard | Отменить изменения | dirty-exit dialog | Stage 6 |
| action.editor.undo | Отменить действие | editor toolbar / supported shortcut | Stage 6 |
| action.editor.redo | Повторить действие | editor toolbar / supported shortcut | Stage 6 |
| action.editor.reset-field | Сбросить поле | field menu | Stage 6 |
| action.editor.reset | Сбросить редактор | editor overflow | Stage 6, confirmation if dirty |
| action.editor.validate | Проверить | editor action / save preflight | Stage 6 |
| action.editor.validation.toggle-details | Подробности проверки | diagnostics panel | Stage 6 |
| action.editor.preview | Предпросмотр | editor toolbar | Stage 6 |
| action.editor.exit | Выйти из редактора | header/back | Stage 6 |
| action.preview.previous | Предыдущий объект | preview toolbar/swipe secondary | Stage 6 |
| action.preview.next | Следующий объект | preview toolbar/swipe secondary | Stage 6 |
| action.preview.example.set | Выбрать пример | preview settings | Stage 6 |
| action.preview.scale.set | Масштаб предпросмотра | preview control | Stage 6 |

### 3.5. Trash, import, export, backup, operations

| Action ID | Label | Placement | Availability |
|---|---|---|---|
| action.trash.open | Корзина | Menu | Stage 7, hidden |
| action.library.open.trash | Открыть Trash (alias candidate → action.trash.open; not a separate handler until G-09 owner decision) | Menu / Trash | Stage 7, hidden / alias pending resolution |
| action.trash.restore | Восстановить | Trash row | Stage 7 |
| action.trash.delete-permanently | Удалить навсегда | Trash row overflow | Stage 7, destructive |
| action.trash.empty | Очистить корзину | Trash toolbar | Stage 7, destructive |
| action.selection.export | Экспортировать выбранные | selection toolbar | Stage 7 |
| action.object.export | Экспортировать объект | object details overflow | Stage 7 |
| action.category.export | Экспортировать категорию | category overflow | Stage 7 |
| action.library.export | Экспортировать библиотеку | library overflow | Stage 7 |
| action.import.inspect | Проверить архив | import wizard first step | Stage 7 |
| action.import.choose-entries | Выбрать элементы | import tree | Stage 7 |
| action.import.palette | Импортировать Palette | typed import action | Stage 7 |
| action.import.background | Импортировать Background | typed import action | Stage 7 |
| action.import.bundle | Импортировать набор | import wizard | Stage 7 |
| action.import.resolve-conflict | Разрешить конфликт | conflict compare row | Stage 7 |
| action.import.commit | Выполнить импорт | final review | Stage 7 |
| action.import.cancel | Отменить импорт | progress panel | Stage 7 |
| action.backup.create | Создать backup | backup screen | Stage 7 |
| action.backup.restore.inspect | Проверить backup | restore wizard | Stage 7 |
| action.backup.restore.commit | Восстановить библиотеку | final restore confirmation | Stage 7 |
| action.migration.run | Выполнить миграцию | maintenance screen | Stage 7 |
| action.operation.report.open | Открыть отчёт | operation result link | Stage 7 |
| action.operation.report.copy | Копировать отчёт | report toolbar | Stage 7 |
| action.export.cancel | Отменить экспорт | progress panel | Stage 7 |
| action.backup.cancel | Отменить backup | progress panel | Stage 7 |
| action.operation.undo | Отменить операцию | operation report/history | Stage 7, checkpoint-gated |
| action.operation.redo | Повторить операцию | operation report/history | Stage 7, checkpoint-gated |
| action.object.versions.open | История версий | object diagnostics/details | Stage 7 |
| action.object.version.restore | Восстановить версию | version compare | Stage 7 |

### 3.6. Category cover, history, settings and diagnostics

| Action ID | Label | Placement | Availability |
|---|---|---|---|
| action.category.cover.set | Установить обложку | category details/overflow | Stage 7 |
| action.category.cover.remove | Убрать обложку | category details/overflow | Stage 7 |
| action.activity-log.filter | Фильтр журнала | Activity Log toolbar | Stage 7 |
| action.activity-log.event.open | Открыть событие | Activity Log row | Stage 7 |
| action.activity-log.clear | Очистить журнал | Activity Log overflow | Stage 7, confirm scope |
| action.activity-log.rotate | Обслужить журнал | maintenance screen | Stage 7 |
| action.settings.preference.set | Изменить настройку | Settings control | Stage 6–7 |
| action.settings.reset | Сбросить настройки | Settings overflow | Stage 6–7, confirm |
| action.settings.hotkey.configure | Назначить сочетание | Obsidian command settings/help route | Stage 6–7 |
| action.diagnostics.copy-report | Копировать диагностику | Help/Diagnostics | Stage 6–7 |
| action.command.availability.explain | Почему недоступно? | disabled command helper | Stage 6–7 |

## 4. Общая структура полного action record

Для каждого из 121 ID в executable registry должна быть запись со следующими полями:

~~~ts
type ActionRecord<Input, Output> = {
  id: StableActionId;
  label: string;
  description: string;
  icon: SupportedIconName;
  scope: "palette" | "background" | "category" | "selection" |
         "library" | "editor" | "import-export" | "backup-restore" |
         "settings" | "diagnostics";
  target: "palette" | "background" | "category" | "typed-selection" |
          "library" | "none";
  placement: readonly ActionPlacement[];
  priority: "primary" | "secondary" | "overflow";
  destructive: boolean;
  availability: AvailabilityRule;
  accessibleName: string;
  feedbackProfile: FeedbackProfileId;
  messageKeys: Partial<Record<OperationOutcome, string>>;
  confirmation?: ConfirmationContract;
  undo?: UndoContract;
  retry?: RetryContract;
  cancel?: CancelContract;
  handler: ApplicationUseCase<Input, Output>;
};
~~~

Это проектный тип будущего registry, не существующий TypeScript code. Не переносить этот тип в src в рамках Stage 5.

## 5. Поля и правила availability

- Hidden: функция не готова для пользователя в текущем релизе или нет контекста; предпочтительнее скрыть, чем показывать мёртвую кнопку.
- Disabled: пользователь должен понимать недоступность; обязательно человекочитаемое enabled reason / disabled reason.
- Enabled: handler зарегистрирован, typed context valid, prerequisites fulfilled.
- Loading: duplicate activation block or attach to current operation ID; no second destructive operation.
- Stage 7 entries are hidden until Stage7 owner acceptance/release, not merely because the ID exists in the spec.
- Palette-only action receives Palette target and rejects Background input; vice versa.
- Mixed selection cannot silently convert types. If unsupported, action is hidden or explicitly disabled.

## 6. Feedback profiles

Use the 13 canonical profiles from spec section 25.1.2: NAV, READ, VIEW, TOGGLE, EDIT, DESTRUCTIVE, BULK, LONG, IMPORT, EXPORT, CONFLICT, RESTORE, SETTINGS.

Per-action profile doesn't replace specific object rules. Confirmation/undo/retry/cancel is derived from profile plus domain contract:
- Save: field validation before command, success only after repository confirms.
- Destructive: identify object/count/consequence and explicit safe cancel.
- Bulk: one aggregate report and per-item outcome.
- Import: preflight/dry-run before commit; per-object atomic writes.
- Restore: full plan and explicit atomic switch.
- Outcome unknown: reconciliation before retry/undo.

## 7. Accessibility / command affordances

- Icon-only action always has accessibleName; tooltip on Desktop is supplemental.
- Focus order follows visual order; selection state announced as “Выбрано N”.
- Enter/Space activate; Escape closes only safe layer; never maps to destructive confirm.
- Long-press cannot be the only way to select; offer checkbox/selection command.
- Keyboard, context menu, Ribbon, Command Palette and touch reach the same command record.
- Touch hit area >= 48 dp; visual icon may remain 20–24 px.
- Destructive actions use text label and separated location, not only red icon.
- For errors, label says action and state rather than a raw identifier.

## 8. Full per-action visual fields

The 121 row-level icon, label, placement, feedback profile, message outcome mapping and accessible-name conventions are extended in [06_ACTION_RECORDS.md](06_ACTION_RECORDS.md). This companion file uses exactly the canonical 121 IDs and does not create a competing identifier set.

## 9. Completeness and audit notes

- Verified normative registry: 121 unique stable Action IDs.
- **G-09:** `action.trash.open` and `action.library.open.trash` describe the same «Открыть Trash» operation. The second row is recorded for traceability only; proposed canonical ID is `action.trash.open`, while `action.library.open.trash` remains an alias candidate. Do not register two independent handlers until the owner confirms the mapping.
- The full icon, accessible name, exact placement, per-state availability reason, and message-key record is a proposed Stage 5 deliverable above. Existing 25.1 registry defines ID and shared profile but does not yet contain complete per-action visual fields.
- This document supplies surface mappings and record contract; owner should specifically review the proposed icon and message-key convention before coding.
- No Action ID has been renamed, deleted, repurposed or merged.
- Action IDs remain separate from Semantic IDs (st-*).
