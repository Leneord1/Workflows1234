# REST API specification

Base path: `/api/v1`. All endpoints require authenticated access unless explicitly configured otherwise. Every resource is project-scoped and authorization-checked.

## Conventions

- JSON request/response bodies.
- UUID identifiers.
- UTC timestamps in RFC 3339 format.
- `Idempotency-Key` required for upload finalization, approval commands, execution, and publish operations.
- `ETag` or explicit version fields for mutable resources.
- Use 409 for stale versions or invalid state transitions.
- Use 422 for semantically invalid requests.
- Use 413 for upload size violations.
- Use 415 for unsupported media.
- Use 202 for accepted asynchronous work.
- Paginate collection endpoints.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | /projects | Create project |
| GET | /projects/{projectId} | Read project |
| PUT | /projects/{projectId}/rules | Replace project rule configuration |
| POST | /projects/{projectId}/workflows | Create workflow |
| POST | /workflows/{workflowId}/documents | Upload document |
| GET | /workflows/{workflowId} | Workflow status |
| GET | /workflows/{workflowId}/report | Ordered findings report |
| GET | /workflows/{workflowId}/findings | Paginated findings |
| GET | /findings/{findingId} | Finding details and evidence |
| POST | /findings/{findingId}/decision | Record individual HITL decision |
| POST | /workflows/{workflowId}/evidence-search | Search approved supporting corpus |
| POST | /workflows/{workflowId}/plans | Generate correction plan |
| GET | /plans/{planId} | Read proposed edits |
| POST | /edits/{editId}/decision | Approve/reject/modify one edit |
| POST | /workflows/{workflowId}/execute | Execute approved edits |
| GET | /workflows/{workflowId}/changes | Read change manifest |
| POST | /workflows/{workflowId}/verify | Start verification |
| GET | /workflows/{workflowId}/verification | Verification report |
| POST | /workflows/{workflowId}/final-review | Record final human review |
| POST | /workflows/{workflowId}/cleanup | Request ephemeral-data cleanup |
| GET | /workflows/{workflowId}/audit | Read audit events |

## Decision request

```json
{
  "decision": "APPROVED",
  "findingVersion": 3,
  "sourceSha256": "hex-encoded-sha256",
  "comment": "Validated against current policy"
}
```

Decision enum: PENDING, APPROVED, MODIFIED, REJECTED, DEFERRED. MODIFIED requires a validated replacement payload. Decision must include the version and checksum shown to the reviewer.

## Edit approval request

```json
{
  "decision": "APPROVED",
  "editVersion": 1,
  "sourceSha256": "hex-encoded-sha256",
  "comment": "Approved exact replacement"
}
```

One request applies to one edit. No implicit approval of sibling edits.

## Error response

```json
{
  "type": "https://example.invalid/problems/stale-version",
  "title": "Stale resource version",
  "status": 409,
  "detail": "Source changed after review. Approval is no longer valid.",
  "traceId": "uuid"
}
```

Use RFC 9457 Problem Details in production, with a real service URI.

## Security

Authenticate every request. Authorize by project membership and role. Enforce upload limits, content validation, rate limits, CSRF controls where cookie authentication is used, and audit all decision/execution actions. Never expose storage keys, provider secrets, or raw redaction maps.
