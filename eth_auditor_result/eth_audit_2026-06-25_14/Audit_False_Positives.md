# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-06-25T14:19:05.585627+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (2)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / Processing

- **Guard**: `IsParentBlockKnown`
- **Original Severity**: MAJOR
- **Description**: Teku and Lodestar explicitly handle reorgs during sync. Teku validates block parent roots (`!firstNewBlock.getParentRoot().equals(previousBlock.getRoot())`) and Lodestar re-evaluates chains (`syncChain.isRemovable`). Prysm, Lighthouse, and Grandine LSGs do not model a specific trigger for reorgs, relying on more generic error handling or timeouts, which may be less efficient.
- **Rejection Reason**: The diff is a false positive for Prysm. Code evidence confirms Prysm has explicit reorg detection logic. `prysm::B-2::5` shows a parent block hash validation check (`ValidatePayloadWhenMergeCompletes`), and `prysm::B-2::3` shows a check for a block's parent being marked as bad (`checkIfBlockIsBad`), both of which handle reorgs. Since the claim about the group of deviating clients is demonstrably false for Prysm, the diff is rejected.

### FP-2: initial_sync / validating_batch

- **Guard**: `AreRootsMatching`
- **Original Severity**: MAJOR
- **Description**: Prysm (`blob.BlockRoot() != block.Root()`), Lighthouse (`BatchProcessResult::FaultyFailure`), and Lodestar (`res.err` from processing) all have explicit transitions to handle failures in blob sidecar validation. The LSGs for Grandine and Teku are too high-level to confirm the presence of this specific validation check within their sync workflows.
- **Rejection Reason**: The diff is a false positive. The claim that blob validation is unconfirmed for Grandine and Teku is incorrect. Evidence shows both clients have this feature. `grandine::B-7::3` (`validate_blob_sidecar_with_state`) and `grandine::B-7::4` show validation functions in Grandine. `teku::B-7::3` (`isCanonicalHotBlobSidecar`) shows an explicit check in Teku that the blob's block root matches the canonical chain.
