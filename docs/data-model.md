# Data model

Verifyd does not have a fixed asset schema. Each project defines its own governed model through a
**ruleset**. The pipeline, the validation layer, the gap reports and the AI tools all read that model, so
it is the single source of truth for what "complete and correct" means in a project.

## Core concepts

| Concept | Meaning |
|---|---|
| **Project** | A unit of work (for example, a pipeline construction spread). It owns its own database schema, users, configuration and data. |
| **Ruleset** | The project's rulebook: what data is allowed, required or forbidden. Rulesets can be copied between projects and versioned. |
| **Entity** | A category of record, for example girth welds, pipe lengths, flanges, the route centreline. Each entity is either **spatial** (it carries a point, line or polygon) or **non-spatial** (tabular). In geodatabase terms a spatial entity is a *feature class*. |
| **Structural rule** | A column definition on an entity: name, data type, precision and scale, date format, required flag, domain binding, display order. |
| **Identifier (unique key)** | The column or columns that uniquely identify a record of an entity. Composite keys are supported. |
| **Domain** | The allowed values for a column, so that coded fields cannot hold free text. Domains can be uploaded from geodatabases, compared against incoming data and versioned through an upload history. |
| **Entity relation** | A join between entities (with conditions) that transformers and referential rules use. |
| **Spatial rule** | Geometry expectations: proximity / buffer tolerances, geometry type, relation to the route. |
| **Route** | The pipeline route used for linear referencing. Records carry route identifiers, stationing and M-values. |
| **In-source** | One upload session (one file). Everything created from that file is traceable back to it. |
| **Incoming data** | Uploaded but not yet approved records in staging, with their error annotations. |
| **Master data** | Approved records. |
| **Document type** | A category of document (for example mill test report, NDT report, hydrotest record, welder certificate). It is mapped to the entity columns its extracted fields should fill and match. |

## Entity-relationship overview

```mermaid
erDiagram
    PROJECT ||--o{ RULESET : uses
    RULESET ||--o{ ENTITY : defines
    ENTITY ||--o{ STRUCTURAL_RULE : "has columns"
    ENTITY ||--o{ IDENTIFIER : "unique key"
    STRUCTURAL_RULE }o--o| DOMAIN : "constrained by"
    ENTITY ||--o{ ENTITY_RELATION : "joins to"
    ENTITY ||--o{ SPATIAL_RULE : "geometry rules"
    RULESET ||--o{ BUSINESS_RULE : "cross-field rules"
    PROJECT ||--o{ IN_SOURCE : "uploads"
    IN_SOURCE ||--o{ INCOMING : "one per entity"
    INCOMING ||--o{ INCOMING_RECORD : "staged rows"
    INCOMING_RECORD ||--o| GEOMETRY : "spatial attributes"
    INCOMING_RECORD ||--o{ ERROR_ANNOTATION : "validation results"
    INCOMING_RECORD ||--o{ ACTION_HISTORY : "audit"
    ENTITY ||--o{ MASTER_RECORD : "approved"
    DOCUMENT_TYPE }o--o{ ENTITY : "maps fields to"
    DOCUMENT ||--o{ DOCUMENT_LINK : "evidences"
    DOCUMENT_LINK }o--|| MASTER_RECORD : "asset"
    PROJECT ||--o{ ROUTE : "linear reference"
```

## Physical layout (conceptual)

- **Schema per project.** A project's schema is created when it is first needed and holds its entity tables.
- **Entity tables partitioned by in-source.** Each upload writes into its own partition. Re-uploading
  or removing a file replaces only that partition. Partition maintenance (copy, re-constrain, swap) is
  handled as part of migrations.
- **Staging and metadata** (uploads, progress, draft data, transformer outputs) live in a document store
  that supports multi-document transactions. The transformer chain runs inside these transactions.
- **Geometry** is stored alongside records, with the source projection system and an XYZ flag, and is
  turned into GeoJSON for the map.

## Spatial attributes

| Attribute | Use |
|---|---|
| Geometry type | Point (welds, fittings), polyline (pipe, route), polygon (areas) |
| Projection system | Captured from the source and kept with the geometry |
| Z values | 3D length and elevation-aware checks |
| Route ID / name | Ties a record to the pipeline route; mismatched route IDs are recorded |
| Stationing | Location along the route, written like `176+22` (stations plus feet). Treated as a location label, not as arithmetic. |
| M-values | Measure values used to check that a record lies within, and in order along, its route |

## Why a configurable model matters

Different operators, contractors and regulators specify different attribute sets for the same asset
class. A configurable model let the team onboard a new project's specification as configuration:
entities, keys, domains and rules. The ingestion, transformation, validation, reporting and AI layers
then pick it up without code changes.
