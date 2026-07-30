# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-06-26T11:09:47.931911+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (1)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / retrying_batch

- **Guard**: `this.failedProcessingAttempts.length > MAX_BATCH_PROCESSING_ATTEMPTS`
- **Original Severity**: MAJOR
- **Description**: Lodestar's LSG models an explicit, bounded retry mechanism for individual failed batches, guarded by `MAX_BATCH_PROCESSING_ATTEMPTS`. If this limit is exceeded, the sync chain fails, preventing indefinite retries. The other four clients lack this specific batch-level bounded retry in their LSGs, relying on higher-level peer rotation or stall detection which may not be as effective against certain resource exhaustion attacks.
- **Rejection Reason**: The diff claims that clients other than Lodestar lack a bounded retry mechanism for batch processing failures. This is a false positive for Lighthouse, which has `max_batch_processing_attempts` as shown in `lighthouse::B-5::1` and `lighthouse::B-5::2`. Evidence for Prysm, Grandine, and Teku was insufficient to confirm the claim. Since a key part of the diff is incorrect and others are unproven, it is rejected.
