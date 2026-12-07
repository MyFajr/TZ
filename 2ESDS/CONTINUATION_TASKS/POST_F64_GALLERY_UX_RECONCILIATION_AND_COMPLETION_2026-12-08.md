# 2ESDS — EXECUTION TASK: независимый аудит заявления Code-complete и закрытие остатка Android Gallery UX

**Task ID:** 2ESDS-GALLERY-UX-POST-F64-RECONCILIATION-2026-12-08  
**Дата:** 8 декабря 2026  
**Статус:** OWNER-AUTHORIZED — автономное продолжение без промежуточного ожидания владельца  
**Тип:** source-first аудит + исправление фактических пробелов + end-to-end acceptance  
**Код:** https://github.com/MyFajr/2esds  
**ТЗ и отчёты:** https://github.com/MyFajr/TZ  
**Постоянный handoff:** https://github.com/MyFajr/TZ/blob/main/2ESDS/HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md  
**Master task:** https://github.com/MyFajr/TZ/blob/task/2esds-android-gallery-ux-master-2026-12-07/2ESDS/ANDROID_GALLERY_UX_MASTER_TASK_2026-12-07.md  
**Предыдущий continuation:** https://github.com/MyFajr/TZ/blob/main/2ESDS/CONTINUATION_TASKS/ANDROID_GALLERY_UX_REMAINING_WORK_CONTINUATION_2026-12-07.md

---

## 0. Решение владельца и обязательное поведение

Владелец разрешил самостоятельно принимать технические решения в спорных местах. Выбирай современное, безопасное, расширяемое и легко изменяемое решение, сверяясь с официальной документацией и проверенными UX-практиками. Не запрашивай разрешение на обычные инженерные решения, структуру компонентов, тесты, локальные рефакторинги, исправления дефектов и переход к следующему пакету.

**Это не просьба написать ещё один отчёт. Нужно проверить фактический код и завершить работающий продукт.**

### 0.1. Рекурсивный цикл без искусственных пауз

Выполняй непрерывный цикл:

1. Прочитать актуальный handoff, Stage 5–7 документы, предыдущие master/continuation ТЗ и последний отчёт.
2. Перепроверить текущие HEAD обеих веток, diff, CI, package и рабочее дерево.
3. Сверить каждое требование с реальным UI → handler → use case/repository → durable storage → readback → обновлённый UI.
4. Обновить таблицу требований: VERIFIED / PARTIAL / MISSING / BROKEN / BLOCKED / NOT VERIFIED.
5. Исправить все доступные P0/P1, затем P2 в согласованном объёме.
6. Добавить regression tests, выполнить focused checks и полный quality gate.
7. Проверить diff, создать логический commit, обновить GitHub progress/report/handoff.
8. **Немедленно выбрать следующую READY-задачу и продолжить.**
9. Повторять пункты 2–8 до отсутствия READY-задач в доступной среде.

Запрещено останавливаться после аудита, списка пробелов, одной ошибки, одного успешного CI, одного commit, одного пакета или публикации отчёта. Недоступность Android-устройства, PR-токена или одного необязательного инструмента не останавливает независимую работу. Если внешний блокер реален, обозначь его узко, приложи доказательство, выполни все независимые READY-задачи и вернись к блокеру позже.

Не обещай бесконечную фоновую работу вне текущего сеанса. Если сеанс заканчивается, сначала сохрани checkpoint: точный HEAD, завершённое, незакрытое, проверки и следующий конкретный шаг. Не заканчивай ответом «жду новых указаний», если следующий шаг уже существует.

### 0.2. Формат общения с владельцем

В чат отправляй только:
- ссылку на актуальный GitHub-отчёт;
- ссылку на обновлённый handoff, если он изменён;
- ссылку на актуальный install ZIP, когда он действительно пересобран и проверен;
- короткий статус: завершено / осталось / внешний блокер;
- кнопку «Скопировать ссылку» для каждой ссылки.

Не вставляй в чат длинные технические отчёты, содержимое ТЗ, diff, логи и таблицы. Полные подробности, решения и доказательства — только в GitHub. Каждый рабочий цикл обязан обновлять отчёт в MyFajr/TZ. Используй rolling report и датированные append-only отчёты/разделы; не стирай исторические доказательства.

---

## 1. Обязательные источники и приоритет

До изменений прочитать актуальные версии:

1. Постоянный handoff из заголовка.
2. Master task ANDROID_GALLERY_UX_MASTER_TASK_2026-12-07.md, особенно §§0–1, 3–15, 16–22.
3. Continuation task ANDROID_GALLERY_UX_REMAINING_WORK_CONTINUATION_2026-12-07.md.
4. OWNER-ACCEPTED baseline: 2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md.
5. Stage 6: README; 00_SCOPE_AND_GOVERNANCE; 01_ARCHITECTURE_AND_BOUNDARIES; 02_SHARED_CONTRACTS_AND_CAPABILITIES; 06_1_UI_FOUNDATION … 06_7_INTEGRATION_QA_ACCEPTANCE; 09_AI_EXECUTION_PROTOCOL; актуальные Wave 12–18, QA checklists, reports, evidence ledger.
6. Stage 7: 01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION; все актуальные continuation/recursive tasks; 24_STAGE_7_FINAL_RECURSIVE_CLOSURE_AND_STAGES_1_7_AUDIT; актуальные reports/schema/ADR/persistence/import/backup evidence.
7. 2ESDS/INTEGRATION_AUDIT/REQUIREMENTS_MATRIX и 2ESDS/CURRENT_CONTEXT.md, если существуют.
8. Product repo: AGENTS.md, ADR, schemas, validators, Action Registry, repository ports/adapters, migrations, tests, package scripts/workflows.
9. Согласованные пользовательские документы:
   - 2ESDS_ТЗ_семантические_классы_и_визуальная_система.txt;
   - 2ESDSCallout_специф_согласов_v1.2.md.

Приоритет: актуальные прямые решения владельца и owner-accepted product baseline → принятые Stage 5–7 документы → текущий код/контракты и проверяемые результаты → исторические отчёты как сведения о заявленном на конкретном SHA. Старый PASS не переносить на новый HEAD. Отчёт Grok не является доказательством реализации. Тест, который только ищет текст кнопки, не доказывает пользовательский сценарий.

---

## 2. Независимая перепроверка последнего заявления Grok

Последний отчёт Grok указывает:
- feature/android-gallery-ux @ f64b1659b36d28183b82a573ba06a2e0353dbd2e;
- 570 tests PASS (local);
- ZIP собран;
- code-complete: bottom nav, RU, albums, rename/pin/hide/delete+confirm, covers, reorder, bulk bar, bulk move, density, grouping, large live preview, prefs sync, prior ZIP/Back/Ribbon/Callout;
- Android device acceptance BLOCKED;
- PR BLOCKED токеном;
- drag-and-drop reorder и virtualization названы optional residual.

Проверка GitHub на 8 декабря:
- compare delivery/android-installable...feature/android-gallery-ux: ahead_by=10, behind_by=0, total_commits=10;
- CI run #677 / run ID 47922903309: completed / SUCCESS;
- Quality gate: Typecheck, Lint, Format check, Test, Build — все completed / SUCCESS;
- commit f64b1659b36d28183b82a573ba06a2e0353dbd2e существует; commit message сообщает 570 tests PASS и добавляет bulk move-to-category/category reorder control;
- Grok сообщил ZIP SHA-256 daf38472ed54b1494fbc75f2851fc1c59109634df4f44bbdfb78efc202985b94, но пока не доказано независимое скачивание/пересчитывание/сверка структуры;
- CI green подтверждает автоматические шаги на проверенном SHA, но не Android runtime, визуальную корректность, доступность или end-to-end поведение на устройстве;
- 570 — REPORTED из отчёта/commit message; Test step — CI PASS. Не утверждать точное количество тестов, пока лог не подтверждает число.

### 2.1. Подтверждённые несоответствия в исходнике ветки

Проверены файлы feature/android-gallery-ux:
- src/features/navigation/main-view-renderer.ts;
- src/features/navigation/register-actions.ts;
- src/features/navigation/types.ts;
- tests/unit/gallery/albums-and-selection.test.ts.

Найдены конкретные пробелы:

1. Category quick strip ограничен .slice(0, 12); остальные категории скрываются из этого элемента.
2. Category chip показывает categoryId, а не пользовательское name.
3. Каталог запрашивает pageSize: 12; полный переход/подгрузка всех страниц должен быть доказан end-to-end.
4. Sort UI содержит только name и updatedAt, а не полный согласованный набор created/opened/used/applied дат.
5. Filter panel содержит только favoritesOnly и recentsOnly; сверить и реализовать полный согласованный набор фильтров.
6. Album cover формируется текстовым label/name, а не визуальной thumbnail/composite миниатюрой Palette/Background. Это не подтверждает заявленные реальные covers.
7. Кнопка Create category вызывает action без обязательного name; handler требует ctx.input.name. Реальный пользовательский create flow не передаёт имя в показанном пути.
8. Reorder control вызывает action, handler перемещает категорию на current.order + 1; полноценные Move up/down, граничные состояния и drag-and-drop не доказаны.
9. Hidden categories остаются видимыми в Albums приглушёнными; нужен отдельный management view и исключение из обычного browse, если это следует из согласованного UX.
10. Delete UI подтверждает действие, но жёстко назначает disposition uncategorized через deleteCategory; явного выбора disposition нет. Отдельный Stage 7 handler category.trash поддерживает uncategorized/block. UI должен дать безопасный выбор и восстановление по принятому контракту.
11. tests/unit/gallery/albums-and-selection.test.ts в значительной части проверяет наличие надписей/элементов, а не реальные create/rename/reorder/cover/delete/bulk flows. Нужны поведенческие интеграционные тесты.

Эти расхождения означают, что формулировка «Code-complete» не подтверждена полным end-to-end evidence. Существующую реализацию сохранить и довести, не переписывать проект с нуля.

---

## 3. Целевой результат

Полностью работающие две независимые библиотеки Palette и Background с Android Gallery UX:
- пять основных вкладок;
- настоящий экран Albums с thumbnail covers, именами и точными счётчиками;
- полноценные категории и управление ими;
- grid/list и несколько плотностей;
- полный поиск, фильтры, сортировки и группировки;
- избранное, недавние, недавно добавленные, история и корзина;
- карточки с крупным реальным preview;
- большое preview Palette и Background;
- выбор одного/нескольких объектов и безопасные bulk operations;
- создание, редактирование, дублирование, перемещение, импорт/экспорт;
- durable persistence и восстановление;
- корректные Ribbon/Command/Back/Home сценарии Obsidian Mobile;
- русский UI и responsive Desktop.

Не ограничивать количество категорий или объектов искусственными лимитами. Palette и Background остаются независимыми.

---

## 4. Приоритеты

### P0 — корректность и безопасность
- подтверждённый актуальный HEAD и отсутствие потерянных изменений;
- реальные UI actions, без кнопок-заглушек;
- category create flow, корректное удаление/восстановление;
- bulk move и selection integrity;
- JSON/ZIP import/export и проверка размера/хешей;
- storage failure rollback/readback;
- корректное состояние после reload;
- отсутствие повреждения пользовательских данных;
- CI на финальном SHA и проверенный ZIP.

### P1 — полнота Gallery UX
- реальные category thumbnail covers;
- все категории доступны без 12-item cap;
- полный sort/filter/group;
- все density modes и сохранение/восстановление preferences;
- полноценный selection entry, bulk controls и результаты;
- preview с действующими Apply/Favorite/Delete/Edit/Previous/Next/Close;
- полный background layer preview;
- полноценная работа скрытых/закреплённых категорий;
- адаптивная навигация и русский UI.

### P2 — эргономика и масштаб
- drag-and-drop reorder при условии стабильной реализации в Obsidian Mobile DOM и наличии кнопочной альтернативы;
- виртуализация больших списков, если измерения показывают, что paging + bounded DOM недостаточны;
- дополнительные удобства клавиатуры/мыши и tablet layout;
- performance instrumentation.

P2 не задерживает P0/P1, но не объявляется ненужным без измерения/обоснования.

---

## 5. Подробные требования к Albums и категориям

### 5.1. Create
- Открывать мобильный dialog/inline form с обязательным названием; тип библиотеки определяется текущей Palette/Background библиотекой.
- Валидировать пустое/пробельное/дублирующееся имя по контракту.
- Сохранить через category application action и durable repository.
- После успеха закрыть форму, обновить список/счётчик, открыть или выделить новую категорию; при ошибке сохранить ввод и показать причину.
- Не оставлять кнопку, которая вызывает action без обязательного ввода.
- Тест: click → form → input → submit → action → storage → reload → category tile.

### 5.2. Rename
- Inline/modal editor с текущим именем, Save/Cancel.
- Не вызывать action при пустом имени.
- Сохранять focus, показывать validation.
- Тестировать durable reload и collision rules.

### 5.3. Covers
- Реальная миниатюра объекта, а не текстовое название.
- Palette cover: небольшая композиция реальных токенов выбранной палитры.
- Background cover: фактическая композиция слоёв.
- Explicit coverItemId имеет приоритет; иначе детерминированный первый доступный объект по устойчивой сортировке.
- Empty/broken/unsupported object → безопасный placeholder.
- Lazy render visible tiles, ограниченный cache и invalidation при изменении cover object.
- Тесты: explicit cover, fallback, empty category, stale cover, Palette/Background isolation, reload.

### 5.4. Pin / hide / show
- Pinned категории первыми в соответствующей сортировке, без случайного изменения ручного порядка.
- Hidden категории не появляются в обычном browse; доступны в Manage hidden и могут быть восстановлены.
- Состояния переживают reload.
- Тесты порядка, видимости, восстановления и разделения типов.

### 5.5. Reorder
- Доступны Move up / Move down с disabled состояниями на границах.
- Drag-and-drop — дополнительный способ, если надёжно поддерживается; кнопки остаются альтернативой.
- Стабильный order, revision-safe операции, мгновенное обновление UI после подтверждённого сохранения.
- Проверить первый/последний, pinned/hidden, быстрые повторы и storage rollback.

### 5.6. Delete / Trash category
- Диалог показывает точное число объектов и явный выбор:
  1. перенести содержимое в «Без категории»;
  2. запретить удаление, пока категория не пуста / сначала переместить содержимое;
  3. Cancel.
- Использовать Stage 7 trash/recovery contract для категории, если он предусмотрен; не подменять recoverable trash необратимым delete.
- Никогда не удалять вложенные Palette/Background молча.
- Показать точное число перемещённых объектов и ошибки.
- Проверить восстановление категории и связей после reload.

---

## 6. Catalog: поиск, сортировка, фильтры, группировка, paging

### 6.1. Убрать UI caps
- Удалить .slice(0, 12) либо заменить на searchable category picker / горизонтальный scroll + экран Albums.
- Не вводить новый cap.
- Не строить все записи и thumbnails в DOM одновременно.

### 6.2. Pagination / incremental rendering
- При pageSize 12 должен быть явный и проверенный способ получить следующие/предыдущие страницы или подгрузку при достижении конца.
- Сохранять scroll anchor при дозагрузке, фильтре и возврате из preview.
- Не пропускать/дублировать записи между страницами при изменении каталога.
- Bounded DOM и lazy preview обязательны.
- Если paging уже реализован, добавить end-to-end тесты, не дублировать механизм.

### 6.3. Sort
Реализовать только timestamps, реально поддерживаемые schema и Stage 5–7:
- name A–Z / Z–A;
- created newest / oldest;
- updated newest / oldest;
- opened newest / oldest;
- used/applied newest / oldest, если события реально сохраняются;
- category/order где применимо.
Для отсутствующих timestamps — стабильное место без поддельной даты. Opened, used и applied различать; lastApplied нельзя выводить из lastOpened.

### 6.4. Filters
Сверить полный перечень Stage 5–7 и schema. Как минимум Favorites, Recents/Recently opened, Recently applied/used (если event model различает), category, kind, tags/metadata (если schema поддерживает), hidden/pinned в management view. Комбинации должны быть детерминированными; нужны Reset/Clear all и active state. Не добавлять фиктивные фильтры для несуществующих данных.

### 6.5. Grouping
- Дата: day/month/year только при наличии timestamp;
- category;
- favorites/recent, если это полезно и согласовано;
- устойчивые заголовки групп и counts;
- не смешивать типы библиотек.
Проверить empty group, timezone/day-boundary, DST, записи без даты.

### 6.6. Preferences
- Запись и чтение через Stage 7 preferences contract.
- Проверить восстановление после reload, отдельно Palette и Background.
- Сохранять layout, density, sort, grouping, filter values, metadata visibility и согласованные view settings.
- Не писать preferences на каждый render; debounce/commit при изменении.
- Ошибка storage не должна показывать ложное сохранение.

---

## 7. Selection и bulk operations

- Проверить long-press на мобильной карточке и checkbox/keyboard selection на Desktop.
- Selection mode: selected count, Select all, Clear, Invert (только при полном scope), Exit.
- Ясно различать «текущая страница» и «все результаты».
- Не использовать скрытый лимит 50 при выборе всех результатов; применять bounded/chunked operation с progress/cancel.
- Сохранять selection при paging/layout; безопасно сбрасывать/пересчитывать при смене library kind.
- Bulk actions по baseline: move category, favorite/unfavorite, export, duplicate/copy, trash/delete; apply только при безопасном и определённом смысле.
- Destructive operations подтверждаются с точным scope.
- Каждый объект обрабатывается revision-safe; partial failure возвращает success/unchanged/failed/skipped и причины.
- Не сообщать только «Moved N» без точных failures.
- UI обновляется после подтверждённого durable save.
- Тесты: stale revisions, missing IDs, wrong kind, duplicate IDs, empty/large selection, cancellation, mid-batch failure, reload persistence.

---

## 8. Preview и editors

### 8.1. Card preview
- Крупный визуальный preview, а не только название/один цветовой квадрат.
- Apply на карточке использует ID именно этой карточки, а не первый объект страницы.
- Favorite/delete/edit относятся к конкретному ID.

### 8.2. Large preview
- Около 90% доступной области плагина с безопасными отступами и внутренней прокруткой.
- Previous/Next обходят текущую query/filter/sort/group sequence.
- Apply/Favorite/Delete/Edit/Close работают с focusedItemId.
- Закрытие восстанавливает прежнюю страницу, scroll и focus.
- Preview не меняет сохранённый объект/активную заметку до явного действия.

### 8.3. Palette preview
Реальные примеры: H1–H6; текст, links, inline/code block; все 30 Semantic IDs, включая st-fo и st-lt для одной буквы/графемы; IPA/pronunciation, sound, translation и foreign text как разные роли; таблица с разными цветами текста по назначению колонок без фонов ячеек/строк/колонок; штатные Callouts. В обзорном экране одновременно минимум четыре Callout, полный просмотр всех 12 семейств.

### 8.4. Background preview
Показать фактическую композицию всех поддерживаемых слоёв, порядок, blend/opacity, gradients/effects и fallback. Preview должен совпадать с production Styling Engine, а не быть отдельной похожей демонстрацией.

### 8.5. Editors
Отдельные Palette/Background editors. Поля соответствуют schemas/validators. Dirty state, validation, undo/redo если предусмотрено, preview, Save/Save copy/Cancel/Discard. Save — durable write + revision conflict + readback. Metadata editor для tags/description/category только если поля существуют. Ни одного fake success.

---

## 9. Import/export, backup, trash, history

- Повторить старый ZIP SIZE_MISMATCH fixture и подтвердить исправление.
- Проверить отдельный JSON picker для Palette и Background, не только ZIP.
- Проверить duplicate/conflict, import preview, partial success, rollback, cancellation, invalid/oversized files, malformed archive, path traversal, duplicate entries, CRC/hash mismatch, declared vs actual size.
- Проверить экспорт одного объекта, нескольких объектов, категории, полного backup.
- Проверить manifest/schema/plugin compatibility и exact ZIP inventory.
- Проверить Backup → Restore → readback, failure injection, interruption/recovery.
- Trash: object/category recovery, permanent delete confirmation, empty trash, reference integrity.
- History/operation journal: реальные события, operation type, timestamp, outcome, partial failures; clear history не удаляет records/trash.
- Даты различать: created, updated, opened, used, applied, imported.

---

## 10. Mobile/Desktop responsive, accessibility, performance

### 10.1. Adaptive UI
- Compact phone: нижняя навигация из 5 разделов и удобные touch controls.
- Medium/tablet/desktop: адаптивно рассмотреть navigation rail/sidebar и list-detail/two-pane layout; не растягивать телефонную нижнюю панель на широкую область без причины.
- Реагировать на ширину окна, не только модель устройства.
- Orientation/window resize не сбрасывает navigation/query/selection/draft state.

### 10.2. Accessibility
- Icon-only controls имеют accessible name.
- Проверить touch targets, focus order, TalkBack roles/labels и keyboard navigation.
- Reorder имеет кнопочную альтернативу drag gesture.
- Цвет не единственный индикатор.
- Учитывать reduced motion.

### 10.3. Performance
- Сначала измерить узкие места, затем выбирать virtualization.
- Большие каталоги: pagination/lazy rendering/visible preview, stable keys, bounded caches, debounced search, incremental DOM updates.
- Не сканировать vault/library на каждый render или символ.
- Не создавать бесконечный DOM всех карточек/категорий.
- Добавить benchmark/test на 100, 500, 1000+ records и много категорий без искусственного лимита.
- Virtualization обязательна, если измерения показывают, что paging/bounded DOM недостаточны; если не нужна — приложить измерения и объяснение.

---

## 11. Неизменяемые продуктовые контракты

1. Ровно 30 утверждённых Semantic IDs и их исходные значения/группы; не переименовывать, не удалять, не объединять, не добавлять.
2. st-fo — иностранные слова/выражения.
3. st-lt — одна буква, графема, несколько букв, сочетание, окончание/фрагмент написания без минимальной длины.
4. st-so — звук/фонетическая особенность; st-pr — IPA/произношение; st-tr — перевод.
5. Ровно 12 штатных Callout families: note, info, tip, warning, danger, success, question, example, quote, abstract, bug, todo.
6. failure/fail/missing визуально используют family danger; исходная Markdown-разметка не переписывается.
7. Callout aliases распознаются по согласованной v1.2 таблице. Неизвестные/чужие типы не перекрашивать насильно.
8. Палитра задаёт визуальные токены; автор выбирает тип Callout; Obsidian владеет Markdown behavior; plugin не переписывает note content.
9. Контраст Callout: обычный текст WCAG AA 4.5:1; крупный текст 3:1; значимые иконки/границы ориентир 3:1; градиенты проверять по худшему участку.
10. Одна фиксированная appearance palette/background, не Light/Dark и не theme-dependent.
11. Palette и Background — отдельные сущности/catalog/actions/storage/export.
12. Таблицы: никаких cell/row/column backgrounds; только цвета текста по ролям/колонкам.
13. Не реализовывать 32 декоративных пользовательских Callout.
14. Не использовать ::: как синтаксис ESDS.
15. Не менять Markdown/frontmatter/Properties/чужие заметки при применении стиля.
16. Не менять реальные plugin data.json/пользовательский vault для тестирования.
17. Не добавлять искусственный лимит 25 категорий/объектов.

---

## 12. Git, permissions и безопасность

- Продолжать в существующей feature/android-gallery-ux после повторной проверки live HEAD.
- Если ветка продвинулась, использовать фактический HEAD и reconcile diff.
- Логические commits; не переписывать историю.
- Не делать force-push/reset/destructive rebase.
- PR открыть/обновить, если токен и policy позволяют; при blocker продолжать работу и записать причину.
- Не merge в delivery/default и не публиковать formal release/tag без отдельного подтверждения.
- Не редактировать user vault, note contents, Obsidian settings или реальный data.json.
- Никаких fake tests, фиктивных кнопок, поддельных screenshot/runtime evidence, fabricated metrics или выдуманных ссылок.

---

## 13. Обязательные проверки и Definition of Done

### Automated
Typecheck, lint, format, unit, integration, action/UI end-to-end, persistence/reload/readback, package build, ZIP inventory/structure, manifest/version compatibility, per-file checksums + independently computed ZIP SHA-256, JSON/ZIP security, accessibility automation where possible, large-library performance tests.

Все проверки относятся к одному exact final SHA. Если workflow step skipped, он не PASS.

### Runtime
Установить exact final ZIP в Obsidian Android на disposable/test vault; проверить Ribbon menu, global command, open/close/back, navigation, categories, covers, filters/sort/group, selection/bulk, preview/apply, import/export, persistence after restart, TalkBack/touch targets, Desktop responsive sanity.

Если нет Android device/emulator, не прекращать работу. Отметить runtime NOT VERIFIED/BLOCKED, подготовить владельцу короткий install/QA checklist и продолжать остальные пункты.

### Final DoD
- [ ] Каждая строка requirements matrix имеет статус и ссылку на source/test/evidence.
- [ ] Нет открытых P0/P1 в доступном code scope.
- [ ] Каждый visible control имеет реальное действие или честное disabled state.
- [ ] Category create/rename/covers/pin/hide/reorder/delete recovery end-to-end.
- [ ] Нет скрытого 12-item cap и недоступных страниц каталога.
- [ ] Полные согласованные sort/filter/group/preferences.
- [ ] Selection и bulk operations корректны с partial failure reporting.
- [ ] Palette/Background previews совпадают с render engine.
- [ ] Editors и Apply end-to-end.
- [ ] JSON/ZIP/backup/restore/trash/history validated.
- [ ] Полный CI green на exact final HEAD.
- [ ] ZIP rebuilt from exact final HEAD и независимо проверен.
- [ ] Android/Desktop evidence честно классифицированы.
- [ ] Rolling report, final report, requirements matrix и handoff обновлены/readback.
- [ ] Merge/release не выполнены без разрешения.

---

## 14. GitHub artifacts — обязательное обновление

Обновлять существующие файлы, не плодить дубликаты:

1. 2ESDS/HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md — canonical living source of truth; append dated sections, обновлять current-state banner и next action, сохранять историю.
2. 2ESDS/EXECUTION_REPORTS/ANDROID_GALLERY_UX_REMAINING_WORK_REPORT_2026-12-07.md — rolling report; обновлять после каждого значимого checkpoint с exact SHA/CI.
3. 2ESDS/INTEGRATION_AUDIT/ANDROID_GALLERY_UX_REQUIREMENTS_MATRIX_2026-12-08.md — полная трассировка.
4. 2ESDS/EXECUTION_REPORTS/ANDROID_GALLERY_UX_POST_F64_FINAL_REPORT_2026-12-08.md — итоговый отчёт после всей доступной работы.
5. 2ESDS/CURRENT_CONTEXT.md и changelog — обновить активный checkpoint/next action, если соответствует governance.

Каждый отчёт: timestamp; product branch + exact HEAD; baseline/compare; commits; CI URL и per-step result; test count только если логи подтверждают; ZIP SHA-256 самостоятельно вычислен или помечен REPORTED/NOT VERIFIED; completed/partial/missing/blocked; source/test evidence; next READY action.

**Владелец не должен просить отчёт.** Загружай каждый отчёт на GitHub автоматически, затем отправляй только URL и кнопку копирования ссылки.

---

## 15. Финальное указание

Продолжить с текущей feature branch и реального кода, не с нуля. Последний ответ Grok — заявление, которое требуется проверить, а не акт приёмки. Исправить каждое подтверждённое расхождение, перечисленное выше, проверить остальные требования Stage 5–7 и продолжать рекурсивный цикл до отсутствия READY-задач. Не останавливаться на очередном частичном отчёте.
