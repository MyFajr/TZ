# Expected progressive simplification — low Android budget

**Fixture under test:** `valid-complex-budget-composition.json` (`bg-complex-budget-demo`)  
**Policy:** ADR-009 — drop lowest `priority` first; never drop the mandatory fallback path; preserve contrast with the active palette.

## Assumed low-end budget (illustrative)

- Max painted layers after simplification: **3** (including base solid)
- Preferred capabilities on low profile: `solid`, `radial` (simple), no conic, no soft-light/overlay

## Deterministic drop order (by ascending priority)

| priority | layer id           | action on low budget      |
|---------:|--------------------|---------------------------|
| 40       | decorative-ribbon  | DROP                      |
| 60       | conic-accent       | DROP                      |
| 80       | linear-beam        | DROP                      |
| 350      | radial-b           | KEEP (if budget allows 3) |
| 400      | radial-a           | KEEP                      |
| 1000     | base               | KEEP (always)             |

## Expected rendered set on low budget

1. `base` (solid `#050810`)
2. `radial-a`
3. `radial-b`  
(or, if budget is even tighter: only `base` + `radial-a`)

**Fallback solid** (`#050810`) remains the ultimate safety net if capability detection rejects all gradient layers.

## What must NOT happen

- Layers must not be dropped in random order.
- Text contrast against the simplified canvas must still meet the palette pair rules.
- Unknown or unsupported blend modes must not leave the canvas blank; fall back toward solid.
