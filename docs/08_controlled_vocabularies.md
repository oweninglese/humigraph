# 08 Controlled Vocabularies

## Conceptual Overview

Controlled vocabularies are the governance layer that makes semantic tagging stable.

Without them, every review phrase becomes its own accidental ontology.

This system requires controlled vocabularies for:
- flavors
- strength
- body
- wrappers
- countries
- formats
- publications
- factories and brands through alias governance

## Vocabulary Design Principles

1. Canonical term must be short and stable.
2. Synonyms map inward to canonical terms.
3. Polysemous terms require context rules.
4. Proposed terms must not become canonical automatically.
5. Deprecated terms must preserve backward links.

## Vocabulary Object Model

Each term record should store:
- term ID
- label
- entity or tag type
- synonyms
- parent term if hierarchical
- status
- version introduced
- notes
- examples
- merge target if deprecated

## Example Flavor Vocabulary Record

```yaml
term_id: flavor:cocoa
label: cocoa
type: Flavor
synonyms:
  - cacao
  - dark chocolate
  - milk chocolate
parent_id: flavor-family:sweet
status: approved
definition: Cocoa-like sweetness or bitterness including chocolate-adjacent notes.
```

## Wrapper Vocabulary Example

```yaml
term_id: tobacco:san-andres
label: San Andrés
type: TobaccoLeaf
role_hints:
  - wrapper
synonyms:
  - san andres
  - mexican san andres
  - san andrés
origin_country_id: country:mexico
status: approved
```

## Strength Vocabulary

Recommended canonical set:
- mild
- mild-medium
- medium
- medium-full
- full

Avoid a free-form continuum until later versions.

## Flavor Governance Strategy

### Canonical term
Use the most stable noun phrase.

### Synonym ring
Map raw phrases inward:
- dark chocolate -> cocoa
- baker's chocolate -> cocoa
- black pepper -> black pepper
- pepper blast -> black pepper

### Family grouping
Map flavors into larger clusters:
- cocoa -> Sweet
- leather -> Animal / Organic
- black pepper -> Spice

## Vocabulary Lifecycle

- proposed
- approved
- deprecated
- merged

## Merge Example

```yaml
deprecated_term_id: flavor:dark-chocolate
merge_into: flavor:cocoa
reason: canonical reduction of synonym term
```

## Governance Workflow

1. new phrase observed
2. system attempts synonym mapping
3. if unmapped, create proposed term candidate
4. human reviewer decides:
   - map to existing canonical
   - create new approved term
   - reject as non-semantic noise

## Pseudocode

```text
## define vocabulary schemas for each controlled domain
## create canonical terms with stable identifiers and short labels
## attach synonym lists and role hints to canonical terms
## define parent-child taxonomy relationships where appropriate
## define approval lifecycle states for vocabulary terms
## route unknown phrases into a proposal queue instead of direct insertion
## review proposed terms against existing canonical terms for possible merge
## version every vocabulary change so pipeline runs remain reproducible
## preserve backward compatibility for deprecated and merged terms
## expose vocabulary metadata for both tagging and website explanation
```

## Design Assumptions

- Flavor vocabulary drift is the biggest governance risk.
- Wrapper names need normalization across accents and origin shorthand.
- Low-granularity canonical terms are better at first than overfitted micro-tags.

## Edge Cases

- “Mineral” vs “minerality”
- “Coffee” vs “espresso”
- “Sweet spice” as composite phrase
- “Habano” used both as seed descriptor and wrapper marketing name

## Future Extensions

- multilingual synonym maps
- intensity scales
- reviewer-specific phrase translation layers
- ontology-assisted term recommendation
