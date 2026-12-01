# ADR-006: Reading View vs Live Preview boundary

**Status:** Accepted  
**Date:** 2026-12-02  

## Decision

Visual model and palette schema are mode-agnostic.  
Two separate adapters will exist in Stage 4:

1. Reading View adapter — operates on post-processed HTML (Markdown post-processor or equivalent official hook).
2. Live Preview adapter — operates via CodeMirror 6 decorations / editor extensions.

The same token-to-style mapping is used; DOM structure differences are handled inside each adapter. Specs never assume identical class names or hierarchy between the two modes.

## Consequences

- Stage 3 documents both modes and requires evidence for each.
- Performance and cleanup contracts apply to both.