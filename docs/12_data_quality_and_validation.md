# 12 Data Quality and Validation

## Conceptual Overview

This system will fail if it treats noisy OCR and subjective review language as clean truth.

Quality control is not a final polish layer. It is a core architectural layer.

## Validation Layers

### Source validation
- file integrity
- source metadata completeness
- duplicate detection

### OCR validation
- text non-emptiness
- page count consistency
- confidence thresholds
- layout anomaly flags

### Normalization validation
- no destructive collapse of paragraphs
- punctuation normalization checks
- preserved headings where possible

### Entity validation
- only valid entity classes emitted
- confidence thresholds enforced
- ambiguous candidates routed to review

### Tag validation
- tag IDs must exist in vocabulary
- deprecated tags cannot be newly assigned
- role constraints enforced

### Graph validation
- no orphan edges
- no invalid source-target edge pairs
- duplicate semantic edges merged deterministically

### Publication validation
- no page generated without minimum fields
- no hidden unresolved references in public payloads

## Confidence Model

Every extracted fact should have:
- extraction confidence
- resolution confidence
- publication confidence

These are not identical.

Example:
- OCR confidence may be low
- tag confidence may still be high if phrase is obvious and repeated across sources

## Validation Reports

Each pipeline run should emit:
- stage counts
- accepted / rejected counts
- unresolved candidate counts
- validation errors
- warnings
- vocabulary drift alerts
- graph insertion stats

## Example Validation Rules

```text
Rule: A HAS_WRAPPER edge must target a TobaccoLeaf node.
Rule: A Review must link to at least one Cigar or be quarantined.
Rule: A flavor tag must belong to an approved vocabulary version.
Rule: Public cigar pages require brand and cigar name at minimum.
```

## Quality Gates

### Hard-fail gates
- malformed source manifests
- invalid vocabulary references
- graph schema violations

### Soft-fail gates
- missing factory
- uncertain flavor inference
- low-confidence OCR spans

## Human Review Queue

Queue classes:
- unresolved entity
- proposed vocabulary term
- conflicting fact
- low-confidence tag
- suspicious OCR fragment

## Pseudocode

```text
## validate source records before any text processing begins
## validate OCR outputs for emptiness, page consistency, and confidence anomalies
## validate normalization outputs against structural preservation rules
## validate entity records against allowed classes and resolution thresholds
## validate tag assignments against approved controlled vocabularies
## validate graph batches against node-edge schema contracts
## quarantine invalid or low-trust artifacts instead of silently dropping them
## emit structured validation reports for every pipeline stage
## block public publication when minimum page-quality thresholds are not met
## surface unresolved counts so human reviewers can prioritize backlog
```

## Assumptions

- Most early pipeline errors come from OCR and alias resolution.
- Silent failure is worse than partial publication with explicit uncertainty labels.
- Review backlog must be visible and measurable.

## Edge Cases

- one source creates thousands of low-value flavor proposals
- review article compares cigars and confuses attribution
- OCR turns “92” into “g2”
- merged vocabulary terms invalidate old tag references

## Future Extensions

- automated regression benchmarks
- reviewer agreement metrics
- source trust scoring
- anomaly detection
