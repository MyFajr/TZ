# Semantic → Visual Mapping v1 (30/30)

**Source of truth for IDs and meanings:** Stage 2 approved catalog v1.1  
**Date:** 2026-12-02  
**Coverage:** exactly 30/30

All visual parameters live exclusively in the palette. The Stage-2 semantic registry contains no color, size, or font values. The IDs and meanings below match the approved catalog; do not substitute legacy IDs.

| ID | Group | Approved semantic role | Visual intent / typical token direction |
|---|---|---|---|
| st-le | A — Language, lexicon, phonetics | Studied lexical unit | Distinct vocabulary accent; strong text emphasis |
| st-fo | A — Language, lexicon, phonetics | Foreign-language fragment | Distinct language-material text color |
| st-lt | A — Language, lexicon, phonetics | Letter, grapheme, or letter combination | High-visibility orthographic accent |
| st-so | A — Language, lexicon, phonetics | Sound or phonetic phenomenon | Phonetic/articulation accent |
| st-pr | A — Language, lexicon, phonetics | Pronunciation and phonetic transcription | IPA/pronunciation accent |
| st-tr | A — Language, lexicon, phonetics | Translation | Translation text accent |
| st-te | B — Terms, meaning, emphasis | Term | Terminology accent |
| st-mi | B — Terms, meaning, emphasis | Meaning and nuance | Meaning/interpretation accent |
| st-de | B — Terms, meaning, emphasis | Definition | Clear definition styling |
| st-fa | B — Terms, meaning, emphasis | Factual statement | Factual emphasis |
| st-im | B — Terms, meaning, emphasis | Critical information | Strong attention emphasis, not an error warning |
| st-no | B — Terms, meaning, emphasis | Note | Secondary/muted note styling |
| st-ac | B — Terms, meaning, emphasis | Semantic emphasis | High-visibility accent for a key fragment |
| st-qt | B — Terms, meaning, emphasis | Quoted fragment | Quote-specific accent |
| st-ar | C — Grammar and language forms | Article and related form | Article-specific grammar accent |
| st-ct | C — Grammar and language forms | Grammatical category | Grammar-category accent |
| st-pe | C — Grammar and language forms | Personal pronoun and its form | Pronoun-specific accent |
| st-ri | C — Grammar and language forms | Rule or regularity | Rule/grammar principle accent |
| st-co | D — Structure, relations, data | Comparison and contrast | Comparison accent |
| st-sc | D — Structure, relations, data | Schema or structural model | Structural/model accent |
| st-ca | D — Structure, relations, data | Classification of objects | Classification/category accent |
| st-nu | D — Structure, relations, data | Numeric value or data | Numeric accent |
| st-da | D — Structure, relations, data | Date and time | Temporal accent |
| st-ex | E — Learning, practice, feedback | Example | Example accent |
| st-wa | E — Learning, practice, feedback | Warning and typical mistake | Warning/error-prevention accent |
| st-qu | E — Learning, practice, feedback | Question | Question/prompt accent |
| st-td | E — Learning, practice, feedback | Task or learning action | Task/action accent |
| st-rs | E — Learning, practice, feedback | Result or answer | Result/answer accent |
| st-ev | E — Learning, practice, feedback | Evaluation or checking criterion | Evaluation/feedback accent |
| st-su | E — Learning, practice, feedback | Final conclusion and summary | Summary/conclusion accent |

## Rules

- Use the approved Stage-2 definitions and exclusions when deciding whether a fragment receives an ID.
- Prefer the most specific role; do not assign multiple IDs merely to intensify appearance.
- st-qt is a semantic quoted fragment; Markdown blockquote is a structural element.
- Headings, code, tables, lists, links, and standard Obsidian Callouts are structural slots, not additional semantic IDs.
- The old IDs st-df, st-sy, st-ph, st-gr, and st-an are not part of the current catalog and must not appear in valid palettes or implementation contracts.
- Exact colors remain palette-specific. Contrast is checked against the paired independent Background object.
- Unknown IDs must be rejected by palette validation; they must never be silently remapped.