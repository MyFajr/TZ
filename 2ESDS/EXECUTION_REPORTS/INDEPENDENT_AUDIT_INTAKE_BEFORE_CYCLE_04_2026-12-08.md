# 2ESDS — независимый audit intake перед новым автономным циклом

**Дата:** 2026-12-08  
**Тип документа:** проверенный стартовый срез; НЕ окончательный полный аудит Stage 1–7  
**Код:** `MyFajr/2esds`  
**Рабочая ветка:** `feature/android-gallery-ux`  
**Проверенный HEAD:** `4bba290d89071a6fc574afa738be357c0ef9d259`  
**Пакет:** `0.1.3`  
**PR:** [#28](https://github.com/MyFajr/2esds/pull/28)

## 1. Что подтверждено на момент проверки

- PR #28 существует, открыт, не объединён; base `delivery/android-installable`, head `feature/android-gallery-ux`.
- Сравнение head с delivery: **50 commits ahead / 0 behind**.
- CI run [48075850698](https://github.com/MyFajr/2esds/actions/runs/48075850698) успешен на exact HEAD; quality gate прошёл typecheck, lint, format, tests, build и validate.
- Raw Vitest log: **89 test files / 807 tests passed** на указанном HEAD.
- Package run [48075860841](https://github.com/MyFajr/2esds/actions/runs/48075860841) успешен на exact HEAD; workflow проверил rebuild, quality gate, manifest/version, dist inventory, reproducibility, SHA-256 и ZIP integrity.
- ZIP проверялся в runner; отдельный downloadable Actions artifact не подтверждён.
- Android physical runtime и ручной Desktop host QA: **NOT VERIFIED — OWNER WAIVED / NON-BLOCKING**. Это не PASS, но и не основание останавливать автономную работу.
- Default branch `foundation/phase-1-project-foundation` отстаёт от `feature/android-gallery-ux` на 55 commits; delivery отстаёт от текущей feature-ветки на 50 commits и опережает default на 5. Поэтому default branch нельзя считать актуальным снимком продукта. Не переносить изменения вслепую между этими линиями.

## 2. Первичные спецификации владельца проверены по байтам

Файлы, загруженные в текущий разговор, прочитаны полностью; контрольные SHA-256 совпали:

1. `2ESDS_ТЗ_семантические_классы_и_визуальная_система.txt`  
   SHA-256: `a387f318d184c8550046adfd1a701664d71f83c9c3365ab4a371ee5bb4145513`  
   1 189 строк. Включает продуктовые границы, 30 semantic IDs, структурные роли, Palette/Background, CSS isolation, доступность, этапность, проверки и AI execution protocol.
2. `2ESDSCallout_специф_согласов_v1.2(1).md`  
   SHA-256: `185793623615c3b009f6ac0bc31b1eda830515ff8fd7fecfb3c05239654ca8fc`  
   400 строк. Включает типы и aliases, независимые цветовые роли, Callout geometry, surfaces, title/body, icons, spacing, state/nesting, RTL, adaptive behavior и acceptance matrix.

Эти источники имеют приоритет над устаревшими формулировками ADR, worklog или отчётов. Исторические документы не переписывать: корректировать addendum/supersession с точными ссылками.

## 3. Подтверждённые текущие расхождения, которые должны войти в следующий цикл

### F01 — Callout v1.2: контракт неполон относительно первичного документа

Текущий `src/core/visualization/callout-contract.ts` имеет typed surfaces, общий border, radius, icon, typography и spacing. Но контракт не выражает весь согласованный набор: независимые per-side/top/bottom border properties, title alignment, body line-height, отдельные title/body padding, vertical external margins, compact/standard/spacious presets, max-width/alignment и некоторые состояния/параметры из §§3–8 первичного документа.

Текущая `callout-contrast.ts` прежде всего проверяет title/body. Требуется отдельная проверка реальных header/content surfaces и ссылок, иконок, разделителей, рамок, focus/interactive roles. Прозрачная/неизвестная поверхность не может получить PASS. Проверка градиента должна находить наихудший контраст по непрерывному диапазону, а не только по перечисленным stop colors.

### F02 — Stage 5 Core-03: неполный набор сортировки и фильтров

Канонический Stage5 §9 содержит девять вариантов сортировки; §10 содержит базовые фильтры; §29.1 объявляет Core-03 P0 и требует все сортировки §9 плюс основные фильтры.

На exact HEAD в `main-view-renderer.ts` видимые пункты сортировки ограничены `name`, `updatedAt`, `lastOpenedAt`; фильтры — `favoritesOnly` и `recentsOnly`. `LibraryViewPreferences.itemSort` содержит пять вариантов, а не полный девятиэлементный набор. Проверить реальные метаданные: `lastUsedAt` нельзя подменять временем открытия. Неизвестные даты должны оставаться неизвестными и обрабатываться детерминированно.

### F03 — видимые команды с неполным поведением

На exact HEAD проверены следующие участки `register-actions.ts`:

- `action.library.refresh` сообщает “Library refreshed (in-memory)”; это не равнозначно требуемому перечитыванию authoritative library.
- `action.search.history.clear` сообщает, что история не хранится и ничего не очищено.
- `action.object.update-metadata` возвращает предупреждение, что description/tags input отсутствует и ничего не изменено.
- `action.category.update-metadata` возвращает предупреждение, поскольку соответствующие поля не представлены текущей схемой.

Для каждого пункта сверить нормативный Action Record и реальную UI-точку входа. Реализовать корректно при наличии требования/модели; иначе убрать из enabled UI или честно показывать disabled/unavailable с причиной. Не оставлять активную кнопку с no-op/ложным успехом.

### F04 — иконки Action UI не выводятся общим Button primitive

В `src/features/shared-ui/components.ts` `ButtonProps.iconKey` существует, но `createButton()` отображает только текст и aria-label; комментарий называет iconKey metadata-only. Следовательно, передача `iconKey` из action visual metadata не доказывает отображение иконки. Нужен безопасный общий renderer, проверка допустимых Lucide IDs в минимальной поддерживаемой версии Obsidian, fallback, и тесты фактического DOM/доступности.

### F05 — нет канонического JSON Schema artifact

На exact HEAD в дереве файлов нет канонической JSON Schema Draft 2020-12 для Palette и утверждённого Callout v1.2 contract. ADR-014 описывает handwritten validator как реализацию подмножества draft без нормативного JSON Schema файла. Нужен единый versioned schema contract и проверка его соответствия runtime validator/editor/import/export fixtures.

Рекомендуемая исходная архитектура: Draft 2020-12 JSON Schema как машинно-читаемый контракт; Ajv2020 на build/test этапе; generated standalone validators, с дополнительной bundling/verification стадией если требуется полностью исключить Ajv runtime dependency. Никакого runtime schema compilation, eval или new Function. Typed business invariants и token/color resolution остаются в чистом TypeScript core. Внедрение утвердить через ADR и измерить bundle/startup impact, не предполагать, что standalone output автоматически полностью изолирован.

### F06 — документы и решения расходятся с источниками

- ADR-013 обосновывает модель тем, что файл владельца не найден; теперь файл доступен, его SHA известен.
- ADR-011 относится к token-level syntax highlighting, а не к отсрочке Callout geometry.
- ADR-018 исключает широкую сортировку/фильтрацию Gallery, но это конфликтует с Stage5 §9/§10/§29.1 Core-03.
- Stage2 worklog, Stage4 acceptance/traceability, evidence ledger и PR description требуется перечитать и привести к фактическим ADR/code/source.
- В старых аудитах имеются исторические AUD-006…009 и другие статусы. Не переносить их механически: новый аудит обязан проверить текущий exact SHA.

## 4. Важные исправления против устаревших findings

- В текущем `callout-styles.ts` hard-coded `FAMILY_RGB` table уже отсутствует: цвета берутся из Palette Callout tokens или semantic-role fallback. Не объявлять этот старый дефект открытым без нового доказательства; проверить полноту всех 12 family token paths.
- В текущем UI page query использует `pageSize: 50`; проверить cursor continuation, отсутствие пропусков/дубликатов, lazy rendering и лимиты, а не сообщать старое значение 12.
- В текущем Activity History есть durable activity event UI/filter/clear paths; подтвердить полный action→repository→persist→reload путь, не повторять старый диагноз “volatile diagnostics” без evidence.
- Category chip names и отсутствие жёсткого `slice(0, 12)` нужно проверить на текущем коде, не переносить старое finding F64 как факт.
- Текущий код содержит отдельные Reading View и Live Preview adapters, Palette/Background paths и persistence/session boundaries. Проверять поведение и coverage, а не только наличие файлов.

## 5. Сохранить подтверждённые архитектурные ограничения

- 30 Semantic IDs / 5 групп; 435 unordered pairs и их утверждённые статусы: 32 ALLOWED, 12 DISALLOWED, 39 CONTEXTUAL, 352 UNDECIDED. Не переопределять пары без отдельного основания; UNDECIDED ≠ ALLOWED.
- `st-fo` и `st-lt` включают фрагменты иностранного текста и одиночную букву/графему.
- Ровно 12 штатных Callout visual families. `failure`, `fail`, `missing` используют `danger`; неизвестные/custom callout types не принудительно стилизуются.
- 32 декоративных Callout исключены; не добавлять новые Callout types и новые `st-*` IDs.
- Palette и Background — независимые типы, валидаторы, хранилища и render paths.
- Фиксированный вид Palette без зависимости от темы Obsidian/ОС; без Light/Dark вариантов.
- CSS только в ESDS-owned scope; без глобальных reset/theme overrides; не менять обычные заметки.
- Таблицы: текстовые роли/цвета по колонкам допустимы, cell/row/column backgrounds запрещены.
- Не переписывать Markdown, YAML/frontmatter, Obsidian Properties и пользовательский текст; не создавать `:::` или собственную разметку.
- Сохранить TypeScript modular monolith, pure core, immutable RenderPlan, Obsidian adapters, единую persistence boundary и существующий ZIP codec/resource limits.
- Не добавлять React/Vue, Node/Electron/fs в Android runtime, второй Markdown renderer или raw CSS/HTML/SVG из palette data.
- Не трогать реальные пользовательские заметки, vault, data.json или настройки Obsidian.

## 6. Источники Stage5–7 и внешние технические ориентиры

Основные источники:
- [Stage5–7 UX/UI product spec](https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md)
- [Stage5 Action Records](https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_5/06_ACTION_RECORDS.md)
- [Stage6 specification directory](https://github.com/MyFajr/TZ/tree/main/2ESDS/STAGE_6/SPECIFICATION)
- [Stage7 recursive implementation specification](https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_7/01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION.md)
- [Existing Cycle 03 continuation task](https://github.com/MyFajr/TZ/blob/main/2ESDS/CONTINUATION_TASKS/POST_CYCLE_03_FULL_STAGE_1_7_SPEC_CONFORMANCE_AND_PR_COMPLETION_2026-12-08.md)
- [Existing Cycle 03 independent re-audit](https://github.com/MyFajr/TZ/blob/main/2ESDS/EXECUTION_REPORTS/POST_CYCLE_03_INDEPENDENT_LINE_BY_LINE_REAUDIT_2026-12-08.md)

External official references checked:
- JSON Schema Draft 2020-12: https://json-schema.org/draft/2020-12/ and https://json-schema.org/specification
- Ajv Draft 2020-12 support: https://ajv.js.org/json-schema
- Ajv standalone generation and runtime caveats: https://ajv.js.org/standalone
- Obsidian lifecycle ownership/cleanup: https://docs.obsidian.md/plugins/guides/lifecycle-management
- Obsidian Callout contract: https://obsidian.md/help/Editing%2Band%2Bformatting/Callouts
- Obsidian Reading View / Live Preview docs are distinct integration paths: https://docs.obsidian.md/Plugins/Editor/Markdown%20post%20processing and https://docs.obsidian.md/Plugins/Editor/Editor%20extensions
- WCAG 2.2 text contrast: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum
- WCAG 2.2 non-text contrast: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast

## 7. Что означает этот документ

Это проверенный audit intake для следующего исполнителя, а не заявление, что весь репозиторий или каждый пункт Stage 1–7 уже построчно перепроверен. Полная поатомная матрица соответствия и закрытие доступных findings являются обязательной работой следующего цикла. Все последующие выводы должны ссылаться на exact file/line, commit SHA, behavioral test и exact CI/Package run.
