# Requirements matrix — Gallery UX POST_F64

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| CAP-12 | No hard 12 category chip cap | VERIFIED | main-view-renderer no slice; test |
| CREATE | Create with name validation | VERIFIED | form + action input name |
| RENAME | Rename with validation | VERIFIED | inline field + action.category.rename |
| COVER | Visual cover | PARTIAL | swatches/gradient; not full engine |
| PIN | Pin/unpin | VERIFIED | action.category.pin |
| HIDE | Hide from browse + restore | VERIFIED | filter + show toggle |
| REORDER | Up/down boundary-safe | VERIFIED | delta swap in action |
| DELETE | Safe delete with content fate | PARTIAL | uncategorized + count confirm |
| SORT | name/updated/opened | VERIFIED | CatalogSortKey + query |
| FILTER | favorites/recents | VERIFIED | filter panel |
| GROUP | by category | VERIFIED | group headers |
| BULK | select/favorite/trash/move | VERIFIED | selection mode |
| PREVIEW | large live colors | PARTIAL | roleColors/baseColor |
| ANDROID | device acceptance | BLOCKED | no device |
| CI | GH Actions green | NOT VERIFIED | local only |


## Cycle 04 implementation reconciliation — 2026-12-09

The original rows remain the historical design baseline. The following
implementation evidence supersedes earlier "not implemented" statements:

| Area | Current source evidence | Status | Remaining evidence/gap |
|---|---|---|---|
| Sort choices | Nine canonical sort keys; legacy values hydrate to canonical keys; selected key persists | IMPLEMENTED | Exact-head CI pending |
| Default order | `updatedAt` descending; normalized name and stable ID are deterministic ties | IMPLEMENTED | None at source level |
| Recents | `open` updates `lastOpenedAt`; successful saved-object apply/use updates `lastUsedAt`; Recents uses open signal | IMPLEMENTED | Device behavior not host-verified |
| Paging | Query-bound cursor continuation; max 50; binary-search continuation | IMPLEMENTED | Large-library runtime measurement not performed |
| Query cache | Bounded sorted-query cache and category-summary cache | IMPLEMENTED | Heap/frame-time measurement not performed |
| Search | Exact name/category/tag, word prefix, partial name and payload description; relevance before sort tie-break | PARTIAL | Durable LibraryRecord has no separate keyword field |
| Filter chips | Active filter chips are removable; Reset preserves query | IMPLEMENTED | Host layout/keyboard verification not performed |
| Date filtering | Custom date bounds supported | IMPLEMENTED | Host picker behavior not verified |
| Action availability | Active import/export cancel gated; backup cancel and deprecated alias hidden | IMPLEMENTED | Full UI placement/runtime verification not performed |
| Action policy | 121 per-action visual and interaction records | PARTIAL | Missing RU message-key integration, confirmation mismatches, per-action undo/retry and icon catalog verification |
| Responsive gallery | Bounded pages and responsive CSS rules exist | PARTIAL | Android/desktop viewport, enlarged text, screen-reader and focus runtime QA NOT VERIFIED |

The 50-item cap is a bounded-rendering policy, not proof of acceptable
large-library performance. Virtualization remains deferred until device
measurements show that bounded pages and caches are insufficient.

Exact Cycle 04 CI is still the verification gate. Owner-waived Desktop/Android
host QA remains NOT VERIFIED; it is not converted into PASS by source tests.
