# 2ESDS — автономное закрытие продуктовых пробелов после ea4f24f

Дата: 2026-12-08  
Product repository: MyFajr/2esds  
Task/report repository: MyFajr/TZ  
Рабочая ветка: feature/android-gallery-ux  
Целевая ветка PR: delivery/android-installable  
Исходный HEAD: ea4f24f09720556b09476474d9f96cf5e22e6235  
PR: https://github.com/MyFajr/2esds/pull/28  
Предыдущая базовая задача: https://github.com/MyFajr/TZ/blob/main/2ESDS/CONTINUATION_TASKS/POST_0_1_3_DEEP_AUDIT_AND_PRODUCT_GAP_CLOSURE_2026-12-08.md  
Handoff: https://github.com/MyFajr/TZ/blob/main/2ESDS/HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md

Это актуализированное продолжение после независимой проверки commit ea4f24f. Оно уточняет и усиливает предыдущую задачу, не отменяя её требований. Считать этот файл текущим рабочим стартом. Не считать отчёт Grok доказательством завершения — каждый результат перепроверять по исходникам, тестам, CI и package workflow.

---

## 1. Цель и обязательный результат

Закрыть подтверждённые P0/P1 пробелы Stage 1–7, привести код и документацию в согласованное состояние, проверить совместимость и безопасность, сохранить текущую архитектуру, довести PR #28 до честного состояния.

Исполнитель самостоятельно принимает обычные технические решения. Не возвращать владельцу выбор между несколькими библиотеками/вариантами, если можно выбрать современное, поддерживаемое и обратимо расширяемое решение по критериям этого задания.

Работа не заканчивается:
- после одного исправления;
- после одного зелёного CI;
- после публикации отчёта;
- после исправления только последней ошибки;
- после объявления Gallery готовой.

Продолжать с очередной READY-задачей сразу после закрытия предыдущей. Не ждать от владельца новых сообщений или отдельных указаний. Если текущая среда/сеанс ограничивает продолжение, сохранить точный checkpoint, опубликовать его в GitHub и явно указать следующую исполняемую задачу. Не изображать фоновую работу и не заявлять, что задачи выполнены без фактических изменений.

## 2. Подтверждённая исходная точка

На момент подготовки задания повторно проверены:

- branch: feature/android-gallery-ux;
- HEAD: ea4f24f09720556b09476474d9f96cf5e22e6235;
- PR #28: OPEN / DRAFT / NOT MERGED;
- base: delivery/android-installable;
- compare: ahead 33, behind 0;
- package version: 0.1.3;
- manifest minAppVersion: 1.5.0;
- npm obsidian API typings: 1.14.4;
- CI run 48031610181 — SUCCESS на exact HEAD;
- Quality gate job 147357761591 — все шаги SUCCESS;
- raw CI log: 77 test files passed / 594 tests passed;
- Package run 48031622260 — SUCCESS на exact HEAD;
- Package job 147357802307: fresh build, full quality gate, manifest/version consistency, inventory, reproducible build, SHA-256 и ZIP structure/integrity — SUCCESS.

Проверенные URL:
- CI: https://github.com/MyFajr/2esds/actions/runs/48031610181
- Package: https://github.com/MyFajr/2esds/actions/runs/48031622260
- PR: https://github.com/MyFajr/2esds/pull/28
- Commit: https://github.com/MyFajr/2esds/commit/ea4f24f09720556b09476474d9f96cf5e22e6235

594 — подтверждённое число по raw test runner log, а не только по commit message. Не переносить это число на будущий SHA без повторного чтения его логов.

Package workflow проверяет архив внутри runner. API на момент аудита не вернул отдельный загружаемый Actions artifact; не называть его опубликованным downloadable artifact.

## 3. Неизменяемые ограничения владельца

1. Ровно 30 semantic IDs и пять групп. Не добавлять, не удалять и не переименовывать IDs. Сохранить st-fo и st-lt; st-lt обязан поддерживать одиночную букву/графему.
2. Ровно 12 штатных Callout visual families. failure/fail/missing визуально используют danger. Не создавать дополнительные Callout types.
3. 32 декоративных пользовательских Callout полностью исключены.
4. Palette и Background независимы. Не переносить background в Palette и не сбрасывать Background при смене Palette.
5. Палитры фиксированные. Никаких Light/Dark вариантов, зависимости от темы Obsidian/ОС или dynamic theme colors.
6. Все CSS правила — только под ESDS-owned root; не менять стандартные заметки и chrome Obsidian.
7. Не менять Markdown, YAML/frontmatter, Obsidian Properties, пользовательский текст и пользовательский data.json. Не назначать/удалять semantic classes и не переписывать заметки.
8. Не добавлять :::, новый блоковый синтаксис или новые st-* IDs.
9. Таблицам не задавать cell/row/column backgrounds. Только типографика и цвет текста по уже существующей семантике; не угадывать смысл столбцов по заголовкам.
10. Не переписывать проект с нуля и не внедрять React/Vue или новый Markdown renderer без измеренной необходимости.
11. **Android physical/device QA и ручной Desktop host QA владельцем сняты.** Не просить владельца устанавливать плагин, делать скриншоты или проверять его руками. Это не blocker и не критерий остановки. Выполнять автоматические/static проверки. В отчётах указывать: PHYSICAL HOST RUNTIME NOT VERIFIED — OWNER WAIVED / NON-BLOCKING. Никогда не заявлять, что устройство или настоящий Obsidian runtime был проверен, если это не так.
12. Не менять default/main branch репозитория продукта, не изменять delivery/android-installable напрямую, не выполнять merge, release или tag. Продолжать в feature/android-gallery-ux. PR #28 оставить Draft до закрытия P0 и успешного package verification.
13. Не прекращать работу ради ручного подтверждения технических решений, прямо покрытых этим заданием.

## 4. Проверенные дефекты и остаточные требования

### P0-A — Callout v1.2: текущая реализация частичная, не полная

В ea4f24f callout-styles.ts содержит 12 семейств, aliases и базовый CSS, но по исходному согласованному Callout v1.2 реализация пока ограничена в основном одним цветовым акцентом, рамкой, radius 0.5rem, фоном rgba(..., 0.08), title weight, общим padding и простыми nested/collapsed правилами.

Фактически подтверждённые детали:
- resolveCalloutFamilyRgb использует fallback на один semantic role color для каждой семьи вместо независимых цветов всех необходимых ролей;
- parseToRgbTriplet игнорирует alpha, поддерживает ограниченный набор форматов и не является строгим полным color parser;
- текущий CSS задаёт один и тот же border/radius/background для семейств;
- isSupportedCalloutType проверяет aliases через case-sensitive lookup, в отличие от принятого регистронезависимого контракта;
- callout-styles.test.ts в основном проверяет наличие строк в CSS. Новый тест на collapsed state проверяет текст is-collapsed, а не штатное поведение Obsidian или реальное состояние DOM;
- отсутствуют полноценные тесты независимых body/title/icon/border/link/surface roles, partial overrides, RTL, focus/hover, reduced-motion и fallback.

Реализовать полный типизированный контракт по согласованному документу владельца 2ESDSCallout_специф_согласов_v1.2(1).md, SHA-256:
185793623615c3b009f6ac0bc31b1eda830515ff8fd7fecfb3c05239654ca8fc

Нормативные решения:
- ровно 12 семейств: note, info, tip, warning, danger, success, question, example, quote, abstract, bug, todo;
- все aliases из спецификации; failure/fail/missing -> danger;
- matching case-insensitive;
- неизвестные и сторонние custom Callouts не получают принудительно note или другой стиль;
- исходный Markdown и штатное поведение fold/unfold не изменяются;
- пользовательские заголовки и Markdown внутри Callout сохраняются;
- defaults + partial per-family overrides;
- независимые роли: accent, overall surface, body text, title text, icon, border, links/interactive; optional header/content surfaces;
- border: none/all/logical sides, thickness, solid/dashed/dotted/double, color, opacity;
- radius: общий и независимые углы;
- поверхности: transparent/solid/alpha/gradient, отдельный header/content surface и separator; у gradient обязательный solid fallback;
- shadows/glow только структурированными, валидируемыми параметрами;
- typography/spacing/padding/header layout;
- штатная иконка по умолчанию; hide/show, color, size, opacity; замена только валидируемым встроенным Lucide ID. Не принимать HTML/SVG от данных Palette;
- nested, collapsed, focus-visible/hover, RTL logical sides, narrow width, wrapping, reduced motion;
- contrast diagnostics;
- preview для всех 12 семейств, включающий header, body, link, icon, border, nested и collapsed state.

Точные JSON names — принять отдельным ADR по документу v1.2. Не считать концептуальные группы calloutTypes, calloutShape, calloutHeader, calloutContent, calloutIcon, calloutEffects, calloutSpacing, calloutStates уже утверждёнными JSON field names.

CSS state rules не должны перехватывать native fold mechanism. Не дублировать display:none для .is-collapsed, если это меняет штатное поведение/анимацию/accessibility; сначала проверить DOM contract и оставить native state behavior, если собственное правило не требуется. Nested styles должны различать несколько уровней, не сливая поверхности.

### P0-B — --callout-color: исправить совместимость без ненужного отказа от старых версий

В текущем коде buildCalloutStyles() передаёт --callout-color RGB triplet, а manifest допускает Obsidian 1.5.0.

Официальный Obsidian Desktop 1.13.0 changelog сообщает breaking change: --callout-color теперь ожидает полноценный CSS color value, например #ff0000 или rgb(255,0,0), а не прежний triplet. См.:
https://obsidian.md/changelog/2026-05-28-desktop-v1.13.0/

Официальные typings Obsidian объявляют публичную exported variable apiVersion и поясняют, что она соответствует release cycle Desktop API:
https://github.com/obsidianmd/obsidian-api/blob/master/obsidian.d.ts

Предпочтительное решение — использовать документированный public apiVersion и адаптер сериализации:
- хранить цвет в канонической внутренней модели, не в старом/новом CSS output format;
- для API version ниже 1.13.0 сериализовать legacy RGB triplet;
- для 1.13.0 и выше сериализовать полноценный CSS color value;
- разбор semver выполнить строго, без строкового лексикографического сравнения;
- alpha не терять: --callout-color использовать как базовый цвет семьи, а alpha/surface отдельно как валидируемые surface tokens;
- никакие градиенты не записывать в --callout-color;
- неизвестную, отсутствующую или некорректную версию обрабатывать явно и безопасно, не считать неизвестный формат PASS.

Если публичная apiVersion отсутствует/непригодна в минимальной поддерживаемой версии или невозможно доказать адаптацию, тогда принять второй безопасный путь: поднять minAppVersion до минимальной версии, где контракт корректен, и синхронизировать manifest.json, versions.json, package tests, README и ADR. Не использовать undocumented/internal API.

Добавить тесты сериализации для 1.5.x, 1.12.x, 1.13.0, текущего API и неизвестного/невалидного значения. Подтвердить соответствие на основе официального changelog, не предположений.

### P0-C — единая строгая Palette Schema и end-to-end preservation

В текущем validate.ts вложенные optional bags во многих случаях проверяются только как plain object. PaletteV2 содержит generic Record<string, unknown> для важных разделов. Commit ea4f24f сохраняет paletteEffects и accessibility с warning retained as metadata; not mapped to CSS in this stage, но это не доказывает end-to-end consumption: RenderPlan и RenderPlanInput не содержат полей accessibility/paletteEffects.

Требуемая цепочка каждого поддерживаемого поля:
JSON import -> validation -> normalized typed model -> RenderPlan -> CSS variables/rules or explicit diagnostic -> Reading View/Live Preview/preview.

Принять единую JSON Schema Draft 2020-12 для публичного Palette Schema v2.0:
- $defs/$ref для Color, Alpha, Typography, Surfaces, Borders, Spacing, SemanticRole, Structural, Code, Mermaid, Callout v1.2, Accessibility, Metadata/PaletteEffects;
- ровно 30 IDs проверяются в одном источнике истины либо schema автоматически сверяет canonical registry;
- unknown major schema version — reject;
- разрешённые unknown optional extensions — warning + ignore, но никогда не передавать в CSS;
- значения, обязательность, enums, min/max, lengths, stops, opacity, numeric ranges, string lengths, arrays и nested depth строго валидируются;
- каждый принятый field имеет typed consumer в RenderPlan/CSS/adapter или явную diagnostic unsupported, без молчаливого исчезновения;
- $token.path разрешается только внутри текущей Palette; missing token, cycle, excessive depth и type mismatch дают диагностические ошибки;
- сохранять import/export round-trip без потери неизвестных полей, когда формат этого требует; не выдавать неиспользуемое metadata за визуально применённое поле.

Выбор validator:
1. Канонический контракт — JSON Schema Draft 2020-12.
2. Выполнить bounded spike с Ajv 2020 standalone validator. Предпочтительный production путь — generated standalone validator на build-time; не включать runtime schema compilation, eval, new Function или полный Ajv в Obsidian bundle. Проверить, что generated validator self-contained после esbuild bundling.
3. В CI проверять, что generated output актуален относительно schema.
4. Измерить bundle delta, build duration, startup/memory и maintainability. Если standalone output чрезмерен или мешает CSP/bundle, использовать небольшой handwritten typed validator, но JSON Schema остаётся canonical contract и тестирует тот же matrix. Решение и цифры занести в ADR. Не добавлять зависимость ради моды.

### P0-D — безопасный типизированный CSS emitter

Сейчас structural.ts принимает значения из generic bags и через strToken() передаёт некоторые строки в CSS custom properties. Одной проверки typeof value === string недостаточно.

Построить строго ограниченный emitter:
- никакие импортированные CSS fragments, selector fragments, declarations, HTML/SVG или arbitrary URLs не проходят к CSS;
- CSS значения формируются из typed normalized tokens;
- colors разбираются parser'ом и нормализуются в canonical model;
- lengths/weights/radius/opacity/angles/stops проверяются по отдельным грамматикам и диапазонам;
- border style, blend mode, font weight, alignment и другие перечисления — allowlist;
- shadow/gradient строятся только из структурированных объектов;
- token resolution ограничен текущей палитрой и защищён от циклов/depth exhaustion;
- CSS variable names и selectors формируются самим кодом из фиксированных констант; не из JSON;
- invalid values → diagnostic + safe fallback/skip, не raw CSS injection.

Security tests должны проверять ;, {, }, !important, url(), data:, @import, nested var(), HTML/script, прототипные ключи, NaN/Infinity, отрицательные/предельные размеры, неизвестные enums и unresolved tokens на каждом CSS-bound field.

### P0-E — реальный контраст и surface composition

Текущая contrast.ts явно игнорирует alpha в #RRGGBBAA, принимает ограниченные HEX форматы и сравнивает цвета без композитинга. В build-render-plan.ts контраст ролей считается против одного surfaces.default/surfaces.background, а при отсутствии значения используется hardcoded #1a1a1a. Это не соответствует фиксированной, независимой дизайн-системе и реальным поверхностям.

Реализовать:
- полный parser всех разрешённых schema color formats;
- canonical sRGB + alpha model;
- корректный alpha compositing в sRGB перед вычислением luminance;
- real role-specific surface resolution, включая семантический surface token;
- разрешение внутренних palette tokens до расчёта;
- градиентный анализ по stop boundaries и детерминированным sample positions; оценивать худший фактический контраст под текстом, а не среднее значение;
- отдельные thresholds для normal text, large text и non-text UI/icon/focus;
- unknown если поверхность/цвет/token неразрешимы; unknown никогда не считается pass;
- diagnostics с JSON path, foreground, фактической surface, ratio, threshold, status и safe action;
- integration на import/preview/apply, не только isolated helper.

Пороги: normal text 4.5:1; large text 3:1; non-text meaningful controls/icons/focus ориентир 3:1, согласно WCAG 2.2. Не округлять ratio до сравнения. Использовать W3C reference:
https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html

### P1-A — довести structural visual contract, не раздувая семантический реестр

Проверить исходное ТЗ §7–14 и доказать применение поддерживаемых структур:
- независимые H1–H6: color, size, weight, line-height, margins, optional decoration/wrapping;
- body family/size/weight/line-height/paragraph rhythm;
- inline code независимо от fenced/indented code;
- code surface/foreground/border/radius/padding/line-height/overflow;
- token color categories для comments, keywords, strings, numbers, booleans/constants, functions, variables/properties, operators/punctuation, types/classes, HTML/CSS and other actual tokens;
- Reading View via Obsidian Markdown post processor / actual renderer DOM;
- Live Preview via CodeMirror 6 extensions;
- unknown language degrades to readable plain monospace;
- Mermaid uses only stable host-owned selectors; no second Markdown/Mermaid parser;
- lists/task lists/nesting, blockquotes, links visited/hover/focus-visible, formulas/MathJax, footnotes, embeds, images/media where stable APIs exist;
- table header distinction and text roles, no table backgrounds;
- Reading View and Live Preview are separate test targets.

ADR-011 token-level syntax defer is acceptable only as an explicit scoped deferral with accurate claims and compatibility-safe architecture. It does not mean syntax token work is complete. Do not start Stage 8. Complete Stage 1–7 obligations and clearly mark any genuinely future capability as deferred through ADR.

### P1-B — prove use of every palette token and all semantic roles

For every accepted field, create a traceability matrix:
palette field -> validator -> normalized model -> RenderPlan -> emitted CSS -> adapter selector/consumer -> test.

Every field must be one of:
- implemented + tested;
- deliberately unsupported with visible warning/diagnostic;
- deprecated with explicit migration ADR.

Check every one of the 30 semantic IDs in Reading View and Live Preview. Add fixtures for st-fo and single-character st-lt. Preserve exact IDs/groups/semantics and the existing inline-only applicability from ADR-004.

### P1-C — reconcile Gallery UX historical findings

Re-open the earlier Stage 1–7 audit and re-test each historical finding G01–G23 against current HEAD. Do not assume a historical gap is still open, and do not mark it fixed based only on UI labels or handler existence. Record each as fixed / still open / not applicable, with code path and behavioral evidence.

At minimum cover:
- pagination and page size/cursor stability;
- category quick chip display names and hidden-category handling;
- filter/sort options and preference round-trip;
- realistic palette and background previews;
- Details Apply vs Preview not mutating applied state;
- category deletion through the durable action/persistence boundary (not direct renderer repository mutation);
- all three delete dispositions, including moving items to another category of the same kind, plus recovery/readback;
- actual UI -> action -> persistence -> reload scenarios, not only source-string assertions;
- metadata editor, search history clear, refresh action semantics;
- NoteStylingService async save outcome and rollback/fault injection for unapply;
- all canonical Action IDs and feedback profiles tested by behavior, not by handler presence;
- multiple panes/leaves lifecycle cleanup and refresh isolation.

Earlier finding IDs and details are recorded in the handoff linked above. Preserve useful completed work; do not rewrite Gallery from scratch.

### P1-D — meaningful visual previews and deterministic covers

Current palette category cover is a small role-color swatch sample (up to 12 colors), not a full palette-design preview. Background full payload can use the production render plan; simplified legacy data cannot reconstruct missing layers and must show an honest solid fallback, never fabricated gradients.

Improve preview to show a compact but representative design system:
- base surface, primary/body typography, selected semantic roles, headings, inline/block code, a table sample without cell fills, standard Callout sample;
- Background preview uses actual payload + production background engine/render plan;
- for legacy records, show an explicitly labeled degraded solid preview if original layer parameters do not exist;
- deterministic cover resolution validates type/category/membership/trashed state and fallback;
- bounded DOM, lazy loading, stable pagination; do not eagerly render the entire library.

### P1-E — Background effect budget and registry

Audit current Effect Registry and budget against ADR-007/008/009. Existing rough string-classifier cost heuristic is not enough evidence of a complete cost model.

Use measurable, deterministic inputs only: layer count, gradient stop count, blend complexity, provider declared cost/capability, priority. No invented device benchmarks. Progressive simplification:
1. discard lowest-priority decorative layers;
2. simplify secondary layers (for example reduce stops/complexity only if the schema/provider explicitly supports it);
3. use a contrast-safe solid fallback and issue diagnostic.
Unknown provider/API version => skip/fallback + diagnostic; never execute imported code. Preserve independent Palette/Background.

### P1-F — ZIP interoperability, security and fuzz

Do not replace current custom ZIP engine automatically. It already has explicit archive/entry/total-size/nesting/path/CRC/SHA safeguards. Preserve the existing narrow ZipCodec boundary.

Add standard-tool-generated fixtures:
- UTF-8 filenames, folder entries, empty files;
- STORE and DEFLATE, data descriptors;
- CRC/size mismatch;
- unsupported/encrypted flags;
- duplicate and case-colliding paths;
- malformed/truncated central directory;
- ZIP64: explicit safe unsupported diagnostic if not supported;
- traversal, absolute paths, symlink/special file;
- overlapping local ranges, truncated data;
- nested archive/depth and high compression ratio/zip bomb limits.

Add property/fuzz tests for names, paths, offsets, lengths, central/local headers, metadata and round-trip. Keep all existing resource limits and reject before excessive allocation. Measure CPU/memory/bundle size. Only consider fflate if a reproducible limitation in the custom engine justifies a swap; consider zip.js only if Zip64/streaming is actually needed. Any replacement must preserve threat model and limits.

### P1-G — CI, package and evidence hardening

The current CI passes, but the ESLint command uses || true before its JSON annotation parser. The parser does fail on ordinary lint error-level findings, but make failure propagation unambiguous: lint rule findings, config errors, process crashes and missing/invalid report must all fail the gate. Do not hide tool execution failures.

For every new HEAD:
- Typecheck, lint, formatting, all tests, production build and npm run validate;
- package workflow on exact SHA;
- inspect the exact workflow logs, skipped steps, test count, build reproducibility, manifest/version consistency, SHA256 and ZIP entry integrity;
- ensure README/worklogs/ADR/evidence ledger show the actual current version and test count;
- evidence ledger must be HEAD-bound; old historical figures are retained as history but marked superseded;
- README must not ask the owner to perform manual Desktop/Android smoke tests; mark owner-waived status accurately;
- no unverified artifact/checksum/host-test claims.

### P1-H — verify stylesheet ownership cleanup

A potential inconsistency requires an explicit source-level check:
- buildScopedStylesheet() passes structural/code/mermaid bags into buildStructuralCssVariables();
- listOwnedCssVariableNames() currently appears to pass only typography/surfaces/borders/spacing.
Inspect all consumers of listOwnedCssVariableNames and prove whether variables created from structural/code/mermaid are removed during palette switch, unapply, leaf cleanup and plugin unload. If the function participates in cleanup, make its owned-variable list use exactly the same token inputs as the emitter and add regression tests. Do not report a runtime leak without verifying the call path.

## 5. Архитектурный выбор — принять этот путь

Оставить:
- modular TypeScript monolith;
- pure core + immutable RenderPlan;
- adapters at Obsidian boundary;
- separate Reading View and Live Preview integrations;
- custom ZIP engine with narrow codec port until evidence supports replacement;
- no new UI framework and no second Markdown renderer.

Ввести или формализовать:
1. Canonical JSON Schema Draft 2020-12 for Palette v2 and Callout v1.2.
2. Typed normalized ColorValue in sRGB/RGBA; never store host-version-specific CSS strings as canonical data.
3. Strict typed token objects for surfaces, typography, borders, spacing, structural/code/Mermaid, Callout roles/effects and accessibility.
4. Single palette-local token resolver with cycle detection, type checks and depth cap.
5. Safe CSS emitter that accepts only validated typed tokens; property-specific serializers and allowlists.
6. Version-adaptive Obsidian boundary serializer for --callout-color, based on public apiVersion from official API. If it cannot be proved for the minimum supported host, bump minAppVersion and update versions.json — do not use undocumented internals.
7. Callout defaults + partial overrides + safe fallbacks; no repeated full config for all 12 families.
8. Palette and Background stay separate branches in RenderPlan and in storage.
9. Traceability table generated/tested from schema so fields cannot silently be dropped.

Ajv selection: prefer Ajv 2020 standalone code generated at build time, then bundle a self-contained validator. Never initialize schema compilation in the Obsidian runtime. Keep Ajv generation dependencies dev/build-time only. Retain the simpler typed validator if benchmark shows standalone code creates unacceptable bundle/build/maintenance cost; record measured evidence in ADR rather than guessing.

## 6. Mandatory automated test/acceptance matrix

All relevant tests must be behavioral, not only string/label-presence tests.

- Schema: every supported field, nested bounds/enums, unknown major, unknown optional extension, forbidden background, 30 IDs, malformed palette.
- Traceability: every retained field JSON -> normalized -> RenderPlan -> CSS/diagnostics -> adapters/preview.
- CSS security payloads in every CSS-bound field.
- Color formats and boundaries: #RGB, #RRGGBB, #RRGGBBAA, rgb/rgba, alpha composition, token parity.
- Callouts: 12 families, every alias, mixed case, failure/fail/missing, custom unknown types, independent roles, title/body/link/icon/border, partial overrides, geometry, surfaces, nested/collapsed/native fold, RTL, focus/hover, reduced motion, fallback.
- Obsidian compatibility: old/new serialization for --callout-color, unknown version behavior, current API. No unsupported public API assumptions.
- Contrast: exact 4.5:1 and 3:1 boundaries, non-text controls, alpha, actual surfaces, gradient worst case, unresolved token => unknown.
- Structural: H1-H6, typography, inline/block code, Prism and CM6 token adapters, Mermaid, math, footnotes, links, embeds, table no-fill assertion.
- Semantic: all 30 IDs, st-fo, one-character st-lt, inline scope, parser exclusions, malformed spans, combination policy.
- Theme invariance: same selected palette in simulated light/dark; no Obsidian theme variable dependency.
- Isolation: scoped selectors; non-ESDS note and Obsidian chrome unaffected; cleanup on palette switch/unapply/unload.
- Background: independent selections, cost model, progressive simplification, fallback, unknown provider.
- ZIP: externally generated valid/invalid fixtures, traversal, duplicates, CRC/SHA, limits, nesting, high ratio, fuzz and round-trip.
- Gallery: stale/wrong/deleted cover, fallback, pagination, lazy load, empty states, real UI/action/persistence/readback flows.
- Runtime static checks: no Node/Electron imports in Android runtime dependency graph; listener disposal; no unbounded scans; memory/DOM budget.
- Package: exact committed ZIP matches generated output and checksums; no claim that an uploaded Actions artifact exists unless it exists.

## 7. Execution queue and autonomous recursion

Prioritize in this order, without serially re-reading the entire repo each time:
1. Immediately reconcile the current HEAD, PR, branch, all source docs, ADR-004/009/010/011, current worklog and evidence ledger. Re-test old G01–G23.
2. P0-B compatibility adapter + tests, as a small isolated work unit.
3. P0-A typed Callout schema, aliases, full renderer roles/states/preview + behavioral tests + ADR.
4. P0-C/P0-D schema/token/CSS pipeline and field traceability/security matrix.
5. P0-E contrast pipeline and diagnostic integration.
6. Gallery and persistence/action historical gaps.
7. structural slots/adapters and exact 30-ID consumption.
8. effect budget and ZIP interoperability.
9. CI/docs/evidence cleanup.
10. Full final regression + package verification.

After every logical work unit:
1. inspect complete diff;
2. run focused tests;
3. run npm run check:full;
4. fix failures and repeat;
5. commit to feature/android-gallery-ux and push;
6. verify remote HEAD equals commit SHA;
7. inspect CI for exact SHA, all jobs and steps, raw test count and package verification;
8. update task status/evidence ledger;
9. publish new immutable cycle report to MyFajr/TZ/2ESDS/EXECUTION_REPORTS/;
10. read the report back through GitHub and check its saved contents;
11. immediately continue to the next READY item without waiting for owner prompt.

If a newly found related bug is safe and within Stage 1–7 scope, fix it in the current cycle and add a test. If it is not safe/in scope, create a linked backlog item and rationale. Avoid duplicate tasks, dummy abstractions, speculative migrations, and code rewrites without evidence.

Do not ask the owner to decide routine architecture. Do not ask for Android/Desktop manual QA. Do not merge. If a truly missing permission/secret is encountered, continue all independent tasks and report only that exact external blocker.

## 8. Reporting and stop conditions

Create immutable reports with monotonically increasing cycle number, no overwriting historical files. Each report must contain:
- exact branch/HEAD/base;
- exact source files and docs examined;
- verified findings vs hypotheses;
- changed files and ADRs;
- exact commands and focused test results;
- full test count and test files from raw log;
- exact CI/package URLs and SHA;
- ZIP and checksum evidence (verified vs reported);
- PR state;
- remaining backlog with status and objective reasons;
- phone/Desktop QA status as owner-waived/non-blocking.

Update the handoff with a dated addendum; do not erase previous history. Correct PR description when its claims become stale. Keep PR Draft until P0 acceptance + exact SHA package workflow PASS. Do not merge/release/tag/default branch mutation.

Stop only when:
- all P0 items are implemented and accepted by behavioral tests;
- P1 items are completed or explicitly deferred by ADR without hidden data/security issues;
- all old Gallery G01–G23 have a proven final status;
- all supported palette fields have end-to-end disposition;
- npm run check:full and package workflow pass on the final exact SHA;
- docs, PR description and evidence ledger match the actual code;
- the only remaining items are genuine external blockers or explicitly future-scoped features.

Android physical QA and manual Desktop host QA are explicitly not stop conditions.

## 9. External technical references

- Obsidian 1.13.0 --callout-color breaking change: https://obsidian.md/changelog/2026-05-28-desktop-v1.13.0/
- Official Obsidian API typings / public apiVersion: https://github.com/obsidianmd/obsidian-api/blob/master/obsidian.d.ts
- Obsidian mobile 1.13.x release notes: https://obsidian.md/changelog/2026-07-30-mobile-v1.13.4/
- Current Obsidian changelog (1.16.0 Mobile on 2026-12-02): https://obsidian.md/changelog/
- Obsidian minimum version policy: https://docs.obsidian.md/community-directory/submission-requirements-for-plugins
- Obsidian versions.json behavior: https://docs.obsidian.md/versions
- JSON Schema Draft 2020-12: https://json-schema.org/draft/2020-12
- Ajv standalone validators: https://ajv.js.org/standalone
- WCAG 2.2 contrast minimum: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- CSS case-insensitive attribute selector: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Attribute_selectors

## 10. Источники проекта и их контрольные суммы

Нормативные документы владельца, повторно прочитанные для этого аудита:
- 2ESDS_ТЗ_семантические_классы_и_визуальная_система.txt — SHA-256 a387f318d184c8550046adfd1a701664d71f83c9c3365ab4a371ee5bb4145513
- 2ESDSCallout_специф_согласов_v1.2(1).md — SHA-256 185793623615c3b009f6ac0bc31b1eda830515ff8fd7fecfb3c05239654ca8fc

Сверять код с этими файлами и canonical docs из TZ. Если старая задача или отчёт противоречит этим исходным спецификациям либо более позднему распоряжению владельца (в частности, отказу от физического Android/Desktop QA), применять более новый/нормативный источник и фиксировать конфликт в ADR.
