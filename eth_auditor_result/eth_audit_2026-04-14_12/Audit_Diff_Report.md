# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-14T12:09:48.651920+00:00
**Logic Diff Rate (B-class)**: 0.0878
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] B-class converged at iter 5 (b_class iter 1): stable at 6 (values=[6, 6]).

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **125** differences were identified: **82** A-class (vocabulary/naming, auto-resolved) and **43** B-class (structural logic divergences). **Security assessment**: 17 CRITICAL and 26 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`attestation_generate`** with 27 diffs (5 B-class). The client with the most unique implementation choices is **prysm** (deviating in 14 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 82 |
| B-class (structural logic) diffs | 43 |
| — 🔴 CRITICAL | 17 |
| — 🟠 MAJOR | 26 |
| — 🟡 MINOR | 0 |
| Total diffs | 125 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was verified against source code. Only **verified** diffs appear in the report below.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 43 |
| ⬇️ Downgraded | 0 |
| ❌ Rejected (false positive) | 24 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `attestation_generate` | 22 | 5 | 27 | 84% |
| `block_generate` | 20 | 6 | 26 | 89% |
| `regular_sync` | 18 | 7 | 25 | 89% |
| `aggregate` | 5 | 11 | 16 | 70% |
| `checkpoint_sync` | 9 | 2 | 11 | 94% |
| `execute_layer_relation` | 5 | 6 | 11 | 88% |
| `initial_sync` | 3 | 6 | 9 | 85% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **prysm** | 82 | 43 | 14 | 125 |
| **grandine** | 82 | 43 | 13 | 125 |
| **lodestar** | 82 | 43 | 12 | 125 |
| **teku** | 77 | 33 | 12 | 110 |
| **lighthouse** | 82 | 43 | 11 | 125 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / processing_received_sync_data

- **Guard**: `SyncDataReceivedAndComplete`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Grandine, and Teku utilize a dedicated state named 'processing_received_sync_data' for handling incoming sync data batches. In contrast, Lighthouse and Lodestar integrate this processing as an action (e.g., 'ProcessRangeSyncResponse' or 'ProcessInitialSyncData') within the 'awaiting_response' state's transition to the next state, rather than having a separate state.

### A-2: initial_sync / requesting_sync_data

- **Guard**: `Data Request Conditions`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses a generic 'TRUE' guard for its transition from 'requesting_sync_data' to 'processing_received_sync_data', implying data is expected immediately. Lighthouse, Grandine, Teku, and Lodestar employ more explicit guards such as 'IsDenebActive', 'IsDenebInactive', 'DenebBlobSidecarsRequiredForRange', or 'BatchIsAwaitingDownload' to conditionally request blob sidecars or manage batch downloads. Teku's guard is 'IsDenebActive AND DenebBlobSidecarsRequiredForRange' or 'SyncDataRequestReady'.

### A-3: initial_sync / awaiting_peers

- **Guard**: `Peer Selection Conditions`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Teku applies more stringent guard conditions for selecting a sync peer in its 'awaiting_peers' state, requiring 'PeerHasNoSyncErrors', 'PeerStatusIsConsistentWithOurNode', and 'PeerIsAheadOfOurNode' in addition to 'HasSufficientSyncPeers'. Lighthouse, Grandine, and Lodestar primarily use 'HasSufficientSyncPeers'. Prysm's peer selection is part of its initial 'initialize_sync_process' state.

### A-4: regular_sync / Gossip Message Initial Validation/Dispatch

- **Guard**: `Initial Validity Check`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for initial validity check of a gossip message varies: Prysm and Lodestar use 'Initial Validity Check', Teku uses 'IsGossipMessageWellFormed', while Lighthouse uses a combination of explicit checks like 'IsGossipMessageRateLimited', 'IsGossipMessageDuplicate', etc., and Grandine uses 'GossipMessageIsNovel' or 'GossipBlockIsValidForInitialCheck' depending on message type.

### A-5: regular_sync / Gossip Message Initial Validation/Dispatch

- **Guard**: `Duplicate Message Check`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for checking duplicate gossip messages varies: Prysm and Lodestar use 'Duplicate Message Check', Lighthouse uses 'IsGossipMessageDuplicate', Grandine uses 'GossipMessageIsDuplicate', and Teku uses 'IsGossipBlockAlreadyKnownOrProcessing' (for blocks) or implicitly handles duplicates.

### A-6: regular_sync / Gossip Message Initial Validation/Dispatch

- **Guard**: `Future Message Check`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for identifying future gossip messages varies: Prysm and Lodestar use 'Future Message Check', Lighthouse uses 'IsGossipBlockFuture' and 'IsGossipBlobSidecarFuture', Grandine uses 'GossipMessageIsFromFutureSlot' (for blocks and blobs), and Teku uses 'GossipBlockIsTooFarAhead'.

### A-7: regular_sync / Block Pre-Validation

- **Guard**: `Missing Parent Block Check`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for detecting a missing parent block varies: Prysm and Lodestar use 'Unknown Parent Block Check', Lighthouse and Grandine use 'IsBlockParentMissing', and Teku uses 'GossipBlockHasUnknownParent'.

### A-8: regular_sync / Block Pre-Validation

- **Guard**: `Block Requires Blob Sidecars Check`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for checking if a block requires blob sidecars varies: Prysm and Lodestar use 'Block Requires Blob Sidecars Check', Lighthouse and Grandine use 'BlockRequiresBlobSidecars', and Teku uses 'BlockRequiresBlobSidecars AND !BlobsAreAvailableForBlock'.

### A-9: regular_sync / Block Parent/Blob Lookup

- **Guard**: `Parent Block Lookup Failure`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for a failed or timed-out parent block lookup varies: Prysm and Grandine use 'ParentBlockLookupTimedOut', Lighthouse uses 'IsBlockLookupRequestStalled', and Lodestar uses 'MaxLookupAttemptsReached' or 'LookupAlreadyInProgress'. Teku uses 'IsParentBlockMissing' which triggers a request but doesn't explicitly show a lookup timeout guard in this state.

### A-10: regular_sync / Block Parent/Blob Lookup

- **Guard**: `Blob Sidecars Available`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for checking if all blob sidecars are available varies: Prysm and Lodestar use 'AllBlobSidecarsAreAvailable', Lighthouse uses 'LookupBlobsReceived', and Grandine uses 'BlockHasAllBlobSidecars'. Teku's 'BlockRequiresBlobSidecars AND !BlobsAreAvailableForBlock' implies the inverse. 

### A-11: regular_sync / Block Import/Full Validation

- **Guard**: `Successful Block Import`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for a successful block import varies: Prysm and Lodestar use 'Block Import Success Guard', Lighthouse and Grandine use 'IsBlockImportedSuccessfully', and Teku uses a general TRUE condition after processing all block operations.

### A-12: regular_sync / Block Import/Full Validation

- **Guard**: `Failed Block Import`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for a failed block import varies: Prysm uses 'BlockImportFailedInvalid' and 'BlockFailsStateTransition', Lighthouse uses 'OptimisticHeadIsInvalid', 'IsBlockInvalid', 'IsBlockTemporarilyInvalid', Grandine uses 'BlockImportFailed', and Lodestar uses 'PayloadStatusIsInvalid', 'BlockImportResultIsFailedExecutionPayloadExecution', 'BlockImportFailedInvalid', or 'BlockImportResultIsFailedWeakSubjectivity'. Teku does not show an explicit failure guard, implying that if processing fails, it falls through to initial_gossip_listening.

### A-13: regular_sync / Fork Choice Update

- **Guard**: `Chain Reorganization Detected`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for detecting a chain reorganization varies: Prysm uses 'ChainReorganizationDetected', while Lighthouse, Grandine, Teku, and Lodestar use 'ChainReorgDetected'.

### A-14: regular_sync / Fork Choice Update

- **Guard**: `Notify Execution Client of Fork Choice Update`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action for notifying the execution client of a fork choice update varies: Prysm, Lighthouse, and Teku use 'NotifyExecutionClientOfForkChoiceUpdate' or 'NotifyExecutionClientOfForkchoiceUpdate', while Lodestar uses 'NotifyELOfNewHead' or 'SendForkchoiceUpdated'. Grandine implicitly handles this within block processing or fork choice updates.

### A-15: regular_sync / Attestation Gossip Processing

- **Guard**: `Attestation Validity Check`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for checking attestation validity varies: Prysm and Lodestar use 'GossipAttestationIsValid', Lighthouse uses 'AttestationIsValid', Grandine uses 'AttestationIsValidForGossip', and Teku uses 'IsGossipAttestationNew AND IsGossipAttestationValid'.

### A-16: regular_sync / Attestation Validation/Buffering

- **Guard**: `Add Attestation to Pool`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action for adding an attestation to a pool varies: Prysm uses 'AddAttestationToNaivePool', Lighthouse uses 'AddAttestationToOpPool', and Grandine and Lodestar use 'AddAttestationToPool'. Teku queues attestations for processing.

### A-17: regular_sync / Aggregate Attestation Gossip Processing

- **Guard**: `Aggregate Attestation Validity Check`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for checking aggregate attestation validity varies: Prysm uses 'GossipAttestationIsValid', Lighthouse, Grandine, and Lodestar use 'AggregateIsValid', and Teku uses 'IsAggregateAttestationUnique AND IsGossipAttestationValid'.

### A-18: regular_sync / Sync Committee Message Gossip Processing

- **Guard**: `Sync Committee Message Validity Check`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for checking sync committee message validity varies: Prysm and Lodestar use 'SyncCommitteeMessageIsValid', Lighthouse uses 'SyncCommitteeSignatureIsValid' (indirect), Grandine uses 'SyncCommitteeMessageIsTimely', and Teku uses 'SyncCommitteeMessageIsTimely AND SyncCommitteeSignatureIsValid'.

### A-19: regular_sync / Blob Sidecar Gossip Processing

- **Guard**: `Blob Sidecar Validity Check`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for checking blob sidecar validity varies: Prysm, Lighthouse, Grandine, and Lodestar use 'BlobSidecarIsValid', while Teku uses 'BlobSidecarIsComplete AND BlobSidecarIsValid AND !BlobSidecarIsAlreadyKnown'.

### A-20: regular_sync / Blob Sidecar Validation/Buffering

- **Guard**: `Buffer/Cache Blob Sidecar`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action for buffering or caching a blob sidecar varies: Prysm, Lighthouse, and Grandine use 'BufferBlobSidecar', while Lodestar uses 'CacheBlobSidecar'. Teku handles via 'HandleGossipBlobSidecar' and 'QueueOrphanedBlobSidecar'.

### A-21: regular_sync / Falling Back to Range Sync

- **Guard**: `Condition for Fallback`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for initiating a fallback to range sync varies: Prysm uses 'IsNodeBehindNetworkHead' or 'OptimisticHeadIsTooDeep', Lighthouse uses 'HeadSlotLagExceedsThreshold', Grandine and Lodestar use 'ShouldFallBackToRangeSync', and Teku uses 'IsNodeTooFarBehind'.

### A-22: checkpoint_sync / checkpoint_sync.start

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'checkpoint_sync.start' and 'checkpoint_sync.check_existing_origin' as initial states for setup and checking existing sync status. Lighthouse uses 'checkpoint_sync.initialize', Teku uses 'checkpoint_sync.initializing', and Lodestar uses 'checkpoint_sync.fetch_checkpoint' as its initial entry point. Grandine implicitly starts with 'fetching_checkpoint'.

### A-23: checkpoint_sync / checkpoint_sync.fetch_anchor

- **Guard**: `CheckpointFetchSuccessful`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for successful checkpoint fetching varies slightly in naming: Prysm and Teku use 'CheckpointFetchSuccessful', while Lighthouse and Lodestar use 'IsCheckpointFetchSuccessful'.

### A-24: checkpoint_sync / checkpoint_sync.fetch_checkpoint

- **Guard**: `IsCheckpointFetchSuccessful`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions performed immediately after successful checkpoint fetching vary. Prysm directly 'VerifyCheckpoint'. Lighthouse performs 'FetchCheckpointFromPeer', 'ReportCheckpointSyncProgress', 'SetTrustedCheckpoint'. Grandine performs 'FetchCheckpointFromPeer', 'FetchCheckpointBlock'. Teku performs 'FetchCheckpointBlockAndState'. Lodestar performs 'VerifyCheckpoint', 'ValidateCheckpointBlock', 'ValidateCheckpointStateContent'.

### A-25: checkpoint_sync / checkpoint_sync.validate_anchor

- **Guard**: `WeakSubjectivityCheckPassed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions performed after a successful weak subjectivity check vary. Prysm initializes anchor/forkchoice. Lighthouse, Teku, and Lodestar explicitly perform multiple validation/application steps like 'ValidateCheckpointStateContent', 'ValidateCheckpointSignature', 'ApplyWeakSubjectivityCheck', 'SetWeakSubjectivityCheckpoint' (Teku) or 'ValidateCheckpointAgainstWS' (Lodestar). Grandine also initializes anchor/forkchoice.

### A-26: checkpoint_sync / checkpoint_sync.initialize_chain

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm directly transitions to forward sync with 'StartRangeSync'. Lighthouse performs 'InitializeChainState', 'InitializeForkChoiceFromCheckpoint', 'PersistAnchorState', 'UpdateForkchoiceState', 'CommitState'. Grandine performs 'InitializeSyncState', 'InitializeForkChoiceFromCheckpoint', 'PersistAnchorState'. Teku performs a similar set of initialization actions and 'StartRangeSync'. Lodestar performs 'PersistAnchorState', 'InitializeForkChoiceFromCheckpoint', 'SetCheckpointSyncAnchor'.

### A-27: checkpoint_sync / checkpoint_sync.sync_forward

- **Guard**: `IsRangeSyncInProgress`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions during forward sync progress vary. Prysm performs 'RequestBlocksForRangeSync', 'UpdateCheckpointSyncProgress', 'ProcessRangeSyncResponse'. Lighthouse adds 'TrackRangeSyncRequest', 'UpdateSyncProgressMetrics'. Grandine uses 'LogSyncProgress'. Lodestar uses 'UpdateSyncProgress'. Teku primarily focuses on 'ProcessRangeSyncResponse'.

### A-28: checkpoint_sync / checkpoint_sync.backfill_in_progress

- **Guard**: `BackfillSyncIsInProgress`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions during backfill progress vary significantly. Prysm performs 'ProcessBackfillBatchResponse', 'ReportBackfillProgress', 'RequestBlocksForBackfill'. Lighthouse adds 'BackfillHistoricalBlocks', 'ProcessBlobSidecars', 'PersistBackfillBlocks', 'UpdateHistoricalSyncProgress'. Grandine and Lodestar have more granular actions including explicit persistence, peer management, and blob sidecar handling.

### A-29: checkpoint_sync / checkpoint_sync.complete

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions upon sync completion vary. Prysm, Teku, Lighthouse notify completion and transition to regular sync. Lighthouse additionally performs 'MarkCheckpointSyncComplete', 'EmitSyncCompleteEvent', and 'FinalizeSyncAndSwitchToGossip'. Grandine and Lodestar have simpler completion actions, often just notifying and stopping backfill.

### A-30: checkpoint_sync / checkpoint_sync.stalled

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Naming of stalled/failed states differs. Prysm has 'stalled' and 'failed'. Lighthouse and Teku use a single 'fail' or 'failed' state. Grandine has 'checkpoint_failed', 'failed_to_sync_forward', 'backfill_failed'. Lodestar has 'failed'.

### A-31: attestation_generate / attestation_generate.initializing / attestation_generate.initialize / attestation_generate.idle / attestation_generate.awaiting_slot / attestation_generate.check_duty

- **Guard**: `IsNodeShuttingDown`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'IsNodeShuttingDown' as a guard to finalize, while other clients implicitly or explicitly start with duty checks. Teku uses 'AttesterDutyAssigned' to transition from 'awaiting_slot'.

### A-32: attestation_generate / attestation_generate.initializing / attestation_generate.initialize / attestation_generate.idle / attestation_generate.awaiting_slot / attestation_generate.check_duty

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action 'UpdateValidatorAttestationDutyStatus' (Prysm, Lighthouse, Teku) is used for initial duty status updates, while Lodestar uses 'RecordDutyMetrics' (only on no duty).

### A-33: attestation_generate / attestation_generate.evaluating_duties_result / attestation_generate.check_duties / attestation_generate.fetching_duties / attestation_generate.check_duty

- **Guard**: `AttesterDutyAssigned`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for checking if an attester duty is assigned vary: 'AttesterDutyAssigned' (Prysm, Teku, Lodestar), 'HasAttesterDuties' (Lighthouse), and 'ValidatorHasAttesterDuty' (Grandine). Canonical name: 'AttesterDutyAssigned'.

### A-34: attestation_generate / attestation_generate.evaluating_duties_result / attestation_generate.check_duties / attestation_generate.fetching_duties / attestation_generate.check_duty

- **Guard**: `NoAttesterDutiesForSlot`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for detecting missing attester duties vary: 'NoAttesterDutiesForSlot' (Prysm), 'AttestationDutyIsMissing' (Grandine), and '!AttesterDutyAssigned' (Lodestar). Lighthouse uses a 'TRUE' guard after 'HasAttesterDuties' is false. Canonical name: 'AttestationDutyIsMissing'.

### A-35: attestation_generate / attestation_generate.check_duties

- **Guard**: `HasAttesterDuties`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse performs 'ScheduleAttestationDuty' as an action after checking for duties, a specific action not explicitly seen in other clients at this stage.

### A-36: attestation_generate / attestation_generate.waiting_for_production_time / attestation_generate.wait_for_production_time / attestation_generate.waiting_for_production_time / attestation_generate.waiting_one_third / attestation_generate.wait_for_slot_fraction

- **Guard**: `IsAttestationProductionTime`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for detecting attestation production time vary: 'IsAttestationProductionTime' (Prysm, Lighthouse) vs 'AttestationProductionTimeReached' (Grandine, Lodestar). Teku uses a 'WaitForAttestationProductionTime' action without an explicit guard. Canonical name: 'AttestationProductionTimeReached'.

### A-37: attestation_generate / attestation_generate.waiting_for_production_time / attestation_generate.wait_for_production_time / attestation_generate.waiting_for_production_time / attestation_generate.waiting_one_third / attestation_generate.wait_for_slot_fraction

- **Guard**: `IsAttestationProductionTimeExpired`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for detecting expired attestation production time vary: 'IsAttestationProductionTimeExpired' (Prysm) vs 'IsPastAttestationProductionTime' (Lodestar). Canonical name: 'IsPastAttestationProductionTime'.

### A-38: attestation_generate / attestation_generate.waiting_for_production_time / attestation_generate.wait_for_production_time

- **Guard**: `IsAttestationProductionTime`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'PrepareAttestationProduction' as an action when production time is reached, while Lighthouse uses 'ScheduleAttestationProduction'. Canonical name: 'PrepareAttestationProduction'.

### A-39: attestation_generate / attestation_generate.waiting_for_production_time / attestation_generate.wait_for_production_time / attestation_generate.waiting_one_third / attestation_generate.wait_for_slot_fraction

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for waiting for the attestation production time vary: 'WaitForAttestationProductionTime' (Prysm, Lighthouse, Teku) vs 'WaitForSlotFraction' (Lodestar). Canonical name: 'WaitForAttestationProductionTime'.

### A-40: attestation_generate / attestation_generate.preparing_attestation_data / attestation_generate.retrieve_attestation_data / attestation_generate.fetching_attestation_data / attestation_generate.fetching_data / attestation_generate.fetch_attestation_data

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for requesting attestation data from the beacon node vary: 'RequestAttestationDataFromBeaconNode' (Prysm, Lighthouse, Lodestar), 'FetchAttestationData' (Grandine, as a transition action), and 'QueryBeaconNodeForAttestationData' (Teku). Canonical name: 'RequestAttestationDataFromBeaconNode'.

### A-41: attestation_generate / attestation_generate.evaluating_attestation_data / attestation_generate.fetching_attestation_data / attestation_generate.fetch_attestation_data

- **Guard**: `AttestationDataIsAvailable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for checking attestation data availability vary: 'AttestationDataIsAvailable' (Prysm, Grandine) vs 'BeaconNodeProvidesValidAttestationData' (Lodestar). Canonical name: 'AttestationDataIsAvailable'.

### A-42: attestation_generate / attestation_generate.evaluating_attestation_data / attestation_generate.fetching_attestation_data / attestation_generate.fetch_attestation_data

- **Guard**: `BeaconNodeAttestationDataFailed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for attestation data fetching failures vary: 'BeaconNodeAttestationDataFailed' (Prysm, Grandine, Lodestar) and 'AttestationDataFetchTimedOut' (Grandine). Canonical name: 'BeaconNodeAttestationDataFailed'.

### A-43: attestation_generate / attestation_generate.process_retrieved_data / attestation_generate.attestation_data_available / attestation_generate.compute_subnet_assignment

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for computing the attestation subnet vary: 'ComputeAttestationSubnet' (Lighthouse, Lodestar) vs 'DetermineAttestationSubnet' (Grandine). Canonical name: 'ComputeAttestationSubnet'.

### A-44: attestation_generate / attestation_generate.process_retrieved_data / attestation_generate.attestation_data_available / attestation_generate.awaiting_slot / attestation_generate.compute_subnet_assignment

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for subscribing to the attestation subnet vary: 'SubscribeToAttestationSubnet' (Lighthouse, Grandine, Lodestar) vs 'SubscribeToSubnet' (Teku). Canonical name: 'SubscribeToAttestationSubnet'. Teku subscribes much earlier in the workflow.

### A-45: attestation_generate / attestation_generate.subscribing_subnet / attestation_generate.compute_subnet_assignment

- **Guard**: `AttestationSubnetIsJoined`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for confirming subnet join status vary: 'AttestationSubnetIsJoined' (Grandine) vs 'IsAttestationSubnetAssigned' (Lodestar). Canonical name: 'AttestationSubnetIsJoined'.

### A-46: attestation_generate / attestation_generate.evaluating_attestation_data / attestation_generate.construct_attestation / attestation_generate.preparing_attestation / attestation_generate.creating_attestation / attestation_generate.construct_attestation

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for computing attestation data vary: 'ComputeAttestationData' (Prysm, Lighthouse) vs 'BuildAttestationData' (Lodestar). Canonical name: 'ComputeAttestationData'.

### A-47: attestation_generate / attestation_generate.preparing_attestation / attestation_generate.creating_attestation / attestation_generate.construct_attestation

- **Guard**: `IsElectraForkActive`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for checking if the Electra fork is active vary: 'IsElectraForkActive' (Grandine) vs 'IsPostElectraAttestation' (Teku, Lodestar). Canonical name: 'IsElectraForkActive'.

### A-48: attestation_generate / attestation_generate.checking_slashing_protection / attestation_generate.check_slashing_protection / attestation_generate.checking_slashing / attestation_generate.checking_slashing / attestation_generate.check_slashing_protection

- **Guard**: `IsAttestationSlashingSafe`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for checking if an attestation is slashing-safe vary: 'IsAttestationSlashingSafe' (Prysm), 'AttestationIsNotSlashable' (Lighthouse, Teku, Lodestar), and 'SlashingProtectionCheckPassed' (Grandine). Canonical name: 'AttestationIsNotSlashable'.

### A-49: attestation_generate / attestation_generate.checking_slashing / attestation_generate.check_slashing_protection

- **Guard**: `SlashingProtectionCheckPassed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for performing slashing protection checks vary: 'CheckSlashingProtectionForAttestation' (Grandine, Lodestar) vs 'ValidateAttestationSlashingProtection' (Teku). Canonical name: 'CheckSlashingProtectionForAttestation'.

### A-50: attestation_generate / attestation_generate.signing_attestation / attestation_generate.sign_attestation / attestation_generate.signing / attestation_generate.sign_attestation

- **Guard**: `IsValidatorKeyAvailable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for checking validator key availability vary: 'IsValidatorKeyAvailable' (Prysm, Lighthouse) vs 'ValidatorKeyIsLoaded' (Teku). Lodestar uses 'AttestationSignatureIsValid' as a post-signing success guard. Canonical name: 'IsValidatorKeyAvailable'.

### A-51: attestation_generate / attestation_generate.signing_attestation / attestation_generate.sign_attestation / attestation_generate.signing / attestation_generate.sign_attestation

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for recording slashing protection after signing vary: 'CheckAndInsertAttestationSlashingProtection' (Prysm), 'RecordAttestationForSlashingProtection' (Lighthouse, Lodestar), 'PersistAttestationToSlashingDB' (Grandine), 'RecordSlashingProtectionAttestation' (Teku), 'UpdateSlashingProtectionDB' (Lodestar). Canonical name: 'RecordAttestationForSlashingProtection'.

### A-52: attestation_generate / attestation_generate.publishing_attestation / attestation_generate.publish_attestation / attestation_generate.publishing / attestation_generate.publish_attestation

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for publishing the attestation vary: 'PublishAttestation' (Prysm, Grandine, Teku) vs 'PublishAttestationToSubnet' (Lighthouse, Lodestar). Canonical name: 'PublishAttestationToSubnet' (more specific).

### A-53: block_generate / block_generate.initial_duty_fetch

- **Guard**: `ValidatorHasProposerDuty`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action for fetching proposer duties varies: Prysm and Lodestar use 'FetchValidatorDuties', while Lighthouse and Grandine use 'FetchProposerDuties'. Teku uses 'FetchProposerDuties' within a guard. The canonical name should be 'FetchProposerDuties' for its specificity.

### A-54: block_generate / block_generate.await_duties

- **Guard**: `HasProposerDuties`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions related to updating proposer duty status vary: Prysm and Teku use 'MonitorBlockProposalProgress', while Lighthouse, Grandine, and Lodestar use 'UpdateProposerDutyStatus'. The canonical name should be 'UpdateProposerDutyStatus' as it more directly describes a state change.

### A-55: block_generate / block_generate.prepare_payload_attributes

- **Guard**: `BlockProposalPreparationTimeRemaining`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for payload attributes readiness vary: Prysm uses 'BlockProposalPreparationTimeRemaining', Teku uses 'ExecutionEngineReadyForPayloadAttributes', Grandine uses 'ExecutionPayloadAttributesAreAvailable', and Lighthouse/Lodestar use 'IsBlockProductionTime'. The canonical name should be 'ExecutionEngineReadyForPayloadAttributes' to indicate the execution layer's readiness.

### A-56: block_generate / block_generate.select_payload_source

- **Guard**: `IsBuilderApiEnabled`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for checking builder API enablement vary: Prysm, Grandine, and Teku use 'IsBuilderApiEnabled', while Lighthouse and Lodestar use 'ShouldUseExternalBuilder'. The canonical name should be 'IsBuilderApiEnabled'.

### A-57: block_generate / block_generate.request_builder_bid

- **Guard**: `BuilderApiRequestTimedOut`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for builder bid timeout vary: Prysm, Lighthouse, Grandine, and Teku use 'BuilderApiRequestTimedOut', while Lodestar uses 'BuilderBidRequestTimedOut'. The canonical name should be 'BuilderApiRequestTimedOut'.

### A-58: block_generate / block_generate.await_builder_header

- **Guard**: `BuilderApiRequestTimedOut`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for falling back to local payload production vary: Prysm, Lighthouse, Grandine, and Teku use 'FallbackToLocalPayload', while Lodestar uses 'FallbackToLocalBlockProduction'. The canonical name should be 'FallbackToLocalPayload'.

### A-59: block_generate / block_generate.await_local_payload

- **Guard**: `ExecutionPayloadIsReady`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for local payload readiness vary: Prysm, Lighthouse, and Grandine use 'ExecutionPayloadIsReady', Teku uses 'LocalPayloadIsReady', and Lodestar uses 'ExecutionPayloadReady'. The canonical name should be 'ExecutionPayloadIsReady'.

### A-60: block_generate / block_generate.await_full_builder_payload

- **Guard**: `BuilderPayloadIsReceivedAndValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for builder payload readiness vary: Prysm uses 'BuilderPayloadIsReceivedAndValid', Lighthouse uses 'IsBuilderPayloadValid', Grandine uses 'FullBuilderPayloadIsAvailable', Teku uses 'ExecutionPayloadIsReady', and Lodestar uses 'BuilderBlockReady'. The canonical name should be 'BuilderPayloadIsReceivedAndValid'.

### A-61: block_generate / block_generate.assemble_block_body

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for including graffiti vary: Prysm and Grandine use 'IncludeGraffitiInBlock', while Lighthouse and Lodestar use 'SetGraffitiInBlock'. The canonical name should be 'SetGraffitiInBlock'.

### A-62: block_generate / block_generate.assemble_block_body

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for including deposit operations vary: Prysm uses 'IncludeDepositOperations', while Grandine and Lodestar use 'IncludeDepositsInBlock'. The canonical name should be 'IncludeDepositsInBlock'.

### A-63: block_generate / block_generate.assemble_block_body

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for including execution payload vary: Prysm uses 'IncludeExecutionRequestsInBlock', while Grandine and Lodestar use 'IncludeExecutionPayloadInBlock'. The canonical name should be 'IncludeExecutionPayloadInBlock'.

### A-64: block_generate / block_generate.add_kzg_commitments

- **Guard**: `BlockRequiresBlobSidecars`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for generating KZG commitments vary: Prysm and Lighthouse use 'GenerateKzgCommitments', while Grandine and Lodestar use 'ComputeKzgCommitmentsForBlobs'. The canonical name should be 'ComputeKzgCommitmentsForBlobs'.

### A-65: block_generate / block_generate.add_kzg_commitments

- **Guard**: `BlockRequiresBlobSidecars`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for checking if a block requires blob sidecars vary: Prysm uses 'BlockRequiresBlobSidecars', while Grandine uses 'HasKzgCommitments'. The canonical name should be 'BlockRequiresBlobSidecars'.

### A-66: block_generate / block_generate.slashing_protection_check

- **Guard**: `BlockIsNotSlashable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for slashing protection check passing vary: Prysm and Grandine use 'BlockIsNotSlashable', Teku uses 'SlashingProtectionCheckPassed', and Lodestar uses 'IsBlockSlashingSafe'. The canonical name should be 'SlashingProtectionCheckPassed'.

### A-67: block_generate / block_generate.slashing_protection_check

- **Guard**: `HasAlreadyProposedBlock`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for detecting an already proposed block vary: Prysm and Teku use 'HasAlreadyProposedBlock', while Grandine uses 'BlockIsSlashable'. The canonical name should be 'HasAlreadyProposedBlock'.

### A-68: block_generate / block_generate.sign_block

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for signing the beacon block vary: Prysm, Lighthouse, Grandine, and Lodestar use 'SignBeaconBlock', while Teku uses 'SignBlockWithSlashingProtection'. The canonical name should be 'SignBeaconBlock'.

### A-69: block_generate / block_generate.publish_block

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for publishing the block vary: Prysm uses 'PublishBeaconBlock', while Lighthouse, Grandine, Teku, and Lodestar use 'PublishBlock'. The canonical name should be 'PublishBlock'.

### A-70: block_generate / block_generate.publish_block

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for recording produced blocks vary: Prysm uses 'ProcessLocallyProducedBlock', while Lighthouse, Grandine, and Lodestar use 'RecordProducedBlock'. The canonical name should be 'RecordProducedBlock'.

### A-71: block_generate / block_generate.duty_complete

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: States for duty completion vary: Prysm uses 'duty_complete', Lighthouse uses 'complete', Grandine uses 'duty_completed', and Lodestar uses 'completing_duty'. The canonical name should be 'duty_completed'.

### A-72: block_generate / block_generate.duty_skipped

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: States for duty failure/skipping vary: Prysm uses 'duty_skipped' and 'duty_failed', while Grandine and Teku use 'duty_missed'. Lighthouse and Lodestar handle failures by transitioning to their 'complete' state with specific actions. The canonical name should be 'duty_missed'.

### A-73: aggregate / initializing_or_idle

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, lodestar
- **Rename directive**: Lighthouse uses 'fetch_duties' and Grandine uses 'fetching_duties' as dedicated states for fetching aggregator duties. Prysm and Lodestar integrate duty fetching and monitoring into their 'initializing_or_idle' state, utilizing actions like 'MonitorAggregatorDuties' and 'FetchAggregatorDuties'.

### A-74: aggregate / generating_selection_proof

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, lodestar
- **Rename directive**: Prysm and Grandine separate selection proof generation ('generating_selection_proof') from its validation ('selection_proof_valid'). Lighthouse uses 'selection_proof_valid' to cover both computation and validation. Lodestar uses 'generating_selection_proof' for computation and 'validating_selection_proof' for validation.

### A-75: aggregate / subscribing_to_aggregator_subnet

- **Guard**: `AttestationSubnetIsSubscribed`
- **Clients involved**: prysm, lighthouse, grandine, lodestar
- **Rename directive**: Prysm uses 'checking_subnet_subscription' and Lodestar uses 'verifying_subnet_subscription' as explicit states to confirm subnet subscription. Lighthouse and Grandine handle subscription verification implicitly within or immediately after their 'subscribing_to_aggregator_subnet' state, without a separate named verification state.

### A-76: aggregate / preparing_aggregate

- **Guard**: `EnoughAttestationsForAggregation`
- **Clients involved**: prysm, lighthouse, grandine, lodestar
- **Rename directive**: Lighthouse explicitly uses 'CombineBLSSignatures' and Lodestar uses 'CombineAttestationSignatures' to combine individual attestations' signatures. Prysm and Grandine use 'PrepareAggregateAndProof', which implicitly includes signature combination, but do not list a separate explicit action for it.

### A-77: aggregate / signing_aggregate

- **Guard**: `IsAggregateSlashingProtected`
- **Clients involved**: prysm, lighthouse, grandine, lodestar
- **Rename directive**: Prysm and Lighthouse use 'RecordAggregateAndProofSlashingProtection' to update slashing protection after signing. Lodestar uses 'UpdateSlashingProtection'. Grandine only lists 'SignAggregateAndProof', implying slashing protection updates are integrated within the signing action or handled elsewhere without an explicit, separate action.

### A-78: execute_layer_relation / el_client.operational_status

- **Guard**: `IsELClientOperatingNormally`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine uses 'IsELClientOperatingNormally' for checking the execution layer client's operational status, while Prysm, Teku, and Lighthouse use 'ExecutionEngineIsHealthy'. Lodestar uses a generic 'TRUE' guard with a health monitoring action.

### A-79: execute_layer_relation / el_client.initialization

- **Guard**: `ExecutionEngineConnected`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine uses 'ConnectToExecutionClient' for establishing the EL client connection, while Prysm and Teku use 'EstablishExecutionClientConnection'. Lighthouse and Lodestar do not explicitly list this action in their initial connection state.

### A-80: execute_layer_relation / execute_layer_relation.negotiating_api_version

- **Guard**: `EngineApiVersionsAreCompatible`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Teku explicitly uses both 'NegotiateEngineApiVersion' and 'ExchangeEngineCapabilities' during API version negotiation. Prysm only explicitly lists 'NegotiateEngineApiVersion'. Grandine uses 'GenerateJwtToken' as part of initialization, and Lighthouse and Lodestar do not explicitly detail API version negotiation actions in their LSGs.

### A-81: execute_layer_relation / execute_layer_relation.el_syncing

- **Guard**: `NOT IsExecutionLayerSyncing`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lodestar uses 'NOT IsExecutionLayerSyncing' to determine if the EL has synced and can exit optimistic mode, whereas Prysm and Teku use 'ExecutionEngineIsSynced'. Lighthouse and Grandine primarily use 'OptimisticSyncDepthExceedsLimit' as an exit condition to an error state.

### A-82: execute_layer_relation / exec_layer.invalidating_blocks

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'RevertToBlock' for rolling back the chain during invalidation, while Lighthouse uses 'RollbackForkChoiceToValidHead'. Grandine, Teku, and Lodestar use 'RollbackForkChoiceHead'. All achieve a similar rollback effect.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (17)

#### B-1: initial_sync / post_import_processing

- **Guard**: `FinalizedCheckpointChanged`
- **Deviating client(s)**: prysm, lighthouse, grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm transitions to a dedicated 'finalization_processing' state on 'FinalizedCheckpointChanged' from 'post_import_processing'. Lodestar handles it as a self-loop within 'post_import_processing'. Teku responds by 'AbandonSyncAndRestartFromNewCheckpoint' from 'updating_sync_progress'. Grandine transitions to 'reorg_detected' from 'importing_blocks'. Lighthouse's 'awaiting_response' state also has a 'FinalizedCheckpointChanged' guard leading to 'AbandonSyncAndRestartFromNewCheckpoint' and 'error_handling_and_recovery'.
- **⚠️ Security Note**: Divergent strategies for handling 'FinalizedCheckpointChanged' during initial sync could lead to different behaviors in response to reorgs or malicious finality. Abandoning and restarting might be safer but slower. Dedicated processing or reorg detection might allow for more nuanced recovery. An attacker could potentially exploit differing reorg handling to keep a client out of sync or on a non-canonical chain if the recovery logic is flawed or too aggressive/passive.
- **Evidence**:
  - prysm: `beacon-chain/sync/initialsync/block_importer.go` → `postImportActions` L[1, 1]
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `SyncManager::handle_finalized_checkpoint_change` L[1, 100]
  - grandine: `p2p/src/block_sync_service.rs` → `BlockSyncService::handle_fork_choice_update` L[1000, 1050]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/DefaultSyncService.java` → `onFinalizedCheckpointChanged` L[68, 71]
  - lodestar: `packages/beacon-node/src/chain/beaconChain.ts` → `BeaconChain.onFinalizedCheckpointChanged` L[]

#### B-2: regular_sync / Gossip Message Initial Validation/Dispatch

- **Guard**: `Equivocating Block Detected`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar, Grandine, and Teku do not show explicit guards ('EquivocatingBlockDetected', 'GossipBlockIsEquivocation') and actions ('ValidateGossipBlockEquivocation', 'RecordEquivocation') for early detection of equivocating blocks during initial gossip block processing. Prysm and Lighthouse include such explicit checks.
- **⚠️ Security Note**: A client that does not explicitly detect and reject equivocating blocks early might process invalid blocks further, potentially wasting resources or even propagating invalid chain states. While equivocation is usually caught by slashing protection later, an early rejection prevents unnecessary processing and potential attack vectors if consensus rules were to diverge on equivocation detection timing.

#### B-3: regular_sync / Block Import/Full Validation

- **Guard**: `Monolithic Block Operations Processing`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku executes a comprehensive set of processing actions (`ProcessSyncAggregate`, `ProcessAttesterSlashings`, `ProcessAttestationsInBlock`, `ProcessDeposits`, `ProcessVoluntaryExits`, `ProcessBlsToExecutionChanges`, `ProcessWithdrawals`, `ProcessConsolidationRequests`, `ProcessExecutionRequests`) immediately after `ImportBlock`. In contrast, Prysm, Lighthouse, Grandine, and Lodestar either encapsulate these within the `ImportBlock` action or handle them as part of subsequent fork choice updates or separate processing flows.
- **⚠️ Security Note**: Consolidating all block-related operations into a single state transition point could introduce a single point of failure or performance bottleneck. If any sub-operation fails or is slow, it could stall block processing, impacting client responsiveness and potentially consensus participation.

#### B-4: checkpoint_sync / checkpoint_sync.verifying_checkpoint

- **Guard**: `WeakSubjectivityCheckFailed`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku responds to a 'WeakSubjectivityCheckFailed' by executing 'NotifyWeakSubjectivityViolation' and 'HaltNodeOnCriticalError'. Other clients (Prysm, Lighthouse, Grandine, Lodestar) report the failure, log errors, and/or notify but do not halt the entire node.
- **⚠️ Security Note**: Halting the node on a WS check failure is a strong security measure, preventing operation with potentially invalid state. This protects against consensus splits or attacks, but also makes the client more susceptible to availability issues if the WS check is overly sensitive or based on a faulty trusted source. Other clients might allow for manual recovery or different fallback mechanisms without a full halt, offering more operational flexibility but potentially higher risk if the divergence is critical.
- **Evidence**:
  - prysm: `beacon-chain/sync/checkpoint/weak-subjectivity.go` → `ComputeWeakSubjectivityCheckpoint` L[20, 32]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `check_block_against_weak_subjectivity_checkpoint` L[4087, 4142]
  - grandine: `fork_choice_control/src/storage.rs` → `load_state_and_blocks_from_checkpoint` L[822, 869]
  - teku: `services/beaconchain/src/main/java/tech/pegasys/teku/services/beaconchain/WeakSubjectivityInitializer.java` → `validateAnchorIsWithinWeakSubjectivityPeriod` L[170, 175]
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `checkIfCheckpointSyncedAndValidate` L[503, 544]

#### B-5: attestation_generate / attestation_generate.checking_validator_active

- **Guard**: `IsValidatorActiveInEpoch`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm explicitly checks if the validator is active in the current epoch ('IsValidatorActiveInEpoch') before proceeding to wait for attestation production time. Lighthouse, Grandine, Teku, and Lodestar do not show an explicit state or guard for this check at this specific point in their workflows.
- **⚠️ Security Note**: While not directly leading to slashing, an inactive validator attempting to attest would produce an invalid attestation. Prysm's explicit early check conserves resources and avoids unnecessary processing for validators that are not active. Other clients might rely on later validation or the beacon node not assigning duties to inactive validators, potentially leading to more processing for invalid attestations.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `checkValidatorActiveStatus` L[260, 270]

#### B-6: attestation_generate / attestation_generate.checking_optimistic_head

- **Guard**: `AttestationHeadIsNotOptimistic`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Lodestar explicitly check if the attestation head is optimistic ('AttestationHeadIsNotOptimistic' or equivalent) and skip attestation if it is. Grandine possesses the capability to identify optimistic heads, but the evidence does not show this as an explicit guard at this specific workflow stage. Prysm and Teku do not explicitly show this check in their provided workflow states.
- **⚠️ Security Note**: Attesting to an optimistic head that is later reorged out can lead to an invalid attestation. Lighthouse and Lodestar's explicit checks provide robustness. Clients without an explicit guard (Prysm, Teku) or with only implicit checks (Grandine) might be more susceptible to producing invalid attestations during chain instability, impacting validator performance and network attestation effectiveness.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `checkOptimisticHead` L[580, 590]
  - lodestar: `packages/validator/src/services/attestation.ts` → `checkHeadOptimistic` L[190, 200]

#### B-7: attestation_generate / attestation_generate.checking_attestation_data_validity

- **Guard**: `AttestationDataIsValid`
- **Deviating client(s)**: prysm, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm ('AttestationDataIsValid') and Lodestar ('IsAttestationDataConsistent' / 'AttestationDataIsInvalid') explicitly validate the internally constructed attestation data before proceeding to slashing checks. Lighthouse, Grandine, and Teku do not show an explicit state or guard for validating the constructed attestation data, potentially relying on implicit validation during construction or later checks.
- **⚠️ Security Note**: Explicitly validating the constructed attestation data helps catch internal inconsistencies or errors before signing and publishing. This prevents broadcasting a malformed attestation, which could lead to missed rewards or minor penalties. Without this explicit validation step, a malformed attestation might only be caught by other network participants, wasting network resources and impacting the validator's reputation.
- **Evidence**:
  - prysm: `beacon-chain/core/helpers/attestation.go` → `ValidateNilAttestation` L[23, 40]

#### B-8: attestation_generate / attestation_generate.checking_slashing

- **Guard**: `HasAlreadyAttested`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku explicitly checks 'HasAlreadyAttested' as a guard in its 'checking_slashing' state, before signing the attestation. If true, it skips the duty. While other clients perform general slashing protection checks ('IsAttestationSlashingSafe', 'AttestationIsNotSlashable', 'SlashingProtectionCheckPassed'), this specific pre-signing check for a double vote is unique to Teku's explicit control flow.
- **⚠️ Security Note**: Signing two different attestations for the same slot (a double vote) is a slashable offense. Teku's explicit pre-signing check for 'HasAlreadyAttested' is a strong safeguard against this. If other clients' general slashing protection mechanisms are not as robust or timely in detecting this specific condition before signing, they could be at a higher risk of double-signing, leading to validator slashing.
- **Evidence**:
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AttestationProductionDuty.java` → `performDuty` L[1]

#### B-9: block_generate / block_generate.assemble_block

- **Guard**: `TRUE`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku's 'assemble_block' state directly calls 'AssembleBeaconBlock' as a single action, encapsulating all block body construction logic (fetching/including operations, graffiti, etc.). Prysm, Lighthouse, Grandine, and Lodestar explicitly list various granular actions like 'Fetch...ForBlock' and 'Include...InBlock', providing a more detailed breakdown of the assembly process.
- **⚠️ Security Note**: While this might be a modeling choice, a lack of explicit actions in Teku could hide differences in what operations are included, how they are validated, or in what order. If Teku's 'AssembleBeaconBlock' implicitly skips a critical validation or includes operations differently than other clients, it could lead to divergent block validity rules and potential consensus failures.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `Proposer.selectPayloadSource` L[360, 390]
  - lighthouse: `validator_client/src/block_service.rs` → `BlockService::spawn_block_production_task` L[245, 250]
  - grandine: `block_producer/src/block_producer.rs` → `start` L[1, 100]
  - teku: `validator/coordinator/src/main/java/tech/pegasys/teku/validator/coordinator/BlockProposalUtil.java` → `createUnsignedBlock` L[145, 160]
  - lodestar: `packages/validator/src/services/block.ts` → `prepareBlockProposal` L[220, 250]

#### B-10: block_generate / block_generate.evaluating_builder_bid

- **Guard**: `BuilderBidValueIsProfitable`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar submits the blinded block to the builder relay ('SubmitBlindedBlockToBuilder') immediately after 'evaluating_builder_bid' if the builder bid is profitable, and *before* requesting the full builder payload or assembling the block. Other clients (Prysm, Lighthouse, Teku, Grandine) submit the blinded block to the builder relay *after* the block has been assembled and signed.
- **⚠️ Security Note**: Submitting a blinded block so early, before full assembly and signing, might create a window where the client commits to a blinded block without having all its final internal components fully processed or verified. Any discrepancy between the early blinded commitment and the later finalized block could lead to inconsistencies, potentially exposing the proposer to slashing if the early commitment is not perfectly aligned with the later proposed block.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `Proposer.evaluateBuilderBid` L[485, 495]
  - lighthouse: `validator_client/src/block_service.rs` → `BlockService::evaluate_builder_bid` L[665, 675]
  - lodestar: `packages/validator/src/services/builder.ts` → `isBuilderBidValueProfitable` L[260, 290]

#### B-11: aggregate / init

- **Guard**: `TRUE`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku's 'aggregate' workflow consists of only two states ('init' -> 'done'), with no detailed aggregation logic provided. This contrasts fundamentally with Prysm, Lighthouse, Grandine, and Lodestar, which all detail a multi-state process for aggregator duties, including selection proof generation, subnet subscription, attestation collection, signing, and publishing.
- **⚠️ Security Note**: The extreme abstraction or absence of detailed aggregation logic for Teku in this LSG is a critical divergence. If Teku's actual implementation truly lacks these steps or executes them in a non-standard way, it could lead to severe consensus failures, such as missed attestations, inability to finalize blocks, or even chain stalls. Validators running such a client would fail to participate correctly in the aggregation process, potentially leading to slashing or a significant reduction in network participation. Further investigation into Teku's internal representation of this workflow is essential.
- **Evidence**:

#### B-12: aggregate / checking_aggregator_role

- **Guard**: `AttestationHeadIsOptimistic`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, lodestar
- **Description**: Prysm explicitly checks if 'AttestationHeadIsOptimistic' in the 'checking_aggregator_role' state. If true, it logs an error and transitions to 'duty_completion_and_error_handling'. Lighthouse, Grandine, and Lodestar do not include this specific check at this early stage of the aggregation duty cycle, meaning they might proceed with aggregator duties even if the chain head is optimistic.
- **⚠️ Security Note**: Prysm's conservative approach of aborting aggregation duties if the chain head is optimistic could prevent it from building on a potentially invalid chain, thus avoiding slashing. However, if the optimistic head is later confirmed as valid, Prysm would have missed its duty, leading to a loss of rewards. Conversely, if other clients proceed with duties on an optimistic head that is later found to be invalid, they risk creating invalid aggregates or even being slashed. This divergence creates an exploitable asymmetry: an attacker capable of manipulating the optimistic state could cause Prysm to miss duties while other clients continue, potentially impacting network participation and finality under specific conditions.
- **Evidence**:

#### B-13: aggregate / waiting_for_aggregation_time

- **Guard**: `IsAggregationTimeExpired`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, lodestar
- **Description**: Grandine uses 'AggregateProductionTimeReached' to handle aggregation time expiration. In contrast, Prysm, Lighthouse, and Lodestar lack an explicit guard for exiting due to expired aggregation time at this point, often transitioning to attestation collection regardless, or handling it implicitly. Teku also lacks this explicit guard.
- **⚠️ Security Note**: The security concern regarding untimely attestations and reduced rewards due to the absence of an explicit early exit for aggregation time expiration applies to Prysm, Lighthouse, Lodestar, and Teku, highlighting a broader architectural choice compared to Grandine.
- **Evidence**:

#### B-14: aggregate / checking_aggregate_validity

- **Guard**: `AggregateIsRedundant`
- **Deviating client(s)**: lighthouse, grandine
- **All clients involved**: prysm, lighthouse, grandine, lodestar
- **Description**: Prysm checks for 'AggregateIsRedundant' before signing, leading to 'duty_completion_and_error_handling' if true. Lodestar has a similar check ('IsAggregateAlreadyKnown') earlier in its workflow. However, Lighthouse and Grandine do not explicitly check for aggregate redundancy at this stage (before signing), meaning they might attempt to sign and publish redundant aggregates.
- **⚠️ Security Note**: The absence of a redundancy check ('AggregateIsRedundant' or 'IsAggregateAlreadyKnown') in Lighthouse and Grandine before signing means they might perform unnecessary cryptographic operations and publish duplicate aggregates. This leads to wasted computational resources for the validator and increased network load due to redundant gossip messages. While not a direct consensus failure, it's an efficiency difference that could, at scale, impact network performance and validator profitability. Prysm and Lodestar implement this check, indicating a more optimized approach.
- **Evidence**:

#### B-15: aggregate / fetch_duties

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, lodestar
- **Description**: Lighthouse transitions from 'fetch_duties' back to 'fetch_duties' if 'HasAggregatorDuties' is false, executing 'ClearAggregatorDuties'. This creates a continuous loop within the duty fetching state until duties are assigned. In contrast, Prysm and Lodestar return to an 'initializing_or_idle' state, and Grandine returns to 'initializing_or_idle' or 'fetching_duties' after missing duties, implying a waiting period rather than a continuous loop.
- **⚠️ Security Note**: Lighthouse's continuous looping in 'fetch_duties' if no duties are assigned could potentially lead to higher resource consumption (CPU cycles from constant checking) compared to clients that return to an idle state and await a slot timer. While unlikely to cause a critical consensus failure, it represents an efficiency difference. If not properly throttled, this could be a minor denial-of-service vulnerability if an attacker could somehow prevent duty assignment, causing the client to spin unnecessarily.
- **Evidence**:

#### B-16: aggregate / checking_for_duplicate_aggregate

- **Guard**: `IsAggregateAlreadyKnown`
- **Deviating client(s)**: lighthouse, grandine
- **All clients involved**: prysm, lighthouse, grandine, lodestar
- **Description**: Lodestar explicitly checks 'IsAggregateAlreadyKnown' before preparing an aggregate and transitions to error handling if true. Prysm has a similar check ('AggregateIsRedundant') later in its workflow. Lighthouse and Grandine do not explicitly list a check for already known aggregates at this stage, risking processing and signing duplicates.
- **⚠️ Security Note**: The absence of an explicit 'IsAggregateAlreadyKnown' or 'AggregateIsRedundant' check in Lighthouse and Grandine before preparing and signing an aggregate means they might perform redundant work. This leads to unnecessary computational load on the validator and increased network traffic if duplicate aggregates are published. While not a direct consensus failure, it's an efficiency concern that could contribute to network congestion and reduce validator profitability. Prysm and Lodestar's inclusion of this check demonstrates a more optimized approach.
- **Evidence**:

#### B-17: execute_layer_relation / execute_layer_relation.sending_new_payload

- **Guard**: `ElSupportsDeneb`
- **Deviating client(s)**: prysm, lighthouse, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine and Teku explicitly use fork-specific versions of the 'SendNewPayload' action (e.g., 'SendEngineNewPayloadV4', 'SendNewPayloadV3WithBlobs') depending on the active fork and block content (blobs). Prysm, Lighthouse, and Lodestar use a more generic 'SendNewPayload' action in their LSGs, which implies the fork-specific logic is handled internally within that action, or the LSG representation abstracts this detail.
- **⚠️ Security Note**: Explicitly dispatching to fork-specific 'newPayload' versions can ensure that the correct data structures and validation rules for the current fork are always applied, reducing the risk of accidental mismatches between CL and EL. Using a generic 'SendNewPayload' might hide potential issues if the internal logic for versioning is flawed or misconfigured, potentially leading to consensus failures or invalid blocks being produced if the wrong payload format is sent for a given fork.
- **Evidence**:
  - grandine: `execution_engine/src/engine_api.rs` → `send_new_payload_v4` L[150, 200]

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (26)

#### B-18: initial_sync / initialize_sync_process

- **Guard**: `InitialSyncConditionsMet`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm's 'initialize_sync_process' state directly initiates 'SelectSyncPeer, RequestBlocksByRange, RequestBlobSidecarsByRange' upon 'InitialSyncConditionsMet'. In contrast, Lighthouse, Grandine, and Teku first initialize a sync manager and transition to an 'awaiting_peers' or 'determining_sync_state' to establish a sync strategy before requesting data. Lodestar evaluates the sync target after peer selection.
- **⚠️ Security Note**: Requesting data too early without a fully established sync strategy or robust peer qualification could increase the risk of fetching data from suboptimal or potentially malicious peers, leading to inefficient sync or vulnerability to data manipulation.
- **Evidence**:
  - prysm: `beacon-chain/sync/initialsync/service.go` → `Start` L[1, 1]
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `SyncManager::new` L[1, 100]
  - grandine: `p2p/src/block_sync_service.rs` → `BlockSyncService::start_sync_process` L[150, 200]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/DefaultSyncServiceFactory.java` → `createForwardSyncService` L[184, 223]

#### B-19: initial_sync / importing_blocks

- **Guard**: `IsDenebActive`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse explicitly requests blob sidecars via 'RequestBlobSidecarsByRangeForBatch' and transitions to a dedicated 'awaiting_blob_sidecars' state if 'IsDenebActive' during block import. Prysm requests blob sidecars earlier in 'initialize_sync_process' or 'requesting_sync_data' along with blocks. Grandine and Lodestar request blobs with blocks in 'requesting_sync_data'/'sending_batch_requests' based on 'IsDenebActive', but do not have a dedicated 'awaiting' state during import. Teku also requests blobs with blocks in 'requesting_sync_data' with 'DenebBlobSidecarsRequiredForRange'.
- **⚠️ Security Note**: A dedicated state for awaiting blob sidecars during block import (Lighthouse) may provide more granular control and error handling for missing or delayed blobs, potentially reducing the window for block-without-blobs attacks. Other clients integrate blob fetching differently, which might have varied latency or error recovery characteristics.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/network_context.rs` → `send_blobs_by_range_request` L[1200, 1242]
  - grandine: `p2p/src/sync_manager.rs` → `SyncManager::build_forward_sync_batches` L[550, 650]
  - lodestar: `packages/beacon-node/src/network/network.ts` → `Network.requestBeaconBlocksByRange` L[]

#### B-20: initial_sync / importing_blocks

- **Guard**: `BlockHasExecutionPayload`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm transitions to a dedicated 'el_validation' state when 'BlockHasExecutionPayload' during block import, handling various 'PayloadStatus' outcomes and 'ExecutionEngineDisconnected' errors. Other clients (Lighthouse, Grandine, Teku, Lodestar) process EL payload statuses and associated errors (e.g., 'PayloadStatusIsInvalid') directly within the 'importing_blocks' state or their general error handling states, without a distinct EL validation state.
- **⚠️ Security Note**: A dedicated EL validation state could allow for more structured and potentially robust handling of EL-related failures and optimistic sync transitions, isolating EL-specific logic. Integrating it directly into block import might make error handling more complex or less distinct, potentially affecting the client's resilience to EL issues.
- **Evidence**:
  - prysm: `beacon-chain/sync/initialsync/block_importer.go` → `ImportBatch` L[1, 1]

#### B-21: initial_sync / backfill_states

- **Guard**: `IsBackfillNeeded`
- **Deviating client(s)**: prysm, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse has explicit 'check_backfill_needed', 'starting_backfill', and 'backfill_in_progress' states after 'post_import_processing'. Grandine has a 'backfilling' state triggered from 'importing_blocks' on 'BackfillNeedsStarting'. Teku has a 'backfill_sync' state triggered after 'checkpoint_sync' completion. Prysm and Lodestar do not model backfill as dedicated states within this 'initial_sync' workflow (they may have backfill actions integrated into other states).
- **⚠️ Security Note**: The presence and structure of a dedicated backfill phase can impact how efficiently and reliably historical data is retrieved. If a client lacks a robust backfill mechanism or integrates it poorly, it might struggle to catch up with the chain after a long period of being offline, or be more vulnerable to partial data attacks.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/backfill_sync/mod.rs` → `BackfillSync::initialize` L[1, 100]

#### B-22: initial_sync / recovery_states

- **Guard**: `Various Error Conditions`
- **Deviating client(s)**: prysm, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar has a specific 'retry_batch' state for handling batch-related retries, distinct from its general 'error_handling_and_recovery'. Prysm has a dedicated 'el_reconnecting' state for execution layer issues. Grandine has a 'reorg_detected' state as a specific recovery path. Other clients integrate these retry/reconnection/reorg actions directly into their general 'error_handling_and_recovery' state or earlier states.
- **⚠️ Security Note**: Having granular recovery states can allow for more precise and potentially efficient error handling, preventing unnecessary full sync resets. A less granular approach could lead to over-penalization of peers or more frequent full sync restarts, making the client more susceptible to sync stalling or eclipse attacks if an adversary can trigger common errors.

#### B-23: regular_sync / Block Pre-Validation

- **Guard**: `Explicit Block Caching before Dependency Resolution`
- **Deviating client(s)**: lighthouse, grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Grandine explicitly cache incoming gossip blocks (`AddGossipBlockToCache`, `CacheGossipBlock`) after initial validation, particularly when dependencies like parent blocks or blob sidecars are missing. Prysm, Teku, and Lodestar do not show an explicit 'cache block' action at this specific point for blocks awaiting dependencies, instead buffering or queuing.
- **⚠️ Security Note**: Differences in immediate block caching behavior can affect resource utilization. Aggressive caching could increase memory footprint if many blocks are awaiting dependencies, potentially making it easier to exhaust memory with a flood of incomplete blocks. Less aggressive caching might lead to slightly slower resolution of dependencies.

#### B-24: regular_sync / Block Parent/Blob Lookup

- **Guard**: `Max Lookup Attempts Reached / Lookup Already In Progress`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly checks for `MaxLookupAttemptsReached` and `LookupAlreadyInProgress` during parent block lookup, leading to peer penalization or avoiding redundant requests. Other clients primarily handle timeouts but do not necessarily have explicit guards for lookup attempt limits or existing lookups at this stage.
- **⚠️ Security Note**: An explicit check for `MaxLookupAttemptsReached` can help prevent resource exhaustion attacks where an adversary repeatedly sends blocks with missing parents, forcing the client into endless lookup attempts. `LookupAlreadyInProgress` prevents redundant network requests for the same missing parent, optimizing resource usage.

#### B-25: regular_sync / Reorganization Handling

- **Guard**: `Reorg Depth Exceeds Limit`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm includes a `ReorgDepthExceedsLimit` guard in `regular_sync.handling_block_reorg` that triggers `HaltNodeOnCriticalError`, indicating a critical failure for deep reorgs. Other clients (Lighthouse, Grandine, Teku, Lodestar) handle reorgs but do not explicitly show a 'halt node' action for exceeding a reorg depth limit in the `regular_sync` workflow.
- **⚠️ Security Note**: An explicit node halt on `ReorgDepthExceedsLimit` acts as a fail-safe against potentially malicious or deeply unstable chain reorganizations. This prevents the node from operating under dangerous conditions, mitigating risks of erroneous state transitions or participation in a compromised chain.

#### B-26: regular_sync / Sync Committee Message Validation/Application

- **Guard**: `Immediate Sync Committee Rewards and Light Client Update Creation`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm explicitly applies `ApplySyncCommitteeRewards` and `CreateLightClientUpdate` after validating a sync committee message. Other clients (Lighthouse, Grandine, Teku, Lodestar) add the contribution to a pool or process it but do not explicitly show applying rewards or creating light client updates in this `regular_sync` path.
- **⚠️ Security Note**: Immediate application of sync committee rewards and light client update creation ensures prompt updates to client state and light client views. Delaying these could lead to temporary inconsistencies in rewards or out-of-date light client information, impacting light client security or validator reward calculations.

#### B-27: regular_sync / Blob Sidecar Validation/Buffering

- **Guard**: `Specific Blob Sidecar Deferral Logic`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine defers blob sidecars based on `GossipMessageIsFromFutureSlot` (`DelayBlobSidecarUntilSlot`) and `BlobSidecarParentIsUnknown` (`DelayBlobSidecarUntilParent`). Prysm and Teku queue orphaned blob sidecars (`QueueOrphanedBlobSidecar`), while Lodestar caches them, but none explicitly defer based on a 'future slot' guard for blob sidecars.
- **⚠️ Security Note**: Explicitly delaying future blob sidecars can prevent them from occupying active memory or processing queues unnecessarily, optimizing resource use. Without this, a client might hold onto future blobs longer than needed, potentially increasing memory pressure or making it vulnerable to resource exhaustion attacks.

#### B-28: checkpoint_sync / checkpoint_sync.check_existing_origin

- **Guard**: `IsCheckpointAlreadySynced`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm includes an explicit 'check_existing_origin' state at the very beginning of the workflow, checking if 'IsCheckpointAlreadySynced'. If true, it logs and completes the sync. Other clients (Lighthouse, Grandine, Teku, Lodestar) do not model this explicit state and check, handling existing synced data implicitly within their initialization or fetching logic.
- **⚠️ Security Note**: This is a minor architectural difference. If Prysm's 'IsCheckpointAlreadySynced' check is robust, it prevents redundant work. If it's flawed, it could cause the client to prematurely consider itself synced when it's not, leading to a stale chain view. Other clients implicitly handle this, relying on subsequent validation to correct any misconfigurations, which might be more robust or more prone to initial errors depending on implementation details.
- **Evidence**:
  - prysm: `beacon-chain/sync/checkpoint/api.go` → `Initialize` L[46, 48]

#### B-29: attestation_generate / attestation_generate.process_retrieved_data

- **Guard**: `IsAttestationCommitteeAvailable AND AttestationHeadBlockIsKnown AND AttestationTargetBlockIsKnown`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse explicitly uses 'IsAttestationCommitteeAvailable', 'AttestationHeadBlockIsKnown', and 'AttestationTargetBlockIsKnown' as guards before constructing the attestation. Grandine explicitly checks for head and target block availability but does not show an explicit guard for committee availability. Prysm, Teku, and Lodestar do not show these specific checks as explicit guards at this stage.
- **⚠️ Security Note**: Explicitly verifying the availability of critical components like the attestation committee, head block, and target block ensures that attestation construction only proceeds with complete prerequisites. Lighthouse's approach adds a layer of robustness. While Grandine partially implements these checks, other clients might proceed further with incomplete data, potentially leading to invalid attestations and wasted resources.

#### B-30: block_generate / block_generate.initial_duty_fetch

- **Guard**: `ValidatorHasProposerDuty`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine introduces an explicit 'doppelganger_check' state with 'DoppelgangerCheckComplete' / 'DoppelgangerCheckFailed' guards and 'ExecuteDoppelgangerProtection' action after fetching proposer duties. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not explicitly model a doppelganger check at this specific point in the block generation workflow, implying it's handled implicitly or at a different stage.
- **⚠️ Security Note**: While doppelganger protection is crucial, its specific placement and explicit modeling here might lead to different timing or trigger conditions compared to other clients. If executed too late or with different failure modes, it could subtly affect block production reliability or increase the risk window for signing if the check is not fully atomic with the signing process.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `Proposer.Run` L[200, 210]
  - grandine: `block_producer/src/block_producer.rs` → `handle_proposer_duty_fetch` L[101, 200]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/BlockProductionDuty.java` → `performDuty` L[90, 100]
  - lodestar: `packages/validator/src/services/block.ts` → `runProposerDuty` L[200, 210]

#### B-31: block_generate / block_generate.check_builder_circuit_breaker

- **Guard**: `BuilderCircuitBreakerIsTripped`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: When the builder circuit breaker is tripped, Teku calls 'GetBlockTemplate' in addition to 'FallbackToLocalPayload'. Prysm, Lighthouse, Grandine, and Lodestar primarily initiate a fallback to local payload fetching (e.g., 'SendEngineGetPayloadV4') without an explicit 'GetBlockTemplate' call at this specific point.
- **⚠️ Security Note**: The additional 'GetBlockTemplate' call in Teku might imply specific preparation of the execution client for local payload production. If this call has unintended side effects, different error handling, or introduces delays, it could subtly impact block production reliability or latency when builder services are unavailable, potentially leading to missed blocks.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `Proposer.awaitBuilderPayloadHeader` L[430, 480]
  - lighthouse: `validator_client/src/block_service.rs` → `BlockService::get_builder_block` L[595, 605]
  - grandine: `builder_api/src/api.rs` → `can_use_builder_api` L[108, 146]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/BuilderCircuitBreaker.java` → `isTripped` L[70, 80]
  - lodestar: `packages/validator/src/services/builder.ts` → `isBuilderCircuitBreakerTripped` L[220, 230]

#### B-32: block_generate / block_generate.waiting_for_builder_payload

- **Guard**: `BuilderBlockReady`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Upon receiving a ready builder block, Lodestar explicitly performs 'UnblindBlock' and 'ProcessExecutionPayload' actions. Prysm has a dedicated 'unblind_block' state, while Lighthouse, Grandine, and Teku do not explicitly list 'ProcessExecutionPayload' as a distinct action at this specific point, implying it might be handled implicitly or in a different state.
- **⚠️ Security Note**: The explicit 'ProcessExecutionPayload' in Lodestar suggests a specific validation or processing of the builder's payload. If this processing differs from other clients, it could lead to different block acceptance behaviors. Discrepancies in how clients process or validate builder payloads could cause consensus issues if a builder provides a marginally valid or invalid payload, leading to chain splits.
- **Evidence**:
  - lodestar: `packages/validator/src/services/builder.ts` → `isBuilderBlockReady` L[320, 350]

#### B-33: block_generate / block_generate.assemble_block_body

- **Guard**: `TRUE`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm explicitly lists 'ConstructMerkleProofForDeposit' as part of its 'assemble_block_body' actions during block assembly. This action is not explicitly present in the listed actions of other clients (Lighthouse, Grandine, Teku, Lodestar) during this phase, implying it might be handled implicitly within other actions or at a different point in their deposit processing logic.
- **⚠️ Security Note**: The explicit construction of a Merkle proof for deposits during block assembly in Prysm might indicate a specific validation or inclusion strategy. If other clients handle this differently or implicitly, it could lead to different block validity rules, potentially causing consensus issues related to deposit processing if proofs are malformed or missing, or if their timing is misaligned.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `Proposer.selectPayloadSource` L[360, 390]
  - lighthouse: `validator_client/src/block_service.rs` → `BlockService::spawn_block_production_task` L[245, 250]
  - grandine: `block_producer/src/block_producer.rs` → `start` L[1, 100]
  - teku: `validator/coordinator/src/main/java/tech/pegasys/teku/validator/coordinator/BlockProposalUtil.java` → `createUnsignedBlock` L[145, 160]
  - lodestar: `packages/validator/src/services/block.ts` → `prepareBlockProposal` L[220, 250]

#### B-34: aggregate / waiting_for_aggregation_time

- **Guard**: `IsAggregationTime`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, lodestar
- **Description**: Grandine explicitly calls 'StartAttestationCollection' when 'IsAggregationTime' is met, in addition to 'WaitUntilAggregationTime'. Prysm, Lighthouse, and Lodestar do not list an explicit 'StartAttestationCollection' action at this point, implying attestation collection is initiated implicitly or as part of the subsequent state's entry actions.
- **⚠️ Security Note**: Grandine's explicit 'StartAttestationCollection' action ensures that attestation gathering begins precisely at the aggregation time. If other clients have a slight delay in initiating collection due to implicit mechanisms, they might collect fewer attestations, potentially reducing the effectiveness and inclusion rate of their aggregate attestations. This could lead to minor discrepancies in network participation and validator rewards, but is unlikely to trigger critical security issues unless the delay is substantial.
- **Evidence**:

#### B-35: aggregate / publication_window_open

- **Guard**: `AggregatePublishingWindowClosed`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, lodestar
- **Description**: Grandine includes a distinct 'publication_window_open' state and explicitly checks 'AggregatePublishingWindowClosed', transitioning to error handling if true. Prysm, Lighthouse, and Lodestar do not have an explicit state or guard for 'AggregatePublishingWindowClosed' to prevent publishing outside the window, although Lodestar checks 'AggregateNotTimelyForGossip' after publishing.
- **⚠️ Security Note**: Grandine's explicit check for a closed publishing window provides a clear mechanism to prevent untimely aggregate attestations. If other clients implicitly handle this or rely solely on the 'PublishAggregateAndProof' action to fail when the window is closed, there's a risk of attempting to publish aggregates that will be ignored by peers. This could lead to minor network inefficiencies and reduced validator rewards for untimely submissions, but is unlikely to cause critical consensus issues.
- **Evidence**:

#### B-36: aggregate / publishing_aggregate

- **Guard**: `AggregateNotTimelyForGossip`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, lodestar
- **Description**: Lodestar explicitly checks 'AggregateNotTimelyForGossip' *after* attempting to publish an aggregate, transitioning to error handling if true. Prysm, Lighthouse, and Grandine do not include this specific post-publishing timeliness check. Grandine has 'AggregatePublishingWindowClosed' before publishing, while Prysm and Lighthouse rely on earlier checks or the publishing mechanism itself.
- **⚠️ Security Note**: Lodestar's post-publishing check for gossip timeliness acts as a final validation layer. If an aggregate is published but is deemed not timely for gossip, it might fail to propagate effectively across the network, reducing its contribution to the chain and potentially leading to missed rewards for the validator. While other clients may rely on earlier checks or the gossip network's filtering, Lodestar's explicit check provides an additional safety net against ineffective aggregate propagation, improving robustness at the cost of a slightly more complex workflow.
- **Evidence**:

#### B-37: aggregate / duty_completion_and_error_handling

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, lodestar
- **Description**: Lighthouse explicitly calls 'RecordDutyMetrics' upon duty completion or error handling. Prysm, Grandine, and Lodestar do not list an explicit 'RecordDutyMetrics' action at this point, implying metrics are recorded through other mechanisms or are less granular.
- **⚠️ Security Note**: Lighthouse's dedicated 'RecordDutyMetrics' action is primarily for operational visibility and debugging. While not a direct security vulnerability, comprehensive metrics can be crucial for identifying performance bottlenecks, anomalous behavior, or potential attack vectors (e.g., patterns of missed duties) more rapidly. The absence of such an explicit action in other clients means they might have less granular or immediate insights into validator duty performance, which could indirectly delay detection of issues.
- **Evidence**:

#### B-38: aggregate / collecting_attestations

- **Guard**: `AttestationsCollected`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, lodestar
- **Description**: Lodestar explicitly calls 'FilterCollectedAttestations' after collecting attestations, in addition to 'CollectAttestationsForAggregation' and 'IncludeOwnAttestation'. Prysm, Lighthouse, and Grandine do not have an explicit 'FilterCollectedAttestations' action at this point, suggesting filtering is either integrated into the collection step or handled implicitly later.
- **⚠️ Security Note**: Lodestar's explicit 'FilterCollectedAttestations' ensures that only valid and non-duplicate attestations are considered for aggregation, which enhances the quality and efficiency of the aggregate. If other clients process unfiltered attestations, there's a risk of including invalid or redundant data, leading to wasted computational resources during aggregate preparation and signing. While the impact is minor, it's a good practice for network hygiene and validator efficiency.
- **Evidence**:

#### B-39: execute_layer_relation / exec_layer.requesting_payload

- **Guard**: `IsGetPayloadResponseValid`
- **Deviating client(s)**: lighthouse, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine and Lodestar's LSGs do not show an explicit 'GetExecutionPayload' action, suggesting they handle payload construction or retrieval implicitly or through other mechanisms not detailed in this workflow. Prysm, Teku, and Lighthouse explicitly define states and actions ('GetExecutionPayload') for requesting and retrieving execution payloads after a 'forkchoiceUpdated' call.
- **⚠️ Security Note**: The explicit handling of 'getPayload' allows for clearer error handling and timeout mechanisms specific to payload retrieval. Implicit handling, as observed in Grandine and Lodestar, could obscure potential issues with payload availability or construction from the EL, leading to block production failures or delays that are harder to diagnose and could be exploited by an adversary to cause chain stalls if the EL is unresponsive or malicious in providing payloads, without the CL explicitly recognizing it as a 'getPayload' failure.
- **Evidence**:
  - prysm: `beacon-chain/execution/service.go` → `requestAndProcessPayload` L[970, 1000]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionClientHandlerImpl.java` → `engineGetPayload` L[130, 140]

#### B-40: execute_layer_relation / execute_layer_relation.retrieving_payload

- **Guard**: `LocalPayloadIsMoreProfitableThanBuilderBid`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku's 'retrieving_payload' state includes detailed logic for comparing local payload profitability against builder bids ('LocalPayloadIsMoreProfitableThanBuilderBid', 'BuilderBidIsProfitable'), selecting the most profitable, and falling back to a local payload if builder bid conditions are not met ('BuilderBidFallbackConditionMet'). This level of explicit builder bid selection and fallback is not present in the equivalent payload retrieval/construction states of Prysm, Lighthouse, Grandine, or Lodestar.
- **⚠️ Security Note**: Explicitly modeling builder bid comparison and fallback within the 'getPayload' flow provides robustness against malicious or unresponsive builders. A lack of clear fallback logic (or its absence/different location) in other clients might leave them vulnerable to builder attacks (e.g., builder withholding a profitable block, or providing an invalid bid) that could lead to missed block proposals or less profitable blocks, impacting validator rewards and potentially chain stability.
- **Evidence**:
  - teku: `validator/coordinator/src/main/java/tech/pegasys/teku/validator/coordinator/BlockFactory.java` → `create` L[100, 120]

#### B-41: execute_layer_relation / exec_layer.handling_el_error

- **Guard**: `IsExecutionClientConfigured`
- **Deviating client(s)**: grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Lighthouse implement a circuit breaker mechanism ('exec_layer.circuit_breaker_tripped' / 'ExecutionEngineCircuitBreakerIsOpen') to manage persistent errors or unhealthiness from the execution layer client. Grandine, Teku, and Lodestar primarily focus on repeated reconnection attempts and client resets ('AttemptExecutionEngineReconnect', 'ResetElClient') without an explicit circuit breaker pattern in their LSGs.
- **⚠️ Security Note**: A circuit breaker pattern can prevent a CL from continuously hammering a failing EL, reducing resource consumption and potentially allowing the EL to recover. Without it, continuous reconnection attempts could exacerbate EL issues or lead to a 'thundering herd' problem if many CLs are simultaneously trying to reconnect, potentially enabling a DoS attack on the EL or leading to prolonged periods of block production failure.
- **Evidence**:
  - prysm: `beacon-chain/execution/circuit_breaker.go` → `OpenCircuitBreaker` L[50, 70]

#### B-42: execute_layer_relation / execute_layer_relation.handling_invalid_payload_status

- **Guard**: `InvalidPayloadHasLatestValidHash`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku, Prysm, and Grandine's 'execute_layer_relation.handling_invalid_payload_status' state provides granular handling for different types of invalid payload statuses related to block hashes, specifically differentiating based on `latest_valid_hash`. Lighthouse and Lodestar, however, handle 'ExecutionPayloadStatusIsInvalidBlockHash' or a general 'ExecutionPayloadStatusIsInvalid' without this explicit sub-categorization in their LSGs.
- **⚠️ Security Note**: More granular handling of invalid block hash types could allow for more precise responses and recovery strategies when the EL reports an invalid payload. A general invalidation, as seen in Lighthouse and Lodestar, might lead to over-broad rollbacks or less efficient recovery, which could be marginally exploited by an adversary to cause temporary chain instability or resource exhaustion if the EL is manipulated to report specific types of invalid hashes.
- **Evidence**:
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/protoarray/ForkChoiceStrategy.java` → `onExecutionPayloadResult` L[571, 575]

#### B-43: execute_layer_relation / el_client.processing_invalid_status

- **Guard**: `TRUE`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Grandine explicitly include an action 'ReportCLInvalidBlockToEL' when an invalid payload status is received from the execution layer. Prysm, Teku, and Lodestar's LSGs do not show an equivalent action to report the invalidity back to the execution client.
- **⚠️ Security Note**: Reporting an invalid block back to the EL can help the EL maintain a consistent view of the chain, potentially preventing it from propagating an invalid block further or using it in its fork choice. Without this feedback, as observed in Prysm, Teku, and Lodestar, an EL might continue operating on an invalid chain segment, leading to consensus divergence or chain health issues that are harder to resolve. This could be exploited by an adversary manipulating the EL to create a divergent view.
- **Evidence**:
  - prysm: `beacon-chain/execution/service.go` → `handleConnectionError` L[200, 220]
  - lighthouse: `beacon_node/execution_layer/src/engine_api/mod.rs` → `ExecutionLayer::notify_new_payload` L[]
  - grandine: `execution_engine/src/lib.rs` → `reconnect_logic` L[201, 250]
  - teku: `infrastructure/logging/src/main/java/tech/pegasys/teku/infrastructure/logging/EventLogger.java` → `error` L[50, 60]
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `notifyNewPayload` L[209, 312]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 5 | 5 | 0.5000 |
| `initial_sync` | 2 | 9 | 7 | 0.4375 |
| `initial_sync` | 3 | 11 | 14 | 0.5600 |
| `initial_sync` | 4 | 11 | 4 | 0.2667 |
| `initial_sync` | 5 | 6 | 15 | 0.7143 |
| `initial_sync` | 6 | 7 | 4 | 0.3636 |
| `initial_sync` | 7 | 3 | 7 | 0.7000 |
| | | | | |
| `regular_sync` | 1 | 3 | 12 | 0.8000 |
| `regular_sync` | 2 | 3 | 5 | 0.6250 |
| `regular_sync` | 3 | 3 | 7 | 0.7000 |
| `regular_sync` | 4 | 7 | 5 | 0.4167 |
| `regular_sync` | 5 | 18 | 15 | 0.4545 |
| | | | | |
| `checkpoint_sync` | 1 | 8 | 6 | 0.4286 |
| `checkpoint_sync` | 2 | 4 | 4 | 0.5000 |
| `checkpoint_sync` | 3 | 17 | 15 | 0.4688 |
| `checkpoint_sync` | 4 | 4 | 11 | 0.7333 |
| `checkpoint_sync` | 5 | 9 | 7 | 0.4375 |
| | | | | |
| `attestation_generate` | 1 | 13 | 10 | 0.4348 |
| `attestation_generate` | 2 | 14 | 8 | 0.3636 |
| `attestation_generate` | 3 | 22 | 7 | 0.2414 |
| | | | | |
| `block_generate` | 1 | 11 | 13 | 0.5417 |
| `block_generate` | 2 | 5 | 2 | 0.2857 |
| `block_generate` | 3 | 10 | 11 | 0.5238 |
| `block_generate` | 4 | 12 | 7 | 0.3684 |
| `block_generate` | 5 | 20 | 11 | 0.3548 |
| | | | | |
| `aggregate` | 1 | 11 | 3 | 0.2143 |
| `aggregate` | 2 | 17 | 8 | 0.3200 |
| `aggregate` | 3 | 9 | 8 | 0.4706 |
| `aggregate` | 4 | 10 | 6 | 0.3750 |
| `aggregate` | 5 | 5 | 14 | 0.7368 |
| | | | | |
| `execute_layer_relation` | 1 | 11 | 7 | 0.3889 |
| `execute_layer_relation` | 2 | 7 | 9 | 0.5625 |
| `execute_layer_relation` | 3 | 4 | 7 | 0.6364 |
| `execute_layer_relation` | 4 | 4 | 6 | 0.6000 |
| `execute_layer_relation` | 5 | 5 | 6 | 0.5455 |
