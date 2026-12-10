# Architecture

Verifyd is a Java / Spring Boot web platform with a staged data pipeline at its centre. Separate document-AI
services sit behind an internal AI gateway. This page describes the system at component level. Names of
internal hosts, environments and customers are left out on purpose.

## Scope

Verifyd's codebase is shared with other PetroIT products. This documentation covers only Verifyd's own
web application and what its screens use:

| Screen | Purpose |
|---|---|
| TVC dashboard | Gap-report charts: completeness and errors per entity |
| Data insights | Staged and approved data, errors, per-route views |
| Map / workbench | Esri map of spatial entities and flagged geometry |
| Esri GDB | File Geodatabase uploads, domains and exports |
| Data model | Rulesets, entities, columns, keys, domains, relations |
| Transformers | Building and running transformer chains |
| Projects | Project list and project-level configuration |
| Configuration | Status workflows, users and groups, notifications, advanced queries, document types |
| Domains | Allowed-value lists per column, uploaded from geodatabases or maintained by hand |
| Documents | Document upload, AI classification / extraction, linking to assets |

Verifyd has no mobile client, and it does not use the search or messaging infrastructure that other
products in the same repository use.

## System context

```mermaid
flowchart TB
    U[QA/QC engineers,<br/>document controllers,<br/>data managers] -->|browser| V[Verifyd web platform]
    V --> PG[(PostgreSQL<br/>per-project schemas)]
    V --> MG[(MongoDB<br/>staging + metadata)]
    V --> OS[(Object storage<br/>documents)]
    V --> EX[Shared export service<br/>Excel / PDF]
    V <-->|MCP + inference| GW[AI gateway]
    GW <--> DT[Document-tools service<br/>Java / Spring AI, MCP]
    GW <--> SDE[Extraction service<br/>Python / FastAPI]
    SDE --> VEC[(PostgreSQL + pgvector<br/>exemplars, feedback)]
    DT --> LLM[Vision / text LLM<br/>cloud or local]
    SDE --> LLM
    EXT[External AI agents /<br/>chat clients] <-->|MCP| GW
```

## Component view

```mermaid
flowchart LR
    subgraph Web["Web tier"]
        Views[HTML views + JS page modules]
        REST[REST controllers]
        WS[WebSocket: progress]
    end
    subgraph Pipeline["Data pipeline"]
        Up[Uploaders:<br/>CSV / Excel / Access / GDB]
        InS[In-source manager<br/>one record per upload]
        Tr[Transformer chain executor]
        Val[Validation processor manager]
        St[Status workflow + queues]
        Gap[Gap report manager]
    end
    subgraph Model["Governance"]
        RS[Rulesets + structural rules]
        Dom[Domains]
        Rel[Entity relations]
        Sp[Spatial rules + routes]
    end
    subgraph Docs["Documents"]
        DL[Document linking flow]
        AC[Auto-classification]
        M[Deterministic matcher]
    end
    subgraph AIL["AI layer"]
        MCPS[MCP tool server]
        AG[Agents + tool registry]
        GC[Gateway client]
    end
    Views --> REST
    REST --> Up --> InS --> Tr --> Val --> St
    Val --> Gap
    RS --> Val
    Dom --> Val
    Rel --> Tr
    Sp --> Val
    REST --> DL --> AC --> GC
    DL --> M
    AG --> GC
    MCPS --> AG
    Up -.-> WS
```

## Data flow: from file to TVC record

```mermaid
sequenceDiagram
    participant User
    participant Upload as Uploader
    participant Stage as Staging (incoming)
    participant Chain as Transformer chain
    participant Rules as Validation processors
    participant Flow as Status workflow
    participant Master as Master data
    participant Report as Gap report

    User->>Upload: upload CSV / Excel / MDB / GDB
    Upload->>Stage: rows per entity, geometry, initial status
    Upload-->>User: live progress (WebSocket)
    User->>Chain: run configured transformers (optional)
    Chain->>Stage: computed / generated / reshaped rows
    Stage->>Rules: validate against the ruleset
    Rules->>Stage: error annotations per record and column
    User->>Flow: approve / discard / revalidate
    Flow->>Master: approved records
    Flow->>Flow: action history (who, what, when)
    User->>Report: generate gap report
    Report-->>User: completeness % and error categories per entity
```

## Key design decisions

| Decision | Rationale |
|---|---|
| **Staging before master data** | Uploaded data is never trusted directly. Every record waits in a staging area, is validated, and needs a person to approve it before it becomes master data. |
| **Schema per project, partition per upload** | Projects follow different rulebooks. Partitioning by upload makes re-processing or removing a single file cheap and contained. |
| **Ruleset as configuration** | Entities, keys, domains and rules are data, not code, so each project's model is configured without a release. |
| **Transformers declare their needs** | The chain executor knows up front which data, rules and relations to load and which columns must exist. Invalid chains fail fast. |
| **AI outside the core, behind a gateway** | Document AI runs in separate services. Verifyd reaches them only through the gateway, using its own product key, so model choice, quotas and authorisation live in one place. |
| **Humans own every regulated change** | AI results land as *pending*. Approvals, links and classifications only become final after a person confirms them. |
| **Exports through a shared service** | Grid-to-Excel and HTML-to-PDF go through a common export service (with caching) that several products share. |
