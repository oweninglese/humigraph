# 10 Query and Exploration

## Conceptual Overview

The system supports four retrieval modes:

1. faceted browsing
2. graph exploration
3. semantic search
4. recommendation / relatedness

These modes should cooperate rather than compete.

## Query Types

### Faceted browsing
Structured filtering over canonical attributes.

Examples:
- wrapper = San Andrés
- flavor = cocoa
- strength = medium-full
- country = Nicaragua

### Graph exploration
Traverse relationships from a starting entity.

Examples:
- open a factory page
- view all cigars produced there
- pivot to all brands using that factory
- pivot to shared wrapper families

### Semantic search
Query by meaning and canonical expansion.

Examples:
- “sweet dark cigars with pepper”
- system expands to flavor families and strength bands

### Recommendations
Show related cigars using graph similarity.

## Retrieval Strategy

### Faceted layer
Best for precise filtering.

### Graph layer
Best for discovery and relationship explanation.

### Semantic layer
Best for fuzzy user language and synonym expansion.

## Example Queries

### Query A
Find cigars with San Andrés wrappers and cocoa flavor notes.

Resolution path:
- wrapper facet resolves to `tobacco:san-andres`
- cocoa resolves to `flavor:cocoa`
- query intersects cigar nodes linked to both

### Query B
Show all cigars produced at a specific factory.

Resolution path:
- resolve factory name
- traverse `PRODUCED_AT` inverse edge
- sort by brand and cigar name

### Query C
Show flavor clusters across brands.

Resolution path:
- aggregate `HAS_FLAVOR` edges by brand
- cluster by flavor family and frequency

## Recommendation Heuristics

Suggested similarity inputs:
- shared wrapper
- shared factory
- shared flavor family
- shared flavor notes
- shared country
- shared strength band
- shared publication co-occurrence

Example score:
```text
score = 4*shared_wrapper
      + 3*shared_factory
      + 2*shared_flavor_family
      + 1*shared_strength
```

## Query Expansion

User phrase:
- “dark chocolate”

Expansion:
- exact phrase
- synonym map -> `flavor:cocoa`

User phrase:
- “Mexican wrapper”

Expansion:
- possible wrapper origin terms
- prioritize `tobacco:san-andres` when supported

## Result Explanation

Every result set should explain:
- why it matched
- which filters applied
- which relationships support it

This matters. Otherwise graph systems look magical and untrustworthy.

## Pseudocode

```text
## parse the user query into structured filters, graph pivots, and free-text components
## resolve explicit terms against canonical entities and vocabularies
## expand synonyms and related controlled terms conservatively
## execute faceted filtering first when enough structured constraints exist
## execute graph traversal when the query implies relationship exploration
## execute semantic expansion only after exact matches are attempted
## rank results using a transparent scoring model
## attach explanation metadata showing matched facets and relationships
## compute related cigar recommendations from graph neighborhood overlap
## return sparse but trustworthy results instead of over-broad noisy matches
```

## Assumptions

- Expert users prefer exact filters.
- Casual users prefer exploratory prompts and recommendations.
- Explanations improve trust in semantic systems.

## Edge Cases

- user asks for a flavor phrase not in vocabulary
- query matches a brand and a cigar with same name
- no exact results but near matches exist
- overly broad flavor family returns too many cigars

## Future Extensions

- natural-language to graph query translation
- saved search profiles
- reviewer taste similarity search
- temporal comparisons
