# DICCP standalone application — documentation MVP plan

Version: 0.1 | Date: 2026-12-03 | Status: Proposed for owner review
Repository: Leneord1/Workflows1234

## 1. Charter and boundaries
This workstream specifies an independent application implementing the ten-phase ChatGPT/Claude/Cursor document-cleaning workflow. It does not require any of those websites at runtime. The current MVP is documentation only, not a runnable product. No application code, migrations, deployment, infrastructure, provider accounts or production data. Existing .ai specifications and implementation issues remain unchanged. Accepted [ADR-0001](adr/0001-architecture-decisions.md) governs the technology baseline: Java 21/Spring Boot, Python 3.12 workers, PostgreSQL, configurable object/vector/queue/model adapters, Docker Compose. Frontend and broker technology remain open.

## 2. Architecture and responsibility boundaries
The conversation's conceptual architecture is transcribed into this renderable diagram; arrows denote logical commands/dependencies, not network deployment boundaries. Keep domain logic modular; do not require one service per engine.

```mermaid
flowchart TD
 UI[Human review client] --> API[REST API]
 API --> ORCH[Workflow orchestrator]
 ORCH --> DOC[Document engine]
 ORCH --> ANA[Analysis engine]
 ORCH --> RAG[Model gateway and retrieval]
 ORCH --> HITL[Approval engine]
 ORCH --> COR[Correction engine]
 ORCH --> VER[Verification engine]
 ORCH --> Q[Durable queue adapter]
 Q --> DOC
 Q --> COR
 Q --> VER
 DOC --> OBJ[Immutable originals and derived objects]
 COR --> OBJ
 VER --> OBJ
 ORCH --> DB[PostgreSQL state and audit]
 HITL --> DB
 RAG --> VEC[pgvector or Qdrant]
 RAG --> DB
```

| Component | Responsibility and contract | Existing source |
|---|---|---|
| Review client | Show ordered reports, evidence, exact changes and per-item decisions; no direct worker/storage writes | [HITL](HITL_APPROVALS.md) |
| REST API | Authenticate, authorize project/role, validate commands, version and idempotency, status and exports | [API](API_SPECIFICATION.md) |
| Orchestrator | Authoritative state transitions, durable jobs, checkpoint/retry/cancel, gate checks | [Architecture](ARCHITECTURE.md) |
| Document engine | Quarantine, parse, normalize, stable source locators, warnings, format fidelity | [Implementation](IMPLEMENTATION_SPEC.md) |
| Analysis engine | Deterministic checks first, model-assisted suggestions, classification and ordered report | [Implementation](IMPLEMENTATION_SPEC.md) |
| Model gateway/RAG | Schema validation, project-scoped evidence, source authority/version, redaction and provider policy; no mutation authority | [RAG](RAG_DESIGN.md), [Prompts](prompts/README.md) |
| Approval engine | Individual finding, edit and final review decisions, immutable history, stale binding rejection | [HITL](HITL_APPROVALS.md) |
| Correction engine | Typed allowlisted edits, derived copy, change manifest, idempotency, conflict detection | [Implementation](IMPLEMENTATION_SPEC.md) |
| Verification engine | Independent reparse, structural/content/rule/evidence/regression checks, block unsafe publishing | [Verification](VERIFICATION.md) |
| Persistence | Immutable original bytes; authoritative metadata and append-only audit; rebuildable retrieval index | [Schema](DATABASE_SCHEMA.md), [Configuration](CONFIGURATION.md) |

## 3. Workflow contract
The existing application adds an initial finding review before detailed RAG/planning. This is an extra authorization checkpoint, not a replacement for either required correction review.

| Phase | State/transition mapping | Output / exit condition |
|---|---|---|
| 1 Initialize | CREATED → INGESTING | Project/rule snapshot, original SHA-256, immutable object, file inventory |
| 2 Inspect and normalize | INGESTING → ANALYZING | Canonical elements, stable IDs, locators, parser coverage and warnings |
| 3 Detect | ANALYZING | Exact/probable duplicates, errors/anomalies, verified correct parts |
| 4 Evidence | ANALYZING → REVIEW_REQUIRED → EVIDENCE_RETRIEVAL | Preliminary evidence with each finding; individual finding decision before detailed retrieval; versioned citations or unresolved |
| 5 Propose | EVIDENCE_RETRIEVAL → PLAN_REVIEW_REQUIRED | Typed edit, original/replacement, rationale, evidence, impact, target and version |
| 6 Human approval | PLAN_REVIEW_REQUIRED | Separate explicit approval for each exact edit; MODIFIED creates new version and requires reapproval |
| 7 Execute | EXECUTING | Source and approval rechecked, derived artifact and manifest; rejected/deferred/pending edits excluded |
| 8 Verify | VERIFYING | Independent validation, source/output hashes, all deltas explained; failures block |
| 9 Second human review | FINAL_REVIEW_REQUIRED | Explicit decision per executed edit against exact result and verification evidence |
| 10 Deliver | COMPLETED or CLEANUP_PENDING per policy | Authorized export of verified output, reports, outstanding items and audit; record cleanup outcome |

FAILED/CANCELLED are explicit outcomes. Document retry/resume and invalidation transitions; never promote a failed verification into success. Rejected final changes invalidate the output; regenerate from immutable original with remaining valid approvals, reverify and obtain fresh reviews for changed results. Decisions: PENDING, APPROVED, MODIFIED, REJECTED, DEFERRED; PENDING is absence of a decision event. No bulk implicit approval. Bind final review to edit version, output checksum and verification version (proposed schema clarification). Preserve exact report titles/order: **Duplicates**, **Errors and Anomalies**, **Correct Lines / Document Parts**. Uninspected content cannot be classified as correct.

## 4. Documentation requirements and acceptance matrix
These are proposed traceability IDs, not implemented features.

| ID | Required specification | Future acceptance scenario |
|---|---|---|
| R01 | All eight input formats CSV JSON XLS XLSX XLSM PDF DOC DOCX; format-specific supported read/write and preservation limits | Malformed, encrypted, scanned, macro-bearing and valid fixtures; unsupported mutations blocked |
| R02 | Immutable source and versioned source locators | Original SHA unchanged after successful and failed edits |
| R03 | Ordered report, exact/probable duplicates, confirmed error vs anomaly and correct/unknown coverage | Empty sections retained; uncertain outlier not classified as error |
| R04 | Evidence, citation authority/version, conflicts and missing evidence | Unknown citation rejected; conflicting authoritative sources escalated |
| R05 | Typed proposals with before/after, reason, impact and version | Invalid target, conflicting edits or stale content block |
| R06 | Individual approval and modified proposal reapproval | Approved finding alone never permits mutation; sibling edit cannot inherit approval |
| R07 | Derived output, idempotency and change manifest | Retry after worker interruption creates no duplicate mutation |
| R08 | Independent verification and second per-edit review | Unauthorized delta, failed check, or rejected final review prevents publish |
| R09 | Project isolation, redaction, secure workers, provider constraints | Cross-project reads, injected prompts, unsafe files and external calls prohibited by policy fail closed |
| R10 | Audit, export, retention and cleanup | Partial cleanup accurately recorded; original and audit retained per policy |
| R11 | API versioning, concurrency, asynchronous jobs, authorization | 409 stale version, 202 queued, 413 oversize, 415 unsupported, 422 semantic invalidity; 401/403 unauthorized |
| R12 | Configurable performance/recovery budgets and accessibility | Defined fixture sizes, latency targets, keyboard-accessible individual review and reproducible recovery |

## 5. Baseline discrepancies and decisions
These are proposed documentation changes requiring owner review; original files are not edited by this plan.

| Gap | Evidence | Required disposition |
|---|---|---|
| G01 Milestone numbering drift | DEVELOPMENT_ROADMAP.md uses 1–10; existing issue titles use M0–M11 with different groupings | Preserve existing issue milestones; use DOC- identifiers for this workstream; reconcile mappings before implementation |
| G02 Report naming and coverage | ACCEPTANCE_CRITERIA.md abbreviates final heading; finding schema lacks correct-part/unknown coverage contract | Specify exact heading and separate coverage/report schema |
| G03 Finding schema incomplete | schemas/finding.schema.json does not require confidence/evidence; lacks explicit confirmed vs anomaly, original content and explanation fields | Specify required fields and unresolved semantics; revise schema and test fixtures in documentation review |
| G04 Approval API ambiguity | API allows PENDING decision while approval schema omits it; final-review endpoint workflow-scoped | Define PENDING as derived state; specify per-edit final-review payload, output hash and verification binding |
| G05 API lifecycle gaps | API_SPECIFICATION.md mentions publish idempotency but endpoint list lacks publish; cancel/retry/export contracts not explicit | Define explicit publication, export and recovery commands or equivalent documented transition |
| G06 Format fidelity | IMPLEMENTATION_SPEC.md lists eight formats; test positive cases name five; example rules allow five | Distinguish policy subset from supported-format capability; specify legacy Office conversion, XLSM macro preservation without execution, PDF layout/OCR confidence, formula/reference preservation and fail-closed behavior |
| G07 Persistence and recovery | DATABASE_SCHEMA.md lacks explicit durable job/outbox and verification version contracts | Specify transactional state/audit/job dispatch, concurrency, output staging and final review binding |
| G08 UI missing | ARCHITECTURE.md describes external human review client only | Document screens, accessible review interactions and client contract; frontend selection pending |
| G09 Evidence timing | RAG_DESIGN.md retrieves after finding approval; workflow requires evidence with findings | Require preliminary source evidence before finding review and authoritative retrieval before final proposal approval |
| G10 Measurable NFRs | IMPLEMENTATION_SPEC.md performance targets are qualitative | Define benchmark workload, measurable limits and acceptance thresholds with owner approval |
| G11 Existing backlog duplication | Issue search returned repeated title "[M3] Implement configurable project rules engine" | Check issue identifiers before deduplication; no issues closed by this plan |

## 6. Documentation work breakdown
Each package is documentation only. IDs are proposed and separate from existing runtime milestones. Dependencies indicate order; independent work may proceed in parallel. Existing documents should be amended through reviewed proposals rather than rewritten wholesale.

| Package | Deliverables | Depends | Exit criteria |
|---|---|---|---|
| DOC-00 Baseline | Charter, inventory, gap register, issue mapping, glossary | None | Owner accepts scope and baseline |
| DOC-01 Requirements | SRS, roles, use cases, R01–R12 expanded, report and coverage contracts, NFRs | DOC-00 | Testable requirements and explicit exclusions |
| DOC-02 Architecture | Context/component/deployment/sequence views, trust boundaries, adapter contracts, ADR updates | DOC-01 | Each requirement maps to an accountable component |
| DOC-03 Document and analysis | Format capability matrix, canonical tree, rule catalog, detection thresholds, findings schema, synthetic examples | DOC-01,02 | Every format and rule has failure/fidelity behavior |
| DOC-04 LLM/RAG | Provider capability contract, prompt/version contracts, evidence ranking/citation evaluation, data handling | DOC-02,03 | Missing/conflicting evidence and injection handling defined |
| DOC-05 Human review | State transition table, decision payloads, roles, screens, stale/rejected/modified paths | DOC-01,02,03 | Each approval gate is independently testable |
| DOC-06 Execution/verification | Typed operations, conflicts, staging, manifests, diff rules, verification and regeneration, final review | DOC-03,04,05 | No path to unapproved mutation or unverified publication |
| DOC-07 Security/data/operations | Threat model, data classification/retention, persistence constraints, recovery and resource budgets | DOC-02,05,06 | Threats mapped to controls and tests |
| DOC-08 API/UI | Versioned endpoint inventory, request/response/error contracts, async lifecycle, wireframes and accessibility | DOC-05,06,07 | All state-changing commands and screens traced |
| DOC-09 Review | Requirements traceability matrix, test specifications, cross-document consistency, unresolved decisions, implementation backlog mapping | DOC-01–08 | Owner approves baseline; documentation only release |

## 7. Review interface plan
Screens: project/rule setup; document upload and coverage; workflow progress; ordered findings; evidence viewer; proposal review with exact diff and impact; execution status; independent verification report; individual final review; export/audit and cleanup status. Show immutable source location, confidence and uncertainty, original/proposed/actual content. Expose rejection/defer/modify actions and stale-state warnings. Never imply a finding approval authorizes execution. UI is a client of the API, not an enforcement boundary.

## 8. Future implementation sequencing
Retain existing M0–M11 issue groups. The future build starts only after documentation approval: foundation/contracts → ingestion and normalization → deterministic analysis → model/privacy → finding review → RAG → approved correction → verification and final review → hardening and deployment. Later enterprise and research items stay outside documentation MVP implementation scope. Do not choose a broker, frontend framework, authentication provider, parser per format or model vendor without documented tradeoffs and review. No schedule or effort estimates are asserted until requirements and capacity are established.

## 9. Documentation definition of done
- [ ] Owner approves scope, assumptions and each substantive correction to existing specifications.
- [ ] Requirements have IDs, owners/roles, component mappings and testable acceptance criteria.
- [ ] All state transitions, authorization checks, failure/retry paths and report contracts are specified.
- [ ] Format-specific fidelity limits, threat controls, data handling and storage interfaces are specified.
- [ ] API, schema, architecture, UI and tests agree; open decisions are explicitly accepted or deferred.
- [ ] Existing backlog mapped without duplication or milestone renumbering.
- [ ] Documentation independently reviewed; approved baseline tagged or otherwise versioned by owner.
- [ ] No executable product code or deployed services introduced.

## 10. Source index
[Existing document map](README.md), [Architecture](ARCHITECTURE.md), [Implementation](IMPLEMENTATION_SPEC.md), [API](API_SPECIFICATION.md), [Database](DATABASE_SCHEMA.md), [HITL](HITL_APPROVALS.md), [Verification](VERIFICATION.md), [RAG](RAG_DESIGN.md), [Security](SECURITY_AND_PRIVACY.md), [Testing](TESTING_STRATEGY.md), [Configuration](CONFIGURATION.md), [Deployment](DEPLOYMENT.md), [Roadmap](DEVELOPMENT_ROADMAP.md), [Acceptance](ACCEPTANCE_CRITERIA.md), [Schemas](schemas/), [Rules](rules/), [Prompts](prompts/), [ADR](adr/).
