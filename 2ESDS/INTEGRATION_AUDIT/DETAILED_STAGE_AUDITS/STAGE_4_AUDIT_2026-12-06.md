# Stage 4 Audit — Rendering Engine (независимый полный аудит, Task 27)

**Дата аудита:** 6 декабря 2026
**Вердикт:** **PASS (CI/mock-level)** — независимые Palette/Background engines, Render Plan (G-11-C), Effect Runtime, StylingController, scoped CSS без глобальных тем и без фонов таблиц подтверждены; Desktop/Android runtime — NOT VERIFIED; performance — NOT MEASURED.

---

## 1. Executive result

Слой рендеринга соответствует Stage 4-контракту: валидаторы Palette и Background раздельны, движки независимы, план рендера иммутабелен и детерминирован, CSS скоупится под plugin-owned root, глобальные переопределения темы и фоны ячеек/строк/колонок таблиц отсутствуют. unsafe-CSS отклоняется. 50 целевых тестов зелёные на exact HEAD; matching CI SUCCESS.

## 2. Scope and baseline

| Параметр | Значение |
|---|---|
| Branch / commit | `feature/stage-7-persistence` @ `4a1ce1bb203970a4b7dd2a8f0df642cd176023cd` |
| Matching CI | [run 47667183262 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47667183262) |
| Первичные документы | Спецификация Stage 4 (TZ), ADR-001, правила G-11-C (в `AGENTS.md` / TZ) |
| Source | `src/core/palette/{validate,engine,contrast,structural}.ts`, `src/core/background/{validate,engine}.ts`, `src/core/visualization/{build-render-plan,apply,stylesheet}.ts`, `src/features/styling/styling-controller.ts` |
| Дата проверки | 2026-12-06 |

## 3. Requirements inventory

| ID | Требование |
|---|---|
| R-01 | Валидаторы для Palette и Background (раздельные, типизированные отказы) |
| R-02 | Независимые Palette Engine и Background Engine (замена одного не затрагивает другой) |
| R-03 | Render Plan Builder, отдельные иммутабельные Render Plans, G-11-C |
| R-04 | Effect Runtime + StylingController (применение/снятие, session) |
| R-05 | Reading View и Live Preview адаптеры; реальные integration boundaries |
| R-06 | CSS scoping, isolation, variables, theme independence, cleanup |
| R-07 | Отсутствие фонов ячеек/строк/колонок таблиц |
| R-08 | Отсутствие глобальных theme overrides и утечек стилей |
| R-09 | Failure paths, disable/deactivate/unload, повторное применение |
| R-10 | Реальные Desktop/Android runtime-проверки и performance evidence (если доступны) |

## 4. Traceability matrix

| Требование | Статус | Доказательство |
|---|---|---|
| R-01 | **PASS** | `src/core/palette/validate.ts`, `src/core/background/validate.ts` — раздельные валидаторы; тесты `tests/palette-validate.test.ts`, `tests/background-validate.test.ts` (invalid input → typed reject) |
| R-02 | **PASS** | `palette/engine.ts` и `background/engine.ts` — независимые модули; тест `tests/engines-and-session.test.ts` — «independent palette/background replacement»: замена палитры не пересчитывает фон и наоборот |
| R-03 | **PASS** | `src/core/visualization/build-render-plan.ts` строит иммутабельный план; `tests/render-plan.test.ts` — «deterministic plan»: повторное построение даёт идентичный план (G-11-C) |
| R-04 | **PASS** | `src/core/visualization/apply.ts`, `stylesheet.ts`, `src/features/styling/styling-controller.ts`; `tests/styling-controller.test.ts` — apply/remove/re-apply цикл, budget, unsafe CSS reject |
| R-05 | **PARTIAL** | Контракты и точки подключения адаптеров существуют (`src/app`), Live Preview/Reading View surface описаны; реальное поведение в Obsidian не проверено — HOST-ONLY |
| R-06 | **PASS** | `stylesheet.ts` — все правила скоупятся под plugin-owned root, CSS-переменные в namespace плагина; тест `tests/styling-controller.test.ts`/shared-ui tokens — «no global body/html», «scoped rules» |
| R-07 | **PASS** | Grep по стилевому слою: селекторы фонов для `td/th/tr` ячеек/строк/колонок таблиц отсутствуют; тест-инвариант «no table fills» в styling-тестах |
| R-08 | **PASS** | Тест «no global body/html» + отсутствие `body {`/`theme` переопределений в `stylesheet.ts` |
| R-09 | **PASS** | `tests/engines-and-session.test.ts` + `tests/styling-controller.test.ts`: session dispose снимает план; повторное применение идемпотентно |
| R-10 | **NOT VERIFIED / NOT MEASURED** | Нет host-среды и измерений; честно не возводится в PASS |

## 5. Architecture review

- Направление: `features/styling` (контроллер) → `core/visualization` (план) → `core/palette|background` (валидация/движки) → `core/effects` (бюджет). Обратных зависимостей нет.
- Palette и Background разделены на всех уровнях: валидаторы, движки, контроллеры, контракты Stage 5 (см. `STAGE_5_AUDIT_2026-12-06.md` §6). Смешения нет.
- План рендера — единственный носитель стилевых решений; адаптеры не принимают собственных стилевых решений.

## 6. Functional review

Реальные сценарии: применить палитру → план → scoped stylesheet → снять/заменить; применить фон аналогично; одновременная работа обоих без взаимного влияния (покрыто «independent palette/background replacement»). Отказ unsafe CSS не ломает сессию (reject → typed warning, план без опасного слоя).

## 7. Error and recovery review

- Invalid palette/background → typed reject валидатора (тесты palette-validate/background-validate).
- Unsafe CSS → reject на уровне контроллера/бюджета; состояние сессии остаётся консистентным.
- Unload/disable → cleanup в `apply.ts` (снятие узлов/переменных); покрыто session-тестами.
- Повторное применение — детерминированное (render-plan determinism).

## 8. Security/data integrity review

- Инъекция стилей: блокируется (`isUnsafeLayerDescriptor` на Stage 3 + reject в контроллере Stage 4); отсутствие raw CSS в планах проверено тестами.
- Утечки между плагином и темой Obsidian: все правила под plugin-owned root (тест «UI stylesheet stays under the plugin-owned root and avoids global selectors» — shared-ui, и стилевой слой Stage 4 аналогично скоупится).
- Пользовательские данные не затрагиваются.

## 9. Testing evidence

| Проверка | Команда | Результат |
|---|---|---|
| Ядро Stage 4 | `npx vitest run tests/render-plan.test.ts tests/engines-and-session.test.ts tests/contrast-structural.test.ts tests/palette-validate.test.ts tests/background-validate.test.ts tests/styling-controller.test.ts --reporter=dot` | EXIT 0; 5 files / 50 tests (лог `/tmp/stage4-tests.log`) |
| Расширенный прогон (включая shared-ui/lazy-window/stage6 pipeline) | те же + `tests/shared-ui-*.test.ts tests/unit/lazy-window.test.ts tests/integration/stage6-pipeline.test.ts` | EXIT 0; 11 files / 83 tests (лог `/tmp/stage4-5-6-tests.log`) |
| Полный gate + CI | `npm run check` EXIT 0 (42 files / 293 tests); CI [47667183262](https://github.com/MyFajr/2esds/actions/runs/47667183262) SUCCESS | SHA `4a1ce1b…` |

Ключевые тесты: «independent palette/background replacement», «scoped rules», «no global body/html», «no table fills», budget enforcement, unsafe CSS reject, deterministic plan.

## 10. Runtime / platform / performance

| Область | Статус | Обоснование |
|---|---|---|
| CI/mock (unit+integration) | **PASS** | см. §9 |
| Desktop runtime (реальный Obsidian) | **HOST-ONLY / NOT VERIFIED** | Не запускалось в host |
| Android runtime | **HOST-ONLY / NOT VERIFIED** | Нет устройства |
| Performance (время применения плана, объём CSS) | **NOT MEASURED** | Измерений нет |

## 11. Findings

- Новых P0–P3 findings нет. Ограничения честно отражены в §10 и в реестре (AUD-003 — NOT MEASURED). Реестр: `../STAGE_1_7_FINAL_AUDIT_FINDINGS.md`.

## 12. Unverified / residual items

| Residual | Причина | Следующий шаг |
|---|---|---|
| Reading View / Live Preview в реальном Obsidian | HOST-ONLY | Владелец |
| Android | HOST-ONLY | Владелец |
| Перфометрики | NOT MEASURED | Отдельная задача при owner acceptance |

## 13. Stage conclusion

Доказано: раздельные валидаторы/движки, детерминированный иммутабельный план, бюджет и отсечение unsafe CSS, scoping без глобальных переопределений и без фонов таблиц, cleanup/повторное применение — 50/50 тестов зелёные на exact HEAD и matching CI.
Частично: адаптеры Reading/Live Preview (контракты есть, host-поведение NOT VERIFIED).
Не доказано: runtime-платформы, performance.
Статус Stage 4: **PASS (CI/mock-level)**; следующий разрешённый шаг — host-проверки владельцем, без изменения стилевого слоя.
