# EthAuditor — Unverified Leads (Needs Manual Review)

**Generated at**: 2026-07-26T18:59:45.579323+00:00

These B-class diffs could **not** be verified against source code during Phase 3. Unlike the false-positives file, these are **not** proven wrong — the evidence gate simply could not resolve concrete code evidence to confirm or refute them. Treat them as candidate leads requiring manual investigation, **not** as audit conclusions.

## Unverified Diffs (1192)

### U-1: initial_sync / validation

- **Guard**: `BlsSignatureInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku, lighthouse
- **Description**: On invalid BLS signatures, peer penalization diverges significantly: Teku immediately disconnects the peer ('downscorePeer, disconnectPeer'), Prysm conditionally bans after repeated offenses ('downscorePeer, banPeerIfRepeated, discardBatch'), Lighthouse only downscores ('DownscorePeer'), Grandine downscores and rejects batch ('DownscorePeer, RejectBatch'), and Lodestar downscores and rejects batch ('DownscorePeer, RejectBatch'). Teku's immediate disconnection is the harshest one-strike penalty, while Lighthouse's DownscorePeer-only approach is the most lenient.
- **Why unverified**: All five sub-agents (grandine, lighthouse, lodestar, prysm, teku) returned ABSENT with no code evidence for the BlsSignatureInvalid guard. The diff claims divergent peer penalization on invalid BLS signatures across clients (Teku disconnects, Lighthouse only downscores, etc.), but none of these behaviors could be verified against actual source code. No evidence ids exist to cite. Per the burden-of-proof rule, absence of evidence is not confirmation.

### U-2: initial_sync / validation

- **Guard**: `StateTransitionError`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse, grandine
- **Description**: On state transition errors, clients route to fundamentally different recovery states: Prysm returns to fetching_blocks (retry with new peer), Lighthouse routes to 'stalled' (enter stall backoff), Grandine routes to 'handle_validation_error' (checks EL status before deciding), Teku returns to selecting_peers (re-select peers from scratch), and Lodestar routes to 'peer_penalty' (evaluate peer score for potential ban). Lighthouse's stall-backoff and Grandine's EL-status-check represent significantly different recovery strategies from the majority's peer-retry approach.
- **Why unverified**: All five sub-agents returned ABSENT with no code evidence for the StateTransitionError guard. The diff claims clients route to fundamentally different recovery states (Prysm to fetching_blocks, Lighthouse to stalled, Grandine to handle_validation_error, Teku to selecting_peers, Lodestar to peer_penalty), but none of these routing paths could be verified from source code. No evidence ids exist to cite.

### U-3: initial_sync / epoch_boundary_processing

- **Guard**: `isEpochBoundarySlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse, teku
- **Description**: Epoch boundary processing during sync differs: Prysm explicitly processes epoch boundaries during validation ('isEpochBoundarySlot' → 'processEpochBoundary, verifyCheckpoint' → epoch_boundary_processing state), and Lodestar explicitly checks ('SlotPercSlotsPerEpochEq0 && EpochProcessingRequired' → 'ProcessEpoch, UpdateShufflingCache' → epoch_boundary_check state). Lighthouse, Grandine, and Teku do not model a distinct epoch-boundary processing state or guard during initial sync. Grandine has 'epochBoundaryReached' in apply_batch but only calls 'processEpochBoundary' as an action without a distinct boundary state or checkpoint verification. This means Prysm and Lodestar perform explicit checkpoint verification at epoch boundaries during sync, while others do not explicitly model this step.
- **Why unverified**: All five sub-agents returned ABSENT with no code evidence for the isEpochBoundarySlot guard or epoch boundary processing during sync. The diff claims Prysm and Lodestar perform explicit checkpoint verification at epoch boundaries while Lighthouse, Grandine, and Teku do not, but no code was retrieved to confirm any client's epoch boundary handling during initial sync. No evidence ids exist to cite.

### U-4: initial_sync / import

- **Guard**: `OptimisticDepthExceeded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine, teku, lodestar
- **Description**: When optimistic import depth is exceeded, clients take divergent actions: Prysm rewinds fork choice ('rewindForkChoice' → fetching_blocks), Lighthouse transitions to a dedicated 'optimistic_blocked' state where it waits for EL to become available, Teku treats it as a reorg ('handleReorg, recomputeSyncRange' → reorg_detected), and Lodestar pauses sync ('PauseSync' → stalled). Grandine does not model optimistic depth exceeded at all. This means Prysm rewinds and re-fetches, Lighthouse waits for EL recovery, Teku triggers full reorg handling, and Lodestar stalls — four fundamentally different recovery strategies.
- **Why unverified**: All five sub-agents returned ABSENT with no code evidence for the OptimisticDepthExceeded guard. The diff claims four fundamentally different recovery strategies (Prysm rewinds, Lighthouse waits, Teku reorgs, Lodestar stalls) and Grandine lacks handling entirely, but none of these behaviors could be verified from source code. No evidence ids exist to cite.

### U-5: initial_sync / import

- **Guard**: `ELValidationInvalid / optimistic_block_invalidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm, grandine
- **Description**: When an optimistically imported block is invalidated by the EL, Lighthouse explicitly handles optimistic reorg ('ELValidationInvalid' → 'HandleOptimisticReorg' → reorg_recovery), Teku handles it ('optimistic_block_invalidated' → 'reorgFromOptimisticInvalidation' → reorg_detected), and Lodestar handles it ('ElInvalid' → 'RejectBatch, DownscorePeer, MarkInvalidExecution' → peer_penalty). Prysm and Grandine do not model an explicit EL-validation-invalidated transition during initial sync. This means Prysm and Grandine may lack dedicated handling for the case where the EL belatedly invalidates a previously optimistically-imported block.
- **Why unverified**: All five sub-agents returned ABSENT with no code evidence for the ELValidationInvalid / optimistic_block_invalidated guard. This diff is tagged [CONSENSUS VULN] and claims Prysm and Grandine lack explicit EL-validation-invalidated reorg handling. However, per the special handling rules, a consensus vulnerability may only be CONFIRMED if real code evidence AND a complete remotely reachable trigger chain can be cited. Zero code evidence was retrieved across all clients. No evidence ids exist to cite.

### U-6: initial_sync / fetching_blobs

- **Guard**: `KzgVerificationFailed`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, grandine, teku, lodestar
- **Description**: Lighthouse explicitly handles KZG verification failure as a distinct validation error ('KzgVerificationFailed' → 'DownscorePeer' → batch_dispatch). No other client models a separate KzgVerificationFailed guard. Prysm, Grandine, Teku, and Lodestar do not have a dedicated KZG verification failure transition in their initial sync LSG. KZG proof verification is a post-Deneb requirement for blob validation.
- **Why unverified**: All five sub-agents returned ABSENT with no code evidence for the KzgVerificationFailed guard. The diff claims Lighthouse uniquely handles KZG verification failure as a distinct validation error while four other clients lack this guard, but no KZG-related code was retrieved from any client. No evidence ids exist to cite.

### U-7: initial_sync / stall

- **Guard**: `stallMaxRetriesExceeded`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse, grandine, teku, lodestar
- **Description**: Prysm uniquely models a maximum stall retry limit ('stallMaxRetriesExceeded' → 'logError, alertOperator' → initial), which resets sync to the initial state and alerts the operator after exhausting retries. No other client models a stall max-retry limit. Lighthouse, Grandine, Teku, and Lodestar all retry indefinitely on stall recovery or timeout without a bounded retry count.
- **Why unverified**: All five sub-agents returned ABSENT with no code evidence for the stallMaxRetriesExceeded guard. The diff claims Prysm uniquely models a maximum stall retry limit while other clients retry indefinitely, but no stall recovery code was retrieved from any client. No evidence ids exist to cite.

### U-8: initial_sync / validation

- **Guard**: `ElSyncing || (ElUnavailable && OptimisticEnabled && Depth < MAX_OPTIMISTIC_DEPTH) — validation phase`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse, teku
- **Description**: Teku and Lighthouse evaluate optimistic import eligibility during the validation phase (before import), while Prysm, Grandine, and Lodestar evaluate it during or after the import phase. Specifically: Lighthouse's batch_validation state has 'BlsValid && StateTransitionValid && ConsensusValid && (ElSyncing || ...)' → EnableOptimisticImport, and Teku's validating_batch has '(ElSyncing || ...)' → importBatchOptimistic. Prysm only checks EL conditions in the import state (after validation succeeds). Grandine checks EL conditions in handle_validation_error (only after a validation error). Lodestar checks in optimistic_import_check (after validation succeeds). This means Lighthouse and Teku decide on optimistic import earlier in the pipeline.
- **Why unverified**: All five sub-agents returned ABSENT with no code evidence for the ElSyncing / ElUnavailable optimistic import eligibility guard. The diff claims Lighthouse and Teku evaluate optimistic import eligibility during the validation phase while Prysm, Grandine, and Lodestar evaluate it later, but no EL status check code was retrieved from any client's sync state machine. No evidence ids exist to cite.

### U-9: initial_sync / peer_penalty

- **Guard**: `RepeatedInvalidBatches && PeerScoreBelowThreshold`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse, grandine, teku
- **Description**: Lodestar uniquely models a graduated peer penalty system with two tiers: 'InvalidBatchFromPeer && PeerScoreAboveThreshold' → 'DownscorePeer, ReportPeer' (lenient, peer stays in sync chain), and 'RepeatedInvalidBatches && PeerScoreBelowThreshold' → 'BanPeer, RemoveFromSyncChain' (strict, peer banned). Prysm has 'banPeerIfRepeated' as a single action. Lighthouse, Grandine, and Teku only downscore peers on validation failures without a modeled ban threshold during initial sync.
- **Why unverified**: All five sub-agents returned ABSENT with no code evidence for the RepeatedInvalidBatches / PeerScoreBelowThreshold guard. The diff claims Lodestar uniquely models a graduated two-tier peer penalty system while other clients lack ban thresholds, but no peer penalty or ban logic code was retrieved from any client. No evidence ids exist to cite.

### U-10: initial_sync / batch_received

- **Guard**: `batchEmpty`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse, grandine, teku, lodestar
- **Description**: Prysm uniquely handles empty batches during sync ('batchEmpty' → 'requestNextBatch' → fetching_blocks) and malformed batches ('batchMalformed' → 'downscorePeer, discardBatch' → fetching_blocks). No other client models these conditions explicitly. Lighthouse, Grandine, Teku, and Lodestar do not have explicit guards for empty or malformed batch responses during initial sync.
- **Why unverified**: All five sub-agents returned ABSENT with no code evidence for the batchEmpty or batchMalformed guards. The diff claims Prysm uniquely handles empty and malformed batches while four other clients lack explicit guards, but no batch reception or validation code was retrieved from any client. No evidence ids exist to cite.

### U-11: initial_sync / terminal

- **Guard**: `SyncCompleted`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Lodestar uniquely has a post-sync transition from 'terminal' to 'done' that explicitly enables gossip subscriptions ('RangeSyncStop, EnableGossipSubscriptions, StartRegularSync'). Prysm transitions directly from checking_sync_progress to terminal on 'localHeadReachedNetworkTarget'. Lighthouse transitions from chain_advance to sync_complete on 'TargetHeadReached' with 'SwitchToRegularSync'. Grandine transitions from apply_batch to complete on 'headSlotReachedTarget' with 'switchToRegularSync'. Teku transitions from applying_batch to completed on 'local_head_reached_target_slot' with 'switchToRegularSync'. Lodestar's two-phase completion (terminal → done) with explicit gossip subscription enabling is unique.
- **Why unverified**: All five sub-agents returned ABSENT with no code evidence for the SyncCompleted / terminal state handling. The diff claims Lodestar uniquely has a two-phase completion with explicit gossip subscription enabling, but no sync completion or terminal state transition code was retrieved from any client. No evidence ids exist to cite.

### U-12: regular_sync / optimistic_import

- **Guard**: `OptimisticDepthExceeded`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm
- **Description**: When optimistic import depth is exceeded, Lighthouse and Grandine fall back to range sync (Lighthouse: halt_optimistic_import+switch_to_range_sync; Grandine: FallbackToRangeSync), Teku stalls and can optionally fall back (optimistic_limit_stalled → fallback_range_sync via NodeIsTooFarBehind), but Prysm only logs and stalls (LogErrorAndContinue → stalled_optimistic) with NO range-sync fallback path. Prysm's stalled_optimistic can only recover via BlockImportSucceeds or Shutdown, meaning if the EL is genuinely stuck, Prysm has no automatic recovery mechanism unlike the other clients.
- **Why unverified**: All 5 client sub-agents (grandine, lighthouse, lodestar, prysm, teku) returned ABSENT with no code evidence. The diff claims Prysm lacks a range-sync fallback when optimistic import depth is exceeded, but no source code was retrieved from any client to verify Prysm's stalled_optimistic state transitions or the presence/absence of a fallback path. The LSG description may reflect model behavior, but without code evidence, the claim cannot be confirmed or refuted.

### U-13: regular_sync / execution_validation_failed

- **Guard**: `engine_api_timeout`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: When the Engine API times out during block import, Lighthouse retries the engine API call (retry_engine_api_call → block_importing loop), while Prysm, Grandine, Teku, and Lodestar have no explicit retry mechanism. Prysm falls through to LogErrorAndContinue → subscribed (discards the block), Grandine reports import error → gossip_receiving (discards), Teku goes to listening (discards), and Lodestar marks invalid or falls through. Lighthouse is the only client that retries on EL timeout before giving up.
- **Why unverified**: All 5 client sub-agents returned ABSENT with no code evidence. The diff claims Lighthouse is the only client that retries on Engine API timeout, but no source code was retrieved showing Lighthouse's retry_engine_api_call logic or any other client's timeout handling. Cannot verify the presence of Lighthouse's retry mechanism or its absence in other clients.

### U-14: regular_sync / orphan_pending

- **Guard**: `OrphanPoolIsFull`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse, grandine, teku
- **Description**: Prysm and Lodestar have explicit orphan pool eviction mechanisms when the pool is full (Prysm: OrphanPoolIsFull → EvictOrphanPool; Lodestar: orphanPoolFull → evictOldestOrphan+discardBlock). Lighthouse, Grandine, and Teku have no explicit orphan pool capacity limit or eviction logic in their LSGs. Lighthouse's parent_lookup has a max_parent_lookups_depth_exceeded guard but no pool eviction. Grandine's missing_parent_request has MaxParentDepthExceeded but no pool eviction. Teku's parent_block_request has ParentChainTooDeep but no pool management.
- **Why unverified**: All 5 client sub-agents returned ABSENT with no code evidence. The diff claims Lighthouse, Grandine, and Teku lack orphan pool eviction while Prysm and Lodestar have it. No code was retrieved showing OrphanPoolIsFull guards, EvictOrphanPool actions, or any orphan pool management code in any client. The CRITICAL DoS claim is entirely unsubstantiated by code evidence.

### U-15: regular_sync / attestation_buffered

- **Guard**: `buffer_capacity_exceeded`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Lighthouse has explicit attestation buffer capacity management (buffer_capacity_exceeded → evict_oldest_buffered_attestations), while Prysm, Grandine, Teku, and Lodestar only have attestation expiry/timeout mechanisms but no explicit capacity limit. Prysm has AttestationIsExpired → discard, Grandine has AttestationPropagationRangeExceeded → discard, Teku has AttestationExpired → discard, Lodestar has attestationSlot range checks, but none handle the case where the buffer fills up before attestations expire.
- **Why unverified**: All 5 client sub-agents returned ABSENT with no code evidence. The diff claims Lighthouse has explicit attestation buffer capacity management (buffer_capacity_exceeded → evict_oldest_buffered_attestations) that other clients lack. No source code was retrieved from any client showing buffer capacity checks, eviction logic, or attestation buffer management. Cannot confirm Lighthouse's feature or its absence in others.

### U-16: regular_sync / attestation_processing

- **Guard**: `AttestationSlashingConditionDetected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: Grandine explicitly detects slashing conditions during attestation processing (AttestationSlashingConditionDetected → ReportSlashingCondition+DiscardAttestation), while Prysm, Lighthouse, Teku, and Lodestar have no explicit slashing condition check in their attestation processing LSGs. Lighthouse validates attestation signatures and committee assignments but does not check for slashing conditions. Prysm processes attestations without a slashing check. Teku and Lodestar similarly lack this check.
- **Why unverified**: All 5 client sub-agents returned ABSENT with no code evidence. The diff claims Grandine has explicit slashing condition detection during attestation processing while other clients lack it. No code was retrieved showing Grandine's AttestationSlashingConditionDetected guard or any other client's attestation processing pipeline. The security note itself acknowledges 'slashing conditions are typically enforced at the block processing level by all clients,' suggesting this may be a non-issue, but without code evidence we cannot confirm or reject.

### U-17: regular_sync / parent_lookup

- **Guard**: `ParentChainTooDeep`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, lodestar
- **Description**: When parent lookup depth is exceeded, Lighthouse and Grandine fall back to range sync (Lighthouse: parent_chain_too_long → switch_to_range_sync; Grandine: MaxParentDepthExceeded → FallbackToRangeSync), Teku also falls back (ParentChainTooDeep → SwitchToRangeSync), but Prysm and Lodestar handle this differently: Prysm has no depth limit in its fetching_parent state (only ParentIsKnown/ParentIsUnknown/ExitRequested transitions), and Lodestar's fetching_parent only handles timeout and orphanPoolFull without a depth limit. This means Prysm and Lodestar could chase arbitrarily long parent chains.
- **Why unverified**: All 5 client sub-agents returned ABSENT with no code evidence. The diff claims Prysm and Lodestar lack parent lookup depth limits. No source code was retrieved showing any client's fetching_parent state, depth limit guards, or range sync fallback logic. Cannot verify the presence or absence of depth limits in any client.

### U-18: regular_sync / fork_choice_updating

- **Guard**: `justified_checkpoint_updated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: Lighthouse explicitly performs a weak subjectivity check when the justified checkpoint is updated (justified_checkpoint_updated[epoch_boundary] → verify_weak_subjectivity), and persists checkpoints (checkpoint_updated → checkpoint_persisted). Prysm, Grandine, Teku, and Lodestar do not have explicit weak subjectivity verification in their fork choice update or epoch boundary handling LSGs. Prysm handles epoch boundaries via ProcessEpochBoundary, Grandine handles reorg depth checks, Teku handles finality updates with pruning, and Lodestar handles reorg checks, but none perform weak subjectivity verification.
- **Why unverified**: All 5 client sub-agents returned ABSENT with no code evidence. The diff claims Lighthouse performs runtime weak subjectivity verification while other clients do not. No source code was retrieved showing any client's fork choice update handling, weak subjectivity checks, or checkpoint persistence logic. The security note acknowledges this may be a configuration-time check rather than runtime, further weakening the CRITICAL severity, but without code evidence we cannot assess.

### U-19: regular_sync / blob_availability_check

- **Guard**: `BlobAvailabilityWindowExpired`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm, teku, lodestar
- **Description**: Grandine has explicit blob availability window expiry handling (BlobAvailabilityWindowExpired → DiscardBlock) and Lighthouse has blob_data_availability_window_expired[4096_epochs] → prune_blob_sidecar. Prysm, Teku, and Lodestar do not have explicit blob availability window expiry in their LSGs. Prysm adds blocks to orphan pool when blobs are not available, Teku rejects and downscores peer on blob retrieval timeout, and Lodestar discards on retry exhaustion, but none prune old blob data based on an availability window.
- **Why unverified**: All 5 client sub-agents returned ABSENT with no code evidence. The diff claims Prysm, Teku, and Lodestar lack blob availability window expiry handling. No source code was retrieved showing any client's blob sidecar pruning, availability window checks, or blob storage management. The security note itself notes 'other clients may prune internally without surfacing it in the LSG,' acknowledging the LSG may not reflect actual code behavior. Cannot confirm or reject.

### U-20: regular_sync / optimistic_import

- **Guard**: `EngineAPIReturnsInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: When the Engine API returns INVALID for an optimistically imported block, the chain invalidation strategies differ significantly: Prysm downscores peer and returns to subscribed (DownscorePeer+LogErrorAndContinue, no chain invalidation), Grandine invalidates the optimistic chain and reports invalid block (InvalidateOptimisticChain+ReportInvalidBlock), Teku invalidates the optimistic chain (InvalidateOptimisticChain → optimistic_chain_invalidated), and Lodestar marks block invalid and runs latestValidHashCascade (markBlockInvalid+runLatestValidHashCascade). Lighthouse reports peer and penalizes (report_peer_invalid_block+penalize_peer → block_rejected). Prysm is the only client that does NOT invalidate the optimistic chain on EngineAPIReturnsInvalid—it simply downscores the peer and continues.
- **Why unverified**: All 5 client sub-agents returned ABSENT with no code evidence. This diff is tagged [CONSENSUS VULN] and claims Prysm does not invalidate the optimistic chain on EngineAPIReturnsInvalid. This is a serious consensus divergence claim, but no source code was retrieved from Prysm showing its EngineAPIReturnsInvalid handling, DownscorePeer+LogErrorAndContinue logic, or the absence of InvalidateOptimisticChain. Per the special handling rules for consensus vulnerabilities, a CONFIRMED verdict requires real code evidence AND a complete remotely reachable trigger chain. Zero code evidence was provided, so this cannot be confirmed. The claim cannot be refuted either without evidence.

### U-21: regular_sync / blob_sidecar_stored

- **Guard**: `ParentIsUnknown`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm
- **Description**: After storing a valid blob sidecar, Prysm returns to subscribed when the parent is unknown (ParentIsUnknown → subscribed, effectively discarding the blob sidecar context), while Lighthouse buffers the blob sidecar (corresponding_block_unknown → buffer_blob_sidecar → subscribed), Grandine stores it and returns to gossip_receiving (stays available for later matching), and Teku returns to listening (storing for later). Lodestar stores blob sidecar and returns to listening. The key difference is that Prysm's transition from blob_sidecar_stored on ParentIsUnknown goes directly to subscribed without buffering, potentially losing the association between the blob sidecar and its future block.
- **Why unverified**: All 5 client sub-agents returned ABSENT with no code evidence. The diff claims Prysm does not buffer blob sidecars when parent is unknown, unlike other clients. No source code was retrieved showing any client's blob_sidecar_stored state, ParentIsUnknown transitions, or blob sidecar buffering logic. Cannot verify Prysm's behavior or compare with other clients.

### U-22: regular_sync / block_import

- **Guard**: `EngineAPIUnavailable`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Teku has an explicit EngineAPIUnavailable guard that triggers OptimisticImport (treating EL unavailability the same as EL syncing), while Prysm, Lighthouse, Grandine, and Lodestar do not distinguish between EL syncing and EL unavailable. Prysm only handles EngineAPIReturnsSyncing and EngineAPIReturnsInvalid. Lighthouse handles engine_api_syncing_status and engine_api_invalid_status plus engine_api_timeout. Grandine handles BlockIsOptimistic and BlockIsInvalidByExecution. Lodestar handles engineAPIValid, engineAPISyncing, and engineAPIInvalid. Only Teku has a separate path for EngineAPIUnavailable (distinct from EngineAPISyncing), which means Teku will optimistically import even when the EL is completely unreachable (not just syncing).
- **Why unverified**: All 5 client sub-agents returned ABSENT with no code evidence. The diff claims Teku has a distinct EngineAPIUnavailable guard that triggers OptimisticImport. Teku is the deviating client, and no source code was retrieved from Teku showing its Engine API status handling or optimistic import conditions. The central claim about Teku's unique behavior cannot be verified.

### U-23: regular_sync / importing_block

- **Guard**: `BlockImportFails[parent_unknown]`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: When block import fails because the parent is unknown, Lighthouse initiates a parent lookup (block_import_failed[parent_unknown] → request_parent_block_by_root → parent_lookup), while Prysm, Grandine, Teku, and Lodestar handle parent unknown checks BEFORE block import (at the validation stage). Prysm checks ParentIsUnknown at block_validated → orphan_pending, Grandine checks ParentUnknown at block_validation → missing_parent_request, Teku checks ParentIsUnknown at block_gossip_validation → parent_block_request, and Lodestar checks parentBlockKnown at parent_check → fetching_parent. This is an ordering difference: Lighthouse can discover unknown parent during import, while others catch it earlier. The consequence is that Lighthouse may waste state transition work on blocks whose parents are unknown.
- **Why unverified**: All 5 client sub-agents returned ABSENT with no code evidence. The diff claims Lighthouse discovers unknown parent during block import while other clients check before import. No source code was retrieved showing any client's block import failure handling, parent lookup initiation, or validation pipeline ordering. Cannot verify the ordering difference.

### U-24: regular_sync / attestation_validating

- **Guard**: `attestation_invalid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm
- **Description**: Lighthouse distinguishes between multiple attestation invalidity types (bad_signature, invalid_committee, invalid_target_epoch, invalid_head_slot_or_root), each with explicit penalize_peer action. Grandine distinguishes AttestationValidationFailed with DownscorePeer. Teku uses RejectAndDownscorePeer for all validation failures. Prysm uses LogErrorAndContinue for already-seen attestations but does not explicitly downscore peers for invalid attestations in the attestation_validated state. Lodestar uses dropInvalidAttestation+reportPeer. The key difference is that Prysm's attestation_validated state only has AttestationIsAlreadySeen → LogErrorAndContinue and AttestationBlockIsKnown/Unknown paths—it does not have an explicit 'attestation is invalid' transition that downscores the peer.
- **Why unverified**: All 5 client sub-agents returned ABSENT with no code evidence. The diff claims Prysm lacks explicit peer downscoring for invalid attestations while other clients penalize peers. No source code was retrieved showing any client's attestation validation state, invalid attestation handling, or peer downscoring logic. Cannot verify Prysm's attestation_validated state transitions or compare with other clients.

### U-25: checkpoint_sync / verifying_consistency

- **Guard**: `StateRootMismatch`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, lodestar
- **Description**: When state root does not match the fetched block, Prysm executes [LogError, FallBackToGenesis] and continues to genesis_fallback, while Lighthouse executes [LogRootMismatch] and goes to fetch_failed (eventually aborting), Grandine executes [AbortCheckpointSync] going to sync_failed, Teku executes [AbortWithConfigurationError] going to state_root_failed (terminal), and Lodestar has no explicit state-root mismatch transition at all in its LSG. Prysm is the sole client that falls back to genesis sync rather than aborting; Lodestar additionally lacks the check entirely.
- **Why unverified**: All five client sub-agents returned ABSENT with no code snippets for the StateRootMismatch guard. The diff claims Prysm falls back to genesis on state root mismatch and Lodestar lacks the check entirely, but there is no code evidence from any client — neither showing Prysm's fallback-to-genesis behavior, Lodestar's absence of the check, nor the reference clients' abort behavior. Without any cited code, the divergence cannot be confirmed or refuted.

### U-26: checkpoint_sync / wsc_failed

- **Guard**: `WeakSubjectivityCheckFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: When weak subjectivity check fails, Prysm executes [LogError, FallBackToGenesis] and continues to genesis_fallback, while Lighthouse executes [LogWSCheckFailed, AbortCheckpointSync] and goes to ws_validation_failed (eventually aborting/shutting down), Grandine executes [AbortCheckpointSync] going to sync_failed, Teku executes [LogWSCValidationError] going to ws_check_failed (terminal), and Lodestar executes [AbortCheckpointSync] going to aborted (terminal). Prysm is the sole client that falls back to genesis instead of aborting when WSC fails.
- **Why unverified**: All five client sub-agents returned ABSENT with no code snippets for the WeakSubjectivityCheckFailed guard. The diff claims Prysm falls back to genesis instead of aborting when WSC fails, but no code evidence was retrieved from Prysm or any other client showing WSC failure handling. The divergence cannot be confirmed or refuted.

### U-27: checkpoint_sync / fetching_state_retry

- **Guard**: `RetryLimitReached`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm
- **Description**: When checkpoint fetch retry limit is reached, Prysm executes [LogError, FallBackToGenesis] and continues to genesis_fallback, Lighthouse executes [LogRetryExhausted] going to fetch_failed then either switches to fallback source or shuts down, Grandine executes [AbortCheckpointSync] going to sync_failed (terminal), Teku executes [FallbackToGenesisSync] going to aborted_fetch_failure (terminal), and Lodestar executes [AbortCheckpointSync] going to aborted (terminal). Prysm is unique in that its 'FallBackToGenesis' actually continues syncing from genesis (non-terminal), whereas Teku's 'FallbackToGenesisSync' leads to a terminal aborted state. Prysm continues operating through genesis sync; all others either abort or shut down.
- **Why unverified**: All five client sub-agents returned ABSENT with no code snippets for the RetryLimitReached guard. The diff claims Prysm's genesis fallback is non-terminal while Teku's is terminal, but no code evidence was retrieved from any client. The specific distinction between terminal and non-terminal fallback cannot be verified.

### U-28: checkpoint_sync / validating_wsc

- **Guard**: `WSCNotConfiguredTrustCheckpoint`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm, lodestar
- **Description**: When no weak subjectivity checkpoint is configured, Lodestar has a 'WSCNotConfiguredTrustCheckpoint' guard that proceeds directly to anchor_initialized without any weak subjectivity validation, while Prysm has a 'WeakSubjectivityCheckpointNotProvided' guard that skips WSC but still proceeds to anchor initialization, Lighthouse always validates weak subjectivity (VerifyWithinWSPeriod, VerifyFinalizedCheckpoint), Grandine always performs VerifyWeakSubjectivity, and Teku falls back to ValidateAgainstLatestFinalized when no WS checkpoint is configured. Lodestar and Prysm skip WSC entirely when not configured; Teku at least validates against latest finalized; Lighthouse and Grandine always validate.
- **Why unverified**: All five client sub-agents returned ABSENT with no code snippets for WSCNotConfiguredTrustCheckpoint or related WSC configuration handling. The diff claims Prysm and Lodestar skip WSC when not configured while Lighthouse and Grandine always validate, but no code evidence from any client was retrieved. The claimed divergence cannot be confirmed or refuted.

### U-29: checkpoint_sync / forward_sync

- **Guard**: `ForwardSyncStalled`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm
- **Description**: When forward sync stalls, Lighthouse executes [LogSyncStall, WaitForPeers] and remains in forward_syncing (retry), Grandine enters a dedicated forward_sync_stalled state with EnterStalledState then retries, Teku executes [WaitForPeers] and stays in forward_syncing (retry), Lodestar routes to fetch_retry (error recovery), while Prysm has NO forward sync stall handling transition at all in its LSG. Prysm's forward_sync state only has ForwardSyncInProgress (loop) and ForwardSyncComplete (success), with no stall detection or recovery.
- **Why unverified**: All five client sub-agents returned ABSENT with no code snippets for ForwardSyncStalled. The diff claims Prysm has NO forward sync stall handling, but absence of evidence in the sub-agent search is not positive proof of absence in the codebase. The feature could exist under different naming or in a different module. No reference client code was found either to confirm the comparison.

### U-30: checkpoint_sync / optimistic_validation

- **Guard**: `OptimisticBlockEncountered`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm
- **Description**: During forward sync, Prysm has an 'OptimisticBlockEncountered' guard leading to a dedicated optimistic_validation state that validates optimistic blocks (OptimisticBlockValid / OptimisticBlockInvalid), and also an 'EngineApiSyncing' guard that returns to forward_sync. No other client (Lighthouse, Grandine, Teku, Lodestar) has explicit optimistic block validation during forward sync in their checkpoint sync LSG.
- **Why unverified**: All five client sub-agents returned ABSENT with no code snippets for OptimisticBlockEncountered. The diff claims Prysm POSSESSES a unique optimistic_validation state, but no code evidence was found in Prysm supporting the existence of this feature. A claim that a feature exists requires positive code evidence; none was retrieved. The diff also acknowledges the absence in other clients may be an architectural difference.

### U-31: checkpoint_sync / validate_weak_subjectivity

- **Guard**: `CheckpointTooOld`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm, grandine, lodestar
- **Description**: Lighthouse has an explicit 'CheckpointTooOld' boundary guard in validate_weak_subjectivity that routes to ws_validation_failed, providing specific handling for stale checkpoints beyond the weak subjectivity period. Grandine's weak subjectivity check may implicitly cover this, Prysm's WSC check only has pass/fail, Teku has 'WeakSubjectivityPeriodExpired' which is semantically equivalent, and Lodestar has no explicit stale checkpoint guard. Lighthouse and Teku have explicit stale/expired checkpoint handling; Prysm, Grandine, and Lodestar do not have a distinct guard for this condition.
- **Why unverified**: All five client sub-agents returned ABSENT with no code snippets for CheckpointTooOld or equivalent guards. The diff claims Lighthouse has an explicit CheckpointTooOld guard and Teku has WeakSubjectivityPeriodExpired, but no code evidence was found in any client. Additionally, the diff's own security note acknowledges the security impact is limited since generic WSC failure paths would still reject stale checkpoints, making this more of a diagnostics difference than a logic divergence.

### U-32: checkpoint_sync / backfill

- **Guard**: `DataAvailabilityBoundaryReached`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm
- **Description**: During backfill, Teku has explicit 'BackfillTargetIsDABoundary' and 'DABoundaryReached' guards that stop backfill at the data availability boundary, and Lodestar has 'DataAvailabilityBoundaryReached' stopping blob backfill. Lighthouse has 'DataAvailabilityBoundaryReached' in backfill_syncing that routes to backfill_complete. Grandine has 'pre_deneb_only' that skips blob backfill entirely for pre-Deneb. Prysm backfills to genesis unconditionally with no DA boundary stop condition. Prysm is the sole client without a DA boundary termination condition during backfill.
- **Why unverified**: All five client sub-agents returned ABSENT with no code snippets for DataAvailabilityBoundaryReached or related DA boundary handling. The diff claims Prysm backfills to genesis unconditionally without a DA boundary stop, but no code evidence was retrieved from Prysm or any reference client. The claimed divergence cannot be confirmed or refuted.

### U-33: checkpoint_sync / initialize_anchor

- **Guard**: `ForkChoiceStoreInitError`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, lodestar
- **Description**: During anchor initialization, Lighthouse explicitly initializes a fork choice store (InitializeForkChoiceStore, SetJustifiedCheckpoint, SetFinalizedCheckpoint, PersistAnchorData) and has a distinct ForkChoiceStoreInitError guard for fork choice store init failures. Grandine has a dedicated initialize_fork_choice state. Teku has InitializeForkChoiceStore after anchor init. Prysm only has InitializeAnchorState with no explicit fork choice store initialization step. Lodestar also only has InitializeAnchorState with no explicit fork choice store initialization.
- **Why unverified**: All five client sub-agents returned ABSENT with no code snippets for ForkChoiceStoreInitError or fork choice store initialization. The diff claims Prysm and Lodestar lack explicit fork choice store initialization, but absence of evidence in the sub-agent search does not prove absence in the codebase. Fork choice store init may occur in a different module or function not searched. No reference client code was found either.

### U-34: checkpoint_sync / fetch_from_remote

- **Guard**: `RemoteEndpointUnreachable`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: When a remote checkpoint endpoint is completely unreachable, Lighthouse has a distinct 'RemoteEndpointUnreachable' guard that routes to fetch_failed (terminal abort path), as opposed to 'RemoteFetchError' which routes to fetch_retry (retry path) and 'RemoteEndpointTimeout' which also routes to fetch_retry. This means Lighthouse distinguishes permanent unreachability (abort immediately) from transient errors (retry). No other client makes this distinction: Prysm treats all fetch failures uniformly with RetryFetch then FallBackToGenesis, Grandine retries then aborts, Teku retries then falls back to genesis sync (terminal), and Lodestar retries then aborts.
- **Why unverified**: All five client sub-agents returned ABSENT with no code snippets for RemoteEndpointUnreachable. The diff identifies Lighthouse as the deviating client with a unique distinction between permanent unreachability and transient errors, but no code evidence was retrieved from Lighthouse (or any other client) to confirm this distinction exists. The diff's own security note acknowledges limited practical impact since checkpoint sources are operator-configured.

### U-35: checkpoint_sync / backfill_syncing

- **Guard**: `BlobSidecarFetchFailed`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: When blob sidecar fetch fails during backfill, Lighthouse executes [DownscorePeer, RetryBlobFetch] (penalizes the serving peer and retries), Prysm has no explicit peer penalty (transitions to backfill_blob_retry with no action), Teku executes [RetryBlobFetch] (retry only, no peer penalty), Grandine executes [RetryBlobBackfill] (retry only, no peer penalty), and Lodestar has no explicit blob fetch failure handling in backfilling_blobs (only MoreBlobsToBackfill and DataAvailabilityBoundaryReached). Lighthouse is the only client that explicitly downscores the peer on blob fetch failure.
- **Why unverified**: All five client sub-agents returned ABSENT with no code snippets for BlobSidecarFetchFailed or related blob backfill failure handling. The diff identifies Lighthouse as the only client that downscores peers on blob fetch failure, but no code evidence was retrieved from Lighthouse (or any other client) to confirm the DownscorePeer action exists. The diff's own security note acknowledges impact is limited to backfill and Lodestar may handle this at a different layer.

### U-36: attestation_generate / attest.slashing_check

- **Guard**: `attestationIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: Lodestar performs attestation construction (build_pre_electra / build_post_electra states) BEFORE the slashing check (slashing_check state), meaning it builds the full attestation message first and only then checks slashability. Prysm, Lighthouse, Grandine, and Teku all perform the slashing check BEFORE building the attestation: Prysm goes slashing_check→sign→record_slashing→build_attestation; Lighthouse goes slashing_check→building_attestation→signing; Grandine goes slashing_check→format_selected→signed; Teku goes slashing_check→signing→signed→build_message. Lodestar's flow is fork_check→build_pre/post_electra→slashing_check→sign, placing construction ahead of slashing validation.
- **Why unverified**: All five sub-agents (lodestar, prysm, lighthouse, grandine, teku) returned ABSENT with no code evidence. The diff claims Lodestar builds attestation before slashing_check, but no source code was retrieved showing the fork_check→build_pre/post_electra→slashing_check→sign ordering. Without any code snippets confirming or refuting this ordering, the diff cannot be verified.

### U-37: attestation_generate / attest.slashing_check

- **Guard**: `slashingCheckFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse, grandine, lodestar
- **Description**: Prysm has an explicit 'slashingCheckFailed' guard that transitions to 'attest.slashing_check_failed' [error] state, from which it can retry via 'retrySlashingCheck' or skip duty on slot deadline. Teku handles slashing rejection via 'slashing_rejected' [terminal_error] which then transitions to 'duty_failed'. Lighthouse, Grandine, and Lodestar have NO dedicated error state for slashing check infrastructure failure — Lighthouse only has the 'AttestationIsSlashable' guard (goes to duty_skipped_slashable), Grandine only has 'AttestationIsSlashable' (goes to slashing_aborted terminal), and Lodestar only has 'AttestationIsSlashable' (goes to duty_skip). None of these three handle a transient slashing protection DB error distinctly from a positive slashability detection.
- **Why unverified**: All sub-agents returned ABSENT with no code evidence. The diff claims Lighthouse, Grandine, and Lodestar lack a dedicated error state for slashing check infrastructure failure. No source code was retrieved showing any client's slashing check error handling, guard definitions, or state transitions. Cannot verify the claim.

### U-38: attestation_generate / attest.cache_check

- **Guard**: `committeeCacheError`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse, grandine, lodestar
- **Description**: Prysm has an explicit 'committeeCacheError' guard that transitions to 'attest.fetch_data_failed' [error] state with retry capability. No other client models a committee cache error path. Teku handles committee assignment via 'CommitteeAssignmentAvailable' guard but on failure goes to 'DutyNotFound' or 'SlotAlreadyPassed' — neither of which is a cache infrastructure error. Lighthouse, Grandine, and Lodestar have no committee cache concept at all in their LSGs, transitioning directly from duty scheduling to data fetch without a committee cache validation step.
- **Why unverified**: All sub-agents returned ABSENT with no code evidence. The diff claims Lighthouse, Grandine, and Lodestar have no committee cache concept and Prysm has a 'committeeCacheError' guard. No source code was retrieved for any client's committee cache or committee assignment logic. Cannot verify.

### U-39: attestation_generate / attest.target_epoch_check

- **Guard**: `targetEpochIsStale / DutyEpochIsStale / TargetEpochStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse, lodestar
- **Description**: Prysm, Grandine, and Teku all perform an explicit target epoch staleness check: Prysm has 'attest.target_epoch_check' with 'targetEpochIsStale' guard (before slot wait), Grandine has 'data_fetched' state with 'TargetEpochStale' guard (CheckTargetEpochFreshness), and Teku has 'TargetEpochStale' guard in 'committee_fetch' state (LogStaleTargetEpoch → duty_skipped). Lighthouse checks 'DutyIsStale' in duty_scheduled (which is a general staleness check, not specifically target epoch). Lodestar checks 'DutyEpochIsStale' in duty_fetch but this fires before any attestation data is fetched, meaning it validates the duty's epoch rather than the attestation data's target epoch freshness. Only Prysm, Grandine, and Teku validate that the target epoch in the fetched attestation data is not stale.
- **Why unverified**: All sub-agents returned ABSENT with no code evidence. The diff claims Lighthouse and Lodestar do not validate target epoch freshness of fetched attestation data. No source code showing targetEpochIsStale guards, DutyIsStale checks, or target epoch validation logic was retrieved for any client. Cannot verify.

### U-40: attestation_generate / attest.subscribe_subnet

- **Guard**: `subnetSubscriptionFailed / SubnetSubscribeFailed`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: When subnet subscription fails, Prysm transitions to 'attest.publish' [error] state but still proceeds to publish (logErrorAndContinue). Lighthouse transitions to 'waiting_for_slot' [error] but also continues to fetch data and proceed. Grandine transitions to 'subnet_ready' [error] and continues to publish. Lodestar transitions to 'publish' [error] and continues. However, Teku performs subnet subscription persistently at duty scheduling time ('SubscribeToAttestationSubnetPersistent' in scheduled state) and has no failure path for subnet subscription — if subscription fails, it is not modeled as an error. This means Teku may attempt to publish to a subnet it never successfully subscribed to, with no error recovery.
- **Why unverified**: All sub-agents returned ABSENT with no code evidence. The diff claims Teku lacks a failure path for subnet subscription due to its persistent subscription model. No source code showing SubscribeToAttestationSubnetPersistent, subnet subscription failure handling, or subnet error states was retrieved for Teku or any other client. Cannot verify.

### U-41: attestation_generate / attest.publish

- **Guard**: `slotDeadlineExceeded`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse, grandine, teku, lodestar
- **Description**: Prysm has an explicit 'slotDeadlineExceeded' guard in the publish state that transitions to 'attest.skip_duty' [boundary], allowing it to abandon a stalled publish attempt when the slot deadline passes. No other client models a slot deadline check during the publish phase. Lighthouse's publish failure goes to 'publish_failed' [error] then returns to idle on NextSlot. Grandine's publish failure goes to 'duty_skipped' [terminal]. Teku's publish failure goes to 'duty_failed' [terminal_error]. Lodestar's publish failure (including 'AttestationStale' guard) goes to 'publish_failed' [terminal]. Only Prysm can detect mid-publish that the slot has expired and cleanly skip, while others either terminal-fail or loop back to idle.
- **Why unverified**: All sub-agents returned ABSENT with no code evidence. The diff claims only Prysm has a slotDeadlineExceeded guard in the publish state. No source code showing publish state guards, slot deadline checks, or publish failure transitions was retrieved for any client. Cannot verify.

### U-42: attestation_generate / attest.duty_fetch_failed

- **Guard**: `slotDeadlineExceeded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse, grandine, teku, lodestar
- **Description**: Prysm explicitly models a 'slotDeadlineExceeded' guard in multiple error states (duty_fetch_failed, fetch_data_failed, slashing_check_failed) that transitions to skip_duty. This provides a deadline-based circuit breaker on retry loops. Lighthouse has retry exhaustion ('AttestationDataFetchRetriesExhausted') but no slot deadline check on duty fetch retry. Grandine has no retry at all — duty fetch failure goes directly to duty_skipped terminal. Teku has 'BeaconNodeAPIErrorMaxRetriesExceeded' and 'AttestationDataTimeout' but these are retry-count/timeout-based, not slot-deadline-based. Lodestar has 'RetryBudgetExhausted' for data fetch but no slot deadline on duty fetch. Only Prysm uses slot deadline as a universal circuit breaker across all retry loops.
- **Why unverified**: All sub-agents returned ABSENT with no code evidence. The diff claims only Prysm uses slot deadline as a universal circuit breaker across retry loops. No source code showing slotDeadlineExceeded guards, retry logic, or error state transitions was retrieved for any client. Cannot verify.

### U-43: attestation_generate / attest.record_slashing

- **Guard**: `recordingFailed / RecordFailed / SlashingProtectionRecordFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: When slashing protection recording fails AFTER signing, clients diverge significantly: Prysm transitions to 'sign_failed' [terminal_error] via 'recordingFailed' guard (logErrorAndSkip) — this is terminal, meaning the signed attestation is NOT published. Grandine transitions to 'record_failed' [terminal] — also terminal, signed attestation not published. Teku transitions to 'duty_failed' [terminal_error] via 'SlashingProtectionRecordFailed' — terminal, not published. Lighthouse does NOT have a separate slashing protection recording step — it records during 'CheckSlashingProtection' BEFORE signing (in slashing_check state), so there is no post-signing recording failure path. Lodestar bundles recording with signing ('SignatureValid' guard action includes RecordSignedAttestation), so a recording failure would manifest as a signing failure going to 'sign_failed' [terminal].
- **Why unverified**: All sub-agents returned ABSENT with no code evidence. The diff claims Lighthouse records slashing protection before signing while others record after. No source code showing slashing protection recording, signing workflow ordering, or recordingFailed/recordingFailed guards was retrieved for any client. Cannot verify.

### U-44: attestation_generate / attest.fetch_data

- **Guard**: `attestationDataFetchFailed / AttestationDataFetchFailed / AttestationDataFetchFailed / BeaconNodeAPIError / AttestationDataFetchFailed`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: On attestation data fetch failure, Prysm transitions to 'fetch_data_failed' [error] with retry via 'retryFetchData' and slot deadline circuit breaker. Lighthouse retries in-place (fetching_attestation_data_retry) then exhausts to duty_skipped. Grandine retries in-place (FetchAttestationData action on failure) but also logs duty skipped — if retry fails it goes to duty_skipped terminal with no explicit retry state. Teku retries in-place ('data_request' [error]) with backoff, then on max retries goes to 'duty_failed' terminal. Lodestar retries in-place ('data_request' [error]) then on 'RetryBudgetExhausted' goes to 'duty_skip'. The key divergence: Grandine's retry path also includes 'LogDutySkipped' in the failure action, suggesting it may log skip while still retrying, creating ambiguous state. Additionally, Prysm is the only client with a dedicated error state for fetch failure that supports both retry AND slot deadline abort.
- **Why unverified**: All sub-agents returned ABSENT with no code evidence. The diff claims Grandine's fetch failure retry path includes LogDutySkipped, creating ambiguous state. No source code showing Grandine's fetch retry behavior, LogDutySkipped action, or any client's data fetch error handling was retrieved. Cannot verify.

### U-45: attestation_generate / attest.sign

- **Guard**: `signingFailed / SigningFailed / SigningFailed / SigningTransientError`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: On signing failure, Prysm goes to 'sign_failed' [terminal_error] — no retry. Lighthouse goes to 'duty_skipped' [error] then returns to idle on NextSlot — no retry. Grandine goes to 'duty_skipped' [terminal] — no retry. Lodestar goes to 'sign_failed' [terminal] — no retry. Teku uniquely distinguishes between permanent signing failure ('SigningFailed' → duty_failed terminal) and transient signing failure ('SigningTransientError' → signing [error] retry loop). Only Teku can retry signing on transient errors.
- **Why unverified**: All sub-agents returned ABSENT with no code evidence. The diff claims Teku uniquely distinguishes transient from permanent signing failures. No source code showing SigningFailed, SigningTransientError guards, signing retry loops, or signing failure state transitions was retrieved for any client. Cannot verify.

### U-46: attestation_generate / attest.complete

- **Guard**: `PublishedSuccessfully / NextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: Lighthouse and Grandine model terminal states that loop back to idle: Lighthouse's 'published' [terminal] transitions to 'idle' [normal] via 'PublishedSuccessfully', and error states (duty_skipped, publish_failed, duty_skipped_stale, duty_skipped_slashable) all transition to 'idle' on 'NextSlot'. Grandine's terminal states (duty_skipped, slashing_aborted, record_failed) are truly terminal with no loop-back. Prysm's terminal_error states (skip_duty, slashing_rejected, sign_failed, publish_failed) are also truly terminal. Teku's terminal_error states (duty_skipped, duty_failed) are truly terminal. Lodestar's terminal states (complete, duty_skip, publish_failed, sign_failed) are truly terminal. Lighthouse is the only client that recycles back to idle from all error states on the next slot.
- **Why unverified**: All sub-agents returned ABSENT with no code evidence. The diff claims Lighthouse is the only client that recycles back to idle from error states via NextSlot/PublishedSuccessfully. No source code showing terminal state transitions, idle loop-back, or NextSlot guards was retrieved for any client. Cannot verify.

### U-47: attestation_generate / attest.build_attestation

- **Guard**: `attestationBuilt / AttestationBuilt`
- **Original Severity**: MINOR
- **Deviating client(s)**: prysm, grandine, lodestar
- **Description**: Prysm performs subnet subscription AFTER building the attestation (build_attestation → subscribe_subnet → publish). Lighthouse subscribes to subnet BEFORE fetching attestation data (duty_scheduled → subnet_subscribed → waiting_for_slot → fetching_attestation_data). Grandine subscribes AFTER signing and recording (recorded → subnet_ready → complete). Teku subscribes persistently at duty scheduling time (scheduled → SubscribeToAttestationSubnetPersistent → committee_fetch). Lodestar subscribes after signing (sign → subnet_subscribe → publish). The ordering divergence means Lighthouse and Teku ensure subnet subscription before data fetch, while Prysm, Grandine, and Lodestar subscribe after signing/building — much later in the workflow.
- **Why unverified**: All sub-agents returned ABSENT with no code evidence. The diff claims Prysm, Grandine, and Lodestar subscribe to subnet late (after building/signing) while Lighthouse and Teku subscribe early. No source code showing subnet subscription ordering relative to other workflow steps was retrieved for any client. Cannot verify.

### U-48: block_generate / block_generate.start

- **Guard**: `SlotIsAttestationDeadline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `start` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: Sub-agent searched grandine source for guard 'SlotIsAttestationDeadline' in block_generate.start. No code evidence was retrieved. Cannot confirm absence without code evidence from either client. Absence of evidence is not confirmation.

### U-49: block_generate / block_generate.start

- **Guard**: `ValidatorIsProposer`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `start` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'ValidatorIsProposer' in grandine. Cannot confirm the claimed divergence.

### U-50: block_generate / block_generate.start

- **Guard**: `NoDutyForSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `start` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'NoDutyForSlot' in grandine. Cannot confirm the claimed divergence.

### U-51: block_generate / block_generate.start

- **Guard**: `SlotIsAttestationDeadline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `start` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from either lighthouse or grandine for guard 'SlotIsAttestationDeadline'. Cannot confirm the claimed divergence.

### U-52: block_generate / block_generate.start

- **Guard**: `ValidatorIsProposer`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `start` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'ValidatorIsProposer' in lighthouse. Cannot confirm the claimed divergence.

### U-53: block_generate / block_generate.start

- **Guard**: `NoDutyForSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `start` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'NoDutyForSlot' in lighthouse. Cannot confirm the claimed divergence.

### U-54: block_generate / block_generate.start

- **Guard**: `SlotIsAttestationDeadline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `start` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SlotIsAttestationDeadline' in lodestar. Cannot confirm the claimed divergence.

### U-55: block_generate / block_generate.start

- **Guard**: `ValidatorIsProposer`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `start` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'ValidatorIsProposer' in lodestar. Cannot confirm the claimed divergence.

### U-56: block_generate / block_generate.start

- **Guard**: `NoDutyForSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `start` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'NoDutyForSlot' in lodestar. Cannot confirm the claimed divergence.

### U-57: block_generate / block_generate.start

- **Guard**: `SlotIsAttestationDeadline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `start` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'SlotIsAttestationDeadline' in teku. Cannot confirm the claimed divergence.

### U-58: block_generate / block_generate.start

- **Guard**: `ValidatorIsProposer`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `start` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'ValidatorIsProposer' in teku. Cannot confirm the claimed divergence.

### U-59: block_generate / block_generate.start

- **Guard**: `NoDutyForSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `start` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'NoDutyForSlot' in teku. Cannot confirm the claimed divergence.

### U-60: block_generate / block_generate.preparation

- **Guard**: `ChainInfoFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `preparation` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'ChainInfoFetched' in grandine preparation. Cannot confirm.

### U-61: block_generate / block_generate.preparation

- **Guard**: `ChainInfoFetchError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `preparation` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'ChainInfoFetchError' in grandine preparation. Cannot confirm.

### U-62: block_generate / block_generate.preparation

- **Guard**: `ChainInfoFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `preparation` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'ChainInfoFetched' in lighthouse preparation. Cannot confirm.

### U-63: block_generate / block_generate.preparation

- **Guard**: `ChainInfoFetchError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `preparation` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'ChainInfoFetchError' in lighthouse preparation. Cannot confirm.

### U-64: block_generate / block_generate.preparation

- **Guard**: `ChainInfoFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `preparation` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'ChainInfoFetched' in lodestar preparation. Cannot confirm.

### U-65: block_generate / block_generate.preparation

- **Guard**: `ChainInfoFetchError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `preparation` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'ChainInfoFetchError' in lodestar preparation. Cannot confirm.

### U-66: block_generate / block_generate.preparation

- **Guard**: `ChainInfoFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `preparation` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'ChainInfoFetched' in teku preparation. Cannot confirm.

### U-67: block_generate / block_generate.preparation

- **Guard**: `ChainInfoFetchError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `preparation` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'ChainInfoFetchError' in teku preparation. Cannot confirm.

### U-68: block_generate / block_generate.scheduling

- **Guard**: `SlotStartTimeReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `scheduling` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlotStartTimeReached' in grandine scheduling. Cannot confirm.

### U-69: block_generate / block_generate.scheduling

- **Guard**: `SlotAlreadyPassed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `scheduling` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlotAlreadyPassed' in grandine scheduling. Cannot confirm.

### U-70: block_generate / block_generate.scheduling

- **Guard**: `SlotStartTimeReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `scheduling` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SlotStartTimeReached' in lighthouse scheduling. Cannot confirm.

### U-71: block_generate / block_generate.scheduling

- **Guard**: `SlotAlreadyPassed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `scheduling` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SlotAlreadyPassed' in lighthouse scheduling. Cannot confirm.

### U-72: block_generate / block_generate.scheduling

- **Guard**: `SlotStartTimeReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `scheduling` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SlotStartTimeReached' in lodestar scheduling. Cannot confirm.

### U-73: block_generate / block_generate.scheduling

- **Guard**: `SlotAlreadyPassed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `scheduling` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SlotAlreadyPassed' in lodestar scheduling. Cannot confirm.

### U-74: block_generate / block_generate.scheduling

- **Guard**: `SlotStartTimeReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `scheduling` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'SlotStartTimeReached' in teku scheduling. Cannot confirm.

### U-75: block_generate / block_generate.scheduling

- **Guard**: `SlotAlreadyPassed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `scheduling` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'SlotAlreadyPassed' in teku scheduling. Cannot confirm.

### U-76: block_generate / block_generate.assembly

- **Guard**: `BlockContentsReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockContentsReady' in grandine assembly. Cannot confirm.

### U-77: block_generate / block_generate.assembly

- **Guard**: `ContentsCollectionError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'ContentsCollectionError' in grandine assembly. Cannot confirm.

### U-78: block_generate / block_generate.assembly

- **Guard**: `RandaoRevealComputed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'RandaoRevealComputed' in grandine assembly. Cannot confirm.

### U-79: block_generate / block_generate.assembly

- **Guard**: `RandaoComputeError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'RandaoComputeError' in grandine assembly. Cannot confirm.

### U-80: block_generate / block_generate.assembly

- **Guard**: `SyncAggregateCollected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SyncAggregateCollected' in grandine assembly. Cannot confirm.

### U-81: block_generate / block_generate.assembly

- **Guard**: `PreAltairNoSyncAggregate`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'PreAltairNoSyncAggregate' in grandine assembly. Cannot confirm.

### U-82: block_generate / block_generate.assembly

- **Guard**: `SyncAggregateError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SyncAggregateError' in grandine assembly. Cannot confirm.

### U-83: block_generate / block_generate.assembly

- **Guard**: `KzgCommitmentsGenerated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentsGenerated' in grandine assembly. Cannot confirm.

### U-84: block_generate / block_generate.assembly

- **Guard**: `PreDenebNoBlobs`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'PreDenebNoBlobs' in grandine assembly. Cannot confirm.

### U-85: block_generate / block_generate.assembly

- **Guard**: `KzgCommitmentError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentError' in grandine assembly. Cannot confirm.

### U-86: block_generate / block_generate.assembly

- **Guard**: `BlockAssembled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockAssembled' in grandine assembly. Cannot confirm.

### U-87: block_generate / block_generate.assembly

- **Guard**: `IsDenebActiveAndHasBlobs`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'IsDenebActiveAndHasBlobs' in grandine assembly. Cannot confirm.

### U-88: block_generate / block_generate.assembly

- **Guard**: `AssemblyError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'AssemblyError' in grandine assembly. Cannot confirm.

### U-89: block_generate / block_generate.assembly

- **Guard**: `BlobsAssembled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlobsAssembled' in grandine assembly. Cannot confirm.

### U-90: block_generate / block_generate.assembly

- **Guard**: `NoBlobsToAssemble`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'NoBlobsToAssemble' in grandine assembly. Cannot confirm.

### U-91: block_generate / block_generate.assembly

- **Guard**: `BlobAssemblyError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlobAssemblyError' in grandine assembly. Cannot confirm.

### U-92: block_generate / block_generate.assembly

- **Guard**: `BlockContentsReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockContentsReady' in lighthouse assembly. Cannot confirm.

### U-93: block_generate / block_generate.assembly

- **Guard**: `ContentsCollectionError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'ContentsCollectionError' in lighthouse assembly. Cannot confirm.

### U-94: block_generate / block_generate.assembly

- **Guard**: `RandaoRevealComputed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'RandaoRevealComputed' in lighthouse assembly. Cannot confirm.

### U-95: block_generate / block_generate.assembly

- **Guard**: `RandaoComputeError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'RandaoComputeError' in lighthouse assembly. Cannot confirm.

### U-96: block_generate / block_generate.assembly

- **Guard**: `SyncAggregateCollected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SyncAggregateCollected' in lighthouse assembly. Cannot confirm.

### U-97: block_generate / block_generate.assembly

- **Guard**: `PreAltairNoSyncAggregate`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'PreAltairNoSyncAggregate' in lighthouse assembly. Cannot confirm.

### U-98: block_generate / block_generate.assembly

- **Guard**: `SyncAggregateError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SyncAggregateError' in lighthouse assembly. Cannot confirm.

### U-99: block_generate / block_generate.assembly

- **Guard**: `KzgCommitmentsGenerated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentsGenerated' in lighthouse assembly. Cannot confirm.

### U-100: block_generate / block_generate.assembly

- **Guard**: `PreDenebNoBlobs`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'PreDenebNoBlobs' in lighthouse assembly. Cannot confirm.

### U-101: block_generate / block_generate.assembly

- **Guard**: `KzgCommitmentError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentError' in lighthouse assembly. Cannot confirm.

### U-102: block_generate / block_generate.assembly

- **Guard**: `BlockAssembled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockAssembled' in lighthouse assembly. Cannot confirm.

### U-103: block_generate / block_generate.assembly

- **Guard**: `IsDenebActiveAndHasBlobs`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'IsDenebActiveAndHasBlobs' in lighthouse assembly. Cannot confirm.

### U-104: block_generate / block_generate.assembly

- **Guard**: `AssemblyError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'AssemblyError' in lighthouse assembly. Cannot confirm.

### U-105: block_generate / block_generate.assembly

- **Guard**: `BlobsAssembled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlobsAssembled' in lighthouse assembly. Cannot confirm.

### U-106: block_generate / block_generate.assembly

- **Guard**: `NoBlobsToAssemble`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'NoBlobsToAssemble' in lighthouse assembly. Cannot confirm.

### U-107: block_generate / block_generate.assembly

- **Guard**: `BlobAssemblyError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlobAssemblyError' in lighthouse assembly. Cannot confirm.

### U-108: block_generate / block_generate.assembly

- **Guard**: `BlockContentsReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockContentsReady' in lodestar assembly. Cannot confirm.

### U-109: block_generate / block_generate.assembly

- **Guard**: `ContentsCollectionError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'ContentsCollectionError' in lodestar assembly. Cannot confirm.

### U-110: block_generate / block_generate.assembly

- **Guard**: `RandaoRevealComputed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'RandaoRevealComputed' in lodestar assembly. Cannot confirm.

### U-111: block_generate / block_generate.assembly

- **Guard**: `RandaoComputeError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'RandaoComputeError' in lodestar assembly. Cannot confirm.

### U-112: block_generate / block_generate.assembly

- **Guard**: `SyncAggregateCollected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SyncAggregateCollected' in lodestar assembly. Cannot confirm.

### U-113: block_generate / block_generate.assembly

- **Guard**: `PreAltairNoSyncAggregate`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'PreAltairNoSyncAggregate' in lodestar assembly. Cannot confirm.

### U-114: block_generate / block_generate.assembly

- **Guard**: `SyncAggregateError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SyncAggregateError' in lodestar assembly. Cannot confirm.

### U-115: block_generate / block_generate.assembly

- **Guard**: `KzgCommitmentsGenerated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentsGenerated' in lodestar assembly. Cannot confirm.

### U-116: block_generate / block_generate.assembly

- **Guard**: `PreDenebNoBlobs`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'PreDenebNoBlobs' in lodestar assembly. Cannot confirm.

### U-117: block_generate / block_generate.assembly

- **Guard**: `KzgCommitmentError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentError' in lodestar assembly. Cannot confirm.

### U-118: block_generate / block_generate.assembly

- **Guard**: `BlockAssembled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockAssembled' in lodestar assembly. Cannot confirm.

### U-119: block_generate / block_generate.assembly

- **Guard**: `IsDenebActiveAndHasBlobs`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'IsDenebActiveAndHasBlobs' in lodestar assembly. Cannot confirm.

### U-120: block_generate / block_generate.assembly

- **Guard**: `AssemblyError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'AssemblyError' in lodestar assembly. Cannot confirm.

### U-121: block_generate / block_generate.assembly

- **Guard**: `BlobsAssembled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlobsAssembled' in lodestar assembly. Cannot confirm.

### U-122: block_generate / block_generate.assembly

- **Guard**: `NoBlobsToAssemble`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'NoBlobsToAssemble' in lodestar assembly. Cannot confirm.

### U-123: block_generate / block_generate.assembly

- **Guard**: `BlobAssemblyError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlobAssemblyError' in lodestar assembly. Cannot confirm.

### U-124: block_generate / block_generate.assembly

- **Guard**: `BlockContentsReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockContentsReady' in teku assembly. Cannot confirm.

### U-125: block_generate / block_generate.assembly

- **Guard**: `ContentsCollectionError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'ContentsCollectionError' in teku assembly. Cannot confirm.

### U-126: block_generate / block_generate.assembly

- **Guard**: `RandaoRevealComputed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'RandaoRevealComputed' in teku assembly. Cannot confirm.

### U-127: block_generate / block_generate.assembly

- **Guard**: `RandaoComputeError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'RandaoComputeError' in teku assembly. Cannot confirm.

### U-128: block_generate / block_generate.assembly

- **Guard**: `SyncAggregateCollected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'SyncAggregateCollected' in teku assembly. Cannot confirm.

### U-129: block_generate / block_generate.assembly

- **Guard**: `PreAltairNoSyncAggregate`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'PreAltairNoSyncAggregate' in teku assembly. Cannot confirm.

### U-130: block_generate / block_generate.assembly

- **Guard**: `SyncAggregateError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'SyncAggregateError' in teku assembly. Cannot confirm.

### U-131: block_generate / block_generate.assembly

- **Guard**: `KzgCommitmentsGenerated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentsGenerated' in teku assembly. Cannot confirm.

### U-132: block_generate / block_generate.assembly

- **Guard**: `PreDenebNoBlobs`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'PreDenebNoBlobs' in teku assembly. Cannot confirm.

### U-133: block_generate / block_generate.assembly

- **Guard**: `KzgCommitmentError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentError' in teku assembly. Cannot confirm.

### U-134: block_generate / block_generate.assembly

- **Guard**: `BlockAssembled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockAssembled' in teku assembly. Cannot confirm.

### U-135: block_generate / block_generate.assembly

- **Guard**: `IsDenebActiveAndHasBlobs`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'IsDenebActiveAndHasBlobs' in teku assembly. Cannot confirm.

### U-136: block_generate / block_generate.assembly

- **Guard**: `AssemblyError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'AssemblyError' in teku assembly. Cannot confirm.

### U-137: block_generate / block_generate.assembly

- **Guard**: `BlobsAssembled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlobsAssembled' in teku assembly. Cannot confirm.

### U-138: block_generate / block_generate.assembly

- **Guard**: `NoBlobsToAssemble`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'NoBlobsToAssemble' in teku assembly. Cannot confirm.

### U-139: block_generate / block_generate.assembly

- **Guard**: `BlobAssemblyError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `assembly` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlobAssemblyError' in teku assembly. Cannot confirm.

### U-140: block_generate / block_generate.execution_layer

- **Guard**: `PayloadIdReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'PayloadIdReceived' in grandine execution_layer. Cannot confirm.

### U-141: block_generate / block_generate.execution_layer

- **Guard**: `EngineForkchoiceUpdatedError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'EngineForkchoiceUpdatedError' in grandine execution_layer. Cannot confirm.

### U-142: block_generate / block_generate.execution_layer

- **Guard**: `EngineTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'EngineTimeout' in grandine execution_layer. Cannot confirm.

### U-143: block_generate / block_generate.execution_layer

- **Guard**: `BuilderPayloadReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderPayloadReady' in grandine execution_layer. Cannot confirm.

### U-144: block_generate / block_generate.execution_layer

- **Guard**: `BuilderPayloadError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderPayloadError' in grandine execution_layer. Cannot confirm.

### U-145: block_generate / block_generate.execution_layer

- **Guard**: `LocalPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadReceived' in grandine execution_layer. Cannot confirm.

### U-146: block_generate / block_generate.execution_layer

- **Guard**: `GetPayloadError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadError' in grandine execution_layer. Cannot confirm.

### U-147: block_generate / block_generate.execution_layer

- **Guard**: `GetPayloadTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadTimeout' in grandine execution_layer. Cannot confirm.

### U-148: block_generate / block_generate.execution_layer

- **Guard**: `PayloadIdReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'PayloadIdReceived' in lighthouse execution_layer. Cannot confirm.

### U-149: block_generate / block_generate.execution_layer

- **Guard**: `EngineForkchoiceUpdatedError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'EngineForkchoiceUpdatedError' in lighthouse execution_layer. Cannot confirm.

### U-150: block_generate / block_generate.execution_layer

- **Guard**: `EngineTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'EngineTimeout' in lighthouse execution_layer. Cannot confirm.

### U-151: block_generate / block_generate.execution_layer

- **Guard**: `BuilderPayloadReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderPayloadReady' in lighthouse execution_layer. Cannot confirm.

### U-152: block_generate / block_generate.execution_layer

- **Guard**: `BuilderPayloadError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderPayloadError' in lighthouse execution_layer. Cannot confirm.

### U-153: block_generate / block_generate.execution_layer

- **Guard**: `LocalPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadReceived' in lighthouse execution_layer. Cannot confirm.

### U-154: block_generate / block_generate.execution_layer

- **Guard**: `GetPayloadError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadError' in lighthouse execution_layer. Cannot confirm.

### U-155: block_generate / block_generate.execution_layer

- **Guard**: `GetPayloadTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadTimeout' in lighthouse execution_layer. Cannot confirm.

### U-156: block_generate / block_generate.execution_layer

- **Guard**: `PayloadIdReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'PayloadIdReceived' in lodestar execution_layer. Cannot confirm.

### U-157: block_generate / block_generate.execution_layer

- **Guard**: `EngineForkchoiceUpdatedError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'EngineForkchoiceUpdatedError' in lodestar execution_layer. Cannot confirm.

### U-158: block_generate / block_generate.execution_layer

- **Guard**: `EngineTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'EngineTimeout' in lodestar execution_layer. Cannot confirm.

### U-159: block_generate / block_generate.execution_layer

- **Guard**: `BuilderPayloadReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderPayloadReady' in lodestar execution_layer. Cannot confirm.

### U-160: block_generate / block_generate.execution_layer

- **Guard**: `BuilderPayloadError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderPayloadError' in lodestar execution_layer. Cannot confirm.

### U-161: block_generate / block_generate.execution_layer

- **Guard**: `LocalPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadReceived' in lodestar execution_layer. Cannot confirm.

### U-162: block_generate / block_generate.execution_layer

- **Guard**: `GetPayloadError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadError' in lodestar execution_layer. Cannot confirm.

### U-163: block_generate / block_generate.execution_layer

- **Guard**: `GetPayloadTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadTimeout' in lodestar execution_layer. Cannot confirm.

### U-164: block_generate / block_generate.execution_layer

- **Guard**: `PayloadIdReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'PayloadIdReceived' in teku execution_layer. Cannot confirm.

### U-165: block_generate / block_generate.execution_layer

- **Guard**: `EngineForkchoiceUpdatedError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'EngineForkchoiceUpdatedError' in teku execution_layer. Cannot confirm.

### U-166: block_generate / block_generate.execution_layer

- **Guard**: `EngineTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'EngineTimeout' in teku execution_layer. Cannot confirm.

### U-167: block_generate / block_generate.execution_layer

- **Guard**: `BuilderPayloadReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderPayloadReady' in teku execution_layer. Cannot confirm.

### U-168: block_generate / block_generate.execution_layer

- **Guard**: `BuilderPayloadError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderPayloadError' in teku execution_layer. Cannot confirm.

### U-169: block_generate / block_generate.execution_layer

- **Guard**: `LocalPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadReceived' in teku execution_layer. Cannot confirm.

### U-170: block_generate / block_generate.execution_layer

- **Guard**: `GetPayloadError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadError' in teku execution_layer. Cannot confirm.

### U-171: block_generate / block_generate.execution_layer

- **Guard**: `GetPayloadTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `execution_layer` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadTimeout' in teku execution_layer. Cannot confirm.

### U-172: block_generate / block_generate.builder

- **Guard**: `BuilderEnabled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderEnabled' in grandine builder. Cannot confirm.

### U-173: block_generate / block_generate.builder

- **Guard**: `BuilderDisabled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderDisabled' in grandine builder. Cannot confirm.

### U-174: block_generate / block_generate.builder

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in grandine builder. Cannot confirm.

### U-175: block_generate / block_generate.builder

- **Guard**: `BuilderBidReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidReceived' in grandine builder. Cannot confirm.

### U-176: block_generate / block_generate.builder

- **Guard**: `BuilderBidTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidTimeout' in grandine builder. Cannot confirm.

### U-177: block_generate / block_generate.builder

- **Guard**: `BuilderBidError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidError' in grandine builder. Cannot confirm.

### U-178: block_generate / block_generate.builder

- **Guard**: `BuilderBidIsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsValid' in grandine builder. Cannot confirm.

### U-179: block_generate / block_generate.builder

- **Guard**: `BuilderBidInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidInvalid' in grandine builder. Cannot confirm.

### U-180: block_generate / block_generate.builder

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsReceivedAndValid' in grandine builder. Cannot confirm.

### U-181: block_generate / block_generate.builder

- **Guard**: `LocalPayloadHigherValue`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadHigherValue' in grandine builder. Cannot confirm.

### U-182: block_generate / block_generate.builder

- **Guard**: `ConsecutiveFailuresBelowThreshold`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'ConsecutiveFailuresBelowThreshold' in grandine builder. Cannot confirm.

### U-183: block_generate / block_generate.builder

- **Guard**: `ConsecutiveFailuresExceedThreshold`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'ConsecutiveFailuresExceedThreshold' in grandine builder. Cannot confirm.

### U-184: block_generate / block_generate.builder

- **Guard**: `BuilderEnabled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderEnabled' in lighthouse builder. Cannot confirm.

### U-185: block_generate / block_generate.builder

- **Guard**: `BuilderDisabled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderDisabled' in lighthouse builder. Cannot confirm.

### U-186: block_generate / block_generate.builder

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in lighthouse builder. Cannot confirm.

### U-187: block_generate / block_generate.builder

- **Guard**: `BuilderBidReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidReceived' in lighthouse builder. Cannot confirm.

### U-188: block_generate / block_generate.builder

- **Guard**: `BuilderBidTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidTimeout' in lighthouse builder. Cannot confirm.

### U-189: block_generate / block_generate.builder

- **Guard**: `BuilderBidError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidError' in lighthouse builder. Cannot confirm.

### U-190: block_generate / block_generate.builder

- **Guard**: `BuilderBidIsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsValid' in lighthouse builder. Cannot confirm.

### U-191: block_generate / block_generate.builder

- **Guard**: `BuilderBidInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidInvalid' in lighthouse builder. Cannot confirm.

### U-192: block_generate / block_generate.builder

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsReceivedAndValid' in lighthouse builder. Cannot confirm.

### U-193: block_generate / block_generate.builder

- **Guard**: `LocalPayloadHigherValue`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadHigherValue' in lighthouse builder. Cannot confirm.

### U-194: block_generate / block_generate.builder

- **Guard**: `ConsecutiveFailuresBelowThreshold`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'ConsecutiveFailuresBelowThreshold' in lighthouse builder. Cannot confirm.

### U-195: block_generate / block_generate.builder

- **Guard**: `ConsecutiveFailuresExceedThreshold`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'ConsecutiveFailuresExceedThreshold' in lighthouse builder. Cannot confirm.

### U-196: block_generate / block_generate.builder

- **Guard**: `BuilderEnabled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderEnabled' in lodestar builder. Cannot confirm.

### U-197: block_generate / block_generate.builder

- **Guard**: `BuilderDisabled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderDisabled' in lodestar builder. Cannot confirm.

### U-198: block_generate / block_generate.builder

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in lodestar builder. Cannot confirm.

### U-199: block_generate / block_generate.builder

- **Guard**: `BuilderBidReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidReceived' in lodestar builder. Cannot confirm.

### U-200: block_generate / block_generate.builder

- **Guard**: `BuilderBidTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidTimeout' in lodestar builder. Cannot confirm.

### U-201: block_generate / block_generate.builder

- **Guard**: `BuilderBidError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidError' in lodestar builder. Cannot confirm.

### U-202: block_generate / block_generate.builder

- **Guard**: `BuilderBidIsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsValid' in lodestar builder. Cannot confirm.

### U-203: block_generate / block_generate.builder

- **Guard**: `BuilderBidInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidInvalid' in lodestar builder. Cannot confirm.

### U-204: block_generate / block_generate.builder

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsReceivedAndValid' in lodestar builder. Cannot confirm.

### U-205: block_generate / block_generate.builder

- **Guard**: `LocalPayloadHigherValue`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadHigherValue' in lodestar builder. Cannot confirm.

### U-206: block_generate / block_generate.builder

- **Guard**: `ConsecutiveFailuresBelowThreshold`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'ConsecutiveFailuresBelowThreshold' in lodestar builder. Cannot confirm.

### U-207: block_generate / block_generate.builder

- **Guard**: `ConsecutiveFailuresExceedThreshold`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'ConsecutiveFailuresExceedThreshold' in lodestar builder. Cannot confirm.

### U-208: block_generate / block_generate.builder

- **Guard**: `BuilderEnabled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderEnabled' in teku builder. Cannot confirm.

### U-209: block_generate / block_generate.builder

- **Guard**: `BuilderDisabled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderDisabled' in teku builder. Cannot confirm.

### U-210: block_generate / block_generate.builder

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in teku builder. Cannot confirm.

### U-211: block_generate / block_generate.builder

- **Guard**: `BuilderBidReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidReceived' in teku builder. Cannot confirm.

### U-212: block_generate / block_generate.builder

- **Guard**: `BuilderBidTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidTimeout' in teku builder. Cannot confirm.

### U-213: block_generate / block_generate.builder

- **Guard**: `BuilderBidError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidError' in teku builder. Cannot confirm.

### U-214: block_generate / block_generate.builder

- **Guard**: `BuilderBidIsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsValid' in teku builder. Cannot confirm.

### U-215: block_generate / block_generate.builder

- **Guard**: `BuilderBidInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidInvalid' in teku builder. Cannot confirm.

### U-216: block_generate / block_generate.builder

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsReceivedAndValid' in teku builder. Cannot confirm.

### U-217: block_generate / block_generate.builder

- **Guard**: `LocalPayloadHigherValue`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadHigherValue' in teku builder. Cannot confirm.

### U-218: block_generate / block_generate.builder

- **Guard**: `ConsecutiveFailuresBelowThreshold`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'ConsecutiveFailuresBelowThreshold' in teku builder. Cannot confirm.

### U-219: block_generate / block_generate.builder

- **Guard**: `ConsecutiveFailuresExceedThreshold`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder` in workflow `block_generate` exists in prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'ConsecutiveFailuresExceedThreshold' in teku builder. Cannot confirm.

### U-220: block_generate / block_generate.signing

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, signing, BlockIsNotSlashable) present in prysm but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in teku/prysm signing. Cannot confirm.

### U-221: block_generate / block_generate.signing

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, signing, BlockIsSlashable) present in prysm but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in teku/prysm signing. Cannot confirm.

### U-222: block_generate / block_generate.signing

- **Guard**: `SigningError`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, signing, SigningError) present in prysm but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'SigningError' in teku/prysm signing. Cannot confirm.

### U-223: block_generate / block_generate.signing

- **Guard**: `SlashingProtectionRecorded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, signing, SlashingProtectionRecorded) present in prysm but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'SlashingProtectionRecorded' in teku/prysm signing. Cannot confirm.

### U-224: block_generate / block_generate.signing

- **Guard**: `SlashingDBError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, signing, SlashingDBError) present in prysm but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'SlashingDBError' in teku/prysm signing. Cannot confirm.

### U-225: block_generate / block_generate.signing

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in grandine signing. Cannot confirm.

### U-226: block_generate / block_generate.signing

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in grandine signing. Cannot confirm.

### U-227: block_generate / block_generate.signing

- **Guard**: `SlashingDBError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlashingDBError' in grandine signing. Cannot confirm.

### U-228: block_generate / block_generate.signing

- **Guard**: `BlockSigned`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockSigned' in grandine signing. Cannot confirm.

### U-229: block_generate / block_generate.signing

- **Guard**: `SigningError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SigningError' in grandine signing. Cannot confirm.

### U-230: block_generate / block_generate.signing

- **Guard**: `SlashingProtectionRecorded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlashingProtectionRecorded' in grandine signing. Cannot confirm.

### U-231: block_generate / block_generate.signing

- **Guard**: `SlashingDBError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlashingDBError' in grandine signing. Cannot confirm.

### U-232: block_generate / block_generate.signing

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in lighthouse signing. Cannot confirm.

### U-233: block_generate / block_generate.signing

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in lighthouse signing. Cannot confirm.

### U-234: block_generate / block_generate.signing

- **Guard**: `SlashingDBError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SlashingDBError' in lighthouse signing. Cannot confirm.

### U-235: block_generate / block_generate.signing

- **Guard**: `BlockSigned`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockSigned' in lighthouse signing. Cannot confirm.

### U-236: block_generate / block_generate.signing

- **Guard**: `SigningError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SigningError' in lighthouse signing. Cannot confirm.

### U-237: block_generate / block_generate.signing

- **Guard**: `SlashingProtectionRecorded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SlashingProtectionRecorded' in lighthouse signing. Cannot confirm.

### U-238: block_generate / block_generate.signing

- **Guard**: `SlashingDBError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SlashingDBError' in lighthouse signing. Cannot confirm.

### U-239: block_generate / block_generate.signing

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in lodestar signing. Cannot confirm.

### U-240: block_generate / block_generate.signing

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in lodestar signing. Cannot confirm.

### U-241: block_generate / block_generate.signing

- **Guard**: `SlashingDBError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SlashingDBError' in lodestar signing. Cannot confirm.

### U-242: block_generate / block_generate.signing

- **Guard**: `BlockSigned`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockSigned' in lodestar signing. Cannot confirm.

### U-243: block_generate / block_generate.signing

- **Guard**: `SigningError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SigningError' in lodestar signing. Cannot confirm.

### U-244: block_generate / block_generate.signing

- **Guard**: `SlashingProtectionRecorded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SlashingProtectionRecorded' in lodestar signing. Cannot confirm.

### U-245: block_generate / block_generate.signing

- **Guard**: `SlashingDBError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `signing` in workflow `block_generate` exists in prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SlashingDBError' in lodestar signing. Cannot confirm.

### U-246: block_generate / block_generate.broadcast

- **Guard**: `NoBlobsToBroadcast`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, broadcast, NoBlobsToBroadcast) present in lighthouse but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'NoBlobsToBroadcast' in teku broadcast. Cannot confirm.

### U-247: block_generate / block_generate.broadcast

- **Guard**: `BlockSubmitted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `broadcast` in workflow `block_generate` exists in lighthouse, prysm, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockSubmitted' in grandine broadcast. Cannot confirm.

### U-248: block_generate / block_generate.broadcast

- **Guard**: `BlockSubmitError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `broadcast` in workflow `block_generate` exists in lighthouse, prysm, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockSubmitError' in grandine broadcast. Cannot confirm.

### U-249: block_generate / block_generate.broadcast

- **Guard**: `BlobsBroadcast`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `broadcast` in workflow `block_generate` exists in lighthouse, prysm, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlobsBroadcast' in grandine broadcast. Cannot confirm.

### U-250: block_generate / block_generate.broadcast

- **Guard**: `NoBlobsToBroadcast`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `broadcast` in workflow `block_generate` exists in lighthouse, prysm, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'NoBlobsToBroadcast' in grandine broadcast. Cannot confirm.

### U-251: block_generate / block_generate.broadcast

- **Guard**: `BlobBroadcastError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `broadcast` in workflow `block_generate` exists in lighthouse, prysm, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlobBroadcastError' in grandine broadcast. Cannot confirm.

### U-252: block_generate / block_generate.broadcast

- **Guard**: `BlockSubmitted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `broadcast` in workflow `block_generate` exists in lighthouse, prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockSubmitted' in lodestar broadcast. Cannot confirm.

### U-253: block_generate / block_generate.broadcast

- **Guard**: `BlockSubmitError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `broadcast` in workflow `block_generate` exists in lighthouse, prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockSubmitError' in lodestar broadcast. Cannot confirm.

### U-254: block_generate / block_generate.broadcast

- **Guard**: `BlobsBroadcast`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `broadcast` in workflow `block_generate` exists in lighthouse, prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlobsBroadcast' in lodestar broadcast. Cannot confirm.

### U-255: block_generate / block_generate.broadcast

- **Guard**: `NoBlobsToBroadcast`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `broadcast` in workflow `block_generate` exists in lighthouse, prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'NoBlobsToBroadcast' in lodestar broadcast. Cannot confirm.

### U-256: block_generate / block_generate.broadcast

- **Guard**: `BlobBroadcastError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `broadcast` in workflow `block_generate` exists in lighthouse, prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlobBroadcastError' in lodestar broadcast. Cannot confirm.

### U-257: block_generate / block_generate.initial

- **Guard**: `ProposerDutyReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `initial` in workflow `block_generate` exists in grandine, lighthouse, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'ProposerDutyReceived' in prysm initial. Cannot confirm.

### U-258: block_generate / block_generate.initial

- **Guard**: `NoProposerDutyForSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `initial` in workflow `block_generate` exists in grandine, lighthouse, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'NoProposerDutyForSlot' in prysm initial. Cannot confirm.

### U-259: block_generate / block_generate.duty_resolution

- **Guard**: `ProposerDutyFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `duty_resolution` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'ProposerDutyFetched' in grandine duty_resolution. Cannot confirm.

### U-260: block_generate / block_generate.duty_resolution

- **Guard**: `NOT ProposerDutyFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `duty_resolution` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'NOT ProposerDutyFetched' in grandine duty_resolution. Cannot confirm.

### U-261: block_generate / block_generate.duty_resolution

- **Guard**: `ProposerDutyFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `duty_resolution` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'ProposerDutyFetched' in lodestar duty_resolution. Cannot confirm.

### U-262: block_generate / block_generate.duty_resolution

- **Guard**: `NOT ProposerDutyFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `duty_resolution` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'NOT ProposerDutyFetched' in lodestar duty_resolution. Cannot confirm.

### U-263: block_generate / block_generate.duty_resolution

- **Guard**: `ProposerDutyFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `duty_resolution` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'ProposerDutyFetched' in prysm duty_resolution. Cannot confirm.

### U-264: block_generate / block_generate.duty_resolution

- **Guard**: `NOT ProposerDutyFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `duty_resolution` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'NOT ProposerDutyFetched' in prysm duty_resolution. Cannot confirm.

### U-265: block_generate / block_generate.duty_resolution

- **Guard**: `ProposerDutyFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `duty_resolution` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'ProposerDutyFetched' in teku duty_resolution. Cannot confirm.

### U-266: block_generate / block_generate.duty_resolution

- **Guard**: `NOT ProposerDutyFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `duty_resolution` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'NOT ProposerDutyFetched' in teku duty_resolution. Cannot confirm.

### U-267: block_generate / block_generate.timing_check

- **Guard**: `SlotWithinProposalWindow`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `timing_check` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlotWithinProposalWindow' in grandine timing_check. Cannot confirm.

### U-268: block_generate / block_generate.timing_check

- **Guard**: `SlotAlreadyExpired`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `timing_check` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlotAlreadyExpired' in grandine timing_check. Cannot confirm.

### U-269: block_generate / block_generate.timing_check

- **Guard**: `SlotWithinProposalWindow`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `timing_check` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SlotWithinProposalWindow' in lodestar timing_check. Cannot confirm.

### U-270: block_generate / block_generate.timing_check

- **Guard**: `SlotAlreadyExpired`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `timing_check` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SlotAlreadyExpired' in lodestar timing_check. Cannot confirm.

### U-271: block_generate / block_generate.timing_check

- **Guard**: `SlotWithinProposalWindow`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `timing_check` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'SlotWithinProposalWindow' in prysm timing_check. Cannot confirm.

### U-272: block_generate / block_generate.timing_check

- **Guard**: `SlotAlreadyExpired`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `timing_check` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'SlotAlreadyExpired' in prysm timing_check. Cannot confirm.

### U-273: block_generate / block_generate.timing_check

- **Guard**: `SlotWithinProposalWindow`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `timing_check` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'SlotWithinProposalWindow' in teku timing_check. Cannot confirm.

### U-274: block_generate / block_generate.timing_check

- **Guard**: `SlotAlreadyExpired`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `timing_check` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'SlotAlreadyExpired' in teku timing_check. Cannot confirm.

### U-275: block_generate / block_generate.engine_api

- **Guard**: `EngineApiAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'EngineApiAvailable' in grandine engine_api. Cannot confirm.

### U-276: block_generate / block_generate.engine_api

- **Guard**: `EngineApiUnavailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'EngineApiUnavailable' in grandine engine_api. Cannot confirm.

### U-277: block_generate / block_generate.engine_api

- **Guard**: `EngineForkChoiceUpdatedSucceeded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'EngineForkChoiceUpdatedSucceeded' in grandine engine_api. Cannot confirm.

### U-278: block_generate / block_generate.engine_api

- **Guard**: `EngineForkChoiceUpdatedFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'EngineForkChoiceUpdatedFailed' in grandine engine_api. Cannot confirm.

### U-279: block_generate / block_generate.engine_api

- **Guard**: `EngineGetPayloadSucceeded AND BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for composite guard in grandine engine_api. Cannot confirm.

### U-280: block_generate / block_generate.engine_api

- **Guard**: `EngineGetPayloadSucceeded AND NOT BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for composite guard in grandine engine_api. Cannot confirm.

### U-281: block_generate / block_generate.engine_api

- **Guard**: `EngineGetPayloadTimedOutOrFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'EngineGetPayloadTimedOutOrFailed' in grandine engine_api. Cannot confirm.

### U-282: block_generate / block_generate.engine_api

- **Guard**: `EngineApiAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'EngineApiAvailable' in lodestar engine_api. Cannot confirm.

### U-283: block_generate / block_generate.engine_api

- **Guard**: `EngineApiUnavailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'EngineApiUnavailable' in lodestar engine_api. Cannot confirm.

### U-284: block_generate / block_generate.engine_api

- **Guard**: `EngineForkChoiceUpdatedSucceeded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'EngineForkChoiceUpdatedSucceeded' in lodestar engine_api. Cannot confirm.

### U-285: block_generate / block_generate.engine_api

- **Guard**: `EngineForkChoiceUpdatedFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'EngineForkChoiceUpdatedFailed' in lodestar engine_api. Cannot confirm.

### U-286: block_generate / block_generate.engine_api

- **Guard**: `EngineGetPayloadSucceeded AND BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for composite guard in lodestar engine_api. Cannot confirm.

### U-287: block_generate / block_generate.engine_api

- **Guard**: `EngineGetPayloadSucceeded AND NOT BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for composite guard in lodestar engine_api. Cannot confirm.

### U-288: block_generate / block_generate.engine_api

- **Guard**: `EngineGetPayloadTimedOutOrFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'EngineGetPayloadTimedOutOrFailed' in lodestar engine_api. Cannot confirm.

### U-289: block_generate / block_generate.engine_api

- **Guard**: `EngineApiAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'EngineApiAvailable' in prysm engine_api. Cannot confirm.

### U-290: block_generate / block_generate.engine_api

- **Guard**: `EngineApiUnavailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'EngineApiUnavailable' in prysm engine_api. Cannot confirm.

### U-291: block_generate / block_generate.engine_api

- **Guard**: `EngineForkChoiceUpdatedSucceeded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'EngineForkChoiceUpdatedSucceeded' in prysm engine_api. Cannot confirm.

### U-292: block_generate / block_generate.engine_api

- **Guard**: `EngineForkChoiceUpdatedFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'EngineForkChoiceUpdatedFailed' in prysm engine_api. Cannot confirm.

### U-293: block_generate / block_generate.engine_api

- **Guard**: `EngineGetPayloadSucceeded AND BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for composite guard in prysm engine_api. Cannot confirm.

### U-294: block_generate / block_generate.engine_api

- **Guard**: `EngineGetPayloadSucceeded AND NOT BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for composite guard in prysm engine_api. Cannot confirm.

### U-295: block_generate / block_generate.engine_api

- **Guard**: `EngineGetPayloadTimedOutOrFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'EngineGetPayloadTimedOutOrFailed' in prysm engine_api. Cannot confirm.

### U-296: block_generate / block_generate.engine_api

- **Guard**: `EngineApiAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'EngineApiAvailable' in teku engine_api. Cannot confirm.

### U-297: block_generate / block_generate.engine_api

- **Guard**: `EngineApiUnavailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'EngineApiUnavailable' in teku engine_api. Cannot confirm.

### U-298: block_generate / block_generate.engine_api

- **Guard**: `EngineForkChoiceUpdatedSucceeded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'EngineForkChoiceUpdatedSucceeded' in teku engine_api. Cannot confirm.

### U-299: block_generate / block_generate.engine_api

- **Guard**: `EngineForkChoiceUpdatedFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'EngineForkChoiceUpdatedFailed' in teku engine_api. Cannot confirm.

### U-300: block_generate / block_generate.engine_api

- **Guard**: `EngineGetPayloadSucceeded AND BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for composite guard in teku engine_api. Cannot confirm.

### U-301: block_generate / block_generate.engine_api

- **Guard**: `EngineGetPayloadSucceeded AND NOT BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for composite guard in teku engine_api. Cannot confirm.

### U-302: block_generate / block_generate.engine_api

- **Guard**: `EngineGetPayloadTimedOutOrFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'EngineGetPayloadTimedOutOrFailed' in teku engine_api. Cannot confirm.

### U-303: block_generate / block_generate.fork_choice

- **Guard**: `ForkChoiceHeadValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `fork_choice` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'ForkChoiceHeadValid' in grandine fork_choice. Cannot confirm.

### U-304: block_generate / block_generate.fork_choice

- **Guard**: `NOT ForkChoiceHeadValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `fork_choice` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'NOT ForkChoiceHeadValid' in grandine fork_choice. Cannot confirm.

### U-305: block_generate / block_generate.fork_choice

- **Guard**: `ForkChoiceHeadValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `fork_choice` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'ForkChoiceHeadValid' in lodestar fork_choice. Cannot confirm.

### U-306: block_generate / block_generate.fork_choice

- **Guard**: `NOT ForkChoiceHeadValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `fork_choice` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'NOT ForkChoiceHeadValid' in lodestar fork_choice. Cannot confirm.

### U-307: block_generate / block_generate.fork_choice

- **Guard**: `ForkChoiceHeadValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `fork_choice` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'ForkChoiceHeadValid' in prysm fork_choice. Cannot confirm.

### U-308: block_generate / block_generate.fork_choice

- **Guard**: `NOT ForkChoiceHeadValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `fork_choice` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'NOT ForkChoiceHeadValid' in prysm fork_choice. Cannot confirm.

### U-309: block_generate / block_generate.fork_choice

- **Guard**: `ForkChoiceHeadValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `fork_choice` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'ForkChoiceHeadValid' in teku fork_choice. Cannot confirm.

### U-310: block_generate / block_generate.fork_choice

- **Guard**: `NOT ForkChoiceHeadValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `fork_choice` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'NOT ForkChoiceHeadValid' in teku fork_choice. Cannot confirm.

### U-311: block_generate / block_generate.block_preparation

- **Guard**: `GraffitiFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `block_preparation` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'GraffitiFetched' in grandine block_preparation. Cannot confirm.

### U-312: block_generate / block_generate.block_preparation

- **Guard**: `GraffitiFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `block_preparation` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'GraffitiFetched' in lodestar block_preparation. Cannot confirm.

### U-313: block_generate / block_generate.block_preparation

- **Guard**: `GraffitiFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `block_preparation` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'GraffitiFetched' in prysm block_preparation. Cannot confirm.

### U-314: block_generate / block_generate.block_preparation

- **Guard**: `GraffitiFetched`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `block_preparation` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'GraffitiFetched' in teku block_preparation. Cannot confirm.

### U-315: block_generate / block_generate.circuit_breaker

- **Guard**: `BuilderCircuitBreakerNotTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `circuit_breaker` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderCircuitBreakerNotTripped' in grandine circuit_breaker. Cannot confirm.

### U-316: block_generate / block_generate.circuit_breaker

- **Guard**: `BuilderCircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `circuit_breaker` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderCircuitBreakerTripped' in grandine circuit_breaker. Cannot confirm.

### U-317: block_generate / block_generate.circuit_breaker

- **Guard**: `BuilderCircuitBreakerNotTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `circuit_breaker` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderCircuitBreakerNotTripped' in lodestar circuit_breaker. Cannot confirm.

### U-318: block_generate / block_generate.circuit_breaker

- **Guard**: `BuilderCircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `circuit_breaker` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderCircuitBreakerTripped' in lodestar circuit_breaker. Cannot confirm.

### U-319: block_generate / block_generate.circuit_breaker

- **Guard**: `BuilderCircuitBreakerNotTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `circuit_breaker` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderCircuitBreakerNotTripped' in prysm circuit_breaker. Cannot confirm.

### U-320: block_generate / block_generate.circuit_breaker

- **Guard**: `BuilderCircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `circuit_breaker` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderCircuitBreakerTripped' in prysm circuit_breaker. Cannot confirm.

### U-321: block_generate / block_generate.circuit_breaker

- **Guard**: `BuilderCircuitBreakerNotTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `circuit_breaker` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderCircuitBreakerNotTripped' in teku circuit_breaker. Cannot confirm.

### U-322: block_generate / block_generate.circuit_breaker

- **Guard**: `BuilderCircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `circuit_breaker` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderCircuitBreakerTripped' in teku circuit_breaker. Cannot confirm.

### U-323: block_generate / block_generate.builder_config

- **Guard**: `BuilderApiEnabledAndConfigured`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder_config` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderApiEnabledAndConfigured' in grandine builder_config. Cannot confirm.

### U-324: block_generate / block_generate.builder_config

- **Guard**: `NOT BuilderApiEnabledAndConfigured`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder_config` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'NOT BuilderApiEnabledAndConfigured' in grandine builder_config. Cannot confirm.

### U-325: block_generate / block_generate.builder_config

- **Guard**: `BuilderApiEnabledAndConfigured`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder_config` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderApiEnabledAndConfigured' in lodestar builder_config. Cannot confirm.

### U-326: block_generate / block_generate.builder_config

- **Guard**: `NOT BuilderApiEnabledAndConfigured`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder_config` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'NOT BuilderApiEnabledAndConfigured' in lodestar builder_config. Cannot confirm.

### U-327: block_generate / block_generate.builder_config

- **Guard**: `BuilderApiEnabledAndConfigured`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `builder_config` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderApiEnabledAndConfigured' in prysm builder_config. Cannot confirm.

### U-328: block_generate / block_generate.builder_config

- **Guard**: `NOT BuilderApiEnabledAndConfigured`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `builder_config` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'NOT BuilderApiEnabledAndConfigured' in prysm builder_config. Cannot confirm.

### U-329: block_generate / block_generate.builder_config

- **Guard**: `BuilderApiEnabledAndConfigured`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder_config` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderApiEnabledAndConfigured' in teku builder_config. Cannot confirm.

### U-330: block_generate / block_generate.builder_config

- **Guard**: `NOT BuilderApiEnabledAndConfigured`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder_config` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'NOT BuilderApiEnabledAndConfigured' in teku builder_config. Cannot confirm.

### U-331: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsReceivedAndValid' in grandine builder_api. Cannot confirm.

### U-332: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidFetchFailedOrTimedOut`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidFetchFailedOrTimedOut' in grandine builder_api. Cannot confirm.

### U-333: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValid' in grandine builder_api. Cannot confirm.

### U-334: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidInvalid' in grandine builder_api. Cannot confirm.

### U-335: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsReceivedAndValid' in lodestar builder_api. Cannot confirm.

### U-336: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidFetchFailedOrTimedOut`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidFetchFailedOrTimedOut' in lodestar builder_api. Cannot confirm.

### U-337: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValid' in lodestar builder_api. Cannot confirm.

### U-338: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidInvalid' in lodestar builder_api. Cannot confirm.

### U-339: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsReceivedAndValid' in prysm builder_api. Cannot confirm.

### U-340: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidFetchFailedOrTimedOut`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidFetchFailedOrTimedOut' in prysm builder_api. Cannot confirm.

### U-341: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValid' in prysm builder_api. Cannot confirm.

### U-342: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidInvalid' in prysm builder_api. Cannot confirm.

### U-343: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsReceivedAndValid' in teku builder_api. Cannot confirm.

### U-344: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidFetchFailedOrTimedOut`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidFetchFailedOrTimedOut' in teku builder_api. Cannot confirm.

### U-345: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValid' in teku builder_api. Cannot confirm.

### U-346: block_generate / block_generate.builder_api

- **Guard**: `BuilderBidInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder_api` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidInvalid' in teku builder_api. Cannot confirm.

### U-347: block_generate / block_generate.builder_selection

- **Guard**: `BuilderBidValueExceedsLocalPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder_selection` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValueExceedsLocalPayload' in grandine builder_selection. Cannot confirm.

### U-348: block_generate / block_generate.builder_selection

- **Guard**: `NOT BuilderBidValueExceedsLocalPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder_selection` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'NOT BuilderBidValueExceedsLocalPayload' in grandine builder_selection. Cannot confirm.

### U-349: block_generate / block_generate.builder_selection

- **Guard**: `ExecutionLayerPayloadReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `builder_selection` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'ExecutionLayerPayloadReady' in grandine builder_selection. Cannot confirm.

### U-350: block_generate / block_generate.builder_selection

- **Guard**: `BuilderBidValueExceedsLocalPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder_selection` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValueExceedsLocalPayload' in lodestar builder_selection. Cannot confirm.

### U-351: block_generate / block_generate.builder_selection

- **Guard**: `NOT BuilderBidValueExceedsLocalPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder_selection` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'NOT BuilderBidValueExceedsLocalPayload' in lodestar builder_selection. Cannot confirm.

### U-352: block_generate / block_generate.builder_selection

- **Guard**: `ExecutionLayerPayloadReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `builder_selection` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'ExecutionLayerPayloadReady' in lodestar builder_selection. Cannot confirm.

### U-353: block_generate / block_generate.builder_selection

- **Guard**: `BuilderBidValueExceedsLocalPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `builder_selection` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValueExceedsLocalPayload' in prysm builder_selection. Cannot confirm.

### U-354: block_generate / block_generate.builder_selection

- **Guard**: `NOT BuilderBidValueExceedsLocalPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `builder_selection` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'NOT BuilderBidValueExceedsLocalPayload' in prysm builder_selection. Cannot confirm.

### U-355: block_generate / block_generate.builder_selection

- **Guard**: `ExecutionLayerPayloadReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `builder_selection` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'ExecutionLayerPayloadReady' in prysm builder_selection. Cannot confirm.

### U-356: block_generate / block_generate.builder_selection

- **Guard**: `BuilderBidValueExceedsLocalPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder_selection` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValueExceedsLocalPayload' in teku builder_selection. Cannot confirm.

### U-357: block_generate / block_generate.builder_selection

- **Guard**: `NOT BuilderBidValueExceedsLocalPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder_selection` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'NOT BuilderBidValueExceedsLocalPayload' in teku builder_selection. Cannot confirm.

### U-358: block_generate / block_generate.builder_selection

- **Guard**: `ExecutionLayerPayloadReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `builder_selection` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'ExecutionLayerPayloadReady' in teku builder_selection. Cannot confirm.

### U-359: block_generate / block_generate.block_assembly

- **Guard**: `AttestationsCollected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'AttestationsCollected' in grandine block_assembly. Cannot confirm.

### U-360: block_generate / block_generate.block_assembly

- **Guard**: `DepositsCollected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'DepositsCollected' in grandine block_assembly. Cannot confirm.

### U-361: block_generate / block_generate.block_assembly

- **Guard**: `VoluntaryExitsIncluded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'VoluntaryExitsIncluded' in grandine block_assembly. Cannot confirm.

### U-362: block_generate / block_generate.block_assembly

- **Guard**: `SlashingsIncluded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlashingsIncluded' in grandine block_assembly. Cannot confirm.

### U-363: block_generate / block_generate.block_assembly

- **Guard**: `BlockFullyAssembled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockFullyAssembled' in grandine block_assembly. Cannot confirm.

### U-364: block_generate / block_generate.block_assembly

- **Guard**: `BlockAssemblyFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockAssemblyFailed' in grandine block_assembly. Cannot confirm.

### U-365: block_generate / block_generate.block_assembly

- **Guard**: `AttestationsCollected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'AttestationsCollected' in lodestar block_assembly. Cannot confirm.

### U-366: block_generate / block_generate.block_assembly

- **Guard**: `DepositsCollected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'DepositsCollected' in lodestar block_assembly. Cannot confirm.

### U-367: block_generate / block_generate.block_assembly

- **Guard**: `VoluntaryExitsIncluded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'VoluntaryExitsIncluded' in lodestar block_assembly. Cannot confirm.

### U-368: block_generate / block_generate.block_assembly

- **Guard**: `SlashingsIncluded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SlashingsIncluded' in lodestar block_assembly. Cannot confirm.

### U-369: block_generate / block_generate.block_assembly

- **Guard**: `BlockFullyAssembled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockFullyAssembled' in lodestar block_assembly. Cannot confirm.

### U-370: block_generate / block_generate.block_assembly

- **Guard**: `BlockAssemblyFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockAssemblyFailed' in lodestar block_assembly. Cannot confirm.

### U-371: block_generate / block_generate.block_assembly

- **Guard**: `AttestationsCollected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'AttestationsCollected' in prysm block_assembly. Cannot confirm.

### U-372: block_generate / block_generate.block_assembly

- **Guard**: `DepositsCollected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'DepositsCollected' in prysm block_assembly. Cannot confirm.

### U-373: block_generate / block_generate.block_assembly

- **Guard**: `VoluntaryExitsIncluded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'VoluntaryExitsIncluded' in prysm block_assembly. Cannot confirm.

### U-374: block_generate / block_generate.block_assembly

- **Guard**: `SlashingsIncluded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'SlashingsIncluded' in prysm block_assembly. Cannot confirm.

### U-375: block_generate / block_generate.block_assembly

- **Guard**: `BlockFullyAssembled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockFullyAssembled' in prysm block_assembly. Cannot confirm.

### U-376: block_generate / block_generate.block_assembly

- **Guard**: `BlockAssemblyFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockAssemblyFailed' in prysm block_assembly. Cannot confirm.

### U-377: block_generate / block_generate.block_assembly

- **Guard**: `AttestationsCollected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'AttestationsCollected' in teku block_assembly. Cannot confirm.

### U-378: block_generate / block_generate.block_assembly

- **Guard**: `DepositsCollected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'DepositsCollected' in teku block_assembly. Cannot confirm.

### U-379: block_generate / block_generate.block_assembly

- **Guard**: `VoluntaryExitsIncluded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'VoluntaryExitsIncluded' in teku block_assembly. Cannot confirm.

### U-380: block_generate / block_generate.block_assembly

- **Guard**: `SlashingsIncluded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'SlashingsIncluded' in teku block_assembly. Cannot confirm.

### U-381: block_generate / block_generate.block_assembly

- **Guard**: `BlockFullyAssembled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockFullyAssembled' in teku block_assembly. Cannot confirm.

### U-382: block_generate / block_generate.block_assembly

- **Guard**: `BlockAssemblyFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `block_assembly` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockAssemblyFailed' in teku block_assembly. Cannot confirm.

### U-383: block_generate / block_generate.fork_boundary

- **Guard**: `IsPostDenebFork`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, fork_boundary, IsPostDenebFork) present in lighthouse but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'IsPostDenebFork' in teku fork_boundary. Cannot confirm.

### U-384: block_generate / block_generate.fork_boundary

- **Guard**: `IsPostAltairFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'IsPostAltairFork' in grandine fork_boundary. Cannot confirm.

### U-385: block_generate / block_generate.fork_boundary

- **Guard**: `NOT IsPostAltairFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'NOT IsPostAltairFork' in grandine fork_boundary. Cannot confirm.

### U-386: block_generate / block_generate.fork_boundary

- **Guard**: `IsPostDenebFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'IsPostDenebFork' in grandine fork_boundary. Cannot confirm.

### U-387: block_generate / block_generate.fork_boundary

- **Guard**: `NOT IsPostDenebFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'NOT IsPostDenebFork' in grandine fork_boundary. Cannot confirm.

### U-388: block_generate / block_generate.fork_boundary

- **Guard**: `IsPostDenebFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'IsPostDenebFork' in grandine fork_boundary. Cannot confirm.

### U-389: block_generate / block_generate.fork_boundary

- **Guard**: `NOT IsPostDenebFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'NOT IsPostDenebFork' in grandine fork_boundary. Cannot confirm.

### U-390: block_generate / block_generate.fork_boundary

- **Guard**: `IsPostAltairFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'IsPostAltairFork' in lodestar fork_boundary. Cannot confirm.

### U-391: block_generate / block_generate.fork_boundary

- **Guard**: `NOT IsPostAltairFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'NOT IsPostAltairFork' in lodestar fork_boundary. Cannot confirm.

### U-392: block_generate / block_generate.fork_boundary

- **Guard**: `IsPostDenebFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'IsPostDenebFork' in lodestar fork_boundary. Cannot confirm.

### U-393: block_generate / block_generate.fork_boundary

- **Guard**: `NOT IsPostDenebFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'NOT IsPostDenebFork' in lodestar fork_boundary. Cannot confirm.

### U-394: block_generate / block_generate.fork_boundary

- **Guard**: `IsPostDenebFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'IsPostDenebFork' in lodestar fork_boundary. Cannot confirm.

### U-395: block_generate / block_generate.fork_boundary

- **Guard**: `NOT IsPostDenebFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'NOT IsPostDenebFork' in lodestar fork_boundary. Cannot confirm.

### U-396: block_generate / block_generate.fork_boundary

- **Guard**: `IsPostAltairFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'IsPostAltairFork' in prysm fork_boundary. Cannot confirm.

### U-397: block_generate / block_generate.fork_boundary

- **Guard**: `NOT IsPostAltairFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'NOT IsPostAltairFork' in prysm fork_boundary. Cannot confirm.

### U-398: block_generate / block_generate.fork_boundary

- **Guard**: `IsPostDenebFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'IsPostDenebFork' in prysm fork_boundary. Cannot confirm.

### U-399: block_generate / block_generate.fork_boundary

- **Guard**: `NOT IsPostDenebFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'NOT IsPostDenebFork' in prysm fork_boundary. Cannot confirm.

### U-400: block_generate / block_generate.fork_boundary

- **Guard**: `IsPostDenebFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'IsPostDenebFork' in prysm fork_boundary. Cannot confirm.

### U-401: block_generate / block_generate.fork_boundary

- **Guard**: `NOT IsPostDenebFork`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `fork_boundary` in workflow `block_generate` exists in lighthouse, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'NOT IsPostDenebFork' in prysm fork_boundary. Cannot confirm.

### U-402: block_generate / block_generate.slashing_protection

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `slashing_protection` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in grandine slashing_protection. Cannot confirm.

### U-403: block_generate / block_generate.slashing_protection

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `slashing_protection` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in grandine slashing_protection. Cannot confirm.

### U-404: block_generate / block_generate.slashing_protection

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `slashing_protection` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in lodestar slashing_protection. Cannot confirm.

### U-405: block_generate / block_generate.slashing_protection

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `slashing_protection` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in lodestar slashing_protection. Cannot confirm.

### U-406: block_generate / block_generate.slashing_protection

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `slashing_protection` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in prysm slashing_protection. Cannot confirm.

### U-407: block_generate / block_generate.slashing_protection

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `slashing_protection` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in prysm slashing_protection. Cannot confirm.

### U-408: block_generate / block_generate.slashing_protection

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `slashing_protection` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in teku slashing_protection. Cannot confirm.

### U-409: block_generate / block_generate.slashing_protection

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `slashing_protection` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in teku slashing_protection. Cannot confirm.

### U-410: block_generate / block_generate.signature

- **Guard**: `BlockSignatureValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `signature` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockSignatureValid' in grandine signature. Cannot confirm.

### U-411: block_generate / block_generate.signature

- **Guard**: `BlockSignatureFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `signature` in workflow `block_generate` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockSignatureFailed' in grandine signature. Cannot confirm.

### U-412: block_generate / block_generate.signature

- **Guard**: `BlockSignatureValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `signature` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockSignatureValid' in lodestar signature. Cannot confirm.

### U-413: block_generate / block_generate.signature

- **Guard**: `BlockSignatureFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `signature` in workflow `block_generate` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockSignatureFailed' in lodestar signature. Cannot confirm.

### U-414: block_generate / block_generate.signature

- **Guard**: `BlockSignatureValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `signature` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockSignatureValid' in prysm signature. Cannot confirm.

### U-415: block_generate / block_generate.signature

- **Guard**: `BlockSignatureFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `signature` in workflow `block_generate` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockSignatureFailed' in prysm signature. Cannot confirm.

### U-416: block_generate / block_generate.signature

- **Guard**: `BlockSignatureValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `signature` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockSignatureValid' in teku signature. Cannot confirm.

### U-417: block_generate / block_generate.signature

- **Guard**: `BlockSignatureFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `signature` in workflow `block_generate` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockSignatureFailed' in teku signature. Cannot confirm.

### U-418: block_generate / block_generate.processing

- **Guard**: `KzgCommitmentsValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (block_generate, processing, KzgCommitmentsValid) present in grandine but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentsValid' in lodestar processing. Cannot confirm.

### U-419: block_generate / block_generate.processing

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (block_generate, processing, CircuitBreakerTripped) present in grandine but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in lodestar processing. Cannot confirm.

### U-420: block_generate / block_generate.processing

- **Guard**: `ForkchoiceUpdatedReturnedSyncing`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (block_generate, processing, ForkchoiceUpdatedReturnedSyncing) present in grandine but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'ForkchoiceUpdatedReturnedSyncing' in lodestar processing. Cannot confirm.

### U-421: block_generate / block_generate.processing

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: Transition (block_generate, processing, BlockIsNotSlashable) present in grandine but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in lodestar processing. Cannot confirm.

### U-422: block_generate / block_generate.processing

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: Transition (block_generate, processing, BlockIsSlashable) present in grandine but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in lodestar processing. Cannot confirm.

### U-423: block_generate / block_generate.processing

- **Guard**: `BlobAttachmentError`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (block_generate, processing, BlobAttachmentError) present in grandine but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlobAttachmentError' in lodestar processing. Cannot confirm.

### U-424: block_generate / block_generate.processing

- **Guard**: `BuilderBidRequestError`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, BuilderBidRequestError) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidRequestError' in teku processing. Cannot confirm.

### U-425: block_generate / block_generate.processing

- **Guard**: `BuilderBidSelected`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, BuilderBidSelected) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidSelected' in teku processing. Cannot confirm.

### U-426: block_generate / block_generate.processing

- **Guard**: `BuilderBidNotProfitable`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, BuilderBidNotProfitable) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidNotProfitable' in teku processing. Cannot confirm.

### U-427: block_generate / block_generate.processing

- **Guard**: `LocalPayloadReceived`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, LocalPayloadReceived) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadReceived' in teku processing. Cannot confirm.

### U-428: block_generate / block_generate.processing

- **Guard**: `GetPayloadTimeout`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, GetPayloadTimeout) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadTimeout' in teku processing. Cannot confirm.

### U-429: block_generate / block_generate.processing

- **Guard**: `BlobsValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, BlobsValid) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlobsValid' in teku processing. Cannot confirm.

### U-430: block_generate / block_generate.processing

- **Guard**: `PreDeneb`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, PreDeneb) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'PreDeneb' in teku processing. Cannot confirm.

### U-431: block_generate / block_generate.processing

- **Guard**: `KzgCommitmentsValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, KzgCommitmentsValid) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentsValid' in teku processing. Cannot confirm.

### U-432: block_generate / block_generate.processing

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, CircuitBreakerTripped) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in teku processing. Cannot confirm.

### U-433: block_generate / block_generate.processing

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, BlockIsNotSlashable) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in teku processing. Cannot confirm.

### U-434: block_generate / block_generate.processing

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, BlockIsSlashable) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in teku processing. Cannot confirm.

### U-435: block_generate / block_generate.processing

- **Guard**: `BlobsValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, BlobsValid) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlobsValid' in teku processing. Cannot confirm.

### U-436: block_generate / block_generate.processing

- **Guard**: `PreDeneb`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, PreDeneb) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'PreDeneb' in teku processing. Cannot confirm.

### U-437: block_generate / block_generate.processing

- **Guard**: `BlobsValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, BlobsValid) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlobsValid' in teku processing. Cannot confirm.

### U-438: block_generate / block_generate.processing

- **Guard**: `BlobAttachmentError`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, processing, BlobAttachmentError) present in grandine but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlobAttachmentError' in teku processing. Cannot confirm.

### U-439: block_generate / block_generate.processing

- **Guard**: `RandaoRevealBuilt`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'RandaoRevealBuilt' in lighthouse processing. Cannot confirm.

### U-440: block_generate / block_generate.processing

- **Guard**: `RandaoRevealFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'RandaoRevealFailed' in lighthouse processing. Cannot confirm.

### U-441: block_generate / block_generate.processing

- **Guard**: `ForkchoiceUpdatedFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'ForkchoiceUpdatedFailed' in lighthouse processing. Cannot confirm.

### U-442: block_generate / block_generate.processing

- **Guard**: `BuilderApiEnabled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderApiEnabled' in lighthouse processing. Cannot confirm.

### U-443: block_generate / block_generate.processing

- **Guard**: `BuilderApiDisabled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderApiDisabled' in lighthouse processing. Cannot confirm.

### U-444: block_generate / block_generate.processing

- **Guard**: `ForkchoiceUpdatedReturnedInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'ForkchoiceUpdatedReturnedInvalid' in lighthouse processing. Cannot confirm.

### U-445: block_generate / block_generate.processing

- **Guard**: `ForkchoiceUpdatedReturnedSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'ForkchoiceUpdatedReturnedSyncing' in lighthouse processing. Cannot confirm.

### U-446: block_generate / block_generate.processing

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsReceivedAndValid' in lighthouse processing. Cannot confirm.

### U-447: block_generate / block_generate.processing

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in lighthouse processing. Cannot confirm.

### U-448: block_generate / block_generate.processing

- **Guard**: `BuilderBidTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidTimeout' in lighthouse processing. Cannot confirm.

### U-449: block_generate / block_generate.processing

- **Guard**: `ForkchoiceUpdatedReturnedInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'ForkchoiceUpdatedReturnedInvalid' in lighthouse processing. Cannot confirm.

### U-450: block_generate / block_generate.processing

- **Guard**: `BuilderBidRequestError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidRequestError' in lighthouse processing. Cannot confirm.

### U-451: block_generate / block_generate.processing

- **Guard**: `BuilderBidSelected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidSelected' in lighthouse processing. Cannot confirm.

### U-452: block_generate / block_generate.processing

- **Guard**: `BuilderBidNotProfitable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidNotProfitable' in lighthouse processing. Cannot confirm.

### U-453: block_generate / block_generate.processing

- **Guard**: `LocalPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadReceived' in lighthouse processing. Cannot confirm.

### U-454: block_generate / block_generate.processing

- **Guard**: `GetPayloadTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadTimeout' in lighthouse processing. Cannot confirm.

### U-455: block_generate / block_generate.processing

- **Guard**: `GetPayloadFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadFailed' in lighthouse processing. Cannot confirm.

### U-456: block_generate / block_generate.processing

- **Guard**: `BlobsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlobsValid' in lighthouse processing. Cannot confirm.

### U-457: block_generate / block_generate.processing

- **Guard**: `PreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'PreDeneb' in lighthouse processing. Cannot confirm.

### U-458: block_generate / block_generate.processing

- **Guard**: `KzgCommitmentsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentsValid' in lighthouse processing. Cannot confirm.

### U-459: block_generate / block_generate.processing

- **Guard**: `KzgCommitmentError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentError' in lighthouse processing. Cannot confirm.

### U-460: block_generate / block_generate.processing

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in lighthouse processing. Cannot confirm.

### U-461: block_generate / block_generate.processing

- **Guard**: `ForkchoiceUpdatedReturnedSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'ForkchoiceUpdatedReturnedSyncing' in lighthouse processing. Cannot confirm.

### U-462: block_generate / block_generate.processing

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in lighthouse processing. Cannot confirm.

### U-463: block_generate / block_generate.processing

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in lighthouse processing. Cannot confirm.

### U-464: block_generate / block_generate.processing

- **Guard**: `BlobsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlobsValid' in lighthouse processing. Cannot confirm.

### U-465: block_generate / block_generate.processing

- **Guard**: `PreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'PreDeneb' in lighthouse processing. Cannot confirm.

### U-466: block_generate / block_generate.processing

- **Guard**: `BlobsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlobsValid' in lighthouse processing. Cannot confirm.

### U-467: block_generate / block_generate.processing

- **Guard**: `BlobAttachmentError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlobAttachmentError' in lighthouse processing. Cannot confirm.

### U-468: block_generate / block_generate.processing

- **Guard**: `RandaoRevealBuilt`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'RandaoRevealBuilt' in prysm processing. Cannot confirm.

### U-469: block_generate / block_generate.processing

- **Guard**: `RandaoRevealFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'RandaoRevealFailed' in prysm processing. Cannot confirm.

### U-470: block_generate / block_generate.processing

- **Guard**: `ForkchoiceUpdatedFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'ForkchoiceUpdatedFailed' in prysm processing. Cannot confirm.

### U-471: block_generate / block_generate.processing

- **Guard**: `BuilderApiEnabled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderApiEnabled' in prysm processing. Cannot confirm.

### U-472: block_generate / block_generate.processing

- **Guard**: `BuilderApiDisabled`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderApiDisabled' in prysm processing. Cannot confirm.

### U-473: block_generate / block_generate.processing

- **Guard**: `ForkchoiceUpdatedReturnedInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'ForkchoiceUpdatedReturnedInvalid' in prysm processing. Cannot confirm.

### U-474: block_generate / block_generate.processing

- **Guard**: `ForkchoiceUpdatedReturnedSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'ForkchoiceUpdatedReturnedSyncing' in prysm processing. Cannot confirm.

### U-475: block_generate / block_generate.processing

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidIsReceivedAndValid' in prysm processing. Cannot confirm.

### U-476: block_generate / block_generate.processing

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in prysm processing. Cannot confirm.

### U-477: block_generate / block_generate.processing

- **Guard**: `BuilderBidTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidTimeout' in prysm processing. Cannot confirm.

### U-478: block_generate / block_generate.processing

- **Guard**: `ForkchoiceUpdatedReturnedInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'ForkchoiceUpdatedReturnedInvalid' in prysm processing. Cannot confirm.

### U-479: block_generate / block_generate.processing

- **Guard**: `BuilderBidRequestError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidRequestError' in prysm processing. Cannot confirm.

### U-480: block_generate / block_generate.processing

- **Guard**: `BuilderBidSelected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidSelected' in prysm processing. Cannot confirm.

### U-481: block_generate / block_generate.processing

- **Guard**: `BuilderBidNotProfitable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidNotProfitable' in prysm processing. Cannot confirm.

### U-482: block_generate / block_generate.processing

- **Guard**: `LocalPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadReceived' in prysm processing. Cannot confirm.

### U-483: block_generate / block_generate.processing

- **Guard**: `GetPayloadTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadTimeout' in prysm processing. Cannot confirm.

### U-484: block_generate / block_generate.processing

- **Guard**: `GetPayloadFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'GetPayloadFailed' in prysm processing. Cannot confirm.

### U-485: block_generate / block_generate.processing

- **Guard**: `BlobsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlobsValid' in prysm processing. Cannot confirm.

### U-486: block_generate / block_generate.processing

- **Guard**: `PreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'PreDeneb' in prysm processing. Cannot confirm.

### U-487: block_generate / block_generate.processing

- **Guard**: `KzgCommitmentsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentsValid' in prysm processing. Cannot confirm.

### U-488: block_generate / block_generate.processing

- **Guard**: `KzgCommitmentError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'KzgCommitmentError' in prysm processing. Cannot confirm.

### U-489: block_generate / block_generate.processing

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in prysm processing. Cannot confirm.

### U-490: block_generate / block_generate.processing

- **Guard**: `ForkchoiceUpdatedReturnedSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'ForkchoiceUpdatedReturnedSyncing' in prysm processing. Cannot confirm.

### U-491: block_generate / block_generate.processing

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in prysm processing. Cannot confirm.

### U-492: block_generate / block_generate.processing

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in prysm processing. Cannot confirm.

### U-493: block_generate / block_generate.processing

- **Guard**: `BlobsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlobsValid' in prysm processing. Cannot confirm.

### U-494: block_generate / block_generate.processing

- **Guard**: `PreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'PreDeneb' in prysm processing. Cannot confirm.

### U-495: block_generate / block_generate.processing

- **Guard**: `BlobsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlobsValid' in prysm processing. Cannot confirm.

### U-496: block_generate / block_generate.processing

- **Guard**: `BlobAttachmentError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `processing` in workflow `block_generate` exists in grandine, lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlobAttachmentError' in prysm processing. Cannot confirm.

### U-497: block_generate / block_generate.error

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (block_generate, error, CircuitBreakerTripped) present in grandine but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in lodestar error. Cannot confirm.

### U-498: block_generate / block_generate.error

- **Guard**: `CircuitBreakerNotTripped`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (block_generate, error, CircuitBreakerNotTripped) present in grandine but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerNotTripped' in lodestar error. Cannot confirm.

### U-499: block_generate / block_generate.error

- **Guard**: `RetryAvailable`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (block_generate, error, RetryAvailable) present in grandine but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'RetryAvailable' in lodestar error. Cannot confirm.

### U-500: block_generate / block_generate.error

- **Guard**: `RetryAvailable`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (block_generate, error, RetryAvailable) present in grandine but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'RetryAvailable' in lodestar error. Cannot confirm.

### U-501: block_generate / block_generate.error

- **Guard**: `RetryAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'RetryAvailable' in lighthouse error. Cannot confirm.

### U-502: block_generate / block_generate.error

- **Guard**: `SlotDeadlineReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SlotDeadlineReached' in lighthouse error. Cannot confirm.

### U-503: block_generate / block_generate.error

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in lighthouse error. Cannot confirm.

### U-504: block_generate / block_generate.error

- **Guard**: `CircuitBreakerNotTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerNotTripped' in lighthouse error. Cannot confirm.

### U-505: block_generate / block_generate.error

- **Guard**: `RetryAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'RetryAvailable' in lighthouse error. Cannot confirm.

### U-506: block_generate / block_generate.error

- **Guard**: `SlotDeadlineReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SlotDeadlineReached' in lighthouse error. Cannot confirm.

### U-507: block_generate / block_generate.error

- **Guard**: `RetryAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'RetryAvailable' in lighthouse error. Cannot confirm.

### U-508: block_generate / block_generate.error

- **Guard**: `RetryAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'RetryAvailable' in prysm error. Cannot confirm.

### U-509: block_generate / block_generate.error

- **Guard**: `SlotDeadlineReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'SlotDeadlineReached' in prysm error. Cannot confirm.

### U-510: block_generate / block_generate.error

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in prysm error. Cannot confirm.

### U-511: block_generate / block_generate.error

- **Guard**: `CircuitBreakerNotTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerNotTripped' in prysm error. Cannot confirm.

### U-512: block_generate / block_generate.error

- **Guard**: `RetryAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'RetryAvailable' in prysm error. Cannot confirm.

### U-513: block_generate / block_generate.error

- **Guard**: `SlotDeadlineReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'SlotDeadlineReached' in prysm error. Cannot confirm.

### U-514: block_generate / block_generate.error

- **Guard**: `RetryAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'RetryAvailable' in prysm error. Cannot confirm.

### U-515: block_generate / block_generate.error

- **Guard**: `RetryAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'RetryAvailable' in teku error. Cannot confirm.

### U-516: block_generate / block_generate.error

- **Guard**: `SlotDeadlineReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'SlotDeadlineReached' in teku error. Cannot confirm.

### U-517: block_generate / block_generate.error

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerTripped' in teku error. Cannot confirm.

### U-518: block_generate / block_generate.error

- **Guard**: `CircuitBreakerNotTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'CircuitBreakerNotTripped' in teku error. Cannot confirm.

### U-519: block_generate / block_generate.error

- **Guard**: `RetryAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'RetryAvailable' in teku error. Cannot confirm.

### U-520: block_generate / block_generate.error

- **Guard**: `SlotDeadlineReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'SlotDeadlineReached' in teku error. Cannot confirm.

### U-521: block_generate / block_generate.error

- **Guard**: `RetryAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error` in workflow `block_generate` exists in grandine, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'RetryAvailable' in teku error. Cannot confirm.

### U-522: block_generate / block_generate.validation

- **Guard**: `SlotTimingValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlotTimingValid' in grandine validation. Cannot confirm.

### U-523: block_generate / block_generate.validation

- **Guard**: `SlotTimingTooLate`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlotTimingTooLate' in grandine validation. Cannot confirm.

### U-524: block_generate / block_generate.validation

- **Guard**: `BlockIsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsValid' in grandine validation. Cannot confirm.

### U-525: block_generate / block_generate.validation

- **Guard**: `BlockIsInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsInvalid' in grandine validation. Cannot confirm.

### U-526: block_generate / block_generate.validation

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in grandine validation. Cannot confirm.

### U-527: block_generate / block_generate.validation

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in grandine validation. Cannot confirm.

### U-528: block_generate / block_generate.validation

- **Guard**: `SlashingDBError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlashingDBError' in grandine validation. Cannot confirm.

### U-529: block_generate / block_generate.validation

- **Guard**: `SlotTimingValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SlotTimingValid' in lighthouse validation. Cannot confirm.

### U-530: block_generate / block_generate.validation

- **Guard**: `SlotTimingTooLate`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SlotTimingTooLate' in lighthouse validation. Cannot confirm.

### U-531: block_generate / block_generate.validation

- **Guard**: `BlockIsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsValid' in lighthouse validation. Cannot confirm.

### U-532: block_generate / block_generate.validation

- **Guard**: `BlockIsInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsInvalid' in lighthouse validation. Cannot confirm.

### U-533: block_generate / block_generate.validation

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in lighthouse validation. Cannot confirm.

### U-534: block_generate / block_generate.validation

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in lighthouse validation. Cannot confirm.

### U-535: block_generate / block_generate.validation

- **Guard**: `SlashingDBError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SlashingDBError' in lighthouse validation. Cannot confirm.

### U-536: block_generate / block_generate.validation

- **Guard**: `SlotTimingValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SlotTimingValid' in lodestar validation. Cannot confirm.

### U-537: block_generate / block_generate.validation

- **Guard**: `SlotTimingTooLate`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SlotTimingTooLate' in lodestar validation. Cannot confirm.

### U-538: block_generate / block_generate.validation

- **Guard**: `BlockIsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsValid' in lodestar validation. Cannot confirm.

### U-539: block_generate / block_generate.validation

- **Guard**: `BlockIsInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsInvalid' in lodestar validation. Cannot confirm.

### U-540: block_generate / block_generate.validation

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in lodestar validation. Cannot confirm.

### U-541: block_generate / block_generate.validation

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in lodestar validation. Cannot confirm.

### U-542: block_generate / block_generate.validation

- **Guard**: `SlashingDBError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved for guard 'SlashingDBError' in lodestar validation. Cannot confirm.

### U-543: block_generate / block_generate.validation

- **Guard**: `SlotTimingValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'SlotTimingValid' in prysm validation. Cannot confirm.

### U-544: block_generate / block_generate.validation

- **Guard**: `SlotTimingTooLate`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'SlotTimingTooLate' in prysm validation. Cannot confirm.

### U-545: block_generate / block_generate.validation

- **Guard**: `BlockIsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsValid' in prysm validation. Cannot confirm.

### U-546: block_generate / block_generate.validation

- **Guard**: `BlockIsInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsInvalid' in prysm validation. Cannot confirm.

### U-547: block_generate / block_generate.validation

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in prysm validation. Cannot confirm.

### U-548: block_generate / block_generate.validation

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in prysm validation. Cannot confirm.

### U-549: block_generate / block_generate.validation

- **Guard**: `SlashingDBError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validation` in workflow `block_generate` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'SlashingDBError' in prysm validation. Cannot confirm.

### U-550: block_generate / block_generate.decision

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: Transition (block_generate, decision, BlockIsNotSlashable) present in lodestar but no equivalent in teku.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in teku decision. Cannot confirm.

### U-551: block_generate / block_generate.decision

- **Guard**: `IsEpochBoundary`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'IsEpochBoundary' in grandine decision. Cannot confirm.

### U-552: block_generate / block_generate.decision

- **Guard**: `NotEpochBoundary`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'NotEpochBoundary' in grandine decision. Cannot confirm.

### U-553: block_generate / block_generate.decision

- **Guard**: `BuilderEnabledAndCircuitBreakerNotTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderEnabledAndCircuitBreakerNotTripped' in grandine decision. Cannot confirm.

### U-554: block_generate / block_generate.decision

- **Guard**: `BuilderDisabledOrCircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderDisabledOrCircuitBreakerTripped' in grandine decision. Cannot confirm.

### U-555: block_generate / block_generate.decision

- **Guard**: `BuilderBidValueHigherThanLocal`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValueHigherThanLocal' in grandine decision. Cannot confirm.

### U-556: block_generate / block_generate.decision

- **Guard**: `BuilderBidValueLowerThanLocal`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValueLowerThanLocal' in grandine decision. Cannot confirm.

### U-557: block_generate / block_generate.decision

- **Guard**: `BlobsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlobsValid' in grandine decision. Cannot confirm.

### U-558: block_generate / block_generate.decision

- **Guard**: `LocalPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadReceived' in grandine decision. Cannot confirm.

### U-559: block_generate / block_generate.decision

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in grandine decision. Cannot confirm.

### U-560: block_generate / block_generate.decision

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in grandine decision. Cannot confirm.

### U-561: block_generate / block_generate.decision

- **Guard**: `IsEpochBoundary`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'IsEpochBoundary' in lighthouse decision. Cannot confirm.

### U-562: block_generate / block_generate.decision

- **Guard**: `NotEpochBoundary`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'NotEpochBoundary' in lighthouse decision. Cannot confirm.

### U-563: block_generate / block_generate.decision

- **Guard**: `BuilderEnabledAndCircuitBreakerNotTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderEnabledAndCircuitBreakerNotTripped' in lighthouse decision. Cannot confirm.

### U-564: block_generate / block_generate.decision

- **Guard**: `BuilderDisabledOrCircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderDisabledOrCircuitBreakerTripped' in lighthouse decision. Cannot confirm.

### U-565: block_generate / block_generate.decision

- **Guard**: `BuilderBidValueHigherThanLocal`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValueHigherThanLocal' in lighthouse decision. Cannot confirm.

### U-566: block_generate / block_generate.decision

- **Guard**: `BuilderBidValueLowerThanLocal`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValueLowerThanLocal' in lighthouse decision. Cannot confirm.

### U-567: block_generate / block_generate.decision

- **Guard**: `BlobsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlobsValid' in lighthouse decision. Cannot confirm.

### U-568: block_generate / block_generate.decision

- **Guard**: `LocalPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadReceived' in lighthouse decision. Cannot confirm.

### U-569: block_generate / block_generate.decision

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in lighthouse decision. Cannot confirm.

### U-570: block_generate / block_generate.decision

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in lighthouse decision. Cannot confirm.

### U-571: block_generate / block_generate.decision

- **Guard**: `IsEpochBoundary`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'IsEpochBoundary' in prysm decision. Cannot confirm.

### U-572: block_generate / block_generate.decision

- **Guard**: `NotEpochBoundary`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'NotEpochBoundary' in prysm decision. Cannot confirm.

### U-573: block_generate / block_generate.decision

- **Guard**: `BuilderEnabledAndCircuitBreakerNotTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderEnabledAndCircuitBreakerNotTripped' in prysm decision. Cannot confirm.

### U-574: block_generate / block_generate.decision

- **Guard**: `BuilderDisabledOrCircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderDisabledOrCircuitBreakerTripped' in prysm decision. Cannot confirm.

### U-575: block_generate / block_generate.decision

- **Guard**: `BuilderBidValueHigherThanLocal`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValueHigherThanLocal' in prysm decision. Cannot confirm.

### U-576: block_generate / block_generate.decision

- **Guard**: `BuilderBidValueLowerThanLocal`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BuilderBidValueLowerThanLocal' in prysm decision. Cannot confirm.

### U-577: block_generate / block_generate.decision

- **Guard**: `BlobsValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlobsValid' in prysm decision. Cannot confirm.

### U-578: block_generate / block_generate.decision

- **Guard**: `LocalPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'LocalPayloadReceived' in prysm decision. Cannot confirm.

### U-579: block_generate / block_generate.decision

- **Guard**: `BlockIsNotSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsNotSlashable' in prysm decision. Cannot confirm.

### U-580: block_generate / block_generate.decision

- **Guard**: `BlockIsSlashable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `block_generate` exists in lodestar, teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'BlockIsSlashable' in prysm decision. Cannot confirm.

### U-581: block_generate / block_generate.terminal

- **Guard**: `SlotComplete`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `terminal` in workflow `block_generate` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlotComplete' in grandine terminal. Cannot confirm.

### U-582: block_generate / block_generate.terminal

- **Guard**: `SlotSkipped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `terminal` in workflow `block_generate` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved for guard 'SlotSkipped' in grandine terminal. Cannot confirm.

### U-583: block_generate / block_generate.terminal

- **Guard**: `SlotComplete`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `terminal` in workflow `block_generate` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SlotComplete' in lighthouse terminal. Cannot confirm.

### U-584: block_generate / block_generate.terminal

- **Guard**: `SlotSkipped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `terminal` in workflow `block_generate` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved for guard 'SlotSkipped' in lighthouse terminal. Cannot confirm.

### U-585: block_generate / block_generate.terminal

- **Guard**: `SlotComplete`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `terminal` in workflow `block_generate` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'SlotComplete' in prysm terminal. Cannot confirm.

### U-586: block_generate / block_generate.terminal

- **Guard**: `SlotSkipped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `terminal` in workflow `block_generate` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved for guard 'SlotSkipped' in prysm terminal. Cannot confirm.

### U-587: block_generate / block_generate.terminal

- **Guard**: `SlotComplete`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `terminal` in workflow `block_generate` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'SlotComplete' in teku terminal. Cannot confirm.

### U-588: block_generate / block_generate.terminal

- **Guard**: `SlotSkipped`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `terminal` in workflow `block_generate` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved for guard 'SlotSkipped' in teku terminal. Cannot confirm.

### U-589: aggregate / slashing_protection_check

- **Guard**: `SlashingProtectionPassed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: Lodestar has a dedicated `slashing_protection_check` state between aggregate construction and signing, with guards `SlashingProtectionPassed` → sign and `SlashingProtectionCheckFailed` → `slashing_blocked` (terminal error). Prysm transitions directly from `build_aggregate_and_proof` to `publish` with no slashing check. Lighthouse transitions from `sign` to `publish` with no slashing check. Grandine transitions from `sign_and_publish` to `complete` with no slashing check. Teku transitions from `sign_aggregate` to `publish` with no slashing check. The slashing protection check prevents a validator from signing conflicting aggregates that could lead to slashing.
- **Why unverified**: All five client sub-agents (grandine, lighthouse, lodestar, prysm, teku) returned ABSENT with zero code evidence retrieved. No snippets were found showing any SlashingProtectionPassed guard, slashing_protection_check state, or the claimed state transitions (e.g., sign → publish without slashing check) in any client. Without any code evidence, we can neither confirm that Lodestar has a dedicated slashing_protection_check state nor confirm that other clients lack it. The diff's claims about each client's state machine are entirely unsubstantiated.

### U-590: aggregate / publish

- **Guard**: `PublishFailed`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, grandine, teku
- **Description**: On publish failure, Lighthouse transitions to `aggregate.publish` (error) with `RetryPublish` action, enabling retry. Lodestar transitions to `aggregate.publish` (error) with `retryPublish`, and has an additional `MaxRetriesExhausted` guard → `publish_failed` terminal. Prysm transitions to `error_publish` (terminal error) with no retry. Grandine transitions to `error` (terminal) with no retry. Teku transitions to `failed` (terminal) with no retry. Thus Lighthouse and Lodestar implement publish retry loops, while Prysm, Grandine, and Teku immediately terminate on first publish failure.
- **Why unverified**: All five client sub-agents returned ABSENT with no code evidence. No PublishFailed guard, retryPublish logic, MaxRetriesExhausted guard, or publish error handling code was found in any client. The claims that Lighthouse and Lodestar implement retry loops while Prysm, Grandine, and Teku terminate immediately are completely unsubstantiated by code.

### U-591: aggregate / wait_slot

- **Guard**: `SlotTimeoutExpired`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: When `SlotTimeoutExpired` occurs during slot wait, Grandine transitions to `collect_attestations` (boundary — continues processing despite timeout). Teku transitions to `failed` (terminal error — abandons duty). Lodestar transitions to `timeout` (terminal error — abandons duty). Lighthouse transitions to `idle` (error — returns to idle). Prysm has no `SlotTimeoutExpired` guard in `wait_slot_threshold`; it only has `SlotDeadlineReached` → `fetch_attestations`. Grandine is the only client that proceeds to collect attestations after a slot timeout, while Teku and Lodestar abandon the duty entirely.
- **Why unverified**: All five client sub-agents returned ABSENT with no code evidence. No SlotTimeoutExpired guard, slot wait logic, or collect_attestations transition was found in any client, including Grandine. The claim that Grandine uniquely proceeds to collect_attestations after a slot timeout cannot be verified.

### U-592: aggregate / handle_empty

- **Guard**: `SelfAttestationPresent`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: When no attestations are collected, Grandine enters `handle_empty` which checks `SelfAttestationPresent` — if the validator's own attestation is present, it skips; if not, it errors via `AggregationFailed`. Prysim transitions to `empty_aggregate` (terminal) on `NoAttestationsAvailable` with no self-attestation check. Lighthouse transitions to `skip_empty` (terminal) with no self-attestation check. Teku transitions to `empty_aggregate_skipped` (terminal) with no self-attestation check. Lodestar transitions to `empty_aggregate` (terminal) with no self-attestation check. Grandine is the only client that conditionally errors vs. skips based on self-attestation presence when the aggregate pool is empty.
- **Why unverified**: All five client sub-agents returned ABSENT with no code evidence. No handle_empty state, SelfAttestationPresent guard, or AggregationFailed error handling was found in any client, including Grandine. The claim that Grandine conditionally errors vs. skips based on self-attestation presence is entirely unsubstantiated.

### U-593: aggregate / error_recovery

- **Guard**: `ErrorRecoveryModel`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: Lighthouse returns to `idle` on most errors (DutyLookupFailed → idle, SlotSignatureRetrievalFailed → idle, SubnetSubscriptionFailed → idle, BeaconNodeRequestFailed → idle, AggregationFailed → idle, SigningFailed → idle, SlotExpiredDuringPublish → idle), enabling the validator to retry the duty in a subsequent slot. Grandine transitions all errors to a terminal `error` state. Prysm transitions all errors to distinct terminal error states (`error_subscription`, `error_fetch`, `error_build`, `error_publish`). Teku transitions all errors to terminal `failed`. Lodestar transitions errors to distinct terminal states (`subscription_failed`, `slashing_blocked`, `signing_failed`, `publish_failed`, `timeout`). Thus Lighthouse is the only client with a retry-from-idle error recovery model.
- **Why unverified**: All five client sub-agents returned ABSENT with no code evidence. No error recovery model, error-to-idle transitions, or terminal error state handling was found in any client. The claim that Lighthouse is the only client with a retry-from-idle model and that other clients use terminal error states cannot be verified from any code.

### U-594: aggregate / duty_scheduled

- **Guard**: `SlotAlreadyPassed`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, lodestar
- **Description**: Lighthouse handles `SlotAlreadyPassed` in the initial state by returning to `idle` (benign skip). Grandine handles `SlotAlreadyPassed` in the initial state by transitioning to `error` (terminal error). Teku handles `SlotAlreadyPassed` by transitioning to `skipped` (error, terminal) and also has `ValidatorNotActive` → `skipped` and `SignerUnavailable` → `failed`. Prysm and Lodestar have no `SlotAlreadyPassed` guard in their initial states. The handling of already-passed slots diverges: Lighthouse treats it as benign, Grandine and Teku treat it as an error/skip condition.
- **Why unverified**: All five client sub-agents returned ABSENT with no code evidence. No SlotAlreadyPassed guard, initial state handling, or slot validation logic was found in any client. The claim that Prysm and Lodestar lack this guard while Lighthouse, Grandine, and Teku have it is entirely unsubstantiated. Notably, verifying a negative claim (absence of a guard) requires examining the relevant state machine code, which was not provided.

### U-595: execute_layer_relation / execute_layer_relation.initial

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, initial, HasProposerDutyNextSlot) present in grandine but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client (grandine, lighthouse, lodestar, prysm, teku). All sub-agents report empty evidence sections for this diff. Cannot confirm or refute the claimed transition divergence without actual source code.

### U-596: execute_layer_relation / execute_layer_relation.initial

- **Guard**: `OptimisticHead`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, initial, OptimisticHead) present in grandine but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client. Cannot verify the OptimisticHead guard divergence.

### U-597: execute_layer_relation / execute_layer_relation.initial

- **Guard**: `BlockImportedWithPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `initial` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client. Cannot verify the BlockImportedWithPayload state category divergence.

### U-598: execute_layer_relation / execute_layer_relation.initial

- **Guard**: `ForkChoiceHeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `initial` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-599: execute_layer_relation / execute_layer_relation.initial

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `initial` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-600: execute_layer_relation / execute_layer_relation.initial

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `initial` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-601: execute_layer_relation / execute_layer_relation.initial

- **Guard**: `OptimisticHead`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `initial` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-602: execute_layer_relation / execute_layer_relation.initial

- **Guard**: `BlockImportedWithPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `initial` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-603: execute_layer_relation / execute_layer_relation.initial

- **Guard**: `ForkChoiceHeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `initial` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-604: execute_layer_relation / execute_layer_relation.initial

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `initial` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-605: execute_layer_relation / execute_layer_relation.initial

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `initial` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-606: execute_layer_relation / execute_layer_relation.initial

- **Guard**: `OptimisticHead`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `initial` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-607: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusSyncing) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-608: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusAccepted) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-609: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineCallTimedOut`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, EngineCallTimedOut) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-610: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusIsStale) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-611: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `OptimisticDepthWithinLimit`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, OptimisticDepthWithinLimit) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-612: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusIsStale) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-613: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusValid) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-614: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusInvalid) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-615: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, EngineOffline) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-616: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusIsStale) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-617: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusValid) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-618: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, HasProposerDutyNextSlot) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-619: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineCallTimedOut`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, EngineCallTimedOut) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-620: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, EngineOffline) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-621: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusIsStale) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-622: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusInvalid) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-623: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusValid) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-624: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, EngineOffline) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-625: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOnline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, EngineOnline) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-626: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, processing, EngineOffline) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-627: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusIsStale) present in prysm but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-628: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusInvalid) present in prysm but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-629: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusValid) present in prysm but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-630: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineCallTimedOut`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, processing, EngineCallTimedOut) present in prysm but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-631: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, processing, EngineOffline) present in prysm but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-632: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOnline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, processing, EngineOnline) present in prysm but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-633: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, processing, EngineOffline) present in prysm but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-634: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineCallTimedOut`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, EngineCallTimedOut) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-635: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, EngineOffline) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-636: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `OptimisticDepthWithinLimit`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, OptimisticDepthWithinLimit) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-637: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusIsStale) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-638: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusValid) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-639: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusInvalid) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-640: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, EngineOffline) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-641: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusIsStale) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-642: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusValid) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-643: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusSyncing) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-644: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusAccepted) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-645: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, HasProposerDutyNextSlot) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-646: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineCallTimedOut`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, EngineCallTimedOut) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-647: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, EngineOffline) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-648: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusIsStale) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-649: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusInvalid) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-650: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, PayloadStatusValid) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-651: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineCallTimedOut`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, EngineCallTimedOut) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-652: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, EngineOffline) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-653: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOnline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, EngineOnline) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-654: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, processing, EngineOffline) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-655: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-656: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-657: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-658: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-659: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineCallTimedOut`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-660: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-661: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-662: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `OptimisticDepthWithinLimit`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-663: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-664: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-665: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-666: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-667: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-668: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-669: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-670: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-671: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-672: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineCallTimedOut`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-673: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-674: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-675: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-676: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-677: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineCallTimedOut`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-678: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-679: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOnline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-680: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `EngineOffline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-681: execute_layer_relation / execute_layer_relation.success

- **Guard**: `ForkChoiceFinalizedChanged`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, success, ForkChoiceFinalizedChanged) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-682: execute_layer_relation / execute_layer_relation.success

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, success, HasProposerDutyNextSlot) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-683: execute_layer_relation / execute_layer_relation.success

- **Guard**: `EngineOnline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, success, EngineOnline) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-684: execute_layer_relation / execute_layer_relation.success

- **Guard**: `ForkChoiceFinalizedChanged`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, success, ForkChoiceFinalizedChanged) present in prysm but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-685: execute_layer_relation / execute_layer_relation.success

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, success, HasProposerDutyNextSlot) present in prysm but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-686: execute_layer_relation / execute_layer_relation.success

- **Guard**: `EngineOnline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, success, EngineOnline) present in prysm but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-687: execute_layer_relation / execute_layer_relation.success

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (execute_layer_relation, success, HasProposerDutyNextSlot) present in prysm but no equivalent in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-688: execute_layer_relation / execute_layer_relation.success

- **Guard**: `ForkChoiceHeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `success` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-689: execute_layer_relation / execute_layer_relation.success

- **Guard**: `ForkChoiceFinalizedChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `success` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-690: execute_layer_relation / execute_layer_relation.success

- **Guard**: `EngineOnline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `success` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-691: execute_layer_relation / execute_layer_relation.success

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `success` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-692: execute_layer_relation / execute_layer_relation.success

- **Guard**: `EngineOnline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `success` in workflow `execute_layer_relation` exists in grandine, lighthouse, prysm, teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-693: execute_layer_relation / execute_layer_relation.error

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, error, EngineOffline) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-694: execute_layer_relation / execute_layer_relation.error

- **Guard**: `BackoffPeriodElapsed`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, error, BackoffPeriodElapsed) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-695: execute_layer_relation / execute_layer_relation.error

- **Guard**: `BackoffPeriodElapsed`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, error, BackoffPeriodElapsed) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-696: execute_layer_relation / execute_layer_relation.error

- **Guard**: `OptimisticDepthWithinLimit`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, error, OptimisticDepthWithinLimit) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-697: execute_layer_relation / execute_layer_relation.error

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, error, PayloadStatusIsStale) present in prysm but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-698: execute_layer_relation / execute_layer_relation.error

- **Guard**: `OptimisticDepthWithinLimit`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, error, OptimisticDepthWithinLimit) present in prysm but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-699: execute_layer_relation / execute_layer_relation.error

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, error, PayloadStatusIsStale) present in prysm but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-700: execute_layer_relation / execute_layer_relation.error

- **Guard**: `HasLatestValidHash`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, error, HasLatestValidHash) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-701: execute_layer_relation / execute_layer_relation.error

- **Guard**: `NoLatestValidHash`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, error, NoLatestValidHash) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-702: execute_layer_relation / execute_layer_relation.error

- **Guard**: `InvalidDescendantsFound`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, error, InvalidDescendantsFound) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-703: execute_layer_relation / execute_layer_relation.error

- **Guard**: `EngineOnline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, error, EngineOnline) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-704: execute_layer_relation / execute_layer_relation.error

- **Guard**: `OptimisticBlockReorged`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, error, OptimisticBlockReorged) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-705: execute_layer_relation / execute_layer_relation.error

- **Guard**: `PayloadStatusValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, error, PayloadStatusValid) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-706: execute_layer_relation / execute_layer_relation.error

- **Guard**: `EngineOffline`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, error, EngineOffline) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-707: execute_layer_relation / execute_layer_relation.error

- **Guard**: `BackoffPeriodElapsed`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, error, BackoffPeriodElapsed) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-708: execute_layer_relation / execute_layer_relation.error

- **Guard**: `BackoffPeriodElapsed`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, error, BackoffPeriodElapsed) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-709: execute_layer_relation / execute_layer_relation.error

- **Guard**: `OptimisticDepthWithinLimit`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, error, OptimisticDepthWithinLimit) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-710: execute_layer_relation / execute_layer_relation.error

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: Transition (execute_layer_relation, error, PayloadStatusIsStale) present in prysm but no equivalent in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-711: execute_layer_relation / execute_layer_relation.error

- **Guard**: `OptimisticDepthWithinLimit`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (execute_layer_relation, error, OptimisticDepthWithinLimit) present in prysm but no equivalent in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-712: execute_layer_relation / execute_layer_relation.error

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Transition (execute_layer_relation, error, PayloadStatusIsStale) present in prysm but no equivalent in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-713: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `MergeTransitionNotReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-714: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `MergeTransitionReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-715: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-716: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-717: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-718: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-719: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusInvalidBlockHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-720: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `ForkChoiceUpdated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-721: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadAttributesPresent`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-722: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadAttributesError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-723: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `ForkChoiceUpdateFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-724: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `MergeTransitionNotReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-725: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `MergeTransitionReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-726: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-727: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-728: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-729: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-730: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusInvalidBlockHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-731: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `ForkChoiceUpdated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-732: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadAttributesPresent`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-733: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadAttributesError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-734: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `ForkChoiceUpdateFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-735: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `MergeTransitionNotReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-736: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `MergeTransitionReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-737: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-738: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-739: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-740: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-741: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusInvalidBlockHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-742: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `ForkChoiceUpdated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-743: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadAttributesPresent`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-744: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadAttributesError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-745: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `ForkChoiceUpdateFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-746: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `MergeTransitionNotReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-747: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `MergeTransitionReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-748: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-749: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-750: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-751: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-752: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadStatusInvalidBlockHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-753: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `ForkChoiceUpdated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-754: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadAttributesPresent`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-755: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `PayloadAttributesError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-756: execute_layer_relation / execute_layer_relation.decision

- **Guard**: `ForkChoiceUpdateFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `decision` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-757: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, optimistic, HasProposerDutyNextSlot) present in lodestar but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-758: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `OptimisticHeadFullyValidated`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, optimistic, OptimisticHeadFullyValidated) present in lodestar but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-759: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HeadChanged`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, optimistic, HeadChanged) present in lodestar but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-760: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, optimistic, MaxOptimisticDepthReached) present in lodestar but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-761: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, optimistic, HasProposerDutyNextSlot) present in lodestar but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-762: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `OptimisticHeadFullyValidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-763: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-764: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-765: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-766: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `OptimisticHeadFullyValidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-767: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-768: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-769: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-770: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `OptimisticHeadFullyValidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-771: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-772: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-773: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-774: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `OptimisticHeadFullyValidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-775: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-776: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-777: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-778: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `OptimisticHeadFullyValidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-779: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-780: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-781: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-782: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `OptimisticHeadFullyValidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-783: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-784: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-785: execute_layer_relation / execute_layer_relation.optimistic

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `optimistic` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-786: execute_layer_relation / execute_layer_relation.boundary

- **Guard**: `HeadChanged`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, boundary, HeadChanged) present in lodestar but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-787: execute_layer_relation / execute_layer_relation.boundary

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, boundary, ExecutionEngineDisconnected) present in lodestar but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-788: execute_layer_relation / execute_layer_relation.boundary

- **Guard**: `HeadChanged`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Transition (execute_layer_relation, boundary, HeadChanged) present in lodestar but no equivalent in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-789: execute_layer_relation / execute_layer_relation.boundary

- **Guard**: `OptimisticHeadFullyValidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `boundary` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-790: execute_layer_relation / execute_layer_relation.boundary

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `boundary` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-791: execute_layer_relation / execute_layer_relation.boundary

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `boundary` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-792: execute_layer_relation / execute_layer_relation.boundary

- **Guard**: `OptimisticHeadFullyValidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `boundary` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-793: execute_layer_relation / execute_layer_relation.boundary

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `boundary` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-794: execute_layer_relation / execute_layer_relation.boundary

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `boundary` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-795: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadRetrieved`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-796: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `EngineApiCallFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-797: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-798: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-799: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-800: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-801: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `EngineApiCallFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-802: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-803: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-804: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `ForkChoiceHeadUpdated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-805: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-806: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `EngineApiCallFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-807: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-808: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadAttributesAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-809: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadRetrieved`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-810: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `EngineApiCallFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-811: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-812: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-813: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-814: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-815: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `EngineApiCallFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-816: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-817: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-818: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `ForkChoiceHeadUpdated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-819: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-820: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `EngineApiCallFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-821: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-822: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadAttributesAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-823: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadRetrieved`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-824: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `EngineApiCallFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-825: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-826: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-827: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-828: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-829: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `EngineApiCallFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-830: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-831: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-832: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `ForkChoiceHeadUpdated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-833: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-834: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `EngineApiCallFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-835: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-836: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadAttributesAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-837: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadRetrieved`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-838: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `EngineApiCallFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-839: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-840: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-841: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-842: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-843: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `EngineApiCallFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-844: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-845: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-846: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `ForkChoiceHeadUpdated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-847: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-848: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `EngineApiCallFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-849: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-850: execute_layer_relation / execute_layer_relation.awaiting

- **Guard**: `PayloadAttributesAvailable`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `awaiting` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-851: execute_layer_relation / execute_layer_relation.validation

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Transition (execute_layer_relation, validation, ExecutionEngineDisconnected) present in lodestar but no equivalent in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-852: execute_layer_relation / execute_layer_relation.validation

- **Guard**: `BlobHashesMismatch`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validation` in workflow `execute_layer_relation` exists in grandine, lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-853: execute_layer_relation / execute_layer_relation.validation

- **Guard**: `BlobHashesValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validation` in workflow `execute_layer_relation` exists in grandine, lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-854: execute_layer_relation / execute_layer_relation.validation

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validation` in workflow `execute_layer_relation` exists in grandine, lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-855: execute_layer_relation / execute_layer_relation.validation

- **Guard**: `BlobHashesMismatch`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validation` in workflow `execute_layer_relation` exists in grandine, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-856: execute_layer_relation / execute_layer_relation.validation

- **Guard**: `BlobHashesValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validation` in workflow `execute_layer_relation` exists in grandine, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-857: execute_layer_relation / execute_layer_relation.validation

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validation` in workflow `execute_layer_relation` exists in grandine, lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-858: execute_layer_relation / execute_layer_relation.validation

- **Guard**: `BlobHashesMismatch`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `validation` in workflow `execute_layer_relation` exists in grandine, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-859: execute_layer_relation / execute_layer_relation.validation

- **Guard**: `BlobHashesValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `validation` in workflow `execute_layer_relation` exists in grandine, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-860: execute_layer_relation / execute_layer_relation.validation

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `validation` in workflow `execute_layer_relation` exists in grandine, lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-861: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ForkChoiceHeadUpdated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-862: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ForkChoiceHeadUpdated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-863: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ForkChoiceHeadUpdated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-864: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ForkChoiceHeadUpdated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-865: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-866: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `BlockImportedWithPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-867: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `OptimisticHeadValidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-868: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-869: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-870: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-871: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-872: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `BlockImportedWithPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-873: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `OptimisticHeadValidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-874: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-875: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-876: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-877: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-878: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `BlockImportedWithPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-879: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `OptimisticHeadValidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-880: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-881: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-882: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-883: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-884: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `BlockImportedWithPayload`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-885: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `OptimisticHeadValidated`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-886: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-887: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-888: execute_layer_relation / execute_layer_relation.sync

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `sync` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-889: execute_layer_relation / execute_layer_relation.uninitialised

- **Guard**: `ExecutionEngineConnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `uninitialised` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-890: execute_layer_relation / execute_layer_relation.uninitialised

- **Guard**: `ExecutionEngineConnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `uninitialised` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-891: execute_layer_relation / execute_layer_relation.uninitialised

- **Guard**: `ExecutionEngineConnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `uninitialised` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-892: execute_layer_relation / execute_layer_relation.uninitialised

- **Guard**: `ExecutionEngineConnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `uninitialised` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-893: execute_layer_relation / execute_layer_relation.initialised

- **Guard**: `NewPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `initialised` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-894: execute_layer_relation / execute_layer_relation.initialised

- **Guard**: `ForkChoiceUpdateTriggered`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `initialised` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-895: execute_layer_relation / execute_layer_relation.initialised

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `initialised` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-896: execute_layer_relation / execute_layer_relation.initialised

- **Guard**: `NewPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `initialised` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-897: execute_layer_relation / execute_layer_relation.initialised

- **Guard**: `ForkChoiceUpdateTriggered`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `initialised` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-898: execute_layer_relation / execute_layer_relation.initialised

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `initialised` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-899: execute_layer_relation / execute_layer_relation.initialised

- **Guard**: `NewPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `initialised` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-900: execute_layer_relation / execute_layer_relation.initialised

- **Guard**: `ForkChoiceUpdateTriggered`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `initialised` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-901: execute_layer_relation / execute_layer_relation.initialised

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `initialised` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-902: execute_layer_relation / execute_layer_relation.initialised

- **Guard**: `NewPayloadReceived`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `initialised` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-903: execute_layer_relation / execute_layer_relation.initialised

- **Guard**: `ForkChoiceUpdateTriggered`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `initialised` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-904: execute_layer_relation / execute_layer_relation.initialised

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `initialised` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-905: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-906: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-907: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-908: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-909: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `AcceptedPayloadBecomesValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-910: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `AcceptedPayloadBecomesInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-911: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-912: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-913: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `NoProposerDuty`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-914: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-915: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-916: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `PayloadBuilt`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-917: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `PayloadBuildFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-918: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-919: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-920: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-921: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-922: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `AcceptedPayloadBecomesValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-923: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `AcceptedPayloadBecomesInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-924: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-925: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-926: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `NoProposerDuty`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-927: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-928: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-929: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `PayloadBuilt`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-930: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `PayloadBuildFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-931: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-932: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-933: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-934: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-935: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `AcceptedPayloadBecomesValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-936: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `AcceptedPayloadBecomesInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-937: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-938: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-939: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `NoProposerDuty`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-940: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-941: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-942: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `PayloadBuilt`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-943: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `PayloadBuildFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-944: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-945: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-946: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-947: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-948: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `AcceptedPayloadBecomesValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-949: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `AcceptedPayloadBecomesInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-950: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-951: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-952: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `NoProposerDuty`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-953: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-954: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `EngineApiError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-955: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `PayloadBuilt`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-956: execute_layer_relation / execute_layer_relation.executing

- **Guard**: `PayloadBuildFailed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `executing` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-957: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `BlobVersionedHashesValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-958: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `BlobVersionedHashesMismatch`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-959: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-960: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-961: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-962: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-963: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-964: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `EngineApiTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-965: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `EngineApiError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-966: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `BlobVersionedHashesValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-967: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `BlobVersionedHashesMismatch`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-968: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-969: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-970: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-971: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-972: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-973: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `EngineApiTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-974: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `EngineApiError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-975: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `BlobVersionedHashesValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-976: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `BlobVersionedHashesMismatch`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-977: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-978: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-979: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-980: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-981: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-982: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `EngineApiTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-983: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `EngineApiError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-984: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `BlobVersionedHashesValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-985: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `BlobVersionedHashesMismatch`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-986: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-987: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-988: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-989: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-990: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-991: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `EngineApiTimeout`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-992: execute_layer_relation / execute_layer_relation.validating

- **Guard**: `EngineApiError`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `validating` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-993: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-994: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `OptimisticBlockImported`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-995: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `EngineOnline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-996: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-997: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `OptimisticBlockImported`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-998: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `EngineOnline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-999: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `OptimisticBlockRevalidatedInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1000: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1001: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `OptimisticBlockImported`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1002: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `EngineOnline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1003: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1004: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `OptimisticBlockImported`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1005: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `EngineOnline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1006: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `OptimisticBlockRevalidatedInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1007: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-1008: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `OptimisticBlockImported`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-1009: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `EngineOnline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-1010: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-1011: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `OptimisticBlockImported`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-1012: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `EngineOnline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-1013: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `OptimisticBlockRevalidatedInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in lodestar.
- **Why unverified**: No code evidence retrieved from any client.

### U-1014: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1015: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `OptimisticBlockImported`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1016: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `EngineOnline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1017: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1018: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `OptimisticBlockImported`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1019: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `EngineOnline`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1020: execute_layer_relation / execute_layer_relation.optimistic_sync

- **Guard**: `OptimisticBlockRevalidatedInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `optimistic_sync` in workflow `execute_layer_relation` exists in teku but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1021: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1022: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1023: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1024: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1025: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1026: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1027: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1028: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1029: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1030: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1031: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1032: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1033: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1034: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1035: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1036: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1037: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1038: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1039: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1040: execute_layer_relation / execute_layer_relation.idle

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `idle` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1041: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `EngineApiResponded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1042: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1043: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1044: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1045: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1046: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1047: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1048: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1049: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1050: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `PayloadReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1051: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1052: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `EngineApiResponded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1053: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1054: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1055: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1056: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1057: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1058: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1059: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1060: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1061: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `PayloadReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1062: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1063: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `EngineApiResponded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1064: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1065: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1066: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1067: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1068: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1069: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1070: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1071: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1072: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `PayloadReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1073: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1074: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `EngineApiResponded`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1075: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1076: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `PayloadStatusIsStale`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1077: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedValid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1078: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedSyncing`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1079: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedAccepted`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1080: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ForkChoiceUpdatedInvalid`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1081: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1082: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1083: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `PayloadReady`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1084: execute_layer_relation / execute_layer_relation.engine_api_call

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `engine_api_call` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1085: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1086: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1087: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1088: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1089: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1090: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1091: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1092: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1093: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1094: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1095: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1096: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1097: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1098: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1099: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1100: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1101: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1102: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1103: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1104: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1105: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1106: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1107: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1108: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1109: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1110: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1111: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1112: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1113: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1114: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1115: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1116: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1117: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1118: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1119: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1120: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1121: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1122: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1123: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1124: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1125: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1126: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1127: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1128: execute_layer_relation / execute_layer_relation.imported

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `imported` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1129: execute_layer_relation / execute_layer_relation.error_handling

- **Guard**: `HasLatestValidHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `error_handling` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1130: execute_layer_relation / execute_layer_relation.error_handling

- **Guard**: `HasNullLatestValidHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `error_handling` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1131: execute_layer_relation / execute_layer_relation.error_handling

- **Guard**: `HasUndefinedLatestValidHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `error_handling` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1132: execute_layer_relation / execute_layer_relation.error_handling

- **Guard**: `HasLatestValidHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error_handling` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1133: execute_layer_relation / execute_layer_relation.error_handling

- **Guard**: `HasNullLatestValidHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error_handling` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1134: execute_layer_relation / execute_layer_relation.error_handling

- **Guard**: `HasUndefinedLatestValidHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error_handling` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1135: execute_layer_relation / execute_layer_relation.error_handling

- **Guard**: `HasLatestValidHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error_handling` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1136: execute_layer_relation / execute_layer_relation.error_handling

- **Guard**: `HasNullLatestValidHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error_handling` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1137: execute_layer_relation / execute_layer_relation.error_handling

- **Guard**: `HasUndefinedLatestValidHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error_handling` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1138: execute_layer_relation / execute_layer_relation.error_handling

- **Guard**: `HasLatestValidHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error_handling` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1139: execute_layer_relation / execute_layer_relation.error_handling

- **Guard**: `HasNullLatestValidHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error_handling` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1140: execute_layer_relation / execute_layer_relation.error_handling

- **Guard**: `HasUndefinedLatestValidHash`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error_handling` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1141: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1142: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1143: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `RetryBackoffExpired`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1144: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `EngineReconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1145: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `EngineReconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1146: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1147: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1148: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1149: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1150: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1151: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1152: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `RetryBackoffExpired`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1153: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `EngineReconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1154: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `EngineReconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1155: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1156: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1157: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1158: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1159: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1160: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1161: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `RetryBackoffExpired`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1162: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `EngineReconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1163: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `EngineReconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1164: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1165: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1166: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1167: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1168: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1169: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1170: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `RetryBackoffExpired`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1171: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `EngineReconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1172: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `EngineReconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1173: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1174: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `IsDenebActive`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1175: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `IsPreDeneb`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1176: execute_layer_relation / execute_layer_relation.error_recovery

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `error_recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1177: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1178: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1179: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `BlockProposed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1180: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Why unverified**: No code evidence retrieved from any client.

### U-1181: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1182: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1183: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `BlockProposed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1184: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse.
- **Why unverified**: No code evidence retrieved from any client.

### U-1185: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1186: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1187: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `BlockProposed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1188: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: prysm
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Why unverified**: No code evidence retrieved from any client.

### U-1189: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `HasProposerDutyNextSlot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1190: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `HeadChanged`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1191: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `BlockProposed`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.

### U-1192: execute_layer_relation / execute_layer_relation.complete

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: State category `complete` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Why unverified**: No code evidence retrieved from any client.
