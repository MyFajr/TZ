# 2ESDS — полный независимый аудит Stage 1–7 и закрытие остаточных требований после ad655de

**Дата:** 8 декабря 2026  
**Тип:** обязательное техническое задание на продолжение существующего проекта  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Репозиторий спецификаций:** https://github.com/MyFajr/TZ  
**Рабочая ветка:** feature/android-gallery-ux  
**Проверенная исходная точка:** ad655decf7ada9649289dabe8241fa02e8dc1694  
**Область:** Stage 1–7. Stage 8 не начинать.

## 0. Главное поручение и непрерывная работа

Проведи полный независимый аудит всего 2ESDS по этапам Stage 1–7. Не ограничивайся Gallery UI и не считай предыдущие этапы закрытыми только потому, что когда-то для них проходили тесты.

После аудита устрани все подтверждённые, воспроизводимые и разрешённые дефекты, мешающие утверждённым требованиям Stage 1–7. Продолжай реализацию, тестирование и перепроверку до отсутствия доступных READY-задач. Не останавливайся после одного отчёта, одного исправления или одного зелёного CI.

Это продолжение существующего проекта, а не переписывание 2ESDS с нуля. Сохраняй работающий код, архитектуру, модели данных, пользовательские решения, совместимость и историю. Для каждого изменения сначала установи точное требование и причину дефекта. Не выполняй массовые рефакторинги без доказуемой пользы.

Владелец разрешает самостоятельно принимать технические решения по способу реализации в границах принятых продуктовых контрактов: выбирать современное, поддерживаемое, Android-friendly и расширяемое решение, проверять текущие практики и документацию, добавлять тесты и закрывать технические пробелы. Это не разрешает менять смысл принятых owner decisions, публичные пользовательские форматы или схемы без миграционного плана.

**Рекурсивный цикл обязателен:** после каждого завершённого блока проверь точный commit SHA, обнови матрицу требований и READY/BLOCKED/DONE, выбери следующую логическую READY-задачу и начни её автоматически без ожидания нового сообщения владельца. После каждого значимого checkpoint загружай отчёт в GitHub, перечитывай его обратно и продолжай. Цикл прекращается только когда READY-задач в пределах Stage 1–7 не осталось. При вынужденном завершении сессии оставь точный checkpoint с SHA, тестами, изменениями, остатками и следующим шагом.

В чате владельцу предоставляй только ссылки на отчёт/checkpoint, без длинных технических пересказов.

## 1. Исходная точка и проверка последнего отчёта

Отчёт исполнителя:
https://github.com/MyFajr/TZ/blob/main/2ESDS/EXECUTION_REPORTS/ANDROID_GALLERY_UX_POST_F64_FINAL_REPORT_2026-12-08.md

Проверенный commit:
https://github.com/MyFajr/2esds/commit/ad655decf7ada9649289dabe8241fa02e8dc1694

ZIP, заявленный исполнителем:
https://github.com/MyFajr/2esds/raw/feature/android-gallery-ux/dist/2ESDS-Android-install-0.1.2.zip

Сравнение:
https://github.com/MyFajr/2esds/compare/delivery/android-installable...feature/android-gallery-ux

Для ad655de независимо проверен GitHub Actions CI run #679, ID 47925709380, conclusion SUCCESS. Typecheck, Lint, Format check, Test и Build завершились успешно. На момент проверки feature/android-gallery-ux была на 12 commits ahead и 0 behind относительно delivery/android-installable.

Корректный вывод: **CI quality gate PASS для точного SHA ad655de**. Это не доказывает автоматически корректность каждого пользовательского сценария и runtime в Obsidian.

### Не считать независимыми доказательствами

- «573 tests PASS local» — заявление отчёта. CI подтверждает успешный Test step, но доступная сводка не показывает фактическое количество тестов. Получи raw output тест-раннера или лог CI и зафиксируй count.
- SHA-256 ZIP df1e7daf5c61fc74c29b120d47f2060849ee9a2fc788deebefdbe6cc6d1504db указан в отчёте, но на момент аудита не был независимо скачан и пересчитан. Пока статус REPORTED / NOT INDEPENDENTLY VERIFIED.
- В отчёте одновременно «covers» в Closed и «full canvas covers» в Blocked. В коде присутствуют базовые swatch/gradient thumbnails; полноценный composed cover на настоящем Render Plan не доказан.
- «no 12-cap» означает, что удалено ограничение числа quick category chips, но не означает, что выполнен Stage 6 paging contract: renderer каталога всё ещё запрашивает pageSize 12.
- Отсутствие PR не блокирует продолжение разработки; PR/merge не входят в разрешённую работу.

Не смешивай статусы CODE PRESENT, UNIT TEST PASS, INTEGRATION TEST PASS, CI PASS, DESKTOP VERIFIED, ANDROID VERIFIED и OWNER ACCEPTED.

### Подтверждённые source gaps, повторно проверить на актуальном HEAD

| ID | Наблюдение в ad655de | Требуемое действие |
|---|---|---|
| G01 | main-view-renderer.ts renderCatalog запрашивает pageSize 12 | Stage 6 06_3 требует initial pageSize=50 и deterministic cursor pagination |
| G02 | Каталог использует pageIndex, а не cursor request/continuation | Реализовать стабильную cursor pagination, доказать отсутствие пропусков и дубликатов |
| G03 | Category chips выводят cat.categoryId вместо display name | Использовать human-readable category name |
| G04 | Quick strip получает listCategorySummaries(kind) без явного исключения hidden categories | Hidden скрывает только quick access; категория остаётся в полном списке и поиске |
| G05 | Filter panel содержит только favoritesOnly и recentsOnly | Сверить полный approved filter contract и реализовать все утверждённые фильтры |
| G06 | Sort options ограничены name, updatedAt, lastOpenedAt | Сверить Stage 5/6 sort fields, timestamps и category order; добавить только утверждённые |
| G07 | syncViewPreferences сводит name к name-asc, остальное к updated-desc | Сохранить sort direction и каждое поддерживаемое значение |
| G08 | Palette/Background preferences требуют проверки round-trip и переключения | Доказать независимое хранение, hydrate/sync, reload, list/grid/density/sort |
| G09 | Details preview показывает только выборку 8 semantic IDs | Полный Palette preview должен показывать все 30 ролей; маленькая карточка может показывать 4–6 |
| G10 | Background details preview строит synthetic gradient, не реальную композицию | Использовать фактический Background Render Plan/renderer и diagnostics |
| G11 | Category cover показывает первые 6 Palette swatches либо synthetic Background gradient | Реальный composite preview; fallback явный и deterministic |
| G12 | В renderDetails есть Edit/Version history/Operation report, но не видно Apply для сохранённого объекта | Реализовать typed Apply из Details/Preview, согласно Stage 5 flow |
| G13 | Category delete вызывает library.trashCategory прямо из renderer | Перенести в ActionDispatcher/application boundary, persistent gate, flush/readback/rollback |
| G14 | Stage 5 delete flow предусматривает перенос в другую категорию того же типа; текущая панель ограничена Trash+Uncategorized / block-if-not-empty / Cancel | Добавить same-kind destination или согласованный equivalent; запретить cross-kind |
| G15 | albums-and-selection.test.ts test про delete disposition не выполняет фактический delete option | Переделать в UI→action→repo→persistence→reload test для каждой ветви |
| G16 | Часть Gallery tests проверяет наличие подписи/элемента, а не полный сценарий | Проверять действие, итог, persist/readback, cancel/failure и отсутствие побочных эффектов |
| G17 | action.object.update-metadata сообщает, что metadata editor не реализован | Реализовать по approved contract либо честно disabled/unavailable |
| G18 | action.search.history.clear сообщает, что search history не хранится | Проверить requirement; реализовать только если предусмотрено, иначе отключить/объяснить |
| G19 | action.library.refresh сообщает “refreshed in-memory” | Доказать actual refresh/invalidation из repository либо честно изменить feedback |
| G20 | NoteStylingService.commitPending вызывается через void; результат async save не ожидается в общем Save result | Сделать commit awaited, включить в Save outcome, сохранить draft при ошибке |
| G21 | NoteStylingService.unapply меняет memory state до async save; при ошибке возможен divergence | Транзакционный update/rollback и fault-injection tests |
| G22 | Category UI напрямую меняет repository и выдаёт feedback самостоятельно | Единый operation report, durable write, journal, readback и recovery |
| G23 | Handler coverage доказывает наличие handler, но не его реальную семантику | Проверить каждый canonical Action ID на фактическое действие или честную unavailable capability |

Каждый finding подтвердить или снять на live HEAD до правки. Если ветка продвинулась, не переносить статус старого SHA механически.

## 2. Источники истины и приоритет

До кодирования перечитай актуальные GitHub версии:
1. CURRENT_CONTEXT.md и CONTEXT_CHANGELOG.md.
2. Полный каталог Stage 1–7 в TZ и исходные требования каждого этапа.
3. Stage 5: 01_PRODUCT_INVENTORY, 02_INFORMATION_ARCHITECTURE, 03_USER_FLOWS, 04_VISUAL_SYSTEM, 05_WIREFRAMES, 06_ACTION_RECORDS, 06_COMPONENTS_COMMANDS, 07_INTERACTION_DATA_CONTRACTS, 08_COMPLETENESS_AUDIT, STAGE_5_7_UX_UI_PRODUCT_SPEC.
4. Stage 6: все спецификации 06_1–06_7, canonical action registry и capability mapping.
5. Stage 7: 01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION, последующие continuation tasks, Task 24, актуальные reports, evidence ledger, ADRs и tests.
6. Stage 1–4: найди фактические первичные спецификации и отчёты в TZ и кодовом репозитории. Не выдумывай отсутствующие названия.
7. Кодовый репозиторий: AGENTS.md, architecture overview, ADRs, package scripts, schemas/types/validators, ports/adapters/composition root, tests/fixtures, README, package validation и build workflow.
8. Пользовательские исходные файлы: 2ESDSCallout_специф_согласов_v1.2(1).md и 2ESDS_ТЗ_семантические_классы_и_визуальная_система.txt.

При расхождении источников приоритет: последнее явно принятое решение владельца → актуальная утверждённая продуктовая спецификация/ADR → первичная спецификация этапа → старые отчёты/комментарии. Не подгоняй требования под уже имеющийся код.

### ADR-002

На ветке ad655de docs/architecture/decisions/002-semantic-markup-format.md имеет статус ACCEPTED по делегированному решению Task 32 от 6 декабря 2026 года. Не цитируй старый PROPOSED как текущий статус. Однако критерии host/runtime проверки inline-прототипа на Desktop и Android, Reading View / Live Preview / Source mode, round-trip и сложных Markdown scopes остаются отдельным acceptance gate. Design decision ACCEPTED не означает, что Obsidian runtime уже проверен. Не меняй публичный синтаксис без нового owner decision, ADR и migration plan. Синхронизируй документы, которые противоречат актуальному ADR.

---

## 3. Неизменяемые контракты

### 3.1. Архитектура и платформа

- Сохранять ADR-001: feature-oriented modular monolith, pure core, composition root, Obsidian adapters, infrastructure adapters.
- Core не импортирует Obsidian API, DOM, UI или storage API.
- UI не обходит application/use-case/repository boundary.
- Typed domain types, validators, query models, action contracts и repository ports остаются источником истины.
- Не превращать проект в microservices, не добавлять тяжёлую DI-систему или вторую UI platform.
- Android — первичная платформа; Desktop — полноценная адаптивная платформа.
- Использовать API, совместимые с минимальной поддерживаемой версией Obsidian и Android WebView.
- Проверять lifecycle: listeners, timers, observers, editor extensions, workspace leaves, multiple panes, unload.
- Не добавлять зависимости без проверки необходимости, размера, лицензии, Android compatibility и bundle impact.

### 3.2. Ровно 30 Semantic Classes

Не менять публичный список, IDs, смысл или порядок без нового одобрения владельца. Текущий executable registry содержит ровно 30 ID:

- Group A: st-le, st-fo, st-lt, st-so, st-pr, st-tr.
- Group B: st-te, st-mi, st-de, st-fa, st-im, st-no, st-ac, st-qt.
- Group C: st-ar, st-ct, st-pe, st-ri.
- Group D: st-co, st-sc, st-ca, st-nu, st-da.
- Group E: st-ex, st-wa, st-qu, st-su, st-rs, st-ev, st-td.

Количество групп: 6 + 8 + 4 + 5 + 7 = 30.

Особенно проверить:
- st-fo — иностранные слова и выражения;
- st-lt — отдельная буква, grapheme или последовательность символов, включая один символ; не вводить minLength 2–3;
- st-so — звуковые/фонетические особенности;
- st-pr — произношение/IPA;
- st-tr — перевод.

Матрица Stage 2 сохраняет статусы ALLOWED / DISALLOWED / CONTEXTUAL / UNDECIDED. UNDECIDED нельзя трактовать как ALLOWED. Не добавлять IDs и псевдонимы.

### 3.3. Callouts

- Ровно 12 стандартных семейств: note, info, tip, warning, danger, success, question, example, quote, abstract, bug, todo.
- failure, fail, missing являются aliases danger, не отдельными семействами.
- Не добавлять 32 декоративных callout styles в palette core.
- Не вводить st-callout, :::, fenced divs или новую блоковую разметку 2ESDS.
- Сохранять native callout fold/icon/Markdown semantics Obsidian.
- Неизвестные/custom callout types не принудительно перекрашивать.
- Palette tokens управляют визуальными ролями; выбор семантического типа не подменять.
- Контраст: обычный текст WCAG AA 4.5:1; крупный текст 3:1; meaningful icon/border cues 3:1.
- Не использовать низкую opacity, делающую текст нечитаемым.

### 3.4. Palette и Background

- Это независимые сущности, схемы, validators, records, categories, editors, repositories и apply/unapply branches.
- Не вводить Light/Dark variants.
- Внешний вид не зависит от темы Obsidian, Android, ОС или телефона.
- Фон должен задавать заметную идентичность; не заменять выразительные категории плоским бежевым или едва отличающимися оттенками.
- Учебные блоки различимы между собой и относительно фона.
- Таблицам не задавать цвет фона ячеек/строк/колонок. Разделять столбцы только цветом текста и semantic roles.
- Не менять чужие CSS классы и пользовательские свойства.
- Не добавлять global resets и CSS, влияющий на посторонние темы/плагины.
- Стили scoped на ESDS-owned roots/variables; очистка удаляет только ESDS-owned values.

### 3.5. Пользовательские заметки

- Preview/Apply/Unapply не меняют Markdown, YAML/frontmatter, Obsidian Properties, содержимое и file paths.
- Никакой автоперезаписи заметок при open/render/theme switch/plugin unload.
- Per-note assignments хранятся отдельно от Markdown и не уничтожают другие metadata.
- Не читать/изменять реальный vault и пользовательский data.json в тестах.
- Работать на fixtures, mocks и isolated profiles.

---

## 4. Stage 1 — фундамент, структура и качество проекта

Проверить Stage 1 как самостоятельный этап, не считать его закрытым только из-за наличия TypeScript.

Проверить:
1. Структуру domain/application/infrastructure/platform.
2. Core dependency purity и запрещённые import paths.
3. Единый composition root; отсутствие неуправляемого глобального service locator.
4. TypeScript strictness, lint rules, formatting, build reproducibility.
5. Package scripts check, check:full, validate, порядок и failure propagation.
6. Manifest, minAppVersion, plugin entrypoints, styles, package contents, versions.json.
7. Lifecycle: load/unload, event registrations, timers, observers, editor extensions, view cleanup.
8. Plugin reload, workspace not ready, закрытый leaf, отсутствующий active file, несколько вкладок, split panes.
9. Ошибки host API: read/write failure, permission denied, unavailable APIs.
10. Отсутствие неподдерживаемых Node APIs, browser globals и desktop-only вызовов в mobile runtime.
11. Контроль размера production bundle и зависимостей без произвольного расширения пакета.
12. AGENTS rules и отсутствие устаревших/противоречивых инструкций.

Исправлять только доказанные нарушения архитектуры, сборки, lifecycle, безопасности или повторяемости. Не делать общий refactor работающего кода без измеримой цели. Для изменения — targeted regression test.

Acceptance: Core не зависит от Obsidian/DOM/storage; unload не оставляет listeners/DOM/timers/styles; package validation проверяет установочную структуру; полный quality gate возвращает failure при любой ошибке; Desktop/Mobile API constraints проверены; доказательства привязаны к SHA.

---

## 5. Stage 2 — семантические ID, группы и комбинации

Проверить:
1. Единственный executable registry — ровно 30 ID.
2. Пять групп, порядок и количество.
3. Назначение каждой роли соответствует Stage 2 semantic catalog.
4. Combination matrix совпадает с source catalog; каждая пара имеет статус.
5. UNDECIDED не пропускается как allowed.
6. Валидатор отклоняет неизвестные IDs, ошибочные значения и запрещённые комбинации с точной диагностикой.
7. Unicode: кириллица/латиница, диакритика, IPA, emoji, punctuation, односимвольные spans.
8. st-lt принимает одиночную букву/графему.
9. st-fo, st-pr, st-so, st-tr не путаются и не сливаются.
10. Registry используется в editor, Details/Palette Preview, render adapters и parser.
11. Полный предпросмотр показывает все 30 ролей.
12. Tables и Callouts остаются structural Markdown/Obsidian constructs, а не новые semantic IDs.

Исправлять mapping/validators только при доказанном расхождении. Не переписывать registry под UI. UNDECIDED сохранять unresolved/restricted согласно policy. Добавить тесты по каждой группе, каждому ID, boundary, Unicode и разрешённым/запрещённым комбинациям.

Acceptance: один список из 30 IDs во всех layers; counts совпадают; нет дополнительных ролей, alias IDs или потери одного символа.

