# Task 28 — Execution Log

**Назначение:** append-only журнал фактической инженерной работы по AUD-006…AUD-009.  
**Правило:** не переписывать и не удалять старые записи. Исправления и уточнения добавлять новой записью.  
**Основное ТЗ:** [TASK_28_AUD_006_009_AUTONOMOUS_IMPLEMENTATION_AND_CLOSEOUT.md](./TASK_28_AUD_006_009_AUTONOMOUS_IMPLEMENTATION_AND_CLOSEOUT.md)

---

## Checkpoint 000 — подготовка задания

- Дата: 2026-12-06
- Статус: SPECIFICATION PUBLISHED; IMPLEMENTATION NOT STARTED
- Docs repository: `MyFajr/TZ`
- Docs branch: `work/aud-006-009-autonomous-closure`
- Docs commit: `b46d4ab76fcb6d7856d6144b6670bdc039cb42d3`
- Task specification: опубликована и доступна по ссылке из основного ТЗ.
- Code repository: `MyFajr/2esds`
- Code branch: NOT CREATED BY TASK AUTHOR
- Code baseline: требует live readback исполнителем перед началом; reference в CURRENT_CONTEXT — `feature/stage-7-persistence` @ `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd`.
- Matching baseline CI reference: [run 47667183262](https://github.com/MyFajr/2esds/actions/runs/47667183262) — проверить exact SHA/статус повторно.
- Изменения исходников: NONE.
- Тесты: NOT RUN.
- AUD-006…009: OPEN по последнему audit snapshot; исполнитель обязан перепроверить.
- Следующий шаг: Batch 0 — live baseline readback, проверка repository instructions и создание отдельной code branch.

---

## Шаблон следующей записи

### Checkpoint NNN — [batch / тема]

- Дата/время UTC:
- Batch:
- Code repo / branch / HEAD:
- Docs repo / branch / HEAD:
- Изученные источники:
- Изменённые файлы / символы:
- Root cause:
- Решение и обоснование:
- Команды и exit codes:
- Тесты / точные test names:
- CI URL + exact SHA:
- Commit(s):
- Findings status changes:
- Открытые blockers:
- Остаток READY queue:
- Следующий конкретный шаг:
- GitHub readback: VERIFIED / NOT VERIFIED

---

## Журнал

Новые checkpoints добавлять ниже. Не заменять эту запись новыми сводками.

### Checkpoint 001 — Batch 0: baseline, branch, instructions, baseline gate

- Дата/время UTC: 2026-12-06 17:53
- Batch: 0
- Code repo / branch / HEAD: `MyFajr/2esds` / `work/aud-006-009-closure` / `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` (ветка создана от `feature/stage-7-persistence` @ `4a1ce1b`; `feature/stage-7-persistence` не изменяется)
- Docs repo / branch / HEAD: `MyFajr/TZ` / `work/aud-006-009-autonomous-closure` / `fb2710c43af8bf6ad3d4d276ba6fa7ca73584fce` (локальный checkout FETCH_HEAD этой удалённой ветки)
- Изученные источники:
  - Спецификация Task 28 полностью (§0–§12): 22 AUD-006 ID, 5 AUD-007 placeholder-ID, требования AUD-008 (durable Activity History) и AUD-009 (durable Undo/Redo + версии объектов + ADR), Batches 0–7, DoD §7, формат финального отчёта §11.
  - `MyFajr/2esds/AGENTS.md`: модульный монолит, границы main→app→features→core, core без Obsidian/DOM/storage, запрет `any`/`@ts-ignore`, регистрация событий только через lifecycle helpers, работа в ветках (не main).
  - `package.json` scripts: `check` = typecheck && lint && format:check && test && build.
  - `src/features/actions/canonical-registry.ts` (121 ID, 13 профилей, ACTION_RECORDS, resolveActionId alias trash→`action.trash.open`); `src/features/actions/types.ts` (ActionContext, ActionAvailability, ActionFeedback).
  - `src/features/navigation/register-actions.ts` — прочитан ПОЛНОСТЬЮ (1680 строк): обёртка `reg()` с persistent-write guard/rollback, `PERSISTENT_WRITE_ACTION_IDS` (47 ID), все Stage 6 handlers; точные места AUD-007 placeholder-ов: `register-actions.ts:219` (`action.filter.open`), `:220` (`action.filter.set`), `:661` (`action.editor.validation.toggle-details`), `:685` (`action.preview.scale.set`), `:1095` (`action.diagnostics.copy-report`); activity-log handlers `:1661`/`:1665`; scaffold-guard `:1672–1680` (дописывает warn-scaffold только для Stage 6 записей без handler).
  - `src/features/navigation/navigation-controller.ts`, `navigation/types.ts` — NavigationState без filter state (только queryText/sortKey/categoryId/overlayId/focusedItemId) → для AUD-007 требуется добавление filter state.
  - `src/features/editors/editor-session.ts`, `editors/types.ts` — EditorDraft, validatePalette/BackgroundDraft (issues с code/fieldPath/severity/messageKey), draft-level undo/redo; нет state для validation-details и preview scale.
  - `src/features/persistence/library-session.ts`, `persistence/types.ts` (ActivityEvent reversible/undoRef/source; TrashRecord; OperationOutcome; CURRENT_SCHEMA_VERSION=2), `operation-journal.ts`, `activity-log.ts` (in-memory, capacity 100, append/list/clear), начало `library-repository.ts` (интерфейс `LibraryRepository` полностью: listActivity/appendActivity/clearActivity/listTrash, CRUD с revision, export/import snapshot).
- Изменённые файлы / символы: НЕТ (код 2esds — только чтение; TZ — только этот журнал).
- Root cause: n/a (baseline).
- Решение и обоснование: baseline зафиксирован live-readback'ом перед любыми изменениями; работа ведётся в новой ветке `work/aud-006-009-closure` согласно §9 Task 28.
- Команды и exit codes:
  - `gh api repos/MyFajr/2esds/branches/feature/stage-7-persistence` → head_sha `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` — совпадает с baseline reference, расхождений нет (exit 0).
  - `git checkout -b work/aud-006-009-closure` @ `4a1ce1b` (exit 0; дерево чистое).
  - `npm run check` на `work/aud-006-009-closure` @ `4a1ce1b` → EXIT=0; Test Files 42 passed (42); Tests 293 passed (293); lint 0 errors (36 pre-existing warnings); build завершён без ошибок.
  - `gh api repos/MyFajr/2esds/actions/runs/47667183262` → head_sha `4a1ce1bb...`, status completed, conclusion success — подтверждено (exit 0).
- Тесты / точные test names: baseline gate — 42 файла / 293 теста, все passed (см. выше); детальные имена не перечисляются на baseline.
- CI URL + exact SHA: [run 47667183262](https://github.com/MyFajr/2esds/actions/runs/47667183262) @ `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` — SUCCESS (повторно подтверждён через API).
- Commit(s): код — коммитов ещё нет (baseline); docs — коммит этого checkpoint.
- Findings status changes: НЕТ (AUD-006…009 остаются OPEN/P2·P3 до появления код+тест+CI evidence).
- Открытые blockers: НЕТ.
- Остаток READY queue: Batch 1 (coverage map 27 команд), затем Batches 2–7.
- Следующий конкретный шаг: Batch 1 — заполнить `TASK_28_ACTION_TRACEABILITY_AND_EVIDENCE.md` для 27 команд (22 AUD-006 + 5 AUD-007), сверив семантику со Stage 5–7 product spec (§25.1.3, B8, B15) и текущим canonical registry.
- GitHub readback: NOT VERIFIED (будет выполнен после push docs-коммита).

### Checkpoint 002 — Batch 2: AUD-007 (5 placeholder-обработчиков реализованы)

- Дата/время UTC: 2026-12-06 18:00
- Batch: 2
- Code repo / branch / HEAD: `MyFajr/2esds` / `work/aud-006-009-closure` / `b99dc4e` (1 коммит поверх baseline `4a1ce1b`)
- Docs repo / branch / HEAD: `MyFajr/TZ` / `work/aud-006-009-autonomous-closure` / (коммит этого checkpoint; предыдущий `d94019e` — Batch 1)
- Изучённые источники: `catalogs/types.ts` (CatalogQuery реально поддерживает favoritesOnly/recentsOnly), `esds-main-view.ts:241` (catalog-запрос view), `tests/unit/stage6-handler-coverage.test.ts` (паттерн runtime), `navigation/types.ts`, `navigation-controller.ts`, `register-actions.ts:219-221,661,685,1095`.
- Изменённые файлы / символы:
  - `src/features/navigation/types.ts`: +`CatalogFilterField`, +`PREVIEW_SCALES`/`PreviewScale`, NavigationState +`filterPanelOpen`/`filterFavoritesOnly`/`filterRecentsOnly`/`validationDetailsOpen`/`previewScale` (initial: false/false/false/false/1).
  - `src/features/navigation/navigation-controller.ts`: +`toggleFilterPanel`/`setFilter`/`resetFilters`/`toggleValidationDetails`/`setPreviewScale` (каждый — renderGeneration bump + emit).
  - `src/features/navigation/register-actions.ts`: заменены 6 placeholder-ов — `action.filter.open`, `action.filter.set`, `action.filter.reset` (бонус за пределами 27: с реальным state старый warn стал бы ложью), `action.editor.validation.toggle-details`, `action.preview.scale.set`, `action.diagnostics.copy-report` (sanitized counts-only отчёт, schemaVersion, clipboard bridge как в `action.object.copy-id`).
  - `src/platform/obsidian/view/esds-main-view.ts`: catalog-запрос view учитывает `state.filterFavoritesOnly`/`state.filterRecentsOnly` — фильтр реальный end-to-end.
  - `tests/unit/aud007-placeholder-behavior.test.ts`: НОВЫЙ, 9 тестов.
- Root cause: placeholder-ы были заглушками-предупреждениями без state; catalog уже поддерживал favoritesOnly/recentsOnly, но UI не имел filter state.
- Решение и обоснование: filter state на реально поддерживаемых catalog-полях (никаких фиктивных фильтров); preview scale — дискретный консервативный набор [0.5, 0.75, 1, 1.5, 2]; diagnostics copy-report — только счётчики/версии/коды, без путей, ID и секретов; clipboard недоступен → typed warn (без false-success).
- Команды и exit codes:
  - `npx vitest run tests/unit/aud007-placeholder-behavior.test.ts` → 9 passed.
  - `npm run check` → EXIT=0; Test Files 43 passed (43); Tests 302 passed (302); lint 0 errors (36 pre-existing warnings); build ok. (Первый прогон EXIT=2 — TS-типизация ActionContext в новом тесте; исправлено до gate.)
- Тесты / точные test names: см. матрицу §2 (`tests/unit/aud007-placeholder-behavior.test.ts`: 9 имён, включая «action.filter.set applies a supported filter and the catalog honors it», «copies a sanitized counts-only report through the clipboard bridge»).
- CI URL + exact SHA: pending (будет собран на final HEAD в Batch 6).
- Commit(s): `b99dc4e` (код).
- Findings status changes: AUD-007 — 5/5 placeholder-ов реализованы в коде с regression-тестами; статус остаётся OPEN до CI на exact final HEAD (правило evidence).
- Открытые blockers: НЕТ.
- Остаток READY queue: Batch 3 (AUD-008 durable Activity History).
- Следующий конкретный шаг: Batch 3 — durable Activity History из `LibraryRepository.listActivity()`, handlers activity-log.filter/open(event)/clear/rotate/library.open.activity-log.
- GitHub readback: VERIFIED (TZ-коммиты f775838, d94019e запушены; readback выполнен после следующего checkpoint).

### Checkpoint 003 — Batch 3: AUD-008 (durable Activity History)

- Дата/время UTC: 2026-12-06 18:05
- Batch: 3
- Code repo / branch / HEAD: `MyFajr/2esds` / `work/aud-006-009-closure` / `3c42809`
- Docs repo / branch / HEAD: `MyFajr/TZ` / `work/aud-006-009-autonomous-closure` / (коммит этого checkpoint; предыдущий `5900b9f`)
- Изучённые источники: `persistence/library-repository.ts` (listActivity/clearActivity/appendActivity, retention 500, newest-first), `persistence/types.ts` (ActivityEvent: result/source/reversible/undoRef), `persistence/library-session.ts` (persistNow → saveLibraryToPluginData), `persistence/plugin-data-adapter.ts` (ENVELOPE_KEYS, envelope.library = snapshot), `register-actions.ts:1661-1669` (старые volatile handlers).
- Изменённые файлы / символы:
  - `src/features/persistence/library-repository.ts`: интерфейс +`rotateActivity(limit): number`; реализация — хранит новейшие `limit`, возвращает число удалённых.
  - `src/features/navigation/register-actions.ts`: `action.activity-log.filter` — ПЕРЕПИСАН с in-memory `activityLog.list()` на durable `library.listActivity()` с валидацией result/source (read, без мутаций); `action.activity-log.clear` — теперь DESTRUCTIVE с `input.confirmed`, чистит durable history + диагностику, оставляет ровно 1 bounded meta-событие (activity.clear), НЕ трогает records/categories/favorites/trash/recents/recovery, durable readback; НОВЫЕ `action.library.open.activity-log` (read-only сводка durable истории) и `action.activity-log.event.open` (read-only детали по id); НОВЫЙ `action.activity-log.rotate` (bounded-ротация 1..500, дефолт 500 = существующий repository retention); `action.activity-log.clear` и `rotate` добавлены в PERSISTENT_WRITE_ACTION_IDS (durable change + persist guard/rollback).
- Root cause: AUD-008 — activity-log handlers читали/чистили volatile in-memory ActivityLog (capacity 100), а durable ActivityEvent-ы существовали только для crash-recovery.
- Решение и обоснование: разделение Activity History (durable, repository) и Diagnostics Log (volatile, ActivityLog) проведено явно; clear/rotate — только по подтверждению, с durable readback; meta-события — ровно 1 на clear (не самогенерируются: повторные clear дают снова 1); rotate-лимит 500 — не произвольное число, а действующий retention-лимит `appendActivity` (консервативно, без изменения существующего bounded-поведения).
- Команды и exit codes:
  - `npx vitest run tests/unit/stage7-activity-history.test.ts` → 8 passed (после правок теста: учтено, что CRUD-операции repository сами пишут activity-события, и что listActivity() newest-first).
  - `npm run check` → EXIT=0; Test Files 44 passed (44); Tests 310 passed (310); lint 0 errors (36 pre-existing warnings). (Промежуточно EXIT=1: eslint no-base-to-string на `String(unknown)` в фильтре — исправлено typeof-проверками.)
- Тесты / точные test names: tests/unit/stage7-activity-history.test.ts — 8 тестов, включая «clear requires confirmation and never touches library records, favorites, trash or journal data», «clear meta-event does not self-generate across repeated clears», «rotate survives a reload: persisted snapshot readback in a fresh repository».
- CI URL + exact SHA: pending (Batch 6 на final HEAD).
- Commit(s): `3c42809` (код).
- Findings status changes: AUD-008 — volatile-использование в 4 activity handlers устранено (durable источник + readback + guards); статус OPEN до CI на final HEAD.
- Открытые blockers: НЕТ.
- Остаток READY queue: Batch 4 (AUD-006 — 22 Stage 7 handlers), Batch 5 (AUD-009 undo/redo/versions + ADR), Batch 6 (full gate + CI + финальный аудит).
- Следующий конкретный шаг: Batch 4 — реализовать handlers для 22 Stage 7 canonical ID (кроме уже сделанных activity-log.* — по матрице сверить фактический остаток).
- GitHub readback: VERIFIED ранее (f775838, d94019e, 5900b9f запушены; readback будет повторён на финальном checkpoint).
