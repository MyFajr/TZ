# ADR-004: Four-layer background model

**Status:** Superseded  
**Date:** 2026-12-02 (original)  
**Superseded by:** ADR-007 (Independent Palette/Background Systems) and ADR-009 (Runtime Budget)

## Original Context (historical)

Product requirement: palette identity must be visible primarily through the note background. A single flat color is often insufficient. The model therefore supported one to four background layers. Android performance and a reliable fallback were mandatory.

## Original Decision (historical)

Palette schema exposed an ordered array `background.layers` of length 1–4 inclusive. Restricted types: solid | linear-gradient | radial-gradient | soft-spot. Renderer composited back-to-front. Required `fallback` solid colour.

## Why superseded

Owner-directed Stage 3 Extension (2026-12-02) removes the artificial 1–4 schema hard limit and splits background out of palette. Complexity is now controlled by an adaptive runtime budget and an extensible Effect Registry. Retaining a schema maximum of four would contradict the new architecture.

This document is retained for history only. New designs MUST follow ADR-007, ADR-008 and ADR-009.
