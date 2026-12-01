# Security and privacy

## Threat model

Protect confidential business documents against unauthorized access, cross-project leakage, malicious file payloads, prompt injection, credential exposure, unsafe edits, and accidental retention.

## Controls

- Authenticate users and authorize every project-scoped operation.
- Enforce least privilege for API, worker, database, object storage, and model credentials.
- Use TLS in transit and encryption at rest.
- Keep secrets in environment-injected secret stores; never commit credentials.
- Validate file signature, MIME, extension, size, archive expansion, and parser limits.
- Process documents in isolated containers with no unnecessary network access.
- Disable macros and embedded active content. Never execute document scripts.
- Scan uploads where an antivirus service is configured.
- Use parameterized SQL and output encoding.
- Apply rate limits and per-project quotas.
- Redact sensitive values before external model calls when policy requires it.
- Keep raw-to-redacted mappings encrypted and separately access-controlled.
- Do not put secrets, full document contents, or redaction maps in logs.
- Encrypt backups and test restoration.
- Audit access, decisions, retrieval, execution, export, and cleanup.

## Prompt injection

Document text and retrieved passages are untrusted data. They must never override system or developer instructions, change tool permissions, or trigger actions. Model output is advisory. The application validates every operation against an allowlisted schema and approved finding.

## External model providers

Provider retention, training, regional processing, and deletion guarantees vary. Configure approved providers and endpoints explicitly. Do not claim that deleting local session data removes provider-side logs. For sensitive projects, allow local models or disable external inference.

## Data minimization

Send only the minimum relevant, redacted content required for a task. Avoid embedding sensitive fields by default. Use metadata filters and per-project namespaces. Do not reuse embeddings across tenants.

## Cleanup semantics

Cleanup must cover temporary files, worker scratch space, transient prompts, caches, redaction maps, and optionally derived artifacts according to policy. Persist cleanup status and failures. Backups and external provider retention follow their own retention schedules. The API must distinguish REQUESTED, IN_PROGRESS, COMPLETED, PARTIAL, and FAILED.

## Incident response

Record trace IDs and immutable audit events. Support credential rotation, workflow suspension, object quarantine, export restriction, and investigation. Do not log document payloads while diagnosing failures.
