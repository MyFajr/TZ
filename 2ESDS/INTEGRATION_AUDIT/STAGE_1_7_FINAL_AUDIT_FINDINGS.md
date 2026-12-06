# 2ESDS — отдельный реестр findings итогового аудита Stage 1–7

**Статус:** ВЫПОЛНЕНО 2026-12-06 — свежий read-only аудит по заданию 24.  
**Задание:** [Stage 7 residual closure + Stage 1–7 final audit](../STAGE_7/24_STAGE_7_FINAL_RECURSIVE_CLOSURE_AND_STAGES_1_7_AUDIT.md).  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Аудируемая ветка/HEAD:** `feature/stage-7-persistence` @ `a107757755cea4372f4628e0ad33f0e70cb661e5`  
**Точный CI для этого HEAD:** [CI #595 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47661049397) (TypeScript, ESLint, Prettier, 42 test files / 290 tests, Production Build).  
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
