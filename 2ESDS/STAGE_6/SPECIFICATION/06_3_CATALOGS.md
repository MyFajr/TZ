# 6.3 — Catalogs

## 1. Цель

Реализовать отзывчивые каталоги Palette и Background на больших библиотеках без смешения типов, полной загрузки DOM и нарушения search/pagination/selection contracts.

## 2. Два самостоятельных каталога

Palette Library и Background Library имеют отдельные:
- typed scope and IDs;
- repository port;
- query contract;
- validators and preview models;
- applied state;
- categories and filters;
- object detail/editor routes.

Shared presentation допустим только с discriminated typed view model. Нельзя определять тип объекта по наличию поля или смешивать нетипизированные коллекции.

Favorites/Recents могут агрегировать обе сущности для чтения, но каждый action получает конкретный ObjectRef.

## 3. Представления и карточки

Grid и List — P0. Density variants — P1 согласно §29.1. Карточка показывает корректный preview своего типа, название, разрешённые metadata, category, dates, favorite/applied state.

Palette card preview показывает approved semantic roles и не притворяется Background. Background card preview отображает реальный composited Background layers и не использует Palette color как замену.

Неизвестная дата отображается как unknown/omitted, не подставляется текущая. Ошибка thumbnail не ломает каталог и не блокирует действия.

## 4. Categories

Category list и category contents используют typed category scope. Hide from quick bar не удаляет категорию из полной библиотеки. Category order/pinning/cover and advanced category management остаются в приоритете, указанном §29.1; не повышать P1/P2.

Счётчики категорий должны быть явно определены: derived или поддерживаемые атомарно; UI не придумывает count. Palette category не может принимать Background item и наоборот.

## 5. Search

Search scope: текущая категория или текущая библиотека. Palette и Background не объединяются в одном запросе.

Ranking сохраняет Stage 5 §5.7:
1. exact object name;
2. exact category name;
3. exact tag/keyword;
4. prefix/beginning-of-word;
5. partial name;
6. description match.

Default tie-break: updatedAt descending, normalized name, stable ID; при user-selected sort применять canonical tie-break policy из исходной спецификации. Пустой query возвращает catalog order, а не relevance.

Каждый request получает revision. Старый ответ не может заменить результат нового запроса. Debounce централизован; он не заменяет stale-response protection.

## 6. Filters and sorting

- Только поля, существующие в approved contracts.
- Filter operators typed and validated.
- Комбинация фильтров conjunctive, если canonical spec не определяет иначе.
- Filter chips соответствуют применённым фильтрам.
- Reset filters не очищает search query.
- Sort items не меняет category order.
- Stable tie-break обязателен.
- Не показывать сортировку по недоступной metadata.
- Saved filters — только по приоритету §29.1.

## 7. Pagination and rendering

- Initial pageSize = 50.
- Верхний лимит задаётся централизованной policy/capability по surface/use case.
- 100/200 — unmeasured candidates, не фиксированные лимиты.
- Cursor pagination deterministic.
- Не загружать и не монтировать всю библиотеку сразу.
- Lazy rendering обязателен.
- Virtualization — только после измерений, проверки доступности, focus behavior и сохранения selection semantics.
- Selection model не зависит от смонтированных DOM nodes.
- Не использовать бесконечный scroll как единственный путь к результатам.
- Ограничить одновременно выполняющиеся thumbnail/query jobs.
- Кэш ключуется typed scope + query/filter/sort + data revision; invalidation по подтверждённым изменениям.

## 8. States

Явно различать:
- initial;
- loading first page;
- loaded;
- loading next page;
- empty library;
- empty category;
- empty search;
- filtered empty;
- refreshing;
- partial/unavailable preview;
- error loading;
- capability disabled;
- stale data/retryable refresh.

Empty search не является ошибкой. Error state должен давать безопасный recovery action. Нельзя показывать пустой экран без объяснения, если данные не загрузились.

## 9. Performance

Измерять реальные interactions: search typing, filter apply, grid/list switch, scroll, open details, thumbnail rendering, paging. INP может быть полезным веб-ориентиром для интерактивной задержки, но не объявляется автоматическим acceptance metric для Obsidian plugin без подходящего runtime instrumentation.

Не выполнять full-library scan на каждом render. Изменение favorite не должно пересоздавать весь каталог. Использовать keyed updates или минимальный локальный rerender.

## 10. Тесты

- Palette scope rejects Background refs and reverse;
- exact search ranking and deterministic tie-break;
- empty query uses catalog order;
- stale response is ignored;
- page cursor stable and no duplicates/skips;
- pageSize policy enforced;
- full library not rendered to DOM;
- selection unaffected by virtualization;
- filters reset without clearing query;
- errors vs empty states;
- thumbnail failure isolation;
- cache invalidation after revision change;
- accessibility navigation through grid/list.

## 11. Deliverables and Gate

Deliverables: two catalogs, category presentation, Grid/List, search/sort/filter, pagination/lazy rendering, typed query state, cache/cancellation policy, empty/error states, evidence.

Gate: type boundaries intact, query ranking matches Stage 5, paging is deterministic, pageSize policy respected, large catalog does not create unbounded DOM, P1/P2 backlog preserved.
