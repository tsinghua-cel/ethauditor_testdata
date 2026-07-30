# EthAuditor — Audit Diff Report

**Generated at**: 2026-06-22T04:38:24.595116+00:00
**Logic Diff Rate (B-class)**: 0.0816
**Force Stopped**: False
**Convergence Reason**: [initial_sync] B-class converged at iter 4 (b_iter 1): stable at 4 ([3, 4])

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 1 core workflows. A total of **5** differences were identified: **1** A-class (vocabulary/naming, auto-resolved) and **4** B-class (structural logic divergences). **Security assessment**: 0 CRITICAL and 4 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`initial_sync`** with 5 diffs (4 B-class). The client with the most unique implementation choices is **teku** (deviating in 2 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 1 |
| B-class (structural logic) diffs | 4 |
| — 🔴 CRITICAL | 0 |
| — 🟠 MAJOR | 4 |
| — 🟡 MINOR | 0 |
| 🚨 Consensus Vulnerabilities | 0 |
| Total diffs | 5 |
| Workflows with full agreement | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `initial_sync` | 1 | 4 | 5 | 60% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **teku** | 1 | 4 | 2 | 5 |
| **grandine** | 1 | 4 | 1 | 5 |
| **prysm** | 1 | 4 | 1 | 5 |
| **lighthouse** | 1 | 4 | 0 | 5 |
| **lodestar** | 1 | 4 | 0 | 5 |

## LSG Transition Type Coverage

Breakdown of extracted transitions by type. Higher `error` and `boundary` counts indicate better coverage of non-happy-path code.

| Client | Normal | Error | Boundary | Total | Error+Boundary% |
|--------|--------|-------|----------|-------|-----------------|
| **grandine** | 4 | 2 | 4 | 10 | 60% |
| **lighthouse** | 3 | 4 | 3 | 10 | 70% |
| **lodestar** | 5 | 4 | 1 | 10 | 50% |
| **prysm** | 4 | 2 | 2 | 8 | 50% |
| **teku** | 5 | 4 | 1 | 10 | 50% |

## Initial Sync Gold-Set Coverage

Code-verified checklist coverage for this branch's focused workflow. This is a regression-oriented precision metric for key normal, error, and boundary paths in `initial_sync`.

| Client | Matched | Total | Coverage | Missing IDs |
|--------|---------|-------|----------|-------------|
| **grandine** | 0 | 5 | 0% | `checkpoint-load-creates-backsync`, `storage-mode-bounds-backsync`, `blob-and-data-column-backsync`, `final-checkpoint-mismatch`, `back-sync-peer-blacklist` |
| **lighthouse** | 2 | 5 | 40% | `unknown-finalized-root-triggers-finalized-sync`, `finalized-target-head-extension`, `rpc-error-chain-removal` |
| **lodestar** | 1 | 5 | 20% | `peer-balancer-retry-selection`, `batch-buffer-boundary`, `invalid-batch-peer-penalty`, `max-processing-attempts-escalation` |
| **prysm** | 2 | 5 | 40% | `round-robin-sync-loop`, `deneb-origin-sidecars`, `blob-sidecars-by-range` |
| **teku** | 1 | 5 | 20% | `stall-detector-restart`, `stall-detector-epoch-aware-progress`, `blob-sidecar-single-peer-factory`, `target-changed-exit` |

## 🎯 Fault Scenario Coverage Matrix

Shows whether each client's LSG captures handling for each predefined fault scenario. ✅ = covered, ❌ = not found, — = not scanned.

| Scenario | prysm | lighthouse | grandine | teku | lodestar |
|---|---|---|---|---|---|
| `sync_stall` | ❌ | ❌ | ✅(IsRangeRequestTimedOut) | ❌ | ❌ |
| `reorg_during_sync` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `invalid_batch_retry` | ✅(IsPunishableError) | ✅(IsPunishableError) | ❌ | ✅(IsPeerSyncSuitable) | ✅(ShouldReportPeerOnBatchError) |
| `blob_sidecar_gap` | ✅(IsPunishableError) | ❌ | ❌ | ✅(ShouldRetryBlocksAndBlobSidecarsByRangeRequest) | ❌ |
| `target_drift_boundary` | ❌ | ❌ | ❌ | ❌ | ❌ |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / initial_sync.complete

- **Guard**: `IsForwardSynced`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Aligning final sync-completion actions: Prysm uses MarkSynced, Teku uses SetForwardSynced, while Lighthouse, Grandine, and Lodestar use both MarkSynced and SetForwardSynced in their final transitions to complete.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (4)

#### B-1: initial_sync / initial_sync.process_batches

- **Guard**: `IsParentUnknown`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: When encountering a block with an unknown parent during initial sync, Lighthouse and Grandine immediately clean up descendants using RemoveAndDownscoreDescendants and transition back to wait_for_peers. Teku and Lodestar instead transition to retry_failed_batch (with Teku downscoring the peer and Lodestar reporting the peer). Prysm completely lacks an explicit transition handling for IsParentUnknown.
- **⚠️ Security Note**: The lack of an explicit transition path for handling unknown parent blocks in Prysm can lead to sync stalls or endless retries of unviable chain segments if a peer feeds Prysm a block whose parent is missing, as it does not trigger the cleanup and peer-re-evaluation steps present in the other clients.

#### B-2: initial_sync / initial_sync.fetch_batches

- **Guard**: `IsBlobValidationFailure`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: During block/blob download in initial sync, Teku explicitly defines a transition for IsBlobValidationFailure to downscore the peer and move to retry_failed_batch. Other clients (Prysm, Lighthouse, Grandine, Lodestar) do not isolate blob validation failures into a dedicated state transition, either grouping them under generic batch processing errors or lacking a specific scoring response in their sync loop transitions.
- **⚠️ Security Note**: If non-Teku clients do not explicitly downscore or disconnect peers who serve valid blocks but invalid/corrupted blob sidecars, they are vulnerable to a targeted DoS attack where a malicious peer stalls initial sync by repeatedly supplying invalid blobs while avoiding peer penalties.

#### B-3: initial_sync / initial_sync.complete

- **Guard**: `IsHistoricalSyncActive`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Upon completing the initial sync, Teku's state machine checks if historical sync is active via IsHistoricalSyncActive and loops back to wait_for_peers using UpdateSyncState to fetch historical blocks. In contrast, Prysm, Lighthouse, Grandine, and Lodestar treat complete as a terminal state in this workflow and manage historical backfill externally.
- **⚠️ Security Note**: This is an architectural state flow difference that couples historical backfill directly to the initial sync loop in Teku, potentially affecting peer prioritization and connection handling immediately post-sync compared to the other four clients.

#### B-4: initial_sync / initial_sync.stalled

- **Guard**: `ShouldReSync`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine introduces a dedicated stalled state when a range request times out (IsRangeRequestTimedOut), recovering via ShouldReSync and TriggerReSync to reset back to wait_for_peers. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not have a separate stalled state or a ShouldReSync transition, handling timeouts via direct downscoring or standard peer/batch retry mechanisms.
- **⚠️ Security Note**: The presence of a dedicated stalled state that triggers a full resync could be exploited by an adversary who can selectively cause range request timeouts (e.g., via traffic shaping or eclipse attacks) to force Grandine into a continuous loop of resetting its sync process.

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 2 | 5 | 0.7143 |
| `initial_sync` | 2 | 1 | 3 | 0.7500 |
| `initial_sync` | 3 | 1 | 3 | 0.7500 |
| `initial_sync` | 4 | 1 | 4 | 0.8000 |
