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
