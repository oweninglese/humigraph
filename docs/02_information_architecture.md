# 02 Information Architecture

## Conceptual Overview

Information architecture is the structural layer that determines how users and systems organize, navigate, classify, and retrieve cigar knowledge.

This system requires both:
- hierarchical taxonomy
- faceted classification

Taxonomy answers: “what kind of thing is this?”
Facets answer: “which attributes can I filter by?”

A good cigar website cannot rely on one tree. Cigars are inherently cross-cutting:
- by brand
- by factory
- by wrapper
- by country
- by flavor
- by strength
- by format
- by publication
- by author

## IA Objectives

1. Make complex cigar relationships navigable.
2. Support both novice browsing and expert filtering.
3. Expose graph relationships without overwhelming users.
4. Keep page URLs and content contracts stable.
5. Support ingestion and retrieval using the same canonical structure.

## Content Domains

### Primary content domains
- Cigars
- Brands
- Factories
- Tobaccos
- Flavors
- Reviews
- Publications
- People

### Supporting domains
- Countries
- Regions
- Vitolas / formats
- Strength profiles
- Body profiles
- Ratings
- Source documents

## Hierarchical Taxonomy

```text
Cigar Knowledge System
├── Products
│   └── Cigars
├── Producers
│   ├── Brands
│   └── Factories
├── Materials
│   ├── Wrappers
│   ├── Binders
│   └── Fillers
├── Sensory
│   ├── Flavor Families
│   ├── Flavor Notes
│   ├── Strength
│   └── Body
├── Documents
│   ├── Reviews
│   ├── Publications
│   └── Source Files
└── Geography
    ├── Countries
    └── Regions
```

## Faceted Classification

Core facets for cigar exploration:
- Brand
- Factory
- Country of brand
- Country of production
- Wrapper origin
- Wrapper type
- Binder origin
- Filler origin
- Strength
- Body
- Format / vitola
- Flavor notes
- Flavor families
- Publication
- Author
- Rating bucket
- Release status
- Price band
- Review count

## Navigation Model

### Global navigation
- Cigars
- Brands
- Factories
- Tobaccos
- Flavors
- Reviews
- Explore Graph

### Local page navigation
On a cigar page:
- Overview
- Blend
- Factory
- Flavor profile
- Reviews
- Related cigars
- Graph neighborhood
- Sources

### Exploratory navigation
- “More like this”
- “Shared wrapper”
- “Same factory”
- “Same flavor cluster”
- “Same country and strength band”

## Metadata Standards

Each content object requires:
- canonical ID
- display label
- slug
- entity type
- source provenance
- confidence / verification status
- created_at / updated_at
- vocabulary version
- graph version
- display summary

## Page Contracts

### Cigar page
Must include:
- canonical cigar entity
- brand
- factory if known
- blend composition
- flavor tags
- review summary
- graph links
- source citations

### Factory page
Must include:
- location
- brands produced
- cigars produced
- related countries and tobaccos

### Flavor page
Must include:
- canonical flavor definition
- synonyms
- related flavors
- cigars tagged with that flavor

## ASCII IA Diagram

```text
[Home]
  |
  +-- [Cigars] ---- facets ----> [Filtered Cigar Results]
  |         |
  |         +--> [Cigar Detail]
  |
  +-- [Brands] ----> [Brand Detail] ----> [Brand's Cigars]
  |
  +-- [Factories] -> [Factory Detail] -> [Produced Cigars]
  |
  +-- [Flavors] ----> [Flavor Family] -> [Flavor Detail]
  |
  +-- [Reviews] ----> [Publication] --> [Review Detail]
  |
  +-- [Explore Graph] -> [Relationship View]
```

## Example Navigation Scenarios

### Scenario A
User starts with “San Andrés wrapper”
→ filters by wrapper
→ narrows by cocoa
→ narrows by medium-full
→ opens cigar detail
→ explores same factory

### Scenario B
User starts on a factory page
→ sees all produced cigars
→ views shared flavor clusters
→ branches to all brands using that factory

## Step-by-Step Pseudocode

```text
## define top-level content domains for the site
## define entity page types and collection page types
## define global navigation items from stable content domains
## define facetable attributes for each primary entity type
## define local navigation sections for each entity page
## define canonical URL patterns for each content object
## define metadata minimums required for every published page
## define how graph relationships appear in human-facing navigation
## define cross-links between taxonomy pages and facet pages
## define empty-state behavior for sparse entities
## define pagination, sorting, and filtering contracts
## define how unresolved or low-confidence data is suppressed or labeled
```

## Design Assumptions

- Users will arrive through both browsing and search.
- Most users understand brands and wrappers before factories.
- Flavor browsing needs hierarchy because flavor vocabularies explode quickly.
- Review pages are supporting objects, not the top-level center of the system.

## Edge Cases

- A cigar has no known factory.
- A flavor is inferred from one review only.
- A page has enough metadata for publication but not enough for a full blend card.
- One brand produces under multiple factories across time.

## Future Extensions

- map-based geography navigation
- timeline navigation
- compare mode for cigars and factories
- personalized flavor profile journeys
