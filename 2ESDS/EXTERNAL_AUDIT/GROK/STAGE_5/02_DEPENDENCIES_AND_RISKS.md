# Stage 5 — Dependencies, Adjacent Risks, Mitigations

**Auditor:** Grok  
**Date:** 2026-12-03

## 1. External dependencies

| Dependency | Status | Impact on Stage 5 | Risk if ignored |
|---|---|---|---|
| Parent `STAGE_5_7_UX_UI_PRODUCT_SPEC.md` | DRAFT / PROPOSED | Source of 121 Action IDs and many product rules | Silent drift if SPEC changes without re-projection of 5.6/5.6A |
| CURRENT_CONTEXT.md | Living | Gate status, G-decisions | Stale inventory pins |
| ADR-001 modular monolith | Accepted | Layering guidance | Low |
| ADR-002 markup | PROPOSED | Blocks parser/CM6 semantic UI | Scope creep into source editor |
| Stage 4 HEAD `ebe4123` | CI green; Runtime QA NOT VERIFIED | Apply/preview must call existing engines | UI that bypasses validators/engines |
| Owner decisions G-01, G-09, G-10 | Accepted (per 5.8 / context) | Binding for Stage 6 design | Re-opening causes rework |

## 2. Adjacent risks (beyond explicit gaps)

### R-01 — Action ID projection drift (P1)
**Risk:** Markdown tables in 5.6/5.6A diverge from SPEC §25.1.  
**Mitigation:** Declare SPEC §25.1 single source of truth; add Stage 6 codegen or CI check that counts/names match; Stage 5 acceptance should not “freeze” wrong projections.  
**Check:** Diff ID sets between SPEC and 5.6A after each SPEC edit.

### R-02 — Early persistence implementation (P1)
**Risk:** Presence of repository port signatures in 5.7 tempts Stage 6 production writes.  
**Mitigation:** G-10 capability gate; composition root refuses write adapter in production builds until Stage 7 acceptance; tests use in-memory only.  
**Check:** No `data.json` or vault write APIs reachable from UI commands in Stage 6 builds.

### R-03 — Shared StyleSession vs per-adapter layer caps (P2)
**Risk:** Reading View maxBackgroundLayers=8 vs Live Preview reported 6 with one session — visual apply parity confusion.  
**Mitigation:** Promote to named decision (suggested G-11): either unify caps or document per-surface clipping rules in apply path.  
**Check:** Contract test: same Background plan clipped deterministically per surface.

### R-04 — Library scale on Android (P1)
**Risk:** Grid of many previews may rasterize/offscreen too much work.  
**Mitigation:** Stage 6 requires virtualization, thumbnail budgets, cancelable preview generation; 5.4 should list these as mandatory implementation constraints (qualitative today).  
**Check:** Performance spike with N=500 fixtures on mid-tier Android.

### R-05 — Preview sandbox vs user notes (P0 if violated later)
**Risk:** Preview or apply accidentally mutates open user markdown.  
**Mitigation:** Flow + contract invariant: preview uses neutral sandbox; apply only through styling session APIs; never write note body from Stage 5–6 UI.  
**Check:** Integration test: note file mtime/hash unchanged after preview/apply/unapply.

### R-06 — Concurrent operations / double submit (P2)
**Risk:** Mobile lag → double activate of destructive or apply actions.  
**Mitigation:** Operation ID + in-flight guard already in 5.7/5.8 (A5); ensure every destructive Action ID profile includes it.  
**Check:** Rapid double-tap test matrix in Stage 6.

### R-07 — Category type escape (P1)
**Risk:** UI allows moving Palette item into Background category or dual-type views.  
**Mitigation:** Typed repositories and IA rules; enforce at use-case layer not only UI disablement.  
**Check:** Contract tests reject cross-type move/create.

### R-08 — Unknown / future Action IDs (P2)
**Risk:** Forward compatibility if SPEC adds IDs.  
**Mitigation:** Registry ignores unknown IDs at runtime with diagnostic; UI never shows unregistered commands.  
**Check:** Fixture with extra ID does not crash.

### R-09 — Documentation vs code divergence after Stage 6 starts (P1)
**Risk:** Classic drift.  
**Mitigation:** Traceability matrix in 5.8 maintained; Stage 6 PR template requires Action ID + contract references.  
**Check:** Periodic audit job (manual or script) sampling commands.

### R-10 — Stage 4 Runtime QA still open (P1 for product, not Stage 5 doc)
**Risk:** Building rich UI on apply path not proven in Obsidian Desktop/Android.  
**Mitigation:** Do not treat Stage 5 accept as substitute for Stage 4 Runtime QA; sequence owner work: Stage 4 RV QA ∥ Stage 5 design accept.  
**Check:** Stage 4 T1–T11 evidence recorded in CURRENT_CONTEXT as VERIFIED.

## 3. Extensibility questions

| Question | Package answer | Residual gap |
|---|---|---|
| More categories / items | Query/pagination contracts; virtualization implied | Numeric budgets weak |
| New component types | Component inventory is design-local; ports are typed per domain | No generic “plugin widget” system (OK for now) |
| Extend without breaking contracts | Versioning section in 5.7 | Need explicit semver policy for exported backup format (Stage 7) |
| ID conflicts | Canonical SPEC registry | Need enforcement tooling |
| Duplicate actions | G-09 pattern generalizes to alias map | Document alias registry as first-class table |
| Unknown data | Error taxonomy + skip partial import | Stage 7 details |
| Test without real storage | G-10 in-memory test adapter | Must remain non-production |
| Partial failures | Per-item results, unknown outcome | Ensure UI always shows report surface (wireframed) |

## 4. What was not risk-audited

- Actual SVG visual quality / pixel layout on devices  
- Legal/privacy of export packages  
- Exact Obsidian API stability across versions beyond notes in 5.7  
- i18n completeness beyond message key patterns  
