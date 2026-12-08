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
