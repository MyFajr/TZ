# Stage 4 Handoff — Extension Notes

**Date:** 2026-12-02  
**From:** Stage 3 Extension (Palette / Background / Effects Builder)

## What Stage 4 must implement

1. **Two independent applicators**
   - Palette applicator (content colours, typography, 30 roles, callouts, code, structural slots).
   - Background applicator (canvas only).

2. **Shared Effect Engine**
   - Registry of providers (`esds.core` + future providers).
   - Structured descriptor → safe CSS emitter.
   - No raw CSS from data, no network, no eval.

3. **Runtime budget**
   - Device-class budgets (Desktop vs Android).
   - Deterministic simplification by `priority`.
   - Always-available fallback that preserves contrast with the active palette.

4. **Migration**
   - On import of legacy Palette Schema v1.0: extract embedded background into a standalone `esds-background`, raise palette to v2.0.

5. **Invariants that must not be broken**
   - Exactly 30 semantic IDs.
   - No theme dependency.
   - No cell/row/column table fills.
   - No 32 decorative Callouts.
   - No modification of Markdown / YAML / frontmatter.

## What Stage 4 must NOT do

- Re-introduce background inside palette schema.
- Hard-code a maximum of 4 layers in the schema.
- Treat Mesh/Aurora/etc. as new CSS primitives instead of compositions.
- Start from the superseded ADR-004 model.

## Evidence package

See `acceptance-checklist-extension.md` (PBE-01…PBE-25) and the schemas/ADRs/fixtures in this folder tree.
