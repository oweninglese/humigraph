# Documentation Map

## Purpose

This folder defines the full architecture for a cigar OCR, semantic tagging, and knowledge graph platform.

The system supports ingestion of:
- cigar reviews
- magazine PDFs
- product pages
- tasting notes
- factory and brand information
- structured catalog data

## Reading Order

1. `01_project_overview.md`
2. `02_information_architecture.md`
3. `03_ontology_and_taxonomy.md`
4. `04_semantic_tagging_system.md`
5. `05_knowledge_graph_design.md`
6. `06_data_pipeline.md`
7. `07_entity_extraction.md`
8. `08_controlled_vocabularies.md`
9. `09_data_storage_and_graph_db.md`
10. `10_query_and_exploration.md`
11. `11_website_architecture.md`
12. `12_data_quality_and_validation.md`
13. `13_future_extensions.md`

## Architectural Throughline

The uploaded project source describes a cigar taxonomy engine focused on vocabulary normalization, semi-supervised tag inference, and human approval loops. This documentation generalizes that idea into a larger platform architecture while preserving those core principles. fileciteturn1file0L11-L21

## System Boundary

In scope:
- document ingestion
- OCR text extraction
- text cleanup
- domain entity recognition
- controlled tag assignment
- graph modeling
- website publishing
- faceted exploration
- graph-based discovery

Out of scope for this documentation set:
- production deployment scripts
- OCR library code
- parser implementation
- UI framework implementation
- authentication details
- cloud provisioning

## Deliverable Standard

Every file contains:
- conceptual overview
- architecture rationale
- data structures
- examples
- stepwise pseudocode written as Python-style `##` comments
- assumptions
- edge cases
- future extensions
