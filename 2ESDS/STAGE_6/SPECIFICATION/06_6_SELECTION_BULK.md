# 6.6 — Selection и Bulk Actions

## 1. Цель

Обеспечить корректное выделение объектов при paging, lazy rendering and virtualization. Selection semantics должны опираться на typed object references and query snapshot, а не на текущий DOM.

## 2. Selection model

Selection state содержит:
- library kind;
- typed category scope;
- typed ObjectRefs or query-wide selection descriptor;
- query text/revision;
- filters;
- deterministic sort/snapshot policy;
- selection mode and timestamp only if contract requires it.

DOM nodes and mounted card instances are never the source of truth. Palette refs and Background refs are not interchangeable.

## 3. Scope changes

При смене library type/category/query/filter:
- либо сохранить selection snapshot, если это явно предусмотрено контрактом;
- либо очистить/попросить подтвердить переход;
- никогда не расширять selection незаметно на новый результат.

Пользователь должен видеть текущую область выделения. Selection count отражает реальный scope, а не число видимых карточек.

## 4. Select all and invert

Select all acts on the full current query snapshot, including items not yet loaded/rendered. Invert requires a reliable complete result scope. Если scope нельзя определить, команда disabled с объяснением.

Query snapshot защищает от случайного применения к новым результатам поиска. При изменении query UI должен запросить решение пользователя или начать новую selection scope согласно Stage 5 contract.

## 5. Bulk toolbar

Показывается только в selection mode. Команды берутся из Action Registry and Capability Map. Основные safe actions доступны без скрытия за overflow. Toolbar не перекрывает sticky navigation, focus or keyboard controls.

Long-press не является единственным способом войти в selection mode. Доступны checkbox/explicit command/keyboard equivalent.

## 6. Type safety

Palette move only to Palette category. Background move only to Background category. Mixed selection may be represented for read-only aggregate views but mutating use cases accept only explicitly supported typed union. No implicit conversion.

## 7. Bulk operation results

Единый aggregate OperationReport включает:
- attempted;
- succeeded;
- unchanged;
- skipped;
- failed;
- cancelled;
- per-item typed result/reason;
- operationId and safe diagnostics.

Partial success is not flattened into generic success/failure. One summary is presented; do not emit one toast per object.

Cancel stops scheduling new items; current atomic operation finishes or safely rolls back according to adapter guarantees. Outcome-unknown blocks blind Retry/Undo until reconciliation.

## 8. Stage boundary

Stage 6 implements selection UX and fixture-backed test flows. Persistent favorite/move/delete/category mutations remain gated by Stage 7. No real Trash, permanent delete, import/export or category lifecycle persistence is implemented in Stage 6.

## 9. Tests

- selection count includes unloaded query results;
- select-all snapshot includes all matching results;
- invert disabled without complete scope;
- query change does not silently retarget selection;
- virtualized DOM does not alter selection;
- Palette cannot move to Background category;
- unsupported mixed selection rejects mutation;
- partial result counts and per-item reasons reconcile;
- cancel stops future scheduling safely;
- outcome-unknown blocks unsafe retry/undo;
- selection state cleans up on view teardown.

## 10. Deliverables and Gate

Deliverables: typed selection model, query snapshot, toolbar, bulk report view, fixture tests and explicit Stage 7 capability gate.

Gate: selection remains correct across paging/virtualization; type boundaries intact; partial/cancelled/outcome-unknown behavior explicit; no production persistent mutation.
