# AI document recognition

Pipeline records are only *verifiable* if each asset is linked to the documents that evidence it. On a
construction project that means thousands of mill test reports, NDT reports, hydrotest records and welder
certificates, often scanned together into one PDF with no index. Verifyd's document recognition turns those
uploads into typed, field-extracted documents linked to asset records. A person stays in control of every
result that matters.

## Pipeline: split → classify → extract → link

```mermaid
flowchart LR
    U[Upload PDF bundle<br/>or single file] --> S[Split<br/>find document boundaries]
    S --> C[Classify<br/>each part's document type]
    C -->|confident| X[Extract<br/>mandatory fields per type]
    C -->|low confidence / unknown| R1[Human review<br/>accept / re-type / orphan]
    R1 --> X
    X --> M[Match<br/>deterministic matcher<br/>ranks asset records]
    M --> R2[Human review<br/>confirm links]
    R2 --> L[(Document ↔ asset links)]
    R1 -.confirmed corrections.-> V[(pgvector<br/>exemplars + lessons)]
    V -.nearest neighbours,<br/>guidance.-> C
```

### 1. Split

A multi-document PDF is divided into its separate documents.

- Each page's text is read first. Pages with a usable text layer cost no model call. Scanned pages are
  rendered to images and read by a vision model, and blank pages are detected and skipped.
- A model proposes which pages belong together. A new document starts where the title, document number or
  purpose changes.
- **Deterministic boundary guard.** The model's plan is checked against what the pages actually print:
  certificate or report numbers and "Page n of N" counters. Parts are cut or joined where the printed
  evidence clearly disagrees with the model, and every such change is reported as a warning.
- Every page ends up in exactly one part. Blank pages join the part before them, and pages the model
  missed are returned as an "unassigned" part instead of being lost.
- The user can accept the split, which promotes each segment to its own document, or keep the file as a
  single document.

### 2. Classify

Each document is assigned one of the **project's configured document types**.

- The model writes a description and its reasoning *before* choosing a type, and reports confidence on a
  fixed scale.
- Long documents are classified on their beginning and their end, where stamps, signatures and
  certification statements usually identify them.
- Type descriptions help the model tell close types apart.
- If nothing fits, the shared document service proposes a **new type name** rather than forcing a wrong
  one. The product decides what to do with it: Verifyd files such documents as **ORPHAN** for a person to
  classify.
- **Every classification is staged** as *pending acceptance*. Nothing is filed as final until a person
  accepts it.

### 3. Extract

For each document type, the project defines the **mandatory fields** to extract and how they map to
entity columns.

- The result is a structured record (or several records, for tabular documents) keyed exactly by the
  requested field names, with the label as printed in the document.
- **Grounding.** Every extracted value is checked against the page text the model was shown. Values that
  are not actually printed there are flagged, and the confidence score is reduced in proportion.
- **Second pass.** On single-record documents, fields that came back empty are asked for again on their
  own.
- **Closer look.** Fields the model was unsure of are re-read from a higher-resolution render, character
  by character (0/O, 1/I, 5/S, 8/B).
- Extraction attempts are **staged**. The user can correct the result in plain language, which re-runs
  extraction with the correction, and then saves one attempt as accepted.

### 4. Link

Linking is deliberately **not** done by the LLM. A deterministic matcher compares extracted rows with
asset records:

| Field kind | Comparison |
|---|---|
| Identifiers (heat numbers, weld IDs, serial numbers) | Exact identity on alphanumeric runs, aware of integers (leading zeros, separators) |
| Free text | Token-level fuzzy similarity above a threshold |
| Station ranges (for example hydrotest sections) | Range overlap |

A **key-field gate** rejects any record whose identifiers contradict the document. Surviving candidates
get a weighted confidence and are ranked. Only those above a suggestion threshold are shown, and the user
confirms which links to create. A wrong link reports coverage that does not exist, so the design favours
precision.

## Human review and the learning loop

```mermaid
sequenceDiagram
    participant AI as Classifier
    participant V as Verifyd
    participant P as Person
    participant Mem as pgvector store

    AI->>V: type + confidence + reasoning
    alt confident and agrees with past exemplars
        V->>P: staged as pending, ready to accept
    else low confidence / conflict / unknown
        V->>P: flagged for review (or filed as ORPHAN)
    end
    P->>V: accept, or re-type with a reason
    V->>Mem: confirmed example (embedding + type, tenant-scoped)
    V->>AI: correction saved as guidance for later calls
    Note over AI,Mem: New documents are checked against their nearest<br/>confirmed neighbours: the system learns new types<br/>from a handful of examples, without retraining
```

- **Confirmed corrections become memory.** When a person accepts or corrects a classification, the
  confirmed example is embedded (bge-m3-style embeddings) and stored in PostgreSQL with pgvector, scoped to
  the tenant. Every query filters by tenant first.
- **Nearest-neighbour cross-check.** A new document's classification is compared with its most similar
  confirmed examples. Agreement raises confidence; disagreement flags it for review.
- **Corrections as guidance.** "X was corrected to Y because …" lessons are shown to the model on later
  classify and split calls for that product. They steer the choice among allowed types but never add a type.
- **Cold start is safe.** With no exemplars the cross-check does nothing, so turning the feature on cannot
  make results worse than before.
- **No retraining.** New document types are learned from a few confirmed examples plus guidance. No model
  is fine-tuned.

## Services

| Service | Stack | Role |
|---|---|---|
| Verifyd document module | Java / Spring Boot | Upload, staging states, review UI, ORPHAN handling, matcher, links, audit |
| Shared document-tools service | Java / Spring AI, MCP over Streamable HTTP; Apache Tika, PDFBox, optional Docling | Product-independent `extract`, `classify`, `split`, `extract_fields` tools, plus taught rules and classification corrections, all scoped per calling product |
| Extraction service | Python / FastAPI, SQLAlchemy, Alembic, PostgreSQL + pgvector | Per-page split, rules-plus-LLM classification, strict-schema field extraction, feedback lessons and the pgvector exemplar store |
| AI gateway | — | Authenticates the product by its key, authorises which tools it may call, and routes model calls to a cloud or local vision LLM |

The document-tools service is **product-independent**: it holds no document types, fields or thresholds.
Each product sends its own allowed types, field definitions and guidance with every call, and keeps its own
workflow states. One service can therefore serve several products.

### Reading strategy: deterministic first

| Input | How it is read | Model cost |
|---|---|---|
| Office and text files | Text extraction library | None |
| PDF page with a text layer | The page's own text | None |
| Scanned PDF page, image | Rendered image → vision model (one call per page) | One call |
| Garbled scanner OCR layer | Detected and treated as an image | One call |
| Large drawings (A3+) | Rendered at a higher resolution so small print stays legible | One call |

Every result reports which method read each page, how many model calls it took and how many tokens it
used, so cost per document can be seen. Every request is traced (Langfuse-style per-request tracing), and
the evaluation tooling scores type accuracy, parts and pages found, and per-field right / wrong / missed /
invented against hand-labelled answer sheets.

## Release gates

The feature had go/no-go gates, measured on a labelled test set before release:

| Gate | Target |
|---|---|
| Split accuracy | ≥ 95% |
| Classification accuracy | ≥ 90% **per document type** |
| Latency | p95 < 60 s for a 20-page upload |

These are the acceptance targets the feature was built and evaluated against. They are listed here as
design requirements, not as reported production statistics.

## My contribution

I worked on the split → classify → extract → link pipeline and its human-review / pgvector learning loop.
I also wrote the first version of the shared document-tools service: the extraction, classification and
splitting tools as MCP tools, structured field extraction with a learning loop, deployment files and
model-gateway compatibility, and per-request LLM tracing. The service was later extended by the team
(accuracy checks, evaluation tooling, gateway cut-over).
