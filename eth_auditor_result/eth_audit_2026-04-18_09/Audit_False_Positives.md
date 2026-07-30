# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-04-18T09:16:10.596150+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (20)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / vuln_skipped_bls_verification

- **Guard**: `MissingBLSVerification`
- **Original Severity**: CRITICAL
- **Description**: Prysm's LSG explicitly models a vulnerability where 'MissingBLSVerification' leads to 'BypassValidation'. This indicates a scenario where BLS signature verification might be skipped.
- **Rejection Reason**: The provided evidence for Prysm explicitly states that there is no code demonstrating the explicit modeling of `MissingBLSVerification` leading to `BypassValidation`, directly contradicting the diff's claim about Prysm's LSG.

### FP-2: initial_sync / vuln_late_finalized_reorg

- **Guard**: `ReorgDepthExceedsLimit`
- **Original Severity**: CRITICAL
- **Description**: Prysm's LSG includes 'vuln_late_finalized_reorg' where 'ReorgDepthExceedsLimit' leads to 'RevertToInvalidChain'. This indicates a scenario where a deep reorg results in reverting to a chain explicitly labeled as 'invalid'.
- **Rejection Reason**: The provided evidence for Prysm explicitly states that there is no code demonstrating the explicit modeling of `vuln_late_finalized_reorg` or `ReorgDepthExceedsLimit` leading to `RevertToInvalidChain`, directly contradicting the diff's claim about Prysm's LSG.

### FP-3: initial_sync / vuln_prolonged_optimistic_sync

- **Guard**: `OptimisticSyncDepthExceedsLimit`
- **Original Severity**: CRITICAL
- **Description**: Teku's LSG describes 'vuln_prolonged_optimistic_sync' where 'OptimisticSyncDepthExceedsLimit' leads to 'ExitOptimisticSync' and 'HaltNodeOnCriticalError'. This explicitly models a critical failure mode for optimistic sync.
- **Rejection Reason**: The provided evidence for Teku explicitly states that there is no code demonstrating the explicit modeling or handling of `OptimisticSyncDepthExceedsLimit` leading to `ExitOptimisticSync` and `HaltNodeOnCriticalError`, directly contradicting the diff's claim about Teku's LSG.

### FP-4: checkpoint_sync / forward_sync.requesting_blocks

- **Guard**: `InfinitePeerRetryLoop`
- **Original Severity**: CRITICAL
- **Description**: Grandine explicitly models a vulnerability `(InfinitePeerRetryLoop) [StallNodeProcessing] -> checkpoint_sync.vuln_stalled_sync` in both forward and backfill sync phases. This indicates a potential for the client to get stuck in an endless retry loop with peers, leading to a DoS. Other clients implement retry limits or peer penalization but do not explicitly model this as a terminal stalled state.
- **Rejection Reason**: The diff claims Grandine 'explicitly models' an `InfinitePeerRetryLoop` vulnerability. However, the provided code evidence for Grandine offers no insight into peer-to-peer block requesting, retry mechanisms, or explicit modeling of this vulnerability as a terminal stalled state. Therefore, the claim of Grandine modeling this specific vulnerability is not supported by the evidence.

### FP-5: checkpoint_sync / initializing_anchor_forkchoice

- **Guard**: `RaceConditionOnAnchorInit`
- **Original Severity**: CRITICAL
- **Description**: Grandine models two specific vulnerabilities: `(RaceConditionOnAnchorInit) [CorruptForkChoiceState] -> checkpoint_sync.vuln_state_corruption` and `(IncompleteAnchorPersistence) [CorruptAnchorDatabase] -> checkpoint_sync.vuln_state_corruption`. These describe scenarios where race conditions or incomplete persistence lead to critical state or database corruption. Other clients do not explicitly model these failure modes as vulnerabilities.
- **Rejection Reason**: The diff claims Grandine 'models' specific vulnerabilities related to race conditions or incomplete persistence during anchor initialization. However, the provided code evidence for Grandine does not offer explicit evidence (e.g., dedicated error handling or states) of Grandine modeling these vulnerabilities. Therefore, the claim of Grandine modeling these specific vulnerabilities is not supported by the evidence.

### FP-6: checkpoint_sync / verifying_checkpoint

- **Guard**: `SlotProcessingExceptionOrEpochProcessingException`
- **Original Severity**: CRITICAL
- **Description**: Teku models a vulnerability `(SlotProcessingExceptionOrEpochProcessingException) [ExitClient] -> checkpoint_sync.vuln_crash_on_ws_exception`, where an exception during weak subjectivity or epoch processing causes the client to exit. Other clients do not explicitly model this crash behavior as a dedicated vulnerability.
- **Rejection Reason**: The diff states Teku 'models' a vulnerability where exceptions during weak subjectivity or epoch processing cause a client exit. However, the provided code evidence for Teku shows no explicit `try-catch` blocks that trigger a client exit (e.g., `System.exit()`) upon catching `SlotProcessingExceptionOrEpochProcessingException` as a dedicated vulnerability transition. Therefore, the claim of Teku explicitly modeling this crash behavior is not supported by the evidence.

### FP-7: checkpoint_sync / backfill_downloading

- **Guard**: `AwaitingBlobSidecarsForRange`
- **Original Severity**: MAJOR
- **Description**: Lodestar explicitly includes `AwaitingBlobSidecarsForRange` with `RequestBlobSidecarsByRangeForBatch` during `backfill_downloading`, and `DataAvailabilityBoundaryReached` with `SkipBlobDownloadBeyondDABoundary` in `backfill_requesting` and `check_backfill_progress`. Lighthouse also requests `BlobSidecarsByRangeForBatch`. This indicates a more explicit and possibly robust handling of Deneb-related blob sidecars and data availability during backfill compared to Prysm, Grandine, and Teku, which don't explicitly model these details in their backfill states.
- **Rejection Reason**: The claim that Prysm, Grandine, and Teku 'don't explicitly model these details in their backfill states' is largely contradicted. Grandine explicitly manages BlobSidecar data. Prysm has comprehensive support for Deneb blob sidecars, with functionality present but integrated differently. Teku also has mechanisms for handling blob sidecars. The core functionality and robustness for Deneb-related blob sidecars are present across these clients, even if state machine transitions are named or structured differently than in Lodestar/Lighthouse.

### FP-8: attestation_generate / vuln_crash_after_sign

- **Guard**: `SlashingProtectionWriteFailed`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse has a `vuln_crash_after_sign` state triggered by `SlashingProtectionWriteFailed` after signing, with the explicit action `CrashDuringPersistence`. This models a scenario where an attestation is signed but the slashing protection record fails to persist before publication.
- **Rejection Reason**: Lighthouse's evidence explicitly states the absence of the vuln_crash_after_sign state and CrashDuringPersistence action, contradicting the diff's claim about its explicit vulnerability modeling for this scenario.

### FP-9: attestation_generate / recording_slashing_protection

- **Guard**: `SlashingProtectionDbWriteIncomplete`
- **Original Severity**: CRITICAL
- **Description**: In Teku, if `SlashingProtectionDbWriteIncomplete` is true in the `recording_slashing_protection` state, it transitions to `vuln_slashing_protection_crash_risk` with action `LogSlashingRisk`. This indicates a potential ToCToU vulnerability where the attestation is signed, but the slashing protection record fails to persist completely.
- **Rejection Reason**: Teku's evidence explicitly states the absence of the SlashingProtectionDbWriteIncomplete guard, recording_slashing_protection state, vuln_slashing_protection_crash_risk transition, and LogSlashingRisk action, directly contradicting the diff's claim about its explicit vulnerability modeling for this scenario.

### FP-10: attestation_generate / signing_and_persisting

- **Guard**: `CrashAfterSignBeforePersistence`
- **Original Severity**: CRITICAL
- **Description**: Grandine explicitly models a `CrashAfterSignBeforePersistence` guard in the `signing_and_persisting` state, leading to a `DoubleSignAttestation` action and transitioning to `vuln_crash_after_sign`. This highlights a direct consequence of a ToCToU vulnerability.
- **Rejection Reason**: Grandine's evidence explicitly states the absence of the CrashAfterSignBeforePersistence guard, signing_and_persisting state, DoubleSignAttestation action, and vuln_crash_after_sign transition, directly contradicting the diff's claim about its explicit vulnerability modeling for this scenario.

### FP-11: attestation_generate / publish

- **Guard**: `AttestationPublishingWindowOpen`
- **Original Severity**: MAJOR
- **Description**: Lodestar explicitly `UnsubscribeFromAttestationSubnet` after publishing the attestation. Other clients do not explicitly unsubscribe in this workflow, implying they either remain subscribed or handle unsubscription in a different part of the system (e.g., duty management loop).
- **Rejection Reason**: Lodestar's evidence explicitly states the absence of UnsubscribeFromAttestationSubnet after attestation publication, contradicting the diff's claim about this behavior in Lodestar.

### FP-12: block_generate / sign_block

- **Guard**: `TocTouValidationGap`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse explicitly models a 'TocTouValidationGap' vulnerability during block signing, leading to 'ExploitConcurrentSigning' and 'TriggerDoubleProposal'. This indicates a potential window where concurrent signing could lead to a double proposal.
- **Rejection Reason**: Lighthouse's sub-agent explicitly states that none of the provided code snippets contain references to the 'TocTouValidationGap' vulnerability or related explicit modeling states, directly contradicting the diff's claim that Lighthouse *explicitly models* this vulnerability. While an underlying ToCToU risk might still exist, the diff's specific assertion about explicit modeling is disproven.

### FP-13: block_generate / check_slashing_protection

- **Guard**: `NOT IsBlockSlashingProtected`
- **Original Severity**: CRITICAL
- **Description**: Grandine explicitly models a 'vuln_slashing_db_unavailable' state, triggered when 'NOT IsBlockSlashingProtected' is true, which then proceeds to 'sign_block'. This implies that if the slashing protection database is unavailable or fails, Grandine might still sign the block, potentially exposing the validator to slashing.
- **Rejection Reason**: Grandine's sub-agent explicitly states that the provided code snippets do not show the 'NOT IsBlockSlashingProtected' guard, the 'vuln_slashing_db_unavailable' state, or the specific conditional flow described, directly contradicting the diff's claim that Grandine *explicitly models* this vulnerability.

### FP-14: block_generate / preparing_payload_attributes

- **Guard**: `IsBuilderApiEnabled`
- **Original Severity**: MAJOR
- **Description**: Lodestar explicitly sends 'SendProposerPreparation' when the builder API is enabled. Other clients (Prysm, Lighthouse, Grandine, Teku) do not show this explicit action in their LSGs before requesting the builder bid.
- **Rejection Reason**: Lodestar's sub-agent explicitly states that none of the provided code snippets show a call to 'SendProposerPreparation' or an equivalent action, directly contradicting the diff's claim that Lodestar performs this action.

### FP-15: execute_layer_relation / exec_layer.sending_new_payload

- **Guard**: `(HasExecutionPayload AND IsExecutionPayloadValidForBlock AND IsDenebActive)`
- **Original Severity**: CRITICAL
- **Description**: Teku explicitly checks 'IsDenebActive' and uses 'SendNewPayloadV3WithBlobs' for Deneb blocks when sending a new payload. Prysm, Grandine, Lighthouse, and Lodestar do not show an explicit 'IsDenebActive' guard or a specific 'SendNewPayloadWithBlobs' action at this workflow level for new payload submission, suggesting they might handle Deneb-specific logic implicitly or within their generic 'SendNewPayload' action.
- **Rejection Reason**: Teku's explicit `IsDenebActive` guard and `SendNewPayloadV3WithBlobs` action, which form its deviation, are not confirmed by the provided evidence (Teku finding = ABSENT). Furthermore, Lodestar's evidence shows it also explicitly handles Deneb payload submission, contradicting the diff's grouping of Lodestar with clients that handle it implicitly.

### FP-16: execute_layer_relation / exec_layer.sending_new_payload

- **Guard**: `DenebIsActive`
- **Original Severity**: CRITICAL
- **Description**: Lodestar explicitly enters a 'vuln_missing_deneb_versioned_hashes' state when 'DenebIsActive' during 'sending_new_payload', performing 'HandleExecutionPayloadFailure'. This indicates a potential missing pre-validation or handling of Deneb versioned hashes before sending the payload to the EL. Other clients either explicitly handle Deneb (Teku) or implicitly assume the payload is correctly formed (Prysm, Grandine, Lighthouse).
- **Rejection Reason**: Lodestar's own evidence explicitly states that the described 'vuln_missing_deneb_versioned_hashes' state or similar dedicated error handling for missing Deneb versioned hashes is ABSENT in its codebase, directly contradicting the diff's claim.

### FP-17: execute_layer_relation / exec_layer.handling_new_payload_response

- **Guard**: `IsPayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Description**: For 'IsPayloadStatusInvalid', Teku performs 'InvalidateBlock' (invalidates a single block). In contrast, Prysm, Lighthouse, Grandine, and Lodestar (for both 'Invalid' and 'InvalidBlockHash') consistently perform 'InvalidateBlockAndDescendants' and 'RollbackForkChoiceHead'. Teku's 'InvalidateBlockAndDescendants' is only triggered for 'IsPayloadStatusInvalidBlockHash'. This suggests a narrower invalidation scope for a generic 'INVALID' status in Teku compared to other clients.
- **Rejection Reason**: The core of Teku's deviation - its narrower invalidation scope for a generic 'INVALID' payload status compared to 'INVALID_BLOCK_HASH' - is not confirmed by the provided code evidence (Teku finding = ABSENT). The snippets do not contain the specific conditional logic described.

### FP-18: execute_layer_relation / exec_layer.el_syncing

- **Guard**: `IsPayloadStatusInvalid OR IsPayloadStatusInvalidBlockHash`
- **Original Severity**: CRITICAL
- **Description**: Lodestar transitions to a 'vuln_el_reports_invalid_while_syncing' state if the EL reports an 'INVALID' or 'INVALID_BLOCK_HASH' payload status while it is still syncing. This indicates a potential issue where an EL client might provide incorrect status during sync, which could be mishandled. Other clients either directly handle these invalid statuses or don't explicitly model this interaction during optimistic sync as a distinct vulnerability.
- **Rejection Reason**: Lodestar's own evidence explicitly states that the described 'vuln_el_reports_invalid_while_syncing' state or specific handling for invalid payload statuses during syncing is ABSENT, directly contradicting the diff's claim.

### FP-19: execute_layer_relation / exec_layer.optimistic_syncing

- **Guard**: `OptimisticHeadIsUnsafe`
- **Original Severity**: CRITICAL
- **Description**: Teku has a specific 'vuln_optimistic_head_safety' state that leads to 'HaltNodeOnCriticalError' when 'OptimisticHeadIsUnsafe'. While Teku's 'optimistic_syncing' state also handles 'OptimisticHeadIsUnsafe' by halting and exiting optimistic sync, this dedicated 'vuln_' state implies a more severe, unrecoverable scenario for this condition. Other clients do not have this explicit vulnerability state with a critical halt.
- **Rejection Reason**: Teku's own evidence explicitly states that the specific 'vuln_optimistic_head_safety' state and the direct 'HaltNodeOnCriticalError' triggered by `OptimisticHeadIsUnsafe`, which constitute its described deviation, are ABSENT in the provided snippets, directly contradicting the diff's claim.

### FP-20: execute_layer_relation / exec_layer.attempt_el_reconnect

- **Guard**: `ExecutionEngineFailureThresholdReached`
- **Original Severity**: CRITICAL
- **Description**: Grandine explicitly models a 'vuln_unbounded_el_retries' state which leads to a terminal 'halt_on_el_unreachable' if 'ExecutionEngineFailureThresholdReached' during reconnection attempts. This highlights a specific concern about uncontrolled reconnection loops and aims to prevent resource exhaustion or persistent unavailability. Other clients also handle 'ExecutionEngineFailureThresholdReached' (Teku, Lodestar) or similar conditions (Prysm) but do not explicitly model an 'unbounded retries' vulnerability state or lead directly to a terminal halt in all cases.
- **Rejection Reason**: Grandine's own evidence explicitly states that the specific 'vuln_unbounded_el_retries' state and terminal 'halt_on_el_unreachable', which constitute its described deviation, are ABSENT in the provided snippets, directly contradicting the diff's claim.
