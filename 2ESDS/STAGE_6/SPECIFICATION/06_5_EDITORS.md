# 6.5 — Editors

## 1. Цель

Создать два отдельных редактора на общей presentation infrastructure: Palette Editor и Background Editor. Draft, validation, preview and navigation are explicit states. Production persistence remains Stage 7.

## 2. Shared editor shell

Общая оболочка может включать header, field navigation, validation summary, preview pane, dirty indicator and footer. Общая оболочка не объединяет доменные модели.

Состояния:
- pristine;
- dirty;
- validating;
- valid;
- invalid;
- saving (только там, где capability разрешает);
- conflict;
- outcome-unknown;
- closed/discarded.

Draft имеет owner и base revision. Draft не равен сохранённому объекту. Validation error не очищает введённые данные.

## 3. Palette Editor

- Использует только утверждённую Palette schema и Palette Validator.
- Показывает ровно 30 утверждённых Semantic IDs и 5 смысловых групп.
- Не переименовывает, не добавляет, не удаляет и не перегруппировывает Semantic IDs.
- Не принимает Background fields/layers.
- Ошибки привязаны к точному field/role path.
- Не принимает raw CSS или неподтверждённые schema fields.
- Preview показывает neutral sample content and approved roles.

## 4. Background Editor

- Использует только Background schema/model/validator.
- Отображает и редактирует допустимые Background layers.
- Сохраняет полный source plan, даже если текущая surface не может отрисовать все layers.
- Показывает G-11 diagnostics per layer and surface.
- Не принимает Palette semantic roles.
- Не превращает adapter limitation в destructive source edit.
- Не принимает raw CSS или неподтверждённые поля.

## 5. Validation pipeline

Порядок:
1. structural shape validation;
2. domain/schema validation;
3. cross-field invariants;
4. adapter/capability validation for preview/apply context;
5. save preflight only when save capability exists.

Validation issues имеют stable code, fieldPath, severity and messageKey. Не использовать локализованный текст как machine-readable error ID. Повторная validation обновляет issues, но не теряет draft.

## 6. Draft revisions and conflicts

Existing object draft records baseRevision. A stale base revision must not silently overwrite newer data. Stage 6 can exercise conflict flows with fixtures; actual production conflict resolution belongs to Stage 7 storage adapter contract.

New object and Save as Copy require a new stable ID when persistence is later available. Do not invent IDs in UI state as if they were persisted.

## 7. Preview isolation

Preview consumes an immutable draft snapshot and neutral sample. Preview updates do not mutate source object, applied state, note Markdown, YAML/frontmatter or user files. Preview failure must not destroy draft. Closing preview returns to the same draft and focus context.

## 8. Save boundary — G-10

Stage 6 may test save-like flows only against fixture-backed in-memory adapter in dev/test. It must visibly distinguish volatile test state from durable library save.

Production create/update/save-as-copy capabilities remain disabled until Stage 7 durable storage is implemented and accepted. No silent fallback to memory if durable adapter fails. UI must not call loadData/saveData, Vault, notes, data.json or Obsidian settings.

## 9. Unsaved changes and recovery

On exit with dirty draft: Save / Discard / Stay. Default Stay. If save capability unavailable, explain and preserve draft; do not offer a fake Save action. Discard affects current draft only. Validation failure preserves draft. Outcome-unknown requires reconciliation, not blind retry.

Local editor undo/redo concerns draft editing only. It is not library-level history or persistent undo.

## 10. Tests

- Palette editor invokes Palette Validator only;
- Background editor invokes Background Validator only;
- semantic ID count/groups unchanged;
- no cross-type field accepted;
- invalid draft preserved;
- validation issues point to field path;
- stale revision conflict not silently overwritten;
- Preview does not mutate source/applied/note;
- G-11 source plan retained with per-surface diagnostics;
- production write capability disabled;
- no storage API import from editor/UI;
- dirty exit Save/Discard/Stay behavior.

## 11. Deliverables and Gate

Deliverables: separate typed editor models, shared shell, validators integration, draft state, field errors, preview sandbox, fixture-only save tests and unsaved-change flow.

Gate: correct validators; no type mixing; draft never lost on validation error; Preview isolated; production writes disabled; no unapproved parser/schema changes.
