# Deployment (generic)

This page describes the deployment shape in general terms. Environment names, hosts, credentials and
infrastructure details are left out on purpose.

## Topology

```mermaid
flowchart TB
    B[Browser] --> LB[Load balancer / ingress]
    LB --> APP[Verifyd application<br/>Spring Boot, container]
    APP --> PG[(PostgreSQL)]
    APP --> DOC[(Document store)]
    APP --> OBJ[(Object storage)]
    APP --> EXP[Shared export service<br/>+ Redis cache]
    APP --> GW[AI gateway]
    subgraph K8s["Container platform (Kubernetes)"]
        GW --> DT[Document-tools service]
        GW --> SDE[Extraction service]
        DT --> DOCL[Optional layout / OCR<br/>service]
        SDE --> VDB[(PostgreSQL + pgvector)]
    end
    GW --> LLM[Cloud or local LLM endpoints]
```

## Components

| Component | Packaging | Notes |
|---|---|---|
| Verifyd application | Executable JAR in a JRE-based container image | Spring profiles select the environment configuration |
| Shared export service | Container (Java 17, Spring Boot) | Grid-to-Excel and HTML-to-PDF with a cache; shared with other products |
| Document-tools service | Container on Kubernetes | Stateless, small memory footprint, reached only through the gateway |
| Extraction service | Container (Python / FastAPI) | Database migrations run with Alembic |
| AI gateway | Platform service | Product keys, MCP routes, tool authorisation, model routing |

## Environments

Changes are promoted through separate **QA** and **UAT** environments, each with its own configuration
profile and data. Document-AI features ship behind a **feature flag**, so they can be enabled per
environment once the release gates pass.

## Configuration and secrets

- Every endpoint, key and credential is supplied through environment variables or cluster secrets, never
  committed to source control.
- Behind the gateway, the gateway adds the backend service key, so products never hold it. Each product
  holds only its own gateway key.
- Services that download files by URL accept HTTPS only, from an allow-list of hosts, without following
  redirects, and with a size cap, so they cannot be used to reach internal addresses.

## Operations

| Concern | Approach |
|---|---|
| Health | Health endpoints on each service for liveness and readiness probes |
| Observability | Application logs; per-request LLM tracing for document AI (model calls, tokens, latency) |
| Cost control | Deterministic text extraction before any model call; blank-page skipping; optional page caps |
| Long jobs | Background processing with persisted progress (ingestion, gap reports, classification) and WebSocket updates; administrators can stop runaway jobs |
| Data safety | Staging before master data; per-upload partitions make re-processing contained |
| Testing | Unit and end-to-end tests with fake model clients, so CI spends no tokens; evaluation scripts against labelled documents for accuracy gates |
