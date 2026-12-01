# Deployment

## Portable deployment

Docker Compose is the baseline deployment. Kubernetes is a later deployment target and must use the same container contracts and externalized configuration.

## Services

- diccp-api: Spring Boot REST API and orchestrator.
- document-worker: Python processing workers.
- postgres: metadata, audit, and optionally pgvector.
- object-storage: local volume or S3-compatible endpoint.
- vector-store: optional Qdrant when not using pgvector.
- queue: durable broker adapter for asynchronous work.

## Operational requirements

- Persistent encrypted volumes for database and object storage.
- Health/readiness probes.
- Resource limits for workers.
- Non-root containers and read-only root filesystem where feasible.
- Separate service identities and credentials.
- Network segmentation; workers do not need broad inbound access.
- Automated backups and restore drills.
- Centralized metrics, traces, and redacted logs.
- Configurable retention and scheduled cleanup jobs.

## Environments

Development may use local storage and local models. Staging must mirror production policy. Production secrets must come from a secret manager or orchestrator secret facility.

## Upgrade strategy

Use backward-compatible database migrations. Pin container versions. Back up before schema migration. Keep API contracts versioned under /api/v1. Rebuild vector indexes when embedding model or dimension changes. Preserve old document and rule versions for audit.

## Recovery

Document procedures for database restore, object-store restore, queue replay, worker drain, provider outage, credential rotation, and cleanup backlog. Never replay execution without checking idempotency keys and approval validity.
