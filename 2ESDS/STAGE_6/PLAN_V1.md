# 2ESDS — Stage 6: архитектура и план реализации UI

**Версия:** 1.0  
**Дата:** 3 декабря 2026  
**Статус:** DESIGN PLAN / OWNER REVIEW  
**Основание:** Stage 5 OWNER ACCEPTED WITH CONDITIONS; владелец прямо запросил исследование и документальную проработку Stage 6 в текущем чате.  
**Граница разрешения:** разрешено исследование, проектирование и документальная фиксация. Изменения исходников плагина, веток разработки, PR, сборок и пользовательских данных этим документом НЕ разрешены. Реализация Stage 6 требует отдельного подтверждения владельца.

## 0. Назначение и вывод аудита

Документ превращает раздел 32 канонической спецификации Stage 5–7 в исполнимый инженерный план. Сохраняются семь утверждённых подэтапов 6.1–6.7; их смысл и номера не меняются.

Первичная проверка выявила, что краткий перечень Stage 6 недостаточно раскрывал:
- точные границы UI, application, core, repository ports, platform и infrastructure;
- связь задач с P0/P1/P2 из §29.1;
- зависимость пользовательских записей от Stage 7 и G-10;
- критерии готовности каждого подэтапа;
- правила stale async results, кэширования, виртуализации, selection query и lifecycle;
- соответствие 121 Action ID, 13 feedback profiles и 35 owner-review criteria;
- статус нерешённых вопросов G-04, G-07 и G-08.

Этот документ закрывает пробелы на уровне проектирования. Он не утверждает, что код или runtime уже существуют.

## 1. Источники истины и сохранённые решения Stage 5

### 1.1. Нормативные источники

- [CURRENT_CONTEXT.md](../CURRENT_CONTEXT.md), версия 1.2, разделы 9.19–9.20.
- [STAGE_5_7_UX_UI_PRODUCT_SPEC.md](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md): §§3, 8–13, 24–25.1, 29.1–29.2, 32, 36.
- [Stage 5 README](../STAGE_5/README.md).
- [5.1 Product Inventory](../STAGE_5/01_PRODUCT_INVENTORY.md).
- [5.2 Information Architecture](../STAGE_5/02_INFORMATION_ARCHITECTURE.md).
- [5.3 User Flows](../STAGE_5/03_USER_FLOWS.md).
- [5.4 Visual System](../STAGE_5/04_VISUAL_SYSTEM.md).
- [5.5 Wireframes](../STAGE_5/05_WIREFRAMES.md).
- [5.6 Components & Commands](../STAGE_5/06_COMPONENTS_COMMANDS.md) и [5.6A Action Records](../STAGE_5/06_ACTION_RECORDS.md).
- [5.7 Interaction & Data Contracts](../STAGE_5/07_INTERACTION_DATA_CONTRACTS.md).
- [5.8 Completeness Audit](../STAGE_5/08_COMPLETENESS_AUDIT.md).

### 1.2. Решения, которые Stage 6 обязан соблюдать

1. **ADR-001:** feature-oriented modular monolith; один пакет и одна сборка; явные границы модулей; без микросервисов, тяжёлого DI, service locator и внутренней plugin platform.
2. **G-01:** Palette и Background — независимые типы и независимые операции применения/снятия; никаких placeholder-объектов.
3. **G-09:** action.trash.open — canonical ID; action.library.open.trash — deprecated alias; alias разрешается до dispatch и не создаёт второй handler.
4. **G-10:** UI/use cases используют typed repository ports; Composition Root явно выбирает adapter и capabilities; in-memory adapter только dev/test; production writes disabled до готовности и приёмки Stage 7; silent fallback запрещён.
5. **G-11:** полный Background plan сохраняется; каждый rendering adapter получает собственные AdapterCapabilities и формирует детерминированный RenderPlan; исключённые слои диагностируются по ID и причине. Исходные surface values 8/6 не объявляются измеренными лимитами производительности.
6. **WP-C / Preview:** Preview — нейтральная sandbox model; не меняет заметку, Markdown, YAML/frontmatter и applied state. Apply/Unapply идут через утверждённый styling path.
7. **WP-D:** runtime/device/accessibility/performance доказательства остаются NOT VERIFIED / NOT MEASURED до фактической проверки.
8. **WP-C / Pagination:** начальный pageSize 50; верхний предел определяется централизованной policy/capability по use case/surface. Значения 100/200 остаются непроверенными кандидатами.
9. **Action Registry:** нормативный реестр — §25.1.3; существует 121 уникальный Action ID и 13 feedback profiles. Stage 6 не создаёт, не переименовывает и не удаляет эти ID.
10. **Accessibility / visual:** сохраняется фиксированный AMOLED Neon Gradient Outline; никаких Light/Dark вариантов; статус нельзя кодировать только цветом; Android target design rule — 48 dp; клавиатурный фокус и screen-reader labels обязательны.
11. **Project hard limits:** не менять 30 Semantic IDs и их 5 групп; не смешивать Palette/Background; не задавать table cell/row/column backgrounds; не создавать 32 декоративных Callout; не использовать :::; не создавать production parser и полноценные CM6 semantic decorations до принятия ADR-002.

## 2. Целевая архитектура Stage 6

### 2.1. Направление зависимостей

~~~text
Obsidian platform (ItemView, commands, menus, lifecycle)
                 |
                 v
             UI features
                 |
                 v
       typed Action Dispatcher
                 |
                 v
       Application Use Cases
                 |
          Core contracts/rules
                 |
          Repository Ports
                 |
       Composition Root selects adapter
             /           \
      dev/test             production
      fixture memory      durable adapter (Stage 7)
~~~

- **UI:** отображение, локальный фокус, панели, навигация, selection state, editor drafts.
- **Application:** use cases, preconditions, orchestration, typed results, operation lifecycle.
- **Core:** предметные типы, инварианты, validators, query/sort policies; без Obsidian API, DOM, CSS и storage.
- **Repository Ports:** типизированные контракты чтения/изменения.
- **Platform:** адаптеры Obsidian Workspace, ItemView, commands, menus и lifecycle.
- **Infrastructure:** физическое хранилище и сериализация относятся к Stage 7; UI не знает их деталей.
- **Composition Root:** единственная явная точка выбора адаптеров и capability profile.

Нельзя копировать предложенную в спецификации структуру папок вслепую. Сначала при разрешённой реализации проверяется реальное дерево кода; новые модули добавляются минимально, без массового переноса существующих файлов.

### 2.2. Правило модульности

Feature-модуль владеет своим UI и прикладными сценариями, но общие компоненты выносятся в shared только при реальном повторном использовании. Не создавать универсальные абстракции «на будущее» без второго подтверждённого случая.

Рекомендуемые feature boundaries:
- palette-library;
- background-library;
- category presentation/management;
- search and query;
- palette-editor;
- background-editor;
- selection;
- preview/details;
- shared UI, actions, design tokens;
- platform/obsidian adapters.

Palette и Background могут использовать общие визуальные компоненты, но не общую нетипизированную модель, validator или repository scope.

### 2.3. Выбор UI-технологии — G-04

Framework ещё не выбран. Поэтому:
1. сначала выполнить минимальный vanilla TypeScript + Obsidian API spike;
2. проверить жизненный цикл, доступность, повторное использование компонентов, responsive layout, тестируемость и сложность editor UI;
3. сравнивать React/другую библиотеку только если spike выявит измеримую проблему, которую нативная реализация не решает приемлемо;
4. учитывать bundle size, Android memory, build/test complexity и обслуживание;
5. зафиксировать выбор коротким ADR/decision record до построения всего UI.

Не внедрять React, state framework, routing library или тяжёлый DI только из-за популярности. Не менять build system/tsconfig до аудита существующей конфигурации и отдельного обоснования.

## 3. План выполнения подэтапов

## 6.1. UI Foundation

**Цель:** создать устойчивую UI-основу для всех экранов, не меняя глобальную среду Obsidian.

### 6.1.1. Технологический spike
- Инвентаризировать уже используемые UI helpers, CSS, build tooling и тестовый стек.
- Сделать минимальный прототип одного экрана, карточки, формы, диалога и обновления состояния.
- Проверить Android/desktop layout, focus, teardown, bundle impact.
- Сравнить альтернативный framework только при конкретном доказанном ограничении.
- Записать решение и причины отказа от альтернатив.

### 6.1.2. Design tokens
- Перенести в UI единый источник tokens из Stage 5 §3 / 5.4.
- Токены: surfaces, text, outline, accent, semantic status, spacing, radii, typography, icon sizes, motion, focus.
- Не дублировать значения в компонентах.
- Зафиксировать status colors отдельно от фирменного градиента.
- Проверять контраст текста и non-text boundaries.

### 6.1.3. Component primitives
- Button / IconButton / OverflowMenuItem.
- Card / CategoryCard / ObjectCard.
- SearchField / Input / Select / FilterChip.
- Tabs / NavigationItem.
- Checkbox / SelectionControl.
- DialogShell / ConfirmDialog / BottomSheet.
- InlineMessage / StatusBanner / Toast.
- ProgressPanel / OperationReport.
- Loading / Empty / Error states.

Не создавать компонент, если он только переименовывает один DOM element и не имеет повторного контракта, состояния или поведения.

### 6.1.4. Component contracts
Для каждого общего компонента определить:
- typed props и обязательные значения;
- disabled/loading/selected/error состояния;
- доступное имя и описание;
- keyboard и touch behavior;
- события и обратную связь;
- владельца lifecycle и cleanup;
- визуальные токены;
- unit tests.

### 6.1.5. Responsive layout
- Compact, Medium, Expanded определяются доступной шириной, а не моделью устройства.
- Проверить узкий Obsidian leaf, split panes, изменение ширины, landscape и открытие клавиатуры.
- Не делать горизонтальную прокрутку единственным способом доступа к основным командам.
- Диалоги и панели должны оставаться пригодными в узком leaf.

### 6.1.6. Scoped styling
- Все plugin-owned UI стили ограничены корневым namespace 2ESDS.
- Не менять глобальные Obsidian selectors и стили заметок.
- Исключить утечки CSS между Palette, Background и остальными views.
- Учитывать отсутствие зависимости UI от Obsidian Light/Dark palette.

### 6.1.7. Accessibility primitives
- Видимый focus indicator.
- Правильная tab order.
- Accessible name/description.
- Не полагаться только на цвет.
- Диалоги: фокус при открытии, удержание фокуса для modal, возврат фокуса при закрытии.
- Поддержка клавиатуры и screen reader для всех общих контролов.

**Результаты 6.1:** decision record G-04; UI tokens; компонентные контракты; scoped CSS strategy; базовая responsive shell; тесты primitives.

**Gate 6.1:** ни один экран не создаёт собственные дублирующие токены/базовые компоненты; framework choice подтверждён spike evidence; стили не выходят за пределы UI 2ESDS.

## 6.2. Navigation

**Цель:** единый предсказуемый маршрут между разделами, независимо от Android/Desktop и способа открытия.

### 6.2.1. Plugin View lifecycle
- Зарегистрировать основной custom view через Obsidian API.
- Повторное открытие должно находить существующий leaf, а не плодить дубликаты.
- Не хранить собственный бессрочный список view instances; получать текущие leaves через Workspace API.
- Сохранять/восстанавливать только то view state, которое разрешено контрактом.

### 6.2.2. Entry points
- Obsidian Command Palette — обязательная точка входа.
- Ribbon — дополнительная точка, если доступна.
- Контекстные команды/hotkeys — только по существующему Action Registry.
- Все entry points одного смысла вызывают один Action ID и один handler.

### 6.2.3. Navigation model
- Library Home.
- Palette library.
- Background library.
- Category.
- Favorites.
- Recents.
- Search results.
- Details/Preview.
- Palette Editor.
- Background Editor.
- Selection mode.
- Settings/help only where specified and available.

Stage 7 destinations (import/export/backup/restore/trash/history where marked Stage 7) не должны выглядеть доступными до реализации соответствующего capability.

### 6.2.4. Navigation state
- Текущий destination.
- Тип библиотеки.
- Category scope.
- Query/sort/filter context.
- Scroll anchor.
- Return destination.
- Editor draft ownership.
- Focus return target.

Не смешивать ephemeral view state с persisted preferences. Сохранение пользовательских предпочтений между перезапусками — Stage 7.

### 6.2.5. Mobile/Desktop behavior
- Mobile: нижняя навигация и компактные панели по утверждённым wireframes.
- Desktop: navigation rail/sidebar; учитывать узкий leaf.
- Один и тот же use case доступен из нескольких визуальных точек входа.
- Back/close не должен молча терять editor draft.

### 6.2.6. Lifecycle and teardown
- События Obsidian регистрировать через lifecycle helpers.
- DOM listeners, observers, subscriptions, timers и async tasks имеют явного владельца.
- При закрытии view/modal отменять принадлежащие им задачи и очищать ресурсы.
- Повторное открытие не создаёт повторные listeners.
- Проверить unload/reload плагина и повторное создание view.

**Результаты 6.2:** typed navigation state; единая карта маршрутов; зарегистрированный view contract; command entry points; lifecycle ownership map.

**Gate 6.2:** нет дублирующих view/leaves и listeners; Back/Close сохраняет безопасное поведение; все точки входа используют стабильные Action IDs.

## 6.3. Catalogs

**Цель:** масштабируемые визуальные каталоги с независимыми Palette и Background.

### 6.3.1. Раздельные каталоги
- Два самостоятельных view и typed scopes.
- Никаких общих нетипизированных списков, в которых объектный тип угадывается по полям.
- Общие карточные компоненты допускаются только с discriminated typed view model.
- Category IDs и object IDs типизированы по виду библиотеки.

### 6.3.2. Information views
- All items / date-grouped view.
- Categories.
- Category contents.
- Favorites.
- Recents.
- Search results.
- Trash/history — только в соответствии с Stage 7 availability.
- Details/Preview.

Не добавлять новые экраны сверх утверждённой карты 21 экран без трассировки к user flow и Action Registry.

### 6.3.3. Cards and thumbnails
- Карточка показывает корректный preview соответствующего типа.
- Название, метаданные и даты не подменяют payload.
- Статусы применённого оформления независимы для Palette и Background.
- Ошибка миниатюры не ломает каталог и не блокирует действия с объектом.
- Thumbnail generation/caching не должно синхронно блокировать прокрутку.

### 6.3.4. Grid/List
- Grid и List — P0.
- Large/Medium/Compact density — P1 (D3), не задерживает P0.
- Плотность Palette и Background независима.
- Sticky headers/panels — P0 (D6), не должны перекрывать контент или keyboard focus.
- Category pinned/hidden/order — P1 (D4/D5); скрытие относится только к quick bar, не удаляет категорию из полной библиотеки.

### 6.3.5. Search and query
- Область поиска: текущая категория или вся текущая библиотека; тип библиотеки не смешивается.
- Exact match выше partial match.
- Остальные ranking/tie-break правила строго берутся из §8 спецификации, не придумываются заново.
- Query input state отделён от результата.
- Устаревший ответ не может перезаписать результат более нового запроса: использовать query revision/cancellation.
- Debounce задаётся централизованной policy; не ставить произвольные задержки в каждом поле.
- Пустой результат — Empty State, не Error.

### 6.3.6. Sorting and filters
- Использовать только поля, подтверждённые Stage 5 contracts.
- Сортировка объектов не меняет порядок категорий.
- Сортировка категорий независима (P1 D5).
- Стабильный tie-break обязателен, чтобы порядок не прыгал при одинаковых значениях.
- Filter chips и clear/reset отражают реальный query state.
- Сохранённые фильтры — P1/P2 по §29.1, не P0.

### 6.3.7. Loading strategy and performance
- Начальная page size — 50; UI не вводит собственный hard cap.
- Query/use case возвращает page/cursor и hasMore согласно 5.7 contracts.
- Lazy rendering обязателен; virtualization применяется к длинным спискам после измерения порога и проверки доступности.
- Не рендерить всю библиотеку в DOM.
- Кэш имеет ключ из typed scope + query/filter/sort + data revision; инвалидация привязана к подтверждённому изменению данных.
- Ограничить одновременно выполняющиеся thumbnail/query jobs.
- Отменять устаревшие запросы и освобождать ресурсы.
- Не делать бесконечный scroll единственным способом добраться до результатов; сохранить доступность и предсказуемую позицию.

### 6.3.8. Empty/error/partial states
- Initial/loading.
- Loaded.
- Empty library/category.
- Empty search.
- Filtered result.
- Error loading.
- Partial/unavailable preview.
- Disabled capability.
- Refreshing/loading next page.

**Результаты 6.3:** два каталога; category/list/grid; search/sort/filter; query state; paging/lazy render; sticky behavior; error/empty states.

**Gate 6.3:** типы не смешиваются; exact/partial ranking и tie-break соответствуют §8; Grid/List работают; pageSize 50 и centralized policy соблюдены; DOM не растёт пропорционально полной библиотеке; P1/P2 функции остаются в backlog.

## 6.4. Actions and Commands

**Цель:** каждое действие имеет один семантический ID, один handler, typed input и единый контракт результата.

### 6.4.1. Action Registry integration
- Подключить нормативный реестр §25.1.3.
- Проверить все 121 ID и 13 feedback profiles по Stage 5 records.
- Не генерировать ID из названия кнопки, icon, placement или платформы.
- Сохранить alias metadata и canonical resolution до dispatch.
- Alias mapping защищён от циклов и конфликтов.
- Один ID — один handler/operation, даже если у него несколько entry points.

### 6.4.2. Complete command metadata
Для каждого уже существующего ID сверить/заполнить при разрешённом implementation:
- label/description;
- icon key из реально установленного набора;
- scope и target type;
- context/placement;
- priority/destructive;
- platform/stage availability;
- disabled reason;
- feedback profile;
- message keys;
- confirmation/undo/retry/cancel/result/diagnostics policy.

G-07 остаётся review item: иконки и визуальные записи не объявляются окончательно утверждёнными без проверки полного action record и доступного icon package. Это не требует придумывать новые ID.

### 6.4.3. Dispatcher and use cases
- UI control передаёт typed input в dispatcher.
- Dispatcher разрешает alias, проверяет регистрацию и передаёт управление use case.
- Бизнес-логика не помещается в click handler.
- Обработчик не знает, откуда вызвана команда.
- Ошибки и результаты — typed union; не полагаться на строковые exception messages.

### 6.4.4. Capability gating
- Availability определяется capability + scope + operation state.
- Stage 7 commands скрыты или disabled с конкретной причиной.
- Production persistent writes отсутствуют до Stage 7 acceptance.
- Никакого fallback на in-memory adapter в production.
- Disabled control не выглядит активной кнопкой и объясняет причину.

### 6.4.5. Feedback and operation lifecycle
- Использовать 13 утверждённых feedback profiles.
- Состояния: succeeded, partial, failed, cancelled, outcome-unknown.
- Success показывать только после подтверждения use case/adapter.
- Повторный tap не запускает duplicate operation.
- Retry/Undo при outcome-unknown запрещены до reconciliation по operation ID.
- Bulk operations дают один summary + per-item results, не серию toast.
- Cancel работает до безопасной границы; текущий атомарный шаг завершается или безопасно откатывается.

### 6.4.6. Search, sort, filter, favorites, recents
- Search/sort/filter — P0 Stage 6.
- Favorites/Recents UI и application interface — Stage 6; durable persistence — Stage 7.
- Не подделывать даты последнего использования.
- Не считать локальное временное состояние сохранённым после закрытия.

### 6.4.7. Preview / Apply / Unapply
- Preview работает с нейтральной sandbox model и не мутирует реальные заметки/состояние.
- Apply Palette не меняет Background; Apply Background не меняет Palette.
- Apply/Unapply идут через утверждённый Stage 4 styling path.
- Соблюдать G-11 capabilities и diagnostics.
- Не реализовывать parser/CM6 semantic decorations без принятого ADR-002.

**Результаты 6.4:** интеграция action registry; typed dispatcher; capability checks; feedback mapping; preview/apply flows; тесты single-dispatch, alias и operation state.

**Gate 6.4:** 121 IDs сохранены; нет дублирующих handlers; Stage 7 actions заблокированы; нет фиктивного success; G-01/G-09/G-10/G-11 соблюдены.

## 6.5. Editors

**Цель:** два независимых редактора на общей инфраструктуре форм, draft state и validation.

### 6.5.1. Shared editor shell
- Общая оболочка и общие поля/контролы.
- Раздельные typed editor models.
- Draft не является сохранённым объектом.
- Состояния pristine/dirty/valid/invalid/saving/conflict/unknown.
- Несохранённый ввод не теряется при validation failure.

### 6.5.2. Palette Editor
- Использовать существующую Palette schema и validator.
- Показывать только утверждённые 30 Semantic IDs и пять групп.
- Не изменять IDs, определения и группировку.
- Ошибки связаны с конкретным полем/ролью.
- Не допускать полей Background в Palette editor.

### 6.5.3. Background Editor
- Отдельная schema/model/validator.
- Отображение и редактирование Background layers.
- Проверка параметров и surface capability.
- Сохранение полного source plan; адаптерные ограничения отображаются диагностически, а не разрушают исходные данные.
- Не допускать полей Palette в Background editor.

### 6.5.4. Draft and validation pipeline
- Parse input → structural validation → domain validation → capability validation.
- Ошибки стабильны и привязаны к полям/слоям.
- При повторной проверке ошибки обновляются без потери ввода.
- Draft version/revision предотвращает сохранение поверх более нового состояния.
- Local editor undo/redo не подменяет library-level persistent history.

### 6.5.5. Preview isolation
- Preview не меняет source object, applied state, Markdown или frontmatter.
- Отмена preview возвращает прежнее отображение.
- Preview failure не уничтожает draft.
- Apply — отдельная команда с подтверждённым результатом.

### 6.5.6. Save boundary (G-10)
- Stage 6 тестирует create/update/save-as-copy flow через fixture-backed in-memory adapter только в dev/test.
- Production durable save/edit/create capabilities остаются disabled до реализации и приёмки Stage 7.
- UI не называет volatile in-memory state сохранённым в библиотеке.
- Storage errors не переводятся в silent success/fallback.
- Никаких обращений UI к loadData/saveData, Vault, заметкам, data.json или Obsidian settings.

### 6.5.7. Unsaved changes and recovery
- Save / Discard / Stay.
- Безопасный default — Stay.
- Смена экрана/закрытие editor проверяет dirty state.
- Отмена сохранения не теряет draft.
- Outcome unknown требует сверки, не слепого повторения.

**Результаты 6.5:** отдельные Palette/Background editors; validators; draft/dirty state; preview sandbox; dev/test save flow; production capability gate.

**Gate 6.5:** validators правильного типа; draft не теряется; preview не мутирует реальные данные; production write недоступен; ограничения ADR-002 соблюдены.

## 6.6. Selection and Bulk Actions

**Цель:** безопасное выделение и пакетные сценарии, которые корректно работают с paging/virtualization.

### 6.6.1. Selection model
- Selection содержит typed ObjectRefs, а не DOM nodes.
- Scope содержит тип библиотеки и category/query snapshot.
- Смена типа/категории/query явно сбрасывает или сохраняет selection согласно контракту; не делать это неявно.
- Счётчик отражает выбранные объекты, а не только видимые карточки.

### 6.6.2. Select all / invert
- По F4 select-all/invert действует на весь текущий результат запроса с активными фильтрами, не только на загруженные карточки.
- Если query scope нельзя надёжно зафиксировать, действие disabled с объяснением.
- Виртуализация не меняет семантику выбора.
- Selection query snapshot защищает от случайного применения к новому результату поиска.

### 6.6.3. Bulk toolbar
- Toolbar появляется только в selection mode.
- Действия берутся из registry и capability state.
- Команды размещаются по приоритету; overflow не скрывает обязательный безопасный путь.
- Layout не скачет и не перекрывает sticky панели.

### 6.6.4. Type safety
- Palette можно перемещать только в Palette category.
- Background — только в Background category.
- Mixed selection допускается только там, где конкретный use case явно принимает typed union.
- Запрещена неявная конвертация типов.

### 6.6.5. Bulk result policy
- Один общий summary и per-item result.
- Успешные независимые элементы не скрываются из-за одной ошибки.
- Cancel прекращает запуск новых элементов; текущий атомарный объект безопасно завершается/откатывается.
- Outcome unknown блокирует опасные Retry/Undo до reconciliation.
- Undo доступен пообъектно только при достоверном checkpoint и отсутствии последующих конфликтов (F2).

### 6.6.6. Production gates
- Selection UI и test flows можно проверить на fixtures.
- Favorite/move/delete persistent operations в production остаются gated Stage 7.
- Удаление в Trash, permanent delete и category lifecycle не реализуются как реальные записи на Stage 6.

**Результаты 6.6:** typed selection model; query snapshot; bulk toolbar; per-item operation report; безопасные test flows.

**Gate 6.6:** выбор корректен при paging/virtualization; типы не смешиваются; partial/cancelled/outcome-unknown обработаны; production persistent mutations disabled.

## 6.7. Integration and UI QA

**Цель:** подтвердить согласованность модулей и контрактов, не выдавая макет или unit test за runtime acceptance.

### 6.7.1. Contract suite
- Один общий suite для repository ports.
- Fixture in-memory adapter проходит тот же suite.
- Проверить typed errors, revision/conflict, capabilities и operation outcomes.
- Не подменять отсутствие production adapter успешным memory fallback.

### 6.7.2. Unit tests
- Design tokens and primitives.
- Responsive layout rules.
- Navigation reducer/state transitions.
- Query ranking/sort/filter.
- Action registry/alias resolution.
- Editor validators/draft.
- Selection/query snapshot.
- Feedback mapping.

### 6.7.3. Integration tests
- Open view → navigate → catalog → details/preview.
- Search/filter/sort and return to previous state.
- Apply Palette without changing Background and vice versa.
- Editor validation and preview isolation.
- Unsaved changes.
- Selection over paged results.
- Bulk partial/cancelled/outcome-unknown states.
- Disabled Stage 7 actions.

### 6.7.4. Lifecycle tests
- Open/close/reopen view.
- Recreate modal/sheet.
- Unload/reload plugin.
- Event/listener/observer cleanup.
- Cancel async tasks on teardown.
- No duplicated DOM roots or handlers.

### 6.7.5. Accessibility checks
- Keyboard-only navigation.
- Focus visibility and return.
- Dialog focus management.
- Accessible names/descriptions.
- Screen-reader labels/status announcements.
- Non-color state cues.
- Android touch target design and device validation.
- Check sticky bars do not obscure focused elements.

### 6.7.6. Performance checks
- Use representative fixture datasets with documented sizes.
- Measure startup, initial render, query latency, scroll frame behavior, memory and teardown.
- Compare lazy render and virtualization; do not assume virtualization is always better for small lists.
- Record device, Obsidian version, build, dataset and measurement method.
- No invented performance budget: establish baseline first, then owner-approved target.
- Keep performance NOT MEASURED until measurements exist.

### 6.7.7. Acceptance evidence
- Requirement-to-test traceability.
- Test command/output and commit reference.
- Known limitations and NOT VERIFIED list.
- Android/Desktop evidence only when tested on real supported environments.
- Stage 8 final device/performance QA remains a separate gate.

**Результаты 6.7:** contract/unit/integration/lifecycle/accessibility/performance test plan; traceability report; evidence ledger.

**Gate 6.7:** no critical contract regressions; no false PASS; all Stage 6 P0 criteria in §36 evidenced or explicitly BLOCKED/NOT VERIFIED with owner-visible reason.

## 4. Приоритеты и объём Stage 6

Единственный источник приоритетов — §29.1 канонической спецификации. Этот план не создаёт параллельную матрицу и не меняет P0/P1/P2.

### P0 Stage 6
- Separate Palette/Background catalog and category scope.
- Search, exact-over-partial ranking, sort and core filters.
- Grid and List.
- Details, Preview, Previous/Next and Apply.
- Independent Palette/Background editor flows and validators.
- Favorites/Recents UI through agreed interfaces.
- Action Registry and Obsidian Command Palette access.
- Basic selection/bulk flows as defined by §29.1 and Stage 6 acceptance.
- Sticky panels/group headers (D6).
- UI states, feedback and lifecycle cleanup.

### P1/P2 backlog — preserve, do not silently drop
- P1 D3: Large/Medium/Compact density and independent preferences.
- P1 D4/D5: pinned/hidden categories and category sorting.
- P1 D8: preview information panel.
- P1 B15: category merge/reorder, tags, activity log, saved filters, version snapshots, keyboard shortcuts.
- P1 D7: Desktop drag & drop; P2 Android long-press drag.
- P2 D9: user category cover; automatic cover remains fallback.
- P2 advanced diagnostics/raw JSON/internal IDs/history export/saved searches.

P1/P2 can be prepared in interfaces and view models only where this does not add speculative complexity or delay P0. Their implementation remains sequenced according to §29.1 and Stage 7 dependencies.

## 5. Dependency-aware execution sequence

### Wave 0 — Contract freeze and readiness
- Confirm Stage 5 canonical files and owner decisions.
- Read actual plugin tree before any code changes.
- Map existing components/helpers to Stage 6 responsibilities.
- Confirm G-04 spike scope and G-07 visual-record review.
- No code until separate implementation authorization.

### Wave 1 — 6.1 + 6.2 foundation
6.1 tokens/primitives and 6.2 navigation contracts can be designed in parallel. Implementation sequencing depends on the selected UI foundation. Finish framework spike before expanding component set.

### Wave 2 — 6.3 catalogs
Depends on stable UI primitives, navigation and 5.7 query contracts. Search/query logic can be developed independently of card styling once typed query contracts are frozen.

### Wave 3 — 6.4 actions
Action registry audit can proceed alongside 6.3; UI dispatch integration depends on use-case and capability contracts. Preview/Apply must reuse Stage 4 accepted styling contracts.

### Wave 4 — 6.5 editors
Depends on 6.1 primitives, 5.7 editor contracts and existing validators. Palette and Background editor implementations remain separate.

### Wave 5 — 6.6 selection/bulk
Depends on 6.3 query/paging semantics and 6.4 action/capability registry. Must use query snapshots for select-all.

### Wave 6 — 6.7 integration/QA
Continuous tests are added in every wave; final cross-feature contract and lifecycle verification occurs after integration.

### Parallelism rules
- Independent design/review tasks may run in parallel if they do not edit the same artifact.
- UI and storage are not parallel code paths that can invent separate contracts: both use 5.7 typed ports.
- Stage 7 durable adapter is a separate workstream and must not be simulated by production in-memory writes.
- No duplicate parallel implementations of the same feature.
- No automatic merge/rebase/PR changes.

## 6. Cross-cutting risks and mitigations

| Risk | Why it matters | Mitigation / gate |
|---|---|---|
| UI framework chosen by fashion | Adds bundle/runtime complexity on Android | G-04 evidence-based spike; default to minimum native approach |
| UI accesses storage directly | Couples views to Stage 7 and risks user data | Enforce ports; architecture/import-boundary tests |
| Production memory fallback | Shows unsaved volatile state as persisted | Composition-root capability gate; no silent fallback |
| Palette/Background union loses type | Wrong validator/category/apply behavior | Discriminated unions and typed repository scopes |
| Stale async search overwrites newer results | Incorrect catalog and selection | Query revision + cancellation + stale-result guard |
| Cache shows stale data | User sees incorrect favorites/category/preview | Typed cache keys and explicit invalidation/revision |
| Virtualization breaks select-all/focus | Hidden results omitted or keyboard focus lost | Query snapshot selection and accessibility tests |
| Sticky bars cover content/focus | Unusable mobile and keyboard UI | Sticky offset/focus visibility tests |
| Duplicate handlers/listeners | Double actions and leaks | Registry single-dispatch tests and lifecycle ownership |
| Preview mutates real state | User data or applied style changes unexpectedly | Sandbox model and non-mutation tests |
| Editor loses draft | User input loss | Draft ownership, dirty-state guard, safe Stay default |
| Action IDs drift | Breaks stable interface and references | Canonical registry as source of truth; snapshot tests |
| Stage 7 feature looks enabled in Stage 6 | False promise / data loss | Explicit capabilities and disabled reasons |
| Accessibility treated as polish | Late structural rework | Accessibility built into primitives and acceptance |
| Performance budgets guessed | False PASS and wrong limits | Baseline measurement on target devices before thresholds |

## 7. Stage 6 acceptance and traceability

Stage 6 completion must satisfy the canonical [§36 Stage 6 acceptance checklist](../STAGE_5_7_UX_UI_PRODUCT_SPEC.md). This plan adds traceability, not replacement criteria:

| Canonical criterion | Primary substage |
|---|---|
| Android/Desktop main navigation | 6.2, 6.7 |
| Palette and Background separate | 6.3, 6.4, 6.5, 6.6 |
| Categories and correct object filtering | 6.3 |
| Correct card previews and dates | 6.3 |
| Search, filters and sorting | 6.3, 6.4 |
| Favorites/Recents type safety | 6.3, 6.4; persistence gate Stage 7 |
| Apply one type without changing the other | 6.4 |
| Two independent editors and correct validators | 6.5 |
| Preview does not mutate real note | 6.4, 6.5 |
| Selection and bulk move/delete behavior | 6.6; persistent mutation gate Stage 7 |
| Every visible button works or is correctly disabled | 6.1, 6.4, 6.7 |
| No fake placeholders | all; final audit 6.7 |
| Large library does not render full DOM | 6.3, 6.7 |
| View/modal/listener cleanup | 6.2, 6.7 |

No criterion is marked PASS until evidence exists. Device runtime, accessibility and performance remain NOT VERIFIED/NOT MEASURED until actually tested.

## 8. Owner decisions / open gates

| Item | Current state | Effect |
|---|---|---|
| Stage 5 | ACCEPT WITH CONDITIONS | Design baseline accepted |
| Stage 6 planning | Explicitly requested by owner in current chat | This document may be prepared and reviewed |
| Stage 6 implementation | NOT AUTHORIZED by this planning request | No plugin code changes |
| G-04 UI technology | OPEN; minimal spike required | Resolve before full UI implementation |
| G-07 action visual records | Review required | Icons/placements not falsely treated as owner-approved |
| G-08 runtime/accessibility/performance | NOT VERIFIED / NOT MEASURED | Evidence required; no PASS claim |
| G-01/G-09/G-10/G-11 | Design decisions accepted | Implementation must conform |
| ADR-002 | PROPOSED | Parser/CM6 semantic UI remains blocked; independent library UI is not blocked |
| Stage 7 storage ADR/spike | Pending Stage 7 | Durable production writes remain disabled |

## 9. Focused modern engineering research

Research was restricted to gaps not already resolved by Stage 5. Existing Samsung Gallery / Google Photos research in Appendix D is reused, not repeated.

1. **Obsidian custom views and Workspace:** custom views are ItemView-based; leaves must be managed through Workspace; Obsidian warns that views can be instantiated more than once and recommends querying current leaves rather than keeping stale references.  
   https://docs.obsidian.md/plugins/guides/custom-views  
   https://github.com/obsidianmd/obsidian-developer-docs/blob/main/en/Plugins/User%20interface/Workspace.md
2. **Obsidian lifecycle:** Component ownership and registered events/DOM listeners support deterministic cleanup; orphaned listeners/components can leak after view close or plugin unload.  
   https://docs.obsidian.md/plugins/guides/lifecycle-management
3. **TypeScript modularity:** project references can enforce logical separation and reduce build/typecheck work, but are optional and should be introduced only if actual repository scale and build tooling justify them.  
   https://www.typescriptlang.org/docs/handbook/project-references.html
4. **WCAG 2.2:** focus must not be obscured (AA); target size minimum and enhanced criteria must be interpreted accurately; project design target 48 dp remains a stronger mobile design rule, not a claim that WCAG itself mandates 48 dp.  
   https://www.w3.org/TR/WCAG22/
5. **WAI-ARIA APG:** common widgets should follow established keyboard/focus patterns; modal dialogs need an accessible name, controlled focus and sensible return focus.  
   https://www.w3.org/WAI/ARIA/apg/
6. **Large-list rendering:** keep DOM work bounded to visible items and nearby content; treat data model as source of truth and rendering as a projection. Virtualization must still preserve keyboard and selection semantics.  
   https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Fundamentals

### Research conclusions

- The accepted modular monolith + ports/adapters is appropriate; no microservices or heavyweight DI are justified.
- UI framework choice remains an evidence-based spike, not a preference vote.
- Obsidian Workspace and Component lifecycle rules must be treated as implementation constraints.
- Virtualization is a rendering optimization, not a data/selection model. Selection must operate on typed query scope.
- Accessibility, focus, cancellation and cleanup belong in component contracts from the beginning.
- No new storage format, migration logic, ZIP library or production parser is selected by Stage 6.

## 10. What this document does and does not complete

**Completed at design level:**
- decomposition of all seven Stage 6 substages;
- sub-substage tasks, dependencies, deliverables and gates;
- mapping to Stage 5 decisions and §36 acceptance criteria;
- P0/P1/P2 boundaries;
- architecture, capability and storage gates;
- cross-cutting risk register;
- focused modern engineering references.

**Not completed / not claimed:**
- owner acceptance of this Stage 6 plan;
- implementation authorization;
- code changes, build, tests or runtime verification;
- G-04 framework spike;
- G-07 final visual/action-record approval;
- Android/Desktop accessibility and performance evidence;
- Stage 7 storage architecture and implementation.

**Next step:** owner reviews this Stage 6 plan. After acceptance and separate implementation authorization, start with Wave 0 and the bounded G-04 UI spike; do not jump directly into full UI coding.
