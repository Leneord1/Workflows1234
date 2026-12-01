# Implementation specification

## Scope

Implement a portable, API-first document intelligence platform. Supported inputs: CSV, JSON, XLS, XLSX, XLSM, PDF, DOC, and DOCX. Output: ordered findings, approved correction artifacts, verification report, and audit history.

## Technology baseline

| Layer | Baseline |
|---|---|
| Orchestration/API | Java 21, Spring Boot |
| Document workers | Python 3.12 |
| Metadata/audit | PostgreSQL |
| Vector retrieval | pgvector adapter; Qdrant optional |
| Object storage | Local or S3-compatible |
| CSV | Apache Commons CSV or Python csv |
| JSON | Jackson / Python standard json |
| Excel | Apache POI / openpyxl |
| PDF | PDFBox / PyMuPDF |
| Word | Apache POI / python-docx |
| OCR | Tesseract behind OCR adapter |
| Containers | Docker, Docker Compose |

Choose one canonical implementation per worker capability. Avoid maintaining duplicate Java and Python parsers unless a measurable need exists.

## Required analysis order

The generated report must always contain these sections in this order:

1. **Duplicates:** identical files, records, rows, paragraphs, and configurable fuzzy duplicates.
2. **Errors and anomalies:** spelling, grammar, invalid/missing values, type mismatches, broken references, outliers, terminology violations, and custom project rules.
3. **Correct lines or document parts:** accurate elements with source locators, included for context and review.

Do not label an outlier as erroneous solely because it is statistically unusual. A project rule or human determination must establish invalidity.

## Ingestion

- Validate extension, MIME signature, size, and archive expansion ratio.
- Compute SHA-256 before parsing.
- Store original as immutable object.
- Quarantine unsupported, encrypted, malformed, or suspicious inputs.
- Parse in isolated worker with CPU, memory, wall-time, and file-count limits.
- Preserve formulas and cached values separately for spreadsheets.
- Detect scanned PDFs and invoke OCR when configured.
- Record parser warnings and OCR confidence.

## Analysis engine

Run deterministic checks first: schema, required fields, types, ranges, enumerations, uniqueness, references, and project rules. Use model analysis for contextual spelling, semantic inconsistencies, and suggestions that deterministic rules cannot reliably resolve. Every finding has severity, category, confidence, source locator, evidence, and proposed remediation.

## Human review

Every finding is individually reviewable. Supported decisions: PENDING, APPROVED, MODIFIED, REJECTED, DEFERRED. Approval is scoped to one finding version and one source checksum. Batch UI convenience must still persist separate decisions per finding.

## Correction execution

Build a correction plan from approved findings only. Validate source checksum immediately before execution. Apply typed operations to a derived copy. Persist before/after values, exact target locator, operation, approver, execution result, and output checksum. Never overwrite source.

## Verification

Run structural validation, project rules, original-vs-output diff checks, documentation conformance, and regression checks. Use independent verification logic where practical. Each applied edit requires a separate final human review. Blocking failures prevent completion.

## Model abstraction

Define provider-neutral interfaces for:
- chat/completion with structured output
- embeddings
- reranking (optional)
- token counting (best-effort)
- provider health and capability discovery

Provider adapters must support configurable endpoint, model, credentials reference, timeout, retry, and privacy mode. Never couple domain logic to provider-specific SDK types.

## Performance targets

Initial targets are configurable and must be benchmarked:
- API request processing remains nonblocking for long jobs.
- Upload and analysis are asynchronous.
- Workers enforce per-file and per-workflow resource budgets.
- Large files stream where library support allows.
- Duplicate detection uses hashes/indexes before pairwise fuzzy comparisons.

## Out of scope for initial release

- Automatic approval.
- Destructive in-place edits.
- Training custom foundation models.
- Guaranteeing deletion of data retained by external model providers.
- Arbitrary execution of macros, embedded scripts, or document actions.
