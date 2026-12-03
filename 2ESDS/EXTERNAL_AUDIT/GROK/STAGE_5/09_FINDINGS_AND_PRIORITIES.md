# 09 — First-Audit Findings: Re-verification Status

**Date:** 2026-12-03

| First-audit ID | Prior priority | Re-verification | New status |
|---|---|---|---|
| P1-S02 SoT hierarchy | P1 | Still valid as **process** control; **data** currently identical 121/121 | **KEEP P1 process** / data defect **CLOSED** |
| P1-C01 registry drift | P1 | Full diff: SPEC=Records=Components | **DOWNGRADE** residual process P2; current equality **VERIFIED** |
| P1-R01 early writes | P1 | G-10 text strong; no code writes | **KEEP P1** (sequencing) |
| P1-R04 Android virtualization | P1 | Still no numeric budgets in 5.4 | **KEEP P1** as Stage6 entry criterion |
| P1-R07 cross-type reject | P1 | Contracts typed; need use-case tests later | **KEEP P1** Stage6 |
| P1-R10 Stage4 QA tracking | P1 | Still NOT VERIFIED | **KEEP P1** |
| P0-SEQ preview mutates notes | P0 seq | Design forbids; no runtime proof | **KEEP** sequencing |
| P2-S01 baseline pin | P2 | Still optional useful | KEEP |
| P2 layer 8 vs 6 | P2 | **Code-confirmed** | **KEEP** → formalize **G-11** |
| P2-IA01 routes vs states | P2 | Confirmed ambiguity in “21 screens” | KEEP |
| P2-F01 flow invariant | P2 | Still stronger in 5.5 than 5.3 | KEEP |
| P2-V01 numeric perf | P2 | Confirmed qualitative only | KEEP |
| P2-W02 focus order | P2 | Confirmed | KEEP |
| P2-C02 non-code component IDs | P2 | Still advisory | KEEP |
| P2-R02 page size | P2 | Confirmed missing defaults | KEEP |
| P3 items | P3 | Unchanged cosmetic | KEEP |

## New findings from deep pass

| ID | Priority | Finding |
|---|---|---|
| N-01 | P2 | First-audit fear of 108 vs 121 was **parser artifact**; fixed by pipe-column parse — document methodology in Action ID diff |
| N-02 | P1 | Claiming “121 checked against canonical spec” in 5.8 is **now empirically supported** for this snapshot; still need CI/process for future |
| N-03 | P2 | `livePreviewCapabilities()` independent of controller capabilities object — architectural seam for G-11 |

## Sub-stages needing no change
5.7 core G-decisions, 5.8 honesty about non-acceptance, 5.1 inventory of missing UI — **confirmed solid**.
