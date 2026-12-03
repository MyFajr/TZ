# 6.2 — Navigation

## 1. Цель

Сделать единый маршрут между библиотеками и экранами на основе Obsidian Workspace/ItemView lifecycle. Повторное открытие не создаёт дубликаты view; Back/Close не теряет draft и корректно управляет focus.

## 2. Navigation destinations

Использовать destinations из Stage 5 information architecture:
- Library Home;
- Palette Library;
- Background Library;
- Category;
- Favorites;
- Recents;
- Search Results;
- Details/Preview;
- Palette Editor;
- Background Editor;
- Selection Mode;
- Settings/Help только в пределах утверждённого scope.

Stage 7 destinations (Trash, Import, Export, Backup, Restore, History/Activity Log) скрыты, пока соответствующий capability не существует и не принят. Нельзя делать мёртвые маршруты.

## 3. Entry points

Command Palette — обязательная точка входа. Ribbon — дополнительная при наличии. Context menus, hotkeys and card controls используют существующие Action IDs.

Одинаковая семантика команды из разных точек входа вызывает один Action ID, один dispatcher и один handler. Не создавать Action IDs для каждого места размещения.

## 4. Typed navigation state

Состояние навигации должно различать:
- destination;
- library kind (Palette/Background);
- typed category scope;
- query text and query revision;
- sort and filters;
- scroll anchor;
- return destination;
- current editor draft ownership;
- current overlay/modal;
- focus return target.

Не хранить DOM element как persisted navigation state. Focus target — временная ссылка/логический ключ, безопасно разрешаемый при возврате.

## 5. Ephemeral vs persistent

Current destination, query, scroll, open panels, selection and draft — ephemeral view state. Persistent preferences (density, default view, sort, search scope, last destination) относятся к Stage 7 persistence. Не писать preferences в user settings или data.json на Stage 6.

## 6. Workspace / ItemView lifecycle

- Зарегистрировать custom view через Obsidian API и использовать стабильный view type.
- При повторном открытии искать существующий leaf через Workspace API и переиспользовать согласно утверждённому поведению.
- Не держать бессрочный массив stale view instances.
- Учитывать, что Obsidian может создать более одного view instance.
- Все Component, DOM listeners, Obsidian events, observers, timers, subscriptions и async jobs имеют явного owner.
- При закрытии view/modal отменять принадлежащие ей async work и освобождать ресурсы.
- Не уничтожать ресурс, которым владеет другой view.
- Не запускать тяжёлую работу в onload.
- Проверить plugin unload/reload и повторное создание view.

## 7. Back / Close / dirty draft

При попытке покинуть editor:
- pristine draft: обычная навигация;
- dirty draft: Save / Discard / Stay;
- default safe choice: Stay;
- validation failure не очищает draft;
- Save недоступен/disabled при отсутствии production write capability;
- Discard очищает только текущий draft, не библиотечный объект.

Back закрывает верхний безопасный overlay прежде чем менять destination. Escape никогда не подтверждает destructive action.

## 8. Responsive navigation

Compact: нижняя навигация согласно Stage 5 wireframe. Medium/Expanded: rail/sidebar and optional details pane based on actual leaf width. Узкий side pane не должен терять доступ к основным командам. Перестройка layout не должна сбрасывать query/selection/draft без явного правила.

## 9. Тесты

- open view twice → no unintended duplicate;
- split leaf → independent view state and cleanup;
- unload/reload → no orphan listeners;
- route transition → query/sort/filter context preserved per contract;
- focus return after modal;
- dirty editor Back/Close;
- Stage 7 destination hidden while capability absent;
- narrow/medium/expanded layout;
- async query cancelled/ignored after view close.

## 10. Deliverables and Gate

Deliverables: typed navigation state, route map, view registration contract, command entry points, lifecycle ownership map and tests.

Gate: no duplicate unintended leaves/listeners; safe Back/Close; no loss of dirty draft; no Stage 7 false affordance; keyboard focus restored; lifecycle cleanup verified.
