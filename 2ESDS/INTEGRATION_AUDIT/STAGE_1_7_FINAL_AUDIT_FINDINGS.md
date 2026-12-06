# 2ESDS — отдельный реестр findings итогового аудита Stage 1–7

**Статус:** ВЫПОЛНЕНО 2026-12-06 — свежий read-only аудит по заданию 24.  
**Задание:** [Stage 7 residual closure + Stage 1–7 final audit](../STAGE_7/24_STAGE_7_FINAL_RECURSIVE_CLOSURE_AND_STAGES_1_7_AUDIT.md).  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Начальный baseline Task 24 (исторический, superseded Task 27):** `feature/stage-7-persistence` @ `a107757755cea4372f4628e0ad33f0e70cb661e5`  
**Точный CI начального baseline:** [run 47661049397 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47661049397) (42 test files / 290 tests); актуальная Task 27 база — `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd`, run `47667183262` SUCCESS (42 / 293).  
**Документация:** https://github.com/MyFajr/TZ

> Этот файл — реестр конкретных проверяемых дефектов. Он не заменяет полный recursive report и CURRENT_CONTEXT. Исторические findings из предыдущих аудитов переносились только после повторной проверки на текущем HEAD.

## Правила ведения

- Один дефект — одна запись с уникальным ID: AUD-001, AUD-002 и далее.
- Вносить findings по всем Stage 1–7.
- Для каждого finding указывать severity, stage/sub-stage, критерий, expected vs actual, воспроизводимые шаги, source path/symbol/Action ID, доказательство, влияние, предлагаемое исправление/блокер и статус.
- Stage 7 findings исправлять в рамках разрешённой Stage 7 работы и связывать с commit/test/CI.
- Stage 1–6 findings фиксировать, но код не менять в рамках текущего задания.
- Runtime/device/performance факты без прямого измерения отмечать NOT VERIFIED / NOT MEASURED.
- Исторические findings повторно проверить на текущем HEAD; не переносить старые статусы как актуальные.
- Не удалять закрытые записи: обновлять статус и добавлять evidence trail.

## Severity

- **P0** — потеря/повреждение данных, security breach, невозможность восстановления.
- **P1** — критический основной сценарий или нарушение обязательного архитектурного/продуктового контракта.
- **P2** — существенный функциональный дефект, некорректный результат или деградация пользовательского сценария.
- **P3** — minor defect, accessibility/documentation/usability issue без P0–P2 impact.

## Итог аудита Stage 1–7 (readback на `a107757`, CI #595)

- **Stage 1 — Foundation: PASS (на доступном уровне).** Modular monolith границы соблюдены: `src/core` не содержит импортов Obsidian/DOM/Node/storage (проверено grep по `src/core`: 0 совпадений `from "obsidian"`, 0 совпадений `node:`/`fs`). Scripts: `check` = typecheck + lint + format:check + test + build, локально PASS на exact HEAD. Запрещённых runtime-зависимостей нет; lockfile/зависимости не менялись.
- **Stage 2 — Semantic Classes: PASS.** `src/core/semantic-classes/ids.ts`: ровно 30 Semantic ID (тест `tests/unit/semantic-classes/catalog.test.ts:43` — `toHaveLength(30)`, уникальность). 5 смысловых групп (`groups.ts`, тест-pinned). Матрица статусов воспроизведена из исходников: 32 allowed, 12 disallowed, 39 contextual, остальные 352 пары UNDECIDED (435 unordered pairs; тест `combination-rules.test.ts:35` — «approved distribution», `pairCount === 435`). UNDECIDED автоматически не повышаются.
- **Stage 3 — Effects / ADR-002: PASS (в пределах принятых ADR).** `docs/architecture/decisions/002-semantic-markup-format.md` остаётся PROPOSED. Вхождения `:::` в `src/`: 0. Production parser, новый note syntax и полные CM6 semantic decorations отсутствуют.
- **Stage 4 — Rendering Engine: PASS (unit/integration уровень).** Независимые Palette/Background engines, validators, Render Plan Builder, StylingController покрыты тестами (`render-plan.test.ts`, `styling-controller.test.ts`, `engines-and-session.test.ts`). Фонов ячеек/строк/колонок таблиц не добавлено; глобальных theme overrides нет. Desktop/Android rendering runtime — NOT VERIFIED (HOST-ONLY, см. AUD-003).
- **Stage 5 — UX/UI контракты: PASS (по действующей спецификации).** Действующая спецификация Stage 5–7 в TZ; separate surface-specific capabilities и G-11-C сохранены (independent set/clear Palette/Background render-plan/session, см. checkpoint 9.75/9.76). Owner decisions не перекрывались.
- **Stage 6 — UI implementation: PASS с оговоркой (см. AUD-001).** Покрытие action-обработчиков тестами (`tests/unit/stage6-handler-coverage.test.ts`, `action-registry.test.ts`, `action-dispatcher.test.ts`, `stage7-handler-wiring.test.ts`); no-op success-обработчики не обнаружены на текущей линии. UI обновляется только после подтверждённого durable outcome (integration-тесты `stage7-editor-save`, `stage7-package-actions`). Оговорка: линия `feature/stage-6-2-to-6-6` не влита в Stage 7 (AUD-001).
- **Stage 7 — Data/persistence/exchange: технически закрыт на уровне исходников (см. recursive report), owner acceptance PENDING.** Все блокеры из [GROK_STAGE_7_FULL_AUDIT_2026-12-06.md](../STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_FULL_AUDIT_2026-12-06.md), проверяемые вне устройства, закрыты: schema v2 (preferences, TrashRecord, provenance, contentHash, lastUsedAt), SHA-256, envelope v2 generation CAS + readback + rollback, backup-before-migration (`migrationBackup`), ZIP STORE/DEFLATE с бюджетами 50/150/16/32 MiB / 10 000 / depth 3, journaled import/restore с двухфазным восстановлением. Остаточные пункты — только HOST-ONLY/NOT MEASURED (AUD-002, AUD-003) и интеграционный drift (AUD-001).

Сводный вердикт: скрытых за зелёным CI дефектов не обнаружено; открытые пункты явным образом перечислены ниже. Stage 8 — NOT STARTED / OUT OF SCOPE. PR/merge/release не выполнялись.

---

## Findings

### AUD-001 — Интеграционный drift: линия Stage 6.2–6.6 не входит в ветку Stage 7

- **Stage / sub-stage:** Cross-stage integration (Stage 6 → Stage 7 base).
- **Severity:** P2
- **Status:** OPEN (вне разрешённой области: слияние веток в этом задании запрещено)
- **Requirement / specification reference:** Задание 24, §6 «Cross-stage integration»: «Проверить актуальные branch divergence, PR state, CI mapping и интеграционные конфликты».
- **Expected behavior:** Ветка Stage 7 содержит актуальную линию исправлений Stage 6.2–6.6 (`feature/stage-6-2-to-6-6`).
- **Actual behavior:** `git merge-base --is-ancestor 2888ae6aaced3951610e2d3c97d14f47f6fa6dfa HEAD` → не предок. Коммит `2888ae6` («fix(stage-6.4): avoid false success for empty action results») отсутствует в истории `feature/stage-7-persistence`.
- **Reproduction steps:** `git fetch origin feature/stage-6-2-to-6-6 && git merge-base --is-ancestor 2888ae6aaced3951610e2d3c97d14f47f6fa6dfa a107757755cea4372f4628e0ad33f0e70cb661e5; echo $?` → не 0.
- **Source location:** репозиторий MyFajr/2esds, ветки `feature/stage-7-persistence` @ `a107757` и `feature/stage-6-2-to-6-6` @ `2888ae6`.
- **Evidence:** команды выше, выполнены 2026-12-06 в локальном клоне; readback веток через GitHub API.
- **Impact:** фиксы Stage 6.2–6.6 (в т.ч. защита от ложного успеха пустых action-результатов) не гарантированы в Stage 7 линии до интеграции веток; потенциальное расхождение поведения action-слоя.
- **Suggested fix / owner decision:** отдельное решение владельца о rebase/merge Stage 6 линии в Stage 7 (или обратной интеграции) вне этого задания; автоматическое слияние запрещено заданием 24.
- **Dependencies / blocker:** owner decision; текущее задание — read-only для Stage 1–6.
- **Fix commit / regression test / exact CI:** N/A (не исправлялось намеренно).

### AUD-002 — Runtime QA Desktop/Android не выполнялась (file picker/download, nested ZIP, backup restore, external-change)

- **Stage / sub-stage:** Stage 7.5, 7.6; Stage 4/6 runtime behavior.
- **Severity:** P2
- **Status:** HOST-ONLY / NOT VERIFIED
- **Requirement / specification reference:** Каноническая спецификация Stage 5–7 (Part VII), задание 24 §7.5 «Host boundary».
- **Expected behavior:** Реальные потоки Obsidian Desktop/Android (file picker, download, восстановление после прерываний, обработка внешнего изменения настроек) подтверждены на устройстве.
- **Actual behavior:** Проверены только mocked file bridge и unit/integration тесты в CI. Реальная device QA не предоставлена.
- **Reproduction steps:** N/A — требует устройства владельца.
- **Source location:** `src/platform/obsidian/persistence/package-file-io.ts` и хост-адаптеры.
- **Evidence:** NOT AVAILABLE (нет отчёта об устройстве); mocked-тесты: `tests/integration/stage7-package-actions.test.ts`, `tests/unit/persistence/startup-recovery.test.ts`.
- **Impact:** невозможно заявлять runtime acceptance Stage 7.
- **Suggested fix / owner decision:** владелец выполняет runtime QA на Desktop и Android; результат фиксируется в CURRENT_CONTEXT.
- **Dependencies / blocker:** физическое устройство/хост владельца.
- **Fix commit / regression test / exact CI:** N/A.

### AUD-003 — Android heap/performance не измерялись; ZIP-бюджеты являются байтовыми потолками кода, а не бенчмарком устройства

- **Stage / sub-stage:** Stage 7.5 (bounded processing), Stage 4 runtime performance.
- **Severity:** P3
- **Status:** NOT MEASURED
- **Requirement / specification reference:** Каноническая спецификация Stage 5–7 §33/§37; задание 24 §7.5 «Bounded processing»; уточнение в commit `a107757` «docs(stage-7): clarify ZIP raw-buffer and heap measurement limits».
- **Expected behavior:** Измеренные показатели памяти/CPU на целевом Android-устройстве.
- **Actual behavior:** Код-enforced потолки (50 MiB на архив, 150 MiB суммарно, 16 MiB на entry, 32 MiB retained nested payload, 10 000 entries, depth 3) покрыты тестами; измерений JavaScript-heap Android нет.
- **Reproduction steps:** N/A — требует инструментария на устройстве.
- **Source location:** `src/features/persistence/zip-container.ts:15-20`.
- **Evidence:** тесты `tests/unit/persistence/zip-container.test.ts`; измерения NOT AVAILABLE.
- **Impact:** производительность/память на реальном устройстве не подтверждены.
- **Suggested fix / owner decision:** измерение на устройстве владельцем; до этого статус NOT MEASURED.
- **Dependencies / blocker:** устройство владельца.
- **Fix commit / regression test / exact CI:** N/A.

### Исторические findings — повторная проверка на `a107757`

Блокеры из [GROK_STAGE_7_FULL_AUDIT_2026-12-06.md](../STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_FULL_AUDIT_2026-12-06.md) (аудит на `aa3eb01`/CI #439) повторно проверены на текущем HEAD и более не являются дефектами:

- Отсутствие persisted preferences/Trash/provenance/hash/last-used → закрыто (schema v2; `src/features/persistence/types.ts`).
- Отсутствие host-level generation guarantees → закрыто (envelope v2: generation + SHA-256 hash, expectedGeneration CAS, readback, rollback; `plugin-data-adapter.ts:354-560`).
- FNV-1a вместо SHA-256 → закрыто (SHA-256 для новых пакетов; FNV-1a только legacy-read; `package-format.ts:21-90`).
- STORE-only ZIP → закрыто (STORE/DEFLATE через CompressionStream; `zip-container.ts:139-215`).
- Отсутствие backup-before-migration → закрыто (поле `migrationBackup` в envelope v2; `plugin-data-adapter.ts:22-34`).
- Отсутствие streaming/bounded processing → закрыто на достижимом уровне (последовательное декодирование, bounded growable buffer, subarray views; точный Android-heap бенчмарк остаётся NOT MEASURED — см. AUD-003).

---

# Task 25 — независимая проверка доказательств (2026-12-06)

**Задание:** [TASK_25_INDEPENDENT_EVIDENCE_REVIEW.md](./TASK_25_INDEPENDENT_EVIDENCE_REVIEW.md). История Task 24 сохранена.
**База:** начало — `a107757` (CI [#595](https://github.com/MyFajr/2esds/actions/runs/47661049397) SUCCESS); итог — `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` (только тесты), CI [run 47667183262 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47667183262), 42 files / 293 tests. Для ancestry-проверок история клона углублена до полной (unshallow).

## Обновления статусов findings

### AUD-001 — РЕКЛАССИФИЦИРОВАН: P2/OPEN → INFO (branch-history note), дефект закрыт

Расследование на полной истории (см. полный отчёт, раздел T25.2):

- **Факт 1 (ancestry drift) — подтверждён:** merge-base веток — `cff2b379`; `2888ae6` не предок `4a1ce1b`/`a107757`; в `feature/stage-6-2-to-6-6` 10 коммитов вне Stage 7, в Stage 7 — 420 вне той ветки. Параллельная feature-линия.
- **Факт 2 (missing functional fix) — опровергнут:** поведение из `2888ae6` присутствует на HEAD байт-в-байт (`src/features/actions/dispatcher.ts:57-59`; `tests/unit/action-dispatcher.test.ts:5-15`; файлы идентичны по `diff`), вошло через `52af955eea79721e3bb0db7339d2717ad0322dec` — предок HEAD.
- **Факт 3 (6.6-линия):** все функциональные изменения 10 коммитов имеют эквиваленты на HEAD: `selection-model.ts:87-88` (stale-guard invert), `:157-163`/`:214-220` (bulk try/catch + reason), `memory-catalog-repository.ts:67` (`queryAll`), `register-actions.ts` (`runBulkFavorite`, `queryAll` use); тесты: `selection-model.test.ts:62,78`, `catalog-repository.test.ts:46`, `stage6-pipeline.test.ts:164,177`. Единственное отличие — отсутствие файла-дубля `tests/unit/selection-actions.test.ts` (сценарии покрыты эквивалентами).
- **Вывод:** воспроизводимого функционального дефекта нет; обязательности merge нет. Реклассифицировано в информационную integration-заметку; решение о слиянии — за владельцем. Воспроизведение неактуально (не дефект).
- **Fix commit / regression test / CI:** N/A для дефекта (дефект не подтвердился); содержание коммитов подтверждено на CI #595 и 47667183262.

### AUD-002 — ПЕРЕРАЗДЕЛЁН (остаток сужен)

- **CI/mock-проверено (верифицировано в этой сессии):** nested ZIP inspect/import (`stage7-package-actions.test.ts:262`), отмена picker без мутации (`:304`), откат restore при несохраняемом commit-маркере (`:60`), export ZIP (`:117`, `:146`), import per-record (`:201`, `:228`), внешнее изменение при pending save (`library-session.test.ts:87`), revision conflict (`stage7-editor-save.test.ts:14`), recovery interrupted import/restore (`startup-recovery.test.ts`, 6 тестов), backup/restore (`backup-restore.test.ts` — 6, `stage7-backup.test.ts` — 6).
- **Требует реального Obsidian host (TRUE HOST-ONLY, остаётся):** системные диалоги pick/save (`src/platform/obsidian/persistence/package-file-io.ts`), `onExternalSettingsChange` в живом Obsidian (`src/app/lifecycle/plugin.ts:521`), reload плагина.
- **Требует Android-устройства (остаётся):** живые share/storage-потоки, реальный crash/power-loss.
- **Статус:** PARTIAL — сужен до конкретных host/device пунктов; blanket-метка «вся runtime QA HOST-ONLY» снята.

### AUD-003 — ПЕРЕРАЗДЕЛЁН

- **CI-проверено:** enforcement budgets — `zip-container.test.ts` (:69 tampered, :80 16 MiB, :88 32 MiB, :139 depth, :167 truncated).
- **NOT MEASURED (остаётся, device):** фактический heap/CPU Android. Byte-потолки не выдаются за измеренную память.
- **Статус:** PARTIAL/NOT MEASURED — код-часть закрыта, измерение требует устройства владельца.

### AUD-004 (новый) — Дыры карты 7.7 в Task 24 — ЗАКРЫТ

- **Stage:** 7.7. **Severity:** P3. **Статус:** CLOSED.
- **Было:** карта обязательных кейсов миграции/восстановления не была полной: не было прямого unit-теста v1-входа `migrateSnapshot`, пина на сохранение unknown-полей, typed `SAVE_FAILED`-теста на уровне адаптера.
- **Исправление (Stage 7 scope, только тесты):** commit `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` — `migrations.test.ts` («migrates a v1 snapshot to the current schema and derives trash records», «preserves unknown optional fields through migration»), `plugin-data-adapter.test.ts` («returns a typed save error instead of throwing when the host write fails»).
- **CI:** run [47667183262 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47667183262), 42 files / 293 tests.

## Стадии 1–7 — детализация доказательств (клауза-уровень, на `4a1ce1b`, CI 47667183262)

Формат: требование → source → тест → статус. Статусы честные: PASS только там, где есть CI-тесты; выборочные проверки помечены; runtime — HOST-ONLY.

### Stage 1 — Foundation: PASS (в доступном объёме)

| Требование | Source | Тест/доказательство | Статус |
|---|---|---|---|
| Modular monolith, границы слоёв | `AGENTS.md`, структура `src/{core,app,features,platform,infrastructure}` | `git ls-tree` структура; `npm run check` EXIT 0 | VERIFIED (CI) |
| `src/core` чистота (нет Obsidian/DOM/Node/fs) | `src/core/**` | grep `from "obsidian"`, `node:`, `fs` в `src/core` → 0 совпадений | VERIFIED (grep) |
| Toolchain gate | `package.json` (`check` = typecheck+lint+format:check+test+build), `.nvmrc`, `ci.yml` | локальный gate EXIT 0; CI 47667183262 SUCCESS | VERIFIED (CI+local) |
| Запреты `any`/`@ts-ignore` | tsconfig strict | `tsc --noEmit` EXIT 0; eslint 0 errors | VERIFIED (CI) |

Runtime в реальном Obsidian — вне Stage 1 контракта; host-проверок не требуется.

### Stage 2 — Semantic Classes: PASS

| Требование | Source | Тест | Статус |
|---|---|---|---|
| Ровно 30 Semantic ID | `src/core/semantic-classes/ids.ts` | `catalog.test.ts` (9 тестов; `toHaveLength(30)`, уникальность); `stage6-pipeline.test.ts:155` | VERIFIED (CI) |
| 5 смысловых групп | `src/core/semantic-classes/groups.ts` | `catalog.test.ts` (группы pinned) | VERIFIED (CI) |
| Матрица комбинаций: 435 пар; 32 allowed / 12 disallowed / 39 contextual / 352 undecided | `src/core/semantic-classes/combination-rules.ts` | `combination-rules.test.ts:35` («approved distribution», `pairCount === 435`) | VERIFIED (CI) |
| UNDECIDED не повышаются автоматически | там же | тот же тест | VERIFIED (CI) |
| Валидация записей | `src/core/semantic-classes/validation` | `validation.test.ts` (13) | VERIFIED (CI) |

### Stage 3 — Effects / ADR-002: PASS в пределах принятых ADR

| Требование | Source | Тест/доказательство | Статус |
|---|---|---|---|
| ADR-002 остаётся PROPOSED; не фиксировать синтаксис в коде | `docs/architecture/decisions/002-semantic-markup-format.md` | чтение файла: Status PROPOSED; grep `:::` в `src/` → 0 | VERIFIED (grep) |
| Нет production-парсера нового синтаксиса | `src/` | grep: отсутствует | VERIFIED (grep) |
| Background-scope spike зафиксирован | `docs/phase-4/background-scope-spike.md` | чтение | VERIFIED (doc) |

### Stage 4 — Rendering Engine: PASS (unit/integration); runtime HOST-ONLY

| Требование | Source | Тест | Статус |
|---|---|---|---|
| Palette/Background validators, независимость движков | `src/features/rendering/**`, `src/core` | `engines-and-session.test.ts` (14), `palette-validate.test.ts` (5), `background-validate.test.ts` (6) | VERIFIED (CI) |
| Render Plan Builder (G-11) | render plan builder | `render-plan.test.ts` (14) | VERIFIED (CI) |
| StylingController, scoped CSS, cleanup | `styling-controller` | `styling-controller.test.ts` (3); `shared-ui-components.test.ts:216` («UI stylesheet stays under the plugin-owned root») | VERIFIED (CI) |
| Контраст/структурные ограничения | — | `contrast-structural.test.ts` (11) | VERIFIED (CI) |
| Reading vs Live Preview адаптеры | `src/platform/obsidian/{reading-view,live-preview}/` | файлы существуют; изоляция preview — `stage6-pipeline.test.ts:82` | PARTIAL (runtime в реальном Obsidian NOT VERIFIED — AUD-002) |
| Таблицы: фон ячеек/строк/колонок не добавлен; theme overrides нет | styles/инжектор | grep + `shared-ui-tokens.test.ts:21` («all CSS variables in the plugin UI namespace») | VERIFIED (CI/grep) |

### Stage 5 — UX/UI контракты: PASS (по действующей спецификации)

| Требование | Source | Тест | Статус |
|---|---|---|---|
| Реестр 121 canonical action, 13 feedback profiles, G-07 поля | `src/core/actions/canonical-registry.ts`, `action-visual-metadata` | `action-registry.test.ts:12,18`; `action-visual-metadata.test.ts:15,24`; `stage6-pipeline.test.ts:155` (G-07 completeness) | VERIFIED (CI) |
| G-09 alias → canonical | registry | `action-registry.test.ts:23` | VERIFIED (CI) |
| Separate surface capabilities (G-11-C): независимые set/clear Palette/Background | render-plan/session | `engines-and-session.test.ts`, `render-plan.test.ts` | VERIFIED (CI) |
| Stage 7 actions скрыты при stageCeiling 6 | registry/dispatcher | `action-registry.test.ts:28`; `stage6-pipeline.test.ts:114`; `stage7-handler-wiring.test.ts:29` | VERIFIED (CI) |
| Спецификация Stage 5–7 (TZ) не нарушена кодом | TZ Part VII | перекрёстное чтение (read-only) | VERIFIED (doc-review) |

### Stage 6 — UI implementation: PASS на unit/integration-уровне; runtime HOST-ONLY

Детально 6.1–6.7 (каждый обязательный блок; Action ID — где применимо):

| Подстадия / требование | Source symbol | Тест | Статус |
|---|---|---|---|
| 6.1 токены (foundation/component/state/feature/responsive) | `src/features/shared-ui/tokens`, `styles.css` | `shared-ui-tokens.test.ts` (7; namespace :21) | VERIFIED (CI) |
| 6.1 примитивы (Button/Card/SearchField/Tabs/Checkbox/Dialog/…) | `src/features/shared-ui/components.ts` | `shared-ui-components.test.ts` (6), `shared-ui-contracts.test.ts` (5) | VERIFIED (CI) |
| 6.2 typed navigation state, destinations | `src/features/navigation/navigation-controller.ts` | `navigation-controller.test.ts` (8) | VERIFIED (CI) |
| 6.2 catalog↔library bridge | `library-catalog-bridge` | `library-catalog-bridge.test.ts` (1) | PARTIAL (единичный тест моста; остальное — через pipeline-тесты) |
| 6.3 два каталога, paging, tie-break | `memory-catalog-repository.ts` (`query`, `queryAll`:67) | `catalog-repository.test.ts` (6; `:46` queryAll за страницу), `stage6-pipeline.test.ts:35` (paging) | VERIFIED (CI) |
| 6.3 lazy windowing | `catalogs/lazy-window.ts` (`computeLazyWindow`) | `lazy-window.test.ts` (2) | VERIFIED (bounded page slices); **настоящая scroll-виртуализация не реализована** — код честно заявляет «Does not claim virtualization performance»; спека 6.6 требует корректности selection при paging/lazy rendering, что покрыто |
| 6.4 dispatcher: нет false-success | `actions/dispatcher.ts:57-59` | `action-dispatcher.test.ts:5` | VERIFIED (CI) |
| 6.4 availability/capability map, минимальный stage | dispatcher/registry | `action-registry.test.ts:28`, `stage6-handler-coverage.test.ts:14,29` | VERIFIED (CI) |
| 6.4 operation correctness (idempotency, outcome-unknown) | dispatcher/session/journal | `operation-journal.test.ts` (4), `library-session.test.ts:87,114,171` | VERIFIED (CI) |
| 6.5 editor states (pristine…conflict/outcome-unknown) | `editor-session` | `editor-session.test.ts` (5; undo/redo `:38`, revision conflict `:58`) | VERIFIED (CI) |
| 6.5 Palette/Background editor правила (30 ID, без raw CSS, ошибки по field path) | editor/validators | `editor-session.test.ts:7,22,31`; `stage6-pipeline.test.ts:82` | VERIFIED (CI) |
| 6.6 selection model, snapshot, staleness | `selection/selection-model.ts` (`isStaleFor`:29, `invert`:87) | `selection-model.test.ts` (9; select-all `:14`, stale `:26`, invert scope `:36,62`, bulk failure `:78`) | VERIFIED (CI) |
| 6.6 bulk ops: per-item isolation, отчёты | `selection-model.ts:157-163,214-220` | `selection-model.test.ts:78`, `stage6-pipeline.test.ts:164` (OperationReport) | VERIFIED (CI) |
| 6.6 bulk favorite / trash с guard'ами | `register-actions.ts` (`runBulkFavorite`, undo/redo wiring :655-659) | `stage6-pipeline.test.ts:164,177`, `stage7-library.test.ts:10` | VERIFIED (CI) |
| 6.6 selection не зависит от DOM (virtualization-safe) | snapshot-модель | `stage6-pipeline.test.ts:62` («select-all snapshot survives paging and invert requires complete scope») | VERIFIED (CI); scroll-виртуализация как таковая — см. 6.3 |
| 6.7 интеграция UI→dispatcher→use case→repository→presenter | `stage6-pipeline.test.ts` | 10 интеграционных тестов | VERIFIED (CI) |
| 6.7 lifecycle/cleanup без orphan-колбэков | register-actions/shared-ui | `stage6-pipeline.test.ts:132`; `shared-ui-components.test.ts:131,183,199` | VERIFIED (CI) |
| 6.7 accessibility (aria, фокус, accessible name) | `shared-ui/components.ts` | `shared-ui-components.test.ts:148,163,174,199,208`; `shared-ui-contracts.test.ts:9,19` | VERIFIED (CI, DOM-уровень); скринридер/touch-эргономика на устройстве — HOST-ONLY |
| 6.7 durable-outcome boundary (UI только после подтверждённого save) | session/adapter wiring | `stage7-editor-save.test.ts:14`; `library-session.test.ts:114`; `stage7-handler-wiring.test.ts` | VERIFIED (CI) |
| Реальный Obsidian runtime Desktop/Android | — | — | NOT VERIFIED (HOST-ONLY, AUD-002) |

### Stage 7 — Data/persistence/exchange: CLOSED в code-verifiable объёме (см. полный отчёт T25.1, T25.7)

Матрица 7.1–7.7 и карта кейсов миграции/восстановления — в [рекурсивном отчёте, раздел T25.1/T25.7](../STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md). Итог: 7.1–7.7 CLOSED (source-verifiable scope), Zip Slip исключён чтением `safeName()`/в памяти-only; остатки — только host/device (AUD-002 сужен) и NOT MEASURED (AUD-003).

## Сводный вердикт Task 25

- Логические противоречия Task 24 устранены: 7.7 — CLOSED с полной картой; AUD-001 — INFO-note (не дефект); «нет воспроизводимых дефектов» согласовано с реестром (дефектов нет в CI-проверяемом объёме; остатки — host/device).
- Каждый PASS/CLOSED имеет клауза-уровень доказательств (source symbol + тест + CI) либо честно понижен до PARTIAL/NOT VERIFIED/NOT MEASURED.
- Stage 1–6 исходники не изменялись. Единственное изменение кода — 3 теста Stage 7 (commit `4a1ce1b`, CI 47667183262 SUCCESS).
- OPEN пункты: runtime QA на реальном host (AUD-002, сужен), Android-измерения (AUD-003), решение владельца о слиянии параллельной линии 6.2–6.6 (AUD-001, INFO), OWNER ACCEPTANCE (PENDING).

---

# Task 27 — финальное закрытие Stage 7 и полный независимый аудит Stage 1–7 (2026-12-06)

Spec: [TASK_27_STAGE_7_FINAL_CLOSURE_AND_FULL_STAGE_1_7_AUDIT.md](TASK_27_STAGE_7_FINAL_CLOSURE_AND_FULL_STAGE_1_7_AUDIT.md). Базовая линия: exact HEAD `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` (`feature/stage-7-persistence`), exact CI [run 47667183262 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47667183262); локальный полный quality gate `npm run check` (typecheck → ESLint → Prettier → vitest → production build) — EXIT 0, 42 test files / 293 tests, совпадает с CI. Код Stage 1–7 в Task 27 не менялся.

## Перепроверка ранее зарегистрированных findings на `4a1ce1b`

| ID | Статус после Task 27 | Обоснование |
|---|---|---|
| AUD-001 | INFO (закрыт как дефект) | Подтверждено на `4a1ce1b`: ветка 6.2–6.6 — параллельная feature-линия (merge-base `cff2b379`); ключевой фикс присутствует на HEAD через предка `52af955` (`dispatcher.ts:57-59`); решение о merge — за владельцем. |
| AUD-002 | PARTIAL (HOST-ONLY, сужен) | Подтверждено: CI/mock-покрытые пункты названы с точными тестами; реальные остатки — только host/device (системные диалоги, live `onExternalSettingsChange`, reload, share/storage streams, crash/power-loss). |
| AUD-003 | NOT MEASURED | Подтверждено: кодовые бюджеты CI-проверены (`zip-container.test.ts`); фактические Android JS-heap/CPU-измерения не выполнялись. |
| AUD-004 | P3 CLOSED | Подтверждено: 3 теста Stage 7 в `4a1ce1b`, 7.7 CLOSED с полной картой кейсов. |
| AUD-005 | **P3 CLOSED (документация)** — добавлен Task 27 | Устаревший top-раздел CURRENT_CONTEXT §1 (Stage 7 bullet: HEAD `a107757`, CI #595, 42 files / 290 tests, правило актуальности → 9.76). Исправлен на `4a1ce1b` / run 47667183262 / 42 files / 293 tests / правило → 9.79 и закрыт публикацией в TZ main + GitHub readback. Не влияет на код. |
| AUD-006 | **P3 OPEN (wiring)** — добавлен Task 27 | 22 canonical Action ID с `minStage ≤ 7` зарегистрированы в реестре/профиле, но не имеют явного handler-а в `register-actions.ts` (98 явных регистраций из 121 ID; 87 minStage≤6 — все с handler-ами). Dispatcher на unknown-handler-safe пути возвращает warning («No handler registered»), false-success нет — безопасная деградация. Сами persistence-операции (import/export/trash/migration/activity-log) реализованы и протестированы на уровне use cases/adapters; отсутствует только UI-действие-обвязка. Полный список 22 ID — в [Stage 6 отчёте, §11](DETAILED_STAGE_AUDITS/STAGE_6_AUDIT_2026-12-06.md). Рекомендация: отдельная задача wiring после owner acceptance Stage 7; не Stage 8. |

## Сводный вердикт Task 27

- Stage 7 технически закрыт: 7.1–7.7 перепроверены на exact HEAD `4a1ce1b`, persistence-контур 18 файлов / 135 тестов EXIT 0; Stage 7 OWNER ACCEPTANCE — PENDING (только владелец).
- Полный независимый аудит Stage 1–7 опубликован: 7 отдельных отчётов в [DETAILED_STAGE_AUDITS/](DETAILED_STAGE_AUDITS/), [master report](STAGE_1_7_MASTER_AUDIT_2026-12-06.md) и [evidence index](STAGE_1_7_EVIDENCE_INDEX_2026-12-06.md).
- Открытые пункты после Task 27: AUD-006 (P3 OPEN, wiring), AUD-002 HOST-ONLY, AUD-003 NOT MEASURED, owner-решение по параллельной линии 6.2–6.6 (AUD-001, INFO), OWNER ACCEPTANCE Stage 7.


---

# Owner acceptance and supplemental source review — 2026-12-06

## Owner acceptance disposition

Владелец принял Stage 7 persistence scope. Все проверки, требующие участия владельца, реального Obsidian Desktop/Android, host dialogs/reload/device streams/crash-power-loss и Android heap/CPU/performance, отложены до периода после Stage 8. Для текущей приёмки Stage 7 эти owner-only пункты закрыты решением о переносе; технические evidence-статусы остаются HOST-ONLY / NOT VERIFIED / NOT MEASURED. AUD-002 и AUD-003 закрыты как owner-accepted deferrals, а не как выполненные проверки.

## Supplemental findings from source/spec cross-check

### AUD-007 — Stage 6 placeholder handlers are registered as if available

- **Severity:** P2. **Status:** OPEN.
- **Expected:** Stage 6 commands perform the specified operation, or remain unavailable/hidden until implemented.
- **Actual:** `register-actions.ts` registers handlers for `action.filter.open` (line 219), `action.filter.set` (220), `action.editor.validation.toggle-details` (662), `action.preview.scale.set` (685), and `action.diagnostics.copy-report` (1096); each returns an explicit «not implemented» / «not assembled» warning. Because a handler exists, `availabilityFor` can expose the command as enabled.
- **Evidence:** source at `feature/stage-7-persistence` HEAD `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd`; primary action semantics in `STAGE_5_7_UX_UI_PRODUCT_SPEC.md` §25.1.3. No behavior tests prove these actions work.
- **Impact:** five Stage 6 commands are visibly wired but do not perform their advertised functions.
- **Required fix:** implement each action and regression tests, or keep it disabled/hidden until implementation.

### AUD-008 — Activity Log UI is wired to volatile diagnostics, not durable activity history

- **Severity:** P2. **Status:** OPEN.
- **Expected:** Activity Log filter/open/clear operates on persisted library `ActivityEvent` history.
- **Actual:** `action.activity-log.filter` only returns `activityLog.list().length`; `action.activity-log.clear` calls `ActivityLog.clear()`. `ActivityLog` is an in-memory diagnostics buffer recreated at plugin startup. Durable `ActivityEvent` records live in `LibraryRepository.listActivity()` and `LibrarySnapshot.activityEvents`; current handlers do not use that durable source.
- **Evidence:** `src/features/persistence/activity-log.ts`; `src/features/navigation/register-actions.ts` around lines 1661–1668; `src/features/persistence/library-repository.ts` (`listActivity`, `appendActivity`, `exportSnapshot`); `tests/unit/persistence/library-repository.test.ts` snapshot round-trip. `tests/unit/persistence/activity-log.test.ts` tests only the in-memory diagnostics buffer.
- **Impact:** UI filtering/clearing does not operate on the persisted operation history promised by the product contract.
- **Required fix:** wire the Activity Log actions to `LibraryRepository`/durable session, add filtering/open/clear semantics, and test that the durable history is updated/read back.

### AUD-009 — User-level Undo/Redo and object version restore are not implemented

- **Severity:** P2. **Status:** OPEN.
- **Expected:** `action.operation.undo/redo` reverses/reapplies a confirmed reversible library operation; object version restore uses a retained version snapshot.
- **Actual:** `OperationJournal` stores operation intents/progress for crash recovery; it exposes no undo/redo API. `LibraryRepository` exposes no undo/redo methods. `ActivityEvent` retains hashes and `undoRef`, but not the prior record payload. No object-version snapshot store or restore use case was found. The corresponding canonical Stage 7 action handlers are also absent (part of AUD-006).
- **Evidence:** `src/features/persistence/operation-journal.ts`; `src/features/persistence/library-repository.ts`; `src/features/persistence/types.ts` `ActivityEvent`; primary semantics in `STAGE_5_7_UX_UI_PRODUCT_SPEC.md` §25.1.3 and B8/B15.
- **Impact:** Undo/Redo and version restore are not available despite the canonical action contracts.
- **Required fix:** design a durable, bounded snapshot/history model with revision/CAS, rollback and recovery semantics; implement use cases, handlers and tests.

### Updated disposition

- AUD-002: **CLOSED — owner-accepted deferral** (host/device checks remain NOT VERIFIED).
- AUD-003: **CLOSED — owner-accepted deferral** (heap/performance remain NOT MEASURED).
- AUD-006: **OPEN** (22 Stage 7 IDs without handlers; not all are wiring-only).
- AUD-007, AUD-008, AUD-009: **OPEN P2**.
- Stage 7 persistence scope: **OWNER ACCEPTED 2026-12-06**. Stage 6 remains **PARTIAL**.

---

# Task 28 addendum (2026-12-06) — remediation closeout AUD-006…009

Выполнена отдельная remediation-задача Task 28 ([TASK_28_AUD_006_009_AUTONOMOUS_IMPLEMENTATION_AND_CLOSEOUT.md](../STAGE_6_7_REMEDIATION/TASK_28_AUD_006_009_AUTONOMOUS_IMPLEMENTATION_AND_CLOSEOUT.md)). Код: `MyFajr/2esds`, ветка `work/aud-006-009-closure`, exact final HEAD `d39d63c28180f55db01036149f628d77f9d40486` (от baseline `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd`). Regression evidence: полный gate `npm run check` EXIT=0, 47 файлов / 340 тестов на exact final HEAD. Matching CI: [run 47685552488 SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47685552488) на том же SHA (зеркальная ветка `feature/aud-006-009-closure` — штатный триггер `feature/**`; тот же коммит, без слияний/перезаписи).

## Обновлённый статус findings (Task 28, 2026-12-06)

- **AUD-006: CLOSED** — все 22 Stage 7 canonical Action ID реализованы реальными handlers (3 activity-log ID @ `3c42809`, 15 ID @ `165a75d`, 4 ID @ `d39d63c`); дискретный import pipeline вокруг существующих Stage 7 use cases; export/trash.empty (confirmed)/migration.run (recovery point, fail-closed)/operation report; regression-тесты `tests/unit/stage7-activity-history.test.ts`, `tests/integration/stage7-command-pipeline.test.ts`, `tests/unit/stage7-undo-redo.test.ts`, `tests/unit/stage7-object-versions.test.ts`.
- **AUD-007: CLOSED** — 5 Stage 6 placeholder-ов заменены реальным поведением @ `b99dc4e` (filter panel state + каталог-фильтры, validation details toggle, дискретный preview scale, sanitized diagnostics copy-report); тесты `tests/unit/aud007-placeholder-behavior.test.ts` (9).
- **AUD-008: CLOSED** — `activity-log.open/event.open/rotate/clear` переведены на durable Activity History (`LibraryRepository.listActivity`) @ `3c42809`; добавлена `rotateActivity(limit)`; clear — DESTRUCTIVE только по `input.confirmed`; durable readback; тесты `tests/unit/stage7-activity-history.test.ts` (8).
- **AUD-009: CLOSED** — durable user-level Undo/Redo + версии объектов @ `d39d63c`; CAS по revision, полные before/after payload, restore = новая ревизия, per-record redo-инвалидация, retention 20/50; [ADR-003](https://github.com/MyFajr/2esds/blob/d39d63c28180f55db01036149f628d77f9d40486/docs/architecture/decisions/003-durable-undo-redo-and-object-versions.md); опциональные поля снапшота без bump CURRENT_SCHEMA_VERSION; попутно исправлены 2 реальных интеграционных дефекта (parseSnapshot passthrough, backup-restore stripHistory); тесты `tests/unit/stage7-undo-redo.test.ts` (9), `tests/unit/stage7-object-versions.test.ts` (10).

## Updated disposition (Task 28, 2026-12-06)

- AUD-002: **CLOSED — owner-accepted deferral** (без изменений; host/device остаются NOT VERIFIED).
- AUD-003: **CLOSED — owner-accepted deferral** (без изменений; heap/performance остаются NOT MEASURED).
- AUD-006, AUD-007, AUD-008, AUD-009: **CLOSED (2026-12-06, Task 28)** — behavior implemented + regression evidence на exact final HEAD + matching CI; доказательства выше и в [Evidence Matrix §3](../STAGE_6_7_REMEDIATION/TASK_28_ACTION_TRACEABILITY_AND_EVIDENCE.md).
- OWNER ACCEPTANCE не заявляется — это решение владельца. Пересмотр статуса Stage 6 (PARTIAL) и приёмка — за владельцем; scroll-виртуализация остаётся NOT VERIFIED; host/device/performance проверки остаются отложенными до после Stage 8.
