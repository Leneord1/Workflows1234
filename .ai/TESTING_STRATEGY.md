# Testing strategy

## Test layers

- Unit: parsers, normalizers, rules, scoring, state transitions, approval binding, redaction.
- Contract: API schemas, model adapters, object storage, vector store, worker messages.
- Integration: PostgreSQL, object storage, queue, retrieval, model gateway.
- End-to-end: complete upload-to-final-review workflow.
- Security: tenant isolation, authorization, malicious files, prompt injection, secrets leakage.
- Performance: large files, concurrent workflows, retrieval latency, worker saturation.
- Recovery: retries, duplicate messages, worker termination, partial execution, cleanup failure.

## Positive cases

- Parse supported CSV, JSON, XLSX, PDF, DOCX.
- Detect exact duplicate files and rows.
- Identify configured invalid values.
- Retrieve authoritative passages with valid citations.
- Approve one finding and generate a plan.
- Approve an individual edit and apply to derived output.
- Verify output and retain complete audit history.
- Re-run idempotent requests without duplicate changes.

## Negative cases

- Reject unsupported or signature-mismatched files.
- Reject archive bombs and oversized uploads.
- Reject malformed model output and unknown citation IDs.
- Prevent cross-project retrieval and resource access.
- Reject stale approvals after source or proposal changes.
- Prevent execution of rejected, pending, or deferred edits.
- Prevent unapproved sibling edits in same plan.
- Detect output changes not represented in approved manifest.
- Block completion on failed required verification.
- Report partial cleanup when provider retention cannot be controlled.

## Test fixtures

Use synthetic documents with known expected findings. Include scanned PDFs, malformed spreadsheets, formulas, Unicode, mixed languages, duplicate records, edge-case numeric distributions, and adversarial prompt-injection strings. Never use production customer documents as default fixtures.

## Quality gates

Require deterministic test coverage for all state transitions and edit operations. Add regression fixtures for every fixed defect. Run dependency and container vulnerability scans. Keep model evaluations separate from deterministic CI gates to avoid nondeterministic builds.
