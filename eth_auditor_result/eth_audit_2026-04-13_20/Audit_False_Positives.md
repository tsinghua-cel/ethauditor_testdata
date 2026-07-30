# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-04-13T20:32:54.853753+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (22)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / find_peer

- **Guard**: `SyncIsStalled`
- **Original Severity**: CRITICAL
- **Description**: When sync stalls, Lighthouse only resets sync progress and range sync, then re-enters `error_handling_stalled` (which loops back to `find_peer`). In contrast, Prysm, Lodestar, and Grandine (indirectly) include actions like reporting errors or decreasing peer scores, and Prysm and Lodestar also restart the entire initial sync process, indicating a more aggressive recovery strategy.
- **Rejection Reason**: Lighthouse's evidence confirms it resets sync progress but lacks aggressive recovery actions like peer penalization or full sync restart. However, the evidence for Grandine, Lodestar, and Prysm (listed as non-deviating) also shows 'ABSENT' for these aggressive recovery actions. Teku shows partial evidence for peer penalization. Therefore, the diff's premise that other clients universally employ a more aggressive recovery strategy is largely unsubstantiated, making the claimed deviation of Lighthouse not genuinely confirmed against a consistent baseline.

### FP-2: initial_sync / importing_batch

- **Guard**: `IsBlockInvalid`
- **Original Severity**: CRITICAL
- **Description**: When the Execution Layer reports an invalid payload status, Lighthouse treats this as a general `IsBlockInvalid` event, leading to `InvalidateBlock`, `MarkRangeSyncRequestFailed`, `PenalizePeer`, and `InitiateUnknownBlockParentLookup`. In contrast, Prysm and Lodestar explicitly `HandleInvalidPayloadStatus` and `InvalidateDescendants`, while Teku `RevertOptimisticBlock` and `MarkChainUnviable`. Lighthouse's approach might not immediately propagate the invalidity to descendant blocks in the same explicit manner as others, potentially processing more invalid blocks before a full reorg.
- **Rejection Reason**: Lighthouse's evidence is inconclusive regarding its specific handling of invalid EL payloads and the absence of explicit descendant invalidation. Critically, the evidence for Prysm, Lodestar, and Teku (all listed as non-deviating and performing explicit invalidation) also shows 'ABSENT' for the described actions like `HandleInvalidPayloadStatus`, `InvalidateDescendants`, or `RevertOptimisticBlock`. Only Grandine shows some supporting evidence. Thus, the diff's premise that other clients explicitly invalidate descendants is largely unconfirmed, making Lighthouse's deviation unclear.

### FP-3: initial_sync / post_batch_processing

- **Guard**: `IsBackfillNeeded`
- **Original Severity**: MAJOR
- **Description**: Lighthouse and Grandine implement a separate, explicit backfill phase to fetch older historical blocks if `IsBackfillNeeded` (Lighthouse) or `BackfillNeedsStarting` (Grandine) after the main range sync completes. Prysm, Teku, and Lodestar do not describe a distinct backfill phase within their `initial_sync` workflow, implying their primary range/initial sync mechanism is responsible for fetching all necessary historical data from the start.
- **Rejection Reason**: The diff claims Lighthouse and Grandine have a separate backfill phase, while Prysm, Teku, and Lodestar do not. Lighthouse's evidence confirms it has a backfill phase. However, Grandine's evidence indicates 'ABSENT' for a backfill phase (contradicting the diff), and Prysm's evidence indicates 'PRESENT' for a backfill phase (also contradicting the diff). Lodestar and Teku's evidence aligns with the diff. Due to the misclassification of Grandine and Prysm, the overall premise of which clients deviate is inconsistent with the evidence.

### FP-4: initial_sync / importing_batch

- **Guard**: `ExecutionClientDisconnected`
- **Original Severity**: MAJOR
- **Description**: When the Execution Client disconnects during block import, Lighthouse invalidates the block, marks the request failed, and penalizes the peer, but does not explicitly initiate a reconnection attempt within this workflow. Prysm and Lodestar, however, either transition to a dedicated EL reconnection state (Prysm) or explicitly call `AttemptExecutionEngineReconnect` (Lodestar). This suggests Lighthouse might not actively try to restore the EL connection in this specific path, potentially leading to prolonged sync stalls if the EL client is recoverable.
- **Rejection Reason**: Lighthouse's evidence is inconclusive for its specific actions upon EL client disconnection and the absence of reconnection attempts. However, the evidence for Grandine, Lodestar, Prysm, and Teku (all listed as non-deviating and described as attempting reconnection) also shows 'ABSENT' for explicit EL reconnection logic within this workflow. Since the premise that other clients actively attempt to reconnect is not supported by the evidence, the claimed deviation of Lighthouse cannot be confirmed.

### FP-5: regular_sync / block_initial_validation

- **Guard**: `TRUE`
- **Original Severity**: MAJOR
- **Description**: Lighthouse explicitly flags blocks as optimistic ('SetBlockOptimistic') and tracks progress ('TrackOptimisticSyncProgress') at the initial validation stage, *before* parent lookup or full processing. Other clients do not have this explicit optimistic handling at this early stage or integrate it differently later.
- **Rejection Reason**: Grandine and Prysm evidence shows explicit optimistic block handling at an early stage, contradicting the diff's claim that 'Other clients do not have this explicit optimistic handling at this early stage'. While Lighthouse does exhibit the described behavior, it is not unique in this regard.

### FP-6: regular_sync / block_import

- **Guard**: `BlockImportResultIsFailedWeakSubjectivity`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse explicitly has a transition guard 'BlockImportResultIsFailedWeakSubjectivity' that leads to 'NotifyWeakSubjectivityViolation' and 'HaltNodeOnCriticalError'. Teku also checks 'BlockImportResultIsFailed' which could cover this, but doesn't explicitly halt. Other clients don't explicitly mention handling weak subjectivity failures at this stage of block import.
- **Rejection Reason**: Lighthouse's own evidence does not confirm the explicit weak subjectivity failure handling and node halting as described. Furthermore, Prysm's evidence clearly shows similar logic (e.g., VerifyWeakSubjectivity leading to client exit on critical error), contradicting the implication that other clients lack this critical safety measure.

### FP-7: regular_sync / fork_choice_update

- **Guard**: `OptimisticHeadIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: Prysm explicitly checks for 'OptimisticHeadIsInvalid' in its 'fork_choice_update' state, which leads to 'HaltOptimisticSync', 'RevertOptimisticBlock', 'InvalidateBlockAndDescendants', and 'ReportCLInvalidBlockToEL'. Other clients handle optimistic blocks but do not feature this explicit, immediate response to an invalid optimistic head in their fork choice update logic.
- **Rejection Reason**: While Prysm's evidence confirms its explicit handling of OptimisticHeadIsInvalid via SetOptimisticToInvalid, Lighthouse and Grandine also demonstrate explicit mechanisms to detect and react to invalid optimistic heads within their fork choice update logic (e.g., is_optimistic_or_invalid_head in Lighthouse, is_poisoned() and payload status updates in Grandine). This contradicts the diff's assertion that 'Other clients... do not feature this explicit, immediate response'.

### FP-8: checkpoint_sync / checkpoint_sync.fetching_checkpoint_data

- **Guard**: `TRUE`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse explicitly attempts to 'FallbackToNextCheckpointSource' upon any fetch failure before reaching the 'MaxCheckpointRetriesReached' threshold, whereas other clients primarily 'RetryCheckpointFetch' from the same source or select a new peer implicitly.
- **Rejection Reason**: The evidence for Lighthouse explicitly states ABSENT for the described fallback mechanism, indicating that Lighthouse does not exhibit this behavior. Other clients also show ABSENT, contradicting the diff's premise.

### FP-9: checkpoint_sync / checkpoint_sync.fetching_peer_checkpoint

- **Guard**: `CheckpointSyncPeerIsUnresponsive OR CheckpointSyncPeerHasNoBlocks OR CheckpointFetchFailed`
- **Original Severity**: MAJOR
- **Description**: Teku explicitly penalizes peers ('PenalizePeerCheckpointSync') that are unresponsive or do not provide blocks during checkpoint fetching. Other clients handle peer unresponsiveness or bad data through general retry mechanisms or by selecting a new peer, but not always with an explicit penalization action at this specific point.
- **Rejection Reason**: The evidence for Teku explicitly states ABSENT for the described peer penalization logic, indicating that Teku does not exhibit this behavior.

### FP-10: checkpoint_sync / checkpoint_sync.forward_sync

- **Guard**: `RangeSyncIsStalled`
- **Original Severity**: MAJOR
- **Description**: Grandine transitions directly to the 'failed' state when 'RangeSyncIsStalled', performing 'FailSyncAndReset' and 'StopActiveRangeSync'. Other clients (Prysm, Lighthouse, Teku, Lodestar) attempt to reset, retry, or enter a dedicated error handling/retry state first.
- **Rejection Reason**: The evidence for Grandine explicitly states ABSENT for the described direct transition to a 'failed' state upon `RangeSyncIsStalled`. This contradicts the diff's claim about Grandine's behavior.

### FP-11: checkpoint_sync / checkpoint_sync.forward_sync_requesting

- **Guard**: `IsRangeSyncRequestTimedOut`
- **Original Severity**: MAJOR
- **Description**: Lodestar explicitly penalizes peers ('PenalizeRangeSyncPeer') for specific range sync failures like request timeouts, empty responses, or invalid block batches, and discards invalid batches. While other clients might have implicit scoring, Lodestar's explicit actions are more fine-grained and immediate.
- **Rejection Reason**: The evidence for Lodestar explicitly states ABSENT for the described explicit peer penalization for range sync failures. This contradicts the diff's claim about Lodestar's behavior.

### FP-12: checkpoint_sync / checkpoint_sync.handling_forward_sync_error

- **Guard**: `IsRangeSyncRetryLimitExceeded`
- **Original Severity**: MAJOR
- **Description**: Lighthouse abandons checkpoint sync and transitions to 'regular_sync.head_sync' if the range sync retry limit is exceeded. Other clients either retry checkpoint fetching or transition to a 'failed' state.
- **Rejection Reason**: The evidence for Lighthouse explicitly states ABSENT for the described transition to 'regular_sync.head_sync' upon exceeding the range sync retry limit. This contradicts the diff's claim about Lighthouse's behavior.

### FP-13: checkpoint_sync / checkpoint_sync.failed

- **Guard**: `TRUE`
- **Original Severity**: MAJOR
- **Description**: Lighthouse transitions to 'initial_sync.initialize' upon failure of checkpoint sync, implying an attempt to restart a general initial sync. Other clients (Prysm, Grandine, Lodestar) mark the checkpoint sync as a terminal failure, or Teku returns to a main loop ('null').
- **Rejection Reason**: The evidence for Lighthouse explicitly states ABSENT for the described transition to 'initial_sync.initialize' upon checkpoint sync failure. This contradicts the diff's claim about Lighthouse's behavior.

### FP-14: attestation_generate / requesting_attestation_data

- **Guard**: `AttestationIsTooOld`
- **Original Severity**: MAJOR
- **Description**: Grandine (in `requesting_attestation_data`) explicitly checks if the fetched attestation data is 'AttestationIsTooOld' immediately after requesting it. Prysm performs a similar check ('AttestationIsFromPastEpoch') in a later state (`checking_attestation_timeliness`). Lighthouse, Teku, and Lodestar do not have an explicit early timeliness check at this stage.
- **Rejection Reason**: Lodestar's evidence clearly shows explicit early checks for attestations being 'too old' when added to pools, directly contradicting the diff's claim that Lodestar lacks this feature. While Lighthouse and Teku's evidence supports their deviation, the false positive for Lodestar means the overall claim of the diff is incorrect for a listed deviating client. Additionally, Grandine's evidence contradicts the diff's premise for Grandine itself, further weakening the diff's accuracy.

### FP-15: attestation_generate / checking_slashing_protection

- **Guard**: `IsAttestationSlashingSafe`
- **Original Severity**: CRITICAL
- **Description**: Prysm and Teku use `CheckAndInsertAttestationSlashingProtection` when an attestation is safe, implying recording it for slashing protection. Lighthouse uses `CheckSlashingProtectionForAttestation` followed by an explicit `RecordAttestationForSlashingProtection`. Grandine and Lodestar use `CheckSlashingProtectionForAttestation` but do not explicitly show an 'insert' or 'record' action on the safe path in their LSGs.
- **Rejection Reason**: Lodestar's evidence clearly demonstrates an explicit 'insert' or 'record' action for slashing protection attestations, directly contradicting the diff's claim that Lodestar lacks this on the safe path. While Grandine's evidence supports its deviation, the false positive for Lodestar means the overall claim of the diff is incorrect for a listed deviating client, especially given the CRITICAL severity.

### FP-16: block_generate / prepare_proposal

- **Guard**: `ForkchoiceUpdateIsValid`
- **Original Severity**: MAJOR
- **Description**: Prysm uses 'ForkchoiceUpdateIsValid' as a direct guard to proceed from 'prepare_proposal' to 'determine_payload_source', failing the duty if invalid. Other clients (Lighthouse, Grandine, Teku, Lodestar) handle the EL forkchoice update status in a subsequent state or as an error path for payload retrieval, implying that an initial invalid status might be transient or handled with retry logic before a hard failure.
- **Rejection Reason**: The diff claims Prysm deviates by using 'ForkchoiceUpdateIsValid' as a direct guard. However, the evidence for Prysm explicitly states this guard is 'ABSENT', indicating the claimed feature does not exist in Prysm. Evidence for other clients confirms they also do not have this explicit guard.

### FP-17: block_generate / submitting_to_builder

- **Guard**: `TRUE`
- **Original Severity**: MAJOR
- **Description**: Grandine has a dedicated state 'submitting_to_builder' to handle the submission of a blinded block to the builder relay, with specific failure handling for 'BuilderRelayRequestFailed'. Other clients appear to bundle this action within their 'publish_block' state or implicitly handle it.
- **Rejection Reason**: The diff claims Grandine deviates by having a dedicated 'submitting_to_builder' state. However, the evidence for Grandine explicitly states that no such dedicated workflow state or specific failure handling as described is present, indicating the claimed feature does not exist in Grandine. Evidence for other clients confirms they also do not have this explicit state.

### FP-18: block_generate / duty_completed

- **Guard**: `Terminal state`
- **Original Severity**: MAJOR
- **Description**: Grandine's 'duty_completed' and 'duty_missed' states are explicitly terminal, meaning the workflow ends after a single duty. Other clients (Prysm, Lighthouse, Teku, Lodestar) loop back from their completion states ('idle', 'complete_duty', 'completing_duty') to await the next proposer duty, implying a continuous cycle within the same workflow instance.
- **Rejection Reason**: The diff claims Grandine deviates by having explicitly terminal 'duty_completed' and 'duty_missed' states. However, the evidence for Grandine is irrelevant to workflow states, and thus does not support this claim. Evidence for other clients consistently describes them as having looping workflows, implying the absence of terminal states, which would contradict Grandine having them as a unique deviation.

### FP-19: execute_layer_relation / awaiting_new_payload_status

- **Guard**: `ExecutionPayloadStatusIsAccepted`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse explicitly handles the 'ExecutionPayloadStatusIsAccepted' response from the EL, transitioning to 'handling_valid_new_payload'. Other clients (Prysm, Grandine, Teku, Lodestar) do not list this specific status, potentially treating it implicitly as 'IsValid' or 'IsSyncing'.
- **Rejection Reason**: Evidence for Lodestar explicitly shows ExecutionPayloadStatus.ACCEPTED being recognized and mapped, directly contradicting the claim that Lodestar does not list this specific status. While Prysm, Grandine, and Teku's evidence supports the diff, the inaccuracy regarding Lodestar makes the overall diff statement incorrect.

### FP-20: execute_layer_relation / invalidating_blocks

- **Guard**: `InvalidPayloadHasNoLatestValidHash`
- **Original Severity**: CRITICAL
- **Description**: Grandine halts the node on a critical error ('HaltNodeOnCriticalError') if, after invalidating blocks due to an invalid payload, it cannot find a 'LatestValidHash'. Other clients handle invalid payloads by rolling back or exiting optimistic sync, but do not explicitly halt the node for this specific condition.
- **Rejection Reason**: Evidence for Grandine explicitly states that `HaltNodeOnCriticalError` or specific logic for `InvalidPayloadHasNoLatestValidHash` leading to a node halt is *not* present, directly contradicting the diff's description for Grandine.

### FP-21: execute_layer_relation / processing_fcu_response

- **Guard**: `FcuHasPayloadId AND IsProposerForSlot`
- **Original Severity**: MAJOR
- **Description**: Prysm explicitly differentiates between proposers and non-proposers when handling a 'forkchoiceUpdated' response with a payload ID. It caches the payload ID and notifies attributes only for proposers, transitioning to 'awaiting_get_payload_trigger'. If not a proposer, it only caches the payload ID and returns to 'el_ready'. Other clients handle payload ID caching implicitly or with less granular proposer-specific logic in their FCU response processing.
- **Rejection Reason**: Evidence for Teku shows granular proposer-specific logic when processing forkchoice updates, directly contradicting the diff's assertion that Teku has less granular logic compared to Prysm. While Prysm's behavior is confirmed, the inaccuracy regarding Teku makes the overall diff statement incorrect.

### FP-22: execute_layer_relation / requesting_builder_payload

- **Guard**: `BuilderApiRequestTimedOut`
- **Original Severity**: MAJOR
- **Description**: Lighthouse implements a comprehensive builder bid fallback mechanism, requesting a local payload if the builder bid is unavailable (timeout/failure), invalid (signature/expired), or less profitable than a locally built payload. Prysm and Teku primarily focus on local payload requests and do not explicitly show this detailed builder bid comparison and fallback logic in their LSGs. Grandine does not appear to have a builder flow in this workflow.
- **Rejection Reason**: Evidence for Grandine clearly demonstrates the presence of a builder flow, directly contradicting the diff's assertion that Grandine does not have one. While Lighthouse's comprehensive fallback is confirmed and other clients (Prysm, Teku, Lodestar) show less comprehensive fallback as described, the inaccuracy regarding Grandine makes the overall diff statement incorrect.
