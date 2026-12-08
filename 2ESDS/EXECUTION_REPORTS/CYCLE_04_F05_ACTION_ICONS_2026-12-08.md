# Cycle 04 — F05 Action icon rendering

**HEAD:** `8ec9573` on `feature/android-gallery-ux`

## Done

- `createButton` now renders an icon span (`aria-hidden`) + label span when `iconKey` is supplied.
- Uses host `obsidian.setIcon` via dynamic require; silent fallback when host module is absent.
- Accessible name / label always present; icon is never the sole accessible name.
- Unit tests (happy-dom) cover icon + label and label-only cases.

## Residual

- Verify every iconKey used by the 121 visual records against the minimum supported Obsidian version.
- Wire icon rendering into any remaining non-createButton entry points (menus, ribbon, overflow) if they still ignore metadata.
