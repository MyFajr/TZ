# 2ESDS — Task 29: независимый повторный аудит и закрытие остаточных пробелов Task 28

**Тип:** bounded autonomous engineering / independent re-audit / remediation  
**Дата:** 2026-12-06  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Документационный репозиторий:** https://github.com/MyFajr/TZ  
**Исходный code HEAD:** `d39d63c28180f55db01036149f628d77f9d40486` — только baseline reference, обязательно перепроверить live.  
**Исходный docs HEAD:** `0dbdba49e7ea2149de699d9f72a72623c7c2b6a8` — только baseline reference, обязательно перепроверить live.  
**Task 28 report:** [TASK_28_FINAL_REPORT.md](../STAGE_6_7_REMEDIATION/TASK_28_FINAL_REPORT.md)  
**Task 28 evidence:** [TASK_28_ACTION_TRACEABILITY_AND_EVIDENCE.md](../STAGE_6_7_REMEDIATION/TASK_28_ACTION_TRACEABILITY_AND_EVIDENCE.md)  
**Статус:** READY FOR AUTONOMOUS EXECUTION

---

## 0. Цель и принципиальное уточнение

Task 28 объявил AUD-006…AUD-009 CLOSED и все 27 Action IDs IMPLEMENTED. Независимая проверка опубликованного исходного кода на exact HEAD `d39d63c28180f55db01036149f628d77f9d40486` выявила расхождения между частью заявленного поведения и фактической реализацией.

Task 29 должен не защищать прежний отчёт, а установить фактический статус. Если поведение не доведено до end-to-end, исправить его либо честно вернуть соответствующий finding в PARTIAL/OPEN. Не сохранять CLOSED только потому, что handler зарегистрирован или тест зелёный.

**Подтверждённые при подготовке задания наблюдения:**

1. В `src/platform/obsidian/view/esds-main-view.ts` нет обращений к `filterPanelOpen`, `validationDetailsOpen`, `previewScale`. При этом handlers меняют эти поля в `NavigationState`. Текущие AUD-007 тесты проверяют в основном значения состояния, а не фактический рендер UI.
2. В `src/features/navigation/types.ts` нет destination для Activity History; switch в `esds-main-view.ts` не содержит экрана Activity History. `action.library.open.activity-log` возвращает toast со счётчиком; `action.activity-log.filter` только вычисляет и возвращает число; `action.activity-log.event.open` возвращает текст уведомления, а не открывает представление события.
3. `action.export.cancel` в `register-actions.ts` всегда возвращает предупреждение «No active export operation to cancel». Интеграционный тест проверяет только warning, а не отмену реального экспорта.
4. `action.object.versions.open` и `action.operation.report.open` возвращают текстовое уведомление со сводкой; полноценный список версий/экран отчёта в этом handler-е не открывается.
5. `action.import.background` и `action.import.bundle` делегируют один и тот же `action.import.palette`. Нужно сверить это с canonical contracts и доказать, что различие типов/пакетов не теряется.
6. ADR-003 прямо фиксирует, что `moveToCategory` и `updateTags` обходят capture Undo/Redo. Это ограничение должно быть проверено против исходного продукта и закрыто для всех обратимых flows, если спецификация не исключает их.
7. Stage 6 scroll-виртуализация в Task 28 отчёте оставлена NOT VERIFIED / OPEN.
8. Task 28 final report содержит расхождение в числе тестов `stage7-activity-history.test.ts`: в одном разделе указано 8, в другом 9. Итоговые числа тестов и доказательства нужно пересчитать по реальному запуску.

Эти пункты — стартовые evidence leads, а не заранее предписанный вывод. Исполнитель обязан перепроверить их на live HEAD и изучить первичные product contracts до изменений.

## 1. Роль исполнителя и автономность

Работай как senior engineer, architect и test engineer. Выполни независимый аудит, внеси все безопасные исправления в отдельную ветку, запусти полный gate, получи matching CI и обнови доказательства.

- Не останавливайся после плана, анализа или первой правки.
- Не задавай рутинных вопросов владельцу. Самостоятельно принимай обычные инженерные решения в рамках утверждённых контрактов.
- Если поведение определено в существующей спецификации — реализуй его end-to-end.
- Если контракт отсутствует или конфликтует с решением владельца — не выдумывай продуктовую семантику; зафиксируй owner-only blocker, продолжи независимые задачи.
- После каждого batch фиксируй checkpoint и коммит.
- Если сессия прервана, оставь точный checkpoint; не заявляй, что работа продолжалась в фоне.
- Не объявляй finding CLOSED без кода/поведения, regression evidence, exact commit, matching CI и обновлённого audit evidence.

## 2. Границы и запреты

Разрешено:
- читать и изменять код, тесты, внутреннюю техническую документацию и ADR в отдельной ветке;
- рефакторить затронутые модули для корректного end-to-end поведения;
- добавлять UI state/rendering, repository capture, адаптеры и regression tests в рамках существующих контрактов;
- создавать ветки и коммиты в обоих репозиториях;
- обновлять Task 28 evidence/final report только append-only addendum либо создавать Task 29 документы; исторические записи не удалять.

Запрещено:
- merge, rebase, force-push, reset, изменение default branch, закрытие PR и auto-merge;
- Stage 8 и любые новые Stage 5–7 функции вне перечисленных остаточных пунктов;
- менять утверждённые 30 Semantic IDs, определения и группы;
- смешивать Palette и Background;
- вводить Light/Dark варианты;
- задавать фоны ячеек/строк/колонок таблиц;
- реализовывать 32 декоративных Callout;
- использовать `:::` как синтаксис 2ESDS;
- менять ADR-002 или создавать production parser до принятия ADR-002;
- менять пользовательский vault, заметки, YAML/frontmatter, Obsidian settings, plugin data.json или установленную папку плагина;
- добавлять телеметрию, внешнюю отправку данных или секреты.

Task 29 не является разрешением на merge или Stage 8. Сохраняй эти границы во всех коммитах.

## 3. Обязательные источники

Перед кодом прочитать live версии и сверить приоритеты:

1. `2ESDS/CURRENT_CONTEXT.md`.
2. `2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md` — canonical action contracts, B8/B15 и UI behavior.
3. `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md`.
4. Master audit и evidence index от 2026-12-06.
5. Detailed Stage 6 и Stage 7 audits.
6. Task 28 specification, Execution Log, Evidence Matrix и Final Report.
7. ADR-002 и ADR-003.
8. `AGENTS.md`, package scripts, test configuration и реальные adapter contracts.
9. Текущие implementation branches, commit graph, CI workflow и exact SHA.

Приоритет: последнее явное решение владельца → утверждённый первичный контракт/ADR → код на проверяемом HEAD → свежий audit/evidence → исторические отчёты.

## 4. Batch 0 — baseline и независимая карта поведения

1. Перепроверить code branch `work/aud-006-009-closure` и exact HEAD. Ожидаемый reference — `d39d63c28180f55db01036149f628d77f9d40486`.
2. Перепроверить docs branch `work/aud-006-009-autonomous-closure` и exact HEAD. Ожидаемый reference — `0dbdba49e7ea2149de699d9f72a72623c7c2b6a8`.
3. Убедиться, что code working tree чистый, текущие PR/default branch не затрагиваются.
4. Получить baseline `npm run check` с точным EXIT code и фактическими counts.
5. Получить live CI evidence и изучить workflow triggers.
6. Составить таблицу для каждого остаточного пункта: canonical contract → registered action → handler → state/repository → view → test → actual outcome.
7. Создать code branch `work/task-29-post-task28-gaps` от exact проверенного code HEAD. Не использовать старые/локальные SHA без readback.
8. Зафиксировать Checkpoint 000 в Task 29 Execution Log.

## 5. Batch 1 — AUD-007: реальное UI-поведение, не только state mutation

Проверить и довести следующие действия:

### 5.1 Filter panel
- `action.filter.open` должен открывать/закрывать реально видимую панель фильтров либо быть unavailable, если такой UI не предусмотрен утверждённым контрактом.
- `action.filter.set` должен менять видимые результаты и отображённое состояние контролов.
- `favoritesOnly` и `recentsOnly` могут оставаться единственными фильтрами только если это соответствует canonical contract; не придумывать дополнительные фильтры.
- `filterPanelOpen` должен иметь реального потребителя в view.
- Добавить UI-level тесты на open/close, состояние checkbox/control, применение и сброс фильтра, пустую выборку.

### 5.2 Validation details
- `action.editor.validation.toggle-details` должен показывать/скрывать реальные детали валидации в editor UI.
- `validationDetailsOpen` должен влиять на рендер; проверить пустые ошибки, несколько ошибок, переключение туда/обратно.
- Не показывать ложные ошибки и не менять validation logic ради теста.

### 5.3 Preview scale
- `action.preview.scale.set` должен реально менять размер preview surface, а не только `NavigationState.previewScale`.
- Сохранить только контрактно допустимые дискретные масштабы.
- Проверить доступность на Desktop/Android layouts, clipping/overflow и восстановление базового масштаба.
- Если preview surface в этой ветке ещё не подключён и контракт не даёт разрешения на создание UI, безопасно скрыть/disable action и вернуть AUD-007 в PARTIAL с точной причиной. Не объявлять state-only handler завершённым.

### 5.4 Diagnostics report
- Сохранить безопасный sanitized counts-only формат, если это соответствует контракту.
- Проверить успешное копирование, недоступный clipboard и rejected clipboard promise.
- Не включать содержимое заметок, секреты, абсолютные пользовательские пути и персональные данные.

### 5.5 Tests
Unit tests controller не заменяют view tests. Добавить тесты реального UI render/interaction на существующей тестовой инфраструктуре. Никаких тестов, которые только проверяют, что state поле изменилось, если продуктовый результат — видимый UI.

## 6. Batch 2 — AUD-008: Activity History UI и корректная семантика

Task 28 specification §3 AUD-008 требует Activity History UI, которая читает durable `ActivityEvent`; durable repository storage сама по себе не закрывает UI finding.

Проверить и реализовать по canonical product contract:

1. Пользовательский маршрут/экран Activity History. Проверить NavigationDestination, view switch, доступные controls и навигацию назад.
2. `action.library.open.activity-log` должен открывать экран, а не только выводить количество событий.
3. Список событий строится из `LibraryRepository.listActivity()`, newest-first, с понятными датой, типом операции и результатом.
4. `action.activity-log.filter` должен действительно устанавливать/снимать фильтры и менять отображаемый список; возвращение только количества событий недостаточно.
5. Поиск/фильтрация/открытие события реализуются только в пределах утверждённого контракта.
6. `action.activity-log.event.open` должен открывать детали выбранного durable события (или корректно disabled, если контракт не предусматривает detail view).
7. Clear и Rotate сохраняют различную семантику; destructive clear требует явного подтверждения. Не удалять library records, categories, favorites, Trash или recovery journal.
8. Meta-event политика должна предотвращать бесконечную генерацию событий очистки/ротации.
9. Проверить сохранение через persistence host, повторное создание LibrarySession/LibraryRepository и чтение после reload. Отличать:
   - in-memory readback;
   - успешную запись в host;
   - независимое чтение сохранённого состояния после reload.
   Не называть in-memory `library.listActivity()` после изменения «durable readback».
10. Проверить filter reset, пустую историю, неизвестный eventId, повреждённое событие, rotation limit boundaries, host write failure, concurrent/stale generation.
11. Diagnostics Log остаётся отдельным техническим буфером; не смешивать его с Activity History.

Если Activity History UI требует изменения layout/route, это часть исправления AUD-008, а не необязательное украшение.

## 7. Batch 3 — AUD-006: честная end-to-end реализация action handlers

Повторно проверить все 22 ID из Task 28 Evidence Matrix и отдельно следующие подозрительные места:

### 7.1 Export cancel
- Текущий `action.export.cancel` всегда возвращает warning «No active export operation to cancel».
- Проверить export lifecycle: реальное активное состояние, cancellation token, async file preparation/save boundary, cleanup и повторную отмену.
- Если существующий export contract предусматривает отмену — реализовать настоящую отмену без частичного/ложно успешного файла.
- Если cancel не может быть реализован в текущем scope, сделать action disabled/hidden штатным механизмом availability и оставить finding PARTIAL/OPEN. Не оставлять активный command handler, который всегда лишь сообщает, что отменять нечего.
- Regression test обязан запустить реальный cancellable export scenario и доказать, что он остановлен до commit/save либо доказать unavailable behavior.

### 7.2 Import background / bundle
- Сверить canonical definitions и product contract для `action.import.background`, `action.import.bundle`, `action.import.palette`.
- Сейчас background и bundle делегируют один и тот же `action.import.palette`. Проверить, корректно ли pipeline выбирает kind/manifest/entry types и не переинтерпретирует фон как палитру.
- Исправить kind-specific/bundle behavior либо документально доказать, что общий pipeline сохраняет корректную семантику по входному manifest.
- Добавить отдельные тесты background-only import, palette-only import, mixed bundle, unsupported/mismatched manifest и cancel-before-commit.

### 7.3 Open actions должны открывать содержимое
Проверить:
- `action.library.open.activity-log`;
- `action.activity-log.event.open`;
- `action.object.versions.open`;
- `action.operation.report.open`.

Сейчас код возвращает toast summary. Сверить expected behavior с product contract и реализовать навигацию/детальный view, если слово open означает открытие содержимого. Не считать toast равнозначным UI view. Версии должны быть обозримы и доступны для выбора restore; отчёт должен быть доступен для чтения, не только в toast.

### 7.4 Полная action matrix
Для каждого из 22 AUD-006 ID доказать:
canonical definition → availability → handler → validation → use case → repository/persistence → UI result → success/failure outcome → regression test.
Проверить также 5 AUD-007 IDs и связанные ранее существовавшие Activity History actions.
Не использовать один общий smoke test как evidence всех действий. Любой action, который только возвращает warning/no-op при наличии ожидаемого контракта, не является IMPLEMENTED.

## 8. Batch 4 — AUD-009: Undo/Redo capture для обратимых операций

1. Перечитать ADR-003 и product contract для object/category/tag operations.
2. Текущий ADR-003 указывает, что `moveToCategory` и `updateTags` не проходят через `update()` и не попадают в capture. Проверить, являются ли они обратимыми операциями по утверждённому контракту.
3. Если reversible — включить их в version/undo capture с before/after payload, revision/CAS, новой revision при undo/redo и per-record redo invalidation.
4. Проверить одиночные и bulk действия:
   - object move category;
   - selection move category;
   - tags add/remove;
   - смешанный bulk с partial failures.
5. Определить atomicity bulk behavior по существующему контракту: не создавать ложный success, не терять отдельные результаты и не оставлять dangling undo entries.
6. Если операция не должна быть reversible, документировать точное основание в ADR-003 и traceability matrix; не маскировать отсутствие capture.
7. Проверить независимость Palette и Background, trashed/missing records, stale revision, category deletion/reassignment, restart, retention boundaries.
8. Сохранить bounded retention, но показать пользователю/отчёту, когда история отброшена по лимиту.

## 9. Batch 5 — persistence, readback и failure semantics

Провести отдельную проверку заявлений «durable readback verified».

- Изучить `LibrarySession.persist/afterMutation/flushPending`, PluginDataHost adapter, serialization, hydration и generation checks.
- Подтвердить, что dispatcher не сообщает success до завершения записи; при ошибке persistence возвращает typed failure и rollback/fail-closed.
- Добавить/проверить host-backed integration tests: write → dispose/recreate session/repository → load from persisted host → compare snapshot/history/undo/version.
- Добавить fault injection на save rejection, malformed persisted envelope, stale generation, interrupted save, concurrent mutation и rollback failure.
- Не считать `library.get()` или `library.listActivity()` сразу после mutation независимым durable readback.
- Если readback после сохранения не предусмотрен adapter contract, описать точный уровень гарантии и скорректировать формулировки в отчёте; не вводить лишнее чтение без технической необходимости.
- Не менять пользовательский `data.json`; все проверки выполняются на fake/in-memory test host.

## 10. Batch 6 — Stage 6 scroll virtualization: проверка границы, не начало нового этапа

В Task 28 final report scroll-виртуализация оставлена OPEN / NOT VERIFIED.

1. Изучить `src/features/catalogs/lazy-window.ts`, catalog paging и `esds-main-view.ts`, product spec и Stage 6 audit.
2. Установить, что именно требует approved contract: pagination/lazy loading или настоящая viewport virtualization.
3. Проверить, существует ли реальная верхняя граница DOM nodes при большом каталоге; измерить число rendered items и поведение при scroll/resize/search/filter.
4. Если контракт требует virtualization и решение уже утверждено — реализовать минимально необходимое решение в пределах Stage 6 остатка.
5. Если контракт не определён или требует owner-only решения — ничего не изобретать; сохранить OPEN, описать варианты и критерии решения.
6. Не начинать Stage 8 и не расширять scope на новые Stage 5–7 features.

## 11. Batch 7 — тесты, CI и независимый аудит

- Unit + integration + view-level tests на каждый исправленный сценарий.
- Полный `npm run check`: TypeScript, lint, format, tests, build.
- Отдельно указать точные test files и test counts. Устранить расхождение 8/9 tests для Activity History в Task 28 report.
- Matching GitHub Actions run должен указывать на exact final code SHA. Если workflow не запускается на work branch, использовать только штатный trigger branch с тем же exact commit, как в Task 28; документировать это.
- Выполнить независимый повторный проход по всем 27 Action IDs и AUD-007/008/009.
- Заполнить Task 29 Evidence Matrix: expected contract, actual behavior, code path, tests, commit, CI, status.
- Если residual остаётся — finding PARTIAL/OPEN, с точной причиной и следующим шагом. Не закрывать ради красивого статуса.
- GitHub readback всех документов и code branch после push.

## 12. Обязательные документы

В `MyFajr/TZ`, отдельная ветка `work/task-29-post-task28-gap-closure`:

1. Этот документ — Task 29 specification.
2. `TASK_29_EXECUTION_LOG.md` — append-only журнал с checkpoint 000 и далее.
3. `TASK_29_EVIDENCE_MATRIX.md` — action/gap matrix, evidence и statuses.
4. `TASK_29_FINAL_REPORT.md` — итоговый отчёт, сначала template, затем фактическое заполнение.
5. `CURRENT_CONTEXT.md` — append-only checkpoint, отражающий, что Task 28 status был перепроверен и какие claims уточнены.

В `MyFajr/2esds`, отдельная ветка `work/task-29-post-task28-gaps`:
- code/tests;
- при необходимости ADR-003 addendum (не переписывать исходную историю ADR);
- не добавлять product spec changes без разрешённого контракта.

Execution Log должен фиксировать UTC timestamp, repo/branch/HEAD, изменённые пути, причины решений, команды и exact exit codes, test counts, CI URL/SHA, readback, blockers и следующий шаг. Старые checkpoints не редактировать.

## 13. Definition of Done

Task 29 считается завершённым только при выполнении применимых пунктов:

- [ ] Независимый re-audit проведён на exact live code HEAD.
- [ ] AUD-007 actions либо имеют доказанное UI end-to-end поведение, либо честно disabled/OPEN.
- [ ] Activity History имеет реальный UI и durable data source; фильтр и открытие события меняют UI, а не только toast.
- [ ] Export cancel действительно отменяет cancellable export либо корректно unavailable.
- [ ] Background/bundle import semantics подтверждены отдельными тестами.
- [ ] Open actions открывают соответствующие представления либо корректно unavailable.
- [ ] Undo/Redo покрывает все reversible flows из approved contract, включая category/tag changes, если они reversible.
- [ ] Durable write/readback guarantees точно проверены host-backed tests; no false success on failure.
- [ ] Scroll virtualization status установлен по утверждённому Stage 6 contract; если owner decision нужен, residual честно остаётся OPEN.
- [ ] Все изменённые тесты/счётчики согласованы между log, matrix и report.
- [ ] Полный quality gate пройден на exact final SHA либо каждый blocker описан.
- [ ] Matching CI SUCCESS на exact final SHA.
- [ ] GitHub readback подтверждает code/docs commits.
- [ ] Canonical audit ledger и CURRENT_CONTEXT обновлены без удаления исторических данных.
- [ ] Нет незакоммиченных изменений.
- [ ] PR/merge/default branch не менялись; OWNER ACCEPTANCE не заявляется без решения владельца.
- [ ] Stage 8 остаётся NOT STARTED.

**Не является DoD Task 29:** реальные Desktop/Android host QA и performance/heap measurements, если нет фактической host/device среды. Они остаются NOT VERIFIED / NOT MEASURED; mock tests не могут заменить их.

## 14. Итоговый формат отчёта

В конце сообщить кратко:
1. Что исправлено.
2. Что реально проверено (команды, EXIT codes, точные counts).
3. Что осталось OPEN/NOT VERIFIED/NOT MEASURED и почему.
4. Code branch + exact final SHA + matching CI URL.
5. Docs branch + final commit SHA + GitHub readback.
6. Ссылку на актуальный CURRENT_CONTEXT.md.
7. Следующий шаг владельца.

Нельзя писать «всё завершено», если хоть один пункт DoD не подтверждён. Нельзя объявлять OWNER ACCEPTANCE, merge или Stage 8.
