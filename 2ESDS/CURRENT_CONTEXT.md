# 2ESDS — CURRENT_CONTEXT

**Версия формата:** 1.0  
**Обновлено:** 3 декабря 2026  
**Последняя проверка GitHub:** 3 декабря 2026  
**Назначение:** единственная краткая точка входа для нового чата по проекту 2ESDS.  
**Подробная спецификация автосохранения:** [ТЗ_АВТОСОХРАНЕНИЕ_КОНТЕКСТА_ИИ.md](./ТЗ_АВТОСОХРАНЕНИЕ_КОНТЕКСТА_ИИ.md)

> Этот файл — рабочая карта, а не замена первичных ТЗ и ADR. Факты ниже разделены по статусам. Старые сводки использовать как историю, а не как гарантию текущего состояния.

## 1. Краткое состояние

2ESDS — Obsidian-плагин English Study Design Studio. Stage 2 синхронизирован в Stage 4 merge-коммитом `ca156a79a0dc54c341814a851a4b5641eb9d5b93`. После этого выполнен formatting-only коммит `ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec` (Prettier, 44 файла). PR #10 и PR #14 остаются открытыми; PR #14 — Draft. Stage 4 **не принята**: автоматические quality gates на текущем HEAD зелёные (CI #106/#107 SUCCESS, включая Format check). Runtime QA (Reading View, Live Preview, Android) владелец отложил; сейчас не запускать без отдельного разрешения.

Параллельно ведётся документальный Этап 0 системы автосохранения контекста ИИ: спецификация опубликована, `CURRENT_CONTEXT.md` поддерживается. MCP-сервис пока не реализован.

## 2. Репозитории

- Код плагина: https://github.com/MyFajr/2esds
- ТЗ, ADR, сводки и контекст: https://github.com/MyFajr/TZ
- Ветка документации: main

## 3. Актуальные ветки, PR и CI

Проверено через GitHub API 3 декабря 2026.

| Поток | Ветка / PR | HEAD | Статус PR | CI |
|---|---|---|---|---|
| Stage 2 | feature/phase-2-semantic-classes / [PR #10](https://github.com/MyFajr/2esds/pull/10) | b3692a2f1bc6355f914b684a9bf21c7f53d4dba7 | OPEN, не merged | #97 SUCCESS |
| Stage 4 | feature/phase-4-rendering-engine / [PR #14](https://github.com/MyFajr/2esds/pull/14) | **ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec** | OPEN, DRAFT, не merged | **#106 SUCCESS**, **#107 SUCCESS** |

CI на formatting-коммите:
- Push run: https://github.com/MyFajr/2esds/actions/runs/47042065304 (Format check **success**)
- PR run: https://github.com/MyFajr/2esds/actions/runs/47042072889

**Важно:** CI SUCCESS подтверждает автоматические проверки соответствующих коммитов, но не реальную работу плагина в Obsidian Desktop/Android.

## 4. Синхронизация Stage 2 → Stage 4

**Статус: DONE** (3 декабря 2026).

- Двухродительский merge: `ca156a79a0dc54c341814a851a4b5641eb9d5b93`.
- Резервная ветка: `backup/phase-4-before-stage-2-sync-2026-12-03` → `0a0135ecc862b82cacbd17955ec58b1d4b479c6e`.
- PR #10 не изменён. PR #14 head обновлён до merge, затем до formatting-коммита. main не менялся.
- ADR-002 в Stage 4 совпадает со Stage 2, статус **PROPOSED**. Production parser не создавался.

## 5. Stage 2 — подтверждённое состояние

- Ровно 30 утверждённых semantic IDs и 5 смысловых групп.
- Типизированный реестр, матрица совместимости, диагностика и тесты.
- Матрица: 32 ALLOWED, 12 DISALLOWED, 39 CONTEXTUAL, 352 UNDECIDED.
- 352 UNDECIDED не являются ошибкой и не превращаются автоматически в ALLOWED.
- PR #10 открыт, не слит; CI #97 SUCCESS.

## 6. Stage 4 — состояние и оставшиеся проверки

Реализованы: validators, Render Plan, Palette Engine, Background Engine, Effect Runtime, Reading View integration, Live Preview adapter scaffold, lifecycle/cleanup, automated tests, документация.

### 6.1. Сборка и качество — VERIFIED (3 декабря 2026)

| Проверка | Результат | Доказательство |
|---|---|---|
| Typecheck | PASS | локально + CI #106/#107 |
| Lint | PASS, 0 errors, 2 warnings (`obsidianmd/prefer-instanceof`) | локально + CI |
| Format check | **PASS** | CI #106 step «Format check» success; локально `prettier --check .` clean |
| Tests | PASS — 9 files, 80 tests | локально + CI |
| Build | PASS | локально + CI |
| Полный `npm run check` | **PASS** | локально после formatting-коммита |

Formatting-only commit:
- SHA: `ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec`
- Parent: `ca156a79a0dc54c341814a851a4b5641eb9d5b93`
- 44 файла, только стиль Prettier; JSON fixture content-hash до/после совпали
- Сообщение: `style(phase-4): apply Prettier to resolve format:check failures`

A1 pure performance (REPORTED, не на устройстве пользователя): p50/p95 ms на Ubuntu/Node 24 — validatePaletteV2 0.0147/0.0230; validateBackgroundV1 0.0076/0.0137; buildRenderPlan 0.0109/0.0247; buildScopedStylesheet 0.0295/0.0730 (30 roles, 4 layers).

Build output: `main.js` ~124237 bytes; `manifest.json` version 0.1.0, minAppVersion 1.5.0, isDesktopOnly false; styles.css не создаётся (CSS runtime inject).

**Известные ограничения реализации:**
- Live Preview adapter — scaffold; `createLivePreviewExtensions()` возвращает пустой массив.
- Нет UI выбора/активации Palette и Background (Stage 5); для Runtime QA нужна активация через `getStylingController().activate(...)`.
- ADR-002 PROPOSED → нет production parser и semantic CM6 decorations.

### 6.2. Следующие шаги и ограничения

- Runtime QA Reading View / Live Preview / Android — **не запускать** без отдельного разрешения владельца.
- Не начинать Stage 5–7 до приёмки текущих этапов.
- 2 lint warnings (`prefer-instanceof`) — вне formatting-задачи; исправление по отдельному согласованию.
- Не менять ADR-002, 30 IDs, архитектуру, CI workflow, main.

## 7. ADR-002 — обязательные решения

- Кандидат inline-разметки: `[содержимое]{.st-le}`; несколько классов: `[beautiful]{.st-le .st-fo}`.
- Блоки: нативные Obsidian Callouts (решение владельца); `:::` исключён из ESDS.
- Статус: **PROPOSED**. Production parser и semantic CM6 decorations запрещены до ACCEPT.

## 8. Жёсткие ограничения (кратко)

- Не менять 30 Semantic IDs / 5 групп.
- Не смешивать Palette и Background; не вводить Light/Dark варианты.
- Не задавать фоны ячеек/строк/колонок таблиц.
- Не реализовывать 32 декоративных Callout; не использовать `:::` как синтаксис 2ESDS.
- Не создавать production parser до принятия ADR-002.
- Не force-push; не merge PR #10/#14 без решения владельца; не трогать main.

## 9. Следующее конкретное действие

1. Владелец: Runtime QA Reading View на Desktop (инструкция уже выдана: установить `main.js`+`manifest.json`, activate через DevTools, критерии PASS/FAIL).
2. По результатам — Live Preview (в рамках ADR-002) и Android.
3. Опционально: исправление 2 lint warnings отдельным коммитом.

**Правило для нового чата:** сначала прочитать этот файл. Затем проверить актуальность GitHub-статусов. Не просить владельца повторно подтверждать уже выданные разрешения и не начинать проект заново.
