# Task 30 — Evidence Matrix

| Requirement / finding | Canonical contract | Source path / symbol | Test / scenario | Exact command + EXIT + counts | Code SHA | CI URL + SHA | Status | Residual / next step |
|---|---|---|---|---|---|---|---|---|
| Task 29 branch parity | Task 30 §4 | NOT VERIFIED | NOT RUN | NOT RUN | — | — | NOT VERIFIED | Batch 0 |
| Task 29 CI exact SHA | Task 30 §4 | GitHub Actions | NOT RUN | — | — | — | NOT VERIFIED | Batch 0 |
| CURRENT_CONTEXT branch consistency | Task 30 §4, §8 | GitHub files | NOT RUN | — | — | — | NOT VERIFIED | Compare default vs work branch |
| Pagination behavior | Product spec | Catalog query + renderer | Existing 10,000-item test | Re-run required | `a8bd83bc...` (reported) | Task 29 CI (reported) | NOT VERIFIED | Independent review |
| Viewport virtualization | Product spec / Stage 6 audit | Renderer / lazy-window | Scroll offset + DOM bound | Depends on owner option | — | — | OPEN | Owner decision A/B/C |
| Desktop/Android host QA | Task 29 §13 | Real Obsidian host | Not available in automated harness | — | — | — | NOT VERIFIED | Deferred; no mock substitution |
| Performance / heap | Task 29 §13 | Real device | Not available | — | — | — | NOT MEASURED | Requires real device |

Append rows only with evidence. Do not mark CLOSED based only on a handler, file, test name, or report claim.
