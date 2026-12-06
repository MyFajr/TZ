# Stage 6 Audit — UI Implementation (независимый полный аудит, Task 27)

**Дата аудита:** 6 декабря 2026
**Вердикт:** **PARTIAL (честно)** — реестр из ровно 121 canonical Action ID и 13 feedback profiles подтверждён; все 87 действий minStage≤6 имеют явные handler-ы; 22 действия minStage=7 не имеют handler-а (деградация через dispatcher → warning, без false-success); DOM scroll-виртуализация НЕ подтверждена; реальный Obsidian workspace — HOST-ONLY.

---

## 1. Executive result

Stage 6 реализует UI-слой поверх контрактов Stage 5. Аудит покрывает все подэтапы 6.1–6.7 и **каждый** canonical Action ID (полная таблица ниже — 121 строка, сгенерирована из source на exact HEAD). Ключевые результаты:

- Registry: ровно 121 уникальный ID, 13 feedback profiles — подтверждено тестами.
- Handlers: 98 явных `reg()`-регистраций в `register-actions.ts`; 1 deprecated alias (`action.library.open.trash` → `action.trash.open`, резолвится dispatcher'ом); **все 87 действий с minStage≤6 имеют явный handler** (тествоый инвариант «registers a handler for every minStage<=6 canonical action»); **22 действия minStage=7 не имеют handler-а** — dispatcher возвращает warning «No handler registered», false-success отсутствует.
- Persistent write guard: 47 ID в `PERSISTENT_WRITE_ACTION_IDS`; при `stageCeiling >= 7` mutation без persistence host возвращает warning, не success.
- Никакой handler не возвращает success без результата: dispatcher преобразует `void` в warning («Handler for X returned no outcome; success was not reported.»).
- DOM scroll-виртуализация: `lazy-window.ts` ограничивает DOM-срезы страниц, но это НЕ доказательство scroll-виртуализации — статус NOT VERIFIED/PARTIAL.
- Ветвление Stage 6 (параллельные ветки без авто-merge) проверено: функциональные эквиваленты присутствуют на текущем HEAD.

## 2. Scope and baseline

| Параметр | Значение |
|---|---|
| Branch / commit | `feature/stage-7-persistence` @ `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` |
| Matching CI | [run 47667183262 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47667183262) |
| Первичные документы | [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md), раздел 32 «Stage 6 — реализация UI», подэтапы 6.1–6.7 |
| Source | `src/features/actions/{canonical-registry,registry,dispatcher}.ts`, `src/features/navigation/register-actions.ts`, `src/features/{catalogs,editors,selection,shared-ui}/*`, `src/features/navigation/{navigation-controller,lazy-window}.ts` |
| Исторические ветки Stage 6 | `feature/stage-6-2-to-6-6` @ `2888ae6` (CI #418: 22 files / 141 tests), integration-линия @ `4855014` (CI #154: 145 tests) — параллельные линии, авто-merge не выполнялся |
| Дата проверки | 2026-12-06 |

## 3. Requirements inventory (подэтапы 6.1–6.7)

| ID | Подэтап |
|---|---|
| 6.1 | UI foundation: токены, scoped styles, базовые компоненты, адаптивный layout, без изменения глобальных стилей Obsidian |
| 6.2 | Навигация: plugin view, мобильная навигация, desktop rail/sidebar, открытие из команды/ribbon, ribbon не единственный путь |
| 6.3 | Каталоги: списки палитр/фонов, категории, сортировка, поиск/фильтры |
| 6.4 | Category/detail экраны, карточки, метаданные |
| 6.5 | Редакторы и интеграция (undo/redo, валидация, unsaved changes) |
| 6.6 | Каждое canonical действие: registry entry → handler → use case/repository → реальный эффект → typed outcome → test; отсутствие success-returning no-op |
| 6.7 | Граница Stage 6 → 7: UI обновляется только после подтверждённого durable outcome |

## 4. Traceability matrix

| Требование | Статус | Доказательство |
|---|---|---|
| 6.1 UI foundation | **PASS** | `src/features/shared-ui/{tokens,components,stylesheet}.ts`; тесты: «scopes every component rule beneath the ESDS UI root», «UI stylesheet stays under the plugin-owned root and avoids global selectors», «defines a 48px minimum control target» |
| 6.2 Навигация | **PASS** | `src/features/navigation/navigation-controller.ts` + регистрация view в app; тест `tests/unit/navigation-controller.test.ts`; открытие из команды — через dispatcher-действия |
| 6.3 Каталоги | **PASS** | `src/features/catalogs/*` (в т.ч. `memory-catalog-repository.ts`), `tests/unit/catalog-repository.test.ts`, `library-catalog-bridge.test.ts` |
| 6.4 Category/detail | **PASS** | `navigation-controller.ts` (состояние category/detail), тесты контроллера |
| 6.5 Редакторы | **PASS** | `src/features/editors/editor-session.ts`; `tests/unit/editor-session.test.ts` (undo/redo, reset, unsaved changes) |
| 6.6 Каждое canonical действие | **PARTIAL** | Полная матрица 121 ID — §4.1. 98 явных handler-ов + 1 alias; 22 minStage=7 действия без handler-а (dispatcher warning). False-success отсутствует. Точно указанный остаток: wiring 22 действий Stage 7-слоя |
| 6.6.a Success-returning no-op | **PASS (отсутствуют)** | `dispatcher.ts`: `result ?? warning «returned no outcome»`; тест `tests/unit/action-dispatcher.test.ts` — «does not report success when a handler returns no outcome»; scaffold-регистрации (если бы сработали) возвращают `warn`, не `ok` (`register-actions.ts:1676–1680`) |
| 6.6.b Snapshot/pagination/virtualization | **PARTIAL** | `selection-model.ts` — snapshot-семантика (тесты selection); `lazy-window.ts` ограничивает DOM-срезы, но scroll-виртуализация не доказана — NOT VERIFIED |
| 6.6.c Bulk/failure isolation | **PASS** | `action.category.move-items` — поэлементная изоляция (okCount/failCount, `register-actions.ts:963–991`); selection bulk — тесты selection-model |
| 6.7 Граница 6→7 | **PASS** | `register-actions.ts`: `PERSISTENT_WRITE_ACTION_IDS` (47 ID) + guard «requires Stage 7»/persistence host; `tests/unit/stage6-handler-coverage.test.ts` — «keeps Stage 7 actions without handlers under stageCeiling 6»; UI обновляется через `session?.afterMutation()` после подтверждённого исхода |

### 4.1. Полная матрица всех 121 canonical Action ID

Источник: `src/features/actions/canonical-registry.ts` (121 ID, records) + `src/features/navigation/register-actions.ts` (регистрации) на SHA `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd`. Колонки: профиль обратной связи, минимальный Stage, место регистрации, задействованные подсистемы handler-а (по телу reg-блока), исход (success/warning/danger; «void→dispatcher warning» = handler без результата), наличие в `PERSISTENT_WRITE_ACTION_IDS` (persistent guard), прямые тесты с этим ID.

| # | Action ID | Profile | minStage | Регистрация (register-actions.ts) | Слой/подсистема handler-а | Outcome | Persistence guard | Тесты |
|---|-----------|---------|----------|-----------------------------------|---------------------------|---------|-------------------|-------|
| 1 | `action.activity-log.clear` | READ | 7 | reg() строки 1665–1669 | ActivityLog | success+warning | — | — |
| 2 | `action.activity-log.event.open` | NAV | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 3 | `action.activity-log.filter` | VIEW | 7 | reg() строки 1660–1664 | ActivityLog | success+warning | — | — |
| 4 | `action.activity-log.rotate` | READ | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 5 | `action.background.apply` | READ | 6 | reg() строки 674–680 | EditorSession | warning | — | — |
| 6 | `action.background.unapply` | READ | 6 | reg() строки 681–691 | NavigationController, SelectionModel | success+warning | — | — |
| 7 | `action.backup.cancel` | LONG | 7 | reg() строки 1215–1221 | backup-restore | warning | — | integration/stage7-backup.test.ts |
| 8 | `action.backup.create` | EDIT | 7 | reg() строки 1098–1113 | ActivityLog, LibrarySession, OperationJournal, backup-restore | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | integration/stage7-backup.test.ts |
| 9 | `action.backup.restore.commit` | RESTORE | 7 | reg() строки 1150–1214 | ActivityLog, OperationJournal, backup-restore | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | integration/stage7-package-actions.test.ts; integration/stage7-backup.test.ts |
| 10 | `action.backup.restore.inspect` | RESTORE | 7 | reg() строки 1114–1149 | LibraryRepository, backup-restore | success+warning | — | integration/stage7-backup.test.ts |
| 11 | `action.category.cover.remove` | READ | 6 | reg() строки 1080–1089 | LibraryRepository, LibrarySession, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 12 | `action.category.cover.set` | READ | 6 | reg() строки 1068–1079 | LibraryRepository, LibrarySession, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 13 | `action.category.create.background` | EDIT | 6 | reg() строки 894–905 | LibraryRepository, LibrarySession | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 14 | `action.category.create.palette` | EDIT | 6 | reg() строки 876–893 | ActivityLog, LibraryRepository, LibrarySession | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | unit/stage7-handler-wiring.test.ts |
| 15 | `action.category.export` | EXPORT | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 16 | `action.category.hide` | TOGGLE | 6 | reg() строки 1048–1057 | LibraryRepository, LibrarySession, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 17 | `action.category.merge` | DESTRUCTIVE | 6 | reg() строки 991–1016 | LibraryRepository, LibrarySession, NavigationController | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 18 | `action.category.move-items` | BULK | 6 | reg() строки 964–990 | LibraryRepository, LibrarySession, NavigationController, SelectionModel | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 19 | `action.category.open` | NAV | 6 | reg() строки 906–909 | NavigationController | success | — | — |
| 20 | `action.category.pin` | TOGGLE | 6 | reg() строки 1038–1047 | LibraryRepository, LibrarySession, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 21 | `action.category.rename` | EDIT | 6 | reg() строки 910–926 | LibraryRepository, LibrarySession, NavigationController | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 22 | `action.category.reorder` | TOGGLE | 6 | reg() строки 939–949 | LibraryRepository, LibrarySession, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 23 | `action.category.show` | TOGGLE | 6 | reg() строки 1058–1067 | LibraryRepository, LibrarySession, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 24 | `action.category.sort` | VIEW | 6 | reg() строки 950–963 | LibraryRepository, LibrarySession, NavigationController | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 25 | `action.category.trash` | DESTRUCTIVE | 6 | reg() строки 1017–1037 | LibraryRepository, LibrarySession, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 26 | `action.category.update-metadata` | READ | 6 | reg() строки 927–938 | LibraryRepository, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | unit/stage7-handler-wiring.test.ts |
| 27 | `action.command.availability.explain` | READ | 6 | reg() строки 1092–1113 | ActivityLog, LibrarySession, OperationJournal, backup-restore | success+warning | — | — |
| 28 | `action.diagnostics.copy-report` | READ | 6 | reg() строки 1095–1113 | ActivityLog, LibrarySession, OperationJournal, backup-restore | success+warning | — | — |
| 29 | `action.editor.discard` | EDIT | 6 | reg() строки 538–541 | EditorSession | success | — | — |
| 30 | `action.editor.exit` | EDIT | 6 | reg() строки 529–537 | EditorSession, NavigationController | success+warning | — | — |
| 31 | `action.editor.preview` | EDIT | 6 | reg() строки 551–555 | EditorSession | success+warning | — | — |
| 32 | `action.editor.redo` | EDIT | 6 | reg() строки 658–672 | EditorSession | warning | — | — |
| 33 | `action.editor.reset` | EDIT | 6 | reg() строки 646–651 | EditorSession | success+warning | — | — |
| 34 | `action.editor.reset-field` | EDIT | 6 | reg() строки 652–672 | EditorSession | warning | — | — |
| 35 | `action.editor.save` | EDIT | 6 | reg() строки 556–621 | ActivityLog, EditorSession, LibraryRepository, LibrarySession, NavigationController, OperationJournal | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | integration/stage7-editor-save.test.ts |
| 36 | `action.editor.save-copy` | EDIT | 6 | reg() строки 622–645 | EditorSession, LibraryRepository, LibrarySession, NavigationController | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 37 | `action.editor.undo` | EDIT | 6 | reg() строки 655–672 | EditorSession | warning | — | — |
| 38 | `action.editor.validate` | EDIT | 6 | reg() строки 542–550 | EditorSession | warning | — | — |
| 39 | `action.editor.validation.toggle-details` | EDIT | 6 | reg() строки 661–672 | EditorSession | warning | — | — |
| 40 | `action.export.cancel` | EXPORT | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 41 | `action.filter.open` | NAV | 6 | reg() строки 219–226 | NavigationController | success+warning | — | — |
| 42 | `action.filter.reset` | VIEW | 6 | reg() строки 221–226 | NavigationController | success+warning | — | — |
| 43 | `action.filter.set` | VIEW | 6 | reg() строки 220–226 | NavigationController | success+warning | — | — |
| 44 | `action.import.background` | IMPORT | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 45 | `action.import.bundle` | IMPORT | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 46 | `action.import.cancel` | IMPORT | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 47 | `action.import.choose-entries` | IMPORT | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 48 | `action.import.commit` | IMPORT | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 49 | `action.import.inspect` | IMPORT | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 50 | `action.import.palette` | IMPORT | 7 | reg() строки 1337–1596 | ActivityLog, LibrarySession, OperationJournal, SelectionModel, backup-restore, package-import, zip-container | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | unit/stage6-handler-coverage.test.ts; unit/action-registry.test.ts; unit/stage7-handler-wiring.test.ts; integration/stage7-package-actions.test.ts; integration/stage6-pipeline.test.ts |
| 51 | `action.import.resolve-conflict` | IMPORT | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 52 | `action.library.export` | EXPORT | 7 | reg() строки 1597–1659 | ActivityLog, LibraryRepository, NavigationController, SelectionModel, package-format, zip-container | success+warning | — | unit/stage7-handler-wiring.test.ts; integration/stage7-package-actions.test.ts |
| 53 | `action.library.open.activity-log` | NAV | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 54 | `action.library.open.background` | NAV | 6 | reg() строки 170–173 | LibraryRepository, NavigationController | success | — | unit/action-visual-metadata.test.ts |
| 55 | `action.library.open.categories` | NAV | 6 | reg() строки 182–185 | LibraryRepository, NavigationController | success | — | — |
| 56 | `action.library.open.favorites` | TOGGLE | 6 | reg() строки 174–177 | LibraryRepository, NavigationController | success | — | — |
| 57 | `action.library.open.help` | NAV | 6 | reg() строки 190–193 | LibraryRepository, NavigationController | success | — | — |
| 58 | `action.library.open.palette` | NAV | 6 | reg() строки 166–169 | LibraryRepository, NavigationController | success | — | unit/action-visual-metadata.test.ts; unit/action-registry.test.ts; integration/stage6-pipeline.test.ts |
| 59 | `action.library.open.recents` | NAV | 6 | reg() строки 178–181 | LibraryRepository, NavigationController | success | — | — |
| 60 | `action.library.open.settings` | SETTINGS | 6 | reg() строки 186–189 | LibraryRepository, NavigationController | success | — | — |
| 61 | `action.library.open.trash` | DESTRUCTIVE | 7 | deprecated alias → action.trash.open | dispatcher alias resolve | per target handler | — | unit/action-registry.test.ts |
| 62 | `action.library.refresh` | READ | 6 | reg() строки 194–200 | LibraryRepository, NavigationController | success | — | — |
| 63 | `action.migration.run` | LONG | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 64 | `action.object.copy-id` | READ | 6 | reg() строки 388–398 | NavigationController | success+warning | — | — |
| 65 | `action.object.create` | EDIT | 6 | reg() строки 241–271 | EditorSession, LibraryRepository, LibrarySession, NavigationController, OperationJournal | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | unit/stage7-handler-wiring.test.ts; integration/stage7-editor-save.test.ts; integration/stage6-pipeline.test.ts |
| 66 | `action.object.create-from` | EDIT | 6 | reg() строки 272–286 | EditorSession, LibraryRepository, LibrarySession, NavigationController | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 67 | `action.object.duplicate` | READ | 6 | reg() строки 375–387 | LibraryRepository, LibrarySession, NavigationController | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 68 | `action.object.edit` | EDIT | 6 | reg() строки 287–326 | EditorSession, LibraryRepository, NavigationController | success+warning | — | integration/stage7-editor-save.test.ts |
| 69 | `action.object.export` | EXPORT | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 70 | `action.object.favorite.add` | TOGGLE | 6 | reg() строки 438–463 | LibraryRepository, LibrarySession, NavigationController | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 71 | `action.object.favorite.remove` | TOGGLE | 6 | reg() строки 464–490 | LibraryRepository, LibrarySession, NavigationController | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 72 | `action.object.inspect-json` | READ | 6 | reg() строки 491–508 | ActivityLog, LibraryRepository, NavigationController | success+warning | — | — |
| 73 | `action.object.move-category` | READ | 6 | reg() строки 399–419 | ActivityLog, LibraryRepository, LibrarySession, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 74 | `action.object.open` | NAV | 6 | reg() строки 327–344 | NavigationController | success | — | — |
| 75 | `action.object.open-details` | NAV | 6 | reg() строки 345–348 | NavigationController | success | — | — |
| 76 | `action.object.preview` | VIEW | 6 | reg() строки 349–352 | NavigationController | success | — | — |
| 77 | `action.object.rename` | EDIT | 6 | reg() строки 353–374 | LibraryRepository, LibrarySession, NavigationController | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 78 | `action.object.trash` | DESTRUCTIVE | 6 | reg() строки 509–526 | LibraryRepository, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | unit/action-visual-metadata.test.ts |
| 79 | `action.object.update-metadata` | READ | 6 | reg() строки 420–437 | EditorSession, LibraryRepository, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | unit/stage7-handler-wiring.test.ts |
| 80 | `action.object.version.restore` | RESTORE | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 81 | `action.object.versions.open` | NAV | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 82 | `action.operation.redo` | READ | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 83 | `action.operation.report.copy` | READ | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 84 | `action.operation.report.open` | NAV | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 85 | `action.operation.undo` | READ | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 86 | `action.palette.apply` | READ | 6 | reg() строки 666–672 | EditorSession | warning | — | integration/stage6-pipeline.test.ts |
| 87 | `action.palette.unapply` | READ | 6 | reg() строки 673–680 | EditorSession | warning | — | — |
| 88 | `action.preview.example.set` | VIEW | 6 | reg() строки 682–691 | NavigationController, SelectionModel | success+warning | — | — |
| 89 | `action.preview.next` | VIEW | 6 | reg() строки 683–691 | NavigationController, SelectionModel | success+warning | — | — |
| 90 | `action.preview.previous` | VIEW | 6 | reg() строки 684–691 | NavigationController, SelectionModel | success+warning | — | — |
| 91 | `action.preview.scale.set` | VIEW | 6 | reg() строки 685–691 | NavigationController, SelectionModel | success+warning | — | — |
| 92 | `action.search.clear` | READ | 6 | reg() строки 207–210 | NavigationController | success | — | unit/action-dispatcher.test.ts |
| 93 | `action.search.history.clear` | READ | 6 | reg() строки 211–218 | NavigationController | success+warning | — | — |
| 94 | `action.search.open` | NAV | 6 | reg() строки 197–200 | NavigationController | success | — | — |
| 95 | `action.search.query` | READ | 6 | reg() строки 201–206 | NavigationController | success+warning | — | — |
| 96 | `action.selection.clear` | BULK | 6 | reg() строки 697–700 | SelectionModel | success | — | — |
| 97 | `action.selection.duplicate` | BULK | 6 | reg() строки 842–853 | LibraryRepository, LibrarySession, SelectionModel | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 98 | `action.selection.enter` | BULK | 6 | reg() строки 688–691 | NavigationController, SelectionModel | success | — | — |
| 99 | `action.selection.exit` | BULK | 6 | reg() строки 692–696 | NavigationController, SelectionModel | success | — | — |
| 100 | `action.selection.export` | BULK | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | — | — |
| 101 | `action.selection.favorite.add` | BULK | 6 | reg() строки 766–779 | LibraryRepository, LibrarySession, SelectionModel | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | unit/selection-model.test.ts; integration/stage6-pipeline.test.ts |
| 102 | `action.selection.favorite.remove` | BULK | 6 | reg() строки 780–794 | LibraryRepository, LibrarySession, SelectionModel | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 103 | `action.selection.invert` | BULK | 6 | reg() строки 727–756 | NavigationController, SelectionModel | success+warning | — | integration/stage6-pipeline.test.ts |
| 104 | `action.selection.move-category` | BULK | 6 | reg() строки 757–764 | NavigationController, SelectionModel | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | integration/stage6-pipeline.test.ts |
| 105 | `action.selection.select-all-results` | BULK | 6 | reg() строки 701–726 | NavigationController, SelectionModel | success+warning | — | integration/stage6-pipeline.test.ts |
| 106 | `action.selection.tags.add` | BULK | 6 | reg() строки 795–817 | LibraryRepository, LibrarySession, SelectionModel | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 107 | `action.selection.tags.remove` | BULK | 6 | reg() строки 818–841 | LibraryRepository, LibrarySession, SelectionModel | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 108 | `action.selection.toggle-item` | BULK | 6 | reg() строки 765–779 | LibraryRepository, LibrarySession, SelectionModel | success+warning | — | — |
| 109 | `action.selection.trash` | DESTRUCTIVE | 6 | reg() строки 854–873 | LibraryRepository, LibrarySession, SelectionModel | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | unit/selection-model.test.ts |
| 110 | `action.settings.hotkey.configure` | SETTINGS | 6 | reg() строки 1268–1279 | LibraryRepository, NavigationController | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 111 | `action.settings.preference.set` | SETTINGS | 6 | reg() строки 1223–1252 | LibraryRepository | warning | да (PERSISTENT_WRITE_ACTION_IDS) | unit/stage7-handler-wiring.test.ts |
| 112 | `action.settings.reset` | SETTINGS | 6 | reg() строки 1253–1267 | ActivityLog, LibraryRepository, LibrarySession, OperationJournal | success+warning | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 113 | `action.sort.set` | VIEW | 6 | reg() строки 214–218 | NavigationController | success | — | — |
| 114 | `action.trash.delete-permanently` | DESTRUCTIVE | 7 | reg() строки 1309–1336 | ActivityLog, LibraryRepository, LibrarySession, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | unit/stage7-handler-wiring.test.ts |
| 115 | `action.trash.empty` | DESTRUCTIVE | 7 | НЕТ handler-а (dispatcher → warning «No handler registered») | none | warning (dispatcher) | да (PERSISTENT_WRITE_ACTION_IDS) | — |
| 116 | `action.trash.open` | DESTRUCTIVE | 7 | reg() строки 1273–1279 | LibraryRepository, NavigationController | success+warning | — | unit/action-registry.test.ts |
| 117 | `action.trash.restore` | DESTRUCTIVE | 7 | reg() строки 1281–1308 | ActivityLog, LibraryRepository, LibrarySession, NavigationController | warning | да (PERSISTENT_WRITE_ACTION_IDS) | unit/stage7-handler-wiring.test.ts |
| 118 | `action.view.set-density` | VIEW | 6 | reg() строки 222–226 | NavigationController | success | — | — |
| 119 | `action.view.set-grid` | VIEW | 6 | reg() строки 227–230 | NavigationController | success | — | — |
| 120 | `action.view.set-list` | VIEW | 6 | reg() строки 231–234 | NavigationController | success | — | — |
| 121 | `action.view.toggle-metadata` | TOGGLE | 6 | reg() строки 235–238 | NavigationController | success | — | — |


### 4.2. Сводка по матрице

| Категория | Кол-во | Комментарий |
|---|---|---|
| Всего canonical ID | 121 | инвариант теста «contains exactly 121 unique stable IDs» |
| minStage ≤ 6 / minStage = 7 | 87 / 34 | guard stageCeiling скрывает Stage 7 до готовности |
| Явные `reg()` handler-ы | 98 | все minStage≤6 покрыты; нулевые дубли (dispatcher throws on duplicate) |
| Deprecated alias | 1 | `action.library.open.trash` → `action.trash.open` (G-09) |
| minStage=7 без handler-а | 22 | dispatcher → warning «No handler registered» — без false-success; операции этих действий реализованы на persistence-слое Stage 7 и покрыты integration-тестами напрямую (см. Stage 7) |
| ID с прямыми тест-референсами | 27 | остальные покрыты инвариантами реестра/покрытия |
| `PERSISTENT_WRITE_ACTION_IDS` | 47 строк / 46 canonical IDs | одна orphan-строка `action.category.unpin` не входит в canonical registry |
| Success-returning no-op | 0 | dispatcher + тесты |

## 5. Architecture review

- Одиночный dispatcher (G-09): alias resolve → record → capability → один handler; `dispatcher.ts` запрещает дублирование регистрации и неканонические ID.
- UI/use cases зависят от typed repository ports, а не от storage (раздел 32 спецификации); composition root выбирает adapter/capability profile явно.
- Handler-ы вызывают подсистемы строго по слоям: `LibraryRepository`, `LibrarySession`, `NavigationController`, `SelectionModel`, `EditorSession`, `ActivityLog`, `OperationJournal`, backup/import-функции — обратных вызовов в UI нет.
- Fallback-scaffold (missingStage6, `register-actions.ts:1672–1680`) — защитная сеть; в текущем состоянии не регистрирует ничего (все minStage≤6 уже покрыты явно), что подтверждает полноту явных регистраций.

## 6. Functional review

Реальные пути (source-level) подтверждены для CRUD, bulk-операций и интегрированных import/export/backup сценариев. Однако наличие 98 регистраций не доказывает функциональность каждой команды: source review выявил пять зарегистрированных Stage 6 handlers, которые явно возвращают warning «not implemented»/«not assembled»: `action.filter.open`, `action.filter.set`, `action.editor.validation.toggle-details`, `action.preview.scale.set`, `action.diagnostics.copy-report`. Поскольку handler зарегистрирован, availability может считать такие команды доступными, хотя функция не выполняется (AUD-007). 22 Stage 7 ID без handlers перечислены в AUD-006.

## 7. Error and recovery review

- Аргументы/валидация: handlers проверяют `ctx.stageCeiling`, `ctx.input?.confirmed` (destructive — `action.category.merge` требует явного подтверждения), наличие selection/library.
- Ошибки → `warn(...)` typed feedback; отказ «ничего не изменилось» не маскируется под успех.
- Отмена: «does not mutate the library when the file picker is cancelled» (Stage 7 integration).
- Частичный успех: bulk возвращает точные счётчики.
- Undo/Redo: `action.operation.undo/redo` не зарегистрированы. `OperationJournal` на Stage 7 — журнал намерений/восстановления прерванных операций, а не пользовательский стек Undo/Redo. В `LibraryRepository` нет методов undo/redo; `ActivityEvent` содержит hashes/undoRef, но не сохраняет снимок прежнего состояния. Поэтому underlying Undo/Redo capability не доказана и фактически отсутствует (AUD-009). Аналогично, version restore не подтверждён наличием истории снимков.

## 8. Security/data integrity review

- UI не обращается к `Plugin.loadData/saveData`, Vault, `data.json`, settings (см. Stage 1/7 boundary-проверки).
- Persistent mutation guard: в set 47 строк, но `action.category.unpin` отсутствует в canonical registry; следовательно, только 46 записей соответствуют canonical IDs. Остальные guard-пути требуют отдельной проверки на фактическое покрытие.
- Destructive-действия требуют явного подтверждения (`ctx.input.confirmed`).

## 9. Testing evidence

| Проверка | Команда | Результат |
|---|---|---|
| Реестр + покрытие | `npx vitest run tests/unit/action-registry.test.ts tests/unit/action-dispatcher.test.ts tests/unit/stage6-handler-coverage.test.ts tests/unit/action-visual-metadata.test.ts --reporter=dot` (в составе 8 files / 46 tests с semantic-classes) | EXIT 0 (лог `/tmp/stage2-6-actions.log`) |
| Широкий прогон Stage 4/5/6 | `npx vitest run tests/render-plan.test.ts tests/engines-and-session.test.ts tests/contrast-structural.test.ts tests/palette-validate.test.ts tests/background-validate.test.ts tests/styling-controller.test.ts tests/shared-ui-components.test.ts tests/shared-ui-contracts.test.ts tests/shared-ui-tokens.test.ts tests/unit/lazy-window.test.ts tests/integration/stage6-pipeline.test.ts --reporter=dot` | EXIT 0; 11 files / 83 tests (лог `/tmp/stage4-5-6-tests.log`) |
| Полный gate + CI | `npm run check` EXIT 0 (42 files / 293 tests); CI [47667183262](https://github.com/MyFajr/2esds/actions/runs/47667183262) SUCCESS | SHA `4a1ce1b…` |

Ключевые тесты и assertions:
- `tests/unit/action-registry.test.ts` — «contains exactly 121 unique stable IDs»; «exposes exactly 13 feedback profiles»; «resolves G-09 trash alias to canonical action.trash.open»; «hides Stage 7 actions when stageCeiling is 6»; «dispatcher rejects unknown ids and duplicate handler registration».
- `tests/unit/stage6-handler-coverage.test.ts` — «registers a handler for every minStage<=6 canonical action»; «keeps Stage 7 actions without handlers under stageCeiling 6».
- `tests/unit/action-dispatcher.test.ts` — «does not report success when a handler returns no outcome»; «runs a registered canonical handler».

Исторический CI Stage 6-линий (контекст ветвления, не доказательство текущего состояния): CI #418 на `2888ae6` (22 files / 141 tests), CI #154 на `4855014` (145 tests).

## 10. Runtime / platform / performance

| Область | Статус | Обоснование |
|---|---|---|
| CI/mock | **PASS** | см. §9 |
| Реальный Obsidian workspace/leaf flows | **HOST-ONLY / NOT VERIFIED** | Регистрация view, ribbon, мобильная навигация не проверялись в host |
| DOM scroll-виртуализация | **NOT VERIFIED (PARTIAL)** | `lazy-window.ts` — оконное ограничение DOM-срезов; это не доказательство scroll-виртуализации; пагинация тоже не является доказательством |
| Accessibility в живой среде | **PARTIAL** | Контракты и юнит-проверки есть; живое поведение — HOST-ONLY |
| Performance UI | **NOT MEASURED** | Измерений нет |

## 11. Findings

- **AUD-006 (P3, OPEN):** 22 Stage 7 canonical Action ID не имеют handler-а (полный список — выше в матрице). Dispatcher безопасно возвращает warning, false-success нет. Это не следует описывать как исключительно wiring: часть общих use cases реализована, но Undo/Redo, version restore и activity-log rotation не подтверждены как реализованные underlying capabilities; см. AUD-008/009. Отдельная задача, не Stage 8.
- **AUD-007 (P2, OPEN):** пять Stage 6 команд имеют зарегистрированные placeholder handlers: `action.filter.open` (register-actions.ts:219), `action.filter.set` (:220), `action.editor.validation.toggle-details` (:662), `action.preview.scale.set` (:685), `action.diagnostics.copy-report` (:1096). Они возвращают «not implemented»/«not assembled» warning вместо выполнения. Из-за регистрации команды могут выглядеть доступными. Спецификация требует, чтобы не реализованные команды оставались unavailable/hidden.
- **AUD-008 (P2, OPEN):** UI-команды Activity Log используют не тот слой данных. `action.activity-log.filter` только возвращает `activityLog.list().length`; `action.activity-log.clear` очищает отдельный in-memory `ActivityLog`, созданный заново при старте плагина. Durable `ActivityEvent` хранится в `LibraryRepository.listActivity()`/snapshot; тест snapshot — `tests/unit/persistence/library-repository.test.ts`. `activity-log.test.ts` проверяет только bounded in-memory diagnostics log. UI-действия не читают/очищают persistent history.
- **AUD-009 (P2, OPEN):** пользовательский library Undo/Redo и version restore не реализованы на underlying уровне. `OperationJournal` хранит recovery intents/progress, не undo stack; `LibraryRepository` не предоставляет undo/redo, а `ActivityEvent` сохраняет hashes/undoRef без прежнего payload snapshot. `action.operation.undo/redo` и version actions также не wired.
- AUD-002 (HOST-ONLY / NOT VERIFIED) — host-остатки UI.
- Реестр: `../STAGE_1_7_FINAL_AUDIT_FINDINGS.md`.

## 12. Unverified / residual items

| Residual | Причина | Следующий шаг |
|---|---|---|
| Wiring 22 Stage 7-действий | Не реализовано; часть underlying capabilities также отсутствует (AUD-006/009) | Отдельная задача, не Stage 8 |
| Пять Stage 6 placeholder handlers | Зарегистрированы, но возвращают warning вместо реализации (AUD-007) | Реализовать либо сделать unavailable/hidden |
| Activity Log UI | Использует временный diagnostics log вместо persistent ActivityEvent (AUD-008) | Подключить к LibraryRepository и покрыть тестами |
| User-level Undo/Redo/version restore | Нет соответствующих use cases и snapshots (AUD-009) | Отдельная реализация durable history/snapshot model |
| Scroll-виртуализация | Доказательств нет (lazy-window ≠ virtualization) | Решение владельца: требование подтвердить или снять |
| Реальный Obsidian workspace | HOST-ONLY | Владелец |
| Ручное слияние параллельных Stage 6-линий | Авто-merge запрещён; функциональные эквиваленты подтверждены на HEAD | Владелец при необходимости |

## 13. Stage conclusion

Доказано: полный реестр 121 ID/13 профилей и 100% регистрационное покрытие minStage≤6 (это не равно функциональному покрытию); отсутствие success-returning no-op, bulk-изоляция и проверенные persistence guards — на exact HEAD с matching CI. Пять зарегистрированных placeholder actions остаются незавершёнными (AUD-007).
Частично: 22 Stage 7 actions без handlers (AUD-006), пять Stage 6 placeholder handlers (AUD-007), неверная привязка Activity Log UI (AUD-008), отсутствие user-level Undo/Redo/version restore (AUD-009), scroll-виртуализация и live accessibility.
Не доказано: runtime в реальном Obsidian, performance.
Статус Stage 6: **PARTIAL** — функциональное ядро подтверждено; wiring-остаток и host-проверки честно не возводятся в PASS.

---

## Task 28 addendum (2026-12-06) — AUD-006/007/008 закрыты

Разделы выше — исторический снапшот на дату Task 27 (baseline `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd`) и не переписываются задним числом. Обновления по результатам Task 28 (remediation, код — ветка `work/aud-006-009-closure` @ `d39d63c28180f55db01036149f628d77f9d40486`, CI [47685552488 SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47685552488) на том же SHA):

- **AUD-007: CLOSED** — пять placeholder-ов заменены реальным поведением @ `b99dc4e`: `action.filter.open`/`action.filter.set` управляют реальным filter panel state в NavigationState, и каталог применяет фильтры к `catalogs.query`; `action.editor.validation.toggle-details` — toggle `validationDetailsOpen`; `action.preview.scale.set` — дискретные PREVIEW_SCALES [0.5, 0.75, 1, 1.5, 2] с typed warn на неподдерживаемые значения; `action.diagnostics.copy-report` — sanitized counts-only отчёт через clipboard bridge. Тесты: `tests/unit/aud007-placeholder-behavior.test.ts` (9).
- **AUD-008: CLOSED** — `action.activity-log.open`, `action.activity-log.event.open`, `action.activity-log.rotate`, `action.activity-log.clear` переведены с volatile diagnostics на durable Activity History (`LibraryRepository.listActivity()`) @ `3c42809`; добавлена `rotateActivity(limit)`; clear — DESTRUCTIVE только при `input.confirmed === true`; после каждой мутации — afterMutation + durable readback. Тесты: `tests/unit/stage7-activity-history.test.ts` (8), включая durable readback после rotate/clear.
- **AUD-006: CLOSED** — 22/22 Stage 7 canonical Action ID реализованы реальными handlers (не wiring-only): import-пайплайн (inspect → choose-entries → resolve-conflict → commit, с идемпотентным durable commit через commitPreparedImport), export (object/category/selection + cancel), `trash.empty` (только по подтверждению, CAS), `migration.run` (recovery point + fail-closed), operation report (open/copy из durable истории), versions/undo/redo (совместно с AUD-009, см. Stage 7 addendum). Коммиты `165a75d`, `d39d63c` (+ 3 activity-log ID в `3c42809`). Тесты: `tests/integration/stage7-command-pipeline.test.ts` (11) и др.; полный gate 47 файлов / 340 тестов EXIT=0.

Остаются открытыми (не входят в Task 28): scroll-виртуализация (NOT VERIFIED), host-проверки реального Obsidian (AUD-002, owner-deferred), performance (AUD-003, NOT MEASURED). OWNER ACCEPTANCE не заявляется; пересмотр статуса Stage 6 — решение владельца.
