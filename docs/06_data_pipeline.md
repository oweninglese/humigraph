# 06 Data Pipeline

## Conceptual Overview

The pipeline converts source material into validated graph-ready data.

It is intentionally staged and deterministic.

Core sequence:

```text
PDF / Source Input
  -> OCR Extraction
  -> Text Normalization
  -> Entity Extraction
  -> Semantic Tagging
  -> Graph Insertion
  -> Website Rendering
```

Each stage has one responsibility and emits a stable intermediate artifact.

## Pipeline Stages

### Stage 0: source intake
Responsibilities:
- register source
- assign source ID
- classify source type
- store original file metadata

Outputs:
- source manifest record

### Stage 1: OCR extraction
Responsibilities:
- extract text from PDF or image sources
- preserve page structure where possible
- record spans, pages, and confidence

Outputs:
- OCR document
- page-level text records

### Stage 2: text normalization
Responsibilities:
- repair OCR artifacts
- normalize whitespace and punctuation
- preserve paragraph and section boundaries
- standardize quotes, dashes, and rating symbols

Outputs:
- normalized text document
- normalization log

### Stage 3: entity extraction
Responsibilities:
- identify domain mentions
- resolve candidate entities
- create unresolved candidate queue

Outputs:
- entity candidate records

### Stage 4: semantic tagging
Responsibilities:
- infer canonical tags
- map phrases to controlled vocabulary
- create confidence-scored assignments

Outputs:
- tag assignment records
- review queue records

### Stage 5: graph insertion
Responsibilities:
- create or merge nodes
- create or merge edges
- attach provenance and evidence

Outputs:
- graph update batch
- insertion report

### Stage 6: website projection
Responsibilities:
- build page payloads
- compute facets and graph neighborhoods
- render search and browse structures

Outputs:
- static or dynamic site payloads

## Intermediate Artifact Strategy

Each stage must emit files or records that are:
- inspectable
- rerunnable
- versionable
- auditable

Suggested artifacts:
- `source_manifest`
- `ocr_output`
- `normalized_text`
- `entity_candidates`
- `tag_assignments`
- `review_queue`
- `graph_batch`
- `website_projection`

## Pipeline Contract Diagram

```text
[Source]
  -> [source_manifest.json]
  -> [ocr_document.json]
  -> [normalized_document.json]
  -> [entity_candidates.json]
  -> [tag_assignments.json]
  -> [graph_batch.json]
  -> [page_payloads.json]
```

## Example Artifact Shape

```yaml
document_id: ocrdoc:0001
source_id: source:magazine-2024-04-issue
pages:
  - page_number: 12
    raw_text: "..."
    normalized_text: "..."
entities:
  - entity_type: Brand
    surface_form: Foundation
tags:
  - tag_id: flavor:cocoa
```

## End-to-End Pseudocode

```text
## register the input source and assign stable source identifiers
## classify the source as pdf, image set, html page, or structured data feed
## extract OCR text while preserving page and span references
## write OCR output as immutable stage artifacts
## normalize extracted text using deterministic cleanup rules
## write normalization decisions to a structured log
## detect entity candidates from normalized text
## resolve candidates against canonical vocabularies and known entities
## infer semantic tags using exact match, synonym maps, and context rules
## split outputs into accepted tags, proposed tags, and unresolved entities
## construct graph insertion batches from approved entities and tags
## merge graph nodes and edges using stable identifiers
## compute website-ready projections from graph state
## publish reports for each stage including counts, warnings, and failures
```

## Design Assumptions

- Normalization must not destroy evidence text.
- Every stage can be rerun independently if prior artifacts are preserved.
- Website rendering should consume graph projections, not raw OCR records.

## Edge Cases

- OCR returns empty text.
- A PDF contains both reviews and advertisements.
- Tables are flattened poorly by OCR.
- Duplicate source documents enter intake.

## Future Extensions

- streaming ingestion
- scheduled reprocessing
- human correction overlays
- source trust weighting
