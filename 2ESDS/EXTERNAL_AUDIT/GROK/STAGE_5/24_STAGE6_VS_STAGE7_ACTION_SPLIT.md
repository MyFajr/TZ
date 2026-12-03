# 24 — Stage 6 vs Stage 7 action split (registry scope column)

**Date:** 2026-12-03  
**Method:** classify SPEC §25.1.3 rows by presence of “Stage 6” / “Stage 7” in scope cell text.

## Approximate line classification
(Based on scope cell strings; some rows say “Stage 6–7”)

| Class | ~Rows (observed) | Meaning for implementation gating |
|---|---:|---|
| Stage 6 emphasis | ~71 lines mentioning Stage 6 without Stage 7 in same heuristic pass | UI navigation, view state, editors validation UX, selection |
| Stage 7 emphasis | ~50 lines mentioning Stage 7 | Trash durability, import/export/backup, activity log, some persistence-backed favorites |
| Note | Heuristic counts from earlier parse were mutually exclusive buckets; treat as **order-of-magnitude**, not formal policy engine |

## Design consistency
- 06 availability fields mark Stage 7 actions hidden until acceptance — consistent with G-10 write gate.
- S18–S20 wireframes labeled Stage 7 future wizards — consistent.

## Risk
If a Stage 6 build accidentally registers Stage 7 commands as enabled, users may see dead-ends. **Mitigation:** capability map in command registry (Stage 6) keyed by stage flags — already implied by 5.6A availability column.

## Verdict
Split is **intentionally present** in design; no contradiction with G-10 found. Exact automated classifier for “Stage 6–7” dual tags can be improved later (P3 tooling).
