# Stage 5 — Proposed Structure Adjustments

**Status:** PROPOSAL ONLY — do not apply without owner approval  
**Default recommendation:** **Keep the existing 5.1–5.8 package**; apply light documentation deltas only.

## 1. Recommendation summary

| Change | Priority | Required before owner review? |
|---|---|---|
| Add 5.0 Baseline pin section (or appendix in README) | P2 | No |
| Clarify 5.6 vs 5.6A in README | P3 | No |
| Elevate maxBackgroundLayers discrepancy to named decision | P2 | No (can be Stage 6 entry criterion) |
| Add “SoT hierarchy” box (SPEC → projections) | P1 | Desirable |
| Split parent SPEC Stage 5-only extract | P3 | No — large effort |
| New sub-stages beyond 5.8 | — | **Not recommended** |

**No restructuring that renumbers 5.1–5.8 is recommended.** Cost would exceed benefit given current coherence.

## 2. Optional 5.0 Baseline (proposed outline)

If owner wants a pin artifact, add `2ESDS/STAGE_5/00_BASELINE.md`:

- Parent SPEC path + git blob SHA  
- Stage 4 code branch + HEAD  
- CURRENT_CONTEXT SHA at package time  
- Accepted decisions: G-01, G-09, G-10 (and future G-11…)  
- Explicit non-goals: Stage 6 code, Stage 7 writes, ADR-002 parser  

This does **not** replace 5.1 inventory; it freezes references.

## 3. README clarification (proposed)

In `STAGE_5/README.md` index table, present:

| 5.6 | Components & command placement |
| 5.6A | Per-action records (same sub-stage, second artifact) |

Add SoT note:

> Single source of Action IDs: `STAGE_5_7_UX_UI_PRODUCT_SPEC.md` §25.1.  
> Files 06_* are projections for review and must not mint or rename IDs.

## 4. Suggested decision G-11 (layers)

**Question:** Unify `maxBackgroundLayers` for Reading View (8) and Live Preview (6), or keep per-surface clip?

**Options (for owner, not chosen here):**
- A: Unify to 8 for both surfaces  
- B: Unify to 6 for both  
- C: Keep split; document deterministic clip in apply adapter  

Until decided, Stage 6 must not assume parity.

## 5. Out of scope structural ideas (rejected for now)

- Merging 5.6 and 5.6A into one file — would create an unreviewably large document.  
- Moving repository ports out of Stage 5 entirely — would weaken design completeness; current G-10 gating is sufficient.  
- Adding Stage 5 implementation tasks — violates stage boundary.
