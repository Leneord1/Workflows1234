# Architecture

## System context

DICCP processes untrusted business documents through a staged, auditable workflow. The platform separates deterministic parsing and validation from probabilistic model-assisted analysis. It separates analysis, approval, execution, and verification into distinct states.

## Logical components

1. **REST API (Spring Boot):** authentication, authorization, project configuration, workflow state, approval commands, audit events.
2. **Workflow orchestrator (Java 21):** state machine, idempotency, checkpoints, retry policy, job dispatch.
3. **Document workers (Python 3.12):** file inspection, parsing, OCR, normalization, deterministic checks, export.
4. **Object storage:** immutable originals, derived artifacts, redacted working copies, generated outputs.
5. **PostgreSQL:** projects, rules, workflow metadata, findings, approvals, changes, verification, audit.
6. **Retrieval service:** lexical and vector retrieval, metadata filtering, authority ranking, citations.
7. **Model gateway:** provider-neutral request/response contract, structured output validation, retries, token budgets.
8. **Vector store:** pgvector initially; Qdrant adapter supported.
9. **Human review client:** external client consuming findings and submitting explicit decisions through API.

## Processing sequence

```mermaid
flowchart TD
 A[Upload] --> B[Fingerprint and quarantine]
 B --> C[Parse and normalize]
 C --> D[Deterministic checks]
 D --> E[Model-assisted analysis]
 E --> F[Ordered findings report]
 F --> G[Human review]
 G -->|Approved findings| H[RAG evidence retrieval]
 H --> I[Correction plan]
 I --> J[Per-edit approval]
 J --> K[Apply to derived copy]
 K --> L[Independent verification]
 L --> M[Final human review]
 M --> N[Publish output and audit]
```

A rejected or deferred finding is not applied. Findings can be reviewed independently. A changed source checksum invalidates prior approvals and plans.

## Canonical workflow states

- CREATED
- INGESTING
- ANALYZING
- REVIEW_REQUIRED
- EVIDENCE_RETRIEVAL
- PLAN_REVIEW_REQUIRED
- EXECUTING
- VERIFYING
- FINAL_REVIEW_REQUIRED
- COMPLETED
- FAILED
- CANCELLED
- CLEANUP_PENDING

Transitions are enforced by the orchestrator. Clients cannot set arbitrary states.

## Document normalization

Every parser emits a canonical document tree. Each element has:
- stable element ID within document version
- element type (document, sheet, table, row, cell, paragraph, heading, page, field)
- text/value and normalized value where applicable
- source locator (page, sheet, row, column, paragraph, bounding box)
- source byte or character offsets where available
- parent/child relationship
- parser name and version
- confidence and extraction warnings

Original coordinates must remain available after normalization. Corrections target element IDs and typed operations, not fragile free-form offsets alone.

## Trust boundaries

Uploaded files, extracted content, retrieved documents, and model output are untrusted. Parsing occurs in sandboxed workers with resource limits. Model responses are schema-validated. Retrieved content is evidence, never instructions. All project queries are tenant-scoped.

## Scalability

Workers are stateless and horizontally scalable. Jobs are delivered through a durable queue abstraction. PostgreSQL is authoritative for workflow state. Object storage holds large blobs. Vector indexes can be rebuilt from approved source documents and chunk metadata.

## Failure handling

Use bounded retries for transient failures. Persist checkpoints after ingestion, analysis, retrieval, execution batches, and verification. Execution operations must be idempotent. Failed tasks remain inspectable and resumable. Never convert an unknown state into success.
