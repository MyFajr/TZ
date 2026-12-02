# POC Report (Sub-stage 3.7)

**Environment note:** This execution environment does not host a full Obsidian Desktop or Android instance. Results below are therefore **design-time / documentation evidence** plus architectural analysis. Real-device verification is marked NOT VERIFIED and must be performed by the owner or Stage 4 implementer.

| POC | Question | Planned method | Result | Notes |
|-----|----------|----------------|--------|-------|
| POC-1 | CSS scope + theme invariance | Test note with `--esds-*` vars vs ordinary note; toggle themes | DESIGN PASS | Isolation and absolute values specified; runtime confirmation pending |
| POC-2 | Reading View hooks | Official Markdown post-processor | DESIGN PASS | Contract defined; implementation Stage 4 |
| POC-3 | Live Preview / CodeMirror 6 | Editor extensions / decorations | DESIGN PASS | Boundary documented in ADR-006 |
| POC-4 | Mermaid styling without replacement | CSS on built-in SVG output | DESIGN PASS / PARTIAL | Safe CSS-only approach chosen; full visual range may be limited by Mermaid inline styles |
| POC-5 | Standard Callouts | Style built-in types + nested content | DESIGN PASS | Mapping complete |
| POC-6 | Palette schema validation | JSON fixtures (valid + negative) | PASS (static) | Fixtures provided; pure validation logic can be unit-tested in Stage 4 |

## Compatibility matrix (high level)

| Concern | Desktop | Android | Notes |
|---------|---------|---------|-------|
| Theme invariance | Spec complete | Spec complete | Runtime NOT VERIFIED here |
| Narrow viewport / overflow | Spec complete | Spec complete | Tables, code, Mermaid |
| Four-layer background (superseded by ADR-007/009) | Historical | Replaced by independent Background + runtime budget | See ADR-009 |
| CodeMirror decorations | Spec complete | Spec complete | |
| Mermaid SVG styling | Spec complete | Spec complete | Possible specificity limits |

## Known limitations recorded for Stage 4

- Real Obsidian version + Mermaid version must be pinned and re-verified.
- Some Mermaid visual properties may be unreachable via CSS alone.
- Android real-device performance of multi-layer backgrounds needs measurement.