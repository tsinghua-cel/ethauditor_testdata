# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-06-25T18:53:29.946195+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (1)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / initial_sync.processing_batches (Lighthouse), initial_sync.validating_batch (Teku)

- **Guard**: `IsBlobInclusionProofValid`
- **Original Severity**: MAJOR
- **Description**: The LSGs for Lighthouse and Teku lack explicit transitions for handling blob inclusion proof failures during initial sync. In contrast, Prysm (`IsBlobValidationFailure`), Grandine (`back_sync.verify_blocks(...) is Err`), and Lodestar (`res.err` in `processing_batch`) all model a distinct error path for this specific validation failure, leading to batch rejection.
- **Rejection Reason**: The diff is a false positive. It claims Lighthouse and Teku lack distinct error paths for blob inclusion proof failures. However, evidence shows this is incorrect. For Lighthouse, `lighthouse::B-2::4` (`check_rpc_blob_availability_and_import`) shows error propagation from blob validation. For Teku, `teku::B-2::2` (`AbstractBlobSidecarsValidator.verifyInclusionProof`) shows a method that throws a specific exception upon validation failure. Both clients have the described feature.
