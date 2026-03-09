# 07 Entity Extraction

## Conceptual Overview

Entity extraction identifies mentions of domain objects in normalized text and maps them to canonical entities when possible.

This stage is not the same as semantic tagging.

Difference:
- entity extraction finds “Foundation Cigar Company”
- semantic tagging maps “dark chocolate” to `flavor:cocoa`

## Extraction Targets

### High-priority entities
- Cigar
- Brand
- Factory
- Country
- Wrapper
- Binder
- Filler
- Publication
- Author

### Supporting entities
- Vitola
- Region
- Rating
- Release year
- Price

## Extraction Modes

### Exact lexicon lookup
Use canonical names and aliases.

### Pattern extraction
Examples:
- “made at [Factory]”
- “from [Brand]”
- “wrapper: [term]”
- “reviewed by [Author]”

### Structural extraction
Use document cues:
- bylines
- review headers
- spec boxes
- rating panels

### Contextual resolution
Resolve whether “Corojo” is wrapper or generic tobacco mention based on nearby context.

## Entity Resolution

Resolution tiers:
1. exact canonical match
2. alias match
3. normalized string match
4. context-supported weak match
5. unresolved candidate

## Example Candidate Record

```yaml
candidate_id: cand:00021
entity_type: Factory
surface_form: TABSA
normalized_form: tabsa
resolved_entity_id: factory:tabacos-valle-de-jalapa-s-a
resolution_method: alias
confidence: 0.93
document_id: ocrdoc:0031
span:
  start: 128
  end: 133
```

## Header vs Body Extraction

Headers often carry structured truth:
- cigar name
- brand
- rating
- author
- date

Body text often carries descriptive evidence:
- flavor notes
- strength observations
- factory mentions

Extraction should treat them differently.

## Disambiguation Rules

Examples:
- “Corona” may be a format, a brand word, or noise from magazine layout.
- “Maduro” may be wrapper style or marketing phrase.
- “Nicaragua” may be origin, production country, or filler origin.

## Example Entity Flow

```text
normalized text
  -> candidate phrase windows
  -> classify likely entity type
  -> attempt resolution
  -> emit resolved entity OR unresolved candidate
```

## Pseudocode

```text
## load canonical entity dictionaries and alias indexes
## segment normalized text into structural blocks such as title, spec box, and body paragraphs
## scan high-confidence structural zones first for product, brand, author, and rating entities
## scan body text for additional producer, material, and geography entities
## normalize candidate strings before matching
## attempt exact and alias resolution against canonical entity stores
## use contextual role rules to disambiguate tobacco and geography mentions
## assign confidence based on match type, location in document, and local context
## emit resolved entity records with provenance
## emit unresolved candidate records for review when confidence is insufficient
## prevent duplicate candidate emission for repeated mentions in the same local span
```

## Assumptions

- Canonical brand and cigar alias lists improve rapidly over time.
- Spec-box extraction is more reliable than prose extraction.
- Some entity types should be conservative, especially factories.

## Edge Cases

- One article reviews multiple cigars.
- OCR splits brand names across lines.
- Magazine page headers are mistaken for content.
- Abbreviations like “DR” mean Dominican Republic, not doctor.

## Future Extensions

- layout-aware extraction
- machine-learned NER
- co-reference resolution
- author profile enrichment
