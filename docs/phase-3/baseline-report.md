# Phase 3 Baseline Report (Sub-stage 3.0)

**Date:** 2026-12-02  
**Executor:** Grok

## 1. Repository state

| Item | Value |
|------|-------|
| TZ docs/phase-3-visual-system-spec | 95ce4cee0a3f06ae4df622f69728ea414752b09a |
| TZ main HEAD | 9217941dd6ee3bb472609df7b4c68b34e35a2231 |
| 2esds HEAD | cede595549bf617fd1ea77ed744bc0f9dcbffa33 |

## 2. Stage status

- Stage 1: Accepted (foundation, modular monolith, CI gate).
- Stage 2: Accepted and closed by owner. Semantic registry (30 classes), API, validator, combination matrix present. No visual fields in registry. Theme-invariance decision recorded (ADR-002 / owner decision).
- Stage 3: In progress — pure architecture & specification work.

## 3. Authoritative sources

1. `2ESDS_ТЗ_Этап_3_Архитектура_палитр_и_визуальная_модель.md` (main Stage 3 TZ)
2. Operational supplement (autonomous execution)
3. Product specification v1.1 (semantic + visual contract)
4. Stage 2 acceptance documents and ADR-002
5. 2esds `docs/architecture/overview.md`, `AGENTS.md`
6. Official Obsidian / CodeMirror 6 / Mermaid docs (for compatibility evidence)

## 4. Non-negotiable constraints (locked)

- 30 semantic classes only; IDs and groups immutable.
- No new semantic IDs for headings, code, Mermaid, tables, Callouts.
- Fixed palette appearance (no Light/Dark auto, no theme-derived colors).
- Four color layers for note background.
- 32 decorative user Callouts excluded forever.
- Tables: no per-cell / per-row / per-column background fills.
- Plugin never rewrites Markdown or assigns classes.
- CSS must be scoped; ordinary notes unaffected.
- Android is a first-class target.
- Stage 3 produces contracts + fixtures + ADR; Stage 4 implements the engine.

## 5. Traceability seed

See `traceability-matrix.md` (updated continuously through 3.9).

## 6. Gate 3.0 result

**PASS** — No unresolved conflicts that block design work. Stage 2 remains closed.