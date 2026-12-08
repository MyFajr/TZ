# Cycle 04 — Action registry trace (F07 initial)

**Generated from HEAD sources.** Canonical IDs: 121. Visual metadata rows: 121. Handlers in register-actions: 120.

| ID | Label | iconKey | Handler registered |
|----|-------|---------|--------------------|
| `action.activity-log.clear` | Очистить выбранную часть журнала | activity | yes |
| `action.activity-log.event.open` | Открыть запись журнала | activity | yes |
| `action.activity-log.filter` | Фильтровать журнал | activity | yes |
| `action.activity-log.rotate` | Выполнить ротацию журнала по политике хранения | activity | yes |
| `action.background.apply` | Применить выбранный Background | image | yes |
| `action.background.unapply` | Снять применение Background | circle-x | yes |
| `action.backup.cancel` | Отменить создание backup на безопасной границе | x-circle | yes |
| `action.backup.create` | Создать и проверить backup | plus | yes |
| `action.backup.restore.commit` | Подтвердить атомарное восстановление | archive-restore | yes |
| `action.backup.restore.inspect` | Проверить backup и показать план восстановления | archive-restore | yes |
| `action.category.cover.remove` | Убрать обложку категории | folder-input | yes |
| `action.category.cover.set` | Установить обложку категории | image-plus | yes |
| `action.category.create.background` | Создать категорию Background | plus | yes |
| `action.category.create.palette` | Создать категорию Palette | plus | yes |
| `action.category.export` | Экспортировать категорию/набор | file-output | yes |
| `action.category.hide` | Скрыть категорию только из quick access | eye-off | yes |
| `action.category.merge` | Объединить категории после preview | git-merge | yes |
| `action.category.move-items` | Переместить элементы категории в другую категорию того же типа | folder-input | yes |
| `action.category.open` | Открыть категорию | folder-open | yes |
| `action.category.pin` | Переключить закрепление/открепление категории | pin | yes |
| `action.category.rename` | Переименовать категорию | pencil | yes |
| `action.category.reorder` | Изменить порядок категории | grip-vertical | yes |
| `action.category.show` | Показать скрытую категорию | eye | yes |
| `action.category.sort` | Изменить сортировку списка категорий | arrow-up-down | yes |
| `action.category.trash` | Удалить категорию с явным выбором судьбы элементов | trash-2 | yes |
| `action.category.update-metadata` | Изменить описание/значок/обложку при поддержке моделью | sliders-horizontal | yes |
| `action.command.availability.explain` | Показать причину недоступности команды | circle-help | yes |
| `action.diagnostics.copy-report` | Скопировать безопасную диагностику | copy | yes |
| `action.editor.discard` | Отбросить несохранённый черновик | undo-2 | yes |
| `action.editor.exit` | Выйти из редактора с проверкой черновика | log-out | yes |
| `action.editor.preview` | Открыть preview из редактора без потери ввода | eye | yes |
| `action.editor.redo` | Повторить отменённое изменение редактора | redo-2 | yes |
| `action.editor.reset` | Сбросить редактор к исходному значению | rotate-ccw | yes |
| `action.editor.reset-field` | Сбросить выбранное поле | rotate-ccw | yes |
| `action.editor.save` | Сохранить изменения текущего объекта | save | yes |
| `action.editor.save-copy` | Сохранить редактор как новый объект | copy | yes |
| `action.editor.undo` | Отменить последнее изменение редактора | undo-2 | yes |
| `action.editor.validate` | Запустить валидацию | shield-check | yes |
| `action.editor.validation.toggle-details` | Показать/скрыть детали валидации | clipboard-list | yes |
| `action.export.cancel` | Отменить экспорт и удалить временный файл | file-output | yes |
| `action.filter.open` | Открыть панель фильтров | list-filter | yes |
| `action.filter.reset` | Сбросить фильтры | list-filter | yes |
| `action.filter.set` | Применить фильтр | list-filter | yes |
| `action.import.background` | Импортировать Background | image-up | yes |
| `action.import.bundle` | Импортировать пакет с раздельными типами | package | yes |
| `action.import.cancel` | Отменить импорт на безопасной границе | x-circle | yes |
| `action.import.choose-entries` | Выбрать объекты/ветви для импорта | list-checks | yes |
| `action.import.commit` | Подтвердить и выполнить commit импорта | git-merge | yes |
| `action.import.inspect` | Открыть архив и выполнить preflight/dry-run | folder-search | yes |
| `action.import.palette` | Импортировать Palette | file-up | yes |
| `action.import.resolve-conflict` | Применить выбранную стратегию конфликта | git-merge | yes |
| `action.library.export` | Экспортировать весь раздел или библиотеку | file-output | yes |
| `action.library.open.activity-log` | Открыть журнал операций | activity | yes |
| `action.library.open.background` | Открыть библиотеку Background | image | yes |
| `action.library.open.categories` | Открыть управление категориями | folder | yes |
| `action.library.open.favorites` | Открыть избранное | heart | yes |
| `action.library.open.help` | Открыть справку/информацию о формате | circle-help | yes |
| `action.library.open.palette` | Открыть библиотеку Palette | palette | yes |
| `action.library.open.recents` | Открыть недавние | clock | yes |
| `action.library.open.settings` | Открыть настройки библиотеки | settings | yes |
| `action.library.open.trash` | Открыть Trash | trash-2 | NO |
| `action.library.refresh` | Явно перечитать библиотеку | refresh-cw | yes |
| `action.migration.run` | Выполнить миграцию данных | database | yes |
| `action.object.copy-id` | Скопировать ID объекта | copy | yes |
| `action.object.create` | Создать объект текущего явно выбранного типа | plus | yes |
| `action.object.create-from` | Создать объект на основе существующего | plus | yes |
| `action.object.duplicate` | Дублировать один объект с новым ID | copy | yes |
| `action.object.edit` | Открыть редактор объекта | paintbrush | yes |
| `action.object.export` | Экспортировать один объект | file-output | yes |
| `action.object.favorite.add` | Добавить объект в избранное | star | yes |
| `action.object.favorite.remove` | Убрать объект из избранного | star | yes |
| `action.object.inspect-json` | Показать JSON объекта в read-only режиме | braces | yes |
| `action.object.move-category` | Переместить объект в категорию того же типа | folder-input | yes |
| `action.object.open` | Открыть объект соответствующего типа | circle | yes |
| `action.object.open-details` | Открыть подробности объекта | circle | yes |
| `action.object.preview` | Открыть изолированный предпросмотр | eye | yes |
| `action.object.rename` | Переименовать объект | pencil | yes |
| `action.object.trash` | Переместить объект в Trash | trash-2 | yes |
| `action.object.update-metadata` | Изменить описание/теги объекта | sliders-horizontal | yes |
| `action.object.version.restore` | Восстановить выбранную версию объекта после сравнения | history | yes |
| `action.object.versions.open` | Открыть доступные версии/снимки объекта, если реализованы | history | yes |
| `action.operation.redo` | Повторить отменённую операцию библиотеки | redo-2 | yes |
| `action.operation.report.copy` | Скопировать безопасный отчёт | copy | yes |
| `action.operation.report.open` | Открыть итог операции | file-text | yes |
| `action.operation.undo` | Отменить последнюю подтверждённо обратимую операцию библиотеки | undo-2 | yes |
| `action.palette.apply` | Применить выбранную Palette | paintbrush | yes |
| `action.palette.unapply` | Снять применение Palette | circle-x | yes |
| `action.preview.example.set` | Переключить пример preview | file-text | yes |
| `action.preview.next` | Перейти к следующему объекту в preview | arrow-right | yes |
| `action.preview.previous` | Перейти к предыдущему объекту в preview | arrow-left | yes |
| `action.preview.scale.set` | Изменить масштаб preview | zoom-in | yes |
| `action.search.clear` | Очистить запрос | search | yes |
| `action.search.history.clear` | Очистить историю запросов | search | yes |
| `action.search.open` | Открыть ввод поиска | search | yes |
| `action.search.query` | Изменить поисковый запрос | search | yes |
| `action.selection.clear` | Снять всё выделение | list-checks | yes |
| `action.selection.duplicate` | Дублировать выбранные объекты с новыми ID | copy | yes |
| `action.selection.enter` | Войти в режим выделения | list-checks | yes |
| `action.selection.exit` | Выйти из режима выделения | x | yes |
| `action.selection.export` | Экспортировать выбранные объекты | file-output | yes |
| `action.selection.favorite.add` | Добавить выбранные объекты в избранное | star | yes |
| `action.selection.favorite.remove` | Убрать выбранные объекты из избранного | star | yes |
| `action.selection.invert` | Инвертировать выбор в точно определённой области | flip-horizontal | yes |
| `action.selection.move-category` | Переместить выбранные объекты | folder-input | yes |
| `action.selection.select-all-results` | Выбрать все элементы текущего результата | list-checks | yes |
| `action.selection.tags.add` | Массово назначить теги | tags | yes |
| `action.selection.tags.remove` | Массово снять теги | tags | yes |
| `action.selection.toggle-item` | Выбрать/снять один элемент | list-checks | yes |
| `action.selection.trash` | Переместить выбранные объекты в Trash | trash-2 | yes |
| `action.settings.hotkey.configure` | Назначить hotkey через возможности Obsidian | settings | yes |
| `action.settings.preference.set` | Изменить отдельную настройку интерфейса | settings | yes |
| `action.settings.reset` | Сбросить настройки к значениям по умолчанию | settings | yes |
| `action.sort.set` | Установить порядок сортировки | arrow-up-down | yes |
| `action.trash.delete-permanently` | Безвозвратно удалить один объект | trash-2 | yes |
| `action.trash.empty` | Очистить Trash | trash-2 | yes |
| `action.trash.open` | Открыть Trash | trash-2 | yes |
| `action.trash.restore` | Восстановить объект | trash-2 | yes |
| `action.view.set-density` | Изменить плотность отображения | sliders-horizontal | yes |
| `action.view.set-grid` | Переключить каталог в сетку | layout-grid | yes |
| `action.view.set-list` | Переключить каталог в список | list | yes |
| `action.view.toggle-metadata` | Показать/скрыть метаданные карточек | sliders-horizontal | yes |

## Gaps
- Canonical without register-actions handler: 1
  - `action.library.open.trash`
- Handlers not in canonical list: 0
**Update:** `action.library.open.trash` handler registered after initial scan (navigate to trash).
