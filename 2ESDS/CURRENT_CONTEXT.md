# 2ESDS — CURRENT_CONTEXT

**Версия формата:** 1.0  
**Обновлено:** 3 декабря 2026  
**Последняя проверка GitHub:** 3 декабря 2026  
**Назначение:** единственная краткая точка входа для нового чата по проекту 2ESDS.  
**Подробная спецификация автосохранения:** [ТЗ_АВТОСОХРАНЕНИЕ_КОНТЕКСТА_ИИ.md](./ТЗ_АВТОСОХРАНЕНИЕ_КОНТЕКСТА_ИИ.md)

> Этот файл — рабочая карта, а не замена первичных ТЗ и ADR. Факты ниже разделены по статусам. Старые сводки использовать как историю, а не как гарантию текущего состояния.

## 1. Краткое состояние

2ESDS — Obsidian-плагин English Study Design Studio. Stage 2 синхронизирован в Stage 4 обычным двухродительским merge-коммитом `ca156a79a0dc54c341814a851a4b5641eb9d5b93`. PR #10 и PR #14 остаются открытыми; PR #14 — Draft. Stage 4 **не принята**: основные автоматические проверки сборки выполняются, но npm run check сейчас FAIL из-за Prettier drift в 44 файлах. По отчёту Grok, typecheck, lint, 80 тестов и build проходят; подробности и ограничения проверки указаны в разделе 6. Runtime QA (Reading View, Live Preview, Android) владелец отложил до завершения согласованных этапов сборки; сейчас не запускать.

Параллельно начат документальный Этап 0 системы автосохранения контекста ИИ: спецификация опубликована, ChatGPT Project создан владельцем, `CURRENT_CONTEXT.md` и инструкции добавлены в проект. MCP-сервис пока не реализован.

## 2. Репозитории

- Код плагина: https://github.com/MyFajr/2esds
- ТЗ, ADR, сводки и контекст: https://github.com/MyFajr/TZ
- Ветка документации: main

## 3. Актуальные ветки, PR и CI

Проверено через GitHub 3 декабря 2026.

| Поток | Ветка / PR | HEAD | Статус PR | CI |
|---|---|---|---|---|
| Stage 2 | feature/phase-2-semantic-classes / [PR #10](https://github.com/MyFajr/2esds/pull/10) | b3692a2f1bc6355f914b684a9bf21c7f53d4dba7 | OPEN, не merged, mergeable=true | #97 SUCCESS |
| Stage 4 | feature/phase-4-rendering-engine / [PR #14](https://github.com/MyFajr/2esds/pull/14) | ca156a79a0dc54c341814a851a4b5641eb9d5b93 | OPEN, DRAFT, не merged, mergeable=true | #104 SUCCESS |

CI:
- Stage 2: https://github.com/MyFajr/2esds/actions/runs/46940815619
- Stage 4 before sync: https://github.com/MyFajr/2esds/actions/runs/46941000952
- Stage 4 after sync: https://github.com/MyFajr/2esds/actions/runs/46995276526

**Важно:** CI SUCCESS подтверждает автоматические проверки соответствующих коммитов, но не реальную работу плагина в Obsidian Desktop/Android.

После синхронизации compare `feature/phase-2-semantic-classes...feature/phase-4-rendering-engine`: Stage 4 ahead by 37 / behind by 0; merge-base — `b3692a2f1bc6355f914b684a9bf21c7f53d4dba7` (текущий HEAD Stage 2).

## 4. Синхронизация Stage 2 → Stage 4

**Статус: DONE** 3 декабря 2026 выполнен обычный merge Stage 2 в Stage 4.

- Перед операцией проверены HEAD обеих веток и GitHub Compare.
- Создана резервная ветка `backup/phase-4-before-stage-2-sync-2026-12-03`, указывающая на исходный Stage 4 HEAD `0a0135ecc862b82cacbd17955ec58b1d4b479c6e`.
- До merge Stage 4 имела 36 уникальных коммитов, Stage 2 — 1 уникальный коммит после общего предка.
- Единственное отличие Stage 2 от общего предка — обновление `docs/architecture/decisions/002-semantic-markup-format.md`. Файл Stage 2 перенесён в дерево Stage 4; остальные файлы Stage 4 сохранены.
- Создан двухродительский merge-коммит: `ca156a79a0dc54c341814a851a4b5641eb9d5b93`. Первый родитель — прежний Stage 4 HEAD; второй — Stage 2 HEAD `b3692a2f1bc6355f914b684a9bf21c7f53d4dba7`.
- Ref Stage 4 обновлён без force; проверено, что Stage 4 теперь содержит Stage 2: compare показывает ahead 37 / behind 0.
- PR #10 не изменён и остаётся OPEN. PR #14 остаётся OPEN/DRAFT, его head обновлён до merge-коммита. Ни один PR не сливался; main/default branch не менялись.
- ADR-002 в Stage 4 теперь совпадает с актуальной Stage 2 версией и остаётся PROPOSED. Inline-кандидат не утверждён; production parser не создавался.
- CI #104 на merge-коммите завершился SUCCESS: https://github.com/MyFajr/2esds/actions/runs/46995276526.

**Ограничение проверки:** выполнены GitHub metadata/tree/content/compare проверки и CI. Runtime QA в Obsidian Desktop/Android и реальные performance measurements не выполнялись.

## 5. Stage 2 — подтверждённое состояние

- Ровно 30 утверждённых semantic IDs и 5 смысловых групп.
- Типизированный реестр, матрица совместимости, диагностика и тесты.
- Матрица: 32 ALLOWED, 12 DISALLOWED, 39 CONTEXTUAL, 352 UNDECIDED.
- 352 UNDECIDED не являются ошибкой и не превращаются автоматически в ALLOWED.
- PR #10 открыт, не слит; CI #97 SUCCESS.

## 6. Stage 4 — состояние и оставшиеся проверки

Реализованы основные модули: validators, Render Plan, Palette Engine, Background Engine, Effect Runtime, Reading View integration, Live Preview adapter scaffold, lifecycle/cleanup, automated tests и документация. Stage 4 синхронизирован со Stage 2; merge-коммит и CI #104 SUCCESS зафиксированы в разделе 4.

### 6.1. Сборка и качество — отчёт Grok от 3 декабря 2026 (REPORTED)

Проверенная Grok среда: чистый clone ветки feature/phase-4-rendering-engine, HEAD ca156a79a0dc54c341814a851a4b5641eb9d5b93; рабочая копия, по его отчёту, чистая.

| Проверка | Результат по отчёту Grok |
|---|---|
| Typecheck (tsc --noEmit) | PASS |
| Lint | PASS, 0 errors, 2 warnings (obsidianmd/prefer-instanceof) |
| Format check | **FAIL — 44 файла** |
| Tests | PASS — 9 файлов, 80 тестов |
| Build | PASS |
| Полный npm run check | **FAIL** из-за format:check |

Причина format failure по анализу Grok: накопленный formatting drift относительно текущей конфигурации Prettier (useTabs: true, tabWidth: 4, printWidth: 100): JSON fixtures с пробелами, переносы import/export в TS/JS и форматирование Markdown-таблиц. Grok сообщает, что конфигурация Prettier и команда format:check корректны, а синхронизация Stage 2 → Stage 4 не создала этот drift. Однако его ответ не содержит отдельной доказательной атрибуции причины и истории для каждого из 44 файлов; это остаётся предметом следующей проверки. Дополнительно остаётся необъяснённым расхождение: CI #104 ранее отмечен SUCCESS на этом же merge-коммите, тогда как локальный npm run check на том же HEAD падает на format:check. Следующая проверка должна установить точный SHA, workflow/job и фактическую команду format gate в CI; нельзя объяснять расхождение предположением о промежуточном SHA без доказательств.

**Список файлов, на которых Grok сообщил о провале (44):**

- Документация (14): docs/architecture/decisions/002-semantic-markup-format.md; docs/phase-2/baseline.md; docs/phase-2/combination-matrix.md; docs/phase-2/semantic-catalog.md; docs/phase-2/WORKLOG.md; docs/phase-4/acceptance-report.md; docs/phase-4/background-scope-spike.md; docs/phase-4/baseline.md; docs/phase-4/contract-traceability.md; docs/phase-4/owner-decisions.md; docs/phase-4/performance.md; docs/phase-4/testing.md; docs/phase-4/WORKLOG.md; docs/testing/strategy.md.
- Scripts (1): scripts/eslint-annotations.mjs.
- Исходники (16): src/core/background/engine.ts; src/core/background/validate.ts; src/core/effects/index.ts; src/core/effects/runtime.ts; src/core/palette/engine.ts; src/core/palette/index.ts; src/core/palette/validate.ts; src/core/semantic-classes/registry.ts; src/core/semantic-classes/rules.ts; src/core/visualization/apply.ts; src/core/visualization/build-render-plan.ts; src/core/visualization/index.ts; src/core/visualization/stylesheet.ts; src/core/visualization/types.ts; src/platform/obsidian/live-preview/live-preview-adapter.ts; src/platform/obsidian/reading-view/reading-view-adapter.ts.
- Тесты и fixtures (13): tests/contrast-structural.test.ts; tests/engines-and-session.test.ts; tests/render-plan.test.ts; tests/unit/semantic-classes/combination-rules.test.ts; tests/unit/semantic-classes/validation.test.ts; tests/fixtures/backgrounds/invalid-raw-css.json; tests/fixtures/backgrounds/valid-background-multi-layer.json; tests/fixtures/effects/invalid-unknown-provider.json; tests/fixtures/effects/valid-third-party-provider-mesh.json; tests/fixtures/palettes/legacy-palette-v1-with-background.json; tests/fixtures/palettes/migrated-palette-v2.json; tests/fixtures/palettes/valid-palette-v2-minimal.json; tests/fixtures/palettes/valid-palette-v2-stage2-ids.json.

A1 performance: Grok предоставил отчёт о двух независимых прогонах (warmup 50, 200 измерений) на Ubuntu 24.04.4, Node 24.15.0, 2 vCPU / 1.2 GiB RAM, на Stage 4 HEAD выше. Во втором прогоне p50/p95, ms: validatePaletteV2 0.0147/0.0230; validateBackgroundV1 0.0076/0.0137; buildRenderPlan 0.0109/0.0247; buildScopedStylesheet 0.0295/0.0730. Использованы fixtures с 30 semantic roles и background из 4 layers. **Статус: REPORTED, не воспроизведено ассистентом и не измерено на устройстве пользователя.** Не выдавать эти числа за Android/Desktop runtime performance.

Build output по отчёту Grok: main.js 124237 bytes; manifest version 0.1.0, minAppVersion 1.5.0, isDesktopOnly false; отдельный styles.css не создаётся, CSS инжектируется runtime.

**Известные ограничения реализации:** Live Preview adapter пока scaffold; createLivePreviewExtensions() возвращает пустой массив. StylingController создаётся при загрузке, но по аудиту не найден завершённый пользовательский механизм выбора/активации реальных Palette и Background; UI и storage не реализованы в Stage 4. Следовательно, успешная сборка не равна готовому end-to-end пользовательскому сценарию.

### 6.2. Следующий шаг и ограничения

- Не запускать Reading View, Live Preview или Android Runtime QA сейчас. Владелец прямо отложил эти проверки до завершения согласованных этапов сборки.
- Не начинать Stage 5–7 до приёмки текущих этапов.
- Следующая задача Grok: дополнить анализ format:check точной пофайловой атрибуцией всех 44 файлов и доказать в изолированной временной копии, что предложенный Prettier diff является только форматированием. Не изменять рабочую ветку, файлы, конфигурацию, lockfile, PR или коммиты.
- После получения этого отчёта владелец решает, разрешать ли отдельный formatting-only commit. До такого разрешения не запускать prettier --write с записью в рабочую ветку.

Не повторять полный аудит уже реализованных модулей без нового основания.

## 7. ADR-002 — обязательные решения

- Кандидат inline-разметки: [содержимое]{.st-le}; несколько классов: [beautiful]{.st-le .st-fo}; Markdown внутри span — кандидат.
- ADR-002 остаётся PROPOSED до испытания inline-кандидата.
- ::: не является синтаксисом 2ESDS.
- Для блочных структур используются штатные Obsidian Callouts.
- Не вводить fenced divs, собственные block delimiters, новые типы Callout или парсер для :::.
- 32 декоративных пользовательских Callout исключены.
- Production parser и полноценные CM6 semantic decorations не начинать до принятия ADR.
- Испытания и тестовую заметку выполнять после полной сборки плагина.
- Вопрос точной JSON-схемы Callout-токенов закрыт владельцем; не возвращаться к нему.

Тестовая заметка ADR-002 в TZ устарела и требует обновления после полной сборки, перед испытанием: убрать fenced div/:::, оставить inline-кандидат и нативные Callouts, начальные статусы проверок — NOT VERIFIED.

## 8. Жёсткие ограничения владельца

- Не менять 30 semantic IDs, их определения и пять смысловых групп.
- Не путать смысловые группы классов с категориями библиотеки.
- Palette и Background независимы.
- Не вводить Light/Dark варианты и не привязывать оформление к теме Obsidian/ОС/телефона.
- Для таблиц не задавать фон ячеек/строк/колонок; только цвета текста по ролям.
- Не реализовывать 32 декоративных Callout.
- Не использовать ::: как синтаксис 2ESDS.
- Не создавать production parser до принятия ADR-002.
- Не менять Markdown, YAML/frontmatter и пользовательские данные.
- Не трогать data.json и пользовательскую папку плагина без отдельного разрешения.
- Не начинать Stage 5–7 до приёмки текущих этапов.
- Не сливать PR и не менять default branch без явного разрешения.
- Не заявлять тестирование или PASS без фактических доказательств.

## 9. Система автосохранения контекста ИИ

**Статус:** PROPOSED / Этап 0 начат документально.

Опубликовано:
- [ТЗ: автоматическое сохранение рабочего контекста ИИ](./ТЗ_АВТОСОХРАНЕНИЕ_КОНТЕКСТА_ИИ.md)
- Этот файл CURRENT_CONTEXT.md.

Предлагаемая архитектура:
1. ChatGPT Project «2ESDS — разработка плагина» — постоянные инструкции и проектные файлы.
2. GitHub MyFajr/TZ — долговременное хранилище.
3. CURRENT_CONTEXT.md — короткая каноническая точка входа.
4. MCP-сервис — будущие инструменты чтения/записи checkpoint и журнала.
5. Отдельный API-клиент/оркестратор — только если потребуется гарантированное сохранение каждого хода без участия модели.

Ограничение платформы: обычное подключаемое приложение ChatGPT не получает автоматически всю стенограмму каждого чата и не видит точный процент заполнения внутреннего контекстного окна. MCP-инструмент может сохранять данные по вызову ИИ, но сам по себе не перехватывает каждое сообщение. Не обещать автоматическое срабатывание непосредственно перед лимитом.

ChatGPT Project создан владельцем; `CURRENT_CONTEXT.md` и инструкции добавлены в проект. Следующая задача по этой подсистеме: отдельно спроектировать минимальный MCP-сервис для чтения/записи checkpoint и журнала. Автосохранение контекста не даёт разрешения менять исходники, PR, ветки разработки или пользовательские данные.

## 10. Источники и документы

- [Основная сводка Stage 2 / Stage 4 от 02.12.2026](./СВОДКА_ТЕКУЩЕЕ_СОСТОЯНИЕ_STAGE_2_STAGE_4_2026-12-02.md)
- [Передача контекста от 03.12.2026](./СВОДКА_ПЕРЕДАЧА_КОНТЕКСТА_ЧАТ_2026-12-03.md)
- [ТЗ автосохранения контекста ИИ](./ТЗ_АВТОСОХРАНЕНИЕ_КОНТЕКСТА_ИИ.md)
- [PR Stage 2 #10](https://github.com/MyFajr/2esds/pull/10)
- [PR Stage 4 #14](https://github.com/MyFajr/2esds/pull/14)

---

**Правило для нового чата:** сначала прочитать этот файл. Затем проверить актуальность GitHub-статусов, относящихся к текущей задаче. Не просить владельца повторно подтверждать уже выданные разрешения и не начинать проект заново.
