# 13 Future Extensions

## Conceptual Overview

The first version should stay disciplined.

This file defines what comes later so the architecture can leave clean extension points without contaminating v1.

## Planned Extension Areas

### 1. Multilingual ingestion
Support Spanish-language factory and brand materials, then additional languages.

### 2. Layout-aware OCR
Use page structure, tables, and caption detection to improve extraction quality.

### 3. Machine-assisted ontology growth
Use embedding models to propose synonym merges and new flavor clusters.

### 4. Reviewer taste graphs
Model reviewers as sensory actors with recurring preferences and lexical habits.

### 5. Temporal graph modeling
Track changes over time:
- brand ownership
- production factory
- blend composition
- packaging and release changes

### 6. Community curation
Allow trusted users to suggest corrections, merges, and tags.

### 7. Inventory and retail overlays
Connect product availability, price history, and stock metadata.

### 8. Recommendation intelligence
Move from rules-based similarity to hybrid graph + vector retrieval.

### 9. Comparative analytics
Enable:
- brand flavor signatures
- factory output profiles
- country-level flavor clustering
- wrapper trend analysis

### 10. Research and citation layer
Support source ranking, claim comparison, and citation-weighted fact confidence.

## Architectural Extension Points

Leave clean boundaries for:
- alternative OCR engines
- alternate graph DB projections
- vocabulary version upgrades
- additional entity classes
- model-assisted extraction layers
- public API access

## Example Future Entity Classes

- Retailer
- PricePoint
- HumidorStorageProfile
- Pairing
- Event
- Award
- Blender

## Example Future Relationship Types

- `SOLD_BY`
- `PAIRS_WITH`
- `BLENDED_BY`
- `RELEASED_IN`
- `WON_AWARD`
- `SIMILAR_TO`

## Pseudocode

```text
## preserve stage boundaries so advanced models can replace simple heuristics later
## preserve vocabulary versioning so ontology growth remains auditable
## preserve provenance so future confidence models can re-score existing facts
## preserve canonical identifiers so graph migrations do not break website URLs
## preserve page payload contracts so website redesigns do not require ontology rewrites
## define extension hooks for temporal facts, user curation, and recommendation engines
## prevent speculative future features from weakening the first stable architecture
```

## Assumptions

- The project will evolve from rule-based rigor toward selective model assistance.
- Temporal modeling becomes necessary once the corpus grows.
- Community and human review will remain necessary even with better inference.

## Edge Cases

- future models produce incompatible tag semantics
- external data feeds conflict with approved canonical facts
- user-contributed tags create noise pressure

## Future Extensions Summary

The correct strategy is not “make it intelligent immediately.”
The correct strategy is:
- make it structured
- make it inspectable
- make it reproducible
- then make it smarter
