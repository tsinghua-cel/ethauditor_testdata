# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-10T01:48:57.828196+00:00
**Logic Diff Rate (B-class)**: 0.1001
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] MAX_ITER_PHASE2 (3) reached. A-class=20.

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **138** differences were identified: **70** A-class (vocabulary/naming, auto-resolved) and **68** B-class (structural logic divergences). **Security assessment**: 19 CRITICAL and 49 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`execute_layer_relation`** with 34 diffs (14 B-class). The client with the most unique implementation choices is **teku** (deviating in 24 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 70 |
| B-class (structural logic) diffs | 68 |
| — 🔴 CRITICAL | 19 |
| — 🟠 MAJOR | 49 |
| — 🟡 MINOR | 0 |
| Total diffs | 138 |
| Workflows with full agreement | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `execute_layer_relation` | 20 | 14 | 34 | 70% |
| `checkpoint_sync` | 12 | 12 | 24 | 73% |
| `block_generate` | 12 | 11 | 23 | 76% |
| `initial_sync` | 15 | 5 | 20 | 92% |
| `aggregate` | 5 | 13 | 18 | 50% |
| `attestation_generate` | 5 | 7 | 12 | 78% |
| `regular_sync` | 1 | 6 | 7 | 95% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **teku** | 56 | 68 | 24 | 124 |
| **lighthouse** | 49 | 68 | 23 | 117 |
| **lodestar** | 51 | 62 | 21 | 113 |
| **prysm** | 58 | 68 | 20 | 126 |
| **grandine** | 38 | 55 | 20 | 93 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / N/A

- **Guard**: `HasSufficientPeersForSync`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard 'HasSufficientPeersForSync' (Prysm, Lighthouse, Teku) is semantically equivalent to 'PeerCountSufficient' (Lodestar).

### A-2: initial_sync / N/A

- **Guard**: `NoPeersAvailableForSync`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard 'NoPeersAvailableForSync' (Teku, Lodestar) is semantically equivalent to 'HasNoAvailableSyncPeer' (Lighthouse, Grandine).

### A-3: initial_sync / N/A

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action 'ReportNoAvailableSyncPeer' (Lighthouse, Lodestar) is semantically equivalent to 'ReportRangeSyncError' when used in the context of no available peers (Grandine, Teku).

### A-4: initial_sync / N/A

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action 'RequestBlocksByRange' (Teku) is semantically equivalent to 'RequestBeaconBlocksByRange' (Prysm, Lodestar) and 'RequestBlocksForRangeSync' (Lighthouse, Grandine).

### A-5: initial_sync / N/A

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action 'RequestBlobSidecarsByRange' (Prysm, Grandine, Teku) is semantically equivalent to 'RequestBlobSidecarsByRangeForBatch' (Lighthouse, Lodestar).

### A-6: initial_sync / N/A

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action 'TrackRangeSyncRequest' (Lighthouse) is semantically equivalent to 'EnqueueRangeSyncRequest' (Prysm), 'TrackActiveRangeSyncRequest' (Lodestar), and 'QueueRangeSyncRequest' (Lodestar).

### A-7: initial_sync / N/A

- **Guard**: `BlockBatchIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard 'BlockBatchIsValid' (Prysm, Lighthouse, Teku) is semantically equivalent to 'RangeSyncBatchIsValid' (Grandine) and 'BlockPassesBatchValidation' (Lodestar).

### A-8: initial_sync / N/A

- **Guard**: `RangeSyncBatchValidationFailed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard 'RangeSyncBatchValidationFailed' (Prysm, Grandine, Teku) is semantically equivalent to 'BlockBatchIsInvalid' (Prysm, Lighthouse) and 'ChainSegmentFailedValidation' (Lodestar).

### A-9: initial_sync / N/A

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action 'ProcessRangeSyncBlockBatch' (Prysm, Lighthouse, Teku, Lodestar) is semantically equivalent to 'ProcessBeaconBlocksByRangeResponse' (Grandine, Teku) when processing a block batch from a range sync response.

### A-10: initial_sync / N/A

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action 'UpdateForkChoiceHead' (Prysm, Lodestar) is semantically equivalent to 'UpdateChainHeadFromRangeSync' (Lighthouse).

### A-11: initial_sync / N/A

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action 'ImportBlockOptimistically' (Lighthouse, Grandine, Lodestar) is semantically equivalent to 'ProcessBlockOptimistically' (Teku).

### A-12: initial_sync / N/A

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action 'UpdateSyncProgressMetrics' (Lighthouse, Teku) is semantically equivalent to 'TrackSyncBatchMetrics' (Prysm), 'ReportRangeSyncProgress' (Grandine, Teku), and 'TrackOptimisticSyncProgress' (Grandine, Teku).

### A-13: initial_sync / N/A

- **Guard**: `SyncTargetReached`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard 'SyncTargetReached' (Prysm, Lighthouse) is semantically equivalent to 'RangeSyncCompletedSuccessfully' (Grandine), 'IsSyncTargetReached' (Teku), and 'SyncComplete' (Lodestar).

### A-14: initial_sync / N/A

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action 'TransitionToRegularSync' (Lighthouse, Grandine, Teku) is semantically equivalent to 'SwitchToRegularSync' (Prysm, Lodestar).

### A-15: initial_sync / N/A

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action 'NotifySyncComplete' (Prysm, Grandine, Teku) is semantically equivalent to 'EmitSyncStateEvent' (Lodestar) when indicating sync completion.

### A-16: regular_sync / Initial Gossip Message Validation

- **Guard**: `Prysm: GossipMessageIsWellFormed AND GossipMessageTopicValid AND GossipMessageSizeIsValid AND GossipMessageFromExpectedFork; Lighthouse: GossipMessageRateLimitExceeded, Duplicate/Known Block Check, Future Block Check, Old Block Check, Block Signature Validation; Grandine: GossipMessageIsValid, then GossipMessageIsFromFutureSlot, GossipMessageIsStale, IsGossipMessageDuplicate, GossipMessageIsForWrongFork; Teku: IsGossipMessageTopicValid`
- **Clients involved**: prysm, lighthouse, grandine, teku
- **Rename directive**: Clients use different combinations and names for initial validity checks on gossip messages (e.g., well-formed, size, fork, timeliness, duplicate status) before routing to specific handlers. The underlying checks are generally present across clients, but their grouping and explicit naming vary.

### A-17: checkpoint_sync / initialize

- **Guard**: `IsCheckpointSyncEnabled`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for initiating checkpoint sync varies. Prysm and Lighthouse use 'IsCheckpointSyncEnabled'. Teku and Lodestar use 'TRUE' or 'true', implying it's the default path or an always-on condition. Grandine starts directly in a fetching state without an explicit 'IsCheckpointSyncEnabled' guard for the initial transition.

### A-18: checkpoint_sync / initialize

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for initial setup of checkpoint sync. Prysm, Teku, and Lodestar use 'InitializeCheckpointSync'. Lighthouse uses 'InitializeSyncState, TransitionToCheckpointSyncPhase'.

### A-19: checkpoint_sync / fetch_checkpoint_data

- **Guard**: `CheckpointFetchSuccess`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for successful checkpoint data fetching varies. Lighthouse and Grandine use 'IsCheckpointFetchSuccessful'. Prysm and Teku use 'TRUE' as a fallback after other conditions. Lodestar uses 'HasTrustedCheckpointSyncUrl' or 'IsTrustedCheckpointPreconfigured' for specific success paths.

### A-20: checkpoint_sync / fetch_checkpoint_data

- **Guard**: `CheckpointFetchFailed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for detecting checkpoint fetch failures. Prysm, Lighthouse, Grandine, and Lodestar explicitly check for 'CheckpointFetchFailed'. Prysm and Grandine also check 'CheckpointSourceIsUnreachable'.

### A-21: checkpoint_sync / fetch_checkpoint_data

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for fetching checkpoint data. Prysm, Grandine, and Lodestar use variations of 'FetchCheckpointBlockAndState' and 'FetchCheckpointFromAPI/Source'. Lighthouse combines 'FetchCheckpointFromAPI', 'FetchCheckpointFromPeers', and 'FetchCheckpointBlockAndState'. Teku has no explicit fetch action listed in the success transition, implying it's done within the state or prior.

### A-22: checkpoint_sync / verify_trusted_data

- **Guard**: `WeakSubjectivityCheckPassed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guard for successful Weak Subjectivity (WS) check. Most clients use 'WeakSubjectivityCheckPassed'. Lighthouse combines this with 'CheckpointIsVerified AND WeakSubjectivityCheckPassed'.

### A-23: checkpoint_sync / initialize_anchor_state

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guard for successful anchor state initialization. Prysm and Lighthouse use 'TRUE'. Grandine uses 'ForkChoiceStoreIsReady'. Lodestar uses 'IsCheckpointVerified'.

### A-24: checkpoint_sync / perform_forward_sync

- **Guard**: `IsSyncTargetReached`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for detecting that the forward sync target has been reached. Prysm, Lighthouse, and Grandine use 'IsSyncTargetReached'. Teku uses 'HasSyncReachedHead'. Lodestar uses 'IsInitialSyncComplete'.

### A-25: checkpoint_sync / perform_forward_sync

- **Guard**: `IsSyncProgressStalled`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for detecting stalled sync progress. Prysm, Lighthouse, Grandine, and Teku use 'IsSyncProgressStalled'. Lodestar uses 'SyncIsStalled'.

### A-26: checkpoint_sync / backfill_historical

- **Guard**: `IsBackfillCompleted`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for detecting backfill completion. Prysm, Lighthouse, Grandine, and Teku use 'IsBackfillCompleted'. Lodestar uses 'BackfillSyncIsComplete'.

### A-27: checkpoint_sync / backfill_historical

- **Guard**: `BackfillSyncIsStalled`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for detecting stalled backfill. Prysm, Lighthouse, Grandine, and Lodestar use 'BackfillSyncIsStalled' (Lighthouse also includes 'IsBackfillRetryLimitExceeded'). Teku uses 'IsSyncProgressStalled'.

### A-28: checkpoint_sync / complete

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for notifying sync completion. Prysm, Grandine, and Teku use 'NotifySyncComplete'. Lighthouse and Lodestar use 'EmitSyncCompleteEvent'.

### A-29: attestation_generate / all clients

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use diverse state names for error handling, duty skipping, and completion. For example, 'error_handling' (Prysm), 'beacon_node_unavailable' (Lighthouse), 'duty_missed' (Grandine), 'duty_skipped' (Teku), and 'record_missed_duty' (Lodestar) all represent similar outcomes of duty failure/skipping. Similarly, 'completing_duty' (Prysm), 'complete' (Lighthouse), 'duty_completed' (Grandine), 'attestation_published' (Teku), and 'done' (Lodestar) represent duty completion.

### A-30: attestation_generate / constructing_attestation_data

- **Guard**: `Attestation construction failure`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Teku uses 'AttestationDataIsInvalid' as a guard to signify failure in attestation data construction, while Prysm, Lighthouse, and Lodestar use 'NOT IsAttestationConstructionSuccessful'.

### A-31: attestation_generate / checking_slashing_protection

- **Guard**: `Slashing protection failure`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'NOT IsAttestationSlashingSafe' to indicate a slashing protection failure, whereas Lighthouse, Grandine, and Teku use 'AttestationIsSlashable' for the same condition. Lodestar uses 'AttestationIsSlashable' for the failure path and 'IsAttestationSlashingSafe' for the success path.

### A-32: attestation_generate / signing_attestation

- **Guard**: `Attestation signing success`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lodestar uses '!AttestationSigningFailed' as the success guard for signing, while other clients implicitly proceed on success or use 'IsValidatorAbleToSign' as a prerequisite for the action.

### A-33: attestation_generate / publishing_attestation

- **Guard**: `Attestation publishing success`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse and Lodestar use 'NOT AttestationPublishingFailed' as the success guard for publishing, while Prysm, Grandine, and Teku use a 'TRUE' guard or implicitly proceed.

### A-34: block_generate / awaiting_proposer_duty

- **Guard**: `ProposerDutyIsAssigned`
- **Clients involved**: 
- **Rename directive**: Different guards used to check for proposer duty assignment. Prysm, Grandine, Teku use 'ProposerDutyIsAssigned'. Lighthouse uses 'HasProposerDuties'. Lodestar uses 'HasProposerDuty'. Canonical: 'ProposerDutyIsAssigned'.

### A-35: block_generate / awaiting_proposer_duty

- **Guard**: `ProposerDutyIsAssigned`
- **Clients involved**: 
- **Rename directive**: Different actions to schedule/initiate block proposal. Prysm, Grandine, Lodestar use 'ScheduleBlockProposal'. Teku uses 'SubmitValidatorProposals, MonitorBlockProposalProgress'. Canonical: 'ScheduleBlockProposal'.

### A-36: block_generate / preparing_block_proposal

- **Guard**: `HasProposerDuty`
- **Clients involved**: 
- **Rename directive**: Variations in actions used to prepare payload attributes. Prysm uses 'PrepareBeaconProposer'. Lighthouse uses 'PrepareBeaconBlockBody, PreparePayloadAttributes, NotifyExecutionClientOfForkChoiceUpdate'. Grandine uses 'PreparePayloadAttributes, CollectEth1Data, ComputePayloadAttributes'. Teku uses 'PreparePayloadAttributes, ComputeRandaoReveal, GetGraffiti, SendForkchoiceUpdatedForProposal'. Lodestar uses 'PreparePayloadAttributes, NotifyExecutionClientOfForkChoiceUpdate'. Canonical: 'PreparePayloadAttributes'.

### A-37: block_generate / building_payload_attributes

- **Guard**: `ExecutionEngineReadyForPayloadAttributes`
- **Clients involved**: 
- **Rename directive**: Different guards used to check if the Execution Layer is ready for payload attributes/forkchoice update. Prysm, Teku use 'ExecutionEngineReadyForPayloadAttributes'. Grandine uses 'ElReportsValidForkchoiceState'. Canonical: 'ExecutionEngineReadyForPayloadAttributes'.

### A-38: block_generate / requesting_execution_payload

- **Guard**: `ShouldUseExternalBuilder`
- **Clients involved**: 
- **Rename directive**: Different guards used to determine if an external builder should be used. Prysm, Lighthouse, Grandine use 'ShouldUseExternalBuilder'. Teku, Lodestar use 'IsBuilderEnabled'. Canonical: 'IsBuilderEnabled'.

### A-39: block_generate / requesting_full_builder_payload

- **Guard**: `ExecutionPayloadIsAvailable`
- **Clients involved**: 
- **Rename directive**: Different actions used to retrieve the full builder payload. Prysm uses 'RetrieveFullPayloadFromBuilder'. Lighthouse uses 'RequestFullPayloadFromBuilder'. Grandine, Teku, and Lodestar use 'GetFullBuilderPayload'. Canonical: 'GetFullBuilderPayload'.

### A-40: block_generate / requesting_local_payload

- **Guard**: `ExecutionPayloadIsAvailable`
- **Clients involved**: 
- **Rename directive**: Different guards used to indicate local execution payload readiness. Prysm uses 'ExecutionPayloadIsAvailable'. Lighthouse, Grandine use 'ExecutionPayloadReady'. Teku uses 'ExecutionPayloadIsValid'. Lodestar uses 'LocalExecutionPayloadIsReady'. Canonical: 'ExecutionPayloadReady'.

### A-41: block_generate / assembling_beacon_block

- **Guard**: `IsDenebActive`
- **Clients involved**: 
- **Rename directive**: Different guards used to check if Deneb is active and requires blob sidecars. Prysm, Grandine use 'IsDenebActive'. Teku uses 'BlockRequiresBlobSidecars'. Canonical: 'IsDenebActive'.

### A-42: block_generate / assembling_beacon_block

- **Guard**: `IsDenebActive`
- **Clients involved**: 
- **Rename directive**: Different actions for generating KZG commitments and blob sidecars. Prysm uses 'GenerateBlobSidecars, GenerateKzgCommitments'. Lighthouse uses 'GenerateKzgCommitments, AttachBlobSidecars'. Grandine uses 'GenerateKzgCommitments, AttachBlobSidecars, EmbedKzgCommitmentsInBlock'. Teku uses 'GenerateBlobKzgProofs, AttachBlobSidecars'. Lodestar uses 'AttachBlobSidecars, GenerateKzgCommitments, EmbedKzgCommitmentsInBlock'. Canonical: 'GenerateKzgCommitments' and 'AttachBlobSidecars'.

### A-43: block_generate / signing_block

- **Guard**: `BlockIsNotSlashable`
- **Clients involved**: 
- **Rename directive**: Different guards used to check if the block passes slashing protection. Prysm, Grandine use 'BlockIsNotSlashable'. Teku, Lodestar use 'SlashingProtectionCheckPassed'. Canonical: 'SlashingProtectionCheckPassed'.

### A-44: block_generate / signing_block

- **Guard**: `BlockIsNotSlashable`
- **Clients involved**: 
- **Rename directive**: Different actions used to record/persist slashing protection data. Prysm uses 'RecordBlockForSlashingProtection'. Lighthouse uses 'CheckAndInsertBlockSlashingProtection'. Grandine, Teku, and Lodestar use 'PersistBlockToSlashingDB'. Canonical: 'PersistBlockToSlashingDB'.

### A-45: block_generate / broadcasting_block

- **Guard**: `TRUE`
- **Clients involved**: 
- **Rename directive**: Different actions used to publish the signed block to the network. Prysm uses 'BroadcastBeaconBlock, PublishBlock, PublishBlobSidecars'. Lighthouse uses 'SubmitBlindedBlockToBuilder, PublishBlindedBlock' (for blinded) or 'PublishBlock, PublishBlobSidecars' (for Deneb) or 'PublishBlock' (general). Grandine uses 'PublishSignedBlock, BroadcastBeaconBlock, PublishSignedBlockAndBlobSidecars'. Teku uses 'PublishBlock, PublishBlobSidecars'. Lodestar uses 'PublishBlock'. Canonical: 'PublishBlock'.

### A-46: aggregate / selection_proof_generation

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different names for the action of generating the aggregator selection proof.

### A-47: aggregate / collecting_attestations

- **Guard**: `AttestationsCollected`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different names for the action of including the validator's own attestation into the aggregate.

### A-48: aggregate / preparing_aggregate

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different names for the action of constructing the aggregate attestation object.

### A-49: aggregate / completing_duty

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different names for the action of unsubscribing from the attestation subnet.

### A-50: aggregate / completing_duty

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different names for the action of resetting the aggregation state for the slot.

### A-51: execute_layer_relation / initialization_or_connection_setup

- **Guard**: `IsExecutionClientConfigured`
- **Clients involved**: prysm, teku, lodestar
- **Rename directive**: Different guard names used to indicate the execution client is available or configured. Prysm uses 'IsExecutionClientConfigured', Teku uses 'IsExecutionClientConnected', and Lodestar uses 'ExecutionClientAvailable'.

### A-52: execute_layer_relation / initialization_or_connection_setup

- **Guard**: `IsExecutionClientConfigured`
- **Clients involved**: prysm, teku
- **Rename directive**: Different action names used for establishing a connection to the execution client. Prysm uses 'EstablishExecutionClientConnection' while Teku uses 'ConnectToExecutionClient'.

### A-53: execute_layer_relation / monitoring_or_operational

- **Guard**: `ExecutionEngineIsDisconnected`
- **Clients involved**: prysm, lighthouse, teku, lodestar
- **Rename directive**: Different guard names used to indicate the execution engine is disconnected or offline. Prysm uses 'ExecutionEngineIsDisconnected', Lighthouse uses 'ExecutionEngineIsOffline', Teku uses 'IsExecutionClientDisconnected', and Lodestar uses 'IsELClientOffline'.

### A-54: execute_layer_relation / monitoring_or_operational

- **Guard**: `IsExecutionLayerSyncing`
- **Clients involved**: prysm, lodestar
- **Rename directive**: Different guard names used to indicate the execution layer is syncing. Prysm uses 'IsExecutionClientSyncing' while Lodestar uses 'IsExecutionLayerSyncing'.

### A-55: execute_layer_relation / sending_new_payload

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, teku, lodestar
- **Rename directive**: Different action names and levels of granularity for sending new payload. Prysm uses 'CallEngineNewPayloadV4/V3', Lighthouse uses 'SendNewPayloadV4/V3WithBlobs/V3/V2/V1', while Teku and Lodestar use 'SendNewPayloadToEL'.

### A-56: execute_layer_relation / handling_new_payload_response

- **Guard**: `ExecutionPayloadStatusIsValid`
- **Clients involved**: prysm, lighthouse, teku, lodestar
- **Rename directive**: Different guard names used for 'payload status is valid'. Prysm uses 'IsPayloadStatusValid' while other clients use 'ExecutionPayloadStatusIsValid'.

### A-57: execute_layer_relation / handling_new_payload_response

- **Guard**: `ExecutionPayloadStatusIsValid`
- **Clients involved**: prysm, lighthouse, teku, lodestar
- **Rename directive**: Different action names used for processing new payload responses. Prysm and Teku use 'ProcessELNewPayloadResponse' while Lighthouse and Lodestar use 'ProcessExecutionPayloadStatus'.

### A-58: execute_layer_relation / handling_new_payload_response

- **Guard**: `IsPayloadStatusInvalid`
- **Clients involved**: prysm, lighthouse, teku
- **Rename directive**: Different action names used for rolling back the fork choice head. Prysm and Teku use 'RollbackForkChoiceHead' while Lighthouse uses 'RollbackForkChoiceToValidHead'.

### A-59: execute_layer_relation / handling_new_payload_response

- **Guard**: `ExecutionPayloadStatusIsSyncing`
- **Clients involved**: prysm, lighthouse, teku, lodestar
- **Rename directive**: Different guard names used for 'payload status is syncing'. Prysm uses 'IsPayloadStatusSyncing' while other clients use 'ExecutionPayloadStatusIsSyncing'.

### A-60: execute_layer_relation / sending_forkchoice_updated

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, teku, lodestar
- **Rename directive**: Different action names and levels of granularity for sending forkchoice updated. Prysm uses 'CallEngineForkchoiceUpdatedV4/V3', Lighthouse uses 'SendForkchoiceUpdatedV4/V3/V2/V1', Teku uses 'SendForkchoiceUpdated', and Lodestar uses 'SendEngineForkChoiceUpdatedV3'.

### A-61: execute_layer_relation / sending_forkchoice_updated

- **Guard**: `PayloadAttributesArePresent`
- **Clients involved**: prysm, lodestar
- **Rename directive**: Different action names for triggering payload building. Prysm uses 'TriggerPayloadBuild' while Lodestar uses 'TriggerPayloadBuilding'.

### A-62: execute_layer_relation / handling_fcu_response

- **Guard**: `ForkchoiceUpdatedPayloadStatusIsValid`
- **Clients involved**: prysm, lighthouse, teku, lodestar
- **Rename directive**: Different guard names used for 'forkchoice updated payload status is valid'. Prysm and Teku use 'ForkchoiceUpdatedPayloadStatusIsValid' while Lighthouse and Lodestar use 'ForkchoiceUpdateIsValid'.

### A-63: execute_layer_relation / handling_fcu_response

- **Guard**: `ForkchoiceUpdatedPayloadStatusIsValid`
- **Clients involved**: prysm, lighthouse, teku, lodestar
- **Rename directive**: Different action names for processing forkchoice updated responses. Prysm uses 'HandleForkchoiceUpdatedResponse', Teku and Lodestar use 'ProcessELForkchoiceUpdatedResponse', and Lighthouse uses 'NotifyELForkchoiceUpdated'.

### A-64: execute_layer_relation / handling_fcu_response

- **Guard**: `ForkchoiceUpdatedPayloadStatusIsValid`
- **Clients involved**: prysm, teku, lodestar
- **Rename directive**: Different action names for updating the execution layer's fork choice state. Prysm uses 'UpdateELForkchoiceState', Teku uses 'UpdateExecutionClientStatus', and Lodestar uses 'UpdateForkChoiceFromEL'.

### A-65: execute_layer_relation / requesting_payload

- **Guard**: `PayloadIdIsAvailable`
- **Clients involved**: prysm, teku
- **Rename directive**: Different action names for requesting execution payload. Prysm uses 'CallEngineGetPayloadV4' while Teku uses 'RequestExecutionPayload'.

### A-66: execute_layer_relation / handling_get_payload_response

- **Guard**: `IsGetPayloadResponseValid`
- **Clients involved**: prysm, teku, lodestar
- **Rename directive**: Different action names for retrieving or processing the execution payload. Prysm uses 'GetExecutionPayload', Teku uses 'ProcessEngineGetPayloadResponse', and Lodestar uses 'RetrieveExecutionPayload'.

### A-67: execute_layer_relation / optimistic_sync_management

- **Guard**: `ExecutionEngineIsSynced`
- **Clients involved**: prysm, teku
- **Rename directive**: Different guard names used to indicate the execution engine is synced. Prysm uses 'IsExecutionClientSynced' while Teku uses 'ExecutionEngineIsSynced'.

### A-68: execute_layer_relation / optimistic_sync_management

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, teku
- **Rename directive**: Different action names used for exiting optimistic sync mode. Prysm and Teku use 'ExitOptimisticSyncMode' while Lighthouse uses 'ExitOptimisticSync'.

### A-69: execute_layer_relation / optimistic_sync_management

- **Guard**: `ExecutionEngineIsSynced`
- **Clients involved**: prysm, teku
- **Rename directive**: Different action names used for revalidating optimistic blocks. Prysm uses 'RevalidateOptimisticBlocks' while Teku uses 'ValidateOptimisticallyImportedBlocks'.

### A-70: execute_layer_relation / optimistic_sync_management

- **Guard**: `OptimisticHeadIsTooDeep`
- **Clients involved**: prysm, lighthouse, teku, lodestar
- **Rename directive**: Different guard names used for 'optimistic head is too deep'. Prysm, Teku, and Lodestar use 'OptimisticHeadIsTooDeep' while Lighthouse uses 'IsOptimisticHeadTooDeep'.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (19)

#### B-1: initial_sync / N/A

- **Guard**: `IsBackfillNeeded`
- **Deviating client(s)**: prysm, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse, Grandine, and Teku incorporate explicit, multi-state backfill sync mechanisms within or directly following initial sync to fetch historical blocks. Prysm and Lodestar do not show explicit backfill states or transitions within their 'initial_sync' workflows.
- **⚠️ Security Note**: Backfill sync is essential for retrieving older historical blocks that might not be available through standard range sync. Clients lacking an explicit backfill mechanism, or integrating it insufficiently, might have incomplete historical chain data. This could impair their ability to serve historical requests, perform full chain validation, or recover from very deep reorgs, although it does not pose an immediate consensus failure risk.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `SyncManager::poll` L[458, 475]

#### B-2: regular_sync / Block Pre-Validation

- **Guard**: `BlockIsFromFutureSlot (Prysm, Lighthouse, Grandine); !IsBlockFromFutureSlot (Teku, inverted logic in acceptance guard)`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku
- **Description**: Prysm, Lighthouse, and Grandine buffer blocks that are from a future slot to process them later when they become timely. Teku, however, rejects blocks that are from a future slot as part of its initial block_gossip_validation.
- **⚠️ Security Note**: Buffering future blocks can consume memory and potentially open a denial-of-service vector if an adversary floods the node with many future blocks. While these blocks are typically pruned, a large enough, sustained attack could impact node performance. Rejecting them immediately, as Teku does, mitigates this specific DoS vector but might increase the chance of missing a valid block if system clocks are not perfectly synchronized or if there's a minor network delay for an early-arriving block that becomes timely very quickly. Teku's IsGossipBlockWithinAcceptableAdvance guard might mitigate this for small deviations.

#### B-3: regular_sync / Fork Choice Update

- **Guard**: `OptimisticHeadIsInvalid (Prysm)`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku
- **Description**: Prysm explicitly detects when the OptimisticHeadIsInvalid during a fork choice update and triggers a rollback of the optimistic state and a halt of optimistic sync. Lighthouse, Grandine, and Teku do not show an explicit state or transition for this specific condition in their provided regular_sync workflow.
- **⚠️ Security Note**: Explicitly detecting and rolling back an invalid optimistic head is crucial for maintaining chain integrity and recovering from potential attacks. If other clients implicitly handle this or lack a robust mechanism, they could temporarily follow an invalid optimistic chain, leading to consensus issues or potential slashing risk if they attest to an invalid head before it's fully validated.

#### B-4: regular_sync / Attestation Processing

- **Guard**: `IsAttestationBlockOrStateMissing (Prysm); Attestation Head Known Check (Lighthouse, inverted for rejection); IsAttestationBlockKnown (Grandine); AttestationHeadIsKnown (Teku)`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku
- **Description**: Prysm explicitly requests missing block or state data for attestations that refer to unknown blocks/states. Lighthouse, Grandine, and Teku appear to reject or effectively drop attestations if the head block (or state) is not known or available during their validation/processing phase, without initiating a specific lookup for the missing context.
- **⚠️ Security Note**: Prysm's proactive fetching of missing attestation context improves its ability to incorporate valid attestations that arrive before their referenced blocks/states have fully propagated. Clients that reject such attestations might experience lower attestation inclusion rates or slightly delayed finality under network conditions where blocks and attestations arrive out of ideal order, potentially leading to minor consensus divergence or reduced participation.

#### B-5: attestation_generate / processing_attestation_data_response / attestation_data_optimistic_head

- **Guard**: `AttestationHeadIsOptimistic`
- **Deviating client(s)**: prysm, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Teku explicitly check if 'AttestationHeadIsOptimistic' after fetching attestation data and skip the duty if it is. Prysm, Grandine, and Lodestar do not have an explicit state or guard checking for an optimistic head at this stage of the workflow.
- **⚠️ Security Note**: Attesting to an optimistic head that is later reorged or found to be invalid (e.g., due to an invalid execution payload) could lead to validator slashing for equivocation or invalid votes. The absence of an explicit check in Prysm, Grandine, and Lodestar at this critical stage increases the risk of inadvertently attesting to an unsafe head, potentially causing consensus failures or validator penalties.
- **Evidence**:
  - lighthouse: `validator_client/src/attestation_service.rs` → `handle_attestation_duty` L[274, 277]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AttestationProductionDuty.java` → `produceAttestation` L[98, 100]

#### B-6: attestation_generate / Subnet Subscription

- **Guard**: `N/A`
- **Deviating client(s)**: prysm, lighthouse, grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: There is significant divergence in subnet subscription logic. Prysm computes and subscribes to the *attestation* subnet *after* slashing protection. Grandine computes and subscribes to the *attestation* subnet *after* attestation data is ready but *before* waiting for production time or checking slashing protection. Lighthouse subscribes to the *aggregator* subnet *after* duties are assigned. Teku and Lodestar do not explicitly show any subnet subscription in this workflow snippet.
- **⚠️ Security Note**: Incorrect timing, type (attestation vs. aggregator), or complete absence of subnet subscription can severely impact attestation propagation. Subscribing to the wrong subnet (e.g., aggregator for an individual attestation) can lead to inefficient gossip. Subscribing too late, or not at all (Teku, Lodestar in this snippet), could result in individual attestations not being effectively gossiped to the network, leading to missed attestations, reduced validator rewards, and potential inactivity penalties. This directly affects the liveness and efficiency of the attestation gossip network.

#### B-7: attestation_generate / checking_already_attested

- **Guard**: `HasAttested`
- **Deviating client(s)**: lighthouse, grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm explicitly checks if the validator has already attested for the current slot (`HasAttested`) before waiting for the attestation production time and fetching data. Lighthouse, Grandine, Teku, and Lodestar do not perform this explicit check at this early stage of the workflow.
- **⚠️ Security Note**: Failing to check if a validator has already attested for a given slot before preparing and signing a new attestation significantly increases the risk of double-signing, which is a slashable offense. While slashing protection mechanisms (`CheckAndInsertAttestationSlashingProtection`) exist later, an early check prevents unnecessary work, reduces the window of vulnerability, and provides an immediate exit for an already fulfilled duty, which is crucial for validator safety.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `submitAttestation` L[95, 96, 97, 98]

#### B-8: attestation_generate / signing_attestation

- **Guard**: `N/A`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine and Teku call `RecordSlashingProtectionAttestation` (or similar) immediately *after* signing the attestation. In contrast, Prysm, Lighthouse, and Lodestar integrate the recording of slashing protection data as part of the `CheckAndInsertAttestationSlashingProtection` action, which occurs *before* the final signing step.
- **⚠️ Security Note**: Recording slashing protection *after* signing, but potentially before successful publishing, introduces a small window where a signed attestation exists but might not be fully protected against subsequent attempts to sign for the same slot if the recording step fails or is delayed. This could be problematic if the validator process crashes between signing and recording, allowing a restart to sign again, potentially leading to a slashable offense.

#### B-9: block_generate / duty_monitor_and_prepare

- **Guard**: `ProposerDutyIsAssigned`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine performs a comprehensive collection of block components (attestations, sync committee contributions, deposits, exits, slashings, bls to execution changes) during the initial duty monitoring and preparation phase. Other clients either defer these collections to later block assembly stages or do not explicitly list them at this early stage.
- **⚠️ Security Note**: Performing extensive collection early might slightly increase latency if some data isn't immediately available, or decrease it if data is pre-fetched. It does not introduce a direct consensus failure risk but could impact block production timeliness if pre-fetching fails or takes too long, potentially leading to missed blocks.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `ProposeBlock` L[243, 248]
  - grandine: `block_producer/BlockProductionManager.java` → `monitorAndPrepare` L[110, 150]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/BlockProductionDuty.java` → `performDuty` L[70, 76]

#### B-10: block_generate / update_el_forkchoice

- **Guard**: `EngineForkchoiceUpdatedPayloadStatusIsSyncing`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly processes an optimistic block ('ProcessBlockOptimistically') and transitions to a dedicated optimistic state ('el_fork_choice_updated_optimistic') if the Execution Layer reports 'EngineForkchoiceUpdatedPayloadStatusIsSyncing' after a forkchoice update. Other clients do not have this explicit optimistic path or action during the forkchoice update phase.
- **⚠️ Security Note**: Divergent handling of an EL reporting 'SYNCING' during a 'forkchoiceUpdated' call can lead to consensus issues. If Grandine proceeds optimistically while other clients halt block production, it could lead to chain splits, especially during periods of EL instability or sync. This could be exploited by an adversary to create different views of the chain, potentially leading to consensus failures or validator slashing if one client produces blocks on a chain that others deem invalid.
- **Evidence**:
  - grandine: `block_producer/ExecutionPayloadBuilder.java` → `sendForkChoiceUpdate` L[275, 295]

#### B-11: block_generate / generating_kzg_commitments

- **Guard**: `KzgCommitmentVerificationFailed`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm, Grandine, and Teku include explicit checks for KZG commitment verification failures or missing required blobs immediately after blob generation/processing for Deneb blocks. Lighthouse and Lodestar, however, do not feature these specific guards, instead relying on more general 'BlockAssemblyFailed' or similar catch-all failure conditions.
- **⚠️ Security Note**: Lack of explicit and immediate validation for KZG commitments or blob availability after generation could lead to the proposal of invalid Deneb blocks. If such blocks are broadcast, they would be rejected by other clients, resulting in a missed block for the proposer and potential slashing. Explicit checks are crucial for ensuring block validity and maintaining consensus.
- **Evidence**:
  - prysm: `validator/block/proposer.go` → `BuildBlockWithBlobs` L[366, 370]

#### B-12: block_generate / slashing_check

- **Guard**: `HasAlreadyProposedBlock`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku explicitly checks the 'HasAlreadyProposedBlock' guard to reject a block and fail the duty, which is a specific condition related to slashing protection. Other clients (Prysm, Lighthouse, Grandine, Lodestar) express this more generally using guards like 'BlockIsSlashable' or 'SlashingProtectionCheckFailed'.
- **⚠️ Security Note**: This is a minor difference in granularity. Teku being explicit about 'HasAlreadyProposedBlock' ensures that this specific slashing condition is checked. Other clients likely handle this within their broader slashing logic, but the explicit guard makes Teku's behavior more transparent for this specific case. No direct exploitation path is obvious from this difference alone.
- **Evidence**:
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/slashingprotection/SlashingProtectionBlockAttestationService.java` → `validateBlockProposal` L[70, 71]

#### B-13: aggregate / initializing

- **Guard**: `TRUE`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku's workflow starts directly at `selection_check` without explicit prior states for fetching aggregator duties or checking beacon node sync, unlike other clients (Lighthouse, Grandine, Lodestar) which have dedicated states for these preconditions.
- **⚠️ Security Note**: This is likely an architectural difference in how the workflow is represented or how responsibilities are delegated. If Teku's `selection_check` implicitly handles duty fetching or if the broader system ensures these preconditions, then there's no security risk. However, if Teku *actually* skips these checks, it could lead to the client attempting to aggregate without duties or while unsynced, potentially publishing invalid attestations or missing duties, but this would likely be caught by later validation or result in missed duties rather than consensus failure. Given the lack of specific guards/actions indicating missing checks, it's considered minor.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `RunAggregator` L[88]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::spawn_aggregation_service` L[110, 112]
  - grandine: `beacon_node/validator_client/src/duties/aggregate.rs` → `check_aggregator_selection` L[140, 142]
  - teku: `validator/client/src/main/java/org/hyperledger/teku/validator/client/duties/AggregationDuty.java` → `performDuty` L[67, 71]
  - lodestar: `packages/validator/src/services/duties/attestationDuty.ts` → `fetchAggregatorDuties` L[75, 80]

#### B-14: aggregate / process_duty

- **Guard**: `HasValidatorAlreadyAggregated`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse checks `HasValidatorAlreadyAggregated` as an early exit condition before performing the aggregator selection check, whereas other clients like Prysm, Grandine, Teku, and Lodestar do not explicitly show this early check in their LSGs before proceeding to selection.
- **⚠️ Security Note**: This is primarily an optimization to avoid redundant work. Not having this early check would mean a validator might proceed further in the aggregation process only to find out later they've already aggregated, leading to wasted computation and network resources, but not a consensus failure or exploitable vulnerability.
- **Evidence**:
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::_do_aggregation` L[396, 400]

#### B-15: aggregate / signing_aggregate

- **Guard**: `AggregateAttestationIsReadyToSign`
- **Deviating client(s)**: prysm, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Lodestar explicitly perform `RecordAggregateAndProofSlashingProtection` before publishing the aggregate attestation. Prysm, Grandine, and Teku do not explicitly list this action in their LSGs, which is a critical step for preventing double-signing and subsequent slashing.
- **⚠️ Security Note**: Failing to record aggregate and proof for slashing protection creates a direct vulnerability. A validator could potentially be tricked into signing and publishing multiple aggregate attestations for the same slot, leading to slashing. This could be exploited by an adversary to cause a validator to be slashed, or more broadly, to undermine the integrity of attestation aggregation if multiple validators are affected. This is a direct risk to validator safety and chain security.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `RunAggregator` L[150]
  - lighthouse: `validator_client/src/validator_store.rs` → `get_signed_aggregate_and_proof` L[147, 161]
  - grandine: `beacon_node/validator_client/src/duties/aggregate.rs` → `build_and_prepare_aggregate` L[258, 260]
  - lodestar: `packages/validator/src/services/duties/attestationDuty.ts` → `onSlot` L[129, 131]

#### B-16: aggregate / signing_aggregate

- **Guard**: `IsAggregateSlashingProtected`
- **Deviating client(s)**: prysm, grandine, teku, lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar uses `IsAggregateSlashingProtected` as a guard for the transition into the signing aggregate state, indicating an explicit check for slashing safety before signing. Other clients either assume this or handle slashing protection recording after signing (Lighthouse).
- **⚠️ Security Note**: This is a proactive check to ensure the aggregate is safe to sign. While not performing this check *before* signing could theoretically lead to signing a slashable aggregate, the primary protection comes from *recording* the signed aggregate (which Lighthouse and Lodestar do). If the recording is done correctly, the risk is mitigated. It's a difference in timing of a safety check, not its absence.
- **Evidence**:
  - lodestar: `packages/validator/src/services/attestation.ts` → `signAggregateAndProof` L[130, 140]

#### B-17: aggregate / ready_for_publication

- **Guard**: `AttestationPublishingWindowOpen`
- **Deviating client(s)**: prysm, lighthouse, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly uses `AttestationPublishingWindowOpen` as a guard before publishing the aggregate and handles `AggregatePublishingWindowClosed` as a missed duty. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not explicitly show this guard in their LSGs, potentially allowing attempts to publish outside the optimal window.
- **⚠️ Security Note**: Publishing outside the optimal window might lead to the aggregate being considered untimely or not included by other nodes, reducing its effectiveness and potentially impacting validator rewards. However, it's unlikely to cause consensus failure or slashing, as the aggregate would still be valid if it meets other criteria. It's more of an efficiency and timeliness concern.
- **Evidence**:
  - grandine: `beacon_node/validator_client/src/duties/aggregate.rs` → `prepare_for_publication` L[298, 300]

#### B-18: execute_layer_relation / execute_layer_relation.init

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine's workflow consists only of an 'init' state transitioning immediately to a 'done' terminal state, indicating a complete absence of execution layer interaction logic, unlike all other clients.
- **⚠️ Security Note**: A client without any execution layer relation logic cannot participate in block production or validation, leading to consensus failure or network partition if such a client were to attempt to run. This is a fundamental architectural divergence.
- **Evidence**:
  - prysm: `beacon-chain/execution/service.go` → `StartExecutionService` L[82, 85]
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `process_new_payload_request` L[140, 150]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionLayerManagerImpl.java` → `sendForkChoiceUpdate` L[420, 425]
  - lodestar: `packages/beacon-node/src/execution/engine/executionService.ts` → `monitorElStatus` L[282, 285]

#### B-19: execute_layer_relation / execute_layer_relation.awaiting_payload_status

- **Guard**: `ExecutionPayloadStatusIsInvalid`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Lighthouse explicitly calls 'PenalizePeer' for 'ExecutionPayloadStatusIsInvalid', 'ExecutionPayloadStatusIsInvalidBlockHash', and 'ExecutionPayloadStatusIsInvalidTerminalBlock'. Other clients do not explicitly model peer penalization in this state for these conditions.
- **⚠️ Security Note**: Failing to penalize peers that disseminate invalid blocks (as reported by the EL) could allow malicious actors to flood the network with bad blocks without consequence, potentially leading to increased processing load, fork choice instability, or even consensus splits if nodes accept invalid blocks due to a lack of proper peer scoring. Lighthouse's explicit penalization helps mitigate this risk.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/engine_api.rs` → `handle_new_payload_response` L[660, 670]
  - lodestar: `packages/beacon-node/src/execution/engine/executionService.ts` → `handleNewPayloadResponse` L[437, 445]

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (49)

#### B-20: initial_sync / N/A

- **Guard**: `N/A`
- **Deviating client(s)**: prysm, lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Peer penalization and retry strategies for invalid/malformed range sync responses or block batches differ significantly across clients. Grandine, Teku, and Lodestar employ more explicit and aggressive peer removal strategies (e.g., 'BanPeer', 'DisconnectPeer', 'BlacklistPeerForSync') tied directly to repeated bad responses or exceeding penalty thresholds. Prysm and Lighthouse penalize and retry, but their explicit peer banning/disconnecting logic in these error flows is less detailed or implied at a higher level. Lighthouse also initiates unknown block parent lookups, and Lodestar invalidates descendants for invalid payload status.
- **⚠️ Security Note**: Inconsistent peer penalization strategies can impact network resilience and security. Clients that are too lenient might waste resources processing bad data from persistent malicious peers, potentially slowing down sync or making them susceptible to Sybil attacks. More aggressive banning/disconnecting mechanisms (as seen in Grandine, Teku, Lodestar) offer stronger defense against sustained attacks, preventing malicious actors from continuously feeding invalid data. Conversely, overly aggressive penalization might disconnect legitimate but slow/buggy peers.

#### B-21: initial_sync / N/A

- **Guard**: `IsOptimisticSyncStalled`
- **Deviating client(s)**: prysm, lighthouse, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku explicitly handles optimistic sync stalling with dedicated states and actions ('HaltOptimisticSync', 'FailSyncAndReset') to recover. Lighthouse and Grandine integrate optimistic block import but do not show explicit error handling for optimistic sync specific failures within the provided states. Prysm does not show explicit optimistic sync integration in this workflow. Lodestar handles 'PayloadStatusIsInvalid', which is related but not identical to general optimistic sync stalling.
- **⚠️ Security Note**: A client that does not explicitly detect and recover from a stalled optimistic sync might get stuck in an unfinalized state or continue to process invalid optimistic blocks indefinitely. This could lead to the client falling out of sync with the canonical chain or unknowingly following a manipulated chain if the optimistic assumptions are violated and not properly handled. Teku's explicit recovery path for stalled optimistic sync enhances its robustness against such scenarios.
- **Evidence**:
  - teku: `beacon/sync/RangeSyncService.java` → `handleFailure` L[302, 306]

#### B-22: initial_sync / N/A

- **Guard**: `IsCheckpointSyncRequired`
- **Deviating client(s)**: prysm, lighthouse, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku features a distinct and explicit checkpoint sync path as an initial sync mode, including states for fetching, verifying, and applying checkpoints, along with dedicated error handling. Other clients (Prysm, Lighthouse, Grandine, Lodestar) do not show an explicit, multi-state checkpoint sync flow as a primary initial sync mechanism within their 'initial_sync' workflows, primarily focusing on range sync.
- **⚠️ Security Note**: While primarily an architectural difference, the absence of an explicit checkpoint sync path in some clients might imply a greater reliance on range sync from genesis, which could theoretically be more susceptible to initial sync attacks if an adversary can manipulate the network's view of the chain from very early blocks. Checkpoint sync, when implemented correctly with trusted sources, provides a strong trust anchor for faster and more secure initial synchronization.
- **Evidence**:
  - teku: `beacon/sync/InitialSyncService.java` → `doSync` L[143, 145]

#### B-23: initial_sync / N/A

- **Guard**: `ChainReorgDetected`
- **Deviating client(s)**: lodestar, prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Teku respond to detected reorgs (or finalized checkpoint changes) during initial sync by aggressively abandoning and restarting sync from a new checkpoint ('AbandonSyncAndRestartFromNewCheckpoint', 'FailSyncAndReset'). Grandine resets its sync chain and restarts sync. In contrast, Lodestar attempts to 'ReorganizeChain' and 'UpdateSyncTargetFromGossip' without immediately abandoning the entire initial sync process. Prysm does not show explicit reorg handling within its 'initial_sync' workflow.
- **⚠️ Security Note**: Handling reorgs during initial sync is critical for chain security. Lodestar's approach of attempting to 'ReorganizeChain' on a partially synced, unfinalized chain carries a higher risk. If the reorganization logic is not robust enough for this state, an adversary could exploit it by presenting a continuously reorging malicious chain, preventing the client from ever syncing to the canonical chain. The more aggressive 'abandon and restart' or 'reset sync' strategies adopted by Lighthouse, Grandine, and Teku are safer for initial sync, as they ensure the client re-establishes a trusted path from a known good state, reducing the attack surface for chain manipulation.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `SyncManager::poll` L[488, 494]

#### B-24: regular_sync / Block Pre-Validation

- **Guard**: `Varies significantly by client, e.g., Teku's compound guard: IsGossipBlockTimely AND IsGossipBlockNew AND IsGossipBlockWithinAcceptableAdvance AND !IsBlockFromFutureSlot AND !IsBlockAlreadyKnown AND GossipBlockHasValidSignature AND IsGossipBlockFromCorrectProposer AND GossipBlockHasValidForkVersion AND GossipBlockHasValidExecutionPayload AND GossipBlockBlobsAreFullyAvailable`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku
- **Description**: Teku performs a very extensive set of pre-validation checks on gossip blocks within a single block_gossip_validation state, including timeliness, novelty, acceptable advance, future slot, known status, signature, proposer, fork version, execution payload validity, and blob availability. Other clients (Prysm, Lighthouse, Grandine) spread these checks across multiple states or defer some until later in the import pipeline.
- **⚠️ Security Note**: Teku's aggressive early validation may enhance DoS resilience by quickly discarding invalid blocks, but it also means a single validation failure leads to immediate rejection. This could be less forgiving to network latency or temporary data unavailability (e.g., blobs/payload not yet propagated) compared to clients that defer checks. Such differences could lead to temporary consensus discrepancies on block validity, potentially causing minor forks or delays in processing valid blocks.

#### B-25: regular_sync / Block Import Decision

- **Guard**: `BlockIsOptimistic (Prysm); IsBlockOptimistic (Lighthouse); BlockIsOptimistic AND ExecutionEngineIsSyncing (Teku)`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku
- **Description**: Teku explicitly gates optimistic block import on ExecutionEngineIsSyncing. Prysm marks the block optimistic after successful import if BlockIsOptimistic is true. Lighthouse marks it optimistic during pre-processing. Grandine's explicit path for optimistic blocks is not clearly defined in the provided states for regular_sync.
- **⚠️ Security Note**: Teku's condition ExecutionEngineIsSyncing implies it only imports blocks optimistically if its execution client is still syncing. If the EL is considered synced, Teku might expect full validation, which could prevent it from processing optimistic blocks under certain network conditions. This could lead to temporary forks if other clients (Prysm, Lighthouse) import optimistic blocks while Teku's EL is deemed 'synced' but hasn't yet caught up to the CL's optimistic head, potentially causing consensus issues.

#### B-26: regular_sync / Blob Sidecar Buffering

- **Guard**: `BlockForBlobSidecarIsUnknown (Teku)`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku
- **Description**: Teku explicitly handles orphaned blob sidecars (where the corresponding block is not yet known) by queuing them and initiating an unknown block lookup. Prysm, Lighthouse, and Grandine do not have an explicit state or transition for this specific scenario in their provided workflows; their flows imply blob sidecars are processed only when the block is known or buffered generically.
- **⚠️ Security Note**: Teku's proactive lookup for parent blocks of orphaned sidecars improves data availability. Clients that drop or passively buffer orphaned sidecars without actively seeking their parent might experience delays in block processing or data availability issues, potentially leading to temporary consensus discrepancies or reduced network robustness under challenging propagation conditions.

#### B-27: checkpoint_sync / checkpoint_sync.initialize

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse has a 'TRUE' transition from 'initialize' to 'initial_sync.initialize' (another workflow), indicating a fallback to a general initial sync if checkpoint sync isn't enabled or as a default path. Other clients either explicitly check for 'IsCheckpointSyncEnabled' or proceed directly to fetching within the checkpoint sync workflow.
- **⚠️ Security Note**: This architectural difference implies Lighthouse might defer to a different initial sync strategy if checkpoint sync is not configured or fails. This could lead to different network bootstrapping times or initial state validation, potentially making it more resilient to checkpoint sync specific issues but also introducing a different set of assumptions for its fallback initial sync, which an adversary could exploit if that fallback path is less secure or efficient.
- **Evidence**:
  - lighthouse: `N/A` → `N/A` L[]

#### B-28: checkpoint_sync / checkpoint_sync.fetching_checkpoint

- **Guard**: `CheckpointFetchFailed`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku immediately transitions to 'failed' and calls 'FailSyncAndReset' upon 'CheckpointFetchFailed'. Other clients (Prysm, Lighthouse, Grandine, Lodestar) implement a retry mechanism, incrementing an attempt counter and transitioning to a retry state.
- **⚠️ Security Note**: A client that fails immediately on the first fetch error is more susceptible to transient network issues or temporary unavailability of a checkpoint source. An adversary could potentially cause a denial of service (DoS) by temporarily blocking access to the checkpoint API/peers, causing Teku clients to fail their sync while other clients would retry and eventually succeed. This could lead to network partitioning or chain stalls if a significant portion of the network runs Teku and is targeted.
- **Evidence**:
  - teku: `N/A` → `N/A` L[]

#### B-29: checkpoint_sync / checkpoint_sync.fetch_checkpoint

- **Guard**: `MaxCheckpointRetriesReached`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar checks for 'MaxCheckpointRetriesReached' directly from the 'fetch_checkpoint' state, leading to 'failed'. Other clients generally transition to a dedicated retry state where this check is performed.
- **⚠️ Security Note**: This is a minor architectural difference. While it leads to failure, the condition itself ('MaxCheckpointRetriesReached') is a valid failure point. The security impact is minimal compared to Teku's immediate failure. It just means the decision point for max retries is earlier in the flow, possibly skipping some specific retry logic that might be present in a dedicated retry state.
- **Evidence**:
  - lodestar: `N/A` → `N/A` L[]

#### B-30: checkpoint_sync / checkpoint_sync.handle_fetch_error_retry

- **Guard**: `CheckpointSourceIsConfigured`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly includes 'FallbackToNextCheckpointSource' as an action when retrying fetch, suggesting it cycles through multiple configured checkpoint sources. Other clients generally only 'RetryCheckpointFetch' or 'RetryCheckpointSync', implying they retry with the same source or rely on a different mechanism for source selection.
- **⚠️ Security Note**: The ability to fall back to an alternate checkpoint source could make Grandine more resilient to DoS attacks targeting a specific checkpoint provider. However, if the fallback mechanism itself is flawed (e.g., prioritizes less secure sources, or if all configured sources are compromised), it could introduce other risks. This is a difference in resilience strategy rather than a direct vulnerability.
- **Evidence**:
  - grandine: `N/A` → `N/A` L[]

#### B-31: checkpoint_sync / checkpoint_sync.retry_fetch_checkpoint

- **Guard**: `NoCheckpointSyncPeerAvailable`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar directly fails if no checkpoint sync peer is available from the retry state. Other clients might loop back to fetch or rely on implicit peer discovery as part of their retry strategy.
- **⚠️ Security Note**: A client that fails if no peer is available for checkpoint sync might be more vulnerable to network isolation or eclipse attacks where an adversary prevents the client from connecting to legitimate peers. Other clients might have more robust peer discovery and selection mechanisms before giving up, or their retry logic might implicitly handle peer unavailability by retrying the fetch, which would involve peer selection.
- **Evidence**:
  - lodestar: `N/A` → `N/A` L[]

#### B-32: checkpoint_sync / checkpoint_sync.verify_trusted_data

- **Guard**: `CheckpointIsVerified AND WeakSubjectivityCheckPassed`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse explicitly performs 'ValidateCheckpointStateContent' and 'ValidateCheckpointSignature' as actions upon successful WS check. While other clients also verify the checkpoint (e.g., 'VerifyCheckpoint'), these specific explicit actions are only present in Lighthouse.
- **⚠️ Security Note**: If other clients' 'VerifyCheckpoint' or 'WeakSubjectivityCheckPassed' guards do not encompass the full scope of 'ValidateCheckpointStateContent' and 'ValidateCheckpointSignature', they might be vulnerable to accepting a checkpoint with valid WS parameters but malformed content or an invalid signature (e.g., a valid-looking signature from an incorrect key). This could lead to a client syncing to an invalid chain. Lighthouse's explicit checks provide an additional layer of security.
- **Evidence**:
  - lighthouse: `N/A` → `N/A` L[]

#### B-33: checkpoint_sync / checkpoint_sync.initialize_anchor_state

- **Guard**: `TRUE`
- **Deviating client(s)**: prysm, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse, Grandine, and Teku explicitly persist the anchor state (e.g., 'PersistAnchorState', 'StoreCheckpointAnchor', 'StoreCheckpointState', 'CommitState') after initialization. Prysm only 'ApplyCheckpointToState' and Lodestar only 'SetCheckpointSyncAnchor'.
- **⚠️ Security Note**: A delay or lack of explicit persistence of the anchor state could make a client more vulnerable to data loss or corruption if it crashes immediately after checkpoint sync initialization but before the state is fully written. Upon restart, it might need to restart checkpoint sync entirely, potentially leading to longer sync times or increased network load. This is primarily a robustness/recovery difference rather than a direct consensus risk.
- **Evidence**:
  - prysm: `N/A` → `N/A` L[]
  - lodestar: `N/A` → `N/A` L[]

#### B-34: checkpoint_sync / checkpoint_sync.check_backfill_needed

- **Guard**: `AnchorIsGenesis`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly checks 'AnchorIsGenesis' to determine if backfill can be skipped and proceeds directly to completion. Other clients rely on a generic 'TRUE' or 'NOT IsBackfillRequired' to skip backfill.
- **⚠️ Security Note**: This is a minor logical difference. If the anchor is genesis, then there is no historical data to backfill. Grandine makes this explicit. Other clients' 'IsBackfillRequired' logic should ideally return false in this case. No direct security risk, but a minor difference in how the 'no backfill' condition is expressed.
- **Evidence**:
  - grandine: `N/A` → `N/A` L[]

#### B-35: checkpoint_sync / checkpoint_sync.backfill_determining_target

- **Guard**: `IsBackfillCompleted`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly calls 'SkipBlobDownloadBeyondDABoundary' upon backfill completion, suggesting it optimizes by not downloading blobs for old blocks. Other clients don't explicitly mention this action in the success path.
- **⚠️ Security Note**: This is an optimization for storage and network usage. Not skipping blob downloads for old blocks could lead to unnecessary resource consumption. While not a direct security vulnerability, it's a difference in resource management strategy. If other clients don't have this optimization, they might be more susceptible to resource exhaustion if an adversary floods the network with old blob data.
- **Evidence**:
  - grandine: `N/A` → `N/A` L[]

#### B-36: checkpoint_sync / checkpoint_sync.backfill_requesting

- **Guard**: `DataAvailabilityBoundaryReached`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly checks for 'DataAvailabilityBoundaryReached' to stop backfill and 'StopBackfill'. Other clients primarily rely on 'IsBackfillCompleted'.
- **⚠️ Security Note**: Stopping backfill at the data availability boundary is an efficiency measure. If other clients continue to request or expect historical blobs beyond this boundary, they might experience stalled syncs or unnecessary network requests. This difference could affect a client's resilience to historical data unavailability attacks, potentially leading to unnecessary resource consumption or sync failures if an adversary manipulates the availability of old blob data.
- **Evidence**:
  - lodestar: `N/A` → `N/A` L[]

#### B-37: checkpoint_sync / checkpoint_sync.complete

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse transitions to a specific state 'regular_sync.listen_for_gossip' in another workflow ('regular_sync') upon successful checkpoint sync completion. Other clients transition to 'regular_sync' in a more general sense (e.g., 'TransitionToRegularSync') or a terminal 'done'/'completed' state.
- **⚠️ Security Note**: This is an architectural difference in how control is passed to the next operational phase. While not a direct security vulnerability, a more explicit transition might offer better guarantees about the state of the client before it starts participating in gossip. If other clients' 'TransitionToRegularSync' doesn't immediately ensure gossip readiness, they might temporarily operate in a less secure or efficient state.
- **Evidence**:
  - lighthouse: `N/A` → `N/A` L[]

#### B-38: checkpoint_sync / checkpoint_sync.fail

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: On failure, Lighthouse transitions to 'initial_sync.initialize' (a state in another workflow). Other clients transition to a terminal 'done'/'failed' state.
- **⚠️ Security Note**: Attempting a different sync strategy after checkpoint sync failure could make Lighthouse more resilient to issues with checkpoint sync itself. However, if the fallback initial sync method is less secure or more resource-intensive, it could be exploited. For example, an adversary could deliberately cause checkpoint sync to fail, forcing Lighthouse onto a potentially slower or less secure initial sync path.
- **Evidence**:
  - lighthouse: `N/A` → `N/A` L[]

#### B-39: attestation_generate / Workflow Scope

- **Guard**: `N/A`
- **Deviating client(s)**: teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku and Lodestar's `attestation_generate` workflow is defined with terminal states ('attestation_published', 'duty_skipped', 'done'), indicating a single-shot process for a given duty. In contrast, Prysm, Lighthouse, and Grandine's workflows loop back to fetching duties, implying a continuous operation for validator duties within this workflow definition.
- **⚠️ Security Note**: If the overarching validator client design expects a continuous duty cycle, Teku and Lodestar would require an external mechanism to re-trigger attestation generation for subsequent duties. A failure in this external mechanism could lead to missed attestations, reduced validator rewards, and potential inactivity penalties. Conversely, if the workflow is strictly meant for a single duty, the looping clients might have implicit duty fetching logic that is not explicitly part of this workflow definition, which could lead to unexpected behavior or resource usage if not managed carefully.

#### B-40: attestation_generate / Fetching Attester Duties / Beacon Node Sync

- **Guard**: `AttesterDutyIsMissing / BeaconNodeIsRespondingForAttestation`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm re-loops to 'fetching_duties' after a wait if the Beacon Node is not responding or if AttestationDutyIsMissing. Lighthouse, Grandine, Teku, and Lodestar, however, transition to a 'duty skipped/missed' completion state under similar conditions, effectively giving up on the current duty.
- **⚠️ Security Note**: Prysm's retry mechanism (looping back after a wait) provides more resilience against transient Beacon Node issues or temporary duty unavailability, potentially reducing missed attestations. Other clients' immediate skipping of the duty could lead to more missed attestations in the face of temporary network or client instability. However, excessive retries could also delay processing of subsequent duties.

#### B-41: attestation_generate / awaiting_publication_window

- **Guard**: `AttestationPublishingWindowOpen / AttestationPublishingWindowClosed`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly waits for the 'AttestationPublishingWindowOpen' and checks for 'AttestationPublishingWindowClosed' before attempting to publish the attestation. Other clients do not show explicit guards or states for managing a specific publication window in this manner.
- **⚠️ Security Note**: While potentially ensuring optimal timing, explicitly waiting for a publishing window could lead to missed attestations if the window is very narrow or if the client experiences delays, causing it to fall outside the `AttestationPublishingWindowOpen` or hit `AttestationPublishingWindowClosed` before publishing. Other clients might publish immediately upon signing, relying on the network to handle timeliness, which could offer more robustness against timing issues at the cost of less precise timing control.

#### B-42: block_generate / handle_builder_bid_failure

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: If a builder bid fails and 'IsBuilderFallbackEnabled' is false, Lighthouse transitions to 'complete_duty_early', halting block production. In contrast, Prysm, Grandine, Teku, and Lodestar, under similar failure conditions, always attempt to fallback to requesting a local execution payload before considering skipping the block.
- **⚠️ Security Note**: If the builder network is critical for block profitability or liveness, and fallback is disabled, Lighthouse could miss blocks unnecessarily if builder bids fail. This could lead to lower validator rewards or, in a worst-case scenario during EL unresponsiveness, could contribute to chain stalls if a majority of validators run Lighthouse with fallback disabled. An adversary could target builder relays to cause Lighthouse clients to miss blocks.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `ProposeBlock` L[239, 240]
  - lighthouse: `validator_client/src/block_service.rs` → `BlockService::run_proposer_service` L[150, 160]
  - grandine: `block_producer/BlockProductionManager.java` → `startBlockProduction` L[100, 105]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/BlockProductionDuty.java` → `performDuty` L[77, 78]
  - lodestar: `packages/validator/src/services/block.ts` → `BlockService.run` L[212, 215]

#### B-43: block_generate / check_builder_circuit_breaker

- **Guard**: `BuilderCircuitBreakerIsTripped`
- **Deviating client(s)**: teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku and Lodestar explicitly check if the 'BuilderCircuitBreakerIsTripped' *before* attempting to request a builder bid, immediately falling back to a local payload if it is. Prysm checks this later, and Lighthouse/Grandine do not show an explicit early check, handling builder API failures more generally.
- **⚠️ Security Note**: An early check of the circuit breaker could make Teku and Lodestar more resilient to a misbehaving builder relay by preventing unnecessary requests. However, if the circuit breaker logic itself is flawed or too aggressive, it could lead to missed opportunities for more profitable blocks. This is more of a reliability/efficiency difference than a direct consensus risk unless the builder network is critical for chain liveness.
- **Evidence**:
  - prysm: `validator/block/proposer.go` → `AwaitBuilderBidOrFallback` L[291, 295]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/blockproducer/BlockProposalPreparer.java` → `preparePayload` L[115, 117]
  - lodestar: `packages/validator/src/services/block.ts` → `BlockService.selectPayloadSource` L[312, 320]

#### B-44: block_generate / awaiting_full_builder_payload

- **Guard**: `IsBuilderPayloadValid`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly calls 'UnblindExecutionPayload' and 'SendNewPayloadToEL' after receiving and validating a full builder payload. Other clients (Prysm, Lighthouse, Grandine, Teku) unblind the payload but do not explicitly list 'SendNewPayloadToEL' as an action at this specific point.
- **⚠️ Security Note**: Sending the new payload to the EL immediately after unblinding could be an optimization or a strict requirement for Lodestar's EL interaction model. If 'SendNewPayloadToEL' is critical for EL validation *before* block signing/broadcasting, then its explicit absence in other clients at this stage could be a minor risk, but it's more likely an implementation detail of the 'GetFullBuilderPayload' action for them.
- **Evidence**:
  - lodestar: `packages/validator/src/services/block.ts` → `BlockService.unblindAndSendPayloadToEl` L[440, 455]

#### B-45: block_generate / get_local_payload

- **Guard**: `ExecutionPayloadIsPending`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku explicitly fails block production and transitions to 'duty_missed' if the 'ExecutionPayloadIsPending'. Other clients (Prysm, Lighthouse, Grandine, Lodestar) do not explicitly list 'ExecutionPayloadIsPending' as a failure guard at this stage, instead primarily handling timeouts or unavailability.
- **⚠️ Security Note**: If the EL reports 'PENDING' for an extended period, Teku's behavior ensures it doesn't wait indefinitely, potentially preventing missed blocks due to a stalled EL. However, if 'PENDING' is a transient state that often resolves, Teku might miss blocks prematurely. This is a trade-off between responsiveness and patience, with minor security implications, primarily affecting validator rewards rather than consensus.
- **Evidence**:
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/blockproducer/BlockProposalPreparer.java` → `getPayload` L[158, 160]

#### B-46: block_generate / signing_block

- **Guard**: `IsExternalSignerConfigured`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly supports external signing (e.g., Web3Signer) via the 'IsExternalSignerConfigured' guard and 'SendSignRequestToExternalSigner' action, and handles 'Web3SignerRequestTimedOut' as a failure condition. Other clients do not explicitly detail external signer interactions within their block signing state.
- **⚠️ Security Note**: This is an architectural difference in how signing is handled. While external signers can introduce new attack vectors (e.g., MITM attacks on the signing request), the divergence itself doesn't inherently create a vulnerability but rather highlights differing security models. If an external signer is slow or compromised, Lodestar would be affected, whereas other clients relying solely on internal signing would not face the same specific issues.
- **Evidence**:
  - lodestar: `packages/validator/src/services/block.ts` → `BlockService.signBlock` L[622, 630]

#### B-47: block_generate / publish_block

- **Guard**: `IsBlindedBlock`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse explicitly differentiates publishing for blinded blocks ('IsBlindedBlock' -> 'SubmitBlindedBlockToBuilder, PublishBlindedBlock') and Deneb blocks ('IsDenebActive' -> 'PublishBlock, PublishBlobSidecars'). Other clients use more generic publishing actions that may handle these distinctions internally, but lack explicit state transitions for these specific block types at this level.
- **⚠️ Security Note**: This is an architectural difference in how block types are handled during publishing. If the generic 'PublishBlock' actions in other clients fail to correctly handle the specific requirements of blinded blocks (e.g., submitting to a builder relay) or Deneb blobs, it could lead to invalid blocks being broadcast or blocks not being seen by the network correctly. However, it's more likely these clients integrate the logic within their 'PublishBlock' action.
- **Evidence**:
  - lighthouse: `validator_client/src/block_service.rs` → `BlockService::build_and_publish_block` L[480, 490]

#### B-48: block_generate / skipping_block_proposal

- **Guard**: `TRUE`
- **Deviating client(s)**: prysm, grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Grandine conclude their block generation workflow in distinct terminal states ('done', 'duty_completed', 'duty_missed'). In contrast, Lighthouse, Teku, and Lodestar loop back to an initial state ('fetch_duties'/'idle') after completing or failing a block proposal, indicating a continuous duty monitoring loop within the workflow definition.
- **⚠️ Security Note**: This is an architectural difference in how the workflow is modeled (single pass vs. continuous loop). It doesn't directly introduce a security vulnerability but could affect how errors are handled in a continuous operational context. If Prysm or Grandine's terminal states imply a halt that isn't handled by an external loop, it could lead to missed future duties.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `ProposeBlock` L[239, 240]
  - lighthouse: `validator_client/src/block_service.rs` → `BlockService::run_proposer_service` L[150, 160]
  - grandine: `block_producer/BlockProductionManager.java` → `startBlockProduction` L[100, 105]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/BlockProductionDuty.java` → `performDuty` L[77, 78]
  - lodestar: `packages/validator/src/services/block.ts` → `BlockService.run` L[212, 215]

#### B-49: aggregate / selection_check

- **Guard**: `IsAggregatorSelected`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly calls `ComputeAttestationSubnetId` during the aggregator selection check and proof generation phase. Other clients either perform this implicitly or at a different point in the workflow.
- **⚠️ Security Note**: Computing the subnet ID is a necessary step for subscribing to the correct subnet. Performing it here is a logical placement. If other clients defer this, it's an architectural choice. No direct security risk unless the subnet ID is computed incorrectly or too late, which isn't indicated by the LSG.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `RunAggregator` L[98, 99]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::_do_aggregation` L[405, 418]
  - grandine: `beacon_node/validator_client/src/duties/aggregate.rs` → `check_aggregator_selection` L[135, 137]
  - teku: `validator/client/src/main/java/org/hyperledger/teku/validator/client/duties/AggregationDuty.java` → `performDuty` L[67, 71]
  - lodestar: `packages/validator/src/services/duties/attestationDuty.ts` → `onSlot` L[112, 119]

#### B-50: aggregate / fetching_attestations

- **Guard**: `AttestationsCollected`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku uses `RequestAggregatableAttestations` to obtain attestations, suggesting an active request model. Other clients (Prysm, Lighthouse, Grandine, Lodestar) use `CollectAttestationsForAggregation`, implying they gather from an already available pool.
- **⚠️ Security Note**: This difference in sourcing mechanism (pull vs. gather from local pool) is architectural. As long as the attestations are valid and timely, the method of acquisition doesn't inherently create a security vulnerability. It could affect performance or responsiveness if the request mechanism is slow, but not consensus directly.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `RunAggregator` L[124, 135, 138]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::collect_for_aggregation` L[779, 793]
  - teku: `validator/client/src/main/java/org/hyperledger/teku/validator/client/duties/AggregationDuty.java` → `performAggregation` L[78, 83]
  - lodestar: `packages/validator/src/services/duties/attestationDuty.ts` → `onSlot` L[121, 126]

#### B-51: aggregate / collecting_attestations

- **Guard**: `AggregationWindowIsActive`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine has a self-loop in its `collecting_attestations` state, continuously collecting attestations while `AggregationWindowIsActive`. Other clients collect attestations once and then transition based on whether attestations were collected or not.
- **⚠️ Security Note**: This indicates Grandine might be more proactive in gathering attestations over a window. This could lead to a more complete aggregate but might also consume more resources. It's an operational difference, not a consensus divergence that could be exploited.
- **Evidence**:
  - grandine: `beacon_node/validator_client/src/duties/aggregate.rs` → `collect_attestations_loop` L[215, 217]

#### B-52: aggregate / collecting_attestations

- **Guard**: `AttestationsCollected`
- **Deviating client(s)**: lighthouse, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm, Grandine, and Lodestar explicitly list an action to include the validator's own attestation (`IncludeOwnAttestation` or `IncludeOwnAttestationInAggregate`). Lighthouse does not explicitly list this action in its `collecting_attestations` state's successful transition. Teku's `RequestAggregatableAttestations` might handle this implicitly.
- **⚠️ Security Note**: Omitting one's own attestation would reduce the aggregate's effectiveness and potentially impact reward calculations. However, it's a common operation, and it's highly likely to be handled implicitly by Lighthouse (e.g., within `CollectAttestationsForAggregation` or `CombineAttestationsIntoAggregate`) and Teku. If it were truly missing, it would be a major issue, but based on the LSG, it's a difference in verbosity.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `RunAggregator` L[124, 135, 138]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::collect_for_aggregation` L[779, 793]
  - teku: `validator/client/src/main/java/org/hyperledger/teku/validator/client/duties/AggregationDuty.java` → `performAggregation` L[78, 83]
  - lodestar: `packages/validator/src/services/duties/attestationDuty.ts` → `onSlot` L[121, 126]

#### B-53: aggregate / preparing_aggregate

- **Guard**: `AggregateAttestationIsReadyToSign`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: In Grandine, the `SignAggregateAndProof` action is executed on the transition from `preparing_aggregate` to `signing_aggregate`. In other clients, the signing action is typically executed within the `signing_aggregate` state or on the transition *from* it.
- **⚠️ Security Note**: This is an architectural difference in state transition and action placement. It doesn't inherently introduce a security vulnerability as long as the signing operation is correctly performed and validated. It could indicate a slightly different internal model for state progression but no direct exploit path.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `RunAggregator` L[150]
  - lighthouse: `validator_client/src/validator_store.rs` → `get_signed_aggregate_and_proof` L[147, 161]
  - grandine: `beacon_node/validator_client/src/duties/aggregate.rs` → `build_and_prepare_aggregate` L[258, 260]
  - lodestar: `packages/validator/src/services/duties/attestationDuty.ts` → `onSlot` L[129, 131]

#### B-54: aggregate / check_duplicate_aggregate

- **Guard**: `IsAggregateAttestationUnique`
- **Deviating client(s)**: prysm, grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse includes an explicit `check_duplicate_aggregate` state with the `IsAggregateAttestationUnique` guard to prevent publishing redundant aggregate attestations. Other clients (Prysm, Grandine, Teku, Lodestar) do not show an explicit check for aggregate uniqueness in their workflow before signing and publishing.
- **⚠️ Security Note**: While the network's gossip validation rules should filter out duplicate aggregate attestations, a client that consistently publishes duplicates without an internal check could be penalized by peers (e.g., via peer scoring) for spamming. This could lead to a client being eclipsed or disconnected from a healthy peer set, impacting its ability to participate in consensus. An adversary could potentially exploit clients that don't perform this check by manipulating their local view of attestations to cause them to publish duplicates, leading to peer penalties.
- **Evidence**:
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::_do_aggregation` L[456, 458]

#### B-55: aggregate / published

- **Guard**: `terminal`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku's `aggregate` workflow ends in one of several terminal states (`published`, `not_selected`, `no_attestations_collected`, `signing_failed`, `publishing_failed`), implying a single-shot execution for an aggregation duty. In contrast, Prysm, Lighthouse, Grandine, and Lodestar loop back to an earlier state (e.g., `selection_check`, `wait_for_next_slot`, `idle`, `fetching_duties`) to continue processing duties for subsequent slots within the same workflow instance.
- **⚠️ Security Note**: This is an architectural difference in how the workflow is modeled—as a single finite process per duty vs. a continuous loop for all duties. It doesn't inherently pose a security risk as long as duties are picked up correctly in subsequent iterations or by a managing process. It could affect resource management (e.g., if a new workflow instance is spawned for every duty in Teku's case) but not consensus integrity.

#### B-56: aggregate / duty_completed

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm, Lighthouse, and Lodestar explicitly clear or reset the aggregation state (e.g., collected attestations, aggregator pool) upon completion or error. Grandine and Teku do not explicitly list such cleanup actions in their `duty_completed`/`duty_missed` or terminal states.
- **⚠️ Security Note**: Failure to clear state might lead to stale data being used in subsequent aggregation attempts, potentially resulting in invalid attestations or re-publishing old ones. However, typically, attestations are slot-specific, and new duties would naturally start with a fresh collection. If not properly managed, it could increase the chance of publishing duplicates (though `IsAggregateAttestationUnique` check, where present, would mitigate this). It's an efficiency/correctness concern rather than a direct exploit.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `RunAggregator` L[88]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::spawn_aggregation_service` L[110, 112]
  - grandine: `beacon_node/validator_client/src/duties/aggregate.rs` → `check_aggregator_selection` L[140, 142]
  - teku: `validator/client/src/main/java/org/hyperledger/teku/validator/client/duties/AggregationDuty.java` → `performDuty` L[67, 71]
  - lodestar: `packages/validator/src/services/duties/attestationDuty.ts` → `fetchAggregatorDuties` L[75, 80]

#### B-57: execute_layer_relation / exec_layer.monitoring_health

- **Guard**: `ElReportsInvalidTerminalBlock`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Prysm immediately halts the node on receiving an 'ElReportsInvalidTerminalBlock' signal from the execution client during health monitoring. Other clients (e.g., Lighthouse) handle invalid terminal block statuses within payload processing but do not show a direct node shutdown from their monitoring states based on this specific EL report.
- **⚠️ Security Note**: Halting the node on an invalid terminal block report from the EL could be a safety mechanism to prevent operating on a divergent chain. However, if the EL report is erroneous or transient, it could lead to unnecessary node downtime or eclipse attacks if an adversary can trigger such a report. The severity depends on the reliability of the EL's 'InvalidTerminalBlock' report.
- **Evidence**:
  - prysm: `beacon-chain/execution/health_monitor.go` → `MonitorExecutionClientHealth` L[69, 72]

#### B-58: execute_layer_relation / execute_layer_relation.operational

- **Guard**: `ExecutionEngineCircuitBreakerIsOpen`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Teku initiates 'FallbackToLocalPayload' when the 'ExecutionEngineCircuitBreakerIsOpen'. Prysm, under the same condition, only applies the circuit breaker and logs an error, remaining in the monitoring state without an explicit fallback action in this path. Lighthouse also has a circuit breaker but no explicit fallback from this state. Lodestar does not model this guard.
- **⚠️ Security Note**: Falling back to local payload generation when the builder circuit breaker is tripped is a safety measure to ensure block production continues. If a client doesn't have such a fallback, it could lead to missed block proposals if the builder API becomes unavailable, potentially causing chain stalls or reduced network participation.
- **Evidence**:
  - prysm: `beacon-chain/execution/health_monitor.go` → `MonitorExecutionClientHealth` L[81, 84]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionLayerManagerImpl.java` → `checkCircuitBreaker` L[700, 705]

#### B-59: execute_layer_relation / sending_new_payload

- **Guard**: `IsElectraActive`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Lighthouse explicitly branches its 'SendNewPayload' action based on active fork (Electra, Deneb, Bellatrix, Merge) to send the corresponding 'NewPayloadV*' version. Prysm determines the version based on payload content ('ExecutionPayloadHasBlobs', 'HasExecutionPayload'). Teku and Lodestar use a generic 'SendNewPayloadToEL' without explicit version branching in this state.
- **⚠️ Security Note**: While the end goal is to send the correct 'NewPayload' version, different clients use different heuristics or explicit fork checks. If the logic for determining the correct version is flawed, it could lead to 'NewPayload' calls with incorrect parameters, causing EL rejections and missed block proposals. Lighthouse's explicit fork checks might be considered more robust against misinterpretation of payload content.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/engine_api.rs` → `send_new_payload` L[500, 510]

#### B-60: execute_layer_relation / execute_layer_relation.awaiting_payload_status

- **Guard**: `ExecutionPayloadStatusIsPreMerge`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Lighthouse has a dedicated processing path for 'ExecutionPayloadStatusIsPreMerge' when handling new payload responses, which simply processes the status. Other clients do not explicitly model this specific status, potentially handling it as a generic valid status or not expecting it.
- **⚠️ Security Note**: This is likely an edge case for pre-merge blocks being submitted post-merge. Explicit handling might prevent misinterpretation of payload status, but the security impact is likely low given the network's current state. Incorrect handling could lead to processing errors, but it's not a direct consensus risk.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/engine_api.rs` → `handle_new_payload_response` L[720, 730]

#### B-61: execute_layer_relation / execute_layer_relation.handling_valid_payload

- **Guard**: `BlockIsOptimistic`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Lodestar explicitly calls 'ConfirmOptimisticBlock' when a valid payload status is received for a block that was previously optimistically imported. Other clients generally process the payload and update the status without an explicit 'confirm optimistic' action in this specific state.
- **⚠️ Security Note**: Explicitly confirming an optimistic block once its payload is validated ensures that the chain state correctly reflects the block's final status. A lack of explicit confirmation might lead to stale optimistic flags or incorrect internal state, potentially impacting fork choice decisions or block revalidation.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/forkChoice.ts` → `confirmOptimisticBlock` L[495, 505]

#### B-62: execute_layer_relation / execute_layer_relation.updating_fork_choice

- **Guard**: `IsElectraActive`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Lighthouse explicitly branches its 'SendForkchoiceUpdated' action based on the active fork (Electra, Deneb, Bellatrix, Merge) to send the corresponding 'ForkchoiceUpdatedV*' version. Prysm determines the version based on 'PayloadAttributesArePresent' or 'ForkChoiceUpdateNeeded'. Lodestar uses 'SendEngineForkChoiceUpdatedV3' for all cases in this state, with 'PayloadAttributesArePresent' triggering payload building. Teku uses a generic 'SendForkchoiceUpdated'.
- **⚠️ Security Note**: Incorrectly versioned 'ForkchoiceUpdated' calls could lead to EL rejections, causing consensus client fork choice to diverge from the EL, potentially leading to missed blocks or chain instability. Lighthouse's explicit fork checks might offer more robust versioning.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/engine_api.rs` → `send_new_payload` L[500, 510]

#### B-63: execute_layer_relation / execute_layer_relation.awaiting_forkchoice_update_response

- **Guard**: `ForkchoiceUpdateIsValid`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: When 'ForkchoiceUpdateIsValid', Lighthouse performs only 'NotifyELForkchoiceUpdated'. In contrast, Prysm and Teku perform more granular actions like 'ProcessELForkchoiceUpdatedResponse', 'UpdateExecutionClientStatus'/'UpdateELForkchoiceState'. Lodestar also performs 'ProcessELForkchoiceUpdatedResponse' and 'UpdateForkChoiceFromEL'.
- **⚠️ Security Note**: A less detailed handling of a valid FCU response might indicate a potential for missing state updates or not properly reflecting the EL's status internally, which could lead to discrepancies in fork choice or block proposal logic. However, it might also be an abstraction, with the details handled in the 'Notify' action.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/engine_api.rs` → `handle_fcu_response` L[1300, 1310]
  - lodestar: `packages/beacon-node/src/execution/engine/executionService.ts` → `handleFcuResponse` L[625, 635]

#### B-64: execute_layer_relation / execute_layer_relation.retrieving_payload

- **Guard**: `GetPayloadTimedOut`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Teku, upon a 'GetPayloadTimedOut', attempts to 'FallbackToLocalPayload'. Prysm and Lodestar only cancel payload building and log errors without explicitly modeling a fallback to local payload generation in this specific state. Lighthouse does not have a 'GetPayload' flow modeled explicitly in this way.
- **⚠️ Security Note**: A timeout when requesting a payload (e.g., from a builder) means the client cannot complete block construction with that payload. Falling back to a locally built payload ensures block production can continue, preventing missed slots. Clients without this explicit fallback might miss block proposals in such scenarios, which can negatively impact network liveness and validator rewards.
- **Evidence**:
  - prysm: `beacon-chain/execution/engine_api.go` → `HandleGetPayloadResponse` L[485, 488]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionLayerManagerImpl.java` → `handleGetPayloadTimeout` L[540, 545]
  - lodestar: `packages/beacon-node/src/execution/engine/proposer.ts` → `handleGetPayloadTimeout` L[685, 695]

#### B-65: execute_layer_relation / execute_layer_relation.el_syncing

- **Guard**: `NOT IsExecutionLayerSyncing`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Lodestar explicitly calls 'ResetOptimisticSyncState' when it exits optimistic sync mode or detects an 'OptimisticHeadIsTooDeep' condition. Other clients perform 'ExitOptimisticSyncMode' but do not explicitly model a separate 'ResetOptimisticSyncState' action in these transitions.
- **⚠️ Security Note**: Explicitly resetting optimistic sync state is important to ensure a clean transition out of optimistic mode, preventing stale data or flags from affecting subsequent operations. If other clients' 'ExitOptimisticSyncMode' does not fully reset the state, it could lead to incorrect behavior or missed blocks.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/executionService.ts` → `handleElSyncingStatusChange` L[330, 340]

#### B-66: execute_layer_relation / exec_layer.invalidating_chain

- **Guard**: `TRUE`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Prysm explicitly clears optimistic blocks ('ClearOptimisticBlocks') when invalidating a chain due to invalid payload or FCU responses. Other clients perform invalidation and rollback actions but do not explicitly model clearing optimistic blocks in this specific error handling state.
- **⚠️ Security Note**: Failing to clear optimistic blocks after an invalidation could lead to stale optimistic flags, causing the client to incorrectly believe certain blocks are optimistically valid when they are not, potentially affecting future fork choice decisions or revalidation attempts.
- **Evidence**:
  - prysm: `beacon-chain/execution/service.go` → `StartExecutionService` L[82, 85]
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `process_new_payload_request` L[140, 150]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionLayerManagerImpl.java` → `sendForkChoiceUpdate` L[420, 425]
  - lodestar: `packages/beacon-node/src/execution/engine/executionService.ts` → `monitorElStatus` L[282, 285]

#### B-67: execute_layer_relation / execute_layer_relation.handle_payload_error

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Lighthouse explicitly opens the execution engine circuit breaker ('OpenExecutionEngineCircuitBreaker') when encountering general payload or forkchoice update errors. Other clients do not explicitly model opening the circuit breaker in these specific error handling paths, though they might have other mechanisms to manage EL health.
- **⚠️ Security Note**: Opening a circuit breaker on persistent EL errors is a safety mechanism to prevent repeated, failed interactions with a misbehaving EL, potentially reducing load and allowing for recovery. If other clients lack a similar mechanism, they might continue to attempt operations against a failing EL, leading to performance degradation or missed block proposals.
- **Evidence**:
  - prysm: `beacon-chain/execution/service.go` → `StartExecutionService` L[82, 85]
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `process_new_payload_request` L[140, 150]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionLayerManagerImpl.java` → `sendForkChoiceUpdate` L[420, 425]
  - lodestar: `packages/beacon-node/src/execution/engine/executionService.ts` → `monitorElStatus` L[282, 285]

#### B-68: execute_layer_relation / builder_integration

- **Guard**: `BuilderApiTimeout`
- **Deviating client(s)**: lighthouse, teku
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Lighthouse details states for requesting unblinded payloads and handling associated errors (e.g., 'UnblindingFailed', 'BuilderApiTimeout'), including a fallback to local payload. Teku focuses on awaiting and selecting the most profitable builder bid, also with a fallback on timeout or circuit breaker. Prysm and Lodestar do not explicitly detail these builder-specific sub-workflows in their given states for 'execute_layer_relation'.
- **⚠️ Security Note**: Divergences in builder integration logic can lead to different block proposals, potentially impacting validator profitability or network censorship resistance. For instance, if a client fails to correctly handle builder timeouts or unblinding failures, it might propose an empty block or miss a slot, impacting its own rewards and network liveness. The presence and robustness of fallback mechanisms are critical.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/block_production.rs` → `await_unblinded_payload` L[300, 310]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Iter | A-class | B-class | Logic Diff Rate |
|------|---------|---------|-----------------|
| 1 | 15 | 9 | 0.3750 |
| 2 | 10 | 7 | 0.4118 |
| 3 | 15 | 5 | 0.2500 |
| 1 | 11 | 5 | 0.3125 |
| 2 | 13 | 5 | 0.2778 |
| 3 | 1 | 6 | 0.8571 |
| 1 | 11 | 8 | 0.4211 |
| 2 | 10 | 15 | 0.6000 |
| 3 | 15 | 9 | 0.3750 |
| 4 | 11 | 6 | 0.3529 |
| 5 | 12 | 12 | 0.5000 |
| 1 | 19 | 5 | 0.2083 |
| 2 | 6 | 10 | 0.6250 |
| 3 | 5 | 7 | 0.5833 |
| 1 | 19 | 4 | 0.1739 |
| 2 | 8 | 15 | 0.6522 |
| 3 | 12 | 11 | 0.4783 |
| 1 | 9 | 5 | 0.3571 |
| 2 | 8 | 2 | 0.2000 |
| 3 | 5 | 13 | 0.7222 |
| 1 | 11 | 11 | 0.5000 |
| 2 | 16 | 9 | 0.3600 |
| 3 | 20 | 14 | 0.4118 |
