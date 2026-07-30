# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-05-08T18:45:00.642231+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (35)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / AwaitingBeaconNodeReadiness

- **Guard**: `BeaconChainIsInitialized`
- **Original Severity**: MAJOR
- **Description**: Lighthouse adds 'AND HasSufficientPeersForSync' to the 'BeaconChainIsInitialized' guard when transitioning from 'AwaitingBeaconNodeReadiness' to 'DeterminingSyncStrategy'. Other clients primarily use 'BeaconChainIsInitialized' or similar for initial chain readiness.
- **Rejection Reason**: Lighthouse's sub-agent finding states the claimed 'AND HasSufficientPeersForSync' guard is ABSENT in its evidence. Additionally, Teku's sub-agent finding shows that Teku *does* perform a peer count check, contradicting the claim that other clients lack this.

### FP-2: regular_sync / sync_fallback_required

- **Guard**: `SyncIsStalled`
- **Original Severity**: CRITICAL
- **Description**: Teku performs an additional action, 'ResetSyncChain', when 'SyncIsStalled', in addition to 'ReportSyncStalled' and 'FallBackToRangeSync'. Other clients only report and fall back.
- **Rejection Reason**: The Teku sub-agent explicitly states it cannot verify the presence of 'ResetSyncChain' in Teku's code, directly contradicting the diff's claim that Teku performs this action. While other clients' evidence confirms they lack this action, this does not confirm Teku's deviation if Teku itself doesn't have it.

### FP-3: regular_sync / active

- **Guard**: `FutureBlockQueueIsFull`
- **Original Severity**: CRITICAL
- **Description**: Teku explicitly checks 'FutureBlockQueueIsFull' and 'DropGossipBlock' if the queue is full, preventing an unbounded future block queue. Other clients (Prysm, Lighthouse, Lodestar) queue future blocks without an explicit capacity check in the provided transitions, although they might have internal mechanisms. Grandine has a dedicated 'vuln_unbounded_future_queue' state, indicating it is a known vulnerability.
- **Rejection Reason**: The sub-agent for Teku explicitly states it cannot verify the presence of 'FutureBlockQueueIsFull' or 'DropGossipBlock' in Teku's code. This contradicts the fundamental premise of the diff that Teku performs this action and other clients deviate from it.

### FP-4: regular_sync / vuln_unbounded_future_queue

- **Guard**: `FutureBlockQueueIsFull`
- **Original Severity**: CRITICAL
- **Description**: Grandine explicitly lists a 'vuln_unbounded_future_queue' state that transitions on 'FutureBlockQueueIsFull' to 'TriggerOOM'. This indicates a known vulnerability in Grandine, where an unbounded queue of future blocks can lead to Out-Of-Memory errors.
- **Rejection Reason**: The Grandine sub-agent explicitly states that the provided code evidence does not directly show the specific named state 'vuln_unbounded_future_queue', the guard 'FutureBlockQueueIsFull' leading to 'TriggerOOM', or the described transition. While the underlying issue of an unbounded future block queue might exist (as suggested by B-2), the diff's core claim of Grandine *explicitly listing* this specific vulnerability state is not supported by the evidence.

### FP-5: regular_sync / awaiting_block_dependencies

- **Guard**: `PayloadRetrievalTimedOut`
- **Original Severity**: MAJOR
- **Description**: Teku's 'awaiting_block_dependencies' state, upon 'PayloadRetrievalTimedOut', performs 'DiscardInvalidBlockBatch' and 'DecreasePeerScore'. Lodestar performs 'PenalizePeerForEmptyBlobSidecarResponse' and 'DropGossipBlock'. Lighthouse performs 'DecreasePeerScore' and 'DropGossipBlock'. Grandine performs 'DecreasePeerScore'. Prysm performs 'DecreasePeerScore' and 'SelectAlternatePeer'.
- **Rejection Reason**: The sub-agents for all listed deviating clients (Teku, Lodestar, Prysm) explicitly state that the provided code evidence does not show the described guards or actions related to 'PayloadRetrievalTimedOut'. Therefore, the diff's claims about their specific behaviors cannot be verified.

### FP-6: regular_sync / validating_gossip_block

- **Guard**: `MissingBLSVerification`
- **Original Severity**: CRITICAL
- **Description**: Lodestar has a transition from 'validating_gossip_block' on 'MissingBLSVerification' to 'vuln_missing_sync_aggregate_signature_validation'. This explicitly highlights a potential vulnerability related to missing BLS verification for sync aggregates. Other clients either perform this validation ('SyncCommitteeSigIsValid' in Prysm) or don't explicitly mention it as a vulnerability in their transitions.
- **Rejection Reason**: The Lodestar sub-agent explicitly states that the provided code evidence does not contain the explicit guard 'MissingBLSVerification' or the state 'vuln_missing_sync_aggregate_signature_validation'. This directly contradicts the diff's claim that Lodestar explicitly highlights this specific vulnerability and state transition. Furthermore, Teku's evidence suggests it performs BLS verification, contradicting its implied deviation.

### FP-7: regular_sync / block_validation

- **Guard**: `KzgCommitmentComputationFailed`
- **Original Severity**: MAJOR
- **Description**: Grandine explicitly handles 'KzgCommitmentComputationFailed' during block validation by invalidating and dropping the block. Teku also explicitly handles this in 'validating_block'. Prysm has this as a guard in 'awaiting_el_response' but not explicitly tied to initial block validation in the same way. Lighthouse and Lodestar do not explicitly list this guard in their block validation states.
- **Rejection Reason**: The evidence for Lighthouse shows that the underlying functionality to detect and handle KZG commitment computation failures (`KzgError`) during block validation is explicitly present, contradicting the diff's claim that Lighthouse does not explicitly list this guard. Furthermore, the evidence for Grandine and Teku (described as having explicit handling) states that their claims cannot be verified or are absent, weakening the baseline for comparison.

### FP-8: regular_sync / awaiting_el_response

- **Guard**: `ExecutionLayerReturnedUnexpectedStatus`
- **Original Severity**: MAJOR
- **Description**: Prysm explicitly handles 'ExecutionLayerReturnedUnexpectedStatus' by invalidating the block and its descendants. Other clients might cover this under a general 'PayloadStatusIsInvalid' or 'HandleExecutionEngineError', but Prysm's explicit guard highlights a specific failure mode.
- **Rejection Reason**: The Prysm sub-agent explicitly states that the provided code evidence does not contain an explicit guard named 'ExecutionLayerReturnedUnexpectedStatus' or the specific code to invalidate the block and its descendants, directly contradicting the diff's claim about Prysm's explicit handling of this failure mode.

### FP-9: regular_sync / validating_gossip_block

- **Guard**: `ExecutionEngineResponseTimedOut`
- **Original Severity**: MAJOR
- **Description**: Lodestar, upon 'ExecutionEngineResponseTimedOut', handles the timeout and 'FallbackToLocalPayload'. Prysm and Teku retry the request. Grandine handles the error and attempts reconnection. Lighthouse also handles timeout.
- **Rejection Reason**: The sub-agents for Lodestar, Prysm, Teku, and Grandine all explicitly state that the provided code evidence does not show the described guards or actions related to 'ExecutionEngineResponseTimedOut'. Therefore, the diff's claims about their specific behaviors cannot be verified.

### FP-10: regular_sync / vuln_optimistic_chain_split

- **Guard**: `OptimisticHeadDepthExceedsMax`
- **Original Severity**: CRITICAL
- **Description**: Grandine explicitly lists a 'vuln_optimistic_chain_split' state that transitions on 'OptimisticHeadDepthExceedsMax' to 'FollowInvalidChain'. This indicates a known vulnerability in Grandine regarding optimistic sync, where exceeding max optimistic depth can lead to following an invalid chain.
- **Rejection Reason**: The Grandine sub-agent explicitly states that the provided code evidence does not contain direct evidence of a state specifically named 'vuln_optimistic_chain_split', the guard 'OptimisticHeadDepthExceedsMax', or the 'FollowInvalidChain' action. This contradicts the diff's claim that Grandine *explicitly lists* this specific vulnerability state.

### FP-11: regular_sync / sync_fallback_required

- **Guard**: `HasSufficientPeersForSync`
- **Original Severity**: MAJOR
- **Description**: Teku explicitly checks 'HasSufficientPeersForSync' before transitioning to range sync from 'sync_fallback_required'. Other clients transition to range sync directly or without an explicit peer count check in this specific state.
- **Rejection Reason**: The Teku sub-agent explicitly states that the provided code evidence is not relevant to the `HasSufficientPeersForSync` guard or range sync logic, and thus the diff's claim for Teku cannot be verified. This directly contradicts the diff's fundamental premise that Teku performs this action and other clients deviate from it.

### FP-12: regular_sync / vuln_sync_committee_cache_race

- **Guard**: `RaceConditionOnSyncCommitteeCacheUpdate`
- **Original Severity**: CRITICAL
- **Description**: Prysm explicitly identifies a 'vuln_sync_committee_cache_race' state that transitions on 'RaceConditionOnSyncCommitteeCacheUpdate' to 'TriggerRedundantComputation' and 'CauseInconsistentCache'. This indicates a known race condition vulnerability in Prysm's sync committee cache update mechanism.
- **Rejection Reason**: The Prysm sub-agent explicitly states that the provided code evidence does not contain the explicit strings 'RaceConditionOnSyncCommitteeCacheUpdate', 'vuln_sync_committee_cache_race', or the described actions. This directly contradicts the diff's claim that Prysm *explicitly identifies* this specific vulnerability state by these names. Lighthouse's evidence for B-17 indicates it addresses similar race conditions.

### FP-13: regular_sync / vuln_custody_backfill_race

- **Guard**: `CustodyBackfillProcessingRaceCondition`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse explicitly identifies a 'vuln_custody_backfill_race' state that transitions on 'CustodyBackfillProcessingRaceCondition' to 'HandleCustodyBackfillRaceCondition'. This indicates a known race condition vulnerability during custody backfill processing in Lighthouse.
- **Rejection Reason**: The Lighthouse sub-agent explicitly states that the provided code evidence does not contain the exact explicit terms 'vuln_custody_backfill_race', 'CustodyBackfillProcessingRaceCondition', or 'HandleCustodyBackfillRaceCondition'. This directly contradicts the diff's claim that Lighthouse *explicitly identifies* this specific vulnerability state by these names.

### FP-14: regular_sync / vuln_peer_sync_state_race

- **Guard**: `PeerSyncStateUpdateRaceCondition`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse explicitly identifies a 'vuln_peer_sync_state_race' state that transitions on 'PeerSyncStateUpdateRaceCondition' to 'HandlePeerSyncStateRaceCondition'. This indicates a known race condition vulnerability during peer sync state updates in Lighthouse.
- **Rejection Reason**: The Lighthouse sub-agent's evidence explicitly shows that race conditions during peer sync state updates are recognized and handled in Lighthouse's `update_peer_sync_state` function. While the exact state name 'vuln_peer_sync_state_race' is not used, the core functionality of identifying and handling this specific race condition is present, directly contradicting the implication that it represents an unaddressed vulnerability as described.

### FP-15: regular_sync / vuln_unbounded_delayed_queue

- **Guard**: `DelayedBlockQueueExceedsCapacity`
- **Original Severity**: CRITICAL
- **Description**: Grandine explicitly lists a 'vuln_unbounded_delayed_queue' state that transitions on 'DelayedBlockQueueExceedsCapacity' to 'TriggerOOM'. This indicates a known vulnerability in Grandine related to an unbounded delayed block queue.
- **Rejection Reason**: The Grandine sub-agent explicitly states that the provided code evidence does not contain direct mention of the specific named state 'vuln_unbounded_delayed_queue', the guard 'DelayedBlockQueueExceedsCapacity', or the 'TriggerOOM' action. This contradicts the diff's claim that Grandine *explicitly lists* this specific vulnerability state.

### FP-16: checkpoint_sync / validate_anchor

- **Guard**: `CheckpointBlockRootMismatch`
- **Original Severity**: MAJOR
- **Description**: Grandine explicitly checks for 'CheckpointBlockRootMismatch' and 'BlockHasInvalidKzgCommitments' during checkpoint validation, leading to failure. Other clients do not explicitly list these specific guards in their 'validate_checkpoint' states.
- **Rejection Reason**: The diff claims Grandine explicitly checks for both 'CheckpointBlockRootMismatch' and 'BlockHasInvalidKzgCommitments', and other clients do not. Grandine's evidence only confirms 'CheckpointBlockRootMismatch' (partial finding). Crucially, Teku's evidence explicitly states it has a mechanism 'chainInconsistentWithWeakSubjectivityCheckpoint' that is 'conceptually identical' to 'CheckpointBlockRootMismatch'. This contradicts the diff's claim that 'Other clients do not explicitly list these specific guards' for at least one of the guards, making the overall divergence as described inaccurate.

### FP-17: checkpoint_sync / range_sync

- **Guard**: `BatchValidationFailed`
- **Original Severity**: MAJOR
- **Description**: Teku and Lodestar explicitly handle 'BatchValidationFailed' during range sync (Teku: 'range_sync', Lodestar: 'forward_sync' and 'backfill_history'). Teku performs 'DiscardInvalidBlockBatch', 'DecreasePeerScore', 'SelectAlternatePeer', 'RequestNewSyncRange'. Lodestar performs 'DiscardInvalidBlockBatch', 'DecreasePeerScore', 'SelectAlternatePeer'. Prysm, Lighthouse, and Grandine do not explicitly list 'BatchValidationFailed' as a guard leading to peer penalties or specific recovery actions.
- **Rejection Reason**: The diff claims Teku and Lodestar explicitly handle 'BatchValidationFailed' with peer penalties and recovery actions. However, the evidence for *both* Teku and Lodestar explicitly states that this specific behavior is either absent or not sufficiently evidenced in the provided code snippets. This directly contradicts the core claim of the diff.

### FP-18: checkpoint_sync / fetching_blob_sidecars_forward

- **Guard**: `BlobSidecarRangeResponseIsEmpty`
- **Original Severity**: MAJOR
- **Description**: Grandine and Teku explicitly penalize peers ('PenalizePeerForEmptyBlobSidecarResponse') if a 'BlobSidecarRangeResponseIsEmpty' during blob sidecar fetching in both forward and backfill syncs. Teku additionally 'RequestNewSyncRange' and 'SelectAlternatePeer'. Prysm, Lighthouse, and Lodestar do not explicitly model this specific penalization.
- **Rejection Reason**: The diff claims Grandine and Teku explicitly penalize peers for `BlobSidecarRangeResponseIsEmpty`. However, the evidence for *both* Grandine and Teku explicitly states that this specific behavior is either absent or not sufficiently evidenced in the provided code snippets. This directly contradicts the core claim of the diff.

### FP-19: checkpoint_sync / validate_checkpoint

- **Guard**: `TrustedCheckpointIsOlderThanFinalized`
- **Original Severity**: MAJOR
- **Description**: Lodestar explicitly checks if the 'TrustedCheckpointIsOlderThanFinalized' during checkpoint validation and transitions to 'failed' after invalidating the checkpoint. Other clients do not have this explicit guard.
- **Rejection Reason**: The diff claims Lodestar explicitly checks for 'TrustedCheckpointIsOlderThanFinalized' and that other clients do not have this explicit guard. However, Teku's evidence explicitly shows an `onFinalizedCheckpointOutsideOfWeakSubjectivityPeriod` method, which is functionally equivalent to checking if the trusted checkpoint is older than finalized. This directly contradicts the claim that other clients lack this explicit guard.

### FP-20: checkpoint_sync / range_sync

- **Guard**: `SyncTargetIsStale`
- **Original Severity**: MAJOR
- **Description**: Teku explicitly checks for 'SyncTargetIsStale' during 'range_sync' and performs 'ReevaluateSyncTarget' and 'RequestNewSyncRange'. Other clients do not explicitly model this specific dynamic re-evaluation of the sync target during an active range sync.
- **Rejection Reason**: The diff claims Teku explicitly checks for 'SyncTargetIsStale' and performs specific re-evaluation and request actions. However, Teku's own evidence explicitly states that this specific behavior is not sufficiently evidenced in the provided code snippets. Additionally, Prysm's evidence indicates a partial implementation of similar staleness detection and reaction. This directly contradicts the core claim of the diff regarding Teku's unique deviation.

### FP-21: checkpoint_sync / backfilling

- **Guard**: `NOT BackfillDataAvailable AND NOT BackfillComplete`
- **Original Severity**: MAJOR
- **Description**: Teku explicitly 'RequestBlocksFromPeer' and 'SelectAlternatePeer' if 'BackfillDataAvailable' is false AND 'BackfillComplete' is false during backfilling. Other clients rely more on 'BackfillDataAvailable' triggering 'ProcessNextBackfillChunk' or 'AddBlocksToBackfillQueue', or 'ShouldPerformBlobSidecarRangeSync' for data acquisition, but don't have this explicit 'no data, request blocks' guard.
- **Rejection Reason**: The diff claims Teku explicitly performs 'RequestBlocksFromPeer' and 'SelectAlternatePeer' under the condition `NOT BackfillDataAvailable AND NOT BackfillComplete`. However, Teku's own evidence explicitly states that this specific behavior is not sufficiently evidenced in the provided code snippets. This directly contradicts the core claim of the diff regarding Teku's unique deviation.

### FP-22: checkpoint_sync / backfill_history

- **Guard**: `DenebForkIsActive`
- **Original Severity**: MAJOR
- **Description**: Lodestar explicitly checks 'DenebForkIsActive' during 'backfill_history' to 'RequestBlobSidecarsByRange' and 'ProcessBlobSidecarRangeResponse'. Lighthouse and Grandine also have 'ShouldPerformBlobSidecarRangeSync' during backfill, but Lodestar's explicit 'DenebForkIsActive' condition for this action is notable.
- **Rejection Reason**: The diff highlights Lodestar's explicit 'DenebForkIsActive' condition for blob sidecar fetching during backfill as notable. However, Lighthouse's evidence explicitly states that the 'DenebForkIsActive' condition for Deneb-related actions is present and used to gate functionalities like `ShouldPerformBlobSidecarRangeSync`. This contradicts the implication that Lodestar's explicit condition for this action is a unique deviation. While naming might differ, the functional presence of gating blob sidecar requests by Deneb activation is not unique to Lodestar.

### FP-23: attestation_generate / fetching_attestation_data

- **Guard**: `NOT BeaconNodeApiIsReady`
- **Original Severity**: CRITICAL
- **Description**: Teku explicitly checks 'NOT BeaconNodeApiIsReady' in 'fetching_attestation_data' and transitions to 'duty_skipped' with 'HandleBeaconNodeAttesterDutyError, SkipAttestationProduction'. Other clients (Prysm, Lighthouse, Grandine, Lodestar) do not have this explicit early check and instead handle more specific errors like 'BeaconStateFetchFailed' or 'AttestationDataFetchTimedOut' later.
- **Rejection Reason**: Prysm's `produceAttestation` explicitly calls `v.beaconClient.IsBeaconNodeReady(ctx)` and skips if not ready. Lodestar's logger explicitly checks for `ApiError` status 503 indicating an unready beacon node. This contradicts the claim that other clients lack this explicit early check.

### FP-24: attestation_generate / recording_slashing_db

- **Guard**: `CrashOccurredBetweenSigningAndSlashingRecord`
- **Original Severity**: CRITICAL
- **Description**: Teku explicitly models a vulnerability ('CrashOccurredBetweenSigningAndSlashingRecord') where the client might crash between signing an attestation and recording it for slashing protection, similar to Prysm and Grandine. This transition occurs from the 'recording_slashing_db' state, implying the crash happens during the recording process.
- **Rejection Reason**: Teku's provided code evidence from `SlashingProtectionLogger` only shows logging/checking existing records, not explicit modeling of a crash *during* the recording process itself or specific recovery logic, contradicting the claim that Teku explicitly models this vulnerability.

### FP-25: attestation_generate / recording_slashing_db

- **Guard**: `SlashingDBConsistencyCheckFails`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse models a vulnerability ('SlashingDBConsistencyCheckFails') where the slashing database consistency check fails after recording, leading to 'ReportSlashingDBCorruption' and 'EnterInconsistentSlashingState'. This specific post-record consistency check failure is not explicitly modeled by other clients.
- **Rejection Reason**: Lighthouse's provided code evidence does not demonstrate an explicit guard for 'SlashingDBConsistencyCheckFails' or associated actions like 'ReportSlashingDBCorruption' and 'EnterInconsistentSlashingState' in the context of recording slashing data or a post-recording consistency check. This contradicts the claim of explicit modeling.

### FP-26: attestation_generate / publishing_attestation

- **Guard**: `SelectedAsAggregator`
- **Original Severity**: MAJOR
- **Description**: Lighthouse uniquely includes a full sub-workflow for attestation aggregation ('checking_aggregator_duty', 'collecting_and_aggregating', 'signing_aggregate', 'publishing_aggregate') immediately after publishing a single attestation. Other clients (Prysm, Grandine, Teku, Lodestar) do not show this aggregation logic as part of their 'attestation_generate' workflow, implying it's handled in a separate process or not detailed here.
- **Rejection Reason**: Lighthouse's provided code evidence does not clearly demonstrate the explicit states or actions of the described attestation aggregation sub-workflow immediately after publishing a single attestation. This contradicts the claim that Lighthouse uniquely includes this full sub-workflow within the `attestation_generate` context.

### FP-27: block_generate / CheckProposerDutyAndSlot

- **Guard**: `ProposerPayloadAttributesAreAvailable`
- **Original Severity**: MAJOR
- **Description**: Grandine's 'CheckProposerDutyAndSlot' state executes 'GetAttesterDuties' and 'GetBeaconStateForAttestation' actions in addition to 'GetProposerDuties' at the initial stage of the block production workflow. Other clients (Prysm, Lighthouse, Teku, Lodestar) only execute 'GetProposerDuties' at this specific stage, fetching attester-related duties elsewhere.
- **Rejection Reason**: Grandine's own evidence explicitly states that the described actions ('GetAttesterDuties' and 'GetBeaconStateForAttestation' at the initial stage) are ABSENT, directly contradicting the diff's claim that Grandine performs them.

### FP-28: block_generate / create_unsigned_block_init

- **Guard**: `RepeatedBlockProductionFailure`
- **Original Severity**: CRITICAL
- **Description**: Teku's 'create_unsigned_block_init' state transitions to 'block_generate.vuln_resource_exhaustion_on_retry' if 'RepeatedBlockProductionFailure' occurs. This indicates a potential vulnerability where repeated failures in block production could lead to resource exhaustion within the client, impacting its ability to participate in consensus.
- **Rejection Reason**: Teku's own evidence explicitly states that the specific guard RepeatedBlockProductionFailure and the vulnerability state vuln_resource_exhaustion_on_retry are not found in the provided code snippets. While general block production failure handling exists, the specific, named vulnerability as described in the diff cannot be confirmed from the evidence.

### FP-29: block_generate / await_local_payload

- **Guard**: `ExecutionLayerSyncIsStalled`
- **Original Severity**: CRITICAL
- **Description**: Teku's 'await_local_payload' state transitions to 'block_generate.vuln_el_stalled_production' if 'ExecutionLayerSyncIsStalled'. Although the subsequent action is to 'SkipBlockProduction', the explicit 'vuln_el_stalled_production' state indicates a recognized vulnerability where a Teku client might, under certain conditions, propose an invalid block based on a stalled execution layer.
- **Rejection Reason**: Teku's own evidence explicitly states that the specific guard ExecutionLayerSyncIsStalled and the vulnerability state vuln_el_stalled_production are not found in the provided code snippets. While EL sync status is tracked, the specific, named vulnerability as described in the diff cannot be confirmed from the evidence.

### FP-30: block_generate / check_slashing_protection

- **Guard**: `SlashingProtectionCheckBypassed`
- **Original Severity**: CRITICAL
- **Description**: Lodestar's 'check_slashing_protection' state includes a transition '(SlashingProtectionCheckBypassed) [SignBlock] -> block_generate.vuln_slashing_bypass'. This indicates a scenario where the slashing protection check can be bypassed, allowing a block to be signed even if it would otherwise be deemed slashable.
- **Rejection Reason**: Lodestar's own evidence explicitly states that no direct mechanism or state transition is shown where the slashing protection check is explicitly bypassed before block signing, leading to a vuln_slashing_bypass state. The evidence does not provide a code path for the described bypass, therefore the specific vulnerability as described cannot be confirmed.

### FP-31: block_generate / publish_block

- **Guard**: `InvalidKzgCommitmentPublished`
- **Original Severity**: CRITICAL
- **Description**: Lodestar's 'publish_block' state includes a transition '(InvalidKzgCommitmentPublished) [PublishBeaconBlock, PublishBlobSidecars] -> block_generate.vuln_kzg_bypass'. This indicates a vulnerability where a block with invalid KZG commitments might still be published, bypassing the necessary cryptographic checks.
- **Rejection Reason**: Lodestar's own evidence explicitly shows robust validation checks for KZG commitments (validateBlobsAndKzgCommitments) that would prevent a block with invalid commitments from being published. There is no evidence in the snippets to indicate a bypass mechanism or the specific InvalidKzgCommitmentPublished guard leading to a vuln_kzg_bypass state.

### FP-32: aggregate / wait_for_aggregation_window

- **Guard**: `AggregatorDutyPeriodEnded`
- **Original Severity**: MAJOR
- **Description**: Prysm includes an early exit from `wait_for_aggregation_window` if `AggregatorDutyPeriodEnded`, leading to `no_duty_found` and `UnsubscribeFromSubnet`. Other clients (Lighthouse, Grandine, Teku, Lodestar) do not show this specific early exit path from the waiting state.
- **Rejection Reason**: The diff claims Prysm includes an early exit for `AggregatorDutyPeriodEnded`. However, Prysm's evidence explicitly states 'ABSENT' for this specific logic, directly contradicting the diff's assertion about Prysm.

### FP-33: aggregate / process_collected_attestations

- **Guard**: `AttestationTypeMismatchDetected`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse explicitly models a vulnerability (`vuln_mixed_attestation_types_silently_ignored`) where `AttestationTypeMismatchDetected` leads to `SkipAggregationForMismatchedTypes` but still proceeds to `aggregate_and_sign`. This suggests a potential silent failure mode for mixed attestation types. No other client explicitly models or mitigates this specific scenario in their workflow.
- **Rejection Reason**: The diff claims Lighthouse has a vulnerability (`vuln_mixed_attestation_types_silently_ignored`). However, Lighthouse's evidence explicitly states that its `AttestationKey` mechanism, which includes `fork_version`, prevents attestations from different forks from being considered for aggregation, thereby avoiding the described silent failure mode. This directly refutes the diff's claim about Lighthouse.

### FP-34: aggregate / aggregating_signatures

- **Guard**: `MissingBLSVerification`
- **Original Severity**: CRITICAL
- **Description**: Lodestar explicitly models a vulnerability (`vuln_unchecked_signature_inclusion`) where `MissingBLSVerification` leads to `BypassSignatureValidation` before proceeding to signing. This indicates a potential critical validation gap. No other client explicitly models or bypasses signature verification in this manner.
- **Rejection Reason**: The diff claims Lodestar explicitly models a `MissingBLSVerification` vulnerability leading to `BypassSignatureValidation`. However, Lodestar's evidence explicitly states 'ABSENT' for any code pattern demonstrating this behavior in the context of attestation signature aggregation, directly contradicting the diff's claim.

### FP-35: aggregate / signing_aggregate

- **Guard**: `AttestationIsSlashable`
- **Original Severity**: CRITICAL
- **Description**: Lodestar explicitly checks if `AttestationIsSlashable` before signing, taking actions `PreventAttestationSigning` and `ReportSlashingProtectionError`. Teku has a similar `SlashingProtectionBypassed` guard. Other clients (Prysm, Lighthouse, Grandine) do not explicitly model this specific guard at this stage, relying on `SlashingProtectionDBIsReady` for general protection.
- **Rejection Reason**: The diff claims Lodestar explicitly checks for `AttestationIsSlashable` before signing. However, Lodestar's evidence explicitly states 'ABSENT' for a proactive pre-signing check for slashability. Teku's `SlashingProtectedSigner.verifySigningAllowed` confirms its similar `SlashingProtectionBypassed` guard. Since Lodestar's claimed deviation is refuted by evidence, the diff is rejected.
