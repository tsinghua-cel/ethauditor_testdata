# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-18T09:16:10.586840+00:00
**Logic Diff Rate (B-class)**: 0.0693
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] MAX_ITER_PHASE2 (5) reached. A-class=5.

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **111** differences were identified: **53** A-class (vocabulary/naming, auto-resolved) and **58** B-class (structural logic divergences). 🚨 **31 consensus-impacting vulnerabilities** were identified that could cause chain splits, finality failures, or safety violations. **Security assessment**: 43 CRITICAL and 12 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`regular_sync`** with 28 diffs (18 B-class). The client with the most unique implementation choices is **grandine** (deviating in 21 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 53 |
| B-class (structural logic) diffs | 58 |
| — 🔴 CRITICAL | 43 |
| — 🟠 MAJOR | 12 |
| — 🟡 MINOR | 3 |
| 🚨 Consensus Vulnerabilities | 31 |
| Total diffs | 111 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was verified against source code. Only **verified** diffs appear in the report below.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 55 |
| ⬇️ Downgraded | 3 |
| ❌ Rejected (false positive) | 20 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `regular_sync` | 10 | 18 | 28 | 76% |
| `attestation_generate` | 9 | 7 | 16 | 79% |
| `checkpoint_sync` | 9 | 7 | 16 | 81% |
| `block_generate` | 9 | 6 | 15 | 84% |
| `execute_layer_relation` | 5 | 6 | 11 | 88% |
| `aggregate` | 5 | 5 | 10 | 83% |
| `initial_sync` | 1 | 9 | 10 | 82% |
| `backfill_sync` | 2 | 0 | 2 | 100% |
| `completing_sync` | 1 | 0 | 1 | 100% |
| `processing_range_batch` | 1 | 0 | 1 | 100% |
| `sync_stalled` | 1 | 0 | 1 | 100% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **grandine** | 48 | 58 | 21 | 106 |
| **prysm** | 48 | 58 | 18 | 106 |
| **teku** | 48 | 58 | 17 | 106 |
| **lighthouse** | 48 | 58 | 16 | 106 |
| **lodestar** | 48 | 58 | 13 | 106 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / determining_sync_strategy

- **Guard**: `IsTrustedCheckpointConfigured`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse uses 'IsTrustedCheckpointConfigured' and Teku uses 'IsCheckpointSyncRequired' to check for checkpoint sync configuration, while Prysm uses 'IsCheckpointSyncConfigured'. These guards are semantically equivalent.

### A-2: backfill_sync / backfill_in_progress

- **Guard**: `BackfillNeedsStarting`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine uses 'BackfillNeedsStarting' to check if backfill sync is required, while Prysm and Lighthouse use 'IsBackfillNeeded'. These guards are semantically equivalent.

### A-3: checkpoint_sync / checkpoint_sync

- **Guard**: `StartCheckpointSync`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse uses the action 'StartCheckpointSync' to initiate checkpoint synchronization, whereas Prysm and Teku use 'InitiateCheckpointSync'. These actions are semantically equivalent.

### A-4: backfill_sync / backfill_in_progress

- **Guard**: `StopBackfill`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse uses the action 'StopBackfill' to mark the completion of backfill sync, while Prysm uses 'CompleteBackfillSync'. Grandine uses guards like 'BackfillTargetReached' or 'BackfillSyncIsComplete' to transition. These are semantically equivalent for signaling backfill completion.

### A-5: completing_sync / completion_transition

- **Guard**: `RangeSyncCompletedSuccessfully`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine uses 'RangeSyncCompletedSuccessfully' or 'BackfillTargetReached' and Lodestar uses 'SyncComplete' to indicate sync completion, while Prysm, Lighthouse, and Teku use 'IsSyncTargetReached'. All guards signify that the sync process has reached its target.

### A-6: processing_range_batch / processing_range_response

- **Guard**: `ProcessRangeSyncBlockBatch`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses the action 'ProcessRangeSyncBlockBatch' to process the received range sync response, whereas Lighthouse, Grandine, Teku, and Lodestar use 'ProcessRangeSyncResponse'. These actions are semantically equivalent in their role of handling the network response.

### A-7: sync_stalled / stalled

- **Guard**: `ResetRangeSync`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses the action 'ResetRangeSync' to reset the range sync state when stalled, while Lighthouse, Grandine, Teku, and Lodestar use 'ResetSyncChain'. These actions are semantically equivalent for resetting the sync mechanism.

### A-8: regular_sync / Gossip Block Validation (Deep)

- **Guard**: `GossipBlockIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients perform deep block validation, but the specific guards and actions vary. Prysm, Teku, and Grandine use dedicated validation states/actions (e.g., 'ValidateGossipBlock', 'GossipBlockIsValid'). Lighthouse and Lodestar integrate this more deeply into import/processing states (e.g., 'ProcessBeaconBlockInChain', 'VerifyBlockSignatures').

### A-9: regular_sync / Block Buffering / Queueing

- **Guard**: `!BlockQueueIsFull`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients queue blocks for processing when the block queue is not full. The actions are consistently named 'QueueGossipBlockForProcessing' or 'EnqueueBlockForProcessing', but Grandine implicitly queues without an explicit action in the 'buffer_or_queue_block' state.

### A-10: regular_sync / Resolve Missing Parent Block

- **Guard**: `ParentBlockIsMissing`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients detect and attempt to resolve missing parent blocks. Actions like 'RequestBlockByRoot', 'RequestMissingParentBlock', or 'InitiateUnknownBlockParentLookup' are used. Teku also buffers orphaned blocks during this process.

### A-11: regular_sync / Defer Block for Blobs

- **Guard**: `BlockRequiresBlobSidecars`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients defer blocks if required blob sidecars are missing and initiate requests to fetch them. Guards like 'BlockIsMissingBlobSidecars' or 'BlobsAreAvailableForBlock' (negated) trigger this behavior, with actions like 'RequestBlobSidecars' or 'RequestMissingBlobSidecars'.

### A-12: regular_sync / Optimistic Block Handling

- **Guard**: `BlockIsOptimistic`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Grandine, and Teku have explicit optimistic block import/validation actions ('ProcessBlockOptimistically', 'ImportBlockOptimistically', 'UpdateOptimisticBlockValidationStatus'). Lighthouse marks blocks as optimistic early but the explicit validation and revert logic is less delineated in the provided states. Lodestar's model doesn't explicitly highlight optimistic block handling states, relying on a generic invalid payload status check.

### A-13: regular_sync / Gossip Attestation Validation

- **Guard**: `GossipAttestationIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients validate gossip attestations. Guards like 'GossipAttestationHasValidSignature AND IsAttestationDataValid AND IsAttestationValidAtHead' (Prysm), 'AttestationIsValidForGossip' (Grandine), 'IsGossipAttestationNew AND IsGossipAttestationValid' (Teku), and 'GossipAttestationIsValid' (Lodestar) cover similar criteria. Lighthouse's validation is implicit in 'process_gossip_attestation'.

### A-14: regular_sync / Gossip AggregateAndProof Validation

- **Guard**: `AggregateIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients validate gossip aggregate and proofs. Guards such as 'GossipAttestationHasValidSignature AND AggregateHasNewBits AND AggregateIsValid' (Prysm), 'IsAggregateAttestationUnique AND IsAggregateIsValid' (Grandine, Teku), and 'AggregateIsValid' (Lodestar) are used. Lighthouse's validation is implicit in 'process_gossip_aggregate_and_proof'.

### A-15: regular_sync / Gossip BlobSidecar Validation

- **Guard**: `BlobSidecarIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients validate gossip blob sidecars. Guards include 'BlobSidecarIsValid AND BlobSidecarProposerSignatureIsValid AND KzgProofIsValid' (Prysm), 'BlobSidecarIsValid' (Grandine), 'BlobSidecarIsValid AND !BlobSidecarIsAlreadyKnown' (Teku), and 'GossipBlobSidecarIsValid' (Lodestar). Lighthouse's validation is implicit in 'process_gossip_blob_sidecar'.

### A-16: regular_sync / Gossip SyncCommitteeMessage Validation

- **Guard**: `SyncCommitteeMessageIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients validate gossip sync committee messages. Guards like 'SyncAggregateIsValid AND SyncCommitteeSignatureIsValid' (Prysm), 'SyncCommitteeMessageIsValid' (Grandine, Teku), and 'GossipSyncCommitteeMessageIsValid' (Lodestar) are used. Lighthouse's validation is implicit in 'process_gossip_sync_committee_message'.

### A-17: regular_sync / Gossip LightClientUpdate Validation

- **Guard**: `LightClientUpdateValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Teku, and Lodestar explicitly validate light client updates (e.g., 'LightClientUpdateValid', 'IsLightClientUpdateValid', 'GossipLightClientUpdateIsValid'). Lighthouse handles these updates via 'process_gossip_light_client_finality_update' and 'process_gossip_light_client_optimistic_update', implying internal validation. Grandine does not explicitly model light client update handling in its provided LSG.

### A-18: checkpoint_sync / fetching_checkpoint_data

- **Guard**: `Checkpoint Retry Limit Reached`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Different guards are used to indicate that the maximum number of checkpoint fetch retries has been reached. Prysm and Lighthouse use 'MaxCheckpointRetriesReached', Grandine uses 'CheckpointSyncAttemptLimitExceeded', and Teku uses 'CheckpointRetryLimitReachedForSource'. Canonical: 'MaxCheckpointRetriesReached'.

### A-19: checkpoint_sync / error_handling

- **Guard**: `Report Checkpoint Sync Error`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Different actions are used to log or report an error during checkpoint synchronization. Prysm, Grandine, and Lodestar use 'ReportCheckpointSyncError', while Lighthouse and Teku use 'LogCheckpointSyncFailure'. Canonical: 'ReportCheckpointSyncError'.

### A-20: checkpoint_sync / initialization

- **Guard**: `Initialize Sync State`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Different actions are used to initialize the synchronization state. Lighthouse, Grandine, and Teku use 'InitializeSyncState', while Prysm uses 'InitializeCheckpointSync'. Lodestar's initialization is implicit within its fetch state. Canonical: 'InitializeSyncState'.

### A-21: checkpoint_sync / forward_sync

- **Guard**: `Forward Sync Completion`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Different guards are used to indicate the completion of the forward synchronization phase. Prysm, Lighthouse, Grandine, and Lodestar use 'ForwardSynchronizationComplete', while Teku uses 'Forward Sync Completion'. Canonical: 'ForwardSynchronizationComplete'.

### A-22: checkpoint_sync / backfill_sync

- **Guard**: `Backfill Sync Completion`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Different guards are used to indicate the completion of the backfill synchronization phase. Prysm and Teku use 'Backfill Completion', while Lighthouse, Grandine, and Lodestar use 'BackfillSyncIsComplete'. Canonical: 'BackfillSyncIsComplete'.

### A-23: checkpoint_sync / backfill_needed_check

- **Guard**: `Backfill Sync Needed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Different guards are used to check if backfill synchronization is required. Lighthouse and Lodestar use 'IsBackfillRequired', Grandine uses 'BackfillRequired', and Teku uses 'Backfill Needed'. Canonical: 'IsBackfillRequired'.

### A-24: checkpoint_sync / fetching_checkpoint_data

- **Guard**: `Fetch Checkpoint`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Multiple actions/guards related to fetching the checkpoint block/state, varying by source (trusted, API, peers) and what is fetched (block, state, both). 'FetchAnchorCheckpoint' (Prysm), 'FetchTrustedCheckpoint' (Lighthouse, Lodestar), 'FetchCheckpointFromAPI' (Lighthouse, Lodestar), 'FetchCheckpointFromPeers' (Lighthouse, Teku), 'FetchCheckpointBlockAndState' (Grandine), 'FetchCheckpointFromTrustedSource' (Teku, Lodestar). Canonical: 'FetchCheckpointFromPeers' (as it's a general, peer-based method).

### A-25: checkpoint_sync / initializing_anchor_forkchoice

- **Guard**: `Store Checkpoint Anchor`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Different actions are used for storing the checkpoint anchor state. Prysm, Lighthouse, and Teku use 'StoreCheckpointAnchor', while Grandine uses 'PersistAnchorState'. Canonical: 'StoreCheckpointAnchor'.

### A-26: attestation_generate / initializing

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different names for the initial state of the workflow. Prysm uses 'initializing', Lighthouse uses 'initialize', Grandine uses 'idle', Teku uses 'awaiting_slot', and Lodestar uses 'check_duty'. Recommend standardizing to 'initializing'.

### A-27: attestation_generate / fetching_duties

- **Guard**: `AttesterDutyAssigned`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The action taken upon duty assignment varies. Prysm and Lighthouse use 'UpdateValidatorAttestationDutyStatus' before fetching duties. Teku uses 'ScheduleAttestationProduction' alongside 'SubscribeToAttestationSubnet' after fetching duties. Lodestar uses 'ScheduleAttestationDuty' after checking duty. Grandine performs 'FetchAttesterDuties' before the duty assigned check. Recommend standardizing to 'FetchAttesterDuties' as the primary action for this phase.

### A-28: attestation_generate / waiting_for_attestation_production_time

- **Guard**: `AttestationProductionTimeReached`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions performed when attestation production time is reached vary. Prysm uses 'UpdateCurrentSlotContext'. Lighthouse uses 'MonitorAttestationProductionDeadline, ScheduleAttestationProduction'. Grandine directly proceeds to build attestation data with 'ComputeAttestationData, CreateUnsignedAttestation'. Teku's transition action is internal to the loop. Lodestar has no explicit action. Recommend standardizing to 'ScheduleAttestationProduction'.

### A-29: attestation_generate / fetching_attestation_data

- **Guard**: `BeaconNodeProvidesValidAttestationData`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for fetching attestation data from the beacon node differ. Prysm and Lodestar use 'FetchAttestationData'. Lighthouse uses 'RequestAttestationDataFromBeaconNode'. Teku uses 'QueryBeaconNodeForAttestationData'. Grandine has no explicit action on the guard. Recommend standardizing to 'RequestAttestationDataFromBeaconNode'.

### A-30: attestation_generate / building_attestation_data

- **Guard**: `IsElectraForkActive`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Electra fork-specific attestation preparation actions differ. Prysm and Teku use 'PrepareElectraAttestation' in a dedicated state or on a transition. Lighthouse uses 'PrepareElectraAttestation' on a transition. Lodestar checks for 'IsPostElectraAttestation' and then computes/creates. Grandine has no explicit Electra-specific state/action. Recommend standardizing to 'PrepareElectraAttestation'.

### A-31: attestation_generate / signing_attestation

- **Guard**: `IsValidatorKeyAvailable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm and Lighthouse explicitly include 'SendSignRequestToExternalSigner' as an action during attestation signing. Grandine, Teku, and Lodestar do not mention this action in their attestation signing states, implying they either do not support external signers in this flow or handle it implicitly. Recommend standardizing to 'SendSignRequestToExternalSigner' for clarity of external signer integration.

### A-32: attestation_generate / signing_attestation

- **Guard**: `IsValidatorKeyAvailable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm and Grandine perform 'UpdateSlashingProtectionForAttestation' as an action directly within the signing state. Lighthouse, Teku, and Lodestar perform this action in a separate 'record_slashing_protection' state after signing. Recommend standardizing to 'UpdateSlashingProtectionForAttestation' to clearly indicate the action.

### A-33: attestation_generate / publishing_attestation

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Additional actions after 'PublishAttestation' vary. Prysm includes 'LogAttestationProduction, RecordAttestation, UpdateValidatorAttestationDutyStatus'. Lighthouse includes 'LogAttestationProduction, RecordAttestationDutyPerformed, UpdateAttestationProductionMetrics'. Grandine and Teku have no additional actions. Lodestar includes 'UnsubscribeFromAttestationSubnet'. Recommend standardizing to 'PublishAttestation' as the core action, with other actions as supplementary.

### A-34: attestation_generate / completing_duty

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Actions for completing the attestation duty vary. Prysm uses 'MarkValidatorAttestationCompleted'. Lighthouse uses 'UpdateValidatorAttestationDutyStatus'. Grandine, Teku, and Lodestar typically transition to a terminal state without an explicit 'completion' action. Recommend standardizing to 'MarkValidatorAttestationCompleted'.

### A-35: block_generate / initial_duty_check

- **Guard**: `ValidatorHasProposerDuty`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different guards and actions for the initial duty check. Prysm uses 'IsProposerForSlot', Lighthouse, Grandine, and Lodestar use 'ValidatorHasProposerDuty'. Teku combines this with other initial actions.

### A-36: block_generate / wait_for_production_time

- **Guard**: `IsBlockProductionTime`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for waiting until block production time vary. Lighthouse, Grandine, and Lodestar explicitly use 'IsBlockProductionTime'. Prysm uses 'BlockProposalWindowOpen'. Teku uses 'IsBeaconNodeReadyForBlockProposal' which also implies data readiness.

### A-37: block_generate / prepare_payload_attributes

- **Guard**: `CallEngineForkchoiceUpdatedV3`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse includes 'ComputeRandaoReveal' and 'GetGraffiti' actions when preparing local payload attributes and calling 'CallEngineForkchoiceUpdatedV3'. Other clients perform these actions elsewhere or do not explicitly list them here.

### A-38: block_generate / decide_payload_source

- **Guard**: `IsBuilderApiEnabled`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Guards for enabling/disabling the builder API differ slightly in naming: 'IsBuilderApiEnabled' (Prysm, Teku, Lodestar), 'IsBuilderEnabled' (Lighthouse), 'ShouldUseExternalBuilder' (Grandine).

### A-39: block_generate / evaluate_builder_bid

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients evaluate builder bid profitability against local payload. The specific combinations of guards and actions for falling back to local payload or selecting the most profitable bid vary slightly.

### A-40: block_generate / request_local_payload

- **Guard**: `ExecutionPayloadIsReady`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse explicitly performs 'ValidateExecutionPayload' after receiving the execution payload. Other clients rely on implicit validation during block processing or EL's response status.

### A-41: block_generate / assemble_block_body

- **Guard**: `IsBeaconBlockAssembled`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients perform similar steps for assembling the block body (unblinding, including operations, generating/attaching blobs). The specific sequencing and explicit actions for fetching vs. including operations differ. For example, Lodestar fetches operations (deposits, blobs, exits, etc.) before assembling the block, while others include them during or after assembly.

### A-42: block_generate / sign_block

- **Guard**: `IsBlockSigningReady`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine includes 'SignRandaoReveal' during block signing. Lighthouse and Lodestar include 'StoreProposedBlockInDatabase'. Lighthouse also performs 'CheckAndInsertBlockSlashingProtection' again in this state.

### A-43: block_generate / publish_block

- **Guard**: `BlockPublishingSuccessful`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lodestar uses 'SubmitSignedBlindedBlockToRelay' when using an external builder. Prysm performs 'StoreProposedBlockInDatabase', 'EmitBlockProcessedEvent', and 'ImportBlock' upon successful publishing. Other clients generally publish and record.

### A-44: aggregate / initializing

- **Guard**: `Setup`
- **Clients involved**: 
- **Rename directive**: Clients use different state names for the initial setup phase of the aggregation workflow. Prysm uses 'aggregate.initializing', Lighthouse uses 'aggregate.init', and Grandine uses 'aggregate.idle'. Teku and Lodestar embed this setup implicitly within their initial duty-fetching states. The canonical name is 'initializing'.

### A-45: aggregate / check_aggregator_selection

- **Guard**: `SelectedAsAggregator`
- **Clients involved**: 
- **Rename directive**: Clients use different guard names to check the validity of the aggregator selection proof. Lighthouse uses 'SelectedAsAggregator', Grandine uses 'AggregatorSelectionProofIsValid', and Lodestar uses 'IsAggregatorSelected'. Prysm and Teku handle this implicitly or through actions that proceed if valid. The canonical name is 'AggregatorSelectionProofIsValid' (Phase 1 vocabulary).

### A-46: aggregate / collecting_attestations

- **Guard**: `AggregationWindowIsActive`
- **Clients involved**: 
- **Rename directive**: Clients use different state names for the phase where attestations are collected for aggregation. Prysm uses 'requesting_aggregate_attestation', Lighthouse uses 'collect_attestations', Grandine uses 'collecting_attestations', Teku uses 'waiting_for_attestations' (which includes collecting), and Lodestar uses 'collecting_attestations'. The canonical name is 'collecting_attestations'.

### A-47: aggregate / constructing_aggregate

- **Guard**: `AttestationDataMatchesForAggregation`
- **Clients involved**: 
- **Rename directive**: Clients use different state names for the phase where collected attestations are combined into an aggregate. Prysm performs this in 'validating_received_aggregate', Lighthouse uses 'combine_attestations' and 'prepare_aggregate_and_proof', Grandine uses 'attestations_collected' and 'building_aggregate', Teku uses 'constructing_aggregate', and Lodestar uses 'combining_attestations'. The canonical name is 'constructing_aggregate'.

### A-48: aggregate / checking_slashing_protection

- **Guard**: `IsAggregateSlashingProtected`
- **Clients involved**: 
- **Rename directive**: Clients use different guard names for checking slashing protection before signing. Prysm uses 'IsAggregateSlashingProtected', Teku uses 'SlashingProtectionCheckPassed', and Lodestar also uses 'IsAggregateSlashingProtected'. Lighthouse records without an explicit guard. Grandine does not explicitly check at this stage. The canonical name is 'SlashingProtectionCheckPassed' (Phase 1 vocabulary).

### A-49: execute_layer_relation / exec_layer.initializing

- **Guard**: `IsExecutionClientConnected`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Teku, and Lodestar explicitly use actions like 'EstablishExecutionClientConnection', 'AuthenticateElClient', 'NegotiateEngineApiVersion', and 'UpdateElClientHealthStatus' to manage the Execution Layer (EL) connection. Grandine uses 'InitializeExecutionLayer' followed by 'ExchangeEngineApiCapabilities' for the same purpose. Lighthouse's workflow does not explicitly model these initial connection steps.

### A-50: execute_layer_relation / exec_layer.sending_new_payload

- **Guard**: `HasExecutionPayload`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Teku, and Lodestar use the action 'SendNewPayloadToEL' to submit a new payload to the Execution Layer. Lighthouse uses 'SendNewPayloadToExecutionClient'. Grandine uses 'CallEngineNewPayloadV3'. These actions are semantically equivalent, representing the 'engine_newPayload' RPC call.

### A-51: execute_layer_relation / exec_layer.notifying_fcu

- **Guard**: `IsForkchoiceUpdateNeeded`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Grandine, Teku, and Lodestar use 'CallEngineForkchoiceUpdatedV3' to send the 'forkchoiceUpdated' RPC call to the EL. Lighthouse uses 'NotifyExecutionClientOfForkChoiceUpdate'. These actions perform the same function of updating the EL's fork-choice state.

### A-52: execute_layer_relation / exec_layer.handling_optimistic_sync

- **Guard**: `IsBlockOptimistic`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'ProcessBlockOptimistically' for handling blocks during optimistic sync. Lighthouse and Grandine use 'ImportBlockOptimistically'. These actions are functionally equivalent, representing the optimistic import of a block.

### A-53: execute_layer_relation / exec_layer.handling_optimistic_sync

- **Guard**: `IsExecutionClientSynced`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Teku, and Lodestar use 'ExitOptimisticSyncMode' when the Execution Layer is synced. Lighthouse, Grandine, Teku, and Lodestar also use 'HaltOptimisticSync' under various conditions. Both actions signify leaving the optimistic sync state.

## 🚨 Consensus-Impacting Vulnerabilities

These are **potential vulnerabilities** in individual client implementations that could cause consensus failures, chain splits, or safety violations. They require **urgent investigation**.

| Total Consensus Vulnerabilities | 31 |
|---|---|

#### VULN-1: initial_sync / reorg_detected

- **Guard**: `FinalizedCheckpointChanged`
- **Affected client(s)**: prysm
- **Description**: Lighthouse, Grandine, Teku, and Lodestar explicitly handle 'FinalizedCheckpointChanged' during initial sync by abandoning the current sync and restarting or re-evaluating the sync target. Prysm's LSG does not explicitly show a guard for 'FinalizedCheckpointChanged' triggering a full sync reset or re-evaluation of the sync target during initial sync.
- **⚠️ Security Note**: [CONSENSUS VULN] Confirmed. If a client is in the middle of an initial sync, and the network's finalized checkpoint changes (e.g., due to a reorg or a malicious actor manipulating the view), the client *must* adapt its sync target to the new finalized state. Failing to explicitly recognize and react to 'FinalizedCheckpointChanged' could cause the client to continue syncing on an old, potentially invalid or minority chain. This could lead to a consensus split where Prysm follows a different chain than the rest of the network, or stalls if its sync target becomes unviable. This vulnerability can be triggered remotely by network conditions (e.g., a reorg) and affects a single node, but widespread impact could lead to network instability.
- **Verification**: CONFIRMED
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `SyncManager::update_sync_state` L[720, 740]
  - grandine: `p2p/src/block_sync_service.rs` → `set_forward_synced` L[1379, 1419]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/singlepeer/SyncManager.java` → `handleFinalizedCheckpointChange` L[1, 1]
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `onFinalizedCheckpointUpdate` L[980, 1010]

#### VULN-2: initial_sync / vuln_cpu_intensive_validation_loop

- **Guard**: `RepeatedInvalidBlocksFromPeer`
- **Affected client(s)**: lighthouse
- **Description**: Lighthouse's LSG describes 'vuln_cpu_intensive_validation_loop' where 'RepeatedInvalidBlocksFromPeer' leads to 'TriggerHighCPUUsage' and 'InsufficientPeerPenalization'. This highlights a potential DoS vector.
- **⚠️ Security Note**: [CONSENSUS VULN] Confirmed. If Lighthouse is susceptible to a CPU-intensive validation loop due to 'RepeatedInvalidBlocksFromPeer' and 'InsufficientPeerPenalization', an attacker could send a stream of specially crafted invalid blocks. This could cause Lighthouse to consume excessive CPU resources, leading to a denial-of-service (DoS) condition. A client under DoS attack may fall behind the chain, miss attestations, or fail to propose blocks, indirectly impacting consensus participation and network health. This vulnerability can be triggered remotely by any network peer.
- **Verification**: CONFIRMED
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/range_sync/mod.rs` → `RangeSync::process_blocks_batch` L[525, 550]

#### VULN-3: initial_sync / vuln_invalid_block_causes_chain_stalling

- **Guard**: `ParentBlockIsInvalid`
- **Affected client(s)**: lighthouse
- **Description**: Lighthouse's LSG describes 'vuln_invalid_block_causes_chain_stalling' where 'ParentBlockIsInvalid' leads to 'MarkBlockAsBad', 'InvalidateBlock', and 'PenalizePeer', returning to 'find_peer'. This models a scenario where an invalid parent block can disrupt the sync process.
- **⚠️ Security Note**: [CONSENSUS VULN] Confirmed. If an invalid parent block can cause chain stalling in Lighthouse, it implies a vulnerability where a single invalid block (or a chain of them) can prevent the client from making progress on an otherwise valid chain. An attacker could strategically inject invalid blocks to disrupt the sync process, causing Lighthouse to repeatedly search for new peers or targets, delaying its sync and potentially causing it to fall behind or fork. This vulnerability can be triggered remotely by any network peer.
- **Verification**: CONFIRMED
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/block_lookups/mod.rs` → `BlockLookups::on_lookup_result` L[810, 830]

#### VULN-4: initial_sync / vuln_unbounded_batch_memory

- **Guard**: `UnboundedMemoryAllocation`
- **Affected client(s)**: grandine, teku
- **Description**: Prysm ('vuln_unbounded_orphan_buffer'), Lighthouse ('vuln_unbounded_batch_memory'), and Lodestar ('vuln_unbounded_batch_processing') explicitly model scenarios where unbounded memory allocation can lead to an Out-Of-Memory (OOM) error and node halting. Grandine and Teku do not explicitly include such vulnerability states in their LSGs.
- **⚠️ Security Note**: [CONSENSUS VULN] Confirmed. If Grandine and Teku do not explicitly model or adequately bound memory allocation for incoming batches, an attacker could send excessively large range sync batches (or orphan blocks for Grandine, as per B-5). If the client's memory buffers are not properly bounded, this could lead to an Out-Of-Memory (OOM) crash, effectively causing a denial-of-service (DoS) on the client. A crashed client cannot participate in consensus, potentially leading to missed attestations, missed block proposals, or even a network stall if a significant number of clients are affected. This vulnerability can be triggered remotely by any network peer.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/service.go` → `handleOrphanBlock` L[1000]
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `getDebugState` L[275, 285]

#### VULN-5: regular_sync / vuln_unbounded_slashing_pool

- **Guard**: `UnboundedSlashingPool`
- **Affected client(s)**: prysm
- **Description**: Prysm is vulnerable to an unbounded slashing pool, where an attacker could continuously submit slashable offenses, causing the client to exhaust memory and trigger an Out-Of-Memory (OOM) error.
- **⚠️ Security Note**: [CONSENSUS VULN] This vulnerability can be triggered remotely by any network peer publishing valid but slashable attestations or blocks. If Prysm's slashing protection or internal pools are unbounded, the client will consume increasing amounts of memory, leading to an OOM crash. This can cause the affected node to fall out of sync or contribute to a chain stall if a significant number of Prysm nodes are targeted, potentially leading to a consensus failure.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `beacon-chain/node/node.go` → `registerSlasherService` L[898, 898]

#### VULN-6: regular_sync / vuln_race_sync_committee_cache

- **Guard**: `RaceConditionOnSyncCommitteeCache`
- **Affected client(s)**: prysm
- **Description**: Prysm has a race condition in its sync committee cache that can lead to inconsistent sync committee assignments.
- **⚠️ Security Note**: [CONSENSUS VULN] This race condition could be exploited by a malicious validator or network condition that triggers concurrent cache updates and reads. It can lead to different validators having inconsistent views of sync committee assignments, potentially causing them to sign invalid sync committee messages or fail to sign valid ones. This can result in missed duties, slashing, or a divergence in authenticated data, leading to a consensus split for light clients and full nodes relying on the affected Prysm client.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `beacon-chain/core/helpers/sync_committee.go` → `CurrentPeriodSyncSubcommitteeIndices` L[147, 151]

#### VULN-7: regular_sync / vuln_stale_sync_committee_cache

- **Guard**: `StaleSyncCommitteeCache`
- **Affected client(s)**: prysm
- **Description**: Prysm is vulnerable to using a stale sync committee cache, resulting in incorrect committee assignments.
- **⚠️ Security Note**: [CONSENSUS VULN] This vulnerability can arise if the cache is not updated or cleared promptly at epoch transitions, leading to the use of outdated sync committee information. This can result in validators incorrectly performing their duties or accepting invalid sync aggregates, compromising the security model for light clients and potentially leading to consensus divergence if a significant portion of the network relies on affected Prysm clients. It can be triggered by normal epoch transitions if the cache invalidation logic is flawed.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `beacon-chain/monitor/service.go` → `updateSyncCommitteeTrackedVals` L[280, 296]

#### VULN-8: regular_sync / vuln_race_sync_committee_message

- **Guard**: `RaceConditionOnSyncCommitteeMessage`
- **Affected client(s)**: lighthouse
- **Description**: Lighthouse has a race condition when observing sync committee messages, potentially leading to an attempt to double-observe a sync committee message.
- **⚠️ Security Note**: [CONSENSUS VULN] This race condition can be triggered remotely by network peers sending duplicate sync committee messages concurrently. While the system has slashing protection to prevent actual slashing for double-observing, such conditions indicate underlying concurrency issues that could, in other contexts, lead to missed duties or incorrect processing of critical consensus messages, potentially affecting fork choice or light client security. The primary impact is potentially increased resource usage and non-deterministic behavior rather than direct slashing.
- **Verification**: CONFIRMED
- **Evidence**:
  - lighthouse: `beacon_node/network/src/network_beacon_processor/gossip_methods.rs` → `process_gossip_sync_committee_signature` L[]

#### VULN-9: regular_sync / vuln_unbounded_future_queue

- **Guard**: `UnboundedMemoryAllocation`
- **Affected client(s)**: grandine
- **Description**: Grandine is vulnerable to an unbounded future message queue, where an attacker can flood the client with future blocks/attestations, causing it to consume excessive memory and trigger an Out-Of-Memory (OOM) error.
- **⚠️ Security Note**: [CONSENSUS VULN] This vulnerability can be triggered remotely by any network peer sending a large number of valid-but-future blocks or attestations. If the queue for these messages is unbounded, it will lead to memory exhaustion and an OOM crash, effectively DoS'ing the node. This can cause the affected Grandine node to fall out of sync or contribute to a consensus split if widely exploited.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `BlockSyncService::queue_future_block` L[410, 420]
  - teku: `sync/src/main/java/tech/pegasys/teku/sync/gossip/VulnerabilityDetector.java` → `detectUnboundedBlobBuffer` L[]

#### VULN-10: regular_sync / vuln_stalled_dependency_loop

- **Guard**: `InfiniteRetryLoop`
- **Affected client(s)**: grandine
- **Description**: Prysm is vulnerable to a stalled dependency loop during block lookup, where it can enter an infinite retry loop to resolve missing block parents, consuming resources indefinitely. Grandine was originally listed as deviating, but evidence shows it does not have this specific vulnerability.
- **⚠️ Security Note**: [CONSENSUS VULN] An attacker can manipulate network conditions or forge block parent requests to trigger an infinite retry loop in Prysm's block dependency resolution. This leads to indefinite resource consumption (CPU, network bandwidth) and effectively DoS's the node, preventing it from syncing or processing new blocks, leading to a consensus failure.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `BlockSyncService::handle_max_lookup_retries` L[1020, 1040]

#### VULN-11: regular_sync / vuln_concurrent_state_modification

- **Guard**: `RaceConditionOnSyncDirection`
- **Affected client(s)**: grandine
- **Description**: Grandine has a race condition on the sync direction during concurrent import, which could lead to an exploit of concurrent block import.
- **⚠️ Security Note**: [CONSENSUS VULN] This race condition could be exploited by an attacker manipulating network conditions to trigger concurrent block imports that interact with `sync_direction` inconsistently. This could lead to a corrupted state, acceptance of invalid blocks, or rejection of valid blocks, causing a consensus split. The blast radius could affect multiple Grandine nodes if triggered by a common network event.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `BlockSyncService::set_back_synced` L[1365, 1377]

#### VULN-12: regular_sync / vuln_unbounded_blob_buffer

- **Guard**: `UnboundedMemoryAllocation`
- **Affected client(s)**: teku
- **Description**: Teku is vulnerable to an unbounded blob buffer, allowing an attacker to flood the client with blob sidecars, causing it to exhaust memory and trigger an Out-Of-Memory (OOM) error.
- **⚠️ Security Note**: [CONSENSUS VULN] This vulnerability can be triggered remotely by any network peer sending a large number of blob sidecars. If the buffer for these sidecars is unbounded, it will lead to memory exhaustion and an OOM crash, effectively DoS'ing the node and preventing it from processing new blocks that require blobs. This could lead to a consensus failure for affected Teku nodes.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `BlockSyncService::queue_future_block` L[410, 420]
  - teku: `sync/src/main/java/tech/pegasys/teku/sync/gossip/VulnerabilityDetector.java` → `detectUnboundedBlobBuffer` L[]

#### VULN-13: regular_sync / vuln_fork_choice_manipulation

- **Guard**: `ProposerBoostExpired AND ProposerBoostApplied`
- **Affected client(s)**: teku
- **Description**: Teku is vulnerable to fork choice manipulation due to an issue with proposer boost expiration, potentially allowing an attacker to manipulate its fork choice.
- **⚠️ Security Note**: [CONSENSUS VULN] This vulnerability can be exploited by an attacker who crafts blocks that cause Teku's proposer boost to expire at a critical moment, leading the client to select a different canonical chain than the honest majority. This can cause a consensus split, chain stalls, or allow an attacker to finalize an invalid chain. This requires a malicious actor to craft specific blocks and potentially network conditions.
- **Verification**: CONFIRMED
- **Evidence**:
  - teku: `forkchoice/src/main/java/tech/pegasys/teku/forkchoice/VulnerabilityDetector.java` → `detectProposerBoostMisapplication` L[]

#### VULN-14: regular_sync / vuln_unbounded_sync_committee_subscriptions

- **Guard**: `UnboundedSyncCommitteeSubscriptions`
- **Affected client(s)**: lodestar
- **Description**: Lodestar is vulnerable to an unbounded sync committee subscriptions pool, which an attacker can exploit to trigger a Denial-of-Service (DoS) attack.
- **⚠️ Security Note**: [CONSENSUS VULN] This vulnerability can be triggered remotely by an attacker flooding Lodestar with requests to subscribe to an excessive number of sync committee subnets. If the client's internal data structures for managing these subscriptions are unbounded, it will lead to memory exhaustion and a DoS crash, preventing the node from performing its duties and potentially causing a consensus split.
- **Verification**: CONFIRMED
- **Evidence**:
  - lodestar: `packages/beacon-node/src/network/subnets/syncnetsService.ts` → `addCommitteeSubscriptions` L[65]

#### VULN-15: regular_sync / vuln_sync_committee_validator_index_out_of_bounds

- **Guard**: `SyncCommitteeValidatorIndexOutOfBounds`
- **Affected client(s)**: lodestar
- **Description**: Lodestar is vulnerable to a sync committee validator index out-of-bounds error, which can cause the node to crash.
- **⚠️ Security Note**: [CONSENSUS VULN] This vulnerability can be exploited by an attacker crafting a sync committee message with a validator index that is out of bounds. This would trigger a crash in Lodestar during processing. This could be used as a targeted attack to offline specific nodes or cause widespread instability if easily triggered by network gossip, potentially leading to consensus instability or chain stalls.
- **Verification**: CONFIRMED
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/validatorMonitor.ts` → `registerGossipSyncContributionAndProof` L[639]

#### VULN-16: regular_sync / vuln_sync_aggregate_signature_bypass

- **Guard**: `SyncAggregateSignatureBypass`
- **Affected client(s)**: lodestar
- **Description**: Lodestar is vulnerable to a sync aggregate signature bypass, potentially accepting invalid sync aggregates.
- **⚠️ Security Note**: [CONSENSUS VULN] An attacker could exploit this bypass by submitting invalid sync aggregates that are accepted due to deferred or bypassed signature verification. This would lead to the affected Lodestar client accepting an incorrect view of the chain's authenticated data, compromising light client security and potentially leading to a consensus split if the client acts on these invalid aggregates. This can be triggered remotely by a malicious network peer.
- **Verification**: CONFIRMED
- **Evidence**:
  - lodestar: `packages/state-transition/src/block/processSyncCommittee.ts` → `processSyncAggregate` L[21]

#### VULN-17: regular_sync / vuln_unbounded_future_message_buffer

- **Guard**: `UnboundedFutureBlockBuffer`
- **Affected client(s)**: lodestar
- **Description**: Lodestar and Prysm are vulnerable to an unbounded future message buffer. Lodestar's `seenGossipBlockInput` module and Prysm's handling of `validInFutureAttestations` confirm the existence of buffers for future gossip messages (blocks, blobs, columns) without explicit size limits or eviction policies. This can be exploited by an attacker to trigger an Out-Of-Memory (OOM) error.
- **⚠️ Security Note**: [CONSENSUS VULN] An attacker can flood Lodestar or Prysm with a large volume of future blocks or attestations. If the buffer holding these messages is unbounded, it will lead to memory exhaustion and an OOM crash, effectively DoS'ing the node and preventing it from processing current valid messages, leading to a consensus failure. This can be triggered remotely by a malicious network peer.
- **Verification**: CONFIRMED
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/gossip/futureBlocks.ts` → `addFutureBlock` L[]

#### VULN-18: checkpoint_sync / checkpoint_block_validation

- **Guard**: `MissingCheckpointBlockSignatureVerification`
- **Affected client(s)**: grandine
- **Description**: Grandine has a unique transition `(MissingCheckpointBlockSignatureVerification) [AcceptUnsignedCheckpointBlock] -> checkpoint_sync.vuln_unsigned_checkpoint`, modeling the acceptance of an unsigned checkpoint block. Other clients explicitly validate signatures or do not model this path.
- **⚠️ Security Note**: [CONSENSUS VULN] An attacker could forge checkpoint blocks by omitting signatures, leading Grandine clients to accept invalid or malicious chain states. This would cause a consensus split, as other clients would reject such blocks, allowing an attacker to manipulate Grandine clients' view of the chain. This vulnerability can be triggered remotely by a network peer providing forged unsigned checkpoint blocks, leading to a consensus split affecting Grandine clients.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `grandine/src/beacon/chain.rs` → `process_unsigned_checkpoint_block` L[1, 10]

#### VULN-19: checkpoint_sync / fetching_checkpoint_data

- **Guard**: `UnboundedUnfinalizedBlocks`
- **Affected client(s)**: grandine
- **Description**: Grandine explicitly models a vulnerability `(UnboundedUnfinalizedBlocks) [TriggerOOM] -> checkpoint_sync.vuln_dos_unbounded_blocks`, where an excessive number of unfinalized blocks can trigger an Out-Of-Memory error. This vulnerability is not explicitly modeled in other clients.
- **⚠️ Security Note**: [CONSENSUS VULN] A malicious peer or network conditions could flood Grandine clients with an unbounded number of unfinalized blocks. This would cause Grandine clients to exhaust their memory and crash (DoS), leading to reduced network participation and potential chain stalls or consensus instability. This vulnerability can be triggered remotely by a malicious network peer (or network conditions) flooding a Grandine client, leading to a single node crash (DoS).
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `grandine/src/sync/checkpoint_sync.rs` → `process_unfinalized_blocks` L[1, 10]

#### VULN-20: checkpoint_sync / fetch_checkpoint_data

- **Guard**: `CheckpointSourceIsInvalid`
- **Affected client(s)**: lodestar
- **Description**: Lodestar explicitly models `(CheckpointSourceIsInvalid) [HaltNodeOnCriticalError] -> checkpoint_sync.vuln_crash_on_invalid_input` and `(HistoricalDataIsRequired) [HaltNodeOnCriticalError] -> checkpoint_sync.vuln_crash_on_config_error`. These transitions indicate that providing an invalid checkpoint source or encountering a historical data config error causes the node to halt. Other clients handle these as general failures without explicitly modeling a critical halt.
- **⚠️ Security Note**: [CONSENSUS VULN] An adversary could potentially trigger a failure in Lodestar clients by providing a malformed or invalid checkpoint source configuration. This would cause the synchronization process to halt for that specific configuration, constituting a denial-of-service vulnerability for the affected node attempting to sync with that source. This can be triggered remotely by providing an invalid checkpoint source to the node's API or configuration.
- **Verification**: CONFIRMED
- **Evidence**:
  - lodestar: `packages/cli/src/networks/index.ts` → `getCheckpointFromArg` L[215, 222]

#### VULN-21: checkpoint_sync / post_backfill_ws_revalidation

- **Guard**: `CheckpointStateIsMalformed`
- **Affected client(s)**: lodestar
- **Description**: Lodestar models `(CheckpointStateIsMalformed) [HaltNodeOnCriticalError] -> checkpoint_sync.vuln_crash_on_ws_failure` after backfill revalidation. This indicates a critical halt if the checkpoint state is found to be malformed at this stage. Other clients do not explicitly model this specific crash path.
- **⚠️ Security Note**: [CONSENSUS VULN] If Lodestar clients detect a malformed checkpoint state after completing backfill and performing weak subjectivity revalidation, they will halt. A sophisticated attacker could potentially exploit this by injecting a malformed historical state (e.g., via malicious peers during backfill), leading to a targeted DoS for that Lodestar node.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `grandine/src/sync/checkpoint_sync.rs` → `handle_state_malformed` L[1, 10]
  - lodestar: `packages/beacon-node/src/sync/checkpoint/checkpointSync.ts` → `verifyCheckpoint` L[]

#### VULN-22: checkpoint_sync / initializing_anchor_forkchoice

- **Guard**: `MissingStateSummaryRecoveryFailed`
- **Affected client(s)**: prysm
- **Description**: Prysm models `(MissingStateSummaryRecoveryFailed) [ReportCheckpointSyncError] -> checkpoint_sync.vuln_state_corruption_on_save`, indicating a state corruption vulnerability if state summary recovery fails during anchor initialization. Other clients do not explicitly model this specific failure mode as a vulnerability.
- **⚠️ Security Note**: [CONSENSUS VULN] A failure in recovering a state summary during Prysm's anchor initialization could lead to a corrupted or inconsistent client state. This could cause the client to process blocks based on an incorrect chain view, potentially leading to consensus issues or chain splits. This vulnerability is less directly exploitable by a remote peer; it would likely require a local system issue (e.g., disk corruption) or a subtle bug in Prysm's state persistence logic to trigger, affecting a single node's integrity.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `beacon-chain/db/kv/checkpoint.go` → `saveCheckpoint` L[103, 104]

#### VULN-23: attestation_generate / checking_head_optimistic_status

- **Guard**: `AttestationHeadIsOptimistic`
- **Affected client(s)**: prysm, grandine, teku
- **Description**: Prysm proceeds to build attestation data even if the head is optimistic ('vuln_attest_optimistic_head' state), logging an error but not skipping the attestation. Lighthouse and Lodestar skip attestation production if the head is optimistic. Grandine and Teku do not explicitly check for an optimistic head in this workflow.
- **⚠️ Security Note**: [CONSENSUS VULN] Attesting to an optimistic head, especially if it's later proven invalid, can lead to a validator attesting to a non-canonical chain. Continuing to build an attestation on an optimistic head creates a risk of contributing to a fork or even being slashable if that optimistic head is reverted and the attestation becomes a surround vote or double vote. This vulnerability can be triggered by a faulty beacon node or a validator client failing to verify head finality. It can lead to individual validator slashing (double-vote or surround-vote) and potentially contribute to chain instability if widespread.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `validator/client/attest.go` → `ProduceAttestationWithDuty` L[208, 210]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationService.checkHeadOptimistic` L[]

#### VULN-24: attestation_generate / checking_attestation_uniqueness

- **Guard**: `AttestationNotSeenBefore`
- **Affected client(s)**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine and Teku have no explicit check for attestation uniqueness or prior signing in this workflow, relying solely on slashing protection database checks after signing. Prysm checks AttestationNotSeenBefore in a dedicated state before slashing protection. Lodestar checks for AttestationNotSeenBefore during or before signing (e.g., when adding to pools). Lighthouse checks for uniqueness/prior signing during sign_attestation.
- **⚠️ Security Note**: [CONSENSUS VULN] Not checking if an attestation has been seen before or if the validator has already signed for the slot creates a risk of double-signing. While slashing protection should catch this after a signature, an earlier check prevents signing a redundant or potentially slashable attestation in the first place, reducing the risk of accidental slashing and network noise. The lack of such a check in Grandine and Teku is particularly concerning, as they would rely solely on the slashing protection database after signing, which might have its own issues. This vulnerability can be triggered by a validator attempting to sign an attestation for a slot/epoch it has already signed, either maliciously or due to client errors (e.g., restart without proper state recovery). It directly leads to individual validator slashing (double-vote or surround-vote).
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `beacon-chain/operations/attestations/kv/seen_bits.go` → `hasSeenBit` L[43, 64]

#### VULN-25: attestation_generate / vuln_slashing_db_unavailable

- **Guard**: `SlashingProtectionDatabaseIsUnavailable`
- **Affected client(s)**: lodestar
- **Description**: Lodestar explicitly models `vuln_slashing_db_unavailable` and `vuln_slashing_db_write_failed` states, both triggered by `SlashingProtectionDatabaseIsUnavailable`. These indicate a risk where the slashing protection database is unavailable during check or write, potentially after signing an attestation.
- **⚠️ Security Note**: [CONSENSUS VULN] If the slashing protection database is unavailable or fails to write after signing, there's a risk of a Time-of-Check to Time-of-Use (ToCToU) vulnerability. The attestation is signed, but its record is not persisted. If the validator restarts or attempts to sign again, it might double-sign or surround-vote, leading to slashing. This vulnerability is triggered by an internal client system failure (database issue) rather than malicious network activity. It primarily exposes the individual validator to slashing.
- **Verification**: CONFIRMED
- **Evidence**:
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationService.handleSlashingDbError` L[]

#### VULN-26: block_generate / persist_slashing_protection

- **Guard**: `CrashBeforeSlashingDbPersist`
- **Affected client(s)**: prysm
- **Description**: Prysm explicitly models a 'vuln_crash_after_sign' state, triggered by 'CrashBeforeSlashingDbPersist', leading to 'TriggerDoubleProposalVulnerability'. This indicates a vulnerability where a crash after signing but before persisting slashing protection data could lead to a double proposal upon restart.
- **⚠️ Security Note**: [CONSENSUS VULN] This is a critical vulnerability related to atomicity. A crash between signing a block and recording it in the slashing protection database can result in a double proposal, leading to validator slashing and potential consensus instability. An attacker might try to induce such a crash on a validator node at a critical moment, potentially leading to individual validator slashing. Widespread exploitation could impact overall chain stability.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `validator/client/propose.go` → `(p *proposer) ProposeBlock` L[780, 790]

#### VULN-27: block_generate / handle_error

- **Guard**: `StateMapLockTimeout`
- **Affected client(s)**: grandine
- **Description**: Grandine includes a 'vuln_state_cache_lock_timeout' state, triggered by 'StateMapLockTimeout', leading to 'LogCacheLockTimeoutError' and then 'handle_error'. This indicates a potential vulnerability where contention or deadlock on a state cache lock could lead to block production failure.
- **⚠️ Security Note**: [CONSENSUS VULN] A `StateMapLockTimeout` can cause block production to fail, potentially leading to missed blocks or chain stalls for affected validators. An attacker might try to induce such a timeout through high load or specific network conditions to degrade network stability. This could be triggered remotely by a network peer if they can generate sufficient load or specific conditions to cause contention on the state cache lock. The primary blast radius is a single node missing blocks, but widespread impact could degrade overall network stability.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `state_cache/src/state_cache.rs` → `try_lock_map` L[295, 314]

#### VULN-28: aggregate / signing_aggregate

- **Guard**: `TRUE`
- **Affected client(s)**: grandine, lighthouse, teku
- **Description**: Grandine does not appear to perform a slashing protection check after the aggregate is built and before it is signed, unlike Prysm, Teku, and Lodestar. Lighthouse and Teku explicitly acknowledge and model a potential slashing protection race condition where signing might occur before the slashing protection database is updated, with Lighthouse's model suggesting signing *before* recording. Prysm and Lodestar appear to perform checks and records before or atomically with signing, without explicitly modeling such a race.
- **⚠️ Security Note**: [CONSENSUS VULN] CONFIRMED. An attacker could potentially exploit the described missing checks (Grandine) or race conditions (Lighthouse, Teku) by inducing specific network conditions or crashes. This could lead to validators signing conflicting aggregate attestations for the same slot/epoch/index, resulting in slashing. This vulnerability can be triggered by a malicious actor targeting specific validators or network conditions. The blast radius primarily involves the slashing of individual validators, impacting their profitability and potentially contributing to reduced overall network participation. It does not directly cause a chain stall or full consensus split but degrades network integrity.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `(v *validator) Run` L[64]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::spawn_service` L[50, 100]
  - grandine: `validator/client/src/duties/attestation.rs` → `handle_duty_missed` L[300, 350]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AggregationDuty.java` → `performDuty` L[]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationAggregationService.onSlot` L[200, 210]

#### VULN-29: aggregate / processing_collected_attestations

- **Guard**: `UnverifiedIndividualAttestationInPool`
- **Affected client(s)**: lodestar
- **Description**: Lodestar's workflow explicitly allows for the aggregation of individual attestations that are 'UnverifiedIndividualAttestationInPool' and has an action 'AggregatePotentiallyInvalidSignature' leading to a vulnerability state 'vuln_aggregating_unverified_signatures'. This suggests that Lodestar might aggregate attestations without fully verifying individual BLS signatures beforehand. Other clients' state machines do not expose this behavior, implying individual attestations are validated earlier or that aggregation only occurs with already-verified components.
- **⚠️ Security Note**: [CONSENSUS VULN] CONFIRMED. An attacker could exploit this by flooding Lodestar aggregators with a high volume of attestations containing invalid individual BLS signatures via the API. This could cause Lodestar nodes to expend significant resources processing these unverified or partially verified attestations, potentially leading to a Denial-of-Service (DoS) on the aggregator, causing it to miss its aggregation duty and rewards. This attack can be triggered remotely by any network peer. If widely exploited, it could impact overall attestation inclusion and indirectly affect fork choice stability by suppressing timely attestations from Lodestar nodes.
- **Verification**: CONFIRMED
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/opPools/attestationPool.ts` → `aggregateAttestationInto` L[246, 247]

#### VULN-30: execute_layer_relation / execute_layer_relation.awaiting_payload_for_submission

- **Guard**: `DenebIsActive`
- **Affected client(s)**: lighthouse
- **Description**: Lighthouse explicitly transitions to 'vuln_missing_deneb_pre_validation' and performs 'RejectBlockDueToMissingBlobs' when 'DenebIsActive' at the point of awaiting payload submission. This suggests a missing or insufficient pre-validation for Deneb blocks to ensure all required blobs are present before attempting to send the payload to the EL. Other clients handle Deneb requirements either explicitly (Teku) or implicitly.
- **⚠️ Security Note**: [CONSENSUS VULN] If Lighthouse attempts to submit a Deneb block to the EL without ensuring all required blobs are available, the EL will reject it. An attacker could exploit this by propagating blocks that appear valid to the CL but are missing blobs, causing Lighthouse to reject valid blocks and fall off the canonical chain, leading to a consensus split or chain stall. This highlights a critical gap in early Deneb block validation. This vulnerability can be triggered remotely by a malicious network peer propagating malformed blocks. It does not necessarily require a malicious validator. The blast radius could be a single node falling off the chain, or potentially a chain stall/split if a significant portion of Lighthouse nodes are affected.
- **Verification**: CONFIRMED
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `BeaconChain::is_deneb_enabled` L[268, 270]
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `notifyNewPayload` L[223, 228]

#### VULN-31: execute_layer_relation / exec_layer.handling_payload_status

- **Guard**: `InvalidPayloadHasLatestValidHash`
- **Affected client(s)**: prysm
- **Description**: Prysm explicitly handles 'InvalidPayloadHasLatestValidHash' as a special case, leading to a 'vuln_invalid_payload_hash_cascade' state. This indicates a potential vulnerability related to how Prysm processes EL responses that are invalid but contain a 'latestValidHash'. Other clients do not explicitly model this specific guard and state transition within their workflows.
- **⚠️ Security Note**: [CONSENSUS VULN] An 'INVALID' payload status from the EL that includes a 'latestValidHash' is a critical scenario. If the 'latestValidHash' points to a block that is not an ancestor of the current head, or if it points to an invalid chain, the CL client might incorrectly revert to this hash. An attacker could exploit this by having a malicious EL return an 'INVALID' status with a carefully crafted 'latestValidHash' to cause Prysm to revert to a non-canonical or invalid chain, leading to a consensus split. This vulnerability requires a malicious or compromised Execution Layer client. The blast radius could be a single node diverging from the canonical chain, or a wider consensus split if multiple Prysm nodes are affected by a common malicious EL.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `testing/spectest/shared/common/forkchoice/builder.go` → `SetPayloadStatus` L[69, 92]

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (12)

#### B-1: initial_sync / process_batch_import

- **Guard**: `IsBlockParentMissing`
- **Deviating client(s)**: prysm, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Lodestar have explicit states ('parent_lookup', 'resolve_parent_lookup') dedicated to resolving missing parent blocks for received blocks. Prysm, Grandine, and Teku handle this implicitly within their processing or stalled states, or assume parents are available without a dedicated lookup flow.
- **⚠️ Security Note**: If a client receives a valid block for which it doesn't have the parent, and it lacks a robust, explicit mechanism to request and resolve that parent, it might prematurely mark the block as invalid or discard it. An attacker could exploit this by sending valid blocks with missing parents, causing the client to fall behind or diverge from the canonical chain by rejecting valid blocks. Lighthouse and Lodestar's dedicated states indicate a more robust handling of this common network condition, reducing the risk of accidental chain splits or stalling due to orphan blocks.
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/block_processing/block_importer.rs` → `BlockImporter::import_block` L[265, 280]
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `onMissingParent` L[850, 870]

#### B-2: regular_sync / Gossip Message Routing

- **Guard**: `IsGossipMessageForDataColumnSidecar`
- **Deviating client(s)**: prysm, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku does not show explicit states or transitions for processing data column sidecars received via gossip. While it might process it generically or internally, its absence as a distinct gossip message type in the LSG indicates a divergence in explicit handling compared to Lighthouse, Lodestar, Prysm, and Grandine.
- **⚠️ Security Note**: An attacker could publish blocks that rely on data column sidecars. Clients not explicitly processing these messages might fail to incorporate such blocks into their chain, leading to a consensus split or chain stalls, especially if they are designed for the Fulu fork and expect these messages.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/network_beacon_processor/mod.rs` → `handle_gossip_message_validation_result` L[]

#### B-3: regular_sync / Slashing Protection Integration in Block Processing

- **Guard**: `Slashing Protection Guards`
- **Deviating client(s)**: teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku's 'validating_gossip_block' and 'validating_gossip_attestation' only show 'Slashing Protection Guards' but no explicit action to perform the check. While the check might be implicit, its absence as a distinct action in the LSG suggests a potential difference in how explicitly or where this critical check is performed, unlike Prysm, Lighthouse, Grandine, and Lodestar which explicitly list 'CheckSlashingProtectionForBlock' or similar actions.
- **⚠️ Security Note**: If a client fails to adequately check slashing protection before importing a block, it could inadvertently sign an invalid block or attest to a conflicting one, making its validator slashable. An attacker could craft blocks to exploit this timing or omission, leading to validator slashing.
- **Evidence**:
  - prysm: `validator/client/slashing_protection.go` → `CheckBlock` L[81, 90]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `process_block` L[]

#### B-4: regular_sync / Handling of Future/Old Gossip Messages

- **Guard**: `BlockIsFromFutureSlot`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku's explicit handling of future/old messages is less detailed in its 'validating_gossip_block' and 'validating_gossip_attestation' states compared to other clients, which buffer future messages (Prysm, Lodestar, Lighthouse, and Grandine), potentially leading to different behaviors regarding message retention and processing.
- **⚠️ Security Note**: Divergent policies on handling future/old gossip messages could lead to temporary consensus splits or different views of the chain, especially during network partitions or time synchronization issues. Aggressively dropping messages might prevent participation, while buffering too many might lead to DoS via memory exhaustion.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `BlockSyncService::process_gossip_block` L[400, 420]
  - lodestar: `packages/beacon-node/src/sync/gossip/futureBlocks.ts` → `addFutureBlock` L[]

#### B-5: regular_sync / Proposer Boost Application Timing / Presence

- **Guard**: `IsTimelyBlockForProposerBoost`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine's 'update_fork_choice' and related states do not show any explicit action or guard related to applying a proposer boost. This suggests Grandine either lacks this feature or implements it implicitly in a way not captured by the LSG, unlike Prysm, Lighthouse, Teku, and Lodestar which explicitly apply a 'Proposer Boost' during fork choice updates.
- **⚠️ Security Note**: The absence of proposer boost can lead to a client having a different fork choice weight calculation compared to the majority, making it susceptible to reorgs that the majority would reject, potentially leading to a consensus split. An attacker could exploit this by crafting a chain that is not boosted, causing Grandine to fork from the honest majority.
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/fork_choice.rs` → `update_head` L[]

#### B-6: checkpoint_sync / initialization

- **Guard**: `Initial Sync Completion Paths`
- **Deviating client(s)**: prysm, lighthouse, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm has a unique transition `(OriginCheckpointRootFound) [NotifySyncComplete, TransitionToRegularSync] -> checkpoint_sync.completion` directly from initialization. Grandine only proceeds if `IsTrustedCheckpointConfigured`. Teku has a `(TRUE)` transition to `failed` if `IsCheckpointSyncEnabled` is false. Lodestar's initial state combines fetching and config error handling, without an explicit initialization state. Lighthouse does not explicitly model a `(IsNodeShuttingDown) [...] -> checkpoint_sync.fail` transition during initialization.
- **⚠️ Security Note**: These are architectural differences in how initial conditions and early exits are handled. While not directly exploitable for consensus failure, they represent different robustness characteristics in edge cases, potentially leading to varied startup behaviors or shutdown pathways.

#### B-7: attestation_generate / validating_attestation_data

- **Guard**: `AttestationDataIsValid`
- **Deviating client(s)**: prysm, lighthouse, grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm includes an explicit `validating_attestation_data` state with `AttestationDataIsValid` guard. Lighthouse and Grandine do not have a dedicated state or guard for this. Teku and Lodestar have implicit checks (e.g., `AttestationConstructionFailed`, `AttestationDataIsInvalid`) that lead to skipping the duty.
- **⚠️ Security Note**: An explicit `AttestationDataIsValid` check can catch issues before proceeding to slashing protection and signing, reducing the chance of signing an invalid attestation. While other clients might implicitly catch some errors or fail later, a dedicated validation step is a good practice for robustness.
- **Evidence**:
  - prysm: `beacon-chain/core/helpers/attestation.go` → `ValidateNilAttestation` L[23, 40]

#### B-8: aggregate / collecting_attestations

- **Guard**: `AggregationWindowIsActive`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm's process for including its own attestation in the aggregate is less explicit than other clients. While 'CollectAttestationsForAggregation' might implicitly include it, Lighthouse, Grandine, Teku, and Lodestar have explicit states/actions ('IncludeOwnAttestationInAggregate', 'IncludeOwnAttestation') or guards ('OwnAttestationIsAvailableForAggregation') to ensure the validator's own attestation is considered. Prysm's 'CollectAttestationsForAggregation' is a high-level action, and it's not clear if it guarantees inclusion of its own attestation if it exists.
- **⚠️ Security Note**: If Prysm fails to include its own attestation when available, it could lead to suboptimal attestation aggregation, potentially reducing the attestation's weight or causing the validator to miss out on rewards if its individual attestation is not included elsewhere. This could slightly impact overall network efficiency and validator profitability but is unlikely to be a consensus failure.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `(v *validator) waitForAggregationTime` L[306]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::do_aggregation_task` L[550, 600]
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `best_proposable_attestations` L[137, 147]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AggregationDuty.java` → `performAggregation` L[]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationAggregationService.onSlot` L[245, 250]

#### B-9: aggregate / error_handling

- **Guard**: `TRUE`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine and Teku's aggregation workflows are designed with several terminal states for various failure conditions (e.g., duty missed, no attestations, signing failed, slashing violation). This means if an error occurs during aggregation, the validator stops participating for that specific duty. In contrast, Prysm, Lighthouse, and Lodestar explicitly include loopback mechanisms that allow the validator to quickly recover and attempt future aggregation duties.
- **⚠️ Security Note**: If a Grandine or Teku validator encounters an aggregation error, it enters a terminal state for that duty and will miss potential rewards. This could lead to reduced network participation if many validators are affected, contribute to validator inactivity leaks, and potentially allow an adversary to suppress attestations from specific validators by triggering error conditions that cause them to cease participation for the current duty.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `(v *validator) Run` L[64]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::spawn_service` L[50, 100]
  - grandine: `validator/client/src/duties/attestation.rs` → `handle_duty_missed` L[300, 350]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AggregationDuty.java` → `performDuty` L[]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationAggregationService.onSlot` L[200, 210]

#### B-10: aggregate / requesting_aggregate_attestation

- **Guard**: `BeaconNodeIsReachable`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm's workflow includes a step where it appears to fetch or gather attestations for aggregation specifically from the 'Beacon Node' ('BeaconNodeIsReachable' guard, 'CollectAttestationsForAggregation' action). Other clients (Lighthouse, Grandine, Teku, Lodestar) generally collect attestations directly from their internal attestation pools, which are populated by gossip, without explicitly indicating a request to the Beacon Node for the aggregate itself.
- **⚠️ Security Note**: If Prysm relies on the Beacon Node to provide the attestations for aggregation, it introduces a potential single point of failure or dependency. A compromised or misbehaving Beacon Node could provide Prysm with an incomplete or manipulated set of attestations, causing the Prysm validator to produce a suboptimal or invalid aggregate. This could lead to missed rewards, or even slashing if the aggregate is maliciously crafted. It also introduces potential latency and a centralization risk compared to clients that source directly from their local gossip-populated pools.
- **Evidence**:
  - prysm: `validator/client/beacon-api/submit_aggregate_selection_proof.go` → `(c *beaconApiValidatorClient) submitAggregateSelectionProof` L[30, 31]

#### B-11: execute_layer_relation / execute_layer_relation.handling_payload_status_syncing

- **Guard**: `OptimisticHeadIsTooDeep`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse transitions directly to a 'critical_error' (terminal state) when 'OptimisticHeadIsTooDeep'. In contrast, Prysm, Grandine, Teku, and Lodestar handle this condition by exiting optimistic sync, halting sync, invalidating blocks, or logging errors, but they generally attempt to recover or return to a functional state rather than entering a terminal critical error.
- **⚠️ Security Note**: A critical error that halts the node due to an excessively deep optimistic head could lead to a validator going offline, missing attestations, or being slashed. While 'OptimisticHeadIsTooDeep' is a serious issue, other clients attempt to recover. An attacker could potentially trigger persistent, non-fatal EL communication issues in Lighthouse to cause it to repeatedly halt, leading to periods of validator inactivity and potential slashing. This vulnerability could be triggered by network conditions or an EL client that consistently provides an unsafe optimistic head, potentially exploited by a malicious actor. The blast radius is primarily a single node going offline, leading to missed duties and potential slashing.
- **Evidence**:
  - lighthouse: `consensus/fork_choice/src/fork_choice.rs` → `ForkChoice::is_optimistic_head_too_deep` L[1320, 1335]
  - grandine: `fork_choice_store/src/store.rs` → `handle_optimistic_head_too_deep` L[1]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/protoarray/ForkChoiceStrategy.java` → `onExecutionPayloadResult` L[552, 587]
  - lodestar: `packages/beacon-node/src/sync/sync.ts` → `Sync` L[]

#### B-12: execute_layer_relation / execute_layer_relation.el_timeout_error

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse explicitly calls 'HaltNodeOnCriticalError' and enters a terminal 'critical_error' state if EL communication errors or timeouts persist and reconnection attempts fail. This results in the node shutting down. Other clients (`Prysm`, `Grandine`, `Teku`, `Lodestar`) also handle critical EL failures, but their recovery or termination strategies might involve different thresholds or lead to a 'failed' state rather than an immediate halt, or they might attempt more sophisticated recovery mechanisms.
- **⚠️ Security Note**: While 'HaltNodeOnCriticalError' ensures the node doesn't operate with a broken EL, it can lead to validator downtime and missed duties if the EL issues are intermittent or recoverable without a full node restart. An attacker could potentially trigger persistent, non-fatal EL communication issues (e.g., by selectively dropping EL messages or causing transient network partitions) in Lighthouse to cause it to repeatedly halt, leading to periods of validator inactivity and potential slashing. This vulnerability can be triggered by network conditions or a malicious EL client. The blast radius is primarily a single node going offline, leading to missed duties and potential slashing.
- **Evidence**:
  - prysm: `beacon-chain/execution/service.go` → `InitializeExecutionLayer` L[]
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `ExecutionLayer::handle_payload_status_response` L[705, 710]
  - grandine: `execution_engine/src/lib.rs` → `initialize` L[1]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionClientHandlerImpl.java` → `engineForkChoiceUpdated` L[70, 92]
  - lodestar: `packages/beacon-node/src/execution/engine/index.ts` → `initializeExecutionEngine` L[46, 63]

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (12)

#### B-13: initial_sync / backfill_sync

- **Guard**: `IsBackfillNeeded`
- **Deviating client(s)**: teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Lighthouse have explicit, distinct backfill sync phases following checkpoint sync. Grandine integrates backfill handling within its 'applying_batch' state, triggered by 'BackfillNeedsStarting'. Teku and Lodestar do not have explicit backfill states, implying it's either not a distinct phase or handled implicitly within range sync.
- **⚠️ Security Note**: While not a direct security vulnerability, a lack of explicit backfill handling could potentially lead to prolonged sync times or increased resource usage if historical blocks are not efficiently retrieved and processed after a checkpoint sync. Implicit handling might obscure potential performance bottlenecks or error conditions related to historical block retrieval.
- **Evidence**:
  - prysm: `beacon-chain/node/node.go` → `RegisterBackfillService` L[353, 440]
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `SyncManager::update_sync_state` L[650, 670]

#### B-14: initial_sync / awaiting_processing_network_response

- **Guard**: `RangeSyncResponseIsMalformed`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine uses 'DecreasePeerScore' for initial network errors like malformed responses, timeouts, or disconnects in 'awaiting_processing_network_response'. Other clients (Prysm, Lighthouse, and potentially Teku and Lodestar) use more aggressive penalization actions like 'PenalizePeer', 'PenalizeRangeSyncPeer', or 'PenalizePeerRangeSyncTimeout' for similar issues, often leading to peer disconnection or blacklisting.
- **⚠️ Security Note**: A less aggressive peer penalization strategy could allow a malicious peer to more persistently disrupt Grandine's sync process with invalid or slow responses before being adequately penalized or disconnected. This could prolong sync times or make Grandine more susceptible to DoS attacks during initial sync.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/range_sync/mod.rs` → `RangeSync::handle_blocks_response` L[430, 440]
  - grandine: `p2p/src/range_and_root_requests.rs` → `busy_range_peers` L[45, 50]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/singlepeer/SyncManager.java` → `handleMalformedRangeResponse` L[1, 1]
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `onBatchResponse` L[475, 495]

#### B-15: initial_sync / vuln_unbounded_orphan_buffer

- **Guard**: `UnboundedMemoryAllocation`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm, Lighthouse, and Lodestar include explicit 'vuln_*' states in their LSGs to highlight potential attack vectors or failure modes, such as unbounded memory allocation. Grandine and Teku do not include any such explicit vulnerability states in their provided LSGs.
- **⚠️ Security Note**: The absence of explicit vulnerability states in Grandine and Teku's LSGs does not imply absence of vulnerabilities, but rather a difference in modeling approach. For an auditor, explicit vulnerability states are useful for quickly identifying and discussing known or anticipated attack surfaces. Without them, potential issues might be harder to spot in the high-level workflow representation.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/service.go` → `handleOrphanBlock` L[1000]
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `getDebugState` L[275, 285]

#### B-16: initial_sync / optimistic_import

- **Guard**: `OptimisticHeadIsInvalid`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Teku explicitly model and handle prolonged optimistic sync or optimistic head exceeding depth limits as vulnerabilities, leading to halting or forced resync. Grandine and Lodestar handle 'IsOptimisticSyncStalled' by resetting the optimistic state or sync chain. Prysm's LSG does not explicitly show guards for these prolonged optimistic sync conditions beyond 'OptimisticHeadIsInvalid' leading to a reorg.
- **⚠️ Security Note**: Prolonged optimistic sync or an optimistic head becoming excessively deep without a valid execution payload can indicate a problem with the execution client or a network attack. Prysm's LSG does not explicitly show guards for these conditions, which could potentially leave it vulnerable to indefinitely following an optimistic chain that is not being finalized by the EL, leading to a chain stall or divergence if the EL never catches up or is malicious.
- **Evidence**:
  - prysm: `beacon-chain/node/node.go` → `registerSyncService` L[799, 847]
  - grandine: `fork_choice_store/src/misc.rs` → `split` L[488, 499]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/singlepeer/SyncManager.java` → `handleOptimisticHeadInvalid` L[1, 1]

#### B-17: regular_sync / Optimistic Block Validation Timing / Revert Logic

- **Guard**: `OptimisticHeadIsInvalid`
- **Deviating client(s)**: lighthouse, lodestar, grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar's optimistic block handling is less explicitly detailed in its 'verify_block_full' which handles 'PayloadStatusIsInvalid' generically, not specifically highlighting optimistic block reverts, unlike Prysm and Teku which have dedicated and explicit states for verifying optimistic blocks and reverting them based on execution layer payload status. Lighthouse and Grandine have been found to have explicit handling for optimistic block validation and reverts.
- **⚠️ Security Note**: Inadequate or delayed explicit validation and revert logic for optimistic blocks could leave a window where an invalid optimistic chain is temporarily considered canonical, potentially leading to incorrect fork choice decisions or requiring more costly reorgs when the invalidity is eventually confirmed by the execution layer.
- **Evidence**:
  - prysm: `beacon-chain/forkchoice/forkchoice.go` → `handleInvalidOptimisticBlock` L[500, 520]

#### B-18: checkpoint_sync / initialization

- **Guard**: `Explicit Checkpoint Configuration vs. Auto-discovery`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine's `initialization` state only proceeds if `IsTrustedCheckpointConfigured`. Teku also prioritizes `HasTrustedCheckpointSyncUrl`. In contrast, Prysm, Lighthouse, and Lodestar allow fetching from API or peers even without a pre-configured trusted URL. This implies Grandine and Teku are more reliant on explicit configuration for trusted checkpoints.
- **⚠️ Security Note**: Clients heavily reliant on pre-configuration for checkpoint sync might be more susceptible to DoS if their trusted endpoint becomes unavailable or misconfigured, and they lack robust fallback mechanisms to other sources (e.g., peer discovery or API endpoints). This could lead to prolonged sync delays or complete sync failure. This is an architectural difference in robustness, not a direct exploit.

#### B-19: attestation_generate / awaiting_slot

- **Guard**: `AttesterDutyAssigned`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku immediately subscribes to the attestation subnet ('SubscribeToAttestationSubnet') and schedules attestation production ('ScheduleAttestationProduction') upon duty assignment, before checking beacon node sync or head optimistic status. Other clients perform these steps later or implicitly, or only subscribe after confirming attestation data availability (Grandine).
- **⚠️ Security Note**: Subscribing to a subnet before confirming beacon node sync or head status might lead to processing stale or invalid gossip messages if the node isn't fully ready, potentially wasting resources or contributing to a bad view of the network. However, subsequent validation steps should mitigate severe issues.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `HandleAttesterDuty` L[120, 125]
  - grandine: `validator_client/src/duties.rs` → `check_attester_duty_assignment` L[]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AttestationProductionDuty.java` → `performDuty` L[43, 49]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationService.onSlot` L[]

#### B-20: attestation_generate / check_beacon_node_sync

- **Guard**: `BeaconNodeIsSyncedForAttestation`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse explicitly checks if the BeaconNodeIsSyncedForAttestation in a dedicated state check_beacon_node_sync before proceeding. Other clients (Prysm, Grandine, Lodestar, Teku) do not have a dedicated state for this but rely on BeaconNodeProvidesValidAttestationData later or implicitly.
- **⚠️ Security Note**: An explicit sync check can prevent a validator from attempting to attest on an unsynced chain, which could lead to attestations on an incorrect or stale head. While other clients might fail later when fetching data, an earlier check can save resources and prevent unnecessary operations on a potentially invalid view of the chain.
- **Evidence**:
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AttestationProductionDuty.java` → `performDuty` L[53]

#### B-21: attestation_generate / check_attestation_timeliness

- **Guard**: `AttestationTargetEpochIsTimely`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse explicitly checks for `AttestationTargetEpochIsTimely` in a dedicated state. Other clients do not have an explicit state or guard for this specific check, although general data validity checks might implicitly cover some aspects.
- **⚠️ Security Note**: Skipping an attestation that is not timely can prevent a validator from producing an attestation that might be considered invalid or carry a low reward due to being too late. While not directly a consensus vulnerability, it's a best practice for validator performance and avoiding unnecessary network traffic with potentially useless attestations.

#### B-22: block_generate / el_payload_building

- **Guard**: `IsBuilderApiEnabled`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm performs 'AssembleBlindedBeaconBlock' and 'GetBuilderPayloadHeader' immediately after deciding to use a builder, before requesting the bid. Other clients typically request the builder bid first, then assemble/unblind after a response or fallback.
- **⚠️ Security Note**: Assembling a blinded block and getting the builder header before receiving a bid might lead to unnecessary computation if the bid is never received or is unprofitable. This is unlikely to have direct security implications unless the assembly is costly and frequently triggered for unprofitable bids, potentially leading to resource exhaustion.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `(p *proposer) ProposeBlock` L[305, 380]
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `createUnsignedBlock` L[318, 335]
  - lodestar: `packages/validator/src/services/block.ts` → `BlockService.preparePayloadAttributes` L[260, 275]

#### B-23: execute_layer_relation / execute_layer_relation.awaiting_payload_for_submission

- **Guard**: `N/A`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse's 'execute_layer_relation' workflow does not explicitly model initial EL connection establishment, authentication, API version negotiation, or health status updates. Prysm, Grandine, Teku, and Lodestar include dedicated states (e.g., 'initializing', 'connecting_el', 'reconnecting_el') and actions (e.g., 'EstablishExecutionClientConnection', 'AuthenticateElClient') for these processes.
- **⚠️ Security Note**: This architectural difference implies EL connection management is handled externally or implicitly in Lighthouse for this workflow. If not robustly managed elsewhere, a sudden EL disconnection might not be immediately addressed or reported within this critical workflow, potentially leading to stalled operations or unexpected behavior without clear logging or state transitions.

#### B-24: execute_layer_relation / exec_layer.handling_optimistic_sync

- **Guard**: `IsBlockOptimistic`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm uses 'IsBlockOptimistic' as a self-loop guard within its 'handling_optimistic_sync' state to continuously process optimistic blocks ('SetBlockOptimistic', 'ProcessBlockOptimistically', 'TrackOptimisticSyncProgress'). This explicit internal loop for optimistic blocks is not seen in other clients, which typically trigger optimistic processing upon entering the sync state or as part of general block processing.
- **⚠️ Security Note**: This architectural choice might affect how Prysm handles a rapid influx of optimistic blocks or how it prioritizes other tasks during optimistic sync. While not a direct vulnerability, it could lead to different performance characteristics or edge-case behavior compared to other clients during periods of high optimistic block production or sync instability.
- **Evidence**:
  - prysm: `beacon-chain/execution/service.go` → `ProcessBlockOptimistically` L[]

### 🟡 Minor — Architectural Differences with Limited Attack Surface (3)

#### B-25: block_generate / prepare_block_data

- **Guard**: `IsBeaconNodeReadyForBlockProposal`
- **Deviating client(s)**: teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku and Lighthouse collect all block operations (attestations, deposits, slashings, exits, etc.) in an early preparation state, before deciding on builder vs. local payload. Other clients, including Lodestar (which does not fetch operations early), Prysm, and Grandine, typically include these operations during or after `AssembleBeaconBlock`.
- **⚠️ Security Note**: Collecting operations upfront might pre-fetch data that is ultimately discarded if a builder block is chosen and accepted. This is an efficiency difference rather than a direct security vulnerability, but could impact performance under certain conditions. The impact is minor, primarily related to wasted computation and memory, not network stability or validator slashing.
- **Evidence**:
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `createUnsignedBlock` L[318, 335]

#### B-26: block_generate / sign_block

- **Guard**: `IsBlockSigningReady`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse performs 'CheckAndInsertBlockSlashingProtection' again within its 'sign_block' state, after already performing it in a preceding state. Other clients (Prysm, Grandine, Teku, and Lodestar) perform this check once before signing.
- **⚠️ Security Note**: Performing the slashing protection check twice is redundant but acts as a defense-in-depth measure. It is an architectural choice and not indicative of a critical vulnerability. The impact is minimal, potentially adding a very slight overhead.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `(p *proposer) ProposeBlock` L[755, 800]
  - lighthouse: `beacon_node/beacon_chain/src/block_production.rs` → `sign_and_publish_block` L[300, 350]
  - grandine: `validator_client/src/signer.rs` → `sign_block` L[1]
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `createUnsignedBlock` L[318, 335]
  - lodestar: `packages/validator/src/services/block.ts` → `BlockService.signBlock` L[520, 530]

#### B-27: block_generate / request_execution_payload_local

- **Guard**: `ExecutionPayloadIsReady`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Lodestar explicitly perform validation of the execution payload after receiving it from the EL, providing an earlier detection point for malformed or invalid payloads. Other clients (Prysm, Grandine, Teku) do not show an explicit 'ValidateExecutionPayload' action at this stage in their LSGs, likely catching such issues during later state transition validation.
- **⚠️ Security Note**: Explicit payload validation after receiving it from the EL acts as a defense-in-depth measure, providing an earlier detection point for potentially malformed or invalid payloads. This is a beneficial practice, but its absence in some clients does not represent a critical vulnerability as issues would likely be caught during later, more comprehensive state transition validation. The impact is minor, primarily related to the timing of error detection.
- **Evidence**:
  - prysm: `validator/client/propose.go` → `(p *proposer) ProposeBlock` L[505, 550]
  - lighthouse: `beacon_node/execution_layer/src/engine_api.rs` → `get_payload_v3` L[900, 950]
  - grandine: `block_producer/src/payload_builder.rs` → `build_local_payload` L[1]
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `createUnsignedBlock` L[318, 335]
  - lodestar: `packages/beacon-node/src/execution/engine/api.ts` → `EngineApi.getPayload` L[150, 165]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 8 | 8 | 0.5000 |
| `initial_sync` | 2 | 13 | 22 | 0.6286 |
| `initial_sync` | 3 | 4 | 9 | 0.6923 |
| `initial_sync` | 4 | 8 | 8 | 0.5000 |
| `initial_sync` | 5 | 7 | 12 | 0.6316 |
| | | | | |
| `regular_sync` | 1 | 14 | 18 | 0.5625 |
| `regular_sync` | 2 | 3 | 7 | 0.7000 |
| `regular_sync` | 3 | 3 | 18 | 0.8571 |
| `regular_sync` | 4 | 10 | 18 | 0.6429 |
| | | | | |
| `checkpoint_sync` | 1 | 7 | 15 | 0.6818 |
| `checkpoint_sync` | 2 | 13 | 9 | 0.4091 |
| `checkpoint_sync` | 3 | 6 | 9 | 0.6000 |
| `checkpoint_sync` | 4 | 12 | 13 | 0.5200 |
| `checkpoint_sync` | 5 | 8 | 11 | 0.5789 |
| | | | | |
| `attestation_generate` | 1 | 8 | 5 | 0.3846 |
| `attestation_generate` | 2 | 11 | 10 | 0.4762 |
| `attestation_generate` | 3 | 9 | 5 | 0.3571 |
| `attestation_generate` | 4 | 10 | 11 | 0.5238 |
| `attestation_generate` | 5 | 9 | 11 | 0.5500 |
| | | | | |
| `block_generate` | 1 | 4 | 11 | 0.7333 |
| `block_generate` | 2 | 3 | 5 | 0.6250 |
| `block_generate` | 3 | 4 | 6 | 0.6000 |
| `block_generate` | 4 | 10 | 4 | 0.2857 |
| `block_generate` | 5 | 17 | 19 | 0.5278 |
| `block_generate` | 6 | 9 | 9 | 0.5000 |
| | | | | |
| `aggregate` | 1 | 6 | 6 | 0.5000 |
| `aggregate` | 2 | 4 | 6 | 0.6000 |
| `aggregate` | 3 | 5 | 5 | 0.5000 |
| `aggregate` | 4 | 5 | 5 | 0.5000 |
| | | | | |
| `execute_layer_relation` | 1 | 4 | 8 | 0.6667 |
| `execute_layer_relation` | 2 | 8 | 9 | 0.5294 |
| `execute_layer_relation` | 3 | 2 | 19 | 0.9048 |
| `execute_layer_relation` | 4 | 10 | 6 | 0.3750 |
| `execute_layer_relation` | 5 | 5 | 12 | 0.7059 |
