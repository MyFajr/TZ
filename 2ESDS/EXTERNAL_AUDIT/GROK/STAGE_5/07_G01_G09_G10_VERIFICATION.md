# 07 — G-01 / G-09 / G-10 Deep Verification

**Date:** 2026-12-03  
**Stage 4 code:** `ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec`

## G-01 — Independent Palette / Background

### Documentation
| Location | Statement |
|---|---|
| 07 § decisions table | Independent apply/unapply ACCEPTED 2026-12-03 |
| 07 apply contract | optional branches; null ≠ empty object |
| 05 editors | Separate palette vs background editors; no cross controls |
| 08 | G-01 RESOLVED |
| CURRENT_CONTEXT (package era) | G-01 recorded |

### Stage 4 code
| API | Behavior |
|---|---|
| `StylingController.activate(palette, background)` | joint initial session |
| `setPalette(data)` | requires existing background data; rebuilds via `replacePalette` |
| `setBackground(data)` | requires existing palette data; rebuilds via `replaceBackground` |
| Validators/engines | separate modules `palette/*` and `background/*` |

### Verdict
**Consistent.** Design requires independence; Stage 4 already supports independent replacement after initial activate.  
**Gap (implementation Stage 6):** UI must expose unapply-one-side without clearing the other; contracts say so — no Stage 4 public `unapplyPalette-only` helper name, but replace with null branch must be defined in Stage 6 against session model.

**Does not violate** immutability of 30 IDs or schema separation.

---

## G-09 — Trash Action alias

### Documentation
| Source | Canonical | Alias | Single handler |
|---|---|---|---|
| SPEC §25.1.3 + G-09 note | `action.trash.open` | `action.library.open.trash` | Yes |
| 06_COMPONENTS | placement + alias metadata row | yes | yes |
| 06_ACTION_RECORDS | both IDs retained | yes | mapping note |
| 08 | RESOLVED | | Stage 6 tests required |

### ID set presence
Both IDs ∈ 121 set (verified in 06_ACTION_ID_FULL_DIFF).

### Verdict
**Document-consistent.** No competing “two handlers” language found.  
**Stage 6 proof still required:** alias resolution before dispatch; no second Obsidian command registration; no separate telemetry.

---

## G-10 — Repository ports / adapters

### Documentation (07 §10 / §10.1)
- Typed repository ports for palette/background/category
- Composition-root selects adapter
- In-memory: **dev/test only**, same contract suite
- Production writes **gated until Stage 7 acceptance**
- **No silent fallback** from storage failure to volatile success
- ACCEPTED owner 2026-12-03

### Stage 4 code
- **No** repository ports implementation in tree (inventory correct)
- Composition root today: `plugin.ts` constructs `StylingController` only

### Verdict
**Design-consistent; not implemented (correct for Stage 5).**  
Risk R-02 from first audit remains: signatures in design docs could tempt early writes — mitigated only by process/capability flags in Stage 6.

---

## Cross-check: conflicts between G-01/09/10 and Stage 5 UI

| Risk | Found? |
|---|---|
| Merged palette+background editor | No |
| Dual trash commands as separate product actions | No (alias only) |
| Stage 5 requiring durable library CRUD | No — availability Stage 7 for write-heavy actions |
| In-memory as production path | Explicitly forbidden |

**No contradiction requiring owner to reopen G-01/G-09/G-10.**
