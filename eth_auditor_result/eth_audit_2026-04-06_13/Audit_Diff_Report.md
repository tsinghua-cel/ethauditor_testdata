# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-06T13:53:48.440904+00:00
**Logic Diff Rate (B-class)**: 0.8496
**Force Stopped**: False
**Convergence Reason**: B-class discovery converged at iteration 3 (b_class iter 2): B-class stable at 1226 over last 2 rounds (values=[1226, 1226]).

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **471** differences were identified: **151** A-class (vocabulary/naming, auto-resolved) and **320** B-class (structural logic divergences). **Security assessment**: 319 CRITICAL and 1 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`regular_sync`** with 145 diffs (95 B-class). The client with the most unique implementation choices is **lighthouse** (deviating in 315 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 151 |
| B-class (structural logic) diffs | 320 |
| — 🔴 CRITICAL | 319 |
| — 🟠 MAJOR | 1 |
| — 🟡 MINOR | 0 |
| Total diffs | 471 |
| Workflows with full agreement | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `regular_sync` | 50 | 95 | 145 | 0% |
| `initial_sync` | 29 | 52 | 81 | 0% |
| `execute_layer_relation` | 18 | 54 | 72 | 0% |
| `block_generate` | 17 | 45 | 62 | 0% |
| `checkpoint_sync` | 19 | 30 | 49 | 0% |
| `attestation_generate` | 12 | 23 | 35 | 0% |
| `aggregate` | 6 | 21 | 27 | 0% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **lighthouse** | 7 | 320 | 315 | 327 |
| **teku** | 66 | 320 | 212 | 386 |
| **prysm** | 84 | 319 | 196 | 403 |
| **lodestar** | 79 | 320 | 192 | 399 |
| **grandine** | 66 | 320 | 173 | 386 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / initial_sync.init

- **Guard**: `TRUE`
- **Clients involved**: grandine, lighthouse
- **Rename directive**: In lighthouse: rename guard `TRUE` → `PeerCountSufficient`

### A-2: initial_sync / initial_sync.init

- **Guard**: `PeerCountSufficient`
- **Clients involved**: grandine, prysm
- **Rename directive**: In prysm: names already aligned

### A-3: initial_sync / initial_sync.init

- **Guard**: `ContextIsNotCancelled`
- **Clients involved**: grandine, prysm
- **Rename directive**: In prysm: rename guard `ContextIsNotCancelled` → `SyncComplete`; rename action `WaitForMinimumPeers` → `SubscribeGossipTopics`

### A-4: initial_sync / initial_sync.network

- **Guard**: `BatchIsComplete`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: names already aligned

### A-5: initial_sync / initial_sync.network

- **Guard**: `SyncChainRequiresBlobsByRange`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `SyncChainRequiresBlobsByRange` → `SyncChainHasPeers`

### A-6: initial_sync / initial_sync.network

- **Guard**: `BatchIsAwaitingDownload`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `BatchIsAwaitingDownload` → `PeerResponseTimedOut`; rename action `RequestBeaconBlocksByRange` → `DecreasePeerScore`

### A-7: initial_sync / initial_sync.network

- **Guard**: `PeerResponseTimedOut`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `PeerResponseTimedOut` → `SyncComplete`; rename action `AdvanceBatchState` → `SubscribeGossipTopics`; rename action `DecreasePeerScore` → `SwitchToRegularSync`

### A-8: initial_sync / initial_sync.network

- **Guard**: `SyncChainHasPeers`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: names already aligned

### A-9: initial_sync / initial_sync.network

- **Guard**: `BatchIsComplete`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: names already aligned

### A-10: initial_sync / initial_sync.network

- **Guard**: `DenebBlobSidecarsRequiredForRange`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `DenebBlobSidecarsRequiredForRange` → `BatchDownloadTimedOut`; rename action `RequestBeaconBlocksByRange` → `DecreasePeerScore`; rename action `RequestBlobSidecarsByRange` → `SwitchSyncPeerForBatch`; rename action `SelectSyncPeer` → ? (no canonical match)

### A-11: initial_sync / initial_sync.processing

- **Guard**: `SyncChainHasPeers`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename action `LogSyncProgress` → ? (no canonical match); rename action `UpdateSyncProgress` → ? (no canonical match)

### A-12: initial_sync / initial_sync.processing

- **Guard**: `SyncComplete`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename action `EmitSyncStatusChangedEvent` → `EmitSyncStateEvent`

### A-13: initial_sync / initial_sync.processing

- **Guard**: `FinalizedCheckpointChanged`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename action `PruneOldStates` → ? (no canonical match); rename action `SendForkchoiceUpdated` → ? (no canonical match)

### A-14: initial_sync / initial_sync.processing

- **Guard**: `SyncChainHasPeers`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename guard `SyncChainHasPeers` → `ImportedAllBatchBlocks`; rename action `LogSyncProgress` → `AddBlockToForkChoice`; rename action `UpdateSyncProgress` → `AdvanceBatchState`

### A-15: initial_sync / initial_sync.processing

- **Guard**: `SyncComplete`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In prysm: rename action `UpdateForkChoiceHead` → `EmitSyncStateEvent`

### A-16: initial_sync / initial_sync.processing

- **Guard**: `ImportedAllBatchBlocks`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In prysm: names already aligned

### A-17: initial_sync / initial_sync.processing

- **Guard**: `IsOptimisticCandidate`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In prysm: rename action `HandleOptimisticBlockImport` → ? (no canonical match); rename action `ImportBlock` → ? (no canonical match)

### A-18: initial_sync / initial_sync.processing

- **Guard**: `BlockHasExecutionPayload`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In prysm: rename guard `BlockHasExecutionPayload` → `SyncChainHasPeers`; rename action `HandleNewPayloadResponse` → `AdvanceBatchState`; rename action `SendNewPayload` → `SelectSyncPeer`

### A-19: initial_sync / initial_sync.processing

- **Guard**: `BlockIsPreMerge`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In prysm: rename guard `BlockIsPreMerge` → `PayloadStatusIsInvalid`; rename action `AddBlockToForkChoice` → `HandleInvalidPayloadStatus`; rename action `ImportBlock` → `InvalidateDescendants`; rename action `PersistBlockToDB` → `PenalizeBatchPeer`

### A-20: initial_sync / initial_sync.processing

- **Guard**: `SyncChainHasPeers`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: rename action `RequestBeaconBlocksByRange` → ? (no canonical match)

### A-21: initial_sync / initial_sync.processing

- **Guard**: `SyncComplete`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: names already aligned

### A-22: initial_sync / initial_sync.processing

- **Guard**: `ImportedAllBatchBlocks`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: names already aligned

### A-23: initial_sync / initial_sync.processing

- **Guard**: `PayloadStatusIsInvalid`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: names already aligned

### A-24: initial_sync / initial_sync.error

- **Guard**: `MaxBatchRetriesReached`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: rename action `DisconnectPeer` → ? (no canonical match)

### A-25: initial_sync / initial_sync.error

- **Guard**: `MaxBatchRetriesReached`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename action `DisconnectPeer` → `DropBatch`

### A-26: initial_sync / initial_sync.error

- **Guard**: `BatchIsInRetryState`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename action `AdvanceBatchState` → ? (no canonical match)

### A-27: initial_sync / initial_sync.error

- **Guard**: `PeerCountSufficient`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `PeerCountSufficient` → `PeerCountBelowMinimum`; rename action `SelectSyncPeer` → ? (no canonical match)

### A-28: initial_sync / initial_sync.recovery

- **Guard**: `PeerCountSufficient`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename action `SelectSyncPeer` → ? (no canonical match)

### A-29: initial_sync / initial_sync.recovery

- **Guard**: `SyncComplete`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename guard `SyncComplete` → `SyncChainHasPeers`; rename action `SubscribeGossipTopics` → `AdvanceBatchState`; rename action `SwitchToRegularSync` → `SelectSyncPeer`

### A-30: regular_sync / regular_sync.init

- **Guard**: `TRUE`
- **Clients involved**: grandine, lighthouse
- **Rename directive**: In lighthouse: rename guard `TRUE` → `IsNotInitialSync`

### A-31: regular_sync / regular_sync.init

- **Guard**: `IsNotInitialSync`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: names already aligned

### A-32: regular_sync / regular_sync.processing

- **Guard**: `ReceivedBlockIsLate`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: rename guard `ReceivedBlockIsLate` → `BlockReceivedFromGossip`

### A-33: regular_sync / regular_sync.processing

- **Guard**: `BlobSidecarIsValid`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: names already aligned

### A-34: regular_sync / regular_sync.processing

- **Guard**: `DataColumnSidecarIsValid`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: names already aligned

### A-35: regular_sync / regular_sync.processing

- **Guard**: `AggregateIsValid`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: names already aligned

### A-36: regular_sync / regular_sync.processing

- **Guard**: `ImportedBlockIsNewHead`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: rename action `ReprocessPendingBlocks` → `PrepareNextSlotState`

### A-37: regular_sync / regular_sync.processing

- **Guard**: `BlockIsOnCanonicalChain`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: rename guard `BlockIsOnCanonicalChain` → `GossipAttestationIsValid`; rename action `ProcessBlockPostImportActions` → `AddAttestationToPool`; rename action `UpdateForkChoiceHead` → `HandleGossipAttestation`

### A-38: regular_sync / regular_sync.processing

- **Guard**: `ChainReorgDetected`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: rename guard `ChainReorgDetected` → `AttestationIsFromFutureSlot`; rename action `EmitChainReorgEvent` → `EnqueueAttestationForReprocessing`

### A-39: regular_sync / regular_sync.processing

- **Guard**: `IsTimelyBlock`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: rename guard `IsTimelyBlock` → `ProposerSlashingIsValid`; rename action `ApplyProposerBoost` → `AddAttestationToPool`

### A-40: regular_sync / regular_sync.processing

- **Guard**: `FinalizedCheckpointChanged`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: rename guard `FinalizedCheckpointChanged` → `AttesterSlashingIsValid`; rename action `EmitFinalizedCheckpointEvent` → `AddAttestationToPool`; rename action `NotifyELFinalizedBlock` → ? (no canonical match); rename action `PruneBlobs` → ? (no canonical match); rename action `PruneForkchoiceStore` → ? (no canonical match); rename action `PruneOldStates` → ? (no canonical match); rename action `PruneOperationsPool` → ? (no canonical match); rename action `PruneSeenCaches` → ? (no canonical match); rename action `UpdateFinalizedCheckpoint` → ? (no canonical match)

### A-41: regular_sync / regular_sync.processing

- **Guard**: `AttestationHeadBlockIsKnown`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: rename guard `AttestationHeadBlockIsKnown` → `VoluntaryExitIsValid`; rename action `ProcessAttestationInForkChoice` → ? (no canonical match); rename action `ValidateGossipAttestation` → ? (no canonical match)

### A-42: regular_sync / regular_sync.processing

- **Guard**: `AllBlobsReceivedForBlock`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: rename guard `AllBlobsReceivedForBlock` → `BLSToExecutionChangeIsValid`; rename action `CacheBlobSidecar` → `AddAttestationToPool`; rename action `MarkBlockAsDataAvailable` → ? (no canonical match)

### A-43: regular_sync / regular_sync.processing

- **Guard**: `SamplingComplete`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: rename guard `SamplingComplete` → `EpochTransitionBoundary`; rename action `CacheDataColumnSidecar` → `ApplyForkChoiceOnSlotBoundary`; rename action `MarkBlockAsDataAvailable` → `NotifySlotClock`

### A-44: regular_sync / regular_sync.processing

- **Guard**: `ImportedBlockIsNewHead`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `ImportedBlockIsNewHead` → `BlockReceivedFromGossip`

### A-45: regular_sync / regular_sync.processing

- **Guard**: `BlobSidecarIsValid`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: names already aligned

### A-46: regular_sync / regular_sync.processing

- **Guard**: `AggregateIsValid`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: names already aligned

### A-47: regular_sync / regular_sync.processing

- **Guard**: `GossipValidationResultIsReject`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: names already aligned

### A-48: regular_sync / regular_sync.processing

- **Guard**: `BlockIsPreMerge`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: names already aligned

### A-49: regular_sync / regular_sync.processing

- **Guard**: `ImportedBlockIsNewHead`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `ImportedBlockIsNewHead` → `DataColumnSidecarIsValid`; rename action `AddBlockToForkChoice` → `CacheDataColumnSidecar`; rename action `EmitHeadEvent` → `HandleGossipDataColumnSidecar`; rename action `PersistBlockToDB` → ? (no canonical match); rename action `UpdateForkChoiceHead` → ? (no canonical match)

### A-50: regular_sync / regular_sync.processing

- **Guard**: `IsTimelyBlock`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `IsTimelyBlock` → `GossipAttestationIsValid`; rename action `ApplyProposerBoost` → `AddAttestationToPool`; rename action `SendForkchoiceUpdated` → `HandleGossipAttestation`

### A-51: regular_sync / regular_sync.processing

- **Guard**: `ReceivedBlockIsLate`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `ReceivedBlockIsLate` → `AttestationIsFromFutureSlot`; rename action `SendForkchoiceUpdated` → `EnqueueAttestationForReprocessing`

### A-52: regular_sync / regular_sync.processing

- **Guard**: `FinalizedCheckpointChanged`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `FinalizedCheckpointChanged` → `SyncCommitteeMessageIsValid`; rename action `EmitFinalizedCheckpointEvent` → `ProcessSyncContribution`; rename action `NotifyELFinalizedBlock` → ? (no canonical match); rename action `PruneForkchoiceStore` → ? (no canonical match); rename action `UpdateFinalizedCheckpoint` → ? (no canonical match)

### A-53: regular_sync / regular_sync.processing

- **Guard**: `AttestationHeadBlockIsKnown`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `AttestationHeadBlockIsKnown` → `ProposerSlashingIsValid`; rename action `ProcessAttestationInForkChoice` → ? (no canonical match)

### A-54: regular_sync / regular_sync.processing

- **Guard**: `AllBlobsReceivedForBlock`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `AllBlobsReceivedForBlock` → `AttesterSlashingIsValid`; rename action `CacheBlobSidecar` → `AddAttestationToPool`; rename action `ReprocessPendingBlocks` → ? (no canonical match)

### A-55: regular_sync / regular_sync.processing

- **Guard**: `BlobsAreAvailable`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `BlobsAreAvailable` → `BlockReceivedFromGossip`; rename action `ImportBlock` → ? (no canonical match); rename action `MarkBlockAsDataAvailable` → ? (no canonical match); rename action `SendNewPayload` → ? (no canonical match)

### A-56: regular_sync / regular_sync.processing

- **Guard**: `TRUE`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `TRUE` → `BlobSidecarIsValid`; rename action `RequestBlobSidecarsByRoot` → `CacheBlobSidecar`

### A-57: regular_sync / regular_sync.processing

- **Guard**: `PayloadStatusIsValid`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `PayloadStatusIsValid` → `DataColumnSidecarIsValid`; rename action `AddBlockToForkChoice` → `CacheDataColumnSidecar`; rename action `PersistBlockToDB` → `HandleGossipDataColumnSidecar`; rename action `SendForkchoiceUpdated` → ? (no canonical match); rename action `SetOptimisticToValid` → ? (no canonical match); rename action `UpdateForkChoiceHead` → ? (no canonical match)

### A-58: regular_sync / regular_sync.processing

- **Guard**: `PayloadStatusIsInvalid`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `PayloadStatusIsInvalid` → `GossipAttestationIsValid`; rename action `HandleInvalidPayloadStatus` → `AddAttestationToPool`; rename action `InvalidateDescendants` → `HandleGossipAttestation`; rename action `MarkBlockAsBad` → `ProcessAttestationInForkChoice`; rename action `RollbackToLastValidAncestor` → ? (no canonical match)

### A-59: regular_sync / regular_sync.processing

- **Guard**: `PayloadStatusIsSyncing`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `PayloadStatusIsSyncing` → `AttestationIsFromFutureSlot`; rename action `AddBlockToForkChoice` → `EnqueueAttestationForReprocessing`; rename action `HandleSyncingPayloadStatus` → ? (no canonical match); rename action `PersistBlockToDB` → ? (no canonical match); rename action `TransitionToOptimisticMode` → ? (no canonical match)

### A-60: regular_sync / regular_sync.processing

- **Guard**: `IsTimelyBlock`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `IsTimelyBlock` → `AggregateIsValid`; rename action `ApplyProposerBoost` → `AddAggregateToPool`; rename action `EmitBlockEvent` → `HandleGossipAggregateAndProof`; rename action `EmitHeadEvent` → `ProcessAttestationInForkChoice`; rename action `ProcessBlockPostImportActions` → ? (no canonical match); rename action `ReprocessPendingBlocks` → ? (no canonical match)

### A-61: regular_sync / regular_sync.processing

- **Guard**: `ChainReorgDetected`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `ChainReorgDetected` → `SyncCommitteeMessageIsValid`; rename action `EmitChainReorgEvent` → `ProcessSyncContribution`; rename action `EmitHeadEvent` → ? (no canonical match); rename action `ReprocessPendingBlocks` → ? (no canonical match); rename action `SendForkchoiceUpdated` → ? (no canonical match)

### A-62: regular_sync / regular_sync.processing

- **Guard**: `FinalizedCheckpointChanged`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `FinalizedCheckpointChanged` → `ProposerSlashingIsValid`; rename action `EmitFinalizedCheckpointEvent` → `AddAttestationToPool`; rename action `NotifyELFinalizedBlock` → ? (no canonical match); rename action `PruneForkchoiceStore` → ? (no canonical match); rename action `ReprocessPendingBlocks` → ? (no canonical match)

### A-63: regular_sync / regular_sync.processing

- **Guard**: `TRUE`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `TRUE` → `AttesterSlashingIsValid`; rename action `EmitBlockEvent` → `AddAttestationToPool`; rename action `EmitHeadEvent` → ? (no canonical match); rename action `ReprocessPendingBlocks` → ? (no canonical match)

### A-64: regular_sync / regular_sync.network

- **Guard**: `MaxLookupAttemptsReached`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In prysm: rename action `MarkBlockAsBad` → ? (no canonical match)

### A-65: regular_sync / regular_sync.network

- **Guard**: `PeerResponseTimedOut`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In prysm: rename guard `PeerResponseTimedOut` → `LookupAlreadyInProgress`; rename action `DecreasePeerScore` → ? (no canonical match); rename action `RequestMissingParentBlock` → ? (no canonical match)

### A-66: regular_sync / regular_sync.network

- **Guard**: `BlockParentIsUnknown`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: rename guard `BlockParentIsUnknown` → `LookupAlreadyInProgress`; rename action `RequestMissingParentBlock` → ? (no canonical match)

### A-67: regular_sync / regular_sync.validation

- **Guard**: `BlockAlreadyExists`
- **Clients involved**: lodestar, teku
- **Rename directive**: In lodestar: names already aligned

### A-68: regular_sync / regular_sync.validation

- **Guard**: `GossipBlockIsValid`
- **Clients involved**: lodestar, teku
- **Rename directive**: In lodestar: rename guard `GossipBlockIsValid` → `BlockParentIsKnown`

### A-69: regular_sync / regular_sync.validation

- **Guard**: `PayloadStatusIsInvalid`
- **Clients involved**: lodestar, teku
- **Rename directive**: In lodestar: rename guard `PayloadStatusIsInvalid` → `TRUE`; rename action `HandleInvalidPayloadStatus` → ? (no canonical match); rename action `InvalidateDescendants` → ? (no canonical match)

### A-70: regular_sync / regular_sync.validation

- **Guard**: `GossipValidationResultIsReject`
- **Clients involved**: lodestar, teku
- **Rename directive**: In lodestar: rename guard `GossipValidationResultIsReject` → `BlockParentIsUnknown`; rename action `DecreasePeerScore` → `HandleOrphanBlock`; rename action `NotifyGossipBlockRejected` → `RequestMissingParentBlock`

### A-71: regular_sync / regular_sync.validation

- **Guard**: `EquivocatingBlockDetected`
- **Clients involved**: lodestar, teku
- **Rename directive**: In lodestar: rename guard `EquivocatingBlockDetected` → `BlockPassesStateTransition`; rename action `ValidateGossipBlockEquivocation` → `ImportBlock`

### A-72: regular_sync / regular_sync.validation

- **Guard**: `BlockPassesStateTransition`
- **Clients involved**: lodestar, teku
- **Rename directive**: In lodestar: rename guard `BlockPassesStateTransition` → `AttestationHeadBlockIsKnown`; rename action `ImportBlock` → `AddAttestationToPool`; rename action `VerifyBlockSignatures` → `ProcessAttestationInForkChoice`; rename action `VerifyBlockStateTransition` → ? (no canonical match)

### A-73: regular_sync / regular_sync.validation

- **Guard**: `BlockIsPreMerge`
- **Clients involved**: lodestar, teku
- **Rename directive**: In lodestar: rename guard `BlockIsPreMerge` → `TRUE`; rename action `ImportBlock` → `EnqueueAttestationForReprocessing`

### A-74: regular_sync / regular_sync.validation

- **Guard**: `BlobsAreAvailable`
- **Clients involved**: lodestar, teku
- **Rename directive**: In lodestar: rename guard `BlobsAreAvailable` → `TRUE`; rename action `MarkBlockAsDataAvailable` → `AddAggregateToPool`

### A-75: regular_sync / regular_sync.validation

- **Guard**: `BlockIsPreMerge`
- **Clients involved**: lodestar, teku
- **Rename directive**: In lodestar: rename guard `BlockIsPreMerge` → `TRUE`

### A-76: regular_sync / regular_sync.validation

- **Guard**: `BlobsAreAvailable`
- **Clients involved**: prysm, teku
- **Rename directive**: In prysm: rename guard `BlobsAreAvailable` → `BlockAlreadyExists`; rename action `MarkBlockAsDataAvailable` → `NotifyGossipBlockValid`; rename action `ProcessAvailabilityAndImport` → `RecordGossipVerdict`

### A-77: regular_sync / regular_sync.validation

- **Guard**: `DataColumnSidecarsAvailable`
- **Clients involved**: prysm, teku
- **Rename directive**: In prysm: rename guard `DataColumnSidecarsAvailable` → `BlockIsFromFutureSlot`; rename action `MarkBlockAsDataAvailable` → `SaveGossipMessageForFuture`; rename action `ProcessAvailabilityAndImport` → ? (no canonical match)

### A-78: regular_sync / regular_sync.validation

- **Guard**: `AvailabilityPendingBlockExpired`
- **Clients involved**: prysm, teku
- **Rename directive**: In prysm: rename guard `AvailabilityPendingBlockExpired` → `BlockParentIsUnknown`; rename action `MarkBlockAsBad` → `HandleOrphanBlock`

### A-79: regular_sync / regular_sync.idle

- **Guard**: `EpochTransitionBoundary`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: rename action `NotifySlotClock` → `PrepareNextSlotState`

### A-80: checkpoint_sync / checkpoint_sync.network

- **Guard**: `SyncChainHasPeers`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `SyncChainHasPeers` → `BackfillComplete`; rename action `RequestBeaconBlocksByRange` → `EmitBackfillSyncCompleteEvent`; rename action `SelectSyncPeer` → `UpdateBackfillAnchor`

### A-81: checkpoint_sync / checkpoint_sync.network

- **Guard**: `BatchIsComplete`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `BatchIsComplete` → `TRUE`

### A-82: checkpoint_sync / checkpoint_sync.network

- **Guard**: `PeerResponseTimedOut`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `PeerResponseTimedOut` → `BackfillComplete`; rename action `DecreasePeerScore` → `EmitBackfillSyncCompleteEvent`

### A-83: checkpoint_sync / checkpoint_sync.network

- **Guard**: `BackfillBatchIsValid`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `BackfillBatchIsValid` → `TRUE`

### A-84: checkpoint_sync / checkpoint_sync.network

- **Guard**: `TRUE`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `TRUE` → `BackfillComplete`

### A-85: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `WeakSubjectivityCheckPassed`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In prysm: rename action `VerifyCheckpointStateRoot` → `ValidateCheckpointBlock`

### A-86: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `CheckpointIsWithinWSPeriod`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In prysm: rename action `ApplyWeakSubjectivityCheck` → ? (no canonical match)

### A-87: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `ForkChoiceStoreIsReady`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename guard `ForkChoiceStoreIsReady` → `NodeHasGenesisState`; rename action `PersistAnchorState` → ? (no canonical match)

### A-88: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `ForkChoiceStoreIsReady`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename guard `ForkChoiceStoreIsReady` → `PeerCountSufficient`

### A-89: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `DataAvailabilityBoundaryReached`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename guard `DataAvailabilityBoundaryReached` → `SyncComplete`; rename action `RequestBeaconBlocksByRange` → `SwitchToRegularSync`; rename action `SelectSyncPeer` → ? (no canonical match); rename action `SkipBlobDownloadBeyondDABoundary` → ? (no canonical match)

### A-90: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `BackfillComplete`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename guard `BackfillComplete` → `PeerCountSufficient`; rename action `EmitSyncStatusChangedEvent` → `CreateSyncChain`

### A-91: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `SyncChainHasPeers`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename guard `SyncChainHasPeers` → `BackfillComplete`; rename action `RequestBeaconBlocksByRange` → ? (no canonical match); rename action `SelectSyncPeer` → ? (no canonical match)

### A-92: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `PeerCountSufficient`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In prysm: rename action `RequestBeaconBlocksByRange` → `CreateSyncChain`

### A-93: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `TRUE`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: rename guard `TRUE` → `NodeHasGenesisState`; rename action `PersistAnchorState` → ? (no canonical match)

### A-94: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `TRUE`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: rename guard `TRUE` → `PeerCountSufficient`

### A-95: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `DataAvailabilityBoundaryReached`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: rename guard `DataAvailabilityBoundaryReached` → `SyncComplete`; rename action `RequestBeaconBlocksByRange` → `SwitchToRegularSync`; rename action `RequestBlobSidecarsByRange` → ? (no canonical match)

### A-96: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `TRUE`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: rename guard `TRUE` → `PeerCountSufficient`; rename action `RequestBeaconBlocksByRange` → `CreateSyncChain`; rename action `SelectSyncPeer` → `UpdateSyncState`

### A-97: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `SyncComplete`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: rename guard `SyncComplete` → `BackfillComplete`; rename action `UpdateSyncState` → ? (no canonical match)

### A-98: checkpoint_sync / checkpoint_sync.init

- **Guard**: `TRUE`
- **Clients involved**: lighthouse, prysm
- **Rename directive**: In prysm: rename action `InitializeBackfillSync` → ? (no canonical match); rename action `InitializeBackfillSyncChain` → ? (no canonical match); rename action `StartBackfillSync` → ? (no canonical match)

### A-99: attestation_generate / attestation_generate.init

- **Guard**: `TRUE`
- **Clients involved**: grandine, lighthouse
- **Rename directive**: In lighthouse: rename guard `TRUE` → `SyncStateIsInSync`

### A-100: attestation_generate / attestation_generate.init

- **Guard**: `ValidatorKeyIsLoaded`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: rename guard `ValidatorKeyIsLoaded` → `SyncStateIsInSync`

### A-101: attestation_generate / attestation_generate.init

- **Guard**: `AttesterDutyAssigned`
- **Clients involved**: grandine, prysm
- **Rename directive**: In prysm: rename action `SubscribeToSubnet` → ? (no canonical match)

### A-102: attestation_generate / attestation_generate.network

- **Guard**: `BeaconNodeIsReachable`
- **Clients involved**: lodestar, teku
- **Rename directive**: In lodestar: names already aligned

### A-103: attestation_generate / attestation_generate.network

- **Guard**: `ExecutionEngineDisconnected`
- **Clients involved**: lodestar, teku
- **Rename directive**: In lodestar: rename guard `ExecutionEngineDisconnected` → `TRUE`

### A-104: attestation_generate / attestation_generate.network

- **Guard**: `BeaconNodeIsReachable`
- **Clients involved**: lodestar, teku
- **Rename directive**: In lodestar: rename guard `BeaconNodeIsReachable` → `TRUE`; rename action `ComputeAttestationSubnet` → ? (no canonical match)

### A-105: attestation_generate / attestation_generate.network

- **Guard**: `HeadStateIsAvailable`
- **Clients involved**: prysm, teku
- **Rename directive**: In prysm: rename guard `HeadStateIsAvailable` → `BeaconNodeIsReachable`

### A-106: attestation_generate / attestation_generate.processing

- **Guard**: `ValidatorKeyIsLoaded`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: rename guard `ValidatorKeyIsLoaded` → `HeadIsDeficient`

### A-107: attestation_generate / attestation_generate.processing

- **Guard**: `AttesterDutyAssigned`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: rename guard `AttesterDutyAssigned` → `HeadStateIsAvailable`; rename action `ComputeSubnetAssignment` → `ProduceAttestationData`

### A-108: attestation_generate / attestation_generate.processing

- **Guard**: `TRUE`
- **Clients involved**: grandine, prysm
- **Rename directive**: In prysm: rename guard `TRUE` → `HeadStateIsAvailable`; rename action `QueryBeaconNodeForAttestationData` → `ProduceAttestationData`

### A-109: attestation_generate / attestation_generate.processing

- **Guard**: `TRUE`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: rename guard `TRUE` → `HeadIsDeficient`

### A-110: attestation_generate / attestation_generate.waiting

- **Guard**: `SlotIsInCurrentOrPreviousEpoch`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: rename guard `SlotIsInCurrentOrPreviousEpoch` → `AttesterDutyAssigned`

### A-111: block_generate / block_generate.init

- **Guard**: `TRUE`
- **Clients involved**: grandine, lighthouse
- **Rename directive**: In lighthouse: rename guard `TRUE` → `ProposerDutyMatchesCurrentSlot`

### A-112: block_generate / block_generate.init

- **Guard**: `ValidatorKeyIsLoaded`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: rename guard `ValidatorKeyIsLoaded` → `ProposerDutyMatchesCurrentSlot`

### A-113: block_generate / block_generate.init

- **Guard**: `ProposerDutyMatchesCurrentSlot`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: rename guard `ProposerDutyMatchesCurrentSlot` → `SyncStateIsInSync`; rename action `ScheduleSlotActions` → ? (no canonical match)

### A-114: block_generate / block_generate.init

- **Guard**: `ProposerDutyMatchesCurrentSlot`
- **Clients involved**: grandine, prysm
- **Rename directive**: In prysm: rename action `ScheduleSlotActions` → ? (no canonical match)

### A-115: block_generate / block_generate.exec

- **Guard**: `PayloadIdIsAvailable`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `PayloadIdIsAvailable` → `TRUE`

### A-116: block_generate / block_generate.network

- **Guard**: `IsDenebForkActive`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: names already aligned

### A-117: block_generate / block_generate.network

- **Guard**: `BlockHasExecutionPayload`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `BlockHasExecutionPayload` → `TRUE`

### A-118: block_generate / block_generate.network

- **Guard**: `IsDenebForkActive`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: names already aligned

### A-119: block_generate / block_generate.processing

- **Guard**: `IsDenebForkActive`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: rename guard `IsDenebForkActive` → `PayloadIdIsAvailable`; rename action `AssembleBeaconBlock` → ? (no canonical match); rename action `GenerateBlobSidecars` → ? (no canonical match); rename action `IncludeAttestationsInBlock` → ? (no canonical match); rename action `IncludeBlobKzgCommitmentsInBlock` → ? (no canonical match); rename action `IncludeExecutionPayloadInBlock` → ? (no canonical match)

### A-120: block_generate / block_generate.processing

- **Guard**: `BlockHasExecutionPayload`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: rename guard `BlockHasExecutionPayload` → `ExecutionLayerAvailable`; rename action `AssembleBeaconBlock` → `CachePayloadIDForProposer`; rename action `IncludeAttestationsInBlock` → `ComputePayloadAttributes`; rename action `IncludeExecutionPayloadInBlock` → `TriggerPayloadBuilding`

### A-121: block_generate / block_generate.processing

- **Guard**: `IsDenebForkActive`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: names already aligned

### A-122: block_generate / block_generate.processing

- **Guard**: `ExecutionPayloadIsBlinded`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: rename guard `ExecutionPayloadIsBlinded` → `ExecutionPayloadHeaderAvailable`

### A-123: block_generate / block_generate.processing

- **Guard**: `TRUE`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: rename guard `TRUE` → `PayloadIdIsAvailable`; rename action `AssembleBeaconBlock` → ? (no canonical match); rename action `IncludeAttestationsInBlock` → ? (no canonical match); rename action `IncludeDepositsInBlock` → ? (no canonical match); rename action `IncludeExecutionPayloadInBlock` → ? (no canonical match)

### A-124: block_generate / block_generate.processing

- **Guard**: `TRUE`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: rename guard `TRUE` → `ExecutionLayerAvailable`; rename action `AssembleBeaconBlock` → `CachePayloadIDForProposer`; rename action `IncludeAttestationsInBlock` → `ComputePayloadAttributes`; rename action `IncludeDepositsInBlock` → `TriggerPayloadBuilding`

### A-125: block_generate / block_generate.processing

- **Guard**: `TRUE`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: rename guard `TRUE` → `IsBuilderEnabled`; rename action `CachePayloadIDForProposer` → ? (no canonical match)

### A-126: block_generate / block_generate.decision

- **Guard**: `IsBuilderEnabled`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: rename action `FallbackToLocalPayload` → ? (no canonical match)

### A-127: block_generate / block_generate.decision

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: rename action `ValidateBuilderBidSignature` → ? (no canonical match)

### A-128: aggregate / aggregate.network

- **Guard**: `BeaconNodeIsReachable`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar: rename guard `BeaconNodeIsReachable` → `TRUE`

### A-129: aggregate / aggregate.init

- **Guard**: `TRUE`
- **Clients involved**: grandine, lighthouse
- **Rename directive**: In lighthouse: rename guard `TRUE` → `SelectedAsAggregator`

### A-130: aggregate / aggregate.init

- **Guard**: `AttesterDutyAssigned`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: names already aligned

### A-131: aggregate / aggregate.waiting

- **Guard**: `SlotIsInCurrentOrPreviousEpoch`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: rename guard `SlotIsInCurrentOrPreviousEpoch` → `AttesterDutyAssigned`

### A-132: aggregate / aggregate.processing

- **Guard**: `AttestationDataMatchesForAggregation`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: names already aligned

### A-133: aggregate / aggregate.processing

- **Guard**: `TRUE`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: rename guard `TRUE` → `AttestationDataMatchesForAggregation`

### A-134: execute_layer_relation / execute_layer_relation.init

- **Guard**: `TRUE`
- **Clients involved**: grandine, lighthouse
- **Rename directive**: In lighthouse: rename guard `TRUE` → `ExecutionEngineConnected`

### A-135: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `OptimisticImportAllowed`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In lodestar: rename guard `OptimisticImportAllowed` → `ForkchoiceUpdateNeeded`; rename action `HandleOptimisticBlockImport` → `ComputeForkchoiceUpdatedParameters`

### A-136: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `BlockHasExecutionPayload`
- **Clients involved**: grandine, prysm
- **Rename directive**: In prysm: rename guard `BlockHasExecutionPayload` → `ForkchoiceUpdateNeeded`; rename action `SendNewPayload` → `ComputeForkchoiceUpdatedParameters`; rename action `ValidateBlobVersionedHashes` → `SendForkchoiceUpdated`

### A-137: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ForkchoiceUpdateNeeded`
- **Clients involved**: grandine, prysm
- **Rename directive**: In prysm: rename guard `ForkchoiceUpdateNeeded` → `BlockHasExecutionPayload`; rename action `ComputePayloadAttributes` → ? (no canonical match); rename action `SendForkchoiceUpdated` → ? (no canonical match)

### A-138: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ExecutionEngineDisconnected`
- **Clients involved**: grandine, prysm
- **Rename directive**: In prysm: rename guard `ExecutionEngineDisconnected` → `PayloadStatusIsValid`; rename action `HandleEngineApiError` → `SetOptimisticToValid`; rename action `UpdateExecutionEngineStatus` → ? (no canonical match)

### A-139: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsInvalid`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: rename action `InvalidateDescendants` → ? (no canonical match)

### A-140: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `TRUE`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: rename guard `TRUE` → `ForkchoiceUpdateNeeded`; rename action `SendNewPayload` → `ComputeForkchoiceUpdatedParameters`

### A-141: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ExecutionEngineDisconnected`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: rename guard `ExecutionEngineDisconnected` → `BlockHasExecutionPayload`; rename action `HandleEngineApiError` → ? (no canonical match)

### A-142: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `ForkchoiceUpdateNeeded`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename action `ComputeForkchoiceUpdatedParameters` → ? (no canonical match)

### A-143: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `PayloadStatusIsSyncing`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename action `TransitionToOptimisticMode` → ? (no canonical match)

### A-144: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `PayloadStatusIsInvalid`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: names already aligned

### A-145: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `ExecutionEngineDisconnected`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: names already aligned

### A-146: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `ProposerDutyMatchesCurrentSlot`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: names already aligned

### A-147: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `TRUE`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename action `CachePayloadIDForProposer` → ? (no canonical match)

### A-148: execute_layer_relation / execute_layer_relation.error

- **Guard**: `PayloadStatusHasLatestValidHash`
- **Clients involved**: grandine, prysm
- **Rename directive**: In prysm: rename action `HandleInvalidExecutionPayload` → ? (no canonical match)

### A-149: execute_layer_relation / execute_layer_relation.error

- **Guard**: `TRUE`
- **Clients involved**: grandine, prysm
- **Rename directive**: In prysm: rename guard `TRUE` → `ExecutionEngineDisconnected`; rename action `SendForkchoiceUpdated` → `SendHeartbeatToExecutionEngine`; rename action `UpdateForkChoiceHead` → ? (no canonical match)

### A-150: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ExecutionEngineConnected`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: rename action `SendHeartbeatToExecutionEngine` → ? (no canonical match)

### A-151: execute_layer_relation / execute_layer_relation.error

- **Guard**: `TRUE`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: rename guard `TRUE` → `ExecutionEngineDisconnected`

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (319)

#### B-1: initial_sync / initial_sync.network

- **Guard**: `BatchDownloadTimedOut`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (initial_sync, network, BatchDownloadTimedOut) present in prysm but no equivalent in lodestar. | State category `network` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-2: initial_sync / initial_sync.network

- **Guard**: `SyncChainHasPeers`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-3: initial_sync / initial_sync.network

- **Guard**: `PeerResponseTimedOut`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-4: initial_sync / initial_sync.network

- **Guard**: `SyncComplete`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-5: initial_sync / initial_sync.network

- **Guard**: `BatchIsComplete`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-6: initial_sync / initial_sync.network

- **Guard**: `MaxBatchRetriesReached`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-7: initial_sync / initial_sync.validation

- **Guard**: `BlockPassesBatchValidation`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validation` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/verifyBlock.ts` → `verifyBlocksInEpoch` L[1, 60]

#### B-8: initial_sync / initial_sync.validation

- **Guard**: `ChainSegmentFailedValidation`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validation` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `initial_sync` exists in lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `onBatchResult` L[60, 100]

#### B-9: initial_sync / initial_sync.processing

- **Guard**: `IsOptimisticCandidate`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (initial_sync, processing, IsOptimisticCandidate) present in lodestar but no equivalent in grandine. | Transition (initial_sync, processing, IsOptimisticCandidate) present in lodestar but no equivalent in teku. | State category `processing` in workflow `initial_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/verifyBlocksExecutionPayloads.ts` → `verifyBlocksExecutionPayload` L[40, 130]

#### B-10: initial_sync / initial_sync.processing

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (initial_sync, processing, PayloadStatusIsInvalid) present in lodestar but no equivalent in grandine. | State category `processing` in workflow `initial_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/verifyBlocksExecutionPayloads.ts` → `verifyBlocksExecutionPayload` L[160, 200]

#### B-11: initial_sync / initial_sync.processing

- **Guard**: `SyncChainHasPeers`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (initial_sync, processing, SyncChainHasPeers) present in lodestar but no equivalent in grandine. | Transition (initial_sync, processing, SyncChainHasPeers) present in lodestar but no equivalent in prysm. | Transition (initial_sync, processing, SyncChainHasPeers) present in lodestar but no equivalent in teku. | State category `processing` in workflow `initial_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `requestBatches` L[1, 30]

#### B-12: initial_sync / initial_sync.processing

- **Guard**: `SyncComplete`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (initial_sync, processing, SyncComplete) present in lodestar but no equivalent in prysm. | Transition (initial_sync, processing, SyncComplete) present in lodestar but no equivalent in teku. | State category `processing` in workflow `initial_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/range.ts` → `updateTarget` L[180, 220]

#### B-13: initial_sync / initial_sync.processing

- **Guard**: `FinalizedCheckpointChanged`
- **Deviating client(s)**: lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (initial_sync, processing, FinalizedCheckpointChanged) present in lodestar but no equivalent in teku. | State category `processing` in workflow `initial_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/importBlock.ts` → `importBlock` L[200, 260]

#### B-14: initial_sync / initial_sync.processing

- **Guard**: `ImportedAllBatchBlocks`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `initial_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `processBatch` L[1, 60]

#### B-15: initial_sync / initial_sync.exec

- **Guard**: `PayloadStatusIsValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `initial_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in teku.

#### B-16: initial_sync / initial_sync.exec

- **Guard**: `PayloadStatusIsSyncing`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `initial_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in teku.

#### B-17: initial_sync / initial_sync.exec

- **Guard**: `PayloadStatusIsAccepted`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `initial_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in teku.

#### B-18: initial_sync / initial_sync.exec

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `initial_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in teku.

#### B-19: initial_sync / initial_sync.exec

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `initial_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in teku.

#### B-20: initial_sync / initial_sync.exec

- **Guard**: `ExecutionEngineConnected`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `initial_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `initial_sync` exists in prysm but is missing in teku.

#### B-21: initial_sync / initial_sync.state

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `state` in workflow `initial_sync` exists in prysm but is missing in grandine. | State category `state` in workflow `initial_sync` exists in prysm but is missing in lighthouse. | State category `state` in workflow `initial_sync` exists in prysm but is missing in lodestar. | State category `state` in workflow `initial_sync` exists in prysm but is missing in teku.

#### B-22: initial_sync / initial_sync.error

- **Guard**: `PeerCountBelowMinimum`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (initial_sync, error, PeerCountBelowMinimum) present in prysm but no equivalent in grandine. | State category `error` in workflow `initial_sync` exists in grandine, prysm, teku but is missing in lighthouse. | State category `error` in workflow `initial_sync` exists in grandine, prysm, teku but is missing in lodestar.

#### B-23: initial_sync / initial_sync.error

- **Guard**: `MaxBatchRetriesReached`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `error` in workflow `initial_sync` exists in grandine, prysm, teku but is missing in lighthouse. | State category `error` in workflow `initial_sync` exists in grandine, prysm, teku but is missing in lodestar.

#### B-24: initial_sync / initial_sync.error

- **Guard**: `BatchIsInRetryState`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `error` in workflow `initial_sync` exists in grandine, prysm, teku but is missing in lighthouse. | State category `error` in workflow `initial_sync` exists in grandine, prysm, teku but is missing in lodestar.

#### B-25: initial_sync / initial_sync.downloading

- **Guard**: `BatchIsAwaitingDownload`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `schedule_batch_download` L[]

#### B-26: initial_sync / initial_sync.downloading

- **Guard**: `SyncChainRequiresBlobsByRange`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `schedule_batch_download` L[]

#### B-27: initial_sync / initial_sync.downloading

- **Guard**: `SyncComplete`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `is_synced` L[]

#### B-28: initial_sync / initial_sync.downloading

- **Guard**: `SyncIsStalled`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `is_stalled` L[]

#### B-29: initial_sync / initial_sync.downloading

- **Guard**: `BatchIsComplete`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `batch_complete` L[]

#### B-30: initial_sync / initial_sync.downloading

- **Guard**: `BatchDownloadTimedOut`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `handle_batch_timeout` L[]

#### B-31: initial_sync / initial_sync.downloading

- **Guard**: `MaxBatchRetriesReached`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `max_retries_reached` L[]

#### B-32: initial_sync / initial_sync.validating

- **Guard**: `BlockPassesBatchValidation`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_requested_block` L[]

#### B-33: initial_sync / initial_sync.validating

- **Guard**: `BatchHasFailedProcessing`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `handle_batch_error` L[]

#### B-34: initial_sync / initial_sync.importing

- **Guard**: `BlockHasExecutionPayload`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `importing` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `importing` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `importing` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `importing` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_requested_block` L[]

#### B-35: initial_sync / initial_sync.importing

- **Guard**: `BlockIsPreMerge`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `importing` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `importing` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `importing` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `importing` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_requested_block` L[]

#### B-36: initial_sync / initial_sync.importing

- **Guard**: `OptimisticImportAllowed`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `importing` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `importing` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `importing` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `importing` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `is_optimistic_candidate` L[]

#### B-37: initial_sync / initial_sync.exec_validation

- **Guard**: `PayloadStatusIsValid`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_payload_status` L[]

#### B-38: initial_sync / initial_sync.exec_validation

- **Guard**: `PayloadStatusIsSyncing`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_syncing_payload` L[]

#### B-39: initial_sync / initial_sync.exec_validation

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_invalid_payload` L[]

#### B-40: initial_sync / initial_sync.exec_validation

- **Guard**: `PayloadStatusIsAccepted`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `initial_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_payload_status` L[]

#### B-41: initial_sync / initial_sync.recovery

- **Guard**: `MaxBatchRetriesReached`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (initial_sync, recovery, MaxBatchRetriesReached) present in lodestar but no equivalent in grandine. | State category `recovery` in workflow `initial_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `recovery` in workflow `initial_sync` exists in grandine, lodestar but is missing in prysm. | State category `recovery` in workflow `initial_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/batch.ts` → `downloadingError` L[50, 80]

#### B-42: initial_sync / initial_sync.recovery

- **Guard**: `SyncIsStalled`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (initial_sync, recovery, SyncIsStalled) present in lodestar but no equivalent in grandine. | State category `recovery` in workflow `initial_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `recovery` in workflow `initial_sync` exists in grandine, lodestar but is missing in prysm. | State category `recovery` in workflow `initial_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/range.ts` → `checkSyncProgress` L[250, 290]

#### B-43: initial_sync / initial_sync.recovery

- **Guard**: `SyncChainHasPeers`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `recovery` in workflow `initial_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `recovery` in workflow `initial_sync` exists in grandine, lodestar but is missing in prysm. | State category `recovery` in workflow `initial_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `requestBatches` L[1, 30]

#### B-44: initial_sync / initial_sync.recovery

- **Guard**: `PeerCountSufficient`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `recovery` in workflow `initial_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `recovery` in workflow `initial_sync` exists in grandine, lodestar but is missing in prysm. | State category `recovery` in workflow `initial_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `resetChain` L[1, 30]

#### B-45: initial_sync / initial_sync.evaluation

- **Guard**: `PeerHasHigherFinalizedEpoch`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `evaluation` in workflow `initial_sync` exists in teku but is missing in grandine. | State category `evaluation` in workflow `initial_sync` exists in teku but is missing in lighthouse. | State category `evaluation` in workflow `initial_sync` exists in teku but is missing in lodestar. | State category `evaluation` in workflow `initial_sync` exists in teku but is missing in prysm.

#### B-46: initial_sync / initial_sync.evaluation

- **Guard**: `SyncComplete`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `evaluation` in workflow `initial_sync` exists in teku but is missing in grandine. | State category `evaluation` in workflow `initial_sync` exists in teku but is missing in lighthouse. | State category `evaluation` in workflow `initial_sync` exists in teku but is missing in lodestar. | State category `evaluation` in workflow `initial_sync` exists in teku but is missing in prysm.

#### B-47: initial_sync / initial_sync.evaluation

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `evaluation` in workflow `initial_sync` exists in teku but is missing in grandine. | State category `evaluation` in workflow `initial_sync` exists in teku but is missing in lighthouse. | State category `evaluation` in workflow `initial_sync` exists in teku but is missing in lodestar. | State category `evaluation` in workflow `initial_sync` exists in teku but is missing in prysm.

#### B-48: initial_sync / initial_sync.decision

- **Guard**: `PeerHasHigherFinalizedEpoch`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `initial_sync` exists in lodestar but is missing in grandine. | State category `decision` in workflow `initial_sync` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `initial_sync` exists in lodestar but is missing in prysm. | State category `decision` in workflow `initial_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/range.ts` → `addPeer` L[50, 80]

#### B-49: initial_sync / initial_sync.decision

- **Guard**: `PeerHasHigherHeadSlot`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `initial_sync` exists in lodestar but is missing in grandine. | State category `decision` in workflow `initial_sync` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `initial_sync` exists in lodestar but is missing in prysm. | State category `decision` in workflow `initial_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/range.ts` → `addPeer` L[80, 110]

#### B-50: initial_sync / initial_sync.decision

- **Guard**: `SyncComplete`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `initial_sync` exists in lodestar but is missing in grandine. | State category `decision` in workflow `initial_sync` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `initial_sync` exists in lodestar but is missing in prysm. | State category `decision` in workflow `initial_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/sync.ts` → `getSyncStatus` L[130, 160]

#### B-51: regular_sync / regular_sync.processing

- **Guard**: `BlockAlreadyExists`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, BlockAlreadyExists) present in prysm but no equivalent in grandine. | Transition (regular_sync, processing, BlockAlreadyExists) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, BlockAlreadyExists) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-52: regular_sync / regular_sync.processing

- **Guard**: `BlockIsKnownBad`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, BlockIsKnownBad) present in prysm but no equivalent in grandine. | Transition (regular_sync, processing, BlockIsKnownBad) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, BlockIsKnownBad) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-53: regular_sync / regular_sync.processing

- **Guard**: `GossipBlockIsValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, GossipBlockIsValid) present in prysm but no equivalent in grandine. | Transition (regular_sync, processing, GossipBlockIsValid) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, GossipBlockIsValid) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-54: regular_sync / regular_sync.processing

- **Guard**: `GossipValidationResultIsReject`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, GossipValidationResultIsReject) present in prysm but no equivalent in grandine. | Transition (regular_sync, processing, GossipValidationResultIsReject) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-55: regular_sync / regular_sync.processing

- **Guard**: `GossipValidationResultIsIgnore`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, GossipValidationResultIsIgnore) present in prysm but no equivalent in grandine. | Transition (regular_sync, processing, GossipValidationResultIsIgnore) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, GossipValidationResultIsIgnore) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-56: regular_sync / regular_sync.processing

- **Guard**: `BlockParentIsKnown`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, BlockParentIsKnown) present in prysm but no equivalent in grandine. | Transition (regular_sync, processing, BlockParentIsKnown) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, BlockParentIsKnown) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-57: regular_sync / regular_sync.processing

- **Guard**: `BlockParentIsUnknown`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, BlockParentIsUnknown) present in prysm but no equivalent in grandine. | Transition (regular_sync, processing, BlockParentIsUnknown) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, BlockParentIsUnknown) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-58: regular_sync / regular_sync.processing

- **Guard**: `BlockPassesStateTransition`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, BlockPassesStateTransition) present in prysm but no equivalent in grandine. | Transition (regular_sync, processing, BlockPassesStateTransition) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, BlockPassesStateTransition) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-59: regular_sync / regular_sync.processing

- **Guard**: `BlockIsPreMerge`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, BlockIsPreMerge) present in prysm but no equivalent in grandine. | Transition (regular_sync, processing, BlockIsPreMerge) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-60: regular_sync / regular_sync.processing

- **Guard**: `BlockIsAvailabilityPending`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, BlockIsAvailabilityPending) present in prysm but no equivalent in grandine. | Transition (regular_sync, processing, BlockIsAvailabilityPending) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, BlockIsAvailabilityPending) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-61: regular_sync / regular_sync.processing

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, TRUE) present in prysm but no equivalent in grandine. | Transition (regular_sync, processing, TRUE) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, TRUE) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-62: regular_sync / regular_sync.processing

- **Guard**: `VoluntaryExitIsValid`
- **Deviating client(s)**: lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, VoluntaryExitIsValid) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, VoluntaryExitIsValid) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-63: regular_sync / regular_sync.processing

- **Guard**: `BLSToExecutionChangeIsValid`
- **Deviating client(s)**: lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, BLSToExecutionChangeIsValid) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, BLSToExecutionChangeIsValid) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-64: regular_sync / regular_sync.processing

- **Guard**: `HeadSlotLagExceedsThreshold`
- **Deviating client(s)**: lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, HeadSlotLagExceedsThreshold) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, HeadSlotLagExceedsThreshold) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-65: regular_sync / regular_sync.processing

- **Guard**: `EpochTransitionBoundary`
- **Deviating client(s)**: lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, EpochTransitionBoundary) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, EpochTransitionBoundary) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-66: regular_sync / regular_sync.processing

- **Guard**: `ImportedBlockIsNewHead`
- **Deviating client(s)**: lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, ImportedBlockIsNewHead) present in prysm but no equivalent in lodestar. | Transition (regular_sync, processing, ImportedBlockIsNewHead) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-67: regular_sync / regular_sync.processing

- **Guard**: `BlockIsFromFutureSlot`
- **Deviating client(s)**: lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, processing, BlockIsFromFutureSlot) present in prysm but no equivalent in teku. | State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-68: regular_sync / regular_sync.processing

- **Guard**: `BlockReceivedFromGossip`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-69: regular_sync / regular_sync.processing

- **Guard**: `BlobSidecarIsValid`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-70: regular_sync / regular_sync.processing

- **Guard**: `DataColumnSidecarIsValid`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-71: regular_sync / regular_sync.processing

- **Guard**: `GossipAttestationIsValid`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-72: regular_sync / regular_sync.processing

- **Guard**: `AttestationIsFromFutureSlot`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-73: regular_sync / regular_sync.processing

- **Guard**: `AggregateIsValid`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-74: regular_sync / regular_sync.processing

- **Guard**: `SyncCommitteeMessageIsValid`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-75: regular_sync / regular_sync.processing

- **Guard**: `ProposerSlashingIsValid`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-76: regular_sync / regular_sync.processing

- **Guard**: `AttesterSlashingIsValid`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `regular_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.

#### B-77: regular_sync / regular_sync.network

- **Guard**: `BlockParentIsKnown`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/reprocess.ts` → `onBlockImport` L[1, 30]

#### B-78: regular_sync / regular_sync.network

- **Guard**: `MaxLookupAttemptsReached`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/unknownBlock.ts` → `downloadBlock` L[30, 60]

#### B-79: regular_sync / regular_sync.network

- **Guard**: `LookupAlreadyInProgress`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/unknownBlock.ts` → `addUnknownBlock` L[1, 20]

#### B-80: regular_sync / regular_sync.validation

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, validation, TRUE) present in teku but no equivalent in lodestar. | Transition (regular_sync, validation, TRUE) present in teku but no equivalent in prysm. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-81: regular_sync / regular_sync.validation

- **Guard**: `BlockParentIsKnown`
- **Deviating client(s)**: grandine, lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, validation, BlockParentIsKnown) present in teku but no equivalent in prysm. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-82: regular_sync / regular_sync.validation

- **Guard**: `BlockPassesStateTransition`
- **Deviating client(s)**: grandine, lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, validation, BlockPassesStateTransition) present in teku but no equivalent in prysm. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-83: regular_sync / regular_sync.validation

- **Guard**: `BlockIsAvailabilityPending`
- **Deviating client(s)**: grandine, lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, validation, BlockIsAvailabilityPending) present in teku but no equivalent in prysm. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-84: regular_sync / regular_sync.validation

- **Guard**: `AttestationHeadBlockIsKnown`
- **Deviating client(s)**: grandine, lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, validation, AttestationHeadBlockIsKnown) present in teku but no equivalent in prysm. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-85: regular_sync / regular_sync.validation

- **Guard**: `BlockAlreadyExists`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-86: regular_sync / regular_sync.validation

- **Guard**: `BlockIsFromFutureSlot`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-87: regular_sync / regular_sync.validation

- **Guard**: `BlockParentIsUnknown`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `regular_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-88: regular_sync / regular_sync.exec

- **Guard**: `PayloadStatusIsValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `regular_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in teku.

#### B-89: regular_sync / regular_sync.exec

- **Guard**: `PayloadStatusIsSyncing`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `regular_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in teku.

#### B-90: regular_sync / regular_sync.exec

- **Guard**: `PayloadStatusIsAccepted`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `regular_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in teku.

#### B-91: regular_sync / regular_sync.exec

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `regular_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in teku.

#### B-92: regular_sync / regular_sync.exec

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `regular_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `regular_sync` exists in prysm but is missing in teku.

#### B-93: regular_sync / regular_sync.state

- **Guard**: `ChainReorgDetected`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `state` in workflow `regular_sync` exists in prysm but is missing in grandine. | State category `state` in workflow `regular_sync` exists in prysm but is missing in lighthouse. | State category `state` in workflow `regular_sync` exists in prysm but is missing in lodestar. | State category `state` in workflow `regular_sync` exists in prysm but is missing in teku.

#### B-94: regular_sync / regular_sync.state

- **Guard**: `IsTimelyBlock`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `state` in workflow `regular_sync` exists in prysm but is missing in grandine. | State category `state` in workflow `regular_sync` exists in prysm but is missing in lighthouse. | State category `state` in workflow `regular_sync` exists in prysm but is missing in lodestar. | State category `state` in workflow `regular_sync` exists in prysm but is missing in teku.

#### B-95: regular_sync / regular_sync.state

- **Guard**: `ReceivedBlockIsLate`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `state` in workflow `regular_sync` exists in prysm but is missing in grandine. | State category `state` in workflow `regular_sync` exists in prysm but is missing in lighthouse. | State category `state` in workflow `regular_sync` exists in prysm but is missing in lodestar. | State category `state` in workflow `regular_sync` exists in prysm but is missing in teku.

#### B-96: regular_sync / regular_sync.state

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `state` in workflow `regular_sync` exists in prysm but is missing in grandine. | State category `state` in workflow `regular_sync` exists in prysm but is missing in lighthouse. | State category `state` in workflow `regular_sync` exists in prysm but is missing in lodestar. | State category `state` in workflow `regular_sync` exists in prysm but is missing in teku.

#### B-97: regular_sync / regular_sync.state

- **Guard**: `FinalizedCheckpointChanged`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `state` in workflow `regular_sync` exists in prysm but is missing in grandine. | State category `state` in workflow `regular_sync` exists in prysm but is missing in lighthouse. | State category `state` in workflow `regular_sync` exists in prysm but is missing in lodestar. | State category `state` in workflow `regular_sync` exists in prysm but is missing in teku.

#### B-98: regular_sync / regular_sync.idle

- **Guard**: `SyncCommitteeMessageIsValid`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, idle, SyncCommitteeMessageIsValid) present in grandine but no equivalent in lodestar. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in prysm. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_sync_committee_message` L[]

#### B-99: regular_sync / regular_sync.idle

- **Guard**: `SyncCommitteeContributionIsValid`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (regular_sync, idle, SyncCommitteeContributionIsValid) present in grandine but no equivalent in lodestar. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in prysm. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_sync_committee_contribution` L[]

#### B-100: regular_sync / regular_sync.idle

- **Guard**: `BlockReceivedFromGossip`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in prysm. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-101: regular_sync / regular_sync.idle

- **Guard**: `GossipAttestationIsValid`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in prysm. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_attestation` L[]

#### B-102: regular_sync / regular_sync.idle

- **Guard**: `AggregateIsValid`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in prysm. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_aggregate_and_proof` L[]

#### B-103: regular_sync / regular_sync.idle

- **Guard**: `BlobSidecarIsValid`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in prysm. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_blob_sidecar` L[]

#### B-104: regular_sync / regular_sync.idle

- **Guard**: `DataColumnSidecarsAvailable`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in prysm. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_data_column_sidecar` L[]

#### B-105: regular_sync / regular_sync.idle

- **Guard**: `HeadSlotLagExceedsThreshold`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in prysm. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `should_sync` L[]

#### B-106: regular_sync / regular_sync.idle

- **Guard**: `EpochTransitionBoundary`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in prysm. | State category `idle` in workflow `regular_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_slot` L[]

#### B-107: regular_sync / regular_sync.validating

- **Guard**: `BlockAlreadyExists`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-108: regular_sync / regular_sync.validating

- **Guard**: `BlockIsPreFinalization`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-109: regular_sync / regular_sync.validating

- **Guard**: `BlockIsFromFutureSlot`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-110: regular_sync / regular_sync.validating

- **Guard**: `BlockParentIsUnknown`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-111: regular_sync / regular_sync.validating

- **Guard**: `GossipBlockIsValid`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-112: regular_sync / regular_sync.validating

- **Guard**: `GossipValidationResultIsReject`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-113: regular_sync / regular_sync.validating

- **Guard**: `EquivocatingBlockDetected`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-114: regular_sync / regular_sync.importing

- **Guard**: `BlockHasBlobCommitments`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `importing` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-115: regular_sync / regular_sync.importing

- **Guard**: `BlockMeetsDataAvailability`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `importing` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_block_imported` L[]

#### B-116: regular_sync / regular_sync.importing

- **Guard**: `BlockHasExecutionPayload`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `importing` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_requested_block` L[]

#### B-117: regular_sync / regular_sync.importing

- **Guard**: `BlockIsPreMerge`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `importing` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_requested_block` L[]

#### B-118: regular_sync / regular_sync.importing

- **Guard**: `BlockPassesStateTransition`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `importing` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `importing` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `transition_functions/src/lib.rs` → `state_transition` L[]

#### B-119: regular_sync / regular_sync.pending

- **Guard**: `AllBlobsReceivedForBlock`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `pending` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `pending` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `pending` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `pending` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_blob_sidecar` L[]

#### B-120: regular_sync / regular_sync.pending

- **Guard**: `SamplingComplete`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `pending` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `pending` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `pending` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `pending` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_data_column_sidecar` L[]

#### B-121: regular_sync / regular_sync.pending

- **Guard**: `BlockIsAvailabilityPending`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `pending` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `pending` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `pending` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `pending` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-122: regular_sync / regular_sync.pending

- **Guard**: `IsFuluForkActive`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `pending` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `pending` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `pending` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `pending` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-123: regular_sync / regular_sync.exec_validation

- **Guard**: `PayloadStatusIsValid`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_payload_status` L[]

#### B-124: regular_sync / regular_sync.exec_validation

- **Guard**: `PayloadStatusIsSyncing`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_syncing_payload` L[]

#### B-125: regular_sync / regular_sync.exec_validation

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_invalid_payload` L[]

#### B-126: regular_sync / regular_sync.exec_validation

- **Guard**: `PayloadStatusIsAccepted`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_payload_status` L[]

#### B-127: regular_sync / regular_sync.downloading

- **Guard**: `BlockParentIsKnown`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `reprocess_pending_blocks` L[]

#### B-128: regular_sync / regular_sync.downloading

- **Guard**: `BlockParentIsUnknown`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-129: regular_sync / regular_sync.downloading

- **Guard**: `MaxBatchRetriesReached`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `regular_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `regular_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `regular_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `regular_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_gossip_block` L[]

#### B-130: regular_sync / regular_sync.steady_state

- **Guard**: `GossipBlockIsValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `regular_sync` exists in teku but is missing in grandine. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in prysm.

#### B-131: regular_sync / regular_sync.steady_state

- **Guard**: `GossipAttestationIsValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `regular_sync` exists in teku but is missing in grandine. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in prysm.

#### B-132: regular_sync / regular_sync.steady_state

- **Guard**: `AggregateIsValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `regular_sync` exists in teku but is missing in grandine. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in prysm.

#### B-133: regular_sync / regular_sync.steady_state

- **Guard**: `BlobSidecarIsValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `regular_sync` exists in teku but is missing in grandine. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in prysm.

#### B-134: regular_sync / regular_sync.steady_state

- **Guard**: `SyncCommitteeMessageIsValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `regular_sync` exists in teku but is missing in grandine. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in prysm.

#### B-135: regular_sync / regular_sync.steady_state

- **Guard**: `HeadSlotLagExceedsThreshold`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `regular_sync` exists in teku but is missing in grandine. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in prysm.

#### B-136: regular_sync / regular_sync.steady_state

- **Guard**: `EpochTransitionBoundary`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `regular_sync` exists in teku but is missing in grandine. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `regular_sync` exists in teku but is missing in prysm.

#### B-137: regular_sync / regular_sync.decision

- **Guard**: `BlockParentIsKnown`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `regular_sync` exists in lodestar but is missing in grandine. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in prysm. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/verifyBlock.ts` → `verifyBlocksSanityChecks` L[60, 100]

#### B-138: regular_sync / regular_sync.decision

- **Guard**: `BlockParentIsUnknown`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `regular_sync` exists in lodestar but is missing in grandine. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in prysm. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/unknownBlock.ts` → `addUnknownBlock` L[1, 40]

#### B-139: regular_sync / regular_sync.decision

- **Guard**: `ChainReorgDetected`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `regular_sync` exists in lodestar but is missing in grandine. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in prysm. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/importBlock.ts` → `importBlock` L[260, 310]

#### B-140: regular_sync / regular_sync.decision

- **Guard**: `FinalizedCheckpointChanged`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `regular_sync` exists in lodestar but is missing in grandine. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in prysm. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/importBlock.ts` → `importBlock` L[200, 260]

#### B-141: regular_sync / regular_sync.decision

- **Guard**: `HeadSlotLagExceedsThreshold`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `regular_sync` exists in lodestar but is missing in grandine. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in prysm. | State category `decision` in workflow `regular_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/sync.ts` → `getSyncStatus` L[90, 130]

#### B-142: regular_sync / regular_sync.waiting

- **Guard**: `AllBlobsReceivedForBlock`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `waiting` in workflow `regular_sync` exists in lodestar but is missing in grandine. | State category `waiting` in workflow `regular_sync` exists in lodestar but is missing in lighthouse. | State category `waiting` in workflow `regular_sync` exists in lodestar but is missing in prysm. | State category `waiting` in workflow `regular_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/seenCache/seenGossipBlockInput.ts` → `getGossipBlockInput` L[1, 50]

#### B-143: regular_sync / regular_sync.waiting

- **Guard**: `DataColumnSidecarsAvailable`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `waiting` in workflow `regular_sync` exists in lodestar but is missing in grandine. | State category `waiting` in workflow `regular_sync` exists in lodestar but is missing in lighthouse. | State category `waiting` in workflow `regular_sync` exists in lodestar but is missing in prysm. | State category `waiting` in workflow `regular_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/verifyDataColumnsSidecar.ts` → `verifyDataColumnSidecars` L[1, 40]

#### B-144: regular_sync / regular_sync.waiting

- **Guard**: `BlockHasBlobCommitments`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `waiting` in workflow `regular_sync` exists in lodestar but is missing in grandine. | State category `waiting` in workflow `regular_sync` exists in lodestar but is missing in lighthouse. | State category `waiting` in workflow `regular_sync` exists in lodestar but is missing in prysm. | State category `waiting` in workflow `regular_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/unknownBlock.ts` → `downloadBlobs` L[1, 40]

#### B-145: checkpoint_sync / checkpoint_sync.network

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, TRUE) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, network, TRUE) present in prysm but no equivalent in teku. | State category `network` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-146: checkpoint_sync / checkpoint_sync.network

- **Guard**: `BeaconNodeIsReachable`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-147: checkpoint_sync / checkpoint_sync.network

- **Guard**: `BackfillComplete`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-148: checkpoint_sync / checkpoint_sync.network

- **Guard**: `DataAvailabilityBoundaryReached`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-149: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `BlockImportResultIsFailedWeakSubjectivity`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, validation, BlockImportResultIsFailedWeakSubjectivity) present in lodestar but no equivalent in prysm. | Transition (checkpoint_sync, validation, BlockImportResultIsFailedWeakSubjectivity) present in lodestar but no equivalent in teku. | State category `validation` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/initState.ts` → `initStateFromAnchorState` L[100, 130]

#### B-150: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `BackfillBatchIsValid`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, validation, BackfillBatchIsValid) present in lodestar but no equivalent in prysm. | Transition (checkpoint_sync, validation, BackfillBatchIsValid) present in lodestar but no equivalent in teku. | State category `validation` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `processBackfillBatch` L[50, 200]

#### B-151: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `ChainSegmentFailedValidation`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, validation, ChainSegmentFailedValidation) present in lodestar but no equivalent in prysm. | Transition (checkpoint_sync, validation, ChainSegmentFailedValidation) present in lodestar but no equivalent in teku. | State category `validation` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `processBackfillBatch` L[100, 150]

#### B-152: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `WeakSubjectivityCheckPassed`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validation` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/initState.ts` → `initStateFromAnchorState` L[50, 100]

#### B-153: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `CheckpointIsWithinWSPeriod`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validation` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in grandine. | State category `validation` in workflow `checkpoint_sync` exists in lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/initState.ts` → `initStateFromAnchorState` L[100, 130]

#### B-154: checkpoint_sync / checkpoint_sync.state

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `state` in workflow `checkpoint_sync` exists in prysm but is missing in grandine. | State category `state` in workflow `checkpoint_sync` exists in prysm but is missing in lighthouse. | State category `state` in workflow `checkpoint_sync` exists in prysm but is missing in lodestar. | State category `state` in workflow `checkpoint_sync` exists in prysm but is missing in teku.

#### B-155: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `NodeHasGenesisState`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, processing, NodeHasGenesisState) present in lodestar but no equivalent in prysm. | State category `processing` in workflow `checkpoint_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/initState.ts` → `initStateFromAnchorState` L[1, 150]

#### B-156: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `BackfillComplete`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, processing, BackfillComplete) present in lodestar but no equivalent in prysm. | State category `processing` in workflow `checkpoint_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `processBackfillBatch` L[200, 240]

#### B-157: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `PeerCountSufficient`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, processing, PeerCountSufficient) present in lodestar but no equivalent in prysm. | State category `processing` in workflow `checkpoint_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `startBackfillSync` L[1, 40]

#### B-158: checkpoint_sync / checkpoint_sync.processing

- **Guard**: `SyncComplete`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `checkpoint_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/sync.ts` → `getSyncStatus` L[130, 160]

#### B-159: checkpoint_sync / checkpoint_sync.init

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `init` in workflow `checkpoint_sync` exists in lighthouse, prysm but is missing in grandine. | State category `init` in workflow `checkpoint_sync` exists in lighthouse, prysm but is missing in lodestar. | State category `init` in workflow `checkpoint_sync` exists in lighthouse, prysm but is missing in teku.

#### B-160: checkpoint_sync / checkpoint_sync.downloading

- **Guard**: `BeaconNodeIsReachable`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/checkpoint_sync.rs` → `fetch_checkpoint` L[]

#### B-161: checkpoint_sync / checkpoint_sync.downloading

- **Guard**: `BatchIsComplete`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `batch_complete` L[]

#### B-162: checkpoint_sync / checkpoint_sync.downloading

- **Guard**: `BackfillComplete`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `is_backfill_complete` L[]

#### B-163: checkpoint_sync / checkpoint_sync.downloading

- **Guard**: `BatchDownloadTimedOut`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in lighthouse. | State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in lodestar. | State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in prysm. | State category `downloading` in workflow `checkpoint_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `handle_batch_timeout` L[]

#### B-164: checkpoint_sync / checkpoint_sync.validating

- **Guard**: `WeakSubjectivityCheckPassed`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/checkpoint_sync.rs` → `verify_state_root` L[]

#### B-165: checkpoint_sync / checkpoint_sync.validating

- **Guard**: `CheckpointIsWithinWSPeriod`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/checkpoint_sync.rs` → `check_ws_period` L[]

#### B-166: checkpoint_sync / checkpoint_sync.validating

- **Guard**: `BackfillBatchIsValid`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `validate_backfill_batch` L[]

#### B-167: checkpoint_sync / checkpoint_sync.validating

- **Guard**: `BatchHasFailedProcessing`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in lodestar. | State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in prysm. | State category `validating` in workflow `checkpoint_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `handle_batch_error` L[]

#### B-168: checkpoint_sync / checkpoint_sync.syncing

- **Guard**: `SyncComplete`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `syncing` in workflow `checkpoint_sync` exists in grandine but is missing in lighthouse. | State category `syncing` in workflow `checkpoint_sync` exists in grandine but is missing in lodestar. | State category `syncing` in workflow `checkpoint_sync` exists in grandine but is missing in prysm. | State category `syncing` in workflow `checkpoint_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `is_synced` L[]

#### B-169: checkpoint_sync / checkpoint_sync.syncing

- **Guard**: `PeerCountSufficient`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `syncing` in workflow `checkpoint_sync` exists in grandine but is missing in lighthouse. | State category `syncing` in workflow `checkpoint_sync` exists in grandine but is missing in lodestar. | State category `syncing` in workflow `checkpoint_sync` exists in grandine but is missing in prysm. | State category `syncing` in workflow `checkpoint_sync` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `update_state` L[]

#### B-170: checkpoint_sync / checkpoint_sync.error

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `error` in workflow `checkpoint_sync` exists in teku but is missing in grandine. | State category `error` in workflow `checkpoint_sync` exists in teku but is missing in lighthouse. | State category `error` in workflow `checkpoint_sync` exists in teku but is missing in lodestar. | State category `error` in workflow `checkpoint_sync` exists in teku but is missing in prysm.

#### B-171: checkpoint_sync / checkpoint_sync.decision

- **Guard**: `BackfillComplete`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `checkpoint_sync` exists in lodestar but is missing in grandine. | State category `decision` in workflow `checkpoint_sync` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `checkpoint_sync` exists in lodestar but is missing in prysm. | State category `decision` in workflow `checkpoint_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `processBackfillBatch` L[200, 240]

#### B-172: checkpoint_sync / checkpoint_sync.decision

- **Guard**: `DataAvailabilityBoundaryReached`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `checkpoint_sync` exists in lodestar but is missing in grandine. | State category `decision` in workflow `checkpoint_sync` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `checkpoint_sync` exists in lodestar but is missing in prysm. | State category `decision` in workflow `checkpoint_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `processBackfillBatch` L[100, 140]

#### B-173: checkpoint_sync / checkpoint_sync.decision

- **Guard**: `SyncChainHasPeers`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `checkpoint_sync` exists in lodestar but is missing in grandine. | State category `decision` in workflow `checkpoint_sync` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `checkpoint_sync` exists in lodestar but is missing in prysm. | State category `decision` in workflow `checkpoint_sync` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `requestBatches` L[1, 30]

#### B-174: attestation_generate / attestation_generate.init

- **Guard**: `AttesterDutyAssigned`
- **Deviating client(s)**: lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, init, AttesterDutyAssigned) present in grandine but no equivalent in lighthouse. | State category `init` in workflow `attestation_generate` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `handle_slot` L[]

#### B-175: attestation_generate / attestation_generate.init

- **Guard**: `SyncStateIsInSync`
- **Deviating client(s)**: prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, init, SyncStateIsInSync) present in grandine but no equivalent in prysm. | State category `init` in workflow `attestation_generate` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `handle_slot` L[]

#### B-176: attestation_generate / attestation_generate.time

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `time` in workflow `attestation_generate` exists in prysm but is missing in grandine. | State category `time` in workflow `attestation_generate` exists in prysm but is missing in lighthouse. | State category `time` in workflow `attestation_generate` exists in prysm but is missing in lodestar. | State category `time` in workflow `attestation_generate` exists in prysm but is missing in teku.

#### B-177: attestation_generate / attestation_generate.network

- **Guard**: `BeaconNodeIsReachable`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `attestation_generate` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `attestation_generate` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-178: attestation_generate / attestation_generate.network

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `attestation_generate` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `attestation_generate` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-179: attestation_generate / attestation_generate.processing

- **Guard**: `IsAltairForkActive`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, processing, IsAltairForkActive) present in grandine but no equivalent in lodestar. | Transition (attestation_generate, processing, IsAltairForkActive) present in grandine but no equivalent in prysm. | Transition (attestation_generate, processing, IsAltairForkActive) present in grandine but no equivalent in teku. | State category `processing` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `produce_attestation` L[]

#### B-180: attestation_generate / attestation_generate.processing

- **Guard**: `PeerCountSufficient`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, processing, PeerCountSufficient) present in grandine but no equivalent in lodestar. | Transition (attestation_generate, processing, PeerCountSufficient) present in grandine but no equivalent in prysm. | Transition (attestation_generate, processing, PeerCountSufficient) present in grandine but no equivalent in teku. | State category `processing` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `publish_attestation` L[]

#### B-181: attestation_generate / attestation_generate.processing

- **Guard**: `HeadIsDeficient`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, processing, HeadIsDeficient) present in grandine but no equivalent in prysm. | State category `processing` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `produce_attestation` L[]

#### B-182: attestation_generate / attestation_generate.processing

- **Guard**: `HeadStateIsAvailable`
- **Deviating client(s)**: lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, processing, HeadStateIsAvailable) present in grandine but no equivalent in teku. | State category `processing` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `produce_attestation` L[]

#### B-183: attestation_generate / attestation_generate.processing

- **Guard**: `IsPostElectraAttestation`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `produce_attestation` L[]

#### B-184: attestation_generate / attestation_generate.validator

- **Guard**: `AttestationIsNotSlashable`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validator` in workflow `attestation_generate` exists in prysm but is missing in grandine. | State category `validator` in workflow `attestation_generate` exists in prysm but is missing in lighthouse. | State category `validator` in workflow `attestation_generate` exists in prysm but is missing in lodestar. | State category `validator` in workflow `attestation_generate` exists in prysm but is missing in teku.

#### B-185: attestation_generate / attestation_generate.validator

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validator` in workflow `attestation_generate` exists in prysm but is missing in grandine. | State category `validator` in workflow `attestation_generate` exists in prysm but is missing in lighthouse. | State category `validator` in workflow `attestation_generate` exists in prysm but is missing in lodestar. | State category `validator` in workflow `attestation_generate` exists in prysm but is missing in teku.

#### B-186: attestation_generate / attestation_generate.waiting

- **Guard**: `AttesterDutyAssigned`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `waiting` in workflow `attestation_generate` exists in grandine, lodestar but is missing in lighthouse. | State category `waiting` in workflow `attestation_generate` exists in grandine, lodestar but is missing in prysm. | State category `waiting` in workflow `attestation_generate` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `wait_for_slot_fraction` L[]

#### B-187: attestation_generate / attestation_generate.validating

- **Guard**: `AttestationIsNotSlashable`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `attestation_generate` exists in grandine but is missing in lodestar. | State category `validating` in workflow `attestation_generate` exists in grandine but is missing in prysm. | State category `validating` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `sign_attestation` L[]

#### B-188: attestation_generate / attestation_generate.validating

- **Guard**: `SlotAlreadySigned`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `attestation_generate` exists in grandine but is missing in lodestar. | State category `validating` in workflow `attestation_generate` exists in grandine but is missing in prysm. | State category `validating` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `slashing_protection/src/lib.rs` → `check_attestation` L[]

#### B-189: attestation_generate / attestation_generate.scheduling

- **Guard**: `AttesterDutyAssigned`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `scheduling` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `scheduling` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `scheduling` in workflow `attestation_generate` exists in teku but is missing in lodestar. | State category `scheduling` in workflow `attestation_generate` exists in teku but is missing in prysm.

#### B-190: attestation_generate / attestation_generate.timing

- **Guard**: `SlotIsAtAttestationDeadline`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `timing` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `timing` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `timing` in workflow `attestation_generate` exists in teku but is missing in lodestar. | State category `timing` in workflow `attestation_generate` exists in teku but is missing in prysm.

#### B-191: attestation_generate / attestation_generate.validation

- **Guard**: `AttestationIsNotSlashable`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validation` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `validation` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `validation` in workflow `attestation_generate` exists in teku but is missing in lodestar. | State category `validation` in workflow `attestation_generate` exists in teku but is missing in prysm.

#### B-192: attestation_generate / attestation_generate.validation

- **Guard**: `SlotAlreadySigned`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validation` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `validation` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `validation` in workflow `attestation_generate` exists in teku but is missing in lodestar. | State category `validation` in workflow `attestation_generate` exists in teku but is missing in prysm.

#### B-193: attestation_generate / attestation_generate.crypto

- **Guard**: `ValidatorKeyIsLoaded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `crypto` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `crypto` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `crypto` in workflow `attestation_generate` exists in teku but is missing in lodestar. | State category `crypto` in workflow `attestation_generate` exists in teku but is missing in prysm.

#### B-194: attestation_generate / attestation_generate.signing

- **Guard**: `AttestationIsNotSlashable`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `signing` in workflow `attestation_generate` exists in lodestar but is missing in grandine. | State category `signing` in workflow `attestation_generate` exists in lodestar but is missing in lighthouse. | State category `signing` in workflow `attestation_generate` exists in lodestar but is missing in prysm. | State category `signing` in workflow `attestation_generate` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/validator/src/services/attestation.ts` → `signAttestation` L[90, 140]

#### B-195: attestation_generate / attestation_generate.signing

- **Guard**: `SlotAlreadySigned`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `signing` in workflow `attestation_generate` exists in lodestar but is missing in grandine. | State category `signing` in workflow `attestation_generate` exists in lodestar but is missing in lighthouse. | State category `signing` in workflow `attestation_generate` exists in lodestar but is missing in prysm. | State category `signing` in workflow `attestation_generate` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/validator/src/slashingProtection/index.ts` → `checkAndInsertAttestation` L[1, 40]

#### B-196: block_generate / block_generate.init

- **Guard**: `SyncStateIsInSync`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, init, SyncStateIsInSync) present in grandine but no equivalent in lighthouse. | Transition (block_generate, init, SyncStateIsInSync) present in grandine but no equivalent in prysm. | State category `init` in workflow `block_generate` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `handle_slot` L[]

#### B-197: block_generate / block_generate.init

- **Guard**: `ProposerDutyMatchesCurrentSlot`
- **Deviating client(s)**: teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `init` in workflow `block_generate` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `handle_slot` L[]

#### B-198: block_generate / block_generate.validator

- **Guard**: `ValidatorKeyIsLoaded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validator` in workflow `block_generate` exists in prysm but is missing in grandine. | State category `validator` in workflow `block_generate` exists in prysm but is missing in lighthouse. | State category `validator` in workflow `block_generate` exists in prysm but is missing in lodestar. | State category `validator` in workflow `block_generate` exists in prysm but is missing in teku.

#### B-199: block_generate / block_generate.validator

- **Guard**: `BlockIsNotSlashable`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validator` in workflow `block_generate` exists in prysm but is missing in grandine. | State category `validator` in workflow `block_generate` exists in prysm but is missing in lighthouse. | State category `validator` in workflow `block_generate` exists in prysm but is missing in lodestar. | State category `validator` in workflow `block_generate` exists in prysm but is missing in teku.

#### B-200: block_generate / block_generate.validator

- **Guard**: `SlotAlreadySigned`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validator` in workflow `block_generate` exists in prysm but is missing in grandine. | State category `validator` in workflow `block_generate` exists in prysm but is missing in lighthouse. | State category `validator` in workflow `block_generate` exists in prysm but is missing in lodestar. | State category `validator` in workflow `block_generate` exists in prysm but is missing in teku.

#### B-201: block_generate / block_generate.exec

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, exec, BuilderBidIsReceivedAndValid) present in prysm but no equivalent in teku. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.

#### B-202: block_generate / block_generate.exec

- **Guard**: `CircuitBreakerTripped`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, exec, CircuitBreakerTripped) present in prysm but no equivalent in teku. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.

#### B-203: block_generate / block_generate.exec

- **Guard**: `BuilderApiTimeout`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, exec, BuilderApiTimeout) present in prysm but no equivalent in teku. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.

#### B-204: block_generate / block_generate.exec

- **Guard**: `BuilderBidValueExceedsLocal`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, exec, BuilderBidValueExceedsLocal) present in prysm but no equivalent in teku. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.

#### B-205: block_generate / block_generate.exec

- **Guard**: `LocalPayloadValueExceedsBuilder`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, exec, LocalPayloadValueExceedsBuilder) present in prysm but no equivalent in teku. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.

#### B-206: block_generate / block_generate.exec

- **Guard**: `IsBuilderEnabled`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.

#### B-207: block_generate / block_generate.exec

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.

#### B-208: block_generate / block_generate.block

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `block` in workflow `block_generate` exists in prysm but is missing in grandine. | State category `block` in workflow `block_generate` exists in prysm but is missing in lighthouse. | State category `block` in workflow `block_generate` exists in prysm but is missing in lodestar. | State category `block` in workflow `block_generate` exists in prysm but is missing in teku.

#### B-209: block_generate / block_generate.network

- **Guard**: `IsDenebForkActive`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `block_generate` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `block_generate` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-210: block_generate / block_generate.network

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `block_generate` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `block_generate` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-211: block_generate / block_generate.processing

- **Guard**: `IsBuilderEnabled`
- **Deviating client(s)**: lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, processing, IsBuilderEnabled) present in grandine but no equivalent in lodestar. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `builder_api/src/lib.rs` → `is_enabled` L[]

#### B-212: block_generate / block_generate.processing

- **Guard**: `ExecutionLayerAvailable`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, processing, ExecutionLayerAvailable) present in grandine but no equivalent in lodestar. | Transition (block_generate, processing, ExecutionLayerAvailable) present in grandine but no equivalent in teku. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `produce_block` L[]

#### B-213: block_generate / block_generate.processing

- **Guard**: `CircuitBreakerTripped`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, processing, CircuitBreakerTripped) present in grandine but no equivalent in lodestar. | Transition (block_generate, processing, CircuitBreakerTripped) present in grandine but no equivalent in teku. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `builder_api/src/lib.rs` → `check_circuit_breaker` L[]

#### B-214: block_generate / block_generate.processing

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, processing, BuilderBidIsReceivedAndValid) present in grandine but no equivalent in lodestar. | Transition (block_generate, processing, BuilderBidIsReceivedAndValid) present in grandine but no equivalent in teku. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `builder_api/src/lib.rs` → `validate_builder_bid` L[]

#### B-215: block_generate / block_generate.processing

- **Guard**: `BuilderApiTimeout`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, processing, BuilderApiTimeout) present in grandine but no equivalent in lodestar. | Transition (block_generate, processing, BuilderApiTimeout) present in grandine but no equivalent in teku. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `builder_api/src/lib.rs` → `get_header_with_timeout` L[]

#### B-216: block_generate / block_generate.processing

- **Guard**: `LocalPayloadValueExceedsBuilder`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, processing, LocalPayloadValueExceedsBuilder) present in grandine but no equivalent in lodestar. | Transition (block_generate, processing, LocalPayloadValueExceedsBuilder) present in grandine but no equivalent in teku. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `builder_api/src/lib.rs` → `compare_payload_values` L[]

#### B-217: block_generate / block_generate.processing

- **Guard**: `ExecutionPayloadHeaderAvailable`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, processing, ExecutionPayloadHeaderAvailable) present in grandine but no equivalent in lodestar. | Transition (block_generate, processing, ExecutionPayloadHeaderAvailable) present in grandine but no equivalent in teku. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `builder_api/src/lib.rs` → `submit_blinded_block` L[]

#### B-218: block_generate / block_generate.processing

- **Guard**: `IsElectraForkActive`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, processing, IsElectraForkActive) present in grandine but no equivalent in lodestar. | Transition (block_generate, processing, IsElectraForkActive) present in grandine but no equivalent in teku. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `produce_block` L[]

#### B-219: block_generate / block_generate.processing

- **Guard**: `IsDenebForkActive`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, processing, IsDenebForkActive) present in grandine but no equivalent in lodestar. | Transition (block_generate, processing, IsDenebForkActive) present in grandine but no equivalent in teku. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `publish_block` L[]

#### B-220: block_generate / block_generate.processing

- **Guard**: `IsBellatrixForkActive`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, processing, IsBellatrixForkActive) present in grandine but no equivalent in lodestar. | Transition (block_generate, processing, IsBellatrixForkActive) present in grandine but no equivalent in teku. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `publish_block` L[]

#### B-221: block_generate / block_generate.processing

- **Guard**: `IsAltairForkActive`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, processing, IsAltairForkActive) present in grandine but no equivalent in lodestar. | Transition (block_generate, processing, IsAltairForkActive) present in grandine but no equivalent in teku. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `produce_block` L[]

#### B-222: block_generate / block_generate.processing

- **Guard**: `IsFuluForkActive`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, processing, IsFuluForkActive) present in grandine but no equivalent in lodestar. | Transition (block_generate, processing, IsFuluForkActive) present in grandine but no equivalent in teku. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `publish_block` L[]

#### B-223: block_generate / block_generate.processing

- **Guard**: `PayloadIdIsAvailable`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `get_payload_id` L[]

#### B-224: block_generate / block_generate.validating

- **Guard**: `BlockIsNotSlashable`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `block_generate` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `block_generate` exists in grandine but is missing in lodestar. | State category `validating` in workflow `block_generate` exists in grandine but is missing in prysm. | State category `validating` in workflow `block_generate` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `sign_block` L[]

#### B-225: block_generate / block_generate.validating

- **Guard**: `SlotAlreadySigned`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `block_generate` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `block_generate` exists in grandine but is missing in lodestar. | State category `validating` in workflow `block_generate` exists in grandine but is missing in prysm. | State category `validating` in workflow `block_generate` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `slashing_protection/src/lib.rs` → `check_block` L[]

#### B-226: block_generate / block_generate.scheduling

- **Guard**: `ProposerDutyMatchesCurrentSlot`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `scheduling` in workflow `block_generate` exists in teku but is missing in grandine. | State category `scheduling` in workflow `block_generate` exists in teku but is missing in lighthouse. | State category `scheduling` in workflow `block_generate` exists in teku but is missing in lodestar. | State category `scheduling` in workflow `block_generate` exists in teku but is missing in prysm.

#### B-227: block_generate / block_generate.crypto

- **Guard**: `ValidatorKeyIsLoaded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `crypto` in workflow `block_generate` exists in teku but is missing in grandine. | State category `crypto` in workflow `block_generate` exists in teku but is missing in lighthouse. | State category `crypto` in workflow `block_generate` exists in teku but is missing in lodestar. | State category `crypto` in workflow `block_generate` exists in teku but is missing in prysm.

#### B-228: block_generate / block_generate.decision

- **Guard**: `PayloadIdIsAvailable`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, decision, PayloadIdIsAvailable) present in lodestar but no equivalent in teku. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/api/impl/validator/index.ts` → `produceBlockV3` L[200, 260]

#### B-229: block_generate / block_generate.decision

- **Guard**: `CircuitBreakerTripped`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, decision, CircuitBreakerTripped) present in lodestar but no equivalent in teku. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/api/impl/validator/index.ts` → `produceBlockV3` L[150, 200]

#### B-230: block_generate / block_generate.decision

- **Guard**: `IsBuilderEnabled`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, decision, IsBuilderEnabled) present in lodestar but no equivalent in teku. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/api/impl/validator/index.ts` → `produceBlockV3` L[200, 300]

#### B-231: block_generate / block_generate.decision

- **Guard**: `PayloadBuildDeadlineReached`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (block_generate, decision, PayloadBuildDeadlineReached) present in lodestar but no equivalent in teku. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/api/impl/validator/index.ts` → `produceBlockV3` L[350, 400]

#### B-232: block_generate / block_generate.decision

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Deviating client(s)**: grandine, lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/api/impl/validator/index.ts` → `produceBlockV3` L[200, 260]

#### B-233: block_generate / block_generate.decision

- **Guard**: `LocalPayloadValueExceedsBuilder`
- **Deviating client(s)**: grandine, lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/api/impl/validator/index.ts` → `produceBlockV3` L[300, 350]

#### B-234: block_generate / block_generate.decision

- **Guard**: `BuilderApiTimeout`
- **Deviating client(s)**: grandine, lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse. | State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/builder/http.ts` → `getHeader` L[50, 90]

#### B-235: block_generate / block_generate.validation

- **Guard**: `BlockIsNotSlashable`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in grandine. | State category `validation` in workflow `block_generate` exists in teku but is missing in lighthouse. | State category `validation` in workflow `block_generate` exists in teku but is missing in lodestar. | State category `validation` in workflow `block_generate` exists in teku but is missing in prysm.

#### B-236: block_generate / block_generate.validation

- **Guard**: `SlotAlreadySigned`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in grandine. | State category `validation` in workflow `block_generate` exists in teku but is missing in lighthouse. | State category `validation` in workflow `block_generate` exists in teku but is missing in lodestar. | State category `validation` in workflow `block_generate` exists in teku but is missing in prysm.

#### B-237: block_generate / block_generate.signing

- **Guard**: `ValidatorKeyIsLoaded`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `signing` in workflow `block_generate` exists in lodestar but is missing in grandine. | State category `signing` in workflow `block_generate` exists in lodestar but is missing in lighthouse. | State category `signing` in workflow `block_generate` exists in lodestar but is missing in prysm. | State category `signing` in workflow `block_generate` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/validator/src/services/block.ts` → `createBlock` L[30, 60]

#### B-238: block_generate / block_generate.signing

- **Guard**: `BlockIsNotSlashable`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `signing` in workflow `block_generate` exists in lodestar but is missing in grandine. | State category `signing` in workflow `block_generate` exists in lodestar but is missing in lighthouse. | State category `signing` in workflow `block_generate` exists in lodestar but is missing in prysm. | State category `signing` in workflow `block_generate` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/validator/src/services/block.ts` → `signBlock` L[100, 140]

#### B-239: block_generate / block_generate.signing

- **Guard**: `SlotAlreadySigned`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `signing` in workflow `block_generate` exists in lodestar but is missing in grandine. | State category `signing` in workflow `block_generate` exists in lodestar but is missing in lighthouse. | State category `signing` in workflow `block_generate` exists in lodestar but is missing in prysm. | State category `signing` in workflow `block_generate` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/validator/src/slashingProtection/index.ts` → `checkAndInsertBlockProposal` L[1, 40]

#### B-240: aggregate / aggregate.committee

- **Guard**: `SelectedAsAggregator`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `committee` in workflow `aggregate` exists in prysm but is missing in grandine. | State category `committee` in workflow `aggregate` exists in prysm but is missing in lighthouse. | State category `committee` in workflow `aggregate` exists in prysm but is missing in lodestar. | State category `committee` in workflow `aggregate` exists in prysm but is missing in teku.

#### B-241: aggregate / aggregate.committee

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `committee` in workflow `aggregate` exists in prysm but is missing in grandine. | State category `committee` in workflow `aggregate` exists in prysm but is missing in lighthouse. | State category `committee` in workflow `aggregate` exists in prysm but is missing in lodestar. | State category `committee` in workflow `aggregate` exists in prysm but is missing in teku.

#### B-242: aggregate / aggregate.committee

- **Guard**: `NoAttestationsCollected`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `committee` in workflow `aggregate` exists in prysm but is missing in grandine. | State category `committee` in workflow `aggregate` exists in prysm but is missing in lighthouse. | State category `committee` in workflow `aggregate` exists in prysm but is missing in lodestar. | State category `committee` in workflow `aggregate` exists in prysm but is missing in teku.

#### B-243: aggregate / aggregate.committee

- **Guard**: `AttestationDataMatchesForAggregation`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `committee` in workflow `aggregate` exists in prysm but is missing in grandine. | State category `committee` in workflow `aggregate` exists in prysm but is missing in lighthouse. | State category `committee` in workflow `aggregate` exists in prysm but is missing in lodestar. | State category `committee` in workflow `aggregate` exists in prysm but is missing in teku.

#### B-244: aggregate / aggregate.time

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `time` in workflow `aggregate` exists in prysm but is missing in grandine. | State category `time` in workflow `aggregate` exists in prysm but is missing in lighthouse. | State category `time` in workflow `aggregate` exists in prysm but is missing in lodestar. | State category `time` in workflow `aggregate` exists in prysm but is missing in teku.

#### B-245: aggregate / aggregate.validator

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validator` in workflow `aggregate` exists in prysm but is missing in grandine. | State category `validator` in workflow `aggregate` exists in prysm but is missing in lighthouse. | State category `validator` in workflow `aggregate` exists in prysm but is missing in lodestar. | State category `validator` in workflow `aggregate` exists in prysm but is missing in teku.

#### B-246: aggregate / aggregate.network

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `aggregate` exists in lodestar, prysm, teku but is missing in grandine. | State category `network` in workflow `aggregate` exists in lodestar, prysm, teku but is missing in lighthouse.

#### B-247: aggregate / aggregate.init

- **Guard**: `AttesterDutyAssigned`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (aggregate, init, AttesterDutyAssigned) present in grandine but no equivalent in lighthouse. | State category `init` in workflow `aggregate` exists in grandine, lighthouse, lodestar but is missing in prysm. | State category `init` in workflow `aggregate` exists in grandine, lighthouse, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `handle_slot` L[]

#### B-248: aggregate / aggregate.init

- **Guard**: `SelectedAsAggregator`
- **Deviating client(s)**: prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `init` in workflow `aggregate` exists in grandine, lighthouse, lodestar but is missing in prysm. | State category `init` in workflow `aggregate` exists in grandine, lighthouse, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `is_aggregator` L[]

#### B-249: aggregate / aggregate.validating

- **Guard**: `SelectedAsAggregator`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `aggregate` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `aggregate` exists in grandine but is missing in lodestar. | State category `validating` in workflow `aggregate` exists in grandine but is missing in prysm. | State category `validating` in workflow `aggregate` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `is_aggregator` L[]

#### B-250: aggregate / aggregate.validating

- **Guard**: `SyncStateIsInSync`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validating` in workflow `aggregate` exists in grandine but is missing in lighthouse. | State category `validating` in workflow `aggregate` exists in grandine but is missing in lodestar. | State category `validating` in workflow `aggregate` exists in grandine but is missing in prysm. | State category `validating` in workflow `aggregate` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `is_aggregator` L[]

#### B-251: aggregate / aggregate.waiting

- **Guard**: `AttesterDutyAssigned`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `waiting` in workflow `aggregate` exists in grandine, lodestar but is missing in lighthouse. | State category `waiting` in workflow `aggregate` exists in grandine, lodestar but is missing in prysm. | State category `waiting` in workflow `aggregate` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `wait_for_slot_fraction` L[]

#### B-252: aggregate / aggregate.processing

- **Guard**: `ValidatorKeyIsLoaded`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (aggregate, processing, ValidatorKeyIsLoaded) present in grandine but no equivalent in lodestar. | Transition (aggregate, processing, ValidatorKeyIsLoaded) present in grandine but no equivalent in teku. | State category `processing` in workflow `aggregate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `aggregate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `publish_aggregate` L[]

#### B-253: aggregate / aggregate.processing

- **Guard**: `NoAttestationsCollected`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `aggregate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `aggregate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `produce_aggregate` L[]

#### B-254: aggregate / aggregate.processing

- **Guard**: `AttestationDataMatchesForAggregation`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `aggregate` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `processing` in workflow `aggregate` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `produce_aggregate` L[]

#### B-255: aggregate / aggregate.evaluation

- **Guard**: `SelectedAsAggregator`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `evaluation` in workflow `aggregate` exists in teku but is missing in grandine. | State category `evaluation` in workflow `aggregate` exists in teku but is missing in lighthouse. | State category `evaluation` in workflow `aggregate` exists in teku but is missing in lodestar. | State category `evaluation` in workflow `aggregate` exists in teku but is missing in prysm.

#### B-256: aggregate / aggregate.evaluation

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `evaluation` in workflow `aggregate` exists in teku but is missing in grandine. | State category `evaluation` in workflow `aggregate` exists in teku but is missing in lighthouse. | State category `evaluation` in workflow `aggregate` exists in teku but is missing in lodestar. | State category `evaluation` in workflow `aggregate` exists in teku but is missing in prysm.

#### B-257: aggregate / aggregate.timing

- **Guard**: `SlotIsAtAggregationDeadline`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `timing` in workflow `aggregate` exists in teku but is missing in grandine. | State category `timing` in workflow `aggregate` exists in teku but is missing in lighthouse. | State category `timing` in workflow `aggregate` exists in teku but is missing in lodestar. | State category `timing` in workflow `aggregate` exists in teku but is missing in prysm.

#### B-258: aggregate / aggregate.crypto

- **Guard**: `ValidatorKeyIsLoaded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `crypto` in workflow `aggregate` exists in teku but is missing in grandine. | State category `crypto` in workflow `aggregate` exists in teku but is missing in lighthouse. | State category `crypto` in workflow `aggregate` exists in teku but is missing in lodestar. | State category `crypto` in workflow `aggregate` exists in teku but is missing in prysm.

#### B-259: aggregate / aggregate.signing

- **Guard**: `ValidatorKeyIsLoaded`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `signing` in workflow `aggregate` exists in lodestar but is missing in grandine. | State category `signing` in workflow `aggregate` exists in lodestar but is missing in lighthouse. | State category `signing` in workflow `aggregate` exists in lodestar but is missing in prysm. | State category `signing` in workflow `aggregate` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/validator/src/services/attestation.ts` → `publishAggregateAndProofs` L[80, 100]

#### B-260: execute_layer_relation / execute_layer_relation.init

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, init, ExecutionEngineDisconnected) present in grandine but no equivalent in lighthouse. | Transition (execute_layer_relation, init, ExecutionEngineDisconnected) present in grandine but no equivalent in prysm. | State category `init` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `execution_engine/src/lib.rs` → `handle_api_error` L[]

#### B-261: execute_layer_relation / execute_layer_relation.init

- **Guard**: `ExecutionEngineConnected`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `init` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `execution_engine/src/lib.rs` → `is_connected` L[]

#### B-262: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `BlockHasExecutionPayload`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, processing, BlockHasExecutionPayload) present in grandine but no equivalent in lodestar. | Transition (execute_layer_relation, processing, BlockHasExecutionPayload) present in grandine but no equivalent in prysm. | Transition (execute_layer_relation, processing, BlockHasExecutionPayload) present in grandine but no equivalent in teku. | State category `processing` in workflow `execute_layer_relation` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_forkchoice_updated_response` L[]

#### B-263: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsValid`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusIsValid) present in grandine but no equivalent in lodestar. | State category `processing` in workflow `execute_layer_relation` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_valid_payload` L[]

#### B-264: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusIsInvalid) present in grandine but no equivalent in lodestar. | Transition (execute_layer_relation, processing, PayloadStatusIsInvalid) present in grandine but no equivalent in prysm. | State category `processing` in workflow `execute_layer_relation` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_invalid_payload` L[]

#### B-265: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ForkchoiceUpdateNeeded`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, processing, ForkchoiceUpdateNeeded) present in grandine but no equivalent in lodestar. | Transition (execute_layer_relation, processing, ForkchoiceUpdateNeeded) present in grandine but no equivalent in prysm. | Transition (execute_layer_relation, processing, ForkchoiceUpdateNeeded) present in grandine but no equivalent in teku. | State category `processing` in workflow `execute_layer_relation` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_forkchoice_updated_response` L[]

#### B-266: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadIdIsAvailable`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, processing, PayloadIdIsAvailable) present in grandine but no equivalent in lodestar. | Transition (execute_layer_relation, processing, PayloadIdIsAvailable) present in grandine but no equivalent in prysm. | Transition (execute_layer_relation, processing, PayloadIdIsAvailable) present in grandine but no equivalent in teku. | State category `processing` in workflow `execute_layer_relation` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_forkchoice_updated_response` L[]

#### B-267: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ProposerDutyMatchesCurrentSlot`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, processing, ProposerDutyMatchesCurrentSlot) present in grandine but no equivalent in lodestar. | Transition (execute_layer_relation, processing, ProposerDutyMatchesCurrentSlot) present in grandine but no equivalent in prysm. | Transition (execute_layer_relation, processing, ProposerDutyMatchesCurrentSlot) present in grandine but no equivalent in teku. | State category `processing` in workflow `execute_layer_relation` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `execution_engine/src/lib.rs` → `get_payload` L[]

#### B-268: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, exec, TRUE) present in prysm but no equivalent in teku. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lodestar.

#### B-269: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `PayloadStatusIsValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lodestar.

#### B-270: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lodestar.

#### B-271: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `PayloadStatusIsSyncing`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lodestar.

#### B-272: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `PayloadStatusIsAccepted`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lodestar.

#### B-273: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lodestar.

#### B-274: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `ForkchoiceUpdateNeeded`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lodestar.

#### B-275: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `ProposerDutyMatchesCurrentSlot`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in grandine. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lighthouse. | State category `exec` in workflow `execute_layer_relation` exists in prysm, teku but is missing in lodestar.

#### B-276: execute_layer_relation / execute_layer_relation.state

- **Guard**: `ForkchoiceUpdateNeeded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `state` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `state` in workflow `execute_layer_relation` exists in prysm but is missing in lighthouse. | State category `state` in workflow `execute_layer_relation` exists in prysm but is missing in lodestar. | State category `state` in workflow `execute_layer_relation` exists in prysm but is missing in teku.

#### B-277: execute_layer_relation / execute_layer_relation.state

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `state` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `state` in workflow `execute_layer_relation` exists in prysm but is missing in lighthouse. | State category `state` in workflow `execute_layer_relation` exists in prysm but is missing in lodestar. | State category `state` in workflow `execute_layer_relation` exists in prysm but is missing in teku.

#### B-278: execute_layer_relation / execute_layer_relation.error

- **Guard**: `PayloadStatusHasLatestValidHash`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, error, PayloadStatusHasLatestValidHash) present in grandine but no equivalent in prysm. | Transition (execute_layer_relation, error, PayloadStatusHasLatestValidHash) present in grandine but no equivalent in teku. | State category `error` in workflow `execute_layer_relation` exists in grandine, prysm, teku but is missing in lighthouse. | State category `error` in workflow `execute_layer_relation` exists in grandine, prysm, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_invalid_payload` L[]

#### B-279: execute_layer_relation / execute_layer_relation.error

- **Guard**: `UnknownBlockHashInPayloadStatus`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, error, UnknownBlockHashInPayloadStatus) present in grandine but no equivalent in prysm. | Transition (execute_layer_relation, error, UnknownBlockHashInPayloadStatus) present in grandine but no equivalent in teku. | State category `error` in workflow `execute_layer_relation` exists in grandine, prysm, teku but is missing in lighthouse. | State category `error` in workflow `execute_layer_relation` exists in grandine, prysm, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_invalid_payload` L[]

#### B-280: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ExecutionEngineConnected`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `error` in workflow `execute_layer_relation` exists in grandine, prysm, teku but is missing in lighthouse. | State category `error` in workflow `execute_layer_relation` exists in grandine, prysm, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `execution_engine/src/lib.rs` → `is_connected` L[]

#### B-281: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `error` in workflow `execute_layer_relation` exists in grandine, prysm, teku but is missing in lighthouse. | State category `error` in workflow `execute_layer_relation` exists in grandine, prysm, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `execution_engine/src/lib.rs` → `heartbeat` L[]

#### B-282: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `BlockHasExecutionPayload`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse. | State category `idle` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar. | State category `idle` in workflow `execute_layer_relation` exists in grandine but is missing in prysm. | State category `idle` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `execution_engine/src/lib.rs` → `new_payload` L[]

#### B-283: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `ForkchoiceUpdateNeeded`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse. | State category `idle` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar. | State category `idle` in workflow `execute_layer_relation` exists in grandine but is missing in prysm. | State category `idle` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `notify_forkchoice_updated` L[]

#### B-284: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse. | State category `idle` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar. | State category `idle` in workflow `execute_layer_relation` exists in grandine but is missing in prysm. | State category `idle` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `execution_engine/src/lib.rs` → `handle_api_error` L[]

#### B-285: execute_layer_relation / execute_layer_relation.exec_validation

- **Guard**: `PayloadStatusIsValid`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_forkchoice_updated_response` L[]

#### B-286: execute_layer_relation / execute_layer_relation.exec_validation

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_forkchoice_updated_response` L[]

#### B-287: execute_layer_relation / execute_layer_relation.exec_validation

- **Guard**: `PayloadStatusIsSyncing`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_forkchoice_updated_response` L[]

#### B-288: execute_layer_relation / execute_layer_relation.exec_validation

- **Guard**: `PayloadStatusIsAccepted`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `handle_payload_status` L[]

#### B-289: execute_layer_relation / execute_layer_relation.exec_validation

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: lighthouse, lodestar, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in prysm. | State category `exec_validation` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `execution_engine/src/lib.rs` → `handle_api_error` L[]

#### B-290: execute_layer_relation / execute_layer_relation.steady_state

- **Guard**: `BlockHasExecutionPayload`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in grandine. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in prysm.

#### B-291: execute_layer_relation / execute_layer_relation.steady_state

- **Guard**: `FinalizedCheckpointChanged`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in grandine. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in prysm.

#### B-292: execute_layer_relation / execute_layer_relation.steady_state

- **Guard**: `ProposerDutyMatchesCurrentSlot`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in grandine. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in prysm.

#### B-293: execute_layer_relation / execute_layer_relation.steady_state

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in grandine. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in prysm.

#### B-294: execute_layer_relation / execute_layer_relation.steady_state

- **Guard**: `ForkchoiceUpdateNeeded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in grandine. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in prysm.

#### B-295: execute_layer_relation / execute_layer_relation.steady_state

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lighthouse, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in grandine. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in lodestar. | State category `steady_state` in workflow `execute_layer_relation` exists in teku but is missing in prysm.

#### B-296: execute_layer_relation / execute_layer_relation.network

- **Guard**: `BlockHasExecutionPayload`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/verifyBlocksExecutionPayloads.ts` → `verifyBlocksExecutionPayload` L[1, 40]

#### B-297: execute_layer_relation / execute_layer_relation.network

- **Guard**: `BlockIsPreMerge`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/verifyBlocksExecutionPayloads.ts` → `verifyBlocksExecutionPayload` L[1, 20]

#### B-298: execute_layer_relation / execute_layer_relation.network

- **Guard**: `IsDenebForkActive`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/verifyBlobsSidecar.ts` → `validateBlobsAndKzgCommitments` L[1, 50]

#### B-299: execute_layer_relation / execute_layer_relation.network

- **Guard**: `ForkchoiceUpdateNeeded`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/importBlock.ts` → `importBlock` L[310, 360]

#### B-300: execute_layer_relation / execute_layer_relation.network

- **Guard**: `ForkchoiceUpdatedPayloadStatusIsValid`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `network` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `notifyForkchoiceUpdate` L[40, 60]

#### B-301: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusIsValid`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/verifyBlocksExecutionPayloads.ts` → `verifyBlocksExecutionPayload` L[40, 90]

#### B-302: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/verifyBlocksExecutionPayloads.ts` → `verifyBlocksExecutionPayload` L[160, 200]

#### B-303: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusIsSyncing`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/verifyBlocksExecutionPayloads.ts` → `verifyBlocksExecutionPayload` L[90, 130]

#### B-304: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusIsAccepted`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/verifyBlocksExecutionPayloads.ts` → `verifyBlocksExecutionPayload` L[110, 130]

#### B-305: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusIsInvalidBlockHash`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `parsePayloadStatus` L[80, 100]

#### B-306: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `fetchWithRetries` L[200, 240]

#### B-307: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `ForkchoiceUpdatedPayloadIdReturned`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/prepareNextSlot.ts` → `prepareForNextSlot` L[120, 160]

#### B-308: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `ProposerDutyMatchesCurrentSlot`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/prepareNextSlot.ts` → `prepareForNextSlot` L[60, 160]

#### B-309: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `ForkchoiceUpdatedPayloadStatusIsValid`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `decision` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `notifyForkchoiceUpdate` L[40, 60]

#### B-310: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `LatestValidHashIsAncestor`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/fork-choice/src/forkChoice/forkChoice.ts` → `validateLatestHash` L[1, 140]

#### B-311: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/fork-choice/src/forkChoice/forkChoice.ts` → `validateLatestHash` L[1, 60]

#### B-312: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ExecutionEngineConnected`
- **Deviating client(s)**: grandine, lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `exchangeCapabilities` L[1, 30]

#### B-313: initial_sync / initial_sync.*

- **Guard**: `*`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Workflow `initial_sync` is substantive in grandine, lodestar, prysm, teku but only a stub in lighthouse.

#### B-314: regular_sync / regular_sync.*

- **Guard**: `*`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Workflow `regular_sync` is substantive in grandine, lodestar, prysm, teku but only a stub in lighthouse.

#### B-315: checkpoint_sync / checkpoint_sync.*

- **Guard**: `*`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Workflow `checkpoint_sync` is substantive in grandine, lodestar, prysm, teku but only a stub in lighthouse.

#### B-316: attestation_generate / attestation_generate.*

- **Guard**: `*`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Workflow `attestation_generate` is substantive in grandine, lodestar, prysm, teku but only a stub in lighthouse.

#### B-317: block_generate / block_generate.*

- **Guard**: `*`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Workflow `block_generate` is substantive in grandine, lodestar, prysm, teku but only a stub in lighthouse.

#### B-318: aggregate / aggregate.*

- **Guard**: `*`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Workflow `aggregate` is substantive in grandine, lodestar, prysm, teku but only a stub in lighthouse.

#### B-319: execute_layer_relation / execute_layer_relation.*

- **Guard**: `*`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Workflow `execute_layer_relation` is substantive in grandine, lodestar, prysm, teku but only a stub in lighthouse.

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (1)

#### B-320: initial_sync / initial_sync.init

- **Guard**: `SyncComplete`
- **Deviating client(s)**: lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (initial_sync, init, SyncComplete) present in grandine but no equivalent in lighthouse. | Transition (initial_sync, init, SyncComplete) present in grandine but no equivalent in lodestar. | Transition (initial_sync, init, SyncComplete) present in grandine but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/sync_manager.rs` → `is_synced` L[]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Iter | A-class | B-class | Logic Diff Rate |
|------|---------|---------|-----------------|
| 1 | 0 | 0 | 0.0000 |
| 2 | 230 | 1226 | 0.8108 |
| 3 | 151 | 1226 | 0.8496 |
