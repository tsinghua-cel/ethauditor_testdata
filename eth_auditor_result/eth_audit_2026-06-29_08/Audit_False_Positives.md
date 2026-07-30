# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-06-29T08:49:38.335059+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (1)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / validating_batch

- **Guard**: `IsBlobInclusionProofInvalid`
- **Original Severity**: CRITICAL
- **Description**: The LSGs for Prysm, Lighthouse, and Teku contain specific transitions for handling failures related to blob validation (e.g., Prysm's 'ErrBlobBlockMisaligned'). The LSGs for Grandine and Lodestar use generic error guards ('back_sync.verify_blocks returns Err' and 'Processing failed') that are not specific enough to confirm that blob inclusion proof failures are explicitly and correctly handled.
- **Rejection Reason**: The diff is a false positive. It claims Grandine and Lodestar use generic error guards for blob validation. However, evidence shows specific validation logic exists in both clients. Grandine has `validate_blob_sidecar_with_state` (grandine::B-5::4, grandine::B-5::8), and Lodestar's `validateGossipBlobSidecar` explicitly throws `BlobSidecarErrorCode.INCLUSION_PROOF_INVALID` (lodestar::B-5::2). All clients appear to handle this correctly.

## Reclassified Diffs (1)

These diffs were reclassified from B-class (logic divergence) to A-class (vocabulary/naming difference). They have been moved to the A-class section of the main report.

### RC-1: initial_sync / requesting_batches

- **Guard**: `RequestQueueFull`
- **Description**: The LSGs for Prysm, Lighthouse, Grandine, and Lodestar model static limits on in-flight requests. The Teku LSG for initial_sync is at a higher level of abstraction and does not model these limits, although the limits are present in Teku's implementation. This represents a modeling difference, not a logic divergence.
- **Reclassify Reason**: The diff correctly identifies a modeling gap in Teku's LSG but misclassifies it as a B-class (logic) divergence. Evidence confirms that Teku's code, like all other clients, does implement resource-bounding mechanisms. For example, `teku::B-7::4` shows a check `if (request.size() > maxRequestBlobSidecars)` in `BlobSidecarsByRootMessageHandler`. Since the logic exists and the divergence is only in the model's level of detail, this is an A-class (modeling) difference.
