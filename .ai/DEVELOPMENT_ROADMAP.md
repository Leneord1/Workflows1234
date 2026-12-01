# Development roadmap

## Milestone 1: Foundation
Repository conventions, Docker Compose, Java API skeleton, Python worker skeleton, PostgreSQL migrations, health checks.

## Milestone 2: Ingestion
Upload API, checksum, quarantine, object storage adapter, supported-format detection, parser worker contracts.

## Milestone 3: Normalization
Canonical document tree, source locators, parser warnings, OCR adapter, spreadsheet formula/value preservation.

## Milestone 4: Deterministic analysis
Schema checks, duplicate detection, required fields, type/range/reference checks, configurable project rules.

## Milestone 5: Model gateway
Provider-neutral chat and embedding interfaces, structured output validation, redaction policy, provider configuration.

## Milestone 6: Findings and review
Mandatory ordered report, findings API, individual decisions, stale approval invalidation, audit events.

## Milestone 7: RAG
Corpus registration, chunking, hybrid retrieval, project filters, authority ranking, citation validation, retrieval evaluation.

## Milestone 8: Correction execution
Plan generation, per-edit approval, typed operations, derived output, idempotency, change manifest.

## Milestone 9: Verification
Structural/content/rule/documentation checks, regression diff, final human review, rollback by regeneration.

## Milestone 10: Hardening
Security tests, load tests, retention and cleanup, observability, backup/restore, deployment documentation.

Each milestone must include tests, migration notes, API contract updates, and operational documentation. Do not start automated execution before approval and audit controls are complete.
