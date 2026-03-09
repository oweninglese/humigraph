# 03 Ontology and Taxonomy

## Conceptual Overview

The ontology defines entity classes and relationship semantics.

The taxonomy defines controlled classification structures within those entities.

These are not the same thing.

- Ontology = what exists and how things relate
- Taxonomy = how specific concepts are grouped and labeled

The uploaded source emphasizes a controlled taxonomy and semi-supervised inference workflow. fileciteturn1file0L11-L21 This file extends that into a full ontology.

## Core Ontology Classes

### Product entities
- Cigar
- Vitola
- BlendRelease

### Producer entities
- Brand
- Factory
- Company

### Material entities
- TobaccoLeaf
- Wrapper
- Binder
- Filler

### Sensory entities
- Flavor
- FlavorFamily
- StrengthLevel
- BodyLevel

### Document entities
- Review
- Publication
- SourceDocument
- OCRDocument

### Person entities
- Author
- Blender
- Founder

### Geographic entities
- Country
- Region
- City

## Relationship Model

Required relationships:

- `Cigar -> made_by -> Brand`
- `Cigar -> produced_at -> Factory`
- `Cigar -> has_wrapper -> TobaccoLeaf`
- `Cigar -> has_binder -> TobaccoLeaf`
- `Cigar -> has_filler -> TobaccoLeaf`
- `Cigar -> has_format -> Vitola`
- `Cigar -> has_strength -> StrengthLevel`
- `Cigar -> has_flavor -> Flavor`
- `Review -> reviews -> Cigar`
- `Review -> published_in -> Publication`
- `Review -> written_by -> Author`
- `Factory -> located_in -> Country`
- `Brand -> based_in -> Country`
- `Flavor -> member_of -> FlavorFamily`

## Ontology Graph Example

```text
[Cigar: El Güegüense Robusto]
   | made_by
   v
[Brand: Foundation Cigar Company]

[Cigar] --produced_at--> [Factory]
[Cigar] --has_wrapper--> [TobaccoLeaf: San Andrés Maduro]
[Cigar] --has_flavor--> [Flavor: cocoa]
[Cigar] --has_flavor--> [Flavor: black pepper]

[Review] --reviews--> [Cigar]
[Review] --published_in--> [Publication]
[Review] --written_by--> [Author]

[Factory] --located_in--> [Country: Nicaragua]
```

## Taxonomy Layers

### Flavor taxonomy
```text
Flavor
├── Sweet
│   ├── cocoa
│   ├── molasses
│   ├── caramel
│   └── dried fruit
├── Spice
│   ├── black pepper
│   ├── red pepper
│   ├── cinnamon
│   └── baking spice
├── Earth
│   ├── earth
│   ├── loam
│   └── mineral
├── Wood
│   ├── cedar
│   ├── oak
│   └── charred wood
└── Animal / Organic
    ├── leather
    ├── musk
    └── barnyard
```

### Tobacco taxonomy
```text
TobaccoLeaf
├── Wrapper
│   ├── San Andrés
│   ├── Connecticut
│   ├── Corojo
│   └── Habano
├── Binder
└── Filler
```

### Geography taxonomy
```text
Geography
├── Country
│   ├── Nicaragua
│   ├── Dominican Republic
│   ├── Honduras
│   ├── Mexico
│   └── Ecuador
└── Region
```

## Canonical Identifiers

Examples:
- `cigar:foundation-el-guense-robusto`
- `brand:foundation-cigar-company`
- `factory:tabacos-valle-de-jalapa-s-a`
- `country:nicaragua`
- `flavor:cocoa`
- `flavor-family:sweet`
- `review:halfwheel-2024-000123`

## Example Structured Ontology Record

```yaml
entity_id: flavor:cocoa
entity_type: Flavor
label: cocoa
synonyms:
  - cacao
  - dark chocolate
parent_family_id: flavor-family:sweet
status: approved
vocabulary_version: 1.0.0
```

## Pseudocode

```text
## define top-level ontology classes
## define allowed relationship types between classes
## define cardinality expectations for each relationship
## define canonical identifier strategy for each class
## define taxonomy trees where hierarchical grouping is useful
## define non-hierarchical facets separately from taxonomy trees
## define synonym handling for taxonomy terms
## define status model for terms: proposed, approved, deprecated, merged
## define how temporal or disputed facts are represented
## define ontology validation rules before graph insertion
```

## Design Assumptions

- A wrapper, binder, and filler can all be modeled as tobacco leaves with role-specific edges.
- A cigar page may represent a vitola-specific release, not just a blend family.
- Flavor entities should remain canonical and low in number compared with raw descriptors.
- Reviews should store claimed observations rather than absolute truth.

## Edge Cases

- Multiple factories for same cigar over time.
- Wrapper variety unknown but country known.
- Factory and brand conflated in source text.
- One review references a line name rather than a vitola-specific product.

## Future Extensions

- temporal reification of facts
- probabilistic edges
- blend lineage
- ownership and acquisition history
- reviewer preference models
