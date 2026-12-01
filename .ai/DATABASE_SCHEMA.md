# Database schema

PostgreSQL is the authoritative metadata store. Use UUID primary keys, UTC timestamps, foreign keys, and project-scoped indexes. Store large file bodies in object storage.

## Core tables

| Table | Key fields |
|---|---|
| projects | id, name, owner_id, config_version, created_at |
| project_members | project_id, user_id, role |
| workflows | id, project_id, state, idempotency_key, created_by, created_at, updated_at |
| documents | id, workflow_id, filename, media_type, sha256, object_key, parser_status |
| document_versions | id, document_id, version, sha256, object_key, parent_version_id |
| document_elements | id, document_version_id, element_key, parent_key, element_type, locator_json, content_json |
| project_rules | id, project_id, version, rules_json, enabled, created_at |
| findings | id, workflow_id, document_version_id, element_key, category, severity, status, confidence, finding_version, payload_json |
| evidence | id, finding_id, source_document_id, chunk_id, citation_json, relevance_score |
| approvals | id, subject_type, subject_id, subject_version, source_sha256, decision, reviewer_id, comment, decided_at |
| execution_plans | id, workflow_id, plan_version, status, created_at |
| planned_edits | id, plan_id, finding_id, edit_version, target_locator_json, operation_json, status |
| changes | id, workflow_id, planned_edit_id, before_json, after_json, output_document_version_id, applied_at |
| verification_results | id, workflow_id, target_type, target_id, status, checks_json, created_at |
| audit_events | id, project_id, workflow_id, actor_id, event_type, payload_json, created_at |
| sessions | id, workflow_id, status, expires_at, cleanup_status |
| retrieval_chunks | id, project_id, source_document_id, source_version, chunk_text, metadata_json, embedding |

## Constraints and indexes

- Unique `(project_id, idempotency_key)` for workflow creation where key is present.
- Unique `(document_id, version)`.
- Unique `(document_version_id, element_key)`.
- Index findings by `(workflow_id, category, severity, status)`.
- Index approvals by `(subject_type, subject_id, subject_version)`.
- Index audit events by `(workflow_id, created_at)`.
- Enforce project ownership through joins and authorization checks; do not rely on client-supplied project IDs.
- Store approval source checksum and subject version. Reject execution if either is stale.
- Audit events are append-only to application roles.

## Data types

Use JSONB for locators, normalized values, rule definitions, operation payloads, and check details. Avoid storing arbitrary executable code in JSONB. Store embeddings in pgvector only when enabled.

## Retention

Define configurable retention by project and data class. Original documents, derived documents, audit events, embeddings, and ephemeral redaction maps may have different retention requirements. Legal holds override automated expiry. Record deletion jobs and outcomes.
