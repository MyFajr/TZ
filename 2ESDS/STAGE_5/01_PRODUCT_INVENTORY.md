# 5.1 — Инвентаризация существующего продукта

**Статус:** COMPLETED — статический анализ первичных источников и кода  
**Предел доказательства:** GitHub source inspection. Runtime, Android/Desktop UI и performance QA в этом подпункте не запускались.

## 1. Источники и зафиксированные версии

| Источник | Зафиксированная версия | Что подтверждает |
|---|---|---|
| CURRENT_CONTEXT.md | blob 944accd2b82c43819edce20c62df808bcdc61f03 | Канонический статус этапов и решений владельца |
| STAGE_5_7_UX_UI_PRODUCT_SPEC.md | blob b37e1bf13435ce483c5331de044841f40804dada | Продуктовые требования и этапные критерии |
| Code branch | feature/phase-4-rendering-engine, HEAD ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec | Фактический срез исходников Stage 4 |
| ADR-001 | docs/architecture/decisions/001-modular-monolith-and-toolchain.md | Принятая архитектурная основа |
| ADR-002 | docs/architecture/decisions/002-semantic-markup-format.md | Inline syntax остаётся PROPOSED; parser заблокирован |
| Stage 4 handoff | docs/phase-4/* | Технические контракты и исторические отчёты Stage 4 |

Кодовый репозиторий по умолчанию открывается на foundation/phase-1-project-foundation — более старом основании. Для инвентаризации использована явно указанная в CURRENT_CONTEXT ветка Stage 4, а не default branch. Это исключает ложные выводы из старого снимка.

## 2. Срез действующей ветки кода

Подтверждённая структура:
- src/app/lifecycle/plugin.ts — composition/lifecycle root.
- src/core/semantic-classes/ — фиксированный каталог Semantic IDs, определения и правила.
- src/core/palette/ — Palette v2 types, validator, engine, contrast logic.
- src/core/background/ — Background v1 types, validator, effect composition.
- src/core/effects/ — registry providers и runtime budget.
- src/core/visualization/ — render plan, scoped stylesheet, style session.
- src/features/styling/styling-controller.ts — in-memory orchestration текущего StyleSession.
- src/platform/obsidian/reading-view/ — Reading View post-processor.
- src/platform/obsidian/live-preview/ — Live Preview root/session adapter.
- src/platform/obsidian/styles/style-injector.ts — scoped CSS injection/cleanup.

Проверка recursive tree Stage 4 не обнаружила фактических модулей UI views/modals, библиотек Palette/Background, редакторов, команд, repositories или persistent storage. Это вывод о конкретном commit дерева, а не утверждение о любых локальных или будущих изменениях.

## 3. Реализованные доменные возможности

| Возможность | Статус | Первичный источник |
|---|---|---|
| 30 Semantic IDs | VERIFIED | src/core/semantic-classes/ids.ts |
| 5 фиксированных групп из 30 ролей (6+8+4+5+7) | VERIFIED | src/core/semantic-classes/groups.ts |
| Palette Schema v2 domain type | VERIFIED | src/core/palette/types.ts |
| Background Schema v1 domain type | VERIFIED | src/core/background/types.ts |
| Palette validator/engine | VERIFIED as source modules | src/core/palette/ |
| Background validator/engine | VERIFIED as source modules | src/core/background/ |
| Effect registry and runtime budget | VERIFIED as source modules | src/core/effects/ |
| Deterministic render plan | VERIFIED as source module | src/core/visualization/build-render-plan.ts |
| Scoped stylesheet with --esds-* | VERIFIED as source module | src/core/visualization/stylesheet.ts |
| Independent replacement once pair exists | PARTIAL | replacePalette / replaceBackground in src/core/visualization/apply.ts |
| Independent initial application/unapply | ABSENT in inspected controller contract | StylingController |

Наличие модуля и его unit tests доказывает наличие кода/автоматического покрытия, но не реальный rendering в Obsidian или корректность на устройстве.

## 4. Реализованные Obsidian adapters

**Reading View — PARTIAL.** Регистрируется Markdown post-processor, применяется scoped stylesheet к уже существующим элементам с утверждёнными классами. Адаптер не парсит новую разметку и не изменяет Markdown.

**Live Preview — PARTIAL.** Обнаруживается editor root и применяются стили сессии. createLivePreviewExtensions() возвращает пустой массив. Semantic CM6 decorations не реализованы до принятия ADR-002.

**Lifecycle/cleanup — VERIFIED at source level, runtime NOT VERIFIED.** Plugin registers workspace events through Obsidian lifecycle helper and clears owned roots on unload. Поведение после реальной перезагрузки Vault ещё требует device QA.

## 5. Что существует только как proposal/contract

- ADR-002 и bracketed-span inline candidate — PROPOSED. Production parser запрещён.
- Полноценная библиотека и UI — специфицированы, но в изученном Stage 4 code tree отсутствуют.
- Action registry из 121 ID находится в продуктовой спецификации; это не доказывает наличие executable registry в коде.
- Library metadata, Category, Favorite, Recent, Trash, Activity Log, Import Provenance, Operation Journal и Backup manifest описаны концептуально; их постоянное хранение не реализовано в Stage 4 branch.
- ZIP implementation/library selection остаётся будущим решением Stage 7; JSZip не выбран нормативно.
- Desktop Runtime QA, Android Runtime QA и performance QA — NOT VERIFIED по CURRENT_CONTEXT.

## 6. Отсутствующие пользовательские функции

ABSENT в просмотренном дереве Stage 4:
- основной plugin ItemView / экран библиотеки;
- навигация разделов;
- категории, карточки, quick category bar;
- поиск, сортировка, фильтры, grid/list/density controls;
- избранное и недавние;
- просмотр деталей и preview navigation;
- Palette editor и Background editor;
- selection mode / bulk actions;
- category CRUD;
- import/export UI;
- persistent repository/storage;
- trash, history, operation journal;
- backup/restore and migrations UI.

Эти функции являются целевыми Stage 5–7, а не текущими runtime-возможностями. Stage 5 описывает их поведение и дизайн, не создавая рабочие кнопки и обработчики.

## 7. Статусы доказательств

| Статус | Применение в Stage 5 |
|---|---|
| VERIFIED | Первичный код/ADR/актуальный контекст прочитан; утверждение можно точно локализовать |
| PARTIAL | Есть часть механизма, но не полный пользовательский сценарий или не все режимы |
| ABSENT | В зафиксированном дереве/контракте соответствующая реализация не найдена |
| BLOCKED | Нельзя корректно проектировать/интегрировать до решения/ADR/зависимости |
| NOT VERIFIED | Требуется Obsidian runtime, реальное устройство, измерение или интеграционный тест |
| REPORTED | Известно только из старого отчёта, повторно не доказано |

## 8. Карта контрактов и зависимостей

| Область | Текущая опора | UX-следствие | Этап |
|---|---|---|---|
| Semantic IDs/groups | ids.ts, groups.ts | Редактор показывает фиксированный каталог и редактирует только значения | Stage 5 design / Stage 6 |
| Palette | Schema v2 + validator | Отдельный тип, редактор и validator | Stage 5/6 |
| Background | Schema v1 + validator | Отдельный тип, редактор и validator | Stage 5/6 |
| Render session | createStyleSession требует оба payload | Независимое начальное применение сейчас не поддержано | Blocker to Stage 6 |
| Reading View | Post-processor | Стилизация уже размеченных элементов | Stage 4 partial |
| Live Preview | Leaf adapter + empty CM6 extension | Не обещать semantic inline view до ADR-002 | Blocked by ADR-002 |
| UI / commands | Не найдены | Не проектировать как готовые функции | Stage 6 |
| Repository/storage | Не найдены | Stage 5 описывает интерфейс, не способ прямой записи из UI | Stage 7 |
| Import/export/backup | Спецификация без runtime реализации | Экраны только future-flow, unavailable until Stage 7 | Stage 7 |

## 9. Найденные несоответствия и смежные проблемы

### 9.1. Независимое применение Palette и Background — архитектурная блокировка

Продуктовый контракт требует, чтобы пользователь мог применить Palette без изменения Background и наоборот. Но в текущем core:
- SessionInput требует и palette: unknown, и background: unknown;
- StyleSession содержит обязательные paletteId и backgroundId;
- createStyleSession() валидирует оба payload;
- StylingController.setPalette() отклоняет вызов, если Background не активирован;
- setBackground() отклоняет вызов, если Palette не активирована.

**Предлагаемое решение:** отдельная composition state-модель с Palette | null и Background | null, при этом render plan способен выпускать только присутствующий слой; явные apply/unapply use cases для каждого типа. Не создавать «пустую палитру-заполнитель» или фиктивный Background. Это требует отдельного core/contract decision до реализации Stage 6. В Stage 5 фиксируем UX как требование и блокер, код не меняем.

### 9.2. Различные capability limits

Plugin composition создаёт session с maxBackgroundLayers: 8, тогда как livePreviewCapabilities() сообщает 6. Оба adapters получают общую session. Это подтверждённое расхождение конфигураций на уровне исходников, но не доказанный runtime-дефект. До реализации Stage 6 требуется решить: capabilities должны задаваться отдельно на адаптер/рендер-проекцию или гарантированно использовать общий предел. Затем проверить на Desktop/Android.

### 9.3. Несогласованность статусов в документации

docs/phase-4/acceptance-report.md в кодовой ветке содержит исторический общий статус PARTIAL и старые commit/CI references. Более свежий CURRENT_CONTEXT фиксирует явное решение владельца: Stage 4 OWNER ACCEPTED, технические runtime checks NOT VERIFIED. Для текущего owner decision приоритет у CURRENT_CONTEXT; исторический acceptance report не переписываем без отдельного основания.

### 9.4. Смешение UI metadata и payload

Palette/Background schema описывает объект визуального содержания, но не всю библиотечную жизнь. Категории, избранное, даты, корзина, журнал, происхождение импорта, preferences и operation records должны оставаться отдельными типизированными записями. Нельзя дописывать эти поля в Palette/Background payload «для удобства UI».

### 9.5. Несуществующие поля сортировки и фильтров

Функции «недавно применено», источник импорта, история и даты открытия требуют достоверного журнала/метаданных. Пока Stage 7 не создаст эти записи, UI не должен показывать фиктивные даты/фильтры. Неподтверждённый критерий скрывается или помечается «нет данных», не симулируется.

### 9.6. Массовое действие и виртуализация

Select-all только по загруженным DOM-карточкам даёт ошибочный результат при ленивом рендеринге. Контракт выбора должен хранить scope/query/filter revision и означать все результаты запроса, а не видимые карточки. Если snapshot query устарел — потребовать повторного подтверждения.

### 9.7. Ошибка/отмена после начала записи

Обычное «повторить» после таймаута может создать дубль или затереть данные. UI должен различать Failed, Cancelled, Partial result и Outcome unknown. При неизвестном исходе опасный Retry/Undo блокируется до сверки состояния по operation ID и журналу.

### 9.8. Узкие панели и Android

Responsive режим должен определяться доступной шириной окна, а не названием устройства. Obsidian pane/side window на Desktop может быть уже телефона; tablet foldable может изменяться во время сессии. Нельзя кодировать layout как жёсткое «mobile vs desktop».

### 9.9. Состояние после возврата

Поиск, фильтры, сортировка, плотность и scroll position относятся к текущей навигационной сессии и/или preferences. Возврат из Details/Preview не должен сбрасывать каталог. Persisted preferences и ephemeral navigation state нужно развести.

## 10. Выводы, влияющие на UX

1. Stage 5 проектирует библиотеку как новый UI feature layer поверх существующего domain/core, а не как существующий экран.
2. Пользовательские действия всегда проходят через application use case/command handler; UI не вызывает storage напрямую.
3. Preview — sandbox/neutral sample, не реальная заметка.
4. Palette и Background разделены во всех экранах, командах и типизированных контрактах.
5. Никакой кнопки Stage 7 не показывают как доступную до реальной реализации.
6. Применение одного типа — блокирующая контрактная зависимость, требующая решения до Stage 6.
7. ADR-002 остаётся отдельной границей; Stage 5 не предполагает parser или semantic editing in source mode.
8. Любой runtime факт, не доказанный в этой проверке, остаётся NOT VERIFIED.
