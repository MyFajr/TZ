# Desktop runtime checklist

**Environment**  
- OS:  
- Obsidian version:  
- Plugin SHA: `48550143d09699f2059ad5811e64d21862952cc6`  
- Tester:  
- Date:  

| # | Step | Expected | Result | Notes |
|---|---|---|---|---|
| D1 | Enable plugin; open command “Open library shell” | ItemView opens once | | |
| D2 | Open second time | Reuses existing leaf (no duplicate stack) | | |
| D3 | Open Palette library | Palette items only | | |
| D4 | Open Background library | Background items only | | |
| D5 | Search / sort / density / layout | List updates; page resets on query/sort | | |
| D6 | Open item → details | Focused item shown; mark recent | | |
| D7 | Categories → pick category | Filtered library | | |
| D8 | Selection mode → select all / invert / clear | Counts match query snapshot | | |
| D9 | Palette editor: set role colors (30 roles) | Validation messages; no Background fields | | |
| D10 | Background editor: base color + layers | No Palette roles | | |
| D11 | Dirty draft Back | Stay warning (safe default) | | |
| D12 | Discard / exit | Draft closed; no vault write | | |
| D13 | Apply palette / background preview | Session only; notes unchanged | | |
| D14 | Unload plugin | No leftover UI/errors in console | | |
| D15 | Icons (`data-esds-icon`) | Icons render via Obsidian setIcon where wired | | |

**Desktop overall:** ☐ PASS ☐ FAIL ☐ BLOCKED  
