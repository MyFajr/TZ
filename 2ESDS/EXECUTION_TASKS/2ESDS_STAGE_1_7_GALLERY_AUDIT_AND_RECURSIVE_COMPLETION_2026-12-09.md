# 2ESDS — Полный аудит Stage 1–7, Gallery UX и рекурсивное завершение

**Task ID:** 2ESDS-STAGE-1-7-GALLERY-RECURSIVE-COMPLETION-2026-12-09  
**Дата:** 9 декабря 2026  
**Статус:** OWNER-AUTHORIZED — автономное выполнение в пределах этого задания  
**Продукт:** Obsidian plugin 2ESDS  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Репозиторий требований и отчётов:** https://github.com/MyFajr/TZ  
**Канонический handoff:** [2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md](../HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md)

---

## 0. Решение владельца и полномочия исполнителя

Владелец передал ИИ/разработчику ответственность за технические решения, аудит, исправления, тестирование, GitHub-работу, интеграцию и выбор безопасного способа завершения. Это прямое разрешение продолжать работу без отдельного подтверждения после каждого пункта, подэтапа, коммита, CI или отчёта.

Исполнитель обязан действовать как автономный senior engineer:

1. Самостоятельно изучить все первичные источники Stage 1–7, историю и фактическую реализацию.
2. Полностью сравнить каждый атомарный пункт требований с актуальным кодом и реальным пользовательским путём.
3. Определить, что оставить, что исправить, что добавить, что удалить/скрыть как неподдерживаемое и что признать неприменимым.
4. Самостоятельно выбрать наиболее надёжное, современное, расширяемое и легко изменяемое решение в пределах принятых продуктовых контрактов.
5. Немедленно выполнять все доступные READY-задачи. Не останавливаться после аудита, плана, одной волны, промежуточного отчёта или первого зелёного CI.
6. После каждого логического блока обновлять доказательства и переходить к следующему READY-пункту.
7. Повторять цикл **audit → decide → implement → test → review → fix → retest → publish → re-audit**, пока не останется полезных и доступных READY-задач.
8. Не запрашивать у владельца обычные технические решения, которые можно принять по спецификации, совместимости, документации и инженерным критериям.
9. Не имитировать бесконечную фоновую работу. Если текущий сеанс/лимит прерывает выполнение, опубликовать точный checkpoint, оставшуюся READY-очередь и следующий конкретный шаг; при следующем запуске продолжить автоматически с него.

### 0.1. Объём и границы

В объём входят:

- полный аудит и сопоставление Stage 1, 2, 3, 4, 5, 6 и 7;
- межэтапная интеграция;
- Gallery UX и все связанные пользовательские сценарии;
- исправления исходников, тестов, схем, адаптеров, интерфейсов и документации, если они непосредственно требуются для закрытия подтверждённых дефектов и принятых критериев;
- GitHub branches/commits/PR, CI, сборка и проверка installable package;
- актуализация handoff, traceability matrix, findings register и execution reports.

**Проверки путём установки плагина в Obsidian на физическом телефоне или Desktop в этом задании полностью исключены.** Не планировать их, не запускать, не ожидать от владельца и не превращать их отсутствие в блокер текущей работы. Не заявлять, что такие проверки выполнены. Статические, unit, integration, contract, DOM/mock, accessibility-structure и package tests, которые можно выполнить в CI без установки плагина в реальный Obsidian, остаются обязательными. Это задание не является Stage 8.

Не изменять реальные пользовательские заметки, vault, Properties/frontmatter, настройки Obsidian, чужие плагины или реальный пользовательский файл данных. Работать только с исходниками, изолированными fixtures и тестовыми адаптерами репозитория.

---

## 1. Проверенное исходное состояние на момент создания задания

### 1.1. Продуктовый репозиторий

- Repository: [MyFajr/2esds](https://github.com/MyFajr/2esds)
- Рабочая ветка: `feature/android-gallery-ux`
- Последний live commit, полученный через GitHub API непосредственно перед созданием задания: **`a8ac95a76a5520043910990650fc561533bfa192`**.
- Этот последний commit изменяет только `dist/2ESDS-Android-install-0.1.3.zip`; он новее SHA `5d900e67b475e5b6ae44607b677653cd153249ca`, указанного в предыдущем handoff.
- PR [#28](https://github.com/MyFajr/2esds/pull/28): OPEN, NOT MERGED, base `delivery/android-installable`, GitHub сообщил mergeable=true.
- CI run [48310213817](https://github.com/MyFajr/2esds/actions/runs/48310213817): SUCCESS на SHA `5bb0be1081480a2bde2dc6672138306d419bf675`.
- Package run [48310227367](https://github.com/MyFajr/2esds/actions/runs/48310227367): SUCCESS на том же SHA `5bb0be1081480a2bde2dc6672138306d419bf675`.
- Package run [48310305791](https://github.com/MyFajr/2esds/actions/runs/48310305791): conclusion `action_required` на последнем SHA `a8ac95a76a5520043910990650fc561533bfa192`. Это НЕ SUCCESS.
- Следовательно, нельзя переносить статус CI/Package с `5bb0be`, `5d900e6` или более ранних SHA на текущий `a8ac95a`. Сначала повторно проверить точные live HEAD, workflow runs и причину `action_required`; получить обязательные зелёные проверки на одном exact SHA.

Предыдущая контрольная точка `5d900e67b475e5b6ae44607b677653cd153249ca` имела подтверждённые CI и Package SUCCESS: 96/96 test files, 916/916 tests; воспроизводимая сборка и ZIP integrity. Это исторически подтверждённое доказательство только для того SHA, а не для текущего HEAD.

### 1.2. Подтверждённые частичные результаты — не считать закрытием всего этапа

- Stage 5 action feedback-profile/message-outcome parity: 121/121 Action IDs, 13 профилей, 16 outcome keys, 0 расхождений — VERIFIED по fixture и тестам на контрольном SHA. Полный поведенческий аудит всех 121 действий всё ещё PARTIAL.
- F06: Palette v2, Background v1 и Callout v1.2 прошли Draft 2020-12 meta-schema validation/compile и ограниченный набор schema/runtime fixtures. Полная проверка package manifest/library-storage envelopes и всех полей остаётся PARTIAL.
- F05: общий icon render path через Obsidian host adapter подтверждён; исчерпывающая матрица icon key → minimum supported Obsidian version остаётся PARTIAL.
- F03: девять вариантов сортировки и часть фильтров/пагинации проверены; полная атомарная трассировка всех исходных требований Stage 5/6 остаётся незавершённой.
- Gallery: прежние отчёты фиксировали незакрытые/неполностью доказанные сценарии Albums, category CRUD/covers/counts, фильтры, bulk actions, preview parity и end-to-end handlers. Проверить заново на live HEAD — не копировать старые статусы.
- Полная атомарная матрица Stage 1–7 не завершена. Текущая Cycle 04 matrix содержит выборочные строки и явно сообщает, что не является построчной трассировкой всех абзацев, подпунктов, таблиц, действий и критериев.
- Старые Stage 1–4 audits от 2026-12-06 — исторические снимки более раннего SHA. Использовать как отправную точку, повторно привязать каждый вывод к live source/test/CI и исправить устаревшие статусы.
- Stage 7 ранее принималась владельцем в части persistence scope; это не отменяет новых подтверждённых расхождений, обнаруженных в последующих интеграционных циклах. Не переоткрывать закрытые пункты без конкретного нового доказательства.

### 1.3. Обязательное live revalidation

В начале работы и перед любым слиянием заново получить через GitHub App:

- текущие HEAD всех участвующих веток;
- историю и diff рабочей ветки относительно `delivery/android-installable`;
- PR #28: base/head SHA, changed files, review threads, checks, mergeability;
- последние CI и Package runs, включая job steps/logs;
- точные SHA файлов сборки и ZIP;
- состояние документов TZ/main.

Исторические SHA и отчёты не являются live truth. При расхождении источников использовать самый свежий проверяемый факт, сохранить историческую запись и добавить superseding addendum.

---

## 2. Нормативные источники — прочитать полностью до окончательных решений

Исполнитель обязан получить актуальное содержимое файлов через GitHub App, а не полагаться на имена, summaries или старые ответы. Рекурсивно перечислить дерево `MyFajr/TZ` и `MyFajr/2esds`, затем открыть все первичные документы, связанные с каждым требованием.

### 2.1. Текущий handoff и Cycle 04

1. `2ESDS/HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md` — newest live addendum является источником последнего контекста.
2. `2ESDS/INTEGRATION_AUDIT/CYCLE_04_STAGE_1_7_ATOMIC_TRACEABILITY_MATRIX.md`.
3. `2ESDS/EXECUTION_REPORTS/CYCLE_04_SCHEMA_UI_AUDIT_AND_CLEAN_PACKAGE_2026-12-09.md`.
4. `2ESDS/INTEGRATION_AUDIT/CYCLE_04_ACTION_REGISTRY_TRACE_F07.md`.
5. `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md`.
6. `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_MASTER_AUDIT_2026-12-06.md`.
7. `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_REAUDIT_2026-12-06.md`.
8. `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_EVIDENCE_INDEX_2026-12-06.md`.
9. Все документы в `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/`.

### 2.2. Stage 1–4

Найти и прочитать первичные спецификации, ADR, implementation plans, audit reports и provenance:

- Stage 1 Foundation: исходное ТЗ, ADR-001, структура, toolchain, composition root, dependency boundaries, strict TypeScript, CI.
- Stage 2 Semantic Classes: все документы Stage 2, включая `2ESDS_STAGE_2_GROK_MASTER_TASK.md`, `2ESDS_STAGE_2_GROK_POST_COMMIT_FULL_INDEPENDENT_AUDIT.md`, `2ESDS_STAGE_2_MISTRAL_FULL_TECHNICAL_AUDIT.md`, `2ESDS_STAGE_2_POST_TRANSFER_AUDIT_AND_ACCEPTANCE.md`, утверждённый каталог Semantic Classes v1.1 и связанные решения.
- Stage 3 Effects / ADR-002: исходное ТЗ эффектов, effect registry/provider contracts, combination rules, lifecycle, ADR-002 и его фактический owner status.
- Stage 4 Rendering Engine: `2ESDS/2ESDS_STAGE_4_RENDERING_ENGINE_IMPLEMENTATION_SPEC.md`, `2ESDS/HANDOFF_STAGE_4_GROK.md`, Stage 4 audit и все связанные ADR/решения.

### 2.3. Stage 5

Прочитать весь Stage 5 комплект:

- `2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md`;
- `2ESDS/STAGE_5/README.md`;
- документы 5.1–5.8;
- `2ESDS/STAGE_5/06_ACTION_RECORDS.md` — все 121 Action ID;
- interaction/data contracts, visual system, wireframes, components/commands, completeness audit;
- актуальные owner decisions и изменения после принятия Stage 5.

### 2.4. Stage 6

Прочитать весь Stage 6 комплект:

- `2ESDS/STAGE_6/README.md`;
- `2ESDS/STAGE_6/SPECIFICATION/README.md`;
- `00_SCOPE_AND_GOVERNANCE.md`;
- `01_ARCHITECTURE_AND_BOUNDARIES.md`;
- `02_SHARED_CONTRACTS_AND_CAPABILITIES.md`;
- `06_1_UI_FOUNDATION.md` … `06_7_INTEGRATION_QA_ACCEPTANCE.md`;
- `09_AI_EXECUTION_PROTOCOL.md`, `10_RESEARCH_AND_DECISIONS.md`;
- все актуальные Wave 12–18, evidence ledgers, acceptance reports, owner decisions и исправления.

### 2.5. Stage 7

Прочитать весь Stage 7 комплект:

- `2ESDS/STAGE_7/01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION.md`;
- `2ESDS/STAGE_7/24_STAGE_7_FINAL_RECURSIVE_CLOSURE_AND_STAGES_1_7_AUDIT.md`;
- все последующие continuation tasks, reports, audit evidence и документы 7.1–7.7;
- ADR и migration/storage contracts.

### 2.6. Документы владельца, переданные в текущий контекст

Обязательно учитывать как нормативные проектные источники и сверить с кодом:

- `2ESDSCallout_специф_согласов_v1.2(1).md` — согласованный визуальный контракт 12 штатных Callout families, aliases, `failure → danger`, цветовые роли, geometry, contrast, fixed appearance и границы применения.
- `2ESDS_ТЗ_семантические_классы_и_визуальная_система.txt` — полная система 30 Semantic IDs, 5 групп, структурные слоты, таблицы, code/Mermaid, независимость Palette/Background и ограничения CSS/рендеринга.

Если эти документы доступны только в контексте владельца, сохранить их в evidence inventory как supplied owner sources и не придумывать отсутствующие пункты. Не заменять их общей документацией из интернета.

### 2.7. Порядок приоритета

1. Самые свежие явные решения владельца.
2. OWNER-ACCEPTED product specifications и принятые ADR.
3. Первичные документы активного этапа и точные contracts.
4. Текущий исходный код и воспроизводимые тесты — как доказательство фактического состояния, но не как молчаливая отмена требования.
5. Исторические отчёты — только как provenance и подсказка, что перепроверить.
6. Внешние источники — для выбора реализации внутри разрешённых контрактов, но не для изменения продуктового смысла.

Никакое противоречие не исправлять молча: создать conflict record с двумя источниками, риском, выбранным вариантом и объяснением, почему он соответствует последнему решению владельца.

---

## 3. Обязательная атомарная матрица Stage 1–7

Создать или полноценно продолжить единый документ:

`2ESDS/INTEGRATION_AUDIT/STAGE_1_7_ATOMIC_REQUIREMENTS_AND_EVIDENCE_MATRIX.md`

Это должна быть не выборочная таблица и не список общих функций. Нужна полная трассировка **каждого** нормативного пункта:

- каждый заголовок, абзац с требованием, вложенный bullet;
- каждая строка таблицы;
- каждый экран, маршрут, состояние, кнопка, menu item и command;
- каждый Action ID из 121 записей;
- каждый contract field, schema field и enum value;
- каждое ограничение, ADR decision и inter-stage dependency;
- каждый acceptance criterion и обязательный test case;
- каждый error/recovery/rollback/cancel/undo path.

Для каждого атомарного требования обязательны поля:

| Поле | Содержание |
|---|---|
| Requirement ID | Стабильный уникальный ID, не совпадающий с Action ID/Semantic ID |
| Stage / section | Этап и точный раздел/пункт первичного источника |
| Source | Файл + точная ссылка/anchor + формулировка требования |
| Priority | P0/P1/P2 по исходному источнику; не повышать самостоятельно |
| Owner status | ACCEPTED / REQUIRED / PROPOSED / OPEN / BLOCKED |
| User scenario | Что реально делает пользователь |
| Entry point | Экран, кнопка, command, menu, route |
| Action | Точный Action ID, если применимо |
| Implementation | Файл, symbol, type, function, adapter |
| Data contract | Schema/model/repository port/operation |
| Persistence | Durable effect, readback, rollback, recovery |
| Test evidence | Точный test file + test name + что именно доказывает |
| CI evidence | Exact run URL + exact tested commit SHA |
| Status | Один из статусов ниже |
| Residual | Что осталось и следующий конкретный шаг |

Статусы: `VERIFIED`, `PARTIAL`, `MISSING`, `BROKEN`, `BLOCKED`, `NOT VERIFIED`, `NOT MEASURED`, `NOT APPLICABLE`, `PROPOSED`, `ACCEPTED`. Не использовать PASS как общий статус требования без ссылки на конкретную проверку.

Правила доказательности:

- Наличие класса, Action ID, интерфейса, кнопки, файла, схемы или handler не доказывает завершённый пользовательский сценарий.
- Тест, проверяющий только наличие текста/класса/DOM-узла, не доказывает работу операции.
- Каждый mutating flow должен прослеживаться от точки входа до use case, repository, durable outcome, readback и обновлённого UI.
- Любой SUCCESS должен соответствовать реальному подтверждённому результату; no-op, неподдерживаемая capability или отсутствие persistence не могут маскироваться под SUCCESS.
- Для PARTIAL/MISSING/BROKEN всегда указывать reproduction/контекст, точный код, root cause и следующий шаг.
- Если требование действительно не применимо, дать обоснование и ссылку на источник.

Одновременно поддерживать отдельный findings register:

`2ESDS/INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md`

Для каждого finding: ID, severity, источник, reproduction, actual/expected, root cause, файлы/symbols, зависимость, исправление, regression test, exact SHA/CI и disposition. Закрывать finding только после повторного теста и readback.

---

## 4. Проверка по каждому этапу

### Stage 1 — Foundation / архитектурный фундамент

Перепроверить на актуальном исходнике:

1. Структура feature-oriented modular monolith: `app/`, `core/`, `features/`, `platform/`, единый entrypoint и Composition Root.
2. Направление зависимостей: Core не импортирует Obsidian API, DOM, UI framework, concrete storage или platform adapters.
3. Единственность composition root и отсутствие конкурирующих bootstrap/registries/dispatchers.
4. TypeScript strictness, типизированные public contracts, отсутствие необоснованных `any`/unsafe casts.
5. Package scripts: typecheck, lint, format, tests, build, package validation.
6. CI workflow, exact SHA binding, package reproducibility, dependency policy.
7. Android-safe runtime boundary: отсутствие Node/Electron/fs-only API в runtime bundle.
8. Lifecycle ownership: cleanup listeners, observers, timers, async jobs, views.
9. `AGENTS.md`, ADR и реальные границы модулей согласованы.
10. Нет неиспользуемых слоёв, дублирующих адаптеров, циклов, dead code и фальшивых abstraction layers.

Старый Stage 1 audit 2026-12-06 подтверждал архитектурные границы на SHA `4a1ce1b…`, но не доказывает состояние текущего HEAD. Сохранить подтверждённые выводы, если они повторно подтверждены; обновить только устаревшие.

### Stage 2 — Semantic Classes

Проверить:

1. Ровно 30 утверждённых Semantic IDs и неизменный стабильный порядок.
2. Ровно 5 утверждённых групп состава 6/8/4/5/7.
3. Неизменность definitions, group membership и public API.
4. Registry/catalog/validators и экспортируемые типы.
5. Полная матрица 435 пар: исходное распределение 32 ALLOWED / 12 DISALLOWED / 39 CONTEXTUAL / 352 UNDECIDED — перепроверить по утверждённому первоисточнику, не копировать числа без readback.
6. UNDECIDED никогда не повышается автоматически до ALLOWED.
7. Диагностика запрещённых/неопределённых комбинаций.
8. Совместимость с Stage 3 effects и Stage 4 render plan.
9. Везде используется один canonical registry, без локальных дубликатов IDs/групп.
10. Stage 2 owner-approved definitions не изменять ради упрощения реализации.

Старый audit сообщает PASS для 30 IDs/5 групп/435 пар на более раннем SHA. Подтвердить актуальные файлы и tests; не переизобретать уже работающую модель.

### Stage 3 — Effects / ADR-002 / Callout contracts

Проверить:

1. Границу semantic classification → effects → rendering.
2. Effect registry, provider contracts, допустимые параметры и capability policy.
3. Composition validation: maxLayers, порядок, conflicts, deterministic behavior.
4. Lifecycle, cleanup, failure handling и отсутствие побочных эффектов в note content.
5. Реальный статус ADR-002. Если он PROPOSED/не принят, не вводить production parser, новый Markdown syntax или CM6 semantic decorations.
6. Не использовать `:::` как синтаксис проекта.
7. CSS/effect input проходит строгую валидацию и не позволяет инъекцию.
8. Согласованный Callout v1.2: 12 семейств `note`, `info`, `tip`, `warning`, `danger`, `success`, `question`, `example`, `quote`, `abstract`, `bug`, `todo`; штатные aliases; принятое `failure → danger`; unknown/custom callouts не перекрашиваются принудительно.
9. Для каждого семейства проверяются независимые color roles, фон, текст, title, icon, border, links, geometry, logical border sides, gradients/fallback, shadows и reduced motion — в объёме утверждённого v1.2.
10. Контраст текста проверяется по худшему участку градиента; целевые критерии — WCAG AA 4.5:1 для обычного текста и 3:1 для крупного текста, значимых границ/иконок.
11. Проверить фактическое сопоставление `important` с `tip` и все aliases на основе поддерживаемой модели Obsidian; не полагаться только на имя CSS variable.
12. Ни один новый callout family или `st-*` класс не создаётся без owner-approved source.

### Stage 4 — Rendering Engine

Проверить:

1. Palette и Background — независимые сущности, независимые apply/clear/replace actions и независимые Render Plans.
2. Validators, normalization, render plan builder, Palette Engine, Background Engine, effect runtime и StylingController.
3. Поведение при отсутствии/невалидности одной поверхности: не создавать фиктивный placeholder второй поверхности и не сбрасывать исправную поверхность.
4. CSS scoping и ownership: применение/снятие не затрагивает обычные заметки/чужие плагины; cleanup удаляет только принадлежащие ESDS variables/styles.
5. Никаких global theme overrides и зависимости выбранной палитры/фона от темы Obsidian/ОС.
6. 30 Semantic IDs отображаются по утверждённым ролям.
7. Structural slots H1–H6, inline code, fenced code, syntax tokens, Mermaid container — отдельные структурные слоты, а не новые Semantic IDs.
8. Таблицы: различия по цвету текста/типографике колонок; никаких отдельных фонов table cells/rows/columns.
9. Reading View и Live Preview имеют раздельные host adapters, но используют общий domain/render-plan контракт.
10. Apply/clear/replacement, lifecycle, re-render, view unload и failure cleanup проверяются unit/integration tests.
11. Callout CSS/renderer соответствует загруженной спецификации v1.2, включая logical inline/block padding contract.
12. CSS emission принимает только закрытые типизированные грамматики/структурированные значения; не принимать raw CSS strings, arbitrary selectors или executable values.

### Stage 5 — UX/UI и продуктовые контракты

Проверить весь OWNER-ACCEPTED product baseline и Stage 5 5.1–5.8:

1. Информационная архитектура Palette и Background, их независимость.
2. Gallery-inspired Home, catalogs, albums/categories, object cards, detail/preview/editor.
3. Все wireframes, states, commands, menus, filters, sort, search, favorite, recent, recently added, history, trash.
4. Полные 121 Action Records: ID, input, capability, context, confirmation, feedback profile, message outcomes, cancellation/undo/retry.
5. 13 feedback profiles и 16 outcome keys — exact parity уже проверялась, повторно подтвердить актуальный fixture и все 121 records.
6. Все product decisions, G-01/G-09/G-10/G-11-C, accessibility и unsaved-change contracts.
7. Устаревшие/противоречивые требования сопоставить с последним решением владельца; не удалять историю.
8. Не смешивать принятый дизайн, proposed recommendations и owner-only gates.

### Stage 6 — UI implementation

Провести полноценный action-by-action и user-flow audit 6.1–6.7:

1. UI primitives, fixed product shell, localization, accessible labels, focus, keyboard, touch target definitions.
2. Navigation: routes, back stack, home, mobile Ribbon/command entrypoints, duplicate view prevention, modal close, focus restoration.
3. Gallery catalogs: Palette и Background отдельно; albums/categories с реальными covers, names, counts; search, category scope, sort, filters, grouping, favorites, recents, recently added.
4. Все 121 actions: actual visible placement, availability reason, typed input, handler, use case, persistence effect, feedback, error, confirmation, cancellation, undo/retry.
5. No dead buttons, fake-success handlers, placeholder success or invisible required operations.
6. Preview: большой live preview, navigation previous/next within current filtered sequence, apply/favorite/delete/edit/close; actual render-plan parity; no mutation before explicit apply/save.
7. Palette preview covers all semantic roles, headings, pronunciation/IPA, translation, foreign word and single grapheme, table text roles and all 12 Callout families.
8. Background preview covers all supported layers and composites in the same order as actual render pipeline.
9. Editors: separate Palette and Background models, draft lifecycle, field-level validation, unsaved changes, save/cancel/reset, revision conflict.
10. Selection: long-press/checkbox, select all/clear/invert where specified, query snapshot, stable selection across paging, typed bulk actions and per-item outcomes.
11. Category management: create with required name, rename, cover, pin/hide, reorder, move, merge, delete with explicit disposition, Trash and restore.
12. All controls must be reachable and wired through the existing typed action/application layer; no business logic directly inside DOM handlers.
13. Persisted preferences rehydrate and remain deterministic; stale async query responses cannot overwrite newer state.
14. Pagination/cursor continuation has no gaps or duplicates; page size follows the existing approved policy; do not introduce arbitrary category/object limits.
15. Virtualization: verify whether the accepted Stage 6 contract requires actual DOM virtualization. If required, implement bounded DOM rendering preserving focus/selection/accessibility. Pagination alone must not be called virtualization.
16. Loading, empty, filtered-empty, error, unsupported, conflict, partial success and cancellation states are explicit and localized.

### Stage 7 — Data / persistence / exchange

Re-audit all clauses 7.1–7.7 against actual source and tests:

**7.1 Schema and compatibility**
- Full PaletteV2/BackgroundV1 payloads and versioned library envelopes.
- Categories, covers, stable IDs, metadata, favorites, preferences, recents/activity, TrashRecord, provenance, hashes and timestamps where required.
- Schema registry, external refs, migration compatibility and unknown-field preservation policy.
- JSON Schema Draft 2020-12 meta-schema/compile and exhaustive valid/invalid corpora.
- Schema validation plus typed domain/business validation; do not pretend JSON Schema alone enforces every domain invariant.

**7.2 Repository/storage**
- One repository boundary and production Obsidian adapter using supported host API.
- Durable writes, revision/generation/CAS, concurrent sessions, stale-write rejection, readback and startup hydration.
- Fail-closed on missing/corrupt/unreadable state; no false success.
- Failed write/readback preserves last known good generation and blocks unsafe subsequent mutation.
- Preserve unrelated envelope fields without touching real user data.

**7.3 CRUD/categories/Trash**
- Create/read/update/duplicate with stable IDs.
- Typed Palette/Background category separation.
- Category create/rename/reorder/merge with preview and explicit content disposition.
- Reversible trash/restore/permanent delete for objects and categories.
- Cover references, counts, ordering, timestamps, references and recovery.
- Bulk operations return per-item outcome reports.

**7.4 Favorites/recents/preferences/activity**
- Persisted favorites and preferences.
- Distinguish open/use/apply events; never invent timestamps for unknown historical events.
- Durable activity history, retention/clear semantics, reload behavior.
- Clearing history must not delete objects, favorites, categories or Trash.

**7.5 Import/export/ZIP**
- Single JSON import for Palette and Background through an actual UI entrypoint; separate typed validators.
- ZIP formats for single objects, typed sets/categories, selected objects and full library as required by the accepted contract.
- Manifest is versioned package metadata, never a Palette/Background payload.
- Preflight/dry-run, conflict preview, explicit skip/duplicate/update/replace policy.
- SHA-256 integrity, CRC32 as corruption checksum only, central/local header consistency, actual byte counts.
- Zip Slip/path traversal, absolute paths, duplicate/overlap paths, symlink/special entries, unsupported/encrypted/multivolume archives, UTF-8 names.
- Existing canonical limits from source documents: ZIP <=50 MiB, total unpacked nested tree <=150 MiB, <=10,000 entries, max depth 3 including source archive. Verify exact source and boundary tests; do not silently change approved values.
- Bounded chunk processing, progress, cancel, cleanup, operation journal, idempotency, interrupted import recovery and truthful partial outcomes.
- Reproduce and re-test the previously reported SIZE_MISMATCH regression; do not weaken integrity checks.

**7.6 Backup/restore**
- Backup includes only library-owned records/preferences/history/Trash required by contract.
- Restore preflight plan, isolated staging, schema/hash validation, atomic generation switch or proven equivalent.
- Previous generation remains recovery point until readback verifies restored generation.
- Fault injection at each stage; cancellation and failed save/readback leave previous state intact.

**7.7 Migrations/journal/recovery**
- Explicit schema versions, known migration paths, idempotence, backup-before-migration, forward/future version protection.
- Unknown newer schemas are never overwritten by older code.
- Operation journal stores enough information for idempotent retry/recovery.
- Interrupted import/restore/migration cannot report success or permit unsafe mutation in uncertain state.
- Test corrupt, partial, duplicate IDs, broken refs, unknown fields, stale generation, concurrency, hash mismatch, failed backup/commit, interruption and restart/readback.

---

## 5. Современное техническое решение — выбранные ориентиры

Не переписывать пригодную архитектуру ради моды. Продолжать принятую основу: **feature-oriented modular monolith + Vanilla TypeScript + native DOM/Obsidian API + typed application/use-case layer + repository ports/adapters + один Composition Root**.

### 5.1. UI and responsive architecture

- Оставить один UI runtime и существующие компоненты; не добавлять React/Vue/Svelte или тяжёлую UI-платформу без доказанной необходимости.
- Строить адаптивность по фактической ширине доступной области плагина, а не по названию устройства или фиксированному типу телефона/ПК.
- Использовать compact / medium / expanded layout decisions. Для compact сохранять утверждённую нижнюю навигацию из пяти разделов; для более широкого контейнера рассмотреть navigation rail/sidebar и list-detail split, если это не нарушает принятый продуктовый контракт.
- Сохранять состояние при изменении размеров контейнера и переключении layout.
- Не использовать Android Jetpack/Compose библиотеки внутри Obsidian plugin: рекомендации Android применяются как UX/layout reference, а реализация остаётся web DOM/CSS в рамках G-04.
- Для CSS responsive logic предпочесть CSS container queries/media queries; ResizeObserver использовать только там, где нужна измеряемая JS-логика, с обязательным cleanup.
- Использовать list-detail для расширенных контейнеров, если это даёт реальную пользу и не дублирует view logic.

Официальные ориентиры:
- Android window size classes: https://developer.android.com/develop/adaptive-apps/guides/use-window-size-classes
- Responsive navigation and list-detail: https://developer.android.com/develop/ui/views/layout/build-responsive-navigation
- Adaptive canonical layouts: https://developer.android.com/develop/adaptive-apps/guides/canonical-layouts
- Adaptive apps: https://developer.android.com/develop/adaptive-apps/guides/get-started-with-adaptive-apps

### 5.2. Schema, contracts and evolvability

- Продолжать versioned JSON Schema Draft 2020-12 как machine-readable interchange/schema contract.
- Schema documents должны иметь стабильные `$id`, понятную версию, переиспользуемые `$defs` и корректные `$ref`/external refs; избегать копирования одних и тех же подструктур.
- Для каждого versioned payload иметь явный compatibility/migration path.
- Runtime domain validators остаются обязательными для cross-field/business invariants, которые не выражаются schema достаточно надёжно.
- Не добавлять runtime schema engine без доказанной необходимости. Текущую схему meta-validation выполнять dev/test tooling; Ajv остаётся devDependency, если фактическая архитектура не докажет необходимость и владелец не менял этот контракт.
- TypeScript types и schema должны иметь автоматические parity/fixture tests. Code generation вводить только при доказанном уменьшении drift и с проверяемым reproducible workflow; не создавать две независимые истины.
- Не использовать произвольные string CSS values в payload; структурированные типы для gradients, shadows, geometry, enums и safe value grammars.

Официальный стандарт: https://json-schema.org/draft/2020-12/

### 5.3. Data and performance

- Одна canonical repository boundary; не создавать второй storage adapter.
- Typed use cases, deterministic operation results, revision-aware writes, durable readback.
- Cursor pagination и lazy rendering; сохранять стабильность selection/query при подгрузке.
- Реальную virtualization добавлять/сохранять только согласно принятому требованию и с тестами на focus, keyboard, accessibility, selection, scroll и item identity.
- Не вводить лимит 25 элементов/категорий; крупные библиотеки должны масштабироваться порционной обработкой.
- Search debounce, cache invalidation и cancellation должны иметь lifecycle owner.
- Не выполнять полный scan/rerender библиотеки на каждый символ поиска или повторно на каждый render.
- Не добавлять event sourcing, микросервисы, тяжёлый DI, новый plugin system или крупные зависимости без измеримого обоснования.

### 5.4. Decision protocol

Для спорных решений выбрать вариант по следующему порядку:

1. Совместимость с последним owner-accepted контрактом.
2. Безопасность данных и отсутствие false-success.
3. Минимальная сложность и отсутствие дублирования.
4. Расширяемость через typed interfaces/versioned schemas.
5. Тестируемость и возможность миграции.
6. Производительность на большой библиотеке.
7. Совместимость с поддерживаемым Obsidian API и web runtime.
8. Актуальные официальные стандарты и документация.

Для каждого значимого решения добавить короткий ADR/addendum или decision record: проблема, варианты, выбранный вариант, последствия, migration impact и evidence. Не превращать исследовательскую рекомендацию в owner-approved product behavior, если она меняет пользовательский смысл.

---

## 6. Gallery UX — отдельный обязательный end-to-end поток

Референс — Samsung Gallery Albums, адаптированный к библиотеке Palette/Background. Сохранять собственную визуальную систему 2ESDS.

Обязательно проверить и довести:

1. Пять destinations: Palette, Background, Favorites, Recents, Menu.
2. Закреплённая навигация в compact layout; на широком контейнере — согласованная адаптивная навигация.
3. Верхняя зона поиска и overflow.
4. Реальные Album/category tiles с visual cover/thumbnail, user-facing name и достоверным count.
5. Полный список категорий без скрытого ограничения первыми 12/25 элементами.
6. Palette и Background имеют разные каталоги, фильтры, категории, preview и actions.
7. Create category требует typed name; rename, cover, pin/hide, reorder, move/merge/delete работают по реальному model contract.
8. Удаление категории требует явного disposition её объектов: перенести в uncategorized, переместить в другую категорию или отменить — только если эти варианты соответствуют текущему Stage 7 contract.
9. Hidden categories корректно разделены между browse и management.
10. Sort/filter/group: все критерии из Stage 5, включая name, category, created/modified/used timestamps, favorites/recents и date grouping.
11. Favorites, Recents, Recently Added, History и Trash — разные понятия и не подменяют друг друга.
12. Card preview достаточно велик для узнаваемости объекта; большой modal/detail preview занимает согласованную долю доступного view.
13. Preview previous/next перемещается внутри текущего query/filter/sort scope.
14. Apply с карточки и из preview приводит к одинаковому use case/result.
15. Bulk selection поддерживает long-press/checkbox, select all/clear selection, typed bulk actions, per-item outcomes.
16. Bulk move/delete/favorite/export/copy не смешивают типы Palette/Background.
17. Все видимые controls работают или имеют ясное disabled reason. Нет декоративных кнопок, скрытых no-op и fake-success.
18. Русская локализация покрывает все видимые UI labels, menus, dialogs, errors, empty states и accessibility names.

Каждый пункт подтверждается сквозным тестом или отдельной доказательной трассировкой, а не наличием надписи.

---

## 7. Рекурсивный план выполнения — не ждать новых заданий

Работать по зависимостям, но не создавать паузы между пакетами.

### Package A — Live source intake

- Re-fetch current branches, PR #28, commits, CI/Package runs.
- Enumerate full docs/code trees through GitHub App.
- Read all primary Stage 1–7 specs and owner-supplied docs.
- Identify superseded decisions and conflict records.
- Build atomic requirement inventory and READY queue.

**Gate A:** every source is listed; every requirement atom has an ID or a documented reason for exclusion; current code baseline is exact.

### Package B — Stage 1–4 revalidation

- Rebind historical Stage 1–4 audits to current code.
- Verify architecture, semantic registry, effects/ADR-002 and rendering contracts.
- Fix only confirmed defects within the authorized scope.
- Add regression tests and update findings.

**Gate B:** all feasible P0/P1 defects in Stage 1–4 are closed or have a precise dependency; no owner-approved invariant is broken.

### Package C — Stage 5 contract and action registry

- Re-read all Stage 5 primary sources.
- Revalidate all 121 Action Records and 13 profiles/16 outcomes.
- Trace each action to actual UI entrypoint, capability, typed input, handler, use case, repository operation, feedback/localization and tests.
- Preserve verified 121-row parity; do not assume parity means behavior is complete.

**Gate C:** no unclassified action; each action is verified, explicitly unavailable with reason, or recorded as a concrete residual.

### Package D — Stage 6 Gallery and UI completion

- Trace 6.1–6.7 requirements.
- Implement missing Gallery UX, preview, editors, category management, selection and bulk flows.
- Fix all dead buttons/placeholders and persistence wiring.
- Verify lifecycle, accessibility structure and responsive layout with automated tests.

**Gate D:** every visible user flow reaches a real typed action and truthful result.

### Package E — Stage 7 persistence and exchange

- Reconcile 7.1–7.7 schemas, repository, durable writes, CRUD, categories, Trash, favorites, recents, activity, import/export, ZIP, backup/restore and migration.
- Add missing schema and runtime validation corpora.
- Exercise failure/recovery/idempotency and archive boundary tests.
- Ensure UI updates only after confirmed durable outcomes.

**Gate E:** no open P0/P1 data-integrity/security defect; all required operations have real tests and exact evidence.

### Package F — Cross-stage integration

Trace the complete chains:

- Stage 2 semantic registry → Stage 3 effect policy → Stage 4 render plan.
- Stage 4 Palette/Background engines → Stage 5 contracts → Stage 6 UI actions.
- Stage 5/6 operations → Stage 7 repository/storage/import/restore.
- 30 Semantic IDs, Callout v1.2, Palette v2, Background v1, package manifest, categories, Trash, bulk operations and backups remain consistent across boundaries.

Find and remove duplicated contracts, false success, stale capability maps, inconsistent enums, dead UI routes and stale docs. Fix the root cause, not only the symptom.

### Package G — Quality, package and integration decision

- Run all project-defined checks; inspect `package.json`, workflows and scripts first.
- Typecheck, lint, format, unit, integration, contract, security/fault injection, build, package validation.
- Inspect exact diff, dependency changes, runtime bundle, generated artifacts, manifest/version and ZIP.
- Run CI and Package on the same exact final SHA.
- Resolve failures; do not stop after the first green CI if READY tasks remain.
- Decide whether PR #28 can safely be merged into `delivery/android-installable`; use repository policy and evidence. The owner has delegated this decision. Merge only after all merge gates below pass. Do not merge to default `main` merely for convenience.
- Do not publish a release/tag unless it is required to produce the agreed deliverable and is demonstrably safe; record why.

### Package H — Publish and recursive rescan

- Update final matrix, findings register, execution report, current context and handoff.
- Read every changed document back from GitHub and compare blob SHA/content.
- Re-fetch product HEAD and exact workflow runs.
- Re-scan the full source inventory and READY queue.
- If READY remains, continue immediately with the next task.
- If session stops, leave a resumable checkpoint and exact next operation.

---

## 8. GitHub and Git discipline

1. Use the connected **GitHub App / GitHub integration** for repository reads, writes, branches, commits, PRs and workflow inspection. Do not use ad-hoc file transfer or an improvised external push route.
2. Work from the live verified product branch/HEAD. Do not trust the SHA in this document after a new commit appears.
3. Keep changes in a dedicated feature branch based on the latest verified product HEAD. Do not edit the default branch directly.
4. No force-push, hard reset, destructive rebase or history rewrite.
5. Never overwrite another agent's newer commit. Fetch latest state and reconcile.
6. Make small logical commits with clear messages. Keep source, tests and package artifacts consistent.
7. Do not commit generated ZIP/bundle unless the repository's existing package workflow requires it; follow the repository's canonical reproducible package process.
8. PR #28 is OPEN. Review all changed files and review threads before deciding merge. Update PR description with current evidence and residuals.
9. **Merge authority is delegated:** if PR #28 or a successor PR has exact-SHA green CI and Package, all P0/P1 findings are closed, diff is reviewed, no data/schema migration risk remains unresolved, and target branch is correct, the executor may merge using the safest repository-supported method. Record merge SHA and post-merge CI. If any condition is false, do not merge yet; continue fixing.
10. Do not release/tag by default. A release is a separate delivery decision; a verified install ZIP in the repository is sufficient unless the technical completion requires otherwise.
11. All documentation writes to `MyFajr/TZ` must be committed through GitHub App, then read back and verified.

---

## 9. Required quality gates and evidence

Before choosing commands, inspect the live scripts and CI workflow. Do not assume names or tool versions.

At minimum, execute all applicable project gates:

- TypeScript strict typecheck.
- ESLint.
- Prettier/format check.
- Unit tests.
- Integration tests.
- Contract and schema meta-validation.
- Schema/runtime parity fixtures.
- Action registry and all-121 trace tests.
- DOM/UI flow tests that exercise actual handlers and use cases.
- Persistence repository contract tests.
- Concurrency/revision/readback/failure-injection tests.
- ZIP integrity, path safety, size/depth/entry boundary tests.
- Import/export round-trip and idempotency tests.
- Backup/restore and migration/recovery fault-injection tests.
- Production build.
- Package manifest/version/inventory validation.
- Reproducible build check.
- SHA-256 and ZIP structure/entry integrity verification.

For each run, record:

- exact command;
- exit code and real result;
- test files and test count from raw runner output;
- Node/npm/tool versions where relevant;
- exact commit SHA;
- exact GitHub Actions run/job URLs;
- logs for failures;
- whether the workflow step actually ran or was skipped.

**CI PASS and Package PASS must refer to the same exact product SHA.** A passing run on a parent commit does not validate a later commit. A package run with `action_required`, skipped steps, cancelled status or missing artifacts is not PASS.

Tests must fail when the behavior regresses. Do not inflate test counts with snapshots or assertions that only check labels/DOM presence. For each high-risk scenario include a negative/failure case and a successful recovery case.

---

## 10. Merge and completion gates

Merge PR #28 (or a successor PR into the approved delivery branch) only if:

- current base/head are re-fetched;
- every changed file has been reviewed;
- no unexplained unrelated changes exist;
- all P0/P1 findings in the authorized scope are closed;
- all 121 actions have an explicit truthful disposition and no enabled fake-success path;
- Stage 1–7 matrix has no unclassified requirements;
- all accepted cross-stage contracts remain intact;
- exact-SHA CI and Package both SUCCESS;
- final install ZIP was built from the same exact source HEAD and independently validated;
- no unresolved destructive migration/data integrity risk exists;
- PR is mergeable and merge method preserves a useful history;
- post-merge checks are triggered and reviewed.

If a lower-priority P2/P3 item is genuinely non-blocking, document why, impact, exact next step and owner/dependency. Do not silently drop it.

The task is technically complete when no useful in-scope READY work remains, all required evidence is published and readback-verified, and every residual is explicitly classified. This does not claim that a real Obsidian installation was tested; such testing is outside this task.

---

## 11. GitHub publication contract

Create/update these canonical files; if a similarly named file already exists, update it instead of creating duplicates:

1. `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_ATOMIC_REQUIREMENTS_AND_EVIDENCE_MATRIX.md` — full atomic matrix.
2. `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md` — append-only findings register.
3. `2ESDS/EXECUTION_REPORTS/STAGE_1_7_GALLERY_RECURSIVE_COMPLETION_REPORT_2026-12-09.md` — detailed final report and all exact evidence.
4. `2ESDS/EXECUTION_REPORTS/STAGE_1_7_GALLERY_RECURSIVE_PROGRESS_2026-12-09.md` — rolling progress, READY queue and exact next action.
5. `2ESDS/CURRENT_CONTEXT.md` — append-only newest active checkpoint; never erase historical decisions.
6. `2ESDS/CONTEXT_CHANGELOG.md` — append-only publication entry.
7. `2ESDS/HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md` — append-only dated addendum pointing to this task and newest exact product/doc HEADs.

After writing, read back every changed file from GitHub. Include the exact document blob SHA, product commit SHA, CI run IDs, Package run IDs, package SHA-256, PR/merge status, tests, closed findings and residuals. Do not claim a file was published until readback succeeds.

### 11.1. Grok response to the owner

In the Grok chat, do not paste the task, long explanation, report details, logs, or implementation summary. Reply only with direct GitHub links to the completed report/index, findings, current handoff and final installable package/PR/CI where applicable. If work is interrupted, link the progress checkpoint and state in that GitHub document that READY tasks remain. Never report completion while work remains.

---

## 12. Final execution rule

Do not return a plan instead of doing the work. Do not wait for another owner message between independent tasks. Do not stop because one task is blocked while other READY tasks remain.

At every cycle:

1. Fetch the live GitHub state.
2. Read the next relevant primary source.
3. Pick the highest-priority unblocked requirement.
4. Trace its actual implementation.
5. Make the smallest complete fix.
6. Add a meaningful regression test.
7. Run focused and full checks.
8. Review the diff and exact SHA.
9. Publish evidence and update the READY queue.
10. Repeat.

Pause only when no safe READY task remains or a genuine external permission/infrastructure blocker prevents all remaining work. Before pausing, publish the exact reason and the next executable step.

**Owner's intent:** make the agreed 2ESDS product genuinely complete, coherent and maintainable. Preserve working code, fix root causes, choose extensible solutions, and leave GitHub as the complete source of truth so the owner never has to repeat the task or reconstruct context.
