# 2ESDS — полный аудит соответствия Stage 1–7 и завершение PR #28 после cycle 03

Дата: 2026-12-08  
Product repository: MyFajr/2esds  
Task/report repository: MyFajr/TZ  
Рабочая ветка: feature/android-gallery-ux  
Целевая ветка PR: delivery/android-installable  
Проверенный HEAD: 4bba290d89071a6fc574afa738be357c0ef9d259  
PR: https://github.com/MyFajr/2esds/pull/28  
Предыдущий отчёт Grok: https://github.com/MyFajr/TZ/blob/main/2ESDS/EXECUTION_REPORTS/POST_0_1_3_INDEPENDENT_REAUDIT_EA4F24_CYCLE_03_2026-12-08.md  
Handoff: https://github.com/MyFajr/TZ/blob/main/2ESDS/HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md

Это новое обязательное продолжение после независимой проверки cycle 03. Не считать отчёт cycle 03 или его статусы DONE нормативным доказательством завершения: в них выявлены расхождения с первичными требованиями владельца и исходной Stage 5–7 спецификацией. Не начинать проект заново. Сохранить подтверждённые реализации, но исправить неверные dispositions, закрыть обнаруженные пробелы и получить честный PR.

---

## 1. Что подтверждено на входе

Точная кодовая точка:

- Branch: feature/android-gallery-ux
- HEAD: 4bba290d89071a6fc574afa738be357c0ef9d259
- Package: 0.1.3
- PR #28: OPEN / DRAFT / NOT MERGED, base delivery/android-installable
- Compare: 50 commits ahead / 0 behind
- CI run 48075850698: SUCCESS на exact HEAD; job 147510513626
- Raw Vitest: 89 test files / 807 tests passed на exact HEAD
- Package run 48075860841: SUCCESS на exact HEAD; job 147510548940
- Package checks: fresh rebuild, full check, manifest/version, dist inventory, reproducible build, SHA-256, ZIP structure/integrity — все шаги completed/success, skipped нет.

Источники:
- CI: https://github.com/MyFajr/2esds/actions/runs/48075850698
- Package: https://github.com/MyFajr/2esds/actions/runs/48075860841
- Commit: https://github.com/MyFajr/2esds/commit/4bba290d89071a6fc574afa738be357c0ef9d259
- PR: https://github.com/MyFajr/2esds/pull/28

Это подтверждает качество сборки и имеющихся тестов, но само по себе не доказывает соответствие каждому пункту UX/Callout/Palette спецификаций. Новый тестовый счётчик требуется получать из raw log каждого будущего exact SHA. Не утверждать, что ZIP опубликован как downloadable Actions artifact: текущий Package workflow проверяет архив внутри runner.

## 2. Нормативные источники — порядок приоритета

Использовать в следующем порядке:

1. Первичные файлы владельца, переданные в разговор:
   - 2ESDS_ТЗ_семантические_классы_и_визуальная_система.txt  
     SHA-256: a387f318d184c8550046adfd1a701664d71f83c9c3365ab4a371ee5bb4145513
   - 2ESDSCallout_специф_согласов_v1.2(1).md  
     SHA-256: 185793623615c3b009f6ac0bc31b1eda830515ff8fd7fecfb3c05239654ca8fc
2. Каноническая спецификация UX/UI Stages 5–7:
   MyFajr/TZ/2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md
3. Детальные Stage 6 спецификации:
   - STAGE_6/SPECIFICATION/02_SHARED_CONTRACTS_AND_CAPABILITIES.md
   - 06_1_UI_FOUNDATION.md
   - 06_2_NAVIGATION.md
   - 06_3_CATALOGS.md
   - 06_4_ACTIONS_PREVIEW_FEEDBACK.md
   - 06_5_EDITORS.md
   - 06_6_SELECTION_BULK.md
   - 06_7_INTEGRATION_QA_ACCEPTANCE.md
4. Stage 7:
   STAGE_7/01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION.md, разделы 7.1–7.7.
5. ADR-001…ADR-021, AGENTS.md, текущий исходный код, тесты, worklogs, evidence ledger.
6. Официальная техническая документация Obsidian, JSON Schema/Ajv, WCAG 2.2.

Конфликтующие статусы старых отчётов, ADR и worklogs не могут отменять первичную спецификацию. Исторические файлы не переписывать: добавить датированные supersession addenda и обновить актуальный статус.

## 3. Неприкосновенные ограничения

- Ровно 30 Semantic IDs и 5 групп; 435 пар и их утверждённые статусы не переопределять без отдельного основания. st-fo и st-lt, включая одиночную букву/графему, сохраняются.
- Не добавлять, не удалять и не переименовывать semantic IDs.
- Ровно 12 штатных Callout visual families. failure/fail/missing используют семейство danger. Не создавать новых Markdown Callout types.
- 32 декоративных Callout исключены.
- Palette и Background — независимые типы, валидаторы, хранилища и ветви RenderPlan.
- Нет Light/Dark variants и зависимости палитры от темы Obsidian/ОС.
- CSS только под ESDS-owned root. Никаких глобальных изменений обычных заметок и Obsidian chrome.
- Не переписывать Markdown, YAML/frontmatter, Obsidian Properties, пользовательский текст или пользовательские заметки. Не назначать/не удалять классы.
- Таблицы не получают cell/row/column backgrounds.
- Не вводить ::: и новый block syntax.
- Сохранить modular TypeScript monolith, pure core, RenderPlan и Obsidian adapters. Не внедрять новый UI framework или второй Markdown renderer без измеренной необходимости.
- Не добавлять Node/Electron/fs зависимости в runtime bundle Android.
- Не заменять ZIP codec/engine без доказанной причины; сохранить resource limits и ZipCodec port.
- Не менять main/default и delivery/android-installable напрямую. Не merge, не release, не tag без отдельного решения. PR #28 — единственный текущий PR; не создавать дубликат.
- Android physical QA и ручной Desktop host QA владельцем сняты. Они NOT VERIFIED / OWNER WAIVED / NON-BLOCKING, не являются задачей и не являются stop condition. Не запрашивать устройство, скриншоты или установку у владельца.

## 4. Ключевые независимые findings — обязательны к исправлению/проверке

### F01. Callout v1.2 объявлен DONE преждевременно

Cycle 03 и PR body заявляют P0-A DONE, но одновременно перечисляют «Full Callout v1.2 geometry/icon matrix beyond color/structure — deferred (ADR-011)». Это противоречие:
- ADR-011 посвящён только token-level syntax highlighting;
- он не является ADR для отсрочки геометрии Callout;
- первичная Callout v1.2 спецификация владельца найдена и её SHA-256 указан выше;
- Callout спецификация требует ключевые параметры §§3–8 как часть утверждённого контракта, а не только цвета и структуру.

ADR-013 также говорит, что файл владельца не найден в MyFajr/TZ. Это историческое утверждение о доступности файла в том репозитории, но оно не может использоваться как основание игнорировать предоставленный первичный файл. Исправить context/traceability: явно указать, что авторитетный источник получен от владельца, зафиксировать его SHA-256 и сверить ADR-013 с ним.

Текущая Callout-модель подтверждённо уже имеет независимые роли, surfaces, icons, базовые borders/radius/shadow/glow, previews и alias mapping. Сохранить реализованное. Довести недостающие поля из первичного файла:

- Border: perimeter/none, logical accent stripe, top/bottom и комбинированные стороны; независимые width/style/color/opacity сторон, если задано; logical start/end для RTL.
- Title: alignment start/center/end, header padding, separator, compact/spacious.
- Body: body padding, line-height, links/interactive roles.
- Spacing/layout: common padding, отдельные title/body padding, vertical external margins, title-content gap, compact/standard/spacious presets, full available width, optional max-width and alignment.
- Surfaces: отдельные header/content backgrounds, opacity, separator, solid fallback for gradient, optional blending only through typed allowlisted model.
- Icon: preserve native by default, show/hide/color/size/opacity, allowlisted built-in Lucide ID and safe fallback.
- States: native fold/collapse remains host-owned; nested blocks at multiple depths remain visually distinct; interactive focus/hover; RTL logical sides; no horizontal overflow; reduced motion.
- Не вводить animations, которые конфликтуют с native fold/accessibility. Не переписывать callout Markdown.
- Preview: все 12 families; heading, body, link, icon, border, distinct header/body surfaces, nested, collapsed/folded and narrow-width cases.

Точные JSON names сначала сверить с первичным документом §12 и текущим ADR-013. Добавить только согласованные названия или amend ADR-013 с полным mapping. Не invent conceptual keys.

### F02. Callout contrast pipeline недостаточно полон

В текущем callout-contrast.ts диагностика вычисляет главным образом title/body contrast и использует общую surface. Требуется проверить:
- title/body against the actual headerSurface/contentSurface respectively;
- link, icon, separator, border and meaningful focus/interactive contrast against adjacent surfaces;
- transparent surfaces — unknown, never pass;
- alpha surfaces — compositing over relevant real surface bounds, not only generic white/black shortcut;
- gradient — worst-case continuous/interpolated path, not only explicit stop colors;
- invalid/unresolved colors and unknown surfaces — explicit diagnostic with path and unknown status;
- target thresholds: body text 4.5:1, large text 3:1; meaningful non-text UI components/indicators/graphics 3:1 per WCAG 2.2 SC 1.4.11.
- no auto-correct that destroys palette identity; emit diagnostic + safe fallback where required.

Add exact boundary tests, alpha composition, header/body surfaces, interpolated gradient worst-case, link/icon/border/focus, unknown. Keep diagnostics visible in RenderPlan/preview/import/apply as appropriate.

### F03. Canonical JSON Schema is missing

ADR-014 selects a handwritten validator implementing a “Draft 2020-12 subset”, but the repository currently has TypeScript types/validator rather than a canonical JSON Schema Draft 2020-12 document. It cannot serve as one machine-readable contract for the editor, import/export, fixtures, validators and future compatible extensions.

Chosen architecture:
1. Add canonical Palette v2 JSON Schema Draft 2020-12; add Callout v1.2 schema using the approved contract.
2. Use Ajv 2020-12 as a bounded build/test-time tool; generate standalone validators at build time. Do not compile schemas in the Obsidian runtime; do not ship Ajv runtime if not needed; no eval/new Function.
3. Keep token resolution, color canonicalization, cross-field checks and business invariants in typed pure TypeScript.
4. Generated validators must be deterministic and checked for staleness in CI. Runtime import uses the generated standalone function or a measured small typed validator cross-checked against the canonical schema.
5. Measure bundle delta, build duration, startup and maintenance cost. If the handwritten validator remains preferable, retain it only with schema conformance tests and explicit reasons; the JSON Schema still remains canonical.
6. Unknown major schema version rejects; compatible minor policy is explicit; unknown optional properties warn+ignore/preserve only where policy says, never flow to CSS.
7. Palette-local token resolver supports cycle detection, type checking, depth cap and unresolved-reference errors.
8. All CSS-bound fields are strictly typed/allowlisted, no raw CSS/HTML/SVG/URL.

Official Ajv reference: https://ajv.js.org/json-schema (Draft 2020-12 uses Ajv2020; it is not backward-compatible with older drafts in the same instance). Standalone reference: https://ajv.js.org/standalone.html (generated validators can run without initializing Ajv, reduce runtime bundle/startup and avoid Function-based runtime compilation).

### F04. Gallery sorting/filtering was incorrectly excluded by ADR-018

ADR-018 marks G05/G06 “not part of Gallery contract”. This contradicts the canonical Stage5 specification:
- Stage5 §9 requires 9 item sorting choices: category/default order, name asc/desc, modified recent/old, created recent/old, used recent/old.
- Stage5 §10 requires category, favorite/unfavorite, global-only object kind, modified date today/7d/30d/custom if practical, source only if reliably persisted, validity/state only if there is a real user need. Filters combine, Reset and Apply exist, active chips show applied filters.
- Stage5 §29.1 explicitly classifies Core-03 “basic sorting and filtering” as P0 and says “all sortings §9 and basic filters”.

Current main-view-renderer.ts shows only three sort options (name, updatedAt, lastOpenedAt) and two filters (favoritesOnly/recentsOnly). Current LibraryViewPreferences.itemSort has five values, not the nine options. This is not a complete implementation of the Stage5 Core-03 P0 contract.

Implement missing sort/filter variants only where corresponding metadata is actually available. Do not invent dates; unknown remains unknown and sorts safely. In particular:
- category/default order vs item order must be explicit;
- name ascending/descending;
- updatedAt recent/old;
- createdAt recent/old;
- lastUsedAt recent/old only when actual use/apply timestamp exists (do not substitute lastOpenedAt);
- stable deterministic tie-breaks;
- filters combine conjunctively unless source defines otherwise;
- date range uses timezone-safe boundaries and handles unknown dates;
- category filter respects Palette/Background type separation;
- object type filter appears only in a genuinely combined/global result;
- source filter only if import provenance/creation source reliably exists;
- invalidity filter only if supported by a meaningful user action;
- active filter chips, Apply/Reset, and preference persistence round-trip;
- sort never silently changes category order.
If one optional field cannot be supported, hide/disable that filter with explicit reason and document as optional; do not demote Core-03 P0 sorts to “not a gallery contract”.

### F05. Visible metadata commands are still stubs

Current register-actions.ts contains:
- action.object.update-metadata → warning “Metadata editor needs explicit description/tags input; no values were changed”.
- action.category.update-metadata → warning that description/icon fields are absent.
- action.search.history.clear → warning that history is not stored; no history changed.
- action.library.refresh → reports “Library refreshed (in-memory)”.

Reconcile each with Stage5 canonical Action record and actual UI availability:
- object metadata update is in the 121-action source as edit description/tags. Implement typed description/tags input, validator, editor UI and durable persistence if required by the approved contract.
- category metadata fields: check whether the canonical Stage5 spec actually requires the fields. If not, mark command unsupported/hidden or disabled with reason and do not render it as an enabled action. Do not invent schema fields just to satisfy an action ID.
- search history clear: either implement actual persisted search history and clear semantics, or mark command unavailable/disabled and remove it from visible active surfaces. A clickable no-op warning is not an implemented command.
- library refresh: canonical Action record says explicitly reread library. Implement reload/reconciliation from authoritative PluginDataHost through a typed LibrarySession use case, with generation conflict protection and catalog sync; or mark it disabled if no safe reload is available. “in-memory refresh” does not fulfil “reread library”.
- No fake success, no enabled placeholder, no command visually marked available without an operational handler.

### F06. Action icon metadata is not rendered

Current shared-ui/components.ts defines ButtonProps.iconKey but createButton only renders text/aria-label/disabled/onActivate; iconKey is ignored. main-view-renderer passes iconKey from action visual metadata, but the component emits only text and accessible name. The 121 visual records currently identify their icons as Stage5 proposals, not validated evidence that the icon keys are emitted/rendered.

Implement one shared safe icon renderer using Obsidian’s supported setIcon/Lucide path, with validation and fallback. Prove each actually used icon key exists in the declared minimum supported environment; preserve accessible name; icon must not be the only source of accessible name; no emoji substitute. Test icon rendering and fallback. Ensure icon source/placement metadata is really consumed by each intended component/entrypoint. Do not add a UI framework.

### F07. 121 canonical actions — line-by-line behavioral traceability still required

The presence of 121 stable IDs, 13 feedback profiles and registered handlers is not sufficient. Reconcile all 121 entries in Stage5 §25.1.3, Stage5 §12 and Stage6 §6.4 with:
- per-action record (label, description, accessible name, icon, group/context, scope/typed target, placement, primary/secondary/overflow, priority, destructive, desktop/mobile availability, shortcut capability, availability state, feedback profile, message keys, confirmation, cancel/retry/undo rules);
- UI entrypoint(s) and whether the user can actually activate it;
- canonical dispatcher handler/use-case;
- typed input/context validation and capability gating;
- persistence/recovery boundary where state mutates;
- visible success/partial/failed/cancelled/outcome-unknown feedback;
- behavioral test (not just presence string);
- availability of hidden/disabled/enabled/loading states.

Produce a row per canonical Action ID. All 121 retained; deprecated alias resolves once to canonical action. The 13 feedback profiles remain exact. A placeholder may remain only as hidden/disabled with a truthful reason; never report it implemented because the handler exists.

Re-open historical Stage6 AUD-006…AUD-009 against 4bba290. Do not reuse the December 6 audit statuses without checking current code:
- Activity Log may now read/write durable ActivityEvents; prove through reload.
- Undo/Redo/version restore may now have repository support; prove actual dispatcher + UI + durable state + reload.
- 22 prior Stage7 actions without handlers need current disposition.
- Five prior Stage6 placeholders need current behavior review.
- All delete dispositions, category restore and bulk failure isolation remain tested.

### F08. Stage6.1 shared UI primitives and accessibility coverage

Compare current components.ts and actual renderer with 06_1_UI_FOUNDATION.md §5–§10:
- existing primitives include Button/Card/TextInput/Select/Checkbox/InlineMessage/DialogShell;
- inventory which requested reusable primitives are needed at multiple locations (IconButton, menu item, object/category card, filter chip, tab/navigation item, selection control, confirm dialog/bottom sheet, status/operation/progress, loading/empty/error/disabled).
- Add only components that have real reuse and stable contracts; do not create abstractions used once.
- For every reusable primitive define typed props, states, callbacks, accessible name/role/description, keyboard behavior, focus handling and lifecycle cleanup.
- Verify 48px/48dp target policy used by Stage5/6, keyboard Enter/Space/Escape, visible focus, labels/describedby, dialog focus management, reduced motion, narrow windows and overflow.
- User-facing icon buttons need accessible names even when icon rendering works.
- All UI CSS remains root-scoped.

### F09. Full stage-by-stage and substage inventory — no omitted third-level requirements

Create a traceability workbook/report or Markdown matrix covering every source heading, numbered paragraph, bullet, table row, action record and acceptance criterion from Stages 1–7. No sampling. Assign a stable requirement key to each atomic requirement. For every row record:
source path + heading/paragraph/row → requirement text/summary → implementation files/handler/UI placement → action ID or “not applicable” → persistence/data route → test name/file → exact commit/CI evidence → status.

Required coverage:

**Stage 1 — Foundation**
- repository/architecture layering and dependency direction;
- pure core boundaries;
- composition root and platform adapters;
- TypeScript/compiler/toolchain;
- lint/format/check scripts;
- security/runtime import graph;
- lifecycle ownership/disposal;
- documentation/AGENTS consistency;
- automated checks and unverified host/performance facts.
Keep historical Stage1 audit, add current SHA supersession.

**Stage 2 — Semantic classes**
- exact 30 stable IDs in five approved groups;
- canonical definitions/examples/when-to-use/when-not-to-use/distinguishFrom;
- 435 unordered pair matrix and its status distribution;
- symmetric classification/diagnostics and undecided ≠ allowed;
- inline applicability per accepted ADR-004;
- no parser/markup/visual code mixed into semantic registry;
- st-fo and single-character st-lt fixtures;
- Stage2 worklog/ADR consistency.
The 352 UNDECIDED matrix pairs are intentional conservative policy; do not “complete” them by inventing semantics.

**Stage 3 — Palette/Background contracts and effects**
- Palette Schema v2 and Background Schema v1 remain distinct;
- descriptor/effect registry, provider and API version validation;
- safe unknown provider fallback;
- resource and effect budgets;
- token resolution, schema errors, extension compatibility;
- ADR-007/008/009 and current ADR status;
- no unsafe code or dynamic CSS;
- Stage3 source specification and every child section.

**Stage 4 — Rendering**
- separate Palette and Background engines;
- immutable RenderPlan and diagnostics;
- semantic class selectors/30 roles;
- structural elements H1–H6, body typography, inline/block code, syntax categories, Mermaid, lists, table text only, links, formulas, footnotes, embeds/media;
- Callout contract/12 family mapping;
- contrast, surfaces, reduced motion, fixed theme-independent palettes;
- Reading View Markdown post processor and Live Preview CM6 adapter are distinct;
- CSS scoping and ownership cleanup on palette/background switch, unapply, leaf close and plugin unload;
- deterministic preview and effects;
- accurate source-level vs host-level evidence.

**Stage 5 — UX/UI specification**
- sub-stages 5.1–5.8: product inventory; IA; user scenarios; visual system; wireframes; components/commands; interaction/data contracts; completeness/owner acceptance.
- screens, card states, category management, search, all sorting/filter options, favorites and recents semantics;
- all global/object/selection/category/editor/Stage7 commands;
- user-safe delete and move workflows;
- preview and editors;
- loading/empty/error/conflict/cancel/progress/partial-success/outcome-unknown;
- button action mapping, Russian labels and accessibility;
- Stage5 §29.1 priority table: Core-01…Core-14, all P0/P1/P2 items. Do not mark a P0 as N/A merely by narrowing the meaning of “Gallery”.

**Stage 6 — UI implementation**
- 6.1.1–6.1.7 UI technology, tokens, component primitives/contracts, responsive layout, scoped CSS, accessibility.
- 6.2 destinations, typed navigation, entry points, ephemeral vs persistent, view lifecycle, Back/Close/dirty draft, responsive navigation.
- 6.3 separate catalogs, card models, category scope, search ranking/tie-break, filters/sorting, page size 50, deterministic cursor pagination, lazy rendering, explicit states, bounded query/thumbnail jobs and cache invalidation.
- 6.4 121 actions, 13 profiles, visual metadata, Dispatcher/use cases, capability map, operation correctness, G-01 independent Apply/Unapply, G-11 preview.
- 6.5 Palette and Background editors separate, validation pipeline, draft revisions/conflicts, isolated preview, G-10 durable save boundary, unsaved changes/recovery.
- 6.6 snapshot-based typed selection, select all/invert, scope changes, bulk toolbar, type safety, per-item results, stage boundary.
- 6.7 contract/unit/integration/lifecycle/accessibility/performance checks, cross-cutting invariant suite, traceability and evidence ledger. Replace manual host QA only with the explicit owner-waiver; keep all automated checks.

**Stage 7 — Persistence/exchange**
- 7.1 schema compatibility/migrations and unknown-field preservation.
- 7.2 single repository/storage boundary, serialized writes, revisions/CAS, typed outcomes, authoritative reload, rollback and readback.
- 7.3 Palette/Background/Category CRUD, categories, cover references, trash/recovery, safe permanent delete, move/merge and transaction semantics.
- 7.4 favorites, preferences, recents with actual event types, durable Activity events, user history, version snapshots/undo/redo only when actual payloads are preserved.
- 7.5 ZIP format/manifest, validators, dry-run, duplicate/conflict resolution, path safety, per-object atomic import, progress/cancel/idempotency and verified export.
- 7.6 library-only backup, validated staging, atomic restore, recovery point, rollback at every boundary.
- 7.7 sequential/idempotent migrations, unknown newer schema protection, crash/fault-injection and round-trip matrix.
- exact security/resource limits and ZIP external interoperability/fuzz fixtures.
- Stage7 evidence, no user live data touched.

Do not claim “line-by-line” until every source paragraph/table row has a status. Publish matrix on GitHub (separate file if too large). The chat response remains links only.

### F10. Historical docs, ADRs and reports are stale or internally contradictory

At minimum:
- ADR-013 must remove the incorrect rationale that the owner’s Callout spec was unavailable as normative source; add exact source file/hash and complete mapping.
- ADR-011 remains only syntax token-highlighting defer. It must not be cited as a Callout geometry defer.
- ADR-014 must be amended after selecting a canonical schema artifact; the claim “JSON Schema document absent/validator behavior only” is not acceptable as the final canonical contract.
- ADR-018 must be amended where G05/G06 or other findings are excluded despite Stage5/priority-matrix requirements.
- Evidence ledger currently labels full Callout geometry/icon as deferred via ADR-011; correct it. Do not call P0-A DONE until source §§3–8 are covered.
- docs/phase-2/WORKLOG.md says ADR-002 PROPOSED and scopes undecided; re-check current ADR-002/ADR-004/code and append a supersession.
- docs/phase-4/acceptance-report.md and contract-traceability.md still say palette Callout tokens undefined, Reading View/Live Preview partial/old; reconcile with current exact code/ADR.
- Stage1–7 audit files from 2026-12-06 are historical; append exact HEAD 4bba290 status rather than rewriting the historical snapshot.
- README, AGENTS, worklogs, ADR index, Stage6/7 evidence ledger and PR description must all agree on current code and true residuals.
- Keep Android/Desktop host QA NOT VERIFIED — OWNER WAIVED / NON-BLOCKING, not PASS.

### F11. Syntax-token highlighting deferral must be checked against the primary product spec

ADR-011 defers token-level syntax highlighting. The primary source spec §9.4 describes syntax-token categories and Reading View/Live Preview differences. Determine whether these are Stage 1–7 acceptance requirements or a legitimate future-scoped capability under the accepted stage plan. Do not automatically call the deferral correct because an ADR exists. If it is required now, implement the Reading View renderer-specific token mappings and Live Preview CM6 extension separately, using official Obsidian guidance. If genuinely future-scoped, amend ADR-011 with exact source clauses, explicit impact, security/adapter rationale and why it is not a Stage 1–7 gate. Do not start Stage 8.

## 5. Architecture choices

Keep:
- TypeScript modular monolith;
- pure core + typed normalized models + immutable RenderPlan;
- platform adapters at Obsidian boundary;
- separate Reading View and Live Preview integration;
- repository/session/storage boundary;
- existing ZIP engine behind narrow port;
- no React/Vue or second Markdown parser.

Adopt/formalize:
- canonical JSON Schema Draft 2020-12 for Palette and Callout;
- Ajv2020 only as build/test-time generator, standalone emitted code only;
- validated canonical ColorValue RGBA model and palette-local token resolver;
- typed property-specific CSS emitter with strict allowlists;
- complete typed Callout family roles/geometry and safe defaults;
- complete Stage5 P0 sorting/filtering with only model-backed data;
- one Action Registry and typed use case per command, with accurate capability state;
- actual icon rendering through verified Obsidian Lucide/host API;
- shared UI components only where real reuse exists;
- transactional persistent mutation wrapper remains the authority. Existing register-action wrapper awaits flushPending and rolls back snapshots on persistence failure; preserve and test it rather than duplicating persistence logic in each click handler.

Do not infer that a visible button is implemented from a source label or handler registration.

## 6. Required automated acceptance matrix

At minimum:
- every Stage1–7 atomic requirement has a unique ID and status;
- all 121 Action IDs, 13 feedback profiles, each action's visual record and actual UI/use-case outcome;
- every visible button/icon navigates to a working enabled action or is accurately disabled/hidden;
- all 9 Stage5 sorts and all practical model-backed filter variants with persistence round-trip;
- search ranking, stale request rejection, cursor pagination (pageSize=50, deterministic no gaps/duplicates), bounded DOM/query/thumbnail jobs;
- category CRUD/pinning/hide/reorder/cover/move/merge/trash with all delete dispositions and reload;
- object metadata edit or truthful disabled state; real refresh or disabled; search history clear or disabled;
- action icon appears in DOM with accessible name and stable fallback;
- Callout 12 types + aliases + failure mapping + mixed case + unknown custom types untouched;
- all Callout §3–§8 fields and per-side geometry, independent header/body, links/icons/borders/focus contrast, nested/collapsed/native fold, RTL, reduced motion, max width and narrow view;
- Callout preview covers all 12 and every role/state;
- palette JSON Schema and Callout schema valid under Draft 2020-12; schema-to-validator conformance; generated validator deterministic and current;
- CSS injection probes in every CSS-bound property;
- contrast exact boundaries, alpha, all actual surfaces, interpolated gradients, unknown never passes;
- Palette/Background independent, all 30 roles in separate adapters; st-fo and single-letter st-lt fixtures;
- fixed palette theme invariance; no global selectors; no table fills;
- editor separate models, draft conflict, preview nonmutation, Save/Discard/Stay;
- selection snapshot, bulk all/invert, mixed-type isolation and per-item outcome;
- Stage7 migration/CRUD/activity/undo/versions/import/export/backup/restore/fault-injection/readback as required;
- ZIP standard-tool fixtures, UTF-8 names, folders, empty files, data descriptor, CRC/size mismatch, unsupported/encrypted, duplicate/case collision, ZIP64 explicit unsupported, traversal, special files, truncation, overlap, high ratio, nested limits, fuzz/round-trip;
- runtime graph no Node/Electron, resource/lifecycle cleanup, no full scans;
- package exact SHA, build reproducibility, manifest/version, inventory, SHA256 and ZIP entry integrity.

Reading View and Live Preview tests remain distinct. Mock tests do not become host tests.

## 7. Autonomous execution — mandatory recursive loop

Do not stop after the audit, first fix, one green CI, or a report. Execute all useful already-authorized work without waiting for another owner message.

For each logical unit:
1. Update exact requirements/evidence matrix.
2. Implement the whole related slice, not only a UI label or a stub.
3. Inspect full diff.
4. Run focused behavioral tests.
5. Run npm run check:full.
6. Fix any failures and repeat.
7. Commit and push only to feature/android-gallery-ux.
8. Verify remote HEAD and exact commit.
9. Inspect CI and Package workflow on that exact SHA; retrieve raw test count and all steps/skips.
10. Publish an immutable report and matrix on MyFajr/TZ main.
11. Read each published file back from GitHub and verify saved contents.
12. Append a dated addendum to the handoff; do not rewrite older history.
13. Immediately re-scan READY tasks and continue recursively.

If an item is genuinely unsupported by the current product contract, mark it unavailable/disabled rather than adding a fake command. If the requirement is optional per source, explain the source clause and objective reason. If a capability is not possible without owner-only hardware QA, keep it NOT VERIFIED and continue independent work. Android/Desktop manual testing is not a blocker.

## 8. PR #28 — mandatory completion

PR #28 already exists; do not create a duplicate.
- Keep base delivery/android-installable and head feature/android-gallery-ux.
- Update PR body with exact final SHA, CI run, Package run, test count, actual scope, open issues and owner-waived host status.
- The current PR body overstates completion: it marks P0-A full Callout DONE while deferring full geometry via ADR-011, which is not the Callout ADR; it also treats G05/G06 as outside the Gallery contract although Stage5 §9/§10/§29.1 requires them.
- The owner explicitly asked that the PR be made rather than left waiting as Draft. PR #28 already exists; update its body with the exact current evidence and the known open findings, then mark the existing PR Ready for Review through the GitHub PR API. Do not create a duplicate.
- Ready for Review is only a request for technical review; it is not acceptance of the unresolved findings. Do not merge, release or tag. Merge is prohibited until the P0 gaps and evidence are closed.

## 9. GitHub reporting contract

Publish to MyFajr/TZ main; details stay on GitHub, not in chat:
- immutable report after each coherent cycle;
- a complete line-by-line Stage1–7 traceability matrix with source paragraph IDs;
- exact branch/HEAD, changed paths, ADR decisions, tests/logs, raw count, CI/package, verified ZIP/checksum facts, PR URL/state, residuals;
- cycle report must distinguish verified code, behavior tests, host NOT VERIFIED, and future-scoped features;
- append-only updates to handoff;
- read-back validation of every created/updated file.

Chat response format from Grok: GitHub links only — task/report/matrix/handoff/PR/commit/CI/Package. No long pasted report or task text.

## 10. Stop condition

Stop only when:
- primary owner specs and Stage5–7 every atomic paragraph/bullet/table row have a documented disposition;
- all P0 Core requirements implemented and tested;
- every Stage6 action has a truthful enabled/disabled/hidden state and behavioral coverage;
- all Stage7 persistence/exchange flows meet durable/rollback/readback contracts;
- full Callout v1.2 §§3–8 accepted behavior and test matrix closed;
- all P1 items are completed or justified as explicitly optional/future by a correct ADR tied to primary source clauses;
- ADRs, worklogs, README, AGENTS, evidence ledger, PR body and handoff agree;
- npm run check:full and Package pass on exact final SHA;
- PR #28 is OPEN / READY FOR REVIEW (not Draft) and not merged;
- only remaining facts are genuine host/runtime NOT VERIFIED items owner has waived, or explicit future features with valid rationale.

Do not wait for new user instructions between READY units. Do not pretend to work in the background after a run ends; preserve exact checkpoint and continue on the next active run.

## 11. External references reviewed

- Obsidian Callouts and custom CSS: https://help.obsidian.md/Editing+and+formatting/Callouts
- Obsidian 1.13.0 --callout-color change: https://obsidian.md/changelog/2026-05-28-desktop-v1.13.0/
- Official Obsidian Markdown post processors: https://docs.obsidian.md/Plugins/Editor/Markdown%20post%20processing
- Official Obsidian CM6 editor extensions: https://docs.obsidian.md/Plugins/Editor/Editor%20extensions
- Official lifecycle/resource ownership: https://docs.obsidian.md/plugins/guides/lifecycle-management
- JSON Schema Draft 2020-12: https://json-schema.org/draft/2020-12
- Ajv JSON Schema Draft support: https://ajv.js.org/json-schema
- Ajv standalone generation: https://ajv.js.org/standalone.html
- WCAG 2.2 Contrast Minimum: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- WCAG 2.2 Non-text Contrast: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html

