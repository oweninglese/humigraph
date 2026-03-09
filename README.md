# Cigar OCR → Semantic Tagging → Knowledge Graph Website

This repository contains architecture-first documentation for a cigar domain knowledge platform.

The system is designed to ingest cigar-related documents, normalize extracted text, identify entities, apply controlled semantic tags, store structured relationships in a knowledge graph, and publish a browsable website.

The documentation is intentionally implementation-free. It defines the system clearly enough that a Python implementation can be built from these specifications alone.

## Repository Intent

This documentation set is shaped by the project premise of the uploaded Cigar-Taxonomy-Engine README, which frames the domain around controlled vocabularies, semi-supervised tag inference, human-in-the-loop review, persistent tag storage, and structured tasting-note analysis. fileciteturn1file0L5-L21

## Documentation Index

- `docs/README.md` — documentation map and reading order
- `docs/01_project_overview.md` — project goals, scope, design principles
- `docs/02_information_architecture.md` — navigation, content model, faceting
- `docs/03_ontology_and_taxonomy.md` — ontology, classes, relationships, taxonomy
- `docs/04_semantic_tagging_system.md` — tagging strategy, inference layers, review
- `docs/05_knowledge_graph_design.md` — graph model, edges, graph patterns
- `docs/06_data_pipeline.md` — end-to-end ingestion pipeline
- `docs/07_entity_extraction.md` — extraction strategy and entity resolution
- `docs/08_controlled_vocabularies.md` — vocabularies, governance, canonicalization
- `docs/09_data_storage_and_graph_db.md` — storage architecture and persistence options
- `docs/10_query_and_exploration.md` — retrieval, graph exploration, recommendations
- `docs/11_website_architecture.md` — website IA, page types, rendering strategy
- `docs/12_data_quality_and_validation.md` — validation, confidence, quality controls
- `docs/13_future_extensions.md` — roadmap and extension paths

## Core Design Rules

1. Deterministic before clever.
2. Controlled vocabulary before free-form tags.
3. Human review before permanent ontology drift.
4. Separation of stages:
   - OCR extraction
   - text normalization
   - entity extraction
   - semantic tagging
   - graph insertion
   - website rendering
5. Reproducible pipelines with stable identifiers and auditable provenance.
6. Domain knowledge is treated as first-class architecture, not post-processing.
