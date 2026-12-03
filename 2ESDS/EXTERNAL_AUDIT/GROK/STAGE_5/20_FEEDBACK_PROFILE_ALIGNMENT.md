# 20 — Feedback profile alignment (SPEC §25.1.2 ↔ registry ↔ 5.6A)

**Date:** 2026-12-03  
**Base HEAD (docs branch at analysis):** post-`f389b02` working tree  

## Method
Parse SPEC §25.1.3 table profile column (last cell) for all 121 actions; compare distribution to `06_ACTION_RECORDS.md` profile tokens.

## Profile vocabulary (SPEC §25.1.2 table)
NAV, READ, VIEW, TOGGLE, EDIT, DESTRUCTIVE, BULK, LONG, IMPORT, EXPORT, CONFLICT, RESTORE, SETTINGS

## Counts (SPEC registry = Records)

| Profile | Count |
|---|---:|
| VIEW | 21 |
| READ | 15 |
| EDIT | 15 |
| NAV | 14 |
| DESTRUCTIVE | 14 |
| TOGGLE | 13 |
| BULK | 8 |
| IMPORT | 5 |
| SETTINGS | 4 |
| EXPORT | 4 |
| LONG | 4 |
| RESTORE | 3 |
| CONFLICT | 1 |
| **Sum** | **121** |

Symmetric difference of profile multisets: **empty**.

## Verdict
**VERIFIED alignment** of feedback profiles between canonical registry and Stage 5 action records for this snapshot. No missing/unknown profile labels on registry rows.

## Residual risk
Prose in flows uses informal shorthand (`action.editor.validate/preview/save`) — not a registry defect; implementers must expand to atomic IDs (see report 21).
