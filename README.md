# 💬 Financial Services Operations Assistant (NL2SQL)

> Ask operational questions in plain English and get governed answers from SQL Server.

**GenAI** · **Highlight:** Reduced manual SQL analysis

`Python` · `FastAPI` · `SQL Server` · `LLM` · `RAG` · `NL2SQL`

## Overview

| | |
|---|---|
| **Problem** | Business and operations users needed scheduler and operational insights without writing, or requesting, ad-hoc SQL. |
| **Solution** | A conversational service that routes each question by intent, grounds the model in schema and enterprise context, checks the generated SQL for safety, and returns a business-readable answer. |
| **Users** | Operations users, production-support analysts and business stakeholders |

## Impact

- Reduced manual SQL analysis
- Self-service access to scheduler and operational data

## Architecture

```mermaid
flowchart TB
  U([👤 Operations user]):::io --> API[⚡ FastAPI service<br/>input validation]:::app
  subgraph ORCH[Orchestration]
    API --> R{Intent router}:::app
    R -->|known intent| K[Predefined query path]:::app
    R -->|open question| C[(📚 Schema and<br/>enterprise context)]:::data
    C --> L[🧠 LLM<br/>SQL generation]:::ai
  end
  K --> G{{🛡️ SQL safety layer}}:::guard
  L --> G
  G -->|approved read| DB[(🗄️ SQL Server)]:::data
  DB --> N[Result normalizer]:::app
  N --> A([📊 Readable insight]):::io
  classDef io fill:#E3F2FD,stroke:#1565C0,color:#0D2B45,stroke-width:2px
  classDef app fill:#E0F7FA,stroke:#00838F,color:#0D2B45
  classDef ai fill:#EDE7F6,stroke:#5E35B1,color:#0D2B45,stroke-width:2px
  classDef data fill:#FFF3E0,stroke:#EF6C00,color:#0D2B45
  classDef guard fill:#FFEBEE,stroke:#C62828,color:#0D2B45,stroke-width:2px
```

## End-to-end call flow

```mermaid
sequenceDiagram
  autonumber
  actor U as Operations user
  participant A as FastAPI service
  participant R as Intent router
  participant C as Context retrieval
  participant L as LLM
  participant G as SQL safety layer
  participant D as SQL Server
  U->>A: Ask an operational question
  A->>R: Validated request
  alt Known intent
    R->>G: Query for the matched intent
  else Open question
    R->>C: Request schema and domain context
    C->>L: Question with grounding context
    L->>G: Candidate SQL
  end
  G->>D: Approved read operation
  D-->>A: Result set
  A-->>U: Business-readable answer
```

## AI and engineering concepts

| Concept | How it applies |
|---|---|
| **Retrieval-augmented generation** | Schema and domain context are supplied to the model so SQL is grounded in real structures. |
| **Hybrid routing** | A deterministic path serves known intents, and the LLM handles open questions. |
| **Guardrails** | Generated SQL is treated as untrusted until the safety layer has checked it. |

### Step by step

1. Operations user asks for scheduler or operational insight.
2. Receive request and apply input validation.
3. Match a known intent or route the request to the LLM path.
4. Retrieve relevant schema and enterprise context for grounding.
5. LLM creates a candidate SQL statement and response plan.
6. Validate the candidate against query-safety rules.
7. Execute the approved read operation against SQL Server.
8. Normalize results and present a business-readable response.

## Tech stack

| Layer | Technology |
|---|---|
| API | Python, FastAPI |
| Data | SQL Server |
| AI | LLM-based NL2SQL, RAG context retrieval |

## Techniques used

- Natural-language-to-SQL generation
- Intent routing
- Schema and context grounding
- SQL safety validation
- Result normalization

## Hybrid search and reranking (proposed design)

This is a suggested retrieval upgrade, not a documented part of the delivered solution.

```mermaid
flowchart LR
  Q([Query]):::io --> B[BM25 keyword search]:::app
  Q --> V[Vector search]:::ai
  B --> F[Reciprocal rank fusion]:::app
  V --> F
  F --> R[Cross-encoder reranker]:::ai
  R --> C[Top-k context to LLM]:::io
  classDef io fill:#E3F2FD,stroke:#1565C0,color:#0D2B45,stroke-width:2px
  classDef app fill:#E0F7FA,stroke:#00838F,color:#0D2B45
  classDef ai fill:#EDE7F6,stroke:#5E35B1,color:#0D2B45,stroke-width:2px
  classDef data fill:#FFF3E0,stroke:#EF6C00,color:#0D2B45
  classDef guard fill:#FFEBEE,stroke:#C62828,color:#0D2B45,stroke-width:2px
```

- **Hybrid search:** keyword search catches exact table and column names, while vector search matches meaning across schema and domain documents.
- **Fusion:** reciprocal rank fusion merges the two rankings without having to compare their raw scores.
- **Reranking:** a cross-encoder rescores a short candidate list so only the most relevant items reach the model.
- **How to prove it helps:** compare recall@k, MRR and latency for vector-only, hybrid, and hybrid with reranking.

## Evals (proposed)

| Metric | What it measures |
|---|---|
| SQL execution accuracy | Generated query returns the expected result |
| Schema grounding rate | Only real tables and columns are referenced |
| Unsafe query rejection | Write or invalid SQL is blocked |
| RAG Retrieval Accuracy | Retrieved Context is correct or not|
| System Prompt | System Prompt returns desired results or not |
| p95 latency | Response time |

## Observability (proposed)

| Stage | Signals to capture |
|---|---|
| Routing | Intent path taken |
| Retrieval | Context items and scores |
| Generation | Model latency and tokens |
| Execution | Validation outcome, duration, row count |

## Safety and guardrails (recommended)

Read-only access, allowlisted operations, query validation, bounded result sizes and redacted logs.

## Production hardening (next steps)

- Trace routing, retrieval, validation and execution stages
- Bound result sizes and redact logs

---
*Sanitized case study. No proprietary code, data or internal identifiers are included.*

[← Back to portfolio](../../README.md)
