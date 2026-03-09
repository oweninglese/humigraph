# 09 Data Storage and Graph DB

## Conceptual Overview

The system needs two storage views:

1. canonical operational storage
2. graph exploration storage

These may be the same system or separate systems.

## Storage Requirements

The platform must store:
- original sources and metadata
- OCR artifacts
- normalized text artifacts
- entity candidates
- tag assignments
- vocabulary records
- canonical entities
- graph relationships
- website projections
- audit and validation reports

## Storage Architecture Options

### Option A: Neo4j-centered
Best for:
- graph-native traversal
- relationship-heavy exploration
- graph visualization

Tradeoffs:
- less natural for bulky artifact storage
- requires side storage for OCR artifacts

### Option B: ArangoDB multi-model
Best for:
- documents + graph in one system
- flexible projection strategies

Tradeoffs:
- more architectural complexity
- team familiarity may be lower

### Option C: PostgreSQL + graph layer
Best for:
- strong operational discipline
- relational integrity
- easier artifact storage and ETL control

Tradeoffs:
- graph traversal usually requires additional layer or projection tables

## Recommended Initial Architecture

Use PostgreSQL as the canonical system of record plus a graph projection layer.

Reason:
- strongest discipline for pipeline artifacts
- easiest auditability
- deterministic batch insertion
- graph projection can be added to Neo4j or another graph engine later

## Core Storage Zones

### Raw zone
- original files
- source manifests

### Processed zone
- OCR output
- normalized text
- extraction artifacts
- tagging artifacts

### Canonical zone
- approved entities
- approved vocabulary
- canonical facts

### Graph projection zone
- nodes
- edges
- graph metadata

### Publishing zone
- page payloads
- facet indexes
- recommendation indexes

## Example Logical Tables / Collections

- `sources`
- `source_files`
- `ocr_documents`
- `normalized_documents`
- `entity_candidates`
- `tag_assignments`
- `vocabulary_terms`
- `canonical_entities`
- `canonical_relationships`
- `graph_nodes`
- `graph_edges`
- `page_payloads`

## Node Schema Example

```yaml
node_id: cigar:foundation-el-guense-robusto
node_type: Cigar
label: El Güegüense Robusto
slug: el-guense-robusto
status: approved
```

## Edge Schema Example

```yaml
edge_id: edge:0008891
edge_type: HAS_WRAPPER
from_node_id: cigar:foundation-el-guense-robusto
to_node_id: tobacco:san-andres-maduro
confidence: 0.97
source_count: 2
```

## Example Graph Query Concepts

### Neo4j-style concept
Find all cigars with San Andrés wrapper and cocoa flavor.

### SQL-style concept
Join canonical cigar facts against wrapper and flavor relationship tables.

## Pseudocode

```text
## define storage zones for raw, processed, canonical, graph, and publishing data
## select one system of record for canonical truth and artifact auditability
## model stage artifacts separately from approved canonical records
## define node and edge schemas independent of physical database choice
## define batch insertion contracts for canonical entities and relationships
## project canonical records into graph-friendly structures
## preserve provenance references from graph facts back to processed artifacts
## version graph projections so website builds are reproducible
## separate storage used for review queues from storage used for public publication
```

## Design Assumptions

- Artifact storage needs stronger discipline than graph glamour.
- Public website performance may require precomputed payloads.
- Graph DB can be introduced after canonical schemas stabilize.

## Edge Cases

- same fact repeated in many documents
- source deletion after ingestion
- entity merges changing many edge targets
- partial rebuild of graph projection only

## Future Extensions

- hybrid vector + graph retrieval
- event sourcing for fact history
- denormalized analytics marts
