# 5.7 — Контракты взаимодействия и данных

**Статус:** COMPLETED — проектные contracts описаны; реализация и окончательная физическая схема принадлежат Stage 6/7  
**Цель:** связать UI и приложение безопасным, версионируемым интерфейсом без прямого обращения компонентов к storage.

## 1. Архитектурные границы

Соблюдать accepted ADR-001: feature-oriented modular monolith, pure core, composition root in app, Obsidian adapters in platform, storage adapters in infrastructure. Не создавать microservices, heavy DI, отдельную UI platform или глобальный service locator.

Предлагаемые границы:
- UI: представление, локальный фокус, открытые панели, draft input, visual states.
- Application/use cases: проверка preconditions, orchestration, typed commands, transaction scope and result.
- Core: domain types, validators, invariants, pure query/sort logic where appropriate.
- Repository ports: интерфейсы чтения/изменения библиотечных данных.
- Infrastructure: единый storage adapter and serialization/migrations.
- Obsidian platform: ItemView, Modal/menus, workspace/command/lifecycle integrations.

Поток:
~~~text
UI control
  -> typed Action Dispatcher
  -> application use case
  -> domain validator / policy
  -> repository port
  -> storage adapter
  -> typed OperationResult
  -> UI state + feedback presenter
~~~

UI никогда не читает и не пишет низкоуровневое хранилище напрямую. Core не импортирует Obsidian, DOM, UI или storage API.

## 2. UI view state vs persisted library preferences

### Ephemeral view state
- current destination;
- current category;
- query text and query revision;
- current sort and filters;
- scroll anchor;
- selected IDs and selection query snapshot;
- expanded/collapsed panels;
- current preview index;
- editor draft and local undo history;
- current dialog/sheet and focus return target.

Это временное состояние текущего view/navigation session. Его сохранение между перезапусками не обязательно и не должно незаметно порождать постоянные пользовательские записи.

### Persistent preferences (Stage 7)
- separate density for Palette and Background;
- default view mode;
- selected sort;
- category sort;
- default search scope;
- optional restoration of last library destination, only if useful.

Preferences are distinct from Palette/Background payload and global Obsidian settings. Changing density does not clear query/filter/sort/scroll state.

## 3. Сущности и typed scopes

Ниже — proposed conceptual contracts. They don't alter actual Palette Schema v2 or Background Schema v1.

~~~ts
type PaletteId = string & { readonly __brand: "PaletteId" };
type BackgroundId = string & { readonly __brand: "BackgroundId" };
type PaletteCategoryId = string & { readonly __brand: "PaletteCategoryId" };
type BackgroundCategoryId = string & { readonly __brand: "BackgroundCategoryId" };

type LibraryScope =
  | { kind: "palette"; categoryId?: PaletteCategoryId | null }
  | { kind: "background"; categoryId?: BackgroundCategoryId | null }
  | { kind: "all"; includePalette: true; includeBackground: true };

type ObjectRef =
  | { kind: "palette"; id: PaletteId }
  | { kind: "background"; id: BackgroundId };

type CategoryRef =
  | { kind: "palette"; id: PaletteCategoryId }
  | { kind: "background"; id: BackgroundCategoryId };

type Timestamp = string; // ISO 8601 UTC; display in device locale
~~~

Правила:
- PaletteCategoryId cannot be passed to Background repository and vice versa.
- Global Favorites/Recents may be a typed union for display, but mutation command must receive a typed ObjectRef.
- A Category belongs to exactly one scope.
- Unknown date remains null/unknown. Never substitute now() as lastApplied or updatedAt.
- Category/item IDs are stable and never reused for a different object.

## 4. Use-case request / response contracts

### Query library

~~~ts
type LibraryQuery = {
  scope: LibraryScope;
  text: string;
  sort: SortSpec;
  filters: readonly LibraryFilter[];
  page: { cursor?: string; limit: number };
  requestRevision: number;
};

type LibraryPage<T> = {
  items: readonly T[];
  nextCursor?: string;
  totalCount?: number;
  appliedRevision: number;
  isStale: boolean;
};
~~~

requestRevision prevents late search response overwriting a newer query. Limit is a page/window chunk, not an artificial total library cap. Sorting and ranking happen on the full query result before pagination; select-all must not be restricted to currently rendered DOM items.

### Search ranking

Exact match rank, in order:
1. exact object name;
2. exact category name;
3. exact tag/keyword;
4. prefix or beginning-of-word;
5. partial name;
6. description match.

Default tie-break with no user sort: updatedAt descending, normalized name A–Я, stable ID. A user's chosen sort is applied as the relevance tie-break according to canonical spec. Search without query uses saved/default catalog order, not relevance.

### Favorite / Recent

~~~ts
type FavoriteMutation = {
  target: ObjectRef;
  desiredState: boolean;
  expectedRevision?: string;
};

type ActivityEvent = {
  id: string;
  operationId: string;
  target: ObjectRef;
  kind: "opened" | "applied" | "created" | "edited" | "imported" | "restored";
  occurredAt: Timestamp;
};
~~~

Opening does not change lastAppliedAt. Applying does not imply lastOpenedAt. Favorites are a relation/flag associated with object metadata or library record, not a visual schema field.

## 5. Editor draft, validation and save contract

~~~ts
type EditorDraft<T> = {
  target: ObjectRef | { kind: "new"; objectType: "palette" | "background" };
  baseRevision?: string;
  original: T | null;
  draft: T;
  dirty: boolean;
};

type ValidationSummary = {
  valid: boolean;
  issues: readonly {
    code: string;
    fieldPath: string;
    severity: "error" | "warning";
    messageKey: string;
  }[];
};

type SaveRequest<T> = {
  operationId: string;
  target: EditorDraft<T>["target"];
  value: T;
  expectedRevision?: string;
  validation: ValidationSummary;
};

type SaveResult<T> =
  | { kind: "saved"; value: T; revision: string; updatedAt: Timestamp }
  | { kind: "conflict"; currentRevision: string; currentValue: T }
  | { kind: "rejected"; issues: readonly ValidationSummary["issues"][number][] }
  | { kind: "failed"; error: AppError }
  | { kind: "outcome-unknown"; operationId: string };
~~~

Rules:
- Palette editor calls only Palette Validator.
- Background editor calls only Background Validator.
- Save rejects invalid data; draft remains accessible.
- Existing object save uses expectedRevision to prevent silent overwrites.
- New object or Save as copy uses a new stable ID.
- updatedAt changes only after confirmed content mutation.
- No success notice before repository/operation confirms write.
- Preview reads a draft snapshot but does not commit it.
- Unsaved exit: Save / Discard / Stay, default Stay.
- No raw CSS or unapproved schema fields in either editor.

## 6. Preview and apply contract

~~~ts
type ApplyRequest =
  | { kind: "palette"; id: PaletteId; operationId: string }
  | { kind: "background"; id: BackgroundId; operationId: string };

type UnapplyRequest =
  | { kind: "palette"; operationId: string }
  | { kind: "background"; operationId: string };

type AppliedComposition = {
  paletteId: PaletteId | null;
  backgroundId: BackgroundId | null;
  revision: string;
};
~~~

**Resolved by owner (2026-12-03):** Palette and Background apply/unapply independently. The application/session contract uses optional Palette and Background branches; absence of one branch is represented as absence/null, never as a synthetic empty object. Applying or removing one branch preserves the other. Implement separate use cases/commands and keep the two schemas and repositories distinct. Do not solve this by merging Palette and Background schemas.

Preview:
- uses deterministic neutral sample content, not a real user note;
- displays current companion component if used and labels it clearly;
- lets the user disable the companion component in the sample;
- does not mutate notes or current applied state unless Apply is explicitly invoked;
- uses a snapshot of draft and selected context to avoid racing changes.

### 6.1. G-11 — per-surface Background render capabilities (owner decision: G11-C)

**Accepted design:** retain one complete Background layer plan in the session/domain state; do not destructively truncate the stored object to satisfy a particular surface. Each rendering adapter resolves its own `AdapterCapabilities` and produces its own deterministic `RenderPlan`.

Illustrative contract (not an implementation or a change to the Background schema):

~~~ts
type RenderSurface = "reading-view" | "live-preview";

type AdapterCapabilities = {
  surface: RenderSurface;
  maxBackgroundLayers: number;
  supportedEffects: readonly string[];
};

type OmittedLayerDiagnostic = {
  layerId: string;
  reason: "layer-limit" | "unsupported-effect";
};

type RenderPlan = {
  surface: RenderSurface;
  renderedLayerIds: readonly string[];
  omittedLayers: readonly OmittedLayerDiagnostic[];
};
~~~

- Capability values are supplied by the adapter/capability profile, not hardcoded in shared UI or inferred from the active theme.
- Current source evidence is Reading View/controller = 8 and Live Preview = 6. Keep these as distinct surface-specific values unless measured evidence and an explicit later decision justify changing them; they are not universal performance guarantees.
- The complete source plan remains available for another surface. Clipping is deterministic and occurs in the adapter's Render Plan only.
- Every omitted layer is diagnosable by stable layer ID and reason; never silently drop a layer.
- Do not claim identical visual output when surface capabilities differ. Do not raise a cap above schema/engine constraints.
- Conformance tests must cover the same fixture on both surfaces, expected rendered layer IDs, omitted-layer diagnostics and preservation of the full source plan.

This decision resolves the design mismatch (G-02/G-11) without forcing a single global cap. Runtime behavior and performance remain unverified until implementation and final QA.

## 7. Category / Favorite / Recent contracts

Category:
~~~ts
type CategoryRecord<T extends "palette" | "background"> = {
  id: string;
  type: T;
  name: string;
  createdAt: Timestamp;
  updatedAt: Timestamp;
  order: number;
  isPinned: boolean;
  pinOrder?: number;
  isHiddenFromQuickBar: boolean;
  coverItemId?: string | null;
  coverMode: "automatic" | "user-selected";
  revision: string;
};
~~~

- Cover item must belong to same library type and category.
- Counts are derived or transactionally maintained with integrity check.
- Hiding from quick bar never removes from the full list.
- Category deletion requires a disposition plan for contained items and revalidates the affected set before commit.

Favorites:
- mutation is target typed and idempotent by desiredState;
- records survive restart once Stage7 persistence exists;
- no type conversion.

Recent/activity:
- event record is append-only conceptually; history retention policy separate;
- don't duplicate full object payload in each event;
- displayed labels distinguish «Открывали» and «Применяли».

## 8. Query, sort, filter, pagination and selection contracts

- Filter operators are explicit, typed and validated against fields that exist.
- Filters combine conjunctively unless a future version explicitly defines otherwise.
- Filter chips mirror applied filters; resetting filters does not clear query.
- Cursor pagination has deterministic tie-break ordering.
- Default page size is **50** records for the library grid/list.
- The initial request size and subsequent page size are governed by a centralized pagination policy/capability profile for the active use case and surface; UI controls cannot bypass the policy or request arbitrary unbounded pages.
- Candidate profiles of 100 (Compact/Android) and 200 (Expanded/Desktop) are **unmeasured proposals only**, not fixed maxima or accepted performance limits. Confirm or revise them only after target-device measurements; until then the policy owns the safe cap.
- Selection stores a query snapshot (scope, filters, query revision, sort/snapshot policy) rather than only rendered row IDs.
- Select-all-results selects all records in that snapshot; when query/snapshot changes, UI asks whether to update scope.
- Invert is unavailable if the full result scope cannot be established.
- Bulk result contains attempted/succeeded/unchanged/skipped/failed/cancelled and per-item reason.
- Sorting by unavailable metadata is not exposed.

## 9. Operation lifecycle and feedback

~~~ts
type OperationStatus =
  | "queued" | "running" | "cancelling"
  | "succeeded" | "partial" | "failed" | "cancelled"
  | "outcome-unknown";

type OperationResult<T> = {
  operationId: string;
  status: OperationStatus;
  value?: T;
  counts?: {
    attempted: number; succeeded: number; unchanged: number;
    skipped: number; failed: number; cancelled: number;
  };
  issues: readonly AppError[];
};

type AppError = {
  code: string;
  stage: string;
  target?: ObjectRef | CategoryRef;
  messageKey: string;
  retryable: boolean;
  safeDetails?: Readonly<Record<string, string | number | boolean>>;
};
~~~

Rules:
- every mutating command receives an operationId/idempotency token;
- reactivating a running command does not create a duplicate operation;
- cancelled means operation confirms cancellation at a safe boundary;
- after a write crash/timeout, use outcome-unknown until reconciliation;
- do not expose raw stack trace or private note content in error UI;
- Retry and Undo are different actions;
- Undo only when checkpoint and revision checks prove reversibility;
- bulk/partial work returns one summary plus per-item results, not hundreds of toasts.

## 10. Repository interfaces (future Stage 6/7 contract only)

~~~ts
interface PaletteRepository {
  get(id: PaletteId): Promise<PaletteRecord | null>;
  query(input: LibraryQuery): Promise<LibraryPage<PaletteRecord>>;
  create(input: NewPaletteRecord): Promise<PaletteRecord>;
  update(input: UpdatePaletteRecord): Promise<PaletteRecord>;
  move(input: MovePaletteRequest<"palette">): Promise<OperationResult<void>>;
}

interface BackgroundRepository {
  get(id: BackgroundId): Promise<BackgroundRecord | null>;
  query(input: LibraryQuery): Promise<LibraryPage<BackgroundRecord>>;
  create(input: NewBackgroundRecord): Promise<BackgroundRecord>;
  update(input: UpdateBackgroundRecord): Promise<BackgroundRecord>;
  move(input: MoveBackgroundRequest): Promise<OperationResult<void>>;
}

interface CategoryRepository {
  query(scope: "palette" | "background"): Promise<readonly CategorySummary[]>;
  create(input: NewCategoryRequest): Promise<CategoryRecord<"palette" | "background">>;
  rename(input: RenameCategoryRequest): Promise<CategoryRecord<"palette" | "background">>;
  delete(input: CategoryDispositionPlan): Promise<OperationResult<void>>;
}
~~~

Illustrative port signatures only. Stage7 must reconcile exact types with existing schemas and choose the storage adapter. Stage5 does not decide a final storage engine or implement repositories.

### 10.1. Утверждённая архитектура адаптеров и граница Stage 6/7

**Решение владельца принято; это архитектурное решение, не разрешение начинать Stage 6/7.**

- UI и use cases зависят от typed repository ports/interfaces, а не от конкретного хранилища. Контракты разделяют read/write capabilities и возвращают типизированные результаты, ошибки, revision/version и operation outcome.
- Composition root выбирает adapter и capability profile явно. Не использовать разбросанные проверки окружения и не подменять backend неявно.
- Fixture-backed in-memory adapter используется только в dev/test и проходит тот же repository contract suite, что production adapter. Fixtures изолированы от Vault и пользовательских файлов.
- In-memory adapter не включается как production fallback, не обещает сохранение после перезапуска и не выдаёт success/persisted outcome для volatile state.
- До готовности и приёмки Stage 7 production write capabilities отсутствуют/disabled; UI сообщает, что сохранение недоступно до подключения постоянного хранилища.
- Ошибка production storage возвращается типизированно. Автоматический fallback на память запрещён.
- Stage 7 добавляет durable adapter за теми же ports; UI/use cases и общий contract suite не переписываются. Adapter-specific capabilities явно объявляются и проверяются.
- UI не обращается напрямую к `Plugin.loadData/saveData`, Vault, заметкам, `data.json` или Obsidian settings. Физический формат, миграции, транзакции и recovery решаются отдельным Stage 7 ADR/spike.

**Проверки будущей реализации:** общий contract suite для in-memory и production adapters; adapter conformance; capability gating; отсутствие silent fallback; restart durability; fault injection для read/write/partial failure; revision conflicts; migration/recovery tests; отсутствие доступа test adapter к пользовательским данным.

## 11. Import / export / backup boundaries

- Package manifest is its own versioned schema. It does not extend Palette/Background.
- The package declares type for every entry; payload is routed to its own Validator.
- Import uses preflight and dry-run before writes.
- Import operation is best-effort with atomicity per object; malformed manifest/central directory blocks the package because entries cannot be trusted.
- Partial object failure must not corrupt other successfully imported objects.
- Every import has operation ID, content hashes, result and provenance metadata separate from payload.
- Export builds a complete temporary package, validates it and only then exposes the completed output.
- Backup restore is atomic for the whole library generation, unlike ordinary partial import.
- Hard limits follow canonical spec: 50 MiB per archive, 150 MiB aggregate expanded budget, 10,000 file entries, nested depth maximum 3 including original archive. No separate per-object payload cap is imposed.
- CPU/time/memory budgets need measured target-device values; do not invent numeric runtime budgets now.
- ZIP implementation choice is a Stage7 ADR/spike: evaluate Android compatibility, streaming/memory, security handling, cancellation, licensing and maintenance.

## 12. Error taxonomy, idempotency and unknown outcome

Minimum semantic error categories:
- VALIDATION_FAILED
- NOT_FOUND
- REVISION_CONFLICT
- PERMISSION_OR_CAPABILITY_UNAVAILABLE
- STORAGE_READ_FAILED
- STORAGE_WRITE_FAILED
- OPERATION_CANCELLED
- RESOURCE_LIMIT_EXCEEDED
- ARCHIVE_STRUCTURE_INVALID
- ARCHIVE_ENTRY_INVALID
- HASH_OR_CRC_MISMATCH
- UNSUPPORTED_SCHEMA_OR_CAPABILITY
- PARTIAL_OPERATION
- OUTCOME_UNKNOWN
- RECOVERY_REQUIRED

Specific message keys are UX-layer identifiers; never surface only raw code. Error category and operation status remain machine-readable.

## 13. Versioning and backward compatibility

- Stable object IDs remain stable across edits and migrations.
- Schema versions and package manifest versions are independent.
- Optional new fields require backward-compatible defaults.
- Unknown required capability blocks affected object/package with explicit reason; unknown optional fields should be preserved or safely handled as contract permits, never silently dropped during read-modify-write.
- Migrations must have preflight, backup/recovery path, deterministic transforms and tests from each supported prior version.
- History events do not become source-of-truth data.
- No storage design may overwrite existing user data or alter data.json as part of this Stage5 documentation work.
- No new note markup parser, syntax or production parser is described as ready; ADR-002 stays PROPOSED.

## 14. Decisions still requiring owner review

| Decision | Recommendation | Status |
|---|---|---|
| Independent first application/unapply | Palette and Background apply/unapply independently; applying/removing one never changes the other; nullable composition branches, no placeholder objects | ACCEPTED by owner (2026-12-03) |
| UI tokens namespace | --esds-ui-* inside dedicated owned UI root | PROPOSED |
| Medium layout | navigation rail + conditional details pane | PROPOSED |
| Stage6 framework | defer; small vanilla Obsidian API spike before choosing any framework | PROPOSED |
| ZIP library | evaluate in Stage7 spike; no package chosen yet | PROPOSED |
| Storage adapter physical design | Stage7 ADR based on mobile-safe Obsidian API and rollback needs | OPEN |
| Runtime capability limit mismatch 8 vs 6 | per-surface AdapterCapabilities, complete source plan, adapter-specific Render Plan and diagnostics | ACCEPTED — G11-C (2026-12-03); implementation pending |
| Stage 6/7 repository architecture | typed ports + explicit composition-root adapter selection; shared contract suite; in-memory only dev/test; production writes gated until Stage 7 acceptance; no silent fallback | ACCEPTED by owner (2026-12-03) |
| Pagination policy | default page size 50; centralized policy controls surface/use-case limits; 100/200 are unmeasured candidate profiles only | ACCEPTED WITH REVISION by owner (2026-12-03) |



## 15. Современные Obsidian / TypeScript implementation notes

Эти правила подготовлены для последующих implementation stages; они не являются разрешением писать Stage6/7 код сейчас.

### 15.1. Obsidian lifecycle ownership

- Main app view should be a plugin-owned ItemView (or an equivalent Obsidian-native view) with explicit open/close lifecycle.
- A view owns child UI components, render subscriptions, event listeners and preview resources. Close/unload must dispose all owned resources.
- Register plugin/workspace/DOM listeners through Obsidian Component lifecycle helpers (registerEvent, registerDomEvent, registerInterval) or explicitly dispose them on close.
- A Modal/Popover owns its temporary listeners and must not leave global keydown/resize handlers attached after close.
- Expensive UI initialization or indexing does not belong in plugin onload; defer noncritical setup until layout is ready and make it incremental.
- Keep main.ts thin; register views/commands in composition root; feature-specific UI belongs in features; reusable shared UI belongs in ui only when it is genuinely shared.
- Use Obsidian's native DOM and component APIs first. A framework is not a requirement. A React or other framework spike is justified only by measured complexity and must include mount/unmount cleanup, bundle size, mobile compatibility and style isolation.

### 15.2. Android / cross-platform safety

The manifest has isDesktopOnly=false. Future runtime dependencies must therefore work in Obsidian mobile:
- no unconditional Node.js, Electron, fs or path imports in common plugin/UI paths;
- no assumptions about FileSystemAdapter or hardcoded .obsidian paths;
- use Obsidian Platform and Vault APIs when platform-specific handling is needed;
- gate any desktop-only capability and expose a clear reason if unavailable;
- check installed Obsidian minimum version before adopting newer APIs;
- all gestures have an equivalent accessible action path;
- test width of the plugin pane rather than assuming a full-screen Android window.

### 15.3. CodeMirror boundary — only after ADR-002

ADR-002 remains PROPOSED. Do not write a semantic parser, StateField, decorations or Live Preview semantic UI as part of Stage5.

If ADR-002 is accepted later:
- use CodeMirror 6's extension system; keep editor state immutable;
- update state through transactions, not manual mutation of editor DOM;
- store persistent extension state in StateField and derive view output from it;
- use ViewPlugin for truly view-specific DOM/lifecycle work and implement update/destroy;
- represent text styling with Decorations over ranges rather than wrapping/mutating content DOM;
- keep extension factories deterministic and deduplicate stable extension values;
- make parsing incremental/error tolerant and protect code spans/blocks and existing Markdown structures as defined by the accepted ADR;
- test round-trip on Desktop and Android before production enablement.

### 15.4. Search, lists and performance

- Build the list from repository query/page results, not from repeated scans of the whole Vault.
- Debounce keystrokes, but also use requestRevision/cancellation so stale asynchronous results cannot overwrite current ones.
- Virtualization is presentation-only; selection/query semantics operate over the full result snapshot.
- Keep visible cards keyed by stable object ID; update only the affected item after toggle/save.
- Do not eagerly render every image/sample preview in a large library.
- Use measured batch sizes and time/memory budgets on target Android devices; never invent performance thresholds.
- Clear caches on view close or data invalidation; cap caches and expose no unbounded global singleton state.

### 15.5. Storage and reliability design gate

- ADR-001 and AGENTS.md require one storage adapter boundary; UI components never call Plugin.loadData/saveData directly.
- Stage7 should evaluate the accepted Obsidian plugin-data API and its limits against expected library size, single-file write costs, crash recovery, migration and atomic replacement requirements before choosing physical representation.
- No new storage dependency, IndexedDB scheme, filesystem path or data.json layout should be selected by Stage5 assumptions.
- Any proposed new persisted field must be in a schema with version, safe defaults, migration plan, backups and recovery tests.
- No modification to existing data.json or user data is part of this design task.

### 15.6. Official technical references

- [Obsidian mobile development](https://docs.obsidian.md/Plugins/Getting%20started/Mobile%20development)
- [Obsidian plugin self-critique checklist](https://docs.obsidian.md/oo/plugin)
- [Obsidian lifecycle management](https://docs.obsidian.md/plugins/guides/lifecycle-management)
- [Obsidian Editor extensions](https://docs.obsidian.md/Plugins/Editor/Editor%20extensions)
- [CodeMirror 6 System Guide](https://codemirror.net/docs/guide/)
- [CodeMirror 6 Reference](https://codemirror.net/docs/ref/)
- [Android adaptive layout and window size classes](https://developer.android.com/develop/ui/views/layout/use-window-size-classes)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

These references guide design and future verification. They do not prove that the corresponding code has been implemented or tested in 2ESDS.
