# 02 — Общие контракты, capabilities и жизненный цикл операций

## 1. Назначение

Этот документ связывает UI, dispatcher, application use cases и repository ports. Он уточняет уже описанные Stage 5 §5.7 contracts; не меняет schema Palette v2, Background v1, Action IDs или storage design.

## 2. Типобезопасность библиотек

Использовать discriminated unions и branded IDs, если они уже согласованы контрактами. PaletteId нельзя передать BackgroundRepository; PaletteCategoryId нельзя передать в Background scope. Глобальные Favorites/Recents могут отображать union, но команды изменения всегда получают конкретный typed ObjectRef.

Unknown dates остаются unknown/null. Нельзя подставлять текущую дату вместо lastApplied/updatedAt. Стабильные object IDs не переиспользуются для другого объекта.

## 3. Repository Ports и G-10

UI обращается к application use cases. Use cases используют typed ports. Конкретный adapter выбирается только в Composition Root.

Port contract должен явно описывать:
- input и output types;
- typed error taxonomy;
- revision/version expectations;
- pagination cursor and deterministic ordering;
- cancellation semantics, если adapter её поддерживает;
- operationId/idempotency behavior;
- declared capabilities;
- read/write distinction.

In-memory adapter:
- только dev/test;
- использует изолированные fixtures;
- проходит тот же repository contract suite, который позднее должен пройти Stage 7 adapter;
- не читает и не пишет пользовательский Vault, data.json или настройки;
- не выдаёт volatile state за persisted;
- не используется как fallback production.

Stage 6 не выбирает физическое хранилище, serialization format или migration mechanism. Stage 7 принимает отдельный ADR/spike.

## 4. Capability Map

Capability — явное описание поддерживаемой операции для конкретного adapter, scope и среды. Не выводить доступность из наличия кнопки или названия этапа.

Каждая запись availability должна различать:
- supported/enabled;
- unsupported by adapter;
- disabled by stage gate;
- missing context/selection;
- validation failure;
- operation already running;
- permission/host limitation;
- temporarily unavailable.

Disabled reason должен быть понятен человеку и доступен screen reader. Если действие Stage 7 ещё не реализовано, оно скрывается согласно Action Registry; не показывать фальшивую активную кнопку.

Capability Map не является вторым Action Registry. Action ID определяет семантику команды; capability определяет, можно ли выполнить её сейчас в данном контексте.

## 5. Action dispatcher

Поток:
1. UI создаёт typed command input.
2. Dispatcher разрешает deprecated aliases до dispatch.
3. Проверяет регистрацию, typed target, context и capability.
4. Вызывает один application use case.
5. Use case проверяет domain preconditions и вызывает ports.
6. Возвращает typed OperationResult.
7. UI presenter показывает feedback по одному из 13 профилей.

Click handler не содержит бизнес-логики и не обращается к repository напрямую. Один семантический Action ID — один runtime handler, даже если доступно несколько entry points.

G-09: action.trash.open — canonical; action.library.open.trash — deprecated compatibility alias. Alias не имеет второго UI placement, handler, telemetry event или capability.

## 6. Operation lifecycle

Общий lifecycle включает queued, running, cancelling, succeeded, partial, failed, cancelled и outcome-unknown. Дополнительные состояния разрешены только если они не противоречат Stage 5 contracts.

Каждая mutating command получает operationId/idempotency key. Повторный tap во время running:
- не запускает вторую операцию;
- либо подключает UI к текущей операции, если это поддержано;
- либо сообщает, что операция уже выполняется.

Cancelled допустим только после подтверждения безопасной остановки. Если запись прервалась и неизвестно, завершилась ли она, результат — outcome-unknown, не failed и не success.

## 7. Ошибки и сообщения

AppError содержит stable code, stage, typed target (если есть), messageKey, retryable и только безопасные детали. Raw stack trace, абсолютные пути, приватное содержимое заметок и секреты не показываются пользователю.

UI сообщения локализуемы и формулируются по действию и результату. Нельзя строить пользовательское сообщение напрямую из исключения или внутреннего ID.

## 8. Retry, Undo, cancellation

Retry и Undo — разные команды. Retry допускается только если error contract помечает операцию retryable и известен безопасный способ повторения. При outcome-unknown сначала требуется reconciliation по operationId; слепой Retry/Undo запрещён.

Undo доступен только при достоверном checkpoint/revision и отсутствии более новых конфликтующих изменений. Если reversibility не доказана — не показывать Undo как доступную операцию.

Cancel прекращает запуск новых элементов bulk job; текущий атомарный шаг завершается или откатывается в пределах гарантий adapter. Нельзя обещать мгновенную отмену, если adapter не гарантирует её.

## 9. Query revision и stale response protection

Каждый запрос каталога получает монотонный requestRevision или эквивалентный cancellation token. Ответ применяется только если соответствует текущему scope/revision. Более старый ответ не может перезаписать новые результаты.

Debounce — UX optimization, не correctness mechanism. Корректность обеспечивается revision/cancellation. Не запускать неограниченное количество thumbnail/query jobs; ограничивать параллелизм централизованной policy.

## 10. Pagination, cache и invalidation

- Начальный pageSize = 50.
- Верхняя граница управляется централизованной policy/capability по use case/surface.
- 100/200 остаются unmeasured candidates, не hardcoded defaults.
- Cursor pagination требует deterministic tie-break ordering.
- Кэш ключуется typed scope + query + filters + sort + data revision.
- Инвалидация привязывается к подтверждённому изменению данных.
- Не использовать TTL как единственный механизм корректности.
- Cache misses/errors не должны подменять отсутствие данных.
- Не кэшировать user-specific persistent data в тестовом adapter.

## 11. G-11 — Background render capability

Сохраняется полный исходный Background plan. Reading View и Live Preview имеют собственные AdapterCapabilities и deterministic RenderPlan. Поверхностный adapter исключает только то, что не поддерживает, и возвращает diagnostics для каждого omitted layer: stable layer ID + reason.

Значения Reading View/controller = 8 и Live Preview = 6 сохраняются как существующие surface-specific source values. Они не объявляются универсальными performance limits и не меняются без измерений и решения.

Conformance test использует одинаковый исходный fixture для обеих поверхностей и проверяет:
- исходный полный plan не мутирован;
- capabilities различаются только явно;
- RenderPlan детерминирован;
- rendered IDs ожидаемы;
- каждый omitted layer имеет ровно объясняющую диагностику;
- повторный render не накапливает потери слоёв.

## 12. Preview isolation и G-01

Preview работает на neutral sandbox model и не меняет реальные заметки, Markdown, YAML/frontmatter или applied state.

Apply Palette не меняет Background; Apply Background не меняет Palette. Unapply одного типа сохраняет другой тип. Не использовать synthetic empty object для представления отсутствующей ветви. Команды и use cases остаются раздельными.

## 13. Диагностика и наблюдаемость

Для внутренних диагностик фиксировать operationId, Action ID, typed target ID (если безопасно), stage, result category и timing. Не логировать private note content, raw payloads, tokens/secrets или абсолютные пользовательские пути.

Telemetry/analytics не вводить автоматически: если её нет в принятом scope, не добавлять внешнюю отправку данных. Локальная техническая диагностика должна иметь ограниченный объём и понятную политику хранения, согласованную с Stage 7, если она требует persistence.

## 14. Contract testing

Stage 6 создаёт contract suite на typed ports и прогоняет fixture-backed in-memory adapter. В Stage 7 тот же suite запускается против durable adapter. Не писать отдельный «ослабленный» тестовый контракт для production adapter.

Обязательные cases:
- correct type scope;
- empty/not found;
- deterministic pagination;
- revision conflict;
- validation rejection;
- idempotent desired-state favorite;
- duplicate operation protection;
- typed failure;
- partial result;
- cancellation boundary;
- outcome-unknown reconciliation interface;
- no silent memory fallback;
- adapter capability declaration.

## 15. Acceptance criteria

- UI не имеет прямого доступа к storage APIs.
- G-10 полностью соблюдён.
- G-09 alias resolves before dispatch and triggers one handler.
- G-01 apply/unapply independent.
- G-11 source plan retained and omissions diagnosed.
- Stale query response cannot overwrite current state.
- No fake success, false cancellation or blind retry.
- Contract suite is reusable by Stage 7.
