# Verifyd – Pipeline Integrity Data Platform (TVC)

> **Note:** Verifyd is a proprietary product of PetroIT Software Solutions. Its source code is not public.
> This repository documents the platform's architecture and the engineering work I did on it, in prose,
> tables and diagrams only. It contains no source code, configuration, customer data or internal endpoints.

**Author:** Sonal Singh ([@sonal0212](https://github.com/sonal0212)) – Software Engineer, PetroIT Software Solutions

---

## Overview

Verifyd is a web platform that turns raw pipeline-construction and asset data into **TVC records:
Traceable, Verifiable and Complete**. Teams upload asset data (welds, pipe lengths, fittings, route
geometry) from spreadsheets, legacy databases and GIS geodatabases. They also upload the supporting
documents (mill test reports, NDT reports, hydrotest records, welder certificates).

Verifyd then:

1. **Ingests** each file into a governed, project-specific data model.
2. **Transforms** the data through a configurable chain of transformers (sorting, grouping, ID
   generation, geometry and length calculations).
3. **Validates** every record against the project's ruleset (structure, domains, uniqueness,
   references, spatial and linear-referencing rules).
4. **Routes** records through rule-driven status workflows with a human approval gate and a full audit
   trail.
5. **Recognises documents with AI** (split, classify, extract, link) and keeps a person in the loop for
   anything uncertain.
6. **Reports gaps**: for each entity, how complete the data is and why records fail.
7. **Exposes all of this to AI agents** as MCP tools.

### Why this is relevant to AI data engineering

Verifyd is a data-engineering platform with an applied-AI layer on top. It covers multi-format
ingestion, schema governance, transformation pipelines, data-quality rules and lineage/audit. It also
adds LLM-based document understanding with a feedback loop stored in a vector database, plus an
agent-facing tool layer (MCP). These are the core concerns of an AI data engineer: getting trustworthy,
well-modelled data into a form that both people and AI systems can use safely.

---

## The problem: regulatory record integrity for pipelines

Pipeline operators must be able to prove, for every physical asset, what it is, where it is, and which
documents evidence it. Regulators expect these records to be **traceable** (each asset leads back to its
source records), **verifiable** (backed by documents such as material test reports and inspection
results) and **complete** (no missing attributes, documents or segments).

In practice the data arrives from many contractors, in many formats, with inconsistent codes, missing
values, duplicate identifiers and geometry that does not line up with the route. The documents arrive as
scanned bundles with no index. The hard parts are:

- normalising heterogeneous sources into one governed model per project;
- catching every gap and error, explaining it, and tracking who fixed what;
- linking thousands of documents to the right asset records without false links (a wrong link reports
  coverage that does not exist, which is worse than no link);
- letting AI help without letting it silently change regulated records.

---

## My role and contributions

Verifyd is built by a product team at PetroIT Software Solutions. My work on it covered these areas:

| Area | What I worked on |
|---|---|
| **Ingestion pipelines** | Pipelines that load pipeline-asset data from **CSV, Excel, MS Access and Esri File Geodatabase** into the project-specific data model (entities, unique keys, domains, spatial attributes). |
| **Transformers** | The configurable chain of about **20 transformer components**: sorting, consecutive grouping, field mapping/copying, ID generation, point-to-polyline, and computed 2D/3D/arc length and station series. |
| **Data quality and compliance** | Validation processors, domain constraints, rule-driven status workflows and audit trails that produce **TVC gap reports** for regulated pipeline records. |
| **AI document recognition** | The **split → classify → extract → link** pipeline. Low-confidence results go to human review, and confirmed corrections are stored in **pgvector**, so the system learns new document types without retraining. I wrote the first version of the shared document-AI tool service (extract / classify / split / structured-field extraction as MCP tools, with per-request LLM tracing). |
| **MCP / AI integration** | Exposing the data model, gap reports, validation and document workflows to AI agents as **MCP tools**. |

**Document-recognition release gates** (targets the feature had to meet before go-live, not claimed
production metrics):

| Gate | Target |
|---|---|
| Document split accuracy | ≥ 95% |
| Classification accuracy | ≥ 90% per document type |
| End-to-end latency | p95 < 60 s for a 20-page upload |

---

## Tech stack

| Layer | Technologies |
|---|---|
| Core platform | Java 21, Spring Boot 3, Spring Security (OAuth2), server-rendered HTML views with JavaScript page modules, WebSocket progress updates |
| Data stores | PostgreSQL (a schema per project, entity tables partitioned per uploaded source), MongoDB (document store with multi-document transactions for staging and metadata), S3-compatible object storage for documents |
| Ingestion formats | CSV (OpenCSV), Excel (Apache POI), MS Access (Jackcess / UCanAccess), Esri File Geodatabase (ArcGIS Runtime for Java, Esri Geometry API) |
| Reporting and export | JasperReports and Excel for gap reports; a shared export service (Java 17, Spring Boot, Redis cache) for grid-to-Excel and HTML-to-PDF |
| GIS | Esri map viewer, point / polyline / polygon geometry, projection systems, linear referencing (stationing, M-values) |
| Document AI | Python / FastAPI extraction service (SQLAlchemy, Alembic, PostgreSQL + pgvector); Java / Spring AI MCP document-tools service (Apache Tika, PDFBox, optional Docling); cloud or local vision LLM; bge-m3-style embeddings; Langfuse-style tracing |
| AI integration | Model Context Protocol (Streamable HTTP), an internal AI gateway (per-product keys, tool authorisation, OpenAI-compatible inference endpoint), tool-calling agents |
| Delivery | Container images (JRE base), environment profiles (QA / UAT), Kubernetes for the AI services |

---

## Architecture

```mermaid
flowchart LR
    subgraph Sources["Data sources"]
        CSV[CSV]
        XLS[Excel]
        MDB[MS Access]
        GDB[Esri File Geodatabase]
        DOCS[Scanned / digital documents]
    end

    subgraph Verifyd["Verifyd platform (Java / Spring Boot)"]
        ING[Ingestion<br/>per-source uploaders]
        STG[(Staging:<br/>incoming data)]
        TRF[Transformer chain]
        VAL[Validation processors]
        WF[Status workflow<br/>+ audit trail]
        MASTER[(Master data:<br/>approved records)]
        GAP[TVC gap reports]
        DL[Document linking<br/>+ deterministic matcher]
        MCP[MCP tool server<br/>+ AI agents]
        UI[Web UI: TVC dashboard,<br/>data insights, map, data model]
    end

    subgraph AI["Document AI services"]
        GW[AI gateway]
        DT[Document tools<br/>extract / classify / split / fields]
        SDE[Extraction service<br/>pgvector exemplars]
        LLM[Vision / text LLM]
    end

    CSV --> ING
    XLS --> ING
    MDB --> ING
    GDB --> ING
    ING --> STG --> TRF --> STG
    STG --> VAL --> WF
    WF -->|approve| MASTER
    VAL --> GAP
    MASTER --> GAP
    DOCS --> DL
    DL <--> GW
    GW <--> DT
    GW <--> SDE
    DT --> LLM
    SDE --> LLM
    DL --> MASTER
    MCP <--> GW
    MCP --> GAP
    MCP --> VAL
    MCP --> DL
    UI --> GAP
    UI --> WF
```

More detail: [docs/architecture.md](docs/architecture.md).

---

## Key features

- **Project-specific data model**: rulesets define entities, columns, data types, precision/scale,
  required fields, unique and composite keys, domains (allowed values) and spatial types.
- **Multi-format ingestion** with per-upload tracking ("in-sources"), route matching, live progress and
  per-source partitions.
- **Configurable transformer chain**: initialise → validate → execute → persist, run inside
  transactions, with the output saved back into the model.
- **Rich validation**: header, structural, domain, uniqueness, composite key, referential, comparison,
  concatenation, buffer/proximity, chainage, M-value, gap, geometry, spatial, route and document checks.
- **Rule-driven workflows**: configurable statuses and transitions per user group (approve / discard /
  revalidate), with queues, notifications and action history.
- **TVC gap reports**: completeness per entity, error categories with colour coding, and downloadable
  reports, generated per upload or per route.
- **AI document recognition** with a human gate: AI output is always staged as *pending* until a person
  accepts it.
- **Agent access through MCP**: about 60 tools, mostly read-only, grouped into scoped agents (data quality,
  data collaborator, spatial, data model, documents, document workflow).

---

## Engineering highlights

- **Generic transformer contract.** Every transformer declares the relations, entities and rules it needs,
  the column checks it requires, and what it persists. The chain executor loads data once, validates the
  whole chain up front, and only then executes. A misconfigured chain fails before it touches any data.
- **Per-source partitioning.** Each upload lands in its own partition of the entity table, so a bad file
  can be re-processed or removed without rewriting the rest of the project's data.
- **Deterministic linking, probabilistic reading.** LLMs read and classify documents. The step that
  asserts *this document evidences this asset* is a deterministic matcher: exact identifier comparison,
  fuzzy text similarity, station-range overlap, and a key-field gate that rejects contradictions.
- **Learning without retraining.** Human-confirmed classifications become exemplars in a tenant-isolated
  pgvector store. New documents are cross-checked against their nearest confirmed neighbours, and
  corrections steer later prompts. On a cold start (no exemplars yet) the cross-check simply does nothing,
  so it cannot make results worse.
- **Tool access is the security boundary.** Agents are defined by which tools they receive. Mutating
  agents are not registered at all in read-only mode, and the HTTP layer refuses writes independently.
  Every tool call runs as the signed-in user, with that user's permissions.
- **Product-independent AI services.** The document-tools service holds no product logic. Each product
  sends its own document types, fields and rules with each call, so one service serves every product
  behind the gateway.

---

## Documentation

| Document | Contents |
|---|---|
| [docs/architecture.md](docs/architecture.md) | System context, components, data flow, AI service boundary |
| [docs/data-model.md](docs/data-model.md) | Projects, rulesets, entities, keys, domains, spatial attributes, relations |
| [docs/ingestion-pipeline.md](docs/ingestion-pipeline.md) | CSV / Excel / Access / File Geodatabase ingestion, staging, partitions |
| [docs/transformers.md](docs/transformers.md) | The transformer chain and each transformer type |
| [docs/data-quality-and-tvc.md](docs/data-quality-and-tvc.md) | Validation processors, workflows, audit, TVC gap reports |
| [docs/document-ai.md](docs/document-ai.md) | Split → classify → extract → link, human review, pgvector learning, release gates |
| [docs/mcp-ai-integration.md](docs/mcp-ai-integration.md) | MCP tool server, agents, gateway, safety model |
| [docs/deployment.md](docs/deployment.md) | Generic deployment topology and operational practices |
