# ADR-003: Palette independence and theme invariance

**Status:** Accepted  
**Date:** 2026-12-02  
**Context:** Owner decision (Stage 2) forbids Light/Dark pairs and any automatic adaptation of palette colors to Obsidian or OS theme.

## Decision

Every palette is a fixed, complete visual design system. Its colors, surfaces, typography and effects do not change when the user switches Obsidian theme or system appearance. Theme switching is used only as a verification test that the palette remains unchanged.

## Consequences

- No `light`/`dark` variants inside a single palette file.
- No reading of `--background-primary` or similar Obsidian variables for palette values.
- CSS variables of the palette are set with absolute values.
- Contrast is calculated against the palette’s own background layers.
- Stage 4 renderer must enforce isolation so that theme CSS cannot override ESDS variables unintentionally.