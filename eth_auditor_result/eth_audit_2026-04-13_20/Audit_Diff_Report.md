# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-13T20:32:54.846811+00:00
**Logic Diff Rate (B-class)**: 0.0276
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] MAX_ITER_PHASE2 (6) reached. A-class=19.

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **128** differences were identified: **104** A-class (vocabulary/naming, auto-resolved) and **24** B-class (structural logic divergences). **Security assessment**: 5 CRITICAL and 17 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`initial_sync`** with 28 diffs (1 B-class). The client with the most unique implementation choices is **lighthouse** (deviating in 13 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 104 |
| B-class (structural logic) diffs | 24 |
| — 🔴 CRITICAL | 5 |
| — 🟠 MAJOR | 17 |
| — 🟡 MINOR | 2 |
| Total diffs | 128 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was verified against source code. Only **verified** diffs appear in the report below.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 24 |
| ⬇️ Downgraded | 0 |
| ❌ Rejected (false positive) | 22 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `initial_sync` | 27 | 1 | 28 | 98% |
| `execute_layer_relation` | 19 | 4 | 23 | 93% |
| `aggregate` | 16 | 5 | 21 | 85% |
| `regular_sync` | 19 | 2 | 21 | 97% |
| `block_generate` | 13 | 2 | 15 | 95% |
| `attestation_generate` | 5 | 8 | 13 | 71% |
| `checkpoint_sync` | 5 | 2 | 7 | 96% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **lighthouse** | 79 | 22 | 13 | 101 |
| **prysm** | 88 | 22 | 11 | 110 |
| **lodestar** | 82 | 22 | 11 | 104 |
| **grandine** | 81 | 22 | 9 | 103 |
| **teku** | 78 | 22 | 8 | 100 |
| **Lodestar** | 13 | 2 | 1 | 15 |
| **Teku** | 13 | 2 | 1 | 15 |
| **Grandine** | 13 | 2 | 0 | 15 |
| **Lighthouse** | 13 | 2 | 0 | 15 |
| **Prysm** | 13 | 2 | 0 | 15 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / initial_setup

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action to start range synchronization is named 'StartRangeSync' in Prysm, Lodestar, and Grandine, but 'InitializeForwardSync' in Teku. 'StartRangeSync' is preferred as canonical.

### A-2: initial_sync / finding_sync_target

- **Guard**: `HasSuitablePeerForSync`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action to mark a peer as the sync target is named 'MarkPeerAsSyncTarget' in Teku, but 'SetSyncTarget' in Lodestar. 'SetSyncTarget' is preferred as canonical.

### A-3: initial_sync / requesting_blocks_and_blobs

- **Guard**: `IsDenebActive`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action to request blob sidecars by range is named 'RequestBlobSidecarsByRangeForBatch' in Prysm, Teku, and Lodestar, but 'RequestBlobSidecarsByRange' in Lighthouse and Grandine. 'RequestBlobSidecarsByRangeForBatch' is preferred as canonical for its specificity.

### A-4: initial_sync / awaiting_response

- **Guard**: `IsRangeSyncResponseSuccessful`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for a successful range sync response is 'IsRangeSyncResponseSuccessful' in Prysm, Lighthouse, Grandine, and Teku, but 'BatchIsComplete' in Lodestar. 'IsRangeSyncResponseSuccessful' is preferred as canonical.

### A-5: initial_sync / awaiting_response

- **Guard**: `IsRangeSyncRequestTimedOut`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions taken for a timed-out range sync request vary. 'InitiateRangeRequestRetry' (Teku) and 'RetryRangeSyncRequest' (Lodestar) are similar in intent to re-attempt the request. 'RetryRangeSyncRequest' is preferred as canonical. 'SwitchSyncPeerForBatch' (Prysm) focuses on changing the peer, while 'AbortRangeSyncRequest' (Lighthouse) stops the current request.

### A-6: initial_sync / awaiting_response

- **Guard**: `IsRangeSyncRequestTimedOut`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for reporting a range sync error vary. 'ReportRangeSyncError' (Prysm, Grandine, Teku, Lodestar) is canonical for error reporting. 'MarkRangeSyncRequestFailed' (Lighthouse, Lodestar) is canonical for updating request status.

### A-7: initial_sync / awaiting_response

- **Guard**: `RangeSyncResponseIsMalformed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for handling a malformed range sync response vary. 'PenalizePeer' (Prysm, Lighthouse, Teku, Lodestar) is canonical. 'DecreasePeerScore' (Grandine) is a specific form of penalization.

### A-8: initial_sync / processing_response

- **Guard**: `RangeSyncBatchIsValid`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Rename directive**: The action to process range sync blocks varies. 'ProcessBeaconBlocksByRangeResponse' (Prysm, Grandine) and 'ProcessRangeSyncResponse' (Teku) handle the overall response. 'ProcessRangeSyncBlockBatch' (Lodestar) processes the extracted block batch. 'ProcessRangeSyncResponse' is preferred as canonical for processing the entire response.

### A-9: initial_sync / processing_response

- **Guard**: `RangeSyncBatchIsValid`
- **Clients involved**: prysm, grandine
- **Rename directive**: The action to process block and blob batches is 'ProcessBlockAndBlobBatch' in Prysm and 'ProcessBlobSidecarBatch' in Grandine. 'ProcessBlockAndBlobBatch' is preferred as canonical for its broader scope.

### A-10: initial_sync / downloading_blobs

- **Guard**: `SyncBatchIsEmpty`
- **Clients involved**: prysm, grandine
- **Rename directive**: The guard for an empty sync batch is 'SyncBatchIsEmpty' in Prysm, and 'BeaconBlocksByRangeResponseIsEmpty' (in processing_response) in Grandine. 'RangeSyncResponseIsEmpty' (used in awaiting_response) is a more general and canonical name for an empty response.

### A-11: initial_sync / batch_validation

- **Guard**: `BatchValidationFailed`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Rename directive**: The guard for batch validation failure is 'BatchValidationFailed' in Prysm, Teku, and Lodestar, but 'RangeSyncBatchValidationFailed' in Grandine. 'BatchValidationFailed' is preferred as canonical.

### A-12: initial_sync / batch_validation

- **Guard**: `BatchValidationFailed`
- **Clients involved**: prysm, teku, lodestar
- **Rename directive**: Actions taken when batch validation fails include 'MarkBlockAsBad' (Prysm, Lodestar) and 'DiscardInvalidBlockBatch' (Teku). 'MarkBlockAsBad' is preferred as canonical for explicitly marking the block's status.

### A-13: initial_sync / importing_batch

- **Guard**: `IsOptimisticCandidate`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action to transition to optimistic mode is 'TransitionToOptimisticMode' in Prysm, but implicit or part of other actions in Lighthouse, Grandine, and Teku. Prysm's explicit transition is kept for clarity.

### A-14: initial_sync / importing_batch

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action to process a single sync block is 'ProcessSingleSyncBlock' in Prysm, 'ProcessRangeSyncBlockBatch' in Lighthouse and Grandine, 'ProcessSyncBlockQueue' in Teku, and 'ImportBlockBatch' in Lodestar. 'ProcessRangeSyncBlockBatch' is chosen as canonical for processing a batch of blocks.

### A-15: initial_sync / el_payload_validation

- **Guard**: `PayloadStatusIsInvalid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: When the payload status is invalid, Prysm's action 'ReportCLInvalidBlockToEL' is specific to its internal reporting mechanism and not present in other clients.

### A-16: initial_sync / post_batch_processing

- **Guard**: `FinalizedCheckpointChanged`
- **Clients involved**: prysm, lighthouse, teku, lodestar
- **Rename directive**: The action to emit a finalized checkpoint event is 'EmitFinalizedCheckpointEvent' in Prysm and Lodestar, but not explicitly present in Lighthouse or Teku. It is kept as canonical.

### A-17: initial_sync / post_batch_processing

- **Guard**: `ImportedAllBatchBlocks`
- **Clients involved**: prysm, lodestar
- **Rename directive**: The guard for all batch blocks being imported is 'ImportedAllBatchBlocks' in Prysm, and 'SyncChainHasNoRemainingBatches' in Lodestar. 'SyncChainHasNoRemainingBatches' is preferred as canonical for its broader meaning.

### A-18: initial_sync / post_batch_processing

- **Guard**: `ImportedAllBatchBlocks`
- **Clients involved**: prysm, lodestar
- **Rename directive**: The action to advance the batch state/pointer is 'AdvanceBatchState' in Prysm and 'AdvanceRangeSyncPointer' in Lodestar. 'AdvanceRangeSyncPointer' is preferred as canonical.

### A-19: initial_sync / post_batch_processing

- **Guard**: `SyncTargetReached`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action to emit a sync complete event is 'EmitSyncCompleteEvent' in Prysm, but not explicitly present in Lighthouse, Grandine, Teku, or Lodestar. It is kept as canonical.

### A-20: initial_sync / post_batch_processing

- **Guard**: `SyncTargetReached`
- **Clients involved**: prysm, lighthouse
- **Rename directive**: The action to finalize sync and switch to gossip is 'FinalizeSyncAndSwitchToGossip' in Prysm, and 'ExitOptimisticSyncMode' in Lighthouse. 'TransitionToRegularSync' is a more general canonical action.

### A-21: initial_sync / error_handling_stalled

- **Guard**: `PeerCountBelowMinimum`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for insufficient peers is 'PeerCountBelowMinimum' in Prysm, but 'NoPeersAvailableForSync' in Lighthouse, Grandine, Teku, and Lodestar. 'NoPeersAvailableForSync' is preferred as canonical.

### A-22: initial_sync / error_handling_stalled

- **Guard**: `PeerCountBelowMinimum`
- **Clients involved**: prysm
- **Rename directive**: Actions for handling insufficient peers include 'StopBlockFetcher' in Prysm, which is unique to its block fetching mechanism.

### A-23: initial_sync / error_handling_stalled

- **Guard**: `PeerCountBelowMinimum`
- **Clients involved**: prysm, grandine
- **Rename directive**: Actions for handling insufficient peers include 'ClearSyncQueue' in Prysm and Grandine. This is kept as canonical.

### A-24: initial_sync / transition_to_gossip

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action to update the fork choice head is 'UpdateForkChoiceHead' in Prysm, but not explicitly present in Lighthouse, Grandine, Teku, or Lodestar in the transition to regular sync.

### A-25: initial_sync / check_backfill_needed

- **Guard**: `IsBackfillNeeded`
- **Clients involved**: lighthouse, grandine
- **Rename directive**: The guard for backfill necessity is 'IsBackfillNeeded' in Lighthouse, and 'BackfillNeedsStarting' in Grandine. 'IsBackfillNeeded' is preferred as canonical.

### A-26: initial_sync / check_backfill_needed

- **Guard**: `IsBackfillNeeded`
- **Clients involved**: lighthouse, grandine
- **Rename directive**: The action to start backfill is 'TransitionToBackfillSync' in Lighthouse, and 'StartBackfillSync' in Grandine. 'StartBackfillSync' is preferred as canonical.

### A-27: initial_sync / start_backfill

- **Guard**: `TRUE`
- **Clients involved**: lighthouse
- **Rename directive**: The action to initialize the backfill sync chain is 'InitializeBackfillSyncChain' in Lighthouse, which is specific to its implementation.

### A-28: regular_sync / initialize

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Different clients use varying actions for initial setup of gossip subscriptions and fork digest computation. Prysm uses 'UpdateGossipTopicSubscription', Lodestar uses 'ComputeForkDigest' in addition to 'SubscribeGossipTopics', and Grandine uses 'InitializeSyncManager' along with 'SubscribeGossipTopics'.

### A-29: regular_sync / gossip_message_reception

- **Guard**: `GossipMessageIsValidAndTimely`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for general gossip message validity and timeliness vary. Prysm and Teku use 'GossipMessageIsValidAndTimely'. Lighthouse uses a more specific 'GossipBlockIsValid' for blocks. Grandine uses a compound guard like 'IsGossipBlockNew AND IsGossipBlockTimely AND IsGossipBlockWithinTolerance'. Lodestar uses specific message type validity guards (e.g., 'BlockReceivedFromGossip', 'GossipAttestationIsValid').

### A-30: regular_sync / block_initial_validation_and_buffering

- **Guard**: `BlockIsAlreadyKnown`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for checking if a gossip block is already known or pending processing use different names. Prysm, Lighthouse, and Grandine use 'IsGossipBlockAlreadyKnownOrProcessing'. Teku uses 'BlockIsAlreadyKnownOrPending'. Lodestar uses 'IsBlockAlreadyKnown'.

### A-31: regular_sync / block_initial_validation_and_buffering

- **Guard**: `BlockIsValidForGossip`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards indicating a gossip block is valid for further processing differ. Grandine and Lodestar use 'GossipBlockIsValid'. Teku uses 'GossipValidationResultIsAccept'.

### A-32: regular_sync / block_initial_validation_and_buffering

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for dropping an invalid or duplicate gossip message vary. Prysm, Teku, and Lodestar use 'DropGossipMessage'. Lighthouse and Grandine use 'DropGossipBlock'.

### A-33: regular_sync / block_dependency_resolution_parent_lookup

- **Guard**: `ParentBlockIsKnown`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards indicating that the parent block for a previously unknown block has been found or is known differ. Prysm, Lighthouse, Grandine, and Teku use 'LookupBlockReceived' (with Teku also having 'LookupBlockIsAlreadyKnown'). Lodestar uses 'BlockParentIsKnown'.

### A-34: regular_sync / block_dependency_resolution_parent_lookup

- **Guard**: `ParentBlockIsKnown`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions taken after a parent block has been found vary. Prysm and Grandine use 'ResolveMissingParent'. Lighthouse uses 'ProcessCachedGossipBlock'. Teku uses 'ProcessLookupResponse'. Lodestar uses 'ReprocessPendingBlocks'.

### A-35: regular_sync / await_blob_sidecars

- **Guard**: `AllBlobsAreAvailable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards indicating that all required blob sidecars for a block are available differ. Prysm uses 'BlobsAreAvailableForBlock'. Lighthouse uses 'RequiredBlobsAvailableForBatch'. Grandine uses 'AllBlockDataAvailable'. Teku uses 'AllBlobsAreAvailable'. Lodestar uses 'BlockInputIsFullyAvailable'.

### A-36: regular_sync / await_blob_sidecars

- **Guard**: `AwaitingBlobSidecarsTimeout`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for detecting a timeout while waiting for blob sidecars vary. Prysm uses 'BlockIsAwaitingBlobsTimeout'. Teku and Lodestar use 'AvailabilityPendingBlockExpired'. Lighthouse and Grandine use a generic 'TRUE' or 'BlockIsMissingBlobSidecars' to imply a failure path without explicit timeout guard.

### A-37: regular_sync / block_queueing

- **Guard**: `BlockProcessingQueueIsFull`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for checking if the block processing queue is full or has capacity differ. Prysm, Lighthouse, and Grandine use 'BlockProcessingQueueIsFull'. Teku uses 'BlockProcessingQueueHasCapacity' (the inverse).

### A-38: regular_sync / block_import

- **Guard**: `BlockImportResultIsFailed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for block import failure conditions vary. Lighthouse uses specific guards like 'BlockImportResultIsFailedStateTransition' and 'BlockImportResultIsFailedExecutionPayloadExecution' in addition to a general 'BlockImportResultIsFailed'. Teku uses 'BlockImportResultIsFailed'. Prysm's 'block_queueing' state also includes 'BlockImportResultIsFailed'.

### A-39: regular_sync / block_import

- **Guard**: `BlockImportResultIsFailed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for invalidating a block and its descendants after import failure differ. Prysm and Lighthouse use 'InvalidateBlockAndDescendants'. Lighthouse also uses 'InvalidateBlock'.

### A-40: regular_sync / attestation_initial_validation_and_buffering

- **Guard**: `AttestationIsFromFutureSlot`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for buffering future attestations differ in name. Prysm, Lighthouse, Grandine, and Teku use 'CacheFutureAttestation'. Lodestar uses 'BufferFutureAttestation'.

### A-41: regular_sync / sync_committee_message_processing

- **Guard**: `SyncCommitteeMessageIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for validating sync committee messages differ. Lighthouse uses 'SyncCommitteeMessageIsValid'. Grandine uses 'IsGossipSyncCommitteeMessageValid'. Teku uses a compound guard 'GossipMessageIsValidAndTimely AND IsSyncCommitteeDutyAssigned'.

### A-42: regular_sync / sync_committee_message_processing

- **Guard**: `SyncCommitteeMessageIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for processing a valid sync committee message differ. Prysm uses 'ImportSyncCommitteeMessage'. Lighthouse and Grandine use 'ProcessGossipSyncCommitteeMessage'. Teku uses 'ProcessGossipSignedContributionAndProof'.

### A-43: regular_sync / fork_choice_update

- **Guard**: `ProposerBoostConditionsMet`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for applying proposer boost logic vary. Prysm uses 'ProposerBoostApplied'. Lighthouse uses 'IsTimelyBlockForProposerBoost'. Grandine uses 'ProposerBoostReorgConditionsNotMet' (an inverse condition). Lodestar uses 'IsTimelyBlock'.

### A-44: regular_sync / fork_choice_update

- **Guard**: `FinalizedCheckpointChanged`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for updating the finalized checkpoint and notifying the execution layer differ. Lodestar uses 'UpdateFinalizedCheckpoint', 'PruneForkchoiceStore', 'NotifyELFinalizedBlock', and 'EmitFinalizedCheckpointEvent'.

### A-45: regular_sync / monitor_sync_status

- **Guard**: `NodeIsBehindOrSyncStalled`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for detecting that the node is behind the network head or sync is stalled vary. Prysm and Lighthouse use 'IsNodeBehindNetworkHead'. Grandine uses 'IsSyncStalled'. Teku uses 'NodeIsBehindOrSyncStalled'. Lodestar uses 'ShouldFallBackToRangeSync'.

### A-46: regular_sync / monitor_sync_status

- **Guard**: `NodeIsBehindOrSyncStalled`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for transitioning to a different sync mode (e.g., initial sync, range sync) vary. Prysm uses 'TransitionToInitialSyncing'. Lighthouse uses 'StartRangeSync'. Grandine and Lodestar use 'FallBackToRangeSync'. Teku uses 'InitiateRangeSyncFallback'.

### A-47: checkpoint_sync / checkpoint_sync.verifying_checkpoint_data

- **Guard**: `CheckpointBlockIsValid AND CheckpointStateIsValid AND IsCheckpointStateRootValid AND WeakSubjectivityCheckPassed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse and Teku explicitly list 'CheckpointBlockIsValid', 'CheckpointStateIsValid', and 'IsCheckpointStateRootValid' as guards for successful checkpoint verification, while Prysm, Grandine, and Lodestar use 'WeakSubjectivityCheckPassed' as the primary guard, implying these checks are subsumed or performed earlier.

### A-48: checkpoint_sync / checkpoint_sync.verifying_checkpoint_data

- **Guard**: `WeakSubjectivityCheckPassed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse, Grandine, and Teku explicitly call 'ValidateCheckpointSignature' as part of successful checkpoint verification. Prysm and Lodestar do not list this action, implying it's handled within 'VerifyCheckpoint' or 'ApplyWeakSubjectivityCheck'.

### A-49: checkpoint_sync / checkpoint_sync.initializing_anchor_chain

- **Guard**: `IsBackfillNeeded`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine immediately checks 'IsBackfillNeeded' from the 'initializing_anchor_chain' state to decide whether to start backfill sync or forward sync. Other clients generally start forward sync first and then proceed to a backfill check.

### A-50: checkpoint_sync / checkpoint_sync.handling_forward_sync_error

- **Guard**: `IsRangeSyncRetryLimitExceeded`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse transitions to 'regular_sync.head_sync' if range sync retry limit is exceeded, implying it gives up on the checkpoint sync and tries regular sync. Prysm and Lodestar transition to 'failed' or restart checkpoint fetch.

### A-51: checkpoint_sync / checkpoint_sync.backfill_sync

- **Guard**: `DenebBlobSidecarsRequiredForRange AND BlobsNeededForSlotRange`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine and Teku explicitly guard for and request missing blob sidecars during backfill sync. Prysm, Lighthouse, and Lodestar do not have explicit guards for this in their top-level state transitions, suggesting it's handled internally within batch processing.

### A-52: attestation_generate / all

- **Guard**: `all`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Logging of skipped/missed duties uses different vocabulary across clients. Prysm uses 'LogAttestationProduction' and 'LogErrorMessage', Lighthouse and Grandine use 'LogAttestationSkipped', Teku uses 'LogAttestationProductionFailure', and Lodestar uses 'LogErrorMessage' and 'ReportMissedAttestation'.

### A-53: attestation_generate / requesting_attestation_data

- **Guard**: `attestation_data_available`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for successful attestation data retrieval varies. Lodestar uses 'AttestationDataIsAvailable', while Lighthouse, Grandine, and Teku use 'BeaconNodeProvidesValidAttestationData'. Prysm uses 'TRUE' after 'RequestAttestationDataFromBeaconNode'.

### A-54: attestation_generate / constructing_attestation

- **Guard**: `AttestationDataIsConstructible`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action for creating an unsigned attestation differs: Prysm, Lighthouse, Grandine, and Lodestar use 'CreateUnsignedAttestation', while Teku uses 'ProduceAttestationData'.

### A-55: attestation_generate / checking_slashing_protection

- **Guard**: `IsAttestationSlashingSafe`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for checking slashing protection vary: Prysm and Teku use 'CheckAndInsertAttestationSlashingProtection', while Lighthouse, Grandine, and Lodestar use 'CheckSlashingProtectionForAttestation'. Lighthouse additionally uses 'RecordAttestationForSlashingProtection'.

### A-56: attestation_generate / validating_attestation_data

- **Guard**: `attestation_data_invalidity`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for invalid attestation data vary: Lighthouse and Lodestar use 'AttestationDataIsInvalid', Grandine uses 'IsAttestationDataInvalid' and 'BeaconNodeProvidedInvalidAttestationTarget', and Prysm checks 'AttestationIsFromPastEpoch'.

### A-57: block_generate / await_proposer_duty

- **Guard**: `HasProposerDuty`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Grandine uses 'HasProposerDuty' while other clients use 'ValidatorHasProposerDuty'.

### A-58: block_generate / await_proposer_duty

- **Guard**: `TRUE`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Lighthouse and Grandine use 'FetchValidatorDuties' for action, while Prysm uses 'MonitorBlockProposalProgress' and Grandine also uses 'FetchProposerDuties' (more specific). Canonical should be 'FetchProposerDuties'.

### A-59: block_generate / prepare_proposal_or_await_slot_time

- **Guard**: `BlockProposalPreparationTimeRemaining`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Lighthouse and Teku use 'BlockProposalPreparationTimeRemaining' while Grandine and Lodestar use 'IsBlockProductionTime'. Prysm uses 'BlockProposalDeadlineReached' as a failure guard, implying a similar concept. Canonical should be 'IsBlockProductionTime'.

### A-60: block_generate / prepare_proposal_or_await_slot_time

- **Guard**: `ForkchoiceUpdateIsValid`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Prysm and Lighthouse use 'SendForkchoiceUpdatedV3' while Grandine, Teku, and Lodestar use 'SendForkchoiceUpdatedForProposal'. Canonical should be 'SendForkchoiceUpdatedForProposal'.

### A-61: block_generate / prepare_proposal_or_await_slot_time

- **Guard**: `ForkchoiceUpdateIsValid`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Prysm and Lighthouse use 'CachePayloadIDForProposer' while Grandine, Teku, and Lodestar use 'CachePayloadId'. Canonical should be 'CachePayloadId'.

### A-62: block_generate / await_payload_id_and_forkchoice_update

- **Guard**: `ElReportsValidForkchoiceState`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Grandine and Lodestar use 'ElReportsValidForkchoiceState' while Lighthouse and Teku use 'PayloadIdIsAvailable'. Prysm uses 'ForkchoiceUpdateIsValid'. Canonical should be 'PayloadIdIsAvailable'.

### A-63: block_generate / determine_payload_source

- **Guard**: `IsBuilderApiEnabled`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Grandine and Lodestar use 'IsBuilderApiEnabled', Teku uses 'ShouldUseExternalBuilder', and Prysm and Lighthouse use 'IsBuilderEnabled'. Canonical should be 'IsBuilderEnabled'.

### A-64: block_generate / request_and_await_builder_bid

- **Guard**: `BuilderApiRequestTimedOut`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Prysm and Teku use 'BuilderApiRequestTimedOut' while Lighthouse and Grandine use 'BuilderBidRequestTimedOut'. Canonical should be 'BuilderBidRequestTimedOut'.

### A-65: block_generate / request_and_await_builder_bid

- **Guard**: `BuilderBidIsInvalid`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Teku uses 'BuilderBidIsInvalid' while Prysm, Lighthouse, and Grandine use 'BuilderBidIsInvalidSignature'. Canonical should be 'BuilderBidIsInvalidSignature'.

### A-66: block_generate / evaluate_payload_profitability

- **Guard**: `BuilderBidIsMoreProfitable`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Lighthouse uses 'BuilderBidIsMoreProfitable' while Prysm, Teku, and Lodestar use 'BuilderBidValueIsProfitable'. Canonical should be 'BuilderBidValueIsProfitable'.

### A-67: block_generate / check_slashing_protection

- **Guard**: `BlockIsNotSlashable`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Prysm and Lodestar use 'BlockIsNotSlashable' while Lighthouse uses 'HasValidSlashingProtectionForBlock' and Grandine/Teku use 'IsBlockSlashingSafe'. Canonical should be 'IsBlockSlashingSafe'.

### A-68: block_generate / sign_block

- **Guard**: `TRUE`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Prysm, Grandine, and Lodestar use 'SignBeaconBlock' while Lighthouse and Teku use 'SignBlockWithSlashingProtection'. Canonical should be 'SignBlockWithSlashingProtection' as it implies the critical slashing protection check.

### A-69: block_generate / sign_block

- **Guard**: `ValidatorHasSigningKeyForBlock`
- **Clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Rename directive**: Lighthouse and Teku use 'ValidatorHasSigningKeyForBlock' while Lodestar uses 'IsValidatorKeyPresentForProposer'. Canonical should be 'ValidatorHasSigningKeyForBlock'.

### A-70: aggregate / initializing

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, lodestar
- **Rename directive**: State names for initialization differ: 'initializing' (prysm), 'init' (lighthouse), 'initializing_service' (lodestar). Align to 'initializing'.

### A-71: aggregate / waiting_for_next_slot

- **Guard**: `TRUE`
- **Clients involved**: prysm, lodestar
- **Rename directive**: State names for waiting for the next slot differ: 'waiting_for_next_slot' (prysm), 'waiting_for_new_slot' (lodestar). Align to 'waiting_for_next_slot'.

### A-72: aggregate / checking_aggregator_role

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: State names for checking the aggregator role differ: 'checking_aggregator_role' (prysm, grandine, teku, lodestar), 'check_aggregator_duty' (lighthouse). Align to 'checking_aggregator_role'.

### A-73: aggregate / generating_selection_proof

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: State names for generating the selection proof differ: 'generating_selection_proof' (prysm, grandine), 'generate_proof' (lighthouse). Teku and Lodestar perform 'GenerateAggregatorSelectionProof' as an action within a transition rather than a dedicated state. Align to 'generating_selection_proof'.

### A-74: aggregate / subscribing_to_subnet

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: State names for subscribing to the subnet differ: 'subscribing_to_subnet' (prysm, grandine, lodestar), 'subscribe_subnet' (lighthouse). Teku performs 'SubscribeToAggregatorSubnet' as an action within a transition. Align to 'subscribing_to_subnet'.

### A-75: aggregate / waiting_for_aggregation_window

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: State names for waiting for the aggregation window differ: 'waiting_for_aggregation_window' (prysm, grandine, teku, lodestar), 'wait_for_window' (lighthouse). Align to 'waiting_for_aggregation_window'.

### A-76: aggregate / performing_aggregation

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: State names for performing aggregation differ: 'performing_aggregation' (prysm, lodestar), 'compute_aggregate_and_proof' (lighthouse), 'building_aggregate' (grandine), 'creating_and_signing_aggregate' (teku). Align to 'performing_aggregation'.

### A-77: aggregate / signing_aggregate

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: State names for signing the aggregate differ: 'signing_aggregate' (prysm, lighthouse, grandine, lodestar). Teku performs signing within the 'creating_and_signing_aggregate' state. Align to 'signing_aggregate'.

### A-78: aggregate / checking_slashing_protection

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Rename directive**: State names for checking slashing protection differ: 'recording_slashing_protection' (prysm), 'slashing_protection_check' (grandine), 'checking_slashing_protection' (lodestar). Teku performs 'CheckAndInsertAttestationSlashingProtection' as an action within a transition. Align to 'checking_slashing_protection'.

### A-79: aggregate / cleanup

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: State names for duty completion/cleanup differ: 'completing_duty' (prysm), 'cleanup' (lighthouse, lodestar), 'unsubscribing_from_subnet' (grandine, as a final cleanup step). Teku uses distinct terminal states for success/failure with cleanup actions. Align to 'cleanup'.

### A-80: aggregate / collecting_attestations

- **Guard**: `NoAttestationsCollected`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guard names for indicating no attestations were collected differ: 'NoAttestationsCollected' (prysm, grandine, teku, lodestar), 'NoAttestationsToAggregate' (lighthouse). Align to 'NoAttestationsCollected'.

### A-81: aggregate / generating_selection_proof

- **Guard**: `AggregatorSelectionProofGenerationFailed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guard names for aggregator selection proof generation failure differ: 'AggregatorSelectionProofGenerationFailed' (prysm, lighthouse, grandine). Teku and Lodestar handle this failure implicitly via actions or a general failure path.

### A-82: aggregate / subscribing_to_subnet

- **Guard**: `SubnetSubscriptionFailed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guard names for subnet subscription failure differ: 'SubnetSubscriptionFailed' (prysm, lighthouse, lodestar). Grandine and Teku handle this failure implicitly via actions or a general failure path.

### A-83: aggregate / signing_aggregate

- **Guard**: `AggregateSigningFailed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guard names for aggregate signing failure differ: 'AggregateSigningFailed' (prysm, lighthouse, grandine, lodestar). Teku handles this failure implicitly via a general failure path from 'creating_and_signing_aggregate'.

### A-84: aggregate / checking_slashing_protection

- **Guard**: `SlashingProtectionCheckFailed`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Rename directive**: Guard names for slashing protection check failure differ: 'SlashingProtectionCheckFailed' (prysm, grandine, lodestar). Teku performs the check as an action without an explicit guard for its failure in the state machine.

### A-85: aggregate / cleanup

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse
- **Rename directive**: Actions for resetting aggregation state or clearing pools differ: 'ResetAggregationStateForSlot' (prysm), 'ClearAggregatorAttestationPool' (lighthouse). Align to 'ResetAggregationStateForSlot'.

### A-86: execute_layer_relation / connecting_to_el

- **Guard**: `ExecutionEngineConnected`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different names for the action of establishing a connection to the Execution Layer. Prysm and Teku use 'EstablishExecutionClientConnection', while Grandine and Lodestar use 'ConnectToExecutionClient'. The canonical name is 'EstablishExecutionClientConnection'.

### A-87: execute_layer_relation / el_connection_setup

- **Guard**: `ExecutionEngineConnected`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different names for the action of exchanging Execution Layer capabilities. Prysm, Teku, and Lodestar use 'ExchangeEngineCapabilities', while Lighthouse, Grandine, and Teku use 'ExchangeEngineApiCapabilities'. The canonical name is 'ExchangeEngineCapabilities'.

### A-88: execute_layer_relation / el_ready

- **Guard**: `HasExecutionPayload`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different guards to check if an execution payload is ready. Prysm uses 'HasExecutionPayload', Grandine uses 'IsExecutionPayloadAvailable', and Teku uses 'ExecutionPayloadIsReady'. The canonical name is 'ExecutionPayloadIsReady'.

### A-89: execute_layer_relation / el_ready

- **Guard**: `ForkchoiceUpdateNeeded`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different guards to indicate that a forkchoice update is needed. Prysm and Grandine use 'ForkchoiceUpdateNeeded', while Lighthouse and Teku use 'HasPendingForkChoiceUpdate'. The canonical name is 'ForkchoiceUpdateNeeded'.

### A-90: execute_layer_relation / el_ready

- **Guard**: `ExecutionEngineIsUnhealthy`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different guards to indicate the Execution Engine is unhealthy or disconnected. Prysm, Lighthouse, and Grandine use 'ExecutionEngineIsUnhealthy', while Lighthouse, Teku, and Lodestar use 'ExecutionEngineDisconnected'. The canonical name is 'ExecutionEngineIsUnhealthy'.

### A-91: execute_layer_relation / sending_new_payload

- **Guard**: `EngineNewPayloadSucceeded`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different names for the action of sending a new payload to the Execution Layer. Prysm uses 'SendNewPayload', Grandine and Lodestar use 'SendNewPayloadToEL', and Lighthouse and Teku use versioned calls like 'SendNewPayloadV*' or 'SendEngineNewPayloadV*'. The canonical name is 'SendNewPayload'.

### A-92: execute_layer_relation / processing_new_payload_status

- **Guard**: `IsExecutionPayloadStatusIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use slightly different guards for a valid execution payload status. Prysm uses 'IsExecutionPayloadStatusIsValid', while Lighthouse, Grandine, Teku, and Lodestar use 'ExecutionPayloadStatusIsValid'. The canonical name is 'ExecutionPayloadStatusIsValid'.

### A-93: execute_layer_relation / processing_new_payload_status

- **Guard**: `IsExecutionPayloadStatusIsSyncing`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use slightly different guards for a syncing execution payload status. Prysm uses 'IsExecutionPayloadStatusIsSyncing', while Lighthouse, Grandine, Teku, and Lodestar use 'ExecutionPayloadStatusIsSyncing'. The canonical name is 'ExecutionPayloadStatusIsSyncing'.

### A-94: execute_layer_relation / processing_new_payload_status

- **Guard**: `IsExecutionPayloadStatusIsInvalid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use slightly different guards for an invalid execution payload status. Prysm uses 'IsExecutionPayloadStatusIsInvalid', while Lighthouse, Grandine, Teku, and Lodestar use 'ExecutionPayloadStatusIsInvalid'. The canonical name is 'ExecutionPayloadStatusIsInvalid'.

### A-95: execute_layer_relation / processing_new_payload_status

- **Guard**: `IsExecutionPayloadStatusIsInvalidBlockHash`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use slightly different guards for an invalid block hash in execution payload status. Prysm uses 'IsExecutionPayloadStatusIsInvalidBlockHash', while Lighthouse, Grandine, Teku, and Lodestar use 'ExecutionPayloadStatusIsInvalidBlockHash'. The canonical name is 'ExecutionPayloadStatusIsInvalidBlockHash'.

### A-96: execute_layer_relation / sending_new_payload

- **Guard**: `ExecutionEngineRequestTimedOut`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different guards to indicate that an Engine API request timed out. Prysm and Lodestar use 'ExecutionEngineRequestTimedOut', while Lighthouse and Teku use 'EngineApiRequestTimedOut'. The canonical name is 'EngineApiRequestTimedOut'.

### A-97: execute_layer_relation / handling_invalid_new_payload

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different actions for rolling back the fork choice. Lighthouse uses 'RollbackForkChoiceToValidHead', while Grandine and Lodestar use 'RollbackForkChoiceToValidAncestor'. The canonical name is 'RollbackForkChoiceToValidAncestor'.

### A-98: execute_layer_relation / sending_forkchoice_update

- **Guard**: `ForkchoiceUpdateIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different names for the action of sending a forkchoice update to the Execution Layer. Prysm uses 'SendForkchoiceUpdated', Grandine and Lodestar use 'SendForkChoiceUpdateToExecutionClient', and Lighthouse and Teku use versioned calls like 'SendForkchoiceUpdatedV*' or 'SendEngineForkChoiceUpdatedV*'. The canonical name is 'SendForkchoiceUpdated'.

### A-99: execute_layer_relation / processing_fcu_response

- **Guard**: `IsForkchoiceUpdatedPayloadStatusIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use slightly different guards for a valid forkchoice updated payload status. Prysm uses 'IsForkchoiceUpdatedPayloadStatusIsValid', Lighthouse and Teku use 'ForkchoiceUpdatedPayloadStatusIsValid', and Lodestar uses 'EngineForkchoiceUpdatedPayloadStatusIsValid'. The canonical name is 'ForkchoiceUpdatedPayloadStatusIsValid'.

### A-100: execute_layer_relation / processing_fcu_response

- **Guard**: `IsForkchoiceUpdatedPayloadStatusIsSyncing`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use slightly different guards for a syncing forkchoice updated payload status. Prysm uses 'IsForkchoiceUpdatedPayloadStatusIsSyncing', Lighthouse and Teku use 'ForkchoiceUpdatedPayloadStatusIsSyncing', and Lodestar uses 'EngineForkchoiceUpdatedPayloadStatusIsSyncing'. The canonical name is 'ForkchoiceUpdatedPayloadStatusIsSyncing'.

### A-101: execute_layer_relation / processing_fcu_response

- **Guard**: `IsForkchoiceUpdatedPayloadStatusIsInvalid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use slightly different guards for an invalid forkchoice updated payload status. Prysm uses 'IsForkchoiceUpdatedPayloadStatusIsInvalid', Lighthouse and Teku use 'ForkchoiceUpdatedPayloadStatusIsInvalid', and Lodestar uses 'EngineForkchoiceUpdatedPayloadStatusIsInvalid'. The canonical name is 'ForkchoiceUpdatedPayloadStatusIsInvalid'.

### A-102: execute_layer_relation / awaiting_get_payload_trigger

- **Guard**: `IsBlockProductionTime AND IsPayloadIdValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different guards to check if a payload ID is known. Prysm uses 'IsPayloadIdValid', while Teku uses 'PayloadIdIsKnown'. The canonical name is 'PayloadIdIsKnown'.

### A-103: execute_layer_relation / el_optimistic_sync

- **Guard**: `ExecutionEngineSyncIsComplete`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different guards to indicate that Execution Engine sync is complete. Lighthouse, Teku, and Lodestar use 'ExecutionEngineSyncIsComplete', while Grandine uses 'OptimisticSyncIsStable'. The canonical name is 'ExecutionEngineSyncIsComplete'.

### A-104: execute_layer_relation / el_optimistic_sync

- **Guard**: `OptimisticHeadIsTooDeep`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use slightly different guards to check if the optimistic head is too deep. Lighthouse, Grandine, and Teku use 'OptimisticHeadIsTooDeep', while Lodestar uses 'IsOptimisticHeadTooDeep'. The canonical name is 'OptimisticHeadIsTooDeep'.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (5)

#### B-1: attestation_generate / early_workflow_stages

- **Guard**: `BeaconNodeIsSyncedForAttestation`
- **Deviating client(s)**: prysm, lighthouse, grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar (in `check_beacon_node_sync_status`) and Teku (in `check_beacon_node_sync`) explicitly check if the Beacon Node is synced early in the workflow, before fetching duties or requesting attestation data. Prysm, Lighthouse, and Grandine do not perform this explicit early sync check.
- **⚠️ Security Note**: Clients that lack an early Beacon Node sync check might proceed with resource-intensive operations (e.g., fetching duties) only to fail later due to an unsynced node. This can lead to wasted computational resources, delayed detection of operational issues, and potentially missed attestations if the issue is not resolved promptly, though it's unlikely to cause consensus failure.
- **Evidence**:
  - teku: `validator/client/src/main/java/org/ethereum/teku/validator/client/duties/AttestationProductionDuty.java` → `checkBeaconNodeSync` L[145, 146]
  - lodestar: `packages/validator/src/services/attestation.ts` → `fetchAndProcessDuties` L[161]

#### B-2: attestation_generate / publishing_attestation

- **Guard**: `BeaconNodeIsReachable`
- **Deviating client(s)**: prysm, lighthouse, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar (in `publishing_attestation`) explicitly checks if the Beacon Node is reachable before attempting to publish the attestation. Prysm, Lighthouse, Grandine, and Teku proceed to `PublishAttestation` without this explicit check, relying on `AttestationPublishingFailed` to indicate network issues.
- **⚠️ Security Note**: Similar to earlier reachability checks, an explicit check before publishing prevents attempts to send data to an offline Beacon Node, which would result in RPC errors or timeouts. This improves detection speed and error reporting, contributing to validator liveness and reducing wasted network resources, but does not directly cause consensus failure.
- **Evidence**:
  - lodestar: `packages/validator/src/services/attestation.ts` → `fetchAndProcessDuties` L[167]

#### B-3: aggregate / performing_aggregation

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Lodestar do not explicitly perform a slashing protection check (e.g., 'CheckAndInsertAttestationSlashingProtection' or 'RecordAttestationForSlashingProtection') before publishing the aggregate attestation in this workflow. Other clients (Prysm, Grandine, Teku) have explicit states or actions for this check.
- **⚠️ Security Note**: A validator client failing to perform a local slashing protection check before publishing an aggregate attestation could inadvertently publish a slashable attestation (e.g., a double vote or surround vote). While the beacon node would likely reject such an attestation, the act of signing and attempting to publish a slashable attestation could still lead to the validator being slashed if the beacon node's validation is bypassed or delayed, or if the client's internal state is inconsistent. This creates an exploitable asymmetry where a misbehaving Lighthouse or Lodestar client is more prone to slashing, or could be tricked into a slashable offense.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `ProduceAggregate` L[112]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::spawn_service` L[100, 109]
  - grandine: `src/validator/aggregate_attestations.rs` → `aggregate_attestations` L[49]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AggregationDuty.java` → `performDuty` L[103]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationService.start` L[99, 105]

#### B-4: aggregate / cleanup

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse, Prysm, Teku, and Lodestar do not explicitly include an action to 'LeaveAttestationSubnet' as part of their duty completion or cleanup process. Grandine explicitly unsubscribes from the subnet after completing or failing the aggregation duty.
- **⚠️ Security Note**: Remaining subscribed to an attestation subnet after completing the aggregation duty can unnecessarily consume network resources (bandwidth, CPU) and potentially reveal the validator's presence on a specific subnet for longer than intended. While not directly leading to consensus failure, it creates an information leakage opportunity and inefficient resource usage, which could be exploited in a denial-of-service context or to track validator behavior for Lighthouse, Prysm, Teku, and Lodestar.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `ProduceAggregate` L[112]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::spawn_service` L[100, 109]
  - grandine: `src/validator/aggregate_attestations.rs` → `aggregate_attestations` L[49]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AggregationDuty.java` → `performDuty` L[103]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationService.start` L[99, 105]

#### B-5: execute_layer_relation / el_connection_setup

- **Guard**: `TransitionConfigurationMismatch`
- **Deviating client(s)**: prysm, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Teku explicitly exchange and validate the 'TransitionConfiguration' (e.g., terminal total difficulty) early in the connection process, leading to a critical node halt if a mismatch occurs. Prysm, Grandine, and Lodestar do not explicitly show this guard/action combination in their LSGs, implying they might not perform this critical check at this early stage or handle it differently.
- **⚠️ Security Note**: A mismatch in transition configuration between the CL and EL can lead to a consensus split or chain divergence. Explicitly checking this early prevents further processing with an incompatible EL, significantly reducing the risk of operating on an invalid chain. Clients not performing this check early might be vulnerable to processing blocks from a misconfigured or malicious EL, leading to consensus failures.
- **Evidence**:
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionLayerManagerImpl.java` → `engineExchangeTransitionConfiguration` L[232, 242]

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (17)

#### B-6: initial_sync / determine_sync_strategy

- **Guard**: `IsTrustedCheckpointConfigured`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar specifically includes a `checkpoint_sync` phase as an initial strategy if a trusted checkpoint is configured, which is a distinct path for faster initial synchronization. The other clients' `initial_sync` workflows do not explicitly show this as a primary initial strategy, primarily focusing on range-based block fetching. While some clients use checkpointing for recovery, Lodestar integrates it as a first-class initial sync option.
- **⚠️ Security Note**: Checkpoint sync relies on a trusted source for state. While faster, if the trusted checkpoint is compromised or incorrectly configured, it could lead to the client syncing to an invalid chain. The absence of this explicit path in other clients implies they might use a more robust, but slower, full historical sync or rely on different mechanisms for initial state validation. This is more of a feature difference with security implications tied to trust assumptions.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/syncManager.ts` → `determineSyncStrategy` L[300, 310]

#### B-7: regular_sync / block_initial_validation

- **Guard**: `GossipBlockIsEquivocation`
- **Deviating client(s)**: grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly checks for 'EquivocatingBlockDetected' and 'RecordEquivocation' at the initial validation stage. Other clients, including Grandine, do not show this explicit check at this stage.
- **⚠️ Security Note**: Detecting equivocation earlier might prevent invalid blocks from entering deeper processing queues, saving resources and potentially preventing a node from temporarily following an equivocating chain. However, this is more of a resource optimization and early detection rather than a critical consensus divergence, as equivocation would eventually be caught by later validation steps.
- **Evidence**:
  - grandine: `n/a` → `block_initial_validation` L[]
  - lodestar: `n/a` → `block_initial_validation_and_buffering` L[]

#### B-8: regular_sync / block_queueing

- **Guard**: `TRUE`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm's 'block_queueing' state includes logic for optimistic block import, and is described as also handling deferring blocks for blobs, successful/failed block import, and parent lookups. Other clients separate these into distinct states or handle them in a dedicated 'block_import' or 'block_processing' state.
- **⚠️ Security Note**: While primarily an architectural difference, combining so much logic into a single state ('block_queueing') could make it harder to reason about the exact flow and potential edge cases, potentially leading to subtle bugs. For example, a block might be re-evaluated for deferral or import multiple times if the guards are not perfectly ordered or exclusive. This could lead to unexpected resource usage or processing delays, though not directly a consensus issue.
- **Evidence**:
  - prysm: `n/a` → `block_queueing` L[]

#### B-9: checkpoint_sync / checkpoint_sync.verifying_checkpoint_data

- **Guard**: `CheckpointStateIsInvalid OR CheckpointStateIsMalformed`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar has explicit failure transitions for 'CheckpointStateIsInvalid' and 'CheckpointStateIsMalformed' from the verifying state, leading directly to 'failed'. Other clients typically handle these as part of 'WeakSubjectivityCheckFailed' or general verification failures.
- **⚠️ Security Note**: Explicitly handling invalid or malformed checkpoint states provides a clearer failure path. While other clients would likely fail the WS check in these scenarios, having distinct guards could allow for more specific error reporting or handling. A lack of specific handling might obscure the root cause of a verification failure.

#### B-10: checkpoint_sync / checkpoint_sync.backfill_requesting

- **Guard**: `DataAvailabilityBoundaryReached`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly checks 'DataAvailabilityBoundaryReached' during backfill and, if met, stops backfill at genesis and skips further blob downloads beyond this boundary. While some other clients (e.g., Lighthouse) also possess a concept of a data availability boundary, Lodestar's explicit state transition modeling for stopping backfill based on this condition appears more direct compared to other clients.
- **⚠️ Security Note**: The security note remains relevant: Skipping blob downloads for blocks beyond a certain data availability boundary (e.g., historical blocks for which blobs are no longer guaranteed to be available) is an optimization. However, if this boundary is misconfigured or if other clients *do* attempt to retrieve these blobs and fail, it could lead to different chain perceptions, especially for archival nodes or during specific recovery scenarios. A client that skips blobs might miss crucial data if the boundary is incorrectly determined, potentially affecting state reconstruction or validation.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/backfillSync.ts` → `checkDataAvailabilityBoundary` L[500, 505]

#### B-11: attestation_generate / initializing

- **Guard**: `IsAttestationProductionEnabled`
- **Deviating client(s)**: prysm, lighthouse, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar (in `check_attestation_production_enabled`) explicitly checks if attestation production is enabled as one of the first steps. Prysm, Lighthouse, Grandine, and Teku do not have an explicit global attestation production enabled check at this early stage.
- **⚠️ Security Note**: Without an early check for attestation production being enabled, other clients might proceed with the workflow, consuming resources and logging 'missed duty' errors even if production was intentionally disabled. This can lead to unnecessary resource consumption and noisy logs, but does not directly threaten consensus.
- **Evidence**:
  - lodestar: `packages/validator/src/services/attestation.ts` → `onSlot` L[150]

#### B-12: attestation_generate / fetching_attester_duties

- **Guard**: `BeaconNodeIsReachable`
- **Deviating client(s)**: prysm, lighthouse, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar (in `fetching_attester_duties`) explicitly checks if the Beacon Node is reachable before attempting to fetch duties. Prysm, Lighthouse, Grandine, and Teku proceed to fetch duties without an explicit reachability check, relying on the `FetchAttesterDuties` action to handle network issues.
- **⚠️ Security Note**: An explicit Beacon Node reachability check prevents clients from attempting RPC calls to an offline node, which can result in timeouts or errors. While failures would be caught by the duty fetch action, an early check provides faster feedback and reduces resource waste, aiding validator liveness by promptly identifying connectivity issues.
- **Evidence**:
  - lodestar: `packages/validator/src/services/attestation.ts` → `fetchAndProcessDuties` L[167]

#### B-13: attestation_generate / electra_fork_logic

- **Guard**: `IsElectraActive`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm (in `determining_attestation_format` and `preparing_electra_attestation`) and Grandine (in `determining_attestation_format`) have explicit states and transitions for Electra fork-specific attestation preparation. Teku bundles its 'IsElectraActive' check and 'ProduceAttestationData' action directly within its `constructing_attestation` state. Lighthouse and Lodestar do not explicitly model Electra fork preparation in dedicated states or with explicit guards in their LSGs.
- **⚠️ Security Note**: Explicit modeling of fork-specific logic enhances transparency and testability, which is critical for smooth network upgrades. Implicit handling or bundling of fork logic, if implemented incorrectly, could lead to malformed attestations that are rejected by the network, causing missed attestations and minor penalties. However, assuming correct underlying implementation, this is primarily an architectural difference.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `determineAttestationFormat` L[205, 210]
  - grandine: `validator/src/attestation_producer.rs` → `produce_and_publish_attestation` L[105, 106]
  - teku: `validator/client/src/main/java/org/ethereum/teku/validator/client/duties/AttestationProductionDuty.java` → `constructAttestation` L[174, 176]

#### B-14: attestation_generate / publishing_attestation

- **Guard**: `AttestationPublishingWindowOpen`
- **Deviating client(s)**: prysm, lighthouse, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine (in `publishing_attestation`) explicitly checks if the 'AttestationPublishingWindowOpen' before publishing the attestation. Prysm, Lighthouse, Teku, and Lodestar do not have this explicit guard, implying they might publish immediately and rely on the Beacon Node to enforce the window.
- **⚠️ Security Note**: Publishing an attestation outside its valid window will result in its rejection by the network. Grandine's explicit check prevents sending invalid attestations, reducing network spam and ensuring the client only publishes timely messages. Clients without this check might transmit untimely attestations, consuming network resources and potentially incurring minor penalties if not included, but the Beacon Node should ultimately prevent their inclusion.
- **Evidence**:
  - grandine: `validator/src/attestation_producer.rs` → `produce_and_publish_attestation` L[130, 133]

#### B-15: block_generate / determine_payload_source

- **Guard**: `IsBuilderApiEnabled && !BuilderCircuitBreakerIsTripped`
- **Deviating client(s)**: Lodestar
- **All clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Description**: Lodestar proactively checks 'BuilderCircuitBreakerIsTripped' as a pre-guard to 'RequestBuilderBid', immediately falling back to local payload if the circuit breaker is active. Prysm also implements a similar proactive check. Other clients (Lighthouse, Teku, Grandine) typically trip the circuit breaker *after* a builder bid request fails or shuts down or times out.
- **⚠️ Security Note**: Lodestar's and Prysm's proactive approach could be more efficient by avoiding unnecessary builder requests when the builder API is known to be unhealthy. However, if the circuit breaker logic is overly sensitive or slow to reset, these clients might miss out on profitable builder bids that other clients would still successfully acquire, leading to a minor economic disadvantage for validators using these clients.

#### B-16: block_generate / generate_blobs_and_commitments

- **Guard**: `RequiredBlobsAreMissingForProposal`
- **Deviating client(s)**: Teku
- **All clients involved**: Prysm, Lighthouse, Grandine, Teku, Lodestar
- **Description**: Teku explicitly checks 'RequiredBlobsAreMissingForProposal' to fail the duty if blobs are missing after generation. Other clients handle blob generation failures more generically, typically as a block assembly failure or absence of a valid payload.
- **⚠️ Security Note**: Teku's specific guard ensures that a block requiring blob sidecars will not be proposed if those blobs cannot be generated. While other clients would likely fail block assembly anyway, Teku's explicit check could prevent the propagation of an incomplete or invalid block earlier in the process, potentially reducing network churn or preventing minor consensus inconsistencies if an invalid block were to be proposed.

#### B-17: aggregate / collecting_attestations

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse, Lodestar, and Teku do not explicitly list 'IncludeOwnAttestation' as a distinct action after collecting attestations. While the functionality might be implicitly handled, its absence as a dedicated step indicates a potential difference in guarantee or implementation detail compared to Prysm and Grandine.
- **⚠️ Security Note**: If 'CollectAttestationsForAggregation' does not explicitly ensure the inclusion of the aggregator's own attestation, the aggregator might miss out on rewards for their own attestation. While not a consensus-critical issue, it represents a potential economic penalty for the validator. An adversary might exploit this by flooding the network to prevent the aggregator's own attestation from being collected implicitly, or by timing attacks to make it appear late, thus causing the aggregator to miss rewards for Lighthouse, Lodestar, and Teku.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `ProduceAggregate` L[112]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::spawn_service` L[100, 109]
  - grandine: `src/validator/aggregate_attestations.rs` → `aggregate_attestations` L[49]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AggregationDuty.java` → `performDuty` L[103]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationService.start` L[99, 105]

#### B-18: aggregate / waiting_for_aggregation_window

- **Guard**: `TRUE`
- **Deviating client(s)**: prysm, lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm, Lighthouse, Grandine, and Lodestar do not explicitly use a 'transition_guard' like 'IsAggregationTimeExpired' to transition to a 'duty missed' state if the aggregation window passes without action. Teku explicitly checks 'IsAggregationTimeExpired' as a guard, leading to recording a missed duty and cleanup.
- **⚠️ Security Note**: While 'WaitForAggregationTime' or 'WaitForAggregationSlotFraction' actions are expected to handle timing, the absence of an explicit 'IsAggregationTimeExpired' guard means that the state machine might not explicitly record a duty miss or transition to a specific failure state if the wait period is exceeded. This could lead to a lack of clear accountability or debugging information for missed duties in Prysm, Lighthouse, Grandine, and Lodestar, potentially masking underlying network or performance issues. It's a minor operational security concern rather than a direct exploit vector.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `ProduceAggregate` L[112]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::spawn_service` L[100, 109]
  - grandine: `src/validator/aggregate_attestations.rs` → `aggregate_attestations` L[49]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AggregationDuty.java` → `performDuty` L[103]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationService.start` L[99, 105]

#### B-19: aggregate / performing_aggregation

- **Guard**: `AggregateAttestationCapacityReached`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse explicitly checks for 'AggregateAttestationCapacityReached' as a guard after attempting to compute the aggregate, leading to a failure path. Other clients (Prysm, Grandine, Teku, Lodestar) do not have an equivalent explicit guard at this stage for capacity issues. Their failure paths typically stem from having no attestations collected ('NoAttestationsCollected').
- **⚠️ Security Note**: If a Lighthouse client attempts to aggregate an unusually large number of attestations that exceed a predefined capacity, it will fail the duty. Other clients might handle this scenario differently, possibly by silently dropping excess attestations or having higher implicit limits. This divergence could lead to a Lighthouse validator missing aggregation rewards under specific, high-load network conditions that other clients might tolerate, causing an economic disadvantage.
- **Evidence**:
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::do_aggregation_duty` L[348, 353]

#### B-20: execute_layer_relation / initializing_el_connection

- **Guard**: `ExecutionEngineConnected`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku performs 'AuthenticateElClient' as an action upon successful connection to the Execution Engine. Other clients (Prysm, Lighthouse, Grandine, Lodestar) do not list an explicit authentication action in this initial connection state.
- **⚠️ Security Note**: Explicit authentication adds a layer of defense-in-depth by ensuring the EL client is trusted before further interaction. Its absence in other clients is not a vulnerability in itself if secure communication (e.g., JWT) is already in place, but represents a difference in security posture during connection setup.
- **Evidence**:
  - prysm: `beacon-chain/execution/client.go` → `Connect` L[108, 120]
  - lighthouse: `beacon_node/execution_layer/src/engine_api.rs` → `connect_to_el_client` L[200, 250]
  - grandine: `execution_engine/engine_api.rs` → `handle_connection_established` L[130, 135]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionLayerManagerImpl.java` → `start` L[209, 239]
  - lodestar: `packages/beacon-node/src/execution/engine/service.ts` → `ExecutionEngineService.onConnected` L[179, 196, 200]

#### B-21: execute_layer_relation / handling_invalid_new_payload

- **Guard**: `TRUE`
- **Deviating client(s)**: prysm, grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse performs 'PenalizePeer' as an action when an invalid new payload status is received. Other clients (Prysm, Grandine, Teku, Lodestar) do not list an explicit peer penalization action for this specific transition in their LSGs.
- **⚠️ Security Note**: Failure to penalize peers for invalid blocks could enable malicious actors to flood the network with bad blocks, consuming resources and potentially delaying block processing for honest nodes. This difference affects peer scoring, network health, and resilience against denial-of-service attacks by misbehaving peers.
- **Evidence**:
  - prysm: `beacon-chain/execution/service.go` → `Start` L[91, 100]
  - lighthouse: `beacon_node/execution_layer/src/block_production.rs` → `determine_payload_source` L[145, 155]
  - grandine: `execution_engine/engine_api.rs` → `connect_to_el_client` L[110, 120]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionLayerManagerImpl.java` → `start` L[209, 239]
  - lodestar: `packages/beacon-node/src/execution/engine/service.ts` → `ExecutionEngineService.start` L[143]

#### B-22: execute_layer_relation / el_optimistic_sync

- **Guard**: `IsOptimisticHeadTooDeep`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar halts the node on a critical error ('HaltNodeOnCriticalError') if the optimistic head becomes too deep. Other clients (Lighthouse, Grandine, Teku) also detect and handle deep optimistic heads by exiting optimistic sync, invalidating blocks, or performing other recovery actions, but Lodestar's response is to halt the node, similar to Grandine's critical error handling for invalid payloads.
- **⚠️ Security Note**: Halting the node when the optimistic head is too deep is a strong safety measure against operating on a potentially invalid chain. However, like Grandine's similar critical halt, if the 'too deep' threshold is overly conservative or triggered by transient issues, it could lead to unnecessary node downtime. This represents a critical divergence in how unrecoverable optimistic sync states are handled, with potential implications for node liveness and chain consistency if not managed carefully.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/optimistic-sync/service.ts` → `OptimisticSyncService.checkOptimisticDepth` L[144, 146]

### 🟡 Minor — Architectural Differences with Limited Attack Surface (2)

#### B-23: attestation_generate / process_attester_duties_loop

- **Guard**: `ValidatorKeyIsLoaded`
- **Deviating client(s)**: prysm, lighthouse, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar (in `check_validator_key_for_duty`) explicitly checks if the validator key is loaded before proceeding to wait for the attestation production time. Prysm, Lighthouse, Grandine, and Teku do not perform this explicit check at this stage.
- **⚠️ Security Note**: Performing a validator key check early prevents the client from waiting for a duty it cannot fulfill due to an unavailable key. Without this check, the client would only discover the issue at the signing stage, potentially missing the attestation deadline. This divergence primarily impacts operational efficiency and logging clarity, not consensus.
- **Evidence**:
  - lodestar: `packages/validator/src/services/attestation.ts` → `processAttesterDuty` L[187, 188]

#### B-24: attestation_generate / subnet_subscription_timing

- **Guard**: `all`
- **Deviating client(s)**: prysm, grandine, teku, lighthouse, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Clients subscribe to the attestation subnet at widely different stages: Teku (in `fetching_duties`) subscribes earliest, Lighthouse (in `ensuring_subnet_subscription`) and Lodestar (in `compute_and_subscribe_subnet`) subscribe after waiting for production time/BN availability, Prysm (in `updating_subnet_subscriptions`) subscribes after attestation construction, and Grandine (in `subscribing_to_subnet`) subscribes latest, after signing.
- **⚠️ Security Note**: The timing of subnet subscription can significantly impact a validator's ability to participate effectively in the gossip network. Earlier subscription allows for faster reception of attestations for aggregation and quicker propagation of the validator's own attestation. Late subscription may lead to missed aggregation opportunities, lower attestation inclusion rates due to untimely gossip, or even missed attestations if the publication window closes before the client can effectively participate. This can result in minor penalties and reduced rewards.

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Iter | A-class | B-class | Logic Diff Rate |
|------|---------|---------|-----------------|
| 1 | 7 | 10 | 0.5882 |
| 2 | 7 | 4 | 0.3636 |
| 3 | 5 | 8 | 0.6154 |
| 4 | 11 | 10 | 0.4762 |
| 5 | 27 | 5 | 0.1562 |
| 1 | 5 | 11 | 0.6875 |
| 2 | 14 | 11 | 0.4400 |
| 3 | 6 | 6 | 0.5000 |
| 4 | 28 | 9 | 0.2432 |
| 5 | 12 | 17 | 0.5862 |
| 6 | 19 | 5 | 0.2083 |
| 1 | 23 | 4 | 0.1481 |
| 2 | 9 | 3 | 0.2500 |
| 3 | 25 | 8 | 0.2424 |
| 4 | 4 | 19 | 0.8261 |
| 5 | 9 | 13 | 0.5909 |
| 6 | 5 | 8 | 0.6154 |
| 1 | 11 | 10 | 0.4762 |
| 2 | 1 | 12 | 0.9231 |
| 3 | 11 | 7 | 0.3889 |
| 4 | 8 | 8 | 0.5000 |
| 5 | 14 | 14 | 0.5000 |
| 6 | 5 | 10 | 0.6667 |
| 1 | 9 | 6 | 0.4000 |
| 2 | 3 | 2 | 0.4000 |
| 3 | 20 | 13 | 0.3939 |
| 4 | 29 | 18 | 0.3830 |
| 5 | 10 | 7 | 0.4118 |
| 6 | 13 | 5 | 0.2778 |
| 1 | 13 | 5 | 0.2778 |
| 2 | 11 | 6 | 0.3529 |
| 3 | 4 | 7 | 0.6364 |
| 4 | 4 | 5 | 0.5556 |
| 5 | 8 | 8 | 0.5000 |
| 6 | 2 | 4 | 0.6667 |
| 7 | 16 | 5 | 0.2381 |
| 1 | 16 | 10 | 0.3846 |
| 2 | 36 | 8 | 0.1818 |
| 3 | 13 | 11 | 0.4583 |
| 4 | 8 | 10 | 0.5556 |
| 5 | 7 | 11 | 0.6111 |
| 6 | 19 | 8 | 0.2963 |
