# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-02T07:56:35.976267+00:00
**Logic Diff Rate (B-class)**: 0.9143
**Force Stopped**: False

## Executive Summary

This report compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **137** differences were identified: **15** A-class (vocabulary/naming misalignment, auto-resolved) and **122** B-class (genuine structural/logic divergences requiring human review). The most divergent workflow is **`regular_sync`** with 37 diffs (32 B-class). The client with the most unique implementation choices is **prysm** (involved in 133 diffs, 118 B-class).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 15 |
| B-class (structural logic) diffs | 122 |
| Total diffs | 137 |
| Workflows with full agreement | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `regular_sync` | 5 | 32 | 37 | 14% |
| `initial_sync` | 1 | 19 | 20 | 5% |
| `block_generate` | 1 | 18 | 19 | 5% |
| `checkpoint_sync` | 2 | 15 | 17 | 12% |
| `aggregate` | 3 | 13 | 16 | 19% |
| `attestation_generate` | 2 | 12 | 14 | 14% |
| `execute_layer_relation` | 1 | 13 | 14 | 7% |

## Per-Client Deviation Ranking

| Client | A-class | B-class | Total Diffs Involved |
|--------|---------|---------|----------------------|
| **prysm** | 15 | 118 | 133 |
| **lodestar** | 10 | 67 | 77 |
| **grandine** | 10 | 60 | 70 |
| **teku** | 11 | 53 | 64 |
| **lighthouse** | 0 | 0 | 0 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / finding_sync_target

- **Guard**: `HasSuitablePeerForSync`
- **Clients involved**: teku, prysm, grandine, lodestar
- **Rename directive**: In teku, rename guard 'HasSuitablePeerForSync' to 'HasSyncTarget'. 'HasSyncTarget' is the canonical name.

### A-2: regular_sync / monitor_sync_status

- **Guard**: `IsNodeTooFarBehind`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Rename directive**: In prysm, rename action 'StartInitialSync' to 'TransitionToRangeSync'. 'TransitionToRangeSync' is the canonical name.

### A-3: regular_sync / falling_behind_trigger

- **Guard**: `IsNodeTooFarBehind`
- **Clients involved**: teku, prysm, grandine, lodestar
- **Rename directive**: In teku, rename action 'InitiateRangeSyncFallback' to 'TransitionToRangeSync'. 'TransitionToRangeSync' is the canonical name.

### A-4: regular_sync / validate_gossip_block

- **Guard**: `IsParentBlockMissing`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Rename directive**: In prysm, rename action 'QueueMissingParentRequest' to 'RequestMissingBlocks'. 'RequestMissingBlocks' is the canonical name.

### A-5: regular_sync / handle_missing_parent

- **Guard**: `IsRangeRequestSuccessful`
- **Clients involved**: lodestar, prysm, grandine, teku
- **Rename directive**: In lodestar, rename action 'RequestBeaconBlocksByRoot' to 'RequestMissingBlocks'. 'RequestMissingBlocks' is the canonical name.

### A-6: regular_sync / queuing_attestation_for_pool

- **Guard**: `TRUE`
- **Clients involved**: teku, prysm
- **Rename directive**: In teku, rename action 'QueueGossipAttestationForProcessing' to 'AddAttestationToPool'. 'AddAttestationToPool' is the canonical name.

### A-7: checkpoint_sync / fetch_anchor

- **Guard**: `IsTrustedCheckpointConfigured`
- **Clients involved**: grandine, prysm, lodestar
- **Rename directive**: In grandine, rename guard 'IsTrustedCheckpointConfigured' to 'IsCheckpointDataComplete'. 'IsCheckpointDataComplete' is the canonical name.

### A-8: checkpoint_sync / fetching_anchor_data

- **Guard**: `IsTrustedCheckpointConfigured`
- **Clients involved**: teku, prysm, lodestar
- **Rename directive**: In teku, rename guard 'IsTrustedCheckpointConfigured' to 'IsCheckpointDataComplete'. 'IsCheckpointDataComplete' is the canonical name.

### A-9: attestation_generate / await_production_time

- **Guard**: `IsAttestationProductionWindowOpen`
- **Clients involved**: grandine, prysm, teku
- **Rename directive**: In grandine, rename action 'UpdateCurrentSlotContext' to 'MonitorAttestationProductionDeadline'. 'MonitorAttestationProductionDeadline' is the canonical name.

### A-10: attestation_generate / error_handling

- **Guard**: `TRUE`
- **Clients involved**: prysm, teku
- **Rename directive**: In prysm, rename action 'HandleValidatorClientAttestationError' to 'HandleAttestationProductionFailure'. 'HandleAttestationProductionFailure' is the canonical name.

### A-11: aggregate / wait_for_aggregation_window

- **Guard**: `IsAttestationAggregationDue`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine, rename action 'UpdateCurrentSlotContext' to 'MonitorAttestationProductionDeadline'. 'MonitorAttestationProductionDeadline' is the canonical name.

### A-12: aggregate / await_aggregation_time

- **Guard**: `IsAttestationAggregationDue`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In lodestar, rename action 'UpdateCurrentSlotContext' to 'MonitorAttestationProductionDeadline'. 'MonitorAttestationProductionDeadline' is the canonical name.

### A-13: aggregate / error_handling

- **Guard**: `TRUE`
- **Clients involved**: prysm, teku
- **Rename directive**: In prysm, rename action 'HandleValidatorClientAttestationError' to 'HandleAttestationProductionFailure'. 'HandleAttestationProductionFailure' is the canonical name.

### A-14: execute_layer_relation / el_connected_idle

- **Guard**: `IsExecutionClientHealthy`
- **Clients involved**: prysm, grandine, lodestar
- **Rename directive**: In prysm, rename action 'ProcessExecutionClientHealthUpdate' to 'MonitorExecutionClientHealth'. 'MonitorExecutionClientHealth' is the canonical name.

### A-15: block_generate / retrieve_execution_payload

- **Guard**: `IsExecutionPayloadAvailable`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Rename directive**: In prysm, rename guard 'IsExecutionPayloadAvailable' to 'IsExecutionPayloadBuildComplete'. 'IsExecutionPayloadBuildComplete' is the canonical name.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### B-1: initial_sync / evaluate_sync_status

- **Guard**: `IsCheckpointSyncEnabled AND IsTrustedCheckpointConfigured`
- **Clients involved**: prysm, grandine
- **Description**: Prysm directly transitions to 'checkpoint_sync.initializing' from 'initial_sync.evaluate_sync_status' based on checkpoint sync conditions. In contrast, grandine has a separate explicit 'checkpoint_sync.start' state that handles the initial setup for checkpoint sync, indicating a different orchestration of sync modes.

### B-2: initial_sync / evaluate_sync_status

- **Guard**: `NOT HasSyncTarget`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm explicitly calls 'SelectSyncTarget' when no sync target is found. Grandine and Lodestar handle this implicitly by looping within their 'select_peer/sync_target' states if no target is found, without an explicit action on this transition.

### B-3: initial_sync / evaluate_sync_status

- **Guard**: `SyncTargetIsBehind`
- **Clients involved**: prysm
- **Description**: Prysm includes a specific transition for when the 'SyncTargetIsBehind', leading to 'SelectSyncTarget' and 'RemoveSyncTarget'. This explicit condition and action combination is not present in other clients at this stage.

### B-4: initial_sync / evaluate_sync_status

- **Guard**: `IsRangeSyncInProgress`
- **Clients involved**: prysm
- **Description**: Prysm uses 'IsRangeSyncInProgress' as a guard to trigger 'RequestBeaconBlocksByRange'. This guard and its direct use to continue range sync from this evaluation state is unique to prysm.

### B-5: initial_sync / evaluate_sync_status

- **Guard**: `IsBackfillRequired`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Description**: Prysm initiates backfill from 'initial_sync.evaluate_sync_status' using the 'IsBackfillRequired' guard. Grandine, Teku, and Lodestar primarily handle backfill as a distinct phase *after* checkpoint sync, or as a general sync phase, not directly from the initial evaluation of sync status.

### B-6: initial_sync / select_target

- **Guard**: `HasSyncTarget`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: When a sync target is found, prysm performs 'MarkPeerAsSyncTarget' and 'UpdateSyncTarget' explicitly. Grandine and Lodestar, while performing 'SelectSyncTarget', do not explicitly list 'MarkPeerAsSyncTarget' and 'UpdateSyncTarget' in their actions, suggesting either implicit execution or a different granularity of actions. Teku explicitly includes 'MarkPeerAsSyncTarget' but not 'UpdateSyncTarget'.

### B-7: initial_sync / select_target

- **Guard**: `TRUE`
- **Clients involved**: prysm
- **Description**: Prysm has an explicit default error path from 'select_target' to 'initial_sync.error_recovery' with actions 'RemoveSyncTarget, ResetSyncTarget'. Other clients typically loop within their selection states or transition to a general error state under specific failure conditions, without this general fallback.

### B-8: initial_sync / request_blocks

- **Guard**: `IsRangeRequestSuccessful AND HasUnprocessedSyncBlocks`
- **Clients involved**: prysm
- **Description**: Prysm's transition includes the guard 'HasUnprocessedSyncBlocks' in addition to 'IsRangeRequestSuccessful'. Other clients use only 'IsRangeRequestSuccessful' at this point, implying the check for unprocessed blocks happens implicitly or in subsequent states.

### B-9: initial_sync / request_blocks

- **Guard**: `IsSyncBlockQueueFull`
- **Clients involved**: prysm
- **Description**: Prysm has an explicit guard 'IsSyncBlockQueueFull' that causes it to loop within 'initial_sync.request_blocks', implying a wait or retry mechanism. Other clients do not show this explicit queue full check at this stage of requesting blocks.

### B-10: initial_sync / request_blocks

- **Guard**: `IsRangeRequestSuccessful`
- **Clients involved**: lodestar, prysm, grandine
- **Description**: Lodestar's transition uses the action 'ScheduleNextSyncRangeRequest' instead of 'ProcessSyncRangeResponse'. 'ScheduleNextSyncRangeRequest' focuses on initiating future requests, which is a different concern than processing the currently received range response, as seen in prysm and grandine.

### B-11: initial_sync / requesting_block_range

- **Guard**: `IsRangeRequestSuccessful`
- **Clients involved**: teku, prysm, grandine, lodestar
- **Description**: Teku's transition uses the action 'EnqueueBlocksForProcessing'. Prysm, grandine, and lodestar use 'ProcessSyncRangeResponse' and/or 'QueueBatchForDownload'. 'EnqueueBlocksForProcessing' represents a different granularity or stage of block handling compared to processing the range response and queuing the batch for download.

### B-12: initial_sync / process_downloaded

- **Guard**: `HasUnprocessedSyncBlocks`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's transition from 'process_downloaded' uses 'HasUnprocessedSyncBlocks' as a guard to trigger 'ProcessSyncBlockQueue'. Grandine, Lodestar, and Teku use 'IsBlockBatchValid' to initiate processing from their respective states, indicating a different trigger condition or earlier validation step.

### B-13: initial_sync / validate_batch

- **Guard**: `IsBlockBatchValid`
- **Clients involved**: grandine, prysm, lodestar
- **Description**: Grandine's transition uses the action 'EnqueueBlocksForProcessing'. Prysm and Lodestar use 'ProcessSyncBlockQueue' (with other actions). 'EnqueueBlocksForProcessing' represents a different granularity or stage of block handling compared to immediately processing blocks in the queue.

### B-14: initial_sync / validating_block_batch

- **Guard**: `IsBlockBatchValid`
- **Clients involved**: teku, prysm, lodestar
- **Description**: Teku's transition uses the action 'EnqueueBlocksForProcessing'. Prysm and Lodestar use 'ProcessSyncBlockQueue' (with other actions). 'EnqueueBlocksForProcessing' represents a different granularity or stage of block handling compared to immediately processing blocks in the queue.

### B-15: initial_sync / process_downloaded

- **Guard**: `IsSyncQueueEmpty AND IsSyncRangeCompleted`
- **Clients involved**: prysm
- **Description**: Prysm has a specific transition with the compound guard 'IsSyncQueueEmpty AND IsSyncRangeCompleted' to 'ClearSyncQueue' and re-evaluate sync status. This explicit cleanup and re-evaluation under these combined conditions is not explicitly shown in other clients.

### B-16: initial_sync / backfill_history

- **Guard**: `TRUE`
- **Clients involved**: prysm, lodestar
- **Description**: Prysm's backfill completion leads to 'UpdateSyncProgress' and re-evaluation in 'initial_sync.evaluate_sync_status'. Lodestar's backfill involves 'RequestBeaconBlocksByRange' and 'PruneOldCheckpointData' actions, indicating a different implementation of the backfill process itself.

### B-17: initial_sync / backfill_history

- **Guard**: `!IsBackfillSyncComplete`
- **Clients involved**: lodestar, prysm, grandine, teku
- **Description**: Lodestar's backfill process under '!IsBackfillSyncComplete' performs 'RequestBeaconBlocksByRange' and 'PruneOldCheckpointData', which are different actions compared to 'BackfillHistoricalBlocks' used by prysm, grandine, and teku, indicating a distinct backfill implementation.

### B-18: initial_sync / error_recovery

- **Guard**: `IsNodeTooFarBehind`
- **Clients involved**: prysm, teku
- **Description**: Prysm's error recovery for 'IsNodeTooFarBehind' results in 'FailSyncAndReset' and 'RestartInitialSync', returning to the 'initializing' state. Teku, under similar failure, performs 'FailSyncAndReset' but then attempts to find a new sync target ('finding_sync_target'), rather than a full restart of initial sync.

### B-19: initial_sync / completed

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm and grandine mark the 'initial_sync' workflow as terminal upon completion, implying an external orchestrator transitions to regular sync. Lodestar and Teku explicitly transition to their respective 'regular_sync.idle' states, indicating an integrated transition mechanism.

### B-20: regular_sync / listen_gossip

- **Guard**: `IsGossipBlockNew AND IsGossipBlockTimely AND IsGossipBlockWithinTolerance`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's transition to process gossip blocks includes detailed guards 'IsGossipBlockTimely' and 'IsGossipBlockWithinTolerance'. Grandine and Lodestar only check 'IsGossipBlockNew', indicating less stringent initial checks or deferred validation. Teku uses a pre-validation state before these detailed checks.

### B-21: regular_sync / listen_gossip

- **Guard**: `IsGossipAttestationNew AND IsGossipAttestationWithinTolerance`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm's transition for gossip attestations includes the guard 'IsGossipAttestationWithinTolerance'. Grandine and Lodestar do not explicitly check for attestation tolerance at this stage. Additionally, grandine and lodestar immediately 'AddAttestationToPool' on this transition, while prysm has a separate state for it.

### B-22: regular_sync / idle

- **Guard**: `IsAggregateAttestationUnique`
- **Clients involved**: lodestar
- **Description**: Lodestar explicitly handles 'IsAggregateAttestationUnique' as a separate trigger, although it leads to the same processing state as regular attestations. Other clients typically handle aggregates within the general attestation processing flow without an explicit separate trigger.

### B-23: regular_sync / monitor_gossip

- **Guard**: `IsNodeTooFarBehind`
- **Clients involved**: grandine, lodestar, prysm
- **Description**: Grandine and Lodestar integrate the check for 'IsNodeTooFarBehind' directly into their main gossip listening loop, transitioning to initial sync if behind. Prysm has a dedicated 'monitor_sync_status' state for this check, separating sync health monitoring from gossip processing.

### B-24: regular_sync / process_gossip_block

- **Guard**: `IsGossipMessageWellFormed AND IsGossipMessageTopicValid AND IsGossipMessageSizeValid AND IsGossipMessageFromExpectedFork`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm's processing of gossip blocks includes comprehensive pre-validation guards ('IsGossipMessageWellFormed', 'IsGossipMessageTopicValid', 'IsGossipMessageSizeValid', 'IsGossipMessageFromExpectedFork'). Grandine directly imports on 'IsGossipBlockValid' (after a less detailed pre-check), and Lodestar uses 'GossipBlockHasValidSignature' as its primary guard, indicating different levels of initial message scrutiny.

### B-25: regular_sync / process_block_gossip

- **Guard**: `IsGossipBlockValid`
- **Clients involved**: grandine, prysm, lodestar, teku
- **Description**: Grandine directly imports the block and updates fork choice if 'IsGossipBlockValid'. Prysm, Lodestar, and Teku have more granular validation steps (e.g., 'validate_gossip_block' state, 'ValidateGossipBlock' action) before importing, indicating a more phased approach to block processing.

### B-26: regular_sync / processing_gossip_block_pre_validation

- **Guard**: `IsGossipMessageWellFormed`
- **Clients involved**: teku
- **Description**: Teku introduces a 'processing_gossip_block_pre_validation' state to specifically check 'IsGossipMessageWellFormed' before moving to more detailed validation. Other clients integrate message well-formedness into their main processing or validation states without a distinct pre-validation state.

### B-27: regular_sync / process_gossip_block

- **Guard**: `GossipBlockHasValidSignature`
- **Clients involved**: lodestar, prysm, teku
- **Description**: Lodestar performs 'ValidateGossipBlock' as an action immediately after checking 'GossipBlockHasValidSignature', then proceeds to 'ImportBlock' and 'UpdateForkChoice' within the same transition. Prysm and Teku treat validation as a distinct state or more granular process, with 'ValidateGossipBlock' often as a guard or an action in a dedicated validation state.

### B-28: regular_sync / validating_gossip_block

- **Guard**: `GossipBlockHasValidSignature AND IsBlockProposerKnown AND BlockIsValid`
- **Clients involved**: prysm, lodestar, teku, grandine
- **Description**: Prysm's validation includes detailed guards 'IsBlockProposerKnown' and 'BlockIsValid' before performing 'ValidateBlock' and 'AddBlockToForkchoiceStore'. Teku uses a compound guard focused on timeliness and novelty before executing 'ValidateGossipBlock'. Lodestar performs `ValidateGossipBlock` as an action earlier, and Grandine has less explicit validation stages, indicating different validation strategies.

### B-29: regular_sync / validating_gossip_block

- **Guard**: `IsBlockAlreadyKnown OR IsBlockAlreadyInQueue`
- **Clients involved**: prysm, teku
- **Description**: Prysm explicitly checks if a block is 'IsBlockAlreadyKnown' or 'IsBlockAlreadyInQueue' and drops the message. Teku includes '!IsBlockAlreadyKnown' as part of a compound guard, implying it drops if known but not explicitly for 'in queue'. Other clients might handle this implicitly or at a different stage.

### B-30: regular_sync / validating_gossip_block

- **Guard**: `IsBlockFromFutureSlot`
- **Clients involved**: prysm, teku
- **Description**: Prysm buffers future blocks using 'BufferFutureBlock'. Teku includes '!IsBlockFromFutureSlot' as part of a compound guard, implying it drops future blocks. This is a direct behavioral difference in handling blocks from future slots.

### B-31: regular_sync / buffer_or_queue_block

- **Guard**: `BlockQueueIsFull`
- **Clients involved**: prysm, teku
- **Description**: Prysm explicitly checks 'BlockQueueIsFull' and loops within the 'buffer_or_queue_block' state, implying a wait for the queue to clear. Teku, if the queue is full, 'DropGossipMessage' and returns to idle, indicating a different policy for handling queue overflow.

### B-32: regular_sync / resolve_missing_parent

- **Guard**: `IsRangeRequestSuccessful`
- **Clients involved**: prysm, lodestar, teku
- **Description**: Prysm's resolution of missing parents includes 'RequestBeaconBlocksByRoot' and 'StoreDownloadedBlock'. Lodestar performs 'ResolveMissingParent' and 'ProcessBufferedBlocks'. Teku simply 'QueueMissingParentRequest' and returns to idle. These are distinct strategies for handling and recovering from missing parent blocks.

### B-33: regular_sync / resolve_missing_parent

- **Guard**: `TRUE`
- **Clients involved**: prysm, lodestar
- **Description**: Prysm penalizes the peer ('PenalizePeer') if range request is not successful. Lodestar, in a similar scenario, 'RequeueBlockForProcessing'. This indicates different error recovery strategies when a missing parent block request fails.

### B-34: regular_sync / process_gossip_attestation

- **Guard**: `IsGossipMessageWellFormed AND IsGossipMessageTopicValid AND IsGossipMessageSizeValid AND IsGossipMessageFromExpectedFork`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's processing of gossip attestations includes comprehensive pre-validation guards. Grandine's 'process_attestation_gossip' state directly scores the peer and updates fork choice without explicit validation actions or guards. Lodestar and Teku have different validation sequences, indicating diverse approaches to initial attestation handling.

### B-35: regular_sync / validate_gossip_attestation

- **Guard**: `GossipAttestationHasValidSignature AND IsAttestationDataValid AND IsAttestationValidAtHead`
- **Clients involved**: prysm, teku
- **Description**: Prysm's attestation validation includes 'VerifyIndividualAttestationSignatures' and detailed guards like 'IsAttestationDataValid' and 'IsAttestationValidAtHead'. Teku checks 'IsGossipAttestationNew' and then 'ProcessGossipAttestation', indicating a less granular or earlier aggregation of validation steps.

### B-36: regular_sync / validate_gossip_attestation

- **Guard**: `IsAttestationAlreadyKnown`
- **Clients involved**: prysm
- **Description**: Prysm explicitly drops gossip attestations if 'IsAttestationAlreadyKnown'. This explicit check and drop mechanism is not present in other clients at this specific validation stage.

### B-37: regular_sync / validate_gossip_attestation

- **Guard**: `NOT IsAttestationForCurrentSlot`
- **Clients involved**: prysm
- **Description**: Prysm explicitly caches future attestations using 'CacheFutureAttestation' if 'NOT IsAttestationForCurrentSlot'. This behavior of buffering future attestations is not explicitly shown in other clients at this stage.

### B-38: regular_sync / update_fork_choice

- **Guard**: `IsForkChoiceUpToDate`
- **Clients involved**: prysm, teku
- **Description**: Prysm explicitly checks 'IsForkChoiceUpToDate' before performing 'UpdateForkChoice'. Teku performs these actions unconditionally, implying that the fork choice update is always needed or the check is implicit.

### B-39: regular_sync / update_fork_choice

- **Guard**: `IsChainReorgInProgress`
- **Clients involved**: prysm
- **Description**: Prysm includes a specific transition to handle 'IsChainReorgInProgress' by triggering a 'TriggerChainReorg'. This explicit reorg handling within the fork choice update state is unique to prysm.

### B-40: regular_sync / update_fork_choice

- **Guard**: `IsForkchoiceUpdateNeeded`
- **Clients involved**: prysm
- **Description**: Prysm includes a specific transition for when 'IsForkchoiceUpdateNeeded' to perform 'UpdateForkChoiceOnExecutionPayloadStatus'. This explicit handling of EL fork choice updates within this state is unique to prysm.

### B-41: regular_sync / penalize_and_drop

- **Guard**: `TRUE`
- **Clients involved**: prysm
- **Description**: Prysm has a dedicated 'penalize_and_drop' error handling state. Other clients typically perform penalization and dropping actions directly within the states where errors are detected, without transitioning to a dedicated error state.

### B-42: regular_sync / process_queued_blocks

- **Guard**: `HasUnprocessedSyncBlocks AND BlockStateTransitionIsValid`
- **Clients involved**: prysm, teku
- **Description**: Prysm's processing of queued blocks includes the guard 'BlockStateTransitionIsValid' and additional actions like 'StoreBlock' and 'AnnounceNewHeadToPeers' directly in this transition. Teku performs 'ProcessQueuedBlocks' and then transitions to an 'importing_block' state, indicating a more staged approach.

### B-43: regular_sync / process_queued_blocks

- **Guard**: `BlockImportFailedInvalid`
- **Clients involved**: prysm
- **Description**: Prysm explicitly handles 'BlockImportFailedInvalid' with 'InvalidateBlockAndDescendants' and 'ReportCLInvalidBlockToEL'. This specific error handling for invalid block imports from the queue is unique to prysm.

### B-44: regular_sync / process_queued_blocks

- **Guard**: `IsParentBlockMissing`
- **Clients involved**: prysm
- **Description**: Prysm explicitly handles 'IsParentBlockMissing' in this state by 'RequeueBlockForProcessing' and 'QueueMissingParentRequest'. Other clients might handle missing parents at different stages or implicitly.

### B-45: regular_sync / process_queued_blocks

- **Guard**: `IsSyncQueueEmpty`
- **Clients involved**: prysm
- **Description**: Prysm explicitly checks 'IsSyncQueueEmpty' and returns to 'listen_gossip'. This explicit check for queue emptiness as a completion condition is unique to prysm at this stage.

### B-46: regular_sync / buffer_or_queue_attestation

- **Guard**: `IsAttestationQueueFull`
- **Clients involved**: prysm
- **Description**: Prysm has a dedicated 'buffer_or_queue_attestation' state to manage attestation queueing, including handling 'IsAttestationQueueFull'. This explicit buffering state for attestations is not present in other clients' regular sync flows.

### B-47: regular_sync / buffer_or_queue_attestation

- **Guard**: `TRUE`
- **Clients involved**: prysm
- **Description**: Prysm's 'buffer_or_queue_attestation' state explicitly performs 'QueueGossipAttestationForProcessing' and 'AddAttestationToPool'. Other clients typically add attestations to the pool or queue them earlier in the process, without a dedicated buffering state.

### B-48: regular_sync / process_queued_attestations

- **Guard**: `HasUnprocessedSyncBlocks`
- **Clients involved**: prysm
- **Description**: Prysm has a dedicated 'process_queued_attestations' state for processing attestations, including handling 'HasUnprocessedSyncBlocks', 'IsAttestationBlockOrStateMissing', and 'IsAttestationPoolEmpty'. Other clients integrate attestation processing more directly into their gossip handling or fork choice update logic.

### B-49: regular_sync / process_queued_attestations

- **Guard**: `IsAttestationBlockOrStateMissing`
- **Clients involved**: prysm
- **Description**: Prysm explicitly handles 'IsAttestationBlockOrStateMissing' by requesting missing attestation data. This specific handling is unique to prysm at this stage of attestation processing.

### B-50: regular_sync / process_queued_attestations

- **Guard**: `IsAttestationPoolEmpty`
- **Clients involved**: prysm
- **Description**: Prysm explicitly prunes the attestation pool if 'IsAttestationPoolEmpty'. This specific cleanup action is unique to prysm at this stage.

### B-51: regular_sync / request_attestation_data

- **Guard**: `IsAttestationBlockKnown AND IsBeaconStateAvailableForAttestation`
- **Clients involved**: prysm
- **Description**: Prysm has a dedicated 'request_attestation_data' state for fetching missing attestation blocks and states. Other clients do not expose such a specific state for this purpose, integrating it implicitly or at different points in their attestation processing.

### B-52: checkpoint_sync / initializing

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's initial transition to 'fetch_data' does not explicitly check 'IsCheckpointSyncEnabled', implying it's already determined by the calling 'initial_sync' state. Grandine, Lodestar, and Teku explicitly use 'IsCheckpointSyncEnabled' as a guard for starting checkpoint sync.

### B-53: checkpoint_sync / start

- **Guard**: `!IsCheckpointSyncEnabled`
- **Clients involved**: grandine, lodestar
- **Description**: Grandine and Lodestar have explicit transitions out of 'checkpoint_sync.start' to 'initial_sync.start' or 'regular_sync.idle' if checkpoint sync is not enabled. Prysm handles this decision earlier in the 'initial_sync' workflow.

### B-54: checkpoint_sync / fetch_data

- **Guard**: `IsCheckpointDataComplete`
- **Clients involved**: prysm
- **Description**: Prysm includes 'SetGenesisTimeFromCheckpoint' as an action. This specific action is not present in grandine, lodestar, or teku during this data fetching stage, indicating a difference in how the checkpoint's genesis time is established.

### B-55: checkpoint_sync / fetching_anchor_data

- **Guard**: `IsTrustedCheckpointConfigured`
- **Clients involved**: teku, prysm, grandine, lodestar
- **Description**: Teku's fetching of anchor data does not include 'CacheCheckpointData' as an explicit action. Prysm, grandine, and lodestar explicitly cache the data after fetching, indicating a difference in data persistence or caching strategy.

### B-56: checkpoint_sync / fetch_data

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's error recovery on failed data fetch includes 'RequestCheckpointFromTrustedSource'. Lodestar, in a similar scenario, 'ReportCheckpointValidationFailure' and retries. Teku 'FailSyncAndReset'. Grandine leads to a terminal error. These are diverse error handling and recovery strategies.

### B-57: checkpoint_sync / verify_data

- **Guard**: `IsCheckpointBlockValid AND IsCheckpointStateRootValid AND IsCheckpointBlockAndStateConsistent AND IsCheckpointFinalized`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's validation includes additional guards 'IsCheckpointFinalized' and actions 'VerifyCheckpointBlockIntegrity', 'ValidateCheckpointSignatures'. Lodestar includes 'InitializeForkChoiceFromAnchor' here. Teku includes 'CacheCheckpointData'. Grandine has simpler guards and actions, reflecting different levels of checkpoint data validation and initial setup.

### B-58: checkpoint_sync / apply_anchor

- **Guard**: `IsAnchorStateInitialized`
- **Clients involved**: prysm, grandine, teku
- **Description**: Prysm's application of the anchor state includes more specific actions like 'ApplyCheckpointAsGenesis', 'SetAnchorBlock', 'CommitCheckpointStateToDatabase', and 'PersistCheckpointData'. Grandine and Teku are more concise, and both include 'InitializeForkChoiceFromAnchor' directly in this state, which prysm has as a separate state.

### B-59: checkpoint_sync / apply_anchor

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine
- **Description**: Prysm has a default error recovery path from 'apply_anchor' to 'checkpoint_sync.error_recovery'. Grandine, if '!IsAnchorStateInitialized', transitions to a terminal error state, indicating a stricter failure policy.

### B-60: checkpoint_sync / initialize_forkchoice

- **Guard**: `IsAnchorStateInitialized`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm has a distinct 'initialize_forkchoice' state dedicated to performing 'InitializeForkChoiceFromAnchor'. Other clients integrate this action directly into their 'apply_anchor' or 'verify_checkpoint' states, indicating a difference in state granularity.

### B-61: checkpoint_sync / sync_forward

- **Guard**: `IsForwardSynchronizationComplete`
- **Clients involved**: prysm, lodestar
- **Description**: Prysm uses 'IsForwardSynchronizationComplete' to trigger 'TransitionToHeadSync' and 'UpdateSyncProgress' upon completion of forward sync. Lodestar uses the same guard to *continue* the sync, performing 'SyncForwardFromCheckpoint' (with the guard reversed to '!IsForwardSynchronizationComplete' in its loop). This is a behavioral difference in how the completion condition is used.

### B-62: checkpoint_sync / sync_forward

- **Guard**: `IsForwardSynchronizationComplete`
- **Clients involved**: prysm, grandine, teku
- **Description**: Prysm, upon completion of forward sync, performs 'TransitionToHeadSync'. Grandine performs 'FinalizeCheckpointSync'. Teku, when completing this phase, performs 'TransitionToRangeSync'. These are different actions for signifying the completion of the forward sync phase.

### B-63: checkpoint_sync / sync_forward

- **Guard**: `TRUE`
- **Clients involved**: prysm, lodestar
- **Description**: Prysm's forward sync loop performs a comprehensive set of actions including 'RequestBeaconBlocksByRange', 'ProcessSyncRangeResponse', 'ApplyValidatedBlockBatch', 'UpdateForkChoice', and 'UpdateSyncProgress'. Lodestar's loop, under a similar implicit condition, performs 'RequestBeaconBlocksByRange' and 'UpdateSyncHead', indicating a different set of actions for continuous forward progress.

### B-64: checkpoint_sync / sync_forward

- **Guard**: `TRUE`
- **Clients involved**: teku, prysm
- **Description**: Teku's 'syncing_forward_from_anchor' state transitions directly to 'backfilling_historical_blocks' after 'SyncForwardFromCheckpoint' and 'TransitionToRangeSync', without an explicit loop for continuous forward sync. This suggests a single-step or implicitly managed forward sync phase compared to prysm's explicit loop.

### B-65: checkpoint_sync / backfill_optional

- **Guard**: `IsBackfillRequired`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's backfill phase is 'optional' and triggered by 'IsBackfillRequired'. Grandine, Lodestar, and Teku use '!IsBackfillSyncComplete' to loop for backfill, implying it's a required phase. Additionally, Lodestar uses 'RequestBeaconBlocksByRange' and 'PruneOldCheckpointData' for backfill, differing from 'BackfillHistoricalBlocks' used by others.

### B-66: checkpoint_sync / error_recovery

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, teku
- **Description**: Prysm's checkpoint sync error recovery leads to 'FailSyncAndReset' and 'RestartInitialSync'. Teku performs 'FailSyncAndReset' but then restarts checkpoint sync ('initializing'). Grandine has terminal error states, indicating diverse high-level error handling strategies.

### B-67: attestation_generate / start

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm's 'attestation_generate.start' performs 'PrepareAttestationProduction' and 'MonitorAttesterDuties' without a guard. Grandine and Lodestar require 'HasAttesterDuty' to proceed, indicating a difference in initial duty checks.

### B-68: attestation_generate / fetch_duties

- **Guard**: `HasAttesterDuty AND IsAttesterDutyEpochCurrent`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's duty fetching includes the guard 'IsAttesterDutyEpochCurrent' and the action 'SelectAttestationCommittee'. Grandine, Lodestar, and Teku do not explicitly include these specific checks or actions at this stage, indicating a difference in duty management detail.

### B-69: attestation_generate / fetch_duties

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm and Lodestar explicitly 'ClearAttesterDuties' if no duty is found or after processing. Grandine and Teku do not show this explicit duty clearing action in their loops, implying it's handled implicitly or at a different stage.

### B-70: attestation_generate / subscribe_subnet

- **Guard**: `IsAttestationSubnetAssigned AND NOT IsAttestationSubnetSubscribed`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm has a dedicated 'subscribe_subnet' state with detailed guards ('IsAttestationSubnetAssigned', 'NOT IsAttestationSubnetSubscribed') and actions ('PrepareAttestationSubnetSubscription', 'MonitorAttestationGossipSubnet'). Grandine has a simpler subscription. Lodestar and Teku do not expose a distinct 'subscribe_subnet' state for attestation generation, implying implicit or integrated handling.

### B-71: attestation_generate / wait_for_production_time

- **Guard**: `IsAttestationProductionWindowOpen AND IsAttestationProductionDue`
- **Clients involved**: prysm, lodestar
- **Description**: Prysm's transition includes the guard 'IsAttestationProductionDue' in addition to 'IsAttestationProductionWindowOpen'. Lodestar performs 'PrepareAttestationProduction', 'DetermineAttestationTarget', and 'DetermineAttestationHead' here, which are distinct preparation steps compared to prysm's 'MonitorAttestationProductionDeadline'.

### B-72: attestation_generate / wait_for_production_time

- **Guard**: `TRUE`
- **Clients involved**: prysm
- **Description**: Prysm explicitly 'UpdateCurrentSlotContext' and loops within 'wait_for_production_time'. This explicit looping and context update is not shown in other clients, implying passive waiting or different loop conditions.

### B-73: attestation_generate / construct_attestation_data

- **Guard**: `IsBeaconStateReadyForAttestationProduction AND IsAttestationTargetBlockKnown AND IsAttestationHeadBlockKnown`
- **Clients involved**: prysm, lodestar, teku
- **Description**: Prysm's attestation data construction uses detailed guards for block/state knowledge ('IsBeaconStateReadyForAttestationProduction', 'IsAttestationTargetBlockKnown', 'IsAttestationHeadBlockKnown'). Lodestar's guard 'IsAttestationDataConstructed' is a self-referential check. Teku performs 'DetermineAttestationTarget, DetermineAttestationHead' as actions here. These reflect different readiness checks and action placements.

### B-74: attestation_generate / construct_attestation_data

- **Guard**: `IsAttestationBlockOrStateMissing`
- **Clients involved**: prysm
- **Description**: Prysm explicitly handles 'IsAttestationBlockOrStateMissing' by requesting missing data. This specific recovery mechanism is not explicitly shown in other clients at this stage.

### B-75: attestation_generate / sign_attestation

- **Guard**: `IsValidatorKeyAvailable AND HasValidSlashingProtection AND IsAttestationDataConstructed`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm includes 'SubmitAttestationToValidatorClient' as an action. Lodestar's guard for signing is simpler ('HasValidSlashingProtection'). Grandine does not include 'PrepareAttestationForSigning' or 'SubmitAttestationToValidatorClient', indicating a difference in client interaction and pre-signing steps.

### B-76: attestation_generate / publish_attestation

- **Guard**: `IsAttestationOptimalPublishTime`
- **Clients involved**: prysm, lodestar
- **Description**: Prysm includes 'QueueAttestationForPublication' as an action. Lodestar, under a 'TRUE' guard, immediately 'PublishAttestationToSubnet' and 'MarkValidatorAttestationCompleted', without explicitly waiting for 'IsAttestationOptimalPublishTime'. Grandine loops waiting for optimal time, while prysm schedules rebroadcast on default.

### B-77: attestation_generate / publish_attestation

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine
- **Description**: Prysm, on a default transition, 'ScheduleAttestationRebroadcast'. Grandine, on a similar 'TRUE' (or implicit) transition, loops back to 'MonitorAttestationProductionDeadline'. This indicates different strategies for handling non-optimal publish times or post-publish actions.

### B-78: attestation_generate / completed

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm, upon completion, 'UpdateValidatorMetrics' and returns to 'fetch_duties'. Grandine marks the workflow as terminal. Lodestar loops back to 'monitor_duties'. Teku updates metrics and returns to idle. These are diverse post-completion behaviors.

### B-79: block_generate / start

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm's 'block_generate.start' performs 'PrepareBlockProposal' and 'MonitorProposerDuties' without a guard. Grandine and Lodestar require 'HasProposerDuty' to proceed, indicating a difference in initial duty checks.

### B-80: block_generate / fetch_duties

- **Guard**: `HasProposerDuty AND IsProposerDutyCurrent`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's duty fetching includes the guard 'IsProposerDutyCurrent'. Grandine, Lodestar, and Teku do not explicitly include this specific check at this stage, indicating a difference in duty management detail.

### B-81: block_generate / fetch_duties

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm and Lodestar explicitly 'ClearProposerDuties' if no duty is found or after processing. Grandine and Teku do not show this explicit duty clearing action in their loops, implying it's handled implicitly or at a different stage.

### B-82: block_generate / wait_for_proposal_time

- **Guard**: `IsBlockProposalWindowOpen AND IsBlockProposalDue AND HasEnoughTimeForBlockProposal`
- **Clients involved**: prysm, lodestar, teku
- **Description**: Prysm's transition includes detailed guards 'IsBlockProposalDue' and 'HasEnoughTimeForBlockProposal'. Lodestar and Teku perform 'PrepareBlockProposal' here. Lodestar also performs 'NotifyExecutionClientOfForkchoiceUpdate' and 'RequestExecutionPayloadAttributes' in this state, indicating different sequences and granularities of pre-proposal actions.

### B-83: block_generate / wait_for_proposal_time

- **Guard**: `HasBlockBeenProposedForSlot`
- **Clients involved**: prysm
- **Description**: Prysm explicitly checks 'HasBlockBeenProposedForSlot' and, if true, updates proposer metrics and completes the process. This specific early completion path is not present in other clients.

### B-84: block_generate / wait_for_proposal_time

- **Guard**: `ProposerSlotIsTooEarly`
- **Clients involved**: prysm
- **Description**: Prysm explicitly checks 'ProposerSlotIsTooEarly' and loops within the state, implying a wait. This explicit waiting condition is not present in other clients at this stage.

### B-85: block_generate / wait_for_proposal_time

- **Guard**: `TRUE`
- **Clients involved**: prysm
- **Description**: Prysm explicitly 'UpdateCurrentSlotContext' and loops within 'wait_for_proposal_time'. This explicit looping and context update is not shown in other clients, implying passive waiting or different loop conditions.

### B-86: block_generate / prepare_payload_attributes

- **Guard**: `IsExecutionClientConnectedAndSynced AND IsExecutionClientReadyForPayload`
- **Clients involved**: prysm, teku
- **Description**: Prysm's transition includes the guard 'IsExecutionClientReadyForPayload'. Teku does not 'RequestExecutionPayloadAttributes' at this stage, indicating a different sequence for EL interaction. Prysm also has explicit error handling and health monitoring for the EL in this state.

### B-87: block_generate / prepare_payload_attributes

- **Guard**: `HasExecutionClientReportedError OR IsExecutionClientSyncing`
- **Clients involved**: prysm
- **Description**: Prysm includes explicit error handling ('LogExecutionClientError') and health monitoring ('MonitorExecutionClientHealth') for Execution Layer issues directly in this state. Other clients might handle these concerns at different points or with less explicit state transitions.

### B-88: block_generate / retrieve_execution_payload

- **Guard**: `IsExecutionPayloadTimeoutExceeded OR IsELPayloadBuildingError`
- **Clients involved**: prysm, lodestar, teku
- **Description**: Prysm explicitly handles 'IsExecutionPayloadTimeoutExceeded' and performs 'MonitorExecutionPayloadTimeout'. Lodestar only checks 'IsELPayloadBuildingError' and logs. Teku has a general 'HandleExecutionPayloadFailure'. These are different error handling strategies for payload retrieval.

### B-89: block_generate / collect_block_components

- **Guard**: `AreBlockComponentsCollected`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's block component collection is comprehensive, including 'PrepareBlockHeader', 'FinalizeBlockBody', and a detailed list of inclusions. Grandine is very minimal, only performing 'AssembleBeaconBlock'. Lodestar also has a comprehensive list but misses 'FinalizeBlockBody'. Teku uses 'CollectBlockBodyComponents' as a single action, indicating different levels of granularity and completeness.

### B-90: block_generate / collect_block_components

- **Guard**: `TRUE`
- **Clients involved**: prysm
- **Description**: Prysm explicitly loops within 'collect_block_components' by performing 'CollectBlockBodyComponents'. This iterative collection of components is not explicitly shown in other clients, implying a single-step or implicitly managed collection process.

### B-91: block_generate / assemble_block

- **Guard**: `IsBeaconBlockAssembled`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm's block assembly includes 'ValidateAssembledBlock'. Grandine and Lodestar use 'AreBlockComponentsCollected' as a guard, implying assembly happens within their 'assemble_block' state rather than being triggered by 'IsBeaconBlockAssembled'. This indicates different granularities and validation steps.

### B-92: block_generate / assemble_block

- **Guard**: `TRUE`
- **Clients involved**: prysm
- **Description**: Prysm explicitly loops within 'assemble_block' by performing 'CompleteBlockAssembly'. This iterative completion of assembly is not explicitly shown in other clients, implying a single-step or implicitly managed assembly process.

### B-93: block_generate / sign_block

- **Guard**: `IsValidatorKeyAvailable AND HasValidSlashingProtectionForBlock AND IsBlockSigningReady`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's block signing includes detailed guards 'IsValidatorKeyAvailable' and 'IsBlockSigningReady', and the action 'SubmitBlockToValidatorClient'. Grandine has minimal guards and actions. Lodestar and Teku include 'RecordBlockForSlashingProtection' but not 'SubmitBlockToValidatorClient', indicating different levels of detail and client interaction.

### B-94: block_generate / publish_block

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm includes 'SubmitBlockToBeaconNode' as an action. This specific action for submitting the block to the beacon node is not present in grandine, lodestar, or teku, indicating a different interface or abstraction for block propagation.

### B-95: block_generate / error_handling

- **Guard**: `TRUE`
- **Clients involved**: prysm, teku
- **Description**: Prysm's error handling updates 'UpdateProposerMetrics'. Teku's 'handling_failure' state has no explicit actions, simply returning to idle. This indicates a difference in error reporting and cleanup.

### B-96: block_generate / completed

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm, upon completion, 'ClearProposerDuties' and returns to 'fetch_duties'. Grandine marks the workflow as terminal. Lodestar loops back to 'monitor_duties'. Teku updates metrics and returns to idle. These are diverse post-completion behaviors.

### B-97: aggregate / start

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm's 'aggregate.start' performs 'PrepareAttestationAggregation' and 'MonitorAggregatorDuties' without a guard. Grandine and Lodestar require 'IsAggregatorSelected' to proceed and immediately 'GenerateAggregatorSelectionProof', indicating a difference in initial duty checks and action sequencing.

### B-98: aggregate / fetch_duties

- **Guard**: `IsAggregatorSelected AND IsValidatorActiveForAggregating AND IsAggregatorSlotConsistent`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's duty fetching includes detailed guards 'IsValidatorActiveForAggregating' and 'IsAggregatorSlotConsistent'. Teku fetches duties and then checks selection in a separate state. Grandine and Lodestar are simpler, indicating different levels of detail in aggregator duty validation.

### B-99: aggregate / fetch_duties

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm and Lodestar explicitly 'ClearAggregatorDuties' if no duty is found or after processing. Grandine and Teku do not show this explicit duty clearing action in their loops, implying it's handled implicitly or at a different stage.

### B-100: aggregate / subscribe_subnet

- **Guard**: `IsAttestationSubnetAssigned AND NOT IsAttestationSubnetSubscribed`
- **Clients involved**: prysm, lodestar, teku
- **Description**: Prysm's 'subscribe_subnet' state has detailed guards and actions ('PrepareAttestationSubnetSubscription', 'MonitorAttestationGossipSubnet'). Lodestar uses 'IsAttestationSubnetActive' and includes 'PrepareAttestationAggregation'. Teku does not explicitly show a subscription action in this state, implying it's handled implicitly or elsewhere.

### B-101: aggregate / wait_for_aggregation_window

- **Guard**: `IsAttestationAggregationWindowOpen AND IsAttestationAggregationDue`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's transition includes the guard 'IsAttestationAggregationWindowOpen' in addition to 'IsAttestationAggregationDue'. Grandine, Lodestar, and Teku only check 'IsAttestationAggregationDue', indicating a difference in the strictness of the aggregation window check.

### B-102: aggregate / wait_for_aggregation_window

- **Guard**: `TRUE`
- **Clients involved**: prysm
- **Description**: Prysm explicitly 'UpdateCurrentSlotContext' and loops within 'wait_for_aggregation_window'. This explicit looping and context update is not shown in other clients, implying passive waiting or different loop conditions.

### B-103: aggregate / collect_attestations

- **Guard**: `HasCollectedSufficientAttestations AND AreCollectedAttestationsDiverse`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's collection includes the guard 'AreCollectedAttestationsDiverse' and actions 'FilterDuplicateAttestations'. Grandine uses 'IsBeaconStateReadyForAttestationAggregation' as a guard and only 'CollectCommitteeAttestations'. Teku uses 'CollectAndFilterAttestations' and 'DetermineAttestationVotes'. These are diverse strategies for attestation collection and filtering.

### B-104: aggregate / collect_attestations

- **Guard**: `IsAttestationPoolEmpty OR !HasCollectedSufficientAttestations`
- **Clients involved**: prysm, grandine, teku
- **Description**: Prysm's error path includes the guard 'IsAttestationPoolEmpty' and the action 'ClearAggregatorAttestationPool'. Grandine only checks '!HasCollectedSufficientAttestations'. Teku has a general 'HandleNoAttestationsToAggregate' on default. These reflect different error conditions and cleanup actions.

### B-105: aggregate / collect_attestations

- **Guard**: `TRUE`
- **Clients involved**: prysm
- **Description**: Prysm explicitly loops within 'collect_attestations' by performing 'CollectAndFilterAttestations'. This iterative collection is not explicitly shown in other clients, implying a single-step or implicitly managed collection process.

### B-106: aggregate / combine_and_sign

- **Guard**: `HasNewAttestationsForAggregation AND IsValidatorKeyAvailable AND HasValidSlashingProtection`
- **Clients involved**: prysm, grandine, lodestar, teku
- **Description**: Prysm's state combines combining and signing actions, with guards 'HasNewAttestationsForAggregation' and specific actions like 'PrepareAggregateAndProofForSigning', 'SignAggregateAndProof', and 'SubmitAggregateToValidatorClient'. Grandine separates combining and signing into distinct states. Lodestar combines combining actions, then transitions to a separate signing state. Teku's state description is incomplete.

### B-107: aggregate / publish_aggregate

- **Guard**: `IsAggregateAttestationUnique AND NOT IsAggregateAlreadyPublished`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm's publishing includes the guard 'IsAggregateAttestationUnique' and the action 'SubmitAggregateAndProofToBeaconNode'. Lodestar, under a 'TRUE' guard, performs 'FinalizeAggregationDuties'. Grandine only checks '!IsAggregateAlreadyPublished'. These are different conditions and actions for publishing and finalization.

### B-108: aggregate / publish_aggregate

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine
- **Description**: Prysm, on a default transition, 'ScheduleAttestationRebroadcast'. Grandine, if 'IsAggregateAlreadyPublished', updates metrics. These are different post-publish actions.

### B-109: aggregate / completed

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm, upon completion, performs multiple cleanup actions ('UpdateAggregatorDutyStatus', 'ClearAggregatorAttestationPool', 'FinalizeAggregationDuties', 'ClearAggregatorDuties'). Grandine unsubscribes and restarts the workflow. Lodestar loops back to 'monitor_duties'. These are diverse post-completion behaviors.

### B-110: execute_layer_relation / start_monitoring

- **Guard**: `HasExecutionClientConnected`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm's initial monitoring includes the guard 'HasExecutionClientConnected' and the action 'QueryExecutionClientVersion'. Grandine simply connects. Lodestar uses 'IsExecutionClientHealthy' as a guard, indicating different initial connection and health check strategies.

### B-111: execute_layer_relation / start_monitoring

- **Guard**: `TRUE`
- **Clients involved**: prysm, lodestar
- **Description**: Prysm's default transition is to 'RetryExecutionClientConnection'. Lodestar's similar default transition is guarded by 'HasExecutionClientReportedError' and includes 'HandleExecutionClientDisconnect'. This indicates different error handling and retry triggers.

### B-112: execute_layer_relation / el_connected_idle

- **Guard**: `NOT IsExecutionClientHealthy`
- **Clients involved**: prysm
- **Description**: Prysm explicitly handles 'NOT IsExecutionClientHealthy' by transitioning to 'error_recovery' with 'HandleExecutionClientDisconnect'. Other clients might handle this implicitly or at different states.

### B-113: execute_layer_relation / idle

- **Guard**: `IsExecutionPayloadAvailable`
- **Clients involved**: lodestar, prysm
- **Description**: Lodestar sends the execution payload from its 'idle' state. Prysm has a dedicated 'send_new_payload' state for this, indicating a difference in state granularity.

### B-114: execute_layer_relation / idle

- **Guard**: `IsExecutionClientSyncing`
- **Clients involved**: lodestar, prysm
- **Description**: Lodestar initiates optimistic sync from its 'idle' state. Prysm has optimistic sync handling integrated into its error recovery and payload status states, indicating a different architectural approach.

### B-115: execute_layer_relation / waiting_for_forkchoice_ack

- **Guard**: `IsELForkchoiceConsistent`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm requires 'IsELForkchoiceConsistent' as a guard to confirm the EL forkchoice update. Grandine and Lodestar use a 'TRUE' guard, implying confirmation is always successful or handled implicitly. Lodestar also includes 'UpdateExecutionClientFinalizedBlock', which is unique.

### B-116: execute_layer_relation / waiting_for_forkchoice_ack

- **Guard**: `IsExecutionClientReportedError`
- **Clients involved**: prysm
- **Description**: Prysm explicitly handles 'IsExecutionClientReportedError' by logging and resetting the EL client. This specific error handling is not present in other clients at this stage.

### B-117: execute_layer_relation / waiting_for_forkchoice_ack

- **Guard**: `TRUE`
- **Clients involved**: prysm
- **Description**: Prysm loops within 'waiting_for_forkchoice_ack' by performing 'UpdateELForkchoiceState'. This explicit looping and state update for Acknowledge is not shown in other clients, implying a single-step or implicitly managed process.

### B-118: execute_layer_relation / send_new_payload

- **Guard**: `IsExecutionClientAcceptingNewPayloads`
- **Clients involved**: prysm, grandine
- **Description**: Prysm's payload sending includes the guard 'IsExecutionClientAcceptingNewPayloads' and the action 'QueueExecutionPayloadForValidation'. Grandine uses a 'TRUE' guard and 'ProcessExecutionPayload'. This indicates different conditions and actions for payload submission.

### B-119: execute_layer_relation / send_new_payload

- **Guard**: `TRUE`
- **Clients involved**: prysm, grandine
- **Description**: Prysm includes an error recovery path for 'HandleExecutionPayloadFailure' from its 'send_new_payload' state. This explicit error handling is not present in grandine's equivalent state.

### B-120: execute_layer_relation / waiting_for_payload_status

- **Guard**: `IsExecutionPayloadStatusValid`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm's handling of a valid payload status includes 'MarkBlockAsFullyValidated' and 'ClearProcessedExecutionPayload'. Grandine includes 'ValidateExecutionPayload' and 'UpdateForkChoiceOnExecutionPayloadStatus'. Lodestar only 'ValidateExecutionPayload'. These are different sets of post-validation actions.

### B-121: execute_layer_relation / waiting_for_payload_status

- **Guard**: `IsExecutionClientSyncing`
- **Clients involved**: prysm, grandine, lodestar
- **Description**: Prysm does not have a transition to optimistic sync from this state. Grandine and Lodestar transition to an optimistic sync state if 'IsExecutionClientSyncing', indicating a different flow for optimistic block processing.

### B-122: execute_layer_relation / optimistic_sync

- **Guard**: `IsExecutionClientReadyForPayload`
- **Clients involved**: lodestar, grandine
- **Description**: Lodestar, when disabling optimistic sync, includes 'ProcessQueuedBlocks'. Grandine only performs 'DisableOptimisticSync'. This indicates a difference in actions performed when exiting optimistic sync.

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Iter | A-class | B-class | Logic Diff Rate |
|------|---------|---------|-----------------|
| 1 | 12 | 77 | 0.8652 |
| 2 | 23 | 0 | 1.0000 |
| 3 | 11 | 6 | 1.0000 |
| 4 | 14 | 13 | 0.0963 |
| 5 | 15 | 122 | 0.9143 |
