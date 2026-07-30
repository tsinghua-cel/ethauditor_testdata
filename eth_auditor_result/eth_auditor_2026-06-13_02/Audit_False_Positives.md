# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-06-13T02:46:27.576479+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (1)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: execute_layer_relation / payload_received

- **Guard**: `ValidateBlobVersionedHashes`
- **Original Severity**: CRITICAL
- **Description**: Lodestar enforces 'ValidateBlobVersionedHashes' on payload receipt before transitioning to 'payload_sent'. Prysm, Lighthouse, Grandine, and Teku do not enforce this validation guard within their execution payload transition states.
- **Rejection Reason**: The diff claims Lodestar is the only client that enforces versioned hash validation. However, Lighthouse's code evidence clearly shows it enforces 'verify_versioned_hashes' within 'perform_optimistic_sync_verifications' (lighthouse::B-3::1, lighthouse::B-3::4, lighthouse::B-3::9), proving this is a false positive.
