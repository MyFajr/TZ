# 00 — Область, правила и управление требованиями

## 1. Цель и границы

Stage 6 реализует пользовательский UI и интеграцию с прикладными сценариями на основе утверждённых требований Stage 5. Цель — получить поддерживаемый, проверяемый и расширяемый интерфейс, который не связывает представление с физическим хранилищем и не разрушает существующие Stage 2/4 contracts.

Разрешённая этим ТЗ работа — проектирование и документация. Код, ветки разработки, PR, сборки, пользовательские файлы, data.json и настройки Obsidian не изменяются без отдельного разрешения владельца.

## 2. Нормативные внутренние источники

- CURRENT_CONTEXT: ../../CURRENT_CONTEXT.md.
- Основная продуктовая спецификация: ../../STAGE_5_7_UX_UI_PRODUCT_SPEC.md, особенно §§3, 8–13, 24–25.1, 29.1–29.2, 32 и 36.
- Stage 5: ../../STAGE_5/README.md.
- 5.1 Product Inventory: ../../STAGE_5/01_PRODUCT_INVENTORY.md.
- 5.2 Information Architecture: ../../STAGE_5/02_INFORMATION_ARCHITECTURE.md.
- 5.3 User Flows: ../../STAGE_5/03_USER_FLOWS.md.
- 5.4 Visual System: ../../STAGE_5/04_VISUAL_SYSTEM.md.
- 5.5 Wireframes: ../../STAGE_5/05_WIREFRAMES.md.
- 5.6 Components & Commands: ../../STAGE_5/06_COMPONENTS_COMMANDS.md.
- 5.6A Action Records: ../../STAGE_5/06_ACTION_RECORDS.md.
- 5.7 Interaction & Data Contracts: ../../STAGE_5/07_INTERACTION_DATA_CONTRACTS.md.
- 5.8 Completeness Audit: ../../STAGE_5/08_COMPLETENESS_AUDIT.md.
- Overview plan: ../PLAN_V1.md.

Ссылки на нормативные документы должны оставаться относительными и проверяться после перемещения/переименования файлов.

## 3. Статусы требований и доказательств

Каждый пункт спецификации или проверки получает ровно один статус:
- ACCEPTED — решение владельца принято.
- REQUIRED — обязательное требование.
- PROPOSED — рекомендация без решения владельца.
- OPEN — требуется уточнение/решение.
- BLOCKED — конкретное действие заблокировано конкретной зависимостью.
- NOT VERIFIED — проверка не выполнялась или нет доказательства.
- VERIFIED — проверка выполнена и ссылка на доказательство приложена.
- NOT APPLICABLE — обоснованно неприменимо к данному scope.

Не использовать PASS как синоним наличия текста или макета. PASS допустим только для определённого теста с воспроизводимым результатом.

## 4. Требования: идентификатор, источник, проверка

Каждое требование, добавленное в ходе Stage 6, должно иметь:
- стабильный локальный ID вида S6-<substage>-<sequence>;
- точную ссылку на исходное требование Stage 5/§36 либо пометку NEW-PROPOSAL;
- уровень P0/P1/P2, взятый из §29.1 без самостоятельного повышения;
- owner status;
- затрагиваемый модуль/контракт;
- acceptance condition;
- test/evidence reference;
- зависимости и блокирующий gate, если есть.

Локальные ID требований не являются Action ID, Semantic ID или новыми продуктовыми ID. Они служат только трассировке документации.

## 5. Изменения и конфликты

- Нельзя исправлять противоречие между Stage 5 и Stage 6 молча.
- Записать conflict record: два источника, точные формулировки, затронутый scope, риск и требуемое решение.
- Не изменять Stage 5/ADR в рамках детализации Stage 6.
- Не превращать исследовательскую рекомендацию в принятое решение.
- Изменение требований после начала реализации требует impact analysis: screens, Action IDs, contracts, tests, migration impact if any, acceptance criteria.
- Устаревший текст сохранять как историю; явно ссылаться на superseding decision.

## 6. Обязательные ограничения владельца

1. Не менять 30 Semantic IDs, определения и 5 смысловых групп.
2. Не смешивать Palette и Background.
3. Не вводить Light/Dark variants и не зависеть от темы Obsidian/ОС.
4. Не задавать table cell/row/column backgrounds.
5. Не реализовывать 32 декоративных Callout.
6. Не использовать ::: как синтаксис 2ESDS.
7. Не создавать production parser/CM6 semantic decorations до принятия ADR-002.
8. Не менять пользовательский Markdown, YAML/frontmatter, заметки и настройки.
9. Не трогать data.json или пользовательскую папку плагина без отдельного разрешения.
10. Не сливать PR и не менять default branch без отдельного разрешения.
11. Не заявлять тестирование, runtime PASS или performance PASS без доказательства.
12. Не считать автосохранение контекста разрешением на исходники.

## 7. Приоритеты

Единственный нормативный источник приоритетов — §29.1. Stage 6 documents may map requirements to P0/P1/P2 but may not redefine the priorities. If a detailed requirement lacks a reliable mapping, mark it OPEN and resolve against §29.1 before implementation.

P1/P2 items are retained in a non-lossy backlog. They are not silently dropped, implemented ahead of P0, or used to expand scope without approval.

## 8. Stage gates

- G-04 UI technology: no full UI build until the bounded spike and decision record.
- G-07 action visual metadata: no invented icon IDs; inspect the installed icon package during authorized implementation.
- G-08 device/accessibility/performance: no claims until actual evidence.
- G-10 durable writes: disabled in production until Stage 7 acceptance.
- ADR-002: parser/CM6 blocked until owner decision.
- Stage 7: separate design and acceptance; not implicitly started by Stage 6.

## 9. Документальная готовность

Документальная готовность означает: scope, architecture, contracts, subtasks, tests, dependencies, risks, owner gates and sources are sufficiently explicit for an implementer to estimate and execute without inventing product behavior. Она не означает разрешение на код или доказанную работоспособность.
