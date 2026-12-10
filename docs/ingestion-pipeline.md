# Ingestion pipeline

Verifyd ingests pipeline-asset data from four source formats into the project's governed data model. All
four formats feed the same staging model and validation path. Only the readers differ.

## Supported sources

| Format | Typical content | How it is read |
|---|---|---|
| **CSV** | One entity per file, exported from contractor systems | Streaming CSV reader. Headers are matched to the entity's columns. |
| **Excel** | One or more sheets, often from a downloadable template | Apache POI. Each sheet is mapped to an entity, and a template can be downloaded from the data model. |
| **MS Access (MDB/ACCDB)** | Legacy as-built databases holding many tables | Jackcess / UCanAccess. Each table that matches an entity becomes one incoming set. Shape columns are converted to GeoJSON. |
| **Esri File Geodatabase** | GIS deliverables: feature classes, attributes, domains | ArcGIS Runtime for Java and the Esri Geometry API. Each feature class becomes an entity incoming set, with geometry, projection and Z values. |

A File Geodatabase can also be used to **create the data model itself**. Its feature classes and fields
are read into a ruleset (entities, columns, types, scales and date formats), and entities are ordered
with spatial entities first. Domains are imported from the geodatabase too.

## Pipeline stages

```mermaid
flowchart TD
    A[File uploaded] --> B{Pre-checks}
    B -->|file name, format,<br/>primary route present| C[Create in-source<br/>one record per upload]
    B -->|fail| X[Rejected with reason]
    C --> D[Store original file<br/>in object storage]
    D --> E[Background processor<br/>picks up pending in-sources]
    E --> F[Per entity: create incoming set<br/>with initial workflow status]
    F --> G[Read rows with the<br/>format-specific reader]
    G --> H[Normalise values]
    H --> I[Attach geometry,<br/>projection, route]
    I --> J[Create partition and<br/>write staged rows]
    J --> K[Domain comparison<br/>+ validation]
    K --> L[In-source complete:<br/>ready for review]
    G -.progress.-> P[WebSocket progress bar]
    J -.progress.-> P
```

### 1. Pre-checks and in-source creation

Every upload creates an **in-source**, the unit of traceability. Before processing, the uploader checks
the file name and format. For geodatabases it also checks that the project's primary route is present.
Upload options let the user decide how strictly to treat the file against the model:

| Option | Effect |
|---|---|
| Ignore additional columns | Columns not in the model are skipped instead of failing the upload |
| Ignore missing columns | Missing non-required columns are allowed |
| Ignore approved | Records that are already approved are not overwritten |
| Projection system | The coordinate system the source geometry is in |

### 2. Background processing

A processor picks up pending in-sources and works through them file by file and entity by entity. Each
entity gets its own **incoming** set, which starts in the initial status of the project's workflow. Progress
(entities done / total) is pushed to the browser over WebSocket, so large geodatabases show live progress.

### 3. Normalisation

Source systems disagree about formats. The readers apply the model's structural rules as they read:

- **Numbers** are validated and then rounded or trimmed to the column's precision and scale.
- **Dates and date-times** are parsed with the project's configured formats and stored in one consistent form.
- **Text** is trimmed, and characters that break downstream processing are cleaned.
- **Coded values** are compared against the column's domain (approved values only).
- **Geometry** is converted from the source shape into a consistent geometry and GeoJSON form, keeping Z
  values and the projection system.

### 4. Route matching

Pipeline data is linear. Records are tied to a route by route ID and name. The primary route is loaded
first. Records whose route ID does not match a configured route are logged as **mismatched route details**,
so they show up in data insights and gap reports instead of disappearing quietly.

### 5. Partitioned write

Rows are written into the entity table partition for that in-source. If a file is re-uploaded or deleted,
only its partition changes. Each staged row carries its in-source, its incoming set, its status, the user
and time it was created, and its geometry.

### 6. Hand-off to quality

Once staged, the data goes to domain comparison and the validation processors (see
[data-quality-and-tvc.md](data-quality-and-tvc.md)). Optionally, a transformer chain runs first (see
[transformers.md](transformers.md)).

## Failure handling

| Situation | Behaviour |
|---|---|
| A single entity fails to read | That incoming set is marked as errored with a message; other entities continue |
| Unknown columns | Rejected, or skipped if "ignore additional" is set |
| Invalid number or date | Recorded as a validation error on that record and column; the row is kept so it can be fixed |
| Route not configured | The record is kept and reported as a route mismatch |
| Long-running import | Can be stopped by an administrator; progress and status persist |

## What made this hard

- **Four very different readers, one contract.** Access tables, geodatabase feature classes, Excel sheets
  and CSV files all had to produce the same staged structure: rows, geometry, initial status, route, so
  that everything downstream could stay format-agnostic.
- **Precision without data loss.** Engineering values (wall thickness, lengths, coordinates) had to be
  rounded to the model's scale without silently changing what the source said.
- **Traceability by construction.** Making the in-source the key for staging, partitions, errors and
  gap reports means any record can be traced back to the file it came from.
