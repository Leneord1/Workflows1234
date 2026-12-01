# ADR-0001: Portable API-first modular architecture

- Status: Accepted
- Date: 2026-11-30

## Context

The platform must support heterogeneous document formats, human-controlled corrections, multiple model providers, configurable storage, and portable deployment. Provider-specific and storage-specific implementations must not leak into workflow domain logic.

## Decision

Use Java 21/Spring Boot for API and workflow orchestration. Use Python 3.12 workers for document parsing and processing. Define interfaces for model, object storage, vector storage, and queue providers. Use PostgreSQL as source of truth. Deploy with Docker Compose initially.

## Consequences

- Adapters add initial implementation work but reduce vendor lock-in.
- Worker boundary allows independent scaling and parser dependencies.
- PostgreSQL simplifies initial metadata and vector deployment when pgvector is selected.
- External provider privacy guarantees remain provider-specific and must be disclosed.
- Kubernetes support can be added without changing domain contracts.
