# 2ESDS — proposal: typed cross-kind and category selection contract

**Date:** 2026-12-16  
**Status:** PROPOSAL / NOT IMPLEMENTED  
**Scope:** Gallery UX task Block D/E; this document does not authorize changing the canonical Action Registry or persistence schema.

## Why this boundary exists

The current `SelectionModel` is intentionally single-kind: a snapshot has one `libraryKind: "palette" | "background"`, and toggling a ref of the other kind clears the current selection. The current `CatalogItemRef` is typed for Palette/Background objects only. Categories are persisted as `CategoryRecord` with an `ownerKind`, but there is no corresponding `CategoryRef`, category-selection snapshot, or category bulk-selection action contract.

Therefore:
- a mixed Favorites/Recents “All” screen cannot safely promise one mixed-kind bulk selection while retaining the current single-kind selection invariant;
- category checkboxes must not pass bare category IDs through object-selection handlers;
- UI-only checkbox state or direct repository writes would bypass the canonical action/selection boundary.

## Proposed typed references

Keep object identity composite and explicit:

```ts
type LibraryScope = "palette" | "background" | "all";

interface ObjectRef {
  readonly libraryKind: "palette" | "background";
  readonly id: string;
}

interface CategoryRef {
  readonly ownerKind: "palette" | "background";
  readonly id: string;
}
```

A mixed-kind object selection must store `ObjectRef[]` (or stable composite keys), never a Set of bare IDs. IDs may collide across owner kinds.

Category selection must be a separate model/snapshot:
- `ownerKind` is mandatory and immutable for one snapshot;
- selected category identity is `{ ownerKind, id }`;
- query/search/sort revision is captured at selection start;
- stale snapshots are rejected, not silently rebound to the new screen;
- select-all is enabled only when the full category query scope is known;
- Palette and Background categories cannot be mixed in one category bulk operation.

## Action Registry additions required before UI wiring

Add canonical Action IDs through the authoritative Stage 5/6 action registry and its tests; do not register ad-hoc strings only in the renderer. Minimum proposed IDs:
- `action.selection.toggle-category`
- `action.selection.clear-categories`
- `action.selection.select-all-categories`
- `action.selection.category.hide`
- `action.selection.category.show`
- `action.selection.category.trash`

Existing `action.category.*` handlers remain the single-record operations. Bulk handlers must accept validated typed refs and use the durable repository/session transaction boundary, revision checks, operation report and feedback policy.

## Favorites / Recents “All” contract

The All filter should combine Palette and Background records without changing the selected type implicitly. The screen may display both kinds, but the selection model must store composite refs and support either:
1. mixed-kind selection with explicit per-kind bulk dispatch; or
2. explicitly separate selection scopes per kind, with a clear UI indication and no claim that the selection is mixed.

The preferred design is option 1 if bulk actions can be made partial-safe and type-scoped. The All filter must never map a Background item to a Palette action or vice versa. Pagination must use a stable composite cursor over sort value, kind and ID.

## Required regression tests before acceptance

1. Same raw ID in Palette and Background remains two distinct object refs.
2. Category IDs are scoped by ownerKind.
3. Cross-kind category toggles do not silently clear or corrupt a snapshot.
4. Stale query/category revisions reject mutations.
5. Favorites All / Palette / Background return the exact expected records.
6. Recents All / Palette / Background return the exact expected records.
7. Mixed-kind selection bulk operation reports success/partial/failure per object and never applies the wrong handler.
8. Category bulk hide/show/trash is revision-safe, partial-safe and durable after authoritative readback.
9. UI checkboxes in All, Favorites, Recents and Category Index bind to these models, not DOM state.

## Decision and implementation gate

This proposal is not an ADR acceptance and does not change the product code. Implement only after the canonical action IDs, typed models, ownership rules and bulk transaction semantics are added and tested together. Until then, Category checkbox and mixed-kind Favorites/Recents selection remain **BLOCKED BY MISSING CANONICAL CONTRACT**, not “done”.
