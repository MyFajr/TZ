# Android runtime checklist

**Environment**  
- Device / API level:  
- Obsidian Android version:  
- Plugin SHA: `48550143d09699f2059ad5811e64d21862952cc6`  
- Tester:  
- Date:  

| # | Step | Expected | Result | Notes |
|---|---|---|---|---|
| A1 | Install/enable plugin; open library shell | View opens; usable on phone width | | |
| A2 | Palette vs Background libraries | Strict separation | | |
| A3 | Scroll catalog; page next/prev | Stable; no crash | | |
| A4 | Search and empty state | Empty message when no matches | | |
| A5 | Open details / editor | Fields usable; soft keyboard OK | | |
| A6 | Selection mode bulk actions | Toolbar reachable; counts correct | | |
| A7 | Dirty editor back | Stay default | | |
| A8 | Plugin unload/reload | Clean | | |
| A9 | Touch targets | Comfortable hit area (~48dp product target) | | |
| A10 | Select-all / invert / clear | Same selection rules as Desktop | | |
| A11 | Stage 7 import action | Blocked/warning; no write | | |

**Android overall:** ☐ PASS ☐ FAIL ☐ BLOCKED  
