# MCP and AI agent integration

Verifyd exposes its data model, gap reports, validation results and document workflows to AI agents
through the **Model Context Protocol (MCP)**. Users can ask questions such as "why did these welds fail?",
"how complete is the pipe entity?" or "which documents are still unlinked?" and get answers grounded in the
project's own data, with the same permissions they have in the UI.

## Topology

```mermaid
flowchart LR
    subgraph Verifyd
        CHAT[In-app chat] --> AG[Agent runtime<br/>agent specs + tool loop]
        AG --> GC[Gateway client]
        MCPS[MCP tool server<br/>Verifyd tools]
        MCPS --> CORE[Verifyd services<br/>as the signed-in user]
    end
    GC -->|inference<br/>OpenAI-compatible| GW[AI gateway]
    GC -->|MCP tools/list, tools/call<br/>+ user token| GW
    GW -->|proxy, user token → auth| MCPS
    GW --> DT[Document tools MCP]
    GW --> SH[Shared tools:<br/>memory, document library, utilities]
    GW --> LLM[LLM]
    EXT[Other MCP clients] --> GW
```

- Verifyd serves its tools as an **MCP server over Streamable HTTP**. Only the AI gateway calls it.
- The gateway authenticates Verifyd by its **product key** and works out product, tenant and permissions
  from that key. Verifyd never states them itself.
- When a tool needs user data, the **user's own token** travels with the call, and the gateway turns it into
  the request's authorisation. Every tool therefore runs **as the signed-in user**, under Verifyd's normal
  sign-in and project checks.
- Tool names are **discovered from `tools/list`**, never hard-coded, so the gateway can add, prefix or
  withhold tools without a Verifyd release.
- Errors follow the gateway's contract: retry once on *service unavailable*, never retry *forbidden*, and
  back off on *rate limited*. A refused tool comes back to the model as text, so it can explain the refusal.

## Tool catalogue

About 60 Verifyd tools, grouped by domain. Most are read-only.

| Group | Example tools | What they expose |
|---|---|---|
| **Projects** | list my projects | Projects the user can access |
| **Data model** | list entities, get entity spatial type, get identifiers, get all domain values, get domain upload history, get doc-type configuration, list unconfigured doc types | Entities, unique keys, domains, doc-type ↔ column mapping |
| **Validation** | explain record validation, get column rule, list allowed values, list constrained columns, get error-type distribution, get entity health, get errors by entity, get record history, get business rules | Why a record failed, rule definitions, error distributions, audit history |
| **Spatial** | get active ruleset, list spatial rules, get spatial columns, get entity relationships, get relationship condition, list datasets | Geometry rules and tolerances, relations |
| **Gap reports** | has gap report, get gap report age, get data completeness, list data gaps, list error categories, list flagged errors, list uploaded files | TVC completeness and its freshness |
| **Document query** | list document types, get document counts, list documents, get extracted data, get classification progress, get document links, list linking rules, get link candidates | Document status, extraction results, matcher candidates |
| **Document workflow** *(mutating)* | classify / reclassify, accept classification, save classification feedback, move to type, extract / correct / save / retry / stop extraction, confirm links, regenerate suggestions, unlink | Staging and confirming AI document work |

## Agents

An agent is a system prompt plus an explicit **set of tools**. Every agent shares one domain grounding
(Verifyd's vocabulary and its rules of engagement), so facts cannot drift between agents.

| Agent | Focus | Access |
|---|---|---|
| Data quality / reporting | Gap reports and completeness, plus document coverage | Read-only |
| Data collaborator | Uploads, staged data, errors, why a record failed | Read-only |
| Spatial | Geometry rules behind map flags (tolerances, relations) | Read-only |
| Data model | Rules, domains, entities, doc-type mapping | Read-only |
| Documents | Document status, extraction and link questions | Read-only |
| Document workflow / assistant | Running classification, extraction and linking with the user | Mutating; only registered when writes are enabled, and only in the in-app chat |

## Safety model

```mermaid
flowchart TD
    A[Model asks for a tool] --> B{Tool in this<br/>agent's set?}
    B -->|no| X1[Not visible: no schema,<br/>cannot be called]
    B -->|yes| C{Service in<br/>read-only mode?}
    C -->|yes, tool mutates| X2[Refused at the<br/>HTTP layer]
    C -->|no / read tool| D{User permitted?}
    D -->|no| X3[403 → explained<br/>as a permissions matter]
    D -->|yes| E[Runs as the user]
    E --> F{Mutation?}
    F -->|yes| G[Result staged as PENDING<br/>→ person confirms in the UI]
    F -->|no| H[Answer grounded in tool output]
```

1. **Tool access is the security boundary.** An agent cannot misuse a tool it never sees.
2. **Absent, not restrained.** In read-only mode (the default) the mutating agent is not registered at
   all: no entry, no name to select, no tool schemas. Showing it with its tools stripped would advertise a
   workflow it cannot carry out.
3. **Defence in depth.** The HTTP layer refuses writes in read-only mode regardless of agent
   configuration, because configuration can drift and the transport check cannot.
4. **The human gate.** AI output lands as *pending*. Agents may stage work but never present it as
   accepted, never approve records, and never invent a document link the deterministic matcher did not
   propose.
5. **Honest failures.** Prompts tell agents to separate *refused* (permissions) from *unreachable*
   (infrastructure) and never to guess between them.
6. **Freshness before figures.** Before quoting completeness, the reporting agent checks that a gap report
   exists and says how old it is.

## Agent loop

The loop follows the gateway's integration guide. The model requests a tool, Verifyd calls it through the
gateway, adds the result to the conversation and asks again, until the model answers. Each tool call is
streamed to the UI as progress ("tool: name"), so users can see what the agent is doing. Conversation state
is kept per chat session.

## Why MCP

- **One integration surface.** The same tools serve the in-app chat, other MCP clients and other
  products' agents through the gateway.
- **Governed access.** The gateway centralises keys, tool authorisation per product, model routing and
  observability.
- **Grounded answers.** Agents answer from the governed data model and rules, not from the model's own
  general knowledge, which matters when the answers concern regulated records.
