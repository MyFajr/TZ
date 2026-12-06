# Task 33 — Findings and Remediation

Аудит: независимая глубокая повторная проверка Stage 1–7 (репозиторий `MyFajr/2esds`).
База: `c5745cfb47a17529dcf2867cf1fda27252caf5a2`. Финал: `451a1d22b8154d347686611d21012abb3187d5fd`.

## Сводка

| Категория | Количество |
|---|---|
| Подтверждённые дефекты, исправленные в scope | 2 (P3×2) |
| Предупреждения lint, внесённые Task 33 и устранённые | 3 (+3 → 43 = baseline) |
| Информационные наблюдения (не дефекты) | 2 |
| Незакрытые P0/P1/P2/P3 | **0** |
| Deferred / вне scope | 3 (честно перечислены ниже) |

## Исправленные дефекты

### T33-F-001 — Устаревший комментарий-триггер в `apply.ts` (P3, doc-consistency)
- **Обнаружение:** `src/core/visualization/apply.ts:1` содержал строку «Temporary trigger for the formatting workflow; removed after commit readback.» — остаточный маркер workflow-автоматизации Task 32, не имеющий отношения к производственному коду. Единственный маркер класса TODO/FIXME/trigger во всём `src/`.
- **Влияние:** нулевое функциональное; дезориентирует читателя исходников и ломает инвариант «в `src/` нет рабочих маркеров».
- **Исправление:** строка удалена. Commit `674f448a0ff4e32706a35ca6a63071c2765a16dd`.
- **Regression:** `tests/unit/stage4-source-hygiene.test.ts` — тест читает исходник `apply.ts` через vite `?raw` и отвергает оба фрагмента маркера.

### T33-F-002 — No-op блок в `style-injector.ts` (P3, dead code)
- **Обнаружение:** `src/platform/obsidian/styles/style-injector.ts` содержал пустой условный блок `if (root.style?.setProperty) { /* только комментарий */ }` — проверка возможности без единого действия в ветке. Мёртвый код, вводящий в заблуждение (выглядит как готовая точка расширения, но ничего не делает).
- **Влияние:** нулевое функциональное (проверено: удаление не меняет поведение; полный gate зелёный до и после).
- **Исправление:** блок удалён. Commit `7b5cdec93c5e6848a8a39c75687a5653d200176a`.
- **Regression:** тот же hygiene-тест отвергает повторное появление паттерна `if (root.style?.setProperty)` в `style-injector.ts`.

### T33-L-001 — Lint delta от тестовой инфраструктуры Task 33 (P4, устранено немедленно)
- **Обнаружение:** первая редакция regression-теста использовала `node:fs`, `node:path` и `__dirname`, что добавило **+3 предупреждения** eslint (`obsidianmd/no-nodejs-modules` ×2, `no-undef` ×1) к baseline 43.
- **Требование ТЗ §16:** новые предупреждения, внесённые Task 33, исправлять; существующие не подавлять.
- **Исправление:** тест переписан на нативные для vite/vitest `?raw`-импорты (без Node API), добавлен `tests/vite-raw.d.ts`. Commit `451a1d22b8154d347686611d21012abb3187d5fd`. Итог: **0 errors / 43 warnings — ровно baseline Task 32**.

## Верифицированные наблюдения (не дефекты)

### T33-I-002 — ADR-002: противоречие снято
- Формулировки ACCEPTED/PROPOSED описывают **два разных решения**: (1) приём формата семантической разметки — ACCEPTED (append-only аддендум Task 32, делегированное решение D1); (2) inline-грамматика (bracketed spans) как кандидат будущей реализации — остаётся PROPOSED до отдельного implementation acceptance gate.
- Проверка `grep -rn "PROPOSED" src/ tests/` — пусто; устаревших ссылок нет. Production parser/CM6 semantic decorations не реализованы. Действий не требуется.

### T33-I-001 — npm audit: 10 advisories только в dev-зависимостях
- `npm audit`: 10 advisories (8 moderate, 2 critical) — vitest/@vitest/mocker, tinypool, minimatch (внутри eslint-плагинов), moment (внутри eslint-plugin-obsidianmd).
- `npm audit --omit=dev`: **found 0 vulnerabilities** — продакшн-зависимости плагина чисты; в рантайме плагина сторонних зависимостей нет.
- `npm audit fix --force` сломал бы версии dev-инструментов (vitest major) и не входит в минимальный корректный объём Task 33. Зафиксировано как информационное; владелец может запланировать плановый апгрейд dev-инструментов.

## Deferred / вне scope (честный перечень)

1. **Device/host QA и performance-измерения** — исключены из DoD решением владельца (§15, §9.91/§9.92 контекста); не выполнялись и не имитировались. Статус: HOST/DEVICE OWNER-CLOSED; PERFORMANCE NOT MEASURED.
2. **Апгрейд dev-зависимостей** (см. T33-I-001) — вне минимального scope, риск ломки dev-инструментов без выгоды для продакшн-поверхности. ACCEPTED.
3. **Реализация inline-разметки и утверждение per-class scope** — будущая работа, разблокированная решением D1, но не требуемая Task 33; per-class применимость 30 классов — остающийся gate вне задач аудита.

## Проверка «до/после»

| Параметр | До Task 33 (`c5745cf…`) | После Task 33 (`451a1d22…`) |
|---|---|---|
| Тесты | 54 files / 426 tests EXIT=0 | 55 files / 428 tests EXIT=0 |
| ESLint | 0 errors / 43 warnings | 0 errors / 43 warnings |
| Маркеры-триггеры в `src/` | 1 (F-001) | 0 |
| No-op блоки в Stage 4 | 1 (F-002) | 0 |
| CI | success (Task 32) | success на exact final SHA (run 47705411881) |
| Поведение плагина | — | без изменений (только удаление мёртвого кода/комментария + тесты) |
