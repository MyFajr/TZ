# 10 — Исследования, технические выводы и реестр решений

**Дата проверки внешних источников:** 3 декабря 2026.  
**Правило:** внешняя рекомендация не становится продуктовым решением без проверки применимости и owner approval.

## 1. Исследовательский подход

Повторно использовать Stage 5 Appendix D и 5.4/5.7/5.8. Не повторять исследование Samsung Gallery / Google Photos UX без нового вопроса. Новое исследование направлено на оставшиеся пробелы: Obsidian lifecycle, modularity, accessibility, performance measurement, archive safety and AI execution prompting.

## 2. Obsidian lifecycle and custom views

Официальные источники:
- Custom views: https://docs.obsidian.md/plugins/guides/custom-views
- Lifecycle management: https://docs.obsidian.md/plugins/guides/lifecycle-management
- Workspace API: https://github.com/obsidianmd/obsidian-developer-docs/blob/main/en/Plugins/User%20interface/Workspace.md

Выводы для 2ESDS:
- ItemView/Workspace lifecycle должен быть центральной частью navigation design.
- Не держать устаревшие view references и не предполагать единственный экземпляр view.
- Event listeners, DOM listeners, observers, timers, child components and async work должны иметь явного владельца и teardown.
- Эти правила включить в 6.2 и lifecycle tests 6.7.
- Документация Obsidian описывает API patterns, но не доказывает конкретную runtime behavior нашей сборки; её нужно проверить на актуальной версии host.

## 3. TypeScript project references

Официальный источник:
- https://www.typescriptlang.org/docs/handbook/project-references.html

Выводы:
- Project References могут усилить логическое разделение и ускорить build/typecheck больших проектов.
- Они добавляют composite/declaration outputs и особенности сборки.
- Для текущего плагина это не обязательная технология. Сначала измерить проблему и проверить текущий build stack.
- Включить как conditional option в архитектурный аудит, не как обязательную миграцию.

## 4. Accessibility: WCAG 2.2 and WAI-ARIA APG

Официальные источники:
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- Focus Appearance: https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance
- Target Size Minimum: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum
- Modal Dialog Pattern: https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/
- Keyboard Interface: https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/

Выводы:
- Не смешивать focus и selected state.
- Фокус должен быть видимым и не перекрываться author-created UI.
- Modal dialog требует управляемой tab sequence, корректного initial focus and return focus.
- Touch target 48 dp остаётся продуктовым design target 2ESDS. Не приписывать WCAG универсальное требование ровно 48 dp: WCAG 2.2 имеет свои CSS-pixel criteria and exceptions.
- Accessibility должна входить в primitive contracts, а не откладываться на визуальную полировку.

## 5. Performance

Источник:
- MDN INP: https://developer.mozilla.org/en-US/docs/Web/Glossary/Interaction_to_next_paint
- MDN Performance fundamentals: https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Fundamentals

Выводы:
- Измерять latency реальных действий пользователя, не только время загрузки.
- Для 2ESDS важны search, filter, sort, scroll, open details, grid/list, thumbnail work, pagination and repeated view open/close.
- INP — полезная модель измерения web interaction responsiveness, но её пороги нельзя автоматически переносить на Obsidian plugin без валидного instrumentation and target runtime.
- Не придумывать CPU/memory/time thresholds без измерений на target devices.

## 6. Archive security for future Stage 7

Источник:
- OWASP File Upload Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html

Выводы для Stage 7, не для Stage 6 implementation:
- проверять archive entries, path traversal, overwrite attempts, decompressed size, nesting, malformed central directory, resource exhaustion and parser/library vulnerabilities;
- использовать существующую Stage 5 ZIP policy (50 MiB per archive, 150 MiB total decompressed, 10,000 entries, nesting depth 3 including root) как продуктовый baseline;
- эти лимиты не заменяют тесты на CPU/memory/time и не доказывают безопасность сами по себе;
- выбрать ZIP library только после Android/Desktop spike, license and maintenance review.

## 7. Prompt engineering and long-running agent workflows

Официальные/первичные источники:
- OpenAI Prompt Engineering: https://developers.openai.com/api/docs/guides/prompt-engineering
- OpenAI Prompting: https://developers.openai.com/api/docs/guides/prompting
- OpenAI Prompt Generation: https://developers.openai.com/api/docs/guides/prompt-generation
- Anthropic Prompting Best Practices: https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-templates-and-variables
- Google prompt design strategies: https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/prompts/prompt-design-strategies

Общие выводы, применимые независимо от поставщика:
1. Разделять роль, цель, контекст, ограничения, порядок шагов, критерии успеха и формат результата.
2. Использовать короткие стабильные инструкции и добавлять детали только там, где они меняют поведение.
3. Делить длинную работу на независимые задачи и зависимости; выполнять независимые tool calls параллельно, зависимые — последовательно.
4. Использовать structured progress ledger and external checkpoints для многосессионной работы.
5. Перед завершением wave проверять критерии и фактические результаты; не считать намерение доказательством.
6. Сохранять контекст как состояние и ссылки, а не полную стенограмму.
7. Избегать overprompting, бесконечных повторов и необоснованного делегирования.
8. Prompt caching снижает стоимость повторяемого префикса только в API/runtime, который поддерживает caching; это не гарантия экономии токенов в обычном ChatGPT UI.
9. Инструкции «продолжай до конца» повышают дисциплину, но не отменяют runtime limits, context limits, tool availability or owner approvals.

Подробные рабочие правила для 2ESDS находятся в 09_AI_EXECUTION_PROTOCOL.md. Они не обещают невозможное фоновое или бесконечное выполнение.

## 8. Decision register

| ID | Topic | Current state | Rule |
|---|---|---|---|
| ADR-001 | Architecture | ACCEPTED | Feature-oriented modular monolith |
| G-01 | Independent apply/unapply | ACCEPTED | Palette and Background independent |
| G-04 | UI technology | OPEN | Bounded spike before full UI |
| G-07 | Action visual records | REVIEW REQUIRED | Verify real icon set and records |
| G-08 | Runtime/accessibility/performance | NOT VERIFIED / NOT MEASURED | Evidence required |
| G-09 | Trash alias | ACCEPTED | canonical action.trash.open; alias resolved pre-dispatch |
| G-10 | Repository ports and storage gate | ACCEPTED | typed ports; memory dev/test only; production write gated |
| G-11 | Surface-specific render | ACCEPTED G11-C | full plan + per-surface capabilities/plans/diagnostics |
| ADR-002 | Inline syntax/parser | PROPOSED | no production parser/CM6 before owner acceptance |
| Stage 7 storage ADR | Physical persistence | NOT STARTED | separate research and owner decision |

## 9. Not selected / explicitly not prescribed

No UI framework, state management package, routing package, ZIP library, database engine, storage format, migration framework, DI container, telemetry vendor or performance budget is selected by this Stage 6 specification. Each requires actual repository/device evidence and the appropriate owner gate.

## 10. Research freshness

Before implementation begins, verify that official docs and Obsidian API still match the installed host version. Store the date/version checked and avoid silently changing decisions because a new library or API has become fashionable.
