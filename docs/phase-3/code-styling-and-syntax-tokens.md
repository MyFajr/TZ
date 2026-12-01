# Code Styling & Syntax Token Taxonomy

## Principles

- Do not implement a custom language parser.
- Prefer Obsidian / CodeMirror 6 built-in highlighting.
- Reading View and Live Preview may differ in available tokens; document actual support.
- Fallback: plain code colors if a token is unavailable. Content must never be hidden.

## Slots

### Inline code
- Distinct background, text color, optional border/radius.
- Must not break line-height or wrapping.
- Works inside headings, lists, tables, Callouts.

### Fenced / indented code blocks
- Surface, padding, radius, font, line-height.
- Long-line horizontal scroll (never expand page width).
- Language label (if present in DOM) styled consistently.
- Empty and very long blocks handled.

## Syntax token roles (language-agnostic)

Required minimum set:
- default / plain
- comment
- keyword
- string
- number
- boolean / null
- function
- method
- variable / identifier
- property / attribute
- type / class / interface
- operator
- punctuation
- tag
- attribute-value
- regexp
- macro / decorator
- invalid / error

Additional roles may be added if the platform exposes them; absence is never an error.

## Mandatory languages for verification
Python, JavaScript, TypeScript, HTML, CSS, JSON, YAML, Bash/Shell, SQL, Markdown.

## Security & performance
- Never execute note content.
- Never fetch language packs from network.
- No per-keystroke heavy work beyond what CodeMirror already does.