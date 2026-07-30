# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-01T07:38:15.053159+00:00
**Logic Diff Rate**: 0.7273
**Force Stopped**: True

## Summary

| Metric | Count |
|--------|-------|
| A-class (implementation) diffs | 18 |
| B-class (logic) diffs | 48 |
| Total comparison items | 66 |

## B-Class Logic Differences

### B-1: initial_sync / initial_sync.awaiting_trigger

- **Guard**: `NOT TRUE`
- **Clients involved**: grandine
- **Description**: Grandine has a dead transition "(NOT TRUE) [LogErrorMessage]" from "initial_sync.awaiting_trigger".

### B-2: initial_sync / initial_sync.selecting_peer

- **Guard**: `IsNodeShuttingDown`
- **Clients involved**: prysm, lighthouse, grandine, teku
- **Description**: Clients exhibit varying error/retry strategies and shutdown handling during peer selection, including specific shutdown conditions and retry mechanisms.

### B-3: initial_sync / initial_sync.requesting_range

- **Guard**: `IsRangeSyncQueueFull`
- **Clients involved**: teku
- **Description**: Teku has a unique guard "(IsRangeSyncQueueFull)" from "initial_sync.requesting_range" that prevents new requests if the queue is full.

### B-4: initial_sync / initial_sync.requesting_blocks

- **Guard**: `IsSyncTargetReached`
- **Clients involved**: lodestar
- **Description**: Lodestar checks for sync completion and transitions out from "initial_sync.requesting_blocks", while others transition to waiting for a response.

### B-5: initial_sync / initial_sync.waiting_for_response

- **Guard**: `IsRangeSyncRequestTimedOut`
- **Clients involved**: teku, lighthouse
- **Description**: Teku includes specific metrics and pruning actions in its timeout handling. Lighthouse and Teku have generic catch-all error transitions from "waiting_for_response".

### B-6: initial_sync / initial_sync.process_batch_basic_validation

- **Guard**: `IsRangeSyncBlockOrderInvalid`
- **Clients involved**: lighthouse, teku
- **Description**: Lighthouse has very granular validation failure conditions like "IsRangeSyncBlockOrderInvalid" and "IsBlockParentMismatchInBatch". Teku has a minimal generic error transition "(TRUE) [IncRangeSyncBlocksInvalidMetric]".

### B-7: initial_sync / initial_sync.checking_completion

- **Guard**: `IsSyncProgressStalled OR IsNodeBehind`
- **Clients involved**: grandine, lighthouse, teku
- **Description**: Clients employ different strategies for handling stalled sync progress or looping back to peer finding/readiness. Grandine checks for "IsSyncProgressStalled OR IsNodeBehind".

### B-8: initial_sync / initial_sync.handling_stalled_request

- **Guard**: `IsRangeSyncRetryLimitExceeded`
- **Clients involved**: prysm, lighthouse
- **Description**: Clients have different granular error handling and retry conditions for stalled requests. Prysm checks for "IsRangeSyncRetryLimitExceeded". Lighthouse checks for "IsBlockResponseEmpty" and "IsBlockResponseInvalid".

### B-9: initial_sync / initial_sync.check_backfill_needed

- **Guard**: `IsBackfillNeeded`
- **Clients involved**: lighthouse, grandine, prysm, teku, lodestar
- **Description**: Lighthouse and Grandine explicitly model backfill as part of initial sync, which is absent in Prysm, Teku, and Lodestar.

### B-10: initial_sync / initial_sync.finalizing

- **Guard**: `TRUE`
- **Clients involved**: prysm, teku
- **Description**: Prysm has an extra loop in its finalization state "initial_sync.finalizing". Teku's workflow terminates in "initial_sync.completed" without explicit transition to regular sync.

### B-11: regular_sync / regular_sync.listen_for_gossip

- **Guard**: `IsInitialSyncMode`
- **Clients involved**: lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse can re-enter initial sync from "regular_sync.listen_for_gossip". Clients have varying levels of gossip message filtering (rate limiting, future/old blocks, queue full, beacon node online). Lodestar decodes gossip before validity checks.

### B-12: regular_sync / regular_sync.pre_process_gossip_block

- **Guard**: `IsBlockOptimistic`
- **Clients involved**: lighthouse, teku, grandine
- **Description**: Lighthouse handles optimistic blocks specifically with "IsBlockOptimistic" guard. Teku attempts import directly with "IsBlockImportedSuccessfully" in its guard. Grandine combines multiple failure conditions with "(NOT IsGossipBlockValid OR IsGossipBlockAlreadySeen)".

### B-13: regular_sync / regular_sync.queuing_block

- **Guard**: `TRUE`
- **Clients involved**: lodestar
- **Description**: Lodestar's "regular_sync.queuing_block" state transitions without any explicit actions.

### B-14: regular_sync / regular_sync.importing_block

- **Guard**: `IsExecutionClientOffline`
- **Clients involved**: prysm, lighthouse, lodestar
- **Description**: Clients have specific error conditions and pre-processing steps for block import. Prysm checks for "IsExecutionClientOffline". Lighthouse checks for "IsBlockTemporarilyInvalid". Lodestar checks for "AreBlockDependenciesAvailable".

### B-15: regular_sync / regular_sync.updating_forkchoice

- **Guard**: `IsBlockImportedSuccessfully`
- **Clients involved**: prysm
- **Description**: Prysm splits the fork choice update logic into two transitions from the same state, one conditional on "IsBlockImportedSuccessfully" and a "TRUE" fallback.

### B-16: regular_sync / regular_sync.requesting_missing_parent

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, lodestar
- **Description**: Prysm has ambiguous "(TRUE)" transitions from "regular_sync.requesting_missing_parent". Lighthouse has a specific "IsBlockFound" guard. Lodestar has a much simpler flow.

### B-17: regular_sync / regular_sync.process_attestation_gossip

- **Guard**: `IsGossipAttestationValid`
- **Clients involved**: grandine, prysm, lighthouse, teku, lodestar
- **Description**: Grandine has explicit states for processing different gossip message types (Attestation, Sync Committee, Blob Sidecar), which are handled implicitly or differently by other clients.

### B-18: checkpoint_sync / checkpoint_sync.awaiting_trigger

- **Guard**: `IsCheckpointSyncEnabled`
- **Clients involved**: grandine, lighthouse, teku
- **Description**: Grandine initializes an empty chain with "InitializeEmptyChain". Lighthouse falls back to initial sync if checkpoint sync is not enabled with "(TRUE) → initial_sync.initialize". Teku has a generic error path with "(TRUE) [LogErrorMessage] → checkpoint_sync.failed".

### B-19: checkpoint_sync / checkpoint_sync.fetching_checkpoint

- **Guard**: `HasInitialCheckpointConfigured AND IsTrustedCheckpointAvailableInStorage`
- **Clients involved**: teku, prysm
- **Description**: Teku has a unique optimization to use stored checkpoints and explicit states for download in progress. Prysm has a specific retry limit for fetches with "IsCheckpointSyncAttemptLimitExceeded".

### B-20: checkpoint_sync / checkpoint_sync.verifying_checkpoint

- **Guard**: `NOT CheckpointBlockIsValid OR NOT CheckpointStateIsValid OR IsTrustedCheckpointExpired OR IsCheckpointSyncAttemptLimitExceeded`
- **Clients involved**: grandine, lodestar
- **Description**: Grandine has a very detailed failure condition for verification. Lodestar retries fetching if attempt limit exceeded during verification with "IsCheckpointSyncAttemptLimitExceeded".

### B-21: checkpoint_sync / checkpoint_sync.initialize_chain_db

- **Guard**: `TRUE`
- **Clients involved**: lighthouse, grandine
- **Description**: Lighthouse has an extra, potentially no-op, state "initialize_chain_db". Grandine bypasses the "syncing forward" phase by transitioning directly to "completing_sync".

### B-22: checkpoint_sync / checkpoint_sync.syncing_forward_to_head

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, teku
- **Description**: Clients have different strategies for handling stalled sync or looping back to range sync. Prysm has "(TRUE) [HandleRangeSyncTimeout, RetryRangeSyncRequest]". Lighthouse has "(TRUE) [StartRangeSync]". Teku has "(IsSyncActive) [SyncToHeadFromCheckpoint]" and a "(TRUE)" failure path.

### B-23: checkpoint_sync / checkpoint_sync.backfilling_historical_blocks

- **Guard**: `IsBackfillRetryLimitExceeded`
- **Clients involved**: prysm, lighthouse
- **Description**: Prysm has specific backfill retry limits with "IsBackfillRetryLimitExceeded". Lighthouse has many no-op "(TRUE) []" transitions for granular state modeling.

### B-24: attestation_generate / attestation_generate.awaiting_duties

- **Guard**: `HasAttesterDuties AND IsValidatorActive`
- **Clients involved**: grandine, teku, lodestar
- **Description**: Grandine adds a validator active check with "IsValidatorActive". Teku completes if no duties with "(TRUE) [] → attestation_generate.completed". Lodestar treats "WaitForAttestationProductionTime" as an action in its "fetching_duties" state.

### B-25: attestation_generate / attestation_generate.waiting_for_production_time

- **Guard**: `IsAttestationProductionTimeExpired`
- **Clients involved**: prysm
- **Description**: Prysm has a specific error path for expired production time with "IsAttestationProductionTimeExpired".

### B-26: attestation_generate / attestation_generate.produce_data

- **Guard**: `TRUE`
- **Clients involved**: lighthouse, teku
- **Description**: Lighthouse has a very granular state model for attestation construction with states like "produce_data", "constructing_attestation_data", "construct_attestation". Teku has a state "attestation_generate.producing" that only transitions without actions.

### B-27: attestation_generate / attestation_generate.checking_slashing_protection

- **Guard**: `IsAttestationSlashingSafe`
- **Clients involved**: prysm, lodestar, lighthouse, grandine, teku
- **Description**: Prysm and Lodestar have a dedicated state for slashing protection checks, whereas other clients perform this check as part of the signing process.

### B-28: attestation_generate / attestation_generate.signing_attestation

- **Guard**: `TRUE`
- **Clients involved**: lodestar, grandine
- **Description**: Lodestar implicitly assumes key availability or handles it within the signing actions, as it doesn't check "IsValidatorKeyAvailable" as a guard. Grandine has a specific error path "(NOT IsAttestationSlashingSafe)" if slashing is not safe.

### B-29: block_generate / block_generate.awaiting_duties

- **Guard**: `HasProposerDuties AND IsValidatorActive`
- **Clients involved**: grandine, teku, lodestar
- **Description**: Grandine adds a validator active check with "IsValidatorActive". Teku completes if no duties with "(TRUE) [] → block_generate.completed". Lodestar treats "WaitForBlockProductionTime" as an action in its "fetching_duties" state.

### B-30: block_generate / block_generate.waiting_for_production_time

- **Guard**: `IsBlockProductionTimeExpired`
- **Clients involved**: prysm
- **Description**: Prysm has a specific error path for expired block production time with "IsBlockProductionTimeExpired".

### B-31: block_generate / block_generate.prepare_payload_attributes

- **Guard**: `IsExecutionPayloadRequired`
- **Clients involved**: lighthouse, teku, prysm
- **Description**: Lighthouse has granular states for payload attribute preparation with "prepare_payload_attributes" and "prepare_el_payload_attributes". Teku adds "IsExecutionClientSynced" to its guard. Prysm has a specific error path for offline execution client with "IsExecutionClientOffline".

### B-32: block_generate / block_generate.notify_el_forkchoice_updated

- **Guard**: `IsForkchoiceUpdateSuccessful`
- **Clients involved**: lighthouse, grandine, prysm, teku, lodestar
- **Description**: Only Lighthouse and Grandine have a dedicated state for notifying the EL of forkchoice updates, while other clients integrate these actions into previous states.

### B-33: block_generate / block_generate.building_execution_payload

- **Guard**: `IsELPayloadBuildingInProgress`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Description**: Clients have different specific error conditions for payload building. Prysm checks for "IsELPayloadBuildingInProgress" and "IsExecutionPayloadEmpty". Grandine checks for "IsPayloadStatusInvalid". Teku checks for "IsBlockBuildTimeoutReached" and has a unique looping mechanism. Lodestar lacks explicit error handling here.

### B-34: block_generate / block_generate.assembling_beacon_block

- **Guard**: `TRUE`
- **Clients involved**: lodestar
- **Description**: Lodestar's "block_generate.assembling_beacon_block" state does not explicitly define any error handling paths.

### B-35: block_generate / block_generate.checking_slashing_protection

- **Guard**: `IsBlockSlashingSafe`
- **Clients involved**: prysm, lodestar, lighthouse, grandine, teku
- **Description**: Prysm and Lodestar have a dedicated state for block slashing protection checks, whereas other clients perform this check as part of the signing process.

### B-36: block_generate / block_generate.signing_block

- **Guard**: `NOT IsBlockSlashingSafe`
- **Clients involved**: grandine
- **Description**: Grandine has a specific error path "(NOT IsBlockSlashingSafe)" if the block is not slashing safe.

### B-37: aggregate / aggregate.checking_aggregator_role

- **Guard**: `IsAggregatorForSlot`
- **Clients involved**: grandine, lodestar, lighthouse
- **Description**: Grandine adds a validator active check with "IsValidatorActive" and has different initial actions ("FetchAttesterDuties, UpdateAggregatorDutyStatus"). Lodestar has a more granular initial state "checking_selection_proof" for checking selection proof. Lighthouse fetches committees initially with "FetchCommittees".

### B-38: aggregate / aggregate.subscribing_to_subnet

- **Guard**: `TRUE`
- **Clients involved**: prysm, lodestar
- **Description**: Prysm has a generic error path "(TRUE) [LogErrorMessage]". Lodestar treats "WaitForAggregationTime" as an action and misses "JoinAttestationSubnet".

### B-39: aggregate / aggregate.waiting_for_aggregation_time

- **Guard**: `IsAggregationTimeExpired`
- **Clients involved**: prysm
- **Description**: Prysm has a specific error path for expired aggregation time with "IsAggregationTimeExpired".

### B-40: aggregate / aggregate.collecting_attestations

- **Guard**: `IsAttestationPoolEmpty`
- **Clients involved**: prysm, teku
- **Description**: Prysm has a specific error path for an empty attestation pool with "IsAttestationPoolEmpty". Teku's state has no actions for the positive path and an additional error guard "IsAggregationTimeExpired".

### B-41: aggregate / aggregate.performing_aggregation

- **Guard**: `IsAggregateAttestationValid`
- **Clients involved**: prysm
- **Description**: Prysm splits the aggregation and combining signatures into two distinct states ("performing_aggregation" and "combining_signatures"), unlike other clients who typically combine them or have a single state for aggregation.

### B-42: execute_layer_relation / exec_relation.idle

- **Guard**: `IsExecutionClientConnected`
- **Clients involved**: lodestar, prysm, lighthouse
- **Description**: Lodestar has unique actions ("NotifyExecutionClientOfNewHead") and a dedicated state ("connecting") for initial connection. Prysm and Lighthouse have generic error/retry paths with "(TRUE) [ReconnectExecutionClient, IncrementELErrorMetrics]".

### B-43: execute_layer_relation / exec_layer.monitoring_health

- **Guard**: `IsNodeShuttingDown`
- **Clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Prysm handles shutdown and syncing specifically with "IsNodeShuttingDown" and "IsExecutionClientSyncing". Lighthouse has a generic error path with "(TRUE) [HandleExecutionClientError, SetExecutionClientOffline]". Teku's "operational" state acts as a dispatcher. Lodestar directly triggers new payload processing.

### B-44: execute_layer_relation / exec_layer.receiving_new_payload_request

- **Guard**: `TRUE`
- **Clients involved**: prysm, teku
- **Description**: Prysm and Teku include generic error handling for new payload requests with "(TRUE)" transitions.

### B-45: execute_layer_relation / execute_layer_relation.handling_payload_status

- **Guard**: `IsOptimisticSyncRetryLimitExceeded`
- **Clients involved**: teku, prysm, lighthouse, grandine, lodestar
- **Description**: Teku has a specific retry limit for optimistic sync with "IsOptimisticSyncRetryLimitExceeded". The ultimate destination states for various error conditions differ widely across clients.

### B-46: execute_layer_relation / exec_relation.send_forkchoice_updated

- **Guard**: `IsForkchoiceUpdatedResponseValid`
- **Clients involved**: lighthouse, teku, prysm, grandine, lodestar
- **Description**: Only Lighthouse and Teku explicitly model states for handling ForkchoiceUpdate responses, which are implicit or handled in broader states by others.

### B-47: execute_layer_relation / execute_layer_relation.request_payload_building

- **Guard**: `IsPayloadAttributesAvailable AND IsExecutionClientReadyForPayload`
- **Clients involved**: grandine, teku, prysm
- **Description**: Grandine has a unique guard "IsPayloadAttributesAvailable AND IsExecutionClientReadyForPayload" and cross-workflow transition to "block_generate". Teku has a granular two-state model for payload retrieval. Prysm and Teku have generic error paths.

### B-48: execute_layer_relation / exec_layer.handling_optimistic_sync

- **Guard**: `IsBlockOptimistic`
- **Clients involved**: prysm, grandine, teku
- **Description**: Prysm has a specific condition "IsBlockOptimistic" to stay in optimistic sync. Prysm and Teku have specific retry limits with "IsOptimisticSyncRetryLimitExceeded". Grandine's optimistic sync mode state contains guards more appropriate for payload status handling ("IsPayloadStatusValid", "IsPayloadStatusSyncing", "IsPayloadStatusInvalid"), indicating a structural mismatch.
