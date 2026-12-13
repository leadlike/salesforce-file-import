# Salesforce File Import

> **Status: placeholder. There is no working importer in this repository.**
> The previous archive contained only an empty `upload.ps1` (a one-line comment) and a configuration template with placeholder values. It was removed from the current tree; it remains in Git history.

## Intended scope
A reference implementation to validate, import and reconcile documents in Salesforce (ContentVersion, ContentDocumentLink) with configurable metadata mappings, duplicate detection, a manual-review queue and an audit log, tested with synthetic data only.

## Design constraints for a first release
- Authentication through a Salesforce CLI-authorized org or an OAuth flow, never a token stored in a configuration file
- Dry-run mode first, then explicit execution
- Idempotent re-runs (a stable external key per file)
- Synthetic fixtures only; no real documents or identifiers

## Related repositories (neither contains a document importer)
- [salesforce-devops](https://github.com/leadlike/salesforce-devops): a reference for environment continuity. Its README documents an offline unit-test suite for two chapters (Org Guard and Federation ID reconciliation) run in hosted CI. Its verification matrix lists Salesforce CLI integration, pipeline integration and live-org runs as not yet verified (one chapter carries an author-reported sandbox validation without a published log).
- [sprintdriven](https://github.com/leadlike/sprintdriven): a spec-driven delivery framework at version 0.1.0. Its README documents `npm test` (lint, OpenSpec validation, schemas, privacy scan, unit tests) and a CI workflow. Its agent definitions must be verified by each team against its installed Kiro version.
