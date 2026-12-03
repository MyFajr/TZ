# 5.3 — Пользовательские сценарии

**Статус:** COMPLETED — потоки и альтернативные ветки описаны  
**Общая оговорка:** сценарии — проектируемое целевое поведение. Stage 6/7 функции не реализованы в текущем code tree и остаются будущими.

## 1. Общая нотация потоков

Каждый сценарий описан как: вход → действия → UI feedback → состояние → отмена/ошибка → итог → команды/контракты → критерий. Ни один поток не должен обращаться из компонента UI непосредственно к loadData/saveData или к filesystem.

Типы действий:
- Read-only: поиск, просмотр, сортировка, preview.
- Reversible: favorite, move, draft edits, category pin.
- Destructive: trash/delete/replace.
- Long-running: import/export/backup/restore.
- Potentially unknown outcome: сбой после начала commit.

## Global invariants

- Preview uses a neutral sandbox note model only; it never reads or edits a real user note.
- Preview, Apply and Unapply must not modify user Markdown files or front matter.
- Apply/Unapply go only through the approved styling session/engine path and affect only the selected type.
- Preview is read-only and does not mutate current applied state; an explicit Apply action is required to change it.
- Non-critical visual polish and device-specific presentation differences are verified in the final QA pass; they must not block unrelated workstreams.

## 2. Открыть библиотеку и переключить тип

1. Пользователь открывает 2ESDS из Obsidian command или ribbon/view.
2. По умолчанию показывается выбранный ранее раздел, если он ещё доступен.
3. Навигация переключает Palette или Background; список, фильтры и плотность каждого раздела независимы.
4. Для каждой библиотеки UI показывает label типа.
5. Ошибка загрузки показывает retry и сохраняет старое представление как stale, если оно доступно.

Команды: action.library.open.palette, action.library.open.background, action.library.refresh.  
Критерий: смена вкладки не меняет другой тип и не переносит активные фильтры в чужую библиотеку.

## 3. Найти Palette по категории

1. В Palette library пользователь выбирает чип категории или открывает полный список.
2. Список ограничивается Category с typeScope=Palette.
3. Счётчик и список проверяются на совпадение текущего фильтра.
4. Карточка показывает Palette preview, название, category, favorite, updated date и active marker.
5. Возврат восстанавливает прежнюю категорию и scroll anchor.

Ветки: empty category; category hidden from quick bar; deleted/missing category; load failed.  
Команды: action.category.open, action.sort.set, action.filter.set, action.object.open-details.

## 4. Найти Background через поиск

1. Пользователь находится в Background library.
2. Search field раскрывается inline; тип scope заранее установлен в Background.
3. Debounced query обрабатывает local catalog/index, а не Obsidian vault.
4. Результаты ранжируются точным совпадением до частичного; имя, category, tags/keywords, описание имеют определённый порядок релевантности.
5. Активные фильтры и query сохраняются при переходе в details и обратно.

Ветки: пустая строка → исходный каталог; нет результатов → «Ничего не найдено» + clear; stale index → refresh/reconcile; search error → inline error.  
Команды: action.search.open/query/clear (в реестре отдельные Action IDs), action.object.open-details.

## 5. Сортировка и фильтры

1. Открыть Sort/Filter из overflow; сортировка и фильтры представлены разными панелями/сегментами.
2. Выбрать поле сортировки, если оно существует в модели.
3. Фильтры комбинируются; активные условия отображаются чипами.
4. Нажатие «Сбросить» очищает фильтры, но не меняет поисковый запрос без отдельной команды.
5. Возврат к каталогу сохраняет порядок и scroll anchor.

Ветки: поле lastUsed отсутствует → не предлагать «Недавно использовались» как точную сортировку; unknown date → пометка «дата неизвестна», детерминированное размещение.  
Команды: action.sort.set, action.filter.open/set/reset.

## 6. Открыть детали, preview и применить

1. Пользователь открывает карточку.
2. Details показывает тип, имя, category, preview, даты и availability actions.
3. Preview открывается на нейтральной тестовой заметке; note source пользователя не читается и не меняется.
4. В Preview доступны Next/Previous, Apply, Close, Details/Edit/Favorite/overflow по доступности.
5. Apply вызывает use case только для выбранного типа.
6. Success отображается только после подтверждения apply handler.

Ветки: object no longer exists → stale item message; validation error → конкретная диагностика; apply blocked by missing counterpart under current core contract → friendly blocked state until core contract decision; unknown failure → reconcile before retry.  
Команды: action.object.preview, action.preview.previous/next, action.palette.apply или action.background.apply.

## 7. Независимое применение Palette / Background

1. Пользователь выбирает только Palette либо только Background.
2. Use case изменяет соответствующий участок композиции; не создаёт synthetic object для второго типа.
3. UI показывает текущее состояние применения отдельно для двух типов.
4. Unapply удаляет только выбранную составляющую.
5. Ошибка не меняет вторую составляющую.

**Owner decision recorded (2026-12-03):** Palette and Background apply/unapply independently through optional composition branches; absence is represented as absence/null, never a synthetic empty object. Applying or removing one branch preserves the other. Keep schemas, repositories and commands separate. Implementation must conform to 07 §6 and the accepted G-01 decision; this design statement does not claim that runtime behavior is already implemented.

## 8. Избранное и недавние

- Favorite toggle запускает typed command and returns new state; повторный tap идемпотентен.
- Recent stores event kind opened or applied with timestamp; не выводит одну дату из другой.
- Если запись history отсутствует, UI показывает «Нет записей», а не подставляет дату изменения.
- Возврат в source library сохраняет её query/filter/sort.

Команды: action.object.favorite.add/remove, action.library.open.favorites/recents. Favorite persistence — Stage 7.

## 9. Создать / редактировать / сохранить Palette

1. Пользователь запускает Create Palette или Edit.
2. Редактор показывает группы и только 30 разрешённых ролей в утверждённом порядке.
3. Пользователь изменяет visual value; definition, Semantic ID и group не редактируются.
4. Preview обновляется с draft values.
5. Validate вызывает текущий Palette Validator; diagnostics привязаны к полю.
6. Save активен при корректном изменённом draft.
7. Saved/Success отображается только после положительного repository response.

Ветки: invalid field → inline issue; save fail → draft remains; conflict/stale revision → compare/reload/copy; exit dirty → Save / Discard / Stay, safe default Stay.  
Команды: action.object.create/edit, action.editor.validate/preview/save/save-copy/exit.

## 10. Создать / редактировать / сохранить Background

1. Открыть отдельный Background editor.
2. Показать baseColor, supported layer list, effect-specific fields allowed by schema/registry.
3. Preview shows exact composition and fallback.
4. Add/remove/reorder layers only if Background schema and validator support it.
5. Unknown provider/unsupported capability receives a warning/blocked state; it is never silently rendered as a supported effect.
6. Save passes Background Validator and repository response.

Ветки: invalid gradient stop, unsupported provider, layer budget exceeded, malformed payload; draft retained, diagnostics show layer path.  
Команды: action.editor.* plus typed background editor scope.

## 11. Selection mode и bulk move

1. Long press is one gesture entry on Android; checkbox/keyboard/menu path exists as alternative. Desktop uses checkboxes or selection modifiers.
2. Selection bar shows selected count.
3. Bulk actions available only for compatible selection type.
4. Move opens category destination list filtered to same typeScope.
5. Preview shows N objects, source/target categories and affected relationships.
6. Confirm commits via application use case; results are per-item and aggregate.
7. Virtualized select-all means all records matching a frozen query/scope/filter revision, not just DOM rows.

Ветки: query changed during selection → update scope/reconfirm; partial failure → one summary + per-object outcomes; outcome unknown → reconcile operation journal.  
Команды: action.selection.enter/toggle-item/select-all-results/clear/invert/exit, action.selection.move-category.

## 12. Удаление категории и выбор судьбы объектов

1. Open Category menu → Delete.
2. Confirmation shows exact category type, name, item count and possible consequences.
3. Explicit options: move to another category of same type; move to «Без категории» if supported; move items to Trash; cancel.
4. If category has no objects, confirm simpler delete.
5. On confirmation, one transactional application operation updates relations and category.
6. Result report says what happened; never claim restore unless snapshot/Trash proves it.

Ветки: unavailable target category, category concurrently modified, item moved/deleted during plan; revalidate before commit and ask again if affected set changed.  
Команды: action.category.trash, action.category.move-items.

## 13. Import, conflicts and report (Stage 7 future)

1. Select ZIP/package → preflight archive structure and manifest.
2. Show file tree and selectable Palette/Background items, nested archives within depth/global budgets.
3. Validate payload with correct validator and SHA/CRC checks before writes.
4. Dry-run summary: new / unchanged / conflict / unsupported / invalid / skipped.
5. Resolve conflicts per object: skip, import as copy, update, replace. Replace requires explicit extra confirmation and before/after comparison.
6. Commit with one atomic write per object, operation ID and journal.
7. Show one aggregate report with per-item outcomes; cancelled and failed entries are distinct.

Ветки: invalid manifest/central directory blocks whole package; individual corrupt entry can be skipped while safe independent entries continue; timeout after commit enters Outcome unknown and reconciliation.  
Commands: action.import.inspect/choose-entries/resolve-conflict/commit/cancel and typed per-payload commands.

## 14. Backup / restore (Stage 7 future)

- Backup: create staging archive → validate manifest/hash → finalize file → success receipt.
- Restore: inspect and validate → show full replacement plan → require explicit confirmation → build new generation → validate new generation → atomic switch → retain previous recovery point.
- Cancel before commit leaves active library untouched.
- Failure before switch leaves previous generation active.
- Failure/timeout around switch uses journal reconciliation; UI does not guess whether switched.

## 15. Ошибки, отмена, unknown outcome и восстановление

| State | UI behaviour | Retry/Undo |
|---|---|---|
| Validation error | field/layer diagnostics; draft remains | Validate again safe |
| Read failure | preserve last known content as stale; refresh available | Retry read safe |
| Write rejected before commit | show error; preserve draft | Retry after correction |
| Cancelled before commit | no data change; report cancelled | Start new operation |
| Partial result | aggregate + per-item statuses | retry only failed items after reconciliation |
| Outcome unknown | mark operation as unresolved; block dangerous retry and undo | reconcile by operation ID/journal/store |
| Conflict | show current vs proposed data and revision | explicit new decision |
| Undo unavailable | explain checkpoint/history unavailable or stale | provide safe manual/recovery route |

## 16. Матрица сценарий → экран → команда → контракт

| Scenario | Screens | Action families | Contract |
|---|---|---|---|
| Category search | S01/S04/S09 | search/category.open | LibraryQuery |
| Background text search | S02/S09 | search.query/object.open | LibraryQuery<Background> |
| Sort/filter | S10 | sort/filter | QueryState |
| Details/apply | S05/S06/S15 | object.preview / typed apply | ApplyRequest |
| Favorite/recent | S07/S08 | favorite / library.open.recents | FavoriteMutation / ActivityEvent |
| Edit/save | S13/S14 | editor.* | EditorDraft / SaveResult |
| Bulk move | S11/S12 | selection.* | BulkCommand / BulkResult |
| Category delete | S03/S17 | category.trash | CategoryDispositionPlan |
| Import | S18 | import.* | ImportPlan / OperationResult |
| Backup/restore | S20 | backup.* | BackupPlan / RestoreResult |
