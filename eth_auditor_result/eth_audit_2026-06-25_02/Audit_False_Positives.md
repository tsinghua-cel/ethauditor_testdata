# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-06-25T02:38:59.017408+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (4)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / downloading_batch

- **Guard**: `IsMaxDownloadAttemptsExceeded`
- **Original Severity**: MAJOR
- **Description**: Lodestar implements explicit checks for `IsMaxDownloadAttemptsExceeded` and `IsMaxProcessingAttemptsExceeded`, which terminate a failing sync chain to prevent infinite retries. Prysm, Lighthouse, Grandine, and Teku do not have equivalent guards in their initial sync LSGs, suggesting they rely on other mechanisms like timeouts.
- **Rejection Reason**: The diff incorrectly claims that Lighthouse lacks a mechanism to limit download attempts. Evidence from `beacon_node/network/src/sync/range_sync/chain.rs` (`lighthouse::B-4::1`) and `beacon_node/network/src/sync/backfill_sync/mod.rs` (`lighthouse::B-4::2`) shows the function `max_batch_download_attempts` which enforces a `MAX_BATCH_DOWNLOAD_ATTEMPTS` limit, refuting the claim that Lighthouse is a deviating client.

### FP-2: initial_sync / sync_complete

- **Guard**: `ShouldResync`
- **Original Severity**: MAJOR
- **Description**: After completing initial sync, Prysm has a `ShouldResync` guard that can cause it to re-enter the sync process. The other four clients (Lighthouse, Grandine, Teku, Lodestar) have terminal completion states, indicating a clean handover to a different operational workflow.
- **Rejection Reason**: The diff claims that only Prysm has a re-entrant sync mechanism and that other clients, including Grandine, have terminal completion states. This is false. Evidence from Grandine's `p2p/src/sync_manager.rs` (`grandine::B-5::4`) shows a `sequential_redownloads` counter that triggers a full sync reset (`self.sync_from_finalized = true;`), which is equivalent to Prysm's `ShouldResync` behavior confirmed in `prysm::B-5::2` and `prysm::B-5::3`. Since Grandine was miscategorized, the premise of the diff is incorrect.

### FP-3: initial_sync / downloading_blocks

- **Guard**: `IsSyncStalled`
- **Original Severity**: MAJOR
- **Description**: Lighthouse, Teku, and Lodestar have explicit stall detection mechanisms, such as the `IsSyncStalled` guard, to identify and recover from a non-progressing sync. Prysm and Grandine lack an equivalent explicit stall detection transition in their main sync loops, likely relying on per-batch timeouts.
- **Rejection Reason**: The diff incorrectly claims that Grandine lacks an explicit stall detection mechanism. Evidence in `p2p/src/sync_manager.rs` (`grandine::B-6::1`) shows that a counter for `sequential_redownloads` is used to detect repeated failures on a sync chain, triggering a full reset. This serves as a stall detection and recovery mechanism, refuting the claim that Grandine is a deviating client.

### FP-4: initial_sync / awaiting_peers

- **Guard**: `IsPeerChainAheadAndUnknown`
- **Original Severity**: MAJOR
- **Description**: In its peer discovery phase, Teku has an explicit error transition using the `IsPeerChainAheadAndUnknown` guard to validate a peer's chain and penalize them if it's invalid before sync begins. Other clients perform peer validation later or their initial checks are less strict.
- **Rejection Reason**: The diff claims Teku has a unique pre-sync validation guard (`IsPeerChainAheadAndUnknown`) that penalizes peers with invalid chains. The provided evidence (`teku::B-7::5`, `SyncManager.java` -> `peerIsAheadOfOurNode`) shows a check to determine if a peer is a suitable sync target (i.e., its head is ahead of the local node), which is standard practice for selecting a sync peer. It is not an error transition for an 'unknown' chain, nor does it involve a penalty as described. The diff misinterprets this standard selection logic.
