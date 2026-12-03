# 10 — Proposed Patches (documentation only)

**Date:** 2026-12-03  
**Rule:** These are **proposals**. Do not apply to `main` / Stage 5 canonical files without owner approval.  
**No plugin code patches.**

## Patch A — README SoT + 5.6/5.6A (P1 process / P3 clarity)

**File:** `2ESDS/STAGE_5/README.md`  
**Intent:** Declare SPEC §25.1 SoT; clarify 5.6 vs 5.6A.

```diff
--- a/2ESDS/STAGE_5/README.md
+++ b/2ESDS/STAGE_5/README.md
@@ - index table -
 | 5.6 | [Компоненты и команды](06_COMPONENTS_COMMANDS.md) | ... |
-| 5.6A | [Поэлементные записи Action ID](06_ACTION_RECORDS.md) | ... |
+| 5.6A | [Поэлементные записи Action ID](06_ACTION_RECORDS.md) | Same sub-stage as 5.6; second artifact (per-action records) |
+
+### Source of truth for Action IDs
+
+- **Normative:** `STAGE_5_7_UX_UI_PRODUCT_SPEC.md` §25.1.3 command registry.
+- `06_COMPONENTS_COMMANDS.md` and `06_ACTION_RECORDS.md` are **review projections**.
+- Stage 5 artifacts must not mint, rename, or delete Action IDs.
+- Snapshot check (2026-12-03): 121 unique IDs; SPEC ≡ Records ≡ Components placement rows.
```

**Verify:** README review; no ID table changes.

## Patch B — Elevate layer cap OPEN to G-11 stub (P2)

**File:** `2ESDS/STAGE_5/08_COMPLETENESS_AUDIT.md`  
**Intent:** Replace narrative OPEN with decision ID pointing at audit `08_G11_LAYER_CAP_DECISION.md`.

```diff
- OPEN. Source shows plugin composition with maxBackgroundLayers=8 and Live Preview capability reports 6...
+ **G-11 (OWNER DECISION OPEN):** maxBackgroundLayers Reading View controller=8 vs Live Preview capabilities=6
+ (Stage4 HEAD ebe4123). Options A/B/C/D and tests: EXTERNAL_AUDIT/GROK/STAGE_5/08_G11_LAYER_CAP_DECISION.md.
+ Do not assume visual parity until decided.
```

**Verify:** 08 mentions G-11; no code change.

## Patch C — Preview non-mutation invariant in flows (P2)

**File:** `2ESDS/STAGE_5/03_USER_FLOWS.md` (header or global invariants section)

```diff
+ ## Global invariants
+ - Preview uses a neutral sandbox note model only.
+ - Preview, apply, and unapply must not modify user markdown files or front matter.
+ - Apply goes through styling session / engines only (Stage 4 path).
```

**Verify:** Text search for invariant; aligns with 5.5 S15 and 5.7.

## Patch D — Query page size defaults (P2 proposal values)

**File:** `2ESDS/STAGE_5/07_INTERACTION_DATA_CONTRACTS.md` § query/pagination

```diff
+ Default pageSize: 50 (library grid/list).
+ Max pageSize: 100 on Compact/Android; 200 on Expanded.
+ Server/use-case must clamp; UI cannot request above max.
```

**Values are PROPOSED** — OWNER may change numbers.

**Verify:** Contract section renders; Stage6 tests clamp.

## Explicitly NOT patched here
- Parent SPEC §25.1 body (no ID changes needed — sets already match)
- Stage 4 TypeScript
- CURRENT_CONTEXT (owner updates after decisions)
