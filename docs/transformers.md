# Transformers

Raw as-built data rarely arrives in the shape the regulated model needs. Pipe lengths come without
stationing, welds come as points that should form a line, IDs are missing, and rows are out of order.
Verifyd's **transformer chain** lets a data manager configure these reshaping steps in the UI, run them on
staged data, and save the results back into the model, without writing code.

## The chain

A chain is an ordered list of transformers applied to the data of one upload (in-source). It is built in
the Transformers screen from a catalogue of tool types, each with its own configuration form.

```mermaid
flowchart LR
    subgraph Init["1. Initialise"]
        I1[Load the in-source's<br/>incoming sets]
        I2[Load the entity relations<br/>transformers ask for]
        I3[Load entity data and<br/>structural rules]
    end
    subgraph Val["2. Validate"]
        V1[Required columns exist]
        V2[Output types match<br/>the structural rules]
        V3[Target entity valid]
    end
    subgraph Exe["3. Execute"]
        E1[Transformer 1] --> E2[Transformer 2] --> E3[...] --> E4[Transformer n]
    end
    subgraph Per["4. Persist"]
        P1[Merge persistence plans<br/>per entity + action]
        P2[Save new rows /<br/>update columns]
    end
    Init --> Val --> Exe --> Per
```

The first three phases each run inside a transaction. If initialisation or validation reports any error,
the chain stops and returns the messages. No data is touched.

## The transformer contract

Every transformer implements the same small contract and declares, before it runs:

| Declaration | Purpose |
|---|---|
| Relations to initialise | Entity joins it needs, resolved into joined views before it runs |
| Entities to initialise | Which entities' staged data must be loaded |
| Rules to initialise | Which entities' structural rules must be loaded |
| Column-existence checks | Columns that must exist for it to work |
| Structural-mismatch checks | Output columns whose types must match the model |
| Persistence plan | Target entity, action (save or update) and the columns it changes |
| Visit | The transformation itself, run against a shared context |

Because the needs are declared rather than discovered at run time, the executor can load every input once
and validate the whole chain before running any step. When two transformers update the same entity, their
column lists are merged into a single update.

## Transformer catalogue

About 20 components make up the transformation layer: the configurable tool types, the computed-column
family, spatial coordinate helpers, and supporting operations.

### Configurable tool types

| Transformer | What it does | Typical use |
|---|---|---|
| **Sort** | Orders records by one or more columns and directions | Put welds in station order before computing series |
| **Group consecutive** | Merges runs of consecutive rows that share matching column values into one segment | Collapse pipe joints with the same wall thickness and grade into segments |
| **Copy fields** | Maps and copies values from source columns (optionally across a relation) into target columns | Field mapping between entities or into standard columns |
| **Auto ID generation** | Generates identifiers in a configured pattern for records that lack one | Unique keys for records from sources without IDs |
| **Polyline** | Builds a polyline from ordered points | Turn weld or survey points into a pipe or route line |
| **Computed columns** | A family of calculated fields, listed below | Lengths and stationing |

### Computed columns

| Transformer | Computes |
|---|---|
| **2D length** | Planar length of a segment from its coordinates |
| **3D length** | Length including elevation (Z) change |
| **Arc length** | Length along a bend from the bend parameters, with unit conversion |
| **Begin series** | Start station of each record, accumulated from lengths in order |
| **End series** | End station of each record |
| **Point series** | Station of point features along the line |

### Spatial helpers

| Component | Role |
|---|---|
| Coordinate order | Orders coordinates consistently along the line |
| Coordinate to point | Builds point geometry from coordinate columns |
| Coordinate to polyline | Builds line geometry from coordinate sequences |
| Point to polyline | Connects point features into a polyline in order |

### Supporting operations

Filtering, column swapping, pipeline column validation, and generation of the transformed output as CSV or
Excel for review before persisting.

## Example chain

A typical chain that derives segment data from raw joint records:

```mermaid
flowchart LR
    A[Sort by joint order] --> B[Group consecutive<br/>same grade + wall]
    B --> C[Auto ID for<br/>new segments]
    C --> D[3D length]
    D --> E[Begin series]
    E --> F[End series]
    F --> G[Polyline from points]
    G --> H[Persist to<br/>segment entity]
```

## Design notes

- **Visitor style, shared context.** Transformers read and write a shared context keyed by entity data,
  rules and relations. Each step sees the previous step's output without knowing which step produced it.
- **Configuration as data.** The tool catalogue and each tool's form are configuration, so the screen
  shows the available tools and their fields without hard-coding them in the UI.
- **Fail before you write.** All validation happens before execution, so a chain with a missing column or
  a type mismatch never leaves half-transformed data behind.
- **Results stay in the governed model.** Output goes through the same entities, structural rules and
  validation as uploaded data, so transformed records are checked just like source records.
