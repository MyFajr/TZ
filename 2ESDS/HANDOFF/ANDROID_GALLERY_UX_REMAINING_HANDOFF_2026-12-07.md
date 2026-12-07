# Handoff — Gallery UX remaining

**HEAD:** `feature/android-gallery-ux` @ `cd04c7e6f1d7c36ee515d73c12ac68a38e3c9b0e`

## Done recently
- CI lint fix (zip-container)
- Albums grid, bulk bar, density large, large preview
- 568 tests green locally

## Next concrete code tasks
1. Category CRUD dialogs (rename/delete with object fate) in `main-view-renderer.ts` + actions already in `register-actions.ts`.
2. Preference persistence for catalog view state.
3. Background layer preview via `buildScopedStylesheet` / background engine.

## Do not
- Force-push, merge to delivery, claim Android PASS without device.
