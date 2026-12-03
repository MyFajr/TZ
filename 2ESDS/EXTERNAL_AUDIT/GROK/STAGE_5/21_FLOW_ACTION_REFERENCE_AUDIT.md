# 21 — User-flow Action ID reference audit (`03_USER_FLOWS.md`)

**Date:** 2026-12-03

## Method
Extract `action.*` tokens from `03_USER_FLOWS.md`; compare to SPEC §25.1.3 set (121).

## Findings
1. **No unknown atomic IDs** once sentence-final periods and slash-shorthand are normalized.
2. Informal notations used in flows:
   - `action.search.open/query/clear` → three IDs
   - `action.editor.validate/preview/save/save-copy/exit` → multiple editor.* IDs
   - `action.editor.*` wildcard line for background editor scope
   - `action.object.create/edit` shorthand
3. Examples confirmed **in registry**: `action.object.open-details`, `action.selection.move-category`, `action.category.move-items`, `action.library.refresh`, apply IDs, etc.

## Impact
| Severity | Note |
|---|---|
| P3 | Readability/traceability: slash forms can confuse automated tracers |
| Not P0/P1 | Does not invent IDs outside the 121 set |

## Proposed fix (doc-only, OWNER permission required)
Prefer comma-separated full IDs in flow “Команды:” lines, or add a footnote: “slash form expands to distinct registry IDs”.

## Wireframes / IA
- `05_WIREFRAMES.md`: zero explicit `action.*` tokens (layout-oriented) — OK  
- `02_INFORMATION_ARCHITECTURE.md`: only registry-known refs — OK  
