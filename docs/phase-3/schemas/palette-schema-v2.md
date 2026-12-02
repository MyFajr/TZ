# Palette Schema v2.0

**Status:** Accepted for Stage 3 Extension  
**Schema version:** `2.0`  
**Type:** `esds-palette`  
**Date:** 2026-12-02  
**Supersedes:** Palette Schema v1.0 (embedded background removed)

## 1. Purpose

Describes visual appearance of content inside an ESDS note. Does **not** describe the note canvas background.

## 2. Top-level structure

```json
{
  "schemaVersion": "2.0",
  "type": "esds-palette",
  "id": "string (stable machine id)",
  "name": "string",
  "description": "string?",
  "author": "string?",
  "paletteVersion": "string (semver of this design)",
  "metadata": { },
  "typography": { },
  "surfaces": { },
  "borders": { },
  "spacing": { },
  "semanticRoles": { },
  "structural": { },
  "code": { },
  "mermaid": { },
  "callouts": { },
  "paletteEffects": { },
  "accessibility": { }
}
```

### Forbidden fields (MUST NOT appear)

- `background`
- `background.layers`
- `backgroundId`
- any field that makes the palette depend on a concrete background object

## 3. Color representation

Allowed:
- `#RRGGBB` / `#RRGGBBAA`
- `rgba(r,g,b,a)` with numeric channels
- internal token reference `"$token.path"` resolved inside the same palette

Forbidden:
- arbitrary CSS colour functions
- `var(--obsidian-*)` or any theme CSS variable
- raw CSS fragments

## 4. semanticRoles

Exactly the 30 Stage-2 semantic class IDs. No new IDs. Each role maps to colour / weight / size tokens as defined in semantic-visual-mapping-v1.md and token-dictionary.md.

## 5. callouts

Only standard Obsidian Callout types already approved in Stage 3. No 32 decorative user Callouts.

## 6. structural / tables

Tables remain without cell, row or column background fills (Stage 3 invariant).

## 7. Validation rules

- Unknown major schemaVersion → reject
- Unknown optional fields of compatible minor → ignore with warning
- Presence of any forbidden background-related field → reject (or migrate via migration tool)
- All colours must pass contrast rules against the *paired* background (checked at composition time, not inside the palette alone)

## 8. Migration from v1.0

Legacy palettes that contain `background` MUST be processed by the migrator:
1. Extract `background` into a new standalone `esds-background` object.
2. Remove the field from the palette.
3. Raise schemaVersion to 2.0.
4. Preserve original id / name where possible; assign new background id.
