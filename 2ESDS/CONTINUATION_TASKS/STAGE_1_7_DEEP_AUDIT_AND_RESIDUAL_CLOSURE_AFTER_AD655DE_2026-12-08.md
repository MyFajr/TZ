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


## 6. Stage 3 — визуальная система, токены и контраст

Проверить Palette schema/role tokens, Background schema/layers/effects, validators, реальные соседние surfaces и контраст. Проверить все 12 Callout families и alias mapping. Сохранять native Obsidian Callout behavior. Проверить theme independence: изменение темы Obsidian/Android не должно менять выбранную Palette/Background. Не вводить Light/Dark variants. Не применять global selector overrides к чужим callouts, таблицам, blockquotes, headings и note content. Проверить CSS variable ownership и очистку при unapply/unload.

Проверить overlays с opacity, nested callouts, длинный текст, ссылки, code blocks, tables, lists, headings. В полной Palette Preview показывать все роли; card preview может иметь 4–6 различимых ролей. Background preview должен отражать реальную композицию, а не синтетическую подстановку одного baseColor.

Исправлять неверные role values, контраст, отсутствующие style mappings и несовместимые CSS values. CSS изменения scoped и покрыты contrast/structural tests.

Acceptance: 12 callout families читабельны; failure/fail/missing → danger; нет ESDS table cell/row/column backgrounds; theme switch не меняет выбранную композицию; нет 32 decorative callouts и новых semantic IDs.

---

## 7. Stage 4 — parser, render engines и Obsidian adapters

### 7.1. Semantic inline markup

Проверить фактический контракт ADR-002:
- только принятый ограниченный bracketed-span syntax;
- разрешены только IDs из 30;
- неизвестный ID не удаляется и не ломает текст;
- повреждённая конструкция безопасно остаётся обычным Markdown/text;
- inline code/fenced code/protected scopes не парсятся;
- overlap запрещён, если так установлено ADR; adjacent spans работают;
- bold/italic/link/code внутри span сохраняют семантику;
- исходный Markdown не изменяется при open/render/close;
- CM6 processing viewport-bounded, без full document scan при каждом вводе.

### 7.2. Reading View

Проверить реальный Obsidian Markdown post-processor, порядок вызовов и повторный render. DOM wrappers создаются безопасно, без innerHTML. Idempotency при повторных вызовах. Не повреждаются ссылки, таблицы, списки, callouts и HTML inline scopes. Учитываются code blocks, code spans, malformed syntax, empty spans, multi-node ranges. Cleanup не удаляет исходные пользовательские classes.

### 7.3. Live Preview

Проверить CM6 extension lifecycle и parser behavior на актуальном Obsidian API. Использовать visibleRanges/viewport-bounded strategy. Не изменять document text, cursor, selection, composition, undo stack или source mode. Проверить code node exclusions, recompute только при document/viewport changes, teardown при unload и отсутствие дублирования после reload.

### 7.4. Palette/Background rendering и per-note assignments

1. Palette и Background применяются/удаляются независимо.
2. Apply одной ветви сохраняет вторую; Unapply одной сохраняет вторую.
3. Preview draft не меняет persisted assignment, active applied state или реальную заметку.
4. Save/commit assignment должен быть awaited; нельзя использовать void и затем сообщать success без результата сохранения assignment.
5. Persistence failure требует rollback или сохранения draft/recovery state.
6. Rename/delete note paths не теряют unrelated assignments.
7. Multiple panes/leaves: стили не должны пропадать у соседних открытых заметок при переключении leaf.
8. Stale object restore даёт точную диагностику и не очищает валидную вторую ветвь.
9. Plugin unload/reload сохраняет независимые assignments.
10. Apply/unapply никогда не меняют Markdown/frontmatter/Properties.

### 7.5. G-11-C per-surface Background plans

Хранить полный Background layer plan. Reading View и Live Preview имеют отдельные AdapterCapabilities и deterministic RenderPlans. Source baseline: 8 слоёв для Reading View/controller и 6 для Live Preview — считать surface-specific данными, а не performance guarantees; перепроверить актуальный источник. Capability clipping не уничтожает сохранённые слои. Каждый omitted layer виден в diagnostics со стабильным layer ID и причиной. Tests используют одни fixtures на обе поверхности, сравнивают rendered IDs, omission reasons и сохранность полного source plan.

Acceptance: разделять unit/integration/host runtime evidence. ADR-002 ACCEPTED не доказывает работу в Obsidian. Desktop/Android результаты отмечать только при реальной проверке; при отсутствии среды — NOT VERIFIED/BLOCKED, но продолжать независимую работу.

---

## 8. Stage 5 — UX/product contracts и user flows

Stage 5 — источник требований, не подгоняй UI под текущую реализацию.

Проверить полный инвентарь экранов и сценариев: Palette Library, Background Library, Category Index/Library, Palette Details, Background Details, Sort & Filter, Selection Mode/Bulk Actions, Palette Editor, Background Editor, Preview, Category Editor, Favorites, Recents, Activity History, operation result, Trash, import/export и settings/help в пределах утверждённого Stage 5–7 scope.

### Details / Preview

- Details содержит type, name, category, разрешённые metadata, корректные timestamps, favorites и applied state.
- Preview использует нейтральную sandbox note model, не реальную заметку пользователя.
- В Preview доступны Next/Previous, Apply, Close, Details/Edit/Favorite/overflow по доступности.
- Preview сам не меняет applied state; только явный Apply.
- Apply доступен для существующего сохранённого Palette/Background, а не только из редактора draft.
- Apply/unapply строго typed и независимы.
- Success только после confirmed handler result.
- Unknown outcome требует reconciliation.
- Full Palette Preview показывает все 30 semantic roles и четыре стандартных Callout examples согласно Gallery master task; маленькая карточка может показывать 4–6 ролей по Stage 5 visual spec.

### Category / Album

- Category scope строго typed Palette либо Background.
- Hidden from quick bar скрывает только quick access; категория остаётся в полном списке и global search.
- Pin, hide, reorder и cover имеют durable semantics.
- Cover item того же type и той же категории.
- При удалении/перемещении cover item — clear или deterministic fallback.
- Category count согласован с фактическими relations.
- Empty category имеет понятный placeholder и create action.
- Create требует реального имени, с валидацией пустого/дублированного/слишком длинного значения.
- Category management доступен очевидным способом.
- Delete confirmation показывает type, name, item count и consequences.
- Возможные действия: перенести items в другую категорию того же типа; перенести в Uncategorized, если контракт поддерживает; отправить items в Trash; отменить.
- Для пустой категории возможен упрощённый delete.
- Одна транзакция обновляет категорию и все relations.
- Если affected set поменялся между preview и commit — повторная проверка/подтверждение.

### Search / Sort / Filter

- Exact match выше partial; ranking по name/category/tags/description согласно Stage 5.
- User sort применяется как tie-break по contract, не уничтожает relevance rank.
- Unknown timestamps остаются unknown, не заменяются текущей датой.
- Filters conjunctive; active filters видны chips; reset не очищает query.
- Смена category/search/filter/page отменяет старые запросы; late result не перезаписывает новый.
- Возврат из details/preview безопасно восстанавливает catalog state.

### Accessibility / interaction

- Каждый control имеет accessible name.
- Touch targets соответствуют visual spec; физическая проверка отдельно.
- Long press не единственный вход в selection.
- Focus, keyboard, screen reader, escape/back, dirty editor confirmation, destructive confirmation.
- Hover/desktop не единственный путь к функции.
- Loading/error/empty/stale states не маскируют ошибку пустой страницей.

Acceptance: каждый Stage 5 flow связан с экраном, action, typed contract, success/cancel/error tests. Design coverage сама по себе не означает runtime completion.


## 9. Stage 6 — каталоги, действия, selection и интеграция

### 9.1. Catalog query contract

Использовать STAGE_6/SPECIFICATION/06_3_CATALOGS.md:
- Typed Palette/Background catalog scope.
- Grid и List — P0; density variants согласно stage priority.
- Initial pageSize = 50.
- Deterministic cursor pagination, без duplicates/skips.
- Page size — window chunk, не artificial total library cap.
- Upper bound задаётся centrally capability policy.
- Не загружать весь каталог в DOM.
- Virtualization только после измерения и проверки focus/accessibility/selection.
- Selection model независима от DOM/page load.
- Search/cache keyed by typed scope + query/filter/sort + data revision.
- Cancellation/debounce/stale-response protection.
- Empty query показывает каталог, не error.
- Empty/filtered-empty/error/partial preview/stale/retry states.

Исправить pageSize 12 на initial pageSize 50 и внедрить deterministic cursor flow. Если текущий repository API основан на pageIndex, адаптировать без тихой потери сортировки/selection; не выдавать pageIndex за cursor. Не вводить max size библиотеки. Доказать отсутствие duplicate/skip между страницами и сохранение selection на больших данных.

### 9.2. Category quick access

Чип показывает name и count. Hidden category отсутствует в quick strip, но остаётся в full index/search. Pinned/order стабильны. Не показывать category ID вместо label. Все категории доступны независимо от количества; никаких скрытых .slice(0,N) для полного списка. Не монтировать сотни сложных previews сразу.

### 9.3. Sorting / filters / preferences

Сверить полный set supported sort fields с Stage 5. Name ascending/descending не теряют direction при sync/hydrate. Updated/created/last-used независимы. Category sort отдельно от item sort. Filters соответствуют approved contract; не придумывать новые. Reset filters не очищает query/category/sort. Preferences Palette и Background раздельные и полностью round-trip.

### 9.4. Selection / Bulk

Использовать 06_6_SELECTION_BULK.md:
- typed refs, category scope, query snapshot, filters, deterministic sort/revision;
- Select all включает все элементы frozen query scope, включая незагруженные и не смонтированные;
- invert работает только если полный scope известен;
- смена query/category/filter не меняет target незаметно;
- checkbox/command/keyboard path помимо long press;
- Move destination ограничен тем же type;
- Bulk preview показывает count, source/target и affected relations;
- BulkResult содержит attempted/succeeded/unchanged/skipped/failed/cancelled, per-item ID и reason;
- cancel останавливает запуск новых operations; unknown outcome требует journal reconciliation;
- partial failure не маскируется одним success.
Проверить move/favorite/tags/trash/duplicate по утверждённому registry, bulk toolbar не перекрывает nav/focus.

### 9.5. Action registry / capability

Сохраняются все 121 canonical Action IDs и 13 feedback profiles согласно Stage 5/6 contracts. Для каждого action проверить availability, capability, stage ceiling, real handler, input validation, operation result, UI entry point и accessible label. dispatcher.hasHandler() недостаточен: handler может быть no-op. Все placeholders типа “not implemented”, “not stored”, “needs explicit input”, “in-memory only” устранить, если функция approved; иначе показывать честный disabled/unavailable state. Никакого ложного success и удаления ID без owner approval.

### 9.6. Responsive Gallery UX

Bottom nav имеет 5 ожидаемых destinations и не перекрывает content/safe area. Узкий экран без horizontal overflow, touch targets сохранены. Tablet/Desktop используют адаптивный layout, а не просто растянутый mobile bottom bar. Cards достаточно крупные; Grid/List сохраняет scope/selection. Details/Preview не выходят за viewport. Favorites, Recents, History и Menu — отдельные рабочие destinations с Back/Home и return state.

Drag-and-drop reorder — optional enhancement, если up/down reorder полностью удовлетворяет accepted contract. Не делать его blocker без явного обязательного требования. Up/down должен быть accessible, durable и иметь disabled boundary states.

Acceptance: все 121 action IDs mapped, каждый approved flow имеет работающий E2E путь или explicit unavailable state. Catalog paging соответствует contract; selection не зависит от DOM; types не смешиваются.

---

## 10. Stage 7 — durable storage, CRUD, ZIP, backup, undo/redo

Stage 7 проверяется по реальному data path и reload/readback, не только repository unit tests.

### 10.1. Schema / compatibility

Проверить versioned persistence envelope, полные typed Palette/Background payloads, typed categories, preferences per kind, content hashes, provenance, реальные timestamps, Trash snapshots/references, Activity, Recents, object versions, undo/redo, operation journal/recovery metadata. Unknown/future schema не затирается старой версией. Проверить duplicate IDs, malformed fields, invalid references, nulls, optional unknown fields, backward compatibility и round-trip. Каждая поддерживаемая migration — полная цепочка с backup и rollback.

### 10.2. Durable mutation path

Единая граница:
UI → typed Action Dispatcher → application use case → validator/policy → repository port → storage adapter → host persistence → reload/readback → OperationResult.

- Никаких direct UI/renderer repository mutations для persistent/destructive operations.
- Все mutations используют central persistent-write gate.
- No success before durable persistence/readback.
- Revision/CAS/generation checks защищают от stale writes/lost updates.
- Write failure, readback mismatch, external changes, partial result и unknown outcome имеют безопасный результат.
- Rollback не должен менять in-memory state, если durable rollback не подтверждён.
- Activity/journal/operation report синхронизированы с фактическим результатом.

**P0 finding:** Category delete UI вызывает library.trashCategory() непосредственно из renderCategories(). Перевести на typed action/use case через существующий dispatcher wrapper и проверить persistent write guard, rollback, readback и durable activity. Найти все остальные прямые repository mutations из UI/renderer.

### 10.3. CRUD и category lifecycle

Проверить create/read/update/duplicate/copy/rename/trash/restore/permanent delete для обеих сущностей:
- stable IDs при update, новый ID при duplicate/copy;
- same-kind category constraints;
- revision check при каждом update;
- favorites, notes, tags, applied state, cover reference сохраняются;
- Category create/rename/pin/hide/show/order/merge/trash/restore/delete;
- move items в same-kind destination или Uncategorized по policy;
- item counts и cover refs обновляются transactionally;
- bulk operations дают per-item report.

### 10.4. Trash и recoverability

Object Trash и Category Trash — разные операции, но единая понятная recovery policy. Restore восстанавливает валидные references и original category/order либо сообщает точный conflict и безопасную стратегию. Permanent delete требует explicit confirmation. Empty Trash — отдельная destructive operation. Category deletion disposition реально выполняется. Нельзя терять объекты/категории при cancel/error/stale revisions.

### 10.5. Undo/redo/object versions

ADR-003 ACCEPTED и требует durable snapshot-based undo/redo и object versions.
- Проверить реальные UI paths, Action IDs, CAS, persistence и reload round-trip.
- Проверить version restore, branch/history retention и max limits.
- Undo/redo безопасно отклоняет stale/trashed/missing/incompatible record.
- Trash/untrash recovery не дублирует reversible history, если это исключено ADR.
- Не путать OperationJournal (recovery) с undo history.
- UI показывает только реально доступные undo/redo операции.

### 10.6. ZIP import/export

Полный путь: file picker → archive preflight → manifest validation → entry validation → dry-run/conflict resolution → typed plan → commit → durable persistence → readback → per-item report. Проверить export и cancellation.

Проверить:
- Palette-only / Background-only / mixed bundle scopes;
- manifest — package metadata, не Palette/Background object;
- SHA-256 content integrity и CRC32 archive integrity;
- duplicate paths/IDs, name conflicts, path traversal/Zip Slip, absolute/drive/UNC paths, symlinks/special files, overlaps, invalid UTF-8, encryption, multi-volume, unsupported method;
- ZIP64 и unsupported flags согласно принятому package contract;
- bounded sequential processing, защита от decompression bombs и uncontrolled allocation;
- лимиты canonical Stage7 spec: ZIP 50 MiB, total uncompressed tree 150 MiB, max 10,000 file entries, nested depth 3 including source ZIP; nested budgets global, не сбрасываются на каждом уровне;
- boundary tests limit и limit+1;
- cancellation до и после commit boundary;
- no incomplete export artifact;
- import modes/conflicts, no silent replacement duplicate records;
- failed entry vs whole package failure;
- retry только после reconciliation при unknown outcome.

### 10.7. Backup / restore

Backup staging, archive validation, hashes, finalization and receipt. Restore inspect/dry-run, exact replacement plan, explicit confirmation. Создать и проверить новую generation до atomic switch. Предыдущую generation оставить recovery point. Failure до switch оставляет оригинал активным. Unknown outcome — journal reconciliation. Нужны restart/readback tests after backup and restore.

Acceptance: durable writes, recovery, imports, exports, migrations, Trash, undo/redo проходят adapter + reload/readback tests. Memory-only operation нельзя называть saved.

---

## 11. Дополнительные риски, требующие targeted tests

Эти риски не объявлять доказанными runtime failures до воспроизведения, но обязательно проверить:

1. Multiple panes/leaves: onSessionChanged очищает ESDS roots во всех найденных documents, затем active apply может обновить только most recent leaf. Проверить, не остаются ли другие открытые notes без per-note styles до повторного render.
2. Per-note assignment save: commitPending awaited в финальном Save result. Fault injection доказывает, что при ошибке остаётся предыдущий assignment или доступный draft.
3. Unapply rollback: при ports.save failure controller/saved возвращаются к достоверному durable state.
4. Selection snapshot при page changes, query/filter/sort.
5. Category cover ref при удалении/перемещении item.
6. Preference round-trip: name-asc/name-desc, updated-desc, last-used-desc, list/grid/density отдельно для Palette и Background после switch и reopen.
7. Category delete: per-item movement, restore category/items, no orphan references, history и readback.
8. Operation outcomes: partial/cancelled/failed/unknown с реальными typed reports.
9. Search stale request: медленный старый запрос не перезаписывает новый.
10. Editor lifecycle: dirty exit, save conflict, save failure, copy, validation, focus restoration.


---

## 12. Приоритеты

### P0 — целостность данных и нарушение архитектурной границы

- Устранить direct UI→repository persistent mutations, прежде всего category trash.
- Обеспечить единую durable transaction/readback/rollback для user mutations.
- Исправить save/unapply race или silent false-success по per-note assignments.
- Исключить data loss/orphan references при category/object Trash/restore/import/backup.
- Исправить реальные нарушения schema/type isolation/security.
- Если UI сообщает success без persistence, исправить до визуальных улучшений.

### P1 — основные продуктовые функции и несоответствие Stage 5/6

- initial pageSize=50 и cursor pagination;
- human-readable category names и hidden/pinned quick access;
- полный approved sorting/filtering/preferences contract;
- saved object Apply из Details/Preview;
- полный Palette 30-role Preview;
- Background real composited preview;
- Category canvas/composite covers;
- полные category delete dispositions, включая same-kind move destination;
- bulk selection по full frozen query snapshot, per-item outcomes;
- убрать no-op/placeholder behavior из approved actions;
- заменить weak Gallery tests реальными interaction + persistence tests.

### P2 — завершение качества и адаптивности

- measured virtualization / bounded thumbnail work;
- optional drag/drop (если необходим для UX; accessible up/down fallback сохранить);
- tablet/Desktop adaptive composition;
- screen-reader, keyboard/focus, touch and contrast QA;
- ZIP artifact verification/checksum;
- runtime QA по доступным платформам;
- reports/traceability/handoff synchronization.

P2 не должен задерживать независимую READY-работу P0/P1.

---

## 13. Матрица аудита Stage 1–7

Создай семь отдельных detailed audit reports и один cross-stage master report. Для каждого требования фиксируй:

| Поле | Что записывать |
|---|---|
| Requirement ID | точный ID/пункт исходной спецификации |
| Source document | путь, revision/blob SHA или commit |
| Expected behavior | точный смысл нормы |
| Source implementation | файлы, классы, функции, action IDs |
| Real user path | кнопка/gesture → handler → application → storage/renderer |
| Tests | точные файлы и тестовые имена |
| Evidence | commit SHA, CI run, log или воспроизводимый результат |
| Status | PASS / PARTIAL / FAIL / NOT VERIFIED / BLOCKED |
| Severity | P0 / P1 / P2 / INFO |
| Gap | что не соответствует или чего нет |
| Resolution | изменение, commit SHA, regression test |
| Residual | что осталось и почему |

Не ставить PASS, если найден только UI label/button, Action ID без real handler, handler без поведения, unit test без интеграции, in-memory mutation без durable readback, документация без кода или code presence без runtime proof.

### 13.1. Stage-specific reports

Создать:
- 2ESDS/INTEGRATION_AUDIT/STAGE_1_DETAILED_AUDIT_2026-12-08.md
- 2ESDS/INTEGRATION_AUDIT/STAGE_2_DETAILED_AUDIT_2026-12-08.md
- 2ESDS/INTEGRATION_AUDIT/STAGE_3_DETAILED_AUDIT_2026-12-08.md
- 2ESDS/INTEGRATION_AUDIT/STAGE_4_DETAILED_AUDIT_2026-12-08.md
- 2ESDS/INTEGRATION_AUDIT/STAGE_5_DETAILED_AUDIT_2026-12-08.md
- 2ESDS/INTEGRATION_AUDIT/STAGE_6_DETAILED_AUDIT_2026-12-08.md
- 2ESDS/INTEGRATION_AUDIT/STAGE_7_DETAILED_AUDIT_2026-12-08.md

Если часть Stage requirement невозможно найти, это SOURCE GAP, а не повод придумать её.

### 13.2. Cross-stage reports

Создать/обновить:
- 2ESDS/INTEGRATION_AUDIT/STAGE_1_7_CROSS_STAGE_MASTER_AUDIT_2026-12-08.md
- 2ESDS/INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md — обновить существующий реестр, сохранить историю.
- 2ESDS/INTEGRATION_AUDIT/STAGE_1_7_EVIDENCE_INDEX_2026-12-08.md

Cross-stage report должен показать:
- semantic registry → palette schema → validator → renderer → Reading View / Live Preview → UI preview;
- Background schema → validator → complete layer plan → per-surface capabilities → card/detail/editor preview;
- Stage5 actions/flows → Stage6 dispatcher/query/selection → Stage7 durable mutation;
- Palette/Background typed separation at every boundary;
- import/export/backup/restore/Trash/undo/redo;
- user note assignments, lifecycle и reload;
- CI/build artifact/device evidence.

---

## 14. Реальная проверка UI и Gallery tests

### 14.1. Category

Для каждого действия проверить:
1. Create: valid/empty/duplicate/long name.
2. Rename: success/stale revision/blank/duplicate.
3. Pin/unpin.
4. Hide/show: quick access behavior плюс full list visibility.
5. Reorder up/down or accepted alternative; boundary items disabled.
6. Cover set/clear/auto fallback; same type/same category.
7. Delete with every disposition: move to another same-type category; Uncategorized; Trash; block-if-not-empty; cancel — согласно точному contract.
8. Restore deleted category и проверить items/cover/order.
9. Persistence после повторного создания repository/session и reopening UI.

### 14.2. Catalog

- Initial first page содержит 50 объектов, если документированная capability policy не требует меньшего.
- Следующая страница/cursor без duplicates/skips и со stable ordering.
- Search/filter/sort сочетаются правильно.
- Hidden categories отсутствуют в quick chips.
- Select all включает все query matches, в том числе за пределами rendered page.
- Changing query during selection имеет explicit behavior.
- Switch Palette/Background восстанавливает независимые preferences.
- List/Grid/density switches сохраняют query/filter/selection согласно contract.

### 14.3. Preview

- Palette thumbnail: 4–6 distinct roles на readable neutral canvas.
- Full Palette preview: все 30 roles, учебные samples и четыре native Callout examples как требуется Gallery master task.
- Background thumbnail/full preview: true compositor output на реальном layer plan.
- Capability omissions видны со stable diagnostic; synthetic preview не выдаётся за exact.
- Previous/Next/Apply/Close и Details/Edit/Favorite path проходят tests.
- Preview не изменяет applied state или note.

### 14.4. Automated UI tests

Исправить тесты, где имя обещает больше, чем body проверяет. Особое внимание: tests/unit/gallery/albums-and-selection.test.ts — delete disposition test обязан реально нажимать delete, открывать панель, выбирать каждую опцию, проверять конечный repository result и persistence. Не оставлять тест с названием «delete opens disposition panel with three choices», если он только проверяет подпись Create category.

Предпочитать проверки user flow проверкам исходного текста. Утверждать state change, persisted snapshot, reloaded snapshot, exact feedback и absence of side effects при cancel/failure.

### 14.5. Performance

- Не монтировать все catalog records/previews одновременно.
- Bounded preview rendering и query concurrency.
- Lazy loading/caching; key по реальной catalog revision и query shape.
- Измерить search, paging, scroll, filter/sort, details open, thumbnail drawing и repeated open/close.
- Не придумывать CPU/memory/performance limits. Записывать fixture size, runtime/device, sample count и метод.
- Не делать virtualization, пока не сохранены focus, screen reader, selection snapshot и keyboard navigation.


## 15. Build, CI, package и exact artifact evidence

1. Проверить live package scripts. В ad655de package.json имел check и check:full; подтвердить на актуальном HEAD.
2. Запустить Typecheck, Lint, Format check, full Test suite, Build, package validation.
3. После каждого смыслового блока запускать targeted tests и полный suite.
4. Production package build на финальном SHA.
5. Проверить, что package содержит только install files, правильные manifest/version/styles/main JS и не содержит transient files.
6. Скачать exact ZIP из exact final commit и независимо пересчитать SHA-256.
7. Проверить ZIP entries и install folder layout.
8. Зафиксировать final SHA, CI run URL/conclusion, raw test count, build result, artifact SHA и byte size.
9. Не переносить CI/artifact status с предыдущих commits.
10. No release/tag/PR/merge/main update without owner authorization.

Baseline CI ad655de:
https://github.com/MyFajr/2esds/actions/runs/47925709380

Это доказательство только для ad655de, не для будущих commits.

---

## 16. Runtime verification и ограничения среды

- Если Android emulator/device доступен, установить exact package в чистый test profile и проверить актуальную поддерживаемую версию Obsidian.
- Если недоступен, явно отметить Android runtime NOT VERIFIED / BLOCKED BY ENVIRONMENT. Продолжить всю независимую code/test/docs работу.
- Не просить владельца многократно устанавливать сборки вместо доступных проверок исполнителя.
- Не заявлять Android install/runtime, visual fidelity, physical touch target, memory или frame timing без реальных device evidence.
- Desktop runtime тоже требует реальный Obsidian host; DOM harness не равен host runtime.
- Проверить multiple panes, active leaf switches, Reading View и Live Preview, Source mode, plugin reload/unload, errors и note round-trip.
- Runtime verification может остаться отдельно отмеченным owner/device acceptance gate после завершения доступной независимой работы. Это не повод останавливать очередь READY.

---

## 17. Git и safety rules

- Перед любым изменением кода получить live HEAD feature/android-gallery-ux.
- Не делать reset/rebase/force-push, не переписывать и не удалять историю.
- Не откатывать старую работу ради упрощения patch.
- Не перезаписывать concurrent change; сначала fetch/reconcile.
- Делать небольшие commits с понятной связью с findings.
- Не коммитить user vault, реальные заметки, пользовательские данные, plugin data.json, secrets или personal files.
- Не менять main/default и delivery/android-installable.
- No PR, merge, release, version bump or tag без отдельного разрешения.
- Не начинать Stage 8.
- Сохранять public schema и note compatibility. Migration explicit, tested, backward-compatible.
- Dependency/lockfile policy менять только с письменной причиной и review.
- Не подделывать тесты, не игнорировать assertions, не ослаблять lint/TS ради зелёного CI.
- Не объявлять успех без точного evidence.

---

## 18. Definition of Done

Задача может быть COMPLETE только когда:

1. Каждое требование Stage 1–7 имеет traceability entry и evidence status.
2. Каждый existing finding перепроверен на актуальном source; stale claims не перенесены.
3. Все P0 и P1 verified gaps, устранимые в этой среде, исправлены.
4. Для исправлений есть regression tests, которые fail before fix и pass after fix, где это возможно.
5. Все 121 canonical Action IDs имеют honest tested behavior либо explicitly approved unavailable gating; fake handlers отсутствуют.
6. 30 Semantic IDs и 5 групп остаются точными; Stage2 matrix/validators соответствуют source.
7. 12 standard Callout families и aliases корректны; нет декоративного расширения на 32 типа.
8. Stage4 adapter contract и Stage5 preview/apply non-mutation доказаны code/integration tests; host runtime claims separate.
9. Stage6 Catalog paging/sorting/filter/selection/Category UI соответствуют source contracts.
10. Stage7 durable mutation/readback/recovery/import/export/backup/migrations проверены end-to-end.
11. Category actions идут через durable action/use-case boundary, а не renderer-side repository mutation.
12. Full Preview показывает все 30 Palette roles; Background использует реальную composition; category covers рендерят реальное представление или честно документированный fallback.
13. Preferences round-trip независимо для Palette/Background без потери sort direction/layout.
14. ZIP artifact собран, checksum независимо проверен для final SHA.
15. Full quality gate проходит на exact final SHA.
16. Desktop/Android/Accessibility/Performance evidence отмечены честно; unavailable runtime items остаются NOT VERIFIED.
17. Seven stage reports, cross-stage report, evidence index, updated findings, CURRENT_CONTEXT и CONTEXT_CHANGELOG записаны и перечитаны из GitHub.
18. READY queue в пределах Stage1–7 пуста. Остаются только реальные BLOCKED items с точной зависимостью/причиной.

Завершение code work не означает owner acceptance, PR или release. Это отдельные решения.

---

## 19. Required GitHub deliverables и reporting

Создать минимум:
- семь detailed reports из §13.1;
- cross-stage master audit;
- evidence index;
- обновлённый final findings register, сохранив хронологию;
- execution report на каждый значимый checkpoint;
- обновлённый canonical handoff: 2ESDS/HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md;
- обновлённые CURRENT_CONTEXT и CONTEXT_CHANGELOG.

Каждый execution report содержит:
- current branch + exact HEAD;
- parent/checkpoint SHA;
- exact files changed;
- finding IDs addressed;
- decisions made and why;
- tests executed and actual counts;
- exact CI URL/status;
- ZIP URL, exact commit and independently recomputed SHA-256;
- device/runtime evidence или NOT VERIFIED;
- residual READY/BLOCKED tasks и next automatic step.

После загрузки каждого файла: fetch back, verify content/path/branch/blob SHA, добавить ссылку в следующий checkpoint index. Не заявлять publication до readback. Canonical handoff — постоянная память проекта; обновлять каждый цикл, не удалять историю.

---

## 20. Первая последовательность исполнения

Стартовать с live HEAD (не считать, что он всё ещё ad655de):

1. Refresh current branch HEAD, compare, last commits, exact CI.
2. Re-read all source specs and current AGENTS/ADRs.
3. Reconcile findings G01–G23 individually.
4. Проверить direct Category Trash mutation boundary; если воспроизводится — исправить первым.
5. Проверить/исправить per-note Save/Unapply durable result handling.
6. Исправить Catalog pageSize/cursor contract и query tests.
7. Исправить category quick access labels/hidden/pinned semantics.
8. Реализовать saved object Apply из Details/Preview и полные Palette/Background visual previews.
9. Довести category disposition, actual canvas covers и persistence.
10. Проверить full selection/bulk semantics across pages и durable writes.
11. Проверить все 121 actions; убрать approved-contract placeholders.
12. Продолжить deep audit Stage1→Stage7 и закрывать READY gaps по приоритету.
13. Run full CI and verify package artifact.
14. Publish/read back reports and update canonical handoff/context.
15. Recalculate READY queue and immediately continue with next READY item.

Порядок можно изменить ради технических зависимостей, но P0 data-integrity всегда выше visual polish.

**Финальная инструкция:** не останавливайся на формальном «573 tests PASS». Доведи проверяемые Stage1–7 contracts до реального состояния, исправь найденные расхождения, докажи каждый результат, а затем автоматически продолжай до пустой READY-очереди.