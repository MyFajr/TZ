# 2ESDS — MASTER TASK: завершение функциональности и подготовка Android-installable build

**Task ID:** `2ESDS-ANDROID-INSTALLABLE-COMPLETION-01`  
**Дата:** 7 декабря 2026  
**Статус:** READY FOR EXECUTION — owner delegated technical decisions and authorized implementation within this task  
**Целевой результат:** готовая папка плагина 2ESDS и ZIP для ручной установки в Obsidian Android  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Документация:** https://github.com/MyFajr/TZ/tree/main/2ESDS  
**Базовая ветка продукта:** `foundation/phase-1-project-foundation`  
**Проверенный базовый HEAD:** `41afadad7f1e72781c6125dfd07f0654e5f5ec74`  
**Версия в manifest/package:** `0.1.1`

---

## 0. Решение владельца и границы задания

Владелец делегировал исполнителю технический выбор и разрешил самостоятельно принимать спорные архитектурные решения в пользу современного, расширяемого, гибкого и легко изменяемого решения. Исполнитель обязан фиксировать существенные решения в ADR и объяснять последствия, но не запрашивать подтверждение по каждому техническому выбору.

Цель — не публикация ради публикации. GitHub Release, Git-тег и отправка в Obsidian Community Directory **не требуются**. Нужны рабочие исходники, успешная production-сборка и отдельная ветка с готовыми установочными файлами.

Владелец отдельно сообщил, что проверка на его телефоне проводиться не будет. Поэтому:

- не планировать и не требовать установку на личный телефон владельца;
- не обращаться к его хранилищу Obsidian, заметкам, настройкам или `data.json`;
- не заявлять Android runtime PASS;
- отсутствие физической проверки Android считать **явно принятой отсрочкой host/device QA**, а не доказательством runtime-совместимости;
- максимум доступных автоматических, синтетических, DOM/CM6 и package-level проверок выполнить в CI.

### 0.1. Разрешённый объём

Разрешены: изменения исходного кода 2ESDS в отдельных feature-ветках, новые/уточнённые ADR, тесты, документация, CI workflow для установочного пакета, создание delivery-ветки и публикация в ней готовой папки/ZIP. Все изменения — через отдельные commits и PR; default branch напрямую не переписывать.

Не разрешены и не нужны: изменение личного Obsidian vault, пользовательских заметок/frontmatter, настроек Obsidian, реального пользовательского `data.json`, удаление данных пользователя, публикация формального релиза или тегирование версии без необходимости.

## 1. Проверенный baseline и фактическое состояние

### 1.1. GitHub baseline

- Default branch продукта: `foundation/phase-1-project-foundation`.
- HEAD на момент аудита: `41afadad7f1e72781c6125dfd07f0654e5f5ec74`.
- Ветка содержит подготовку версии `0.1.1`; `manifest.json`, `package.json`, `package-lock.json` и `versions.json` согласованы.
- Post-merge CI на exact HEAD: [run 47815412635](https://github.com/MyFajr/2esds/actions/runs/47815412635) — **SUCCESS**. Job `Quality gate`: install, typecheck, lint, format check, test и production build завершились успешно.
- `manifest.json`: `id=2esds`, `version=0.1.1`, `minAppVersion=1.5.0`, `isDesktopOnly=false`.
- Формальный GitHub Release 0.1.1 и тег не создавались и для этого задания не нужны. Старый Release 0.1.0 собран с более раннего коммита и не является целевой сборкой.

### 1.2. Что уже существует и должно быть переиспользовано

В репозитории есть:

- модульная архитектура modular monolith с границами `core`, `features`, `platform/obsidian`, `app/lifecycle`;
- утверждённый каталог 30 Semantic IDs и 5 групп;
- Palette/Background schemas, validators, независимые engines, render plan, style session и `StylingController`;
- Reading View post-processor и Live Preview root/session scaffold;
- UI foundation на Vanilla TypeScript + native DOM, общие tokens/components и Obsidian lifecycle;
- навигация, Action registry/dispatcher, библиотечный UI foundation;
- repository/session, plugin-data adapter, schema migrations, operation journal, backup/restore, ZIP import/export, history, undo/redo и object versions;
- CI с typecheck, lint, formatting, Vitest и production build.

Не переписывать эти подсистемы с нуля. Сначала проверить актуальный source tree и контрактные тесты, затем расширять существующие модули минимальными вертикальными изменениями.

### 1.3. Подтверждённые функциональные пробелы

Аудит текущего product HEAD выявил критические разрывы между foundation-кодом и пользовательским сценарием:

1. `src/platform/obsidian/live-preview/live-preview-adapter.ts`: `createLivePreviewExtensions()` возвращает пустой массив. Семантических CM6 decorations нет.
2. `src/platform/obsidian/reading-view/reading-view-adapter.ts`: post-processor применяет scoped stylesheet к уже существующим `st-*` элементам, но не распознаёт утверждённый inline-синтаксис.
3. `src/features/navigation/register-actions.ts`: `action.palette.apply` и `action.background.apply` явно возвращают warning о том, что rendering не подключён к preview surface; фактического применения нет.
4. Там же preview actions `action.preview.example.set`, `action.preview.next`, `action.preview.previous` возвращают заглушки о недоступной последовательности примеров.
5. В `ESDSPlugin` создаётся `StylingController` и подключаются адаптеры, но реальная цепочка «выбранная сохранённая Palette/Background → controller → Reading View/Live Preview текущей заметки» не завершена.
6. Наличие Action ID, handler или UI-кнопки не является доказательством завершённого пользовательского сценария. Нужно проверить каждую видимую команду end-to-end и убрать ложные success/пустые действия.
7. Документация некоторых ранних этапов содержит устаревшие статусы «ADR-002 PROPOSED / parser blocked». Они superseded актуальным ADR-002 ACCEPTED addendum и должны быть согласованы без переписывания исторических отчётов.

**Вывод:** текущая версия проходит автоматический quality gate, но её нельзя честно называть полностью функциональным 2ESDS. Самые важные продуктовые пробелы — inline semantic markup, Reading View/Live Preview rendering и фактическое применение/снятие Palette и Background.

## 2. Нормативные источники и порядок приоритета

Перед началом исполнитель перечитывает актуальные версии:

1. `2ESDS/CURRENT_CONTEXT.md` в TZ — рабочая карта; сверить её с live GitHub.
2. `2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md` — **OWNER-ACCEPTED / DESIGN BASELINE** от 7 декабря 2026. Он задаёт экраны, сценарии, архитектурные границы и acceptance criteria.
3. `docs/architecture/decisions/001-modular-monolith-and-toolchain.md` — modular monolith.
4. `docs/architecture/decisions/002-semantic-markup-format.md` — ADR-002 ACCEPTED (6 декабря 2026): bracketed spans inline, native Obsidian Callouts для блоков, никаких `:::` и декоративных Callouts.
5. `docs/architecture/decisions/003-durable-undo-redo-and-object-versions.md` — durable undo/redo и версии объектов.
6. `AGENTS.md`, `docs/phase-4/*`, `docs/phase-6/*`, `docs/stage-6/*`, `docs/stage-7/*` и текущие тесты.

При конфликте: актуальный owner-approved spec/ADR и фактический код/тесты важнее исторических WORKLOG/отчётов. Исторические записи не удалять; добавлять датированные supersession notes.

## 3. Архитектурные решения для исполнителя

### 3.1. Общая архитектура

Продолжать **feature-oriented modular monolith + ports/adapters**:

- `core`: чистая грамматика, типы, валидаторы, правила и render plan; без Obsidian, DOM, CSS, файлового API и хранения;
- `features`: application use cases, editor/library state, команды и сценарии;
- `platform/obsidian`: Markdown post-processor, CM6 extension, workspace/view lifecycle и файловые диалоги;
- `infrastructure`/существующий persistence adapter: durable storage implementation;
- один composition root в `ESDSPlugin`.

Не добавлять React/Vue/Svelte, микросервисы, тяжёлый DI, event sourcing или новую runtime-зависимость без конкретного измеренного основания. UI продолжает использовать Vanilla TypeScript + native DOM, принятый G-04.

### 3.2. ADR-002 и область применения 30 классов

ADR-002 уже принят, поэтому production parser и CM6 decorations теперь разрешены в рамках этого задания. Формат v1:

```md
[содержимое]{.st-le}
[beautiful]{.st-le .st-fo}
[**Present Perfect**]{.st-te}
```

Техническое решение для устранения оставшейся неоднозначности: **все 30 существующих Semantic IDs могут быть явно указаны в inline bracketed span; block-level контейнеры оформляются только штатными Obsidian Callouts**. Это не меняет ID, их определения, порядок или пять групп. Ни один `st-*` класс не превращается в собственный block delimiter или Callout type.

Это решение касается синтаксической области применения, а не разрешает любые сочетания классов. Существующая комбинационная матрица остаётся обязательной: `ALLOWED` — применять совместно; `DISALLOWED` — не применять сочетание и показать диагностику; `CONTEXTUAL` — применять только при выполнении существующих контекстных правил; `UNDECIDED` — не выполнять автоматическую совместную стилизацию. Не переписывать и не ослаблять матрицу ради parser.

Зафиксировать этот scope отдельным коротким ADR (предпочтительно `ADR-004-semantic-inline-scope.md`) или датированным addendum к ADR-002. Не переписывать принятый ADR задним числом. Отдельная policy/таблица должна проверяться тестом на полное покрытие canonical `semanticClassIds`; не дублировать список ID без проверки синхронизации.

### 3.3. Parser v1 — безопасная ограниченная грамматика

Грамматика:

- открывающая `[`;
- непустое inline-содержимое;
- закрывающая `]`;
- непосредственно следующий атрибут `{.st-xx .st-yy}`;
- допускаются один или несколько уникальных ID из canonical registry;
- порядок классов не меняет семантику; сериализация использует порядок canonical registry.

Ограничения v1:

- только inline spans; многострочные spans не поддерживать;
- вложенные semantic spans и пересекающиеся диапазоны не поддерживать;
- соседние spans разрешены;
- произвольные атрибуты, HTML, style, id, URL и неизвестные классы запрещены;
- повреждённая конструкция и неизвестный ID остаются обычным текстом с диагностикой; автоматическое исправление запрещено;
- `[text](url)`, reference links, изображения и обычные квадратные скобки не должны ошибочно становиться ESDS-разметкой;
- code spans и fenced code blocks никогда не интерпретируются как ESDS;
- inline Markdown внутри semantic span сохраняется (bold, italic, code, links, IPA, emoji, кириллица/латиница);
- исходный Markdown не изменяется ни при открытии, preview, apply, переключении режима, save или unload.

Реализовать parser как чистый TypeScript модуль с детерминированным scanner/tokenizer, offset ranges и типизированными diagnostics. Не писать полный Markdown parser и не парсить весь документ на каждый ввод символа.

### 3.4. Reading View

- Использовать публичный `registerMarkdownPostProcessor`.
- Обрабатывать только уже отрендеренный DOM; не применять `innerHTML`, `outerHTML`, `insertAdjacentHTML`, eval или строковую компиляцию.
- Создавать `span` через DOM API, назначать только проверенные canonical `st-*` классы.
- Сохранять существующую inline DOM-структуру (strong/em/code/a); допустимая реализация может использовать DOM Range только внутри одного безопасного inline/block scope.
- Не пересекать границы абзацев, заголовков, строк/ячеек таблицы или блоков; не менять структуру таблиц и не задавать фоны таблиц/строк/ячеек/колонок.
- Не затрагивать `pre`, `code` с содержимым fenced block, script/style, SVG, уже обработанные ESDS spans и элементы вне note root.
- Идемпотентность: повторный post-process не создаёт вложенные дубли.
- Обеспечить cleanup только принадлежащих ESDS классов/атрибутов.

### 3.5. Live Preview / CodeMirror 6

- Регистрировать CM6 extension через публичный `Plugin.registerEditorExtension()`.
- Использовать CodeMirror 6 `ViewPlugin` и inline `Decoration.mark`/`Decoration.replace` там, где это безопасно; не строить блоковые/высотные decorations.
- Использовать `view.visibleRanges` и CM6 Markdown `syntaxTree` для исключения code spans/fenced code и ограничения обхода видимой областью.
- Обновлять результат только при `docChanged`, `viewportChanged` и необходимых изменениях selection; не пересканировать весь документ на каждый transaction.
- Для незавершённого/недоступного syntax tree безопасно не применять decoration до готовности, а не угадывать структуру.
- Source mode сохраняет читаемую/редактируемую исходную разметку. В Live Preview скрывать delimiters только если корректно распознаётся cursor/selection context и тесты подтверждают стабильность курсора; иначе оставить delimiters видимыми — это предпочтительнее потери текста или cursor bugs.
- Не использовать недокументированные Obsidian internals для определения режима, если есть публичный API. Не подключать собственный Markdown parser к CM6 language pipeline.
- Все CM6 пакеты, используемые на runtime, должны оставаться externalized и предоставляться Obsidian; не бандлить вторую копию CodeMirror. Добавлять dev/type dependency только если требуется компиляции и версия совместима с Obsidian API.

### 3.6. Применение стилей к заметкам

Критический gap: handlers `action.palette.apply` и `action.background.apply` сейчас возвращают warning «rendering is not connected». Их требуется заменить реальным end-to-end сценарием.

Решение:

- Palette и Background применяются/снимаются независимо; применение одного никогда не сбрасывает другое.
- Применение относится к текущему Markdown-файлу, а не ко всему workspace.
- Выбранные `paletteId` и `backgroundId` хранятся как отдельные nullable ссылки в versioned plugin library metadata, keyed by vault-relative file path; не писать YAML/frontmatter и не изменять содержимое заметки.
- Для переименования/удаления файлов использовать Obsidian vault events; не сканировать весь vault постоянно. Удалённая заметка не должна приводить к потере всей библиотеки.
- Миграция assignment metadata должна быть backward-compatible и иметь backup/rollback. Не менять существующие Palette/Background payload.
- `StylingController` остаётся единственным источником StyleSession. UI передаёт record ID/use case; application layer извлекает полный payload, валидирует его соответствующим validator и вызывает controller.
- Reading View и Live Preview получают один и тот же активный StyleSession, применённый только к текущей заметке. При переключении leaf/file предыдущие принадлежащие ESDS стили очищаются, новые применяются; popout окна учитываются.
- Preview editor draft работает только в preview surface и не изменяет текущую заметку/сохранённую запись до Save/Apply.
- Clear Palette сохраняет Background; Clear Background сохраняет Palette; Clear both — отдельное подтверждаемое действие, если предусмотрено UI.
- Не строить CSS в UI и не менять DOM заметки напрямую из handlers.

### 3.7. UI, commands и storage

- Считать `STAGE_5_7_UX_UI_PRODUCT_SPEC.md` нормативной картой экранов и сценариев; не создавать новую концепцию и не копировать Samsung буквально.
- Переиспользовать Vanilla TS/native DOM, shared UI tokens/components, Action registry/dispatcher, NavigationController, SelectionModel, EditorSession и существующие use cases.
- Довести отдельные библиотеки Palette и Background: главная, категории, карточки, details, favorite/recent, search/filter/sort, select mode, bulk actions.
- Довести два независимых редактора и общий preview согласно спецификации.
- Все видимые кнопки должны выполнять действие или быть disabled/hidden с понятной причиной. Запрещены заглушки, которые выглядят как доступная функция и только возвращают warning «not connected / not configurable yet».
- Переиспользовать существующий persistence слой, `LibrarySession`, Obsidian plugin-data adapter, migrations, backup/restore, operation journal и ZIP pipeline. Не создавать второй storage system.
- Не включать production in-memory fallback при ошибке durable storage; текущая fail-closed защита должна сохраниться.
- Проверить, что все registered actions действительно имеют handler и UI entrypoint, если они заявлены пользователю; для недоступных действий capability registry должен скрывать/disable их, не выдавая success.
- Даты, history, undo/redo, object versions и trash должны отображаться через уже существующие durable records, а не volatile diagnostics log.
- Lazy rendering/порционная обработка обязательны для больших библиотек; не вводить лимит 25 элементов/категорий и не создавать DOM для всей библиотеки сразу.

## 4. Пакеты реализации и порядок выполнения

Работать вертикальными пакетами, каждый — отдельная feature branch/PR с exact-head CI.

### Package A — ADR, parser core и contract tests

1. Перечитать ADR-002 ACCEPTED и текущий registry.
2. Добавить ADR-004 scope policy (all 30 inline; native Callouts for blocks).
3. Реализовать чистый scanner/parser с типами `SemanticSpan`, `SemanticMarkupDiagnostic`, `SemanticParseResult`.
4. Добавить unit/property/fuzz tests: пустой content, один/несколько классов, дубликаты, неизвестные IDs, malformed braces, escape sequences, balanced/nested brackets, normal links/reference links/images, adjacent spans, Cyrillic/IPA/emoji, inline code/fenced code, large input, pathological brackets.
5. Не менять `ids.ts`, `groups.ts`, `registry.ts` definitions, порядок или количество.

**Gate A:** parser deterministic, total 30 IDs покрыты; malformed/unknown inputs сохраняются; source untouched; CI green.

### Package B — Reading View

1. Добавить DOM post-processing adapter, работающий на ограниченных inline scopes.
2. Протестировать DOM Range/fragment handling, nested inline formatting, links/code, tables/lists/quotes/callouts, repeated post-processing.
3. Проверить cleanup, no duplicate wrappers, no cross-note leakage.
4. Сохранить native Callouts и все ограничения таблиц.

**Gate B:** DOM fixtures показывают правильные spans; no unsafe DOM; idempotency; CI green.

### Package C — Live Preview CM6

1. Реализовать ViewPlugin + decorations, использовать visibleRanges и syntaxTree.
2. Проверить cursor/selection, edits before/inside/after span, undo/redo, paste, deletion, malformed input, code fences, large documents, viewport movement, syntax tree not ready.
3. Проверить extension teardown при закрытии редактора, reload и plugin unload.
4. Проверить отсутствие full-document rescans на каждый keystroke через instrumented tests/benchmarks.

**Gate C:** CM6 tests green; source text unchanged; editor remains editable; viewport-bounded parsing; no CM6 duplicate bundling.

### Package D — Rendering/application wiring

1. Подключить `action.palette.apply/unapply`, `action.background.apply/unapply` к `StylingController` и активной заметке.
2. Реализовать отдельные persistent note assignments (Palette ID и Background ID), migration, rename/delete handling.
3. Применять StyleSession к Reading View и Live Preview текущего файла; очищать предыдущие roots и обрабатывать multiple leaves/popouts.
4. Обеспечить независимые set/clear операции.
5. Подключить editor preview к draft, не меняя сохранённые записи до Save.
6. Реализовать preview examples/next/previous либо скрыть команды до реализации; никаких фиктивных кнопок.

**Gate D:** integration tests доказывают apply/clear/restore/reopen, independent branches, note isolation, no note mutation, rename and unload cleanup.

### Package E — UI/Library workflow completion

1. Сверить все screens/actions с accepted spec и текущим Action registry.
2. Закрыть реальные недостающие экраны/переходы: catalogs, categories, detail, preview, editors, select/bulk, favorites/recents, activity/history, import/export, backup/restore.
3. Удалить/скрыть placeholders, которые не входят в целевую функциональность; для временно отложенного действия показать disabled + reason.
4. Подключить all flows к существующим typed use cases/repository ports; не обращаться к storage из DOM components.
5. Проверить состояния loading/empty/error/saving/unsaved/partial success/cancelled/outcome unknown.
6. Проверить Android compact layout, safe-area, touch targets, orientation-responsive layout; Desktop expanded layout.

**Gate E:** каждая видимая команда работает end-to-end или корректно недоступна; no silent success; CI green.

### Package F — Data/package regression and Android-compatible IO

1. Повторно проверить существующие schema migrations, backup, ZIP import/export, cancellation, conflict resolution, nested archive budgets, recovery and idempotent retry.
2. Добавить regression tests для note-style assignments и их migration/backup/restore.
3. Проверить picker/save APIs через публичные Obsidian APIs и отсутствие Node/Electron/fs dependencies в runtime bundle.
4. Проверить ZIP limits и entry safety; не ослаблять действующие ограничения.
5. Не менять фактический пользовательский `data.json`; все migration tests — synthetic fixtures.

**Gate F:** data integrity suite green; no lost/rewritten unknown fields; no production memory fallback; no Node/Electron runtime references.

### Package G — Production package and delivery branch

1. Сверить `manifest.json`, `package.json`, lockfile и `versions.json`; bump patch version только если изменён shipped code (0.1.1 не переиспользовать для нового набора функциональности).
2. Выполнить `npm ci`, `npm audit` (full + production), `npm run check:full` на exact final commit.
3. Собрать production `main.js`; `styles.css` должен соответствовать этой версии исходников.
4. Выполнить package validator и проверить inventory/manifest/size/SHA-256.
5. Создать ZIP со структурой:

```text
2ESDS-Android-install/
  2esds/
    main.js
    manifest.json
    styles.css
    versions.json
  INSTALL-ANDROID.txt
  SHA256SUMS.txt
```

6. Создать отдельную ветку `delivery/android-installable` от финального проверенного source commit. В ней сохранить `dist/2esds/` (четыре installable files), ZIP и краткую инструкцию. Папка `dist/2esds/` должна содержать только нужные plugin assets; source tree остаётся доступен в этой же ветке.
7. Добавить CI/package workflow, который пересобирает package из исходников, проверяет manifest/version consistency, inventory, SHA256 и ZIP structure. Сгенерированные файлы должны быть воспроизводимы; не редактировать `main.js` вручную.
8. Не создавать Git tag, GitHub Release или community submission.
9. После push delivery branch перечитать commit, дерево файлов и CI; только после этого давать пользователю ссылки.

**Gate G:** проверенная ветка и downloadable ZIP содержат одни и те же четыре файла; SHA256 manifest соответствует; CI green; release/tag отсутствуют.

## 5. Автоматические тесты и проверки

Минимальный обязательный набор:

### Parser/markup
- positive grammar fixtures для всех 30 IDs;
- one/multiple class combinations, canonical ordering, duplicate policy, all four existing combination statuses (`ALLOWED`, `DISALLOWED`, `CONTEXTUAL`, `UNDECIDED`);
- malformed/unknown syntax remains literal;
- no parsing inside code spans/fenced blocks;
- regular Markdown links/images/reference links unaffected;
- markdown inline formatting survives wrapping;
- no nested/overlapping spans;
- fuzz/property tests for arbitrary brackets/escapes and large inputs.

### Reading View / DOM
- spans only inside allowed note roots;
- no `innerHTML`/unsafe HTML APIs;
- nested strong/em/code/a preserved;
- lists, quotes, headings, tables, native callouts preserved;
- no table cell/row/column backgrounds;
- repeated processor calls idempotent;
- multiple notes and cleanup isolation.

### CM6
- visibleRanges-only scanning;
- syntaxTree excludes code;
- decorations map correctly after edits;
- selection/cursor and undo/redo stable;
- viewport movement rebuilds only necessary ranges;
- no full-document parse per keystroke;
- plugin/view destroy removes extension state.

### Application/UI
- palette apply does not change background; background apply does not change palette;
- clear one preserves the other;
- active note assignment restores after reopen;
- switch notes/leaves/popouts does not leak styles;
- rename/delete note updates assignment safely;
- editor preview does not mutate note or saved object;
- every user-visible action has a meaningful handler or disabled state;
- all durable success messages follow persistence readback.

### Data/package
- schema migration and unknown field preservation;
- backup/restore and rollback;
- ZIP roundtrip, nested ZIP, CRC/SHA, path traversal, limits and cancellation;
- Android-compatible file APIs; no Node/Electron imports in runtime code;
- package contains no source maps, tests, secrets, `.obsidian`, `data.json`, user notes or unrelated files.

### Final CI commands

```bash
npm ci
npm audit
npm audit --omit=dev
npm run check:full
```

Дополнительно выполнить целевые Vitest suites для parser, DOM, CM6, apply integration, migrations и package builder. Сохранять реальные логи/CI links; не заменять тесты заявлениями.

## 6. Производительность, безопасность и доступность

- Parser core должен быть линейным по длине обрабатываемого диапазона; CM6 scan ограничен `visibleRanges`.
- Не создавать full-document DOM/CM6 decorations, если это не требуется контрактом.
- Не выполнять постоянные Vault scans; использовать lifecycle-managed events.
- Не загружать всю библиотеку в DOM; использовать lazy/page/window rendering из accepted spec.
- Любые CSS selectors ограничены `.esds-root`/`.esds-ui` и ownership markers; никакого `body`, `html`, `.workspace` styling.
- DOM строить через безопасные APIs; никаких `eval`, `Function`, remote code, telemetry или network loads.
- Сохранить ZIP limits и fail-closed behavior.
- Automated/static accessibility: accessible names, roles, focus restoration, keyboard semantics, contrast, 48px touch targets; ручные TalkBack/Screen Reader проверки не заявлять как пройденные.
- Performance synthetic benchmarks выполнять в CI/Node и фиксировать median/p95; физические Android timings не заявлять без реального устройства.

## 7. Что запрещено менять

1. Ровно 30 утверждённых Semantic IDs, их spelling, определения, порядок и пять групп.
2. Не смешивать Palette и Background в модели, UI, payload, validators или package.
3. Не вводить Light/Dark variants и привязку палитр к теме Obsidian/ОС.
4. Не задавать background для table cells/rows/columns.
5. Не создавать 32 декоративных Callout; использовать только нативные Callouts согласно утверждённому контракту.
6. Не использовать `:::` как синтаксис 2ESDS.
7. Не изменять Markdown/YAML/frontmatter заметок и не добавлять автоматические note rewrites.
8. Не изменять пользовательские vault, notes, settings или `data.json`.
9. Не использовать Node/Electron/fs API в runtime коде Android-плагина.
10. Не внедрять сторонний runtime-плагин или тяжелый UI framework без нового ADR и доказанной необходимости.
11. Не создавать второй persistence layer и не обходить typed validators.
12. Не заявлять Desktop/Android host runtime PASS без реального host evidence.

## 8. Приёмка и статус Android QA

Поскольку владелец прямо исключил проверку на своём телефоне, приёмка этого задания разделяется:

- **Build/CI acceptance:** обязательна и должна быть VERIFIED на exact final SHA.
- **Parser/DOM/CM6 automated acceptance:** обязательна и должна быть VERIFIED тестами.
- **Data integrity/package acceptance:** обязательна и должна быть VERIFIED.
- **Desktop host smoke:** выполнить только если реальный Desktop host доступен исполнителю; иначе оставить NOT VERIFIED, не блокировать создание проверенного package, но явно указать residual.
- **Android physical runtime:** `OWNER-ACCEPTED DEFERRED / NOT VERIFIED`. Не проводить на личном устройстве владельца и не просить его установить для приёмки. Не подменять этот статус CI PASS.
- **Android performance on hardware / TalkBack manual:** `NOT MEASURED / NOT VERIFIED`; не блокирует package delivery по решению владельца, но остаётся явно задокументированным риском.

Итоговый delivery verdict может быть `READY FOR MANUAL INSTALL — CODE/CI VERIFIED; ANDROID HOST NOT VERIFIED`. Запрещено называть его «Android runtime verified».

## 9. Условия завершения задания

Задание завершено, только если:

- [ ] ADR-004 (или addendum) опубликован и scope 30 inline IDs закреплён без изменения ID/definitions/groups.
- [ ] Parser core реализован и покрыт контрактными/fuzz tests.
- [ ] Reading View распознаёт bracketed spans и сохраняет Markdown/DOM.
- [ ] Live Preview CM6 decorations реально работают и ограничены viewport.
- [ ] Palette/Background apply/unapply действительно применяют StyleSession к текущей заметке независимо друг от друга.
- [ ] Применённые назначения заметки сохраняются отдельно от Markdown и восстанавливаются после reload.
- [ ] Preview/editor/library UI не содержит фиктивных кнопок/заглушек в заявленном P0 scope.
- [ ] Существующие persistence/import/export/backup/migrations интегрированы, не переписаны без причины.
- [ ] `npm ci`, `npm audit`, `npm audit --omit=dev`, `npm run check:full` пройдены на exact final SHA.
- [ ] CI exact final SHA SUCCESS.
- [ ] Delivery branch `delivery/android-installable` существует и содержит `dist/2esds/` + ZIP + install instructions + SHA256.
- [ ] ZIP inventory проверен; нет `data.json`, `.obsidian`, заметок, секретов, тестов или source maps.
- [ ] Текущий `CURRENT_CONTEXT.md` и журнал изменений TZ обновлены и перепроверены через GitHub readback.
- [ ] Android physical runtime остаётся честно помечен `OWNER-ACCEPTED DEFERRED / NOT VERIFIED`.

## 10. Источники технического исследования

Официальные источники, проверенные 7 декабря 2026:

- Obsidian — Editor extensions: https://docs.obsidian.md/Plugins/Editor/Editor%20extensions
- Obsidian — Decorations: https://docs.obsidian.md/Plugins/Editor/Decorations
- Obsidian — Markdown post processing: https://docs.obsidian.md/Plugins/Editor/Markdown%20post%20processing
- Obsidian — Mobile development: https://docs.obsidian.md/Plugins/Getting%20started/Mobile%20development
- CodeMirror 6 System Guide: https://codemirror.net/docs/guide/
- CodeMirror 6 Reference: https://codemirror.net/docs/ref/
- Obsidian sample plugin (manual installation and production files): https://github.com/obsidianmd/obsidian-sample-plugin

### Выбор технологий по результатам исследования

- Для Reading View — официальный Markdown post processor.
- Для Live Preview — официальный Obsidian Editor Extension + CodeMirror 6 decorations.
- Для производительности — ViewPlugin с viewport/visibleRanges, когда decorations не меняют block layout; StateField не использовать без причины, требующей document-wide state.
- Для синтаксического исключения code spans/fences — использовать CM6 Markdown syntax tree; не строить собственный полный Markdown parser.
- Для UI — существующий Vanilla TS/native DOM, потому что он уже принят G-04 и подходит для лёгкого Android bundle.
- Для storage — существующий typed repository/LibrarySession/plugin-data adapter; не добавлять второй backend.
- Для установки — обычная папка плагина с `main.js`, `manifest.json`, `styles.css` и `versions.json`; formal GitHub Release не требуется.

Источники не доказывают работу конкретной реализации в Obsidian host. Они определяют поддерживаемые extension points и техническую основу; фактическое качество подтверждается тестами и CI.

---

## 11. Handoff для следующего ИИ

Не начинай с нового аудита всей системы и не переписывай существующие слои. Начни с exact baseline HEAD, проверь перечисленные gap-пункты в source, затем выполняй Package A → B → C → D → E → F → G. Не останавливайся на создании плана: реализуй весь доступный объём, запускай CI, исправляй ошибки, сохраняй каждую готовую вертикаль отдельным PR. Не проси владельца повторно подтвердить уже выданное разрешение. Если техническая развилка действительно меняет пользовательский контракт, выбери безопасный вариант, зафиксируй его ADR и продолжай.

Перед передачей владельцу выдай только проверенные ссылки: PR/commit, delivery branch, ZIP download, CI run, SHA256. Кратко укажи, что проверено автоматикой и что остаётся host/device-unverified.