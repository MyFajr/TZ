# Standard Obsidian Callouts Mapping

## Scope

Only official / built-in Obsidian Callout types and their aliases.  
The 32 decorative user Callouts from the old instruction are permanently excluded.

## Types to support (baseline list; verify against current Obsidian docs)

| Type | Common aliases | Visual intent |
|------|----------------|---------------|
| note | | neutral information |
| abstract / summary | | summary |
| info | | informational |
| todo | | task |
| tip / hint | | helpful tip |
| success / check / done | | positive |
| question / help / faq | | question |
| warning / caution / attention | | warning |
| failure / fail / missing | | negative |
| danger / error | | strong negative |
| bug | | defect |
| example | | example |
| quote / cite | | quotation |

Exact alias resolution follows Obsidian’s current implementation. Unknown type → neutral fallback surface + readable text.

## Styling contract

- Title color, body text color, surface background, optional left accent border.
- Icon / fold state left intact (do not remove or replace Obsidian’s marker unless a safe CSS-only enhancement is proven).
- Nested content (lists, code, tables) must remain readable and inherit correctly.
- No Markdown rewriting.