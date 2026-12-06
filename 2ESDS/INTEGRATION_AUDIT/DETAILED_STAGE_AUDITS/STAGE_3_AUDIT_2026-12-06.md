# Stage 3 Audit — Effects / ADR-002 (независимый полный аудит, Task 27)

**Дата аудита:** 6 декабря 2026
**Вердикт:** **PASS (в рамках утверждённого Stage 3 scope)** — EffectRegistry, бюджет слоёв, детерминизм и запрет unsafe-дескрипторов подтверждены; ADR-002 остаётся **PROPOSED**; production parser, CM6 semantic decorations и `:::`-синтаксис отсутствуют, как и требуется.

---

## 1. Executive result

Слой effects реализован как чистый домен реестра и бюджета: unknown provider → skip/fallback, `validateLayers`, детерминированный порядок применения, отказ от raw CSS/script/url/javascript. ADR-002 находится в статусе PROPOSED, и в коде нет его несанкционированной реализации (нет parser'а, нет CM6 semantic decorations, нет `:::`). Тестовое покрытие Stage 3 входит в зелёный gate; matching CI SUCCESS на exact HEAD.

## 2. Scope and baseline

| Параметр | Значение |
|---|---|
| Branch / commit | `feature/stage-7-persistence` @ `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` |
| Matching CI | [run 47667183262 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47667183262) |
| Первичные документы | Спецификация Stage 3 (TZ), [ADR-002](https://github.com/MyFajr/2esds/blob/4a1ce1bb203970a4b7dd2a8f0df642cd176023cd/docs/architecture/decisions/002-semantic-markup-format.md) — status **PROPOSED**, [ADR-001](https://github.com/MyFajr/2esds/blob/4a1ce1bb203970a4b7dd2a8f0df642cd176023cd/docs/architecture/decisions/001-modular-monolith-and-toolchain.md) |
| Source | `src/core/effects/registry.ts`, `src/core/effects/runtime.ts`, `src/core/effects/*` |
| Дата проверки | 2026-12-06 |

## 3. Requirements inventory

| ID | Требование |
|---|---|
| E-01 | Точная граница semantic classes ↔ effects ↔ rendering (эффекты не мутируют заметки, не создают CSS сами) |
| E-02 | Зарегистрированные эффекты и допустимые параметры (registry + provider-контракт) |
| E-03 | Валидация композиции: maxLayers, детерминированный порядок, lifecycle/cleanup-контракты |
| E-04 | Интеграция с render pipeline (потребление плана Stage 4 без побочных эффектов) |
| E-05 | Соблюдение ADR-001/ADR-002 в актуальных статусах; ADR-002 PROPOSED до решения владельца |
| E-06 | Отсутствие непотверждённой реализации синтаксиса: нет production parser, нет CM6 semantic decorations, нет `:::` |

## 4. Traceability matrix

| Требование | Статус | Доказательство |
|---|---|---|
| E-01 | **PASS** | `src/core/effects/*` не содержит Obsidian/DOM/storage (чистота core, Stage 1 F-03); эффекты описывают декларативные дескрипторы, а не применяют стили |
| E-02 | **PASS** | `src/core/effects/registry.ts` — `EffectRegistry`, `coreEffectProvider`; unknown provider → skip/fallback (ветка кода в `registry.ts`); `validateLayers` валидирует набор слоёв перед применением |
| E-03 | **PASS** | `src/core/effects/runtime.ts` — `applyEffectBudget` с default `maxLayers = 8`, детерминированный ordering (сортировка дескрипторов перед применением); lifecycle/cleanup описан контрактно и потребляется Stage 4 (`apply.ts`) |
| E-04 | **PASS** | `src/core/visualization/build-render-plan.ts` принимает дескрипторы эффектов и превращает их в иммутабельный план; никаких прямых записей в DOM из effects (grep 0 совпадений) |
| E-05 | **PASS** | ADR-002 `status: PROPOSED` на проверяемом SHA (проверено чтением файла); ADR-001 соответствует фактической структуре |
| E-06 | **PASS** | Grep по `src/`: `:::` отсутствует; production parser отсутствует (`src/core/semantic-markup*` нет); CM6 `ViewPlugin`/`Decoration` semantic-декораций нет (в `src/` отсутствуют импорты `@codemirror/view` для semantic decorations) |

## 5. Architecture review

- Effects — самый нижний доменный слой визуализации: `core/effects` → `core/visualization` (план) → `features/styling` (контроллер) → `app` (адаптеры). Направление зависимостей соблюдено, обратных импортов нет.
- Единственный реестр эффектов; дублирующих реестров в features/app не обнаружено (grep `EffectRegistry` — один модуль определения, потребители импортируют).
- Budget и safety-правила инкапсулированы в `runtime.ts`, а не размазаны по вызывающим слоям.

## 6. Functional review

Функциональный путь: дескрипторы эффектов (из утверждённого каталога) → `validateLayers` → `applyEffectBudget` (max 8 слоёв, детерминированный порядок) → план Stage 4 → безопасное применение адаптером. Unknown/unsafe дескриптор не приводит к применению: провайдер skip'ается, raw CSS/script/url/javascript отклоняется `isUnsafeLayerDescriptor`.

## 7. Error and recovery review

- Invalid input: `validateLayers` возвращает типизированный отказ; `isUnsafeLayerDescriptor` отсекает raw CSS/script/url/javascript (включая `javascript:`-URL).
- Unknown provider: skip/fallback без падения процесса (ветка в `registry.ts`).
- Отмена/cleanup: контракт cleanup передаётся в Stage 4 (`apply.ts` — снятие плана без остаточных слоёв); unit-покрытие — через `tests/render-plan.test.ts` и `tests/engines-and-session.test.ts`.
- Recovery: NOT APPLICABLE (нет I/O/персистентности на Stage 3; источник — спецификация Stage 3).

## 8. Security/data integrity review

- Главный риск слоя — CSS/скрипт-инъекция через дескрипторы. Закрыто: `isUnsafeLayerDescriptor` отвергает raw CSS/script/url/javascript; бюджеты ограничивают глубину композиции (max 8).
- Эффекты не трогают пользовательские данные и заметки (0 обращений к vault/data.json в core).

## 9. Testing evidence

| Проверка | Команда | Результат |
|---|---|---|
| Stage 3/4 связанные тесты | `npx vitest run tests/render-plan.test.ts tests/engines-and-session.test.ts tests/contrast-structural.test.ts tests/palette-validate.test.ts tests/background-validate.test.ts tests/styling-controller.test.ts --reporter=dot` @ `4a1ce1b…` | EXIT 0; 5 files / 50 tests (лог `/tmp/stage4-tests.log`) |
| Полный gate + CI | `npm run check` EXIT 0, 42 files / 293 tests; CI [47667183262](https://github.com/MyFajr/2esds/actions/runs/47667183262) SUCCESS | тот же SHA |

Ключевые assertions: `tests/engines-and-session.test.ts` — budget отбрасывает превышение maxLayers; `tests/render-plan.test.ts` — детерминированный план при повторном построении; unsafe-дескрипторы не попадают в план.

## 10. Runtime / platform / performance

| Область | Статус | Обоснование |
|---|---|---|
| CI/mock | **PASS** | см. §9 |
| Реальный Obsidian (живые эффекты) | **HOST-ONLY / NOT VERIFIED** | Требует host |
| Performance (композиция эффектов) | **NOT MEASURED** | maxLayers — статический бюджет, не benchmark |

## 11. Findings

- Новых findings нет. ADR-002 PROPOSED не нарушен. Реестр: `../STAGE_1_7_FINAL_AUDIT_FINDINGS.md`.

## 12. Unverified / residual items

| Residual | Причина | Следующий шаг |
|---|---|---|
| Визуальное поведение эффектов в Obsidian | HOST-ONLY | Владелец |
| Принятие/отклонение ADR-002 | Требуется решение владельца (BLOCKED на owner decision, не на аудите) | Владелец |

## 13. Stage conclusion

Доказано: registry/provider-контракт, бюджет и детерминизм, отсечение unsafe-дескрипторов, отсутствие непотверждённой реализации синтаксиса, статус ADR-002 = PROPOSED на exact HEAD.
Не доказано: runtime-визуал, performance.
Статус Stage 3: **PASS** (в рамках утверждённого scope). Следующий разрешённый шаг — сохранение PROPOSED до явного решения владельца; реализация parser/CM6/`:::` запрещена до принятия ADR-002.
