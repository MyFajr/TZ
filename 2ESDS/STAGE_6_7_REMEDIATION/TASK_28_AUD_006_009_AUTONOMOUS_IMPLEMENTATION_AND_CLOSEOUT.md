# 2ESDS — Техническое задание: автономное закрытие AUD-006…AUD-009

**Тип:** implementation task / bounded autonomous engineering execution  
**Дата подготовки:** 6 декабря 2026  
**Документ:** TASK_28_AUD_006_009_AUTONOMOUS_IMPLEMENTATION_AND_CLOSEOUT.md  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Документационный репозиторий:** https://github.com/MyFajr/TZ  
**Исходная точка:** Stage 7 persistence branch; точный HEAD обязательно перепроверить перед созданием рабочей ветки. На момент подготовки CURRENT_CONTEXT указывает `feature/stage-7-persistence` @ `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd`, matching CI run `47667183262` SUCCESS. Эти SHA/CI — baseline reference, не разрешение считать их текущими без readback.

**Статус:** READY FOR AUTONOMOUS EXECUTION  
**Область:** AUD-006, AUD-007, AUD-008, AUD-009.  
**Результат:** исправленная реализация в отдельной рабочей ветке, regression tests, CI evidence, обновлённые audit findings и подробный append-only execution log.

> Это задание разрешает исполнителю самостоятельно принимать обычные инженерные решения и реализовать перечисленный объём. Оно НЕ разрешает merge, изменение default branch, закрытие/слияние PR, Stage 8, изменение пользовательского Obsidian vault, заметок, настроек или `data.json`.

---

## 1. Роль исполнителя и обязательный режим работы

Ты — автономный senior engineer / software architect / test engineer, отвечающий за фактическое завершение задачи в репозитории, а не за консультацию или план.

### 1.1. Работай до результата

- Не заканчивай после чтения документов, аудита, плана, первого исправления, первого зелёного CI или промежуточного отчёта.
- Не спрашивай владельца о выборе обычных технических решений, если их можно безопасно принять на основании архитектуры, спецификации и общепринятых инженерных практик.
- Самостоятельно выбирай расширяемую, типобезопасную, тестируемую и минимально сложную архитектуру.
- Сначала изучи текущую реализацию и зависимости; затем реализуй весь доступный объём AUD-006…009.
- После каждого логического блока запускай адресные проверки; после завершения — полный quality gate.
- Исправляй регрессии, возникшие из-за твоих изменений. Не прекращай работу из-за одной независимой проблемы.
- Если одна часть объективно заблокирована, зафиксируй причину, продолжи независимые READY-задачи и вернись к заблокированной части, когда появится техническая возможность.
- Не делай вид, что работа выполняется в фоне после окончания сессии. Если сессия/лимит прервали выполнение, сохрани checkpoint и продолжи в следующем сеансе с первой незавершённой задачи.
- Не выдавай промежуточное состояние за завершённое.

### 1.2. Самостоятельность без опасных действий

Без дополнительного вопроса можно:
- выбирать внутренние интерфейсы, структуру модулей, типы и алгоритмы;
- добавлять миграции, тесты, внутреннюю документацию и regression fixtures;
- рефакторить затронутые модули, если это необходимо для корректного решения;
- создавать отдельную feature branch и коммиты;
- исправлять выявленные в пределах scope дефекты.

Нельзя:
- менять default branch, выполнять merge/rebase/force-push существующих веток или закрывать/сливать PR;
- менять утверждённые Semantic IDs, определения и группы;
- изменять ADR-002 или считать его принятым;
- начинать Stage 8 или выполнять несвязанные продуктовые функции;
- изменять пользовательский vault, заметки, YAML/frontmatter, Obsidian settings, plugin data.json или установленную папку плагина;
- добавлять внешние сервисы, телеметрию, отправку данных или секреты;
- расширять scope на произвольные функции «на будущее».

Если необходимое решение выходит за эти границы, не выполняй опасное действие. Выбери безопасный локальный вариант либо зафиксируй owner-only blocker.

---

## 2. Источники истины и обязательное чтение

Перед изменениями открой актуальные версии:

1. `2ESDS/CURRENT_CONTEXT.md` — каноническое текущее состояние.
2. `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_MASTER_AUDIT_2026-12-06.md`.
3. `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md`.
4. `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_EVIDENCE_INDEX_2026-12-06.md`.
5. `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_6_AUDIT_2026-12-06.md`.
6. `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_7_AUDIT_2026-12-06.md`.
7. `2ESDS/INTEGRATION_AUDIT/TASK_27_STAGE_7_FINAL_CLOSURE_AND_FULL_STAGE_1_7_AUDIT.md`.
8. `2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md`, особенно §25.1.3 и связанные B-контракты (в частности B8/B15), а также контракты Stage 6 и Stage 7.
9. Все применимые ADR, repository instructions (`AGENTS.md` и аналоги), package scripts и тестовые соглашения.
10. Предыдущие Stage 7 task documents, если они содержат нормативные детали persistence/journal/recovery.

Проверяй файлы из GitHub на актуальной ветке, а не полагайся только на локальные копии/этот документ.

### 2.1. Приоритет источников

При конфликте:
1. последнее явное решение владельца;
2. утверждённое первичное ТЗ/ADR;
3. фактический код и тесты на проверяемом HEAD;
4. свежие audit/evidence документы;
5. исторические отчёты и сообщения.

Не переписывай требования молча. Не превращай PROPOSED в ACCEPTED. Если обнаружено противоречие, найди безопасное решение в пределах уже принятого контракта; только реальное owner-only решение отмечай как blocker.

---

## 3. Текущие findings и точный целевой объём

Все четыре finding открыты в исходном audit ledger на момент подготовки. Перепроверь статус на live GitHub перед началом.

### AUD-006 — 22 Stage 7 canonical Action ID без handler-ов (P3, OPEN)

В аудите Stage 6 зафиксированы следующие 22 ID без явной регистрации handler-а:

1. `action.activity-log.event.open`
2. `action.activity-log.rotate`
3. `action.category.export`
4. `action.export.cancel`
5. `action.import.background`
6. `action.import.bundle`
7. `action.import.cancel`
8. `action.import.choose-entries`
9. `action.import.commit`
10. `action.import.inspect`
11. `action.import.resolve-conflict`
12. `action.library.open.activity-log`
13. `action.migration.run`
14. `action.object.export`
15. `action.object.version.restore`
16. `action.object.versions.open`
17. `action.operation.redo`
18. `action.operation.report.copy`
19. `action.operation.report.open`
20. `action.operation.undo`
21. `action.selection.export`
22. `action.trash.empty`

Это не задача «добавить 22 пустых reg()». Для каждого ID проверь canonical definition, profile, arguments, minStage, availability, продуктовый контракт, связанные use cases, repository capabilities и реальный ожидаемый результат.

Для каждого действия добейся одного из двух корректных исходов:
- действие действительно реализовано end-to-end: canonical registry → registered handler → validation/permissions → use case → repository/persistence (если mutation) → typed outcome → UI refresh only after durable success → regression test;
- либо действие по утверждённому контракту действительно недоступно в текущем продукте: корректно disabled/hidden с точной причиной и без ложного успеха. Не маскируй отсутствие обязательной функции как завершение.

Для этого задания цель — реализовать все 22 действия, если требуемые контракты и зависимости существуют в утверждённой спецификации. Если конкретное действие не имеет достаточного продукта-контракта или требует owner-only решения, не выдумывай семантику: оставь его безопасно недоступным и подробно обоснуй residual. Не блокируй этим независимые действия.

### AUD-007 — пять Stage 6 placeholder handlers (P2, OPEN)

Обнаруженные ID:

- `action.filter.open`
- `action.filter.set`
- `action.editor.validation.toggle-details`
- `action.preview.scale.set`
- `action.diagnostics.copy-report`

На исходном HEAD эти handlers возвращали предупреждение «not implemented» / «not assembled», но из-за наличия регистрации команды могли выглядеть доступными.

Требования:
- реализовать их в соответствии с продуктовой спецификацией и текущими UI/controller contracts;
- обеспечить реальное изменение состояния/поведение, а не только toast или изменение текста;
- корректно валидировать аргументы, сохранять состояние там, где это предусмотрено контрактом, и обновлять UI;
- добавить тесты реального поведения и ошибочных/граничных сценариев;
- если какой-либо контракт объективно отсутствует, безопасно сделать команду unavailable/hidden через штатный механизм availability, удалить misleading placeholder handler и записать причину. Не оставлять активную команду с фиктивной реализацией.

### AUD-008 — Activity Log подключён к volatile diagnostics вместо durable ActivityEvent (P2, OPEN)

Исходное расхождение:
- `action.activity-log.filter` работал с `activityLog.list().length`;
- `action.activity-log.clear` очищал in-memory `ActivityLog`, пересоздаваемый при старте;
- долговременные события существуют в `LibraryRepository.listActivity()` / `LibrarySnapshot.activityEvents`;
- текущий UI не управлял durable history.

Требования:
- разделить два понятия и не смешивать их:
  1. **Activity History** — пользовательская история операций, durable, основанная на `ActivityEvent`;
  2. **Diagnostics Log** — техническая диагностическая информация, ограниченный in-memory буфер, если именно это предусмотрено текущей архитектурой.
- Activity Log UI должен читать durable Activity History из repository/session, а не из diagnostics buffer.
- реализовать фильтрацию по поддерживаемым полям/типам/результатам/времени, поиск/открытие события, очистку/retention/rotation только в рамках точного продуктового контракта.
- определить точную семантику Clear vs Rotate: Clear не должен случайно удалять пользовательские объекты, категории, избранное, Trash или operation recovery data; Rotate должна быть bounded/atomic и не терять незавершённые операции.
- если контракт различает удаление истории и ротацию, сохранить это различие.
- после clear/rotate результат должен быть durable, переживать reload и подтверждаться readback.
- событие об операции очистки/ротации не должно приводить к бесконечной самогенерации. Определи и протестируй безопасную политику аудита этих meta-операций.
- не помещать секреты, приватные данные заметок или содержимое пользовательского vault в ActivityEvent.
- diagnostics buffer не должен выдаваться за Activity History.
- добавить unit, integration и reload/readback tests.

### AUD-009 — user-level Undo/Redo и object version restore отсутствуют (P2, OPEN)

Исходное состояние:
- `OperationJournal` хранит operation intent/progress для crash recovery, но не пользовательский undo stack;
- `LibraryRepository` не предоставляет полноценный undo/redo;
- `ActivityEvent` хранит hashes/undoRef, но не прежний payload;
- не найдено durable version snapshot store/restore use case;
- связанные canonical actions не wired.

Нужно спроектировать и реализовать durable, bounded, расширяемую модель:
- Undo/Redo для подтверждённых обратимых операций библиотеки;
- история версий объектов и восстановление выбранной версии;
- сохранение истории через reload/restart;
- защита от stale writes через revision/generation/CAS;
- корректная работа с concurrent/external mutations;
- recovery после прерывания процесса;
- явные ограничения и retention/size budgets;
- изоляция Palette и Background;
- безопасная обработка ссылок на категории/обложки/зависимые записи;
- typed outcomes и понятные причины отказа;
- отсутствие ложного success и частично применённых операций.

Не считай crash-recovery journal эквивалентом user Undo/Redo. Не считай hash/undoRef эквивалентом сохранённого snapshot.

---

## 4. Архитектурные требования к решению

### 4.1. Принципы

- Сначала следуй уже существующим architectural boundaries и conventions; не переписывай приложение целиком.
- Единый источник истины для action definitions, handler registration, availability, outcomes и persistence contracts.
- UI не должен напрямую обращаться к низкоуровневому storage или обходить use cases/repository.
- Бизнес-логика должна тестироваться без реального Obsidian DOM.
- Host-specific file dialogs и platform APIs остаются за адаптерами.
- Используй строгую типизацию, discriminated unions и явные error/outcome types.
- Не использовать `any`, небезопасные type assertions без обоснования, подавление TypeScript/ESLint, фиктивные no-op, тесты вида `expect(true).toBe(true)`.
- Не добавлять зависимость, если текущие API и архитектура позволяют решить задачу без неё.
- Не создавать универсальный event sourcing framework, generic workflow engine или абстракции «на будущее», если для текущего контракта достаточно компактной модели.
- Модули должны быть небольшими по ответственности, но не дробить короткую логику на десятки файлов.
- Обеспечить возможность добавлять новые типы reversible operations без переписывания всей подсистемы.

### 4.2. Undo/Redo и versions: ожидаемая модель

До реализации сравни текущую модель с продуктовым контрактом и выбери самый простой надёжный вариант. Рассмотри:
- durable operation history / command records;
- version snapshots только для операций/объектов, где restore действительно требуется;
- stable operation IDs и idempotency keys;
- before/after revision и content hash;
- ссылки на snapshots вместо дублирования больших payloads;
- bounded retention: лимиты по числу версий/объёму/возрасту, если их можно безопасно определить из спецификации;
- атомарную запись операции и связанных snapshot/history records;
- undo/redo как новую durable mutation с проверкой ожидаемой revision, а не откат произвольного старого snapshot поверх более новых изменений;
- redo stack invalidation при новой несовместимой mutation;
- восстановление старой версии как новая версия текущего объекта, не разрушая историю;
- per-object isolation и безопасную ссылочную целостность.

Не выбирай числовые лимиты произвольно, если первичная спецификация их не задаёт. Если нужен новый продуктовый лимит, выбери консервативный технический default только если он обратим и не влияет на обещания пользователю; обоснуй в ADR/decision log. Если решение меняет пользовательский контракт или приводит к потере истории — зафиксируй как owner decision, не выполняй молча.

### 4.3. Сохранность и конкурентность

- Все durable mutations используют существующий persistence adapter/repository boundary.
- Соблюдай сериализацию writes, generation/revision/CAS и stale snapshot rejection.
- Undo/Redo/version restore обязаны проходить тот же durable write/readback путь, что и обычные mutations.
- При write failure, readback mismatch, stale revision, invalid snapshot или interrupted operation — fail closed; не сообщать success.
- Ошибка должна сохранять исходную корректную версию и давать возможность безопасного retry/recovery.
- Recovery journal и user history должны иметь разные роли и не конфликтовать.
- Миграции должны быть последовательными, идемпотентными и backward-compatible в пределах поддерживаемой схемы.
- Future/unknown required schema нельзя перезаписывать старым кодом.
- Сохраняй unrelated root fields; тестируй на fixtures. Не открывай и не меняй реальный `data.json`.

### 4.4. Palette / Background

- Это независимые сущности, типы записей, категории, операции и history ownership.
- Никакой import/export, undo/redo, restore, category operation или selection не должен смешивать типы.
- Не вводить общую сущность Theme/Light/Dark.
- Сохраняй существующие stable IDs и совместимость форматов.

---

## 5. План реализации — выполнять последовательно и без добровольных остановок

### Batch 0 — baseline и safety
1. Прочитай документы из §2.
2. Проверь доступные ветки, HEAD, PR, CI, status и текущий clean/dirty state репозитория.
3. Подтверди, что исходный Stage 7 branch и указанный HEAD совпадают с актуальными данными; если нет — используй фактический HEAD и запиши расхождение.
4. Создай отдельную рабочую ветку от актуального Stage 7 implementation HEAD. Не работай прямо в исходной ветке.
5. Сохрани baseline SHA и baseline CI URL в execution log.
6. Проверь существующие тестовые команды и текущие результаты до изменения кода.

### Batch 1 — Action coverage map
Создай полную таблицу для 27 целевых команд (22 AUD-006 + 5 AUD-007):
- canonical ID;
- исходный status/handler;
- expected semantics из спецификации;
- actual handler/use case;
- аргументы и validation;
- durable/non-durable;
- typed outcome;
- UI state refresh;
- тесты;
- конечный статус.

Для 22 Stage 7 actions не ограничивайся добавлением регистрации. Проследи реальный путь и выяви underlying gaps. Сверь список с текущим canonical registry: если он изменился, документируй diff и не пропускай новые/переименованные IDs.

### Batch 2 — AUD-007: пять Stage 6 handlers
Реализуй пять действий или корректно сделай их unavailable по §3. Убедись, что availability не показывает пользователю команды, которые не выполняют обещанное.

### Batch 3 — AUD-008: durable Activity History
1. Определи существующие repository/session APIs и UI view/controller.
2. Подключи Activity History к durable ActivityEvent.
3. Реализуй filter/open/clear/rotate semantics по спецификации.
4. Раздели Activity History и Diagnostics Log.
5. Добавь persistence, reload/readback, failure, retention и idempotency tests.

### Batch 4 — AUD-009: Undo/Redo и versions
1. Подготовь короткий архитектурный decision record в `docs/architecture/decisions/` (или принятой папке ADR) для выбранной модели. Это внутреннее техническое решение; не меняй ADR-002.
2. Реализуй durable storage model, repository APIs и use cases.
3. Подключи action handlers и availability.
4. Реализуй version list/open/restore.
5. Реализуй undo/redo для всех операций, которые продуктовый контракт обозначает reversible.
6. Для необратимых/неподдерживаемых операций показывай точную недоступность; не притворяйся, что все операции обратимы.
7. Добавь atomicity, revision conflict, concurrent mutation, restart recovery, retention и failure tests.

### Batch 5 — оставшиеся 22 Stage 7 handlers
Реализуй все 22 действия с учётом зависимостей между import/export/migration/trash/activity/version/operation flows. Используй уже существующие Stage 7 use cases, не дублируй их. Новые use cases создавай только для отсутствующей функциональности.
Проверь, что:
- import inspect/preflight не мутирует библиотеку;
- import choose/resolve/commit/cancel имеет ясную state machine;
- commit не выполняется дважды при повторном вызове;
- cancel до commit не меняет durable data;
- export/copy создаёт полный и валидный результат либо явную ошибку, не оставляет ложный success;
- migration защищена от повторного запуска и неизвестной future schema;
- trash empty требует предусмотренного контрактом подтверждения и безопасно удаляет только записи корзины;
- selection export использует snapshot selection и корректно обрабатывает stale/missing records;
- Activity Log open/event open/rotate обращаются к durable Activity History;
- Undo/Redo/version restore используют durable snapshot model;
- все host file operations вызываются через существующий bridge/adapter и имеют cancel/error path.

### Batch 6 — regression, integration и full quality gate
- Добавь integration tests по основным полным user/action flows.
- Проверь отсутствие false-success для каждого mutation.
- Проверь write failure, readback failure, cancellation, stale revision, retry/idempotency, partial success и reload.
- Запусти targeted tests после каждого batch.
- После последней правки выполни полный quality gate из реальных package scripts.
- Не выдумывай команды. Если скрипта нет, используй реально доступную команду и объясни это.
- Проверь production build, TypeScript, lint, formatting и все тесты.
- Проверь GitHub Actions на exact final commit.

### Batch 7 — independent re-audit и документация
1. Повторно проверь все 27 действий по traceability map.
2. Перепроверь AUD-006…009 на exact final HEAD.
3. Обнови canonical findings ledger, stage 6 report, stage 7 report, master audit и evidence index.
4. Не меняй исторические Task 24–27 отчёты задним числом; добавляй dated addendum / Task 28.
5. Зафиксируй все residuals и host-only checks.
6. Проведи GitHub readback каждого изменённого документа и code branch/commit/CI.

---

## 6. Требования к тестированию

Тесты должны проверять поведение, а не наличие файла или регистрацию ради регистрации.

Минимальные группы:

### Action wiring
- каждый из 27 ID доступен только при корректном minStage/permissions/host;
- handler выполняет ожидаемое действие;
- неизвестный/недоступный handler не даёт false-success;
- invalid args → typed validation outcome;
- failure/cancel → корректный typed outcome;
- UI refresh только после подтверждённого результата.

### AUD-007
- open/set filters реально меняют состояние фильтра и список;
- фильтр переживает/не переживает reload согласно контракту;
- toggle-details меняет состояние панели подробностей;
- preview scale принимает только допустимые значения и обновляет preview;
- copy-report формирует полезный диагностический отчёт, копирует через поддерживаемый host bridge и не включает secrets/private vault content;
- недоступный clipboard → явная ошибка, не success.

### AUD-008
- события сохраняются в durable repository;
- list/filter/open работают после перезапуска на новой session;
- clear/rotate имеют отдельную проверяемую семантику;
- clear не затрагивает library objects/categories/favorites/trash/recovery journal;
- concurrent append vs clear/rotate не теряет события за пределами документированной политики;
- meta-events не создают бесконечную цепочку;
- diagnostics log остаётся отдельным.

### AUD-009
- undo/redo успешной reversible mutation;
- redo после undo;
- новая mutation инвалидирует несовместимую redo history;
- undo при stale revision конфликтует безопасно;
- restore object version создаёт новую revision и сохраняет старую историю;
- restore Palette не меняет Background и наоборот;
- восстановление category/cover/reference не оставляет dangling references;
- write failure/readback mismatch не подтверждает success;
- restart/reload сохраняет доступную историю;
- retention не удаляет snapshot, на который ссылается активная undo/redo/version record;
- interrupted operation восстанавливается безопасно.

### Import/export/migration/trash
- полный inspect → choose → resolve → commit flow;
- cancel до commit;
- повторный commit/idempotency;
- ZIP validation/security/size/depth constraints из исходной спецификации;
- export single object/category/selection/library;
- migration run idempotency, backup-before-migration, future schema fail-closed;
- empty trash безопасен и не удаляет данные вне корзины.

### Общие требования
- Unit tests для pure logic.
- Repository/adapter integration tests.
- Cross-session persistence/readback tests.
- Fault injection для host write/readback failure.
- Не выдавай mock file bridge за проверку реального Obsidian file picker.
- Не выдавай CI за Desktop/Android runtime.
- Не добавляй тесты, не соответствующие реальным сценариям.

---

## 7. Definition of Done

Задача считается технически завершённой только если выполнены все применимые пункты:

- [ ] Все 22 AUD-006 IDs имеют реальную корректную реализацию либо доказанно недоступны согласно утверждённому контракту; нет фиктивных активных handlers.
- [ ] Все 5 AUD-007 handlers реализованы либо корректно скрыты/disabled с обоснованным остатком.
- [ ] Activity History использует durable ActivityEvent; diagnostics log отделён.
- [ ] Clear/rotate/filter/open работают по документированному контракту и подтверждены readback.
- [ ] User Undo/Redo и object version restore реализованы для всех reversible flows из спецификации.
- [ ] Durable history/version snapshots корректно работают после reload/restart.
- [ ] Revision/CAS, idempotency, rollback/recovery и failure paths покрыты.
- [ ] Palette и Background остаются полностью независимыми.
- [ ] Action traceability map заполнена для всех 27 действий.
- [ ] Добавлены regression и integration tests, доказывающие реальное поведение.
- [ ] Typecheck/lint/format/tests/build прошли на exact final commit либо каждый неуспех объяснён как конкретный blocker.
- [ ] Matching GitHub Actions run привязан к exact final SHA.
- [ ] Нет незафиксированных изменений в рабочей ветке.
- [ ] Созданы/обновлены документы Task 28, execution log, evidence matrix и final report.
- [ ] Findings AUD-006…009 закрываются только при наличии кода + теста + exact commit/CI evidence. Если часть не выполнена, оставить PARTIAL/OPEN.
- [ ] GitHub readback подтверждает фактическую публикацию кода и документов.

**Не требуется для этой задачи:** реальный Obsidian Desktop/Android runtime, Android heap/CPU/performance measurements — они остаются HOST-ONLY / NOT VERIFIED / NOT MEASURED и не должны быть подменены mock tests. Не начинать Stage 8.

---

## 8. Документы и обязательное сохранение работы

Работай одновременно в двух репозиториях, но не смешивай их назначение:

- `MyFajr/2esds` — только исходный код, тесты, технические ADR/decision records и CI.
- `MyFajr/TZ` — ТЗ, execution log, evidence, audit reports, CURRENT_CONTEXT и итоговые отчёты.

В `MyFajr/TZ` используй отдельную рабочую ветку для Task 28. Не перезаписывай исторические отчёты Task 24–27.

### 8.1. Обязательные файлы Task 28

1. `2ESDS/STAGE_6_7_REMEDIATION/TASK_28_AUD_006_009_AUTONOMOUS_IMPLEMENTATION_AND_CLOSEOUT.md` — это ТЗ.
2. `2ESDS/STAGE_6_7_REMEDIATION/TASK_28_EXECUTION_LOG.md` — отдельная append-only заметка, в которой исполнитель фиксирует всю работу.
3. `2ESDS/STAGE_6_7_REMEDIATION/TASK_28_ACTION_TRACEABILITY_AND_EVIDENCE.md` — 27-action matrix, finding-to-fix mapping, test/CI evidence.
4. `2ESDS/STAGE_6_7_REMEDIATION/TASK_28_FINAL_REPORT.md` — итоговый отчёт, обновляется в конце.

Если для удобства нужны дополнительные ADR/диаграммы, добавляй только необходимые и связывай их из этих четырёх документов.

### 8.2. Правила Execution Log

Execution Log — отдельный рабочий журнал, не сводка для пользователя. Он append-only: старые записи не удалять и не переписывать; исправления добавлять новой записью с ссылкой на предыдущую.

Каждая запись содержит:
- дату/время UTC;
- номер checkpoint и batch;
- точный code repo, branch, HEAD SHA;
- точный docs repo, branch, HEAD SHA;
- что изучено/изменено (пути и символы);
- решение и почему выбран этот вариант;
- команды, фактический exit code и краткий результат;
- точные тесты/названия сценариев;
- CI run URL и SHA, если запускался;
- найденные дефекты и их root cause;
- блокеры и почему они реальные;
- оставшиеся READY tasks;
- следующий конкретный шаг;
- ссылки на связанные коммиты/PR/документы.

Не записывай секреты, токены, личные данные или содержимое пользовательских заметок.

### 8.3. События checkpoint

Сохраняй checkpoint:
- после baseline;
- после каждого Batch 1–6;
- после каждого существенного исправления, если дальше будет длинная серия;
- после создания/изменения архитектурного решения;
- после каждого code commit и CI;
- при обнаружении blocker;
- перед завершением/ограничением сессии;
- после публикации итоговых документов.

Не создавай пустые коммиты. При отсутствии изменений сообщи, что предыдущий checkpoint остаётся актуальным.

### 8.4. CURRENT_CONTEXT

После существенного завершения обнови `2ESDS/CURRENT_CONTEXT.md`:
- версия/дата;
- Task 28 status;
- code branch и exact HEAD;
- matching CI;
- статусы AUD-006…009 с evidence;
- остаточные host/device/performance checks;
- ссылки на Task 28 docs;
- следующий конкретный шаг.

Перед обновлением перечитай актуальный CURRENT_CONTEXT и сохраняй все действующие ограничения и исторические ссылки. После записи выполни GitHub readback. Не использовать устаревший blob SHA.

---

## 9. Коммиты, ветки и публикация

### Code repository
- Создай отдельную ветку от актуального Stage 7 implementation HEAD, например `work/aud-006-009-closure`.
- Не вноси изменения в исходную Stage 7 ветку.
- Делай осмысленные логические коммиты; не дроби каждую мелочь на отдельный commit.
- Не переписывай историю.
- Не сливай branch в default или существующие PR.
- Если CI обнаружил дефект — исправь и повтори проверки.
- После финального коммита проверь branch HEAD и matching CI.

### Documentation repository
- Используй отдельную ветку Task 28.
- Сохраняй execution log и evidence по ходу работы.
- Финальные документы и CURRENT_CONTEXT публикуй только после фактического readback.
- Не изменяй чужие файлы вне перечисленной области, кроме точечных обновлений canonical findings/master/evidence/context, необходимых для точной фиксации результата.

### Pull request
Можно подготовить draft PR из рабочей code branch в согласованную целевую ветку, если это помогает review. Не включай auto-merge и не выполняй merge. Укажи, что решение о merge остаётся владельцу.

---

## 10. Управление ошибками и продолжение после прерывания

Если инструмент/сессия/лимит прервали работу:
1. Немедленно сохрани последний достоверный checkpoint в Execution Log.
2. Зафиксируй текущий code HEAD и docs HEAD.
3. Укажи последний завершённый batch и первый незавершённый пункт.
4. Укажи точные результаты последних проверок.
5. Не заявляй, что работа продолжается в фоне.
6. В следующем сеансе сначала прочитай CURRENT_CONTEXT и Execution Log, проверь GitHub HEAD и продолжи с первой незавершённой READY-задачи.
7. Не повторяй завершённые действия без причины.

Если GitHub write/readback временно недоступен:
- продолжи независимые source changes и проверки, если доступ к code repo есть;
- локально сохрани документы, если среда это позволяет;
- в отчёте явно отметь NOT PUBLISHED;
- не придумывай commit SHA/ссылки.

Если тест падает:
- изучи полный релевантный контекст;
- определи, связан ли сбой с изменением;
- исправь регрессию;
- если базовый дефект существовал до твоей работы, запиши baseline evidence и не маскируй его;
- не удаляй/ослабляй тест ради зелёного CI.

---

## 11. Итоговый отчёт

Финальный отчёт должен кратко, но доказательно сообщать:

- статус каждого AUD-006…009: CLOSED / PARTIAL / OPEN и почему;
- что реально реализовано;
- список 27 action IDs: implemented / disabled / blocked;
- архитектурное решение для Undo/Redo/version history;
- точные code branch + final commit SHA + compare/PR URL;
- точный docs branch + final commit SHA;
- exact matching CI run;
- реальные команды и результаты;
- тестовые файлы и сценарии;
- изменения схемы и migration compatibility;
- остаточные host/device/performance checks;
- известные ограничения и следующий шаг;
- ссылки на Execution Log, Evidence Matrix, Master Audit и CURRENT_CONTEXT.

Не заявляй OWNER ACCEPTANCE: это решение владельца. Не называй Stage 6 полностью PASS, если остались незакрытые условия. Не называй Desktop/Android runtime проверенными по mock/CI.

---

## 12. Финальная инструкция исполнителю

Начни с Batch 0 прямо сейчас. После проверки baseline приступай к Batch 1 и выполняй всю READY-очередь без ожидания нового сообщения владельца. Не возвращайся с одним только планом или списком рекомендаций. Самостоятельно выбери надёжное и расширяемое решение, реализуй его, проверь, исправь ошибки, зафиксируй коммитами, обнови документы и опубликуй доказательства.

Если вся работа не помещается в одну сессию, оставь точный checkpoint в GitHub и продолжай в следующей сессии. Остановка допустима только после полного Definition of Done либо при доказанном внешнем blocker, когда все независимые READY-задачи выполнены.

**Главное правило:** никакого фиктивного прогресса. Только реальный код, реальные тесты, точные SHA, проверенный CI и честно обозначенные остатки.
