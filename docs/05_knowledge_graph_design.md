# 05 Knowledge Graph Design

## Conceptual Overview

The knowledge graph is the canonical structured representation of the system.

It stores:
- entities as nodes
- semantic relationships as edges
- provenance and confidence as properties or supporting records

The graph is not just a storage choice. It is the conceptual core that enables exploratory navigation and relationship-based queries.

## Why a Graph

Relational tables are excellent for storage discipline, but the domain itself is graph-shaped.

Examples:
- one cigar belongs to one brand but may connect to many reviews
- one factory may produce cigars for multiple brands
- one flavor may connect thousands of cigars
- one tobacco term may appear in wrapper, binder, or filler role

Graphs are natural for:
- neighborhood exploration
- recommendation paths
- relationship traversal
- visual explanation

## Node Types

- Cigar
- Brand
- Factory
- TobaccoLeaf
- Flavor
- FlavorFamily
- Country
- Region
- Review
- Publication
- Author
- Vitola
- SourceDocument

## Edge Types

- `MADE_BY`
- `PRODUCED_AT`
- `HAS_WRAPPER`
- `HAS_BINDER`
- `HAS_FILLER`
- `HAS_FORMAT`
- `HAS_FLAVOR`
- `BELONGS_TO_FAMILY`
- `LOCATED_IN`
- `BASED_IN`
- `REVIEWS`
- `PUBLISHED_IN`
- `WRITTEN_BY`
- `DERIVED_FROM`
- `MENTIONS`
- `SAME_AS`
- `RELATED_TO`

## Graph Pattern Example

```text
(Review)-[:REVIEWS]->(Cigar)-[:MADE_BY]->(Brand)
                     (Cigar)-[:PRODUCED_AT]->(Factory)-[:LOCATED_IN]->(Country)
                     (Cigar)-[:HAS_WRAPPER]->(TobaccoLeaf)
                     (Cigar)-[:HAS_FLAVOR]->(Flavor)-[:BELONGS_TO_FAMILY]->(FlavorFamily)
```

## Example Graph Neighborhood

```text
[Flavor: cocoa]
      ^
      |
  HAS_FLAVOR
      |
[Cigar: Liga Privada No. 9] --MADE_BY--> [Brand: Drew Estate]
      |
      +--PRODUCED_AT--> [Factory: La Gran Fabrica Drew Estate]
      |
      +--HAS_WRAPPER--> [TobaccoLeaf: Connecticut Broadleaf]
      |
      +--REVIEWED_BY--> [Review: example-review]
```

## Edge Properties

Some edges need properties:
- confidence
- source_count
- first_seen
- last_seen
- provenance references
- assertion status

Example:
```yaml
edge_type: HAS_FLAVOR
from_id: cigar:example
to_id: flavor:cocoa
confidence: 0.91
source_count: 3
assertion_status: supported
```

## Reified Facts

When facts are disputed, changing, or highly source-dependent, represent them as assertions rather than simple permanent edges.

Example:
- one review says medium-full
- another says full

Possible design:
- `ReviewAssertion` node
- or edge properties with per-source claims
- or fact table plus graph projection

## Stable Graph Contracts

Every graph insertion must:
- use canonical node IDs
- use canonical edge labels
- avoid duplicate semantic edges
- retain provenance
- preserve versioning

## Example Query Patterns

### Find San Andrés + cocoa cigars
```text
MATCH cigars
WHERE cigar has wrapper = San Andrés
AND cigar has flavor = cocoa
RETURN cigar
```

### Show all cigars from a factory
```text
MATCH factory <- produced_at - cigar
RETURN cigar
```

### Find related cigars
```text
related score = shared wrapper
              + shared factory
              + shared flavor family
              + shared strength
```

## Pseudocode

```text
## define node schemas and required properties for each entity type
## define allowed edge types and valid source-target class combinations
## define deduplication rules for nodes and edges
## define which relationships are direct facts and which require reified assertions
## define provenance storage strategy for graph facts
## define graph insertion order so referenced nodes exist before edges are created
## define merge behavior when the same fact is observed from multiple sources
## define conflict behavior for disputed facts
## define graph projection rules for website consumption
## define traversal patterns that support faceting, exploration, and recommendations
```

## Assumptions

- Canonical nodes should outlive individual source documents.
- Reviews are evidence objects, not authoritative truth.
- Flavor relationships are meaningful even when sourced from subjective review text, provided provenance remains attached.

## Edge Cases

- same cigar line with many vitolas
- same factory under different spellings
- uncertain wrapper identity
- conflicting release facts across years

## Future Extensions

- temporal graph
- reviewer taste graph
- blend lineage graph
- marketplace inventory graph
