# EthAuditor — Audit Diff Report

**Generated at**: 2026-06-25T14:19:05.533839+00:00
**Logic Diff Rate (B-class)**: 0.0102
**Force Stopped**: False
**Convergence Reason**: [initial_sync] B-class converged at iter 7 (b_iter 1): stable at 7 ([7, 7])

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 1 core workflows. A total of **4** differences were identified: **3** A-class (vocabulary/naming, auto-resolved) and **1** B-class (structural logic divergences). **Security assessment**: 0 CRITICAL and 1 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`initial_sync`** with 4 diffs (1 B-class). The client with the most unique implementation choices is **prysm** (deviating in 1 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 3 |
| B-class (structural logic) diffs | 1 |
| — 🔴 CRITICAL | 0 |
| — 🟠 MAJOR | 1 |
| — 🟡 MINOR | 0 |
| 🚨 Consensus Vulnerabilities | 0 |
| Total diffs | 4 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was verified against source code. Only **verified** diffs appear in the report below.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 1 |
| ⬇️ Downgraded | 0 |
| ❌ Rejected (false positive) | 2 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `initial_sync` | 3 | 1 | 4 | 96% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **prysm** | 0 | 1 | 1 | 1 |
| **grandine** | 0 | 1 | 0 | 1 |
| **lighthouse** | 0 | 1 | 0 | 1 |
| **lodestar** | 0 | 1 | 0 | 1 |
| **teku** | 0 | 1 | 0 | 1 |

## LSG Transition Type Coverage

Breakdown of extracted transitions by type. Higher `error`, `boundary`, and `static` counts indicate better coverage of non-happy-path and implementation-choice code.

| Client | Normal | Error | Boundary | Static | Total | Non-normal% |
|--------|--------|-------|----------|--------|-------|-------------|
| **grandine** | 11 | 5 | 3 | 0 | 19 | 42% |
| **lighthouse** | 5 | 7 | 2 | 1 | 15 | 67% |
| **lodestar** | 11 | 7 | 1 | 2 | 21 | 48% |
| **prysm** | 10 | 10 | 3 | 2 | 25 | 60% |
| **teku** | 9 | 8 | 0 | 2 | 19 | 53% |

## Initial Sync P2P Coverage

Transitions whose state, guard, actions, or method path indicate sync-relevant P2P handling: peer status/selection, req/resp, disconnects, scoring, protocol selection, or request limits.

| Client | P2P Normal | P2P Error | P2P Boundary | P2P Static | Total |
|--------|------------|-----------|--------------|------------|-------|
| **grandine** | 10 | 4 | 1 | 0 | 15 |
| **lighthouse** | 3 | 6 | 0 | 1 | 10 |
| **lodestar** | 8 | 6 | 1 | 0 | 15 |
| **prysm** | 8 | 8 | 2 | 2 | 20 |
| **teku** | 8 | 6 | 0 | 1 | 15 |

## Initial Sync Gold-Set Coverage

Code-verified checklist coverage for this branch's focused workflow. This is a regression-oriented precision metric for key normal, error, boundary, static, and P2P paths in `initial_sync`.

| Client | Matched | Total | Coverage | Missing IDs |
|--------|---------|-------|----------|-------------|
| **grandine** | 1 | 5 | 20% | `storage-mode-bounds-backsync`, `blob-and-data-column-backsync`, `final-checkpoint-mismatch`, `back-sync-peer-blacklist` |
| **lighthouse** | 4 | 5 | 80% | `unknown-finalized-root-triggers-finalized-sync` |
| **lodestar** | 3 | 5 | 60% | `batch-buffer-boundary`, `invalid-batch-peer-penalty` |
| **prysm** | 2 | 5 | 40% | `round-robin-sync-loop`, `deneb-origin-sidecars`, `blob-sidecars-by-range` |
| **teku** | 0 | 5 | 0% | `stall-detector-restart`, `stall-detector-epoch-aware-progress`, `blob-sidecar-single-peer-factory`, `target-changed-exit`, `invalid-batch-peer-penalty` |

## 🎯 Fault Scenario Coverage Matrix

Shows whether each client's LSG captures handling for each predefined fault scenario. ✅ = covered, ❌ = not found, — = not scanned.

| Scenario | prysm | lighthouse | grandine | teku | lodestar |
|---|---|---|---|---|---|
| `sync_stall` | ✅(len(ib.blocks) == 0) | ✅(new_state is SyncState::Stalled) | ✅(self.block_requests.expired_range_batches()) | ✅(STALL_CHECK_INTERVAL) | ✅(this.failedDownloadAttempts.length > MAX_BATCH_DOWNLOAD_ATTEMPTS) |
| `reorg_during_sync` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `invalid_batch_retry` | ✅(isPunishableError(err)) | ✅(result is &BatchProcessResult::FaultyFailure) | ✅(back_sync.verify_blocks(...).is_err()) | ✅(!firstNewBlock.getParentRoot().equals(previousBlock.getRoot())) | ✅(res.err) |
| `p2p_peer_status_gate` | ✅(len(peers) >= required) | ✅(check_peer_relevance is Ok(Some(irrelevant_reason))) | ✅(P2pToSync::AddPeer(peer_id, status)) | ✅(onPeerStatusUpdate) | ✅(peerData.relevantStatus !== RelevantPeerStatus.relevant) |
| `p2p_static_request_limits` | ❌ | ✅(in_flight_batches < self.config.max_range_request_buffers) | ✅(self.sync_manager.ready_to_request_by_range()) | ❌ | ✅(this.failedDownloadAttempts.length > MAX_BATCH_DOWNLOAD_ATTEMPTS) |
| `empty_slot_sparse_response` | ✅(len(ib.blocks) == 0 → initial_sync.handling_error) | ✅(resp is Ok(blocks)) | ❌ | ✅(blocksToImport.isEmpty()) | ✅(!res.err) |
| `blob_request_window_boundary` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `blob_inclusion_proof_failure` | ✅(blob.BlockRoot() != block.Root()) | ✅('error: RPCError') | ❌ | ❌ | ✅(res.err) |
| `target_drift_boundary` | ✅(err == nil from initial_sync.applying_batch) | ✅(is_outdated) | ❌ | ✅(onPeerStatusUpdate) | ✅(syncChain.isRemovable || syncChain.peers === 0) |

## 📏 Spec Obligation Assessment

Structured per-client checks derived from the selected consensus-spec obligations. Only `violated` and `unclear` rows are shown here.

| Scenario | Obligation | Client | Status | Note |
|----------|------------|--------|--------|------|
| `p2p_static_request_limits` | `p2p-retry-queue-bounded` | **prysm** | unclear | Snippet S2 shows a leaky-bucket rate limiter is used, which bounds in-flight batches. However, the provided snippets do not contain explicit evidence on retry count limits. |
| `empty_slot_sparse_response` | `sparse-response-not-violation` | **prysm** | violated | The LSG transition `len(ib.blocks) == 0 → initial_sync.handling_error` from the `applying_batch` state explicitly treats an empty block batch as an error, which contradicts the expectation that valid sparse/empty responses are not protocol violations. |
| `empty_slot_sparse_response` | `sparse-response-progress-policy` | **prysm** | unclear | The LSG shows a reactive error-handling path for empty batches. However, code in `blocks_fetcher_utils.go` (S3, `nonSkippedSlotAfterWithPeersTarget`) suggests a more intelligent, proactive mechanism for finding non-skipped slots exists. It is unclear from the provided evidence how these two mechanisms interact. |
| `sync_stall` | `stall-empty-slots-allowed` | **lighthouse** | unclear | The provided code snippets focus on stall recovery mechanisms like peer rotation and sync restart, but do not show the specific logic for handling empty (but valid) block range responses. |
| `p2p_static_request_limits` | `p2p-range-request-bounded` | **lighthouse** | unclear | Snippet S12 shows `BlobsByRootRequest` is bounded by `max_request_blob_sidecars`. However, evidence for `BlocksByRange` and `BlobsByRange` request sizing against spec limits like `MAX_REQUEST_BLOCKS` is not present in the provided snippets. |
| `blob_request_window_boundary` | `blob-window-not-required` | **lighthouse** | unclear | Snippet S1 shows the server-side entrypoint for handling blob requests, where the window check should occur, but the implementation is not visible. The client-side's generic error handling in the LSG doesn't distinguish this case from a peer fault. |
| `blob_request_window_boundary` | `blob-window-request-bounds` | **lighthouse** | unclear | No evidence shows the client-side logic for creating `BlobsByRange` requests during sync to confirm that it respects the `MIN_EPOCHS_FOR_BLOB_SIDECARS_REQUESTS` boundary. |
| `sync_stall` | `stall-empty-slots-allowed` | **grandine** | unclear | The provided snippets show recovery is based on request timeouts (expiration), not the content of the response. It is not shown whether a valid but empty response would be mishandled as a fault. |
| `reorg_during_sync` | `reorg-invalidates-old-target` | **grandine** | unclear | Snippet S16 (range_and_root_requests.rs::cache_clear) shows a function to clear request caches, but there is no evidence it is called by the sync manager in response to a reorg. |
| `reorg_during_sync` | `reorg-no-obsolete-import` | **grandine** | unclear | The client can detect reorgs (S2, S19), but the initial_sync LSG and provided code do not show that the downloading/importing process is stopped when the sync target becomes obsolete. |
| `invalid_batch_retry` | `invalid-batch-bounded-retry` | **grandine** | unclear | The code shows a retry mechanism that can select a new peer (S3, S4), but the provided snippets do not contain the logic that bounds the number of retries for a given batch. |
| `p2p_static_request_limits` | `p2p-retry-queue-bounded` | **grandine** | unclear | Snippets S4 and S6 log a `retries` count and S15 checks `ready_to_request_by_range`, but no snippet explicitly shows a static upper bound on the number of retries or the size of request queues. |
| `empty_slot_sparse_response` | `sparse-response-not-violation` | **grandine** | unclear | The handler for completed block range requests (`blocks_by_range_request_finished` in S11) is incomplete, so it's not possible to verify if it correctly distinguishes a valid sparse response from a protocol violation. |
| `empty_slot_sparse_response` | `sparse-response-progress-policy` | **grandine** | unclear | The snippets do not show how the sync logic proceeds after receiving a response. While retry logic exists (S12, S13), the conditions that trigger it versus continuing normally are not visible. |
| `blob_request_window_boundary` | `blob-window-not-required` | **grandine** | unclear | The code for handling failed or empty blob responses is not shown, so it's unknown if the client would fault a peer for correctly denying an out-of-window request. |
| `blob_request_window_boundary` | `blob-window-request-bounds` | **grandine** | unclear | Snippet [S2] correctly calculates the availability window, but its use in gating outgoing requests during initial sync is not demonstrated. Snippet [S1] shows a function that appears to violate this by requesting from slot 0. |
| `blob_inclusion_proof_failure` | `blob-proof-must-reject` | **grandine** | unclear | Code contains a validation function (`validate_blob_sidecar_with_state` in S1), but the snippet showing its usage (`handle_blob_sidecar` in S14) omits the error-handling path, so rejection cannot be confirmed. |
| `blob_inclusion_proof_failure` | `blob-proof-no-false-progress` | **grandine** | unclear | The logic that follows a blob validation failure is not present in the snippets. It is unclear if a failed batch is correctly discarded to prevent false sync progress. |
| `target_drift_boundary` | `target-drift-clear-stale-state` | **grandine** | unclear | Code shows handling for expired requests (S10, S11, S12) and peer removal (S14), but no evidence of an active clearing of in-flight state triggered directly by a sync target change. |
| `target_drift_boundary` | `target-drift-no-mode-leak` | **grandine** | unclear | Code shows sync mode is passed during initialization (S8), but there is no evidence showing how state is managed when switching between finalized-sync and head-sync modes to prevent assumption leakage. |
| `sync_stall` | `stall-empty-slots-allowed` | **teku** | unclear | The provided code snippets do not contain logic for handling valid but empty or sparse block range responses, so compliance cannot be determined. |
| `sync_stall` | `stall-bounded-recovery` | **teku** | violated | The LSG shows the `STALL_CHECK_INTERVAL` guard leads from `fetching_blocks` to a terminal `stalled` [error] state, indicating sync halts instead of attempting recovery. |
| `reorg_during_sync` | `reorg-invalidates-old-target` | **teku** | unclear | Snippet S16 shows a 'reset' method on SyncSourceBatch which can invalidate old batches, but the trigger for this action during a re-org is not shown in the evidence. |
| `reorg_during_sync` | `reorg-no-obsolete-import` | **teku** | unclear | The LSG's failure loops back to 'evaluating_chains' provide a path to stop importing on a stale chain, but it's unclear if this is triggered proactively by a re-org detection or only reactively by a block processing failure. |
| `invalid_batch_retry` | `invalid-batch-bounded-retry` | **teku** | unclear | The client retries by returning to 'evaluating_chains', but the snippets do not show an explicit peer penalty being applied for this specific failure, which is required for retries to be bounded. |
| `target_drift_boundary` | `target-drift-no-mode-leak` | **teku** | unclear | The code separates tracking of finalized and head chains (S5) and creates distinct SyncTarget objects (S6), suggesting mode assumptions are isolated. However, the exact transition logic and state clearing between modes is not shown, making it impossible to confirm there is no leakage. |
| `reorg_during_sync` | `reorg-invalidates-old-target` | **lodestar** | unclear | Code snippet S8 shows detection of a new finalized root, but no evidence shows this triggering the invalidation of old batches or cached state (e.g., by calling functions like in S10 or S18). |
| `reorg_during_sync` | `reorg-no-obsolete-import` | **lodestar** | unclear | The logic to identify an obsolete target exists (S8), but the code snippets do not show how this is integrated into the sync loop to stop the ongoing import process. The LSG also lacks a transition for this case. |
| `blob_request_window_boundary` | `blob-window-not-required` | **lodestar** | violated | The `validateBlockBlobSidecars` function (S11) throws an error if expected blobs are missing, without checking if the block slot is outside the availability window. The logic to perform this check exists in `isDaOutOfRange` (S4) but is not applied here. |
| `blob_request_window_boundary` | `blob-window-request-bounds` | **lodestar** | violated | The client does not appear to check if a blob request is within the availability window before sending it (S1), and the peer-side handler also lacks this validation (S5), suggesting out-of-bounds requests may be made. |

## 📐 Spec-Derived Compliance Leads

Scenario scan items where the retrieved code appears to depart from a consensus-spec-derived expectation.

| Scenario | Client | Note |
|----------|--------|------|
| `empty_slot_sparse_response` | **prysm** | The client's initial sync workflow treats an empty block batch as an error condition (`applying_batch` -> `handling_error`). If a legitimate response to a `BeaconBlocksByRange` request over a range of empty slots results in an empty batch, this logic would incorrectly trigger error recovery. This violates the spec's allowance for empty/sparse responses, which should not be considered protocol violations. |
| `sync_stall` | **teku** | The LSG shows the sync process transitions to a terminal `stalled` state upon detecting a stall, which suggests a lack of a recovery mechanism like retrying or peer rotation, violating the spec's expectation of bounded recovery. |
| `blob_request_window_boundary` | **lodestar** | The client appears to violate spec expectations by not checking if a blob request is within the valid data availability window. Evidence in `validateBlockBlobSidecars` (S11) suggests the client will incorrectly fault a peer for not providing blobs that are outside the window. Furthermore, the client seems to issue such out-of-window requests without a preliminary check (S1). |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / Targeting

- **Guard**: `IsPeerAvailable`
- **Clients involved**: 
- **Rename directive**: Clients use different names for the action of selecting a sync target. Prysm and Lighthouse use the normalized `SelectSyncTarget`, Grandine uses `FindChainToSync`, and Teku uses `syncToPeer`. The canonical name should be `SelectSyncTarget`.

### A-2: initial_sync / Recovery

- **Guard**: `IsErrorPunishable`
- **Clients involved**: 
- **Rename directive**: Clients use various names for penalizing a peer after a sync error. Prysm uses `downscorePeer`, Lighthouse, Grandine, and Lodestar use `PenalizePeer`, and Teku uses `DisconnectPeer`. The canonical name should be `PenalizePeer`.

### A-3: initial_sync / Recovery

- **Guard**: `IsErrorRetryable`
- **Clients involved**: 
- **Rename directive**: Clients use different names for retrying a failed batch request. Prysm uses `MarkBatchForRetry`, Lighthouse and Lodestar use `RetryBatch`, and Grandine uses `RetrySyncBatches`. The canonical normalized name is `RetryRangeRequest`.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (1)

#### B-1: initial_sync / complete

- **Guard**: `ShouldResync`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: After completing initial sync, only Prysm has an explicit transition (`shouldReSync`) to check if it has fallen behind again and restart the entire sync process from its `complete` state. Other clients transition to a final state or switch to a different operational mode without this explicit resync loop in the `initial_sync` workflow.
- **⚠️ Security Note**: This represents an architectural difference in handling post-sync stalls. Prysm's approach may be more robust against certain conditions but could also be triggered unnecessarily, causing resource-intensive full syncs.
- **Evidence**:
  - prysm: `beacon-chain/sync/rpc_status.go` → `shouldReSync` L[127, 135]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 6 | 5 | 0.4545 |
| `initial_sync` | 2 | 5 | 7 | 0.5833 |
| `initial_sync` | 3 | 4 | 5 | 0.5556 |
| `initial_sync` | 4 | 6 | 6 | 0.5000 |
| `initial_sync` | 5 | 5 | 5 | 0.5000 |
| `initial_sync` | 6 | 5 | 7 | 0.5833 |
| `initial_sync` | 7 | 3 | 7 | 0.7000 |
