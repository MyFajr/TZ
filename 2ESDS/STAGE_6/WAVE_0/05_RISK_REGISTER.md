# Stage 6 — Wave 0 risk register

| ID | Risk | Likelihood / impact | Mitigation | Evidence / status |
|---|---|---|---|---|
| RSK-01 | UI framework introduced without a measured need, increasing bundle and maintenance cost | Medium / Medium | Keep Vanilla TypeScript + Obsidian API as the primary G-04 candidate; require measured limitation before comparing a framework | G-04 spike source created; automated checks not yet run |
| RSK-02 | ItemView/DOM listeners outlive the view or duplicate after reopen | Medium / High | Component-owned event registration; explicit view close cleanup; repeated open/close lifecycle tests in Stage 6 | Source pattern present in spike; runtime lifecycle not verified |
| RSK-03 | Stage 6 UI bypasses typed contracts and reaches storage/adapters directly | Medium / High | Composition Root, typed ports, Capability Map and architecture checks | Architecture-check design complete; not implemented |
| RSK-04 | Palette and Background become coupled in catalogs, editors, actions or persistence | Medium / High | Separate typed IDs, repositories, use cases, editor state and Apply/Unapply; shared contracts only at explicit boundaries | Stage 4 controller and Stage 6 specification preserve separation |
| RSK-05 | Production persistent writes are accidentally introduced during Stage 6 | Low / Critical | Keep durable writes Stage 7-gated; architecture rule forbids direct UI storage calls | No storage code changed in this checkpoint |
| RSK-06 | P0/P1/P2 priorities drift from the accepted product specification | Medium / High | Use Stage 5 §29.1 as the sole priority source; retain P1/P2 backlog | §29.1 transcribed into the ledger without reprioritization |
| RSK-07 | §36 items are treated as passed because they are documented | Medium / High | Separate SPECIFIED, IMPLEMENTED and VERIFIED states in traceability matrix | All 14 items mapped; implementation remains NOT STARTED |
| RSK-08 | Android/Desktop compatibility or accessibility is claimed without runtime evidence | High / High | Keep device QA deferred and status NOT VERIFIED; no PASS claims | Owner instruction; no device QA performed |
| RSK-09 | Large catalog causes unbounded DOM, memory use or stale async results | Medium / High | Page size 50 initial; centralized policy; bounded rendering; request revision/cancellation; measure before setting budgets | Design requirements exist; performance NOT MEASURED |
| RSK-10 | Action icon/visual records are assumed approved | Medium / Medium | Keep G-07 REVIEW REQUIRED; verify against installed icon set before implementation | No icon catalog changes made |
| RSK-11 | Production parser or CM6 decorations begin before ADR-002 acceptance | Low / Critical | Keep ADR-002 PROPOSED gate explicit in ledger and task scope | No parser/CM6 code added |
| RSK-12 | Stage 4 status documents drift from actual PR head | Medium / Medium | Treat PR #14 metadata as current branch-head source; reconcile stale report during a separately authorized docs pass | PR #14 reports HEAD ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec; docs/phase-4/acceptance-report.md still states a279c641ad41103ac36ae388f06d90f87683bcd0 |
| RSK-13 | G-04 source spike is mistaken for runtime proof | High / High | Keep G-04 OPEN until post-lint-fix automated evidence exists; runtime/accessibility claims remain deferred | CI #113 typecheck failed (TS1361); CI #114 typecheck passed but lint failed (no-floating-promises and unsupported revealLeaf); fix committed as 6a688f9; no later run; local clone failed DNS resolution |

## Open gates

- G-04 automated typecheck/lint/format/test/build evidence and owner decision.
- G-07 Action icon/visual record review.
- G-08 runtime/accessibility NOT VERIFIED and performance NOT MEASURED.
- ADR-002 PROPOSED.
- Stage 7 NOT STARTED.
- Wave 1 requires a separate owner decision after this checkpoint.
