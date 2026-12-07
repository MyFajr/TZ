# 2ESDS — Техническое задание Grok: аудит интеграции веток, безопасное слияние и следующий релиз

**ID:** 2ESDS-GROK-BRANCH-INTEGRATION-RELEASE-01  
**Дата подготовки:** 7 декабря 2026  
**Репозиторий кода:** https://github.com/MyFajr/2esds  
**Репозиторий документации:** https://github.com/MyFajr/TZ  
**Целевой default branch на момент подготовки:** \`foundation/phase-1-project-foundation\`  
**Статус:** OWNER-AUTHORIZED EXECUTION — в пределах ограничений этого документа  
**Исполнитель:** Grok AI  
**Полный отчёт:** отдельный Markdown-файл в \`MyFajr/TZ/2ESDS/\`

---

## 1. Цель и ожидаемый конечный результат

Провести доказательный аудит всех относящихся к интеграции веток 2ESDS, определить, какие изменения действительно отсутствуют в default branch, безопасно интегрировать только необходимые и совместимые изменения через проверяемый GitHub workflow, повторно выполнить полный quality gate и подготовить следующий корректный GitHub Release, если после интеграции есть содержательные изменения, требующие выпуска.

Работа не считается выполненной только потому, что:
- ветка существует;
- PR закрыт;
- ветка числится позади default branch;
- отдельный CI когда-то завершился SUCCESS;
- в документации написано «интегрировано»;
- релиз уже опубликован.

Нужны свежие данные GitHub, сравнение реальных commit graph, проверка содержимого файлов, актуальные CI на точных SHA, проверка release artifacts и readback после операций.

**Главный принцип:** не сливать ветки механически. Сначала доказать, что каждая полезная часть исходной ветки отсутствует в default branch и относится к утверждённому объёму проекта. Затем интегрировать только недостающую часть.

## 2. Разрешение владельца и его границы

Владелец явно поручил:
- работать над слиянием веток;
- подготовить проект к корректному релизу;
- изучить правильный процесс слияния и выпуска;
- самостоятельно продолжать логичные, разрешённые действия после получения промежуточных результатов;
- не ждать нового сообщения владельца после каждого этапа;
- публиковать полный отчёт в GitHub, а в чате возвращать только ссылки.

Это разрешение заменяет прежний запрет на слияние **только для описанной здесь задачи и относящихся к ней изменений**.

### Разрешено

1. Читать GitHub-репозитории, ветки, commit graph, PR, workflow runs, CI, tags, releases, файлы и diff.
2. Создать резервную ветку default branch до интеграционных изменений.
3. Создать отдельную integration-ветку от актуального default branch.
4. Создать PR в default branch.
5. Интегрировать в default branch только подтверждённые недостающие изменения из релевантных Stage 6.2–6.6 веток, если они соответствуют действующим спецификациям и не дублируют уже имеющийся функционал.
6. Исправить обнаруженные в рамках этих изменений дефекты, если исправление строго необходимо для корректной интеграции и находится внутри уже утверждённого объёма.
7. Выполнить локальные проверки, CI, package validation, аудит зависимостей и release-readiness проверки.
8. После успешной интеграции и проверок создать новый version tag и GitHub Release, если существует реальный набор изменений для нового релиза.
9. Обновить относящиеся к результату документы в \`MyFajr/TZ\`: отчёт, \`CURRENT_CONTEXT.md\`, changelog и реестр интеграции.
10. Повторно прочитать все опубликованные документы, PR, commit и release через GitHub и проверить фактическое содержимое.

### Не разрешено

- Сливать все существующие ветки подряд или все открытые PR.
- Сливать Dependabot PR #1, #2, #5, #6, #7, #8, #9 в рамках этой задачи: это отдельные обновления зависимостей, не часть интеграции Stage 6.
- Менять default branch, переименовывать ветки или создавать ветку \`main\` по предположению.
- Удалять исходные feature/backup ветки, PR, теги, релизы или историю.
- Использовать force-push, reset с потерей истории, переписывать опубликованные commits или передвигать существующий tag.
- Обновлять зависимости только ради «свежести» или менять lockfile без доказанной необходимости.
- Выбирать лицензию, создавать LICENSE или менять \`UNLICENSED\` без решения владельца.
- Отправлять проект в Obsidian Community Plugins: отсутствие LICENSE остаётся юридическим блокером.
- Начинать Stage 8, новые продуктовые этапы или несогласованный scope.
- Менять пользовательский vault, заметки, настройки Obsidian или \`data.json\`.
- Считать это разрешение согласием на любые архитектурные изменения вне интеграции и подготовки релиза.

Если действие выходит за указанные границы, зафиксировать его в owner-decision register и продолжить независимые разрешённые задачи.

## 3. Зафиксированная исходная картина GitHub — только стартовая гипотеза

Следующие данные были прочитаны непосредственно из GitHub 7 декабря 2026 при подготовке задания. Перед любыми изменениями Grok обязан перепроверить их заново. Не использовать эти значения как вечные константы.

### 3.1 Default branch и релиз

- Default branch: \`foundation/phase-1-project-foundation\`.
- Default HEAD: \`427689db308ea70772d24e8c976bd7d477f9d648\`.
- Ветка \`feature/release-readiness-0.1.0\` совпадает с default HEAD.
- GitHub Release \`0.1.0\` уже опубликован, не draft.
- Tag \`0.1.0\` существует.
- Release assets: \`main.js\`, \`manifest.json\`, \`styles.css\`, \`versions.json\`.
- В default branch существуют \`CHANGELOG.md\`, \`versions.json\`, \`.github/workflows/release.yml\`, \`scripts/validate-package.mjs\`.
- \`package.json\` и \`manifest.json\` содержат версию \`0.1.0\`; \`manifest.id = 2esds\`; \`minAppVersion = 1.5.0\`.
- \`package.json.license = UNLICENSED\`; файла LICENSE нет.
- Release 0.1.0 нельзя повторно создавать, заменять, удалять или передвигать его tag.

### 3.2 PR, которые уже закрыты

При последнем readback:
- PR #10 — MERGED; merge commit \`ca156a79a0dc54c341814a851a4b5641eb9d5b93\`.
- PR #16 — MERGED; merge commit \`138a46d89dd62a16996f4c14ec5232a3cd16c3e2\`.
- PR #14 — CLOSED, NOT MERGED; при этом branch \`feature/phase-4-rendering-engine\` является предком текущего default branch. Не открывать и не сливать повторно без доказательства недостающего содержимого.

### 3.3 Ветки, сравнения которых особенно важны

Последнее сравнение с default branch показало:

| Ветка | Последнее сравнение | Первичное толкование |
|---|---:|---|
| \`feature/phase-2-semantic-classes\` | 0 ahead / 509 behind | содержимое ветки уже в истории default; повторное слияние не требуется |
| \`feature/phase-4-rendering-engine\` | 0 ahead / 471 behind | содержимое ветки уже в истории default; повторное слияние не требуется |
| \`feature/stage-7-persistence\` | 0 ahead / 2 behind | ветка является предком default; последние интеграционные commits находятся выше |
| \`feature/aud-006-009-closure\` | 0 ahead / 13 behind | commits этой ветки уже находятся в истории default |
| \`feature/stage-6-2-to-6-6\` | 10 ahead / 438 behind | отдельная расходящаяся линия; единственный очевидный кандидат на выборочную интеграцию |

Для \`feature/stage-6-2-to-6-6\` compare показал 9 изменённых файлов:
- \`scripts/prettier-annotations.mjs\`
- \`src/features/actions/dispatcher.ts\`
- \`src/features/catalogs/memory-catalog-repository.ts\`
- \`src/features/navigation/register-actions.ts\`
- \`src/features/selection/selection-model.ts\`
- \`tests/unit/action-dispatcher.test.ts\`
- \`tests/unit/catalog-repository.test.ts\`
- \`tests/unit/selection-actions.test.ts\`
- \`tests/unit/selection-model.test.ts\`

Ветка содержит 10 commits поверх merge-base \`cff2b379006f8225149648a1cffb27c2339eadf2\`. Она сильно отстаёт от default. **Запрещено выполнять обычный merge всей этой старой расходящейся ветки без отдельного доказательства безопасности.**

В Task 25 уже сообщалось, что часть Stage 6.2–6.6 поведения имеет эквиваленты в текущей Stage 7/default линии. Это сообщение само по себе не доказывает эквивалентность всех девяти файлов и всех десяти commits. Требуется независимая пофайловая и поведенческая проверка.

## 4. Этап 0 — свежая инвентаризация и защита исходного состояния

До любых write-операций:

1. Прочитать актуальный \`CURRENT_CONTEXT.md\`, \`OWNER_DECISION_AND_BACKLOG_REGISTER.md\`, последний integration audit, Stage 6 specification, Stage 6.2–6.6 execution reports, Task 25 и Task 27 evidence.
2. Прочитать фактический default branch через GitHub API и подтвердить его имя.
3. Получить актуальный HEAD default branch и состояние рабочего дерева в используемом clone.
4. Получить полный список веток, PR (open/closed/merged), tags, releases и последних workflow runs.
5. Проверить, что clone не shallow; при необходимости получить полную историю до ancestry/merge-base выводов.
6. Получить актуальные HEAD всех релевантных веток.
7. Для каждой ветки выполнить:
   - merge-base;
   - left/right commit counts;
   - compare file list и diff;
   - проверку ancestry;
   - проверку PR state;
   - проверку актуальных CI на точном HEAD.
8. Сохранить отчёт preflight с датой, SHA, командами/endpoint evidence и результатами.
9. Убедиться, что нет незакоммиченных изменений, которые могут быть затёрты. Если есть — сохранить их, не очищать и не перезаписывать.
10. Создать резервную ветку от проверенного default HEAD, например \`backup/default-before-stage6-integration-YYYY-MM-DD\`. Проверить её SHA после создания.

Если default HEAD изменился между аудитом и созданием backup/integration branch, повторить сравнение от нового HEAD.

**Не выполнять** \`git reset --hard\`, \`git clean -fd\`, force-push, rebase опубликованной ветки, удаление веток или тегов.

## 5. Этап 1 — точный аудит расходящейся Stage 6 ветки

Главный объект: \`feature/stage-6-2-to-6-6\`.

Для каждого из десяти commits и каждого из девяти файлов составить таблицу:

| Поле | Что зафиксировать |
|---|---|
| Commit | SHA, message, parent, дата |
| File / hunk | точный файл и участок diff |
| Intended behavior | какую задачу/требование реализует изменение |
| Current default equivalent | есть ли эквивалент в default; путь, строки/символы, commit |
| Test evidence | точный тест, что он проверяет |
| Spec traceability | ссылка на требование Stage 6 |
| Risk | API/behavior/data/compatibility риск |
| Decision | ALREADY PRESENT / UNIQUE AND NEEDED / OBSOLETE / OUT OF SCOPE / BLOCKED |
| Action | NONE / SELECTIVE PORT / CHERRY-PICK / OWNER DECISION |

Проверить не только совпадение имён функций, но и фактическую семантику:
- возвращаемые результаты и статусы;
- отсутствие ложного SUCCESS;
- корректность stale-query и selection snapshots;
- точный scope bulk operations;
- поведение при исключениях;
- lazy query / pagination / stable sorting;
- navigation lifecycle;
- validation details и conflict statuses;
- action registration и handler coverage;
- обратную совместимость интерфейсов и моделей данных.

Не считать тест достаточным доказательством, если он проверяет только внутренний helper, а реальный handler/dispatcher не подключён.

### 5.1 Правило интеграции

- Если изменение уже присутствует в default с эквивалентными тестами — не переносить повторно.
- Если изменение отсутствует, но необходимо по утверждённой Stage 6 спецификации и совместимо с default — перенести только необходимый commit/hunk на новую integration branch от актуального default.
- Если изменение устарело, дублирует более новую реализацию или противоречит актуальной спецификации — не переносить; записать причину.
- Если функциональная эквивалентность не доказана — статус NOT VERIFIED, не объявлять задачу закрытой.
- Если конфликт касается только одного независимого изменения, изолировать его; продолжить остальные независимые пункты.
- Если конфликт затрагивает публичный контракт, persistent schema, semantic IDs, Palette/Background separation или может потерять данные — остановиться на этом участке и запросить решение владельца.

Предпочтительный способ — **новая integration branch от актуального default + выборочный cherry-pick/port доказанно нужных изменений + PR**. Не делать merge старой ветки целиком только ради сохранения её commit graph.

Сохранить исходную feature branch и backup branch. Не удалять их после успешного PR.

## 6. Этап 2 — проверка других веток и PR

1. Повторно подтвердить, что Stage 2, Stage 4, Stage 7 и AUD-006–009 изменения уже являются предками default branch. Если сравнение изменилось, выяснить почему.
2. Для PR #10, #14, #16 подтвердить фактические статусы и merge commits. Не делать повторное слияние.
3. Установить, какие PR открыты сейчас. По состоянию на исходный снимок открытые PR #1, #2, #5, #6, #7, #8, #9 — Dependabot. Они вне scope.
4. Не закрывать и не сливать Dependabot PR. Можно зафиксировать их как отдельный backlog.
5. Не считать branch behind доказательством, что он уже слит, пока не проверены ancestry и содержимое.
6. Не считать PR CLOSED эквивалентом MERGED.
7. Не считать PR MERGED доказательством, что последующие commits feature branch также попали в default.

Результат — полная матрица branch disposition:
- MERGED / ANCESTOR — повторная интеграция не нужна;
- SELECTIVE INTEGRATION — есть недостающие необходимые изменения;
- NO MERGE — изменения дублируются/устарели/вне scope;
- OWNER DECISION — нельзя безопасно решить автоматически.

## 7. Этап 3 — реализация интеграции через PR

Для каждого выбранного изменения:

1. Создать новую ветку от самого свежего default HEAD.
2. Перенести минимальный набор нужных изменений. Не включать unrelated formatting или временные CI workaround, если они не нужны.
3. После каждого логически независимого пакета выполнить targeted tests.
4. Проверить diff на случайные изменения и соблюдение всех hard constraints.
5. Создать PR в \`foundation/phase-1-project-foundation\` (или в актуальный default branch, если он изменился).
6. В описании PR указать:
   - исходную ветку и точные commits;
   - почему выбранные изменения отсутствовали в default;
   - какие эквиваленты были найдены и сознательно не перенесены;
   - файлы и поведение, которые изменены;
   - тесты и критерии Stage 6, которые покрыты;
   - оставшиеся ограничения.
7. Проверить mergeability, conflicts, review requirements, rulesets/branch protection и status checks.
8. Дождаться CI для точного PR head/test-merge SHA. Проверить, что обязательные checks относятся к текущему commit, а не к старому запуску.
9. Если CI падает — исследовать причину, исправить только относящиеся к PR проблемы, повторить проверки и дождаться нового CI.
10. Не обходить требование review, signed commits или branch protection. Не нажимать bypass.
11. После всех условий выполнить PR merge. Предпочитать merge commit для сохранения понятной истории интеграции, если это разрешено настройками репозитория. Если правила репозитория требуют иной метод — следовать правилам и зафиксировать выбранный метод.
12. Проверить merge commit SHA, что ожидаемые изменения попали в default, и что default HEAD содержит merge commit.
13. Проверить, что исходные ветки и backup сохранились.

Не делать прямой push в default, если ту же задачу можно безопасно провести через PR.

## 8. Этап 4 — полный quality gate после интеграции

На итоговом default HEAD выполнить полный набор проекта:

\`\`\`bash
npm ci --prefer-offline --no-audit --no-fund --fetch-retries=2 --fetch-timeout=120000
npm run check
npm run validate
npm run check:full
\`\`\`

Команды могут перекрываться; не нужно бессмысленно запускать один и тот же gate многократно. Обязательно зафиксировать, какие именно команды реально выполнены, exit code, Node/npm versions и число тестов.

Ожидаемое покрытие:
- TypeScript typecheck;
- ESLint;
- Prettier format check;
- полный Vitest suite;
- production build;
- package validation;
- соответствие \`package.json.version\` и \`manifest.json.version\`;
- \`manifest.id = 2esds\`;
- валидный \`versions.json\`;
- наличие непустых package assets.

Отдельно выполнить:

\`\`\`bash
npm audit --registry=https://registry.npmjs.org
\`\`\`

Если audit API недоступен, не объявлять audit PASS. Сохранить точную ошибку, повторить позже/в доступной среде и пометить INCOMPLETE или BLOCKED. Не маскировать ошибку сетевого окружения как отсутствие уязвимостей.

Проверить:
- отсутствие неожиданных зависимостей и изменений lockfile;
- отсутствие секретов в diff;
- отсутствие случайных изменений пользовательских файлов;
- корректность сборки именно с итогового default HEAD;
- совпадение CI с проверяемым commit SHA.

### 8.1 Runtime и host QA

Известные ограничения:
- Desktop runtime QA — NOT VERIFIED;
- Android runtime QA — NOT VERIFIED;
- accessibility host QA — NOT VERIFIED;
- performance — NOT MEASURED.

Не имитировать Obsidian Desktop/Android в CI и не выдавать unit tests за host QA. Если Grok не имеет реального устройства/хоста, оставить эти статусы честными. В release notes сохранить соответствующие Known limitations. Эти ограничения сами по себе не дают права выдумывать PASS.

## 9. Этап 5 — подготовка следующего релиза

### 9.1 Сначала проверить существующий релиз

Release \`0.1.0\` уже опубликован. Это факт, а не будущая задача.

- Не пересоздавать \`0.1.0\`.
- Не передвигать и не переписывать tag \`0.1.0\`.
- Не загружать новые файлы поверх существующих assets.
- Не объявлять новый релиз без изменений после \`0.1.0\`.

### 9.2 Решение о необходимости нового релиза

После интеграции определить, есть ли новые пользовательски значимые изменения относительно tag \`0.1.0\`.

Если полезных изменений нет — не создавать пустой релиз; оформить отчёт, что существующий 0.1.0 остаётся актуальным.

Если изменения есть:
- выбрать версию по Semantic Versioning, а не автоматически назначать 0.1.1;
- PATCH — исправления, сохраняющие совместимость;
- MINOR — новая обратно совместимая функциональность;
- MAJOR — несовместимое изменение публичного контракта;
- обосновать выбранный номер в отчёте;
- не выпускать версию, если поведение, совместимость или package validation не подтверждены.

Исходная версия проекта — 0.1.0. Не переходить автоматически на 1.0.0: критерии стабильного публичного API и готовности должны быть доказаны.

### 9.3 Согласованность release metadata

Если нужен новый релиз:
1. Сверить и согласованно обновить \`package.json.version\`, \`manifest.json.version\`, \`CHANGELOG.md\`.
2. Проверить \`versions.json\` по документации Obsidian и по локальному \`scripts/validate-package.mjs\`. Сейчас validator требует запись для текущей версии manifest и равенство \`minAppVersion\`. Не удалять это требование и не менять validator без доказанного основания. При сохранении \`minAppVersion=1.5.0\` проверить, требуется ли добавить запись новой версии в соответствии с текущим контрактом проекта.
3. Не менять \`minAppVersion\` без реальной необходимости и проверки API, используемых плагином.
4. Не менять plugin ID, имя, \`isDesktopOnly\`, semantic IDs или другие поля без отдельного основания.
5. Changelog должен перечислять только реально вошедшие в релиз изменения и содержать Known limitations.
6. Убедиться, что release workflow соответствует текущим package scripts и не использует устаревшие имена команд.
7. Выполнить \`npm run check:full\` на release candidate.
8. Выполнить package validation и проверить итоговые assets.
9. Проверить, что release tag ещё не существует.
10. Не создавать tag до готовности release candidate.

### 9.4 Tag, workflow и публикация

Текущий \`.github/workflows/release.yml\` запускается по push tag pattern \`*\`, выполняет quality checks, build, проверяет package assets, создаёт build provenance attestation и открывает GitHub Release как **draft**, прикладывая:
- \`main.js\`;
- \`manifest.json\`;
- \`styles.css\`;
- \`versions.json\`.

Следовать именно фактическому workflow текущего default branch, предварительно перечитав его. Не предполагать, что workflow автоматически публикует release: исходный workflow создаёт draft.

Порядок:
1. Убедиться, что default branch содержит итоговый release candidate.
2. Создать новый version tag на точном проверенном commit.
3. Убедиться, что tag указывает именно на этот commit.
4. Дождаться release workflow и проверить его итоговый conclusion.
5. Открыть созданный draft release.
6. Проверить четыре assets, их непустой размер, manifest/version consistency, release notes, target commit и attestation/provenance.
7. Сверить assets с результатом build и убедиться, что они получены из проверенного release commit.
8. Только после всех успешных проверок опубликовать draft release.
9. Повторно прочитать Release API и страницу release; проверить published=true, draft=false, tag, target commit, assets и даты.
10. Проверить, что latest release указывает на ожидаемую версию.

Если workflow завершился ошибкой, не публиковать draft и не создавать второй tag с тем же номером. Исправить причину на новой версии/новом commit и повторить корректный процесс.

### 9.5 Что не входит в этот релизный scope

- Не подавать заявку в Obsidian Community Plugins: LICENSE отсутствует, \`UNLICENSED\` требует решения владельца.
- Не выбирать лицензию.
- Не заявлять, что Desktop/Android, accessibility или performance проверены, если нет фактических evidence.
- Не начинать Stage 8.

## 10. Неизменяемые архитектурные и продуктовые ограничения

Во время интеграции и подготовки релиза строго сохранять:

1. Ровно 30 утверждённых Semantic IDs и их 5 смысловых групп. Не менять IDs, определения и группировку.
2. Palette и Background — независимые подсистемы. Не смешивать их модели, UI, операции или хранение.
3. Не вводить Light/Dark варианты и не связывать оформление с темой Obsidian/ОС/телефона.
4. Не задавать фон ячеек, строк или колонок таблиц. Для таблиц допустимы только утверждённые цвета текста по ролям.
5. Не реализовывать 32 декоративных Callout.
6. Не использовать \`:::\` как синтаксис 2ESDS.
7. Не создавать production parser и полноценные CM6 semantic decorations, пока ADR-002 не принят владельцем однозначно. В документах есть расхождение: code ADR содержит ACCEPTED addendum, но контекст/реестр требуют подтверждения владельца. Эта задача не должна разрешать спор путём догадки и не должна реализовывать parser/CM6.
8. Не менять Markdown, YAML/frontmatter и пользовательские данные вне строгой необходимости интеграции.
9. Не трогать live vault, \`data.json\`, настройки Obsidian или папку пользовательского плагина.
10. Не начинать Stage 8 и новые продуктовые этапы.

Любое изменение, которое нарушает эти ограничения, должно быть отклонено до merge.

## 11. Автономный рекурсивный цикл выполнения

Grok обязан работать циклически, а не останавливаться после одного отчёта или промежуточного результата.

После каждого значимого результата выполнить:

1. **Получить результат:** commit, CI, diff, PR, тест, release или документ.
2. **Проверить:** прочитать результат из первичного источника; не полагаться на собственное сообщение о выполнении.
3. **Сопоставить:** определить, какие критерии выполнены, какие нет, какие новые проблемы обнаружены.
4. **Выбрать следующий шаг:** найти ближайшее логичное действие, которое разрешено этим ТЗ.
5. **Выполнить:** сделать действие, не ожидая нового сообщения владельца.
6. **Проверить повторно:** прочитать GitHub после write-операции, проверить SHA и содержимое.
7. **Сохранить checkpoint:** обновить отчёт и актуальный контекст, если изменился существенный статус.
8. **Повторить цикл.**

### 11.1 Не останавливаться из-за одного блокера

Если, например:
- один конфликт требует владельца;
- npm audit временно недоступен;
- runtime QA требует устройства;
- один из файлов не удаётся проверить;
- PR требует review,

то не останавливать весь проект. Зафиксировать точный блокер, изолировать затронутую ветвь работы и продолжить все независимые разрешённые задачи: аудит других commits, проверку остальных файлов, package validation, release metadata, документацию и отчёт.

### 11.2 Когда остановка действительно обязательна

Остановиться только в соответствующей части работы, если:
- дальнейшее действие требует решения владельца;
- есть риск потери данных или необратимого повреждения истории;
- обнаружено нарушение hard constraints;
- конфликт нельзя разрешить без изменения утверждённого контракта;
- GitHub не позволяет выполнить операцию без обхода protection/review;
- невозможно достоверно определить целевой commit или содержимое изменения.

Не обходить блокер догадкой. Но продолжать независимые задачи.

### 11.3 Финальное условие завершения

Задача завершена, когда:
- все релевантные ветки имеют документированный disposition;
- каждый нужный diff либо уже присутствует в default, либо безопасно интегрирован, либо честно отмечен как owner-blocked/out-of-scope;
- все нужные изменения попали в default через проверяемый PR;
- после интеграции выполнен полный quality gate на точном HEAD;
- релиз 0.1.0 подтверждён как существующий и не затронут;
- следующий релиз опубликован только если есть обоснованные новые изменения, иначе письменно зафиксировано, почему новый релиз не создавался;
- release assets, tag, workflow и provenance перепроверены;
- CURRENT_CONTEXT и backlog отражают фактическое состояние;
- полный отчёт опубликован и повторно прочитан.

## 12. Отчётность в GitHub

Полный отчёт создать в:

\`2ESDS/GROK_BRANCH_INTEGRATION_AND_RELEASE_REPORT.md\`

Отчёт должен включать:
1. Дату, scope, owner authorization.
2. Preflight baseline: default branch/HEAD, branch list, PR, tags/releases.
3. Backup branch и SHA.
4. Полную таблицу branch disposition.
5. Постатейный анализ 10 commits / 9 файлов Stage 6.2–6.6.
6. Diff/equivalence evidence для каждого изменения.
7. Что было перенесено, что не переносилось и почему.
8. PR URL, merge method, merge commit SHA.
9. Команды проверок, версии среды, exit codes, test counts.
10. CI workflow URLs и точные tested SHA.
11. npm audit status и, если не удалось, точную причину.
12. Release version decision и SemVer rationale.
13. Tag SHA/target commit, release URL, draft/published state.
14. Asset names/sizes/digests и attestation evidence.
15. Known limitations: LICENSE, Desktop/Android, accessibility, performance, ADR-002.
16. Обновлённый owner-decision register.
17. Что осталось и почему.
18. Ссылку на обновлённый CURRENT_CONTEXT и commit SHA документационного checkpoint.

После публикации отчёта:
- перечитать его с GitHub;
- перечитать CURRENT_CONTEXT;
- проверить, что ссылки открываются;
- проверить, что commit SHA соответствует реальной записи;
- не заявлять DONE до readback.

В \`CURRENT_CONTEXT.md\` обновить только текущие факты; исторические записи не удалять, а маркировать датой и историческим статусом. Не оставлять рядом взаимоисключающие активные статусы.

## 13. Ответ Grok в чате

Пользователь не хочет читать детали отчёта в чате.

После завершения вернуть только короткий список GitHub-ссылок:
- полный отчёт;
- актуальный CURRENT_CONTEXT;
- PR/merge commit (если были);
- новый Release (если был опубликован).

Не копировать в чат содержимое отчёта, технические подробности, сводки или длинные объяснения. Не утверждать, что релиз опубликован, пока GitHub readback не подтвердил \`draft=false\`.

Если задача полностью не завершена, всё равно опубликовать отчёт с точным статусом и вернуть ссылки. Не скрывать незавершённые пункты.

## 14. Официальные источники и правила процесса

При выполнении следовать актуальной документации:

- GitHub — merging a pull request: https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request
- GitHub — merge methods: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github
- GitHub — protected branches: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- GitHub — troubleshooting required status checks: https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks
- GitHub — managing releases: https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository
- GitHub — about releases and tags: https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases
- Obsidian — versions.json: https://docs.obsidian.md/Reference/Versions
- Obsidian community plugin release/install behavior: https://github.com/obsidianmd/obsidian-releases
- Semantic Versioning: https://semver.org/

Практические требования из этих источников:
- PR нельзя сливать, пока он draft или не выполнены требования репозитория.
- Проверки должны относиться к актуальному commit SHA.
- Merge, squash и rebase имеют разные последствия для истории; выбор должен быть осознанным.
- Release основан на Git tag; target commit и assets должны соответствовать версии.
- Obsidian использует GitHub Release assets и версию manifest; tag должен соответствовать версии manifest.
- \`versions.json\` связан с minAppVersion; учитывать и официальное правило Obsidian, и локальный package validator проекта.

---

## 15. Критерии приёмки

- [ ] Свежий default branch и HEAD перепроверены.
- [ ] Создана и проверена backup branch.
- [ ] Все релевантные ветки и PR классифицированы по фактической ancestry.
- [ ] Stage 6.2–6.6 проверен по каждому из 10 commits и 9 файлов.
- [ ] Ни одно изменение не перенесено повторно без проверки эквивалента.
- [ ] Недостающие необходимые изменения интегрированы через PR.
- [ ] PR прошёл актуальные checks; protection/review не обходились.
- [ ] Merge commit и итоговый default HEAD подтверждены readback.
- [ ] Полный quality gate пройден на точном итоговом HEAD.
- [ ] npm audit честно отмечен PASS/FAIL/INCOMPLETE.
- [ ] Release 0.1.0 не изменён.
- [ ] Решение о новом релизе обосновано; версия согласована по SemVer.
- [ ] Manifest/package/changelog/versions согласованы.
- [ ] Новый tag указывает на точный проверенный commit.
- [ ] Release workflow SUCCESS; draft assets проверены; published release readback подтверждён.
- [ ] LICENSE не выбрана и Community submission не выполнен.
- [ ] Runtime/accessibility/performance ограничения не выданы за PASS.
- [ ] Все hard constraints сохранены.
- [ ] CURRENT_CONTEXT и owner register обновлены без активных противоречий.
- [ ] Полный отчёт опубликован и повторно прочитан.
- [ ] В чате возвращены только ссылки.

**Задача не может быть объявлена полностью завершённой, если merge/release не прошли проверки или если отчёт не подтверждён повторным чтением GitHub. В таком случае указать точный блокер и продолжить все остальные независимые разрешённые действия.**
