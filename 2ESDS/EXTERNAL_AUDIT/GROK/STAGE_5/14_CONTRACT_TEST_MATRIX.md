# 14 — Contract test matrix (design → future Stage 6 tests)

**Date:** 2026-12-03  
**Nature:** mapping only — tests not implemented here

| Contract area | Source | Suggested Stage 6 tests | Adapter |
|---|---|---|---|
| Library query/pagination | 07 §8 | clamp pageSize; stable sort; scope isolation palette vs background | in-memory |
| Favorite/Recent | 07 §4/7 | typed refs only; no cross-type | in-memory |
| Editor draft/validate/save | 07 §5 | expectedRevision conflict; invalid draft not persisted | in-memory |
| Apply/Unapply independent | 07 §6 + G-01 | unapply palette keeps background; null branch not empty object | session facade over Stage4 controller |
| Category CRUD disposition | 07 §7 | delete requires disposition plan | in-memory |
| Operation lifecycle | 07 §9 | double-submit same operationId; unknown outcome | fake clock |
| Error taxonomy | 07 §12 | no success on storage failure | fault injection |
| G-09 alias | SPEC + 06 | `library.open.trash` → same handler as `trash.open`; one registration | command registry unit |
| G-10 gating | 07 §10.1 | production build rejects write adapter; test adapter no vault/`data.json` | build flavor |
| Structural CSS / tables | Stage4 + 05 preview | stylesheet has no td/th background fills | unit (exists partially) |
| Layer cap G-11 | Stage4 capabilities | dropped layers listed in diagnostics per surface | unit |

## Priority for first Stage 6 vertical slice
1. G-01 apply/unapply  
2. G-10 read-only library list via in-memory  
3. G-09 dispatcher  
4. Query clamp + empty/error UI states  

Write paths and import/export remain **Stage 7 gated**.
