# 15 — Traceability matrix (subset, evidence-based)

**Date:** 2026-12-03  
**Method:** spot-check linkage Screen → Flow/Contract → Action ID presence in 121 set

| Screen (05) | Primary actions (examples) | In 121 set? | Contract anchor |
|---|---|---|---|
| S01 Palette Library | `action.library.open.palette`, search/sort/filter/view | Yes | 07 query |
| S02 Background Library | `action.library.open.background` | Yes | 07 query typed |
| S05/S06 Details | apply/unapply object actions | Yes (`action.palette.apply` / `action.background.apply` family — see full list in 06) | 07 §6 |
| S13 Palette Editor | save/cancel draft | Yes | 07 §5 |
| S14 Background Editor | save/cancel; layer constraints | Yes | 07 §5 + Stage4 validators |
| S15 Preview | preview nav/apply/close | Yes | 07 §6; non-mutate user notes |
| S17 Delete | trash/permanent separation | Yes; Stage7 availability flags | 07 destructive |
| S18–S20 Import/Export/Backup | import/export/backup actions | Yes; Stage7 | 07 §11 |

## 08 checklist sampling
| Item | Design coverage doc | Residual |
|---|---|---|
| A1 non-modal nav | 03, 05 | device UX |
| A5 in-flight guard | 07 §9 | implementation |
| B1 trash vs permanent | 03, 06 | Stage7 |
| E2 121 IDs | 06, SPEC | **verified equal** |
| G-01/09/10 | 07, 08 | Stage6 proofs |

## Gaps in traceability tooling
No machine-readable link table Screen→Action[] in repo — MD prose only. Recommendation: Stage 6 generates from registry; not blocking design accept.
