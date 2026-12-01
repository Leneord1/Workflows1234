# Acceptance criteria

A release is acceptable only when all applicable criteria pass.

## Ingestion
- [ ] Accept CSV, JSON, XLS, XLSX, XLSM, PDF, DOC, DOCX.
- [ ] Validate file signature, media type, size, and parser limits.
- [ ] Preserve immutable original and SHA-256.
- [ ] Retain source locators through normalization.

## Analysis
- [ ] Report sections appear in exact order: Duplicates, Errors and Anomalies, Correct Lines/Parts.
- [ ] Detect exact duplicates deterministically.
- [ ] Run configured project-specific validation rules.
- [ ] Distinguish anomaly from confirmed error.
- [ ] Attach confidence, source locator, evidence, and proposed remediation.

## Human review
- [ ] Every finding supports individual decision.
- [ ] Finding approval does not approve edits.
- [ ] Every edit requires separate approval.
- [ ] Stale source or proposal invalidates approval.
- [ ] Decisions are attributable and audited.

## Retrieval
- [ ] Search approved project documentation using hybrid retrieval.
- [ ] Enforce project and permission filters.
- [ ] Return citations with source version and locator.
- [ ] Reject fabricated citations and flag conflicting sources.

## Execution and verification
- [ ] Apply only approved operations.
- [ ] Never overwrite original.
- [ ] Produce change manifest and output checksum.
- [ ] Detect any output difference without approved edit.
- [ ] Run structural, content, rules, documentation, and regression checks.
- [ ] Require final HITL review for each applied edit.
- [ ] Block completion on required verification failure.

## Security and privacy
- [ ] No cross-project data leakage.
- [ ] No secrets or raw sensitive payloads in logs.
- [ ] Redaction occurs before external model submission when required.
- [ ] Cleanup reports exact outcome and limitations.
- [ ] External provider retention limitations are disclosed.

## Operations
- [ ] Jobs are resumable and idempotent.
- [ ] Backups and restore are tested.
- [ ] Worker resource limits are enforced.
- [ ] Audit history is append-only for application roles.
