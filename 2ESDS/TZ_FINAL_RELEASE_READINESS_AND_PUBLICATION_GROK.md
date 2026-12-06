# 2ESDS — финальная релизная готовность, сборка и публикация
## Автономное техническое задание для Grok AI

**Документ:** TZ-RELEASE-01  
**Версия:** 1.0  
**Дата:** 7 декабря 2026  
**Статус:** OWNER-AUTHORIZED — EXECUTION REQUIRED  
**Код:** https://github.com/MyFajr/2esds  
**Документация:** https://github.com/MyFajr/TZ  
**Default branch:** foundation/phase-1-project-foundation  
**Отчёт Grok:** 2ESDS/GROK_RELEASE_READINESS_EXECUTION_REPORT.md

---

# 0. Прямое распоряжение владельца

Это задание на фактическое исполнение, а не на подготовку рекомендаций. Grok должен самостоятельно довести проект от состояния после интеграции Stage 1–7 до максимально полной релизной готовности: проверить проект, исправить дефекты, изменить необходимые файлы, собрать плагин, проверить архив, подготовить release notes, выполнить GitHub Release и опубликовать подробный отчёт в MyFajr/TZ.

## 0.1. Автономный режим — обязательный

1. Не ограничиваться аудитом и списком проблем. Все устранимые технические дефекты исправлять самостоятельно.
2. Не останавливаться после этапа, отчёта, CI или обнаружения дефекта. Исправить дефект и автоматически продолжить следующий незавершённый пункт.
3. Не брать паузы и не спрашивать разрешение на обычные технические решения: выбор инструментов, библиотек, build-подхода, тестов, workflow, структуры архива, формата release notes и безопасных исправлений.
4. Для спорного технического решения изучить актуальные официальные источники, сравнить минимум два варианта и выбрать наиболее современный, гибкий, поддерживаемый, безопасный и простой в дальнейшем изменении.
5. Не добавлять зависимость, если нативные Web API или существующая архитектура решают задачу надёжнее.
6. Не выполнять бессмысленную массовую модернизацию. Обновлять только то, что необходимо для совместимости, безопасности, воспроизводимости сборки и выпуска.
7. При одном блокере продолжать все независимые задачи. Не завершать всю работу из-за одной недоступной операции.
8. Не скрывать проблемы, не обходить защиту GitHub и не объявлять PASS без доказательства.
9. Не ждать ответа в чате. Продолжать до выполнения всех доступных задач, публикации релиза или исчерпания независимых действий.
10. После каждого существенного этапа сохранять результат в GitHub.
11. В конце опубликовать полный отчёт в GitHub и вернуть владельцу прямые ссылки, commit SHA и короткий итог.
12. Если действие невозможно из-за разрешений, секретов, конфликта или обязательного решения владельца, точно зафиксировать причину, выполнить всё остальное и не изображать завершение.

## 0.2. Разрешённые действия

В рамках этого ТЗ владелец разрешает:
- читать весь репозиторий 2ESDS и необходимые документы MyFajr/TZ;
- создавать backup и feature branches;
- изменять исходный код, тесты, build-конфигурацию, package scripts, manifest, README, changelog, release workflow и релизную документацию;
- добавлять, удалять или обновлять технические зависимости при доказанной необходимости и обновлять lockfile;
- исправлять дефекты и добавлять регрессионные тесты;
- создавать PR и объединять собственные релизные изменения в default branch после успешного CI;
- создавать SemVer tag и GitHub Release, публиковать GitHub Release после прохождения объективных gates и при отсутствии юридического блокера;
- создавать ZIP для ручной установки;
- обновлять CURRENT_CONTEXT.md, CONTEXT_CHANGELOG.md, CHATGPT_PROJECT_INSTRUCTIONS.md и создавать отчёт Grok в MyFajr/TZ.

## 0.3. Жёсткие запреты

Запрещено:
- открывать или изменять пользовательский Obsidian vault, заметки, .obsidian, настройки Obsidian и реальный пользовательский data.json;
- удалять пользовательские данные, записи, категории, палитры, фоны, настройки или историю;
- менять утверждённые 30 Semantic IDs, определения и пять групп;
- смешивать Palette и Background;
- вводить Light/Dark варианты;
- задавать фон ячеек, строк или колонок таблиц;
- реализовывать 32 декоративных Callout;
- использовать ::: как синтаксис 2ESDS;
- создавать production parser и CM6 semantic decorations до принятия ADR-002;
- менять утверждённые Action IDs и контракты ради удобства;
- удалять backup branches или переписывать опубликованную историю без необходимости;
- помещать секреты, токены, пользовательские данные или содержимое vault в assets, logs и отчёт.

---

# 1. Исходная точка — перепроверить на свежем GitHub readback

Снимок ниже сделан 7 декабря 2026. Перед работой заново проверить default branch HEAD, PR, workflow runs, tags, releases и файлы. Старые SHA — ориентир, не замена актуальной проверке.

## 1.1. Интеграция

- Репозиторий: MyFajr/2esds.
- Default branch: foundation/phase-1-project-foundation.
- PR #16 объединил feature/stage-7-persistence в default.
- Merge commit: 138a46d89dd62a16996f4c14ec5232a3cd16c3e2.
- Task 33 HEAD перед merge: 451a1d22b8154d347686611d21012abb3187d5fd.
- CI #603 на исходном интеграционном HEAD был SUCCESS: TypeScript, lint, format check, tests, production build.
- Отдельный CI на merge commit ранее не был найден.
- Backup branches: backup/stage-7-pre-task33-merge-2026-12-07 и backup/default-before-stage7-integration-2026-12-07.
- PR #15 и #16 — MERGED; PR #10 отображается MERGED после интеграции; PR #14 закрыт как superseded, отдельно не merged.

Не считать merge эквивалентом релиза. Не считать CI на родительском SHA проверкой текущего HEAD.

## 1.2. Предварительно обнаруженные релизные факты

- manifest.json: version 0.1.0, id 2esds, minAppVersion 1.5.0, isDesktopOnly false.
- package.json: version 0.1.0, Node engine >=22, scripts для typecheck/lint/format/test/build/check.
- package-lock.json присутствует.
- esbuild production build создаёт main.js, minify включён, sourcemap выключен.
- .github/workflows/ci.yml содержит quality gate.
- В просмотренном каталоге workflows отдельный release workflow не найден.
- GitHub Releases API ранее вернул пустой список.
- versions.json и styles.css в предварительном root просмотре не обнаружены — проверить полный tree и определить, нужны ли они.
- README говорит, что лицензионное решение требуется до public release.
- README содержит статус Stage 6.1 на feature-ветке — сверить с фактическим default HEAD и актуальными Stage 6/7 документами.
- docs/stage-6/STAGE_6_7_EVIDENCE_LEDGER.md: integration tests PASS; Desktop/Android runtime NOT VERIFIED; accessibility host QA NOT VERIFIED; performance NOT MEASURED.
- docs/stage-7/ZIP_DEPENDENCY_RESEARCH.md описывает собственную ZIP-реализацию STORE/DEFLATE, CRC/SHA, архивные лимиты и оставшиеся WebView/heap/runtime ограничения. Не добавлять ZIP-библиотеку без доказанной необходимости.

---

# 2. Обязательное исследование

Использовать в первую очередь актуальные официальные источники. Сохранить в отчёте дату доступа, URL и краткий вывод.

Минимум:
1. Obsidian — Submit your plugin: https://docs.obsidian.md/Plugins/Releasing/Submit%20your%20plugin
2. Obsidian Manifest: https://docs.obsidian.md/Reference/Manifest
3. Submission requirements: https://docs.obsidian.md/community-directory/submission-requirements-for-plugins
4. Release with GitHub Actions: https://docs.obsidian.md/Plugins/Releasing/Release%20your%20plugin%20with%20GitHub%20Actions
5. Official releases repository: https://github.com/obsidianmd/obsidian-releases
6. SemVer: https://semver.org/
7. GitHub Actions security, permissions, artifacts and attestations: https://docs.github.com/actions
8. npm audit: https://docs.npmjs.com/cli/commands/npm-audit

Проверить актуальные требования к manifest, version/tag, release assets, versions.json, README, LICENSE, developer policies, release automation, provenance, Node LTS, Obsidian API, minAppVersion, Android WebView API и dependency advisories. Если адрес изменился, найти официальный актуальный источник. Не использовать устаревшие сторонние инструкции вместо официальной документации.

---

# 3. Полный аудит репозитория

## 3.1. GitHub и история

Проверить:
- актуальные default branch и HEAD SHA;
- feature branches с незамерженными изменениями Stage 1–7;
- открытые/draft PR и обязательные незавершённые задачи;
- сравнение default с integration/feature branches;
- наличие потерянных или не включённых в default изменений;
- merge conflicts и незавершённые интеграции;
- все workflows и последние CI runs;
- tags, releases, prereleases и assets;
- отсутствие секретов, временных файлов, source maps, node_modules, пользовательских данных и тестовых fixtures в release payload.

Перед первым изменением создать backup branch от свежего default HEAD с датой и SHA в названии. Не force-push.

## 3.2. Проверка реальной сборки Stage 1–7

Проверить код и wiring, а не только отчёты:
- entry point и composition root;
- core domain/contracts;
- semantic registry и invariants;
- Palette/Background rendering;
- UI navigation and screens;
- actions/commands;
- selection and bulk operations;
- persistence/repository/storage;
- import/export/ZIP;
- migrations and backward compatibility;
- lifecycle cleanup;
- scoped styles;
- tests and failure paths;
- integration points between stages.

Убедиться, что весь плагин собран как единое приложение Obsidian. Наличие модуля без подключения в composition root или action handler не считается реализованной функцией. Не начинать новый Stage и не расширять product scope: задача — стабилизация уже реализованного.

## 3.3. Обязательные инварианты

Проверить тестами:
- ровно 30 утверждённых Semantic IDs и 5 групп;
- идентификаторы и определения не изменены;
- Palette и Background независимы;
- нет Light/Dark branching;
- нет table cell/row/column background fills;
- нет 32 декоративных Callout;
- ::: не используется как синтаксис 2ESDS;
- production parser не создан до принятия ADR-002;
- пользовательские Markdown/frontmatter не меняются;
- пользовательские данные доступны только через предусмотренный plugin storage;
- нет скрытого fallback с persistent storage на memory;
- listeners, DOM handlers, observers и timers корректно очищаются;
- ошибки и частичные операции обрабатываются безопасно;
- CSS не протекает на элементы вне плагина.

Не дублировать уже имеющиеся тесты без причины. Недостающие тесты добавить.

---

# 4. Версия и manifest

## 4.1. SemVer decision

Предварительная текущая версия — 0.1.0. Определить подходящую версию по реальному состоянию:
- 1.0.0 — только если первая публичная версия действительно стабильна и представляет завершённый согласованный продукт;
- 0.x.y — если это beta/preview или формат/API ещё существенно меняются;
- не выбирать 1.0.0 ради красивого номера;
- не оставлять 0.1.0 без анализа.

В отчёте обосновать выбор. Одна и та же версия должна быть синхронизирована во всех нужных местах.

## 4.2. Version consistency

Проверить и синхронизировать при необходимости:
- manifest.json version;
- package.json version;
- Git tag;
- GitHub Release title;
- release asset manifest;
- versions.json, если он нужен по актуальным правилам совместимости;
- version strings в документации/build metadata.

Не создавать файл, который не требуется проекту или Obsidian.

## 4.3. Manifest audit

Проверить все поля по актуальной официальной схеме: id, name, version, minAppVersion, description, author, authorUrl, isDesktopOnly и необязательные поля.

Особенно:
- id 2esds должен оставаться стабильным и совпадать с plugin folder id;
- name и description должны соответствовать требованиям и реальным функциям;
- minAppVersion обосновать фактическими API;
- isDesktopOnly=false допустим только при отсутствии обязательных Node/Electron/Desktop-only runtime API;
- проверить production bundle на Node/Electron imports в Android path.

Добавить компактную автоматическую manifest/schema/version consistency validation в CI.

---

# 5. Android compatibility и отложенная проверка телефона

Владелец прямо распорядился: личную проверку на его телефоне проводить только в самом конце, после подготовки и публикации релиза. Не требовать телефонный тест до релиза и не менять порядок.

До релиза выполнить всё возможное без телефона:
- статический Android compatibility audit;
- анализ Node/Electron imports;
- проверка Web APIs в минимальном поддерживаемом Obsidian WebView;
- STORE/DEFLATE/fallback tests;
- проверка недоступных browser APIs;
- измерения памяти в доступной среде;
- чистая Linux CI build;
- migration/serialization/ZIP tests с крупными и повреждёнными входами;
- безопасный отказ при повреждённом архиве и превышении лимитов.

Не объявлять Android runtime PASS без реального устройства. Личный телефон: DEFERRED UNTIL AFTER RELEASE. Отсутствие телефонного теста не должно останавливать остальные работы.

После публикации подготовить владельцу точную ссылку, инструкцию установки, checklist основных сценариев и rollback. Если найден дефект — bugfix branch, regression test и новая patch version; старый release не переписывать.

---

# 6. Build и CI gates

На чистом runner выполнить для точного release candidate SHA:
1. checkout;
2. npm ci;
3. typecheck;
4. lint;
5. format check;
6. unit tests;
7. integration tests;
8. production build;
9. package validation.

Использовать lockfile и npm ci. Не подавлять ошибки/аудит ради зелёного CI. Если текущий workflow использует --no-audit, сделать отдельный security audit job.

Обязательные gates:
- TypeScript: 0 errors;
- ESLint: 0 errors; warnings классифицированы;
- Prettier clean;
- unit/integration tests PASS;
- production build PASS;
- manifest validation PASS;
- version consistency PASS;
- bundle inspection PASS;
- package validation PASS;
- critical/high advisories рассмотрены;
- clean working tree перед tag;
- CI PASS на точном release candidate SHA.

При падении теста найти причину, исправить и добавить regression test. Не удалять/ослаблять тесты ради PASS.

После merge release PR дождаться CI именно на итоговом merge commit. CI на feature HEAD/родительском commit недостаточен.

---

# 7. Зависимости и безопасность

1. Выполнить npm audit.
2. Проверить прямые/транзитивные зависимости, лицензии, поддержку и maintenance status.
3. Перепроверить ранее упоминавшиеся 10 dev dependencies с advisories; не считать старый список актуальным без проверки.
4. Разделить runtime и dev dependencies.
5. Не включать dev dependencies в release bundle.
6. Не обновлять все пакеты без разбора; изучить changelog и breaking changes.
7. Выбирать поддерживаемые версии Node/TypeScript/esbuild/Vitest, совместимые с проектом.
8. Для advisory без исправления указать reachability, severity, mitigation и причину принятия риска.
9. Не подавлять findings без обоснования.
10. Не добавлять ZIP dependency, если текущая реализация соответствует требованиям.
11. Не включать секреты/credentials в логи и отчёт.

В отчёте нужна таблица: package, version, advisory, severity, runtime/dev, reachability, action, evidence.

---

# 8. Производительность

Измерить доступные метрики:
- production bundle size;
- build duration;
- критические unit/integration paths;
- ZIP encode/decode на малом, среднем, крупном payload;
- поиск, фильтрация, bulk operations на representative fixtures;
- storage load/save и migrations;
- повторное открытие/закрытие views и cleanup;
- память там, где измерение достоверно.

Указывать environment, dataset, command, repetitions, median/p95 и ограничения. Не выдавать synthetic benchmark за реальную производительность Android. Не придумывать budgets: измерить baseline, предложить provisional budget с обоснованием. Недоступные device/host metrics пометить NOT MEASURED.

---

# 9. Упаковка и ZIP

## 9.1. Obsidian release assets

Подготовить:
- main.js;
- manifest.json;
- styles.css, если проект действительно поставляет отдельный stylesheet.

Не прикладывать package.json, package-lock.json, src, node_modules, tests, source maps, local files или secrets к стандартному plugin asset set. Не создавать пустой styles.css только для вида. Проверить фактическую поставку CSS.

## 9.2. ZIP для ручной установки

Создать дополнительный архив 2esds-<version>.zip:
- main.js, manifest.json и styles.css (если нужен) находятся непосредственно в корне ZIP;
- нет лишней вложенной папки;
- нет src, node_modules, package files, source maps, tests и dev config;
- ZIP открывается стандартным reader;
- проверены CRC, SHA-256 и список файлов;
- повторная распаковка подтверждает целостность;
- архив проходит автоматический install-package validation.

## 9.3. Provenance и hashes

- Сборка на чистом runner.
- SHA-256 для каждого asset.
- Artifact manifest с version, source commit, workflow run, toolchain и hashes.
- Сравнить повторные сборки, если это возможно.
- Если сборка не reproducible, указать причину; стабилизировать только при оправданной стоимости.
- Использовать GitHub Actions artifact attestations/provenance, если официальный механизм доступен и permissions минимальны.
- Не заявлять reproducible build без реального сравнения.

---

# 10. Release automation и GitHub Release

Проверить наличие .github/workflows/release.yml. Если нет или он не обеспечивает безопасный выпуск — создать.

Рекомендуемая схема:
1. Trigger только по явному SemVer tag.
2. Checkout tag commit.
3. Setup Node по .nvmrc/единому источнику.
4. npm ci.
5. Полный quality gate.
6. Production build.
7. Manifest/version validation.
8. Package validation.
9. SHA-256.
10. Attestation/provenance при доступности.
11. Создание GitHub Release (draft, если требуется ручная проверка).
12. Upload main.js, manifest.json, styles.css при наличии, ZIP, checksums/asset manifest.
13. Workflow summary со ссылками и SHA.

Использовать минимальные GitHub Actions permissions. Не выдавать write permissions всем jobs. Закреплять сторонние actions на commit SHA, если это актуальный поддерживаемый подход. Не выпускать релиз на каждый push.

Tag должен точно соответствовать manifest version. Использовать формат tag из актуальной официальной документации Obsidian; не добавлять v, если официальное требование — чистый X.Y.Z. Не переиспользовать tag. Опубликованные assets старой версии не изменять.

После gates создать GitHub Release, приложить release notes и assets, проверить их скачивание и целостность. Не подавать Community Directory автоматически, если требуется отдельная авторизация владельца или отсутствует принятая лицензия. GitHub Release и Community Directory approval — разные действия.

---

# 11. README, changelog и лицензия

## 11.1. README

Обновить на основе реальной функциональности:
- назначение и актуальный статус;
- функции, реально доступны пользователю;
- требования к Obsidian;
- установка через GitHub Release и ZIP;
- обновление и rollback;
- import/export и ограничения;
- известные ограничения;
- ссылки на документацию/issues.

Удалить устаревшие статусы Stage 6.1, если они не соответствуют фактическому default. Не обещать функции, которые не подключены или не проверены.

## 11.2. Changelog/release notes

Создать или обновить CHANGELOG.md. Release notes должны быть пользовательскими, не списком внутренних commits. Включить возможности, исправления, изменения поведения, требования, migrations/compatibility, известные ограничения и device QA status.

Разделять VERIFIED, NOT VERIFIED, DEFERRED и KNOWN LIMITATION. Не заявлять device/performance PASS без доказательств.

## 11.3. Лицензия — единственный owner-only legal guard

README говорит, что исходный код пока unlicensed и лицензионное решение должно быть принято до public release.

Изучить варианты MIT, Apache-2.0, GPL-3.0 и сохранение proprietary/unlicensed. Подготовить короткую рекомендацию с последствиями.

Не добавлять LICENSE и не предоставлять третьим лицам права на код без документированного решения владельца. Это не техническое предположение.

Если решения нет:
- продолжить все технические задачи;
- подготовить release candidate, assets и draft GitHub Release;
- не публиковать public release и не подавать Community Directory submission;
- в отчёте один раз указать точный owner-only blocker и рекомендуемый вариант;
- не останавливать остальные работы и не повторять вопрос.

Если найдена ранее утверждённая лицензия, использовать её и не поднимать вопрос повторно.

---

# 12. Package compatibility validation

Проверить:
- manifest schema;
- plugin id;
- tag = manifest version;
- обоснованность minAppVersion;
- соответствие isDesktopOnly фактическим runtime APIs;
- main.js собран из текущего source commit;
- отсутствие missing runtime imports;
- корректность styles.css;
- root files и release assets;
- versions.json, если нужен;
- скачивание release assets;
- распаковку ZIP прямо в plugin folder;
- список файлов и hashes.

Добавить компактный автоматический validator, например scripts/validate-release.mjs, и запускать его в CI/release workflow.

---

# 13. Обратная совместимость и данные

Используя только тестовые fixtures репозитория:
- migrations старых форматов;
- save/load round-trip;
- corrupted/incomplete data;
- generation conflicts/external settings change;
- backup/restore;
- import preview и safe failure;
- failed import не меняет текущие данные;
- точный scope bulk operations;
- безопасное поведение Trash;
- serialization/archive limits;
- rollback.

Не читать настоящий пользовательский data.json.

---

# 14. Branching и merge

1. Получить актуальный default HEAD.
2. Создать backup branch.
3. Создать feature branch release/final-readiness-<date>.
4. Все изменения — только в feature branch.
5. Разбить изменения на логические commits.
6. Создать PR в foundation/phase-1-project-foundation.
7. Дождаться CI, исправить required failures.
8. Merge обычным способом, без force push.
9. Проверить итоговый merge commit и CI именно на нём.
10. Только после этого создавать release tag.

Если GitHub protection запрещает merge, не обходить защиту. Оставить PR открытым, продолжить остальные возможные проверки и указать точную причину.

---

# 15. Release notes

Включить:
- название и version;
- краткое описание 2ESDS;
- реально доступные возможности;
- import/export и ZIP limits;
- совместимость и min Obsidian version;
- установка/обновление;
- известные ограничения;
- device QA status;
- README/issues links.

Не включать внутренние branch names, неподтверждённые обещания и несущественные технические подробности.

---

# 16. После релиза — проверка телефона владельца

Только после опубликованного и проверенного GitHub Release подготовить владельцу:
1. точную ссылку на релиз;
2. файл и инструкцию установки;
3. способ проверить версию;
4. короткий checklist;
5. какие скриншоты/ошибки прислать;
6. безопасный rollback.

Проверить на телефоне: установка, запуск, UI, навигация, Palette и Background независимо, apply/unapply, каталог/поиск, selection/bulk, persistence после перезапуска, ZIP import/export, повреждённые/крупные архивы в разумном сценарии, отсутствие влияния на Markdown/YAML/frontmatter и чужие стили.

До получения фактических результатов не заявлять, что телефон протестирован. Если найдётся дефект — bugfix branch, regression test и новый patch release; старый release не менять.

---

# 17. Обязательный отчёт Grok

Создать в MyFajr/TZ файл:
2ESDS/GROK_RELEASE_READINESS_EXECUTION_REPORT.md

Отчёт обязателен, даже если некоторые пункты BLOCKED. Включить:
1. дату начала/завершения;
2. исходный default HEAD и итоговый release commit;
3. branches/PR URLs/statuses;
4. изменённые файлы и назначение;
5. version и SemVer rationale;
6. manifest audit;
7. Node/toolchain versions;
8. фактически выполненные commands;
9. typecheck/lint/format/tests/build;
10. CI URLs и точный SHA каждого run;
11. security audit/advisories/reachability;
12. bundle size;
13. package file list;
14. ZIP validation и SHA-256;
15. Git tag и Release URL;
16. release assets URLs;
17. release notes;
18. runtime/device QA;
19. performance metrics;
20. license/Community Directory status;
21. риски и blockers;
22. post-release действия владельца;
23. commit SHA отчёта.

Каждый пункт пометить VERIFIED, PASS, NOT VERIFIED, NOT MEASURED, DEFERRED, BLOCKED или NOT APPLICABLE. Для каждого PASS приложить workflow URL, test output, commit, file path или artifact URL. Не скрывать отрицательные результаты.

---

# 18. Контекст и проектные источники

После существенных этапов обновлять:
- 2ESDS/CURRENT_CONTEXT.md;
- 2ESDS/CONTEXT_CHANGELOG.md;
- 2ESDS/CHATGPT_PROJECT_INSTRUCTIONS.md.

CURRENT_CONTEXT должен содержать актуальные default HEAD, release branch, PR, version, manifest/build status, CI, tag/release, device QA status DEFERRED UNTIL AFTER RELEASE, performance/security status, ссылки на это ТЗ и отчёт Grok, следующий шаг.

Исторические разделы не удалять без необходимости. Устаревшие статусы помечать как исторические.

CHATGPT_PROJECT_INSTRUCTIONS должен фиксировать:
- активное ТЗ релизной готовности;
- выданное владельцем разрешение на релизные изменения в рамках ТЗ;
- запрет менять пользовательский vault/data.json/настройки;
- телефонная проверка только после релиза;
- обязательный отчёт Grok в GitHub.

После записи каждого файла перечитать его с GitHub, проверить содержимое и commit SHA.

---

# 19. Критерии завершения

- [ ] Актуальный default branch/HEAD проверен.
- [ ] Не потеряны обязательные изменения Stage 1–7.
- [ ] Релизные инварианты соблюдены.
- [ ] Version выбрана и обоснована.
- [ ] Manifest валиден и согласован с package.json.
- [ ] minAppVersion и isDesktopOnly обоснованы.
- [ ] README/changelog актуальны.
- [ ] License status документирован.
- [ ] Dependencies/advisories классифицированы.
- [ ] Полный CI на release candidate PASS.
- [ ] CI на итоговом merge commit PASS.
- [ ] Production build PASS.
- [ ] Release assets созданы и проверены.
- [ ] ZIP имеет правильную структуру и проверенные hashes.
- [ ] Release workflow проверен.
- [ ] Release notes подготовлены.
- [ ] GitHub Release опубликован, если нет owner-only/legal blocker.
- [ ] Assets доступны и скачиваются.
- [ ] Отчёт Grok опубликован и перечитан.
- [ ] CURRENT_CONTEXT/CHANGELOG/PROJECT_INSTRUCTIONS обновлены и перечитаны.
- [ ] Владелец получил ссылки и commit SHA.
- [ ] Телефонная проверка оставлена на post-release и не объявлена выполненной.

Если публикация заблокирована лицензией или недоступным разрешением, техническая работа всё равно должна быть закончена: draft release, assets, проверки и отчёт. Указать ровно одно требуемое действие владельца.

---

# 20. Первые действия — без ожидания

1. Прочитать это ТЗ полностью.
2. Прочитать CURRENT_CONTEXT и CHATGPT_PROJECT_INSTRUCTIONS.
3. Перепроверить default branch, HEAD, PR #16, CI #603, backups, tags и Releases.
4. Прочитать manifest, package, lockfile, README, AGENTS, CI workflow, build config, Stage 6/7 evidence ledger и ZIP research.
5. Создать backup и release feature branch.
6. Выполнить read-only baseline audit.
7. Исправлять дефекты и добавлять regression tests.
8. Исследовать официальные Obsidian/GitHub release requirements.
9. Довести version, manifest, package validator, release workflow, README/changelog, build и assets.
10. Создать PR, пройти CI, merge, проверить CI на merge commit.
11. Создать tag и GitHub Release/draft по правилам этого ТЗ.
12. Проверить скачивание assets.
13. Опубликовать полный отчёт Grok в MyFajr/TZ.
14. Обновить и перечитать CURRENT_CONTEXT, CONTEXT_CHANGELOG и CHATGPT_PROJECT_INSTRUCTIONS.
15. Вернуть владельцу короткий результат со ссылками и commit SHA, а не новый план.

**Главное правило:** «готово» подтверждается фактическими GitHub-изменениями, CI, сборкой, валидированными assets, GitHub Release и опубликованным отчётом, а не намерением или неподтверждённым заявлением.
