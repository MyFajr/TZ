# 32 — Compact owner decision packet (Stage 5 + G-11)

**Date:** 2026-12-03  
**Audience:** owner (and optional ChatGPT cross-review)  
**Does not implement or accept anything by itself**  
**Sources:** `main` STAGE_5 package, CURRENT_CONTEXT v1.1, audit reports 06–08, 16, 27–30  

---

## Decision 1 — Stage 5 design package

**Question:** Accept the canonical Stage 5 design package on `main` (`2ESDS/STAGE_5/**`) as the approved UX/IA/contracts baseline for later Stage 6?

| Option | Meaning |
|---|---|
| **D1-A Accept** | Stage 5 design is approved; Stage 6 still needs **separate explicit** start authorization |
| **D1-B Accept with conditions** | Approve + list required doc patches (see Decision 3) before Stage 6 brief |
| **D1-C Reject / revise** | Name substages or SPEC sections to rework |
| **D1-D Defer** | Leave as READY FOR OWNER REVIEW |

**Facts (not claims of acceptance):**
- Structure + content for 5.1–5.8 + 5.6A + SVGs exist on `main`
- Package status text: ready for review, **not** owner-accepted
- G-01 / G-09 / G-10 documented as owner-accepted (2026-12-03)
- Stage 4 is **OWNER ACCEPTED** with **Runtime QA NOT VERIFIED** (parallel track)
- External audit: Action IDs 121≡121≡121; feedback profiles aligned; semantic 30-ID freeze held

**Recommended recording place after you choose:** `CURRENT_CONTEXT.md` one paragraph + date.

---

## Decision 2 — G-11 maxBackgroundLayers

**Code @ ebe4123:** Reading View / controller capability **8**; Live Preview capabilities **6**; plan builder clips by capability.

| Option | Choice |
|---|---|
| **G11-A** | Unify both surfaces to **8** |
| **G11-B** | Unify both to **6** |
| **G11-C** | Keep split; document per-surface clip + diagnostics (audit default engineering lean) |
| **G11-D** | Other (specify) |
| **G11-E** | Defer to Stage 6 entry criteria; Stage 5 accept allowed with OPEN G-11 |

Details: `08_G11_LAYER_CAP_DECISION.md`, `16_G11_TECHNICAL_DEEP_DIVE.md`.

---

## Decision 3 — Optional documentation patches (audit branch proposals only)

From `10_PROPOSED_PATCHES.md` / `12_PATCH_REVIEW.md` — **not applied**:

| Patch | Topic | Apply? |
|---|---|---|
| A | README SoT for Action IDs + 5.6/5.6A label | Yes / No |
| B | G-11 stub in 5.8 | Yes / No (after D2) |
| C | Preview non-mutation invariant in 5.3 | Yes / No |
| D | pageSize defaults in 5.7 (numbers proposed) | Yes / No / Revise numbers |

Requires **explicit permission** to edit canonical STAGE_5 files.

---

## Decision 4 — What you are **not** deciding here

Unless you write it explicitly, this packet does **not**:
- start Stage 6 or 7  
- merge PR #10 / #14  
- mark Runtime QA VERIFIED  
- accept ADR-002  
- change Semantic IDs, schemas, or code  

---

## Minimal reply template (copy-paste)

```
D1: A / B (conditions: …) / C / D
D2: G11-A / B / C / D / E
D3: A=y/n B=y/n C=y/n D=y/n (or n/a)
Stage 6 start: NOT AUTHORIZED / AUTHORIZED with scope: …
```

---

## After your reply (what Grok will do under protocol 31)

1. Reconcile decisions with CURRENT_CONTEXT (only if you permit context update).  
2. Apply only patches you authorized.  
3. Not start Stage 6 unless you authorize it in plain language.  
4. Keep Runtime QA as NOT VERIFIED until device evidence exists.
