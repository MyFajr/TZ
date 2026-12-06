# Task 25 — независимая проверка доказательств Task 24 и устранение противоречий аудита

**Назначение:** перепроверить качество и полноту результата Task 24. Не переписывать уже сделанную работу без необходимости. Не считать отчёт PASS только по его собственным утверждениям.

**Кодовая база:** \`MyFajr/2esds\`, ветка \`feature/stage-7-persistence\`.  
**Документация:** \`MyFajr/TZ\`, \`main\`.  
**Отправная точка отчёта Task 24:** implementation HEAD \`a107757755cea4372f4628e0ad33f0e70cb661e5\`, CI #595.  
**Отчёт Task 24:** [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](../STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md).  
**Findings:** [STAGE_1_7_FINAL_AUDIT_FINDINGS.md](./STAGE_1_7_FINAL_AUDIT_FINDINGS.md).

## 1. Цель

Установить, подтверждены ли фактическими доказательствами выводы Task 24, или часть работы была закрыта слишком быстро/поверхностно. Нужна проверка исходников, реальных путей выполнения, тестов, CI и branch history, а не повторное изложение предыдущего отчёта.

Не предполагать халтуру заранее. Но и не доверять формулировкам «PASS», «CLOSED», «полная картина» без независимого evidence.

## 2. Сначала проверить безопасность

- Никогда не запрашивать у владельца GitHub PAT, пароль, SSH private key, recovery code или иной секрет.
- Не включать секреты в Markdown, shell history, логи, commits или tool arguments.
- Использовать только уже подключённый авторизованный GitHub integration/credential helper.
- Если настоящий токен был опубликован в сообщении, issue, файле или логе — зафиксировать факт без копирования самого значения и рекомендовать владельцу немедленно отозвать его, проверить audit log и заменить credential. Не пытаться использовать найденный токен.
- Не утверждать, что токен действительно был опубликован, если нет проверяемого доказательства. Фраза из ответа другого ИИ сама по себе не доказывает наличие токена.

## 3. Проверить внутренние противоречия Task 24

### 3.1 Stage 7.7

В recursive report 7.7 отмечен как CLOSED, но в residuals одновременно сказано: «Full malformed-input matrix beyond the covered paths remains partial».

Нужно:
- перечислить все обязательные migration/recovery cases из Task 24 §4.7;
- для каждого указать точный test file + test name и что именно тестируется;
- выполнить недостающие безопасные tests, если они READY и находятся в Stage 7 scope;
- если обязательный пункт не покрыт — изменить статус 7.7 на PARTIAL, указать точный residual и не объявлять закрытым;
- не создавать огромный fuzz campaign, если он не требуется спецификацией. Но обязательную матрицу нельзя объявить ненужной без ссылки на конкретный контракт.

### 3.2 Stage 1–6 PASS

В findings Stage 1–6 помечены PASS, но отчёт должен доказать, что аудит действительно был clause-by-clause, а не только проверкой нескольких инвариантов.

Для каждого Stage 1, 2, 3, 4, 5 и 6:
- дать перечень обязательных требований/подэтапов по актуальной спецификации;
- для каждого — source path/symbol, реальный user/action flow (где применимо), точный test file + test name, exact CI/commit и результат;
- отдельно перечислить NOT VERIFIED, HOST-ONLY, NOT MEASURED, PARTIAL и BLOCKED;
- PASS разрешён только для реально покрытых требований;
- если есть только выборочные тесты/grep/документация — использовать PARTIAL или NOT VERIFIED;
- Stage 1–6 исходники не менять. Это read-only audit.

Особенно подробно перепроверить Stage 6.1–6.7: каждый обязательный Action ID, отсутствие false-success/no-op, selection/query snapshot, pagination/virtualization, bulk operations, Undo/Redo, editor validation, category/detail flows, accessibility, lifecycle/cleanup и Stage 7 durable outcome boundary.

### 3.3 AUD-001 — branch drift

Сейчас AUD-001 говорит, что Stage 6.2–6.6 branch \`2888ae6\` не является предком Stage 7 HEAD, и ожидаемым поведением объявлено присутствие этой линии в Stage 7. Но Task 24 запрещал merge/rebase и требовал только проверить divergence.

Нужно установить:
- является ли этот commit обязательным для Stage 7 integration по принятой архитектуре или это лишь параллельная feature branch;
- какие конкретно изменения из него отсутствуют в Stage 7;
- были ли они уже независимо реализованы в Stage 7 под другими commits/symbols;
- есть ли фактический runtime/action defect, а не только разница ancestry;
- проверить соответствующие actions/tests и сравнить поведение на обоих branch snapshots;
- разделить «branch ancestry drift» и «missing functional fix» на разные findings, если это разные факты.

Не считать merge обязательным только потому, что один commit не является предком другой ветки. Не сливать ветки. Если нет доказанного функционального дефекта или принятого правила ancestry, переклассифицировать AUD-001 в informational integration note либо закрыть его с доказательствами. Если дефект есть — оставить OPEN, описать точный сценарий и не менять Stage 1–6 код.

### 3.4 AUD-002 и AUD-003

Проверить, действительно ли каждый пункт требует физического Android/Desktop устройства. Отделить:
- то, что можно проверить автоматически в CI или mock/integration tests;
- то, что требует настоящего Obsidian host;
- то, что требует Android device и измерителя heap/performance.

Не оставлять целые группы сценариев HOST-ONLY, если доступную часть можно проверить автоматически. Не выдавать byte ceilings за измеренную память.

### 3.5 Вывод «воспроизводимых дефектов нет»

Он противоречит наличию AUD-001 P2 OPEN. Исправить формулировку: либо конкретный P2 функциональный дефект воспроизводится, либо это не дефект, а branch-history note, либо residual существует, но не воспроизводился. Итоговый summary должен совпадать с реестром findings и evidence matrix.

## 4. Повторная проверка Stage 7.1–7.7

На актуальном live HEAD проверить все строки Task 24 §4–5:

- схема, миграции, unknown fields, future schema, typed payloads и references;
- реальные action → use case → repository → adapter → host persistence → reload/readback flows;
- конкурентные записи, stale generation, CAS, rollback и host save failures;
- CRUD, categories, trash/restore/permanent delete и partial reports;
- preferences, favorites, recents, activity и retention;
- ZIP parsing/encoding, STORE/DEFLATE, path validation, duplicate paths, offsets, CRC, SHA-256, nested archives, shared budgets и exact boundaries;
- preflight/conflict resolution, per-object atomicity, interrupted import/resume, operation journal и idempotent retry;
- backup/restore staging, recovery point, commit marker, restart recovery;
- migration backup, durable commit, malformed inputs, unknown/future schema и interrupted migration.

Для каждого пункта — source symbol + exact test name + результат. Утверждение «Zip Slip структурно исключён» доказывать чтением path validation и обработкой entry; одного \`UNLISTED_ENTRY\` недостаточно, если отдельная проверка path normalization/absolute path/traversal не доказана.

Проверить exact current HEAD и точный matching CI заново. Не использовать старый CI, если branch HEAD изменился.

## 5. Отдельно — проверить локальный quality gate

В отчёте сказано, что \`npm run check\` локально прошёл на exact HEAD. Зафиксировать:
- полный фактический stdout/stderr или machine-readable summary;
- exit code;
- версию Node и package manager;
- фактический package script definition;
- test files / test count;
- production build result;
- точный git HEAD и clean/dirty status до и после.

Если логов не сохранилось, не утверждать, что они доступны задним числом. Выполнить заново, если среда доступна; иначе пометить LOCAL RUN NOT REPRODUCED и сослаться на matching CI.

## 6. Рекурсивное исправление и повторный аудит

После проверки:
1. Составить список конкретных gaps и противоречий.
2. Исправить только READY issues в разрешённой Stage 7 области.
3. Stage 1–6 только документировать; исходники не менять.
4. После каждого Stage 7 fix — targeted test, regression test и полный \`npm run check\` (точное имя сначала сверить в package.json).
5. Проверить новый commit, exact CI, branch HEAD и readback.
6. Повторно просканировать все Stage 7.1–7.7 и согласованность Stage 1–7 findings.
7. Продолжать до пустой READY очереди; BLOCKED/HOST-ONLY не должны останавливать независимые READY проверки.

Не создавать искусственные коммиты и не менять код без необходимости.

## 7. Публикация

Обновить:
- [GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md](../STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md);
- [STAGE_1_7_FINAL_AUDIT_FINDINGS.md](./STAGE_1_7_FINAL_AUDIT_FINDINGS.md);
- [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md);
- [CONTEXT_CHANGELOG.md](../../CONTEXT_CHANGELOG.md).

Внести отдельный раздел **Task 25 — independent evidence review**, не стирать историю Task 24. Все статусы должны быть согласованы между файлами. После публикации перечитать файлы из GitHub.

Не менять main/default branch кодового репозитория, не создавать PR/merge/release, не менять пользовательские данные, vault, Obsidian settings или data.json. Stage 8 не начинать.

## 8. Критерий завершения

Результат считается готовым только если:
- устранены логические противоречия отчёта;
- каждый PASS/CLOSED имеет clause-level evidence;
- все открытые findings имеют корректную классификацию и воспроизводимость;
- Stage 7 residuals исправлены либо честно отмечены;
- Stage 1–6 не изменены;
- exact final HEAD, CI, tests и readback подтверждены;
- OWNER ACCEPTANCE остаётся PENDING до решения владельца.

В чате вернуть только ссылки на обновлённые документы и exact CI. Не писать «всё проверено», если доказательств нет.
