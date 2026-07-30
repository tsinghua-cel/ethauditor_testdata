# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-06-26T05:14:42.776866+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (3)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / fetching_data

- **Guard**: `IsDenebForkActive`
- **Original Severity**: MAJOR
- **Description**: The Deneb fork specifies a limited availability window for blob sidecars. Prysm's LSG shows an explicit check (`IsDenebForkActive`) and its implementation respects this window when requesting blobs. The LSGs for Lighthouse, Grandine, Teku, and Lodestar lack an equivalent explicit guard, which could lead them to request out-of-window blobs and incorrectly penalize honest peers who rightfully refuse to serve them.
- **Rejection Reason**: The diff is a false positive for Lighthouse. The evidence in `lighthouse::B-3::5` (`beacon_node/beacon_chain/src/data_availability_checker.rs` -> `start_availability_cache_maintenance_service`) shows an explicit fork check `if chain.spec.deneb_fork_epoch.is_some()` before starting a service related to data availability. This demonstrates the client is fork-aware when handling Deneb features. Evidence for Grandine, Teku, and Lodestar was insufficient to make a determination.

### FP-2: initial_sync / awaiting_responses

- **Guard**: `reorg_detected`
- **Original Severity**: MAJOR
- **Description**: When a reorg occurs, the sync target can change. Prysm, Lighthouse, Teku, and Lodestar have explicit logic to detect this (e.g., parent root mismatch, different target) and reset their sync state. Grandine's LSG does not show any transitions from its active download or processing states to re-evaluate its sync target, suggesting it might continue syncing on a stale chain.
- **Rejection Reason**: The diff is a false positive. The evidence for Grandine clearly shows logic for handling reorgs. The function `reorganized` in `grandine::B-4::5` (`fork_choice_store/src/store.rs`) explicitly checks for a change in the head chain segment. Additionally, `grandine::B-4::1` shows metrics tracking for `optimistic_reorgs`, confirming it is a recognized event.

### FP-3: initial_sync / requesting_batches

- **Guard**: `resource_limits`
- **Original Severity**: MAJOR
- **Description**: Prysm, Grandine, and Lodestar model explicit static limits to control resource usage during sync. Prysm uses a rate limiter, Grandine checks 'IsSyncManagerReadyForRangeRequest', and Lodestar has 'MAX_BATCH_DOWNLOAD_ATTEMPTS'. The LSGs for Lighthouse and Teku do not explicitly model these resource-limiting guards.
- **Rejection Reason**: The diff is a false positive for Teku. The evidence in `teku::B-5::3` (`networking/eth2/src/main/java/tech/pegasys/teku/networking/eth2/peers/DefaultEth2Peer.java` -> `approveRequest`) shows an explicit rate-limiting check (`requestTracker.approveObjectsRequest`) that results in disconnecting a peer for `RATE_LIMITING`. This confirms Teku has resource-limiting guards for P2P requests. Evidence for Lighthouse was insufficient.
