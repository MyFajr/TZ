# Phase 3 Traceability Matrix

**Last updated:** 2026-12-02 (end of 3.9)

| Req ID | Requirement (summary) | Source | Sub-stage | Artifact | Verification |
|--------|-----------------------|--------|-----------|----------|--------------|
| R-SEM-01 | Exactly 30 semantic classes, immutable IDs/groups | Product v1.1, Stage 2 | 3.0/3.4 | semantic-visual-mapping-v1.md | Coverage 30/30 table |
| R-SEM-02 | No visual data inside semantic registry | Product v1.1, Stage 2 | 3.2/3.4 | architecture-visual-system.md | Explicit separation |
| R-VIS-01 | Palette is complete independent design system | Stage 3 TZ §4 | 3.3 | palette-schema-v1.md | Schema completeness |
| R-VIS-02 | Fixed appearance independent of Obsidian/OS theme | Owner decision, ADR-002 | 3.2/3.6 | ADR-003, accessibility-contrast-specification.md | Theme-invariance test plan |
| R-BG-01 | Four color layers for background | Operational supplement + Stage 3 TZ | 3.3/3.6 | background-and-effects-constraints.md, palette-schema | Layer model + fallback |
| R-CODE-01 | Separate slots for inline / fenced / indented code | Stage 3 TZ §9 | 3.5 | code-styling-and-syntax-tokens.md | Slot definitions |
| R-CODE-02 | Language-agnostic syntax token roles + fallback | Stage 3 TZ §10 | 3.5 | code-styling-and-syntax-tokens.md | Token taxonomy |
| R-MER-01 | Style only built-in Mermaid renderer output | Stage 3 TZ §11 | 3.5 | mermaid-styling-contract.md | Boundary rules |
| R-CAL-01 | Only standard Obsidian Callouts | Stage 3 TZ §12 | 3.5 | callout-mapping.md | Type list + aliases |
| R-TAB-01 | No cell/row/column background fills | Stage 3 TZ §2.6 | 3.5 | structural-slots-specification.md | Explicit prohibition |
| R-A11Y-01 | WCAG 2.2 AA contrast baseline | Stage 3 TZ §14 | 3.6 | accessibility-contrast-specification.md | Contrast pairs matrix |
| R-AND-01 | Android first-class (narrow viewport, performance) | Product + Stage 3 | 3.6/3.7 | accessibility + poc-report | Rules + limitation note |
| R-CSS-01 | Scoped / namespaced CSS, no leakage | Stage 3 TZ §15 | 3.2 | ADR-005 | Namespace `--esds-*` |
| R-ENG-01 | Clear contract for Stage 4 renderer | Stage 3 TZ §3.8 | 3.8 | stage-4-adapter-contract.md | Input/output/lifecycle |
| R-NO-32 | 32 decorative Callouts excluded | Product v1.1 | all | multiple | Absence checks |
| R-NO-NEW-ID | No artificial semantic IDs for structure | Stage 3 TZ | 3.1/3.4 | mapping docs | Explicit statement |

Full coverage verified at Gate 3.9.