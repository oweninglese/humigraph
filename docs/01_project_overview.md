# 01 Project Overview

## Conceptual Overview

This project is a domain knowledge platform for cigar content.

It transforms messy, subjective, partially structured cigar information into a deterministic, queryable knowledge system.

The central idea is simple:

unstructured cigar documents → normalized domain records → semantic tags → graph relationships → explorable website

The uploaded project source already defines the smaller-core problem well: cigar tasting notes are inconsistent, vocabulary is unstable, and tagging needs both control and human review. fileciteturn1file0L9-L21 This broader architecture extends that logic across the full corpus.

## Project Goals

The system must:

1. Ingest cigar-related content from multiple source types.
2. Extract text from PDFs and image-heavy documents.
3. Normalize noisy extracted text while preserving meaning.
4. Identify entities and resolve them against controlled vocabularies.
5. Infer semantic tags with confidence scoring.
6. Store records and relationships in a knowledge graph.
7. Render a website that supports faceted browsing and graph exploration.
8. Maintain reproducibility, auditability, and deterministic reruns.

## Primary User Problems Solved

- Review language is subjective and inconsistent.
- The same cigar appears under many naming variants.
- Wrapper, factory, and origin relationships are scattered across sources.
- Flavor notes are expressed synonymically rather than canonically.
- Users want exploratory discovery, not just exact search.

## Design Principles

### 1. Architecture first
Data structures and vocabulary governance come before implementation.

### 2. Deterministic transformation
The same input and same vocabulary version must produce the same output.

### 3. Separation of concerns
OCR, cleanup, extraction, tagging, storage, and rendering are separate stages.

### 4. Provenance everywhere
Every extracted fact must retain source traceability.

### 5. Human-in-the-loop ontology governance
Machine inference may propose tags. Humans control vocabulary drift.

### 6. Stable identifiers
Entities need canonical IDs independent of display labels.

## System Context

```text
                +----------------------+
                |   Source Documents   |
                | PDFs / reviews / DBs |
                +----------+-----------+
                           |
                           v
                +----------------------+
                |  OCR + Text Capture  |
                +----------+-----------+
                           |
                           v
                +----------------------+
                |  Text Normalization  |
                +----------+-----------+
                           |
                           v
                +----------------------+
                |  Entity Extraction   |
                +----------+-----------+
                           |
                           v
                +----------------------+
                | Semantic Tagging     |
                | + Controlled Vocab   |
                +----------+-----------+
                           |
                           v
                +----------------------+
                |  Knowledge Graph     |
                +----------+-----------+
                           |
                           v
                +----------------------+
                | Website + Exploration|
                +----------------------+
```

## Core Entity Set

- Cigar
- Brand
- Factory
- Country
- Wrapper
- Binder
- Filler
- Flavor
- Review
- Publication
- Author

## Canonical Use Cases

- Find cigars with San Andrés wrappers and cocoa notes.
- Show all cigars produced at a specific factory.
- Explore flavor clusters across brands.
- Compare wrapper-origin relationships across factories and countries.
- Trace how a cigar is described across multiple reviews.

## Example Record Shape

```yaml
cigar_id: cigar:foundation-el-guense-robusto
cigar_name: El Güegüense Robusto
brand_id: brand:foundation-cigar-company
factory_id: factory:tabacos-valle-de-jalapa-s-a
wrapper_id: tobacco:san-andres-maduro
binder_ids:
  - tobacco:nicaraguan-binder
filler_ids:
  - tobacco:nicaraguan-filler-esteli
  - tobacco:nicaraguan-filler-condega
strength: medium-full
format: robusto
flavor_ids:
  - flavor:cocoa
  - flavor:black-pepper
  - flavor:leather
source_reviews:
  - review:halfwheel-example-001
```

## Step-by-Step Pseudocode

```text
## define the domain boundary for cigar information processing
## enumerate supported source types and expected content structures
## define canonical entity classes before any parsing logic exists
## assign stable identifier rules for every entity class
## separate pipeline stages so each stage has one responsibility
## require every downstream stage to preserve provenance from upstream stages
## define deterministic vocabulary and ontology versions
## define review workflow for proposed tags and unresolved entities
## define graph insertion contract independently from extraction logic
## define website page contracts independently from graph storage choice
## define validation gates for each pipeline stage
## define extension points without mixing them into the first release scope
```

## Assumptions

- The first implementation targets English-language content.
- OCR accuracy will vary widely by source quality.
- Some facts are explicit, others inferred.
- Reviews may conflict; the system stores plurality rather than forcing false consensus.
- A cigar may have multiple vitolas and multiple review records.

## Edge Cases

- Same cigar reviewed under shortened or variant names.
- Wrapper names expressed loosely: “Mexican,” “San Andres,” “Maduro San Andrés.”
- Factories omitted from reviews but present in manufacturer descriptions.
- Ratings extracted incorrectly from PDFs.
- Legacy brand ownership changes over time.

## Future Extensions

- Temporal graph edges for blend changes and ownership history
- multilingual support
- sensory clustering models
- citation-aware fact ranking
- community curation workflows
