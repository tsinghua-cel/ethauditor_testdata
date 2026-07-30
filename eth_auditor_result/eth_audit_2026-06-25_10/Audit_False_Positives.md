# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-06-25T10:44:31.279677+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (1)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / prysm.syncing_to_finalized

- **Guard**: `IsBlockBatchEmpty`
- **Original Severity**: MAJOR
- **Description**: Prysm has an explicit transition guard `IsBlockBatchEmpty` which treats receiving an empty batch from a peer as a fatal error for that batch sequence, triggering recovery. Other clients (Lighthouse, Grandine, Teku, Lodestar) do not expose this check at the LSG level, suggesting they handle it internally without treating it as an immediate fatal condition for the sync chain.
- **Rejection Reason**: The diff claims Prysm is unique in treating an empty block batch as a fatal error. However, evidence from Teku (`teku::B-6::5`) shows that it also has an explicit check for this case. The `importBatch` method in `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/BatchImporter.java` contains the line `checkState(!blocks.isEmpty(), "Batch has no blocks to import")`, which will throw an exception and fail the batch import if it is empty. This contradicts the premise that this behavior is unique to Prysm.
