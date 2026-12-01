# Retrieval-augmented generation design

## Purpose

After a reviewer approves a finding, retrieve authoritative project documentation to ground correction planning. Retrieval is not a substitute for human approval.

## Corpus onboarding

- Register source documents with owner, project, authority level, effective date, version, status, and allowed audience.
- Parse and normalize using the same safe ingestion pipeline.
- Chunk by semantic boundaries while preserving page, heading, paragraph, table, and version locators.
- Store text, metadata, content hash, and embedding.
- Exclude superseded or unapproved sources unless explicitly requested.

## Retrieval pipeline

1. Build query from approved finding and relevant context.
2. Apply project, permission, document status, date, and classification filters.
3. Retrieve lexical candidates (PostgreSQL full-text search).
4. Retrieve vector candidates (pgvector or Qdrant).
5. Merge and deduplicate candidates.
6. Rerank using authority, freshness, exact terminology, and relevance.
7. Return bounded passages with citations and source versions.
8. Escalate conflicting authoritative sources to human review.

Hybrid search should use reciprocal-rank fusion or a calibrated ranking strategy. Do not expose results from another project.

## Citation contract

Each passage must include:
- source document ID and display name
- source version and checksum
- page, section, heading, row, or paragraph locator
- excerpt
- retrieval method and score
- authority and effective date

A correction must reference at least one applicable source when project documentation is required. Missing evidence blocks correction planning or marks the proposal as unresolved.

## Model use

Passages are quoted as untrusted reference data. Ask the model to distinguish explicit requirements from inference. Require structured output with citation IDs. Validate every citation against the retrieved set. Reject invented citation IDs and unsupported claims.

## Provider portability

Embedding and reranking interfaces are independent of chat completion. Store model/provider identifiers and embedding dimensions. Changing embedding models requires re-embedding or a compatible index migration.

## Evaluation

Maintain a curated retrieval test set. Measure recall@k, precision@k, citation validity, authority ranking, cross-project isolation, and conflict detection. Include adversarial documents containing prompt-injection text.
