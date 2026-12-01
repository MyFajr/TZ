# ADR-005: CSS namespace and scoping strategy

**Status:** Accepted  
**Date:** 2026-12-02  

## Decision

All ESDS visual tokens that become CSS custom properties use the prefix `--esds-`.  
Examples: `--esds-bg-layer-0`, `--esds-text-primary`, `--esds-surface-block`, `--esds-code-keyword`.

Application scope is limited to containers explicitly marked as ESDS-managed (exact selector and activation logic belong to Stage 4). Global selectors that affect non-ESDS notes are forbidden.

`!important` is allowed only with documented conflict justification.

## Consequences

- Clear separation from Obsidian core variables and user themes/snippets.
- Stage 4 must implement clean set/remove of the variable set on palette change and plugin unload.