# 04 Semantic Tagging System

## Conceptual Overview

Semantic tagging converts raw text mentions into controlled, reusable domain tags.

This is the heart of the platform.

The uploaded source describes the base model:
- controlled vocabulary builder
- tag suggestion engine
- human approval interface
- persistent tag storage
- structured output dataset fileciteturn1file0L15-L21

This document expands that into a multi-layer tagging architecture.

## Tagging Goals

1. Normalize inconsistent sensory language.
2. Distinguish canonical tags from raw extracted phrases.
3. Support machine suggestion without uncontrolled vocabulary drift.
4. Capture confidence, evidence, and provenance.
5. Allow human review before ontology changes.

## Tag Types

### Entity tags
- brand
- factory
- country
- publication
- author
- wrapper
- binder
- filler
- format

### Sensory tags
- flavor
- flavor family
- strength
- body
- texture
- finish quality

### System tags
- extraction confidence
- source type
- review style
- requires human review
- unresolved entity

## Schema Example

```yaml
cigar_name: El Güegüense Robusto
brand: Foundation Cigar Company
factory: Tabacos Valle de Jalapa S.A.
country: Nicaragua
wrapper: San Andrés Maduro
binder:
  - Nicaraguan
filler:
  - Nicaraguan Condega
  - Nicaraguan Estelí
strength: medium-full
format: robusto
flavors:
  - cocoa
  - black pepper
  - leather
rating: 92
review_source: halfwheel
```

## Tagging Layers

### Layer 1: exact-match tagging
Use canonical matches and synonyms from controlled vocabularies.

### Layer 2: pattern-based tagging
Use phrase patterns like:
- “wrapper is”
- “notes of”
- “produced at”
- “made at”
- “strength is”

### Layer 3: context-aware inference
Infer tags from sentence context and nearby entities.

Example:
- “dark chocolate and espresso” may map to `cocoa` and `coffee`
- “Mexican San Andrés wrapper” maps to wrapper role plus origin

### Layer 4: cross-document reinforcement
If multiple trusted sources confirm the same tag, confidence increases.

### Layer 5: human approval
Low-confidence or novel suggestions go to review.

## Tag Evidence Model

Each assigned tag should store:
- canonical tag ID
- matched surface form
- extraction method
- confidence
- source document ID
- text span reference
- reviewer status

## Example Tag Assignment Record

```yaml
subject_id: cigar:example
tag_id: flavor:cocoa
surface_form: dark chocolate
method: synonym_map
confidence: 0.88
source_document_id: ocrdoc:001
source_span:
  start: 482
  end: 496
review_status: auto_accepted
```

## Tagging Workflow

```text
raw text
  -> candidate phrases
  -> entity match attempt
  -> vocabulary lookup
  -> confidence scoring
  -> accepted tag OR review queue
```

## Review Categories

- auto-accept
- review-required
- reject
- merge-into-existing-tag
- create-proposed-term

## Pseudocode

```text
## load vocabulary version and synonym maps
## tokenize normalized text into candidate phrases
## identify candidate entity mentions and candidate flavor phrases
## attempt exact canonical match first
## attempt synonym and alias match second
## apply context patterns to classify role of matched terms
## assign confidence scores based on method, source quality, and context density
## create tag assignment records with provenance and text-span evidence
## auto-accept tags above threshold and within stable vocabularies
## route ambiguous, conflicting, or novel tags to human review
## persist approved tags separately from raw phrase evidence
## record rejected suggestions so the same bad inference is not repeated blindly
```

## Design Rationale

Tagging must not collapse raw evidence and canonical meaning into one field.

Bad systems do this:
- raw text phrase becomes permanent tag immediately

Good systems do this:
- raw text phrase is evidence
- canonical tag is a controlled semantic object
- mapping between them is stored and reviewable

## Assumptions

- Early versions should prefer precision over recall.
- Flavor vocabularies must be conservative.
- Source-specific phrase habits will create systematic noise.
- Rating extraction is easier than flavor inference.

## Edge Cases

- “Chocolate” could mean cocoa flavor or a named cigar line.
- “Corojo” may describe seed type, wrapper, or blend marketing language.
- “Maduro” can be wrapper style, not flavor.
- “Spice” is too broad unless context indicates specific pepper or baking notes.

## Future Extensions

- embedding-assisted candidate generation
- reviewer-specific approval workflows
- contextual negation detection
- sensory intensity scoring
