# 13 — Android / resource readiness (design-level)

**Date:** 2026-12-03  
**Not performed:** device Runtime QA, frame timing, memory profiling

## What Stage 5 already specifies
- Compact navigation and 48dp touch targets (`04_VISUAL_SYSTEM`)
- Window size classes orientation (link to Android docs in 04)
- Performance section warns against inventing unverified budgets (`07` import/export note; `04` NOT VERIFIED OLED)
- G-10 forbids treating in-memory as persisted success
- Layer budget exists in Stage 4 render plan (clip by maxBackgroundLayers)

## Gaps for Android implementation (Stage 6 entry criteria)

| ID | Gap | Why it matters | Suggested evidence later |
|---|---|---|---|
| AND-01 | No list/grid **virtualization** mandate with threshold N | Large libraries on low RAM | Spike N=500 cards |
| AND-02 | No **preview generation** cancelation/budget | Apply/preview jank | Cancel token in use-case |
| AND-03 | Layer cap RV 8 vs LP 6 (G-11) | Inconsistent cost | Owner decision + tests |
| AND-04 | pageSize defaults unfixed | Over-fetch | Patch D or spike |
| AND-05 | Image/cover decode limits not specified | Category covers D9 | Max decode size |
| AND-06 | Stage 4 Desktop/Android Runtime QA still open | Apply path unproven on device | Stage 4 T1–T11 |

## Safe conclusions
Design does **not** require loading entire vault notes for library UI.  
Design **does** require typed library queries — implementors must not scan all markdown as product of Stage 5.

## Non-claims
This file does **not** certify Android performance PASS.
