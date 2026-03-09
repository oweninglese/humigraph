# Image Sourcing and Media Policy

## Conceptual Overview

Images are **optional media attachments** associated with entities in
the cigar knowledge graph.

The system must treat images as **supplementary metadata**, not core
data.\
The knowledge graph must remain fully functional without any images.

Because images are protected by copyright, the system must enforce
strict rules regarding:

-   image sources
-   licensing
-   attribution
-   fallback behavior when no legal image exists

The goal is to build a system that:

1.  Uses only legally permitted images
2.  Tracks license metadata
3.  Avoids copying copyrighted material when permission is unclear
4.  Falls back to placeholders when images are unavailable

# Design Principles

The system follows these principles.

### Images Are Optional

Every entity must render correctly without an image.

Cigar ├─ metadata ├─ relationships └─ optional_image

### Images Must Have Provenance

Every image must record:

-   source
-   license
-   attribution
-   verification status

### Prefer Free and Open Images

Priority order:

1.  Public domain
2.  Creative Commons
3.  Manufacturer press photos
4.  Community submissions
5.  No image

# Image Sources

## Wikimedia Commons

Primary source for legally reusable images.

Advantages:

-   clear licensing
-   public domain and Creative Commons options
-   reliable attribution metadata

Example:

https://commons.wikimedia.org/wiki/File:Example_Cigar.jpg

Stored metadata example:

image_source: wikimedia\
license: CC-BY-SA-4.0\
author: John Doe

## Manufacturer Press Images

Many cigar manufacturers publish promotional product images.

These may be used if:

-   permission is granted
-   or linking rather than copying is allowed

Recommended policy:

Prefer **external linking** rather than downloading.

Example:

image_source: manufacturer\
image_url: https://brand.com/images/product.jpg

## Creative Commons Photography

Occasionally available from platforms such as:

-   Flickr Creative Commons
-   photography archives

Requirements:

-   license verification
-   attribution stored in metadata

## Community Submissions

Users may submit images of cigars.

Requirements:

Users must provide:

-   license
-   attribution
-   confirmation of ownership

Preferred licenses:

-   CC BY
-   CC BY-SA
-   CC0

# Image Metadata Schema

Every stored image must include the following metadata.

image_id:\
entity_type: cigar \| brand \| factory\
entity_id:

image_url:\
local_copy:

license:\
author:\
source:

date_added:\
verified:

Example record:

image_id: img_000342

entity_type: cigar\
entity_id: my_father_le_bijou_1922

image_url: https://upload.wikimedia.org/example.jpg

license: CC-BY-SA-4.0\
author: Jane Smith\
source: Wikimedia Commons

date_added: 2026-03-08\
verified: true

# Image Pipeline

Images follow a separate ingestion pipeline.

Image Source ↓ License Verification ↓ Metadata Extraction ↓ Entity
Linking ↓ Storage or External Reference

# Image Pipeline Pseudocode

STEP 1 identify candidate image sources sources may include wikimedia,
manufacturer websites, or user uploads

STEP 2 retrieve image metadata extract license information extract
author attribution

STEP 3 validate license if license allows redistribution mark image as
usable

STEP 4 if license requires attribution store attribution metadata

STEP 5 associate image with entity node entity_type may be cigar, brand,
or factory

STEP 6 store image reference either local file path or external URL

STEP 7 mark verification status verified images are prioritized for
display

# Image Display Logic

if image_exists(entity): render_image(entity.image) else:
render_placeholder()

# Placeholder Strategy

When no image exists, the system renders a placeholder.

Examples:

-   Cigar silhouette
-   Generic cigar band icon
-   Factory building icon

This ensures visual consistency without relying on copyrighted media.

# Storage Strategy

Two possible storage approaches exist.

## External Reference

Store only the external URL.

Advantages:

-   no copyright duplication
-   minimal storage

Disadvantages:

-   broken links possible

## Local Copy With License

Download and store image locally if license permits redistribution.

Advantages:

-   reliable hosting
-   consistent rendering

Disadvantages:

-   requires license verification

# Knowledge Graph Integration

Images are represented as nodes connected to entities.

(Cigar) │ └── has_image │ (Image)

Image node fields:

image_url\
license\
author\
source

# Example Graph Structure

(Cigar: My Father Le Bijou 1922)

    ├── wrapper → (Tobacco: Nicaraguan Habano)
    ├── brand → (Brand: My Father)
    ├── factory → (Factory: My Father Cigars S.A.)
    └── has_image → (Image: img_000342)

# Data Quality Rules

Images must pass the following checks:

-   license_present
-   source_present
-   entity_linked
-   attribution_valid

Images failing validation should not be displayed.

# Future Extensions

Possible future improvements include:

-   automated Wikimedia lookup
-   manufacturer catalog ingestion
-   image similarity clustering
-   AI-based cigar recognition
-   community image moderation system
