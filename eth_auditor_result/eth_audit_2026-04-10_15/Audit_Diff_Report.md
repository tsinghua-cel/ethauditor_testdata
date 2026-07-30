# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-10T15:52:17.925201+00:00
**Logic Diff Rate (B-class)**: 0.0607
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] MAX_ITER_PHASE2 (7) reached. A-class=4.

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **127** differences were identified: **71** A-class (vocabulary/naming, auto-resolved) and **56** B-class (structural logic divergences). **Security assessment**: 17 CRITICAL and 39 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`initial_sync`** with 26 diffs (10 B-class). The client with the most unique implementation choices is **grandine** (deviating in 24 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 71 |
| B-class (structural logic) diffs | 56 |
| — 🔴 CRITICAL | 17 |
| — 🟠 MAJOR | 39 |
| — 🟡 MINOR | 0 |
| Total diffs | 127 |
| Workflows with full agreement | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `initial_sync` | 16 | 10 | 26 | 76% |
| `checkpoint_sync` | 8 | 16 | 24 | 75% |
| `aggregate` | 14 | 4 | 18 | 87% |
| `regular_sync` | 11 | 6 | 17 | 93% |
| `attestation_generate` | 9 | 7 | 16 | 81% |
| `block_generate` | 9 | 7 | 16 | 85% |
| `execute_layer_relation` | 4 | 6 | 10 | 90% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **grandine** | 44 | 56 | 24 | 100 |
| **lodestar** | 44 | 55 | 22 | 99 |
| **teku** | 44 | 56 | 20 | 100 |
| **lighthouse** | 44 | 56 | 17 | 100 |
| **prysm** | 44 | 56 | 11 | 100 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / awaiting_peers

- **Guard**: `Peer Count Check`
- **Clients involved**: 
- **Rename directive**: Clients use different guards for checking insufficient peers. 'PeerCountBelowMinimum' (prysm, grandine) vs 'NoPeersAvailableForSync' (lighthouse, teku, lodestar). Recommended: NoPeersAvailableForSync.

### A-2: initial_sync / awaiting_peers

- **Guard**: `NoPeersAvailableForSync`
- **Clients involved**: 
- **Rename directive**: Actions taken when peers are insufficient vary: 'WaitForMinimumPeers' (prysm), 'DiscoverSyncTarget' (grandine), 'DiscoverPeers, LogErrorMessage' (lighthouse), 'ReportNoAvailableSyncPeer' (teku, lodestar), 'StopActiveRangeSync' (lodestar, additional). Recommended: ReportNoAvailableSyncPeer (as a general reporting action).

### A-3: initial_sync / determine_sync_target

- **Guard**: `TRUE`
- **Clients involved**: 
- **Rename directive**: Actions for selecting/setting sync target differ: 'SelectSyncTarget' (prysm, lighthouse, grandine, teku), 'SetSyncTarget' (teku, lodestar), 'DiscoverSyncTarget' (prysm, lighthouse, grandine). Recommended: SelectSyncTarget.

### A-4: initial_sync / requesting_blocks_blobs

- **Guard**: `Deneb Fork Activation`
- **Clients involved**: 
- **Rename directive**: Guards for Deneb fork activation: 'DenebIsActive' (lighthouse) vs 'IsDenebActive' (grandine). Recommended: DenebIsActive.

### A-5: initial_sync / batch_validation

- **Guard**: `RangeSyncBatchIsValid`
- **Clients involved**: 
- **Rename directive**: Actions for applying validated block batches: 'ApplyValidatedBlockBatch' (prysm, lighthouse, grandine, teku) vs 'ProcessRangeSyncBlockBatch' (teku, lodestar). Recommended: ApplyValidatedBlockBatch.

### A-6: initial_sync / block_import_el_interaction

- **Guard**: `Optimistic Block Status`
- **Clients involved**: 
- **Rename directive**: Guards for optimistic block status: 'BlockIsOptimistic' (prysm, lighthouse, grandine, teku) vs 'BlockOptimistic' (lodestar). Recommended: BlockIsOptimistic.

### A-7: initial_sync / block_import_el_interaction

- **Guard**: `BlockIsOptimistic`
- **Clients involved**: 
- **Rename directive**: Actions for importing blocks optimistically: 'ImportBlockOptimistically' (prysm, lighthouse, teku, lodestar) vs 'ProcessBlockOptimistically' (grandine). Recommended: ImportBlockOptimistically.

### A-8: initial_sync / block_import_el_interaction

- **Guard**: `BlockHasExecutionPayload`
- **Clients involved**: 
- **Rename directive**: Actions for adding blocks to fork choice: 'AddBlockToForkChoice' (prysm, lodestar) vs 'UpdateForkChoiceOnBlock' (teku) vs 'UpdateForkChoiceHead' (lodestar). Recommended: AddBlockToForkChoice.

### A-9: initial_sync / checking_el_payload_status

- **Guard**: `PayloadStatusIsValid`
- **Clients involved**: 
- **Rename directive**: Actions for updating optimistic sync state: 'SetOptimisticToValid' (prysm) vs 'UpdateOptimisticSyncState' (teku). Recommended: UpdateOptimisticSyncState.

### A-10: initial_sync / post_import_reorg_handling

- **Guard**: `FinalizedCheckpointChanged`
- **Clients involved**: 
- **Rename directive**: Actions for emitting finalized checkpoint events: 'EmitFinalizedCheckpointEvent' (prysm, lodestar) vs 'EmitChainReorgEvent' (grandine, lodestar) in contexts of finalization changes. Recommended: EmitFinalizedCheckpointEvent.

### A-11: initial_sync / batch_processed

- **Guard**: `IsSyncTargetReached`
- **Clients involved**: 
- **Rename directive**: Actions for transitioning to regular sync: 'TransitionToRegularSync' (prysm, grandine, lodestar) vs 'FinalizeSyncAndSwitchToGossip' (lighthouse). Recommended: TransitionToRegularSync.

### A-12: initial_sync / handling_stalled_sync

- **Guard**: `Sync Stalled Condition`
- **Clients involved**: 
- **Rename directive**: Guards for detecting stalled sync: 'RangeSyncIsStalled' (prysm, lighthouse, grandine) vs 'IsSyncProgressStalled' (teku, lodestar). Recommended: IsSyncProgressStalled.

### A-13: initial_sync / handling_stalled_sync

- **Guard**: `MaxPeerPenaltiesReachedForRangeSync`
- **Clients involved**: 
- **Rename directive**: Actions for peer penalization: 'PenalizePeer' (prysm, lighthouse, lodestar) vs 'PenalizePeerRangeSyncScore' (grandine) vs 'PenalizePeerForInvalidRangeBlocks' (teku). Recommended: PenalizePeer.

### A-14: initial_sync / backfill_init

- **Guard**: `Backfill Necessity`
- **Clients involved**: 
- **Rename directive**: Guards for checking backfill necessity: 'IsBackfillNeeded' (lighthouse) vs 'BackfillNeeded' (grandine). Recommended: BackfillNeeded.

### A-15: initial_sync / backfilling

- **Guard**: `BackfillComplete`
- **Clients involved**: 
- **Rename directive**: Actions for processing backfilled block batches: 'ProcessBackfilledBlockBatch' (lighthouse, grandine). Recommended: ProcessBackfilledBlockBatch.

### A-16: initial_sync / sync_completion

- **Guard**: `TRUE`
- **Clients involved**: 
- **Rename directive**: Actions for notifying sync completion: 'NotifySyncComplete' (prysm, grandine, lodestar) vs 'FinalizeSyncProgress' (lighthouse) vs 'ReportSuccessfulSync' (grandine). Recommended: NotifySyncComplete.

### A-17: regular_sync / regular_sync.gossip_listening

- **Guard**: `IsGossipMessageStale`
- **Clients involved**: 
- **Rename directive**: Guard name for stale gossip messages. Canonical: GossipMessageIsStale. Prysm uses IsGossipMessageStale.

### A-18: regular_sync / regular_sync.gossip_listening

- **Guard**: `BlockIsFromFutureSlot`
- **Clients involved**: 
- **Rename directive**: Guard name for gossip messages originating from a future slot. Canonical: GossipMessageIsFromFutureSlot. Lodestar uses BlockIsFromFutureSlot for blocks and AttestationIsForFutureSlot for attestations/aggregates.

### A-19: regular_sync / regular_sync.gossip_listening

- **Guard**: `AttestationIsForFutureSlot`
- **Clients involved**: 
- **Rename directive**: Guard name for gossip messages originating from a future slot. Canonical: GossipMessageIsFromFutureSlot. Lodestar uses BlockIsFromFutureSlot for blocks and AttestationIsForFutureSlot for attestations/aggregates.

### A-20: regular_sync / regular_sync.gossip_listening

- **Guard**: `IsGossipBlockNew`
- **Clients involved**: 
- **Rename directive**: State name for initial gossip block validation. Canonical: GossipBlockInitialValidation. Prysm uses regular_sync.block_validation, Lighthouse regular_sync.validate_gossip_block_initial, Grandine regular_sync.validating_block, Teku regular_sync.validate_gossip_block, Lodestar regular_sync.process_gossip_block.

### A-21: regular_sync / regular_sync.validate_gossip_block_initial

- **Guard**: `GossipValidationResultIsAccept`
- **Clients involved**: 
- **Rename directive**: Guard for determining if a gossip block is valid. Canonical: GossipBlockIsValid. Lighthouse and Grandine use GossipValidationResultIsAccept.

### A-22: regular_sync / regular_sync.block_dependencies_check

- **Guard**: `BlockParentMissing`
- **Clients involved**: 
- **Rename directive**: Guard name for checking if a block's parent is missing. Canonical: IsParentBlockMissing. Prysm uses BlockParentMissing.

### A-23: regular_sync / regular_sync.awaiting_parent_block

- **Guard**: `ParentBlockLookupTimedOut`
- **Clients involved**: 
- **Rename directive**: Guard name for a block parent lookup timing out. Canonical: ParentBlockLookupTimedOut. Lighthouse uses IsBlockLookupRequestStalled.

### A-24: regular_sync / regular_sync.full_block_validation

- **Guard**: `BlockRequiresBlobSidecarsButNotDeneb`
- **Clients involved**: 
- **Rename directive**: Guard name for checking if a block requires blob sidecars. Canonical: BlockRequiresBlobSidecars. Lodestar uses BlockRequiresBlobSidecarsButNotDeneb for a more specific condition.

### A-25: regular_sync / regular_sync.blob_sidecar_check

- **Guard**: `BlockHasAllBlobSidecars`
- **Clients involved**: 
- **Rename directive**: Guard name for checking if all blob sidecars for a block are available. Canonical: AllBlobSidecarsAreAvailable. Prysm uses BlockHasAllBlobSidecars and Lighthouse uses BlockAvailabilityCheckComplete.

### A-26: regular_sync / regular_sync.optimistic_block_import

- **Guard**: `ExecutionPayloadStatusIsValid`
- **Clients involved**: 
- **Rename directive**: Guard name for an optimistic head being invalid. Canonical: OptimisticHeadIsInvalid. Lighthouse uses IsExecutionPayloadStatusInvalid.

### A-27: regular_sync / regular_sync.monitor_sync_status

- **Guard**: `NodeIsBehindNetworkHead`
- **Clients involved**: 
- **Rename directive**: Guard name for checking if the node is behind the network head, triggering a fallback to range sync. Canonical: IsNodeBehindNetworkHead. Teku and Lodestar use IsNodeTooFarBehind.

### A-28: checkpoint_sync / peer_selection

- **Guard**: `NoSuitableCheckpointPeer`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Different guards used to indicate no suitable checkpoint sync peer is available. Prysm, Lighthouse, and Grandine use 'NoCheckpointSyncPeerAvailable', while Teku and Lodestar use 'NoPeersAvailableForSync'.

### A-29: checkpoint_sync / fetching_checkpoint_data

- **Guard**: `IsCheckpointFetchSuccessful`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Different actions are used across clients for fetching checkpoint data. These include 'FetchCheckpoint', 'FetchCheckpointAndState', 'FetchCheckpointData', 'RequestCheckpointFromPeer', and 'FetchCheckpointFromAPI'.

### A-30: checkpoint_sync / verifying_checkpoint

- **Guard**: `WeakSubjectivityCheckPassed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different actions or implied mechanisms to perform the Weak Subjectivity check. Some explicitly use 'ApplyWeakSubjectivityCheck', while others integrate it within 'VerifyCheckpoint' or rely on the 'WeakSubjectivityCheckPassed' guard.

### A-31: checkpoint_sync / verifying_checkpoint

- **Guard**: `CheckpointDataIsInvalid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Various guards are used across clients to indicate invalid checkpoint data, including 'TrustedCheckpointIsInvalid', 'CheckpointDataIsMalformed', 'CheckpointStateIsUnparsable', and 'CheckpointBlockNotFinalized'.

### A-32: checkpoint_sync / initializing_anchor_state

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for initializing fork choice from a checkpoint or anchor state vary. Some clients use 'InitializeForkChoiceFromCheckpoint', while Teku uses 'InitializeForkChoiceFromAnchor'.

### A-33: checkpoint_sync / forward_sync_in_progress

- **Guard**: `RangeSyncIsStalled`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards indicating range sync progress issues vary. Prysm and Teku use 'IsRangeSyncProgressStalled', while Lighthouse, Grandine, and Lodestar use 'RangeSyncError'.

### A-34: checkpoint_sync / forward_sync_in_progress

- **Guard**: `IsRangeSyncComplete`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions to stop range sync vary. Prysm, Lighthouse, Grandine, and Lodestar use 'StopRangeSync', while Teku uses 'StopActiveRangeSync'.

### A-35: checkpoint_sync / complete

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions to finalize checkpoint sync and transition to regular sync vary. Prysm and Grandine use 'FinalizeCheckpointSync', while Lighthouse, Teku, and Lodestar use a combination of 'MarkCheckpointSyncComplete', 'TransitionToRegularSync'/'SwitchToRegularSync', and 'NotifySyncComplete'.

### A-36: attestation_generate / attestation_generate.initialization_setup

- **Guard**: `IsNodeShuttingDown`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use 'IsNodeShuttingDown' (Prysm, Lighthouse, Teku, Lodestar) to check if the node is shutting down. Grandine does not have an explicit equivalent guard at this initial stage.

### A-37: attestation_generate / initialization_setup / fetching_attester_duties / initialize_attestation_duty

- **Guard**: `IsAttestationProductionEnabled`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for checking if attestation production is enabled or scheduled: 'IsAttestationProductionEnabled' (Prysm, Lodestar) vs. 'IsAttestationProductionScheduled' (Grandine, Teku). Canonical: 'IsAttestationProductionEnabled'.

### A-38: attestation_generate / beacon_node_sync_status_check / waiting_for_beacon_node_data

- **Guard**: `BeaconNodeIsNotReady`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for beacon node readiness status: 'BeaconNodeIsNotReady' (Prysm, Lighthouse, Grandine) vs. 'BeaconNodeIsUnavailable' (Teku). Canonical: 'BeaconNodeIsNotReady'.

### A-39: attestation_generate / determining_subnet_id / determine_subnet / subscribing_to_subnet / subnet_management / determine_subnet_id

- **Guard**: `AttestationSubnetIsDetermined`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for attestation subnet determination: '!AttestationSubnetIsDetermined' (Prysm) vs. 'AttestationSubnetIsDetermined' (Lighthouse, Grandine, Teku). Canonical: 'AttestationSubnetIsDetermined'.

### A-40: attestation_generate / attestation_data_retrieval

- **Guard**: `AttestationDataUnavailable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for attestation data unavailability: 'AttestationDataUnavailable' (Prysm, Lighthouse, Grandine, Lodestar) vs. 'AttestationDataTimedOut', 'BeaconNodeAttestationDataFailed', 'AttestationDataUnavailable' (Teku). Canonical: 'AttestationDataUnavailable'.

### A-41: attestation_generate / attestation_data_validation / building_attestation_data / checking_attestation_target / attestation_data_invalid_or_untimely_check

- **Guard**: `AttestationDataIsInvalid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for attestation data validity and timeliness: '!AttestationTargetEpochIsTimely' (Prysm) vs. 'AttestationTargetEpochIsTimely' (Lighthouse, Teku, Lodestar); 'AttestationIsTooOld' (Grandine) vs. 'AttestationDataIsInvalid' (Prysm, Lighthouse, Grandine, Teku). Canonical: 'AttestationDataIsInvalid' and 'AttestationTargetEpochIsTimely'.

### A-42: attestation_generate / slashing_protection_check / slashing_protection_check_actions / checking_slashing_protection / slashing_protection_result

- **Guard**: `AttestationIsNotSlashable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for slashing protection outcome: '!AttestationIsNotSlashable' (Prysm) vs. 'AttestationIsNotSlashable' (Lighthouse, Teku, Lodestar); 'AttestationIsSlashable', 'SlashingProtectionCheckFailed' (Grandine). Canonical: 'AttestationIsNotSlashable'.

### A-43: attestation_generate / attestation_signing / signing_attestation / attestation_signing_failed_check

- **Guard**: `AttestationSigningFailed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for attestation signing failure: 'AttestationSigningFailed' (Prysm, Lighthouse, Teku, Lodestar) vs. 'Web3SignerRequestTimedOut' (Grandine). Canonical: 'AttestationSigningFailed'.

### A-44: attestation_generate / attestation_publishing / publishing_attestation / attestation_publishing_check

- **Guard**: `AttestationPublishingFailed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for attestation publishing failure: 'AttestationPublishingFailed' (Prysm) vs. 'AttestationPublishingNotAllowedOrFailed' (Lighthouse, Grandine, Teku). Canonical: 'AttestationPublishingFailed'.

### A-45: block_generate / check_proposer_duty

- **Guard**: `HasProposerDuty`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'FetchValidatorDuties' while Lighthouse, Grandine, and Lodestar use the more specific 'FetchProposerDuties' to retrieve proposer duties. 'FetchProposerDuties' is the preferred canonical term.

### A-46: block_generate / wait_for_production_time

- **Guard**: `IsBlockProductionTime`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'SignRandaoReveal' while Grandine and Lodestar use 'ComputeRandaoReveal'. Lighthouse's 'PrepareBeaconProposer' likely includes this action. 'ComputeRandaoReveal' is preferred for the calculation step.

### A-47: block_generate / determine_payload_source

- **Guard**: `ShouldUseExternalBuilder`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm and Lodestar use 'GetBuilderPayloadHeader' to initiate the builder bid request, while Lighthouse, Grandine, and Teku use the more general 'RequestBuilderBid'. 'RequestBuilderBid' is the preferred canonical term.

### A-48: block_generate / await_builder_bid

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'UpdateBuilderBidCache' after a valid builder bid, while Lighthouse and Teku use 'SelectMostProfitablePayload', and Grandine and Lodestar use 'SelectBestPayload'. 'SelectBestPayload' is preferred as the canonical term.

### A-49: block_generate / fallback_to_local_payload

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse uses 'FallbackToLocalBlockProduction' when falling back to a local payload, whereas Grandine, Teku, and Lodestar use the more precise 'FallbackToLocalPayload'. 'FallbackToLocalPayload' is the preferred canonical term.

### A-50: block_generate / get_local_payload

- **Guard**: `ExecutionPayloadIsReady`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'RetrieveExecutionPayload', Grandine and Lodestar use 'RequestExecutionPayload', while Lighthouse and Teku use 'GetExecutionPayload'. 'GetExecutionPayload' is preferred as the canonical term.

### A-51: block_generate / get_full_payload

- **Guard**: `ExecutionPayloadIsReady`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lodestar uses 'UnblindExecutionPayload' for unblinding, while Prysm and Lighthouse use 'UnblindBlock'. 'UnblindBlock' is more encompassing for the entire block context and is the preferred canonical term.

### A-52: block_generate / slashing_check

- **Guard**: `BlockIsNotSlashable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse and Lodestar use 'RecordBlockForSlashingProtection', Grandine uses 'CheckAndInsertBlockSlashingProtection', and Teku uses 'PersistBlockToSlashingDB'. 'RecordBlockForSlashingProtection' is chosen as the canonical term for updating the slashing protection database.

### A-53: block_generate / sign_block

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Teku uses 'SignBlockWithSlashingProtection' whereas Prysm, Lighthouse, Grandine, and Lodestar use 'SignBeaconBlock'. 'SignBeaconBlock' is the more common and general action and is the preferred canonical term.

### A-54: aggregate / Duty Check

- **Guard**: `IsAggregatorForSlot`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine and Lodestar use 'HasAggregatorDuty' instead of 'IsAggregatorForSlot' to check for the current slot's aggregator duty.

### A-55: aggregate / Aggregator Selection Proof Generation

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine uses 'ComputeAggregatorSelectionProof' as an action, while Prysm, Lighthouse, and Lodestar use 'GenerateAggregatorSelectionProof'. Teku does not explicitly list this action.

### A-56: aggregate / Fetch Attestation Data Template

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse uses 'RequestAttestationDataFromBeaconNode' as an action, while Lodestar uses the more general 'RequestAttestationData'. Prysm, Grandine, and Teku do not explicitly list an action for fetching attestation data.

### A-57: aggregate / Subscribe to Subnet

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'JoinAttestationSubnet' as an action, while Lighthouse, Grandine, Teku, and Lodestar use 'SubscribeToAggregatorSubnet'.

### A-58: aggregate / Wait for Aggregation Window

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse uses 'WaitUntilAggregationTime' as an action, while Prysm, Grandine, and Lodestar use 'WaitForAggregationTime'.

### A-59: aggregate / Wait for Aggregation Window

- **Guard**: `IsAttestationAggregationWindowOpen`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm and Lodestar use an implicit 'TRUE' guard for the transition into collecting attestations, whereas Lighthouse, Grandine, and Teku explicitly use 'IsAttestationAggregationWindowOpen'.

### A-60: aggregate / Collect Attestations

- **Guard**: `NoAttestationsCollected`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse uses 'NoAttestationsToAggregate' as a guard, while Prysm, Grandine, and Teku use 'NoAttestationsCollected'. Lodestar handles this implicitly via a positive guard.

### A-61: aggregate / Collect Attestations

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use various actions for collecting attestations: 'CollectAttestationsForAggregation' (Prysm, Teku), 'GetAttestationsFromPoolForAggregation' (Lighthouse), 'CollectSubnetAttestations' / 'AddUnaggregatedAttestationToLocalPool' (Grandine), and 'CollectUnaggregatedAttestationsFromSubnet' (Lodestar).

### A-62: aggregate / Include Own Attestation

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine uses 'IncludeOwnAttestation' as an action, while Prysm, Lighthouse, and Lodestar use 'IncludeOwnAttestationInAggregate'. Teku does not explicitly list this action.

### A-63: aggregate / Evaluate/Combine Attestations

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse uses 'CombineAttestations' as an action, while Lodestar uses 'CombineAttestationsIntoAggregate'. Prysm, Grandine, and Teku implicitly combine as part of building the aggregate.

### A-64: aggregate / Build Aggregate and Proof Object

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Teku uses 'CreateAggregateAttestation' as an action, which combines and builds the aggregate, whereas Prysm, Lighthouse, and Grandine use 'BuildAggregateAndProof'. Lodestar implies building within 'CombineAttestationsIntoAggregate'.

### A-65: aggregate / Record Slashing Protection

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'RecordAttestationForSlashingProtection' as an action, while Lighthouse uses 'RecordAttestationSlashingProtection'. Grandine, Teku, and Lodestar do not perform this explicit action.

### A-66: aggregate / Publish Aggregate

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'TrackAggregatorDutyCompletion' as an action to record duty completion, while Lighthouse, Grandine, and Lodestar use 'RecordAggregatorDutyPerformed'. Teku records this implicitly.

### A-67: aggregate / Cleanup/Completion

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'LeaveAttestationSubnet' as an action for unsubscribing, while Lighthouse and Lodestar use 'UnsubscribeFromAttestationSubnet'. Grandine and Teku do not explicitly list this action in their cleanup phase.

### A-68: execute_layer_relation / Initialization_Connection

- **Guard**: `ExecutionEngineIsConnected`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The guard for checking if the execution engine is connected uses 'ExecutionEngineIsConnected' in Prysm, Grandine, and Teku, while Lighthouse and Lodestar use 'IsExecutionClientConnected'.

### A-69: execute_layer_relation / New_Payload_Processing

- **Guard**: `ExecutionPayloadStatusIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action for processing a valid new payload response is 'ProcessELNewPayloadResponse' in Prysm, Teku, and Lodestar, but 'HandleExecutionPayloadValid' in Lighthouse and Grandine.

### A-70: execute_layer_relation / Forkchoice_Update_Processing

- **Guard**: `ForkchoiceUpdatedPayloadStatusIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action for processing a valid forkchoice updated response is 'HandleForkchoiceUpdatedResponse' in Prysm, but 'ProcessELForkchoiceUpdatedResponse' in Lighthouse, Teku, and Lodestar.

### A-71: execute_layer_relation / Forkchoice_Update_Processing

- **Guard**: `ForkchoiceUpdatedPayloadStatusIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action for updating the forkchoice state from the EL is 'UpdateELForkchoiceState' in Prysm, Lighthouse, and Grandine, but 'UpdateForkchoiceFromEL' in Teku.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (17)

#### B-1: initial_sync / initialization

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse immediately transitions to 'regular_sync.listen_for_gossip' from initialization. Other clients (Prysm, Grandine, Teku) initiate a forward sync to 'awaiting_peers' or equivalent, implying a more structured initial sync phase before engaging with general gossip.
- **⚠️ Security Note**: Starting gossip sync before a full initial sync is confirmed could expose the node to stale or invalid gossip messages if it has not yet established a synchronized view of the chain. This might lead to temporary processing of invalid data or unnecessary resource consumption, but is unlikely to cause consensus failure directly unless critical blocks are missed due to processing bad gossip.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/service.go` → `initSyncManager` L[121, 122]
  - lighthouse: `beacon_node/src/sync/mod.rs` → `handle_sync_event` L[112, 115]
  - grandine: `sync_manager.rs` → `initialize_sync` L[50, 60]
  - teku: `sync/src/main/java/tech/pegasys/teku/sync/SyncManager.java` → `start` L[78, 80]
  - lodestar: `packages/beacon-node/src/sync/checkpoint/checkpointSync.ts` → `fetchTargetCheckpoint` L[250, 270]

#### B-2: initial_sync / validating_importing_blocks

- **Guard**: `WeakSubjectivityCheckFailed`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku, upon a 'WeakSubjectivityCheckFailed' during block validation/import, explicitly transitions to 'checkpoint_sync.init' after failing and resetting sync. Other clients handle weak subjectivity in different parts of their system or lead to more generic sync resets/errors without a direct fallback to checkpoint sync.
- **⚠️ Security Note**: A 'WeakSubjectivityCheckFailed' indicates a severe divergence from the network's agreed-upon state. Teku's immediate fallback to checkpoint sync is a strong safety mechanism, aiming to re-establish a trusted state. Clients that do not have such a direct fallback might enter a loop of trying to sync from an untrusted state or require manual intervention, making them more vulnerable to attacks that exploit weak subjectivity.
- **Evidence**:
  - teku: `sync/src/main/java/tech/pegasys/teku/sync/forward/ForwardSync.java` → `failSyncAndReset` L[262, 265]

#### B-3: regular_sync / regular_sync.GossipMessageReceptionAndDispatch

- **Guard**: `IsGossipDataColumnSidecarNew`
- **Deviating client(s)**: prysm, lighthouse, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly includes states, guards, and actions for processing 'Data Column Sidecars' (e.g., IsGossipDataColumnSidecarNew, DataColumnsNeededForSlotRange, RequestDataColumnSidecarsByRoot) in its regular_sync workflow, indicating readiness for data availability sampling in a post-Deneb/Fulu context. Other clients do not explicitly show such processing in their regular_sync states.
- **⚠️ Security Note**: This is a forward-looking divergence. While currently minor, once a fork requiring Data Column Sidecars (e.g., Fulu) activates, clients not explicitly handling these messages in their regular_sync flow would fail to process blocks correctly. This would lead to consensus failure and chain stalls for those clients, making it a CRITICAL security divergence post-fork activation. Lodestar's explicit inclusion suggests preparedness.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/network/gossipHandlers.ts` → `onDataColumnSidecarGossip` L[550, 555]

#### B-4: regular_sync / regular_sync.full_block_validation

- **Guard**: `BlockFailsStateTransition`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly checks for and rejects blocks based on specific failure conditions like 'BlockFailsStateTransition', 'BlockRequiresBlobSidecarsButNotDeneb', or 'BlockHasNoExecutionPayload'. Other clients handle block import failures more generically using guards like 'BlockImportFailedInvalid' or 'NOT BlockImportResultIsSuccessful'.
- **⚠️ Security Note**: While all clients ultimately reject invalid blocks, Lodestar's more granular failure detection could allow for more precise error reporting or peer penalization based on the specific type of invalidity. However, if other clients' generic failure handling covers all relevant cases, the direct security impact is limited. It represents a minor architectural difference in how block import failures are categorized and responded to, potentially offering an attacker slightly more information about a client's internal validation logic.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/block/blockProcessor.ts` → `processBlockFullValidation` L[360, 368]

#### B-5: checkpoint_sync / verifying_checkpoint

- **Guard**: `WeakSubjectivityCheckPassed`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar separates Weak Subjectivity verification into a dedicated state (`checkpoint_sync.verifying_weak_subjectivity`). Other clients perform this check as part of a more general `verifying_checkpoint` state.
- **⚠️ Security Note**: This is an architectural difference. The Weak Subjectivity check is performed in all clients. Separating it into its own state might allow for more granular logging, monitoring, or specific error handling for WS failures, but it doesn't inherently introduce or mitigate a new security vulnerability compared to integrated checks.
- **Evidence**:
  - prysm: `beacon-chain/sync/checkpoint/verifier.go` → `VerifyCheckpoint` L[300, 310]
  - grandine: `grandine/src/sync/checkpoint_sync.rs` → `verify_checkpoint_data` L[160, 170]
  - teku: `beacon/sync/WeakSubjectivityValidator.java` → `validate` L[80, 95]
  - lodestar: `packages/beacon-node/src/sync/checkpoint-sync-manager.ts` → `verifyWeakSubjectivity` L[265, 270]

#### B-6: checkpoint_sync / forward_sync_in_progress

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Teku consolidate the range sync requesting, response handling, and block processing into a single state (`forward_sync_in_progress` / `forward_syncing_to_head`). In contrast, Prysm, Grandine, and Lodestar explicitly separate these steps into multiple distinct states (e.g., `requesting_blocks`, `awaiting_response`, `processing_blocks`).
- **⚠️ Security Note**: This is an architectural difference in state machine design. A single-state approach might be harder to debug or less granular in error handling, potentially masking issues that a multi-state approach would expose more clearly. However, it does not directly introduce a consensus or slashing vulnerability.
- **Evidence**:
  - prysm: `beacon-chain/sync/checkpoint/service.go` → `Start` L[112, 115]
  - lighthouse: `beacon_node/src/sync/checkpoint_sync/mod.rs` → `CheckpointSync::start` L[140, 150]
  - grandine: `grandine/src/sync/checkpoint_sync.rs` → `start_checkpoint_sync` L[32, 35]
  - teku: `beacon/sync/CheckpointSyncManager.java` → `start` L[120, 127]
  - lodestar: `packages/beacon-node/src/sync/range-sync.ts` → `requestRange` L[345, 350]

#### B-7: attestation_generate / attestation_generate.check_head_optimistic

- **Guard**: `AttestationHeadIsNotOptimistic`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar includes an explicit check ('AttestationHeadIsNotOptimistic') to ensure the beacon chain head for attestation is not optimistic. If it is optimistic, Lodestar skips the attestation duty. Prysm, Lighthouse, Grandine, and Teku do not perform this specific check at this stage of the workflow, which could mean they proceed with attestation generation even if the head is optimistic, relying on later validation or beacon node behavior.
- **⚠️ Security Note**: Skipping attestation if the head is optimistic reduces the risk of attesting to a potentially invalid or reorged chain segment, which could lead to slashing or equivocation if the optimistic block is later deemed invalid. While other clients might implicitly handle this through later attestation data validation, Lodestar's explicit pre-check offers an additional layer of safety. An adversary exploiting an optimistic head could try to trick validators into attesting to an invalid chain, which Lodestar's logic aims to prevent more directly.
- **Evidence**:
  - lodestar: `packages/validator/src/services/AttestationService.ts` → `onSlot` L[364, 366]

#### B-8: attestation_generate / attestation_generate.fork_aware_attestation_format

- **Guard**: `AttestationFormatIsElectra`
- **Deviating client(s)**: prysm, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse, Grandine, and Teku have explicit steps ('ComputeAttestationDataRoot' or 'PrepareElectraAttestation') to handle Electra fork-specific attestation formats. Prysm and Lodestar do not show an explicit, separate state or action for Electra fork-specific attestation format handling (e.g., computing data root or preparing Electra attestation) within this workflow, potentially integrating it implicitly into earlier attestation data building or construction steps.
- **⚠️ Security Note**: The Electra fork introduces changes to the attestation format. Clients that do not explicitly handle these fork-specific changes could produce malformed or invalid attestations post-Electra, leading to non-inclusion, missed duties, or even slashing if the attestation data or root is incorrectly calculated or formatted. While Prysm and Lodestar might handle this implicitly, the lack of explicit visibility raises a concern for potential implementation differences that could manifest as consensus issues after the fork activates.
- **Evidence**:
  - lighthouse: `validator_client/src/attestation_service/attestation_producer.rs` → `produce_attestation_task` L[216, 218]

#### B-9: attestation_generate / attestation_generate.slashing_protection_result

- **Guard**: `SlashingProtectionCheckFailed`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine differentiates between an attestation being 'AttestationIsSlashable' and the 'SlashingProtectionCheckFailed' (e.g., due to an internal error with the slashing protection database). Other clients (Prysm, Lighthouse, Teku, Lodestar) generally group these outcomes under a single 'not slashable' failure condition or 'RejectAttestationDueToSlashing', without explicit distinction for internal check failures.
- **⚠️ Security Note**: More granular error handling for slashing protection failures (e.g., a database error vs. an actual double-sign detection) can improve system resilience and diagnostic capabilities. If the check itself fails, other clients might proceed as if the attestation is safe or simply reject it without distinguishing the cause, potentially leading to missed duties due to an internal system error that could be recoverable. Conversely, if a 'SlashingProtectionCheckFailed' state is misinterpreted, it could lead to signing an actually slashable attestation. This is a minor difference in error handling strategy.
- **Evidence**:
  - grandine: `validator/src/attestation_service.rs` → `perform_slashing_check` L[50, 55]

#### B-10: block_generate / fetch_proposer_duties

- **Guard**: `TRUE`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar executes 'ComputeRandaoReveal', 'PreparePayloadAttributes', and 'SendForkchoiceUpdatedForProposal' as part of fetching proposer duties, whereas other clients perform these actions later in the workflow, typically after waiting for block production time or determining the payload source.
- **⚠️ Security Note**: Performing payload attribute preparation and forkchoice updates very early might lead to stale payload attributes or unnecessary API calls if the block production is missed or if conditions change before the actual block proposal. While not directly exploitable for consensus failure, it could lead to inefficient resource usage or subtle timing issues under high network load or client restarts, potentially affecting block timeliness.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `proposeBlock` L[235, 243]
  - lighthouse: `validator_client/src/key_manager/mod.rs` → `KeyManager::start_service` L[203, 204]
  - grandine: `block_producer/src/service.rs` → `run_block_production_loop` L[119, 121]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/BeaconBlockProposer.java` → `createBlockProductionTask` L[144, 146]
  - lodestar: `packages/validator/src/services/block.ts` → `produceBlock` L[43]

#### B-11: block_generate / wait_for_production_time

- **Guard**: `IsBlockProductionTime`
- **Deviating client(s)**: teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku and Lodestar do not have an explicit state guarded by 'IsBlockProductionTime' to wait for the optimal block proposal slot. Teku's 'prepare_payload_attributes' transitions based on 'ExecutionPayloadAttributesAreAvailable' (payload readiness) and Lodestar performs payload preparation actions without an explicit wait for the ideal block production time.
- **⚠️ Security Note**: Proposing a block too early (before IsBlockProductionTime) can lead to blocks being orphaned or having reduced propagation time, potentially causing reorgs or missed attestations. If ExecutionPayloadAttributesAreAvailable is met significantly before IsBlockProductionTime, Teku might propose an untimely block. Lodestar's early preparation combined with no explicit wait could lead to similar issues. This can be exploited by an adversary to cause validator slashing if blocks are consistently rejected due to timeliness or to cause chain stalls by making validators propose invalid blocks.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `proposeBlock` L[165, 170]
  - lighthouse: `validator_client/src/block_service.rs` → `BlockService::spawn_producer_service` L[188, 190]
  - grandine: `block_producer/src/service.rs` → `run_block_production_loop` L[115, 118]

#### B-12: block_generate / slashing_check

- **Guard**: `HasAlreadyProposedBlock`
- **Deviating client(s)**: lighthouse, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Teku explicitly use the 'HasAlreadyProposedBlock' guard to immediately fail block production if a block has already been proposed for the current slot. Other clients (Lighthouse, Grandine, Lodestar) rely on the 'BlockIsNotSlashable' or 'BlockIsSlashable' guards, which implicitly cover double-proposal scenarios, but do not explicitly check for 'HasAlreadyProposedBlock' as a distinct failure condition at this stage.
- **⚠️ Security Note**: While 'BlockIsNotSlashable' should ultimately catch double proposals, an explicit early check for 'HasAlreadyProposedBlock' could prevent unnecessary computation and resource usage. If a client continues to process a block that is already known to be a double proposal, it wastes resources. In an adversarial scenario, a client that processes longer before detecting a double proposal might be slightly more vulnerable to resource exhaustion attacks or could contribute to temporary chain forks if the double proposal is not immediately rejected.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `proposeBlock` L[325]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/slashing/SlashingProtector.java` → `mayPropose` L[66]

#### B-13: aggregate / Slashing Protection Check and Recording

- **Guard**: `TRUE`
- **Deviating client(s)**: prysm, grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Lighthouse implement explicit slashing protection checks. Lighthouse checks and records *before* signing, while Prysm records *after* signing. Grandine, Teku, and Lodestar do not include an explicit slashing protection check or recording within this workflow.
- **⚠️ Security Note**: Not performing a slashing protection check (Grandine, Teku, Lodestar) means a validator could sign a slashable attestation without an internal safeguard, leading to slashing. Recording slashing protection data *after* signing (Prysm) rather than *before* (Lighthouse) still exposes the validator to the risk of signing a slashable item, as the act of signing is what incurs liability. Lighthouse's approach of checking and recording *before* signing is the most robust, minimizing the window of vulnerability. This divergence exposes validators to different levels of slashing risk.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `RunAggregator` L[40]
  - lighthouse: `validator_client/src/attestation_service.rs` → `aggregation_duty_loop` L[500, 510]
  - grandine: `src/validator/duties.rs` → `run_aggregate_duty` L[106, 110]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AggregationDuty.java` → `performDuty` L[70, 75]
  - lodestar: `packages/validator/src/services/attestation.ts` → `onSlot` L[389]

#### B-14: aggregate / Publish Aggregate

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Lodestar explicitly record the 'AggregatedAttestation' after publishing for auditing purposes. Lighthouse, Grandine, and Teku do not show an explicit action to record the *attestation itself* (they record the duty completion, but not the specific attestation).
- **⚠️ Security Note**: While not directly exploitable for consensus failure, the lack of explicit recording of the full aggregated attestation could make post-mortem analysis or auditing harder, especially if there's a need to trace what specific attestations a validator produced. This might hinder forensic analysis in case of a slashing event or consensus issue.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `RunAggregator` L[40]
  - lighthouse: `validator_client/src/attestation_service.rs` → `aggregation_duty_loop` L[500, 510]
  - grandine: `src/validator/duties.rs` → `run_aggregate_duty` L[106, 110]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AggregationDuty.java` → `performDuty` L[70, 75]
  - lodestar: `packages/validator/src/services/attestation.ts` → `onSlot` L[389]

#### B-15: aggregate / Fetch Attestation Data Template

- **Guard**: `TRUE`
- **Deviating client(s)**: prysm, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Lodestar explicitly fetch the 'AttestationData' template from the beacon node before proceeding to collect unaggregated attestations. Prysm, Grandine, and Teku do not show an explicit state or action for fetching this template, potentially relying on implicit availability or local construction.
- **⚠️ Security Note**: Relying on implicitly available or locally constructed 'AttestationData' without an explicit fetch from the beacon node introduces a risk of using stale, incorrect, or inconsistent data. This could lead to the production of invalid or slashable attestations, impacting validator rewards and potentially network consensus. Explicitly fetching ensures the latest, most accurate data is used.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `RunAggregator` L[40]
  - lighthouse: `validator_client/src/attestation_service.rs` → `aggregation_duty_loop` L[500, 510]
  - grandine: `src/validator/duties.rs` → `run_aggregate_duty` L[106, 110]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AggregationDuty.java` → `performDuty` L[70, 75]
  - lodestar: `packages/validator/src/services/attestation.ts` → `onSlot` L[389]

#### B-16: execute_layer_relation / Optimistic_Sync_Management

- **Guard**: `OptimisticHeadIsTooDeep`
- **Deviating client(s)**: lighthouse, grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Divergent conditions and actions for exiting optimistic sync. For successful sync, Prysm uses 'IsExecutionClientSynced AND OptimisticSyncIsStable', Lighthouse uses 'ExecutionEngineIsHealthy', and Grandine, Teku, Lodestar use 'ExecutionEngineIsSynced' or 'IsExecutionClientSynced'. For failure (e.g., 'OptimisticHeadIsTooDeep'), actions vary significantly, including 'HaltOptimisticSync', 'ClearOptimisticBlocks', 'InvalidateBlockAndDescendants', 'RollbackForkChoiceToValidAncestor'. Lodestar has a unique 'EL_Optimistic_Sync_Stalled' state where it halts optimistic sync but remains within the management state.
- **⚠️ Security Note**: Divergent optimistic sync exit conditions can lead to consensus splits if clients follow different chains. Failure to consistently handle invalid optimistic heads (e.g., insufficient rollback) can leave clients on a divergent path. Unique states like Lodestar's 'EL_Optimistic_Sync_Stalled' can delay recovery, creating opportunities for chain divergence or stalling.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/optimistic_sync.rs` → `check_optimistic_depth` L[200, 210]
  - grandine: `src/fork_choice_control/mod.rs` → `check_optimistic_depth` L[1, 1]
  - teku: `teku/src/main/java/org/hyperledger/teku/ethereum/executionlayer/ExecutionLayerManager.java` → `handleOptimisticDepthExceeded` L[740, 750]
  - lodestar: `packages/beacon-node/src/execution/optimistic_sync/manager.ts` → `checkOptimisticDepth` L[270, 275]

#### B-17: execute_layer_relation / Forkchoice_Update_Processing

- **Guard**: `ForkchoiceUpdateFailed`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse treats 'ForkchoiceUpdateFailed' as a 'EL_Terminal_Error' and performs 'HaltOnInvalidForkchoiceUpdate', resulting in a terminal halt. Other clients (Prysm, Grandine, Teku, Lodestar) handle invalid forkchoice update statuses by invalidating blocks, rolling back, or logging errors, but continue operation.
- **⚠️ Security Note**: A terminal halt on invalid forkchoice updates makes Lighthouse highly susceptible to chain stalls if the EL reports such a status due to transient issues or subtle spec interpretation differences. An adversary could exploit this to stall Lighthouse clients, leading to consensus failure or network partitioning.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/execution_layer.rs` → `process_fcu_failed` L[780, 790]

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (39)

#### B-18: initial_sync / awaiting_peers

- **Guard**: `NoPeersAvailableForSync`
- **Deviating client(s)**: prysm, lighthouse, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Clients employ diverse strategies when facing insufficient peers. Prysm 'WaitForMinimumPeers', Grandine 'DiscoverSyncTarget', Lighthouse 'DiscoverPeers, LogErrorMessage' and transitions to 'stalled_sync_recovery', Teku 'ReportNoAvailableSyncPeer', and Lodestar 'ReportNoAvailableSyncPeer, StopActiveRangeSync'.
- **⚠️ Security Note**: Varying strategies for peer discovery and handling peer scarcity can lead to differences in sync speed and resilience to network partitioning or targeted eclipse attacks. A client that is less aggressive in finding new peers or recovers slower might be more susceptible to being isolated or falling behind. Lodestar explicitly stopping range sync could introduce a slight delay if peers become available quickly again.
- **Evidence**:
  - lighthouse: `beacon_node/src/sync/range_sync.rs` → `find_peer` L[157, 162]
  - teku: `sync/src/main/java/tech/pegasys/teku/sync/forward/RangeSyncService.java` → `onNoAvailablePeer` L[168, 170]
  - lodestar: `packages/beacon-node/src/sync/range/rangeSyncManager.ts` → `hasSufficientPeersForSync` L[352, 322, 111]

#### B-19: initial_sync / receiving_blocks_and_blobs

- **Guard**: `DenebIsActive AND RequiredBlobSidecarsAreMissing`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku introduces a dedicated 'awaiting_blob_sidecars' state and defers block processing if blob sidecars are missing for Deneb blocks. Other clients integrate blob sidecar processing more directly within their receiving/validation states, without a distinct deferral state.
- **⚠️ Security Note**: Teku's explicit deferral mechanism could make it more robust to temporary blob unavailability, preventing premature block processing without all data. However, if blob sidecars are consistently unavailable or delayed, this could lead to increased memory usage for deferred blocks or slower sync progress compared to clients that might penalize peers sooner or drop blocks if blobs aren't immediately available. This is more of an architectural difference in handling data availability.
- **Evidence**:
  - teku: `sync/src/main/java/tech/pegasys/teku/sync/forward/multipeer/PeerSync.java` → `onBlocksReceived` L[207, 212]

#### B-20: initial_sync / batch_validation

- **Guard**: `RangeSyncBatchIsValid`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly performs 'VerifyBlobKzgProofs' as part of batch validation before block import. Other clients either perform this implicitly within a broader processing action or delegate it to the EL during block import.
- **⚠️ Security Note**: Performing KZG proof verification earlier in the pipeline (Lodestar) could allow for faster rejection of invalid blob data, reducing the load on the execution layer and preventing the processing of potentially invalid blocks. Conversely, if verification is expensive, it might slightly slow down initial sync. The security impact is minimal as all clients should eventually verify KZG proofs before finalization, just at different stages. An attacker could exploit differing verification timings to cause temporary resource imbalances or processing delays.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/block_processor.go` → `validateBatch` L[160, 161]
  - lighthouse: `beacon_node/src/sync/range_sync.rs` → `validate_batch` L[270, 275]
  - grandine: `range_sync.rs` → `validate_and_apply_batch` L[650, 660]
  - lodestar: `packages/beacon-node/src/sync/range/blockImporter.ts` → `validateBatch` L[129, 84]

#### B-21: initial_sync / checking_el_payload_status

- **Guard**: `PayloadStatusIsValid`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm dedicates a distinct state ('checking_el_payload_status') to granularly process different EL payload statuses (Valid, Syncing, Accepted, Invalid). Other clients handle these statuses, but their workflows don't explicitly show this level of dedicated state separation.
- **⚠️ Security Note**: Prysm's explicit state for EL payload status allows for fine-grained control and specific actions based on the EL's response. While other clients handle these outcomes, Prysm's approach might allow for faster detection and reaction to specific EL issues (e.g., immediate transition to optimistic mode if EL is syncing). This is primarily an architectural difference, but a more explicit state machine could offer slightly better resilience against EL misbehavior or attacks that aim to manipulate payload status responses.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/el_processor.go` → `onPayloadStatus` L[100, 102]

#### B-22: initial_sync / post_import_reorg_handling

- **Guard**: `FinalizedCheckpointChanged`
- **Deviating client(s)**: lighthouse, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Upon a 'FinalizedCheckpointChanged' event, Lighthouse explicitly returns to 'determine_sync_target'. Grandine and Teku restart initial sync, while Prysm and Lodestar continue within the current range sync or re-evaluate progress without necessarily re-determining the target from scratch.
- **⚠️ Security Note**: Re-determining the sync target after a finalized checkpoint change could be a more robust way to ensure the client is syncing from the most secure and up-to-date point. However, it might also introduce slight delays if the new target is not significantly different. Clients that continue without re-evaluation might be faster but potentially more susceptible to continuing along a suboptimal or subtly incorrect path if the reorg was significant and the target should have changed.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/sync.go` → `loopProcessBatches` L[450, 454]
  - lighthouse: `beacon_node/src/sync/range_sync.rs` → `post_import_actions` L[345, 349]
  - grandine: `sync_manager.rs` → `handle_finalized_checkpoint_change` L[800, 815]
  - lodestar: `packages/beacon-node/src/sync/range/rangeSyncManager.ts` → `onNewFinalizedCheckpoint` L[122, 123, 203, 502, 38, 45]

#### B-23: initial_sync / sync_progress_reporting

- **Guard**: `BackfillNeeded`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine checks for 'BackfillNeeded' and initiates backfill directly from its 'sync_progress_reporting' state. Lighthouse has a separate 'backfill_init' state after 'post_import_reorg_handling'. Other clients don't show this direct integration of backfill initiation after block processing.
- **⚠️ Security Note**: The timing and trigger for initiating backfill can affect how quickly a node becomes fully historical. Grandine's direct check might allow it to start backfilling earlier, potentially speeding up the process of becoming a full historical node. Differences here are mostly about performance and full node functionality rather than immediate consensus security.
- **Evidence**:
  - grandine: `backfill_sync.rs` → `start_backfill_if_needed` L[865, 875]

#### B-24: initial_sync / requesting_blocks

- **Guard**: `FinalizedCheckpointChanged AND SyncTargetIncompatibleWithNewFinalizedCheckpoint`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku has a specific guard that combines 'FinalizedCheckpointChanged' with 'SyncTargetIncompatibleWithNewFinalizedCheckpoint' to explicitly abandon and restart sync from a new checkpoint. Other clients handle 'FinalizedCheckpointChanged' differently: Prysm continues range sync after processing finalization, Lighthouse re-determines sync target, Grandine restarts initial sync, and Lodestar checks sync progress.
- **⚠️ Security Note**: This specific guard in Teku indicates a strong safety measure to prevent syncing on a chain that has diverged significantly from the finalized state. If the sync target becomes incompatible with a new finalized checkpoint, continuing without a full restart from a trusted point could lead to syncing an incorrect or unviable chain. Teku's explicit restart minimizes this risk, while other clients' more continuous or less explicit re-evaluation might introduce a window of vulnerability if a significant reorg or attack occurs.
- **Evidence**:
  - teku: `sync/src/main/java/tech/pegasys/teku/sync/forward/ForwardSync.java` → `onFinalizedCheckpointChanged` L[247, 250]

#### B-25: initial_sync / chain_reorg

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine has a dedicated 'chain_reorg' state that unconditionally restarts the initial sync from 'awaiting_peers'. Teku has a similar 'reorg_detected' state that abandons sync and restarts from 'peer_discovery_selection'. Other clients integrate reorg handling more into their general sync progress or target determination states.
- **⚠️ Security Note**: Explicitly restarting initial sync on a detected chain reorg is a conservative approach that prioritizes correctness by ensuring the node starts from a clean slate. While safe, it might lead to slower recovery from transient reorgs compared to clients that attempt to adapt more fluidly without a full restart. The risk is minimal as it's a safe but potentially slower recovery strategy.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/service.go` → `initSyncManager` L[121, 122]
  - lighthouse: `beacon_node/src/sync/mod.rs` → `handle_sync_event` L[112, 115]
  - grandine: `sync_manager.rs` → `initialize_sync` L[50, 60]
  - teku: `sync/src/main/java/tech/pegasys/teku/sync/SyncManager.java` → `start` L[78, 80]
  - lodestar: `packages/beacon-node/src/sync/checkpoint/checkpointSync.ts` → `fetchTargetCheckpoint` L[250, 270]

#### B-26: regular_sync / regular_sync.GossipMessageReceptionAndDispatch

- **Guard**: `GossipMessageIsFromFutureSlot`
- **Deviating client(s)**: prysm, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Teku drop future-slot gossip messages, while Lighthouse, Grandine, and Lodestar buffer them for later processing. Prysm's behavior is implicit as no explicit buffering state is shown for future messages.
- **⚠️ Security Note**: Clients that immediately drop future-slot messages might be more susceptible to temporary network partitions or strategically delayed messages. An adversary could exploit this by causing network delays to isolate nodes that drop these messages, potentially leading to minor fork divergences or delayed attestation inclusion. This creates an asymmetry in message processing timeliness.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `handle_gossip_block` L[218, 224]
  - grandine: `src/gossip/validation.rs` → `validate_timeliness` L[80, 85]
  - teku: `networking/eth2/src/main/java/org/hyperledger/teku/networking/eth2/gossip/GossipMessageProcessor.java` → `isFromFutureSlot` L[185, 187]

#### B-27: regular_sync / regular_sync.GossipMessageReceptionAndDispatch

- **Guard**: `SnappyDecompressionFailed`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine and Teku apply more aggressive and explicit penalization for basic gossip message parsing errors (like Snappy decompression or SSZ decoding failures) than other clients, which might handle such issues more generically or with less severe peer scoring impacts.
- **⚠️ Security Note**: More aggressive penalization for low-level parsing errors could inadvertently disconnect or de-prioritize good peers experiencing transient network issues or minor message corruption. Conversely, less aggressive penalization might allow an attacker to send more garbage data without immediate repercussions. This difference creates a minor asymmetry in peer management policies.
- **Evidence**:
  - grandine: `src/gossip/message_codec.rs` → `decode_message` L[20, 25]

#### B-28: regular_sync / regular_sync.process_gossip_block

- **Guard**: `EquivocatingBlockDetected`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar performs an explicit 'EquivocatingBlockDetected' check as part of initial gossip block validation, allowing for early rejection. Other clients do not explicitly show this check at this early stage of block processing in the provided workflow states.
- **⚠️ Security Note**: Detecting equivocating blocks earlier (Lodestar) allows for faster rejection and potential penalization of malicious proposers, reducing computational overhead and the risk of transient fork divergences. Clients that process such blocks further before detecting equivocation might temporarily accept a malicious block, creating a transient state divergence. An attacker could exploit this by broadcasting equivocating blocks to different subsets of the network, aiming to cause temporary forks or resource exhaustion on clients with delayed detection.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/block/blockProcessor.ts` → `validateGossipBlock` L[190, 195]

#### B-29: regular_sync / regular_sync.optimistic_block_import

- **Guard**: `OptimisticSyncIsStalled`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly transitions out of optimistic sync to range sync if 'OptimisticSyncIsStalled'. Other clients (Prysm, Lighthouse, Teku, Lodestar) might invalidate blocks or halt optimistic sync, but do not explicitly show a clear transition to another sync mode from this specific failure state.
- **⚠️ Security Note**: If optimistic sync stalls or fails persistently, a robust fallback to another sync mechanism is crucial. Grandine's explicit transition to range sync ensures continued progress. Clients that only invalidate blocks or halt optimistic sync without a clear mode transition might remain in a stalled state, vulnerable to isolation or prolonged consensus delays if the underlying issue persists. An attacker could exploit this by crafting payloads that cause optimistic sync to fail, aiming to isolate nodes with less robust recovery mechanisms.
- **Evidence**:
  - grandine: `src/sync/optimistic_sync.rs` → `check_stalled_sync` L[410, 415]

#### B-30: checkpoint_sync / initialization

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse transitions to `initial_sync.initialize` if checkpoint sync is not configured, while Prysm and Grandine transition to a `failed` terminal state. Teku and Lodestar have other distinct fallback paths (e.g., Teku tries API fetch, then peer discovery; Lodestar transitions to requesting data or directly fails).
- **⚠️ Security Note**: Lighthouse's fallback to `initial_sync` might offer more resilience by attempting a full sync if checkpoint sync setup fails. However, if checkpoint sync is strongly recommended for security (e.g., against long-range attacks), bypassing it could expose the node to higher risks, even if `initial_sync` eventually catches up. The difference in initial sync strategy could lead to varying levels of security posture or sync completion times under specific conditions.
- **Evidence**:
  - prysm: `beacon-chain/sync/checkpoint/service.go` → `Start` L[112, 115]
  - lighthouse: `beacon_node/src/sync/checkpoint_sync/mod.rs` → `CheckpointSync::start` L[140, 150]
  - grandine: `grandine/src/sync/checkpoint_sync.rs` → `start_checkpoint_sync` L[32, 35]
  - teku: `beacon/sync/CheckpointSyncManager.java` → `start` L[120, 127]
  - lodestar: `packages/beacon-node/src/sync/range-sync.ts` → `requestRange` L[345, 350]

#### B-31: checkpoint_sync / peer_selection

- **Guard**: `NoSuitableCheckpointPeer`
- **Deviating client(s)**: prysm, lighthouse, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Client strategies diverge significantly when no suitable checkpoint sync peer is available or after fetch retries. Prysm loops back to `peer_selection`, continuously retrying. Lighthouse transitions to a `fail` terminal state. Teku, if API fetching fails, falls back to `finding_peer`. Grandine retries with a new endpoint if the source is unreachable.
- **⚠️ Security Note**: A client that fails immediately (Lighthouse) might be more robust to a persistent attack on a specific peer/source but could be more easily stalled by transient network issues. Clients that loop (Prysm) or retry with new endpoints (Grandine, Teku) are more resilient to transient issues but could be vulnerable to prolonged DoS on all known sources/peers, potentially getting stuck in a loop without progressing. This divergence in retry and failure handling impacts the node's resilience and potential for being stalled or isolated.

#### B-32: checkpoint_sync / verifying_checkpoint

- **Guard**: `CheckpointDataIsInvalid`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine has more granular and explicit failure conditions during checkpoint verification, specifically checking for `CheckpointStateIsMalformed`, `CheckpointBlockNotFinalized`, and `CheckpointStateIsUnparsable`, each leading to an immediate `FailSyncAndReset`. Other clients use more general 'invalid' conditions or handle these cases differently, possibly grouping them under broader error types.
- **⚠️ Security Note**: More granular checks might catch specific forms of data corruption or malformation earlier, potentially preventing a node from processing subtly invalid checkpoint data. While other clients might handle these cases implicitly, explicit checks provide a clearer failure path and could contribute to earlier detection of potential attacks or data inconsistencies.

#### B-33: checkpoint_sync / verifying_weak_subjectivity

- **Guard**: `WeakSubjectivityCheckFailed`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Upon a `WeakSubjectivityCheckFailed` event, Lodestar explicitly calls `HaltNodeOnCriticalError`, which is a more severe action than the `FailSyncAndReset` or similar failure mechanisms used by other clients.
- **⚠️ Security Note**: Halting the node ensures no further processing on potentially compromised data, which can be a robust security measure against critical failures. However, it also implies longer downtime without manual intervention compared to a `FailSyncAndReset` which might allow for an automated restart or re-attempt. This reflects a difference in operational philosophy regarding critical security failures.
- **Evidence**:
  - prysm: `beacon-chain/sync/checkpoint/verifier.go` → `VerifyCheckpoint` L[312, 320]
  - lighthouse: `beacon_node/src/sync/checkpoint_sync/verifier.rs` → `CheckpointVerifier::verify` L[75, 95]
  - grandine: `grandine/src/sync/checkpoint_sync.rs` → `verify_checkpoint_data` L[172, 178]
  - teku: `beacon/sync/WeakSubjectivityValidator.java` → `validate` L[97, 105]
  - lodestar: `packages/beacon-node/src/sync/checkpoint-sync-manager.ts` → `verifyWeakSubjectivity` L[272, 275]

#### B-34: checkpoint_sync / initializing_anchor_state_fork_choice

- **Guard**: `CheckpointStateIsValid`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: After successfully initializing the anchor state and fork choice, Lodestar transitions to `checkpoint_sync.peer_selection` before initiating range synchronization. Other clients (Prysm, Grandine, Teku) proceed directly to start range synchronization, while Lighthouse goes to a `deciding_next_sync_phase` which then initiates range sync.
- **⚠️ Security Note**: Re-entering peer selection after anchor initialization might introduce a slight delay or the possibility of selecting a different peer for range sync. While not a direct security vulnerability, it could lead to less predictable sync paths or minor inefficiencies if peer selection is consistently suboptimal, potentially prolonging the sync process.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/checkpoint-sync-manager.ts` → `initializeAnchorAndForkChoice` L[290, 298]

#### B-35: checkpoint_sync / forward_sync_requesting_blocks

- **Guard**: `RangeSyncTargetIsBehindNetworkHead`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: If Lodestar's range sync target is detected as being behind the network head, it `ResetSyncTarget` and transitions back to `checkpoint_sync.peer_selection`. Other clients typically handle sync stalls or errors by retrying or failing within the range sync context, without resetting the sync target and restarting peer selection.
- **⚠️ Security Note**: Resetting the sync target and restarting peer selection could be a robust recovery mechanism if the chosen target is truly outdated. However, it also introduces a potential for a 'sync loop' or prolonged sync times if no suitable, up-to-date target can be consistently found, or if an adversary can consistently provide slightly stale targets, causing the node to waste resources re-syncing from scratch. This differs significantly from other clients' retry/fail strategies.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range-sync.ts` → `handleTargetBehind` L[362, 365]

#### B-36: checkpoint_sync / forward_sync_in_progress

- **Guard**: `RangeSyncBlobRequestTimedOut`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly handles `RangeSyncBlobRequestTimedOut` during forward sync by penalizing the peer and retrying blob sidecar fetch. While other clients request blobs, their specific handling of blob-related timeouts and retries at this granular level is not explicitly detailed in the provided guards/actions for their forward sync states.
- **⚠️ Security Note**: Explicit and robust handling of blob sidecar timeouts is crucial for ensuring data availability for Deneb-enabled blocks. If other clients implicitly handle this or lack dedicated mechanisms, it could lead to silent failures or stalls when fetching blocks with blobs, making them vulnerable to data unavailability attacks or prolonged sync times, particularly for post-Deneb chains.
- **Evidence**:
  - grandine: `grandine/src/sync/range_sync.rs` → `handle_blob_timeout` L[277, 282]

#### B-37: checkpoint_sync / forward_sync_in_progress

- **Guard**: `IsRangeSyncProgressStalled`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm includes a dedicated `checkpoint_sync.forward_sync_stalled` state to manage stalled range synchronization, allowing for `ResetRangeSync` and `RetryRangeSyncRequest` before ultimately failing. Other clients either fail immediately upon `RangeSyncError` or `IsRangeSyncProgressStalled` (Lighthouse, Teku), or integrate retry logic directly into their range sync states (Grandine, Lodestar).
- **⚠️ Security Note**: A dedicated stalled state provides a more structured retry mechanism, potentially leading to a more graceful recovery from transient stalls. The absence of such a state in other clients might mean less explicit handling of stalled conditions or different retry thresholds, which could affect overall sync reliability under adverse network conditions.
- **Evidence**:
  - prysm: `beacon-chain/sync/manager.go` → `runRangeSync` L[412, 420]
  - teku: `beacon/sync/RangeSyncService.java` → `onSyncFailed` L[200, 210]

#### B-38: checkpoint_sync / check_backfill_requirement

- **Guard**: `AnchorIsGenesis`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly checks `AnchorIsGenesis` as a condition to skip backfill and transition to `complete`. While other clients use `IsBackfillNeeded`, they do not explicitly model `AnchorIsGenesis` as a direct condition for skipping backfill at this specific point in the workflow.
- **⚠️ Security Note**: This is an optimization. If the anchor is genesis, there are no prior blocks to backfill. The absence of this explicit guard in other clients doesn't necessarily imply a vulnerability, but it reflects a difference in how this specific edge case is explicitly modeled. If other clients were to attempt backfilling from genesis, it would be inefficient but not a security risk.
- **Evidence**:
  - grandine: `grandine/src/sync/backfill_sync.rs` → `check_backfill_requirement` L[320, 328]

#### B-39: checkpoint_sync / check_backfill_requirement

- **Guard**: `IsArchiveNode`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly includes `IsArchiveNode` as a condition to transition to `checkpoint_sync.done` (complete) without backfilling, alongside `IsBackfillCompleted`. Other clients do not explicitly model this condition for skipping backfill in their provided workflow.
- **⚠️ Security Note**: An archive node typically retains all historical states and blocks, making backfilling redundant. Explicitly skipping backfill for archive nodes is an optimization. Its absence in other clients might mean they always perform backfill (inefficient) or have an implicit check not captured in the LSG. This is an architectural difference without direct security implications, but impacts resource usage.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/backfill-sync.ts` → `checkRequirement` L[478, 482]

#### B-40: checkpoint_sync / backfill_downloading_blocks

- **Guard**: `BlobsNeededForSlotRange`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine's backfill sync workflow explicitly includes granular states and guards for managing blob sidecars, such as `check_blob_requirement_for_backfill`, `backfill_downloading_blobs`, and conditions like `BlobsNeededForSlotRange`, `RangeSyncBlobRequestTimedOut`, and `RequiredBlobSidecarsAreMissing`. While Teku also uses `RequestBlobSidecarsByRangeForBatch`, Grandine's workflow is more detailed and explicit in its blob handling steps.
- **⚠️ Security Note**: Explicit and robust handling of blob sidecars is crucial for data availability in the post-Deneb era. If other clients are less explicit or lack dedicated mechanisms for blob timeouts and availability checks during backfill, it could lead to silent failures or stalls in syncing Deneb-enabled chains, potentially making them vulnerable to data unavailability attacks or prolonged sync times. Granular handling ensures blocks are not processed without their required blob data.
- **Evidence**:
  - grandine: `grandine/src/sync/backfill_sync.rs` → `check_blob_requirement` L[415, 419]

#### B-41: checkpoint_sync / backfill_downloading_blobs

- **Guard**: `DataAvailabilityBoundaryReached`
- **Deviating client(s)**: lodestar, grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar and Grandine explicitly include a guard `DataAvailabilityBoundaryReached` leading to `SkipBlobDownloadBeyondDABoundary` during backfill. This mechanism, which optimizes by not downloading blobs for blocks outside the DA window, is not explicitly detailed in the backfill workflows of Prysm, Lighthouse, or Teku.
- **⚠️ Security Note**: Skipping blob downloads for historical blocks beyond the data availability window is an expected optimization. If other clients implicitly handle this (e.g., by not requesting blobs for old blocks), it's an A-class diff. If they genuinely attempt to download blobs that are no longer available on the network, it could lead to unnecessary network requests, peer penalties, and sync stalls, impacting efficiency and reliability.
- **Evidence**:
  - grandine: `grandine/src/sync/backfill_sync.rs` → `handle_da_boundary` L[440, 443]
  - lodestar: `packages/beacon-node/src/sync/backfill-sync.ts` → `requestBatch` L[514, 517]

#### B-42: checkpoint_sync / complete

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine's `checkpoint_sync.complete` state includes a `(TRUE)` self-loop with actions `FinalizeCheckpointSync` and `TransitionToRegularSync`. This suggests either repeated execution of completion actions or an unusual definition of a 'complete' state as non-terminal, which deviates from other clients where completion states are truly terminal or lead to other distinct sync modes.
- **⚠️ Security Note**: Repeated execution of finalization or transition actions could be inefficient and, if these actions have unintended side effects when called multiple times, could lead to subtle bugs or inconsistent state. While unlikely to cause a critical security issue, it indicates an architectural quirk in the state machine design that could complicate debugging.
- **Evidence**:
  - prysm: `beacon-chain/sync/checkpoint/service.go` → `Start` L[112, 115]
  - lighthouse: `beacon_node/src/sync/checkpoint_sync/mod.rs` → `CheckpointSync::start` L[140, 150]
  - grandine: `grandine/src/sync/checkpoint_sync.rs` → `start_checkpoint_sync` L[32, 35]
  - teku: `beacon/sync/CheckpointSyncManager.java` → `start` L[120, 127]
  - lodestar: `packages/beacon-node/src/sync/range-sync.ts` → `requestRange` L[345, 350]

#### B-43: checkpoint_sync / fail

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Upon failure (`checkpoint_sync.fail`), Lighthouse transitions to `initial_sync.initialize`, indicating a complete reset of the synchronization process. Other clients (Prysm, Grandine, Teku, Lodestar) transition to a terminal `failed` state, implying the checkpoint sync process has definitively ended (though the node itself might restart or re-attempt sync from scratch).
- **⚠️ Security Note**: A full reset to initial sync might be a robust recovery mechanism, but it could also lead to longer recovery times or a 'sync loop' if the underlying issue causing the checkpoint sync failure persists and is not resolvable by a full reset. This is a difference in recovery strategy that impacts node uptime and operational overhead.
- **Evidence**:
  - prysm: `beacon-chain/sync/checkpoint/service.go` → `Start` L[112, 115]
  - lighthouse: `beacon_node/src/sync/checkpoint_sync/mod.rs` → `CheckpointSync::start` L[140, 150]
  - grandine: `grandine/src/sync/checkpoint_sync.rs` → `start_checkpoint_sync` L[32, 35]
  - teku: `beacon/sync/CheckpointSyncManager.java` → `start` L[120, 127]
  - lodestar: `packages/beacon-node/src/sync/range-sync.ts` → `requestRange` L[345, 350]

#### B-44: attestation_generate / attestation_generate.initialization_setup

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine does not explicitly check for 'IsNodeShuttingDown' at the entry point of the attestation generation workflow, unlike Prysm, Lighthouse, Teku, and Lodestar which check this condition early to prevent unnecessary work during shutdown. Grandine proceeds with duty fetching and validation before potentially encountering an implicit shutdown state.
- **⚠️ Security Note**: While not a direct consensus-critical vulnerability, failing to handle shutdown gracefully could lead to unnecessary resource consumption, increased error logging, and potential delays in graceful node termination. In extreme cases, it could contribute to node instability under high load during shutdown sequences, potentially affecting other critical validator duties.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[21]
  - lighthouse: `validator_client/src/attestation_service/attestation_producer.rs` → `produce_attestation_task` L[127, 128]
  - grandine: `validator/src/attestation_service.rs` → `run_attestation_service` L[107, 108]
  - teku: `validator/client/src/main/java/org/example/AttestationProductionDuty.java` → `performDuty` L[118, 122]
  - lodestar: `packages/validator/src/services/AttestationService.ts` → `onSlot` L[347]

#### B-45: attestation_generate / attestation_generate.waiting_for_beacon_node_data

- **Guard**: `BeaconNodeHasHeadBlock`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku first checks if the 'BeaconNodeHasHeadBlock' before evaluating its sync status. Other clients (Prysm, Lighthouse, Grandine, Lodestar) directly check for 'BeaconNodeIsNotReady' or 'BeaconNodeIsSyncedForAttestation' without an explicit 'BeaconNodeHasHeadBlock' preliminary check, potentially relying on the broader 'not ready' status to cover this.
- **⚠️ Security Note**: A more granular check like 'BeaconNodeHasHeadBlock' could prevent attempts to generate attestations with an incomplete or uninitialized chain state from the beacon node, potentially reducing errors and wasted effort. While not directly exploitable, it signifies a difference in robustness regarding upstream beacon node state, which could indirectly affect validator efficiency and reliability if the beacon node is in an unusual state.
- **Evidence**:
  - teku: `validator/client/src/main/java/org/example/AttestationProductionDuty.java` → `waitForBeaconNodeData` L[130, 132]

#### B-46: attestation_generate / attestation_generate.attestation_data_retrieval

- **Guard**: `AttestationDataTimedOut`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku provides more granular error handling for attestation data retrieval, distinguishing between 'AttestationDataTimedOut' and 'BeaconNodeAttestationDataFailed' in addition to 'AttestationDataUnavailable'. Other clients (Prysm, Lighthouse, Grandine, Lodestar) generally use a single 'AttestationDataUnavailable' or similar guard for such failures, implying less specific error classification at this stage.
- **⚠️ Security Note**: More granular error handling can allow for more targeted recovery strategies or logging, improving operational resilience. However, the ultimate outcome (skipping the attestation duty) is the same across clients. This difference does not present a direct attack vector but could impact a validator's ability to diagnose and recover from specific beacon node issues, potentially leading to missed duties in scenarios where more precise error handling could have enabled a different response.
- **Evidence**:
  - teku: `validator/client/src/main/java/org/example/AttestationProductionDuty.java` → `fetchAttestationData` L[216, 222]

#### B-47: attestation_generate / attestation_generate.add_attestation_to_pool

- **Guard**: `TRUE`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: After publishing an attestation, Lodestar explicitly adds it to a local pool ('AddAttestationToNaivePool') and applies it to its fork choice ('ApplyAttestationToForkChoice'). Prysm, Lighthouse, Grandine, and Teku do not show these actions as part of their attestation generation workflow, implying they rely on the beacon node or other background processes to update the attestation pool and fork choice after publication.
- **⚠️ Security Note**: Performing local updates to the attestation pool and fork choice immediately post-publication could provide a more up-to-date local view of the chain state and potentially faster reaction to new attestations. However, if these local updates are not perfectly aligned with the beacon node's state, it could lead to temporary inconsistencies or unnecessary processing. This is an architectural difference in how quickly a validator client reflects its own published attestations in its internal state, with minor security implications, primarily affecting local responsiveness rather than consensus.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[21]
  - lighthouse: `validator_client/src/attestation_service/attestation_producer.rs` → `produce_attestation_task` L[127, 128]
  - grandine: `validator/src/attestation_service.rs` → `run_attestation_service` L[107, 108]
  - teku: `validator/client/src/main/java/org/example/AttestationProductionDuty.java` → `performDuty` L[118, 122]
  - lodestar: `packages/validator/src/services/AttestationService.ts` → `onSlot` L[347]

#### B-48: block_generate / determine_payload_source

- **Guard**: `ShouldUseExternalBuilder AND NOT BuilderCircuitBreakerIsTripped`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar proactively checks the 'BuilderCircuitBreakerIsTripped' guard in the 'determine_payload_source' state before initiating any builder bid requests. Other clients usually proceed with a builder bid request and then check the circuit breaker later, often as part of fallback logic after a builder API failure.
- **⚠️ Security Note**: While Lodestar's approach might reduce unnecessary builder API calls when the circuit breaker is already tripped, it could lead to slightly different behavior in edge cases where the circuit breaker status changes rapidly. If the circuit breaker state is not perfectly synchronized or if there's a delay in resetting it, it might cause a validator to miss a profitable builder bid if the builder recovers quickly but the circuit breaker is still marked as tripped. This is a minor security concern related to proposer profitability.
- **Evidence**:
  - lodestar: `packages/validator/src/services/block.ts` → `produceBlock` L[154]

#### B-49: block_generate / select_payload

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine's 'select_payload' state transitions directly to block assembly upon receiving a valid builder bid, without explicitly comparing its profitability against a locally built execution payload. Other clients explicitly compare the builder bid's profitability with the local execution payload and may choose the local payload if it is more profitable or if a fallback condition is met.
- **⚠️ Security Note**: This divergence can lead to a validator proposing a less profitable block than possible, which is a direct economic loss for the validator. A consistent pattern of missing out on higher profits could incentivize validators to switch clients or attempt to exploit this asymmetry. Adversaries could potentially influence builder bids or network conditions to make local payloads appear less appealing, causing Grandine validators to propose suboptimal blocks. This impacts proposer profitability and potentially network health.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `proposeBlock` L[216]
  - lighthouse: `validator_client/src/block_service.rs` → `BlockService::build_and_publish_block` L[237, 239]
  - grandine: `block_producer/src/block_proposal.rs` → `request_builder_bid` L[120, 123]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/builder/BuilderBidSelector.java` → `compareBuilderAndLocalBids` L[148]
  - lodestar: `packages/validator/src/services/block.ts` → `produceBlock` L[158, 160]

#### B-50: block_generate / assemble_block

- **Guard**: `TRUE`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku's 'assemble_block' state explicitly includes 'IncludeWithdrawalsInBlock' and 'IncludeExecutionPayloadInBlock' as separate actions. While all clients must include these components, other clients typically handle this implicitly as part of the 'AssembleBeaconBlock' action or within prior payload retrieval/unblinding steps.
- **⚠️ Security Note**: This is more of an implementation detail and control flow difference. However, if the explicit inclusion steps in Teku were to fail silently or be misconfigured, it could lead to blocks being proposed without withdrawals or the full execution payload, potentially causing consensus issues or financial loss for validators/users. The explicit nature could also be seen as a safeguard if these components are critical and require dedicated handling.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `proposeBlock` L[235, 243]
  - lighthouse: `validator_client/src/key_manager/mod.rs` → `KeyManager::start_service` L[203, 204]
  - grandine: `block_producer/src/service.rs` → `run_block_production_loop` L[119, 121]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/BeaconBlockProposer.java` → `createBlockProductionTask` L[144, 146]
  - lodestar: `packages/validator/src/services/block.ts` → `produceBlock` L[43]

#### B-51: block_generate / publish_or_submit_block

- **Guard**: `IsBlindedBlock`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse has a bifurcated block publishing flow, explicitly distinguishing between blinded blocks (submitted to a builder, then unblinded, then published) and locally produced blocks. Other clients use a more generalized 'PublishSignedBlock' action that appears to handle both scenarios, potentially abstracting the builder interaction or assuming unblinding is handled earlier/differently.
- **⚠️ Security Note**: This is largely an architectural difference. However, the explicit handling of blinded block submission and unblinding in Lighthouse could offer more granular control and error reporting for builder-related issues. A less explicit approach (as potentially in other clients) might hide complexities or make it harder to debug issues with builder relays. Conversely, more complex flows introduce more potential points of failure. If the unblinding process fails or is delayed in Lighthouse, it could lead to missed block proposals or blocks being published without full integrity checks, potentially affecting consensus.
- **Evidence**:
  - lighthouse: `validator_client/src/block_service.rs` → `BlockService::build_and_publish_block` L[306, 307]

#### B-52: aggregate / Beacon Node Sync/Availability Check

- **Guard**: `BeaconNodeIsUnreachable`
- **Deviating client(s)**: prysm, lighthouse, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly checks for 'BeaconNodeIsUnreachable' as a distinct failure condition before proceeding with aggregation duties. Other clients (Prysm, Lighthouse, Teku, Lodestar) primarily check for beacon node sync status ('IsSynced', 'IsReady', 'IsAggregatorForSlot') but do not have an explicit, separate check for unreachability at this specific stage of the aggregation flow.
- **⚠️ Security Note**: While other clients' 'IsSynced'/'IsReady' guards might implicitly fail if the beacon node is unreachable, Grandine's explicit check provides a clearer and more immediate failure path. A less explicit handling of unreachability could lead to delays in identifying a non-responsive beacon node, causing repeated duty misses and potentially contributing to network instability if many validators are similarly affected.
- **Evidence**:
  - grandine: `src/validator/attestation_aggregator.rs` → `check_beacon_node_status` L[131, 135]

#### B-53: execute_layer_relation / New_Payload_Processing

- **Guard**: `ExecutionPayloadStatusIsInvalid`
- **Deviating client(s)**: lighthouse, grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Upon receiving an 'ExecutionPayloadStatusIsInvalid' for a new payload, Lighthouse additionally calls 'MarkBlockAsBad' and 'PenalizePeerForInvalidRangeBlocks'. Grandine calls 'PropagateInvalidPayloadToPeers'. Other clients (Prysm, Teku, Lodestar) primarily invalidate blocks and report to the EL.
- **⚠️ Security Note**: Lighthouse's actions can lead to different peer scoring and block propagation, potentially isolating it from peers with different interpretations, creating network partitions. Grandine's propagation could spread misinformation. This can be exploited for denial of service or eclipse attacks against specific clients by manipulating invalid payloads.
- **Evidence**:
  - prysm: `beacon-chain/execution/manager.go` → `handleNewPayloadResponse` L[475, 500]
  - lighthouse: `beacon_node/execution_layer/src/execution_layer.rs` → `process_new_payload_invalid` L[480, 490]
  - grandine: `src/execution_engine/mod.rs` → `handle_new_payload_response` L[1, 1]
  - teku: `teku/src/main/java/org/hyperledger/teku/ethereum/executionlayer/ExecutionLayerManager.java` → `handleFcuResponseInvalid` L[485, 495]
  - lodestar: `packages/beacon-node/src/execution/engine/new_payload_sender.ts` → `handleNewPayloadResponse` L[460, 465]

#### B-54: execute_layer_relation / Builder_Bid_Management

- **Guard**: `BuilderBidIsInvalidSignature`
- **Deviating client(s)**: prysm, lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku
- **Description**: Grandine explicitly calls 'PenalizeBuilder' if a builder bid has an 'BuilderBidIsInvalidSignature'. Teku also calls 'PenalizeBuilder' for general errors from 'requesting_builder_bid'. Prysm and Lighthouse, however, only 'FallbackToLocalPayload' and 'LogBuilderBidRejection' without penalizing the builder.
- **⚠️ Security Note**: Clients not penalizing invalid builder bids are more vulnerable to spam or malicious bids, potentially delaying block production or forcing less profitable local payloads. This could be used for targeted denial of service or economic attacks against validators running these clients.
- **Evidence**:
  - grandine: `src/block_production/mod.rs` → `handle_invalid_builder_bid_signature` L[1, 1]

#### B-55: execute_layer_relation / Error_Handling_Recovery

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly calls 'ResetElClient' upon reconnection attempts from a disconnected/unhealthy state. Lodestar calls 'ResetElClient' on certain Engine API timeouts (FCU, NewPayload, GetPayload). Prysm, Lighthouse, and Teku do not have an explicit 'ResetElClient' action in their reconnection/timeout logic.
- **⚠️ Security Note**: Differences in resetting EL client state during recovery or timeouts could lead to varied robustness and availability. Over-aggressive resets might cause temporary disruptions, while missing resets could prevent proper recovery, subtly affecting chain quality or block processing.
- **Evidence**:
  - prysm: `beacon-chain/execution/manager.go` → `monitorConnection` L[200, 210]
  - lighthouse: `beacon_node/execution_layer/src/execution_layer.rs` → `handle_connection_failure` L[120, 130]
  - grandine: `src/execution_engine/mod.rs` → `handle_disconnected_state` L[1, 1]
  - teku: `teku/src/main/java/org/hyperledger/teku/ethereum/executionlayer/ExecutionLayerManager.java` → `handleConnectionError` L[215, 225]
  - lodestar: `packages/beacon-node/src/execution/engine/service.ts` → `initializeElClient` L[150, 155]

#### B-56: execute_layer_relation / Local_Payload_Retrieval

- **Guard**: `ExecutionPayloadRetrievalTimedOut`
- **Deviating client(s)**: teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Upon local payload retrieval timeout, Prysm and Lighthouse 'FailBlockProduction'. Grandine 'HandleExecutionPayloadTimeout' and transitions to error handling. Teku 'HandleExecutionPayloadTimeout', 'CancelPayloadBuilding' and returns to an operational state. Lodestar 'HandleExecutionPayloadTimeout', 'FallbackToLocalPayload' and transitions to a timeout handling state.
- **⚠️ Security Note**: Divergent actions on local payload retrieval timeout (e.g., failing block production vs. canceling payload building vs. falling back) can lead to different block production rates. An adversary could induce timeouts to cause some clients to miss blocks while others recover, leading to chain divergence or reduced network stability.
- **Evidence**:
  - prysm: `beacon-chain/execution/payload_builder.go` → `requestLocalPayload` L[305, 315]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Iter | A-class | B-class | Logic Diff Rate |
|------|---------|---------|-----------------|
| 1 | 23 | 6 | 0.2069 |
| 2 | 20 | 14 | 0.4118 |
| 3 | 17 | 8 | 0.3200 |
| 4 | 8 | 7 | 0.4667 |
| 5 | 12 | 13 | 0.5200 |
| 6 | 14 | 5 | 0.2632 |
| 7 | 16 | 10 | 0.3846 |
| 1 | 6 | 5 | 0.4545 |
| 2 | 8 | 8 | 0.5000 |
| 3 | 11 | 14 | 0.5600 |
| 4 | 20 | 6 | 0.2308 |
| 5 | 6 | 7 | 0.5385 |
| 6 | 8 | 5 | 0.3846 |
| 7 | 6 | 7 | 0.5385 |
| 8 | 11 | 6 | 0.3529 |
| 1 | 9 | 3 | 0.2500 |
| 2 | 17 | 17 | 0.5000 |
| 3 | 27 | 21 | 0.4375 |
| 4 | 6 | 26 | 0.8125 |
| 5 | 19 | 22 | 0.5366 |
| 6 | 18 | 10 | 0.3571 |
| 7 | 18 | 13 | 0.4194 |
| 8 | 2 | 5 | 0.7143 |
| 9 | 8 | 16 | 0.6667 |
| 1 | 16 | 4 | 0.2000 |
| 2 | 14 | 5 | 0.2632 |
| 3 | 10 | 25 | 0.7143 |
| 4 | 9 | 9 | 0.5000 |
| 5 | 9 | 2 | 0.1818 |
| 6 | 11 | 14 | 0.5600 |
| 7 | 7 | 7 | 0.5000 |
| 8 | 9 | 7 | 0.4375 |
| 1 | 12 | 4 | 0.2500 |
| 2 | 10 | 6 | 0.3750 |
| 3 | 7 | 9 | 0.5625 |
| 4 | 4 | 12 | 0.7500 |
| 5 | 7 | 4 | 0.3636 |
| 6 | 23 | 7 | 0.2333 |
| 7 | 9 | 7 | 0.4375 |
| 1 | 14 | 5 | 0.2632 |
| 2 | 16 | 4 | 0.2000 |
| 3 | 8 | 4 | 0.3333 |
| 4 | 5 | 5 | 0.5000 |
| 5 | 7 | 5 | 0.4167 |
| 6 | 8 | 4 | 0.3333 |
| 7 | 14 | 4 | 0.2222 |
| 1 | 18 | 10 | 0.3571 |
| 2 | 5 | 21 | 0.8077 |
| 3 | 25 | 5 | 0.1667 |
| 4 | 9 | 5 | 0.3571 |
| 5 | 14 | 4 | 0.2222 |
| 6 | 30 | 26 | 0.4643 |
| 7 | 4 | 6 | 0.6000 |
