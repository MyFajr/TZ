# Task 27 — окончательное закрытие Stage 7 и новый полный независимый аудит Stage 1–7

**Приоритет:** КРИТИЧЕСКИЙ — одна связанная задача, выполнять последовательно до полного выполнения доступной разрешённой работы  
**Дата:** 6 декабря 2026  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Репозиторий документации:** https://github.com/MyFajr/TZ  
**Рабочая ветка Stage 7:** feature/stage-7-persistence  
**Результат:** технически завершённый Stage 7 + семь самостоятельных детальных отчётов + единый итоговый аудит Stage 1–7 + реестр дефектов и доказательств  
**Stage 8:** NOT STARTED / OUT OF SCOPE

---

## 0. Главная задача — не менять приоритет

Выполни полностью две последовательные части:

**Часть A. Окончательно довести Stage 7 до технического завершения.** Продолжить работу на уже авторизованной ветке Stage 7, проверить каждый критерий 7.1–7.7, устранить все доступные и разрешённые дефекты, доказать сохранность и восстановление данных, выполнить полный quality gate на точном финальном commit и опубликовать подтверждения.

**Часть B. После технического закрытия Stage 7 заново провести полноценный независимый детальный технический аудит всех семи этапов — Stage 1, Stage 2, Stage 3, Stage 4, Stage 5, Stage 6 и Stage 7.** Для каждого этапа создать отдельный подробный Markdown-отчёт. Дополнительно создать единый сводный отчёт по всей системе и межэтапной интеграции.

Это не просьба составить план, пересказать прошлые отчёты или проверить несколько отдельных тестов. Требуется выполнить работу, получить фактические доказательства, исправить разрешённые дефекты, создать и перечитать результаты на GitHub.

**Правильный порядок обязателен:**
1. Сверить актуальное состояние GitHub и первичных спецификаций.
2. Завершить все доступные разрешённые работы Stage 7.
3. Провести независимый повторный аудит Stage 7 на окончательном состоянии.
4. Провести отдельный полный аудит Stage 1.
5. Провести отдельный полный аудит Stage 2.
6. Провести отдельный полный аудит Stage 3.
7. Провести отдельный полный аудит Stage 4.
8. Провести отдельный полный аудит Stage 5.
9. Провести отдельный полный аудит Stage 6.
10. Провести отдельный полный аудит Stage 7.
11. Проверить межэтапные связи Stage 1–7.
12. Согласовать семь отчётов, findings register, evidence index, master report и CURRENT_CONTEXT.
13. Перечитать опубликованные документы с GitHub и проверить, что они действительно сохранены.

Не начинай Stage 8, не выпускай релиз и не сливай ветки.

## 1. Источники истины и связанные документы

Перед выполнением прочитай актуальные версии следующих документов из GitHub:

1. [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md) — каноническая точка входа. Использовать версию GitHub main, а не приложенную к старому чату копию.
2. [Task 24 — Stage 7 final recursive closure and Stages 1–7 audit](../STAGE_7/24_STAGE_7_FINAL_RECURSIVE_CLOSURE_AND_STAGES_1_7_AUDIT.md) — подробные требования Stage 7.1–7.7, разрешения, ограничения, проверки и критерии технического закрытия.
3. [Task 25 — independent evidence review](./TASK_25_INDEPENDENT_EVIDENCE_REVIEW.md) — предыдущая проверка доказательств и известные противоречия. Это доказательная история, а не замена новому аудиту.
4. [Task 26 — publication consistency review](./TASK_26_FINAL_PUBLICATION_CONSISTENCY_REVIEW.md) — проверить, выполнялась ли задача и какие документы/статусы фактически изменены. Сам факт существования Task 26 не подтверждает её выполнение.
5. [STAGE_1_7_FINAL_AUDIT_FINDINGS.md](./STAGE_1_7_FINAL_AUDIT_FINDINGS.md) — текущий реестр findings. Проверить каждое утверждение заново.
6. [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](../STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md) и [GROK_STAGE_7_FULL_AUDIT_2026-12-06.md](../STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_FULL_AUDIT_2026-12-06.md) — предыдущие Stage 7 результаты; не считать их автоматически актуальными.
7. [Каноническая продуктовая спецификация Stage 5–7](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md), все применимые ADR, отдельные спецификации Stage 1–6, репозиторные AGENTS.md и действующие инструкции.
8. Все исходные задания и утверждённые решения, относящиеся к конкретным Stage и sub-stage.

**Не выдумывай недостающие спецификации.** Сначала найди реальную структуру документов и исходные требования каждого этапа в MyFajr/TZ и MyFajr/2esds. Если первичный документ отсутствует, укажи это как пробел источника требований, найди связанный утверждённый документ или decision record и объясни, что нельзя подтвердить. Не заменяй отсутствующие требования догадками.

### 1.1. Обязательная сверка противоречий

Известно, что:
- приложенный к прежнему сообщению локальный CURRENT_CONTEXT — старый снимок от 3 декабря 2026 года;
- канонический CURRENT_CONTEXT на GitHub обновлён 6 декабря 2026 года;
- верхняя краткая секция канонического файла и поздние записи Task 25 могли указывать разные Stage 7 commits/CI;
- Task 25 сообщает об итоговом тестовом коммите 4a1ce1bb203970a4b7dd2a8f0df642cd176023cd и CI 47667183262;
- Task 26 создан для согласования публикации, но его фактическое исполнение нельзя предполагать.

Это стартовые ориентиры для проверки, не гарантированные текущие состояния. Получи live HEAD веток, commit history, точные CI runs и актуальное содержимое документов. Не копируй SHA или статусы из старых отчётов без подтверждения. Не объявляй противоречие устранённым, пока не перечитал исправленный файл с GitHub.

## 2. Разрешения и неизменяемые границы

### 2.1. Разрешённая работа

Task 24 содержит явное разрешение владельца на продолжение Stage 7 в существующей ветке feature/stage-7-persistence, устранение Stage 7 defects и отдельный read-only аудит Stage 1–7. Используй это разрешение в указанной области. Не проси владельца повторно подтвердить уже выданное разрешение.

Разрешено:
- читать исходники, тесты, историю веток, CI и спецификации;
- изменять исходный код и тесты только в разрешённой области Stage 7;
- создавать regression tests для исправлений Stage 7;
- выполнять тесты, сборку и CI;
- обновлять Stage 7 технический отчёт, audit reports и документацию в MyFajr/TZ;
- создавать семь самостоятельных Stage audit reports, master report, evidence index и findings register;
- обновлять CURRENT_CONTEXT и CONTEXT_CHANGELOG документальными append-only изменениями, не удаляя историю.

Если Stage 7 невозможно корректно завершить без изменения Stage 1–6 кода, не изменяй такой код автоматически. Сначала заверши все независимые READY-задачи Stage 7, а зависимость зафиксируй как BLOCKED с точным обоснованием и необходимым решением владельца.

### 2.2. Запрещено

- Не изменять Stage 1–6 исходный код, тесты, зависимости или конфигурацию в рамках этого задания.
- Не менять утверждённые 30 Semantic IDs, определения и пять смысловых групп.
- Не смешивать Palette и Background: отдельные сущности, схемы, валидаторы, категории, payloads, действия и обмен.
- Не вводить Light/Dark варианты и привязку оформления к теме Obsidian, Android, ОС или телефона.
- Не задавать фоны ячеек, строк или колонок таблиц.
- Не реализовывать 32 декоративных Callout.
- Не использовать ::: как синтаксис 2ESDS.
- Не создавать production parser, новый note syntax или полноценные CM6 semantic decorations до принятия ADR-002 владельцем.
- Не изменять Markdown, YAML/frontmatter, заметки, реальный vault, пользовательские файлы, пользовательскую папку плагина, data.json или настройки Obsidian.
- Не менять default/main branch кодового репозитория.
- Не выполнять merge, rebase, reset, force-push, PR, release или production deployment.
- Не создавать новую ветку разработки для обхода ограничений.
- Не добавлять зависимости, менять lockfiles или package policy без отдельного разрешения.
- Не начинать Stage 8.
- Не объявлять owner acceptance от имени владельца.

### 2.3. Секреты и отвлекающие темы

Не трать время и токены на неподтверждённые предположения о компрометации GitHub token, обсуждение отзыва токенов или рекомендации по ротации credentials. Это не цель Task 27 и не должно отвлекать от выполнения Stage 7 и аудита.

Не запрашивай у владельца PAT, пароль, SSH private key или иные секреты. Используй уже подключённую авторизацию и разрешённые инструменты. Не копируй секретные значения в отчёты, логи или команды. При реальной ошибке доступа укажи точный код/тип отказа и продолжай независимую работу, не требующую недоступного доступа. Не превращай предположение о токене в finding без проверяемого факта.

## 3. Часть A — окончательное техническое закрытие Stage 7

### 3.1. Source-first preflight

До любых изменений:
1. Получи актуальный HEAD ветки feature/stage-7-persistence непосредственно из GitHub.
2. Получи последние commits и полный diff после предыдущего доказанного checkpoint.
3. Установи точный commit, к которому относится каждый упомянутый CI run.
4. Проверь актуальный branch protection/PR state только для контекста; никаких PR/merge действий не выполняй.
5. Прочитай package.json и реальные scripts. Не предполагай, что npm run check или другие команды существуют, пока не проверил.
6. Сверь исходники, тесты, AGENTS.md, ADR-001/ADR-002, Stage 7 tasks 01–24 и каноническую спецификацию.
7. Создай одну компактную traceability/evidence таблицу для Stage 7. Не дублируй одну и ту же информацию в нескольких рабочих списках.

Старые commits и CI — только исторические данные. Любой PASS должен быть привязан к точному коду/commit и реальному результату проверки.

### 3.2. Проверить и закрыть Stage 7.1–7.7

Полный нормативный список требований находится в Task 24 §4–5 и Part VII канонической спецификации Stage 5–7. Эти документы — базовая матрица проверки. Повторно проверь каждый пункт на live-коде, не считай предыдущий отчёт доказательством.

Обязательные области:

**7.1 — Persistent schema и compatibility**
- Полные typed Palette и Background records и payloads, валидаторы, schema version и persistence envelope.
- Категории с правильным owner type, stable IDs, ordering и сохранение references.
- Preferences, Trash records, provenance, content hashes, timestamps, activity/recents и предусмотренные контрактом metadata.
- Unknown optional fields, future schema, malformed/corrupt data, duplicate IDs, broken references, defaults, nullability и round-trip serialization.
- Запрет перезаписи неизвестной более новой обязательной схемы старым кодом.

**7.2 — Repository/storage и durable writes**
- Полный путь action → use case → repository → adapter → host persistence → reload/readback.
- Единственная корректная граница storage; UI не должен обходить repository/use case.
- Serialized writes, generation/revision/CAS, stale snapshot rejection и защита от lost updates.
- Host write errors, rollback, readback mismatch, corrupt state и fail-closed поведение.
- Никакого success до подтверждённой durable записи.
- Сохранение unrelated root fields на fixtures; реальный data.json не открывать.

**7.3 — CRUD, categories, Trash и references**
- Create/read/detail/update/copy; stable ID при обычном update и новый ID при duplicate/copy.
- Palette и Background CRUD раздельно.
- Перемещение только в категорию того же типа.
- Category create/rename/reorder/merge, явное управление содержимым и безопасное удаление.
- Trash/restore/permanent delete и сохранение references, ordering, timestamps и counts.
- Bulk operations и typed per-item OperationReport; корректная частичная ошибка.
- Подтверждение durable результата, а не только изменения UI/in-memory.

**7.4 — Favorites, recents, preferences и activity**
- Раздельные favorites Palette/Background.
- Persisted preferences и восстановление после reload.
- Корректные типы activity events и реальные timestamps.
- Retention/clear semantics без случайного удаления объектов, категорий, favorites или Trash.
- Сортировка, лимиты, восстановление после перезапуска, изоляция типов.

**7.5 — Import/export, ZIP, integrity и security**
- Отдельные single Palette, single Background, typed set/category и library import/export flows.
- Manifest — метаданные пакета, не объект Palette/Background.
- Validators применяются к правильному типу; типы не смешиваются на любом уровне.
- Preflight/dry-run, preview, классификация new/unchanged/duplicate/update/conflict/invalid/unsupported/suspicious/skipped.
- ID/hash/name conflicts; skip/duplicate/update/replace по утверждённой политике; per-item outcomes.
- SHA-256 integrity, CRC32 corruption check, согласованность ZIP headers/offsets/sizes/flags/method/CRC.
- Zip Slip/path traversal, absolute paths, drive/UNC prefixes, duplicate paths, overlaps, symlinks и special entries.
- UTF-8 paths, corrupted/encrypted/multivolume archives и unsupported compression.
- Пределы канонической спецификации: ZIP до 50 MiB; совокупный фактически распакованный бюджет до 150 MiB; до 10 000 файловых entries во всём дереве; максимальная глубина 3 архива с исходным ZIP. Общие лимиты вложенного дерева не сбрасываются на каждом уровне.
- Точные boundary tests на лимите и превышении; никакие произвольные per-Palette/per-Background ограничения не добавлять.
- Bounded sequential/chunked processing, cleanup, progress/cancel и корректная проверка итогового export size.
- Durable journal, per-object atomicity, idempotent retry и безопасное восстановление interrupted import.
- Mock file bridge tests не выдавать за реальный Desktop/Android file picker.

**7.6 — Backup и restore**
- Backup только данных библиотеки 2ESDS, без vault, note, secret и unrelated data.
- Manifest/schema/size/hash verification.
- Restore plan: added/updated/replaced/preserved/skipped.
- Isolated staging и одна durable generation switch или доказанный эквивалент.
- Старое состояние остаётся recovery point до полной проверки новой генерации.
- Ошибки staging/validation/write/readback/restart не должны оставлять частичное состояние.
- Cancel до commit не меняет данные; critical commit не оставляет частично применённое состояние.
- Fault injection, corrupt backup, invalid manifest/hash, cancellation и restart recovery.

**7.7 — Migrations, journal и recovery**
- Известные schema versions и последовательные миграции.
- Idempotency/replay detection, backup-before-migration, durable commit.
- Future/unknown required schema не перезаписывается старым кодом.
- Сбой миграции сохраняет предыдущее доступное состояние.
- Operation journal: intent, operation/idempotency key, generation/revision, per-object outcomes и необходимые recovery data.
- Interrupted import/restore/migration после reload не приводит к false success или неконтролируемой мутации.
- Migration matrix: все реально поддерживаемые версии, malformed/corrupt/partial data, unknown optional/required fields, duplicate IDs, broken references, hash mismatch, stale/concurrent writes, interrupted migration, failed backup/commit и restart/readback.

Не расширяй объём произвольным бесконечным fuzzing или искусственными тестами. Но каждое обязательное требование спецификации должно иметь проверку, достаточную для своего риска.

### 3.3. Исправление Stage 7

Для каждого найденного дефекта:
1. Запиши краткий finding с ожидаемым и фактическим результатом.
2. Подтверди воспроизводимость до изменения, если среда это позволяет.
3. Установи корневую причину в реальном code path.
4. Исправь только в разрешённой области Stage 7.
5. Добавь/обнови regression test, который падал бы до фикса и проходит после.
6. Запусти targeted test.
7. Запусти релевантную regression suite.
8. После завершения логической серии source changes — полный quality gate.
9. Проверь точный commit, matching CI и readback.

Не меняй тест, чтобы скрыть дефект. Не удаляй существующие проверки без прямого доказательства, что требование отменено утверждённым решением владельца. Не добавляй фиктивные исправления ради коммитов.

### 3.4. Техническое завершение Stage 7 и владелец

Разделяй три статуса:
- **IMPLEMENTATION COMPLETE** — все доступные разрешённые Stage 7 реализации завершены.
- **SOURCE/CI VERIFIED** — требования, проверяемые исходниками и автоматическими тестами, подтверждены на exact final HEAD.
- **OWNER ACCEPTANCE** — отдельное решение владельца; не выставлять самостоятельно.

Реальные Obsidian Desktop/Android host tests и Android heap/performance measurements не превращать в PASS через mock tests, статический анализ или CI. Если они реально не выполнены, указать HOST-ONLY / NOT VERIFIED / NOT MEASURED с конкретными сценариями. Это не повод останавливать оставшиеся source-verifiable задачи.

Stage 7 нельзя назвать полностью принятым владельцем. Допустимо сообщить о техническом завершении source/CI scope с отдельными host/device условиями и OWNER ACCEPTANCE: PENDING.

## 4. Часть B — новый независимый аудит Stage 1–7

Начинай только после завершения доступной разрешённой работы Stage 7 и фиксации её точного финального состояния.

**Аудит должен быть новым и независимым.** Task 25 уже содержал частичную evidence map, но это не заменяет семь полноценных самостоятельных технических отчётов. Не переписывай старые выводы как новые. Каждое требование проверяй по действующему первичному документу и текущей реализации.

Для каждого Stage:
- найти актуальную исходную спецификацию, все изменения/ADR и утверждённые решения;
- составить полный список требований и sub-stage clauses;
- проверить source paths, public interfaces, types, contracts, dependency direction и architecture boundaries;
- проследить реальные runtime/user/action paths до исполняемого поведения;
- проверить точные tests и assertions, а не только наличие test file;
- проверить edge cases, errors, cancellation, rollback, cleanup, recovery и lifecycle;
- проверить security/privacy/data integrity там, где это применимо;
- проверить compatibility и platform assumptions;
- отделить CI/mock verification от настоящих host/device verification;
- зафиксировать performance only when measured; статические лимиты не выдавать за benchmarks;
- проверить branch/commit/PR/CI relationships и соответствие отчётов реальным SHA;
- описать все findings и остаточные ограничения.

### 4.1. Stage 1 — Foundation

Полностью проверить исходные критерии Foundation по их первичной спецификации:
- структура и границы modular monolith;
- направление зависимостей между core/domain/application/features/platform/infrastructure;
- composition root и отсутствие циклических/запрещённых зависимостей;
- toolchain, package scripts, TS strictness, lint, formatting, unit/integration tests, build и CI;
- типизация, ошибки, nullability, async handling;
- правила runtime dependencies и совместимость с целевым Obsidian environment;
- repository instructions, architecture docs и соответствие фактическому коду;
- реальное качество проверок и их воспроизводимость.

Не считать зелёный общий CI полным доказательством каждого Foundation clause.

### 4.2. Stage 2 — Semantic Classes

Проверить:
- ровно 30 утверждённых Semantic IDs и 5 утверждённых групп;
- неизменность definitions/groups/identities;
- registry/catalog/validators и все контракты;
- ALLOWED / DISALLOWED / CONTEXTUAL / UNDECIDED по утверждённой матрице;
- UNDECIDED не повышаются автоматически до ALLOWED;
- актуальные totals matrix перепроверяются из source и тестов, а не копируются из старого документа;
- совместимость классов с rendering/effects/UI;
- диагностику неверных/неподдерживаемых сочетаний и границы ответственности.

Не меняй утверждённые IDs, определения, порядок или группы в ходе аудита.

### 4.3. Stage 3 — Effects / ADR-002

Проверить исходную спецификацию Stage 3 и все effects contracts:
- точную границу между semantic classes, effects и rendering;
- зарегистрированные effects и допустимые параметры;
- validators, composition, lifecycle, cleanup и deterministic behavior;
- интеграцию с render pipeline;
- соблюдение ADR-001/ADR-002 и актуального статуса каждого decision;
- отсутствие неподтверждённой реализации синтаксиса.

ADR-002 остаётся PROPOSED, пока владелец явно не принял его. Production parser, новый note syntax, полноценные CM6 semantic decorations и ::: не реализовывать.

### 4.4. Stage 4 — Rendering Engine

Проверить:
- validators для Palette и Background;
- независимые Palette Engine и Background Engine;
- Render Plan Builder, отдельные Render Plans и G-11-C;
- Effect Runtime и StylingController;
- Reading View и Live Preview adapters, соответствие API и реальные integration boundaries;
- CSS scoping, isolation, variables, theme independence и cleanup;
- отсутствие table cell/row/column backgrounds;
- отсутствие global theme overrides и утечек стилей;
- failure paths, disable/deactivate/unload и повторное применение;
- настоящие Desktop/Android runtime checks и performance evidence, если доступны.

Не объявлять работу в настоящем Obsidian подтверждённой по unit tests одного adapter scaffold.

### 4.5. Stage 5 — UX/UI и продуктовые контракты

Проверить:
- текущую версию product specification, её owner decisions, amendments и decision log;
- информационную архитектуру, экраны, пользовательские сценарии и navigation contracts;
- все action definitions, feedback/error contracts и state transitions;
- состояния loading/empty/error/conflict/cancel/progress/partial-success/outcome-unknown;
- selection, bulk operations, Undo/Redo, editor contracts и unsaved changes;
- G-07 и G-11-C там, где они входят в утверждённый scope;
- accessibility/touch/keyboard behavior и responsive rules;
- отдельность Palette и Background на уровне UI и моделей;
- каждое PROPOSED/OPEN/ACCEPT WITH CONDITIONS решение и его условия.

Не превращай PROPOSED в ACCEPTED и не закрывай условие только потому, что оно описано в документации. Сверяйся с первичными owner decisions.

### 4.6. Stage 6 — UI implementation

Провести аудит всех sub-stages 6.1–6.7 по действующей Stage 6 specification:
- foundation, navigation, catalogs, category/detail screens, editors и integration;
- каждый canonical Action ID из актуального реестра (проверить полный текущий список, не только его общий count);
- каждому действию сопоставить registry entry → handler → use case/repository → реальный эффект → typed outcome → test;
- отдельно проверить, что нет success-returning no-op, пустого scaffold или handler, который только меняет UI;
- аргументы, permissions, validation, cancellation, confirmation, errors, partial success и retries;
- selection/query snapshot, stale selection, pagination, Select All/Invert и реальную DOM virtualization;
- bulk operations, failure isolation, Undo/Redo, editor reset/validation и unsaved changes;
- category/catalog/detail flows и все пользовательские состояния;
- accessibility names/focus/keyboard/touch/lifecycle/cleanup;
- реальные Obsidian workspace/leaf flows, насколько доступна среда;
- границу Stage 6 → Stage 7: UI должен обновляться после подтверждённого durable outcome, а не раньше.

Не считать pagination доказательством virtualization. Не считать зарегистрированный Action доказательством его фактического поведения. Stage 6 source/tests не изменять.

### 4.7. Stage 7 — Data / Persistence / Exchange

После части A выполнить новый независимый audit всех Stage 7.1–7.7. Использовать ту же полноту, что и в части A, но проверять теперь финальное состояние независимо от реализации:
- schema/types/compatibility;
- repository/storage/durable commit;
- full CRUD/categories/trash/references;
- favorites/preferences/recents/activity;
- ZIP import/export/integrity/path safety/budgets/conflict resolution/journal;
- backup/restore/atomicity/recovery;
- migrations/future schema/unknown fields/crash recovery;
- реальный action → persistence → reload/readback path;
- exact test coverage и остаточные host/device checks.

Ни один старый finding нельзя закрыть только изменением его статуса или формулировки в отчёте.

### 4.8. Cross-stage integration

В master report включи полноценную проверку интерфейсов между этапами:
- Stage 1 architecture/toolchain boundaries → все последующие слои;
- Stage 2 semantic registry → Stage 3 effects → Stage 4 validators/rendering;
- Stage 4 Palette/Background engines → Stage 5 product/UI contracts;
- Stage 5 action/UX contracts → Stage 6 real handlers/user flows;
- Stage 6 actions/UI → Stage 7 durable persistence/import/export/restore;
- shared IDs, schema compatibility, typed outcomes, references, lifecycle and cleanup;
- независимость Palette/Background во всех слоях;
- branch divergence и функциональная эквивалентность изменений без автоматического merge;
- отсутствие duplicate/conflicting contracts и false-success на межэтапных границах.

## 5. Формат семи отдельных отчётов

Создай папку:

**2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/**

И семь самостоятельных файлов:

1. STAGE_1_AUDIT_2026-12-06.md
2. STAGE_2_AUDIT_2026-12-06.md
3. STAGE_3_AUDIT_2026-12-06.md
4. STAGE_4_AUDIT_2026-12-06.md
5. STAGE_5_AUDIT_2026-12-06.md
6. STAGE_6_AUDIT_2026-12-06.md
7. STAGE_7_AUDIT_2026-12-06.md

Каждый отчёт должен быть самостоятельным и достаточно подробным, чтобы владелец мог открыть только его и понять:
- что именно требовал данный этап;
- по каким первичным документам и версиям проводилась проверка;
- какой exact implementation commit проверен;
- что реально просмотрено в исходниках;
- какие реальные user/action/runtime flows проверены;
- какие тесты и assertions доказывают каждый результат;
- какие команды/CI реально выполнялись;
- какие дефекты найдены и как они воспроизводятся;
- что исправлено, что осталось, что требует устройства/владельца;
- почему выставлен именно такой итоговый статус.

### 5.1. Обязательная структура каждого отчёта

1. **Executive result:** короткий вердикт и статус этапа.
2. **Scope and baseline:** точные source docs, спецификация, ADR, commit SHA, branch, CI run и дата проверки.
3. **Requirements inventory:** все clause/sub-stage IDs с точной ссылкой на первичный источник.
4. **Traceability matrix:** отдельная строка для каждого существенного требования, а не одна строка на большой раздел.
5. **Architecture review:** слои, contracts, dependencies, ownership, integration boundaries.
6. **Functional review:** реальные сценарии и исполняемые пути.
7. **Error and recovery review:** invalid inputs, failure, cancellation, rollback, retry, cleanup.
8. **Security/data integrity review:** по применимости к этапу.
9. **Testing evidence:** exact command, exit result, exact test file + test name + assertion intent, exact CI run и matching SHA.
10. **Runtime/platform/performance:** отдельно CI/mock, Desktop, Android, real device, NOT VERIFIED, NOT MEASURED.
11. **Findings:** ссылки на AUD IDs в общем реестре.
12. **Unverified/residual items:** каждый residual и причина.
13. **Stage conclusion:** что доказано, что частично, что не доказано; следующий разрешённый шаг.

### 5.2. Обязательные статусы

Для каждого требования используй только конкретный статус и обоснование:
- **PASS** — весь конкретный критерий доказан первичными source/test/runtime evidence.
- **FAIL** — есть воспроизводимое несоответствие.
- **PARTIAL** — часть поведения подтверждена, но контракт покрыт не полностью; указать точный остаток.
- **NOT VERIFIED** — доказательства отсутствуют или не выполнена необходимая проверка.
- **NOT RUN** — проверка не запускалась.
- **BLOCKED** — действие невозможно из-за конкретного отсутствующего разрешения/ресурса/решения.
- **HOST-ONLY** — требует настоящего Obsidian host/устройства, mock не заменяет его.
- **NOT MEASURED** — требуется измерение, но фактические данные не получены.
- **NOT APPLICABLE** — только с ссылкой на исходное требование и объяснением неприменимости.

Нельзя заменять PARTIAL, NOT VERIFIED, NOT RUN, HOST-ONLY или NOT MEASURED на PASS ради красивого итогового статуса.

### 5.3. Доказательства

Каждый PASS/FAIL должен включать:
- source path и symbol/function/type;
- line range/commit permalink, если доступны;
- точный Action ID/user flow, если применимо;
- точный test file и test name;
- какую конкретно assertion/проверку выполняет тест;
- actual test/CI output или воспроизводимый факт;
- exact commit SHA;
- exact matching CI run URL и SHA.

Одна строка «npm test passed», наличие файла или grep без контекста не является доказательством полного требования. Если тест покрывает только один edge case — укажи это прямо.

## 6. Единый master report, findings register и evidence index

Создай:

**2ESDS/INTEGRATION_AUDIT/STAGE_1_7_MASTER_AUDIT_2026-12-06.md**

Master report должен:
- дать короткий сводный статус каждого из семи Stage;
- ссылаться на соответствующий отдельный report;
- содержать общую матрицу требований и сводку покрытия;
- включать cross-stage integration audit;
- показывать все открытые P0/P1/P2/P3 findings;
- перечислять HOST-ONLY / NOT VERIFIED / NOT MEASURED и owner-only остатки;
- объяснять общую готовность проекта без преувеличений;
- указывать, можно ли считать Stage 7 технически завершённым;
- явно оставить owner acceptance pending до решения владельца;
- явно указать Stage 8 NOT STARTED / OUT OF SCOPE.

Создай:

**2ESDS/INTEGRATION_AUDIT/STAGE_1_7_EVIDENCE_INDEX_2026-12-06.md**

Evidence index — компактная карта, а не копия отчётов. Для каждого Stage/requirement укажи ссылки на source spec, relevant source/test, commit, CI и соответствующий раздел отчёта. Это позволит продолжать работу без повторного чтения всего репозитория.

Продолжи вести canonical:

**2ESDS/INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md**

Не создавай дубли findings. Сохрани историю Task 24/25 и предыдущие ID. Для каждого существующего AUD ID проверь фактический статус на актуальном commit; новый finding получает следующий свободный ID.

### 6.1. Поля каждого Finding

- Unique AUD ID;
- Stage/sub-stage/requirement;
- Severity: P0/P1/P2/P3;
- Status;
- expected vs actual;
- фактический сценарий воспроизведения;
- source path/symbol/line/commit;
- exact test/CI evidence;
- impact и затронутые user flows/data types;
- root cause;
- fix recommendation;
- связь с fix commit/regression test/CI, если исправлено;
- blocker/owner/device requirement, если применимо.

Не помечай finding CLOSED только по тексту отчёта. Для CLOSED требуется подтверждение, что исправленный код находится на проверяемом HEAD и regression test проходит на matching CI.

## 7. Рекурсивное выполнение — не останавливаться на промежуточном результате

Работай как исполнитель, отвечающий за достижение результата, а не как консультант, который только описывает следующий шаг.

**Не останавливайся добровольно**:
- после чтения документов;
- после составления плана;
- после первого найденного дефекта;
- после одного исправления;
- после одного sub-stage;
- после первого зелёного CI;
- после создания одного отчёта;
- после сообщения промежуточного прогресса;
- из-за одного BLOCKED/HOST-ONLY residual, пока остаются независимые READY-задачи.

После каждого значимого исправления выполняй targeted verification. После каждого логического batch — проверяй затронутые требования и регрессии. На границах Stage и перед финальной публикацией — выполняй полную сверку всей соответствующей traceability matrix.

Приоритет очереди:
1. P0/P1 data integrity, corruption, false success, security и recovery defects.
2. Обязательные READY gaps Stage 7.
3. Полная независимая проверка Stage 1–7.
4. Документирование всех PARTIAL/BLOCKED/HOST-ONLY/NOT VERIFIED.
5. Финальная согласованность документов и readback.

Если одна задача заблокирована, не жди владельца, пока можно выполнять другую независимую READY-задачу в уже разрешённой области.

Если платформа ограничила длину сессии, контекст или число tool calls:
- не выдавай промежуточную работу за завершённую;
- сначала сохрани фактический checkpoint в GitHub-документах;
- укажи точные HEAD/CI, completed work, remaining READY queue и один конкретный next action;
- в следующей доступной сессии прочитай checkpoint и продолжи с первой незавершённой READY-задачи;
- не повторяй завершённые проверки без нового основания;
- не утверждай, что работа продолжается в фоне, если такой механизм реально не запущен.

Не делай паузы ради ожидания новой инструкции, если действие уже разрешено и может быть выполнено. Не проси владельца повторить известные решения или повторно прислать доступные документы. Запрашивай решение владельца только для действительно нового, неразрешённого действия за пределами текущего разрешения.

## 8. Экономия токенов и времени — без урезания качества

Оптимизируй расход токенов, вызовов инструментов и объём отчётов. **Экономить нужно на повторениях и лишнем тексте, а не на проверках и требованиях.**

Обязательные правила:
1. Один раз составь карту первичных требований и ссылок для каждого Stage. Повторно открывай только нужные разделы, когда это требуется для проверки или конкретного finding.
2. Не перечитывай полностью большие документы после каждого действия. Используй точечные чтения по разделам, поиск по символам и выборки файлов.
3. Используй один основной evidence index и один findings register. В семи Stage reports давай ссылки на общие AUD IDs, не копируй полные описания findings во все документы.
4. Не дублируй огромные логи, исходники и отчёты. Храни точные команды, exit codes, test counts, SHA, CI URL и короткий релевантный фрагмент ошибки. Полный лог прикладывай только если без него нельзя подтвердить вывод.
5. Не повторяй одинаковый тест без изменения кода, среды, входных данных или причины, влияющей на результат.
6. После нескольких связанных fixes запускай один полный quality gate на актуальном конечном состоянии; для каждого отдельного fix перед этим выполняй targeted/regression tests.
7. Не запускай полный build/test только после документальных изменений, если source/test blobs не изменились и прошлый matching CI продолжает относиться к тем же blobs. Проверь это, а не предполагай.
8. Параллелить только независимые read-only проверки, если это снижает время и не порождает дублирующиеся запросы. Не запускать конфликтующие записи/изменения параллельно.
9. Не выполняй широкий web research без технической необходимости. Текущие официальные API/compatibility facts проверяй через первичные источники только тогда, когда это влияет на вывод.
10. Не выводи длинные рассуждения, внутренние заметки и повторные сводки. В документах оставляй факты, доказательства, выводы и конкретные остатки.
11. Не создавай искусственные commits, вспомогательные файлы, дополнительные планы или дубли отчётов без функциональной необходимости.
12. Не сокращай количество Stage reports, не объединяй несколько этапов в один файл и не заменяй clause-level matrix общим абзацем ради экономии токенов.

**Правило:** если выбор стоит между меньшим расходом токенов и выполнением обязательного пункта — выполняй обязательный пункт. Токен-оптимизация никогда не меняет Definition of Done.

## 9. Условия достоверного технического результата

Не утверждай:
- «полностью проверено», если проверены только несколько файлов;
- «PASS», если нет точного evidence;
- «всё исправлено», если остался хотя бы один воспроизводимый READY defect;
- «CI passed», если CI относится к другому SHA или ещё не завершился;
- «Android/Desktop tested», если был только mock/unit test;
- «performance measured», если известны только константы/лимиты в коде;
- «Stage closed», если соответствующий traceability matrix содержит необъяснённые PARTIAL/FAIL/NOT VERIFIED;
- «owner accepted», пока владелец явно не принял результат.

Для любого ограничения прямо напиши:
- что именно не проверено;
- почему;
- что требовалось для проверки;
- можно ли выполнить это в текущих условиях;
- кто/что должен предоставить следующий шаг;
- влияет ли это на техническое закрытие или только на последующую owner acceptance.

## 10. Финальный quality gate и GitHub publication

Перед финальной публикацией:
1. Повторно получи live HEAD всех относящихся к аудиту веток.
2. Для Stage 7 проверь exact final implementation SHA.
3. Проверь, что matching CI действительно собрал этот SHA и завершился SUCCESS.
4. Сохрани результат полного quality gate: TypeScript, lint, format, unit/integration tests и production build согласно фактическим package scripts.
5. Проверь, что исправления покрыты regression tests.
6. Убедись, что Stage 1–6 source/test/config files не изменены этим заданием.
7. Убедись, что нет merge, PR, release, default branch changes или user-data changes.
8. Обнови семь отдельных Stage reports, Stage 7 recursive report, master report, evidence index, findings register, CURRENT_CONTEXT и CONTEXT_CHANGELOG.
9. Сверь все числа, SHA, CI links, statuses и findings между документами.
10. Перечитай все опубликованные файлы с GitHub. Проверка локального текста не является readback.
11. Повторно запроси live branch HEAD и exact CI после публикации, чтобы не выдать устаревшие данные.

Публикуй cumulative updates после законченных логических блоков, а не после каждого grep или чтения. Не оставляй незаписанные результаты в конце доступной сессии.

## 11. Definition of Done

### Stage 7
- Проверены все обязательные clauses 7.1–7.7.
- Исправлены все доступные и разрешённые READY defects.
- Для исправлений есть regression tests.
- Нет известных открытых P0/P1 defects внутри разрешённого Stage 7 scope.
- Full quality gate прошёл на exact final implementation HEAD.
- Matching CI SUCCESS подтверждён на том же SHA.
- Все host/device/performance остатки обозначены честно, без ложного PASS.
- Stage 7 recursive report и независимый Stage 7 audit report опубликованы и readback-проверены.
- OWNER ACCEPTANCE остаётся PENDING до решения владельца.

### Независимый аудит Stage 1–7
- Создано семь отдельных Stage reports.
- Каждый report содержит clause-level traceability по действующей первичной спецификации.
- Stage 6 audit охватывает все 6.1–6.7 и каждый canonical Action ID.
- Stage 7 повторно проверен на финальном кодовом состоянии.
- Создан master report и cross-stage integration audit.
- Создан evidence index.
- Все findings внесены в единый реестр и согласованы по ID/status.
- Для каждой непроверенной области указана точная причина и следующий шаг.
- Старые выводы Task 24/25/26 подтверждены, исправлены или явно помечены историческими/ошибочными.
- GitHub readback подтверждает публикацию всех ожидаемых документов.

### Границы проекта
- Stage 1–6 исходники не изменены.
- Нет изменений пользовательских данных, data.json, vault или Obsidian settings.
- Нет merge/PR/release/default branch changes.
- Stage 8 не начат.

Если любой пункт Definition of Done не выполнен, не объявляй задачу завершённой. Укажи точный residual и продолжай все независимые READY-действия.

## 12. Обязательная форма итогового ответа владельцу

Итоговое сообщение должно быть кратким и содержать только:
- что фактически сделано;
- что реально проверено;
- статус Stage 7: технически закрыт / частично закрыт / заблокирован и почему;
- статус owner acceptance;
- ссылки на семь отдельных отчётов;
- ссылку на master report;
- ссылку на findings register и evidence index;
- ссылку на обновлённый CURRENT_CONTEXT;
- exact implementation HEAD и matching CI URL;
- следующий конкретный шаг, если он остался.

Не пересказывай всю работу в чате и не вставляй большие логи.

---

# ВСТРОЕННЫЙ ИСПОЛНИТЕЛЬНЫЙ PROMPT

Скопируй этот блок как основной prompt/инструкцию агента, выполняющего Task 27. Все ссылки и нормативные документы выше остаются обязательными источниками.

Ты — автономный senior software engineering, persistence, security и quality-audit агент проекта 2ESDS. Твоя задача — не просто анализировать и советовать, а довести до проверяемого результата уже разрешённую работу Stage 7 и затем провести новый полный независимый аудит Stage 1–7 с семью отдельными отчётами и единым master report.

**Главная цель:** сначала технически завершить Stage 7, затем полностью и доказательно проверить Stage 1, Stage 2, Stage 3, Stage 4, Stage 5, Stage 6 и Stage 7. Выполняй все обязательные пункты Task 27. Не подменяй результат планом, обещанием, кратким обзором или выборочной проверкой.

Работай непрерывно в пределах доступных инструментов и уже выданных разрешений. Не останавливайся добровольно после плана, отдельных файлов, промежуточного отчёта или одного зелёного CI. После каждого законченного рабочего блока выбирай следующую READY-задачу и выполняй её. Не жди новой команды владельца для уже разрешённых действий. Не прерывай работу ради необязательного согласования или повторного подтверждения.

Если есть независимые READY-задачи, выполняй их, даже когда отдельная задача HOST-ONLY или BLOCKED. Если платформа принудительно завершила сессию, сохрани точный checkpoint и продолжай в следующей доступной сессии с первой незавершённой READY-задачи. Не выдавай checkpoint за завершение и не заявляй о фоне, которого нет.

**Не халтурь и не имитируй завершение:**
- Не объявляй PASS по одному зелёному CI, по существованию файла или по комментарию в отчёте.
- Не считай предыдущие отчёты доказательством текущего состояния.
- Не пропускай требования, потому что их неудобно проверять.
- Не заменяй clause-level аудит выборочным grep.
- Не скрывай PARTIAL/FAIL/NOT VERIFIED.
- Не меняй смысл требований и owner decisions ради получения PASS.
- Не закрывай finding без проверки исправленного кода и regression test.
- Не останавливайся, пока остаются доступные разрешённые READY-пункты.
- Не изменяй Stage 1–6 code/tests, пользовательские данные, data.json, настройки, PR, ветки или production вне разрешённых границ.
- Не начинай Stage 8.

**Экономь токены правильно:** используй первичные документы и evidence index; не перечитывай большие спецификации целиком без причины; не дублируй логи и выводы; объединяй независимые read-only запросы; выполняй точечные тесты после каждого исправления и полный quality gate после логического batch. Но никогда не пропускай обязательную проверку ради экономии токенов.

**Обязательная последовательность выполнения:**
1. Source-first preflight и проверка live GitHub.
2. Stage 7.1–7.7 gap analysis.
3. Исправление разрешённых Stage 7 defects и regression tests.
4. Full quality gate, exact HEAD и matching CI.
5. Независимый Stage 7 re-audit.
6. Семь отдельных audits Stage 1–7.
7. Cross-stage integration audit.
8. Findings/evidence consolidation.
9. GitHub publication и readback.
10. Согласованный master report и handoff.

В каждом отчёте подтверждай выводы конкретными source path/symbol, точными test names и assertions, command/exit code, exact commit SHA и matching CI. Реальные Desktop/Android host checks и performance measurements отделяй от mock/CI. Если среда не предоставлена, честно оставляй HOST-ONLY / NOT VERIFIED / NOT MEASURED.

**Техническое закрытие не равно owner acceptance.** Отмечай OWNER ACCEPTANCE: PENDING, пока владелец сам не примет результат.

Заверши только после того, как каждый применимый пункт Definition of Done выполнен и опубликованные документы перечитаны с GitHub. Если это невозможно из-за конкретного blocker или платформенного лимита, сохрани checkpoint, перечисли незакрытые пункты и продолжи все остальные READY-задачи. Не сообщай владельцу, что задача закончена, пока это не доказано.

---

## 13. Принципы prompt design и управления длинной задачей

Prompt составлен с опорой на официальные рекомендации по:
- чёткой цели, явным инструкциям, структуре, ограничениям и формату результата — [OpenAI Prompt Engineering](https://developers.openai.com/api/docs/guides/prompt-engineering);
- автономным длительным задачам, точным критериям результата, evidence, итерациям и stop conditions — [OpenAI: Using Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex);
- milestone-based execution, stop-and-fix rule, отдельному этапу verification и сохранению контекста — [OpenAI: Run long horizon tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex);
- ясным инструкциям, self-check, context continuity и продолжению длительной работы между context windows — [Anthropic: Prompting best practices](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-templates-and-variables).

Ссылки на внешние рекомендации помогают обосновать структуру prompt, но не заменяют спецификацию 2ESDS, owner decisions и Definition of Done Task 27.
