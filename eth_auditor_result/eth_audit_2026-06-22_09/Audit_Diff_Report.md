# EthAuditor — Audit Diff Report

**Generated at**: 2026-06-22T09:24:23.919470+00:00
**Logic Diff Rate (B-class)**: 0.0286
**Force Stopped**: False
**Convergence Reason**: [initial_sync] B-class converged at iter 3 (b_iter 1): stable at 3 ([4, 3])

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 1 core workflows. A total of **3** differences were identified: **2** A-class (vocabulary/naming, auto-resolved) and **1** B-class (structural logic divergences). **Security assessment**: 0 CRITICAL and 1 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`initial_sync`** with 3 diffs (1 B-class). The client with the most unique implementation choices is **prysm** (deviating in 1 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 2 |
| B-class (structural logic) diffs | 1 |
| — 🔴 CRITICAL | 0 |
| — 🟠 MAJOR | 1 |
| — 🟡 MINOR | 0 |
| 🚨 Consensus Vulnerabilities | 0 |
| Total diffs | 3 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was verified against source code. Only **verified** diffs appear in the report below.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 1 |
| ⬇️ Downgraded | 0 |
| ❌ Rejected (false positive) | 0 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `initial_sync` | 2 | 1 | 3 | 89% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **prysm** | 2 | 1 | 1 | 3 |
| **grandine** | 2 | 1 | 0 | 3 |
| **lodestar** | 2 | 1 | 0 | 3 |
| **lighthouse** | 1 | 1 | 0 | 2 |
| **teku** | 1 | 1 | 0 | 2 |

## LSG Transition Type Coverage

Breakdown of extracted transitions by type. Higher `error` and `boundary` counts indicate better coverage of non-happy-path code.

| Client | Normal | Error | Boundary | Total | Error+Boundary% |
|--------|--------|-------|----------|-------|-----------------|
| **grandine** | 4 | 2 | 2 | 8 | 50% |
| **lighthouse** | 3 | 4 | 2 | 9 | 67% |
| **lodestar** | 3 | 4 | 2 | 9 | 67% |
| **prysm** | 4 | 2 | 3 | 9 | 56% |
| **teku** | 5 | 2 | 1 | 8 | 38% |

## Initial Sync Gold-Set Coverage

Code-verified checklist coverage for this branch's focused workflow. This is a regression-oriented precision metric for key normal, error, and boundary paths in `initial_sync`.

| Client | Matched | Total | Coverage | Missing IDs |
|--------|---------|-------|----------|-------------|
| **grandine** | 0 | 5 | 0% | `checkpoint-load-creates-backsync`, `storage-mode-bounds-backsync`, `blob-and-data-column-backsync`, `final-checkpoint-mismatch`, `back-sync-peer-blacklist` |
| **lighthouse** | 2 | 5 | 40% | `finalized-vs-head-mode`, `unknown-finalized-root-triggers-finalized-sync`, `finalized-target-head-extension` |
| **lodestar** | 1 | 5 | 20% | `peer-balancer-retry-selection`, `batch-buffer-boundary`, `invalid-batch-peer-penalty`, `max-processing-attempts-escalation` |
| **prysm** | 3 | 5 | 60% | `round-robin-sync-loop`, `deneb-origin-sidecars` |
| **teku** | 0 | 5 | 0% | `stall-detector-restart`, `stall-detector-epoch-aware-progress`, `blob-sidecar-single-peer-factory`, `target-changed-exit`, `invalid-batch-peer-penalty` |

## 🎯 Fault Scenario Coverage Matrix

Shows whether each client's LSG captures handling for each predefined fault scenario. ✅ = covered, ❌ = not found, — = not scanned.

| Scenario | prysm | lighthouse | grandine | teku | lodestar |
|---|---|---|---|---|---|
| `sync_stall` | ❌ | ❌ | ✅(IsPeerBelowBadResponseThreshold) | ❌ | ❌ |
| `reorg_during_sync` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `invalid_batch_retry` | ✅(IsBlobValidationFailure) | ✅(IsBlobValidationFailure) | ✅(IsBlockNonInvalid) | ✅(ShouldRetryBlocksAndBlobSidecarsByRangeRequest) | ✅(HasBatchRetries) |
| `empty_slot_sparse_response` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `blob_request_window_boundary` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `blob_inclusion_proof_failure` | ✅(IsBlobValidationFailure) | ✅(IsBlobValidationFailure) | ❌ | ❌ | ❌ |
| `target_drift_boundary` | ❌ | ❌ | ❌ | ❌ | ❌ |

## 📏 Spec Obligation Assessment

Structured per-client checks derived from the selected consensus-spec obligations. Only `violated` and `unclear` rows are shown here.

| Scenario | Obligation | Client | Status | Note |
|----------|------------|--------|--------|------|
| `target_drift_boundary` | `target-drift-clear-stale-state` | **prysm** | unclear | While validatePendingSlots clears old block roots based on finalized epoch, the snippets do not show how blocksFetcher cleans up in-flight batches or resets state when f.mode or the target changes. |
| `target_drift_boundary` | `target-drift-no-mode-leak` | **prysm** | unclear | f.mode is checked dynamically in blocksFetcher, but there is insufficient evidence to determine if state leaks occur between modeStopOnFinalizedEpoch and non-finalized sync modes. |
| `sync_stall` | `stall-empty-slots-allowed` | **lighthouse** | unclear | Snippets do not show the range response validation logic for empty slots, making this unclear. |
| `sync_stall` | `stall-bounded-recovery` | **lighthouse** | unclear | Although S18 shows restarting failed sync and S2 mentions deciding if stalled, the full timeout/recovery loop is not visible in the snippets. |
| `reorg_during_sync` | `reorg-invalidates-old-target` | **lighthouse** | unclear | While S11 shows restart_sync clearing batches under custody_backfill_sync, standard initial/range sync handling for target changes is not present in the provided snippets. |
| `sync_stall` | `stall-empty-slots-allowed` | **grandine** | unclear | The provided snippets do not show how block range responses are validated or whether empty ranges trigger automatic peer penalties. |
| `reorg_during_sync` | `reorg-invalidates-old-target` | **grandine** | unclear | The codebase features cache_clear functions to discard pending requests, but evidence demonstrating that these are triggered immediately upon detecting a changed target is absent. |
| `reorg_during_sync` | `reorg-no-obsolete-import` | **grandine** | unclear | We can see the block viability checks (e.g. is_block_viable), but there is insufficient evidence to show how grandine terminates obsolete target imports inside block_sync_service. |
| `empty_slot_sparse_response` | `sparse-response-not-violation` | **grandine** | unclear | The snippets do not include the response-handling or peer-scoring logic that checks for block count compared to requested slot range. |
| `empty_slot_sparse_response` | `sparse-response-progress-policy` | **grandine** | unclear | The range sync progression and retry mechanics under sparse responses are not fully detailed in the provided code snippets. |
| `blob_request_window_boundary` | `blob-window-not-required` | **grandine** | unclear | The code implements min_checked_blob_availability_epoch, but the peer scoring/validation logic on blob absence is not present in the provided snippets. |
| `blob_request_window_boundary` | `blob-window-request-bounds` | **grandine** | unclear | Grandine calculates the minimum checked blob availability epoch based on min_epochs_for_blob_sidecars_requests, but the sync manager request-bounds enforcement is truncated in the snippets. |
| `blob_inclusion_proof_failure` | `blob-proof-must-reject` | **grandine** | unclear | No verification or rejection logic is present in the provided snippets. |
| `blob_inclusion_proof_failure` | `blob-proof-no-false-progress` | **grandine** | unclear | No sync manager progress or status update logic in relation to blob validation is present in the provided snippets. |
| `target_drift_boundary` | `target-drift-clear-stale-state` | **grandine** | unclear | We see cache_clear() is executed on back-sync completion in block_sync_service.rs, but the handling of target root changes/drift on forward-sync is not fully shown in the retrieved code. |
| `target_drift_boundary` | `target-drift-no-mode-leak` | **grandine** | unclear | There is insufficient coverage in the provided snippets to verify if finalized-target assumptions leak into head sync during boundary transitions. |
| `sync_stall` | `stall-empty-slots-allowed` | **teku** | unclear | The provided code snippets do not include the range response validation or peer penalization logic, making it impossible to verify how empty responses are handled. |
| `sync_stall` | `stall-bounded-recovery` | **teku** | unclear | The snippets mention a syncStallDetector being stopped and started, but the recovery logic triggered by it is not shown in the available code. |
| `reorg_during_sync` | `reorg-invalidates-old-target` | **teku** | unclear | No relevant sync transition or reorg handling code was provided in the snippets. |
| `reorg_during_sync` | `reorg-no-obsolete-import` | **teku** | unclear | No relevant sync target assessment or epoch-boundary reorg handling code was provided in the snippets. |
| `empty_slot_sparse_response` | `sparse-response-not-violation` | **teku** | unclear | The provided snippets do not show the validation logic applied to incoming range response messages. |
| `empty_slot_sparse_response` | `sparse-response-progress-policy` | **teku** | unclear | No range-sync batch processing or advancement logic was included in the retrieved code snippets. |
| `blob_inclusion_proof_failure` | `blob-proof-must-reject` | **teku** | unclear | The provided code snippets do not contain the implementation of the validation logic or BlobSidecarManager. |
| `blob_inclusion_proof_failure` | `blob-proof-no-false-progress` | **teku** | unclear | The state transition logic after a blob validation failure is not fully shown in the provided snippets. |
| `target_drift_boundary` | `target-drift-clear-stale-state` | **teku** | unclear | The provided snippets do not show the multi-peer or single-peer batch cancellation or stale queue clearance logic on target changes. |
| `target_drift_boundary` | `target-drift-no-mode-leak` | **teku** | unclear | The transition boundaries between finalized-sync and head-sync, and how their respective assumptions are separated, are not shown in the provided snippets. |
| `reorg_during_sync` | `reorg-invalidates-old-target` | **lodestar** | unclear | S1 (updateChains) shows a mechanism to stop obsolete chains, but the snippet is truncated, making it unclear if it invalidates in-flight batches. |
| `reorg_during_sync` | `reorg-no-obsolete-import` | **lodestar** | unclear | S1 and S8 show target determination and chain state updates, but the full implementation of block import protection against obsolete targets is not visible. |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / fetch_batches

- **Guard**: `IsSyncChainStatusSyncing`
- **Clients involved**: prysm, grandine, lodestar
- **Rename directive**: Grandine and Lodestar use IsSyncChainStatusSyncing to represent that the chain is still syncing, which is semantically identical to IsSyncingFinalized used by Prysm.

### A-2: initial_sync / fetch_batches

- **Guard**: `IsSyncChainDone`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse and Teku use IsSyncChainDone to signal sync completion, whereas Prysm, Grandine, and Lodestar use IsSynced.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (1)

#### B-1: initial_sync / sync_to_finalized

- **Guard**: `IsSyncingFinalized`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm separates the initial sync into two distinct sequential stages (syncing to finalized epoch, then syncing to non-finalized epoch) executed via separate functions within its round-robin sync loop. Other clients, such as Teku, dynamically verify if a peer is ahead using a unified status comparison without enforcing distinct sequential state transitions.
- **⚠️ Security Note**: While this structural divergence is verified, any stalling risk at the boundary would require a highly specific reorg chain configuration at the exact transition point, making it a low-likelihood edge case. The overall operational risk is mitigated by standard peer status tracking updates.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/round_robin.go` → `syncToFinalizedEpoch` L[94, 123]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/singlepeer/SyncManager.java` → `isPeerSyncSuitable` L[272, 283]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 2 | 3 | 0.6000 |
| `initial_sync` | 2 | 2 | 4 | 0.6667 |
| `initial_sync` | 3 | 2 | 3 | 0.6000 |
