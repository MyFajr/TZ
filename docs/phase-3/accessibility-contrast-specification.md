# Accessibility & Contrast Specification

## Baseline

WCAG 2.2 Level AA:
- Normal text ≥ 4.5 : 1
- Large text (≥ 18 pt / 14 pt bold) ≥ 3 : 1
- UI components & graphical objects ≥ 3 : 1 where meaningful

## Mandatory contrast pairs

- primary text / note background
- secondary text / note background
- muted text / note background
- heading / note background
- text on each surface role (block, code, callout, …)
- inline code text / inline code surface
- each syntax token / code block surface
- Callout title & body / Callout surface (per type)
- Mermaid node text / node fill
- Mermaid edge labels / diagram background
- link text / surrounding background
- table header & body text / table area

## Additional requirements

- Information must not rely on color alone.
- Sufficient text size and line-height.
- Long words / URLs wrap or scroll safely.
- `prefers-reduced-motion` respected if any motion is introduced.
- Theme invariance: switching Obsidian/OS theme does not alter palette colors or break contrast.
- High-contrast OS modes: palette remains usable; documented limitations allowed if absolute colors conflict with OS forcing.

## Test data

Representative palettes (see fixtures) must ship with a computed contrast matrix for the pairs above. Failures require either redesign or an explicit, justified exception.