# 2ESDS — Post-0.1.3: независимый аудит и закрытие продуктовых пробелов

Дата: 2026-12-08  
Проект: MyFajr/2esds  
Рабочая ветка: feature/android-gallery-ux  
Целевая ветка установки: delivery/android-installable  
Проверенный исходный HEAD: d8d9ad7ef5ec3f98fbc241c3cc7e2d3937ba7826  
Версия исходной сборки: 0.1.3  
Приоритет: P0/P1

Это обязательное продолжение, дополняющее предыдущий аудит:
https://github.com/MyFajr/TZ/blob/main/2ESDS/CONTINUATION_TASKS/INDEPENDENT_AUDIT_AND_REMAINING_PRODUCT_GAPS_2026-12-08.md

## 1. Цель

Независимо проверить состояние продукта после 0.1.3, сверить код с нормативными спецификациями, исправить подтверждённые дефекты, принять архитектурные решения, добавить тесты, актуализировать документы, проверить release package и открыть Draft PR в delivery/android-installable.

Зелёный CI подтверждает только включённые в него проверки. Он не подтверждает полноту визуального контракта, корректность всех состояний UI и совместимость со всем заявленным диапазоном Obsidian.

Каждый пробел должен получить один из статусов: исправлен и проверен; сознательно отложен с ADR и критериями; либо заблокирован конкретной объективной внешней причиной. Запрещены необоснованные заявления о полной готовности.

## 2. Нормативные источники

Полностью изучить и применять:
1. Исходное ТЗ владельца «2ESDS_ТЗ_семантические_классы_и_визуальная_система.txt», версия 1.1 от 2026-12-02, SHA-256 a387f318d184c8550046adfd1a701664d71f83c9c3365ab4a371ee5bb4145513.
2. «2ESDSCallout_специф_согласов_v1.2(1).md», SHA-256 185793623615c3b009f6ac0bc31b1eda830515ff8fd7fecfb3c05239654ca8fc.
3. Реальный исходный код и ADR текущего HEAD.
4. ADR-004 Semantic Inline Scope от 2026-12-07 и остальные ADR репозитория.
5. Схемы Stage 3 Extension в MyFajr/TZ, ветка docs/phase-3-effects-builder-spec: Palette Schema v2.0, ADR-007, ADR-008, ADR-009.
6. README, AGENTS.md, Stage 2/4 worklogs, acceptance reports, evidence ledger, package workflows и историю PR.
7. Актуальную официальную документацию Obsidian, WCAG 2.2, JSON Schema/Ajv, ZIP codecs.

При конфликте спецификаций ничего не менять молча. Зафиксировать конфликт, безопасное решение и его последствия в ADR. Обычные технические решения, делегированные владельцем, принимать самостоятельно; не возвращать владельцу длинный список вопросов.

## 3. Неизменяемые ограничения

- Ровно 30 семантических IDs и пять групп. Нельзя добавлять, удалять или переименовывать IDs. st-fo — иноязычные слова/фрагменты. st-lt — буква/графема/орфографический фрагмент, включая одиночную букву или знак.
- Плагин оформляет существующую разметку и структуру. Не анализирует смысл, не переводит, не переписывает и не генерирует учебный материал; не назначает и не удаляет классы.
- 32 декоративных пользовательских Callout полностью исключены. Не создавать новые Callout types, block syntax или st-*.
- Palette и Background независимы. Не переносить фон холста внутрь Palette и не сбрасывать Background при смене Palette.
- Палитра фиксирована и не зависит от темы Obsidian или ОС. Не создавать Light/Dark variants и не строить палитру на theme variables.
- Только CSS, scoped внутри ESDS-owned root. Никаких глобальных изменений обычных заметок или Obsidian chrome.
- Не менять Markdown заметок, YAML/frontmatter, пользовательские Properties, неизвестные поля plugin data или data.json без отдельного разрешения.
- Таблицы не получают фонов ячеек/строк/колонок. Допускаются только текстовые и типографические различия и явная существующая семантическая разметка. Не угадывать назначение колонки по заголовку.
- Сохранить модульный TypeScript монолит, pure core, RenderPlan и платформенные adapters. Не внедрять React/Vue или новый Markdown renderer без измеренной необходимости.
- Breaking schema changes только с версией, миграцией, ADR и fixtures.

### 3.1. Обязательное распоряжение по Android

**Не проводить и не запрашивать физическую проверку на Android-телефоне. Не просить владельца устанавливать сборку, делать скриншоты или выполнять ручные шаги. Android phone QA не блокирует работу и не является условием остановки.**

Выполнять автоматические проверки Android compatibility: runtime dependency graph, запрет Node/Electron/fs в runtime, Web APIs, package build, DOM/CM6 fixtures, memory bounds, cleanup, responsive CSS и overflow. При отсутствии устройства писать: ANDROID PHYSICAL RUNTIME NOT VERIFIED — OWNER WAIVED / NON-BLOCKING. Никогда не утверждать, что физическая проверка была выполнена.

Не запрашивать у владельца ручную Desktop-проверку. Если автоматизированный host недоступен, отметить это отдельно и завершить все доступные автоматические проверки.

## 4. Зафиксированная исходная точка

На точном HEAD d8d9ad7ef5ec3f98fbc241c3cc7e2d3937ba7826:
- GitHub CI run 47985958652 завершился SUCCESS на этом SHA.
- По логам: 76 test files, 591 tests passed; typecheck, lint, format check, build и validate package прошли.
- package.json, manifest.json, versions.json согласованы на 0.1.3.
- minAppVersion пока 1.5.0; isDesktopOnly=false.
- feature/android-gallery-ux опережает delivery/android-installable на 26 commits, не отстаёт.
- Есть package workflow и SHA-256 checksums.
- Открытого PR из этой feature ветки в delivery на момент проверки не найдено.

CI: https://github.com/MyFajr/2esds/actions/runs/47985958652  
Compare: https://github.com/MyFajr/2esds/compare/delivery/android-installable...feature/android-gallery-ux?expand=1  
ZIP: https://github.com/MyFajr/2esds/raw/feature/android-gallery-ux/dist/2ESDS-Android-install-0.1.3.zip

Повторно проверить все факты перед любым следующим commit. Не переносить старые значения 587 tests / ZIP 0.1.2 в новый ledger.

## 5. P0 — обязательные исправления

### P0-A. Полная реализация стандартных Callout v1.2

Текущий src/core/visualization/callout-styles.ts содержит 12 семейств и часть aliases, но фактическое оформление в основном сводится к accent color, фиксированной рамке, radius 0.5rem, полупрозрачному фону и title weight. Это не полный контракт согласованной v1.2.

Ровно 12 семейств:
note, info, tip, warning, danger, success, question, example, quote, abstract, bug, todo.

Aliases:
- tip: tip, hint, important;
- warning: warning, caution, attention;
- danger: danger, error, failure, fail, missing;
- success: success, check, done;
- question: question, help, faq;
- quote: quote, cite;
- abstract: abstract, summary, tldr;
- остальные прямые типы по таблице спецификации.

Требования:
- регистронезависимое сопоставление aliases;
- independent family roles: accent, background/surface, body text, title text, icon, border, links/focus/interactives; при необходимости отдельные header/content surfaces;
- defaults + partial per-family overrides;
- border none/all/logical sides, thickness, solid/dashed/dotted/double, color, opacity;
- radius, per-corner values;
- solid/alpha/gradient surface и обязательный solid fallback;
- shadow/glow только структурированными безопасными параметрами;
- header/body typography, spacing, padding, separators;
- встроенные иконки только через валидируемые Lucide IDs; без SVG/HTML;
- folding, nested states, focus, hover, collapsed;
- logical RTL sides, mobile width and wrapping;
- reduced motion;
- contrast diagnostics;
- visual preview всех 12 семейств с заголовком, body text, link, icon, border, nested и collapsed state.

Unknown/third-party Callouts нельзя принудительно переводить в note и нельзя включать в общие селекторы 2ESDS. Исходный Markdown не изменяется. Не добавлять новых типов и 32 исключённых декоративных Callouts.

Точные JSON field names утвердить ADR по v1.2. Не считать концептуальные заголовки разделов спецификации уже готовыми именами свойств. Схема должна быть typed, versioned, валидируемая, с диагностикой ошибок и fallback.

### P0-B. Совместимость --callout-color с Obsidian

Obsidian 1.13.0 изменил формат --callout-color: раньше использовался RGB triplet, теперь нужен полноценный CSS color value. Код сейчас генерирует RGB triplet, а manifest заявляет minAppVersion 1.5.0.

Официальный changelog: https://obsidian.md/changelog/2026-05-28-desktop-v1.13.0/

Принять безопасный вариант:
1. использовать документированный поддерживаемый способ определить фактическую версию, если он существует, и правильно сериализовать значение; либо
2. если безопасного определения версии нет, поднять minAppVersion до минимальной версии с корректным контрактом, оформить ADR/release notes и обновить manifest/versions/test matrix.

Не применять undocumented API без ADR. Не обещать поддержку версий, где Callout CSS работает неверно. Хранить цвет в канонической внутренней модели. Gradient не передавать в --callout-color.

### P0-C. Строгая Palette Schema и отсутствие потери данных

Текущая validate.ts проверяет 30 IDs и основные поля, но nested sections typography, surfaces, borders, spacing, structural, code, mermaid, callouts, accessibility, metadata валидируются поверхностно. paletteEffects объявлен в типах, но валидатор не копирует его в normalized value. paletteEffects/accessibility не имеют доказанного пути до RenderPlan. Разрешение $token.path до CSS не доказано. RGB/rgba/8-digit HEX по-разному нормализуются разными потребителями. Raw CSS safeguards неполны.

Проверить каждый field по цепочке:
JSON import → schema validation → normalized typed model → RenderPlan → CSS variables/rules → adapters/preview.

Никакое поддерживаемое поле не должно молча теряться или приниматься, а потом игнорироваться без diagnostics. Не вставлять импортированные строки напрямую как CSS.

### P0-D. Реальный contrast pipeline

src/core/palette/contrast.ts работает главным образом с opaque HEX: alpha из #RRGGBBAA игнорируется, нет композитинга на реальную поверхность, token resolution, анализа градиента и интеграции с полным import/apply diagnostics.

Требуется:
- разобрать все разрешённые форматы цветов;
- корректно выполнить alpha compositing в sRGB;
- разрешить внутренние tokens;
- связать каждый foreground с правильной поверхностью;
- для градиента анализировать худший контрастный участок под текстом, не средний цвет;
- состояния pass/fail/unknown;
- unknown никогда не считать успешным;
- диагностика содержит JSON path, ratio, threshold и safe action.

WCAG 2.2 AA: ordinary text >= 4.5:1, large text >= 3:1. Порог не округлять вверх. Цвет не должен быть единственным способом передать смысл.
https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html

## 6. P1 — обязательные продуктовые пробелы

### P1-A. Структурный визуальный контракт

Текущий structural.ts имеет базовые H1-H6 размеры/веса, code chrome, Mermaid host, table borders, lists, quote, links, paragraphs, hr и image/embed overflow. Сверить с исходным ТЗ §7–14 и завершить:
- H1-H6: независимые цвета, размеры, weight, line-height, margins, optional decoration и перенос;
- body typography: family, size, weight, line-height, paragraph rhythm;
- inline code независимо от fenced/indented code;
- code surfaces, foreground, border, radius, padding, line-height, overflow;
- syntax categories: comments, keywords, strings, numbers/booleans/constants, functions, variables/properties, operators/punctuation, types/classes, HTML tags/attributes, CSS selectors/properties/values и прочие реальные категории токенов;
- отдельные adapters для Reading View Prism/DOM и Live Preview CM6;
- unknown language деградирует в читаемый plain mono;
- Mermaid — только стабильные host/internal selectors, без собственного Markdown/Mermaid parser;
- tables — header distinction и semantic text roles, никаких background fills;
- ordered/unordered/task lists, nesting, quotes;
- link visited/hover/focus-visible;
- formulas/MathJax, footnotes, embeds, images/video, где DOM/API устойчивы;
- unknown embed gracefully degrades.

Reading View должен использовать штатный Markdown post processor, Live Preview — CM6 Editor Extensions. Нельзя обещать одинаковые DOM/token mapping без тестов.
https://docs.obsidian.md/Plugins/Editor/Editor%20extensions
https://docs.obsidian.md/Plugins/Editor/Markdown%20post%20processing

### P1-B. Доказанное потребление каждого palette token

engine.ts выдаёт CSS variable для accent, но убедиться, что есть реальные CSS rules, использующие её. Для каждого сохранённого поля принять явное решение: потребляется и протестировано; или выдаётся диагностика unsupported; или поле выводится из обращения через migration ADR. Не оставлять валидные токены без действия.

Проверить все 30 IDs в обоих adapters, особенно st-fo и однобуквенный st-lt. Не менять IDs и semantics.

### P1-C. Синхронизация ADR, README и worklogs

Текущие несовпадения:
- README сообщает 0.1.1 при package/manifest 0.1.3;
- evidence ledger ссылается на 587 tests и ZIP 0.1.2, хотя точный CI на текущем HEAD имеет 591;
- phase-2/phase-4 worklogs и acceptance report имеют устаревшие статусы parser/CM6 и ADR-002;
- ADR-004 от 2026-12-07 уже фиксирует inline syntax для всех 30 IDs, но registry.ts/types.ts всё ещё оставляют scope undecided и содержат старые комментарии;
- AGENTS.md следует синхронизировать с явной отменой требования Android phone QA.

Добавить dated addendum, не переписывая историю. Сверить scope property со смыслом принятого ADR-004; синхронизировать code, tests, ADR index, README, worklogs и evidence ledger. Это не даёт разрешения на block syntax.

### P1-D. Category covers и preview

category-cover.ts должен проверять существование explicit cover, kind, category membership и trashed/deleted state. При stale ID — детерминированный fallback.

Preview палитры должен демонстрировать цельную дизайн-систему: базовую поверхность, текст, representative semantic roles, code/table и штатный Callout. Не ограничиваться только набором swatches. Background не должен становиться частью Palette. Не рендерить библиотеку целиком; сохранять lazy loading, pagination, bounded DOM.

### P1-E. Background budget и Effect Registry

Сверить реализацию с ADR-007/008/009. Текущий budget в основном отбрасывает низкоприоритетные слои сверх maxBackgroundLayers, тогда как ADR-009 требует измеримого cost model и progressive simplification.

Сохранить независимость Palette/Background. Cost model строить только на доступных измеряемых параметрах: layer count, gradient stops, blend complexity, provider cost, priority. Детерминированное упрощение: удалить наименее важные декоративные слои; затем уменьшить сложность вторичных; затем перейти к contrast-safe fallback. Не придумывать device metrics; provisional thresholds так и помечать. Unknown provider/apiVersion — fallback + diagnostic, never execute code.

### P1-F. ZIP interoperability и resilience

Текущий custom ZIP engine имеет safeguards: archive 50 MiB, total uncompressed 150 MiB, entry 16 MiB, nested archive 32 MiB, max entries 10,000, nesting depth 3, safe path checks, duplicate entries, symlink/special file checks, STORE/DEFLATE, CRC/SHA, matching local/central headers, overlap checks.

Не заменять его автоматически. Сначала добавить реальные fixtures, созданные стандартными ZIP tools:
- UTF-8 filenames, folder entries, empty files;
- CRC/size mismatch;
- unsupported/encrypted flags, data descriptors;
- duplicate/case-colliding paths, malformed central directory;
- ZIP64: явный unsupported diagnostic, если не поддержан;
- traversal, nested limits, high compression ratio;
- truncated archives, overlapping local ranges.

Добавить property/fuzz tests для paths/offsets/lengths/metadata и round-trip fixtures. Измерить memory/CPU/bundle size. Сохранить текущие security budgets и проверку до выделения памяти.

Оставить узкий ZipCodec port. Рассматривать fflate первым только при доказанном ограничении текущего engine; zip.js — только если реально нужен Zip64/streaming. Любая библиотека должна сохранить все limits и угрозомодель.
https://www.npmjs.com/package/fflate
https://gildas-lormeau.github.io/zip.js/api/index.html

### P1-G. CI и package provenance

- Убедиться, что PR в delivery/android-installable запускает package workflow: clean install, full check, fresh build, manifest/version consistency, dist inventory, byte-identical build, SHA-256, ZIP contents.
- Усилить lint step: текущий eslint JSON wrapper использует || true. Парсинг diagnostics можно оставить, но process/config/runtime failure самого ESLint не должен маскироваться.
- Любой lint/format/test/build/validate/checksum/package failure обязан красить gate.
- Ledger привязать к точному HEAD и CI SHA.
- Проверить ZIP и внутренние checksums; добавить внешний ZIP checksum, если это воспроизводимо.
- Shipped code change — следующий свободный patch version после проверки history. Docs-only — без bump.
- Не выпускать Git tag/release вне предусмотренного этапа.

## 7. Архитектурные решения — предпочтительный путь

### 7.1. Palette schema и validator

Оставить публичный контракт Palette Schema v2.0, но формализовать nested model одной канонической JSON Schema Draft 2020-12:
- $defs/$ref для color, typography, surfaces, borders, spacing, structural tokens, Callout models, accessibility;
- список 30 IDs брать из canonical registry или автоматически доказывать равенство schema/registry;
- сделать spike с Ajv 2020-12 standalone validators;
- если bundle delta и maintainability приемлемы — генерировать validator при build-time;
- не компилировать schema на устройстве; не включать полный Ajv в runtime без измеренной необходимости; не использовать eval/dynamic Function;
- если Ajv не оправдан, выбрать typed validator, но JSON Schema остаётся единым контрактом;
- unknown major version reject; разрешённые compatible unknown optional fields — warning + ignore, не CSS;
- $token.path разрешать только в рамках текущей Palette; обнаруживать missing references, cycles, depth limits и type mismatch;
- paletteEffects/accessibility проходят весь typed pipeline либо явно diagnostics unsupported;
- никаких произвольных CSS strings/selectors в схеме.

Измерить bundle delta, build time, CSP compatibility, tests и синхронизацию IDs; зафиксировать ADR.
https://ajv.js.org/json-schema
https://ajv.js.org/standalone

### 7.2. Callout

Typed versioned schema для 12 семейств, общие defaults, partial family overrides, независимые roles, structured geometry/effects, diagnostics и migrations. Точные имена полей принять ADR по исходному v1.2. Без новых Markdown types и без 32 decorative Callouts.

### 7.3. Structural slots

Разделить typed design tokens и renderer-specific selectors. Единая палитра и два adapters. Core не хранит DOM selectors или сырой CSS. CSS emitter принимает только validated tokens.

### 7.4. ZIP

Сохранить текущий custom codec до измеренного основания для миграции. Сохранить порт, чтобы реализацию можно было заменить без смены package semantics.

## 8. Обязательный тестовый набор

- Schema: every supported field, nested bounds/enums, unknown major, compatible unknown optional, forbidden background, 30 IDs, malformed palette.
- Pipeline: every retained field survives JSON → normalize → RenderPlan → CSS/diagnostics.
- CSS security: injection payloads in every CSS-bound path: semicolon, braces, !important, url(), data:, @import, nested var(), scripts, HTML, invalid dimensions, NaN/infinity, prototype keys, unresolved tokens.
- Colors: HEX 3/6/8 digit, rgb/rgba boundaries, compositing, token resolver parity across consumers.
- Callouts: exactly 12 types, aliases, mixed case, failure/fail/missing, unknown custom types, independent roles, title/body/link/icon/border, geometry, partial overrides, nested/collapsed, RTL, focus/hover, reduced motion, fallback.
- Obsidian compatibility: old/new --callout-color serialization or explicitly raised minAppVersion tested.
- Contrast: 4.5:1/3:1 boundaries, alpha, surfaces, gradient worst case, unresolved token unknown.
- Structural: H1-H6, typography, inline/block code, syntax tokens in Prism and CM6, Mermaid, math, footnotes, links, images/embeds, no table fills.
- Semantic: all 30 IDs, st-fo, one-letter st-lt, parser code/link/image exclusions, malformed/duplicate spans, combination policy.
- Theme invariance: identical selected palette values under simulated light/dark settings; no palette dependency on Obsidian theme vars.
- Isolation: scoped selectors; non-ESDS note and Obsidian chrome unaffected; cleanup on disable/switch.
- Background: independent selections, deterministic budget/simplification/fallback, unknown provider.
- ZIP: externally generated valid/invalid archives, traversal, duplicates, CRC/SHA, limits, nesting, high ratio, fuzz and round-trip.
- Gallery: stale/wrong/deleted cover refs, fallback, lazy loading, pagination, empty states.
- Runtime: no Node/Electron imports in Android runtime graph, listeners disposed, no unbounded scans, predictable memory budget.

Reading View and Live Preview тестировать отдельно. Mock evidence не обозначать как host evidence.

## 9. PR — действие исполнителя

Проверить открытые PR перед созданием. Если PR отсутствует, открыть Draft PR:
- base: delivery/android-installable;
- head: feature/android-gallery-ux;
- title: post-0.1.3 audit and product contract closure;
- в описании указать текущий фактический HEAD, актуальное число commits, CI, package version, scope и честные blockers;
- добавить ссылку на это задание и execution report.

Не выполнять merge автоматически. Перевести Draft в Ready только после P0 acceptance и package workflow PASS. Не утверждать, что PR открыт, пока GitHub не вернул реальный URL.

## 10. Автономный рекурсивный цикл — строго обязателен

Исполнитель не останавливается после плана, первого исправления, одного зелёного CI или промежуточного отчёта.

После каждой логически завершённой единицы:
1. изучить diff;
2. выполнить focused tests;
3. выполнить полный npm run check:full;
4. устранить все вызванные изменениям failures/warnings;
5. повторить focused + full checks;
6. создать commit и push;
7. проверить, что remote HEAD равен ожидаемому SHA;
8. дождаться CI именно этого SHA;
9. проверить job steps/logs, test count, skipped steps и package artifact;
10. обновить backlog/evidence ledger;
11. без ожидания сообщения владельца выбрать следующую наиболее приоритетную доступную задачу и продолжить.

Если CI красный — диагностировать, исправить, commit/push/re-run. Новый связанный дефект добавлять в backlog и исправлять в том же цикле, если это безопасно и входит в scope. Не задавать владельцу вопросы по рутинным деталям, которые ему делегированы.

Остановиться можно только когда:
- все P0 закрыты;
- P1 выполнены или явно отложены через ADR без потери данных/security gaps;
- полный check:full и package verification прошли на финальном SHA;
- документы и ledger совпадают с фактическим состоянием;
- PR открыт с честными статусами;
- оставшиеся задачи требуют реально отсутствующего разрешения, секрета, внешней службы или неделегированного решения.

Android phone QA не является стоп-условием.

## 11. GitHub reporting contract

Подробные отчёты публиковать в MyFajr/TZ, не в чате:
- после каждого крупного цикла создавать новый immutable report под 2ESDS/EXECUTION_REPORTS/;
- имя: POST_0_1_3_PRODUCT_GAP_CLOSURE_CYCLE_N_2026-12-08.md;
- в отчёте: branch/HEAD, источники и версии, findings, changed files, ADR, exact commands/tests, CI URL + SHA, package version, ZIP/hash evidence, PR URL, verified vs NOT VERIFIED, остаток backlog и причины, следующий шаг;
- старые отчёты не перезаписывать; обновлять status index ссылками;
- после создания перечитать файл через GitHub и проверить сохранённый текст;
- ответ в чате — только GitHub links: latest report, PR, final commit, final CI и verified ZIP;
- не вставлять в чат текст отчёта, логи, ТЗ и длинные пояснения;
- не выдумывать URLs, SHA, checksums, artifacts или заявления о завершении.

Начать с повторной проверки HEAD, PR list и package workflow; затем сразу выполнять backlog и рекурсивный цикл. Не ждать следующих заданий владельца.
