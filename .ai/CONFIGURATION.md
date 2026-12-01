# Configuration

Configuration is layered: platform defaults, deployment environment, project policy, and workflow overrides. Higher layers may narrow permissions but must not silently weaken security invariants.

## Example environment

```dotenv
DICCP_ENV=production
DICCP_API_PORT=8080
DICCP_DATABASE_URL=jdbc:postgresql://postgres:5432/diccp
DICCP_OBJECT_STORAGE=local
DICCP_OBJECT_ROOT=/var/lib/diccp/objects
DICCP_VECTOR_BACKEND=pgvector
DICCP_MODEL_PROVIDER=local
DICCP_MODEL_ENDPOINT=http://model-gateway:8000
DICCP_UPLOAD_MAX_BYTES=52428800
DICCP_WORKER_TIMEOUT_SECONDS=300
DICCP_REDACTION_MODE=required
DICCP_EXTERNAL_MODEL_CALLS=false
```

Secrets must be injected securely. Do not store real API keys in project rule files or source control.

## Project rule categories

- accepted file types and size limits
- required fields and schemas
- duplicate keys and fuzzy matching thresholds
- spelling dictionaries and approved terminology
- value ranges and enumerations
- reference integrity constraints
- outlier method and thresholds
- document-specific correction policies
- evidence requirements and source authority
- approval roles and dual-control rules
- retention, redaction, and external model policy

## Model configuration

Each provider adapter supports provider ID, endpoint, model ID, credential reference, timeout, retry policy, max input size, structured-output capability, embedding model, and data residency constraints. Fail closed if configured provider violates project policy.

## Storage configuration

Object storage adapter supports local development and S3-compatible production. Vector storage adapter supports pgvector and Qdrant. Storage configuration must not change project isolation or audit semantics.

## Rule versioning

Every workflow pins project rule version at creation. Rule changes apply to new workflows unless an authorized migration is explicitly initiated. Preserve rule snapshots for audit and reproducibility.
