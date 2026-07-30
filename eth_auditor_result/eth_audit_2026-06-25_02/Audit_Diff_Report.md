# EthAuditor — Audit Diff Report

**Generated at**: 2026-06-25T02:38:58.959161+00:00
**Logic Diff Rate (B-class)**: 0.0317
**Force Stopped**: False
**Convergence Reason**: [initial_sync] MAX_ITER_B_CLASS reached at iter 9, B-class=8

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 1 core workflows. A total of **5** differences were identified: **3** A-class (vocabulary/naming, auto-resolved) and **2** B-class (structural logic divergences). **Security assessment**: 0 CRITICAL and 2 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`initial_sync`** with 5 diffs (2 B-class). The client with the most unique implementation choices is **prysm** (deviating in 2 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 3 |
| B-class (structural logic) diffs | 2 |
| — 🔴 CRITICAL | 0 |
| — 🟠 MAJOR | 2 |
| — 🟡 MINOR | 0 |
| 🚨 Consensus Vulnerabilities | 0 |
| Total diffs | 5 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was verified against source code. Only **verified** diffs appear in the report below.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 2 |
| ⬇️ Downgraded | 0 |
| ❌ Rejected (false positive) | 4 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `initial_sync` | 3 | 2 | 5 | 87% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **prysm** | 0 | 2 | 2 | 2 |
| **grandine** | 0 | 2 | 1 | 2 |
| **lodestar** | 0 | 2 | 1 | 2 |
| **lighthouse** | 0 | 2 | 0 | 2 |
| **teku** | 0 | 2 | 0 | 2 |

## LSG Transition Type Coverage

Breakdown of extracted transitions by type. Higher `error`, `boundary`, and `static` counts indicate better coverage of non-happy-path and implementation-choice code.

| Client | Normal | Error | Boundary | Static | Total | Non-normal% |
|--------|--------|-------|----------|--------|-------|-------------|
| **grandine** | 7 | 3 | 1 | 1 | 12 | 42% |
| **lighthouse** | 6 | 4 | 1 | 0 | 11 | 45% |
| **lodestar** | 7 | 4 | 0 | 2 | 13 | 46% |
| **prysm** | 3 | 4 | 1 | 2 | 10 | 70% |
| **teku** | 7 | 8 | 0 | 0 | 15 | 53% |

## Initial Sync P2P Coverage

Transitions whose state, guard, actions, or method path indicate sync-relevant P2P handling: peer status/selection, req/resp, disconnects, scoring, protocol selection, or request limits.

| Client | P2P Normal | P2P Error | P2P Boundary | P2P Static | Total |
|--------|------------|-----------|--------------|------------|-------|
| **grandine** | 7 | 3 | 1 | 1 | 12 |
| **lighthouse** | 6 | 4 | 1 | 0 | 11 |
| **lodestar** | 5 | 3 | 0 | 2 | 10 |
| **prysm** | 2 | 4 | 1 | 2 | 9 |
| **teku** | 3 | 7 | 0 | 0 | 10 |

## Initial Sync Gold-Set Coverage

Code-verified checklist coverage for this branch's focused workflow. This is a regression-oriented precision metric for key normal, error, boundary, static, and P2P paths in `initial_sync`.

| Client | Matched | Total | Coverage | Missing IDs |
|--------|---------|-------|----------|-------------|
| **grandine** | 1 | 5 | 20% | `storage-mode-bounds-backsync`, `blob-and-data-column-backsync`, `final-checkpoint-mismatch`, `back-sync-peer-blacklist` |
| **lighthouse** | 2 | 5 | 40% | `finalized-vs-head-mode`, `unknown-finalized-root-triggers-finalized-sync`, `finalized-target-head-extension` |
| **lodestar** | 2 | 5 | 40% | `batch-buffer-boundary`, `invalid-batch-peer-penalty`, `max-processing-attempts-escalation` |
| **prysm** | 3 | 5 | 60% | `deneb-origin-sidecars`, `blob-sidecars-by-range` |
| **teku** | 0 | 5 | 0% | `stall-detector-restart`, `stall-detector-epoch-aware-progress`, `blob-sidecar-single-peer-factory`, `target-changed-exit`, `invalid-batch-peer-penalty` |

## 🎯 Fault Scenario Coverage Matrix

Shows whether each client's LSG captures handling for each predefined fault scenario. ✅ = covered, ❌ = not found, — = not scanned.

| Scenario | prysm | lighthouse | grandine | teku | lodestar |
|---|---|---|---|---|---|
| `sync_stall` | ❌ | ✅(HasMinimumSyncPeers) | ✅(IsTimeoutError) | ✅(IsSyncStalled) | ✅(IsSyncStalled) |
| `reorg_during_sync` | ❌ | ❌ | ❌ | ✅(IsResponseErroneous) | ❌ |
| `invalid_batch_retry` | ✅(IsErrorPeerFault) | ✅(IsResponseErroneous) | ✅(IsResponseErroneous) | ✅(IsResponseErroneous) | ✅(IsResponseErroneous) |
| `p2p_peer_status_gate` | ✅(HasMinimumSyncPeers) | ✅(IsPeerChainAheadAndUnknown) | ✅(ArePeersAvailable) | ✅(IsPeerBanned) | ✅(IsPeerSyncMetaAvailable) |
| `p2p_static_request_limits` | ❌ | ❌ | ✅(IsReadyToRequest) | ❌ | ✅(IsMaxDownloadAttemptsExceeded) |
| `empty_slot_sparse_response` | ❌ | ❌ | ❌ | ✅(HasAllData) | ✅(IsResponseErroneous) |
| `blob_request_window_boundary` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `blob_inclusion_proof_failure` | ✅(IsErrorPeerFault) | ✅(IsResponseErroneous) | ✅(IsResponseErroneous) | ✅(IsResponseErroneous) | ✅(IsResponseErroneous) |
| `target_drift_boundary` | ❌ | ❌ | ❌ | ✅(IsSyncInProgressWithSameTarget) | ❌ |

## 📏 Spec Obligation Assessment

Structured per-client checks derived from the selected consensus-spec obligations. Only `violated` and `unclear` rows are shown here.

| Scenario | Obligation | Client | Status | Note |
|----------|------------|--------|--------|------|
| `sync_stall` | `stall-empty-slots-allowed` | **prysm** | unclear | The code snippets do not show how peer scoring handles empty or sparse block responses, so it's not possible to confirm if peers are incorrectly penalized. |
| `p2p_static_request_limits` | `p2p-retry-queue-bounded` | **prysm** | unclear | Snippet S2 shows the use of a `leakybucket` rate limiter with a burst factor, which bounds in-flight batches. However, the provided snippets do not contain explicit logic for bounding the number of retries for a failed request. |
| `target_drift_boundary` | `target-drift-clear-stale-state` | **prysm** | unclear | The provided code shows target selection logic but lacks evidence of the sync process clearing stale requests or buffered data when the sync target or mode changes. |
| `target_drift_boundary` | `target-drift-no-mode-leak` | **prysm** | unclear | Code snippets in S2 and S4 show distinct logic for finalized and head sync modes during peer/target selection, but do not cover the transition itself, making it unclear if assumptions from one mode could leak into the other. |
| `sync_stall` | `stall-empty-slots-allowed` | **lighthouse** | unclear | No evidence in the provided snippets shows how the client handles empty but valid block range responses. It's unclear if peers are penalized or not. |
| `empty_slot_sparse_response` | `sparse-response-not-violation` | **lighthouse** | unclear | The code that validates a `BlocksByRange` response and decides whether to penalize a peer is not present in the snippets. Snippets like S4 (`on_blocks_by_range_response`) show the response being passed on, but the critical validation logic is missing. |
| `blob_request_window_boundary` | `blob-window-not-required` | **lighthouse** | unclear | The snippets do not show how Lighthouse handles an empty blob response for a request outside the availability window, so it's unclear if a peer would be faulted. |
| `sync_stall` | `stall-empty-slots-allowed` | **grandine** | unclear | The provided code does not show the logic for processing successful but empty block range responses, so it's not possible to verify if peers are penalized incorrectly. |
| `p2p_static_request_limits` | `p2p-retry-queue-bounded` | **grandine** | unclear | Snippets S4 and S6 log a 'retries' count, and S15 implies a limit on in-flight requests via 'ready_to_request_by_range', but the actual static bounds for these mechanisms are not visible in the provided code. |
| `empty_slot_sparse_response` | `sparse-response-not-violation` | **grandine** | unclear | The P2P response validation logic is not shown, so it's unknown if a sparse response is treated as a protocol violation. |
| `empty_slot_sparse_response` | `sparse-response-progress-policy` | **grandine** | unclear | It is not evident from the snippets whether the sync logic continues correctly after a sparse response or if it enters a retry/failure loop. |
| `blob_request_window_boundary` | `blob-window-not-required` | **grandine** | violated | The code in S1 (`p2p/src/sync_manager.rs`) can create blob requests from slot 0. If a peer correctly refuses this request, the generic error handling in the LSG (`IsErrorPeerFault`) would likely treat it as a peer fault, violating the obligation. |
| `blob_request_window_boundary` | `blob-window-request-bounds` | **grandine** | violated | Snippet S1 (`p2p/src/sync_manager.rs` L1364-1378) shows a function that initiates a blob request with `start_slot: 0`, which is explicitly outside the allowed Deneb availability window. |
| `target_drift_boundary` | `target-drift-clear-stale-state` | **grandine** | unclear | No evidence was found showing that in-flight requests or buffered batches are cleared when the sync target changes. Snippets like `remove_peer` (S14, S16) show state clearing, but for a different trigger (peer disconnection). |
| `target_drift_boundary` | `target-drift-no-mode-leak` | **grandine** | unclear | There is no code showing how the client transitions between finalized-sync and head-sync, making it impossible to assess if assumptions from one mode leak into the other. |
| `sync_stall` | `stall-empty-slots-allowed` | **teku** | unclear | The provided code shows a stall detector based on lack of progress over time, but does not detail how it evaluates the reasons for lack of progress, such as empty block responses. |
| `target_drift_boundary` | `target-drift-no-mode-leak` | **teku** | unclear | The code shows that a SyncTarget object tracks whether it's for finalized or speculative sync, but the snippets do not show the logic for transitioning between these modes or how state is managed during such a transition. |
| `p2p_static_request_limits` | `p2p-range-request-bounded` | **lodestar** | unclear | Snippets S5 and S6 show validation for incoming requests, but evidence for bounding the size of outgoing requests during initial sync is not present. |
| `blob_request_window_boundary` | `blob-window-not-required` | **lodestar** | unclear | Snippet S4 (`isDaOutOfRange`) provides logic to prevent requesting out-of-window blobs. However, the calling context is not shown, and snippet S10 (`validateBlobsByRangeResponse`) does not appear to account for the availability window when validating responses, which could lead to incorrectly faulting a peer. |
| `blob_request_window_boundary` | `blob-window-request-bounds` | **lodestar** | unclear | Snippet S4 shows logic to respect the request window boundary. However, snippet S5 on the responder side has a `TODO` for a similar check, suggesting this validation might be incomplete. Evidence on request sizing and retry logic is absent from the provided snippets. |

## 📐 Spec-Derived Compliance Leads

Scenario scan items where the retrieved code appears to depart from a consensus-spec-derived expectation.

| Scenario | Client | Note |
|----------|--------|------|
| `blob_request_window_boundary` | **grandine** | The client appears to violate the spec by having a code path that can request blobs from outside the availability window. `p2p/src/sync_manager.rs` (S1) contains a function that creates a request from `start_slot: 0`. While `fork_choice_store/src/store.rs` (S2) correctly calculates the window, there is no evidence it's used to guard P2P requests. |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / fetching_and_processing_batches

- **Guard**: `IsBatchRequestFailed`
- **Clients involved**: 
- **Rename directive**: Prysm's action `RetryBatch` is semantically equivalent to Lighthouse's `RetrySyncBatches`. The canonical name should be `RetryBatch`.

### A-2: initial_sync / downloading_blocks

- **Guard**: `IsReadyToRequest`
- **Clients involved**: 
- **Rename directive**: The actions `QueueBlockRangeRequest` and `RequestBlocksByRange` are used by multiple clients to achieve the same goal of fetching blocks. The canonical name for the initiating action should be `RequestBlocksByRange`.

### A-3: initial_sync / selecting_chain

- **Guard**: `IsSyncQueued`
- **Clients involved**: 
- **Rename directive**: The action `FindChainToSync` used by Lighthouse, Grandine, and Teku is semantically equivalent to Lodestar's `PrioritizeSyncChains` and Prysm's `selecting_sync_target` logic. The canonical name should be `FindChainToSync`.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (2)

#### B-1: initial_sync / processing_batch

- **Guard**: `IsResponseErroneous`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: While Lighthouse, Grandine, Teku, and Lodestar have explicit transitions guarded by `IsResponseErroneous` to handle generally invalid batches, Prysm's LSG lacks this generic guard. Prysm instead has a more specific `IsErrorPeerFault` guard tied to `IsBlobValidationFailure`, suggesting it may not handle or penalize other types of invalid block data.
- **⚠️ Security Note**: Prysm's potential lack of a generic invalid batch check could be exploited. An attacker could send malformed block data that doesn't fail blob validation, causing the Prysm node to waste processing resources without penalizing the malicious peer, whereas other clients would detect the issue, penalize, and switch peers.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/round_robin.go` → `isPunishableError` L[459, 461]
  - teku: `networking/eth2/src/main/java/tech/pegasys/teku/networking/eth2/rpc/beaconchain/methods/BlobSidecarsByRangeListenerValidatingProxy.java` → `onResponse` L[56, 80]
  - lodestar: `packages/beacon-node/src/network/reqresp/utils/collect.ts` → `sszDeserializeResponse` L[84, 90]

#### B-2: initial_sync / downloading_blocks

- **Guard**: `WasDisconnectedTooRecently`
- **Deviating client(s)**: prysm, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Teku have explicit transitions for handling a peer that disconnects mid-sync (`WasDisconnectedTooRecently` and `IsPeerBanned` respectively), allowing for immediate cleanup and retry. Prysm, Grandine, and Lodestar do not show a specific transition for this event, likely handling it via a more generic request timeout.
- **⚠️ Security Note**: Explicitly handling peer disconnections makes state management more robust and can lead to faster recovery. Clients relying on generic timeouts may take longer to detect the failure, causing minor sync stalls if a peer drops during a large batch download.
- **Evidence**:
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/chains/PeerChainTracker.java` → `onPeerDisconnected` L[77, 83]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 3 | 7 | 0.7000 |
| `initial_sync` | 2 | 6 | 8 | 0.5714 |
| `initial_sync` | 3 | 2 | 5 | 0.7143 |
| `initial_sync` | 4 | 5 | 6 | 0.5455 |
| `initial_sync` | 5 | 4 | 5 | 0.5556 |
| `initial_sync` | 6 | 6 | 6 | 0.5000 |
| `initial_sync` | 7 | 6 | 8 | 0.5714 |
| `initial_sync` | 8 | 4 | 5 | 0.5556 |
| `initial_sync` | 9 | 3 | 8 | 0.7273 |
