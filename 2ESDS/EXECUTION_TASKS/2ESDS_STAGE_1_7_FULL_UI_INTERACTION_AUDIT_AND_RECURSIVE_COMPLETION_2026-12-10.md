# 2ESDS — Полный Stage 1–7 аудит, сквозная проверка всего UI и рекурсивное завершение

**Task ID:** 2ESDS-STAGE-1-7-FULL-UI-INTERACTION-AUDIT-2026-12-10  
**Дата:** 10 декабря 2026  
**Статус:** OWNER-AUTHORIZED — автономное исполнение в рамках действующих полномочий  
**Продукт:** Obsidian plugin 2ESDS  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Репозиторий требований и отчётов:** https://github.com/MyFajr/TZ  
**Канонический HANDOFF:** [2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md](../HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md)  
**Предыдущая execution-задача:** [Stage 1–7 Gallery Audit and Recursive Completion, 2026-12-09](./2ESDS_STAGE_1_7_GALLERY_AUDIT_AND_RECURSIVE_COMPLETION_2026-12-09.md)

---

## 0. Главная цель и полномочия

Владелец поручает провести не поверхностный code review, а **полный независимый технический, функциональный, UX/UI, accessibility, persistence и integration-аудит всего плагина по Stage 1–7**, сопоставить каждое исходное требование с текущим кодом и реальным пользовательским путём, исправить все подтверждённые дефекты в разрешённом scope и продолжать работу рекурсивно, пока существует полезная, безопасная и технически выполнимая READY-работа.

Исполнитель действует как senior engineer, QA architect и UX/accessibility reviewer. Полномочия включают:

1. Самостоятельно изучить все первичные спецификации Stage 1–7, ADR, решения владельца, wireframes, interaction contracts, историю задач, findings, исходный код, тесты, workflow и актуальную ветку.
2. Сравнить **каждое атомарное требование** с фактической реализацией: не только наличие класса, кнопки, Action ID или handler, но и завершённый путь пользователя до ожидаемого эффекта.
3. Для каждого предложения/решения определить: уже реализовано, реализовано частично, отсутствует, противоречит контракту, устарело или не применимо; затем предложить лучший безопасный вариант.
4. Самостоятельно принимать технические решения, если они не меняют owner-approved продуктовую семантику и не нарушают ADR/контракты.
5. Самостоятельно реализовывать подтверждённые исправления, добавлять реальные поведенческие/интеграционные тесты, обновлять package и документацию, выполнять CI/Package и повторный аудит.
6. Не останавливаться после аудита, плана, очередной волны, промежуточного отчёта, тестов или первого зелёного CI.
7. Выполнять цикл **re-fetch → audit → classify → decide → implement → test → review → fix → retest → publish → readback → re-audit** до отсутствия полезных доступных READY-задач.
8. Не запрашивать у владельца подтверждение обычных инженерных действий, выбора инструмента тестирования или исправления явного дефекта.
9. При реальном owner-only product decision (изменение принятой семантики/визуального контракта/данных) зафиксировать варианты и рекомендацию, не внедрять изменение молча. При этом продолжать все независимые READY-задачи.
10. Если сессия или лимит прервут выполнение, немедленно опубликовать на GitHub точный checkpoint, выполненное, незакрытое, блокеры и один конкретный следующий шаг. Следующий исполнитель обязан начать с этого checkpoint, а не с нуля.

Это задание **заменяет операционный resume-план** предыдущей задачи 2026-12-09, но не удаляет её историю и не отменяет её ограничения. Старые отчёты и числа — исторические evidence snapshots, не доказательство текущего состояния.

## 1. Live baseline — обязательно повторно проверить перед первым изменением

На момент подготовки этого ТЗ через GitHub API были проверены следующие факты:

| Поле | Проверенное состояние |
|---|---|
| Product repository | **MyFajr/2esds** |
| Рабочая ветка | **feature/android-gallery-ux** |
| Live HEAD | **179475398da4fa8141d4f8ce69e860f9bc78f1d5** |
| Последний commit | fix(test): assert last-change undo/redo after triple rename |
| Версия manifest | **0.1.3** |
| PR | [#28](https://github.com/MyFajr/2esds/pull/28), OPEN / NOT MERGED |
| PR base | **delivery/android-installable** |
| PR head | Совпадал с 179475398da4fa8141d4f8ce69e860f9bc78f1d5 |
| CI | [Run 48389466766 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/48389466766), exact SHA |
| CI tests | **96/96 test files, 1076/1076 tests** — raw job log |
| Package | [Run 48389471709 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/48389471709), exact same SHA |
| Дополнительный Package run | [48389468255 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/48389468255), same SHA |
| Package job | Rebuild, exact-SHA quality gate, manifest/version, dist inventory, source reproducibility, checksums, ZIP entry integrity — SUCCESS |
| Actions package artifact | Artifact ID **16328412062**; artifact digest **9a2b87bbfe6758254408e9c48e6bd1aadd3834e40d124a559e0b624518a325ff** |
| Install package | **dist/2ESDS-Android-install-0.1.3.zip**; Git blob **a22ad8968a1408827d2207b2cde408a2d659eae4** |
| PR merge/release | Не выполнялись на момент baseline |

Эти статусы нужно live-перепроверить до редактирования и привязать к точному SHA. Если branch/PR/head/run изменились, использовать новые данные и объяснить расхождение.

### 1.1. Существенный прогресс после предыдущего checkpoint

Compare 5d900e67b475e5b6ae44607b677653cd153249ca...179475398da4fa8141d4f8ce69e860f9bc78f1d5 показал **63 новых коммита**. Среди них:

- расширение Stage 5 action feedback/interaction policy и canonical registry;
- исправления durable-write capability gating и Stage 6 persistence paths;
- добавление schema contracts для package manifest, library preferences, activity/recent events;
- расширение реальных Gallery multi-step workflow tests;
- проверки создания/переименования/pin/hide/show/reorder/delete/cover категорий;
- selection, bulk favorite/tags/move/trash/duplicate;
- import/export, review, merge, повторный импорт;
- save-copy, editor dirty-exit, undo/redo, versions;
- settings/preferences round-trip, conflicts, isolation, recovery;
- исправления тестового harness и package pipeline.

На exact live HEAD последний CI зафиксировал 96 файлов / 1076 тестов. Это объективное расширение тестовой базы, но число тестов не доказывает полноту пользовательского поведения.

### 1.2. Как трактовать «104/120 handlers»

В сообщениях Grok ранее фигурировал промежуточный результат «104/120». **Не использовать его как текущую цифру остатка без перепроверки.**

На live HEAD **tests/unit/actions/f07-registry-behavioral.test.ts** содержит проверку 121 canonical Action ID и наличие live handler у каждого ID. Это подтверждает registry/dispatcher presence **121/121**, но не доказывает, что каждая кнопка видима в нужном месте, доступна по capability, передаёт корректный typed input, вызывает правильный use case, сохраняет данные, показывает честную обратную связь и работает на всех границах.

Также на live HEAD:
- **tests/unit/stage6-handler-coverage.test.ts** проверяет handler coverage для minStage <= 6 и Stage 7 gate;
- **src/features/actions/action-interaction-policy.ts** содержит policy для confirmation/undo/retry/cancel/availability; в текущей реализации имеются общие/неполные значения вроде retry = not-declared и различие между prompt-key и фактическим handler confirmation gate;
- **tests/unit/actions/f07-registry-behavioral.test.ts** содержит поведенческие проверки отдельных сценариев, но не является доказательством полного end-to-end прохождения всех 121 действий через UI.

**Обязательное действие:** заново рассчитать canonical Action IDs, actual dispatcher registrations, visible UI entrypoints, capability states, real outcomes, direct behavioral tests и persistence paths на текущем HEAD. Различать «есть handler», «handler честно отказывает», «функция реализована» и «полный пользовательский сценарий доказан».

### 1.3. Обновить PR description

Описание PR #28 на момент подготовки всё ещё ссылалось на более старый SHA 5d900e6… и 916 тестов. После нового аудита обновить PR description так, чтобы оно ссылалось на актуальный HEAD, актуальные exact-SHA CI/Package, актуальное количество тестов и действующие residuals. Не оставлять устаревшие статусы/ссылки.

---

## 2. Жёсткие границы и принятые контракты

Ни одна рекомендация из интернета или собственное UX-предпочтение не имеет права молча отменить принятый продуктовый контракт.

Обязательные ограничения:

1. Не менять существующие owner-approved решения без отдельной записи решения и необходимого owner approval.
2. Сохранять модульный монолит и границы core → features → app → platform; бизнес-логика не должна переноситься в DOM event handlers или host-specific code.
3. Не добавлять тяжёлую архитектуру, микросервисы, event sourcing, новый plugin system или крупные зависимости без измеримого обоснования.
4. Не менять 30 утверждённых Semantic IDs, их стабильный порядок, группы 6/8/4/5/7 и правила сочетаний.
5. Сохранять матрицу 435 пар: 32 ALLOWED / 12 DISALLOWED / 39 CONTEXTUAL / 352 UNDECIDED. UNDECIDED не повышать до ALLOWED автоматически.
6. Сохранять специальные IDs/контракты, включая st-fo и st-ch.
7. Callout v1.2: 12 принятых семейств note, info, tip, warning, danger, success, question, example, quote, abstract, bug, todo; известные aliases и failure → danger; неизвестные/custom callouts не перекрашивать принудительно.
8. Palette и Background остаются независимыми; смена одной не должна непреднамеренно мутировать другую.
9. Для таблиц не задавать цвета фона ячеек/колонок; поддерживать только утверждённые роли цвета текста.
10. Фиксированный визуальный продуктовый вид и AMOLED-поверхности сохраняются; не добавлять Light/Dark variants и зависимость основного дизайна от темы Obsidian без owner decision.
11. Preview не должен сохранять/применять изменения до явного Apply/Save по принятому контракту.
12. ADR-002 о markup/parser/CM6/::: остаётся в том статусе, который подтвердится live-readback. Если он всё ещё PROPOSED — не реализовывать syntax/parser/decorations до принятия ADR.
13. Mobile compatibility: не вносить Node/Electron зависимости в runtime bundle; учитывать manifest.json (isDesktopOnly: false) и mobile platform contracts.
14. Не изменять реальные vault, заметки, frontmatter/Properties, .obsidian, настройки Obsidian или фактический пользовательский data.json. Использовать только repo, fixtures, isolated test adapters.
15. Не скрывать ошибки, конфликты и неопределённые исходы за success. Не создавать enabled no-op actions.
16. Не выполнять reset/force-push/перезапись чужих изменений; перед каждым edit/push заново fetch live branch и reconcile.
17. Не начинать Stage 8. Не выпускать tag/release по умолчанию.
18. Не выполнять merge в default main. PR #28 направлен в delivery/android-installable. Merge разрешён только при прохождении всех условий §16; до этого оставить PR OPEN.

Если обнаружен конфликт между исходными документами, ADR, owner decision и кодом: создать отдельный finding, показать источник/дату/приоритет, определить какой документ supersedes другой. Не выбирать контракт по удобству.

---

## 3. Обязательные первичные источники

Сначала загрузить актуальные версии файлов и проверить их историю/status. Не полагаться на имена старых отчётов и исторические commit SHA.

### 3.1. Предыдущая задача и отчёты

- [Предыдущая Stage 1–7 execution task](./2ESDS_STAGE_1_7_GALLERY_AUDIT_AND_RECURSIVE_COMPLETION_2026-12-09.md)
- [Canonical HANDOFF](../HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md)
- [Cycle 04 schema/UI audit and clean package](../EXECUTION_REPORTS/CYCLE_04_SCHEMA_UI_AUDIT_AND_CLEAN_PACKAGE_2026-12-09.md)
- [Cycle 04 Stage 1–7 atomic matrix](../INTEGRATION_AUDIT/CYCLE_04_STAGE_1_7_ATOMIC_TRACEABILITY_MATRIX.md)
- [Stage 1–7 findings register](../INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md)
- [F07 action registry trace](../INTEGRATION_AUDIT/CYCLE_04_ACTION_REGISTRY_TRACE_F07.md)
- [Gallery UX requirements matrix](../INTEGRATION_AUDIT/ANDROID_GALLERY_UX_REQUIREMENTS_MATRIX_2026-12-08.md)
- [F09 wireframe re-audit](../INTEGRATION_AUDIT/CYCLE_04_F09_WIREFRAME_REAUDIT_2026-12-08.md)
- [Cycle 04 F01–F13 focused reports](../EXECUTION_REPORTS/)

Старые stage audit reports 2026-12-06 — только исторические baseline. Перепривязать каждое их утверждение к текущему коду и тестам.

### 3.2. Stage 1–4

Прочитать:
- ADR-001 Modular Monolith and Toolchain;
- ADR-002 Semantic Markup Format и актуальный статус решения;
- все актуальные Stage 1 постановки и AGENTS.md;
- Stage 2 master task, post-commit independent audit, Mistral audit и acceptance;
- утверждённый каталог Semantic Classes v1.1 и связанные решения;
- Stage 3 Effects/provider/budget/validation спецификации;
- 2ESDS_STAGE_4_RENDERING_ENGINE_IMPLEMENTATION_SPEC.md;
- ADR-009 и ADR-010…ADR-021, сверив статус каждого с live branch;
- docs/architecture/decisions/* в продуктовом репозитории.

### 3.3. Stage 5 — UX/product source of truth

Обязательно прочитать все:
- 2ESDS/STAGE_5/01_PRODUCT_INVENTORY.md;
- 02_INFORMATION_ARCHITECTURE.md;
- 03_USER_FLOWS.md;
- 04_VISUAL_SYSTEM.md;
- 05_WIREFRAMES.md;
- 06_ACTION_RECORDS.md;
- 06_COMPONENTS_COMMANDS.md;
- 07_INTERACTION_DATA_CONTRACTS.md;
- 08_COMPLETENESS_AUDIT.md;
- wireframes/README.md и все SVG wireframes compact/medium/expanded/editor-preview/screen-atlas;
- актуальный owner-accepted UX/UI product spec и owner decisions.

### 3.4. Stage 6 — normative specification

Прочитать все разделы:
- 00_SCOPE_AND_GOVERNANCE.md;
- 01_ARCHITECTURE_AND_BOUNDARIES.md;
- 02_SHARED_CONTRACTS_AND_CAPABILITIES.md;
- 06_1_UI_FOUNDATION.md;
- 06_2_NAVIGATION.md;
- 06_3_CATALOGS.md;
- 06_4_ACTIONS_PREVIEW_FEEDBACK.md;
- 06_5_EDITORS.md;
- 06_6_SELECTION_BULK.md;
- 06_7_INTEGRATION_QA_ACCEPTANCE.md;
- 09_AI_EXECUTION_PROTOCOL.md;
- 10_RESEARCH_AND_DECISIONS.md;
- все актуальные Wave 12–18, evidence ledgers, final reports и owner decisions.

### 3.5. Stage 7 — persistence

Прочитать:
- STAGE_7/01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION.md;
- текущие нормативные разделы 7.1–7.7;
- все применимые continuation tasks и Task 24–27 audit history;
- актуальные schema/migration/storage/package/backup/restore/ZIP specifications;
- current persistence evidence ledgers и residual findings.

Не ограничиваться семью audit reports 2026-12-06: они были на старом SHA. Проверить каждое утверждение заново.

---

## 4. Атомарная матрица соответствия — обязательный главный артефакт

Создать/обновить один canonical matrix с одной строкой на каждое атомарное требование из первоисточника. Атомарное требование — отдельный paragraph, bullet, table row, sub-bullet, command, interaction, invariant, decision, test case или acceptance criterion. Не объединять разные требования в одну строку ради сокращения таблицы.

Обязательные колонки:

| Поле | Содержание |
|---|---|
| Requirement ID | Стабильный уникальный ID |
| Stage / sub-stage | Stage 1–7 и конкретный раздел |
| Source | Точный файл, heading, line/anchor и версия |
| Requirement | Нормализованное требование без потери смысла |
| Owner status | ACCEPTED / REQUIRED / PROPOSED / OPEN / OWNER-WAIVED |
| Acceptance condition | Что наблюдаемо должно быть истинно |
| Implementation | Точный файл, symbol/function/class |
| User path | Экран → control → event → use case |
| Action ID | Canonical Action ID или N/A с объяснением |
| Data/schema | Сущность, schema, persistence boundary |
| Tests | Точные файлы/тест-кейсы, что именно проверяют |
| Exact evidence | Exact HEAD, CI run, Package run, artifacts |
| Status | См. допустимый список ниже |
| Finding | ID дефекта, severity, issue link |
| Decision | Keep / fix / add / remove / defer / owner decision |
| Residual | Чёткое незакрытое условие или пусто |

Допустимые статусы: VERIFIED, PARTIAL, MISSING, BROKEN, NOT VERIFIED, NOT MEASURED, BLOCKED, OWNER-WAIVED, DEFERRED-BY-ACCEPTED-ADR, NOT APPLICABLE.

Правила:
- Наличие интерфейса, класса, CSS, файла, схемы, registry row или handler registration само по себе не равно VERIFIED.
- Тест, который проверяет строку, CSS substring или наличие кнопки, не доказывает действие.
- Успешный dispatcher result не доказывает правильный DOM feedback и durable persistence.
- Тесты должны быть привязаны к exact implementation SHA.
- Не переносить PASS со старого SHA.
- Указывать отрицательные и граничные условия.
- Все исторические отчёты помечать историческими, если их evidence не перепривязано к live HEAD.

**Gate:** у каждого атомарного требования есть статус, доказательство и решение. Любое необъяснённое требование — остаток, не закрытие Stage.

---

## 5. Отдельная Stage-by-Stage проверка

Ниже — минимальный контрольный охват. Он не ограничивает чтение исходных спецификаций: требования из первоисточников добавляются в матрицу даже если они здесь не перечислены.

### Stage 1 — Foundation / architecture / toolchain

Проверить:
1. Modular monolith, layering, dependency direction, composition root, отсутствие циклических/запрещённых imports.
2. Pure core и тестируемость доменной логики без Obsidian.
3. Separation of features/application/platform adapters.
4. Strict TypeScript, отсутствие unsafe any, type escape и необоснованных casts.
5. Наличие и корректность scripts: typecheck, lint, format check, tests, production build, package validation.
6. GitHub CI действительно валится при падении любого обязательного шага; отсутствие swallowed errors/false green.
7. Runtime dependencies, bundle size, mobile-safe APIs и lockfile.
8. Plugin load/unload/reload: command/view/ribbon/event/listener/timer/observer/style registration и cleanup; повторное включение не создаёт дубликаты.
9. Ошибки и host API boundary: никакого необработанного exception/no-op в UI.
10. Android/Desktop compatibility assumptions: manifest.json, minAppVersion, Platform checks и отсутствие запрещённых Node/Electron imports в mobile runtime.
11. Test harness не должен маскировать реальные ошибки DOM/host API.
12. Startup cost, lazy initialization и отсутствие тяжёлой работы до готовности workspace.

Проверки включают import-graph/source scans, lifecycle tests, repeated mount/unmount, idempotency, exact-SHA CI и production package inspection.

### Stage 2 — Semantic classes

Проверить на всех первичных документах:
1. Ровно 30 canonical Semantic IDs, стабильный порядок и требуемые поля.
2. Правильные группы 6/8/4/5/7.
3. Полные 435 unordered pairs и распределение 32/12/39/352.
4. Запрет автоматического повышения UNDECIDED до ALLOWED.
5. Validation: неизвестные, повторные, невалидные, несовместимые IDs и malformed data.
6. Combination rules: симметрия/детерминизм согласно спецификации.
7. st-fo, st-ch, single grapheme и специальные markup edge cases.
8. Отсутствие visual implementation data там, где каталог должен оставаться семантическим.
9. Все связанные parser/DOM/Reading View/Live Preview boundary decisions: не реализовывать неподтверждённый syntax.

### Stage 3 — Effects / providers / budgets

Проверить:
1. Registry: известные/неизвестные provider, fallback и безопасная деградация.
2. Layer ordering, max budget, over-budget и deterministic result.
3. Невозможность внедрения raw CSS, script, javascript URL или unsupported descriptor.
4. Validation и normalization до исполнения.
5. Idempotency, cleanup/dispose и отсутствие оставшихся слоёв.
6. Ошибки одного provider не ломают другие независимые providers без предусмотренного контрактом основания.
7. Integration Stage 3 ↔ Stage 4: полученный эффект реально отражается в render plan только по контракту.
8. Текущий статус ADR-002; не переходить от PROPOSED к implemented самостоятельно.

### Stage 4 — Rendering / engines / visual contracts

Проверить:
1. Palette engine и Background engine независимы; отдельные validate/apply/unapply/restore paths.
2. Immutable/deterministic Render Plan; повторное построение даёт ожидаемый результат.
3. Scoped CSS: только plugin-owned root и namespace; отсутствие глобальной порчи body/html/темы Obsidian.
4. CSS emitter безопасен; invalid tokens, URLs, CSS injection и unsafe values отклоняются.
5. Все 30 semantic roles, все необходимые previews и Reading View/Live Preview surface adapters.
6. Callout v1.2: все 12 families, aliases, unknown/custom fallback, title/body separation, border sides, typography, spacing, density, nested depth, gradients, alpha compositing.
7. Contrast: все обязательные текстовые роли, links, icons, separators, borders, hover/focus/disabled states и composited background cases; использовать утверждённые WCAG/ADR criteria, а не визуальную догадку.
8. Табличные роли: текстовые цвета без background fills ячеек/колонок.
9. Apply/unapply/reapply/dispose, partial failure и no-leak.
10. Responsive layout, logical CSS properties, reduced-motion и высокое масштабирование текста.
11. Отсутствие несогласованного изменения дизайна ради визуального упрощения.

### Stage 5 — Product / UX / flows / design contracts

Проверить каждый пункт Stage 5.1–5.8, а не только наличие документов:
1. Product inventory: все сущности, destinations, commands и controls соответствуют фактическому продукту.
2. Information architecture: нет недостижимых экранов, дублирующих/непонятных разделов и dead ends.
3. Все user flows: happy path, cancel, invalid, empty, unavailable, conflict, failed, retry, partial success, outcome unknown.
4. Visual system: типографика, цвет, контраст, размеры, состояния, density, responsive и согласованность карточек/диалогов/preview.
5. Wireframes compact/medium/expanded/editor-preview сравнить с актуальным DOM/CSS, а не считать SVG самоцелью.
6. Все 121 canonical Action Record и 13 feedback profiles; profiles должны соответствовать реальному действию и реальному результату.
7. Interaction data contracts: loading/empty/error/conflict/cancel/progress/partial-success/outcome-unknown — не только типы, но и видимый/доступный результат.
8. ACCEPT WITH CONDITIONS / owner acceptance conditions: проверить каждое условие и его действительный статус.
9. Русская локализация: labels, helper text, placeholders, tooltips, menus, errors, confirmations, notices, progress и aria labels. Не допускать случайных английских строк в пользовательском интерфейсе, кроме утверждённых технических идентификаторов.
10. Действия, которые не поддерживаются текущей моделью/host, должны быть скрыты/disabled с понятной причиной, а не выглядеть рабочими.

### Stage 6 — UI implementation, navigation, catalog, actions, editors, selection

Проверить полностью 6.1–6.7.

**6.1 Shared UI foundation**
- Components, design tokens, typography, colors, spacing, density, focus, disabled/hover/pressed/loading states.
- Buttons, icon buttons, chips, inputs, select, checkbox, cards, menus, dialogs, inline messages and progress presentation.
- Shared components действительно используются там, где должны; разные экраны не дублируют несовместимую логику.
- Ownership и cleanup элементов/обработчиков.
- Accessible names, labels, roles, keyboard behavior and touch target.

**6.2 Navigation**
- Five compact destinations и соответствие IA.
- Back, close, return-to-context, nested navigation и restoration of previous state.
- Navigation command/ribbon/view open/close, повторные вызовы и invalid state.
- Medium/expanded behavior проверять по wireframe и approved adaptive rules.
- Нет потерянного selection/editor state без объяснимого контракта.

**6.3 Catalogs**
- Palette и Background parity, categories, albums, cover, count, pinned/hidden, grouping, sort, filter, search, recents, favorites.
- Все 9 sort keys и семантика timestamp: opened ≠ used.
- Pagination/cursor: границы, duplicate/gap, stale query, next page, reset, all results.
- Search matching, ranking, no results, query preservation and reset behavior.
- Filter chips, date ranges, category/favorite/recents; combinations and custom bounds.
- Не показывать technical IDs вместо user-facing category names.
- Cover thumbnails должны показывать фактический контент согласно approved contract, а не декоративный placeholder.
- Verify category count and ordering after every mutation/reload.

**6.4 Actions / preview / feedback**
- Every canonical action ID from canonical-registry.ts must be traced to actual UI entrypoints and behavior.
- Verify all 121 records; don't equate handler existence with implementation.
- Every user-triggered action must validate typed input, capability, stage ceiling, current selection, model state and persistence availability.
- Each actual visible state must be truthful: enabled/disabled/hidden plus reason.
- Preview: sufficiently large live preview; previous/next operate within current filtered sequence; apply/favorite/delete/edit/close; actual Palette and Background parity; no mutation before explicit apply/save.
- Palette preview must cover all approved semantic roles and owner-required samples.
- Background preview must render every supported layer and blend/opacity/fallback, not only solid base.
- Confirm action output and user-visible feedback for success, warning, failure, partial, canceled and outcome-unknown.
- Verify confirmation gate in the actual handler, not merely confirm-title metadata.

**6.5 Editors**
- Typed form inputs, validation, inline field errors, cross-field rules, defaults and reset-field.
- Draft vs saved model, unsaved-change indicator, dirty exit prompt, discard/cancel/stay.
- Save, save-copy, conflict and revision compare-and-set, reload/rebase or safe reject.
- Undo/redo after one and multiple edits; empty stack; undo latest change; branch after undo; save + undo; editor close and reopen.
- Preview is non-mutating until explicit apply/save.
- Validation details and accessible error focus.
- All supported object types have appropriate editing flows.

**6.6 Selection / bulk**
- Long press/checkbox/toggle, selection enter/exit, select all current results vs all records, invert, clear.
- Stable selection snapshot through paging, filter/sort changes and concurrent mutations; stale snapshot detection.
- Bulk move, favorite add/remove, tags add/remove, duplicate, export and trash.
- Mixed Palette/Background selection: explicitly preserve kind isolation and per-item outcomes.
- Partial success: report exactly which items succeeded/failed/skipped and why.
- Confirm destructive bulk action and make cancel non-mutating.
- Empty selection and unsupported operations must be handled truthfully.

**6.7 Integration/acceptance**
- UI → ActionDispatcher → use case → repository/session → host adapter → durable readback → catalog refresh → visible feedback.
- Stage 5 contracts and Stage 7 persistence semantics must match.
- No direct business mutation inside DOM event callbacks.
- No dead buttons, fake success, missing click handler or action available only through tests.
- All transitions and cleanup tested.

### Stage 7 — persistence / import / export / backup / restore

Recheck all 7.1–7.7 requirements and the latest implementation:
1. Schema versions, upgrade path, defaults, unknown-field handling, forward-version protection and idempotent migrations.
2. Durable writes, serialized transactions, generation CAS, stale-write conflict, authoritative readback and fail-closed behavior.
3. CRUD for Palette, Background, categories, cover, trash, favorite, recents, activity, versions, preferences and references.
4. Object version history/restore and user-facing undo/redo are distinct from recovery journal; verify actual semantics and UI.
5. JSON import/export: actual UI file picker, kind-specific validators, invalid file, size boundaries, duplicate IDs, unknown fields, conflicts, preview and explicit merge/skip/duplicate/update/replace policy.
6. ZIP import/export: central directory/entry validation, path traversal/Zip Slip, absolute/backslash/dot/drive paths, duplicate/overlap paths, symlink/special entries, unsupported/encrypted/multivolume archives, UTF-8 entry names, entry counts, nesting, compressed/uncompressed limits, CRC/hash, compression ratio and memory/time budgets.
7. Manifest is package metadata only, not a Palette/Background payload. Verify package envelope mappings and schema/runtime parity.
8. Export builds only intended records and required dependencies; never leaks unrelated app/vault data.
9. Import stages a dry-run/preflight, presents conflicts and chosen resolutions, commits atomically or honestly reports partial outcomes.
10. Cancel before commit performs no mutation; mid-operation cancellation stops safely, cleans temp files and leaves consistent journal/recovery state.
11. Backup is restricted to library-owned data required by contract; restore preview lists intended effects and restore is atomic with durable commit marker and recovery point.
12. Corrupt/incomplete backup, unknown/newer schema, broken refs, duplicate IDs, hash mismatch, failed write/readback, failure before/after commit marker, interruption/restart and repeated restore.
13. Activity Log UI must be backed by the intended durable ActivityEvent source if the contract requires durable history; volatile diagnostics log is not equivalent.
14. Operation journal records operation intent/result/recovery, but must not be presented as user-facing history/undo unless its semantics satisfy that contract.
15. All persistence flows survive authoritative reload and preserve unrelated fields/user data.
16. PackageFileIO/Obsidian host adapter is the only file boundary; test browser/mobile safe behavior and unsupported host capability.

**Old AUD-006/AUD-008/AUD-009, old 22-handler gap, backup/import/export gaps and version/undo residuals must each be revalidated against live HEAD.** Some have received significant new code/tests after the old audit. Do not copy old OPEN or CLOSED status without new source and test evidence.

---

## 6. UI inventory — проверить буквально каждый видимый элемент

Создать отдельный полный **UI Interaction Register**. Получить список из actual rendered UI, renderers, commands, visual metadata, action records and navigation states. Нельзя ограничиться каталогом main-view-renderer.ts.

Для каждого элемента зафиксировать:

- Screen / destination / context.
- Visible label and accessible name (RU).
- Element type / role / icon / tooltip / test locator.
- Initial state and required preconditions.
- Action ID / command / callback.
- Typed input and validation.
- Expected state transition.
- Repository/persistence side effect or explicit no mutation.
- Success / warning / error / partial / canceled feedback.
- Confirmation / undo / retry / cancel semantics.
- Keyboard, pointer, touch and accessibility behavior.
- Empty/unavailable/disabled/hidden behavior.
- Direct test and multi-step integration test.
- Screenshot/viewport evidence where useful.
- Exact source/test/CI SHA and current status.

Inventory must include every rendered:
- button, icon button, link, menu/menu item, tab/navigation item, card clickable region, category chip, filter chip, toolbar control;
- text/search field, date picker, select, checkbox, toggle, slider and form submit;
- editor toolbar and validation control;
- preview navigation/action;
- selection and bulk toolbar;
- album/category create/rename/cover/pin/hide/show/reorder/merge/delete controls;
- Trash restore/permanent delete/empty controls;
- Activity Log controls;
- Settings/preferences controls;
- Import/Export/Backup/Restore file picker, review, selection, conflict resolution, commit, progress and cancel control;
- keyboard shortcuts/commands, ribbon commands and context-menu actions;
- dialogs, confirmation views, notices, inline messages, progress indicators and empty/error surfaces.

Не предполагать, что все action records должны быть видимыми одновременно. У каждого record определить: где он появляется, при каких conditions доступен, почему скрыт/disabled, как пользователь до него доходит, либо почему он intentionally unavailable.

**Нельзя объявлять контроль проверенным только потому, что его label присутствует в DOM.**

---

## 7. Обязательная сквозная проверка каждой кнопки/действия

На каждый interactive control выполнить и зафиксировать применимые проверки:

1. **Reachability:** пользователь действительно может дойти до экрана и control; не только вызвать dispatcher в тесте.
2. **Correct target:** нажатие вызывает именно ожидаемый Action ID/команду, без перепутанных соседних handlers.
3. **Input:** корректное значение, пустое, пробелы, boundary, malformed, oversized, duplicate, stale and wrong-kind inputs.
4. **Preconditions:** без выбора, с одним объектом, несколькими, неподходящим типом, hidden/trashed object, unavailable storage, insufficient stage/capability.
5. **State transition:** нажатие меняет ожидаемое состояние, а повторное нажатие ведёт к корректному идемпотентному/alternate результату.
6. **Persistence:** после operation → authoritative readback/reload результат соответствует UI; нельзя принимать optimistic UI как durable proof.
7. **Feedback:** результат показан на экране и доступен assistive technology; сообщение соответствует реальному outcome.
8. **Navigation:** после действия экран/selection/focus/scroll context остаётся корректным.
9. **Cancel:** Escape/Cancel/close/file-picker cancel/operation cancel не выполняют неявную мутацию.
10. **Failure:** storage/validator/adapter rejection отображается честно; нет silent catch, false success и потерянного состояния.
11. **Concurrency:** double-click, rapid repeat, stale request, overlapping async calls, simultaneous edits и in-flight state не создают дубликаты/повреждение.
12. **Recovery:** после partial/failure/outcome-unknown пользователь понимает фактическое состояние и безопасный следующий шаг.
13. **Lifecycle:** закрытие view/modal/editor, disable/re-enable plugin не оставляет слушателей/мутирующих callback/залипших progress state.
14. **Keyboard/touch:** control работает через предусмотренный input method; focus visible и target не перекрыт.
15. **Localization:** все сообщения, labels, descriptions, accessible names и placeholders согласованы и по-русски.

Для destructive/mass/import/restore actions обязательны отдельные тесты confirmation, cancel, exact affected item set, persisted effect, rollback/recovery and truthful final report.

---

## 8. Диалоги, всплывающие панели, уведомления и сообщения

Это отдельный обязательный аудит, потому что наличие правильного handler не доказывает правильное сообщение пользователю.

### 8.1. Полный message inventory

Собрать все пользовательские строки и message keys из:
- action-visual-metadata.ts;
- action-interaction-policy.ts;
- canonical-registry.ts;
- i18n-ru.ts;
- inline messages, Notice, Modal, prompts, confirmation components;
- Navigation renderer and Settings/editor/persistence flows.

Для каждой строки/key проверить:
- существует ли RU value;
- она реально отображается нужному событию;
- нет ли missing/unused/duplicate/wrong-key mapping;
- нет ли сырого exception, debug text, stack trace, internal ID или английского placeholder;
- текст честно соответствует success/warning/failure/partial/cancelled/outcome-unknown;
- есть ли конкретное действие, если пользователь должен исправить проблему;
- корректно ли отображается count/items/category/type/filename без утечки данных;
- не заявляется ли успех до завершения durable operation/readback.

### 8.2. Dialog / confirmation / modal

Для каждого диалога проверить:
- корректный title, description and explicit primary/secondary action;
- опасное действие не подтверждается случайным Enter на default focus;
- корректный initial focus, focus containment и focus return;
- Escape/backdrop/close ведут к согласованной отмене;
- Tab/Shift+Tab не теряют фокус;
- длинный текст/ошибка/список прокручивается;
- Dialog не обрезается в compact viewport и enlarged text;
- repeated open/close не дублирует содержимое/listeners;
- Confirm нажимается один раз и имеет in-flight guard;
- cancel никогда не выполняет действие частично без явного контракта;
- все affected items and consequences понятны до commit.

### 8.3. Notices / toasts / inline status / progress

Для каждого типа feedback проверить:
- появился ли он после реального завершения действия;
- текст и severity соответствуют outcome;
- screen reader получает announcement без необоснованного переноса focus;
- message не перекрывает Navigation Bar, FAB/важные controls, focused control или dialog primary actions;
- сообщение не исчезает раньше, чем его можно прочитать; важная ошибка не auto-dismiss без доступного способа повторно увидеть;
- частые повторные сообщения не создают spam;
- progress показывает корректный этап/количество, не маскируя финал;
- partial success показывает succeeded/failed/skipped counts и items;
- неизвестный outcome не выглядит как success;
- после закрытия message фокус и текущая задача пользователя сохраняются.

### 8.4. Confirmation / undo / retry / cancel matrix

На каждый из 121 Action ID заполнить реальное решение:
- confirmation required / conditional / never + почему;
- фактический gate в handler;
- undo type and snapshot/revision precondition;
- retry safety/idempotency and reconciliation;
- cancel support and safe cancellation boundary;
- user-visible final outcome;
- test proving the behavior.

Не считать confirm-title доказательством confirmation gate. Не считать общий retry = not-declared завершённой policy. Не добавлять retry всем подряд: retry допускается только после reconciliation и доказательства идемпотентности/безопасности.

---

## 9. Accessibility, input methods and responsive audit

Провести структурный accessibility audit всего UI по официальным стандартам и Obsidian/Android host guidance.

Проверить:
1. Semantic HTML roles, accessible names, form labels, descriptions and state properties.
2. Keyboard-only operation: Tab, Shift+Tab, Enter, Space, Escape, arrows, Home/End там, где pattern этого требует.
3. Focus visible, focus order, no hidden focused element, focus restore after dialog/menu/action.
4. Screen-reader announcement of status changes; errors связаны с полем; state toggles announce pressed/expanded/selected.
5. Color contrast for text, icons, outlines, focus, borders and states; нельзя передавать смысл только цветом.
6. Touch targets: Android host guidance ориентируется на 48×48 dp; WCAG 2.2 AA Target Size Minimum — 24×24 CSS px с конкретными исключениями. Это разные единицы и разные критерии — не подменять dp CSS px и не заявлять соответствие только по min-height: 48px.
7. Compact/medium/expanded, узкий экран, широкий экран, landscape, safe areas, enlarged text, zoom, long localized labels and long lists.
8. Scroll behavior, sticky bars, bottom navigation, sheets, overlays and notifications не закрывают focused/important controls.
9. Reduced motion and animation restraint.
10. High contrast/forced colors where supported; icons должны оставаться различимы.
11. Touch alternatives for hover-only features; no accidental double activation.
12. Accessibility tree: icons are decorative unless meaningful; accessible label matches visible label; no duplicate/conflicting names.

**Не объявлять полноценный TalkBack/keyboard host QA выполненным**, если проверка была только в jsdom/mock. Разделять structural automated evidence и real host result. Ранее owner-waived physical Android/Desktop checks остаются NOT VERIFIED / OWNER-WAIVED / NON-BLOCKING, пока владелец не меняет этот scope; они не должны блокировать остальные автоматизируемые задачи.

---

## 10. Современная стратегия тестирования — реальные действия, не проверки наличия текста

Сначала изучить существующие test tools и текущую docs/testing/strategy.md. Использовать максимум из имеющейся инфраструктуры. Новые зависимости добавлять только после сравнения с текущими инструментами и измеримого обоснования.

### Уровни

**A. Unit / domain**
- чистые state transitions, validators, use cases, query/cursor/sort/filter, policies, persistence invariants, migration, archive safety.

**B. Component / DOM interaction**
- создавать реальный компонент/renderer с контролируемыми services;
- находить элементы по accessible role/name/label, а не только CSS selector/text substring;
- вызывать настоящий click/input/change/keyboard path;
- проверять DOM changes, focus, disabled/hidden states, validation, inline status;
- проверять lifecycle cleanup после teardown.

**C. Integration**
- UI → dispatcher → use case → in-memory/test repository → durable adapter fixture → reload/readback;
- fake Obsidian host API только на platform boundary, с контрактами реального API;
- применять deterministic clocks, deferred promises, failure injection, concurrent writes.

**D. Full user workflows / scenarios**
- начинать от UI entrypoint и проходить цепочку через реальные event handlers, не вызывая dispatcher вручную вместо UI;
- длинные последовательности с несколькими экранами и возвратами;
- сверять persisted state, history, feedback and final DOM after every step;
- негативные/отменённые/прерываемые/частично завершённые цепочки.

**E. Visual / viewport regression**
- проверять реальные production styles и renderer в доступном browser-like layout test;
- использовать screenshots/visual snapshots для ключевых экраны compact/medium/expanded и критических dialogs/menus/preview;
- не заменять functional tests screenshot tests;
- если нужен browser runner (например, Playwright), сначала изучить текущие dependencies/CI и выбрать минимальный поддерживаемый вариант. Не добавлять тяжёлую инфраструктуру без пользы.

**F. Static/security/package**
- TypeScript, ESLint, Prettier, schema, bundle inspection, dependency audit, path/security fuzz fixtures, ZIP interoperability and reproducibility.

### Минимальные требования к качеству теста

- Не тестировать только вызов handler или dispatcher.dispatch там, где требование относится к реальной UI-кнопке.
- Не считать DOM presence/CSS substring unit test достаточным evidence.
- Не mock-ать то самое поведение, которое проверяется.
- Не ослаблять тесты ради green CI.
- Для критического data mutation тестировать durable reload/readback.
- Для invalid/failure paths проверять, что mutation НЕ произошла.
- Для async path проверять loading/disabled/in-flight/complete/failure/cancel.
- Для bulk path проверять per-item outcomes и kind isolation.
- Для notifications проверять реальное отображение и доступную announcement semantics.
- Каждая новая bug fix сопровождается regression test, воспроизводящим defect до исправления.

---

## 11. Интернет-исследование и инженерный выбор

Перед выбором новых patterns/libraries/approaches изучить официальные актуальные источники. Применять рекомендации с учётом Obsidian DOM/API, а не механически копировать web-app pattern.

Базовая reference list (проверить свежесть и применимость на момент работы):

### W3C / accessibility

- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- Target Size Minimum 2.5.8: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum
- Focus Not Obscured Minimum 2.4.11: https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum
- Status Messages 4.1.3: https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html
- WAI-ARIA Button Pattern: https://www.w3.org/WAI/ARIA/apg/patterns/button/
- WAI-ARIA Dialog (Modal) Pattern: https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/
- WAI-ARIA Menu Button Pattern: https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/
- WAI-ARIA Toolbar Pattern: https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/
- WAI-ARIA Alert Pattern: https://www.w3.org/WAI/ARIA/apg/patterns/alert/

### Android

- Android accessibility for Views: https://developer.android.com/guide/topics/ui/accessibility/views/apps-views
- Android accessibility principles: найти актуальную страницу из официальной Android Developers документации и зафиксировать версию/дату.

Не смешивать 48dp рекомендацию Android и 24 CSS px критерий WCAG. Выбрать безопасные targets/spacing, сохранить утверждённые density варианты и зафиксировать измерения.

### Obsidian

- Official developer docs: https://docs.obsidian.md/
- Plugin lifecycle management: https://docs.obsidian.md/plugins/guides/lifecycle-management
- Plugin guidelines: https://docs.obsidian.md/plugins/releasing/guidelines
- Mobile development/self-critique checklist: https://docs.obsidian.md/oo/plugin
- Build a plugin: https://docs.obsidian.md/Plugins/Getting%20started/Build%20a%20plugin

Проверить текущие lifecycle, Modal, Notice, command, platform and mobile API contracts; не предполагать, что generic browser behavior автоматически совпадает с Obsidian host behavior.

### Testing

- Testing Library query priority: https://testing-library.com/docs/queries/about/
- Testing Library guiding principles: https://testing-library.com/docs/guiding-principles/
- Vitest documentation: https://vitest.dev/guide/
- Если предлагается Playwright или другая browser automation — использовать официальную документацию и показать, какую дыру существующего test pyramid она закрывает.

### Research output

Для каждого существенного решения создать строку в Decision Research Log:
- проблема/требование;
- current implementation;
- source references и дата доступа;
- 2+ реальные альтернативы;
- trade-offs: reliability, accessibility, mobile compatibility, complexity, maintenance, performance, dependency footprint, testability;
- выбранный вариант и почему;
- migration/data compatibility;
- ADR или change record;
- test evidence.

Предпочтение — существующие поддерживаемые API, типизированные контракты, shared reusable components, isolated adapters, explicit state machines и простые расширяемые policies. Не добавлять универсальный framework там, где достаточно нескольких typed functions.

---

## 12. Приоритеты и execution packages

Работать по dependency-aware READY queue. Нельзя выполнять косметику в ущерб P0 persistence/security/false-success.

### Package A — Fresh intake / baseline
- Fetch branch, PR, base, current files, latest CI/Package, artifact and diffs.
- Read prior checkpoint and all required source documents.
- Compare all commits after previous HEAD; inspect new tests and actual implementation changes.
- Reconcile old 104/120 snapshot, 121/121 handler-presence test and all residuals.
- Create current atomic requirements inventory and findings register.

### Package B — Stage 1–4 technical conformance
- Revalidate architecture, semantic catalog, Effects, Render Plan, Palette/Background, CSS safety and Callout/contrast.
- Close confirmed READY P0/P1 defects and add direct regressions.
- Preserve owner-approved ADR boundaries.

### Package C — Stage 5 product/action contract
- Audit every inventory, flow, wireframe, product decision, component/command and 121 Action Record.
- Reconcile canonical registry, feedback profiles, visual metadata, interaction policy, RU keys, outcomes and capability rules.
- Build one-row-per-action action/UX evidence.

### Package D — Stage 6 UI and Gallery end-to-end
- Inventory every screen/control/menu/dialog/notice.
- Complete DOM/component and scenario tests through actual UI entrypoints.
- Fix Gallery, albums/categories, cards, covers, sort/filter/search/paging, preview, editor, selection/bulk, activity/settings.
- Verify Palette/Background feature parity and responsive/accessibility states.

### Package E — Stage 7 durable exchange and recovery
- Verify every import/export/backup/restore/ZIP/JSON/file-picker action through full UI and persistence pipeline.
- Close safety, failure, cancel, idempotency, partial result, readback, rollback and recovery gaps.
- Audit data migration, version snapshots, Activity, Undo/Redo, Trash and preferences.

### Package F — Cross-stage end-to-end integration
- Stage 2 Semantic roles → Stage 4 renderers → Stage 5 design → Stage 6 UI → Stage 7 persisted content.
- Palette and Background remain independent through all paths.
- Gallery Preview/Editor/Apply/Unapply/Save/Save-copy/Undo/Redo/Restore maintain state and no-mutation semantics.
- All 121 action flows map to actual visible or explicitly unavailable UI behavior.
- All messages/outcomes are localized and truthful.

### Package G — Hardening / CI / package
- Security/fault injection, interoperability, regression and lifecycle suite.
- Run full project check, tests, build, schema validation and package validation.
- CI and Package must pass on one identical exact final HEAD.
- Read raw runner logs and artifact, not only green badge.
- Inspect manifest, dist inventory, reproducibility, SHA256, ZIP and all file contents.
- Do not carry test totals or successful runs from a parent SHA.

### Package H — Publish / recursive re-audit
- Publish all reports and evidence ledgers to MyFajr/TZ.
- Read back every published document by GitHub.
- Re-scan all primary sources and compare with matrix.
- If READY items remain, immediately start the next package.
- If work is interrupted, publish checkpoint and precise next executable task.

---

## 13. Findings and severity

Каждый defect — отдельный finding:
- unique ID, stage/substage and source clause;
- severity P0/P1/P2/P3;
- expected vs actual;
- exact reproduction steps;
- affected screen/control/Action ID/data;
- source file/symbol and root cause;
- risk/impact;
- proposed options and selected fix;
- regression test;
- exact commit SHA + CI/Package evidence;
- disposition/status.

Priority:
- **P0:** data loss/corruption, security boundary bypass, unsafe restore/import, false success after failed durable write, severe destructive unintended action.
- **P1:** core required workflow unusable, major UI dead path, incorrect action/capability, incorrect confirmation, broken editor/apply/save/import/export, severe accessibility failure on primary flows.
- **P2:** important state/feedback/localization/edge-case or consistency issue; partial behavior.
- **P3:** polish, clarity, minor layout, non-critical docs.

Finding можно закрыть только после regression test на defect path, retest на exact new SHA и readback evidence. OWNER-WAIVED не равно технически PASS; объяснить что именно waived и почему.

---

## 14. UX/product decision rubric: что оставить, изменить, добавить или убрать

Для каждого важного спорного предложения:
1. Что требует исходная спецификация?
2. Что реализовано в live source?
3. Как это сейчас видит и использует человек?
4. Где расхождение и какое доказательство?
5. Какие варианты решения есть?
6. Какой вариант проще расширять/изменять без нарушения существующих данных и API?
7. Как он влияет на Android/Desktop, accessibility, performance, localization, testability and future schema?
8. Как мигрировать старые данные/настройки без потерь?
9. Что нужно тестировать?
10. Решение: KEEP, FIX, ADD, REMOVE/HIDE, REPLACE, DEFER, OWNER DECISION.

Не переписывать существующее только потому, что есть более модный способ. Выбирать решение с минимальным риском, ясной ответственностью, typed boundaries и доказуемой behavior. Изменения пользовательского смысла/формата данных/семантических правил требуют owner decision; технические исправления в пределах контракта — выполнять самостоятельно.

---

## 15. Канонические GitHub deliverables

Поддерживать/создать отчётные файлы в MyFajr/TZ. Если соответствующий актуальный файл уже существует — обновить его append-only вместо дублирования.

Обязательные deliverables:

1. 2ESDS/EXECUTION_REPORTS/STAGE_1_7_FULL_UI_INTERACTION_AUDIT_REPORT_2026-12-10.md — полный подробный отчёт по Stage 1–7: что было, что реализовано, что осталось, source-by-source анализ, проверка всех UI flows, решение по каждому finding.
2. 2ESDS/INTEGRATION_AUDIT/STAGE_1_7_FULL_ATOMIC_TRACEABILITY_MATRIX_2026-12-10.md — полная атомарная матрица, один ряд на каждый пункт.
3. 2ESDS/INTEGRATION_AUDIT/STAGE_1_7_UI_INTERACTION_REGISTER_2026-12-10.md — каждый видимый control, action, dialog, notice, state and behavior.
4. 2ESDS/INTEGRATION_AUDIT/STAGE_1_7_ACTION_121_BEHAVIOR_MATRIX_2026-12-10.md — все canonical actions с UI placement, availability, handler, use case, persistence, outcome, confirmation, undo, retry, cancel and tests.
5. 2ESDS/INTEGRATION_AUDIT/STAGE_1_7_ACCESSIBILITY_AND_FEEDBACK_AUDIT_2026-12-10.md — focus, keyboard, touch, accessible names, dialogs, notices, status announcements, WCAG/Android findings.
6. 2ESDS/INTEGRATION_AUDIT/STAGE_1_7_TEST_SCENARIO_MATRIX_2026-12-10.md — positive/negative/boundary/multi-step/concurrency/fault-injection scenarios and exact test mappings.
7. 2ESDS/INTEGRATION_AUDIT/STAGE_1_7_DECISION_RESEARCH_LOG_2026-12-10.md — web research, alternatives, ADR decisions, proposals and owner-only questions.
8. 2ESDS/INTEGRATION_AUDIT/STAGE_1_7_FINDINGS_REGISTER_2026-12-10.md — verified defects, severity, fix and closure evidence.
9. 2ESDS/EXECUTION_REPORTS/STAGE_1_7_GALLERY_RECURSIVE_PROGRESS_2026-12-10.md — rolling progress, READY queue, blockers and exact next action.
10. 2ESDS/EXECUTION_REPORTS/STAGE_1_7_FULL_AUDIT_INDEX_2026-12-10.md — short index with links to all deliverables, latest SHA, CI/Package, final package and residuals.
11. Update canonical HANDOFF append-only with latest exact state, all published links, latest commit, CI/Package/test count/artifact info, open findings and resume point.
12. Update PR #28 description with current evidence and honest remaining work.

All reports must link to exact source files, commits, tests, CI runs and relevant research. Never report a test as PASS if it was not run on the cited SHA.

---

## 16. Completion gates

Task technically complete only when ALL are true:

1. Every atomic Stage 1–7 requirement is in the complete matrix with a valid status and evidence.
2. Every stage has a current per-stage verdict and all partial/missing/broken residuals are explained.
3. Every canonical Action ID (current live count must be recomputed; expected current registry is 121) is traced through registry → actual UI availability/entrypoint → handler → use case → data/repository → result/feedback → tests. An intentionally hidden/unavailable action must have a contract reason and test.
4. Every visible button/control/command/menu item/dialog/notice has an explicit behavior and test evidence.
5. All important user workflows have UI-origin integration/scenario tests, including cancel/failure/partial/conflict/reload.
6. No enabled fake-success path, dead control or misleading message remains.
7. Destructive actions, backups, restores, imports, exports and bulk mutations have tested confirmations, cancel, safe boundaries and persistence/recovery.
8. No P0/P1 finding remains open. P2/P3 must be closed or explicitly accepted/deferred with reason and impact.
9. All schema, architecture, accessibility and design residuals are closed or precisely classified.
10. All code modifications pass full CI; package workflow passes on the same exact SHA.
11. Raw CI and Package logs confirm all required steps completed; skipped/cancelled/action_required/partial runs are not PASS.
12. Installable package is reproducible and integrity-verified. Record exact package blob, checksum and Actions artifact where available.
13. Reports and HANDOFF are published and readback-verified.
14. PR description is current. PR remains open until merge conditions are independently satisfied.
15. No claim is made that physical Android/Desktop Obsidian runtime was tested unless it actually was. Under current owner scope, host/device checks remain waived/non-blocking and NOT VERIFIED.
16. No unapproved Stage 8 work, release or tag.

### Merge rule

Merge PR #28 only if:
- exact-SHA CI SUCCESS and Package SUCCESS;
- full required traceability and all mandatory action/UX paths verified;
- all P0/P1 findings closed;
- diff and security/data/schema migrations reviewed;
- no unresolved owner-only product decision affects correctness;
- PR base is still delivery/android-installable;
- post-merge verification can be run and recorded.

If any condition is false, keep PR OPEN and continue available work. Never merge merely because GitHub reports mergeable/clean.

---

## 17. Autonomous recursion and stopping rule

After each logical commit:
1. Re-fetch the live branch SHA.
2. Run the smallest relevant regression tests.
3. Update matrix/findings/progress.
4. Re-run full CI + Package whenever the product branch changed, on the same exact SHA.
5. Read logs and confirm test totals.
6. Re-scan READY queue.
7. Pick next highest-priority independent task.
8. Continue without waiting for another user prompt.

Stop only when:
- there is no useful in-scope READY work; or
- a genuine external blocker prevents every remaining task.

If one item is blocked, do not stop independent work. Record exact blocker, proof and the next executable action. Do not claim background work or promise to continue later.

---

## 18. Как отвечать владельцу

Владелец не хочет длинный технический отчёт в чате Grok.

**В ответном сообщении Grok не публиковать подробности, длинный summary, logs или повтор текста задания.** Сначала опубликовать подробные материалы и checkpoint на GitHub, прочитать их обратно, затем вернуть только короткий набор прямых GitHub-ссылок:

1. Главная ссылка на STAGE_1_7_FULL_AUDIT_INDEX_2026-12-10.md — это основной entrypoint и ссылка на все результаты.
2. Ссылка на rolling progress / точный resume point, если работа остановлена по лимиту.
3. Ссылка на PR #28.
4. Ссылка на exact-SHA CI и Package.
5. Ссылка на verified installable package/artifact, если доступна.

Основной index должен содержать все остальные ссылки; владелец открывает его и сразу видит полный результат. Если платформа Grok поддерживает copy-link action/button — дать кнопку копирования ссылки на index. Если не поддерживает, выдать саму прямую ссылку отдельной строкой. Не имитировать кнопку, если платформы её нет.

**Не писать «готово», пока gate §16 не выполнен.** Если лимит прерывает работу, ответ должен содержать ссылку на checkpoint и ссылку на текущий READY backlog; не выдавать незавершённое за финальную приёмку.


---

## 19. Проверенные официальные research references — preflight 2026-12-10

Эти источники были открыты/проверены при подготовке задания. Исполнитель должен повторно проверить актуальность на дату своего исследования, прочитать нужные разделы полностью и записать применённые критерии в Decision Research Log. Ссылка сама по себе не доказывает соответствие плагина.

### W3C / WCAG 2.2 / WAI-ARIA

- [WCAG 2.2 Recommendation](https://www.w3.org/TR/WCAG22/) — нормативная основа, уровни A/AA/AAA и success criteria.
- [SC 2.5.8 Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) — минимум 24×24 CSS px либо выполнение одной из конкретных spacing/equivalent/inline/user-agent/essential exceptions. Это не требование Android dp. Проверять геометрию реальных hit targets и расстояние между соседними элементами.
- [SC 2.4.11 Focus Not Obscured (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum) — focused control не должен быть полностью скрыт контентом, созданным автором.
- [SC 4.1.3 Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) — результат действия, waiting/progress/error должен быть программно определяемым и объявляться assistive technology без принудительного переноса focus.
- [WAI-ARIA Dialog (Modal) Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) — focus enters dialog, Tab/Shift+Tab stay inside, Escape closes as appropriate, focus returns to invoker/logical target; aria-modal only where background is actually inert.
- [WAI-ARIA Button Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/button/), [Menu Button Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/), [Toolbar Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/), [Alert Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/alert/).

### Android touch and accessibility

- [Android Developers — Make apps more accessible](https://developer.android.com/guide/topics/ui/accessibility/apps) — Android guidance recommends touch targets at least 48×48 dp.
- Treat 48 dp as Android touch-target design guidance and WCAG 24 CSS px as a separate conformance threshold. Do not compare raw numbers or units. A CSS pixel is not a hardware pixel and dp is density-independent platform sizing. Evaluate actual target bounding boxes and spacing in the Obsidian mobile webview context.

### Obsidian plugin resource lifecycle

- [Obsidian Developer Documentation — Manage plugin lifecycle](https://docs.obsidian.md/plugins/guides/lifecycle-management) — use Component/Plugin lifecycle ownership; register Obsidian events, DOM events and intervals through lifecycle-aware APIs; explicitly clean up global listeners and resources which are not auto-managed. Verify every resource created by the plugin has a disposal owner.
- [Obsidian Plugin Guidelines](https://docs.obsidian.md/plugins/releasing/guidelines) — recheck current compatibility/release constraints, without starting a release unless separately authorized.

### User-centric testing / browser verification

- [Testing Library — About Queries](https://testing-library.com/docs/queries/about/) — prefer queries users/assistive technology can perceive; getByRole with accessible name is the primary query preference, getByLabelText for form fields. CSS selectors/test IDs are secondary when role/name cannot represent the target.
- [Testing Library — Guiding Principles](https://testing-library.com/docs/guiding-principles/) — tests should resemble how software is used.
- [Vitest — Browser Mode](https://vitest.dev/guide/browser/) and [Browser Component Testing](https://main.vitest.dev/guide/browser/component-testing) — real browser execution can test actual DOM APIs, event handling, layout, focus and browser behavior that jsdom-like DOM simulations do not prove. This is a candidate evaluation, **not an instruction to add Playwright/Vitest Browser Mode blindly**. First measure which critical gaps remain with the current harness, inspect CI/browser installation constraints, then compare the smallest supported setup against existing tests. Add a browser runner only if it materially increases evidence quality without disproportionate maintenance/dependency cost.

### Applied implications for this project

1. Test visible controls with role/name/label queries wherever semantically valid; avoid relying exclusively on text snippets, CSS selectors, or dispatcher invocation.
2. Dialog tests must include focus placement/trap/restore and truthful cancellation; only mark a dialog modal if background interaction is actually blocked.
3. Notices/toasts/progress/error messages must be user-visible and programmatically announced without stealing focus; test content, severity, timing and state transition.
4. Plugin lifecycle tests must include repeated mount/open/close/disable/re-enable and assert there are no remaining global listeners, timers, event subscriptions, stale callbacks or duplicate registrations.
5. Keep jsdom unit tests for fast state/logic checks, then add a browser-level layer only for the gaps that require real layout, focus or browser event behavior. Browser-mode tests still do not replace Obsidian host runtime tests.
6. Maintain explicit status boundaries: source proof, DOM simulation, real browser rendering, Obsidian Desktop host, and Obsidian Android host are different evidence levels. Never promote one to another.

These references were verified during task preparation on 2026-12-10; research timestamps and findings must be revalidated by the executor before adoption in code.
