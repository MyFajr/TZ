# 5.6A — Поэлементные визуальные записи 121 Action ID

**Статус:** COMPLETED — полная таблица для review, не executable registry.

Источник ID/labels/scope/profile: canonical specification §25.1.3. IDs extracted from the source table and checked as 121 unique entries. This file enriches their visual presentation; it does not mint, rename or replace Action IDs.

## Contract for each record

- Action ID and label/scope/profile are copied from the canonical command registry.
- iconName is the proposed Lucide/Obsidian icon. The installed Obsidian icon availability and rendering on Android must be checked in Stage 6 UI spike; a fallback or custom icon must not change command semantics.
- accessibleName uses the Russian label and appends the current target name/type when context-dependent. Icon-only controls must expose this accessible name; tooltip is supplemental.
- placement describes one recommended visual entry point. Other entry points call the same Action ID/handler, they do not get cloned commands.
- availability is derived from the canonical stage designation and runtime prerequisites. Stage 7 actions remain hidden until Stage7 features are implemented and accepted.
- message keys are generated deterministically as `ui.message.<action-id-without-action-prefix>.<outcome>`. Only outcomes applicable to the assigned feedback profile are required. No empty or invented success notices are shown for silent navigation/read actions.

| Action ID | Label | Icon name (proposed) | Placement | Profile | Message outcomes |
|---|---|---|---|---|---|
| action.library.open.palette | Открыть библиотеку Palette | palette | Основная навигация / Меню | NAV | failed |
| action.library.open.background | Открыть библиотеку Background | image | Основная навигация / Меню | NAV | failed |
| action.library.open.favorites | Открыть избранное | heart | Основная навигация / Меню | NAV | failed |
| action.library.open.recents | Открыть недавние | clock | Основная навигация / Меню | NAV | failed |
| action.library.open.categories | Открыть управление категориями | folder | Основная навигация / Меню | NAV | failed |
| action.library.open.settings | Открыть настройки библиотеки | settings | Основная навигация / Меню | NAV | failed |
| action.library.open.help | Открыть справку/информацию о формате | circle-help | Основная навигация / Меню | NAV | failed |
| action.library.open.activity-log | Открыть журнал операций | activity | Menu → Журнал операций | NAV | failed |
| action.library.refresh | Явно перечитать библиотеку | refresh-cw | Context-specific menu | READ | failed |
| action.search.open | Открыть ввод поиска | search | Top bar / поле поиска | VIEW | failed |
| action.search.query | Изменить поисковый запрос | search | Top bar / поле поиска | VIEW | failed |
| action.search.clear | Очистить запрос | search | Top bar / поле поиска | VIEW | failed |
| action.search.history.clear | Очистить историю запросов | search | Top bar / поле поиска | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.sort.set | Установить порядок сортировки | arrow-up-down | Overflow / Sort-Filter / View sheet | VIEW | failed |
| action.filter.open | Открыть панель фильтров | list-filter | Overflow / Sort-Filter / View sheet | VIEW | failed |
| action.filter.set | Применить фильтр | list-filter | Overflow / Sort-Filter / View sheet | VIEW | failed |
| action.filter.reset | Сбросить фильтры | list-filter | Overflow / Sort-Filter / View sheet | VIEW | failed |
| action.view.set-grid | Переключить каталог в сетку | layout-grid | Overflow / Sort-Filter / View sheet | VIEW | failed |
| action.view.set-list | Переключить каталог в список | list | Overflow / Sort-Filter / View sheet | VIEW | failed |
| action.view.set-density | Изменить плотность отображения | sliders-horizontal | Overflow / Sort-Filter / View sheet | SETTINGS | updated|failed |
| action.view.toggle-metadata | Показать/скрыть метаданные карточек | sliders-horizontal | Overflow / Sort-Filter / View sheet | SETTINGS | updated|failed |
| action.selection.enter | Войти в режим выделения | list-checks | Selection toolbar / bulk menu | VIEW | failed |
| action.selection.toggle-item | Выбрать/снять один элемент | list-checks | Selection toolbar / bulk menu | VIEW | failed |
| action.selection.select-all-results | Выбрать все элементы текущего результата | list-checks | Selection toolbar / bulk menu | VIEW | failed |
| action.selection.clear | Снять всё выделение | list-checks | Selection toolbar / bulk menu | VIEW | failed |
| action.selection.invert | Инвертировать выбор в точно определённой области | flip-horizontal | Selection toolbar / bulk menu | VIEW | failed |
| action.selection.exit | Выйти из режима выделения | x | Selection toolbar / bulk menu | VIEW | failed |
| action.object.open | Открыть объект соответствующего типа | circle | Карточка / Details → overflow | NAV | failed |
| action.object.open-details | Открыть подробности объекта | circle | Карточка / Details → overflow | NAV | failed |
| action.object.preview | Открыть изолированный предпросмотр | eye | Карточка / Details → overflow | READ | failed |
| action.palette.apply | Применить выбранную Palette | paintbrush | Typed Details → primary | TOGGLE | success|failed |
| action.background.apply | Применить выбранный Background | image | Typed Details → primary | TOGGLE | success|failed |
| action.palette.unapply | Снять применение Palette | circle-x | Typed Details → primary | TOGGLE | success|failed |
| action.background.unapply | Снять применение Background | circle-x | Typed Details → primary | TOGGLE | success|failed |
| action.object.favorite.add | Добавить объект в избранное | star | Карточка / Details → overflow | TOGGLE | success|failed |
| action.object.favorite.remove | Убрать объект из избранного | star | Карточка / Details → overflow | TOGGLE | success|failed |
| action.object.create | Создать объект текущего явно выбранного типа | plus | Карточка / Details → overflow | EDIT | success|failed|conflict|outcome-unknown |
| action.object.create-from | Создать объект на основе существующего | plus | Карточка / Details → overflow | EDIT | success|failed|conflict|outcome-unknown |
| action.object.edit | Открыть редактор объекта | paintbrush | Карточка / Details → overflow | NAV | failed |
| action.object.duplicate | Дублировать один объект с новым ID | copy | Карточка / Details → overflow | EDIT | success|failed|conflict|outcome-unknown |
| action.object.rename | Переименовать объект | pencil | Карточка / Details → overflow | EDIT | success|failed|conflict|outcome-unknown |
| action.object.update-metadata | Изменить описание/теги объекта | sliders-horizontal | Карточка / Details → overflow | EDIT | success|failed|conflict|outcome-unknown |
| action.object.move-category | Переместить объект в категорию того же типа | folder-input | Карточка / Details → overflow | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.object.trash | Переместить объект в Trash | trash-2 | Карточка / Details → overflow | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.object.copy-id | Скопировать ID объекта | copy | Карточка / Details → overflow | READ | failed |
| action.object.inspect-json | Показать JSON объекта в read-only режиме | braces | Карточка / Details → overflow | READ | failed |
| action.selection.move-category | Переместить выбранные объекты | folder-input | Selection toolbar / bulk menu | BULK | confirm-title|confirm-body|success|partial|failed|cancelled|outcome-unknown |
| action.selection.favorite.add | Добавить выбранные объекты в избранное | star | Selection toolbar / bulk menu | BULK | confirm-title|confirm-body|success|partial|failed|cancelled|outcome-unknown |
| action.selection.favorite.remove | Убрать выбранные объекты из избранного | star | Selection toolbar / bulk menu | BULK | confirm-title|confirm-body|success|partial|failed|cancelled|outcome-unknown |
| action.selection.tags.add | Массово назначить теги | tags | Selection toolbar / bulk menu | BULK | confirm-title|confirm-body|success|partial|failed|cancelled|outcome-unknown |
| action.selection.tags.remove | Массово снять теги | tags | Selection toolbar / bulk menu | BULK | confirm-title|confirm-body|success|partial|failed|cancelled|outcome-unknown |
| action.selection.duplicate | Дублировать выбранные объекты с новыми ID | copy | Selection toolbar / bulk menu | BULK | confirm-title|confirm-body|success|partial|failed|cancelled|outcome-unknown |
| action.selection.trash | Переместить выбранные объекты в Trash | trash-2 | Selection toolbar / bulk menu | BULK | confirm-title|confirm-body|success|partial|failed|cancelled|outcome-unknown |
| action.category.create.palette | Создать категорию Palette | plus | Category index / category overflow | EDIT | success|failed|conflict|outcome-unknown |
| action.category.create.background | Создать категорию Background | plus | Category index / category overflow | EDIT | success|failed|conflict|outcome-unknown |
| action.category.open | Открыть категорию | folder-open | Category index / category overflow | NAV | failed |
| action.category.rename | Переименовать категорию | pencil | Category index / category overflow | EDIT | success|failed|conflict|outcome-unknown |
| action.category.update-metadata | Изменить описание/значок/обложку при поддержке моделью | sliders-horizontal | Category index / category overflow | EDIT | success|failed|conflict|outcome-unknown |
| action.category.reorder | Изменить порядок категории | grip-vertical | Category index / category overflow | TOGGLE | success|failed |
| action.category.sort | Изменить сортировку списка категорий | arrow-up-down | Category index / category overflow | VIEW | failed |
| action.category.move-items | Переместить элементы категории в другую категорию того же типа | folder-input | Category index / category overflow | BULK | confirm-title|confirm-body|success|partial|failed|cancelled|outcome-unknown |
| action.category.merge | Объединить категории после preview | git-merge | Category index / category overflow | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.category.trash | Удалить категорию с явным выбором судьбы элементов | trash-2 | Category index / category overflow | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.category.pin | Переключить закрепление/открепление категории | pin | Category index / category overflow | TOGGLE | success|failed |
| action.category.hide | Скрыть категорию только из quick access | eye-off | Category index / category overflow | TOGGLE | success|failed |
| action.category.show | Показать скрытую категорию | eye | Category index / category overflow | TOGGLE | success|failed |
| action.editor.save | Сохранить изменения текущего объекта | save | Editor toolbar / field / exit dialog | EDIT | success|failed|conflict|outcome-unknown |
| action.editor.save-copy | Сохранить редактор как новый объект | copy | Editor toolbar / field / exit dialog | EDIT | success|failed|conflict|outcome-unknown |
| action.editor.discard | Отбросить несохранённый черновик | undo-2 | Editor toolbar / field / exit dialog | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.editor.undo | Отменить последнее изменение редактора | undo-2 | Editor toolbar / field / exit dialog | TOGGLE | success|failed |
| action.editor.redo | Повторить отменённое изменение редактора | redo-2 | Editor toolbar / field / exit dialog | TOGGLE | success|failed |
| action.editor.reset-field | Сбросить выбранное поле | rotate-ccw | Editor toolbar / field / exit dialog | EDIT | success|failed|conflict|outcome-unknown |
| action.editor.reset | Сбросить редактор к исходному значению | rotate-ccw | Editor toolbar / field / exit dialog | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.editor.validate | Запустить валидацию | shield-check | Editor toolbar / field / exit dialog | READ | failed |
| action.editor.validation.toggle-details | Показать/скрыть детали валидации | clipboard-list | Editor toolbar / field / exit dialog | VIEW | failed |
| action.editor.preview | Открыть preview из редактора без потери ввода | eye | Editor toolbar / field / exit dialog | READ | failed |
| action.editor.exit | Выйти из редактора с проверкой черновика | log-out | Editor toolbar / field / exit dialog | EDIT | success|failed|conflict|outcome-unknown |
| action.trash.open | Открыть Trash | trash-2 | Trash screen (Stage 7) | NAV | failed |
| action.trash.restore | Восстановить объект | trash-2 | Trash screen (Stage 7) | EDIT | success|failed|conflict|outcome-unknown |
| action.trash.delete-permanently | Безвозвратно удалить один объект | trash-2 | Trash screen (Stage 7) | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.trash.empty | Очистить Trash | trash-2 | Trash screen (Stage 7) | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.selection.export | Экспортировать выбранные объекты | file-output | Selection toolbar / bulk menu | EXPORT | progress|success|failed|cancelled |
| action.object.export | Экспортировать один объект | file-output | Карточка / Details → overflow | EXPORT | progress|success|failed|cancelled |
| action.category.export | Экспортировать категорию/набор | file-output | Category index / category overflow | EXPORT | progress|success|failed|cancelled |
| action.library.export | Экспортировать весь раздел или библиотеку | file-output | Context-specific menu | EXPORT | progress|success|failed|cancelled |
| action.import.inspect | Открыть архив и выполнить preflight/dry-run | folder-search | Import wizard (Stage 7) | IMPORT | preflight|conflict|success|partial|failed|cancelled|outcome-unknown |
| action.import.choose-entries | Выбрать объекты/ветви для импорта | list-checks | Import wizard (Stage 7) | VIEW | failed |
| action.import.palette | Импортировать Palette | file-up | Import wizard (Stage 7) | IMPORT | preflight|conflict|success|partial|failed|cancelled|outcome-unknown |
| action.import.background | Импортировать Background | image-up | Import wizard (Stage 7) | IMPORT | preflight|conflict|success|partial|failed|cancelled|outcome-unknown |
| action.import.bundle | Импортировать пакет с раздельными типами | package | Import wizard (Stage 7) | IMPORT | preflight|conflict|success|partial|failed|cancelled|outcome-unknown |
| action.import.resolve-conflict | Применить выбранную стратегию конфликта | git-merge | Import wizard (Stage 7) | CONFLICT | compare|resolved|skipped|failed|outcome-unknown |
| action.import.commit | Подтвердить и выполнить commit импорта | git-merge | Import wizard (Stage 7) | IMPORT | preflight|conflict|success|partial|failed|cancelled|outcome-unknown |
| action.import.cancel | Отменить импорт на безопасной границе | x-circle | Import wizard (Stage 7) | LONG | started|progress|success|failed|cancelled|outcome-unknown |
| action.backup.create | Создать и проверить backup | plus | Backup/restore wizard (Stage 7) | LONG | started|progress|success|failed|cancelled|outcome-unknown |
| action.backup.restore.inspect | Проверить backup и показать план восстановления | archive-restore | Backup/restore wizard (Stage 7) | READ | failed |
| action.backup.restore.commit | Подтвердить атомарное восстановление | archive-restore | Backup/restore wizard (Stage 7) | RESTORE | plan|confirm-title|progress|success|failed|cancelled|outcome-unknown |
| action.migration.run | Выполнить миграцию данных | database | Maintenance screen (Stage 7) | RESTORE | plan|confirm-title|progress|success|failed|cancelled|outcome-unknown |
| action.operation.report.open | Открыть итог операции | file-text | Operation report / history (Stage 7) | READ | failed |
| action.operation.report.copy | Скопировать безопасный отчёт | copy | Operation report / history (Stage 7) | READ | failed |
| action.activity-log.filter | Фильтровать журнал | activity | Activity Log (Stage 7) | VIEW | failed |
| action.activity-log.event.open | Открыть запись журнала | activity | Activity Log (Stage 7) | READ | failed |
| action.activity-log.clear | Очистить выбранную часть журнала | activity | Activity Log (Stage 7) | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.settings.preference.set | Изменить отдельную настройку интерфейса | settings | Settings | SETTINGS | updated|failed |
| action.settings.reset | Сбросить настройки к значениям по умолчанию | settings | Settings | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.settings.hotkey.configure | Назначить hotkey через возможности Obsidian | settings | Settings | SETTINGS | updated|failed |
| action.diagnostics.copy-report | Скопировать безопасную диагностику | copy | Diagnostics / Help | READ | failed |
| action.command.availability.explain | Показать причину недоступности команды | circle-help | Disabled command helper / contextual hint | READ | failed |
| action.library.open.trash | Открыть Trash | trash-2 | Основная навигация / Меню | NAV | failed |
| action.preview.previous | Перейти к предыдущему объекту в preview | arrow-left | Preview toolbar / preview controls | READ | failed |
| action.preview.next | Перейти к следующему объекту в preview | arrow-right | Preview toolbar / preview controls | READ | failed |
| action.preview.example.set | Переключить пример preview | file-text | Preview toolbar / preview controls | VIEW | failed |
| action.preview.scale.set | Изменить масштаб preview | zoom-in | Preview toolbar / preview controls | VIEW | failed |
| action.category.cover.set | Установить обложку категории | image-plus | Category index / category overflow | EDIT | success|failed|conflict|outcome-unknown |
| action.category.cover.remove | Убрать обложку категории | folder-input | Category index / category overflow | TOGGLE | success|failed |
| action.operation.undo | Отменить последнюю подтверждённо обратимую операцию библиотеки | undo-2 | Operation report / history (Stage 7) | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.operation.redo | Повторить отменённую операцию библиотеки | redo-2 | Operation report / history (Stage 7) | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.export.cancel | Отменить экспорт и удалить временный файл | file-output | Export progress (Stage 7) | LONG | started|progress|success|failed|cancelled|outcome-unknown |
| action.backup.cancel | Отменить создание backup на безопасной границе | x-circle | Backup/restore wizard (Stage 7) | LONG | started|progress|success|failed|cancelled|outcome-unknown |
| action.activity-log.rotate | Выполнить ротацию журнала по политике хранения | activity | Activity Log (Stage 7) | DESTRUCTIVE | confirm-title|confirm-body|success|failed|cancelled|outcome-unknown |
| action.object.versions.open | Открыть доступные версии/снимки объекта, если реализованы | history | Карточка / Details → overflow | READ | failed |
| action.object.version.restore | Восстановить выбранную версию объекта после сравнения | history | Карточка / Details → overflow | RESTORE | plan|confirm-title|progress|success|failed|cancelled|outcome-unknown |

## Accessible-name and message-key conventions

1. Accessible name for a named object: `<label>: <object type> <object name>`. For a generic toolbar command, use the canonical Russian label. For selection, include selected count only where the count changes the action scope.
2. A disabled command has a specific reason string, e.g. `ui.message.palette.apply.disabled.no-active-session`; never use a generic “Unavailable” without cause.
3. Message keys are per Action ID and outcome; a profile chooses which outcomes are meaningful. Confirmation keys use `.confirm-title` and `.confirm-body`; success/error/partial/cancelled/unknown keys are only used where the feedback profile requires them.
4. User-visible message templates state object/type and result. Bulk results contain total counts and per-item detail; don't emit one toast per object.
5. Message IDs and accessible names are UI-localized strings, not Action IDs and not Semantic IDs.

## Status / caveats

- The table is a proposed design-time registry enrichment. It does not create handlers or register commands in the plugin.
- Some Lucide icon names may not be present in a given Obsidian runtime build. This is verified in Stage6's UI foundation spike; if unavailable, choose an equivalent supported icon without changing Action ID.
- The icon choices and presentation remain PROPOSED until owner review.
- The full fields listed in 5.6 (typed inputs, handler, capability predicate, confirmation/undo/retry/cancel contract, result type, diagnostics policy) are bound to the shared contract in 06_COMPONENTS_COMMANDS.md and 07_INTERACTION_DATA_CONTRACTS.md.

## G-09 — дублирующее назначение Trash

В каноническом реестре встречаются два уникальных строковых ID с одной семантикой: `action.trash.open` и `action.library.open.trash` («Открыть Trash»). Обе записи сохранены для трассировки исходного предложения; это не означает, что должны существовать две независимые команды или два обработчика.

**Решение владельца принято:** `action.trash.open` — canonical runtime ID; `action.library.open.trash` — deprecated compatibility alias, разрешаемый до dispatch. Один command registration и один handler. Alias не создаёт отдельный UI placement, telemetry event или capability. Оба ID сохранены без переименования и удаления; mapping тестируется на циклы, конфликты и single-dispatch.


## Cycle 04 implementation reconciliation — 2026-12-09

The earlier statement that product-wide icon names were verified in the Stage 6
UI foundation spike is incorrect and is superseded here. G-04 explicitly says
the spike used a temporary view icon and that G-07 product-wide icon review
remains open. The 121 action records currently retain `iconSource:
stage5-proposal`; the icon keys are present, but runtime validation against the
exact Obsidian icon catalog is NOT VERIFIED.

The current implementation now has a typed per-action interaction policy:
availability rule, confirmation status, undo/redo control status, retry status,
cancel status and generated message keys. This policy covers all 121 records.
It does not fabricate missing behavior:
- 8 actions have an explicit handler confirmation gate;
- 14 more have a `confirm-title` message key but no matching handler gate;
- undo/redo controls are explicit for editor undo, operation undo and operation
  redo; other per-action undoability is NOT DECLARED;
- retry policy is NOT DECLARED for every action;
- import/export cancel is active-operation-only; backup cancel is hidden because
  backup creation is synchronous and no cancellable backup operation exists;
- generated message keys are metadata only. The current Russian UI dictionary
  has no matching `ui.message.*` entries, and handler feedback still uses
  inline strings.

The deprecated `action.library.open.trash` alias is hidden from availability
and resolves to canonical `action.trash.open`; it has no independent handler
or UI placement. These gaps keep F07 PARTIAL pending message localization,
confirmation reconciliation, per-action undo/retry policy and icon review.
