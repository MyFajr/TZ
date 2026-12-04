# Performance measurement protocol

Do **not** invent budgets. Record measurements; propose thresholds for owner approval.

## Conditions to record

- Device / OS / Obsidian version  
- Plugin SHA: `48550143d09699f2059ad5811e64d21862952cc6`  
- Library size (fixture count)  
- Cold vs warm start  
- Sample count (≥3 recommended)

## Interactions to time (user-visible)

| Metric | How | Sample values | Notes |
|---|---|---|---|
| Initial catalog open | Stopwatch / DevTools | | |
| Search response | Type query → stable list | | |
| Sort / density / layout switch | Toggle → stable list | | |
| Page next/prev | | | |
| Details open | | | |
| Editor open (30 roles) | | | |
| Memory after 10 open/close cycles | Task manager / Android profiler | | |

## Decision on virtualization

If scrolling/jank is acceptable on target devices with current paging, document “virtualization not required yet”.  
If not, open a follow-up with measurements before implementing heavier virtualization.

**Performance overall:** ☐ MEASURED ☐ NOT MEASURED ☐ BLOCKED  
