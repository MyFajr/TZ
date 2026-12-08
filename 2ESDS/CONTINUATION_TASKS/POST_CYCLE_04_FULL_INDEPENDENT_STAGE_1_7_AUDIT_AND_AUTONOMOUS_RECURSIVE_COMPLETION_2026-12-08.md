# 2ESDS — полный независимый аудит Stage 1–7 и автономное рекурсивное закрытие требований (Cycle 04)

**Дата задания:** 2026-12-08  
**Тип:** owner-authorized continuation / source-first audit / implementation / test / GitHub reporting  
**Product repository:** https://github.com/MyFajr/2esds  
**Task/report repository:** https://github.com/MyFajr/TZ  
**Стартовая ветка кода:** `feature/android-gallery-ux`  
**Стартовый проверенный HEAD:** `4bba290d89071a6fc574afa738be357c0ef9d259`  
**Package baseline:** `0.1.3`  
**PR:** https://github.com/MyFajr/2esds/pull/28  
**Предыдущая независимая проверка:** [audit intake](../EXECUTION_REPORTS/INDEPENDENT_AUDIT_INTAKE_BEFORE_CYCLE_04_2026-12-08.md)  
**Предыдущее задание:** [Cycle 03 full Stage 1–7 spec conformance](./POST_CYCLE_03_FULL_STAGE_1_7_SPEC_CONFORMANCE_AND_PR_COMPLETION_2026-12-08.md)  
**Предыдущий отчёт:** [Cycle 03 independent line-by-line re-audit](../EXECUTION_REPORTS/POST_CYCLE_03_INDEPENDENT_LINE_BY_LINE_REAUDIT_2026-12-08.md)  
**Handoff:** [Gallery UX audit handoff](../HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md)

---

## 0. Прямая авторизация и цель

Владелец передал исполнителю ответственность за независимую проверку всего продукта, сравнение реализации с первичными требованиями Stage 1–7, поиск пропущенных пунктов, подэтапов, третьего уровня требований, кнопок, команд, действий, состояний UI, моделей данных, проверок и границ архитектуры.

**Нужно не только составить список. Нужно выполнить всю доступную работу:** аудит → исправления → тесты → полная проверка → commit/push → проверка GitHub CI/Package → обновление матрицы и документов → новый аудит → следующий цикл.

Не ждать нового сообщения владельца после каждого результата, отчёта, CI-run или коммита. Как только текущая единица работы завершена, сразу самостоятельно выбрать следующую логически связанную и незаблокированную единицу и продолжать. Это обязательный рекурсивный режим до исчерпания READY-очереди.

Не начинать проект заново. Не заменять существующую архитектуру без доказанной причины. Сохранить уже работающую реализацию и устранять только подтверждённые пробелы, ошибки, несовместимости, ложные статусы и неоправданно жёсткие решения.

## 1. Сначала перепроверить актуальную точку GitHub

Значения ниже — подтверждённый baseline на момент подготовки задания. Перед любыми изменениями запросить GitHub заново и зафиксировать актуальное состояние.

### 1.1. Кодовая база и ветки

Подтверждённый baseline:
- `feature/android-gallery-ux` @ `4bba290d89071a6fc574afa738be357c0ef9d259`;
- `delivery/android-installable` @ `ea672539fa6c3fe5b19bf9bac6d89c7493fc35ca`;
- feature branch ahead of delivery: 50 commits, behind: 0;
- repository default branch: `foundation/phase-1-project-foundation`;
- default branch отставал от feature branch на 55 commits и от delivery на 5 commits.

**Критически важно:** не считать default branch самой новой версией только потому, что она указана в GitHub как default. Не переключать работу на старую линию и не терять накопленные интеграции. Не делать merge/rebase на default или delivery «для синхронизации» без полного анализа ancestry и diff.

Целевая рабочая линия — текущая feature branch, если повторная проверка не докажет, что владелец или последующий подтверждённый PR изменил её. Все исправления этого задания выполнять на отдельной рабочей ветке, ответвлённой от актуального подтверждённого HEAD feature branch, либо на самой feature branch — выбрать безопасную стратегию по текущим GitHub conventions и явно зафиксировать её в отчёте. Не писать прямо в default или delivery.

### 1.2. PR #28

Подтверждённое состояние: PR #28 существует, OPEN, NOT MERGED, base `delivery/android-installable`, head `feature/android-gallery-ux`, head SHA `4bba290...`. В последней проверке `draft=false`.

- Не создавать PR-дубликат.
- Проверить его текущие head/base SHA, тело, review state, CI checks и mergeability.
- Сохранить base/head pair, если новый GitHub evidence не требует изменения.
- Обновить описание PR только проверенными сведениями и точными residuals.
- Ready for Review не является подтверждением закрытия findings.
- **Не выполнять merge, release, tag или публикацию новой версии без отдельного разрешения владельца.**

### 1.3. CI / Package baseline

На baseline HEAD:
- CI run [48075850698](https://github.com/MyFajr/2esds/actions/runs/48075850698) SUCCESS; exact SHA совпадает.
- Quality job [147510513626](https://github.com/MyFajr/2esds/actions/runs/48075850698) прошёл Typecheck, Lint, Format, Test, Build, Validate.
- Raw Vitest log: 89 test files / 807 tests passed.
- Package run [48075860841](https://github.com/MyFajr/2esds/actions/runs/48075860841) SUCCESS; exact SHA совпадает; fresh build, quality gate, manifest/version, dist inventory, reproducibility, SHA-256, ZIP integrity прошли.
- ZIP проверялся в runner. Не утверждать, что downloadable Actions artifact существует, если GitHub API не подтверждает artifact.

На каждом новом SHA повторно получить CI и Package. Тестовый счётчик брать только из raw log конкретного exact-SHA run; не переносить число 807/587/581 из старых отчётов.

### 1.4. Открытые Dependabot PR

На момент проверки были открыты PR #29–#34, в основном относительно старой default branch. Перепроверить список и:
- провести отдельную оценку безопасности, совместимости peer dependencies, minimum Obsidian API и эффекта на текущую ветку;
- не auto-merge;
- не смешивать dependency upgrades с основными исправлениями без отдельного теста;
- не делать rebase/cherry-pick на рабочую ветку без объяснения и доказательства совместимости;
- отразить решение по каждому открытому PR: ACCEPT / DEFER / REJECT WITH REASON / OWNER DECISION.

## 2. Нормативные источники — обязательный source-first intake

До новых правок открыть и перечитать первоисточники. Не использовать названия, summaries, старые отчёты или случайные найденные snippets вместо полного содержимого.

### 2.1. Первичные файлы владельца, переданные в текущий разговор

1. `2ESDS_ТЗ_семантические_классы_и_визуальная_система.txt`  
   SHA-256: `a387f318d184c8550046adfd1a701664d71f83c9c3365ab4a371ee5bb4145513`  
   Объём: 1 189 строк. Полный документ включает:
   - §§0–2: приоритет, назначение продукта, ответственность и запреты;
   - §§3–6: 30 semantic classes, пять групп, определения, примеры, правила применения, `st-fo`, `st-lt` включая одиночные символы;
   - §§7–14: структурные роли Obsidian, H1–H6, inline/fenced code, syntax, Mermaid, body typography, Callouts, table text roles, lists/quotes, links, formulas, images, embeds, footnotes;
   - §§15–18: Palette/Background design contract, visual tokens, CSS isolation, fixed appearance, contrast, Android, effects;
   - §§19–20: исключения и жёсткие запреты;
   - §§21–24: этапность, проверки, fixtures, критерии приёмки;
   - §§25–26: режим AI executor, доказательства, отчётность и stop rules.

2. `2ESDSCallout_специф_согласов_v1.2(1).md`  
   SHA-256: `185793623615c3b009f6ac0bc31b1eda830515ff8fd7fecfb3c05239654ca8fc`  
   Объём: 400 строк. Полностью сверить §§1–15. В частности:
   - 12 семейств и полный список штатных aliases;
   - `failure / fail / missing → danger`;
   - независимые цвета акцента, поверхности, content/title text, icon, border, links;
   - border perimeter, left/right/top/bottom, комбинированные стороны, RTL, independent per-side;
   - radii, transparent/solid/alpha/gradient surfaces, header/content separation, separator;
   - shadow/glow/effects and reduced motion;
   - title alignment, typography, own padding;
   - body typography/line-height, links;
   - icon visibility/size/color/opacity and approved Lucide allowlist;
   - global/family defaults, compact/standard/spacious, margins, width/max-width/alignment;
   - folded/expanded, title-only, nested, hover/focus-visible, responsive behavior;
   - unknown/custom types stay outside ESDS forced styles;
   - exact acceptance matrix §§13/15 and the boundary that this Stage3 source does not itself authorize moving implementation into the wrong stage.

Хэши должны быть сверены с реальными байтами/доступными копиями. Не вносить в GitHub содержимое токена/секрета; приватный токен, ранее отправленный в чат, считать скомпрометированным и не использовать.

### 2.2. Stage5 canonical source

- `2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md` — основной UX/UI/data specification, §§0–29.2; все подзаголовки и таблицы.
- `2ESDS/STAGE_5/01_PRODUCT_INVENTORY.md`
- `2ESDS/STAGE_5/02_INFORMATION_ARCHITECTURE.md`
- `2ESDS/STAGE_5/03_USER_FLOWS.md`
- `2ESDS/STAGE_5/04_VISUAL_SYSTEM.md`
- `2ESDS/STAGE_5/05_WIREFRAMES.md`
- `2ESDS/STAGE_5/06_ACTION_RECORDS.md`
- `2ESDS/STAGE_5/06_COMPONENTS_COMMANDS.md`
- `2ESDS/STAGE_5/07_INTERACTION_DATA_CONTRACTS.md`
- `2ESDS/STAGE_5/08_COMPLETENESS_AUDIT.md`

Не ограничиваться только главным документом. Каждая отдельная спецификация и каждый wireframe/acceptance criterion должны быть отражены в матрице.

### 2.3. Stage6 canonical source

Полностью перечитать:
- `2ESDS/STAGE_6/SPECIFICATION/00_SCOPE_AND_GOVERNANCE.md`
- `01_ARCHITECTURE_AND_BOUNDARIES.md`
- `02_SHARED_CONTRACTS_AND_CAPABILITIES.md`
- `06_1_UI_FOUNDATION.md` — включая 6.1.1–6.1.7;
- `06_2_NAVIGATION.md`;
- `06_3_CATALOGS.md`;
- `06_4_ACTIONS_PREVIEW_FEEDBACK.md`;
- `06_5_EDITORS.md`;
- `06_6_SELECTION_BULK.md`;
- `06_7_INTEGRATION_QA_ACCEPTANCE.md`;
- `09_AI_EXECUTION_PROTOCOL.md`;
- `10_RESEARCH_AND_DECISIONS.md`;
- весь текущий `STAGE_6/WAVE_0…WAVE_18` ledger/decision/evidence материал, если он вводит требование или зафиксированное решение;
- ранее опубликованные Grok reports и acceptance checklists — как исторические сведения, не как нормативная замена спецификации.

### 2.4. Stage7 canonical source

Полностью перечитать:
- `2ESDS/STAGE_7/01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION.md`;
- все последующие Stage7 continuation tasks 02…24 и их результаты, чтобы понять последовательность изменений;
- Stage7 detailed audit, evidence ledger, persistence/security/ZIP reports.
Сверить каждую подчасть 7.1–7.7 с exact current code и test, не с названием документа.

### 2.5. Stage1–4 sources

Полностью перечитать:
- оба файла владельца из §2.1;
- Stage1 foundation specification/audits, `AGENTS.md`, `README.md`, package/CI workflows, architecture tree;
- Stage2 semantic catalog, groups, 30 ID definitions, 435 pair rules and tests;
- Stage3 palette/background schemas, effects contracts, budgets, compatibility and Callout v1.2 source;
- Stage4 rendering specification `2ESDS/2ESDS_STAGE_4_RENDERING_ENGINE_IMPLEMENTATION_SPEC.md`, architecture/ADR and current code;
- Reading View / Live Preview adapter decisions and tests;
- complete ADR index and all ADRs that affect current implementation.

### 2.6. Старые аудиты и текущие handoff

Сверить и не перезаписывать историю:
- `INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_1_AUDIT_2026-12-06.md` … `STAGE_7_AUDIT_2026-12-06.md`;
- `STAGE_1_7_MASTER_AUDIT_2026-12-06.md`;
- `STAGE_1_7_REAUDIT_2026-12-06.md`;
- `STAGE_1_7_FINAL_AUDIT_FINDINGS.md`;
- `COMPREHENSIVE_PRODUCT_AUDIT_MATRIX.md`;
- текущие `STAGE_1_7_EVIDENCE_LEDGER`, handoff, prior cycle reports, current PR body.

Старые statuses — исторические. Подтверждать их повторно на новом exact HEAD.

---

## 3. Неизменные продуктовые ограничения

Эти инварианты нельзя случайно потерять в процессе «улучшения»:

1. Ровно **30 semantic IDs** и пять утверждённых групп. Не добавлять, не удалять и не переименовывать IDs.
2. Ровно **435 unordered pairs**; известное распределение 32 ALLOWED / 12 DISALLOWED / 39 CONTEXTUAL / 352 UNDECIDED должно сохраняться, пока владелец не санкционировал пересмотр. UNDECIDED никогда не считать разрешённым.
3. `st-fo` и `st-lt` сохраняют весь утверждённый диапазон; `st-lt` — одиночная буква/графема тоже.
4. Ровно **12 native Callout visual families**; не добавлять новые Obsidian Callout types, semantic IDs или декоративные 32 Callout.
5. Aliases, регистронезависимое сопоставление и `failure/fail/missing → danger` — строго по первичной спецификации; исходный Markdown не изменяется.
6. Неизвестные/сторонние/custom Callout types не попадают в forced ESDS styling.
7. Palette и Background полностью независимы: модели, схемы, валидаторы, хранилища, операции, previews, import/export и application state.
8. Одна Palette имеет фиксированный внешний вид. Никаких Light/Dark variants и зависимости от темы Obsidian/ОС.
9. Табличные ячейки, строки и колонки не получают собственный background. Допустима настройка text color по семантике колонки.
10. CSS только в ESDS-owned scope. Запрещены global reset, глобальная тема, селекторы чужого интерфейса и утечки после смены/сброса/unload.
11. Не переписывать Markdown, YAML/frontmatter, Obsidian Properties, пользовательский текст/заметки. Не добавлять `:::` и собственную разметку.
12. Не внедрять второй Markdown renderer или UI framework ради удобства. Сохранить модульный TypeScript monolith, pure core, immutable RenderPlan, платформенные adapters, typed use cases.
13. Runtime Android bundle не содержит Node/Electron/fs APIs и не выполняет arbitrary dynamic code. Никаких raw CSS/HTML/SVG/URL из palette data.
14. Все постоянные операции идут через единый repository/session/storage boundary; не использовать прямые разрозненные сохранения из renderer.
15. Существующий ZIP codec/resource limits не заменять без измеренной проблемы и отдельного обоснования.
16. Не трогать реальные пользовательские vault, заметки, data.json или Obsidian settings; migrations/restore тестировать на isolated fixtures/adapters.
17. Не начинать Stage 8. Не делать merge/release/tag без отдельного разрешения.

---

## 4. Обязательная полная матрица соответствия — без sampling

Создать новую полную матрицу на GitHub, например:
`2ESDS/INTEGRATION_AUDIT/CYCLE_04_STAGE_1_7_ATOMIC_TRACEABILITY_MATRIX.md`
Допускается machine-readable companion JSON/CSV, если он повышает проверяемость и обновляется из одного источника. Не создавать две вручную расходящиеся матрицы.

### 4.1. Единица трассировки

**Одна строка = одно атомарное требование.** Включить:
- каждый paragraph requirement;
- каждый bullet и nested bullet;
- каждую строку таблицы;
- каждый registry record;
- каждый button/command/action requirement;
- каждый sub-stage и third-level criterion;
- каждое acceptance criterion/test case;
- каждый запрет/инвариант, который требует конкретной проверки.

Нельзя написать “Stage 4 — PASS” на основании нескольких файлов. Нельзя называть аудит line-by-line, пока все источники и атомарные элементы не внесены в матрицу.

### 4.2. Обязательные поля каждой строки

- Stable Requirement ID;
- Stage / sub-stage / third-level ID;
- source repository + path + exact section/heading/paragraph/table row;
- concise normalized requirement (не изменяя смысл источника);
- priority/severity;
- implementation file(s), exact symbol(s)/handler(s);
- UI entrypoint/command/menu/ribbon/button, если применимо;
- schema/data model/repository path;
- test file + exact test case name;
- exact commit SHA;
- exact CI run/job/log URL;
- Package workflow evidence if relevant;
- current status;
- residual/defect;
- linked finding/ADR/task;
- next action/owner/blocker.

Статусы только:
`VERIFIED`, `PARTIAL`, `MISSING`, `FAIL`, `NOT VERIFIED`, `NOT MEASURED`, `OWNER-WAIVED`, `DEFERRED-BY-ACCEPTED-ADR`, `NOT APPLICABLE`.
Для последнего и deferred — обязательное объяснение со ссылкой на первичный пункт/ADR. `REGISTERED`, `FILE EXISTS`, `TEST STRING EXISTS`, `HANDLER EXISTS` не являются статусом PASS.

### 4.3. Покрытие по этапам

**Stage 1 — Foundation**
- repo/tree/toolchain/package scripts, Node/TypeScript constraints;
- modular boundaries and dependency directions;
- pure core/import graph, composition root and platform ports;
- Obsidian adapters, minimum supported host version and public API usage;
- lifecycle ownership, event/listener/DOM cleanup and repeated unload;
- error model, diagnostics, typed results;
- security, CSP/dynamic code, package dependencies and runtime bundle;
- CI quality/package workflow behavior, no swallowed failure and exact HEAD verification;
- documentation, AGENTS, contributor/build instructions;
- any explicit performance/runtime claims and whether they are measured or unverified.

**Stage 2 — Semantic Classes**
- all 30 IDs, five groups, names/definitions/use/not-use/examples/distinguishFrom;
- st-fo/st-lt edge-cases incl single chars/graphemes/foreign fragments;
- exact 435 pair matrix and full distribution;
- symmetry, diagnostics, allowed/disallowed/contextual/undecided;
- no silent semantic expansion; no parser/render behavior inside semantic registry;
- fixtures, registry validation and backwards compatibility.

**Stage 3 — Palette/Background/effects/data contracts**
- Palette v2 vs Background v1 separate schemas and validators;
- canonical type/color representation and CSS safe emitter;
- descriptor/effect/provider registries, version compatibility and unknown provider behavior;
- effect budget / cost / maximum layers / resource caps;
- token grammar, local token references, cycle/depth/type/unresolved detection;
- validation errors and forward compatibility, unknown required/optional fields;
- safe migration and complete field round trip;
- Callout v1.2 as Stage3 visual contract source while implementation stays within approved later stages;
- all ADR-007/008/009 and current ADR status.

**Stage 4 — Rendering**
- separate Palette/Background engines;
- RenderPlan immutability and deterministic diagnostics;
- all 30 semantic roles and selectors;
- H1–H6; body typography; inline/fenced/indented code; syntax categories; Mermaid; lists/tasks/quotes; links; formulas/math; footnotes; images/media/embeds;
- table text roles and explicit absence of cell/row/column backgrounds;
- full Callout 12-family model/aliases/roles/surfaces/geometry/contrast/fold/nesting;
- Reading View post processor and Live Preview CM6 extension as distinct host integrations;
- mobile responsive rendering and no horizontal overflow;
- theme invariance; reduced motion;
- CSS scope and cleanup on unapply/switch/reopen/leaf close/plugin unload;
- previews vs real render fidelity and host-only gaps.

**Stage 5 — UX/UI canonical specification**
- every §5.1–5.8 and each subheading, wireframe, user flow and acceptance row;
- Palette/Background home, category screen, detail view, preview, editor, import/export, trash/history/backup/restore;
- empty/loading/error/disabled/partial/cancelled/outcome-unknown/conflict states;
- exact action catalog §25.1.3, all 121 records; 13 feedback profiles;
- all button labels, descriptions, icons, scopes, target types, placements, priority, capabilities, shortcuts and feedback;
- §9 all sortings; §10 all filters; §11 favorites/recents; §12 all command groups;
- selection, bulk, preview, previous/next, apply/edit/delete/restore, editor save/copy/reset/undo/redo;
- §29.1 Core-01…Core-14 P0/P1/P2 and §29.2 feedback/dialog matrix. Do not silently downgrade P0 to optional by redefining the feature name.

**Stage 6 — UI implementation**
- 6.1.1–6.1.7: UI tech choices, tokens, components/contracts, responsive layout, root CSS scope, accessibility and lifecycle;
- 6.2: typed navigation destinations, screen/back stack, ribbon/command entrypoints, back/close, dirty draft and focus restore;
- 6.3: separate catalogs, card models, category scope, exact search ranking, filters/sorts, page size 50, cursor determinism, lazy rendering, cancellation, stale request rejection, cache invalidation and bounded DOM;
- 6.4: 121 actions / 13 feedback profiles; Action Registry, visual metadata, actual icon rendering, dispatcher/use cases, capability map, operation feedback, G-01 independent Apply/Unapply and G-11 preview;
- 6.5: separate Palette and Background editors, validation, draft revisions, conflict handling, isolated preview, durable Save/Discard/Stay and lost-draft behavior;
- 6.6: immutable query snapshot selection, typed object refs, select all/invert, scope changes, bulk toolbar, partial success, cancellation, outcome unknown, isolation;
- 6.7: contract/unit/integration/lifecycle/a11y/performance checks, cross-cutting invariant suite, acceptance matrix and exact evidence.

**Stage 7 — persistence/exchange**
- 7.1 schema compatibility, versioning, migration, unknown optional preservation;
- 7.2 repository/session/storage abstraction, serialized writes, revisions/CAS, typed outcomes, authoritative reread, flush, rollback, readback and transaction boundary;
- 7.3 Palette/Background/Category CRUD, category cover/order/pinning/hide, move/merge/trash/restore/permanent delete;
- 7.4 favorites, preferences, recents and actual lastUsed events, durable Activity events, search history policy, object versions and operation undo/redo only if payload/checkpoint really exists;
- 7.5 manifest, JSON/ZIP import/export, dry-run, hash/CRC/schema checks, duplicates/conflicts, per-object atomic import, progress/cancel/retry/idempotency and archive validation;
- 7.6 library-only backup, validated staging, atomic restore/generation switch, recovery point, corruption handling and rollback;
- 7.7 forward migration, idempotency, unknown newer schema protection, crash/fault injection, compatibility and complete round-trip matrix;
- ZIP path safety, decompression limits, duplicate/case collision, unsupported/encrypted/ZIP64 policy, data descriptor, CRC/hash, truncation/overlap/ratio limits, external interoperability and fuzz fixtures.

---

## 5. Confirmed findings that must be re-opened on the current HEAD

These findings were directly checked on `4bba290...`. If another commit is now HEAD, re-run the checks before acting. Do not simply copy old statuses.

### F01 — Callout v1.2 contract and geometry incomplete

Current files:
- `src/core/visualization/callout-contract.ts`
- `callout-contrast.ts`
- `callout-render.ts`
- `callout-styles.ts`
- `callout-icons.ts`
- `callout-preview.ts`
- related tests and ADR-010…ADR-016.

Current contract already has independent family styles, surfaces, header/content surfaces, icon, shared border/radius/shadow/glow, typography and some spacing. Preserve working parts.

But current shape does not express all accepted owner properties. Compare every sentence of Callout v1.2 §§3–8 and acceptance rows, including:
- perimeter / none;
- independent top, bottom, logical start/end and combined sides;
- per-side width/style/color/opacity where required;
- title alignment start/center/end;
- separate header/title padding;
- separate content/body padding;
- body line-height;
- external vertical margins and title/content gap;
- compact/standard/spacious presets;
- width available by default, optional max-width and safe alignment;
- header/content independent surfaces, solid fallback;
- nested depth visual distinction and native fold states;
- interactive focus/hover;
- RTL logical properties;
- reduced motion;
- narrow viewport and enlarged text;
- preserve native icon by default; optional approved Lucide id, show/hide/color/size/opacity;
- all 12 families individually configurable, aliases share the same family tokens.

Do not invent JSON field names. The uploaded Callout source explicitly calls its §12 groups conceptual names, not approved keys. Define the actual exact keys in the ADR/schema only after mapping each source requirement to a typed field and documenting defaults/compatibility. Avoid creating a redundant field for something that a safe existing token already expresses.

Current `callout-contract.ts` header still says source file was not found in TZ and relies on a task bullet list. That rationale is no longer sufficient: add source name, exact SHA, complete field traceability and supersession. ADR-011 is exclusively syntax-token highlighting; it cannot justify deferring Callout geometry.

### F02 — Callout contrast validation is incomplete

Current `callout-contrast.ts` primarily evaluates title/body against composited surface bounds. Re-audit and extend as needed to cover:
- title against actual header surface;
- body against actual content surface;
- links as text;
- icons, borders, separators and focus/interactive indicators against adjacent surfaces;
- normal text 4.5:1; large text 3:1;
- meaningful UI/non-text components 3:1;
- alpha compositing against the actual expected underlying surface(s), not arbitrary assumed white/black when those bounds are unknown;
- transparent or unresolved surface = UNKNOWN/diagnostic, never PASS;
- gradient minimum across the continuous/interpolated region, with a conservative and documented algorithm and boundary/error tests;
- exact threshold tests without rounding a failing 2.999:1 up to 3:1;
- diagnostics path for palette preview, import/validation and apply where appropriate.
Do not auto-recolor a palette in a way that destroys its identity; provide accurate diagnostics and safe fallback.

### F03 — Stage5 Core-03 sort/filter incomplete

Current visible renderer exposes only a subset. Implement all nine source sort choices with a stable explicit mapping:
- category/default order;
- name ascending / descending;
- modified/updated recent / old;
- created recent / old;
- used recent / old.

Check exact labels and canonical terms in Stage5 §9. Do not substitute `lastOpenedAt` for `lastUsedAt`; only real apply/use timestamps count as used. Unknown timestamp stays unknown. Deterministic tie-breaks are mandatory.

Implement required basic filters from Stage5 §10:
- category;
- favorite/unfavorite;
- global-only object kind where combined results are shown;
- modification date ranges today / 7d / 30d / custom when practical under source policy;
- source/provenance only if reliably persisted;
- validity/state only if a real, defined user need and correct schema-backed state exist.

Combine filters according to source contract; provide active filter chips, Apply/Reset; Reset must not clear search query. Persist preference state and prove reload round trip. Item sort must not change category order. Do not add a filter whose data is fabricated; unavailable optional filters must be hidden/disabled with a precise reason. Do not demote Core-03 P0.

### F04 — Command stubs / false success

Current `register-actions.ts` has:
- `action.library.refresh` → in-memory success only;
- `action.search.history.clear` → warning that history not stored;
- `action.object.update-metadata` → no-op warning, description/tags input missing;
- `action.category.update-metadata` → warning, category fields absent.

For each, read Stage5 Action Record and data model:
- object metadata update: implement typed description/tags input, validation, UI editor and persistence if source requires it;
- category metadata update: add only fields required by canonical spec; if no requirement, hide/disable/remove as active capability, do not invent schema;
- search history clear: either implement actual persisted history and clear semantics or make command unavailable and remove all enabled UI entry points;
- library refresh: re-read/reconcile authoritative persistence data, protect generation/revision conflicts, sync catalogs and verify readback; or make unavailable rather than showing “refreshed”.
Also scan every other handler for placeholder, warning-only, no-op, fake progress, false success, stale capability exposure and missing feedback. A handler registration or an Action ID is not a functioning feature.

### F05 — Action icon metadata is not rendered

On baseline `ButtonProps.iconKey` exists but `createButton()` only renders text and aria-label. Build a single reusable safe icon renderer using the supported Obsidian host API (e.g. documented `setIcon` flow after version verification):
- verify every iconKey used by all 121 visual records against the minimum supported Obsidian version;
- render icons in each intended Button/IconButton/menu/navigation/toolbar component;
- graceful fallback for unsupported IDs;
- preserve text/accessibility label; icon must never be the sole accessible name;
- ensure icon size/color/focus state obey common visual tokens;
- do not use emoji as a substitute;
- actual DOM-level tests for success/fallback/accessible name;
- record unsupported proposals as disabled/mapped fallback, not falsely validated.

### F06 — Canonical JSON Schema and flexible versioning

There is no canonical Palette and approved Callout v1.2 JSON Schema file in the exact baseline repository tree. ADR-014 currently describes a handwritten subset.

Preferred architecture to implement or formally validate:
1. Canonical, versioned JSON Schema Draft 2020-12 documents for Palette v2, Background v1 (if not already canonical machine-readable schema), Callout v1.2, package manifests, and library storage structures as appropriate. Do not merge independent Palette and Background payload schemas.
2. Schemas are source-of-truth contracts used by import/export/editor fixtures, generated validators, documentation and tests.
3. Use Ajv2020 in build/test tooling only. Generate standalone validators deterministically during build.
4. Ajv docs note that standalone generated functions can still have an Ajv runtime dependency unless fully bundled; verify actual runtime dependency graph and bundle output. If necessary bundle the emitted validator into a pure self-contained module. No runtime Ajv initialization/compilation, `eval`, `new Function`, network schema fetch or dynamic import.
5. Keep business logic (canonical colors, token resolution/cycle detection, cross-field validation, effect cost, extension/provider policy) in pure typed TypeScript.
6. Generated validators have deterministic output and CI checks for stale generated code.
7. Validate schema documents against Draft 2020-12 meta-schema; conformance test runtime validators against a common valid/invalid corpus.
8. Unknown major schema version rejects; backward/forward compatible minor behavior is explicit. Unknown optional fields are preserved or warned/ignored only by a documented policy; never emit unvalidated unknown values to CSS.
9. Compare bundle size, build time, startup, maintainability and runtime compatibility. If retaining a small typed validator rather than generated code is justified, still keep canonical JSON Schema and cross-conformance tests. Amend ADR-014 with measured reasoning.

Do not confuse JSON Schema structural validation with business/domain rules or with security sanitization.

### F07 — Action registry: all 121 IDs and 13 profiles

Create an exhaustive per-action trace table for every ID from Stage5 §25.1.3 and Stage6 6.4:
- canonical ID and alias;
- label/description/accessible name;
- icon key and verified icon output;
- scope, typed target and context;
- all UI placements and real activation path;
- primary/secondary/overflow priority;
- destructive, platform and stage flags;
- capability predicate and honest enabled/disabled/hidden reason;
- typed input schema and validation;
- dispatcher handler and actual use case;
- persistent or ephemeral operation; repository/persistence outcome;
- expected 13-profile feedback and localization message;
- confirmation, cancel, retry, undo, partial/outcome-unknown semantics;
- behavioral test and exact evidence.

Retain exactly 121 canonical IDs and 13 feedback profiles unless the owner spec explicitly changes. Resolve aliases to canonical IDs once. Do not add a UI button/hotkey without registry record. Do not claim implemented because a record/handler/test-string exists. A visible enabled action must execute the promised behavior. A disabled action must explain why. Hidden is preferable to a fake enabled action if contract allows.

Re-audit Activity Log, trash, restore, category actions, object version restore, operation undo/redo, migration, backup, import/export, selection/bulk, and all AUD-006…AUD-009 history on the current branch; do not inherit old findings blindly. Prove durable readback/reload for all persistent behavior.

### F08 — shared UI/accessibility and lifecycle

Compare `components.ts`, actual DOM renderer and interactions against Stage6 6.1.1–6.1.7:
- reusable Button, IconButton, Card, CardAction, TextInput, Select, Checkbox, FilterChip, MenuItem, NavigationItem, Dialog/confirm, inline message, loading/empty/error/disabled/progress and operation-status components;
- add abstractions only where genuinely reused; no one-off architecture for appearance;
- typed props/states/callbacks, accessible name/role/description, keyboard behavior, visible focus, focus restore/management, Escape/Enter/Space;
- touch target 48dp target policy;
- responsive narrow viewport, zoom/text scaling and overflow;
- cleanup of listeners, observers, view-owned jobs, async operations and child components on close/unload;
- loading/progress/cancel/error/partial/outcome-unknown states.
Check current official Obsidian lifecycle patterns; do not create orphaned long-lived listeners or components.

### F09 — Preview, Gallery and category workflow

Independently verify every Gallery flow against Stage5 wireframes and Stage6.2–6.3:
- full Palette and Background catalog parity;
- categories by owner type, all categories reachable, human-readable names, counts;
- create category with required name input and validation;
- rename/edit metadata only where model supports fields;
- pin, hide, show, reorder up/down (bounds), move/merge, delete/trash/restore and content fate dialogs;
- category cover is actual validated visual thumbnail/composition, not decorative text/placeholder; validate stale/deleted/wrong-type/wrong-category refs;
- card preview reflects full accepted Palette/Background model, not fabricated/simplified composition;
- detail/large live preview with full relevant fields, Previous/Next and Apply/Favorite/Edit/Delete/Close where specified;
- sort/filter, search scope, recents/favorites, grid/list, density, group, toolbar and preference persistence;
- select/long-press/check/select all/invert/bulk actions and partial results;
- category order is independent from item sort;
- query pageSize 50 with deterministic cursor, no duplicates/gaps, safe invalidation;
- lazy DOM/rendering mandatory; virtualization only after measured evidence and selection/accessibility compatibility;
- no unbounded DOM, thumbnail jobs or whole-library rescans; stale async result rejection/cancellation.
Recheck old gallery findings (e.g. category chip 12-cap, IDs instead of names, missing name input, incomplete cover, bulk gaps) against current SHA: some may already be fixed.

### F10 — Palette/Background visual completeness and data preservation

Against the primary visual-system source, verify every palette token and every visual role:
- semantic role colors for all 30 IDs;
- independent Palette and Background preview/application;
- surface/background, text, typography, structural roles, state roles, effect providers, safe fallbacks;
- full Background layer ordering/blend/opacity and deterministic preview;
- no fabricated layer/composition when source model is missing or invalid;
- strict schema prevents silent field loss;
- editor create/edit/copy and round-trip preserve all supported fields/unknown optional fields as policy requires;
- token references are palette-local, typed, cycle-checked, bounded depth;
- no untrusted CSS/HTML/URL or style attribute injection;
- no global selectors, no table fills, no theme-based variants, no stale owned CSS variables after switch/unapply/unload.
Do not rely only on a handful of test fixtures. Build a representative palette/background conformance corpus with all roles and edge cases.

### F11 — Stage4 semantic markup and adapters

The current branch includes a parser, Reading View and Live Preview adapters. Do not repeat older reports saying they are absent. Audit actual behavior:
- accepted markup syntax per ADR-002/004 and owner primary spec;
- parse errors/ambiguous nesting, escaped input, adjacent spans, multi-class combinations;
- exact apply scope, inline/block boundaries, safe handling of malformed/unknown classes;
- Reading View post-processor and CM6 Live Preview implementation are separate and use supported Obsidian APIs;
- CodeMirror decorations are viewport-bounded and lifecycle-bound;
- no source-mode text corruption, no writes into Markdown;
- all 30 class visual definitions mapped consistently to both supported render modes.
Inspect ADR-011 against primary Stage1–4 syntax highlighting requirements. Determine whether syntax-token highlighting is inside the current accepted scope or validly deferred. If deferred, document exact source clauses, technical reason, impact, version boundary and future condition. Do not let ADR-011 defer Callout geometry.

### F12 — Stage7 data-integrity verification

Verify the full path and actual failure behavior:
- write transaction boundary, serialized updates, revisions/CAS and stale conflict;
- flushPending and persistence host health;
- failed write rollback to previous snapshot and subsequent readback;
- uncertain outcome reconciles by operationId before retry;
- every mutation ID belongs in persistent-write set when required;
- no fire-and-forget success that bypasses awaited durable outcome;
- unknown optional fields preserved;
- import/export package manifests, hashes, sizes, schemaVersion and paths;
- conflict strategies skip / copy as new ID / update after compare / replace after explicit confirmation;
- per-object atomicity and idempotent retry;
- cancel stops scheduling and never leaves half-committed visible data;
- library backup contains only 2ESDS library data, not vault/notes/settings/data.json;
- full restore stages/validates then performs atomic generation switch; recovery point remains until readback/checksum verified;
- migrations are idempotent, unknown newer data is never overwritten, failed migration leaves original accessible;
- ZIP security, interoperability and budget tests use exact real library constraints.
Preserve existing ZIP engine unless a reproduced incompatibility/resource failure proves a replacement necessary. If a replacement is proposed, run a separate ADR/spike comparing current codec with maintained alternatives on Android WebView/Desktop compatibility, streaming, memory, bundle, Zip64 policy, security, and maintenance cost. Do not add Node/Electron dependencies.

### F13 — documentation/ADR/evidence drift

Inspect at minimum:
- ADR-011, 013, 014, 018 and all ADRs touched by current findings;
- Stage2 WORKLOG and ADR-002/004 status;
- Stage4 WORKLOG, acceptance-report and contract-traceability;
- stage evidence ledgers, all historical audit docs, AGENTS.md, README and PR #28 body.
Append dated supersession/addenda, never rewrite historical snapshots. Fix false or misleading statements:
- owner Callout source unavailable;
- Callout geometry deferred via ADR-011;
- Stage5 Core-03 sort/filter outside scope;
- action icon output falsely assumed from metadata;
- all P0/P1 marked closed while a source requirement lacks evidence;
- default branch called current when the feature/delivery line is newer.
One source requirement may have one documented accepted future disposition, but it cannot be silently closed by a stale report.

---

## 6. Technical direction: extensible, maintainable, modern

Use evidence-led choices, not technology fashion.

### 6.1. Keep the stable architecture

- TypeScript modular monolith.
- Pure domain/core, typed contracts, deterministic services.
- Immutable RenderPlan and platform adapters.
- Separate Obsidian Reading View and Live Preview integration.
- One LibraryRepository / LibrarySession storage boundary with typed outcomes and centralized persistence transaction.
- Separate Palette / Background models and flows.
- Existing ZIP port/codec with explicit limits.
- Shared UI primitives only where multiple screens genuinely need them.
- Stable IDs and explicit capability map.
- Versioned schemas and append-only migrations.

### 6.2. Adopt canonical versioned schemas

Use JSON Schema Draft 2020-12 as the canonical machine-readable contract where payload is JSON:
- schema documents checked into repo, versioned and referenced by package manifest;
- $id and $schema are stable and local/documented;
- exact required/optional fields, bounds, enums, additionalProperties/unknown-fields policy explicit;
- reusable definitions factored without coupling Palette and Background;
- test all sample palettes, background payloads, callout settings, imports and legacy migrations against schema;
- generated validators must match schema corpus and remain deterministic.

Ajv2020 is the preferred build/test-time schema compiler, not a mandatory runtime dependency. Validate its exact version and compatibility. Use standalone generation only after proving runtime dependency graph. Ajv docs explain generated standalone code may still need a small Ajv runtime module; fully bundle it if required to remove that dependency. Verify final plugin main.js/bundle contains no Ajv package if project chooses that constraint. No runtime compilation or dynamic Function/eval.

Do not move every business rule into JSON Schema. Keep domain checks (token cycles, cross-field conditions, effect cost, color canonicalization, extension provider semantics) in typed pure TypeScript with schema conformance tests.

### 6.3. Add compatibility and extension points only with clear boundaries

- versioned model/schema and explicit compatibility policy;
- stable typed provider/action registries;
- capability map that can represent supported / unsupported / unavailable / disabled and precise reason;
- small ports/adapters for host-dependent APIs;
- canonical event/results, operation IDs and idempotency;
- deterministic preview/render inputs;
- safe unknown optional fields and rejecting unknown mandatory features;
- avoid hard-coded UI action branches when registry-driven rendering is feasible;
- avoid generic plugin frameworks or abstraction layers without multiple real consumers.
For each major extensibility change write a short ADR: problem, alternatives, constraints, compatibility, security, migration, performance, test evidence and decision.

---

## 7. Automated acceptance matrix

At minimum the full suite must verify:

### 7.1. Semantics and structural styles
- 30 IDs, 5 groups, 435 pair statuses exact;
- st-fo foreign fragments and st-lt single characters/graphemes;
- semantic combinations symmetric and conservative;
- all structural roles from uploaded document and all accepted format fixtures;
- table text roles; zero cell/row/column fills;
- Reading vs Live Preview adapter behavior separately.

### 7.2. Callouts
- all 12 families and aliases, case-insensitive mapping;
- failure/fail/missing → danger;
- unknown and custom types untouched;
- all owner §§3–8 geometry, colors, separate surfaces, header/body, links/icons/borders/focus;
- fold/title-only/nested/multilevel/RTL/reduced-motion/narrow viewport/zoom;
- gradients, alpha compositing and worst-case contrast;
- all 12 visual previews and all supported icon fallbacks;
- switch/unapply/unload has no stale styles;
- Callout schema ↔ parser/validator ↔ CSS ↔ tests exact mapping.

### 7.3. Action/UI coverage
- 121 canonical IDs; 13 feedback profiles; alias rules;
- every visual record and actual icon; every enabled button has real working behavior;
- no visible enabled no-op; unavailable items hidden/disabled with truthful reason;
- accessible names and keyboard behavior;
- every state and feedback outcome has test/evidence;
- all nine Stage5 sorts and required filters with round-trip;
- pageSize 50 cursor no gap/duplicate/stale page;
- categories > 12 and names, counts, add/rename/pin/hide/reorder/delete/restore/covers;
- search ranking, cancellation and stale response;
- grid/list, density and group preference; filter chip state;
- snapshot selection, select all/invert, mixed-type isolation and per-item bulk result;
- preview fidelity and no source mutation;
- save conflict, rollback, dirty draft, discard/stay.

### 7.4. Persistence and exchange
- 7.1–7.7 migration/repository/CRUD/preferences/activity/undo/version/import/export/backup/restore;
- reload/readback; unknown fields; stale revisions;
- failed writes, outcome unknown, cancellation and fault injection at each commit boundary;
- JSON/ZIP external-tool fixtures; UTF-8 paths, folders, empty files, CRC/size/hash mismatch, unsupported/encrypted entries, duplicate/case collisions, traversal, special entries, truncation, overlap, high ratio, resource limits;
- per-object rollback and idempotent re-run; backup library-only scope; atomic whole-library restore;
- no direct live user data touched.

### 7.5. CI / package / security / lifecycle / performance
- full quality gate; lint errors not swallowed; format; tests; build;
- canonical schema validates against Draft meta-schema;
- generated validator deterministic and up-to-date;
- runtime bundle has no Node/Electron/fs, eval/new Function, raw CSS injection;
- plugin disable/unload, view close/reopen, listener cleanup, async cancellation;
- bundle size and startup changes measured if dependencies/validators added;
- DOM/catalog/thumbnail work bounded;
- performance measurements only where instrumentation/environment actually exists; never invent Android/desktop measurement.

---

## 8. Required execution workflow — recursive, no idle stop

For each logical unit of work perform this sequence:

1. Fetch current remote base, exact commit and PR state. Ensure no newer concurrent commit was missed.
2. Select the next READY finding according to dependency order and P0/P1 priority.
3. Add/update its atomic requirement rows and test plan before code changes.
4. Inspect the complete relevant source, tests, ADR and UI data flow; trace from user control to dispatcher/use case/repository/persistence/feedback.
5. Implement a complete behavior slice: model + validator + UI wiring + handler + persistence if needed + errors/feedback + tests + documentation. Do not implement only a button label, CSS class or registry record.
6. Inspect diff for regressions, accidental scope, generated files and user data safety.
7. Run focused behavioral tests.
8. Run the full repository gate (use the actual documented command, such as `npm run check:full`; verify what it invokes before relying on its name).
9. Run Package workflow and validate archive structure, manifest/version, checksum and built contents.
10. Fix every new failure. Never proceed as green while any required check skipped, masked or runs against a different SHA.
11. Commit and push only to the authorized work branch.
12. Verify GitHub remote HEAD exactly equals the commit tested.
13. Wait for the GitHub workflow response within the current execution cycle, inspect all CI/Package jobs and raw logs. Capture actual test file/test counts, skipped steps, artifact presence and SHA.
14. If CI or Package fails, immediately fix and repeat from step 6; do not ask owner.
15. Publish an immutable execution report in `MyFajr/TZ/2ESDS/EXECUTION_REPORTS/` for the completed unit/cycle, including exact changes, paths, commits, tests, run links, raw test count, zip/checksum facts, residuals and next READY unit.
16. Publish/update the full traceability matrix and append-only handoff. Preserve old reports; add dated supersession, do not rewrite history.
17. Read every created/updated GitHub document back from GitHub and compare the saved content/commit. A successful API write without readback is not completed publication.
18. Re-scan the whole task queue, matrix, findings, CI, PR comments and current branch for the next READY item.
19. **Immediately continue with the next READY item.** Do not end the run simply because one finding was fixed, a report was written, CI became green, or a new prompt is absent.

Keep a dependency-aware queue with statuses READY / IN PROGRESS / BLOCKED / DONE / DEFERRED. Every blocked item must include exact reason, evidence and what would unblock it. Do independent tasks in parallel only when no shared files/data or dependency race exists.

If a task is technically possible and specified, decide implementation details independently using the source, conservative safe defaults, tests and documented ADR. Do not ask the owner to choose routine field names, code structure, test strategy, file placement or library version where a safe evidence-backed decision is available.

If a source conflict is real, quote the conflicting source IDs in internal report, follow the explicit source precedence from §2, document resolution and continue. If an irreversible product decision genuinely requires owner approval, isolate that item and continue all unrelated ready work.

No fake waiting for future work, no background promises. End the current execution only after reporting a durable checkpoint and proving there is no further READY unit in the current task.

---

## 9. GitHub publication and Grok final response contract

All detailed work belongs in GitHub, not in the chat.

Publish:
1. This task remains the execution contract.
2. A complete atomic Stage1–7 traceability matrix under `2ESDS/INTEGRATION_AUDIT/`.
3. Cycle execution report under `2ESDS/EXECUTION_REPORTS/` (use a unique dated filename; include exact latest SHA).
4. Append-only update to `2ESDS/HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md` or create a clearly linked new handoff addendum; do not erase history.
5. Updated PR #28 description with accurate current baseline, work scope, CI/Package links, exact test count, known residuals and host waiver.
6. Direct links to exact code commit, compare, CI run, Package run and PR.

### Grok final message to the owner

The owner explicitly requests no long task text, report details, implementation explanation or pasted changelog in chat.

After execution, respond only with GitHub URLs/Markdown links to:
- final execution report;
- complete matrix;
- updated handoff/addendum;
- PR #28;
- latest commit;
- exact CI run;
- exact Package run.

No detailed narrative in chat. If interface supports a native copy-link action, provide it for the final report URL; otherwise return the plain URL/Markdown link without claiming a button was created.

---

## 10. Host QA and owner boundaries

- Android physical runtime and manual Desktop Obsidian host QA were explicitly waived by the owner for this workstream and are NON-BLOCKING.
- Keep them **NOT VERIFIED / OWNER-WAIVED**, never relabel them PASS.
- Do not ask owner to install the plugin, send screenshots, connect a device, run commands, or manually test the host.
- Continue all code-verifiable, fixture-based, API-verified and CI-verifiable work independently.
- If a specific API behavior cannot be validated without a real host, mark only that behavior NOT VERIFIED, create a focused risk note, and continue the independent queue.
- Do not report device performance, heap/CPU or host accessibility as measured without evidence.
- Never access or modify real user vault data, notes, data.json, Obsidian settings, credentials or private content.

---

## 11. Completion / stop gate

Do not declare overall Stage1–7 complete until ALL applicable conditions hold:

1. Every primary owner requirement and every source atom (paragraph, bullet, table row, action record and acceptance criterion) is present in the matrix with a truthful disposition.
2. Every sub-stage and third-level requirement is accounted for; no omitted category/button/command/acceptance clause remains.
3. All 121 Action IDs and 13 profiles have per-action traceability and truthful capability state.
4. Every Stage5 P0 requirement, including Core-03 nine sorting choices and required filters, is implemented and behavior-tested or has an explicit source-backed disposition allowed by the contract.
5. Callout v1.2 owner §§3–8 geometry, color roles, behavior and full contrast diagnostic contract are closed or honestly isolated by an accepted owner decision.
6. Canonical JSON schema/version policy and runtime-validator conformance are established for supported JSON payloads.
7. Every visible enabled action works as promised; no false-success/no-op handler is presented as enabled.
8. All Palette/Background/Category/Editor/Selection/Preview/Import/Export/Backup/Restore/Migration persistent flows satisfy typed boundaries, data integrity, rollback/readback and security requirements.
9. Stage1–7 architecture, structural styles, adapters, accessibility, lifecycle, performance and security have source-to-code-to-test evidence.
10. No known P0 data-integrity/security/rendering issue remains.
11. All P1 issues are closed or legitimately and precisely deferred by a valid ADR that cites the primary source and justifies impact, compatibility and future trigger.
12. ADRs, worklogs, README, AGENTS, matrix, evidence ledger, PR body and handoff agree.
13. Exact final SHA passes complete CI and Package workflows; raw test counts and checks are verified; no required step is skipped/masked.
14. PR #28 remains OPEN / NOT MERGED with accurate description; do not merge/release/tag.
15. Only remaining items are genuine host facts marked NOT VERIFIED / OWNER-WAIVED or future-scoped items with an accepted and source-linked disposition.
16. No READY item remains in the queue.

When these conditions are met, publish final report and matrix. If any condition fails, do not use “complete”, “all P0/P1 closed” or “ready for release”. Report the precise remaining status and continue every READY task.

**Do not start Stage 8. Do not merge, release or tag.**
