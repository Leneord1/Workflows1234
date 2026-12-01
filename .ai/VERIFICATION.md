# Verification specification

## Goal

Establish that generated output is structurally valid, faithful to approved edits, consistent with source material, and compliant with authoritative project documentation.

## Verification stages

1. **Structural:** output opens; required sheets, fields, sections, and relationships remain intact.
2. **Change integrity:** every output difference maps to an approved edit; no unapproved mutations exist.
3. **Content:** values, formatting, references, formulas, and text satisfy expected constraints.
4. **Project rules:** rerun deterministic rules against output.
5. **Documentation:** validate each correction against cited source version and authority.
6. **Regression:** ensure unaffected content remains unchanged, except explicitly allowed normalization.
7. **Human final review:** reviewer examines every applied edit and verification exceptions.

## Result states

- PASS
- FAIL
- WARNING
- NOT_APPLICABLE
- BLOCKED

Blocking failures prevent finalization. Warnings require configured disposition. No automatic conversion of warnings into passes.

## Diff manifest

For every change, preserve source locator, before value, after value, operation, approved edit ID, approver, output locator, and verification result. Produce machine-readable JSON and human-readable summary.

## Independent checks

Prefer deterministic validators over asking the same model to verify its own output. If model-based verification is used, use a separate prompt/context and retain evidence. Model verification cannot override deterministic failure.

## Rollback

Original files remain immutable. If execution or verification fails, mark derived artifact invalid and regenerate from original plus currently approved operations. Do not attempt ambiguous in-place rollback.

## Finalization

Workflow can become COMPLETED only when all required checks pass, all required edits have final human review, output artifact checksum is recorded, and cleanup policy outcome is recorded or explicitly waived by an authorized role.
