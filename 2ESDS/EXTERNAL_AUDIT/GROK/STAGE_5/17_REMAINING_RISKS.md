# 17 — Remaining risks (after deep verification)

**Date:** 2026-12-03

| ID | Risk | Severity | Mitigation status |
|---|---|---|---|
| R-ID-DRIFT | Future SPEC vs 06_* divergence | P2 process | Snapshot equal; need SoT + optional CI |
| R-EARLY-WRITE | Stage6 production writes before Stage7 | P1 | G-10 text; needs capability flag in code later |
| R-G11 | RV/LP layer parity | P2 | Owner decision open |
| R-ANDROID-SCALE | Large library without virtualization | P1 | Entry criteria in 13/14 |
| R-NOTE-MUTATE | Preview/apply touches user notes | P0 if occurs | Design forbids; Runtime proof missing |
| R-STAGE4-QA | Apply path not device-verified | P1 | Stage4 RV QA backlog |
| R-ADR002 | Scope creep into parser/CM6 | P1 | Explicit block remains |
| R-TRACE | Screen↔Action links manual | P3 | Acceptable for design phase |

No new P0 **documentation defect** found beyond sequencing/runtime proofs.
