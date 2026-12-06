# Stage 7 — остаточная работа, непрерывное закрытие критериев и итоговый аудит Stage 1–7

**Тип документа:** обязательное техническое задание на продолжение существующей разработки  
**Дата:** 6 декабря 2026  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Репозиторий документации:** https://github.com/MyFajr/TZ  
**Рабочая ветка Stage 7:** \`feature/stage-7-persistence\`  
**Статус Stage 7:** IN PROGRESS; owner acceptance PENDING  
**Stage 8:** NOT STARTED / OUT OF SCOPE

---

## 0. Подтверждённая исходная точка

На момент подготовки задания live GitHub был проверен:

- Рабочая ветка: \`MyFajr/2esds:feature/stage-7-persistence\`.
- Актуальный HEAD: \`a107757755cea4372f4628e0ad33f0e70cb661e5\`.
- Точная CI-сборка для этого HEAD: [CI #595 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47661049397). Зафиксированный результат: TypeScript, ESLint, Prettier, 42 test files / 290 tests, Production Build.
- Сравнение от коммита, на котором прервалась предыдущая работа, \`45c95568cf035e028419553a747fb0863acdbc80\`, до актуального HEAD: 27 commits ahead / 0 behind.
- На \`45c9556\` запуск [CI #570](https://github.com/MyFajr/2esds/actions/runs/47659303098) завершился FAILURE. Этот SHA — историческая точка прерывания, а не актуальная база для новых изменений.
- Последний коммит актуальной ветки: [a107757](https://github.com/MyFajr/2esds/commit/a107757755cea4372f4628e0ad33f0e70cb661e5). Его изменение уточняет расчёт raw-buffer/resource budgets ZIP-кодека; это не подтверждение измеренной Android heap usage.

**Обязательное правило:** до любых изменений повторно запросить live HEAD, историю после него, соответствующий CI и все актуальные отчёты. Если ветка уже продвинулась, использовать фактический новый HEAD. Никогда не откатываться к \`45c9556\`, не сбрасывать существующую ветку и не переписывать историю.

Текущая сводка утверждает, что в последнем цикле реализованы persistence envelope v2, SHA-256 generation integrity, сериализованные записи, expected-generation checks/readback, полные Palette/Background payloads, preferences, Trash, activity, import provenance/content hashes, journaled ZIP import с rollback, двухфазное восстановление backup, fail-closed external-change session, ZIP STORE/DEFLATE, per-record SHA-256, вложенная навигация и bounded sequential processing. **Это список проверяемых утверждений, а не разрешение считать требования закрытыми без проверки исходников, реальных путей вызова и тестов.**

Источники, обязательные к повторному чтению:

1. [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md).
2. [Исходное задание Stage 7 — 01](./01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION.md).
3. [Recursive gap closure — 02](./02_STAGE_7_CONTINUATION_RECURSIVE_GAP_CLOSURE.md).
4. [Continuous execution — 03](./03_STAGE_7_CONTINUOUS_EXECUTION_NO_IDLE_STOP.md).
5. [Последнее предыдущее задание серии — 23](./23_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI180_AUTONOMOUS_GAP_CLOSURE.md).
6. [Каноническая продуктовая спецификация Stage 5–7](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md), прежде всего Part VII §§18–23, §33 и §37.
7. Репозиторные правила \`AGENTS.md\`, ADR-001, ADR-002, package scripts, действующие типы/валидаторы, все Stage 7 source/tests.
8. [Предыдущий Stage 7 recursive report](./EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md).
9. [Предыдущий полный аудит Stage 7](./EXTERNAL_AUDIT/GROK_STAGE_7_FULL_AUDIT_2026-12-06.md).
10. [Предыдущий аудит Stage 1–7](../INTEGRATION_AUDIT/STAGE_1_7_REAUDIT_2026-12-06.md).

Старые отчёты являются историческими доказательствами на указанных в них SHA. Не копировать из них старые статусы в текущий отчёт без повторной проверки. В частности, предыдущий recursive report заканчивается более ранним checkpoint; его необходимо синхронизировать с актуальной веткой.

---

## 1. Цель и порядок выполнения

Выполнить один непрерывный рабочий цикл из двух последовательных частей:

### Часть A — довести Stage 7

Продолжить именно существующую ветку \`feature/stage-7-persistence\`. Проверить оставшиеся требования Stage 7.1–7.7, устранить все воспроизводимые дефекты, которые находятся в пределах разрешённой работы, добавить regression tests, выполнить полный доступный quality gate и обновить доказательства.

### Часть B — провести свежий аудит Stage 1–7

Только после закрытия технически доступных требований Stage 7 провести повторный сквозной аудит этапов 1, 2, 3, 4, 5, 6 и 7 на актуальных источниках и ветках. Предыдущий аудит использовать как baseline, но не как замену новой проверке.

- В Stage 1–6 выполнять аудит, проверку и фиксацию дефектов. Не переписывать их исходники и не исправлять их отдельные дефекты в этом задании.
- Изменения Stage 7 и минимальные интеграционные изменения, без которых Stage 7 невозможно корректно использовать через уже существующие Stage 6 contracts, разрешены.
- Все найденные дефекты, включая дефекты Stage 1–6, записывать в отдельный GitHub-файл: [STAGE_1_7_FINAL_AUDIT_FINDINGS.md](../INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md).
- Никаких действий Stage 8.

**Это задание является явным разрешением продолжить остаточную работу Stage 7 и выполнить read-only аудит Stage 1–7. Оно не является разрешением начинать разработку Stage 1–6 заново или выполнять Stage 8.**

---

## 2. Границы разрешений и неизменяемые ограничения

### Разрешено

- Изменять исходный код и тесты только в пределах Stage 7.
- Делать минимальные, документированные integration fixes в Stage 6 boundary, только если они необходимы для реального end-to-end Stage 7 flow и не меняют принятый контракт Stage 6.
- Продолжать работу в существующей ветке \`feature/stage-7-persistence\`.
- Добавлять regression tests и обновлять Stage 7 техническую документацию, report, context и changelog.
- Публиковать findings аудита Stage 1–7 в отдельный файл репозитория TZ.

### Запрещено

- Не менять утверждённые 30 Semantic IDs, их определения и пять смысловых групп.
- Не смешивать Palette и Background: отдельные сущности, схемы, валидаторы, категории, payloads, действия и экспорт/импорт.
- Не вводить Light/Dark варианты и не привязывать оформление к теме Obsidian, Android, ОС или телефона.
- Не задавать фоны ячеек, строк или колонок таблиц.
- Не реализовывать 32 декоративных Callout.
- Не использовать \`:::\` как синтаксис 2ESDS.
- ADR-002 остаётся PROPOSED, пока владелец отдельно не примет его. Не создавать production parser, новый note syntax или полноценные CM6 semantic decorations.
- Не менять unrelated features и принятые UI/product contracts.
- Не добавлять зависимости, менять lockfile, добавлять/вендорить ZIP/compression library или менять package policy без отдельного разрешения владельца. Текущую ZIP-реализацию сначала проверить; не обходить это ограничение самовольным добавлением зависимости.
- Не делать PR, merge, release, публикацию production build или изменение default branch/main. Не менять другие Stage branches.
- Не выполнять reset, force-push, rebase или переписывание существующей истории.
- Не открывать и не изменять реальный vault, пользовательскую папку плагина, \`data.json\`, заметки, настройки Obsidian или другие пользовательские данные. Использовать только fixtures, mock adapters и изолированные test profiles.
- Не заявлять, что Desktop/Android runtime, Android heap, accessibility или performance проверены, если нет фактических результатов на соответствующей среде.
- Не объявлять Stage 7 owner-accepted: окончательная приёмка принадлежит владельцу.

---

## 3. Source-first intake перед продолжением

Выполнить и зафиксировать в evidence ledger:

1. Проверить live HEAD ветки Stage 7, родителей коммитов и полный diff после предыдущего доказанного checkpoint.
2. Проверить, что CI #595 относится именно к \`a107757755cea4372f4628e0ad33f0e70cb661e5\`; получить run summary, jobs и фактические результаты. Проверить также исторический CI #570, чтобы не потерять контекст первоначальной ошибки, но не переносить старые ошибки на новый HEAD без воспроизведения.
3. Прочитать актуальные \`AGENTS.md\`, ADR-001, ADR-002, Stage 5–7 product specification, Stage 7 tasks 01–23, package scripts, типы, валидаторы, repository/storage ports, composition root, Obsidian adapters, actions, тесты и ZIP dependency research.
4. Пройти реальные пути данных: UI/action → application/use case → repository/session → storage adapter → host persistence → reload/readback; для импорта и восстановления пройти полный обратный путь.
5. Сверить текущую реализацию с утверждениями из CURRENT_CONTEXT checkpoint 9.76. Если код/тесты не подтверждают утверждение — пометить его PARTIAL или NOT VERIFIED.
6. Составить traceability matrix: точный clause → source path/symbol → UI/action path → test → actual result → commit SHA → exact CI run → residual.
7. Не повторять уже доказанные проверки без нового основания. Но не переносить PASS со старого HEAD на новый код автоматически.

Если обнаружена неоднозначность в утверждённом решении или запрет на операцию — записать её как BLOCKED и продолжить независимую READY-работу. Не выдумывать продуктовые решения.

---

## 4. Обязательное закрытие Stage 7.1–7.7

### 7.1 — Final persistent schema и совместимость

Проверить и довести до канонического контракта:

- Полные типизированные Palette и Background records с соответствующими полными валидируемыми payloads. Не заменять payload ссылкой, mock/demo объектом или неполным набором полей.
- Отдельные категории с обязательным owner kind; объект не может попасть в категорию другого типа.
- Versioned persistence envelope и schema version.
- Полный набор library preferences.
- Content hashes, import provenance, package identity/version, реальные created/updated/last-used/last-applied timestamps.
- Полноценные Trash records: исходный объект/тип, категория и ссылки, время помещения в корзину, данные для безопасного восстановления и отдельный permanent-delete path.
- Durable activity events и recents с типом события и временной меткой.
- Generation/revision metadata, operation journal и recovery metadata, если они нужны принятой модели persistence.
- Правила nullability, defaults, ordering, stable IDs, unknown optional fields, compatibility и validation errors.

Не терять неизвестные optional fields при read-modify-write, если контракт адаптера требует их сохранения. Неизвестную более новую обязательную schema не переписывать старой версией. Не создавать фиктивные timestamps.

**Проверки:** валидные и невалидные схемы; пустая библиотека; неизвестные optional fields на уровне record и root envelope; future schema; отсутствующие и повреждённые поля; duplicate IDs; битые category/cover links; round-trip сериализации без потери данных.

**Выходное доказательство:** версия схемы, документ совместимости, миграционный план, tests с точными именами и результаты.

### 7.2 — Repository, storage и durable writes

Проверить end-to-end:

- Единственную границу repository/storage; UI и action handlers не вызывают низкоуровневый storage напрямую.
- Production Obsidian adapter использует поддерживаемый host API и не вводит Node/Electron/fs зависимости в Android runtime.
- Сериализацию конкурентных записей, expected-generation/revision checks, stale snapshot rejection и защиту от lost updates.
- Поведение при двух одновременных sessions/instances и внешнем изменении сохранённых данных.
- Сначала durable commit, затем success UI. Не возвращать SUCCESS при no-op, отсутствующем handler или неподтверждённом save.
- При host save error — отсутствие ложного успеха, восстановление последнего подтверждённого состояния, корректный error result и согласование каталога с durable state.
- Readback сохранённого envelope и восстановление после reload/startup.
- Fail-closed поведение при corrupt/unreadable state и при неопределённом результате записи.
- Сохранение unrelated root-level fields plugin data envelope. Сам реальный \`data.json\` не открывать и не менять; проверять это fixture tests.

**Критический критерий:** наличие in-memory rollback или очереди одной session само по себе не доказывает durable atomicity на host storage. Нужен воспроизводимый тест протокола generation/revision/readback/rollback, достаточный для фактической границы используемого API.

**Проверки:** fault injection до/во время/после записи; конкурирующие операции; stale generation; reload; corrupt payload; readback mismatch; failed save; сохранение предыдущей рабочей генерации.

### 7.3 — CRUD, категории, Trash и references

Для Palette, Background и Category проверить отдельно и end-to-end:

- Create, list/read/detail, update разрешённых полей, duplicate/copy с новым стабильным ID.
- Сохранение stable ID при обычном update; same name само по себе не означает duplicate.
- Move item только в категорию соответствующего типа.
- Category create/rename/reorder/merge с preview и явным disposition содержимого.
- Удаление категории с явным решением для её объектов, без скрытого удаления.
- Reversible trash/restore/permanent delete для объектов и категорий.
- Сохранение категории, cover references, порядка, счётчиков, timestamps и владельца при move/merge/delete/restore.
- Безопасные bulk операции в пределах одного типа.
- Typed OperationReport с per-item success/failure/skipped, включая частичные отказы.

После любой ошибки предыдущая валидная генерация должна оставаться доступной. Нельзя сообщать об успешном выполнении операции, которая только обновила UI state или in-memory object.

### 7.4 — Favorites, recents, preferences и activity

Проверить:

- Раздельное сохранение favorites Palette и Background.
- Persisted preferences и восстановление после reload/restart.
- Достоверные recent events: open, apply/use и другие event types должны различаться.
- Реальные timestamps без подстановки текущего времени для неизвестного исторического события.
- Durable activity history, её retention/clear semantics и связь с library state.
- Очистка истории не удаляет объекты, favorites, категории или Trash.
- Правильную сортировку, ограничение объёма истории, восстановление после перезапуска и изоляцию типов.

### 7.5 — Import/export, ZIP, целостность и безопасность

Проверить весь пользовательский сценарий, а не только ZIP utility:

**Форматы и типы**
- Отдельный single Palette, single Background, typed set/category, выбранные объекты и полный library export/import.
- Manifest — отдельная versioned metadata entity, никогда не Palette/Background payload.
- Каждый объект идёт только в соответствующий validator.
- Экспорт и импорт никогда не смешивают Palette и Background.
- Manifest содержит обязательные schema/type/id/path/size/hash/package provenance поля по канонической спецификации.

**Preflight и конфликты**
- До записи выполняется полный preflight/dry-run и preview.
- Различать new, unchanged, duplicate, update, conflict, invalid, unsupported, suspicious и skipped.
- Проверять ID/hash/name conflicts. Same ID + same content hash по умолчанию unchanged/skip.
- Поддерживать skip, duplicate as new ID, update after field-level diff и replace только после отдельного явного подтверждения.
- Batch defaults разрешены, но per-item exceptions обязательны.
- Категория может быть сохранена, снята или заменена только на категорию того же типа.
- Нельзя молча перезаписывать или удалять существующие записи.

**ZIP integrity и безопасность**
- SHA-256 для package/record integrity по утверждённому формату; CRC32 использовать как checksum случайного повреждения, не как замену SHA-256.
- Согласованность Central Directory / Local File Header, offsets, sizes, flags, compression method, CRC и фактических byte counts.
- Защита от Zip Slip/path traversal, absolute paths, drive/UNC prefixes, duplicate paths, overlaps, symlinks и special entries.
- Корректная обработка UTF-8 names, corrupted entries, encrypted/multivolume archives и unsupported compression methods.
- Не извлекать произвольные entries в пользовательскую файловую систему; не выполнять содержимое архива.
- Ошибка повреждённого отдельного объекта может быть локальной, если manifest/central directory остаются достоверными. Повреждённая структура, не позволяющая определить набор объектов, блокирует весь пакет до записи.

**Жёсткие ZIP limits из канонической спецификации**
- Каждый ZIP — не более 50 MiB.
- Общий фактически распакованный бюджет всего дерева — не более 150 MiB.
- Не более 10 000 файловых entries во всём дереве.
- Максимальная глубина — 3 архива, включая исходный ZIP.
- Бюджеты общие по всему дереву вложенных архивов, не сбрасываются на каждом уровне.
- Размер проверять по реально прочитанным/распакованным байтам.
- Нельзя вводить отдельный per-Palette/per-Background payload limit: такого лимита в канонической спецификации нет.
- Для действующих числовых limits нужны boundary tests на точном значении и превышении на 1 byte/entry/level, где применимо; проверить импорт и экспорт.
- Дополнительные внутренние ограничения реализации, включая per-entry/retained nested payload buffers, проверить на соответствие канонической ZIP policy и документировать. Не изменять утверждённые лимиты самовольно.

**Bounded processing и UX**
- Последовательная/порционная обработка с контролем памяти и CPU, без одновременного удержания всех распакованных payloads.
- Progress, cancel, cleanup и корректное освобождение ресурсов.
- Экспорт валидируется целиком, фактический размер проверяется до выдачи файла. Неполный файл не считается успешным экспортом.
- Операция поддерживает per-object atomicity, durable operation journal, idempotent retry по operation ID и итоговый отчёт с per-object outcomes.
- Interrupted import должен безопасно восстанавливаться после reload: восстановить pre-import state либо безопасно продолжить сохранённое намерение по определённому контракту; неоднозначное состояние блокирует мутации, а не угадывается.

**Host boundary:** mocked file bridge tests не являются доказательством работы настоящего Obsidian Desktop/Android file picker/download. Такое runtime состояние указывать отдельно как NOT VERIFIED, если нет фактической проверки.

### 7.6 — Backup и restore

Проверить библиотечный backup/restore по §22:

- Backup содержит только данные библиотеки 2ESDS: typed Palette/Background records, categories, preferences, Trash и предусмотренные контрактом activity/history.
- Не копировать весь \`data.json\`, Obsidian settings, notes, secrets или unrelated user data.
- Manifest, schema markers, sizes и SHA-256 присутствуют и проверяются.
- До изменения показать restore plan: added, updated, replaced, preserved, skipped.
- Полный restore выполняется в isolated staging и затем одной durable generation switch или доказанным эквивалентом.
- До проверки новой generation прежняя генерация остаётся recovery point.
- При ошибке staging, validation, write, readback или restart прежняя библиотека остаётся активной.
- Cancel до commit не меняет данные; critical commit нельзя прервать посередине с частично изменённым состоянием.
- Recovery point удаляется только после полной проверки восстановленной генерации.

**Проверки:** backup→restore round-trip; corrupt backup; invalid manifest/hash; restore cancellation; host-save failure; crash/fault injection на каждой границе; readback failure; recovery-point сохранение и фактическое потребление после restart.

### 7.7 — Migrations, журнал и recovery

Проверить:

- Явные version markers и последовательную миграцию только между известными версиями.
- Идемпотентность или надёжное распознавание уже выполненной миграции.
- Backup-before-migration и проверенный recovery point до изменения старого формата.
- Future/unknown newer schema не перезаписывается более старым кодом.
- Ошибка миграции оставляет прежние данные доступными.
- Migration commit на durable storage boundary, а не только in-memory transformation.
- Operation journal сохраняет тип операции, idempotency key, intent/payload reference, generation/revision, per-object outcome и восстановление после reload — в объёме утверждённого контракта.
- Interrupted import/restore/migration не приводит к ложному success и не включает normal mutation при неопределённом состоянии.

**Migration test matrix:** все известные версии; v0/v1 и текущая версия; malformed/corrupt/partial data; unknown optional/required fields; duplicate IDs; broken references; hash mismatch; stale generation; concurrent write; interrupted migration; failed backup; failed durable commit; restart/readback. Не тестировать на реальном пользовательском профиле.

---

## 5. Stage 7 — доказательная матрица и критерии технического закрытия

Для каждого отдельного требования 7.1–7.7 должна быть строка в evidence matrix. Обязательные поля:

1. Clause ID и точный пункт product specification.
2. Требуемое поведение и фактический результат.
3. Source path + symbol/type/function.
4. Реальный зарегистрированный Action ID / user reachable flow, если применимо.
5. Persistence/readback/restart/failure/recovery behavior.
6. Exact test file и test name, что именно этот тест доказывает.
7. Команда и результат выполнения.
8. Implementation commit SHA.
9. Exact matching GitHub Actions run URL и его conclusion.
10. Статус и residual/next action.

Использовать статусы:
- VERIFIED — требование подтверждено кодом, реальным путём вызова и достаточным тестом.
- PARTIAL — поведение есть, но не покрывает весь контракт.
- NOT VERIFIED — доказательства отсутствуют или тест не выполнялся.
- BLOCKED — требуется недоступное разрешение/решение/ресурс; указать конкретный.
- HOST-ONLY — требуется реальная Obsidian/Desktop/Android среда.
- NOT MEASURED — измерение производительности/heap не проводилось.
- NOT APPLICABLE — только с аргументированным обоснованием и ссылкой на спецификацию.

Не использовать CI SUCCESS, test count, присутствие класса или регистрацию action как единственное доказательство полного поведения. Не оставлять PARTIAL без конкретного остатка.

**Stage 7 technical closure допускается только когда:**
- Каждое требование 7.1–7.7 трассировано.
- Все feasible/in-scope READY gaps закрыты и regression-tested.
- Нет известных открытых P0/P1 data-integrity/security blockers.
- Import/export/backup/restore/migration recovery имеют доказанные тестовые сценарии.
- Полный доступный quality gate успешно завершён.
- CI SUCCESS относится к точному финальному implementation HEAD.
- Отчёт и контекст обновлены и перечитаны с GitHub.
- Любой HOST-ONLY/owner-only residual честно выделен, без ложного PASS.

Техническое закрытие Stage 7 не равно owner acceptance. В отчёте оставить **OWNER ACCEPTANCE: PENDING**, пока владелец явно не примет результат.

---

## 6. После Stage 7 — новый аудит всех этапов 1–7

Аудит начинать после технического закрытия Stage 7. Это отдельная read-only проверка всех этапов. Актуальные branches/PR/HEAD/CI проверять заново непосредственно перед выводом. Старые отчёты и их SHA — только история.

### Stage 1 — Foundation

Проверить базовую структуру репозитория, modular monolith boundaries, package/toolchain scripts, strict TypeScript, lint/format/test/build, CI, документацию и отсутствие запрещённых runtime dependencies. Проверить, что core не зависит от Obsidian/DOM/storage/UI, а adapters подключены через composition root. Сверить текущее состояние с первичным Stage 1 audit и commit history.

### Stage 2 — Semantic Classes

Проверить действующие contracts, registry, validators, semantic class mapping и совместимость с rendering layer.

Инварианты:
- Ровно 30 утверждённых Semantic IDs и 5 утверждённых смысловых групп.
- Определения и группы не изменены.
- Состояния ALLOWED / DISALLOWED / CONTEXTUAL / UNDECIDED применяются точно по матрице.
- UNDECIDED не повышаются автоматически до ALLOWED.
- Проверить актуальность ранее зафиксированной матрицы (32 ALLOWED, 12 DISALLOWED, 39 CONTEXTUAL, 352 UNDECIDED) по текущим исходникам, не принимать эти числа на веру без readback.

### Stage 3 — Effects / ADR-002

Проверить документацию effects, accepted decisions, contracts и реализацию только в пределах принятых ADR.

ADR-002 на текущей исходной точке PROPOSED. Не трактовать его как ACCEPTED, не создавать production parser, новый note syntax или full CM6 semantic decorations. Не использовать \`:::\` как синтаксис.

### Stage 4 — Rendering Engine

Проверить validators, Render Plan Builder, Palette Engine, Background Engine, Effect Runtime, StylingController, Reading View/Live Preview boundary, cleanup/lifecycle и scoped CSS.

Инварианты:
- Palette и Background применяются/снимаются независимо.
- Не создавать фиктивный placeholder second surface.
- Не добавлять table cell/row/column backgrounds.
- Не создавать глобальные theme overrides или утечки CSS.
- Не объявлять Desktop/Android runtime или performance PASS на основании unit tests/CI. Если среда не проверена — NOT VERIFIED / NOT MEASURED.

### Stage 5 — UX/UI и продуктовые контракты

Проверить актуальную принятую версию product specification, decision log, экранные/командные contracts, feedback/error states, accessibility requirements, selection/bulk operations, G-07 и G-11-C.

Точно различать:
- ACCEPTED;
- ACCEPT WITH CONDITIONS;
- PROPOSED;
- OPEN/BLOCKED;
- NOT VERIFIED.

Не закрывать условие только потому, что его упоминание есть в документе. Проверить актуальные owner decisions и evidence. Сохранить правило G-11-C: раздельные surface-specific capabilities, полный исходный Background plan, отдельные Render Plans и диагностика исключённых слоёв.

### Stage 6 — UI implementation

Провести action-by-action и user-flow audit всех 6.1–6.7 по действующей спецификации:

- Каждый зарегистрированный Action ID реально выполняет заявленную операцию; нет success-returning no-op/scaffold handlers.
- Доказать аргументы, cancellation, confirmation, typed outcomes, partial success и error handling.
- Проверить поиск, focus retention, selection/query snapshot, pagination, Select All/Invert и stale snapshot behavior.
- Проверить bulk operations, per-item failure isolation, Undo/Redo, editor reset/validation и unsaved changes.
- Проверить настоящую DOM virtualization, а не только pagination/registration flags.
- Проверить category/catalog screens, detail/editor flows, loading/empty/error/conflict/cancel/progress states.
- Проверить accessibility, touch behavior, workspace/leaf lifecycle, cleanup и реальные Desktop/Android flows там, где есть среда.
- Проверить integration с Stage 7 persistence: UI обновляется только после подтверждённого durable outcome.

Если требование не проверено — не называть его PASS. Никаких изменений Stage 6 кода в этой задаче: только findings.

### Stage 7 — Data / persistence / exchange

После исправлений повторно провести независимый аудит всех пунктов 7.1–7.7 по разделам 4–5 этого задания. Проверить, что ранее выявленные gaps действительно закрыты в исходниках и тестах, а не только переименованы/описаны в документации.

### Cross-stage integration

Проверить без слияния веток:

- Stage 2 semantic registry → Stage 4 validators/rendering contracts.
- Stage 4 independent Palette/Background engines → Stage 5 product/UI contracts.
- Stage 5/6 action and UI contracts → Stage 7 persistence/import/export/restore.
- Palette/Background type separation во всех слоях, включая ZIP, categories, trash, bulk actions и backups.
- Stable IDs, schema compatibility и сохранность исходных данных между этапами.
- Актуальные branch divergence, PR state, CI mapping и интеграционные конфликты.

Не merge-ить branches и не менять default branch. Сверка интеграции — read-only, кроме минимальных изменений Stage 7, необходимых для Stage 7.

---

## 7. Как фиксировать ошибки отдельным документом

Все findings аудита записывать в:

[2ESDS/INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md](../INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md)

Файл — отдельный реестр дефектов, не заменяющий полный recursive report и CURRENT_CONTEXT. Вносить туда только проверяемые проблемы; не дублировать общие комментарии и неподтверждённые предположения.

Для каждого finding обязательно:

- Уникальный ID: \`AUD-001\`, \`AUD-002\` и т. д.
- Stage / sub-stage / requirement ID.
- Severity: P0 (данные/безопасность/невосстановимая потеря), P1 (критический контракт или основной user flow), P2 (существенный функциональный/UX дефект), P3 (minor/documentation).
- Status: OPEN / FIXED-IN-STAGE-7 / BLOCKED / HOST-ONLY / NOT VERIFIED / ACCEPTED RISK — последний статус только если его можно подтвердить owner decision.
- Краткое точное описание фактического дефекта.
- Ожидаемое поведение и фактическое поведение.
- Точный воспроизводимый сценарий / шаги.
- Файл, symbol/function/Action ID и relevant lines/commit.
- Тест/CI/log/screenshot, подтверждающий проблему; если доказательства нет — указать это.
- Impact и затронутые типы данных/экраны/этапы.
- Предлагаемое исправление или необходимое owner/host решение.
- Зависимость/блокер.
- Связанный commit/PR/CI, когда найдено исправление.

Не исправлять Stage 1–6 в рамках этой задачи. Даже критические findings сначала полно и точно записать в отдельную заметку. Исключение — минимальная интеграционная правка, без которой невозможно завершить Stage 7; такую правку ограничить Stage 7 boundary и отдельно обосновать.

Для дефектов Stage 7:
- исправимые READY issues устранять в ходе части A;
- фиксировать finding и ссылку на фиксирующий commit;
- после фикса повторять targeted + regression tests;
- незакрытые/host-only findings оставлять OPEN/BLOCKED с доказательством.

---

## 8. Обязательный рекурсивный цикл — не останавливаться на промежуточном результате

После **каждого значимого события** — чтения кода, finding, исправления, теста, падения, commit, CI, отчёта, изменения схемы или нового residual — выполнить цикл заново:

1. Получить актуальный GitHub branch HEAD и последние commits.
2. Проверить точную CI run, относящуюся к текущему HEAD.
3. Повторно открыть относящиеся к finding пункты canonical spec и ADR.
4. Пересканировать **всю матрицу Stage 7.1–7.7**, а не только изменённый модуль.
5. При достижении части B — пересканировать Stage 1–7 и cross-stage requirements.
6. Для каждого residual определить статус READY / BLOCKED / HOST-ONLY / NOT VERIFIED / OUT OF SCOPE / NOT APPLICABLE и конкретную причину.
7. Создать очередь READY только из полезной, логичной, воспроизводимой, доступной и уже разрешённой работы.
8. Немедленно выполнить следующий полезный READY пункт. Не ждать новой инструкции владельца и не просить повторить уже выданное разрешение.
9. После исправления выполнить focused tests, regression suite и полный доступный quality gate по реальным scripts репозитория.
10. Проверить exact commit, branch readback и CI на том же SHA.
11. Обновить evidence ledger, recursive report, отдельный findings register и checkpoint.
12. Вернуться к шагу 1 и снова пересканировать очередь.

**Нельзя добровольно останавливаться**:
- после одного исправления;
- после одного подэтапа;
- после создания плана;
- после первого успешного CI;
- после публикации отчёта;
- при появлении одной BLOCKED задачи, пока есть независимые READY задачи;
- после сообщения о промежуточном результате.

Не выполнять фиктивные изменения «ради активности», не повторять неизменившиеся аудиты, не создавать искусственные волны.

Если одна задача зависит от владельца, физического устройства, недоступных credentials или внешнего решения, чётко пометить её и продолжить все остальные независимые READY пункты.

Когда READY действительно пуст, доказать это по каждой оставшейся PARTIAL/NOT VERIFIED строке. Указать, почему она BLOCKED, HOST-ONLY, OUT OF SCOPE или NOT APPLICABLE. Пустая READY очередь не означает owner acceptance.

### Если работа прервана платформой или инструментом

Не заявлять, что фоновая работа продолжается. Перед завершением активного запуска сохранить в GitHub:
- точный текущий HEAD;
- exact CI для этого HEAD или NOT YET AVAILABLE;
- завершённые действия и реальные проверки;
- список оставшихся READY задач;
- конкретный следующий шаг;
- ссылки на обновлённый report/context/findings.

При следующем запуске прочитать эти файлы и автоматически продолжить с первого READY пункта. Не перезапускать проект, не повторять закрытые проверки и не просить владельца пересылать то, что уже сохранено в GitHub.

---

## 9. Проверки и evidence

Перед каждым запуском сверять package scripts и инструкции репозитория. Не предполагать имена scripts, версии tools или наличие окружения.

После каждой существенной серии исправлений выполнить все применимые проверки:
- TypeScript/typecheck;
- ESLint/lint;
- Prettier/format check;
- unit tests;
- integration tests;
- persistence/repository contract tests;
- ZIP security/boundary tests;
- migration/restore/recovery fault-injection tests;
- production build;
- полный repository quality gate.

Для каждого результата фиксировать:
- точный commit SHA;
- точную команду;
- exit code / фактический итог;
- количество test files/tests, если runner это действительно сообщает;
- версию Node/package manager/runtime, когда применимо;
- CI run URL и SHA, который CI собрал;
- ошибки/логи и способ исправления.

Нельзя объединять CI другого SHA с текущим. При FAILURE открыть конкретные job logs, установить первопричину, исправить её и снова запустить полный gate. Если GitHub Actions не завершился — статус PENDING, а не PASS. Если локально инструменты недоступны — NOT RUN, не подменять результат догадкой.

---

## 10. Публикация результатов в GitHub

После каждого meaningful batch обновлять cumulative evidence. В конце обязательно обновить:

1. \`2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md\` — актуальная матрица 7.1–7.7, выполненные fixes, exact source paths/symbols/tests, commits, exact CI, residuals, READY queue и вывод о техническом закрытии.
2. \`2ESDS/INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md\` — отдельный реестр ошибок всех этапов 1–7.
3. \`2ESDS/CURRENT_CONTEXT.md\` — append-only checkpoint с актуальной веткой/HEAD/CI, статусом Stage 7, результатом Stage 1–7 audit, ссылками и следующим шагом. Не удалять исторические записи и owner decisions.
4. \`2ESDS/CONTEXT_CHANGELOG.md\` — короткая append-only запись checkpoint.

После публикации перечитать все четыре файла из GitHub и проверить, что содержимое и ссылки сохранены. Также повторно прочитать implementation branch HEAD и точную CI run. Не считать локальный текст опубликованным до readback.

Не открывать PR и не сливать ветку. Результат должен оставаться в текущей Stage 7 feature branch и документах TZ/main.

---

## 11. Definition of Done

Работа считается технически завершённой только когда выполнены обе части:

### Stage 7
- Все требования 7.1–7.7 прошли clause-by-clause review.
- Все доступные READY defects исправлены и покрыты regression tests.
- Все известные P0/P1 integrity/security gaps закрыты либо ясно доказано, что конкретное решение вне разрешённой области.
- Импорт/экспорт, ZIP limits/security, backup/restore, migration/recovery проверены соответствующими тестами.
- Полный quality gate успешен на exact final HEAD.
- Stage 7 recursive report и CURRENT_CONTEXT опубликованы и readback-проверены.
- Owner acceptance отмечен PENDING до явного решения владельца.

### Stage 1–7 final audit
- Каждый этап 1–7 имеет актуальный status, scope и evidence.
- Проверены inter-stage boundaries и integration dependencies.
- Все findings внесены в отдельный findings register с severity, reproduction, code location и evidence.
- Stage 1–6 findings не исправлены самовольно.
- Все owner-only/device/runtime checks и непроверенные performance criteria остаются NOT VERIFIED / NOT MEASURED.
- Сводный итог не скрывает открытые дефекты за зелёным CI или количеством тестов.

### Запрещённые финальные действия
- Не начинать Stage 8.
- Не менять main/default branch.
- Не создавать PR, merge, release или production deployment.
- Не менять пользовательские данные, \`data.json\`, Obsidian settings или vault.

---

## 12. Формат ответа владельцу

В чате — **только прямые GitHub-ссылки**, без пересказа, длинных объяснений, вставки логов, копирования задания и обещаний фоновой работы.

После фактической публикации и readback дать ссылки на:
1. это задание;
2. отдельный findings register Stage 1–7;
3. обновлённый Stage 7 recursive report;
4. обновлённый CURRENT_CONTEXT;
5. implementation branch;
6. exact CI run для последнего HEAD.

Если выполнение прервано и READY queue остаётся непустой, в GitHub отчёте указать это явно и дать следующую точную операцию. Не объявлять Stage 7 завершённым или принятым без доказательств и явного решения владельца.
