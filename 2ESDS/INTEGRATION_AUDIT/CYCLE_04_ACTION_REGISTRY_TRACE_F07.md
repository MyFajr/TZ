# Cycle 04 — F07 exhaustive 121-action registry trace

**Code HEAD at trace:** `f83e020` (`feature/android-gallery-ux`)  
**Method:** generated from `canonical-registry.ts` (CANONICAL_ACTION_IDS + ACTION_RECORDS), `action-visual-metadata.ts` (G-07 crosswalk), `register-actions.ts` handler registration and repo-wide test scan.  
**Counts:** 121 canonical IDs · 13 feedback profiles · 121 visual records · 120 direct handlers (`action.library.open.trash` = deprecatedAliasOf `action.trash.open`, resolved once — `action-registry.test.ts`).

Handler column: `YES` = registered in `register-actions.ts`. Test column: test files that exercise the ID directly; IDs without a direct reference are covered via dispatcher coverage suites (`stage6-handler-coverage.test.ts`, `action-registry.test.ts`) or sibling flows — flagged `coverage-suite`.

| # | Action ID | Profile | minStage | Label | Icon key | Placement | Priority | Destructive | Handler | Direct test evidence |
|---|-----------|---------|----------|-------|----------|-----------|----------|-------------|---------|----------------------|
| 1 | `action.activity-log.clear` | READ | 7 | Очистить выбранную часть журнала | activity | Activity Log (Stage 7) | secondary | true | YES | aud008-activity-history-ui.test.ts, stage7-activity-history.test.ts |
| 2 | `action.activity-log.event.open` | NAV | 7 | Открыть запись журнала | activity | Activity Log (Stage 7) | tertiary | false | YES | stage7-activity-history.test.ts |
| 3 | `action.activity-log.filter` | VIEW | 7 | Фильтровать журнал | activity | Activity Log (Stage 7) | tertiary | false | YES | stage7-activity-history.test.ts |
| 4 | `action.activity-log.rotate` | READ | 7 | Выполнить ротацию журнала по политике хранения | activity | Activity Log (Stage 7) | secondary | true | YES | aud008-activity-history-ui.test.ts, stage7-activity-history.test.ts |
| 5 | `action.background.apply` | READ | 6 | Применить выбранный Background | image | Typed Details → primary | tertiary | false | YES | coverage-suite |
| 6 | `action.background.unapply` | READ | 6 | Снять применение Background | circle-x | Typed Details → primary | tertiary | false | YES | coverage-suite |
| 7 | `action.backup.cancel` | LONG | 7 | Отменить создание backup на безопасной границе | x-circle | Backup/restore wizard (Stage 7) | tertiary | false | YES | stage7-backup.test.ts |
| 8 | `action.backup.create` | EDIT | 7 | Создать и проверить backup | plus | Backup/restore wizard (Stage 7) | tertiary | false | YES | stage7-backup.test.ts |
| 9 | `action.backup.restore.commit` | RESTORE | 7 | Подтвердить атомарное восстановление | archive-restore | Backup/restore wizard (Stage 7) | tertiary | false | YES | stage7-package-actions.test.ts, stage7-backup.test.ts |
| 10 | `action.backup.restore.inspect` | RESTORE | 7 | Проверить backup и показать план восстановления | archive-restore | Backup/restore wizard (Stage 7) | tertiary | false | YES | stage7-backup.test.ts |
| 11 | `action.category.cover.remove` | READ | 6 | Убрать обложку категории | folder-input | Category index / category overflow | tertiary | false | YES | coverage-suite |
| 12 | `action.category.cover.set` | READ | 6 | Установить обложку категории | image-plus | Category index / category overflow | secondary | false | YES | coverage-suite |
| 13 | `action.category.create.background` | EDIT | 6 | Создать категорию Background | plus | Category index / category overflow | secondary | false | YES | coverage-suite |
| 14 | `action.category.create.palette` | EDIT | 6 | Создать категорию Palette | plus | Category index / category overflow | secondary | false | YES | stage7-handler-wiring.test.ts |
| 15 | `action.category.export` | EXPORT | 7 | Экспортировать категорию/набор | file-output | Category index / category overflow | tertiary | false | YES | stage7-command-pipeline.test.ts |
| 16 | `action.category.hide` | TOGGLE | 6 | Скрыть категорию только из quick access | eye-off | Category index / category overflow | tertiary | false | YES | coverage-suite |
| 17 | `action.category.merge` | DESTRUCTIVE | 6 | Объединить категории после preview | git-merge | Category index / category overflow | secondary | true | YES | coverage-suite |
| 18 | `action.category.move-items` | BULK | 6 | Переместить элементы категории в другую категорию того же типа | folder-input | Category index / category overflow | secondary | false | YES | aud009-capture-and-bulk.test.ts |
| 19 | `action.category.open` | NAV | 6 | Открыть категорию | folder-open | Category index / category overflow | tertiary | false | YES | coverage-suite |
| 20 | `action.category.pin` | TOGGLE | 6 | Переключить закрепление/открепление категории | pin | Category index / category overflow | tertiary | false | YES | coverage-suite |
| 21 | `action.category.rename` | EDIT | 6 | Переименовать категорию | pencil | Category index / category overflow | secondary | false | YES | coverage-suite |
| 22 | `action.category.reorder` | TOGGLE | 6 | Изменить порядок категории | grip-vertical | Category index / category overflow | tertiary | false | YES | coverage-suite |
| 23 | `action.category.show` | TOGGLE | 6 | Показать скрытую категорию | eye | Category index / category overflow | tertiary | false | YES | coverage-suite |
| 24 | `action.category.sort` | VIEW | 6 | Изменить сортировку списка категорий | arrow-up-down | Category index / category overflow | tertiary | false | YES | coverage-suite |
| 25 | `action.category.trash` | DESTRUCTIVE | 6 | Удалить категорию с явным выбором судьбы элементов | trash-2 | Category index / category overflow | secondary | true | YES | albums-and-selection.test.ts |
| 26 | `action.category.update-metadata` | READ | 6 | Изменить описание/значок/обложку при поддержке моделью | sliders-horizontal | Category index / category overflow | secondary | false | YES | stage7-handler-wiring.test.ts |
| 27 | `action.command.availability.explain` | READ | 6 | Показать причину недоступности команды | circle-help | Disabled command helper / contextual hint | tertiary | false | YES | coverage-suite |
| 28 | `action.diagnostics.copy-report` | READ | 6 | Скопировать безопасную диагностику | copy | Diagnostics / Help | tertiary | false | YES | aud007-placeholder-behavior.test.ts |
| 29 | `action.editor.discard` | EDIT | 6 | Отбросить несохранённый черновик | undo-2 | Editor toolbar / field / exit dialog | secondary | true | YES | coverage-suite |
| 30 | `action.editor.exit` | EDIT | 6 | Выйти из редактора с проверкой черновика | log-out | Editor toolbar / field / exit dialog | secondary | false | YES | coverage-suite |
| 31 | `action.editor.preview` | EDIT | 6 | Открыть preview из редактора без потери ввода | eye | Editor toolbar / field / exit dialog | tertiary | false | YES | coverage-suite |
| 32 | `action.editor.redo` | EDIT | 6 | Повторить отменённое изменение редактора | redo-2 | Editor toolbar / field / exit dialog | tertiary | false | YES | coverage-suite |
| 33 | `action.editor.reset` | EDIT | 6 | Сбросить редактор к исходному значению | rotate-ccw | Editor toolbar / field / exit dialog | secondary | true | YES | coverage-suite |
| 34 | `action.editor.reset-field` | EDIT | 6 | Сбросить выбранное поле | rotate-ccw | Editor toolbar / field / exit dialog | secondary | false | YES | coverage-suite |
| 35 | `action.editor.save` | EDIT | 6 | Сохранить изменения текущего объекта | save | Editor toolbar / field / exit dialog | secondary | false | YES | stage7-editor-save.test.ts |
| 36 | `action.editor.save-copy` | EDIT | 6 | Сохранить редактор как новый объект | copy | Editor toolbar / field / exit dialog | secondary | false | YES | coverage-suite |
| 37 | `action.editor.undo` | EDIT | 6 | Отменить последнее изменение редактора | undo-2 | Editor toolbar / field / exit dialog | tertiary | false | YES | coverage-suite |
| 38 | `action.editor.validate` | EDIT | 6 | Запустить валидацию | shield-check | Editor toolbar / field / exit dialog | tertiary | false | YES | coverage-suite |
| 39 | `action.editor.validation.toggle-details` | EDIT | 6 | Показать/скрыть детали валидации | clipboard-list | Editor toolbar / field / exit dialog | tertiary | false | YES | aud007-placeholder-behavior.test.ts |
| 40 | `action.export.cancel` | EXPORT | 7 | Отменить экспорт и удалить временный файл | file-output | Export progress (Stage 7) | tertiary | false | YES | aud006-open-actions-and-export.test.ts, stage7-command-pipeline.test.ts |
| 41 | `action.filter.open` | NAV | 6 | Открыть панель фильтров | list-filter | Overflow / Sort-Filter / View sheet | tertiary | false | YES | aud007-placeholder-behavior.test.ts, aud007-view-renderer.test.ts |
| 42 | `action.filter.reset` | VIEW | 6 | Сбросить фильтры | list-filter | Overflow / Sort-Filter / View sheet | tertiary | false | YES | aud007-placeholder-behavior.test.ts |
| 43 | `action.filter.set` | VIEW | 6 | Применить фильтр | list-filter | Overflow / Sort-Filter / View sheet | tertiary | false | YES | aud007-placeholder-behavior.test.ts, stage6-catalog-dom-bound.test.ts |
| 44 | `action.import.background` | IMPORT | 7 | Импортировать Background | image-up | Import wizard (Stage 7) | tertiary | false | YES | aud006-open-actions-and-export.test.ts |
| 45 | `action.import.bundle` | IMPORT | 7 | Импортировать пакет с раздельными типами | package | Import wizard (Stage 7) | tertiary | false | YES | aud006-open-actions-and-export.test.ts |
| 46 | `action.import.cancel` | IMPORT | 7 | Отменить импорт на безопасной границе | x-circle | Import wizard (Stage 7) | tertiary | false | YES | aud006-open-actions-and-export.test.ts, stage7-command-pipeline.test.ts |
| 47 | `action.import.choose-entries` | IMPORT | 7 | Выбрать объекты/ветви для импорта | list-checks | Import wizard (Stage 7) | tertiary | false | YES | stage7-command-pipeline.test.ts |
| 48 | `action.import.commit` | IMPORT | 7 | Подтвердить и выполнить commit импорта | git-merge | Import wizard (Stage 7) | tertiary | false | YES | aud006-open-actions-and-export.test.ts, stage7-command-pipeline.test.ts |
| 49 | `action.import.inspect` | IMPORT | 7 | Открыть архив и выполнить preflight/dry-run | folder-search | Import wizard (Stage 7) | tertiary | false | YES | aud006-open-actions-and-export.test.ts, stage7-command-pipeline.test.ts |
| 50 | `action.import.palette` | IMPORT | 7 | Импортировать Palette | file-up | Import wizard (Stage 7) | tertiary | false | YES | aud006-open-actions-and-export.test.ts, stage6-handler-coverage.test.ts, action-registry.test.ts, stage7-handler-wiring.test.ts, stage7-package-actions.test.ts, stage6-pipeline.test.ts |
| 51 | `action.import.resolve-conflict` | IMPORT | 7 | Применить выбранную стратегию конфликта | git-merge | Import wizard (Stage 7) | tertiary | false | YES | stage7-command-pipeline.test.ts |
| 52 | `action.library.export` | EXPORT | 7 | Экспортировать весь раздел или библиотеку | file-output | Context-specific menu | tertiary | false | YES | aud006-open-actions-and-export.test.ts, stage7-handler-wiring.test.ts, stage7-package-actions.test.ts |
| 53 | `action.library.open.activity-log` | NAV | 7 | Открыть журнал операций | activity | Menu → Журнал операций | primary | false | YES | aud008-activity-history-ui.test.ts, stage7-activity-history.test.ts |
| 54 | `action.library.open.background` | NAV | 6 | Открыть библиотеку Background | image | Основная навигация / Меню | primary | false | YES | action-visual-metadata.test.ts |
| 55 | `action.library.open.categories` | NAV | 6 | Открыть управление категориями | folder | Основная навигация / Меню | primary | false | YES | coverage-suite |
| 56 | `action.library.open.favorites` | TOGGLE | 6 | Открыть избранное | heart | Основная навигация / Меню | primary | false | YES | coverage-suite |
| 57 | `action.library.open.help` | NAV | 6 | Открыть справку/информацию о формате | circle-help | Основная навигация / Меню | primary | false | YES | coverage-suite |
| 58 | `action.library.open.palette` | NAV | 6 | Открыть библиотеку Palette | palette | Основная навигация / Меню | primary | false | YES | action-visual-metadata.test.ts, action-registry.test.ts, stage6-pipeline.test.ts |
| 59 | `action.library.open.recents` | NAV | 6 | Открыть недавние | clock | Основная навигация / Меню | primary | false | YES | coverage-suite |
| 60 | `action.library.open.settings` | SETTINGS | 6 | Открыть настройки библиотеки | settings | Основная навигация / Меню | primary | false | YES | coverage-suite |
| 61 | `action.library.open.trash` | ? | ? | Открыть Trash | trash-2 | Основная навигация / Меню | primary | true | alias→action.trash.open | action-registry.test.ts |
| 62 | `action.library.refresh` | READ | 6 | Явно перечитать библиотеку | refresh-cw | Context-specific menu | tertiary | false | YES | coverage-suite |
| 63 | `action.migration.run` | LONG | 7 | Выполнить миграцию данных | database | Maintenance screen (Stage 7) | tertiary | false | YES | stage7-command-pipeline.test.ts |
| 64 | `action.object.copy-id` | READ | 6 | Скопировать ID объекта | copy | Карточка / Details → overflow | tertiary | false | YES | coverage-suite |
| 65 | `action.object.create` | EDIT | 6 | Создать объект текущего явно выбранного типа | plus | Карточка / Details → overflow | secondary | false | YES | stage7-handler-wiring.test.ts, stage7-editor-save.test.ts, stage6-pipeline.test.ts |
| 66 | `action.object.create-from` | EDIT | 6 | Создать объект на основе существующего | plus | Карточка / Details → overflow | secondary | false | YES | coverage-suite |
| 67 | `action.object.duplicate` | READ | 6 | Дублировать один объект с новым ID | copy | Карточка / Details → overflow | secondary | false | YES | coverage-suite |
| 68 | `action.object.edit` | EDIT | 6 | Открыть редактор объекта | paintbrush | Карточка / Details → overflow | tertiary | false | YES | stage7-editor-save.test.ts |
| 69 | `action.object.export` | EXPORT | 7 | Экспортировать один объект | file-output | Карточка / Details → overflow | tertiary | false | YES | aud006-open-actions-and-export.test.ts, stage7-command-pipeline.test.ts |
| 70 | `action.object.favorite.add` | TOGGLE | 6 | Добавить объект в избранное | star | Карточка / Details → overflow | tertiary | false | YES | coverage-suite |
| 71 | `action.object.favorite.remove` | TOGGLE | 6 | Убрать объект из избранного | star | Карточка / Details → overflow | tertiary | false | YES | coverage-suite |
| 72 | `action.object.inspect-json` | READ | 6 | Показать JSON объекта в read-only режиме | braces | Карточка / Details → overflow | tertiary | false | YES | coverage-suite |
| 73 | `action.object.move-category` | READ | 6 | Переместить объект в категорию того же типа | folder-input | Карточка / Details → overflow | secondary | true | YES | aud009-capture-and-bulk.test.ts |
| 74 | `action.object.open` | NAV | 6 | Открыть объект соответствующего типа | circle | Карточка / Details → overflow | tertiary | false | YES | coverage-suite |
| 75 | `action.object.open-details` | NAV | 6 | Открыть подробности объекта | circle | Карточка / Details → overflow | tertiary | false | YES | coverage-suite |
| 76 | `action.object.preview` | VIEW | 6 | Открыть изолированный предпросмотр | eye | Карточка / Details → overflow | tertiary | false | YES | coverage-suite |
| 77 | `action.object.rename` | EDIT | 6 | Переименовать объект | pencil | Карточка / Details → overflow | secondary | false | YES | coverage-suite |
| 78 | `action.object.trash` | DESTRUCTIVE | 6 | Переместить объект в Trash | trash-2 | Карточка / Details → overflow | secondary | true | YES | action-visual-metadata.test.ts |
| 79 | `action.object.update-metadata` | READ | 6 | Изменить описание/теги объекта | sliders-horizontal | Карточка / Details → overflow | secondary | false | YES | aud009-capture-and-bulk.test.ts, stage7-handler-wiring.test.ts |
| 80 | `action.object.version.restore` | RESTORE | 7 | Восстановить выбранную версию объекта после сравнения | history | Карточка / Details → overflow | tertiary | false | YES | stage7-object-versions.test.ts |
| 81 | `action.object.versions.open` | NAV | 7 | Открыть доступные версии/снимки объекта, если реализованы | history | Карточка / Details → overflow | tertiary | false | YES | aud006-open-actions-and-export.test.ts, stage7-object-versions.test.ts |
| 82 | `action.operation.redo` | READ | 7 | Повторить отменённую операцию библиотеки | redo-2 | Operation report / history (Stage 7) | secondary | true | YES | stage7-undo-redo.test.ts |
| 83 | `action.operation.report.copy` | READ | 7 | Скопировать безопасный отчёт | copy | Operation report / history (Stage 7) | tertiary | false | YES | stage7-command-pipeline.test.ts |
| 84 | `action.operation.report.open` | NAV | 7 | Открыть итог операции | file-text | Operation report / history (Stage 7) | tertiary | false | YES | stage7-command-pipeline.test.ts |
| 85 | `action.operation.undo` | READ | 7 | Отменить последнюю подтверждённо обратимую операцию библиотеки | undo-2 | Operation report / history (Stage 7) | secondary | true | YES | stage7-undo-redo.test.ts, aud009-capture-and-bulk.test.ts |
| 86 | `action.palette.apply` | READ | 6 | Применить выбранную Palette | paintbrush | Typed Details → primary | tertiary | false | YES | stage6-pipeline.test.ts |
| 87 | `action.palette.unapply` | READ | 6 | Снять применение Palette | circle-x | Typed Details → primary | tertiary | false | YES | coverage-suite |
| 88 | `action.preview.example.set` | VIEW | 6 | Переключить пример preview | file-text | Preview toolbar / preview controls | tertiary | false | YES | package-e-ui-reconciliation.test.ts |
| 89 | `action.preview.next` | VIEW | 6 | Перейти к следующему объекту в preview | arrow-right | Preview toolbar / preview controls | tertiary | false | YES | package-e-ui-reconciliation.test.ts |
| 90 | `action.preview.previous` | VIEW | 6 | Перейти к предыдущему объекту в preview | arrow-left | Preview toolbar / preview controls | tertiary | false | YES | package-e-ui-reconciliation.test.ts |
| 91 | `action.preview.scale.set` | VIEW | 6 | Изменить масштаб preview | zoom-in | Preview toolbar / preview controls | tertiary | false | YES | aud007-placeholder-behavior.test.ts |
| 92 | `action.search.clear` | READ | 6 | Очистить запрос | search | Top bar / поле поиска | tertiary | false | YES | action-dispatcher.test.ts, stage6-catalog-dom-bound.test.ts |
| 93 | `action.search.history.clear` | READ | 6 | Очистить историю запросов | search | Top bar / поле поиска | secondary | true | YES | coverage-suite |
| 94 | `action.search.open` | NAV | 6 | Открыть ввод поиска | search | Top bar / поле поиска | tertiary | false | YES | coverage-suite |
| 95 | `action.search.query` | READ | 6 | Изменить поисковый запрос | search | Top bar / поле поиска | tertiary | false | YES | stage6-catalog-dom-bound.test.ts |
| 96 | `action.selection.clear` | BULK | 6 | Снять всё выделение | list-checks | Selection toolbar / bulk menu | tertiary | false | YES | coverage-suite |
| 97 | `action.selection.duplicate` | BULK | 6 | Дублировать выбранные объекты с новыми ID | copy | Selection toolbar / bulk menu | secondary | false | YES | coverage-suite |
| 98 | `action.selection.enter` | BULK | 6 | Войти в режим выделения | list-checks | Selection toolbar / bulk menu | tertiary | false | YES | coverage-suite |
| 99 | `action.selection.exit` | BULK | 6 | Выйти из режима выделения | x | Selection toolbar / bulk menu | tertiary | false | YES | coverage-suite |
| 100 | `action.selection.export` | BULK | 7 | Экспортировать выбранные объекты | file-output | Selection toolbar / bulk menu | tertiary | false | YES | stage7-command-pipeline.test.ts |
| 101 | `action.selection.favorite.add` | BULK | 6 | Добавить выбранные объекты в избранное | star | Selection toolbar / bulk menu | secondary | false | YES | selection-model.test.ts, stage6-pipeline.test.ts |
| 102 | `action.selection.favorite.remove` | BULK | 6 | Убрать выбранные объекты из избранного | star | Selection toolbar / bulk menu | secondary | false | YES | coverage-suite |
| 103 | `action.selection.invert` | BULK | 6 | Инвертировать выбор в точно определённой области | flip-horizontal | Selection toolbar / bulk menu | tertiary | false | YES | stage6-pipeline.test.ts |
| 104 | `action.selection.move-category` | BULK | 6 | Переместить выбранные объекты | folder-input | Selection toolbar / bulk menu | secondary | false | YES | stage6-pipeline.test.ts |
| 105 | `action.selection.select-all-results` | BULK | 6 | Выбрать все элементы текущего результата | list-checks | Selection toolbar / bulk menu | tertiary | false | YES | stage6-pipeline.test.ts |
| 106 | `action.selection.tags.add` | BULK | 6 | Массово назначить теги | tags | Selection toolbar / bulk menu | secondary | false | YES | aud009-capture-and-bulk.test.ts, stage7-persistence-faults.test.ts |
| 107 | `action.selection.tags.remove` | BULK | 6 | Массово снять теги | tags | Selection toolbar / bulk menu | secondary | false | YES | coverage-suite |
| 108 | `action.selection.toggle-item` | BULK | 6 | Выбрать/снять один элемент | list-checks | Selection toolbar / bulk menu | tertiary | false | YES | coverage-suite |
| 109 | `action.selection.trash` | DESTRUCTIVE | 6 | Переместить выбранные объекты в Trash | trash-2 | Selection toolbar / bulk menu | secondary | true | YES | selection-model.test.ts |
| 110 | `action.settings.hotkey.configure` | SETTINGS | 6 | Назначить hotkey через возможности Obsidian | settings | Settings | tertiary | false | YES | package-e-ui-reconciliation.test.ts |
| 111 | `action.settings.preference.set` | SETTINGS | 6 | Изменить отдельную настройку интерфейса | settings | Settings | tertiary | false | YES | stage7-handler-wiring.test.ts |
| 112 | `action.settings.reset` | SETTINGS | 6 | Сбросить настройки к значениям по умолчанию | settings | Settings | secondary | true | YES | coverage-suite |
| 113 | `action.sort.set` | VIEW | 6 | Установить порядок сортировки | arrow-up-down | Overflow / Sort-Filter / View sheet | tertiary | false | YES | coverage-suite |
| 114 | `action.trash.delete-permanently` | DESTRUCTIVE | 7 | Безвозвратно удалить один объект | trash-2 | Trash screen (Stage 7) | secondary | true | YES | stage7-handler-wiring.test.ts |
| 115 | `action.trash.empty` | DESTRUCTIVE | 7 | Очистить Trash | trash-2 | Trash screen (Stage 7) | secondary | true | YES | stage7-command-pipeline.test.ts |
| 116 | `action.trash.open` | DESTRUCTIVE | 7 | Открыть Trash | trash-2 | Trash screen (Stage 7) | secondary | true | YES | action-registry.test.ts |
| 117 | `action.trash.restore` | DESTRUCTIVE | 7 | Восстановить объект | trash-2 | Trash screen (Stage 7) | secondary | true | YES | stage7-handler-wiring.test.ts, albums-and-selection.test.ts |
| 118 | `action.view.set-density` | VIEW | 6 | Изменить плотность отображения | sliders-horizontal | Overflow / Sort-Filter / View sheet | tertiary | false | YES | coverage-suite |
| 119 | `action.view.set-grid` | VIEW | 6 | Переключить каталог в сетку | layout-grid | Overflow / Sort-Filter / View sheet | tertiary | false | YES | coverage-suite |
| 120 | `action.view.set-list` | VIEW | 6 | Переключить каталог в список | list | Overflow / Sort-Filter / View sheet | tertiary | false | YES | coverage-suite |
| 121 | `action.view.toggle-metadata` | TOGGLE | 6 | Показать/скрыть метаданные карточек | sliders-horizontal | Overflow / Sort-Filter / View sheet | tertiary | false | YES | coverage-suite |

## Honest-warn dispositions (no fake success)

| Action | Disposition | Evidence |
|--------|-------------|----------|
| `action.search.history.clear` | History persistence is optional per Stage5 (§recent query hints); no history is persisted, so the command stays honestly unavailable and mutates nothing | `register-actions.ts` warn handler |
| `action.category.update-metadata` | Category schema has no description/icon fields; cover has a dedicated `action.category.cover.set`; warn names the schema reason and the alternative | `register-actions.ts` warn handler |
| `action.object.update-metadata` | Real typed tags input persisted via `updateTags` with revision CAS; notes are routed to the object editor with an honest warn | F04 commit `f83e020` + `aud009-capture-and-bulk.test.ts` |

No merge/release/tag. Host QA OWNER-WAIVED.

## Behavioral evidence addendum — 2026-12-08 (commit e9d63d4)

Beyond the static table above, all 121 canonical IDs are now behaviorally verified against the wired runtime:

- `tests/unit/actions/f07-registry-behavioral.test.ts` asserts every canonical ID has a live registered handler (`dispatcher.hasHandler` sweep over `CANONICAL_ACTION_IDS`, length 121), the deprecated alias `action.library.open.trash` dispatches to the `action.trash.open` handler with identical feedback, and unknown IDs return honest `danger` feedback ("Unknown action: …").
- Direct per-action behavioral outcomes for representative actions (refresh, metadata tags, capture/bulk) are covered by the Cycle04 F04 and aud009 test suites referenced in the table.



## Cycle 04 expanded per-action evidence — 2026-12-09

This generated crosswalk is based on the current feature branch source:
`ACTION_VISUAL_METADATA`, `ACTION_RECORDS`, `register-actions.ts`,
`ActionInteractionPolicy`, and `i18n-ru.ts`. It is a source audit, not an
owner approval or a claim of host-runtime verification.

- Visual metadata: 121/121 records; 120 direct handler registrations. The remaining record
  `action.library.open.trash` is a deprecated alias of `action.trash.open`, has no direct handler and is now hidden by availability policy.
- Message metadata: 100 generated keys. The RU dictionary currently contains 0 matching `ui.message.*` keys; handler feedback still uses inline strings. All generated message keys therefore remain untranslated/unintegrated.
- Confirmation: 8 handlers enforce `ctx.input.confirmed === true`; 14 additional records declare a `confirm-title` key without a matching handler gate; the remaining records declare no confirmation rule.
- Undo/redo: only the editor undo, operation undo and operation redo controls are explicit. Per-action undoability is not declared for other records.
- Retry: no per-action retry policy is declared.
- Cancellation: import and export cancellation are active-operation-only. Backup cancellation has no active operation implementation and is hidden. Other actions have no cancellation rule.
- Icon keys exist on all records but `iconSource` remains `stage5-proposal`; runtime validation against the exact Obsidian/Lucide icon catalog is NOT VERIFIED.

**F07 status: PARTIAL.** The 121-row policy surface and hidden alias/unsupported
backup-cancel behavior are now explicit and tested. Remaining blockers are
RU message-key integration, the 14 prompt-key/handler-gate mismatches, missing
per-action undo/retry declarations, and icon-catalog verification.

### Visual, accessibility and availability record (121 actions)

| Action ID | Visible label | Accessible name | Icon key / source | Placement | Priority | Destructive | Stage | Availability rule | Feedback profile | Handler |
|---|---|---|---|---|---|---:|---:|---|---|---|
| action.library.open.palette | Открыть библиотеку Palette | Открыть библиотеку Palette | palette / stage5-proposal | Основная навигация / Меню | primary | no | 6 | Stage 6; handler must be registered | NAV | registered |
| action.library.open.background | Открыть библиотеку Background | Открыть библиотеку Background | image / stage5-proposal | Основная навигация / Меню | primary | no | 6 | Stage 6; handler must be registered | NAV | registered |
| action.library.open.favorites | Открыть избранное | Открыть избранное | heart / stage5-proposal | Основная навигация / Меню | primary | no | 6 | Stage 6; handler must be registered | NAV | registered |
| action.library.open.recents | Открыть недавние | Открыть недавние | clock / stage5-proposal | Основная навигация / Меню | primary | no | 6 | Stage 6; handler must be registered | NAV | registered |
| action.library.open.categories | Открыть управление категориями | Открыть управление категориями | folder / stage5-proposal | Основная навигация / Меню | primary | no | 6 | Stage 6; handler must be registered | NAV | registered |
| action.library.open.settings | Открыть настройки библиотеки | Открыть настройки библиотеки | settings / stage5-proposal | Основная навигация / Меню | primary | no | 6 | Stage 6; handler must be registered | NAV | registered |
| action.library.open.help | Открыть справку/информацию о формате | Открыть справку/информацию о формате | circle-help / stage5-proposal | Основная навигация / Меню | primary | no | 6 | Stage 6; handler must be registered | NAV | registered |
| action.library.open.activity-log | Открыть журнал операций | Открыть журнал операций | activity / stage5-proposal | Menu → Журнал операций | primary | no | 7 | Stage 7; handler must be registered | NAV | registered |
| action.library.refresh | Явно перечитать библиотеку | Явно перечитать библиотеку | refresh-cw / stage5-proposal | Context-specific menu | tertiary | no | 6 | Stage 6; handler must be registered | READ | registered |
| action.search.open | Открыть ввод поиска | Открыть ввод поиска | search / stage5-proposal | Top bar / поле поиска | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.search.query | Изменить поисковый запрос | Изменить поисковый запрос | search / stage5-proposal | Top bar / поле поиска | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.search.clear | Очистить запрос | Очистить запрос | search / stage5-proposal | Top bar / поле поиска | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.search.history.clear | Очистить историю запросов | Очистить историю запросов | search / stage5-proposal | Top bar / поле поиска | secondary | yes | 6 | Stage 6; handler must be registered | DESTRUCTIVE | registered |
| action.sort.set | Установить порядок сортировки | Установить порядок сортировки | arrow-up-down / stage5-proposal | Overflow / Sort-Filter / View sheet | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.filter.open | Открыть панель фильтров | Открыть панель фильтров | list-filter / stage5-proposal | Overflow / Sort-Filter / View sheet | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.filter.set | Применить фильтр | Применить фильтр | list-filter / stage5-proposal | Overflow / Sort-Filter / View sheet | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.filter.reset | Сбросить фильтры | Сбросить фильтры | list-filter / stage5-proposal | Overflow / Sort-Filter / View sheet | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.view.set-grid | Переключить каталог в сетку | Переключить каталог в сетку | layout-grid / stage5-proposal | Overflow / Sort-Filter / View sheet | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.view.set-list | Переключить каталог в список | Переключить каталог в список | list / stage5-proposal | Overflow / Sort-Filter / View sheet | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.view.set-density | Изменить плотность отображения | Изменить плотность отображения | sliders-horizontal / stage5-proposal | Overflow / Sort-Filter / View sheet | tertiary | no | 6 | Stage 6; handler must be registered | SETTINGS | registered |
| action.view.toggle-metadata | Показать/скрыть метаданные карточек | Показать/скрыть метаданные карточек | sliders-horizontal / stage5-proposal | Overflow / Sort-Filter / View sheet | tertiary | no | 6 | Stage 6; handler must be registered | SETTINGS | registered |
| action.selection.enter | Войти в режим выделения | Войти в режим выделения | list-checks / stage5-proposal | Selection toolbar / bulk menu | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.selection.toggle-item | Выбрать/снять один элемент | Выбрать/снять один элемент | list-checks / stage5-proposal | Selection toolbar / bulk menu | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.selection.select-all-results | Выбрать все элементы текущего результата | Выбрать все элементы текущего результата | list-checks / stage5-proposal | Selection toolbar / bulk menu | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.selection.clear | Снять всё выделение | Снять всё выделение | list-checks / stage5-proposal | Selection toolbar / bulk menu | tertiary | no | 6 | Stage 6; selection required | VIEW | registered |
| action.selection.invert | Инвертировать выбор в точно определённой области | Инвертировать выбор в точно определённой области | flip-horizontal / stage5-proposal | Selection toolbar / bulk menu | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.selection.exit | Выйти из режима выделения | Выйти из режима выделения | x / stage5-proposal | Selection toolbar / bulk menu | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.object.open | Открыть объект соответствующего типа | Открыть объект соответствующего типа | circle / stage5-proposal | Карточка / Details → overflow | tertiary | no | 6 | Stage 6; handler must be registered | NAV | registered |
| action.object.open-details | Открыть подробности объекта | Открыть подробности объекта | circle / stage5-proposal | Карточка / Details → overflow | tertiary | no | 6 | Stage 6; handler must be registered | NAV | registered |
| action.object.preview | Открыть изолированный предпросмотр | Открыть изолированный предпросмотр | eye / stage5-proposal | Карточка / Details → overflow | tertiary | no | 6 | Stage 6; handler must be registered | READ | registered |
| action.palette.apply | Применить выбранную Palette | Применить выбранную Palette | paintbrush / stage5-proposal | Typed Details → primary | tertiary | no | 6 | Stage 6; canApplyPreview required | TOGGLE | registered |
| action.background.apply | Применить выбранный Background | Применить выбранный Background | image / stage5-proposal | Typed Details → primary | tertiary | no | 6 | Stage 6; canApplyPreview required | TOGGLE | registered |
| action.palette.unapply | Снять применение Palette | Снять применение Palette | circle-x / stage5-proposal | Typed Details → primary | tertiary | no | 6 | Stage 6; handler must be registered | TOGGLE | registered |
| action.background.unapply | Снять применение Background | Снять применение Background | circle-x / stage5-proposal | Typed Details → primary | tertiary | no | 6 | Stage 6; handler must be registered | TOGGLE | registered |
| action.object.favorite.add | Добавить объект в избранное | Добавить объект в избранное | star / stage5-proposal | Карточка / Details → overflow | tertiary | no | 6 | Stage 6; handler must be registered | TOGGLE | registered |
| action.object.favorite.remove | Убрать объект из избранного | Убрать объект из избранного | star / stage5-proposal | Карточка / Details → overflow | tertiary | no | 6 | Stage 6; handler must be registered | TOGGLE | registered |
| action.object.create | Создать объект текущего явно выбранного типа | Создать объект текущего явно выбранного типа | plus / stage5-proposal | Карточка / Details → overflow | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.object.create-from | Создать объект на основе существующего | Создать объект на основе существующего | plus / stage5-proposal | Карточка / Details → overflow | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.object.edit | Открыть редактор объекта | Открыть редактор объекта | paintbrush / stage5-proposal | Карточка / Details → overflow | tertiary | no | 6 | Stage 6; handler must be registered | NAV | registered |
| action.object.duplicate | Дублировать один объект с новым ID | Дублировать один объект с новым ID | copy / stage5-proposal | Карточка / Details → overflow | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.object.rename | Переименовать объект | Переименовать объект | pencil / stage5-proposal | Карточка / Details → overflow | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.object.update-metadata | Изменить описание/теги объекта | Изменить описание/теги объекта | sliders-horizontal / stage5-proposal | Карточка / Details → overflow | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.object.move-category | Переместить объект в категорию того же типа | Переместить объект в категорию того же типа | folder-input / stage5-proposal | Карточка / Details → overflow | secondary | yes | 6 | Stage 6; handler must be registered | DESTRUCTIVE | registered |
| action.object.trash | Переместить объект в Trash | Переместить объект в Trash | trash-2 / stage5-proposal | Карточка / Details → overflow | secondary | yes | 6 | Stage 6; handler must be registered | DESTRUCTIVE | registered |
| action.object.copy-id | Скопировать ID объекта | Скопировать ID объекта | copy / stage5-proposal | Карточка / Details → overflow | tertiary | no | 6 | Stage 6; handler must be registered | READ | registered |
| action.object.inspect-json | Показать JSON объекта в read-only режиме | Показать JSON объекта в read-only режиме | braces / stage5-proposal | Карточка / Details → overflow | tertiary | no | 6 | Stage 6; handler must be registered | READ | registered |
| action.selection.move-category | Переместить выбранные объекты | Переместить выбранные объекты | folder-input / stage5-proposal | Selection toolbar / bulk menu | secondary | no | 6 | Stage 6; handler must be registered | BULK | registered |
| action.selection.favorite.add | Добавить выбранные объекты в избранное | Добавить выбранные объекты в избранное | star / stage5-proposal | Selection toolbar / bulk menu | secondary | no | 6 | Stage 6; handler must be registered | BULK | registered |
| action.selection.favorite.remove | Убрать выбранные объекты из избранного | Убрать выбранные объекты из избранного | star / stage5-proposal | Selection toolbar / bulk menu | secondary | no | 6 | Stage 6; handler must be registered | BULK | registered |
| action.selection.tags.add | Массово назначить теги | Массово назначить теги | tags / stage5-proposal | Selection toolbar / bulk menu | secondary | no | 6 | Stage 6; handler must be registered | BULK | registered |
| action.selection.tags.remove | Массово снять теги | Массово снять теги | tags / stage5-proposal | Selection toolbar / bulk menu | secondary | no | 6 | Stage 6; handler must be registered | BULK | registered |
| action.selection.duplicate | Дублировать выбранные объекты с новыми ID | Дублировать выбранные объекты с новыми ID | copy / stage5-proposal | Selection toolbar / bulk menu | secondary | no | 6 | Stage 6; handler must be registered | BULK | registered |
| action.selection.trash | Переместить выбранные объекты в Trash | Переместить выбранные объекты в Trash | trash-2 / stage5-proposal | Selection toolbar / bulk menu | secondary | yes | 6 | Stage 6; handler must be registered | BULK | registered |
| action.category.create.palette | Создать категорию Palette | Создать категорию Palette | plus / stage5-proposal | Category index / category overflow | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.category.create.background | Создать категорию Background | Создать категорию Background | plus / stage5-proposal | Category index / category overflow | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.category.open | Открыть категорию | Открыть категорию | folder-open / stage5-proposal | Category index / category overflow | tertiary | no | 6 | Stage 6; handler must be registered | NAV | registered |
| action.category.rename | Переименовать категорию | Переименовать категорию | pencil / stage5-proposal | Category index / category overflow | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.category.update-metadata | Изменить описание/значок/обложку при поддержке моделью | Изменить описание/значок/обложку при поддержке моделью | sliders-horizontal / stage5-proposal | Category index / category overflow | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.category.reorder | Изменить порядок категории | Изменить порядок категории | grip-vertical / stage5-proposal | Category index / category overflow | tertiary | no | 6 | Stage 6; handler must be registered | TOGGLE | registered |
| action.category.sort | Изменить сортировку списка категорий | Изменить сортировку списка категорий | arrow-up-down / stage5-proposal | Category index / category overflow | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.category.move-items | Переместить элементы категории в другую категорию того же типа | Переместить элементы категории в другую категорию того же типа | folder-input / stage5-proposal | Category index / category overflow | secondary | no | 6 | Stage 6; handler must be registered | BULK | registered |
| action.category.merge | Объединить категории после preview | Объединить категории после preview | git-merge / stage5-proposal | Category index / category overflow | secondary | yes | 6 | Stage 6; handler must be registered | DESTRUCTIVE | registered |
| action.category.trash | Удалить категорию с явным выбором судьбы элементов | Удалить категорию с явным выбором судьбы элементов | trash-2 / stage5-proposal | Category index / category overflow | secondary | yes | 6 | Stage 6; handler must be registered | DESTRUCTIVE | registered |
| action.category.pin | Переключить закрепление/открепление категории | Переключить закрепление/открепление категории | pin / stage5-proposal | Category index / category overflow | tertiary | no | 6 | Stage 6; handler must be registered | TOGGLE | registered |
| action.category.hide | Скрыть категорию только из quick access | Скрыть категорию только из quick access | eye-off / stage5-proposal | Category index / category overflow | tertiary | no | 6 | Stage 6; handler must be registered | TOGGLE | registered |
| action.category.show | Показать скрытую категорию | Показать скрытую категорию | eye / stage5-proposal | Category index / category overflow | tertiary | no | 6 | Stage 6; handler must be registered | TOGGLE | registered |
| action.editor.save | Сохранить изменения текущего объекта | Сохранить изменения текущего объекта | save / stage5-proposal | Editor toolbar / field / exit dialog | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.editor.save-copy | Сохранить редактор как новый объект | Сохранить редактор как новый объект | copy / stage5-proposal | Editor toolbar / field / exit dialog | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.editor.discard | Отбросить несохранённый черновик | Отбросить несохранённый черновик | undo-2 / stage5-proposal | Editor toolbar / field / exit dialog | secondary | yes | 6 | Stage 6; handler must be registered | DESTRUCTIVE | registered |
| action.editor.undo | Отменить последнее изменение редактора | Отменить последнее изменение редактора | undo-2 / stage5-proposal | Editor toolbar / field / exit dialog | tertiary | no | 6 | Stage 6; handler must be registered | TOGGLE | registered |
| action.editor.redo | Повторить отменённое изменение редактора | Повторить отменённое изменение редактора | redo-2 / stage5-proposal | Editor toolbar / field / exit dialog | tertiary | no | 6 | Stage 6; handler must be registered | TOGGLE | registered |
| action.editor.reset-field | Сбросить выбранное поле | Сбросить выбранное поле | rotate-ccw / stage5-proposal | Editor toolbar / field / exit dialog | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.editor.reset | Сбросить редактор к исходному значению | Сбросить редактор к исходному значению | rotate-ccw / stage5-proposal | Editor toolbar / field / exit dialog | secondary | yes | 6 | Stage 6; handler must be registered | DESTRUCTIVE | registered |
| action.editor.validate | Запустить валидацию | Запустить валидацию | shield-check / stage5-proposal | Editor toolbar / field / exit dialog | tertiary | no | 6 | Stage 6; handler must be registered | READ | registered |
| action.editor.validation.toggle-details | Показать/скрыть детали валидации | Показать/скрыть детали валидации | clipboard-list / stage5-proposal | Editor toolbar / field / exit dialog | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.editor.preview | Открыть preview из редактора без потери ввода | Открыть preview из редактора без потери ввода | eye / stage5-proposal | Editor toolbar / field / exit dialog | tertiary | no | 6 | Stage 6; handler must be registered | READ | registered |
| action.editor.exit | Выйти из редактора с проверкой черновика | Выйти из редактора с проверкой черновика | log-out / stage5-proposal | Editor toolbar / field / exit dialog | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.trash.open | Открыть Trash | Открыть Trash | trash-2 / stage5-proposal | Trash screen (Stage 7) | secondary | yes | 7 | Stage 7; handler must be registered | NAV | registered |
| action.trash.restore | Восстановить объект | Восстановить объект | trash-2 / stage5-proposal | Trash screen (Stage 7) | secondary | yes | 7 | Stage 7; handler must be registered | EDIT | registered |
| action.trash.delete-permanently | Безвозвратно удалить один объект | Безвозвратно удалить один объект | trash-2 / stage5-proposal | Trash screen (Stage 7) | secondary | yes | 7 | Stage 7; handler must be registered | DESTRUCTIVE | registered |
| action.trash.empty | Очистить Trash | Очистить Trash | trash-2 / stage5-proposal | Trash screen (Stage 7) | secondary | yes | 7 | Stage 7; handler must be registered | DESTRUCTIVE | registered |
| action.selection.export | Экспортировать выбранные объекты | Экспортировать выбранные объекты | file-output / stage5-proposal | Selection toolbar / bulk menu | tertiary | no | 7 | Stage 7; handler must be registered | EXPORT | registered |
| action.object.export | Экспортировать один объект | Экспортировать один объект | file-output / stage5-proposal | Карточка / Details → overflow | tertiary | no | 7 | Stage 7; handler must be registered | EXPORT | registered |
| action.category.export | Экспортировать категорию/набор | Экспортировать категорию/набор | file-output / stage5-proposal | Category index / category overflow | tertiary | no | 7 | Stage 7; handler must be registered | EXPORT | registered |
| action.library.export | Экспортировать весь раздел или библиотеку | Экспортировать весь раздел или библиотеку | file-output / stage5-proposal | Context-specific menu | tertiary | no | 7 | Stage 7; handler must be registered | EXPORT | registered |
| action.import.inspect | Открыть архив и выполнить preflight/dry-run | Открыть архив и выполнить preflight/dry-run | folder-search / stage5-proposal | Import wizard (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | IMPORT | registered |
| action.import.choose-entries | Выбрать объекты/ветви для импорта | Выбрать объекты/ветви для импорта | list-checks / stage5-proposal | Import wizard (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | VIEW | registered |
| action.import.palette | Импортировать Palette | Импортировать Palette | file-up / stage5-proposal | Import wizard (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | IMPORT | registered |
| action.import.background | Импортировать Background | Импортировать Background | image-up / stage5-proposal | Import wizard (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | IMPORT | registered |
| action.import.bundle | Импортировать пакет с раздельными типами | Импортировать пакет с раздельными типами | package / stage5-proposal | Import wizard (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | IMPORT | registered |
| action.import.resolve-conflict | Применить выбранную стратегию конфликта | Применить выбранную стратегию конфликта | git-merge / stage5-proposal | Import wizard (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | CONFLICT | registered |
| action.import.commit | Подтвердить и выполнить commit импорта | Подтвердить и выполнить commit импорта | git-merge / stage5-proposal | Import wizard (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | IMPORT | registered |
| action.import.cancel | Отменить импорт на безопасной границе | Отменить импорт на безопасной границе | x-circle / stage5-proposal | Import wizard (Stage 7) | tertiary | no | 7 | Stage 7; active import only | LONG | registered |
| action.backup.create | Создать и проверить backup | Создать и проверить backup | plus / stage5-proposal | Backup/restore wizard (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | LONG | registered |
| action.backup.restore.inspect | Проверить backup и показать план восстановления | Проверить backup и показать план восстановления | archive-restore / stage5-proposal | Backup/restore wizard (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | READ | registered |
| action.backup.restore.commit | Подтвердить атомарное восстановление | Подтвердить атомарное восстановление | archive-restore / stage5-proposal | Backup/restore wizard (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | RESTORE | registered |
| action.migration.run | Выполнить миграцию данных | Выполнить миграцию данных | database / stage5-proposal | Maintenance screen (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | RESTORE | registered |
| action.operation.report.open | Открыть итог операции | Открыть итог операции | file-text / stage5-proposal | Operation report / history (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | READ | registered |
| action.operation.report.copy | Скопировать безопасный отчёт | Скопировать безопасный отчёт | copy / stage5-proposal | Operation report / history (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | READ | registered |
| action.activity-log.filter | Фильтровать журнал | Фильтровать журнал | activity / stage5-proposal | Activity Log (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | VIEW | registered |
| action.activity-log.event.open | Открыть запись журнала | Открыть запись журнала | activity / stage5-proposal | Activity Log (Stage 7) | tertiary | no | 7 | Stage 7; handler must be registered | READ | registered |
| action.activity-log.clear | Очистить выбранную часть журнала | Очистить выбранную часть журнала | activity / stage5-proposal | Activity Log (Stage 7) | secondary | yes | 7 | Stage 7; handler must be registered | DESTRUCTIVE | registered |
| action.settings.preference.set | Изменить отдельную настройку интерфейса | Изменить отдельную настройку интерфейса | settings / stage5-proposal | Settings | tertiary | no | 6 | Stage 6; handler must be registered | SETTINGS | registered |
| action.settings.reset | Сбросить настройки к значениям по умолчанию | Сбросить настройки к значениям по умолчанию | settings / stage5-proposal | Settings | secondary | yes | 6 | Stage 6; handler must be registered | DESTRUCTIVE | registered |
| action.settings.hotkey.configure | Назначить hotkey через возможности Obsidian | Назначить hotkey через возможности Obsidian | settings / stage5-proposal | Settings | tertiary | no | 6 | Stage 6; handler must be registered | SETTINGS | registered |
| action.diagnostics.copy-report | Скопировать безопасную диагностику | Скопировать безопасную диагностику | copy / stage5-proposal | Diagnostics / Help | tertiary | no | 6 | Stage 6; handler must be registered | READ | registered |
| action.command.availability.explain | Показать причину недоступности команды | Показать причину недоступности команды | circle-help / stage5-proposal | Disabled command helper / contextual hint | tertiary | no | 6 | Stage 6; handler must be registered | READ | registered |
| action.library.open.trash | Открыть Trash | Открыть Trash | trash-2 / stage5-proposal | Основная навигация / Меню | primary | yes | 7 | hidden; deprecated alias → action.trash.open | NAV | deprecated alias → action.trash.open |
| action.preview.previous | Перейти к предыдущему объекту в preview | Перейти к предыдущему объекту в preview | arrow-left / stage5-proposal | Preview toolbar / preview controls | tertiary | no | 6 | Stage 6; handler must be registered | READ | registered |
| action.preview.next | Перейти к следующему объекту в preview | Перейти к следующему объекту в preview | arrow-right / stage5-proposal | Preview toolbar / preview controls | tertiary | no | 6 | Stage 6; handler must be registered | READ | registered |
| action.preview.example.set | Переключить пример preview | Переключить пример preview | file-text / stage5-proposal | Preview toolbar / preview controls | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.preview.scale.set | Изменить масштаб preview | Изменить масштаб preview | zoom-in / stage5-proposal | Preview toolbar / preview controls | tertiary | no | 6 | Stage 6; handler must be registered | VIEW | registered |
| action.category.cover.set | Установить обложку категории | Установить обложку категории | image-plus / stage5-proposal | Category index / category overflow | secondary | no | 6 | Stage 6; handler must be registered | EDIT | registered |
| action.category.cover.remove | Убрать обложку категории | Убрать обложку категории | folder-input / stage5-proposal | Category index / category overflow | tertiary | no | 6 | Stage 6; handler must be registered | TOGGLE | registered |
| action.operation.undo | Отменить последнюю подтверждённо обратимую операцию библиотеки | Отменить последнюю подтверждённо обратимую операцию библиотеки | undo-2 / stage5-proposal | Operation report / history (Stage 7) | secondary | yes | 7 | Stage 7; handler must be registered | DESTRUCTIVE | registered |
| action.operation.redo | Повторить отменённую операцию библиотеки | Повторить отменённую операцию библиотеки | redo-2 / stage5-proposal | Operation report / history (Stage 7) | secondary | yes | 7 | Stage 7; handler must be registered | DESTRUCTIVE | registered |
| action.export.cancel | Отменить экспорт и удалить временный файл | Отменить экспорт и удалить временный файл | file-output / stage5-proposal | Export progress (Stage 7) | tertiary | no | 7 | Stage 7; active export only | LONG | registered |
| action.backup.cancel | Отменить создание backup на безопасной границе | Отменить создание backup на безопасной границе | x-circle / stage5-proposal | Backup/restore wizard (Stage 7) | tertiary | no | 7 | hidden; no cancellable backup operation exists | LONG | registered |
| action.activity-log.rotate | Выполнить ротацию журнала по политике хранения | Выполнить ротацию журнала по политике хранения | activity / stage5-proposal | Activity Log (Stage 7) | secondary | yes | 7 | Stage 7; handler must be registered | DESTRUCTIVE | registered |
| action.object.versions.open | Открыть доступные версии/снимки объекта, если реализованы | Открыть доступные версии/снимки объекта, если реализованы | history / stage5-proposal | Карточка / Details → overflow | tertiary | no | 7 | Stage 7; handler must be registered | READ | registered |
| action.object.version.restore | Восстановить выбранную версию объекта после сравнения | Восстановить выбранную версию объекта после сравнения | history / stage5-proposal | Карточка / Details → overflow | tertiary | no | 7 | Stage 7; handler must be registered | RESTORE | registered |

### Interaction, message and recovery policy (121 actions)

| Action ID | Message outcomes | Generated message keys | RU catalog | Confirmation | Undo / redo | Retry | Cancel |
|---|---|---|---|---|---|---|---|
| action.library.open.palette | failed | ui.message.library.open.palette.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.library.open.background | failed | ui.message.library.open.background.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.library.open.favorites | failed | ui.message.library.open.favorites.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.library.open.recents | failed | ui.message.library.open.recents.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.library.open.categories | failed | ui.message.library.open.categories.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.library.open.settings | failed | ui.message.library.open.settings.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.library.open.help | failed | ui.message.library.open.help.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.library.open.activity-log | failed | ui.message.library.open.activity-log.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.library.refresh | failed | ui.message.library.refresh.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.search.open | failed | ui.message.search.open.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.search.query | failed | ui.message.search.query.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.search.clear | failed | ui.message.search.clear.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.search.history.clear | confirm-title | ui.message.search.history.clear.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.sort.set | failed | ui.message.sort.set.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.filter.open | failed | ui.message.filter.open.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.filter.set | failed | ui.message.filter.set.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.filter.reset | failed | ui.message.filter.reset.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.view.set-grid | failed | ui.message.view.set-grid.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.view.set-list | failed | ui.message.view.set-list.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.view.set-density | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.view.toggle-metadata | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.enter | failed | ui.message.selection.enter.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.toggle-item | failed | ui.message.selection.toggle-item.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.select-all-results | failed | ui.message.selection.select-all-results.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.clear | failed | ui.message.selection.clear.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.invert | failed | ui.message.selection.invert.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.exit | failed | ui.message.selection.exit.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.open | failed | ui.message.object.open.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.open-details | failed | ui.message.object.open-details.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.preview | failed | ui.message.object.preview.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.palette.apply | success | ui.message.palette.apply.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.background.apply | success | ui.message.background.apply.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.palette.unapply | success | ui.message.palette.unapply.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.background.unapply | success | ui.message.background.unapply.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.favorite.add | success | ui.message.object.favorite.add.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.favorite.remove | success | ui.message.object.favorite.remove.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.create | success | ui.message.object.create.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.create-from | success | ui.message.object.create-from.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.edit | failed | ui.message.object.edit.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.duplicate | success | ui.message.object.duplicate.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.rename | success | ui.message.object.rename.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.update-metadata | success | ui.message.object.update-metadata.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.move-category | confirm-title | ui.message.object.move-category.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.trash | confirm-title | ui.message.object.trash.confirm-title | MISSING (0/1) | required; handler checks confirmed=true | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.copy-id | failed | ui.message.object.copy-id.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.inspect-json | failed | ui.message.object.inspect-json.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.move-category | confirm-title | ui.message.selection.move-category.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.favorite.add | confirm-title | ui.message.selection.favorite.add.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.favorite.remove | confirm-title | ui.message.selection.favorite.remove.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.tags.add | confirm-title | ui.message.selection.tags.add.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.tags.remove | confirm-title | ui.message.selection.tags.remove.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.duplicate | confirm-title | ui.message.selection.duplicate.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.trash | confirm-title | ui.message.selection.trash.confirm-title | MISSING (0/1) | required; handler checks confirmed=true | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.create.palette | success | ui.message.category.create.palette.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.create.background | success | ui.message.category.create.background.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.open | failed | ui.message.category.open.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.rename | success | ui.message.category.rename.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.update-metadata | success | ui.message.category.update-metadata.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.reorder | success | ui.message.category.reorder.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.sort | failed | ui.message.category.sort.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.move-items | confirm-title | ui.message.category.move-items.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.merge | confirm-title | ui.message.category.merge.confirm-title | MISSING (0/1) | required; handler checks confirmed=true | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.trash | confirm-title | ui.message.category.trash.confirm-title | MISSING (0/1) | required; handler checks confirmed=true | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.pin | success | ui.message.category.pin.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.hide | success | ui.message.category.hide.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.show | success | ui.message.category.show.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.editor.save | success | ui.message.editor.save.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.editor.save-copy | success | ui.message.editor.save-copy.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.editor.discard | confirm-title | ui.message.editor.discard.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.editor.undo | success | ui.message.editor.undo.success | MISSING (0/1) | not declared | editor-local undo control | not declared | not applicable / no per-action cancel rule |
| action.editor.redo | success | ui.message.editor.redo.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.editor.reset-field | success | ui.message.editor.reset-field.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.editor.reset | confirm-title | ui.message.editor.reset.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.editor.validate | failed | ui.message.editor.validate.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.editor.validation.toggle-details | failed | ui.message.editor.validation.toggle-details.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.editor.preview | failed | ui.message.editor.preview.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.editor.exit | success | ui.message.editor.exit.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.trash.open | failed | ui.message.trash.open.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.trash.restore | success | ui.message.trash.restore.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.trash.delete-permanently | confirm-title | ui.message.trash.delete-permanently.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.trash.empty | confirm-title | ui.message.trash.empty.confirm-title | MISSING (0/1) | required; handler checks confirmed=true | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.selection.export | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.export | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.export | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.library.export | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.import.inspect | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.import.choose-entries | failed | ui.message.import.choose-entries.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.import.palette | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.import.background | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.import.bundle | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.import.resolve-conflict | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.import.commit | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.import.cancel | — | — | N/A | not declared | not declared per action | not declared | supported only during active import |
| action.backup.create | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.backup.restore.inspect | failed | ui.message.backup.restore.inspect.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.backup.restore.commit | — | — | N/A | required; handler checks confirmed=true | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.migration.run | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.operation.report.open | failed | ui.message.operation.report.open.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.operation.report.copy | failed | ui.message.operation.report.copy.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.activity-log.filter | failed | ui.message.activity-log.filter.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.activity-log.event.open | failed | ui.message.activity-log.event.open.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.activity-log.clear | confirm-title | ui.message.activity-log.clear.confirm-title | MISSING (0/1) | required; handler checks confirmed=true | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.settings.preference.set | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.settings.reset | confirm-title | ui.message.settings.reset.confirm-title | MISSING (0/1) | required; handler checks confirmed=true | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.settings.hotkey.configure | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.diagnostics.copy-report | failed | ui.message.diagnostics.copy-report.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.command.availability.explain | failed | ui.message.command.availability.explain.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.library.open.trash | failed | ui.message.library.open.trash.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.preview.previous | failed | ui.message.preview.previous.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.preview.next | failed | ui.message.preview.next.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.preview.example.set | failed | ui.message.preview.example.set.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.preview.scale.set | failed | ui.message.preview.scale.set.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.cover.set | success | ui.message.category.cover.set.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.category.cover.remove | success | ui.message.category.cover.remove.success | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.operation.undo | confirm-title | ui.message.operation.undo.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | library operation undo control | not declared | not applicable / no per-action cancel rule |
| action.operation.redo | confirm-title | ui.message.operation.redo.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | library operation redo control | not declared | not applicable / no per-action cancel rule |
| action.export.cancel | — | — | N/A | not declared | not declared per action | not declared | supported only during active export |
| action.backup.cancel | — | — | N/A | not declared | not declared per action | not declared | not applicable; hidden, handler warns |
| action.activity-log.rotate | confirm-title | ui.message.activity-log.rotate.confirm-title | MISSING (0/1) | prompt key declared; handler gate not found | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.versions.open | failed | ui.message.object.versions.open.failed | MISSING (0/1) | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |
| action.object.version.restore | — | — | N/A | not declared | not declared per action | not declared | not applicable / no per-action cancel rule |


---

## Superseding Stage 5 profile/outcome parity checkpoint — 2026-12-09

The table above is a historical handler/visual-policy snapshot generated at code HEAD `f83e020`. Its Profile/Outcome columns must **not** be treated as current implementation evidence after the subsequent Stage 5 contract reconciliation. The detailed runtime handler evidence in this file remains useful as a dated snapshot but requires a full rebinding to the current source HEAD.

### Current source of truth

- Product repository: `MyFajr/2esds`.
- Exact product HEAD: [`5d900e67b475e5b6ae44607b677653cd153249ca`](https://github.com/MyFajr/2esds/commit/5d900e67b475e5b6ae44607b677653cd153249ca).
- Canonical Stage 5 source: `MyFajr/TZ/2ESDS/STAGE_5/06_ACTION_RECORDS.md` on `main`.
- Exact checked-in snapshot fixture: `tests/fixtures/actions/stage5-action-contracts.json`.

### Exhaustive profile/outcome parity results

The Stage 5 source has 121 unique Action IDs and 13 distinct feedback profiles. The final feature-branch reconciliation:
- corrected **56** stale values in `ACTION_RECORDS.feedbackProfile`;
- aligned all 121 visual metadata `feedbackProfile` values to the same Stage 5 source;
- aligned all 121 visual `messageOutcomes` arrays exactly to Stage 5;
- declared all **16** source message outcome keys in the `MessageOutcome` type;
- added fixture-backed regression checks for all 121 canonical profiles, all 121 visual profiles and all 121 outcome arrays.

Readback comparison after publication:
- Stage 5 fixture actions: 121;
- canonical ActionRecords: 121;
- visual metadata rows: 121;
- profile/outcome parity differences: **0**.

The tests are in `tests/unit/action-registry.test.ts` and `tests/unit/action-visual-metadata.test.ts`; the fixture is `tests/fixtures/actions/stage5-action-contracts.json`. All passed in exact-SHA CI [48282341021](https://github.com/MyFajr/2esds/actions/runs/48282341021), 96 files / 916 tests. Package [48282355815](https://github.com/MyFajr/2esds/actions/runs/48282355815) passed on the same SHA.

### What this does and does not close

**VERIFIED:** parity for the source-defined feedback profile and message-outcome fields over the full set of 121 Stage 5 action records.

**STILL PARTIAL:** the complete F07 per-action UX/runtime contract. Remaining rows must verify, for each Action ID, actual UI entrypoints/placements, capability and enabled reason by context/platform/stage, handler registration/dispatch semantics, typed input, persistence side effect, real result, translated message-key coverage, confirmation gates, undo/retry/cancel semantics and accessible host feedback. A registry row, metadata row or dispatcher test alone is insufficient proof of all those behaviors.

The product's canonical ID count and deprecated alias behavior remain 121 records with the trash alias resolving once to the canonical trash handler. Do not treat the alias as a duplicate active handler or expose it as a second command.

### Exact final installable package and gates

- CI: [48282341021](https://github.com/MyFajr/2esds/actions/runs/48282341021) — SUCCESS, 96/96 test files, 916/916 tests.
- Package: [48282355815](https://github.com/MyFajr/2esds/actions/runs/48282355815) — SUCCESS, same exact HEAD; manifest, exact inventory, reproducibility, SHA-256 and ZIP integrity all passed.
- Installable ZIP: [`dist/2ESDS-Android-install-0.1.3.zip`](https://github.com/MyFajr/2esds/raw/feature/android-gallery-ux/dist/2ESDS-Android-install-0.1.3.zip), Git blob `11874e33ba446e9e1f94c15e5278aefd4f0c0a4f`.

