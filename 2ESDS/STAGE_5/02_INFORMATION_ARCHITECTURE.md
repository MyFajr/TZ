# 5.2 — Информационная архитектура

**Статус:** COMPLETED — проектное решение, часть деталей PROPOSED  
**Основа:** проверенная инвентаризация 5.1 и канонические разделы 4–18 спецификации.

## 1. Принципы модели сущностей

- Библиотека содержит типизированные объекты, а не одну сущность «тема».
- Навигация может быть общей, но Palette и Background имеют разные каталоги, фильтры типа, details, editor, validator, apply action и payload.
- Общие UI-компоненты переиспользуются через typed props и не объединяют доменную модель.
- Category принадлежит ровно одному типу библиотеки.
- Favorite и Recent — views/relations к объектам, а не третий визуальный тип.
- UI state, библиотечные preferences и object payload — три разные области состояния.

## 2. Разделение типов и области действия

| Сущность | Тип/область | Владелец данных | Запрещённое смешение |
|---|---|---|---|
| Palette | esds-palette / Schema v2 | Palette repository later | Не содержит Background fields |
| Background | esds-background / Schema v1 | Background repository later | Не содержит Palette roles |
| Category | palette или background | Category repository later | Нельзя выбрать категорию другого типа |
| Favorite | relation/flag per object | Library application layer | Не превращается в отдельный payload |
| Recent | event/reference + event kind | History service later | Open event не считается Apply event |
| Library preferences | per library type | Preferences repository later | Не попадают в Palette/Background JSON |
| Import manifest | package-level schema | Import/export service later | Никогда не валидируется как Palette/Background |
| Operation record | operation ID, status, progress/errors | Operation journal later | Не заменяет источник истины о самих объектах |

Все поля здесь — концептуальные контракты Stage 5. Точная схема и миграции утверждаются в Stage 7.1.

## 3. Библиотечная оболочка и отдельные представления

### Основные destinations на Compact
1. Палитры.
2. Фоны.
3. Избранное.
4. Недавние.
5. Меню.

Это адаптация продукта 2ESDS. Категории открываются из соответствующих библиотек, не занимают отдельную постоянную вкладку. Поиск находится в верхней панели текущего каталога, не выносится в отдельный нижний destination.

### Medium / Expanded
- Compact width: bottom navigation.
- Medium: navigation rail либо компактная leading navigation, если ширина контента ограничена.
- Expanded: persistent navigation rail/drawer и list-detail layout.
- Сами названия destinations и смысл действий не меняются при смене layout.
- В широком экране список и выбранные детали могут быть показаны одновременно; на компактном — последовательная навигация.
- Не растягивать карточки или текст на всю ширину только потому, что пространство доступно.

### Карта высокого уровня

~~~text
2ESDS Root
├── Палитры (Library<Palette>)
│   ├── Все Palette
│   ├── Категория Palette
│   ├── Details / Preview<Palette>
│   └── Editor<Palette>
├── Фоны (Library<Background>)
│   ├── Все Background
│   ├── Категория Background
│   ├── Details / Preview<Background>
│   └── Editor<Background>
├── Избранное (typed union view)
├── Недавние (typed event view)
└── Меню
    ├── Все категории (раздельные type scopes)
    ├── Управление библиотекой
    ├── Корзина (Stage 7; hidden until implemented)
    ├── Import / Export (Stage 7; hidden until implemented)
    ├── Backup / Restore (Stage 7; hidden until implemented)
    ├── История операций (Stage 7; hidden until implemented)
    └── Справка / Preferences
~~~

## 4. Карта экранов и переходов

| Screen ID (design-local, not Action ID) | Entry | Content | Exit/back |
|---|---|---|---|
| S01 Palette Library | nav/action.library.open.palette | категории quick strip, search, grid/list | Category, Details, Create |
| S02 Background Library | nav/action.library.open.background | background previews, категории, search | Category, Details, Create |
| S03 Category Index | category management | tabs/type switch + category list | Category details / back |
| S04 Category Library | category.open | typed objects and scope label | object details / back |
| S05 Palette Details | card.open | Palette-specific details, apply, preview | Editor / catalog |
| S06 Background Details | card.open | Background-specific details, apply, preview | Editor / catalog |
| S07 Favorites | favorites nav | typed union with clear type chips | Details / source library |
| S08 Recents | recents nav | event kind + timestamp + object type | Details / source library |
| S09 Search Results | search | query, scope, relevance, results | details / clear / back |
| S10 Sort & Filter | catalog menu | typed options and active filter chips | catalog |
| S11 Selection Mode | long press/checkbox | count, selected states | bulk menu / exit |
| S12 Bulk Action Surface | selection action | only compatible operations | report/catalog |
| S13 Palette Editor | create/edit Palette | 30 fixed roles, palette preview | save / discard / stay |
| S14 Background Editor | create/edit Background | supported layers/effects only | save / discard / stay |
| S15 Preview | details/editor | neutral note + preview nav | previous/next, apply or close |
| S16 Category Editor | category management | create/rename typed category | save/cancel |
| S17 Delete Confirmation | destructive action | name/count/affected items/strategy | cancel/commit |
| S18 Import & Conflicts | Stage 7 only | inspect archive, dry-run, conflict decisions | cancel/commit/report |
| S19 Export | Stage 7 only | scope, format, destination, validation | cancel/result |
| S20 Backup/Restore | Stage 7 only | backup/restore plan and integrity result | cancel/commit/report |
| S21 Empty/Error States | all relevant screens | contextual empty/loading/failed/unavailable | retry/back/action |

## 5. Навигация Compact / Medium / Expanded

### 5.1. Compact (target 360–599 dp)
- Bottom navigation has five destinations, icons with labels or clear selected label.
- Current library title and top actions remain at top; search and overflow are discoverable.
- Category strip horizontally scrolls and can open full category index.
- Grid normally 2 columns only when minimum card content width is maintained; otherwise 1.
- Details/editor opens as a full screen view; bottom action bar stays reachable, accounting for keyboard and system insets.
- Sheets use a height that keeps primary choices visible, with internal scrolling only when needed.
- Touch action target target is at least 48×48 dp; visual icon may be smaller inside hit area.

### 5.2. Medium (600–839 dp)
- Navigation rail or leading compact navigation.
- Library grid 2–3 columns based on actual card min width.
- Optional details pane is used only when remaining content width still supports readable cards.
- Editor can use two or three columns: role/layer navigation, controls, preview.
- Modal becomes anchored dialog or side panel when that improves reachability and context.

### 5.3. Expanded (840 dp and more)
- Navigation rail/permanent drawer.
- List-detail or grid-detail split: library content at left/center, selected preview/details at right.
- Details panel has a bounded width; long content does not stretch.
- Palette/Background editor uses persistent preview pane.
- Bulk toolbar replaces selection-specific controls without moving the content grid.
- Import/backup reports and comparison view can use two-pane layout at Stage 7.

### 5.4. Breakpoint principle

Values 600/840 dp are Android window-size-class reference points, not device detection or hard-coded phone/tablet checks. Design must react to current available pane/window width, height, sidebars and split-screen; verify around breakpoint edges and under Obsidian side panes. The actual compact layout should work at narrow panes even when the host device is Desktop.

## 6. Context navigation and preservation

- Navigation stores ephemeral query, filters, sort, density, scrollAnchor, selectedCategoryId, and optional selection state in view/session state.
- Returning from Details/Preview restores exact prior catalog state where safe.
- Editor draft is retained while opening preview; closing preview returns to the same draft and scroll/field position.
- Closing plugin view disposes listeners and view-only subscriptions. Persistent user preferences are not conflated with ephemeral view state.
- Back closes the topmost non-destructive layer first, then returns to previous screen; it must not discard dirty editor or confirm delete.
- If source object changed while Details/Editor is open, display stale/revision conflict instead of silently overwriting.

## 7. Search, sort, filter, density and scope

- Default scope is current library (Palette or Background).
- Global search is optional and explicit; every result carries type and a typed action; it is not a mixed object editor.
- Exact match ranking precedes partial. Stable tie-break is selected sort or, by default: updatedAt descending → normalized name ascending → stable ID.
- Query sorting must not erase the relevance rank; selected user sort is a tie-break after relevance as defined in source spec.
- Sorting by created/modified/last-used only appears when valid timestamps exist; unknown dates are shown as unknown and placed deterministically.
- Filters are conjunctive by default; active filters are visible chips and can be individually removed.
- Density is separately stored for Palette and Background: Large, Medium, Compact, List. Density changes preserve query, filters, selected sort and scroll anchor.
- Category scope in quick bar is a shortcut, not the only way to find hidden categories.

## 8. Category model, pins, hidden and cover

- Category has strict typeScope = Palette | Background.
- Pinned categories appear in quick strip in stable pinOrder.
- Hidden from quick bar means hidden only from quick access; category remains in full category list and global search.
- coverItemId may only reference an item of the same type and same category. If it is moved/deleted, clear it or use deterministic fallback; never silently reference foreign type.
- Empty category shows neutral placeholder. Automatic cover takes first available item by stable category sort.
- Category count should be derived from item relation or updated transactionally and validated against actual item count.

## 9. Empty / loading / error / unavailable states

- Empty library offers a type-specific create/import action only when supported.
- Empty category provides category-specific create action and explains that no objects exist.
- No search result echoes the query and offers clear/reset.
- Load failure retains known previous content where safe, labels it stale and offers refresh; do not show fake empty state.
- Disabled command gives concrete reason, e.g. «Сначала выберите палитру» or «Экспорт станет доступен после Stage 7»; future actions normally stay hidden.
- Unavailable capability does not appear as a dead active button.

## 10. Решения и открытые вопросы

| Вопрос | Рекомендация | Статус |
|---|---|---|
| Five main destinations | Палитры / Фоны / Избранное / Недавние / Меню | PROPOSED from owner spec |
| Global search | separate explicit scope toggle; result type mandatory | PROPOSED |
| Medium layout | adaptive rail + optional details pane | PROPOSED |
| Quick categories | pin/hide are preferences, not delete | PROPOSED |
| Category cover | same-type same-category reference only | PROPOSED |
| Exact breakpoints | use 600/840 dp as initial references, retune in Obsidian panes | PROPOSED / device validation required |

### Внешняя техническая опора
- Android adaptive layout: use current app window size classes and pane width, not device labels. https://developer.android.com/develop/ui/views/layout/use-window-size-classes
- Responsive navigation patterns: bottom navigation on compact, rail/drawer on larger windows. https://developer.android.com/develop/ui/views/layout/build-responsive-navigation
- Adaptive guidance recommends pane layouts and avoiding stretched content. https://developer.android.com/develop/adaptive-apps/guides/adaptive-dos-and-donts
