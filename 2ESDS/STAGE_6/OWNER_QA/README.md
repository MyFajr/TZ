# Stage 6.7 — Owner-run QA pack

**Purpose:** host-dependent Desktop / Android / accessibility / performance checks that cannot be completed in the Grok CI environment.  
**Code branch:** `MyFajr/2esds:feature/stage-6-7-integration-qa`  
**Code HEAD:** `48550143d09699f2059ad5811e64d21862952cc6`  
**CI:** https://github.com/MyFajr/2esds/actions/runs/47338805490 (SUCCESS)  
**Build:** `npm run check` → 145 tests PASS on that SHA  

## How to use

1. Install the plugin build from the branch HEAD into a **test vault** (not production notes).
2. Record Obsidian version, OS, device model, and plugin SHA in each checklist.
3. Execute Desktop and Android packs separately; do not merge results.
4. Attach logs/screenshots only from the test vault; no personal notes.

## Files

| File | Scope |
|---|---|
| [DESKTOP_RUNTIME_CHECKLIST.md](./DESKTOP_RUNTIME_CHECKLIST.md) | Obsidian Desktop |
| [ANDROID_RUNTIME_CHECKLIST.md](./ANDROID_RUNTIME_CHECKLIST.md) | Obsidian Android |
| [ACCESSIBILITY_CHECKLIST.md](./ACCESSIBILITY_CHECKLIST.md) | Keyboard / TalkBack / focus |
| [PERFORMANCE_PROTOCOL.md](./PERFORMANCE_PROTOCOL.md) | Measurement methodology |

## Status legend

- **PASS** — observed as specified  
- **FAIL** — defect with steps to reproduce  
- **BLOCKED** — cannot run (missing build/device)  
- **N/A** — not applicable on this platform

## Evidence integrity

Before running:

1. Confirm installed `main.js` / plugin build matches SHA `48550143d09699f2059ad5811e64d21862952cc6` (or record the actual installed SHA if different — results then apply only to that SHA).
2. Use an empty or disposable test vault.
3. Do not paste personal note content into results.

Host-independent automated evidence remains CI #154 / 145 tests on the same SHA.
