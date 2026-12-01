# Semantic → Visual Mapping v1 (30/30)

**Source of truth for IDs:** Stage 2 approved catalog v1.1  
**Date:** 2026-12-02  
**Coverage:** 30/30

All visual parameters live exclusively in the palette. Semantic registry contains zero color/size/font fields.

## Mapping table (abbreviated; full details in palette semanticRoles)

| ID | Group | Visual role intent | Typical tokens |
|----|-------|--------------------|----------------|
| st-pr | Pronunciation | Transcription / IPA | text accent, subtle surface |
| st-wa | Warning | Error / common mistake | warning accent + surface |
| st-fo | Foreign | Foreign word/expression | distinct text color |
| st-tr | Translation | Translation | success/secondary accent |
| st-le | Letter | Single letter focus | high-visibility text |
| st-lt | Letter group | Letter combination | related to st-le |
| st-so | Sound | Sound description | warm accent |
| st-mi | Mistake | Explicit mistake | danger accent |
| st-de | Definition | Definition text | primary / secondary |
| st-fa | Fact | Factual statement | neutral emphasis |
| st-ri | Rule | Grammar/rule | strong accent |
| st-im | Important | High priority | strong surface + text |
| st-no | Note | Side note | muted surface |
| st-qu | Question | Question prompt | question accent |
| st-td | Todo / task | Task item | todo accent |
| st-rs | Result | Result / answer | success |
| st-ev | Example | Example | example accent |
| st-su | Summary | Summary block | surface + heading |
| st-co | Context | Contextual info | secondary |
| st-ca | Category | Category label | accent |
| st-sc | Source | Source citation | muted |
| st-nu | Number | Numeric emphasis | number accent |
| st-da | Date | Date/time | date accent |
| st-qt | Quote (semantic) | Quoted material (not Markdown blockquote) | quote style |
| st-ex | Exercise | Exercise prompt | exercise accent |
| st-df | Difficulty | Difficulty marker | level accent |
| st-sy | Synonym | Synonym | related accent |
| st-ph | Phrase | Multi-word phrase | phrase accent |
| st-gr | Grammar | Grammar point | grammar accent |
| st-an | Answer | Answer key | success / result |

**Notes:**
- Exact color values are palette-specific.
- Allowed combinations follow Stage 2 matrix; visual merge rules (e.g. nested surfaces) are defined in palette inheritance.
- Unknown ID → safe fallback to primary text + neutral surface; never crash or hide content.

## Coverage statement

All 30 IDs from the approved catalog are present. No additional IDs introduced. Groups preserved.