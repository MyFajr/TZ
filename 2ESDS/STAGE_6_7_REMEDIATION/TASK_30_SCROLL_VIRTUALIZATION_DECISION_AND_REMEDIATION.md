# 2ESDS — Task 30: независимая проверка Task 29 и разрешение остатка Stage 6 scroll virtualization

**Тип:** bounded autonomous engineering / independent acceptance audit / owner-decision gate  
**Дата:** 2026-12-06  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Документационный репозиторий:** https://github.com/MyFajr/TZ  
**Предыдущая задача:** [Task 29 — Independent Re-audit and Remaining Gaps](./TASK_29_INDEPENDENT_REAUDIT_AND_REMAINING_GAPS.md)  
**Статус:** READY FOR AUTONOMOUS EXECUTION  
**Рабочая docs-ветка:** `work/task-30-scroll-virtualization-decision`

---

## 0. Цель

Task 29 технически закрыл AUD-006…AUD-009 и подтвердил source/CI на exact code SHA `a8bd83bc7ac1611bda10aea52366156b9eb23c61`. При этом остался один продуктовый вопрос Stage 6: соответствует ли текущая порционная пагинация требованию lazy rendering или требуется настоящая viewport-based scroll virtualization.

Task 30 должен:
1. Независимо перепроверить результат Task 29 на live GitHub, не полагаясь только на его Final Report.
2. Проверить, что Task 29 code branches, CI, Evidence Matrix, Execution Log, Final Report и CURRENT_CONTEXT согласованы.
3. Разобрать противоречие между точными формулировками product spec о lazy rendering и pagination/virtualization.
4. Подготовить доказательное решение с вариантами A/B/C и измеримыми критериями.
5. Получить явный выбор владельца до изменения продуктового поведения.
6. После выбора владельца выполнить только соответствующий вариант, провести regression gate, matching CI (если менялся код), GitHub readback и обновить документы.

**Главный принцип:** автономно выполнить все проверки и подготовительную работу. Не останавливайся из-за рутинных вопросов. Остановись только на реальном owner-only gate — выборе A/B/C. Не подменяй решение владельца догадкой.

## 1. Роль и правила автономности

Работай как senior engineer, architect и test engineer.

- Не заканчивай работу после плана или анализа: выполни все действия, не требующие решения владельца.
- Не задавай рутинных вопросов.
- После каждого batch фиксируй checkpoint в Execution Log и сохраняй коммит документации.
- Если сессия прервана, оставь точную точку восстановления; не заявляй о фоновой работе.
- Не объявляй finding CLOSED без точного контракта, фактического поведения, regression evidence, exact commit, matching CI (если менялся код) и GitHub readback.
- При обнаружении новых дефектов Task 29 сначала классифицируй их: подтверждённый defect / недостаток evidence / owner-only decision / deferred host-device verification. Не расширяй scope автоматически.
- Не переписывай исторические отчёты Task 28/29. Исправления — append-only addendum либо новые документы.

## 2. Жёсткие границы и запреты

Разрешено:
- читать код, тесты, ADR, product spec и документы Task 28/29;
- проводить независимую проверку опубликованных результатов;
- готовить decision memo и документы Task 30;
- после явного выбора владельца A/B/C выполнять только соответствующую работу в отдельной ветке;
- добавлять regression tests и техническую документацию в рамках выбранного варианта;
- создавать отдельные ветки и коммиты, пушить рабочие ветки и CI-trigger mirror, если это необходимо.

Запрещено:
- merge, rebase, force-push, reset, изменение default branch, закрытие PR, auto-merge;
- Stage 8 и любые новые Stage 5–7 функции вне конкретного остатка scroll/lazy rendering;
- менять утверждённые 30 Semantic IDs, определения и группы;
- смешивать Palette и Background;
- вводить Light/Dark варианты;
- задавать фоны ячеек/строк/колонок таблиц;
- реализовывать 32 декоративных Callout;
- использовать `:::` как синтаксис 2ESDS;
- менять ADR-002 или создавать production parser до принятия ADR-002;
- менять пользовательский vault, заметки, YAML/frontmatter, Obsidian settings, plugin data.json или установленную папку плагина;
- добавлять телеметрию, внешнюю отправку данных или секреты;
- заявлять Desktop/Android QA или performance/heap PASS без реальной host/device проверки.

Автосохранение контекста и документальная работа не дают разрешения на изменение исходников, пользовательских данных или настроек вне прямо описанного scope.

## 3. Обязательные источники

До выводов прочитать live-версии:
1. `2ESDS/CURRENT_CONTEXT.md` на Task 29 docs branch и на default branch; сравнить их и явно описать расхождения.
2. `2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md`, в особенности формулировки около §/строк 281, 1267, 2558, 2651 и правило о больших библиотеках.
3. Stage 6 detailed audit и Stage 1–7 master audit/evidence index.
4. Task 28 Final Report и Evidence Matrix.
5. Task 29 Specification, Execution Log, Evidence Matrix и Final Report.
6. ADR и все ссылки из Task 29 Checkpoint 007.
7. `src/features/catalogs/lazy-window.ts`, catalog repository/query contract, `src/features/navigation/main-view-renderer.ts`, navigation controller/types, tests и CI workflow.
8. Текущие GitHub branch heads, commit graph, PR, workflow run и точные CI head SHA.

Приоритет источников: последнее явное решение владельца → утверждённый product spec/ADR → код на live HEAD → свежие evidence → исторические отчёты.

## 4. Batch 0 — live baseline и проверка Task 29

1. Получить live HEAD веток:
   - code `work/task-29-post-task28-gaps`;
   - code mirror `feature/task-29-post-task28-gaps`;
   - docs `work/task-29-post-task28-gap-closure`.
2. Проверить, что обе code branches указывают на один и тот же commit, ожидаемый reference — `a8bd83bc7ac1611bda10aea52366156b9eb23c61`. Если HEAD изменился, зафиксировать фактический SHA и не считать старый report актуальным без перепроверки.
3. Проверить, что базовая ветка `feature/stage-7-persistence`, default branch, PR и merge state не изменены Task 29.
4. Проверить live CI run `47692748732`: completed/success, exact head SHA, все job steps.
5. Перечитать Task 29 Final Report, Evidence Matrix, Execution Log и §9.84 CURRENT_CONTEXT. Сопоставить статусы, SHA, тестовые числа, названия веток и ссылки.
6. Отдельно проверить CURRENT_CONTEXT на default branch. Если там нет §9.84 и актуальная точка входа устарела, зафиксировать это как publication/navigation gap. Не исправлять default branch и не сливать docs branch без отдельного разрешения.
7. Перепроверить ключевые source/test evidence Task 29 выборочно на live code HEAD: renderer, navigation, export/import, Activity History, capture для move/tags, persistence fault tests, DOM-bound test.
8. Записать Checkpoint 000: точные SHA, CI run/head SHA, результаты readback, различия и ограничения.

Если ветка/commit/документы отсутствуют или не совпадают, не маскируй расхождение. Установи фактическое состояние и продолжи независимую проверку.

## 5. Batch 1 — независимый анализ scroll/lazy rendering

Проверить реальную реализацию, а не только комментарии и тестовые имена.

### 5.1 Текущая реализация
- Подтвердить размер страницы и фактическое число карточек в DOM.
- Проверить, как поиск, фильтры, сортировка, категории и смена страницы влияют на query и DOM.
- Установить, используется ли `computeLazyWindow` в production-коде.
- Проверить наличие scroll/resize/viewport observers, listeners и cleanup.
- Установить, происходит ли lazy loading категорий и данных отдельно от рендеринга карточек.
- Разделить три понятия: порционная пагинация, viewport virtualization, lazy category/data loading. Не называть их одним и тем же.

### 5.2 Независимая проверка теста на 10 000 объектов
- Перепроверить fixture, seed, реальный renderer, selector подсчёта карточек и все assertions в `stage6-catalog-dom-bound.test.ts`.
- Убедиться, что тест действительно считает карточки, а не только заголовки/текст.
- Проверить страницы, поиск, фильтры, пустую выдачу и clamp.
- Явно отметить, что synthetic DOM test не доказывает scroll virtualization, Android performance или реальную работу Obsidian host.

### 5.3 Сверка product contract
Сопоставить без выборочного цитирования:
- требование видимых элементов и небольшого диапазона рядом с viewport;
- условное требование виртуализации «если объём это оправдывает»;
- формулировку «pagination/virtualization» для крупных библиотек;
- правило об отсутствии искусственных лимитов и порционной обработке.

Установить, можно ли строго прочитать эти пункты как:
- pagination ИЛИ viewport virtualization;
- pagination как навигация, но viewport virtualization как отдельное обязательное поведение;
- условную рекомендацию, применимость которой требует решения владельца.

Не придумывать трактовку, если тексты остаются неоднозначными.

## 6. Batch 2 — owner decision memo (обязательный результат до изменения кода)

Подготовить краткое, но технически полное сравнение трёх вариантов.

### Вариант A — принять pagination как достаточный контракт
Условия:
- владелец подтверждает, что кнопочная пагинация является допустимой реализацией lazy/portion rendering для текущего объёма;
- 12 карточек в DOM при 10 000 записей считается достаточной границей;
- scroll-driven loading не требуется.
Результат: оставить текущую реализацию, удалить/оставить dormant helper только после отдельной оценки чистоты кода, закрыть residual документальным решением владельца. Никаких ненужных изменений production-кода.

### Вариант B — потребовать viewport-based virtualization
Условия:
- владелец подтверждает, что нужны видимые элементы плюс небольшой buffer вокруг viewport и динамическое обновление по прокрутке.
Критерии реализации:
- число DOM-карточек ограничено видимой областью + заранее определённым небольшим buffer, не зависит линейно от размера библиотеки;
- при scroll position меняется rendered window без перехода по страницам;
- верхний/нижний spacer или эквивалент сохраняет геометрию прокрутки;
- корректны поиск, фильтры, сортировка, категории, изменение размеров, быстрый scroll, пустая выдача и возврат к scroll anchor;
- listeners/observers очищаются при закрытии view;
- нет дублирования карточек, пропусков, скачков scroll position и stale async render;
- Android-friendly: не создаются тяжёлые observers/обработчики на каждый item; измерения производительности выполняются только на реальном устройстве и отдельно маркируются.
- Unit/integration tests моделируют scroll offsets и проверяют DOM bound на 10 000+ объектов; реальные host особенности помечаются HOST-ONLY.
Результат: отдельная code branch от проверенного live HEAD, focused commits, regression suite, полный `npm run check`, matching CI на exact SHA и readback.

### Вариант C — снять требование viewport virtualization
Условия:
- владелец подтверждает, что ожидаемые объёмы и продуктовый сценарий не оправдывают scroll virtualization.
Результат: зафиксировать точное ограничение решения и основание в decision record / audit addendum. Не заявлять, что scroll virtualization реализована. Оставить пагинацию как bounded rendering, если владелец принимает это поведение.

### Обязательная остановка
После завершения Batch 0–2:
- сохранить decision memo, evidence и checkpoint в GitHub docs branch;
- выдать владельцу варианты A/B/C с коротким объяснением последствий;
- **остановиться и ждать явного выбора владельца**.
- Не создавать code branch и не менять production code до выбора B.
- Не закрывать OPEN residual до выбора A или C либо успешной реализации B.
- Не трактовать молчание, продолжение чата или общую просьбу «продолжай» как выбор A/B/C.

Это единственный обязательный owner gate Task 30.

## 7. Batch 3 — выполнить выбранный вариант

Продолжать только после явного выбора A, B или C владельцем.

### Если выбран A
1. Сохранить owner decision verbatim или максимально близко к исходной формулировке.
2. Проверить, что текущая пагинация соответствует принятому критерию 12 карточек/10 000 объектов.
3. Не добавлять viewport virtualization.
4. Удалять `computeLazyWindow` можно только если независимый анализ подтверждает, что он не нужен ни одному разрешённому сценарию; иначе оставить и объяснить.
5. Добавить append-only decision record и обновить Task 30 evidence/status.

### Если выбран B
1. Повторно проверить live code HEAD непосредственно перед созданием branch.
2. Создать отдельную ветку `work/task-30-scroll-virtualization` от exact verified HEAD. Не работать в Task 29 branches.
3. Сначала написать focused failing tests для viewport window, scroll offsets, DOM bound и cleanup.
4. Реализовать минимальный scroll virtualization в рамках существующего renderer/navigation architecture. Не переписывать весь view.
5. Проверить search/filter/category/sort/empty/resize/rapid-scroll/anchor cases.
6. Проверить отсутствие утечек listeners/observers и stale async updates.
7. Запустить focused tests после каждого существенного изменения.
8. Запустить полный `npm run check`; зафиксировать EXIT code и реальные counts.
9. Запушить рабочую ветку и, если текущий CI workflow не триггерится на `work/**`, тот же exact commit в `feature/task-30-scroll-virtualization` как CI mirror. Не merge и не rewrite.
10. Проверить matching CI SUCCESS на exact SHA и выполнить GitHub readback.
11. Если реальные host/device checks недоступны, оставить их NOT VERIFIED/NOT MEASURED.

### Если выбран C
1. Сохранить owner decision и основание.
2. Уточнить границы: pagination — текущая реализация bounded rendering; viewport virtualization не является требованием текущего принятого scope.
3. Не менять production code без необходимости.
4. Обновить decision record и audit evidence append-only.

## 8. CURRENT_CONTEXT и документационная согласованность

- Обновить CURRENT_CONTEXT только в отдельной Task 30 docs branch, append-only, с датой, ссылками, exact SHA, CI и выбранным решением.
- Не изменять default branch `main`, не делать merge и не менять default branch.
- Убедиться, что Task 30 branch-specific CURRENT_CONTEXT ссылается на актуальные Task 29/30 документы и не выдаёт branch-only состояние за main.
- Явно указать URL на CURRENT_CONTEXT именно с branch `work/task-30-scroll-virtualization-decision`.
- Если default branch остаётся устаревшей, обозначить это как известное расхождение и дать владельцу ссылку на актуальную рабочую версию. Не чинить main без отдельного разрешения.

## 9. Проверки, CI и доказательства

Если production code не менялся:
- документально подтвердить, что это decision-only closure;
- не заявлять новый code CI run;
- использовать Task 29 CI только как подтверждение неизменённого exact code SHA, предварительно перепроверив live run.

Если production code менялся:
- focused tests;
- полный `npm run check` с точным EXIT code;
- точные counts test files/tests;
- production build;
- matching CI SUCCESS на exact final SHA;
- branch mirror (если требуется workflow trigger);
- GitHub readback code branch, mirror branch, CI head SHA и всех документов;
- чистое рабочее дерево, если инструмент даёт такую возможность.

Ни один мок-тест не заменяет реальный Obsidian Desktop/Android QA. Не заявлять performance PASS без реальных измерений.

## 10. Документы Task 30

Создать и поддерживать:
- `TASK_30_SCROLL_VIRTUALIZATION_DECISION_AND_REMEDIATION.md` — это ТЗ;
- `TASK_30_EXECUTION_LOG.md` — append-only checkpoints;
- `TASK_30_EVIDENCE_MATRIX.md` — contract → source → behavior → test → commit → CI → status;
- `TASK_30_FINAL_REPORT.md` — заполнить после выбранного варианта и завершения всех применимых проверок.

В Evidence Matrix использовать только статусы:
`CLOSED`, `PARTIAL`, `OPEN`, `NOT VERIFIED`, `NOT MEASURED`, `BLOCKED`.

Не переводить OPEN в CLOSED только из-за существования теста или наличия пагинации.

## 11. Definition of Done

Task 30 считается завершённым только когда применимые пункты выполнены:

- [ ] Task 29 code/docs branches и точные SHA независимо проверены live.
- [ ] Task 29 CI и все основные job steps проверены на matching SHA.
- [ ] Task 29 Final Report, Matrix, Execution Log и CURRENT_CONTEXT сопоставлены.
- [ ] Расхождение CURRENT_CONTEXT default branch vs Task 29 docs branch зафиксировано и не замаскировано.
- [ ] Product spec и Stage 6 audit прочитаны в первоисточнике.
- [ ] Pagination, viewport virtualization и lazy category loading разграничены.
- [ ] Тест 10 000 объектов и DOM bound независимо проверен.
- [ ] Owner decision A/B/C получено и сохранено.
- [ ] Выбранный вариант реализован/зафиксирован строго в рамках его условий.
- [ ] Regression evidence и полный gate выполнены, если менялся код.
- [ ] Matching CI SUCCESS и GitHub readback выполнены, если менялся код.
- [ ] Evidence Matrix, Execution Log, Final Report и CURRENT_CONTEXT согласованы.
- [ ] Нет незакоммиченных изменений в доступном рабочем окружении.
- [ ] PR/merge/default branch не изменялись.
- [ ] Stage 8 остаётся NOT STARTED.
- [ ] Desktop/Android QA и performance не выданы за PASS без реального host/device evidence.

**Не считать Task 30 завершённым до owner decision.** До него допустимый статус — DECISION PACKET READY / WAITING FOR OWNER, а не CLOSED.

## 12. Финальный отчёт владельцу

Кратко сообщить:
1. Что независимо проверено.
2. Какие расхождения Task 29 найдены или не найдены.
3. Какой вариант A/B/C выбран владельцем и чем подтверждён.
4. Что изменено в коде/документации.
5. Реальные тесты, EXIT codes, counts и CI URL + exact SHA (если код менялся).
6. Что осталось OPEN / NOT VERIFIED / NOT MEASURED.
7. Code branch + exact SHA (если создавалась).
8. Docs branch + commit SHA + GitHub readback.
9. Ссылка на актуальный branch-specific CURRENT_CONTEXT.md.
10. Следующий шаг владельца.

Не заявлять OWNER ACCEPTANCE, merge, Stage 8 или host/device PASS без фактического подтверждения.
