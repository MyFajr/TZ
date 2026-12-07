# 01 — Архитектура и границы модулей

## 1. Архитектурная цель

Следовать принятому ADR-001: feature-oriented modular monolith, один plugin package и одна сборка, явные зависимости и единый Composition Root. Архитектура должна позволять заменить адаптеры и развивать UI без переписывания доменной логики, но не создавать абстракции для гипотетических будущих сценариев.

Не вводить микросервисы, тяжёлый DI-контейнер, service locator, plugin-within-plugin platform или второй runtime.

## 2. Слои и направление зависимостей

~~~text
Obsidian platform adapters
          |
          v
Feature UI (Palette / Background / shared presentation)
          |
          v
Typed Action Dispatcher
          |
          v
Application use cases
          |
          v
Core domain types / validators / policies
          |
          v
Typed repository ports
          ^
          |
Composition Root selects adapter + capability profile
          |
     dev/test memory adapter
     Stage 7 durable adapter (later)
~~~

Зависимости направлены внутрь. Core не импортирует Obsidian API, DOM, CSS, UI framework или storage implementation. UI не импортирует concrete storage adapter и не вызывает напрямую plugin persistence APIs.

## 3. Владение модулями

| Модуль | Владеет | Не владеет |
|---|---|---|
| palette-library | Palette browse, query presentation, Palette card/detail | Background data, storage |
| background-library | Background browse, render-plan presentation | Palette data, storage |
| palette-editor | Palette draft, Palette Validator interaction | Background schema |
| background-editor | Background draft/layers, Background Validator interaction | Palette schema |
| navigation | destination, route context, focus return | persisted preferences |
| selection | typed refs, query snapshot, selection UI | DOM-node selection as source of truth |
| actions | Action Registry integration, dispatch/feedback | UI business logic |
| preview | neutral sample and rendering surface adapter | mutation of user notes/applied state |
| shared-ui | reusable presentation primitives | domain rules and storage |
| platform/obsidian | ItemView, Workspace, commands, menus, lifecycle | domain persistence policy |
| application/core | use cases, rules, contracts | DOM/Obsidian presentation |

Общий компонент допустим, когда он реально повторяется и сохраняет type safety. Generic ObjectCard<T> допустим как presentation abstraction только если discriminated type не стирается и Palette/Background-specific preview/actions остаются типизированными.

## 4. Архитектурные запреты и автоматические проверки

Добавить architecture/import-boundary checks, которые обнаруживают:
- import из UI в concrete storage implementation;
- импорт Obsidian/DOM в core;
- обход dispatcher/use case из интерактивного UI;
- пересечение Palette и Background repositories/validators;
- циклические зависимости между feature modules;
- production import/use of fixture memory adapter;
- прямой доступ UI к loadData/saveData, Vault, data.json или Obsidian settings.

Проверки должны быть привязаны к фактическому дереву проекта и текущему build/test stack. Не менять tsconfig/build system ради абстрактной архитектурной чистоты. Если статический тест невозможен без тяжёлой инфраструктуры, использовать минимальную проверку и описать ограничение.

## 5. Composition Root

Composition Root — единственное место, где выбираются:
- конкретные adapter implementations;
- declared capability profile;
- application use cases;
- action handlers;
- lifecycle-owned services.

Не определять adapter по разбросанным условиям внутри компонентов. Никакого implicit fallback: отсутствие production write capability должно приводить к явно disabled command с понятной причиной.

В Stage 6 composition root может подключать fixture-backed in-memory adapter только в dev/test harness. Production mode не получает write adapter до Stage 7 acceptance.

## 6. G-04 — выбор UI технологии

Default candidate: минимальный Vanilla TypeScript + Obsidian API. Это стартовая гипотеза, не заранее принятое решение.

### 6.1. Spike scope

Собрать минимальный эксперимент, не полноценный экран:
- один ItemView shell;
- одна карточка с typed props;
- одна форма с validation state;
- один dialog/bottom sheet pattern;
- локальное обновление состояния без полного rerender;
- lifecycle cleanup и повторное открытие;
- узкая/средняя/широкая ширина;
- клавиатурный focus и screen-reader names;
- сборочный размер и Android memory/interaction smoke evidence, если доступно.

### 6.2. Критерии сравнения

Оценить Vanilla и альтернативу только если обнаружено конкретное ограничение:
- сложность локального состояния и форм;
- предсказуемость teardown;
- доступность;
- интеграция с Obsidian Component/ItemView;
- responsive layout;
- тестируемость;
- bundle impact;
- Android memory/CPU;
- сложность сопровождения и зависимости.

### 6.3. Решение

Создать короткий ADR record:
- вопрос;
- варианты;
- эксперимент;
- результаты и ограничения;
- выбранный вариант;
- отклонённые альтернативы и причины;
- последствия и условия пересмотра.

Нельзя выбирать React, router/state library, CSS framework или DI только по популярности. Не менять package dependencies, lockfile, build config или tsconfig в рамках одного лишь документационного задания.

## 7. TypeScript modularity

Модульные папки и ясные import boundaries — базовый уровень. TypeScript Project References / composite projects могут помочь при реальном росте сборки, но добавляют declaration/build complexity. Внедрять только после измерения build/typecheck bottleneck и отдельного решения; не превращать их в обязательное требование Stage 6.

## 8. Масштабируемость без избыточной архитектуры

- Сначала типизировать существующие реальные use cases.
- Общие utilities извлекать после появления повторного использования.
- Не строить универсальный plugin extension API.
- Не вводить generic event bus для локальных вызовов.
- Не использовать глобальный mutable state.
- Не дублировать одну policy в UI и application.
- Новая абстракция обязана назвать минимум два реальных потребителя либо конкретную заменяемую границу.
- Архитектурные решения документировать коротко; не создавать ADR на каждый CSS token.

## 9. Acceptance criteria

- Направление зависимостей зафиксировано и проверяемо.
- Palette/Background separation сохранено в type system и import graph.
- Composition Root — единственная точка выбора адаптеров.
- G-04 закрыт evidence-based decision record.
- Нет несанкционированной смены build system или UI framework.
- Architecture checks ловят запрещённые зависимости.
- Кодовая структура соответствует фактическому репозиторию, а не скопированному шаблону.
