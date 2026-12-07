# 6.4 — Actions, Preview и Feedback

## 1. Цель

Связать все интерактивные точки входа с единственным нормативным Action Registry и typed application use cases. Обеспечить предсказуемую доступность команд, feedback и безопасные preview/apply workflows.

## 2. Action Registry

Нормативный источник Action IDs — основная спецификация §25.1.3. В Stage 5 подтверждены 121 уникальный ID и 13 feedback profiles.

Запрещено:
- создавать новые ID;
- переименовывать или удалять существующие;
- генерировать ID из label/icon/placement;
- регистрировать два handler для одной семантики;
- превращать deprecated alias в отдельную команду.

G-09: action.trash.open canonical; action.library.open.trash deprecated alias, разрешается до dispatch. Проверить alias cycles/conflicts and single dispatch.

## 3. G-07 — визуальные записи действий

Сверить 121 per-action record с Stage 5 5.6A: label, accessible name, icon key, placements, priority, destructive, availability, feedback profile, message keys and confirmation/undo/retry/cancel rules.

Icon key должен реально существовать в установленном наборе. Не придумывать иконки и не использовать emoji вместо product icons. Не считать G-07 закрытым без review фактического icon package и owner decision where required.

## 4. Dispatcher и Use Cases

UI control создаёт typed input. Dispatcher:
1. resolves alias;
2. finds canonical record;
3. validates scope/target/context;
4. checks capability and operation state;
5. invokes one use case;
6. normalizes typed result;
7. maps result to approved feedback profile.

Бизнес-логика не помещается в click handlers. Use case не знает, откуда вызвана команда. Разные entry points используют общий handler.

## 5. Availability и Capability Map

Различать hidden, disabled, enabled, loading. Hidden — функция не входит в доступный этап/релиз. Disabled — функция известна, но сейчас недоступна с понятной причиной. Enabled — handler registered, typed context valid, prerequisites fulfilled and capability supports it. Loading — operation in progress; повторный tap не дублирует mutation.

Stage 7 actions скрыты до готовности. Stage 6 save-like commands в production disabled без durable adapter. Не показывать кнопку как активную, если handler отсутствует.

## 6. Feedback profiles

Использовать только 13 canonical profiles: NAV, READ, VIEW, TOGGLE, EDIT, DESTRUCTIVE, BULK, LONG, IMPORT, EXPORT, CONFLICT, RESTORE, SETTINGS.

Per-action result message зависит от результата и typed target. Не создавать 14-й профиль для единичного экрана без изменения владельцем нормативной спецификации.

Обязательные outcomes: succeeded, partial, failed, cancelled, outcome-unknown. Bulk — один aggregate summary + per-item results, не серия toast. Long operation — progress, stage, counters and safe cancel boundary.

## 7. Operation correctness

- operationId/idempotency token на mutation;
- repeated activation does not duplicate work;
- no success before adapter/use case confirmation;
- cancellation only after safe boundary confirmation;
- outcome-unknown requires reconciliation;
- retry only if safe/retryable;
- undo only with proven checkpoint/revision;
- errors do not expose stack trace/private note content;
- diagnostics avoid raw user data.

## 8. G-01 Apply / Unapply

Palette and Background apply/unapply remain separate commands and use cases. Applying Palette preserves current Background. Applying Background preserves current Palette. Unapplying one preserves the other. No synthetic empty object.

Apply/Unapply uses the accepted Stage 4 styling path. UI must not implement an alternate styling engine.

## 9. G-11 Preview and render adapters

Preview uses neutral sample content, not a real user note. It cannot mutate Markdown, YAML/frontmatter, current applied state or user files.

Full Background plan is retained. Reading View and Live Preview resolve separate AdapterCapabilities and deterministic RenderPlans. Each omitted layer returns stable ID and reason. Source values 8/6 remain surface-specific and are not performance claims.

Preview must show if a surface omits layers. It must not claim identical output when adapter capabilities differ.

## 10. ADR-002 boundary

No production parser, custom block syntax, ::: syntax or full CM6 semantic decorations until ADR-002 is accepted. Library UI and independent catalog work may proceed without implementing parser work. Native Obsidian Callouts remain as specified; no 32 decorative Callouts.

## 11. Tests

- registry contains 121 unique stable IDs;
- all 13 profiles resolve;
- alias canonicalizes before dispatch;
- one entry point invocation => one handler;
- invalid typed scope rejected;
- hidden/disabled/enabled states match capability;
- Stage 7 commands unavailable;
- repeated tap does not duplicate operation;
- outcome-unknown blocks blind retry/undo;
- Apply/Unapply independent (G-01);
- Preview does not mutate real state;
- G-11 same fixture yields deterministic per-surface plans and diagnostics;
- no parser/CM6 implementation before ADR-002.

## 12. Deliverables and Gate

Deliverables: registry integration, typed dispatcher, capability checks, feedback presenter, operation state UI, preview/apply flows and tests.

Gate: all stable IDs retained; G-09 alias single handler; no fake success; G-01/G-10/G-11 conform; Stage 7 features not falsely available; ADR-002 boundary preserved.
