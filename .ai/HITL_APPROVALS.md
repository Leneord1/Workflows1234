# Human-in-the-loop approvals

## Principle

No finding or edit is applied merely because a model proposed it. Each decision is explicit, attributable, versioned, and auditable.

## Finding decisions

- PENDING: no decision recorded.
- APPROVED: reviewer accepts finding and may permit evidence retrieval/planning.
- MODIFIED: reviewer supplies corrected finding details.
- REJECTED: finding is not accepted.
- DEFERRED: review postponed.

Finding approval does not approve a proposed document edit.

## Edit decisions

Every planned edit has its own approval record. An edit can be APPROVED, MODIFIED, REJECTED, or DEFERRED. A modified edit is revalidated and receives a new version requiring approval.

## Approval binding

Approval includes:
- reviewer identity and role
- subject type and ID
- subject version
- source document SHA-256
- decision timestamp
- optional comment
- exact approved operation or modification

If source checksum, target locator, operation, or proposal version changes, approval is stale. The application must request review again.

## Review presentation

Show original content, proposed content, source locator, severity, confidence, reason, supporting evidence, citations, and impact. Highlight exact changed spans/cells. Never hide uncertainty.

## Separation of duties

Projects may require different roles for reviewer and executor. Configure thresholds for dual control on high-impact changes. System administrators must not implicitly approve content edits.

## Audit

Persist each decision as append-only event. Corrections to a decision create a superseding event rather than mutating history. Record rejected and deferred items. Never infer approval from absence of rejection or UI navigation.
