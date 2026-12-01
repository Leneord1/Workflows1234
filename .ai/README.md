# Document Intelligence and Controlled Correction Platform (DICCP)

Version: 1.0.0  
Status: Architecture and implementation specification

DICCP is a portable, API-first workflow for inspecting documents, identifying duplicates and data-quality issues, proposing evidence-backed corrections, applying only human-approved changes, and independently verifying the result.

## Document map

- [Architecture](ARCHITECTURE.md)
- [Implementation specification](IMPLEMENTATION_SPEC.md)
- [API specification](API_SPECIFICATION.md)
- [Database schema](DATABASE_SCHEMA.md)
- [Security and privacy](SECURITY_AND_PRIVACY.md)
- [RAG design](RAG_DESIGN.md)
- [Human approvals](HITL_APPROVALS.md)
- [Verification](VERIFICATION.md)
- [Configuration](CONFIGURATION.md)
- [Testing strategy](TESTING_STRATEGY.md)
- [Deployment](DEPLOYMENT.md)
- [Development roadmap](DEVELOPMENT_ROADMAP.md)
- [Acceptance criteria](ACCEPTANCE_CRITERIA.md)
- [JSON schemas](schemas/)
- [Example project rules](rules/example-project-rules.json)
- [Architecture decision record](adr/0001-architecture-decisions.md)
- [Prompt contracts](prompts/README.md)

## Non-negotiable invariants

1. Never overwrite an original uploaded artifact.
2. Never apply a proposed edit without a distinct approval for that edit.
3. Bind every approval to the source checksum and proposal version.
4. Never treat model output as trusted or executable input.
5. Never invent documentation, citations, or evidence.
6. Isolate projects, workflows, and user sessions.
7. Do not classify statistical outliers as errors without project-specific validation.
8. Do not finalize a workflow while verification has blocking failures.
9. Report cleanup failures. Do not silently claim sensitive data was erased.
10. Preserve a complete, append-only audit trail.

## Selected platform decisions

- Portable Docker deployment.
- REST API as primary interface.
- Java 21 and Spring Boot orchestration.
- Python 3.12 document-processing workers.
- PostgreSQL metadata and audit storage.
- Pluggable vector store: pgvector or Qdrant.
- Pluggable object storage: local filesystem or S3-compatible storage.
- Provider-neutral model adapter layer.
- Human approval required before each mutation.

See the linked specifications for contracts, schemas, operational controls, and acceptance tests.
