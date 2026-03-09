# 11 Website Architecture

## Conceptual Overview

The website is the human-facing projection of the knowledge graph.

It should not expose raw pipeline artifacts directly.

Instead, it should publish stable page models built from canonical entities and graph relationships.

## Website Goals

- make cigar knowledge explorable
- surface relationships clearly
- support both browsing and direct lookup
- explain why pages and recommendations exist
- tolerate partial data gracefully

## Page Types

### Core pages
- Home
- Cigar detail
- Brand detail
- Factory detail
- Tobacco detail
- Flavor detail
- Review detail
- Publication detail
- Search results
- Explore graph

### Index pages
- All cigars
- All brands
- All factories
- All flavors
- All reviews

### Utility pages
- About the taxonomy
- Vocabulary glossary
- Data provenance
- Methodology

## Page Payload Design

Each page should be generated from a normalized payload model.

Example cigar page payload:
```yaml
page_type: cigar_detail
entity_id: cigar:foundation-el-guense-robusto
title: El Güegüense Robusto
summary:
  brand: Foundation Cigar Company
  factory: Tabacos Valle de Jalapa S.A.
  wrapper: San Andrés Maduro
  strength: medium-full
flavor_profile:
  primary:
    - cocoa
    - black pepper
  secondary:
    - leather
reviews:
  - review:001
related_cigars:
  - cigar:002
  - cigar:003
sources:
  - source:111
```

## Component Model

Cigar detail page components:
- title block
- blend card
- flavor profile card
- relationship card
- review excerpts
- related cigars
- provenance section

## Search and Browse UX

### Search
- canonical entity lookup
- free-text search
- synonym expansion
- highlighted why-match explanation

### Browse
- facet sidebar
- sort controls
- result explanations
- graph pivots

## URL Structure

- `/cigars/{slug}`
- `/brands/{slug}`
- `/factories/{slug}`
- `/tobaccos/{slug}`
- `/flavors/{slug}`
- `/reviews/{slug}`
- `/publications/{slug}`
- `/explore`

## Render Strategy

Preferred architecture:
- precomputed page payloads
- static or hybrid rendering
- graph/API access for interactive exploration
- cacheable facet indexes

## Graph UI Principles

Do not dump raw node-edge blobs.

Show:
- immediate relationships
- meaningful clusters
- human-readable edge labels
- explanation text

## Pseudocode

```text
## define canonical page types and payload contracts
## project graph entities into page-ready summary objects
## compute local relationship neighborhoods for each detail page
## generate facet indexes and result-count metadata for browse pages
## generate related-entity blocks using transparent graph heuristics
## attach provenance and confidence labels where data may be uncertain
## suppress raw internal pipeline fields from public page payloads
## define URL and slug rules independently from storage identifiers
## publish glossary and methodology pages so the site explains its own semantics
```

## Assumptions

- Most pages should load from precomputed payloads.
- Only advanced exploration needs live graph traversal.
- Provenance should be visible but unobtrusive.

## Edge Cases

- cigar with sparse metadata
- flavor page with only one cigar
- factory with disputed location
- duplicate slugs after entity merge

## Future Extensions

- user accounts and collections
- tasting journals
- comparison views
- graph visualization canvas
