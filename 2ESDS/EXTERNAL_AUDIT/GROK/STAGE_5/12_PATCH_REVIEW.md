# 12 — Review of Proposed Patches A–D

**Date:** 2026-12-03  
**Base:** patches in `10_PROPOSED_PATCHES.md` @ deep-verification branch  
**Sources:** STAGE_5 README, 03, 07, 08; no canonical files modified

## Patch A — README SoT + 5.6/5.6A

| Criterion | Assessment |
|---|---|
| Correctness | **Sound.** Matches verified 121≡121≡121 and normative SPEC §25.1.3 |
| Side effects | None on contracts; reduces future drift |
| Conflicts | None with G-09 (alias still two IDs in registry) |
| Owner needed? | Approval to edit README only |
| Recommendation | **Apply** when owner opens Stage 5 doc polish |

## Patch B — G-11 stub in 08

| Criterion | Assessment |
|---|---|
| Correctness | **Sound.** Code @ ebe4123: plugin.ts=8, live-preview-adapter.ts=6 |
| Side effects | Does not change runtime until Stage 4/6 code follows decision |
| Conflicts | None with G-01/G-10 |
| Owner needed? | **Yes — G-11 option choice** before marking RESOLVED |
| Recommendation | Apply stub text now; resolve after owner picks A/B/C/D |

## Patch C — Preview non-mutation invariant in 03

| Criterion | Assessment |
|---|---|
| Correctness | Aligns with 05 S15 and 07 apply/preview intent |
| Side effects | Strengthens Stage 6 test obligation |
| Conflicts | None |
| Recommendation | **Apply** |

## Patch D — pageSize defaults in 07

| Criterion | Assessment |
|---|---|
| Correctness | Numbers (50 / 100 / 200) are **PROPOSED heuristics**, not measured |
| Side effects | Becomes contract if accepted — Stage 6 must clamp |
| Android | Max 100 on Compact is plausible; still needs device spike |
| Recommendation | Apply only with **OWNER DECISION** on numbers, or mark explicitly “draft defaults pending spike” |

## Consistency check across patches
A+B+C are independent. D depends on owner appetite for numeric defaults in design phase. No patch requires SPEC §25.1 ID edits.
