# EthAuditor — Audit Diff Report

**Generated at**: 2026-06-25T10:44:31.221135+00:00
**Logic Diff Rate (B-class)**: 0.0364
**Force Stopped**: False
**Convergence Reason**: [initial_sync] B-class converged at iter 4 (b_iter 1): stable at 6 ([6, 6])

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 1 core workflows. A total of **8** differences were identified: **4** A-class (vocabulary/naming, auto-resolved) and **4** B-class (structural logic divergences). **Security assessment**: 0 CRITICAL and 3 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`initial_sync`** with 8 diffs (4 B-class). The client with the most unique implementation choices is **prysm** (deviating in 3 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 4 |
| B-class (structural logic) diffs | 4 |
| — 🔴 CRITICAL | 0 |
| — 🟠 MAJOR | 3 |
| — 🟡 MINOR | 1 |
| 🚨 Consensus Vulnerabilities | 0 |
| Total diffs | 8 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was verified against source code. Only **verified** diffs appear in the report below.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 3 |
| ⬇️ Downgraded | 1 |
| ❌ Rejected (false positive) | 1 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `initial_sync` | 4 | 4 | 8 | 85% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **prysm** | 0 | 4 | 3 | 4 |
| **lodestar** | 0 | 4 | 2 | 4 |
| **teku** | 0 | 4 | 2 | 4 |
| **grandine** | 0 | 4 | 1 | 4 |
| **lighthouse** | 0 | 4 | 0 | 4 |

## LSG Transition Type Coverage

Breakdown of extracted transitions by type. Higher `error`, `boundary`, and `static` counts indicate better coverage of non-happy-path and implementation-choice code.

| Client | Normal | Error | Boundary | Static | Total | Non-normal% |
|--------|--------|-------|----------|--------|-------|-------------|
| **grandine** | 18 | 6 | 1 | 1 | 26 | 31% |
| **lighthouse** | 14 | 9 | 2 | 0 | 25 | 44% |
| **lodestar** | 8 | 6 | 2 | 2 | 18 | 56% |
| **prysm** | 10 | 8 | 1 | 1 | 20 | 50% |
| **teku** | 10 | 11 | 1 | 0 | 22 | 55% |

## Initial Sync P2P Coverage

Transitions whose state, guard, actions, or method path indicate sync-relevant P2P handling: peer status/selection, req/resp, disconnects, scoring, protocol selection, or request limits.

| Client | P2P Normal | P2P Error | P2P Boundary | P2P Static | Total |
|--------|------------|-----------|--------------|------------|-------|
| **grandine** | 13 | 6 | 1 | 1 | 21 |
| **lighthouse** | 12 | 6 | 1 | 0 | 19 |
| **lodestar** | 6 | 6 | 1 | 1 | 14 |
| **prysm** | 5 | 7 | 1 | 1 | 14 |
| **teku** | 9 | 8 | 1 | 0 | 18 |

## Initial Sync Gold-Set Coverage

Code-verified checklist coverage for this branch's focused workflow. This is a regression-oriented precision metric for key normal, error, boundary, static, and P2P paths in `initial_sync`.

| Client | Matched | Total | Coverage | Missing IDs |
|--------|---------|-------|----------|-------------|
| **grandine** | 1 | 5 | 20% | `storage-mode-bounds-backsync`, `blob-and-data-column-backsync`, `final-checkpoint-mismatch`, `back-sync-peer-blacklist` |
| **lighthouse** | 4 | 5 | 80% | `unknown-finalized-root-triggers-finalized-sync` |
| **lodestar** | 0 | 5 | 0% | `peer-balancer-retry-selection`, `batch-buffer-boundary`, `finalized-blob-mismatch-penalty`, `invalid-batch-peer-penalty`, `max-processing-attempts-escalation` |
| **prysm** | 4 | 5 | 80% | `deneb-origin-sidecars` |
| **teku** | 1 | 5 | 20% | `stall-detector-epoch-aware-progress`, `blob-sidecar-single-peer-factory`, `target-changed-exit`, `invalid-batch-peer-penalty` |

## 🎯 Fault Scenario Coverage Matrix

Shows whether each client's LSG captures handling for each predefined fault scenario. ✅ = covered, ❌ = not found, — = not scanned.

| Scenario | prysm | lighthouse | grandine | teku | lodestar |
|---|---|---|---|---|---|
| `sync_stall` | ❌ | ✅(HasNoAvailablePeers) | ✅(expired_block_range_batches.is_not_empty) | ✅(IsSyncStalled) | ✅(IsChainRemovable) |
| `reorg_during_sync` | ❌ | ✅(IsBatchInvalid) | ❌ | ✅(AreBlockParentsMismatched) | ✅(remote.finalizedEpoch > local.finalizedEpoch && !forkChoice.hasBlock(remote.finalizedRoot)) |
| `invalid_batch_retry` | ✅(IsPunishableBlockError) | ✅(IsBatchInvalid) | ✅(back_sync.verify_blocks.is_err) | ✅(AreBlockParentsMismatched) | ✅(IsBatchAttemptInvalid) |
| `p2p_peer_status_gate` | ✅(IsPeerCountBelowMinimum) | ✅(IsPeerRelevant) | ✅(find_chain_to_sync.is_some) | ✅(IsStatusNotReceived) | ✅(IsFinalizedSync) |
| `p2p_static_request_limits` | ✅(IsRequestRateLimited) | ✅(HasBufferCapacityAndTargetNotReached) | ✅(find_chain_to_sync.is_some) | ❌ | ✅(IsMaxProcessingRetriesExceeded) |
| `empty_slot_sparse_response` | ✅(IsBlockBatchEmpty) | ✅(IsBatchResponse) | ❌ | ✅(IsBlockImportSuccessful) | ✅(IsDownloadSuccessful) |
| `blob_request_window_boundary` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `blob_inclusion_proof_failure` | ✅(IsBlobValidationFailure) | ✅(IsResponseError) | ✅(back_sync.verify_blocks.is_err) | ✅(IsFailedBlockImportException) | ✅(IsProcessingRetryable) |
| `target_drift_boundary` | ❌ | ❌ | ❌ | ✅(IsSyncInProgressWithSameTarget) | ✅(IsChainRemovable) |

## 📏 Spec Obligation Assessment

Structured per-client checks derived from the selected consensus-spec obligations. Only `violated` and `unclear` rows are shown here.

| Scenario | Obligation | Client | Status | Note |
|----------|------------|--------|--------|------|
| `p2p_static_request_limits` | `p2p-retry-queue-bounded` | **prysm** | unclear | The use of a leaky bucket rate limiter in `newBlocksFetcher` (S2) provides a bound on in-flight batches. However, the provided snippets lack direct evidence on explicit retry counts or other queue limits. |
| `target_drift_boundary` | `target-drift-clear-stale-state` | **prysm** | unclear | The provided snippets show that sync targets are re-evaluated based on peer data (S1, S2), but do not contain evidence of clearing stale in-flight requests or buffered data when this target changes. |
| `sync_stall` | `stall-empty-slots-allowed` | **lighthouse** | unclear | The provided code snippets do not show the logic for handling block range responses, so it is not possible to verify if empty responses are tolerated without faulting the peer. |
| `blob_request_window_boundary` | `blob-window-not-required` | **lighthouse** | unclear | Code exists to calculate the availability boundary (chain_spec.rs), but snippets do not show its application in the sync logic to avoid penalizing peers for not serving out-of-window blobs. |
| `blob_request_window_boundary` | `blob-window-request-bounds` | **lighthouse** | unclear | The client correctly checks the max-request limit for BlobsByRoot requests (methods.rs). However, evidence is missing to confirm that BlobsByRange requests are bounded by the availability window during creation. |
| `sync_stall` | `stall-empty-slots-allowed` | **grandine** | unclear | The code shows requests finishing (S11), but does not detail the logic for handling responses with fewer blocks than requested. There is no evidence of incorrect penalization, but also no explicit evidence of correctly handling this case. |
| `reorg_during_sync` | `reorg-invalidates-old-target` | **grandine** | unclear | The client has a 'cache_clear' function (S16) for sync requests and emits reorg events (S19, S20), but the code linking the event to the cache clearing during sync is not provided. |
| `reorg_during_sync` | `reorg-no-obsolete-import` | **grandine** | unclear | Reorg detection exists (S2), but the LSG and snippets do not explicitly show the initial_sync process halting and resetting upon detecting a changed finalized root, which is necessary to prevent importing on an obsolete chain. |
| `invalid_batch_retry` | `invalid-batch-bounded-retry` | **grandine** | unclear | The LSG and code (S3, S4) show a peer replacement strategy (`new_peer.is_some`, `find_available_custodial_peers`). However, the evidence does not clearly show if there is a maximum retry count for a batch or an explicit peer penalty mechanism beyond immediate replacement for the failed request. |
| `p2p_static_request_limits` | `p2p-retry-queue-bounded` | **grandine** | unclear | The code logs a `retries` count and has a `ready_to_request_by_range` check, suggesting bounds exist, but the snippets do not show the explicit static limits for retry counts or queue sizes. |
| `empty_slot_sparse_response` | `sparse-response-not-violation` | **grandine** | unclear | The code for validating the block count in a BeaconBlocksByRange response is not present in the snippets, so it's impossible to tell if a valid sparse response is treated as a violation. |
| `empty_slot_sparse_response` | `sparse-response-progress-policy` | **grandine** | unclear | Without the response validation logic, it is unknown if sync would incorrectly fail or retry upon receiving a valid sparse response. |
| `blob_request_window_boundary` | `blob-window-not-required` | **grandine** | unclear | The LSG shows a path from `awaiting_responses` to `retrying_batch` via `P2pToSync::RemovePeer`, which could be triggered by a failed blob request. There is no visible guard to prevent this for spec-compliant out-of-window requests. |
| `blob_request_window_boundary` | `blob-window-request-bounds` | **grandine** | unclear | While S2 (`min_checked_blob_availability_epoch`) shows the client can calculate the correct window, no code snippet demonstrates that this check is applied before initiating blob requests in `p2p/src/sync_manager.rs`. |
| `target_drift_boundary` | `target-drift-clear-stale-state` | **grandine** | unclear | No code was found that clears in-flight sync batches or requests in response to a sync target or mode change. Snippets S10-S12 show retrying expired batches, which could be problematic if the target is stale. |
| `target_drift_boundary` | `target-drift-no-mode-leak` | **grandine** | unclear | Snippet S8 shows SyncMode is set on initialization, but there is no evidence showing how a change in this mode during sync is handled, making it impossible to check for leaking assumptions. |
| `sync_stall` | `stall-empty-slots-allowed` | **teku** | unclear | The provided code snippets focus on the stall detection and recovery loop, but do not show the logic for handling block range responses or penalizing peers. |
| `blob_request_window_boundary` | `blob-window-not-required` | **teku** | unclear | No evidence shows how the client handles failures when requesting blobs outside the availability window; it is unknown if it would treat a peer's refusal as a fault. |
| `blob_request_window_boundary` | `blob-window-request-bounds` | **teku** | unclear | No client-side code shows that requests are bounded by the `MIN_EPOCHS_FOR_BLOB_SIDECARS_REQUESTS` window before being sent. Snippet S19 shows a server-side check on request size, but not the client's requesting logic. |
| `target_drift_boundary` | `target-drift-clear-stale-state` | **teku** | unclear | Code shows peer-to-chain re-assignment (S1) and removal of empty chains (S3), but does not explicitly show the clearing of in-flight block requests or buffers for an abandoned target. |
| `target_drift_boundary` | `target-drift-no-mode-leak` | **teku** | unclear | The code distinguishes between sync modes (finalized vs speculative) in its data structures (S6), but the snippets do not show the logic for transitioning between them or how state is isolated during such a transition. |
| `p2p_static_request_limits` | `p2p-range-request-bounded` | **lodestar** | unclear | Server-side validation in S5 and S6 does not enforce a maximum on request count. Client-side request construction logic is not fully shown, making it unclear if outgoing requests are bounded. |
| `blob_request_window_boundary` | `blob-window-request-bounds` | **lodestar** | unclear | While S4 provides the logic to check the window boundary, it is not shown to be used to prevent requests in S1 ('sendBlobSidecarsByRange'). The responder-side validation in S5 also lacks this check. |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / peer_discovery_and_selection

- **Guard**: `IsPeerCountBelowMinimum`
- **Clients involved**: 
- **Rename directive**: The guard `IsPeerCountBelowMinimum` in Prysm is semantically equivalent to Lighthouse's `IsPeerRelevant`, Teku's `HasNoSuitablePeers`, and Lodestar's `IsRelevantPeer`. The canonical name should be `IsPeerSuitableForSync`.

### A-2: initial_sync / target_selection

- **Guard**: `IsPeerAhead`
- **Clients involved**: 
- **Rename directive**: The action `StartSync` (used by Prysm, Teku) is semantically equivalent to `CreateSyncChain` (Lodestar) and the initiation of syncing in Lighthouse and Grandine. The canonical name should be `StartSync`.

### A-3: initial_sync / validating_and_applying

- **Guard**: `IsDownloadSuccessful`
- **Clients involved**: 
- **Rename directive**: The action `ProcessFetchedDataForRegularSync` (Prysm) is semantically equivalent to `ProcessChainSegment` (Lighthouse, Lodestar). The canonical name should be `ProcessChainSegment`.

### A-4: initial_sync / completion

- **Guard**: `IsSyncDistanceSynced`
- **Clients involved**: 
- **Rename directive**: The actions `MarkNodeAsSynced` (Lighthouse, Teku, Lodestar), `StopBlocksQueue` (Prysm), `MarkBackfillComplete` (Grandine), and `SetForwardSynced` (Grandine) all signify the completion of initial sync. A suitable canonical name is `CompleteInitialSync`.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (3)

#### B-1: initial_sync / teku.requesting_batches

- **Guard**: `IsReadyToRequest`
- **Deviating client(s)**: teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku and Lodestar issue block and blob range requests concurrently within the same logical transition. Prysm, Lighthouse, and Grandine use separate logic paths or transitions for requesting blocks and blobs/data columns, suggesting a more sequential or conditional approach. The concurrent approach is more network-efficient.
- **⚠️ Security Note**: Concurrent requests are more performant and can speed up initial sync. The sequential approach of other clients is less efficient but not a direct vulnerability.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/batch.ts` → `getRequests` L[117, 220]
  - lighthouse: `beacon_node/network/src/sync/block_lookups/single_block_lookup.rs` → `continue_requests` L[201, 276]

#### B-2: initial_sync / prysm.handling_peer_error

- **Guard**: `IsPunishableBlockError`
- **Deviating client(s)**: prysm, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: When a peer sends an invalid batch of blocks, Prysm and Teku penalize and may disconnect the peer. In contrast, Lighthouse, and Lodestar penalize the peer but then attempt to retry the batch, possibly with a different peer, without an immediate disconnect action in the same transition.
- **⚠️ Security Note**: Not disconnecting a peer that sends invalid data allows a low-resource attacker to repeatedly send bad batches, consuming validator resources in useless validation and retry logic. The immediate penalization and eventual disconnection approach of Prysm and Teku is a more robust defense against such resource exhaustion attacks.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/round_robin.go` → `isPunishableError` L[459, 461]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/block/BlockImporter.java` → `importBlock` L[112, 177]
  - lighthouse: `beacon_node/network/src/network_beacon_processor/sync_methods.rs` → `process_backfill_blocks` L[720, 841]
  - lodestar: `packages/beacon-node/src/sync/range/batch.ts` → `onProcessingError` L[414, 423]

#### B-3: initial_sync / lighthouse.stalled

- **Guard**: `IsSyncFailed`
- **Deviating client(s)**: prysm, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Teku have explicit stall detection mechanisms and dedicated states (`stalled`, `sync_stalled`) to handle situations where sync is not progressing. Prysm, Grandine, and Lodestar lack this explicit mechanism and instead rely on more generic request timeouts and retry limits to handle non-responsive peers.
- **⚠️ Security Note**: Without an explicit stall detector, a client might get stuck in a loop with unresponsive or slow peers. An attacker could exploit this with sybil peers that intentionally slow-roll responses, causing the victim node to lag behind the network. Explicit stall detection provides a more robust recovery path.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/custody_backfill_sync/mod.rs` → `fail_sync` L[1086, 1107]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/SyncStallDetector.java` → `doStart` L[116, 124]

### 🟡 Minor — Architectural Differences with Limited Attack Surface (1)

#### B-4: initial_sync / prysm.waiting_for_peers

- **Guard**: `IsPeerCountBelowMinimum`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Clients have different strategies for starting sync. Prysm waits for a minimum peer count (`isBelowOutboundPeerThreshold`). Other clients like Lighthouse, Grandine, Teku and Lodestar are described as evaluating peers individually and can start as soon as a single suitable one is found. Prysm's strategy is more conservative and might be slower to start syncing in low-peer environments.
- **⚠️ Security Note**: Prysm's dependency on a minimum peer count could slightly delay sync startup compared to others that can start with a single good peer. This is a minor liveness difference, not a significant vulnerability.
- **Evidence**:
  - prysm: `beacon-chain/p2p/discovery.go` → `isBelowOutboundPeerThreshold` L[761, 772]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 4 | 5 | 0.5556 |
| `initial_sync` | 2 | 6 | 5 | 0.4545 |
| `initial_sync` | 3 | 4 | 6 | 0.6000 |
| `initial_sync` | 4 | 4 | 6 | 0.6000 |
