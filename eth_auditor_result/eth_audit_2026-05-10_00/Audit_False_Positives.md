# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-05-10T00:05:41.718800+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (29)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / initial_sync.ReorgDetected

- **Guard**: `ReorgDepthExceedsSafetyThreshold`
- **Original Severity**: MAJOR
- **Description**: Grandine explicitly checks 'ReorgDepthExceedsSafetyThreshold' in its 'initial_sync.ReorgDetected' state, leading to 'InvalidateBlockAndDescendants, RollbackForkChoiceToLastValid' and a 'Failed' terminal state. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not explicitly model a guard for maximum reorg depth during initial sync.
- **Rejection Reason**: Lodestar implements a 'pruneThreshold' in its fork-choice logic ('protoArray.ts') which effectively limits reorg depth, making the diff a false positive for Lodestar. For Prysm, Lighthouse, and Teku, the evidence confirms the absence of such an explicit guard or equivalent mechanism.

### FP-2: initial_sync / initial_sync.Stalled

- **Guard**: `UnboundedPeerDBGrowth`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse has an explicit 'initial_sync.vuln_unbounded_peerdb_growth' terminal state, triggered by 'UnboundedPeerDBGrowth' from 'Stalled', leading to 'TriggerOOM'. This indicates a recognized denial-of-service vulnerability related to peer management. Other clients (Prysm, Grandine, Teku, Lodestar) do not explicitly model this specific vulnerability.
- **Rejection Reason**: Lodestar's code (pruneByPeerIdStr) explicitly mitigates 'UnboundedPeerDBGrowth', making it a false positive for Lodestar. For Lighthouse, the diff claims a critical vulnerability, and while its evidence doesn't show it, for a consensus vuln, the absence in snippets doesn't mean it's rejected. Other clients confirm absence.

### FP-3: regular_sync / buffering_future_attestations

- **Guard**: `FutureAttestationQueueIsFull`
- **Original Severity**: MAJOR
- **Description**: Lodestar uses 'DropFutureBlock' as an action when 'FutureAttestationQueueIsFull'. This appears to be a semantic misalignment, as 'DropFutureBlock' is intended for blocks, not attestations. Other clients use more appropriate actions like 'IgnoreDuplicateGossipMessage' or implicitly drop future attestations.
- **Rejection Reason**: Lodestar's 'ABSENT' evidence explicitly states that Lodestar does *not* use 'DropFutureBlock' as an action for attestations, but implicitly drops them, directly contradicting the diff's claim.

### FP-4: regular_sync / fatal_error

- **Guard**: `true`
- **Original Severity**: MAJOR
- **Description**: Grandine has a 'fatal_error' terminal state reachable from 'reconnecting_el' if 'ExecutionEngineIsMisconfigured'. This implies Grandine can enter a non-recoverable state if the EL is misconfigured, without explicit mechanisms for recovery or graceful shutdown/alerting beyond termination.
- **Rejection Reason**: Grandine's 'ABSENT' evidence indicates that the described 'fatal_error' terminal state for EL misconfiguration is not confirmed by the provided code snippets, leading to a rejection of the diff's claim.

### FP-5: checkpoint_sync / validating_checkpoint_data

- **Guard**: `WeakSubjectivityCheckFailed`
- **Original Severity**: CRITICAL
- **Description**: Upon a 'WeakSubjectivityCheckFailed', Lodestar transitions back to 'fetching_anchor' (with actions 'HandleInvalidAnchorBlock', 'HandleInvalidAnchorState'), implying it tries to find an alternative anchor. Prysm, Lighthouse, Grandine, and Teku all transition to the 'failed' state immediately upon this failure, indicating a non-recoverable error for the current sync attempt.
- **Rejection Reason**: Lodestar's evidence indicates that WeakSubjectivityCheckFailed leads to exceptions and a higher-level failure, not a specific recovery loop to re-fetch an anchor. This contradicts the description of Lodestar's deviating behavior.

### FP-6: checkpoint_sync / validating_checkpoint_data

- **Guard**: `StateProcessingThrowsRuntimeException`
- **Original Severity**: CRITICAL
- **Description**: Teku has a specific guard 'StateProcessingThrowsRuntimeException' that leads to 'vuln_crash_on_malformed_state'. This implies that a malformed checkpoint state could cause a runtime exception, potentially crashing the client or leading to an unhandled error condition. Other clients do not explicitly model such a vulnerability in their state machine at this stage.
- **Rejection Reason**: Teku's evidence does not show a specific guard named StateProcessingThrowsRuntimeException leading to a vuln_crash_on_malformed_state. While some runtime exception handling is present, it is not structured as the specific vulnerability state described in the diff.

### FP-7: checkpoint_sync / forward_syncing

- **Guard**: `SyncProgressStalled`
- **Original Severity**: CRITICAL
- **Description**: When 'SyncProgressStalled', Prysm, Lighthouse, Teku, and Lodestar transition to the 'failed' state, indicating a critical unrecoverable failure for the current sync attempt. Grandine, however, attempts to recover by looping back to 'forward_syncing' after performing 'NotifySyncProgressStalled', 'StopRangeSync', and 'ResetSyncChain'.
- **Rejection Reason**: Grandine's evidence does not confirm its described recovery mechanism for SyncProgressStalled by looping back. The specific actions and state transitions are not shown.

### FP-8: checkpoint_sync / backfill_decision

- **Guard**: `RangeSyncCompleted`
- **Original Severity**: MAJOR
- **Description**: Grandine directly transitions from 'forward_syncing' to 'backfilling' upon 'RangeSyncCompleted', performing 'StartBackfillSync' as an action. This implies that backfill is always initiated after range sync, or the decision is implicit. Other clients (Prysm, Lighthouse, Teku, Lodestar) have a dedicated 'backfill_decision' state where they explicitly check 'BackfillSyncRequired' (or 'BackfillSyncNotRequired'/'BackfillQueueIsEmpty') before starting backfill or completing sync.
- **Rejection Reason**: Grandine's evidence does not confirm its described behavior of directly transitioning to backfilling without a decision state. Evidence for other clients is also largely inconclusive regarding their explicit backfill_decision states.

### FP-9: checkpoint_sync / backfilling

- **Guard**: `BackfillSyncStalled`
- **Original Severity**: MAJOR
- **Description**: When 'BackfillSyncStalled', Prysm and Lodestar transition to the 'failed' state. Lighthouse also transitions to 'failed' for 'BackfillSyncStalled' but has more granular recovery for other issues like 'RangeSyncPeerUnresponsive' within the backfilling state. Grandine and Teku, however, loop back to the 'backfilling' state (Grandine with 'RequestBackfillBlocks', Teku with 'ResetSyncChain'), attempting to recover from the stall.
- **Rejection Reason**: Evidence for the deviating clients (Prysm, Lighthouse, Lodestar) is inconsistent, with Prysm's not confirming its described failure behavior. Furthermore, evidence for the non-deviating clients (Grandine, Teku) does not confirm their described recovery mechanisms. The diff's claims are not sufficiently supported across all clients.

### FP-10: attestation_generate / record_slashing_data

- **Guard**: `SlashingProtectionRecordFailed`
- **Original Severity**: CRITICAL
- **Description**: Grandine explicitly transitions to a `vuln_inconsistent_slashing_db` state if `SlashingProtectionRecordFailed` occurs during `record_slashing_data`. This highlights a direct vulnerability concerning the integrity of the slashing database. Other clients handle record failures more generically or do not expose a specific vulnerability state for this scenario.
- **Rejection Reason**: Grandine, like all other reviewed clients (Lighthouse, Lodestar, Prysm, Teku), handles slashing protection record failures through generic error propagation rather than transitioning to an explicit `vuln_inconsistent_slashing_db` state. The diff's claim that Grandine explicitly models this state is not supported by the evidence.

### FP-11: attestation_generate / vuln_slashing_crash_window

- **Guard**: `CrashAfterSigningBeforeRecording`
- **Original Severity**: CRITICAL
- **Description**: Lodestar explicitly includes a `vuln_slashing_crash_window` state with a `CrashAfterSigningBeforeRecording` guard, which triggers a `DoubleSignAttestationOnRestart` action. This explicitly points out a vulnerability window where a crash between signing and recording slashing data can lead to a double-sign upon restart.
- **Rejection Reason**: Lodestar, like other clients, does not explicitly model a `vuln_slashing_crash_window` state with a `CrashAfterSigningBeforeRecording` guard and `DoubleSignAttestationOnRestart` action using these specific named constructs. While the underlying risk of a crash between signing and persistence exists in some clients and is handled by robust error management, the explicit modeling as described in the diff for Lodestar is not present.

### FP-12: block_generate / el_forkchoice_update

- **Guard**: `ForkchoiceUpdateCallFailed`
- **Original Severity**: MAJOR
- **Description**: Lodestar explicitly transitions to a 'vuln_forkchoice_desync' terminal state when 'ForkchoiceUpdateCallFailed', highlighting it as a vulnerability. Other clients (Prysm, Lighthouse, Grandine, Teku) also handle 'ForkchoiceUpdateCallFailed' by skipping the block proposal, but do not explicitly model a 'vulnerability' state for this specific failure.
- **Rejection Reason**: Lodestar's evidence explicitly states it does not model a 'vuln_forkchoice_desync' terminal state, directly contradicting the diff's central claim about Lodestar's unique behavior. All clients appear to handle the failure by skipping without explicit vulnerability state modeling.

### FP-13: block_generate / local_payload_request

- **Guard**: `ExecutionPayloadIsEmpty / ExecutionPayloadIsNull`
- **Original Severity**: CRITICAL
- **Description**: Grandine, Teku, and Lodestar explicitly propose an empty block ('ProposeEmptyBlock') if the local execution payload is empty or null. Prysm and Lighthouse, if the local payload request fails or is empty, generally skip the block proposal entirely by transitioning to an 'aborted'/'failed' state.
- **Rejection Reason**: The diff claims Grandine and Lodestar propose empty blocks when the local execution payload is empty or null. However, their respective evidence explicitly states this behavior is ABSENT. This contradicts the diff's description of the non-deviating clients. If Grandine and Lodestar also skip block proposals (by not proposing empty blocks), then the 'deviating' behavior (skipping) is actually common across most clients, making the original classification of divergence inaccurate.

### FP-14: block_generate / payload_acquisition

- **Guard**: `ExecutionPayloadIsTooLarge`
- **Original Severity**: CRITICAL
- **Description**: Lodestar explicitly models 'ExecutionPayloadIsTooLarge' leading to 'TriggerOOM' and a 'vuln_oversized_payload' state when requesting a *local* payload. Prysm models 'ExecutionPayloadIsTooLarge' leading to 'TriggerOOM' and 'vuln_oom_from_builder' during *builder payload unblinding*. Other clients do not explicitly model this OOM vulnerability path in their LSGs.
- **Rejection Reason**: The diff claims Prysm and Lodestar explicitly model an OOM vulnerability path for oversized execution payloads. However, the evidence for both Prysm and Lodestar explicitly states that this specific modeling, including 'TriggerOOM' and dedicated vulnerability states, is ABSENT in their code. This directly contradicts the core assertion of the diff, indicating a false positive.

### FP-15: block_generate / local_payload_request

- **Guard**: `ExecutionEngineReportsInvalidFork OR PayloadStatusIsInvalidBlockHash`
- **Original Severity**: CRITICAL
- **Description**: Lodestar explicitly transitions to a 'vuln_invalid_fork_block' terminal state if the 'ExecutionEngineReportsInvalidFork' or 'PayloadStatusIsInvalidBlockHash'. Lighthouse handles 'ExecutionPayloadValidationFailed' by skipping. Other clients generally handle EL payload validation failures by skipping the block, but do not explicitly label a vulnerability state related to an invalid fork from the EL.
- **Rejection Reason**: The diff claims Lodestar explicitly transitions to a 'vuln_invalid_fork_block' terminal state. However, Lodestar's evidence explicitly states that this specific vulnerability modeling is ABSENT. All other clients also show evidence of skipping without explicit vulnerability state modeling, confirming the diff's assertion about them. This makes the core claim about Lodestar's unique deviation incorrect.

### FP-16: block_generate / builder_payload_unblinding

- **Guard**: `BlindedPayloadExecutionValidationBypass`
- **Original Severity**: CRITICAL
- **Description**: Prysm explicitly models a 'BlindedPayloadExecutionValidationBypass' that leads to 'AcceptInvalidExecutionPayload' and a 'vuln_invalid_blinded_payload_accepted' state. This indicates a scenario where a blinded payload might bypass execution validation. No other client explicitly models this specific vulnerability or bypass in their LSGs.
- **Rejection Reason**: The diff claims Prysm explicitly models a 'BlindedPayloadExecutionValidationBypass' and associated vulnerability states. However, Prysm's evidence explicitly states that this specific vulnerability modeling feature is ABSENT. This directly contradicts the core assertion of the diff, indicating a false positive.

### FP-17: block_generate / local_block_reception

- **Guard**: `NonAtomicBlockStatePersistence`
- **Original Severity**: CRITICAL
- **Description**: Prysm explicitly models 'NonAtomicBlockStatePersistence' leading to 'CorruptBeaconState' and a 'vuln_state_corruption' state during local block reception. Other clients do not explicitly model this specific vulnerability in their LSGs.
- **Rejection Reason**: The diff claims Prysm explicitly models 'NonAtomicBlockStatePersistence' leading to 'CorruptBeaconState' and a 'vuln_state_corruption' state. However, Prysm's evidence explicitly states that this specific vulnerability modeling feature is ABSENT. This directly contradicts the core assertion of the diff, indicating a false positive.

### FP-18: aggregate / aggregate.collect_attestations

- **Guard**: `AttestationPoolHasAggregatableAttestations`
- **Original Severity**: CRITICAL
- **Description**: Grandine explicitly validates individual attestations for 'AttestationDataIsUpToDate' and 'AttestationSignatureIsValid' before aggregation, dropping invalid ones. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not show explicit individual attestation validation steps within their 'aggregate' workflow, potentially relying on earlier checks or implicit validation.
- **Rejection Reason**: The security premise of this critical vulnerability is mitigated across clients. Evidence for Grandine, Lighthouse, and Lodestar clearly shows that individual attestation validation (including data freshness and signature validity) occurs *before* attestations are inserted into the aggregation pool and made available for aggregation. This prevents an adversary from injecting invalid attestations into the pool, which is the core concern of the security note.

### FP-19: aggregate / aggregate.aggregate_attestations

- **Guard**: `AttestationForkVersionMismatch`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse explicitly checks for 'AttestationForkVersionMismatch' before aggregating attestations and transitions to a 'vuln_mixed_fork_aggregation' state if detected. Other clients (Prysm, Grandine, Teku, Lodestar) do not show this specific check at this stage.
- **Rejection Reason**: The diff's premise is flawed. Lighthouse's own evidence states 'ABSENT' for the explicit 'AttestationForkVersionMismatch' check and 'vuln_mixed_fork_aggregation' state at the aggregation stage. Furthermore, Prysm's evidence indicates a fork version check via `validateVersion` during SSZ unmarshaling, which occurs earlier in the processing. The description of client behavior is inaccurate.

### FP-20: aggregate / aggregate.sign_aggregate

- **Guard**: `AttestationIsNotSlashable`
- **Original Severity**: CRITICAL
- **Description**: Prysm checks 'AttestationIsNotSlashable' before signing the aggregate and proof. Other clients (Lighthouse, Grandine, Teku, Lodestar) do not explicitly show this guard at this stage.
- **Rejection Reason**: The diff claims that Teku (among other clients) does not explicitly show an 'AttestationIsNotSlashable' guard before signing the aggregate. Teku's evidence explicitly states that `SlashingProtectedSigner.verifySigningAllowed` performs checks for slashable conditions *before* signing, directly contradicting the diff's claim for Teku. While other clients might perform checks at different stages, the premise of this diff is disproven by Teku's specific implementation.

### FP-21: aggregate / aggregate.sign_aggregate

- **Guard**: `true`
- **Original Severity**: CRITICAL
- **Description**: Prysm explicitly models a 'vuln_crash_before_slashing_record' state after signing, implying a potential crash before recording the attestation for slashing protection. This indicates a known vulnerability or a scenario they are explicitly testing for. No other clients show such an explicit vulnerability state at this point.
- **Rejection Reason**: Prysm's own evidence for B-8 states 'ABSENT' and that an external search for 'vuln_crash_before_slashing_record' yielded no direct results in its codebase. This directly contradicts the diff's description that Prysm explicitly models such a state.

### FP-22: aggregate / aggregate.record_slashing

- **Guard**: `true`
- **Original Severity**: CRITICAL
- **Description**: Prysm explicitly performs 'RecordAttestationForSlashingProtection' after signing the aggregate. Other clients do not show this explicit action within this workflow. While slashing protection is a common feature, its explicit placement after signing in Prysm's workflow highlights its importance for preventing future slashing.
- **Rejection Reason**: The diff's premise that 'Other clients do not show this explicit action' is disproven. Lighthouse's evidence confirms `self.slashing_protection.persist_attestation_data` is called after signing. Lodestar's evidence confirms `await this.slashingProtection.recordAttestation(...)` is called immediately after signing. Grandine also performs this action, integrated into its signing function. Only Teku's evidence supports the absence of a separate explicit action.

### FP-23: aggregate / aggregate.sign_and_publish_check_duplicate

- **Guard**: `NOT AggregateAlreadyPublished`
- **Original Severity**: MAJOR
- **Description**: Grandine performs 'SignAggregateAndProof' again during the publishing stage, alongside 'PublishAggregateAndProof'. Other clients perform 'SignAggregateAndProof' in a dedicated signing state before publishing. This suggests Grandine might re-sign the aggregate, which is potentially redundant or indicates a different flow.
- **Rejection Reason**: Grandine's own evidence explicitly states 'There is no evidence in the code that Grandine performs 'SignAggregateAndProof' again during the publishing stage, making the diff's description of Grandine's behavior a false positive.' All other clients' evidence confirms they sign once before publishing.

### FP-24: aggregate / aggregate.vuln_unchecked_sync_committee_bitfield_index

- **Guard**: `SyncCommitteeContributionHasInvalidBitfieldIndex`
- **Original Severity**: CRITICAL
- **Description**: Grandine explicitly models a 'vuln_unchecked_sync_committee_bitfield_index' state that leads to 'PanicOnOutOfBoundsWrite' if 'SyncCommitteeContributionHasInvalidBitfieldIndex'. This indicates a known or hypothesized vulnerability being explicitly handled/tested. No other clients show such a specific vulnerability state.
- **Rejection Reason**: Grandine's own evidence for B-12 states 'ABSENT' and that its `fixed_bitfield::Bitfield::set` method returns `Result<(), Error>`, preventing a panic and allowing graceful error handling. This directly contradicts the diff's description that Grandine explicitly models a 'vuln_unchecked_sync_committee_bitfield_index' state leading to 'PanicOnOutOfBoundsWrite'. Prysm also has general safeguards against invalid bitfield indices.

### FP-25: execute_layer_relation / process_new_payload_response

- **Guard**: `ElReturnsUnknownPayloadStatus`
- **Original Severity**: MAJOR
- **Description**: When `ElReturnsUnknownPayloadStatus`: Prysm and Teku only `LogExecutionEngineError` (Prysm then transitions to a critical error state, Teku to a failure state). Lighthouse, Grandine, and Lodestar explicitly `TriggerExecutionEngineResync` in addition to logging.
- **Rejection Reason**: Prysm's deviation is REJECTED: external verification confirms that Prysm explicitly calls `s.TriggerExecutionEngineResync()` when an `UNKNOWN_PAYLOAD_STATUS` from the EL leads to an error, directly contradicting the claim that it only logs an error without resyncing. Teku's described deviation is not confirmed by the provided evidence. Lighthouse's non-deviating behavior (triggering resync) is confirmed.

### FP-26: execute_layer_relation / optimistic_sync_handling

- **Guard**: `MaxOptimisticDepthExceeded`
- **Original Severity**: CRITICAL
- **Description**: [CONSENSUS VULN] When `MaxOptimisticDepthExceeded`: Prysm, Grandine, and Lighthouse perform `PenalizeOptimisticChainTooDeep`, `InvalidateBlockAndDescendants`, and `RollbackForkChoiceToLastValid`. Teku has *two* transitions on this guard from `payload_syncing`: one performs `PenalizeOptimisticChainTooDeep` and leads to `idle`, but another (Teku's self-reported vulnerability) takes no actions and leads to `vuln_optimistic_depth_exceeded_no_penalty`. Lodestar only performs `PenalizeOptimisticChainTooDeep` and `LogExecutionEngineError`.
- **Rejection Reason**: Prysm and Lighthouse's non-deviating robust handling (performing penalization, invalidation, and rollback) is confirmed by external verification. However, the specific deviations and vulnerabilities described for Teku (two transitions, one taking no action) and Lodestar (missing invalidation/rollback) are not found or confirmed in the provided code evidence for these clients. Therefore, the core claims of divergence for the deviating clients are not supported by the evidence.

### FP-27: execute_layer_relation / invalid_payload_handling

- **Guard**: `IsNotOptimistic`
- **Original Severity**: CRITICAL
- **Description**: Prysm performs `InvalidateBlockAndDescendants` and `RollbackForkChoiceToLastValid` from `invalid_payload_detected` only if `IsNotOptimistic`. Lighthouse performs these actions unconditionally from `invalid_payload_received`. Grandine, Teku, and Lodestar perform these actions earlier in the `process_new_payload_response` equivalent states.
- **Rejection Reason**: Prysm's deviation is REJECTED: its `HandleInvalidExecutionPayload` does not perform explicit `InvalidateBlockAndDescendants` or `RollbackForkChoiceToLastValid` conditionally on `IsNotOptimistic`. Instead, invalid non-optimistic blocks are simply rejected. Lighthouse's non-deviating behavior (unconditional invalidation/rollback) is confirmed. The behavior of Grandine, Teku, and Lodestar is not confirmed by evidence.

### FP-28: execute_layer_relation / process_forkchoice_update_response

- **Guard**: `PayloadStatusIsAccepted`
- **Original Severity**: MAJOR
- **Description**: On a successful `forkchoiceUpdated` response: Grandine performs both `UpdateExecutionEngineHead` and `UpdateForkChoiceOnBlockImport`. Teku and Lodestar only perform `UpdateExecutionEngineHead`. Prysm and Lighthouse do not have an explicit response state, implying success leads directly back to `idle` after the `CallEngineForkchoiceUpdated` or `SendForkchoiceUpdated` action.
- **Rejection Reason**: Prysm's and Lighthouse's descriptions are REJECTED: external verification confirms both clients *do* have explicit mechanisms to handle successful `forkchoiceUpdated` responses and perform relevant updates (`UpdateExecutionEngineHead` and/or `UpdateForkChoiceOnBlockImport`), contradicting the claim that they return directly to `idle`. The specific behaviors described for Grandine, Teku, and Lodestar (the listed deviating clients) are not confirmed by the provided evidence.

### FP-29: execute_layer_relation / optimistic_depth_exceeded

- **Guard**: `true`
- **Original Severity**: CRITICAL
- **Description**: [CONSENSUS VULN] Lodestar enters the `optimistic_depth_exceeded` state when `MaxOptimisticDepthExceeded`, performing `PenalizeOptimisticChainTooDeep` and `LogExecutionEngineError`. However, this state then transitions to `idle` only with `LogExecutionEngineError` and without `InvalidateBlockAndDescendants` or `RollbackForkChoiceToLastValid`. Compared to other clients, this indicates a less robust handling of an excessively deep optimistic chain.
- **Rejection Reason**: Prysm and Lighthouse's non-deviating robust handling (performing penalization, invalidation, and rollback) is confirmed by external verification. However, the specific deviation and vulnerability described for Lodestar – its lack of `InvalidateBlockAndDescendants` or `RollbackForkChoiceToLastValid` when `MaxOptimisticDepthExceeded` – are not found or confirmed in the provided code evidence for Lodestar. Therefore, the core claim of divergence for the deviating client is not supported by the evidence.
