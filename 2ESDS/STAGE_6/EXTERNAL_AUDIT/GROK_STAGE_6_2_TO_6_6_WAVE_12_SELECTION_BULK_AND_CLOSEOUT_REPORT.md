# Wave 12 — Selection/Bulk, lazy window, recursive closeout

**Date:** 2026-12-04  
**Branch:** `feature/stage-6-2-to-6-6`  
**Start HEAD:** `dcf5f98f398860efa7cc9df11858606298d6effe`  
**Final HEAD:** `cff2b379006f8225149648a1cffb27c2339eadf2`  
**CI #151:** SUCCESS — https://github.com/MyFajr/2esds/actions/runs/47334594120  
**Local:** `npm run check` PASS · **135** tests  
**Prior TZ Wave 11 doc:** `cf01640c485bdd507f4e062079690c2a163cfee3`

## 1. Stage 6.6 behaviors

| Contract | Implementation |
|---|---|
| Query snapshot binding | `isStaleFor` / selection tied to queryText+revision+category |
| Select-all full scope | `completeScope: true` on selectAllQuery |
| Invert gate | Disabled unless `completeScope`; `invert(allMatchingIds)` |
| Cross-kind move reject | `assertMoveKind` Palette ⟂ Background |
| Bulk OperationReport | attempted/succeeded/unchanged/failed + per-item; session-only |
| DOM ≠ selection | Count from id set, not rendered page |

## 2. Stage 6.3 lazy bound

| Item | Status |
|---|---|
| `computeLazyWindow` | VERIFIED unit — bounds page slices |
| True virtualization / IO measurement | **NOT VERIFIED / NOT MEASURED** |

## 3. Matrix

| Substage | Status |
|---|---|
| 6.2 | PARTIAL — host Runtime NOT VERIFIED |
| 6.3 | PARTIAL→improved — window helper; virtualization NOT VERIFIED |
| 6.4/G-07 | Code-level VERIFIED prior |
| 6.5 | Session editor VERIFIED prior |
| 6.6 | **Improved — core selection/bulk contracts unit VERIFIED** |

## 4. Changed paths

- `src/features/selection/selection-model.ts`, `types.ts`
- `src/features/catalogs/lazy-window.ts`
- `src/features/navigation/register-actions.ts`
- `tests/unit/selection-model.test.ts`, `lazy-window.test.ts`

## 5. Residual / stop reason

Host Runtime QA, true list virtualization performance, Stage 6.7 authorization. No further READY Stage 6.6 code-level contracts without Stage 7 durable mutations or device testing.

## 6. Non-claims

Stage 6.7 **not started**. Stage 7 **not started**. Owner acceptance **not assumed**. Runtime **NOT VERIFIED**. Performance **NOT MEASURED**.
