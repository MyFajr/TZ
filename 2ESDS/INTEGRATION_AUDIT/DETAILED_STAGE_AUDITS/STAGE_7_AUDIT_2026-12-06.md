# Stage 7 Audit — Data / Persistence / Exchange (независимый повторный аудит на финальном состоянии, Task 27)

**Дата аудита:** 6 декабря 2026
**Вердикт:** **PASS (технически закрыт, CI/mock-level)** — все обязательные clauses 7.1–7.7 перепроверены независимо на exact HEAD `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd`; новых READY-дефектов не найдено; host/device остатки и performance честно не закрыты.

---

## 1. Executive result

Финальное состояние Stage 7 перепроверено независимо от отчётов Task 24/25/26: schema v2, generation CAS, readback/rollback, safeName, ZIP-бюджеты, SHA-256 + legacy FNV, миграционная цепочка, journal/recovery/backup — все инварианты подтверждены в source на финальном SHA. Свежие прогоны: 18 test files / 135 tests persistence-контура EXIT 0 (unit persistence + 6 integration-файлов stage7-* + wiring). Полный gate EXIT 0 (42 files / 293 tests); matching CI SUCCESS на том же SHA. Новых READY-дефектов в разрешённом scope нет; код 2esds в Task 27 не менялся, поэтому acting CI остаётся run 47667183262.

## 2. Scope and baseline

| Параметр | Значение |
|---|---|
| Branch / commit | `feature/stage-7-persistence` @ `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` |
| Matching CI | [run 47667183262 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47667183262) (live-перепроверка 2026-12-06); исторический [run 47661049397](https://github.com/MyFajr/2esds/actions/runs/47661049397) на `a107757` — доказательство предыдущего checkpoint, не текущего |
| Первичные документы | [Task 24 — Stage 7 requirements 7.1–7.7](https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_7/24_STAGE_7_FINAL_RECURSIVE_CLOSURE_AND_STAGES_1_7_AUDIT.md); [Task 25](https://github.com/MyFajr/TZ/blob/main/2ESDS/INTEGRATION_AUDIT/TASK_25_INDEPENDENT_EVIDENCE_REVIEW.md) — не источник истины, а история проверок |
| Source | `src/features/persistence/*` |
| Дата проверки | 2026-12-06 |

## 3. Requirements inventory (clauses 7.1–7.7, первичный источник — Task 24)

| ID | Clause |
|---|---|
| 7.1 | Schema/types/compatibility (versioned schema, миграции, unknown fields) |
| 7.2 | Repository/storage и durable writes: action → use case → repository → adapter → host persistence → reload/readback; serialized writes; generation/revision CAS; rollback; единственная граница storage |
| 7.3 | Полный CRUD: categories, trash, references |
| 7.4 | Favorites / preferences / recents / activity log |
| 7.5 | ZIP import/export: integrity, path safety, бюджеты, конфликт-разрешение, journal |
| 7.6 | Backup/restore: атомарность, recovery, откат при неудаче |
| 7.7 | Миграции, будущая schema, unknown fields, crash recovery; полная карта кейсов (закрыто Task 25) |

## 4. Traceability matrix

| Требование | Статус | Доказательство (source @ `4a1ce1b…`) |
|---|---|---|
| 7.1 schema v2 + миграции | **PASS** | `src/features/persistence/types.ts:140` — `CURRENT_SCHEMA_VERSION = 2`; `migrations.ts:19` (реестр цепочки), `migrations.ts:95` (пошаговый from→to), `migrations.ts:126`; тесты `tests/unit/persistence/migrations.test.ts` (в т.ч. regression-тесты Task 25: v1→v2, unknown fields) |
| 7.2 durable writes + CAS + readback | **PASS** | `plugin-data-adapter.ts:483–486` — expectedGeneration / GENERATION_CONFLICT (stale snapshot rejection); `:405`, `:526` — SAVE_FAILED; `:531–533` — readback после записи; serialized writes в `library-session.ts`; тесты `plugin-data-adapter.test.ts`, `library-session.test.ts`, integration `stage7-editor-save.test.ts` |
| 7.3 CRUD/categories/trash/references | **PASS** | `library-repository.ts` (typed outcomes на все мутации); `tests/unit/persistence/library-repository.test.ts`; integration `stage7-library.test.ts` |
| 7.4 favorites/preferences/recents/activity events | **PASS на data-layer** | Durable `ActivityEvent` хранится в `LibraryRepository` (`listActivity`, `appendActivity`, `exportSnapshot`); `tests/unit/persistence/library-repository.test.ts` проверяет перенос activityEvents через snapshot/import. `activity-log.ts` и `activity-log.test.ts` — отдельный in-memory diagnostics log, не доказательство durable history. UI actions filter/clear не подключены к durable ActivityEvent (AUD-008) |
| 7.5 ZIP integrity/safety/budgets/journal | **PASS** | `zip-container.ts:286–295` — safeName (path traversal protection); `zip-container.ts:15–20` — MAX_ARCHIVE_BYTES 50 MiB, MAX_UNCOMPRESSED 150 MiB, MAX_ENTRIES 10 000, MAX_NESTING_DEPTH 3; `package-format.ts` — SHA-256 + legacy FNV-1a; `operation-journal.ts`; тесты `zip-container.test.ts`, `package-format.test.ts`, `operation-journal.test.ts`; integration `stage7-import-pipeline.test.ts`, `stage7-export-selection.test.ts`, `stage7-package-actions.test.ts` |
| 7.6 backup/restore/atomicity/recovery | **PASS** | `backup-restore.ts` (createBackup/restoreBackup), `startup-recovery.ts`; integration `stage7-backup.test.ts` — в т.ч. «rolls back a restore when its durable commit marker cannot be saved» (dispatcher-level, `stage7-package-actions.test.ts:60–104`) |
| 7.7 полная карта кейсов миграций/unknown fields/crash recovery | **PASS** | Карта кейсов закрыта Task 25 (коммит `4a1ce1b…` добавил 3 regression-теста: v1 migration, unknown fields, save failure); перепроверено: тесты присутствуют и проходят на HEAD |
| Действие → persistence → reload/readback | **PASS** | `tests/unit/stage7-handler-wiring.test.ts` — 6 тестов: durable write failure, unavailable storage, false-success prevention, host file integration warning |
| Host/device проверки | **HOST-ONLY** | см. §10 |

## 5. Architecture review

- Единственная граница storage: всё записи идут через `LibraryRepository`/`LibrarySession` → `plugin-data-adapter` → host persistence; UI/прямых обращений к `data.json`/Vault нет (см. Stage 1 F-03, Stage 6 §8).
- Typed outcomes на каждом уровне: repository возвращает `LibraryOutcome`, adapter — GENERATION_CONFLICT/SAVE_FAILED, actions — typed feedback; silent fallback на память запрещён и отсутствует.
- Journal + recovery: `operation-journal.ts` пишет намерение до мутации; `startup-recovery.ts` восстанавливает консистентность при старте; backup/restore атомарны с маркером durable commit. Этот journal не является пользовательским Undo/Redo stack (AUD-009).
- Activity history: `LibraryRepository` сохраняет `ActivityEvent` в snapshot; отдельный `ActivityLog` — volatile diagnostics buffer. Не смешивать эти два контракта (AUD-008).

## 6. Functional review

Проверенные реальные пути (source + тесты):
1. Editor save: mutation → CAS expectedGeneration → durable write → readback → UI; конфликт поколения отклоняет stale snapshot.
2. Import: выбор ZIP → preview → per-record conflict action → commit → afterMutation; отмена file picker не мутирует библиотеку.
3. Export: buildLibraryPackage → validated ZIP (бюджеты) → host file; экспорт только reviewed Palette-записей и их зависимостей.
4. Backup/restore: createBackup → restoreBackup с откатом при невозможности сохранить commit marker.
5. Startup recovery: journal replay/очистка незавершённых операций.
6. Data-layer activity events включаются в `LibrarySnapshot`; пользовательские UI-команды Activity Log пока используют другой, in-memory diagnostics buffer (AUD-008).

## 7. Error and recovery review

- Host write error → SAVE_FAILED (typed), без частичного успеха.
- Generation conflict → GENERATION_CONFLICT; данные не перезаписываются.
- Restore failure → rollback (тест «rolls back a restore when its durable commit marker cannot be saved»).
- Crash/power-loss: recovery-контур реализован (journal + startup recovery) в mock-среде; реальный crash — HOST-ONLY.
- Unknown fields: сохраняются при миграции, не отбрасываются (regression-тест Task 25).

## 8. Security/data integrity review

- Path traversal: safeName нормализует имена входов ZIP (`zip-container.ts:286–295`); nesting depth ≤ 3.
- Бюджеты DoS: 50 MiB archive / 150 MiB uncompressed / 10 000 entries — принудительно при декодировании.
- Целостность: SHA-256 (+ legacy FNV-1a для совместимости) при упаковке/проверке пакета.
- CAS/serialized writes исключают lost updates между сессиями.
- PII/секреты: формат пакета не содержит окружения и токенов (package-format тесты).

## 9. Testing evidence

| Проверка | Команда | Результат |
|---|---|---|
| Полный persistence-контур | `npx vitest run tests/unit/persistence tests/integration/stage7-backup.test.ts tests/integration/stage7-editor-save.test.ts tests/integration/stage7-export-selection.test.ts tests/integration/stage7-import-pipeline.test.ts tests/integration/stage7-library.test.ts tests/integration/stage7-package-actions.test.ts tests/unit/stage7-handler-wiring.test.ts --reporter=dot` @ `4a1ce1b…` | **EXIT 0; 18 test files / 135 tests** (лог `/tmp/stage7-tests.log`, прогон 2026-12-06) |
| Полный gate | `npm run check` | EXIT 0; 42 files / 293 tests (`/tmp/t27-gate.log`) |
| Matching CI | [47667183262](https://github.com/MyFajr/2esds/actions/runs/47667183262) | completed SUCCESS, headSha `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` (live `gh run list` 2026-12-06) |

Ключевые тесты:
- `tests/unit/stage7-handler-wiring.test.ts` (6 тестов): durable write failure → warning не success; unavailable storage; «does not report success» false-success prevention; host file integration.
- `tests/integration/stage7-package-actions.test.ts`: rollback restore (строки 60–104), export validation, per-record conflict actions, cancel без мутации.
- `tests/unit/persistence/migrations.test.ts`: v1→v2 цепочка, unknown fields, save failure (regression Task 25, коммит `4a1ce1b…`).
- `tests/unit/persistence/zip-container.test.ts`: safeName, бюджеты, глубина вложенности.

## 10. Runtime / platform / performance

| Область | Статус | Обоснование |
|---|---|---|
| CI/mock (unit+integration, jsdom/fs-mock) | **PASS** | см. §9 |
| Реальные системные диалоги host | **HOST-ONLY** | `PackageFileIO` мокается; живые диалоги не проверены |
| Живой `onExternalSettingsChange` | **HOST-ONLY** | Требует работающего Obsidian |
| Reload плагина / real device streams | **HOST-ONLY** | — |
| Crash/power-loss на реальном устройстве | **HOST-ONLY** | Recovery-логика проверена в mock |
| Android JS heap / CPU / performance | **NOT MEASURED** | Измерений нет; константы ZIP-бюджетов — лимиты, не benchmarks |

## 11. Findings

- AUD-001 — INFO (Task 25), перепроверено на `4a1ce1b…`: фикс присутствует через предка `52af955`.
- AUD-002 — HOST-ONLY/NOT VERIFIED (host-остатки, подтверждены в §10).
- AUD-003 — NOT MEASURED (performance, подтверждено в §10).
- AUD-004 — P3 CLOSED (Task 25): 7.7 кейс-карта + 3 regression-теста на HEAD, matching CI.
- AUD-006 — P3 OPEN (22 Stage 7 action IDs без handlers; часть underlying capabilities требует отдельной реализации).
- AUD-008 — P2 OPEN (Activity Log UI использует volatile diagnostics log вместо persistent ActivityEvent).
- AUD-009 — P2 OPEN (user-level Undo/Redo и version restore не реализованы; recovery journal не заменяет их).
- Новых READY-дефектов в исходном Task 27 scope не было; AUD-008/009 обнаружены дополнительной проверкой соответствия action semantics первичной спецификации. Реестр: `../STAGE_1_7_FINAL_AUDIT_FINDINGS.md`.

## 12. Unverified / residual items

| Residual | Причина | Следующий шаг |
|---|---|---|
| Системные диалоги, external settings change, reload, device streams, реальный crash | HOST-ONLY | Владелец на реальном Obsidian |
| Android heap/CPU/perf | NOT MEASURED | Владелец / отдельная задача |
| Wiring 22 действий | AUD-006 OPEN | Отдельная задача |
| Persistent Activity Log UI | AUD-008 OPEN | Подключить actions к `LibraryRepository.listActivity/clearActivity` и тестировать durable save |
| User-level Undo/Redo/version restore | AUD-009 OPEN | Отдельная задача по snapshot/history model |

## 13. Stage conclusion

Доказано на финальном SHA: schema v2 + миграции, CAS/readback/rollback, CRUD/trash/references, favorites/recents/activity, ZIP-безопасность/бюджеты/журнал, backup/recovery, действие → persistence → reload — 135/135 persistence-тестов, полный gate 293/293, matching CI SUCCESS.
Частично/не доказано: host/device runtime (owner accepted deferral after Stage 8), performance (owner accepted deferral; NOT MEASURED), UI wiring 22 actions (AUD-006), persistent Activity Log UI (AUD-008), user-level Undo/Redo/version restore (AUD-009).
Статус Stage 7 persistence core: **технически закрыт (CI/mock-level)**. Owner acceptance от 2026-12-06 получен для persistence scope; host/device/performance проверки приняты владельцем как отложенные до завершения Stage 8, но не объявляются технически выполненными. AUD-006/008/009 остаются открытыми.


## Owner decision after Task 27 audit — 2026-12-06

Владелец принял Stage 7 persistence scope. Все проверки, требующие участия владельца, Obsidian Desktop/Android, реального устройства, host dialogs/reload/device streams/crash-power-loss и Android heap/CPU/performance, перенесены на период после Stage 8 и больше не блокируют текущую приёмку. Их evidence-статусы остаются HOST-ONLY / NOT VERIFIED / NOT MEASURED; это не утверждение, что проверки уже выполнены. AUD-006, AUD-008 и AUD-009 остаются отдельными техническими остатками.

---

## Task 28 addendum (2026-12-06) — AUD-009 закрыт; AUD-006/008 закрыты в Stage 6-области

Разделы выше — исторический снапшот на дату Task 27 (baseline `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd`) и не переписываются задним числом. Обновления по результатам Task 28 (код — ветка `work/aud-006-009-closure` @ `d39d63c28180f55db01036149f628d77f9d40486`, CI [47685552488 SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47685552488) на том же SHA; полный gate 47 файлов / 340 тестов EXIT=0):

- **AUD-009: CLOSED** — реализован durable user-level Undo/Redo и версии объектов @ `d39d63c`: полные before/after payload (ADR-003, выбор против in-memory/inverse-patch/event-sourcing), CAS по revision (`current.revision === entry.after.revision`), stale/missing запись — typed warn + discard (documented retention policy); undo восстанавливает before-состояние как НОВУЮ ревизию и переносит запись в redo-стек; restore версии — НОВАЯ ревизия (история сохраняется); redo-хвост инвалидируется per-record по (kind, recordId); retention 20 версий/запись и 50 записей стека; опциональные поля `LibrarySnapshot.objectVersions/undoEntries/redoEntries` без bump CURRENT_SCHEMA_VERSION (v2); все операции проходят тот же durable write/readback путь (fail-closed при write/readback failure). Handlers: `action.operation.undo/redo`, `action.object.versions.open`, `action.object.version.restore`. Тесты: `tests/unit/stage7-undo-redo.test.ts` (9), `tests/unit/stage7-object-versions.test.ts` (10). Попутно исправлены 2 реальных интеграционных дефекта, вскрытых новыми полями: `parseSnapshot` (json-library-io.ts) отбрасывал неизвестные ключи → durable readback падал `OUTCOME_UNKNOWN`; `restoreBackup` (backup-restore.ts) сравнивал полный snapshot с package-снимком → `BACKUP_SNAPSHOT_MISMATCH`.
- **AUD-006 (Stage 7 часть): CLOSED** — 22 Stage 7 canonical Action ID реализованы (детали — Stage 6 addendum; import-пайплайн, export, trash.empty, migration.run, operation report, activity-log, versions/undo/redo).
- **AUD-008: CLOSED** — Activity Log UI переведён на durable Activity History (детали — Stage 6 addendum).

Известное ограничение (ADR-003): `moveToCategory`/`updateTags` не проходят через capture — undo после них вернёт typed stale/missing discard; retention отбрасывает старейшие версии/записи. Host/device (AUD-002) и performance (AUD-003) остаются NOT VERIFIED / NOT MEASURED (owner-accepted deferral до после Stage 8). OWNER ACCEPTANCE не заявляется.
