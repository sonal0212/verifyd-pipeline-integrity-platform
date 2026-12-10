# Data quality, compliance and TVC gap reports

The point of Verifyd is to show that every regulated pipeline record is **Traceable, Verifiable and
Complete (TVC)**, and where it is not, to show exactly why. This page covers the four mechanisms behind
that: validation processors, domain constraints, rule-driven status workflows and audit trails. Together
they produce the TVC gap report.

## How TVC maps to the platform

| TVC property | What makes it true in Verifyd |
|---|---|
| **Traceable** | Every record keeps its source upload (in-source), the user who created it and when, its status history, and every action taken on it. Every document link names the asset record it evidences. |
| **Verifiable** | Records are linked to supporting documents (material test reports, NDT, hydrotest, welder certificates). Missing or orphaned documents are reported as errors. |
| **Complete** | Mandatory attributes, domains, keys, references and continuity along the route (no chainage gaps) are all validated. Completeness is reported per entity as a percentage. |

## Validation processors

Validation runs as a chain of independent processors over staged records. Each one writes **error
annotations** with a scope (a single **column** or the whole **row**) and an **error category**.

```mermaid
flowchart LR
    S[(Staged records)] --> H[Header] --> ST[Structural] --> U[Uniqueness /<br/>composite key]
    U --> R[Referential /<br/>referential attribute] --> CMP[Comparison /<br/>concatenation]
    CMP --> SP[Spatial / geometry /<br/>buffer] --> CH[Chainage / gap /<br/>M-value / route]
    CH --> DOC[Document validation] --> A[(Error annotations)]
```

| Processor | Checks | Example error categories |
|---|---|---|
| Header | Uploaded columns against the entity definition | Table metadata |
| Structural | Required, length, data type, precision, scale, pattern, domain | Mandatory, length, data type, precision, scale, pattern |
| Uniqueness / composite key | The entity's identifier is unique within and across uploads | Identifier, uniqueness |
| Referential / referential attribute | Values exist in a related entity; related attributes agree | Referential |
| Comparison | Cross-field rules (one value greater than, less than or equal to another) | Comparison |
| Concatenation | Derived identifiers equal the concatenation of their parts | Concatenation |
| Spatial / geometry / buffer | Geometry is valid, of the right type, and within tolerance of related features | Spatial |
| Chainage / gap | Stationing is continuous and ordered along the route; no gaps or overlaps | Chainage, chainage gap, gap |
| M-value | Measures exist, lie within the route, and stay consistent across related entities | M-value validation, existence, across |
| Route | The record's route is configured and consistent | Route validation |
| Document | Required supporting documents are present; no documents left orphaned | Missing document, document validation, orphaned document |
| Data integrity | Consistency of staged data against approved master data | Item conflict |

Rules are configuration within the project's ruleset: structural rules per column, business rules,
referential and spatial rules, and seed rules for new projects. Rulesets can be copied between projects.
Reviewers can also raise **manual errors** on a record. Validation errors can trigger email notifications
to configured groups.

## Domain constraints

Domains are the allowed values for coded columns. Verifyd:

- imports domains from File Geodatabases and lets users maintain them in a dedicated screen;
- compares incoming values against **approved** domain values only, so a value still waiting for review
  cannot be used to validate data;
- keeps a domain upload history, so it is clear which file introduced which values.

## Rule-driven status workflows

Every staged record moves through a configurable state machine. Statuses, transitions, actions and the
user groups allowed to perform them are configured per project in the Configuration screens. The diagram
shows a simplified, illustrative flow; real projects configure their own status names and steps.

```mermaid
stateDiagram-v2
    [*] --> Uploaded: ingestion (initial status)
    Uploaded --> Validated: validation run
    Validated --> InReview: queued for a reviewer group
    InReview --> Approved: APPROVE (human gate)
    InReview --> Discarded: DISCARD
    InReview --> Validated: REVALIDATE after fixes
    Validated --> Validated: REVALIDATE
    Approved --> [*]: master data
    Discarded --> [*]
```

- **Approve** moves a record into master data. It is a deliberate human gate, and AI agents cannot
  perform it.
- **Discard** removes a staged record. **Revalidate** runs every check again after corrections (for
  example after a find-and-replace across a column).
- **Queues** route work to user groups, and **notifications** tell those groups about pending items and
  errors.
- Before an action runs, the workflow validates related entities, so a parent cannot be approved while
  its dependent records are inconsistent.

## Audit trail

| Trail | Records |
|---|---|
| Action history | Every workflow action: record, action, from/to status, user, time, comment |
| Incoming data history | Changes to staged records over time |
| Upload history | Every in-source with its file, user, time, status and per-entity results |
| Domain upload history | Which file introduced which domain values |
| User activity log | Page-level user activity, written asynchronously |
| Document history | Classification, extraction and linking attempts, including AI attempts and who accepted them |

## TVC gap reports

The gap report is the compliance deliverable. It scores an upload, or a route, against the project's rules.

```mermaid
flowchart TD
    A[Select upload or route] --> B[Queue gap report process]
    B --> C[Collect error annotations<br/>per entity and column]
    C --> D[Group by error category<br/>+ colour category]
    D --> E[Completeness % per entity]
    E --> F[Persist entity-wise results]
    F --> G[TVC dashboard charts]
    F --> H[Downloadable report<br/>Excel / PDF]
```

Each row of the report says **which entity, which column, what reason, and how many records** are affected.
The dashboard shows completeness per entity and the distribution of errors by category, with colour coding
so reviewers can see at a glance where to send the next effort. Reports can also be produced for approved
data, and for advanced queries.

**A gap report is a snapshot.** Uploading more data does not regenerate it. The platform records when each
report was generated, and the AI reporting agent is told to check that a report exists and how old it is
before quoting any figure. *No report* is not the same as *0% complete*.

## Engineering takeaways

- **Annotations, not rejections.** Bad rows are kept and annotated rather than dropped, so data quality
  can be measured, explained and fixed in place.
- **One rule source.** Validation, gap reports, the UI and the AI tools all read the same ruleset, so
  they can never disagree about what "valid" means.
- **The human gate is structural.** Approval is a workflow transition that needs a permitted user, not a
  flag that any component can set.
