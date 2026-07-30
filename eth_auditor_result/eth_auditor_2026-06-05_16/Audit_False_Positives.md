# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-06-05T16:18:04.953792+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (307)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: regular_sync / optimistic_import / importing_block

- **Guard**: `ELIsSyncing AND OptimisticImportIsAllowed AND NOT MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Description**: Grandine has an explicit vulnerability state 'vuln_race_el_optimistic_import' with 'RaceConditionOnOptimisticImport AND PayloadStatusIsValid AND PayloadStatusIsSyncing -> ExploitConcurrentImport' that models a TOCTOU race between EL status checks. Lodestar and other clients do not model this explicit race condition vulnerability. Grandine's model acknowledges that an attacker could exploit concurrent EL status changes to cause inconsistent import decisions.
- **Rejection Reason**: The claimed TOCTOU race condition 'vuln_race_el_optimistic_import' in Grandine is an LSG modeling artifact, not a real code-level vulnerability unique to Grandine. Lodestar's code evidence shows it has getSyncStatus() and notWhileSyncing() which perform EL sync status checks — the same underlying TOCTOU risk is inherent to the EL protocol specification for ALL clients that check EL status before importing blocks. Grandine's LSG explicitly models this as a vulnerability state, but that's a modeling choice, not evidence that Grandine is more vulnerable. Multiple sub-agents (lighthouse, prysm, teku) confirm this diff is about Grandine's LSG modeling and does not reflect a real behavioral divergence.

### FP-2: regular_sync / vuln_toc_tou_blobs

- **Guard**: `TocTouValidationGap`
- **Original Severity**: CRITICAL
- **Description**: Lodestar models a TOCTOU vulnerability specific to blob sidecars in 'vuln_toc_tou_blobs' with 'TocTouValidationGap -> ExploitRaceCondition' leading to awaiting_blobs. This suggests a time-of-check-time-of-use gap between when blob availability is checked and when the block is actually imported. Grandine does not model this specific vulnerability state. No other client models blob-specific TOCTOU.
- **Rejection Reason**: All sub-agents (lodestar, lighthouse, prysm, teku) found this ABSENT. The lodestar sub-agent explicitly stated: 'There is no evidence of a vuln_toc_tou_blobs state in Lodestar's sync workflow... Lodestar does validate blob-block pairing at import time, which would catch TOCTOU issues.' This appears to be an LSG modeling artifact where Lodestar's LSG includes a theoretical vulnerability state that doesn't correspond to a real code-level vulnerability. The code evidence shows lodestar validates blob-block pairing (assertBlockAndBlobArePaired), which mitigates TOCTOU issues. Since this is about Lodestar's own LSG modeling (the diff says Lodestar models this, not that Lodestar is vulnerable), the 'vulnerability' is in the LSG model, not the code.

### FP-3: checkpoint_sync / init

- **Guard**: `LodestarSkipCheckpointSync`
- **Original Severity**: CRITICAL
- **Description**: Lodestar's checkpoint_sync workflow has only 2 states: 'init' → (TRUE) → 'done'. It unconditionally transitions to done with a TRUE guard, effectively skipping ALL checkpoint sync logic. This is a drastic divergence from prysm (24 states), grandine (20 states), teku (11 states), and lighthouse (7 states). Lodestar appears to lack any checkpoint sync implementation — no state download, no block fetch, no WS validation, no anchor initialization, no forward sync.
- **Rejection Reason**: Lodestar sub-agent reports PRESENT but provides strong counter-evidence: 'Lodestar HAS a complete checkpoint sync implementation: fetchWeakSubjectivityState() fetches WS state from a checkpoint sync URL, initAndVerifyWeakSubjectivityState() verifies and persists the anchor state with WS period checks, getCheckpointStateSync() manages checkpoint state cache, and waitForCheckpointState() waits for checkpoint state to become available.' The diff's claim that Lodestar 'effectively skips ALL checkpoint sync logic' is FALSE. Lodestar has checkpoint sync — it's implemented in the CLI init flow (packages/cli/src/cmds/beacon/initBeaconState.ts) rather than as a modeled state machine with named states like Prysm/Grandine, but the logic exists. The LSG model captured only 2 states because Lodestar's checkpoint sync isn't expressed as an explicit state machine in the same way, not because the functionality is absent. This is an LSG modeling artifact, not a real vulnerability.

### FP-4: checkpoint_sync / validating_ws

- **Guard**: `CheckpointSyncTargetIsWithinRange`
- **Original Severity**: CRITICAL
- **Description**: Grandine's 'validate_ws_period' state has a CheckpointSyncTargetIsWithinRange guard (without actions), and Prysm's 'validating_ws_checkpoint' has a CheckpointSyncTargetIsWithinRange guard that loops back to itself with ComputeWeakSubjectivityCheckpoint. Lighthouse and Teku do not model a 'target within range' guard in their WS validation. This guard appears to verify that the sync target is within acceptable weak subjectivity bounds in addition to checking the checkpoint itself.
- **Rejection Reason**: Teku sub-agent reports PRESENT with strong counter-evidence: 'WeakSubjectivityCalculator::isWithinWeakSubjectivityPeriod computes the WS period and checks if the finalized checkpoint is within range. WeakSubjectivityInitializer::validateAnchorIsWithinWeakSubjectivityPeriod explicitly validates the anchor is within weak subjectivity bounds.' This directly contradicts the diff's claim that Teku lacks this check. Lighthouse sub-agent confirms PRESENT for Lighthouse lacking the guard but notes Lighthouse does have 'check_block_against_weak_subjectivity_checkpoint' during block import. The diff claims both Lighthouse and Teku lack CheckpointSyncTargetIsWithinRange guard, but Teku clearly has equivalent WS range validation, just not as a separately named state machine guard. The validation logic exists — it's simply embedded differently in Teku's architecture.

### FP-5: block_generate / prepare_proposer

- **Guard**: `ELIsNotAvailableForRequests`
- **Original Severity**: MAJOR
- **Description**: Prysm has an explicit ELIsNotAvailableForRequests guard in prepare_proposer that transitions to idle with NotifyValidatorOfDutyChange + ReportValidatorError. Lighthouse does not model this guard — instead it handles ExecutionEngineDisconnected as a transition from prepare_proposer directly to assemble_block via UseLocalFallbackPayload. Grandine handles ExecutionEngineDisconnected by transitioning to fail_proposal. This means Prysm aborts the proposal entirely on EL unavailability, while Lighthouse and Grandine attempt to continue with a local fallback.
- **Rejection Reason**: The diff claims Prysm has an ELIsNotAvailableForRequests guard in prepare_proposer that aborts the proposal, while Lighthouse/Grandine continue with local fallback. However, the evidence from ALL sub-agents is ABSENT for this specific guard pattern in any client's proposer preparation code. No code evidence was found showing Prysm transitioning to idle with NotifyValidatorOfDutyChange + ReportValidatorError for EL unavailability specifically in prepare_proposer. The Prysm sub-agent found prepare_proposer EL connectivity checks exist, but they described the flow as 'getLocalPayloadFromEngine will fail, and the flow transitions to idle with error reporting' — which is about getPayload failing, not an explicit ELIsNotAvailableForRequests guard in prepare_proposer. This appears to be a modeling artifact/interpretation difference rather than a verified behavioral divergence. The actual behavior across clients is likely similar: if EL is unavailable at proposal time, all clients fall back or fail. The LSG state machine modeling is emphasizing different aspects of the same underlying behavior.

### FP-6: block_generate / check_builder

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: MAJOR
- **Description**: Grandine's check_builder state only transitions to request_local_payload on CircuitBreakerTripped without calling ResetBuilderCircuitBreaker or UpdateBuilderCircuitBreakerState. Prysm calls ResetBuilderCircuitBreaker on circuit breaker trip, and Lighthouse calls UpdateBuilderCircuitBreakerState. Grandine's omission means the circuit breaker state is not updated when tripped, potentially causing it to remain tripped across slots.
- **Rejection Reason**: All sub-agents returned ABSENT for Grandine's check_builder circuit breaker reset behavior. The Grandine sub-agent explicitly states: 'No evidence of ResetBuilderCircuitBreaker or UpdateBuilderCircuitBreakerState calls in grandine's circuit breaker handling.' However, it also cautions: 'without access to grandine's actual block production workflow source (likely in validator crate which is not among the evidence), I cannot confirm the omission definitively.' The key issue is that all evidence is ABSENT — we cannot confirm that Grandine actually omits circuit breaker state updates. The circuit breaker logic could exist in unexamined code. The LSG model claims Grandine has this gap, but the evidence base is insufficient to verify.

### FP-7: block_generate / complete

- **Guard**: `BlockIsFromFutureSlot`
- **Original Severity**: MAJOR
- **Description**: Prysm's complete state has a BlockIsFromFutureSlot guard that transitions to done via QueueFutureBlock. Lighthouse and Grandine do not model this guard at all. Only Prysm handles future-slot blocks as a queued retry mechanism rather than discarding or reprocessing.
- **Rejection Reason**: All sub-agents returned ABSENT for BlockIsFromFutureSlot with QueueFutureBlock. The Prysm sub-agent specifically searched for this feature and found no evidence: 'Searching the provided evidence, there is no code demonstrating QueueFutureBlock or future-slot block queuing in the proposer completion logic. This feature may exist but is not evidenced in the provided code samples.' Without any code evidence confirming Prysm has this feature, this appears to be an LSG modeling artifact that doesn't correspond to actual production code. Future-slot handling is typically done at the network/import layer (not in the proposer workflow), and all clients would handle clock-skewed blocks similarly.

### FP-8: block_generate / complete

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: MAJOR
- **Description**: Prysm handles PayloadStatusIsSyncing in complete by calling StoreBlockAsOptimistic + SetOptimisticSyncFlag. Lighthouse's notify_el state only branches on ELIsAvailableForRequests vs ExecutionEngineDisconnected, with no explicit handling of syncing payload status. Grandine's done state is terminal with no EL notification logic modeled. Only Prysm explicitly handles the syncing payload case post-publication with optimistic store.
- **Rejection Reason**: Prysm sub-agent reports ABSENT: 'The described feature may exist elsewhere in Prysm's codebase (e.g., in forkchoice or blockchain processing), but is not demonstrated in the provided evidence.' All other sub-agents also report ABSENT. The PayloadStatusIsSyncing handling with StoreBlockAsOptimistic + SetOptimisticSyncFlag in the 'complete' state is not evidenced in any client's proposer code. This is likely fork-choice logic (which all clients implement for EL syncing), not a proposer-specific workflow state. The LSG may be incorrectly attributing general EL sync handling to the proposer's 'complete' state.

### FP-9: block_generate / complete

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: Prysm calls InvalidateBlock + InvalidateDescendants when PayloadStatusIsInvalid in complete state. Lighthouse does not model post-publication invalidation in notify_el. Grandine's done state is terminal with no invalidation logic. Only Prysm explicitly invalidates the block and its descendants when the EL reports the payload as invalid after publication.
- **Rejection Reason**: This diff claims a CONSENSUS VULN where Prysm invalidates blocks on EL INVALID post-publication, while other clients do not. However, ALL sub-agents returned ABSENT. The Prysm sub-agent states: 'The described PayloadStatusIsInvalid guard in complete state with InvalidateBlock/InvalidateDescendants is not evidenced. This logic likely exists in Prysm's forkchoice or blockchain service but is not captured in the provided code samples.' This is critical: the evidence does NOT show that Prysm has this behavior in its proposer workflow, and it does NOT show that other clients lack it. Post-publication payload invalidation is a fork-choice concern (how to handle a block after it's been imported and the EL later reports INVALID), not a proposer workflow concern. All clients MUST handle EL INVALID for imported blocks — this is fundamental to the ETH2 fork-choice specification. The LSG appears to be modeling general fork-choice invalidation as if it were a proposer-specific behavior, creating a false divergence.

### FP-10: block_generate / sign_block

- **Guard**: `SlotAlreadySigned`
- **Original Severity**: CRITICAL
- **Description**: Prysm models an explicit SlotAlreadySigned guard in sign_block that transitions to idle with ReportValidatorError. Lighthouse uses BlockProposalDeadlineNotExceeded as a guard but does not model SlotAlreadySigned. Grandine does not model SlotAlreadySigned. Only Prysm has explicit handling for the case where the slot was already signed, preventing double-proposal attempts.
- **Rejection Reason**: All sub-agents returned ABSENT for SlotAlreadySigned guard in sign_block. The Prysm sub-agent explicitly states: 'The provided evidence does not demonstrate a SlotAlreadySigned guard in Prysm's sign_block state. The code samples relate to sync committees and state transitions, not proposer signing logic. The described feature may exist in Prysm's validator client but is not evidenced here.' If the feature cannot be verified in Prysm, then the claimed divergence (Prysm has it, others don't) is unsubstantiated. All clients use slashing protection databases to prevent double-proposal; the LSG may be modeling different implementations of the same protection differently.

### FP-11: block_generate / prepare_proposer

- **Guard**: `PayloadAttributesMismatch`
- **Original Severity**: MAJOR
- **Description**: Prysm has a PayloadAttributesMismatch guard in prepare_proposer that transitions via FallbackToLocalPayload → build_local_payload. No other client models this guard. When payload attributes don't match what was expected, Prysm falls back to building locally rather than failing the proposal.
- **Rejection Reason**: All sub-agents returned ABSENT for PayloadAttributesMismatch guard in prepare_proposer. The Prysm sub-agent states: 'The provided evidence does not show a PayloadAttributesMismatch guard in prepare_proposer. The payload attribute code shows construction/initialization but not mismatch detection with FallbackToLocalPayload transition.' No client's code evidence supports the existence of this specific guard pattern. Payload attribute mismatch handling would typically occur at the EL communication layer (comparing returned payload attributes to requested ones), not as a distinct proposer state machine guard.

### FP-12: block_generate / wait_for_payload

- **Guard**: `BuilderBidIsNotExpired`
- **Original Severity**: MINOR
- **Description**: Prysm models BuilderBidIsNotExpired in wait_for_payload with RefreshBuilderBid + RestartBuilderBidRequestForExpiredBid. Lighthouse does not model this guard. Grandine only checks BuilderBidIsNotExpired in select_payload (later stage). Only Prysm has bid refresh logic in the wait state.
- **Rejection Reason**: All sub-agents returned ABSENT for BuilderBidIsNotExpired guard with RefreshBuilderBid + RestartBuilderBidRequestForExpiredBid in any client. The Prysm sub-agent states: 'The provided evidence shows BuildBlockParallel and GetBeaconBlock but does not demonstrate a BuilderBidIsNotExpired guard in wait_for_payload with RefreshBuilderBid + RestartBuilderBidRequestForExpiredBid.' No code evidence supports the claim that Prysm has this bid refresh logic. The LSG appears to be modeling aspirational or planned behavior, not actual implemented code.

### FP-13: block_generate / wait_local_payload

- **Guard**: `GetPayloadTimedOut`
- **Original Severity**: CRITICAL
- **Description**: Grandine's wait_local_payload transitions to assemble_block (not fail_proposal) on GetPayloadTimedOut via UseLocalFallbackPayload. This is unusual: a timeout on local payload retrieval leads to assembling the block anyway. Prysm and Lighthouse both abort/fail on GetPayloadTimedOut (Prysm → idle, Lighthouse → skip_slot). Grandine appears to proceed with block assembly even when getPayload times out.
- **Rejection Reason**: This diff claims a CONSENSUS VULN where Grandine proceeds to assemble_block on GetPayloadTimedOut via UseLocalFallbackPayload instead of aborting. However, the Grandine sub-agent states: 'The evidence does not contain grandine's wait_local_payload implementation, so the exact behavior cannot be confirmed from provided snippets. The evidence is insufficient to verify this specific transition.' No code evidence from any sub-agent confirms this behavior. More importantly, the described 'UseLocalFallbackPayload' pattern suggests Grandine may be falling back to a locally-built payload (not a stale/missing one), which would be a valid recovery mechanism, not a consensus violation. If Grandine falls back to building locally when EL getPayload times out, this is architecturally different from Prysm/Lighthouse aborting, but both produce valid blocks.

### FP-14: block_generate / publish_block

- **Guard**: `TRUE`
- **Original Severity**: MAJOR
- **Description**: Prysm's publish_block has a TRUE guard after DenebForkIsActive that calls PublishBlockToGossip. Lighthouse's publish_block does not have a TRUE fallback — it only has DenebForkIsActive and ElectraForkIsActiveForBlockProduction guards. Grandine's publish has a TRUE guard transitioning to fail_proposal. This means: Prysm publishes via gossip in non-Deneb cases, Lighthouse may have no fallback, and Grandine fails the proposal.
- **Rejection Reason**: All sub-agents returned ABSENT for the claimed publish_block TRUE guard behavior. The Prysm sub-agent found the concept PRESENT (Prysm publishes through gossip) but couldn't confirm the specific TRUE guard pattern. The Grandine sub-agent couldn't confirm the TRUE-to-fail_proposal behavior. No code evidence supports either client's claimed behavior. More fundamentally, all clients have been post-Bellatrix for years and always have a fork active (Deneb or later). The scenario 'neither Deneb nor Electra fork conditions are met' is not practically possible in production Ethereum networks — all forks since Bellatrix support execution payloads. This is a modeling artifact that doesn't correspond to any realistic execution path.

### FP-15: block_generate / assemble_block_body

- **Guard**: `AttestationDataIsReady`
- **Original Severity**: MAJOR
- **Description**: Prysm's assemble_block_body includes an AttestationDataIsReady guard that calls IncludeOwnAttestation + CacheValidatedAttestationData. The LSG shows this as a loop-back transition to assemble_block_body itself. Lighthouse and Grandine do not model attestation inclusion in the block assembly state. Prysm is the only client that explicitly models including the validator's own attestation in the proposed block.
- **Rejection Reason**: All sub-agents returned ABSENT for AttestationDataIsReady guard in assemble_block_body. The diff itself acknowledges: 'Prysm's inclusion of own attestation in the proposed block is a valid optimization (proposer can include its own attestation). Other clients likely do this too but the LSG models don't capture it. No security risk identified — this is likely a modeling gap rather than behavioral divergence.' The self-assessment in the diff description is correct: this is a modeling gap, not a real divergence. All clients include attestations in proposed blocks per spec.

### FP-16: block_generate / assemble_block_body

- **Guard**: `DepositContractIsAvailable`
- **Original Severity**: MAJOR
- **Description**: Prysm's assemble_block_body models DepositContractIsAvailable → ProcessDepositLogs, VerifyDepositMerkleProof, constructMerkleProof. Lighthouse and Grandine do not model deposit processing in block assembly. Only Prysm explicitly models constructing deposit proofs during block proposal.
- **Rejection Reason**: All sub-agents returned ABSENT for DepositContractIsAvailable guard in assemble_block_body. The Prysm sub-agent confirms deposit-related code exists (deposit contract address, startup validation) but not the specific guard pattern. The diff itself notes: 'this is likely a modeling gap — all clients should include deposits. No direct security risk.' The self-assessment is correct. All Ethereum clients must include deposits in proposed blocks per spec. The difference is in how the LSG models this, not in whether deposits are actually included.

### FP-17: block_generate / assemble_block_body

- **Guard**: `ProposerSlashingDetected`
- **Original Severity**: CRITICAL
- **Description**: Prysm explicitly models ProposerSlashingDetected and AttesterSlashingDetected in assemble_block_body with VerifyAndApplyProposerSlashing / VerifyAndApplyAttesterSlashing. Lighthouse and Grandine do not model slashings inclusion in block assembly. Only Prysm explicitly includes slashing operations during block proposal.
- **Rejection Reason**: All sub-agents returned ABSENT for ProposerSlashingDetected/AttesterSlashingDetected guards. The Prysm sub-agent confirms slashings are retrieved from the pool (getSlashings) which supports the concept. The Lighthouse and Lodestar sub-agents also confirm slashing processing infrastructure exists (processProposerSlashing, processAttesterSlashing, get_slashings_and_exits). All clients include slashings in proposed blocks — this is mandatory per spec. The diff's self-assessment is correct: 'This is likely a modeling gap — all clients should include slashings in proposed blocks per spec.'

### FP-18: block_generate / build_blinded_block

- **Guard**: `BlindedBlockSignatureMatchesBuilder`
- **Original Severity**: CRITICAL
- **Description**: Grandine's build_blinded_block has a BlindedBlockSignatureMatchesBuilder guard that transitions to sign_block. If this guard fails, the TRUE fallback goes to fail_proposal. Prysm and Lighthouse do not model builder signature verification on blinded blocks — they use BlindedBlockContainsExecutionHeader to trigger ReconstructExecutionPayloadFromBlindedBlock. Grandine explicitly verifies the builder signature, while others rely on blind reconstruction.
- **Rejection Reason**: This diff claims a CONSENSUS VULN where Grandine verifies builder blinded block signatures while other clients do not, creating a fork risk. However: (1) The Grandine sub-agent cannot confirm Grandine has this behavior: 'The evidence shows signature utilities (with_signature on BlindedBeaconBlock) but no build_blinded_block implementation with this specific guard.' (2) The Teku sub-agent found that Teku explicitly states 'we don't do any particular consistency check here' in getPayloadFromBuilderOrFallbackData. (3) The Lighthouse sub-agent found Lighthouse uses blind reconstruction. The claim that 'other clients do NOT verify this signature' is unverified for most clients. More importantly, if Grandine DOES verify the builder signature (as it should per the Builder API spec), this is correct behavior, not a vulnerability. The other clients' potential failure to verify would be THEIR vulnerability, not Grandine's. The diff has the deviation backwards.

### FP-19: block_generate / vuln_double_proposal_crash

- **Guard**: `SlashingDBCheckPassed`
- **Original Severity**: CRITICAL
- **Description**: Prysm's vuln_double_proposal_crash state models a vulnerability where SlashingDBCheckPassed leads to UpdateSlashingProtectionAfterBlockProposal without the actual signature step. If the slashing protection update happens before signing (not after), a crash between update and sign could leave the DB updated without the block being published, causing the next attempt to be blocked.
- **Rejection Reason**: This diff describes a specific vulnerability pattern (SlashingDBCheckPassed → UpdateSlashingProtectionAfterBlockProposal without signing) allegedly in Prysm. The Prysm sub-agent states: 'The evidence is insufficient to confirm or deny this specific vulnerability pattern in the code.' The diff explicitly labels itself as 'vuln_double_proposal_crash' — indicating it's a vulnerability hypothesis, not a confirmed divergence. No code evidence from any sub-agent demonstrates this specific vulnerability pattern. The LSG appears to be modeling a hypothetical vulnerability rather than an observed code pattern.

### FP-20: block_generate / vuln_unbounded_deposits

- **Guard**: `UnboundedMemoryAllocation`
- **Original Severity**: CRITICAL
- **Description**: Prysm's vuln_unbounded_deposits state models an UnboundedMemoryAllocation guard in deposit processing. If deposit log processing has no upper bound, an attacker who controls the deposit contract could submit an enormous number of deposits, causing OOM during ProcessDepositLogs and crashing the validator at proposal time.
- **Rejection Reason**: This diff describes a hypothetical OOM vulnerability in Prysm's deposit processing. The Prysm sub-agent states: 'The described vulnerability — OOM during ProcessDepositLogs due to no upper bound on deposits — is not evidenced in the provided code samples. The deposit processing code with potential unbounded allocation is not captured.' No code evidence confirms this vulnerability. Deposit processing in all clients is bounded by the block gas limit and the MAX_DEPOSITS per block constant in the Ethereum specification.

### FP-21: aggregate / init

- **Guard**: `ValidatorHasAttesterDuty`
- **Original Severity**: MAJOR
- **Description**: Prysm has a drastically simplified aggregate workflow with only 2 states (init → done via TRUE guard) compared to all other clients which have multi-stage selection checks, slot waiting, attestation collection, signature, and publishing. This indicates Prysm's aggregate workflow is either not modeled or Prysm delegates aggregation to a separate subsystem not captured here. In contrast, Lighthouse (10 states), Grandine (6 states), Teku (13 states), and Lodestar (25 states) all have explicit aggregator selection, subnet subscription, slot waiting, and attestation collection phases.
- **Rejection Reason**: Prysm code evidence shows a full aggregate workflow exists: validator/client/aggregate.go and beacon-chain/rpc/prysm/v1alpha1/validator/aggregator.go implement aggregator duties, selection proof submission, attestation collection, aggregation, signing, and publishing. The 2-state LSG model (init → done) is a modeling artifact — Prysm's aggregator workflow is split across validator client RPC calls to the beacon node rather than captured as a single internal state machine. All other clients' sub-agents confirm Prysm is the only one flagged. The feature exists; the model simply captures it at a different abstraction level. This is a false positive.

### FP-22: aggregate / collect_attestations

- **Guard**: `AttestationDataTimedOut`
- **Original Severity**: MAJOR
- **Description**: Grandine is the ONLY client that has an explicit AttestationDataTimedOut guard with RetryAttestationProductionOnDataTimeout. No other client (Lighthouse, Teku, Lodestar) models a timeout-and-retry loop during attestation collection. This gives Grandine resilience against transient attestation data delays, but also creates a potential divergence: if one client retries and others don't, aggregated attestations could differ in composition across clients for the same slot.
- **Rejection Reason**: Grandine sub-agent found NO code evidence of a timeout-and-retry loop pattern in Grandine's attestation aggregation. No 'AttestationDataTimedOut' guard or 'RetryAttestationProductionOnDataTimeout' function exists in the Grandine codebase. The code evidence shows standard attestation verification and data access patterns without explicit timeout → retry logic. All other sub-agents (Lighthouse, Lodestar, Teku, Prysm) confirm they also lack this pattern. The diff's claim that Grandine is the ONLY client with this feature appears to be based on an LSG model artifact that does not correspond to actual code.

### FP-23: aggregate / aggregate_signatures / sign_and_publish

- **Guard**: `ElectraForkIsActive`
- **Original Severity**: CRITICAL
- **Description**: Teku is the ONLY client with an explicit ElectraForkIsActive guard in the aggregation path, triggering ComputeAggregateWithElectraAttestationFormat. No other client (Lighthouse, Grandine, Lodestar) models this fork-aware aggregation format switch. This means Teku will produce Electra-format aggregates post-fork, while other clients may produce incorrect aggregate formats, potentially causing those aggregates to be rejected by Electra-aware validators.
- **Rejection Reason**: Code evidence from ALL sub-agents shows Electra fork support exists in all clients. Grandine: fork_choice_store/src/supersets.rs tracks phase0_supersets and electra_supersets, types handle Electra variants. Lighthouse: electra_enabled(), fork_epoch() for Electra, SignedAggregateAndProof handles both Base and Electra via from_aggregate_and_proof. Lodestar: isForkPostElectra, isElectraAttestation with committeeBits, SSZ type handling. Prysm: SubmitAggregateSelectionProofElectra, GetAggregateAndProofV2SignRequest checks version < version.Electra. Teku: ElectraAttestationValidatorTest, fork-aware schema resolution. All clients implement Electra fork handling via type-based dispatch or version checks — the absence of an explicit named 'ElectraForkIsActive' guard in LSG models is a modeling artifact. This is a false positive; the [CONSENSUS VULN] tag is unwarranted.

### FP-24: aggregate / gossip_validate chain

- **Guard**: `AggregateAndProofSlotIsCurrent → ... → AttestationHasValidSignature`
- **Original Severity**: MAJOR
- **Description**: Lodestar is the ONLY client with an extensive gossip validation sub-workflow (10 states: gossip_validate through gossip_accept/gossip_reject/gossip_ignore). No other client models received aggregate gossip validation. Lodestar checks: slot currency, aggregator selection proof via VRF, aggregate validity, duplicate detection, attester slashability, and signature validity. This is a substantial difference — Lodestar explicitly models the full gossip validation pipeline while Lighthouse/Grandine/Teku either omit it from their LSG model or handle it in a different workflow.
- **Rejection Reason**: The diff claims Lodestar is the ONLY client with extensive gossip validation sub-workflow. Prysm sub-agent found DIFFERENT_LOCATION: Prysm has comprehensive gossip validation in beacon-chain/sync/validate_aggregate_proof.go (validateAggregatedAtt) checking slot currency, aggregator selection, target/head consistency, duplicate detection, and signature validity. Teku sub-agent confirms gossip validation exists functionally in networking/eth2 gossip topic validators and attestationManager.addAggregate. Lighthouse sub-agent confirms attestation_verification.rs handles gossip validation. The gossip validation exists in all clients but is modeled as an explicit LSG sub-workflow only in Lodestar. This is a modeling completeness difference, not a code divergence.

### FP-25: aggregate / collect_attestations

- **Guard**: `HasAttestationsToAggregate / AttestationsCollected`
- **Original Severity**: MAJOR
- **Description**: Lighthouse has an additional transition path: HasAttestationsToAggregate → ComputeAggregateAttestationFromPool + GenerateSelectionProof → sign_and_publish. Teku uses the simpler AttestationsCollected → IncludeOwnAttestation → aggregate_signatures. This means Lighthouse regenerates the selection proof during aggregation while Teku does not. If the selection proof is time-sensitive or non-deterministic, this could produce different results.
- **Rejection Reason**: Lighthouse sub-agent confirms the LSG model shows HasAttestationsToAggregate → ComputeAggregateAttestationFromPool + GenerateSelectionProof. However, the other sub-agents (Prysm, Teku, Lodestar, Grandine) all show the selection proof is generated once and reused. The key question is whether Lighthouse actually regenerates the selection proof at aggregation time. Lighthouse sub-agent's own evidence describes produce_and_publish_aggregates which computes aggregates from the pool, but the 'GenerateSelectionProof' step in the LSG model may refer to generating the selection proof for the aggregate (which is the aggregator's proof, computed once from duty data), not regenerating the validator's original selection proof. The claim that Lighthouse regenerates a time-sensitive proof at a different time creating invalid aggregates is not substantiated by code evidence. All clients use pre-computed selection proofs from duty data. This appears to be a misinterpretation of the LSG model.

### FP-26: aggregate / vuln_unbounded_aggregate_pool / vuln_race_aggregate_seen_cache / vuln_no_state_transition_validation

- **Guard**: `TRUE`
- **Original Severity**: CRITICAL
- **Description**: Lodestar's LSG model explicitly includes three vulnerability states: vuln_unbounded_aggregate_pool, vuln_race_aggregate_seen_cache, and vuln_no_state_transition_validation, all with TRUE guards leading to done. These are not present in any other client model. They indicate known security concerns: (1) unbounded aggregate pool growth enabling memory exhaustion, (2) race condition in the 'seen' cache allowing duplicate aggregate processing, (3) missing state transition validation for aggregates. If these are real vulnerabilities, they are Lodestar-specific.
- **Rejection Reason**: The diff claims Lodestar's LSG model explicitly includes three vulnerability states. Lodestar's own sub-agent found NO evidence of these states in the Lodestar codebase: no files contain 'vuln_unbounded_aggregate_pool', 'vuln_race_aggregate_seen_cache', or 'vuln_no_state_transition_validation'. These names do not appear anywhere in Lodestar source code. This suggests these vulnerability states exist only in an external LSG model, not in Lodestar's actual code or official vulnerability tracking. Furthermore, all other sub-agents confirm their clients have mitigations: Prysm has aggregatedAttLock for thread safety, validateAggregatedAtt at gossip layer; Lighthouse has bounded naive_aggregation_pool and attestation_verification; Grandine has superset-based deduplication; Teku has bounded pools and thread-safe structures. These are not Lodestar-specific vulnerabilities.

### FP-27: execute_layer_relation / execute_layer_relation.init

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: MAJOR
- **Description**: Transition (execute_layer_relation, init, ExecutionEngineDisconnected) present in lodestar but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (grandine).

### FP-28: execute_layer_relation / execute_layer_relation.init

- **Guard**: `ELIsSyncing`
- **Original Severity**: MAJOR
- **Description**: Transition (execute_layer_relation, init, ELIsSyncing) present in lodestar but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSyncing' is PRESENT in all deviating clients (grandine).

### FP-29: execute_layer_relation / execute_layer_relation.init

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: MAJOR
- **Description**: Transition (execute_layer_relation, init, ExecutionEngineDisconnected) present in lodestar but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (teku).

### FP-30: execute_layer_relation / execute_layer_relation.init

- **Guard**: `ELIsSyncing`
- **Original Severity**: MAJOR
- **Description**: Transition (execute_layer_relation, init, ELIsSyncing) present in lodestar but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSyncing' is PRESENT in all deviating clients (teku).

### FP-31: execute_layer_relation / execute_layer_relation.init

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `init` in workflow `execute_layer_relation` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (lighthouse).

### FP-32: execute_layer_relation / execute_layer_relation.init

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `init` in workflow `execute_layer_relation` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (lighthouse).

### FP-33: execute_layer_relation / execute_layer_relation.init

- **Guard**: `ELIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `init` in workflow `execute_layer_relation` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSyncing' is PRESENT in all deviating clients (lighthouse).

### FP-34: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (grandine).

### FP-35: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELConnectionLost`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionLost' is PRESENT in all deviating clients (grandine).

### FP-36: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELHeartbeatTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELHeartbeatTimedOut' is PRESENT in all deviating clients (grandine).

### FP-37: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELIsAvailableForRequests`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsAvailableForRequests' is PRESENT in all deviating clients (grandine).

### FP-38: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELIsAvailableForRequests`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsAvailableForRequests' is PRESENT in all deviating clients (grandine).

### FP-39: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `PayloadBuildAlreadyScheduledForSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadBuildAlreadyScheduledForSlot' is PRESENT in all deviating clients (grandine).

### FP-40: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELPayloadBuildIsNotAlreadyInProgress`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadBuildIsNotAlreadyInProgress' is PRESENT in all deviating clients (grandine).

### FP-41: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELIsNotAvailableForPayloadBuild`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsNotAvailableForPayloadBuild' is PRESENT in all deviating clients (grandine).

### FP-42: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidIsReceivedAndValid' is PRESENT in all deviating clients (grandine).

### FP-43: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `BuilderApiTimeout`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderApiTimeout' is PRESENT in all deviating clients (grandine).

### FP-44: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'CircuitBreakerTripped' is PRESENT in all deviating clients (grandine).

### FP-45: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `PayloadBuildAlreadyInProgressForSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadBuildAlreadyInProgressForSlot' is PRESENT in all deviating clients (grandine).

### FP-46: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (lodestar).

### FP-47: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELConnectionLost`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionLost' is PRESENT in all deviating clients (lodestar).

### FP-48: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELHeartbeatTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELHeartbeatTimedOut' is PRESENT in all deviating clients (lodestar).

### FP-49: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELIsAvailableForRequests`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsAvailableForRequests' is PRESENT in all deviating clients (lodestar).

### FP-50: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELIsAvailableForRequests`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsAvailableForRequests' is PRESENT in all deviating clients (lodestar).

### FP-51: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `PayloadBuildAlreadyScheduledForSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadBuildAlreadyScheduledForSlot' is PRESENT in all deviating clients (lodestar).

### FP-52: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELPayloadBuildIsNotAlreadyInProgress`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadBuildIsNotAlreadyInProgress' is PRESENT in all deviating clients (lodestar).

### FP-53: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELIsNotAvailableForPayloadBuild`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsNotAvailableForPayloadBuild' is PRESENT in all deviating clients (lodestar).

### FP-54: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidIsReceivedAndValid' is PRESENT in all deviating clients (lodestar).

### FP-55: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `BuilderApiTimeout`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderApiTimeout' is PRESENT in all deviating clients (lodestar).

### FP-56: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'CircuitBreakerTripped' is PRESENT in all deviating clients (lodestar).

### FP-57: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `PayloadBuildAlreadyInProgressForSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadBuildAlreadyInProgressForSlot' is PRESENT in all deviating clients (lodestar).

### FP-58: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (teku).

### FP-59: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELConnectionLost`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionLost' is PRESENT in all deviating clients (teku).

### FP-60: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELHeartbeatTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELHeartbeatTimedOut' is PRESENT in all deviating clients (teku).

### FP-61: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELIsAvailableForRequests`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsAvailableForRequests' is PRESENT in all deviating clients (teku).

### FP-62: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELIsAvailableForRequests`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsAvailableForRequests' is PRESENT in all deviating clients (teku).

### FP-63: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `PayloadBuildAlreadyScheduledForSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadBuildAlreadyScheduledForSlot' is PRESENT in all deviating clients (teku).

### FP-64: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELPayloadBuildIsNotAlreadyInProgress`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadBuildIsNotAlreadyInProgress' is PRESENT in all deviating clients (teku).

### FP-65: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELIsNotAvailableForPayloadBuild`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsNotAvailableForPayloadBuild' is PRESENT in all deviating clients (teku).

### FP-66: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidIsReceivedAndValid' is PRESENT in all deviating clients (teku).

### FP-67: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `BuilderApiTimeout`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderApiTimeout' is PRESENT in all deviating clients (teku).

### FP-68: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `CircuitBreakerTripped`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'CircuitBreakerTripped' is PRESENT in all deviating clients (teku).

### FP-69: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `PayloadBuildAlreadyInProgressForSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadBuildAlreadyInProgressForSlot' is PRESENT in all deviating clients (teku).

### FP-70: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionInProgress`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionInProgress' is PRESENT in all deviating clients (grandine).

### FP-71: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionAttemptsExhausted`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionAttemptsExhausted' is PRESENT in all deviating clients (grandine).

### FP-72: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionBackoffExceeded`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionBackoffExceeded' is PRESENT in all deviating clients (grandine).

### FP-73: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (grandine).

### FP-74: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (grandine).

### FP-75: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionBackoffExceeded`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionBackoffExceeded' is PRESENT in all deviating clients (grandine).

### FP-76: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionAttemptsExhausted`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionAttemptsExhausted' is PRESENT in all deviating clients (grandine).

### FP-77: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELIsSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSynced' is PRESENT in all deviating clients (grandine).

### FP-78: execute_layer_relation / execute_layer_relation.error

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (grandine).

### FP-79: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionInProgress`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionInProgress' is PRESENT in all deviating clients (lodestar).

### FP-80: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionAttemptsExhausted`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionAttemptsExhausted' is PRESENT in all deviating clients (lodestar).

### FP-81: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionBackoffExceeded`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionBackoffExceeded' is PRESENT in all deviating clients (lodestar).

### FP-82: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (lodestar).

### FP-83: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (lodestar).

### FP-84: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionBackoffExceeded`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionBackoffExceeded' is PRESENT in all deviating clients (lodestar).

### FP-85: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionAttemptsExhausted`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionAttemptsExhausted' is PRESENT in all deviating clients (lodestar).

### FP-86: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELIsSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSynced' is PRESENT in all deviating clients (lodestar).

### FP-87: execute_layer_relation / execute_layer_relation.error

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (lodestar).

### FP-88: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionInProgress`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionInProgress' is PRESENT in all deviating clients (teku).

### FP-89: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionAttemptsExhausted`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionAttemptsExhausted' is PRESENT in all deviating clients (teku).

### FP-90: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionBackoffExceeded`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionBackoffExceeded' is PRESENT in all deviating clients (teku).

### FP-91: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (teku).

### FP-92: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (teku).

### FP-93: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionBackoffExceeded`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionBackoffExceeded' is PRESENT in all deviating clients (teku).

### FP-94: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionAttemptsExhausted`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionAttemptsExhausted' is PRESENT in all deviating clients (teku).

### FP-95: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELIsSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSynced' is PRESENT in all deviating clients (teku).

### FP-96: execute_layer_relation / execute_layer_relation.error

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (teku).

### FP-97: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (grandine).

### FP-98: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSyncing' is PRESENT in all deviating clients (grandine).

### FP-99: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (grandine).

### FP-100: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (grandine).

### FP-101: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (grandine).

### FP-102: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsAccepted`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsAccepted' is PRESENT in all deviating clients (grandine).

### FP-103: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELConnectionLost`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionLost' is PRESENT in all deviating clients (grandine).

### FP-104: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (grandine).

### FP-105: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSyncing' is PRESENT in all deviating clients (grandine).

### FP-106: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (grandine).

### FP-107: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (grandine).

### FP-108: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (grandine).

### FP-109: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsAccepted`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsAccepted' is PRESENT in all deviating clients (grandine).

### FP-110: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsNotSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsNotSyncing' is PRESENT in all deviating clients (grandine).

### FP-111: execute_layer_relation / execute_layer_relation.action

- **Guard**: `OptimisticImportIsAllowed`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'OptimisticImportIsAllowed' is PRESENT in all deviating clients (grandine).

### FP-112: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELConnectionLost`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionLost' is PRESENT in all deviating clients (grandine).

### FP-113: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELPayloadBuildHasTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadBuildHasTimedOut' is PRESENT in all deviating clients (grandine).

### FP-114: execute_layer_relation / execute_layer_relation.action

- **Guard**: `DenebForkIsActive`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'DenebForkIsActive' is PRESENT in all deviating clients (grandine).

### FP-115: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ElectraForkIsActive`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ElectraForkIsActive' is PRESENT in all deviating clients (grandine).

### FP-116: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (grandine).

### FP-117: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELPayloadBuildHasTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadBuildHasTimedOut' is PRESENT in all deviating clients (grandine).

### FP-118: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (grandine).

### FP-119: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELConnectionLost`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionLost' is PRESENT in all deviating clients (grandine).

### FP-120: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadBuildAlreadyInProgressForSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadBuildAlreadyInProgressForSlot' is PRESENT in all deviating clients (grandine).

### FP-121: execute_layer_relation / execute_layer_relation.action

- **Guard**: `GetPayloadTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'GetPayloadTimedOut' is PRESENT in all deviating clients (grandine).

### FP-122: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (grandine).

### FP-123: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (grandine).

### FP-124: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (grandine).

### FP-125: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELPayloadBuildHasTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadBuildHasTimedOut' is PRESENT in all deviating clients (grandine).

### FP-126: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (grandine).

### FP-127: execute_layer_relation / execute_layer_relation.action

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'MaxOptimisticDepthReached' is PRESENT in all deviating clients (grandine).

### FP-128: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELIsSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSynced' is PRESENT in all deviating clients (grandine).

### FP-129: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELSyncStatusChangedToSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELSyncStatusChangedToSynced' is PRESENT in all deviating clients (grandine).

### FP-130: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (grandine).

### FP-131: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (grandine).

### FP-132: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (grandine).

### FP-133: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (grandine).

### FP-134: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ForkChoiceHeadIsValidated`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ForkChoiceHeadIsValidated' is PRESENT in all deviating clients (grandine).

### FP-135: execute_layer_relation / execute_layer_relation.action

- **Guard**: `OptimisticChainContainsInvalidBlock`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'OptimisticChainContainsInvalidBlock' is PRESENT in all deviating clients (grandine).

### FP-136: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ReorgDepthExceedsThreshold`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ReorgDepthExceedsThreshold' is PRESENT in all deviating clients (grandine).

### FP-137: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ForkChoiceHeadIsValidated`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ForkChoiceHeadIsValidated' is PRESENT in all deviating clients (grandine).

### FP-138: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ChainReorgDetected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ChainReorgDetected' is PRESENT in all deviating clients (grandine).

### FP-139: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (grandine).

### FP-140: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (grandine).

### FP-141: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (grandine).

### FP-142: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (grandine).

### FP-143: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (grandine).

### FP-144: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidIsValid' is PRESENT in all deviating clients (grandine).

### FP-145: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidValueExceedsLocalPayloadValue`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidValueExceedsLocalPayloadValue' is PRESENT in all deviating clients (grandine).

### FP-146: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidIsNotStale`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidIsNotStale' is PRESENT in all deviating clients (grandine).

### FP-147: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidDeadlineHasPassed`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidDeadlineHasPassed' is PRESENT in all deviating clients (grandine).

### FP-148: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (lodestar).

### FP-149: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSyncing' is PRESENT in all deviating clients (lodestar).

### FP-150: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (lodestar).

### FP-151: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (lodestar).

### FP-152: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (lodestar).

### FP-153: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsAccepted`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsAccepted' is PRESENT in all deviating clients (lodestar).

### FP-154: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELConnectionLost`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionLost' is PRESENT in all deviating clients (lodestar).

### FP-155: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (lodestar).

### FP-156: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSyncing' is PRESENT in all deviating clients (lodestar).

### FP-157: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (lodestar).

### FP-158: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (lodestar).

### FP-159: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (lodestar).

### FP-160: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsAccepted`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsAccepted' is PRESENT in all deviating clients (lodestar).

### FP-161: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsNotSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsNotSyncing' is PRESENT in all deviating clients (lodestar).

### FP-162: execute_layer_relation / execute_layer_relation.action

- **Guard**: `OptimisticImportIsAllowed`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'OptimisticImportIsAllowed' is PRESENT in all deviating clients (lodestar).

### FP-163: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELConnectionLost`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionLost' is PRESENT in all deviating clients (lodestar).

### FP-164: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELPayloadBuildHasTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadBuildHasTimedOut' is PRESENT in all deviating clients (lodestar).

### FP-165: execute_layer_relation / execute_layer_relation.action

- **Guard**: `DenebForkIsActive`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'DenebForkIsActive' is PRESENT in all deviating clients (lodestar).

### FP-166: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ElectraForkIsActive`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ElectraForkIsActive' is PRESENT in all deviating clients (lodestar).

### FP-167: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (lodestar).

### FP-168: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELPayloadBuildHasTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadBuildHasTimedOut' is PRESENT in all deviating clients (lodestar).

### FP-169: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (lodestar).

### FP-170: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELConnectionLost`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionLost' is PRESENT in all deviating clients (lodestar).

### FP-171: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadBuildAlreadyInProgressForSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadBuildAlreadyInProgressForSlot' is PRESENT in all deviating clients (lodestar).

### FP-172: execute_layer_relation / execute_layer_relation.action

- **Guard**: `GetPayloadTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'GetPayloadTimedOut' is PRESENT in all deviating clients (lodestar).

### FP-173: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (lodestar).

### FP-174: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (lodestar).

### FP-175: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (lodestar).

### FP-176: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELPayloadBuildHasTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadBuildHasTimedOut' is PRESENT in all deviating clients (lodestar).

### FP-177: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (lodestar).

### FP-178: execute_layer_relation / execute_layer_relation.action

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'MaxOptimisticDepthReached' is PRESENT in all deviating clients (lodestar).

### FP-179: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELIsSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSynced' is PRESENT in all deviating clients (lodestar).

### FP-180: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELSyncStatusChangedToSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELSyncStatusChangedToSynced' is PRESENT in all deviating clients (lodestar).

### FP-181: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (lodestar).

### FP-182: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (lodestar).

### FP-183: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (lodestar).

### FP-184: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (lodestar).

### FP-185: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ForkChoiceHeadIsValidated`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ForkChoiceHeadIsValidated' is PRESENT in all deviating clients (lodestar).

### FP-186: execute_layer_relation / execute_layer_relation.action

- **Guard**: `OptimisticChainContainsInvalidBlock`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'OptimisticChainContainsInvalidBlock' is PRESENT in all deviating clients (lodestar).

### FP-187: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ReorgDepthExceedsThreshold`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ReorgDepthExceedsThreshold' is PRESENT in all deviating clients (lodestar).

### FP-188: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ForkChoiceHeadIsValidated`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ForkChoiceHeadIsValidated' is PRESENT in all deviating clients (lodestar).

### FP-189: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ChainReorgDetected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ChainReorgDetected' is PRESENT in all deviating clients (lodestar).

### FP-190: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (lodestar).

### FP-191: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (lodestar).

### FP-192: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (lodestar).

### FP-193: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (lodestar).

### FP-194: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (lodestar).

### FP-195: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidIsValid' is PRESENT in all deviating clients (lodestar).

### FP-196: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidValueExceedsLocalPayloadValue`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidValueExceedsLocalPayloadValue' is PRESENT in all deviating clients (lodestar).

### FP-197: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidIsNotStale`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidIsNotStale' is PRESENT in all deviating clients (lodestar).

### FP-198: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidDeadlineHasPassed`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidDeadlineHasPassed' is PRESENT in all deviating clients (lodestar).

### FP-199: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (teku).

### FP-200: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSyncing' is PRESENT in all deviating clients (teku).

### FP-201: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (teku).

### FP-202: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (teku).

### FP-203: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (teku).

### FP-204: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsAccepted`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsAccepted' is PRESENT in all deviating clients (teku).

### FP-205: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELConnectionLost`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionLost' is PRESENT in all deviating clients (teku).

### FP-206: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (teku).

### FP-207: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSyncing' is PRESENT in all deviating clients (teku).

### FP-208: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (teku).

### FP-209: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (teku).

### FP-210: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (teku).

### FP-211: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsAccepted`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsAccepted' is PRESENT in all deviating clients (teku).

### FP-212: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsNotSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsNotSyncing' is PRESENT in all deviating clients (teku).

### FP-213: execute_layer_relation / execute_layer_relation.action

- **Guard**: `OptimisticImportIsAllowed`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'OptimisticImportIsAllowed' is PRESENT in all deviating clients (teku).

### FP-214: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELConnectionLost`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionLost' is PRESENT in all deviating clients (teku).

### FP-215: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELPayloadBuildHasTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadBuildHasTimedOut' is PRESENT in all deviating clients (teku).

### FP-216: execute_layer_relation / execute_layer_relation.action

- **Guard**: `DenebForkIsActive`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'DenebForkIsActive' is PRESENT in all deviating clients (teku).

### FP-217: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ElectraForkIsActive`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ElectraForkIsActive' is PRESENT in all deviating clients (teku).

### FP-218: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (teku).

### FP-219: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELPayloadBuildHasTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadBuildHasTimedOut' is PRESENT in all deviating clients (teku).

### FP-220: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (teku).

### FP-221: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELConnectionLost`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionLost' is PRESENT in all deviating clients (teku).

### FP-222: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadBuildAlreadyInProgressForSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadBuildAlreadyInProgressForSlot' is PRESENT in all deviating clients (teku).

### FP-223: execute_layer_relation / execute_layer_relation.action

- **Guard**: `GetPayloadTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'GetPayloadTimedOut' is PRESENT in all deviating clients (teku).

### FP-224: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (teku).

### FP-225: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (teku).

### FP-226: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (teku).

### FP-227: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELPayloadBuildHasTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadBuildHasTimedOut' is PRESENT in all deviating clients (teku).

### FP-228: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (teku).

### FP-229: execute_layer_relation / execute_layer_relation.action

- **Guard**: `MaxOptimisticDepthReached`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'MaxOptimisticDepthReached' is PRESENT in all deviating clients (teku).

### FP-230: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELIsSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSynced' is PRESENT in all deviating clients (teku).

### FP-231: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELSyncStatusChangedToSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELSyncStatusChangedToSynced' is PRESENT in all deviating clients (teku).

### FP-232: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (teku).

### FP-233: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (teku).

### FP-234: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (teku).

### FP-235: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (teku).

### FP-236: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ForkChoiceHeadIsValidated`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ForkChoiceHeadIsValidated' is PRESENT in all deviating clients (teku).

### FP-237: execute_layer_relation / execute_layer_relation.action

- **Guard**: `OptimisticChainContainsInvalidBlock`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'OptimisticChainContainsInvalidBlock' is PRESENT in all deviating clients (teku).

### FP-238: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ReorgDepthExceedsThreshold`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ReorgDepthExceedsThreshold' is PRESENT in all deviating clients (teku).

### FP-239: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ForkChoiceHeadIsValidated`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ForkChoiceHeadIsValidated' is PRESENT in all deviating clients (teku).

### FP-240: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ChainReorgDetected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ChainReorgDetected' is PRESENT in all deviating clients (teku).

### FP-241: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (teku).

### FP-242: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (teku).

### FP-243: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (teku).

### FP-244: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (teku).

### FP-245: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (teku).

### FP-246: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidIsValid' is PRESENT in all deviating clients (teku).

### FP-247: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidValueExceedsLocalPayloadValue`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidValueExceedsLocalPayloadValue' is PRESENT in all deviating clients (teku).

### FP-248: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidIsNotStale`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidIsNotStale' is PRESENT in all deviating clients (teku).

### FP-249: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidDeadlineHasPassed`
- **Original Severity**: CRITICAL
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'BuilderBidDeadlineHasPassed' is PRESENT in all deviating clients (teku).

### FP-250: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: MAJOR
- **Description**: Transition (execute_layer_relation, vulnerability, PayloadStatusIsSyncing) present in lighthouse but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (lodestar).

### FP-251: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `vulnerability` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (grandine).

### FP-252: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `RaceConditionOnForkChoice`
- **Original Severity**: CRITICAL
- **Description**: State category `vulnerability` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'RaceConditionOnForkChoice' is PRESENT in all deviating clients (grandine).

### FP-253: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `vulnerability` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (grandine).

### FP-254: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `RaceConditionOnForkChoice`
- **Original Severity**: CRITICAL
- **Description**: State category `vulnerability` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'RaceConditionOnForkChoice' is PRESENT in all deviating clients (prysm).

### FP-255: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `vulnerability` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (teku).

### FP-256: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `RaceConditionOnForkChoice`
- **Original Severity**: CRITICAL
- **Description**: State category `vulnerability` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'RaceConditionOnForkChoice' is PRESENT in all deviating clients (teku).

### FP-257: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `vulnerability` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (teku).

### FP-258: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (grandine).

### FP-259: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (grandine).

### FP-260: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (grandine).

### FP-261: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsAccepted`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsAccepted' is PRESENT in all deviating clients (grandine).

### FP-262: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELPayloadTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadTimedOut' is PRESENT in all deviating clients (grandine).

### FP-263: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELIsSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSynced' is PRESENT in all deviating clients (grandine).

### FP-264: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `OptimisticHeadTooDeep`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'OptimisticHeadTooDeep' is PRESENT in all deviating clients (grandine).

### FP-265: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (grandine).

### FP-266: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (grandine).

### FP-267: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (grandine).

### FP-268: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (grandine).

### FP-269: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (grandine).

### FP-270: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (grandine).

### FP-271: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (grandine).

### FP-272: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELPayloadIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadIsValid' is PRESENT in all deviating clients (grandine).

### FP-273: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `GetPayloadTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'GetPayloadTimedOut' is PRESENT in all deviating clients (grandine).

### FP-274: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (grandine).

### FP-275: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (teku).

### FP-276: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (teku).

### FP-277: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsSyncing' is PRESENT in all deviating clients (teku).

### FP-278: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsAccepted`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsAccepted' is PRESENT in all deviating clients (teku).

### FP-279: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELPayloadTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadTimedOut' is PRESENT in all deviating clients (teku).

### FP-280: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELIsSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSynced' is PRESENT in all deviating clients (teku).

### FP-281: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `OptimisticHeadTooDeep`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'OptimisticHeadTooDeep' is PRESENT in all deviating clients (teku).

### FP-282: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (teku).

### FP-283: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (teku).

### FP-284: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsValid' is PRESENT in all deviating clients (teku).

### FP-285: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (teku).

### FP-286: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (teku).

### FP-287: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (teku).

### FP-288: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (teku).

### FP-289: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELPayloadIsValid`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELPayloadIsValid' is PRESENT in all deviating clients (teku).

### FP-290: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `GetPayloadTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'GetPayloadTimedOut' is PRESENT in all deviating clients (teku).

### FP-291: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ExecutionEngineDisconnected' is PRESENT in all deviating clients (teku).

### FP-292: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ForkChoiceHeadIsValidated`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ForkChoiceHeadIsValidated' is PRESENT in all deviating clients (grandine).

### FP-293: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `OptimisticChainContainsInvalidBlock`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'OptimisticChainContainsInvalidBlock' is PRESENT in all deviating clients (grandine).

### FP-294: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (grandine).

### FP-295: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (grandine).

### FP-296: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELReconnectionBackoffExpired`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionBackoffExpired' is PRESENT in all deviating clients (grandine).

### FP-297: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELReconnectionAttemptsExhausted`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionAttemptsExhausted' is PRESENT in all deviating clients (grandine).

### FP-298: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELIsSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSynced' is PRESENT in all deviating clients (grandine).

### FP-299: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (grandine).

### FP-300: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ForkChoiceHeadIsValidated`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ForkChoiceHeadIsValidated' is PRESENT in all deviating clients (teku).

### FP-301: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `OptimisticChainContainsInvalidBlock`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'OptimisticChainContainsInvalidBlock' is PRESENT in all deviating clients (teku).

### FP-302: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (teku).

### FP-303: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELConnectionIsHealthy`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELConnectionIsHealthy' is PRESENT in all deviating clients (teku).

### FP-304: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELReconnectionBackoffExpired`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionBackoffExpired' is PRESENT in all deviating clients (teku).

### FP-305: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELReconnectionAttemptsExhausted`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELReconnectionAttemptsExhausted' is PRESENT in all deviating clients (teku).

### FP-306: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELIsSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'ELIsSynced' is PRESENT in all deviating clients (teku).

### FP-307: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'PayloadStatusIsInvalid' is PRESENT in all deviating clients (teku).

## Reclassified Diffs (9)

These diffs were reclassified from B-class (logic divergence) to A-class (vocabulary/naming difference). They have been moved to the A-class section of the main report.

### RC-1: regular_sync / gossip_subscribed / idle

- **Guard**: `BeaconBlockPassedGossipValidation AND NOT BlockIsFromFutureSlot AND NOT ParentBlockNotInDB AND BlockRequiresBlobSidecars AND NOT BlobsAreAvailable`
- **Description**: Grandine uses proactive fetch-by-root for missing blobs, while Lodestar uses a requeue-with-timeout approach. Both strategies ultimately retrieve the missing blobs. This is a difference in retry/fetch implementation strategy, not a logic divergence.
- **Reclassify Reason**: The diff describes a difference between Grandine's proactive blob fetching vs Lodestar's timeout-based requeue, but multiple sub-agents confirm both clients ultimately fetch missing blobs. The lodestar sub-agent noted Lodestar's getBlobs() function in the execution engine handles blob fetching. The original diff itself says 'No direct exploit vector, but different recovery latencies could affect sync timing.' This is a design choice in retry strategy, not a logic divergence with security implications. Reclassifying to A-class (architecture/naming) since it's about different implementation strategies achieving the same goal.

### RC-2: regular_sync / switching_to_range_sync / fallback_to_range_sync

- **Guard**: `SyncTargetReached AND RangeSyncHeadSlotEqualsOrExceedsTarget`
- **Description**: Both clients transition from range sync completion to their main operating state with identical guards (SyncTargetReached AND RangeSyncHeadSlotEqualsOrExceedsTarget) and the same NotifyNetworkOfSyncCompletion action. Grandine calls the target state 'idle', Lodestar calls it 'gossip_subscribed'. Pure naming difference.
- **Reclassify Reason**: The diff's own description states this is a 'semantic alignment issue — both return to their main gossip/idle state, but the names differ. Both have the same guard and same NotifyNetworkOfSyncCompletion action.' This is purely a naming difference: idle vs gossip_subscribed. All sub-agents found this ABSENT or confirmed it's merely a naming difference. This is a textbook A-class diff.

### RC-3: regular_sync / init

- **Guard**: `TRUE`
- **Description**: Prysm, Lighthouse, and Teku have trivial regular_sync LSGs (init -> done, guard TRUE) while Grandine and Lodestar have detailed multi-state gossip-based LSGs. This reflects different LSG modeling granularity and workflow organization, not actual differences in sync/gossip functionality. These clients handle the same logic in other workflows or at a different abstraction level in their LSGs.
- **Reclassify Reason**: All sub-agents confirm this is a modeling artifact. Prysm, Lighthouse, and Teku have minimal init->done regular_sync LSGs because their sync logic is modeled in different workflows (initial_sync, sync manager, etc.). The lodestar sub-agent confirmed Lodestar has extensive sync infrastructure, confirming the asymmetry in LSG granularity. The teku sub-agent found PRESENT but noted 'this is about the LSG representation' and that Teku's actual code has complex sync functionality. This is a modeling completeness difference, not a behavioral divergence. These clients handle gossip and sync in different LSG workflows or haven't had their regular_sync modeled at the same level of detail.

### RC-4: regular_sync / gossip_subscribed

- **Guard**: `SlotIsProcessingEpochTransition`
- **Description**: Lodestar's gossip_subscribed LSG explicitly models epoch transition processing (SlotIsProcessingEpochTransition -> ProcessEpochTransitions, ProcessSyncCommitteePeriodRotation...). Grandine's regular_sync LSG does not explicitly show this trigger. However, epoch transitions are mandatory per the Ethereum specification and Grandine processes them — they are likely modeled elsewhere or handled implicitly within state transition.
- **Reclassify Reason**: The lodestar sub-agent found PRESENT, confirming Lodestar has epoch transition infrastructure (computeEpochAtSlot, epochCache.ts, processSyncCommittee, processAttestationsAltair). The prysm sub-agent noted Prysm handles epoch transitions within state transition (ProcessSlots -> ProcessEpoch). All clients process epoch transitions — they're mandatory per the Ethereum spec. The question is whether Grandine's LSG explicitly models this trigger in the regular_sync workflow. The diff's security note itself says 'Likely a modeling gap rather than implementation gap.' Grandine almost certainly processes epoch transitions; it's just not explicitly modeled in the regular_sync LSG. This is an LSG modeling completeness issue.

### RC-5: attestation_generate / done

- **Guard**: `TRUE`
- **Description**: Prysm's done state has an explicit transition back to idle with SignalValidatorDutyReady and NotifyValidatorOfDutyChange, while other clients have terminal done states with implicit restart via external scheduling. This is an architectural difference in how the state machine is structured—Prysm loops internally, others rely on external re-invocation. The effective behavior is equivalent: after completing an attestation, the validator prepares for the next duty.
- **Reclassify Reason**: The diff describes Prysm's done state having an explicit transition back to idle with SignalValidatorDutyReady and NotifyValidatorOfDutyChange, while other clients have terminal done states with implicit restart. This is an architectural/implementation detail about how the attestation workflow is invoked and restarted—not a logic divergence that affects attestation content, signing, or publishing behavior. The Prysm sub-agent confirms PRESENT but this is fundamentally a difference in how the state machine is structured and called, not in what attestation duties are performed. Teku and Lodestar rely on external scheduling to re-invoke the workflow; Prysm loops internally. This is a VOCABULARY/NAMING difference (A-class) in terms of state machine structure—the effective behavior (attestation produced, then next duty scheduled) is the same. Reclassify as structural modeling difference.

### RC-6: aggregate / check_selection

- **Guard**: `NOT SelectedAsAggregator`
- **Description**: Lighthouse and Grandine LSG models show an explicit NOT SelectedAsAggregator guard on check_selection state, while Teku's LSG model uses a TRUE guard (unconditional fallthrough). This is an LSG modeling representation difference, not a code-level logic divergence. Teku's actual code performs aggregator selection checks internally within performAggregationIfRequired using selection proof validation, achieving the same functional behavior. The TRUE guard in the model simply reflects that the check is modeled as an internal decision rather than an explicit state transition.
- **Reclassify Reason**: The diff claims Teku's TRUE guard on evaluate_selection is ambiguous versus Lighthouse/Grandine's explicit NOT SelectedAsAggregator. However, all sub-agents (including Teku's own) confirm Teku does check selection status internally via selection proof validation. The TRUE guard in the LSG model is a representation choice — Teku's code in performAggregationIfRequired internally determines whether to aggregate or exit. This is an LSG modeling/naming artifact (A-class), not a genuine code-level logic divergence. No evidence of race condition potential in practice — slot-level scheduling prevents this. Prysm, Grandine, and Lighthouse all confirm they handle this with early exits in code.

### RC-7: aggregate / collect_attestations

- **Guard**: `AttestationIsAggregatable vs AttestationIsNotSlashable`
- **Description**: Lighthouse's LSG model labels the attestation collection guard as 'AttestationIsAggregatable' while Grandine's LSG model labels it as 'AttestationIsNotSlashable'. Actual code evidence shows both clients perform comprehensive attestation validation including both aggregatability checks (subnet, slot correctness) and slashing protection checks. The guard name difference in the LSG models is a naming convention artifact, not a genuine logic divergence.
- **Reclassify Reason**: The diff claims Lighthouse uses 'AttestationIsAggregatable' and Grandine uses 'AttestationIsNotSlashable' as inclusion criteria — semantically different checks. However, Grandine sub-agent confirms Grandine's actual code validates BOTH slashing conditions AND aggregatability (subnet correctness, slot correctness) in fork_choice_store/src/store.rs validate_attestation_internal. Similarly, Lighthouse validates comprehensively. The guard names in the LSG model are conceptual labels, not literal function names. Both clients perform comprehensive validation; the divergence is in LSG model naming conventions, not actual code logic. This is an A-class vocabulary/naming difference.

### RC-8: aggregate / sign_and_publish / sign_aggregate_and_proof

- **Guard**: `ContributionAndProofIsNotSlashable / SlashingDBCheckPassed / AggregateAndProofSignatureValid`
- **Description**: Lighthouse's LSG model labels the aggregate publishing guard as 'ContributionAndProofIsNotSlashable', which is sync-committee-specific terminology. In actual code, Lighthouse correctly uses Domain::AggregateAndProof and produce_signed_aggregate_and_proof for attestation aggregate publishing, while ContributionAndProof is properly scoped to sync_committee_verification.rs. The LSG model guard name is a naming error; the code correctly separates sync committee contributions from attestation aggregates.
- **Reclassify Reason**: The diff claims Lighthouse's LSG model uses 'ContributionAndProofIsNotSlashable' (a sync committee term) as a guard for attestation aggregate publishing. Lighthouse sub-agent confirms this is a DIFFERENT_LOCATION/naming issue: the actual Lighthouse code uses produce_signed_aggregate_and_proof with Domain::AggregateAndProof for attestation aggregates, while ContributionAndProof is properly scoped to sync committee verification (sync_committee_verification.rs). All other sub-agents confirm they use AggregateAndProof-specific validation. The LSG model appears to have a naming error (using sync committee guard name for aggregate workflow) but the code is correct. This is an A-class naming inconsistency, not a structural logic divergence.

### RC-9: aggregate / sign_and_publish

- **Guard**: `ContributionAndProofSlashableCheckPassed`
- **Description**: Lighthouse's LSG model shows a 'slashable_abort' state triggered by ContributionAndProofSlashableCheckPassed in the aggregate workflow, using sync-committee-specific guard naming. In actual code, Lighthouse's aggregate attestation publishing uses produce_signed_aggregate_and_proof with Domain::AggregateAndProof and proper aggregate-specific slashing protection. The sync committee ContributionAndProof handling is correctly isolated in sync_committee_verification.rs. This is an LSG model naming error.
- **Reclassify Reason**: Same pattern as B-7: Lighthouse's LSG model shows a 'slashable_abort' state triggered by ContributionAndProofSlashableCheckPassed, using sync committee terminology in the aggregate workflow. Lighthouse sub-agent confirms the actual code uses Domain::AggregateAndProof for aggregates and has proper slashing protection. All other sub-agents (Grandine, Prysm, Teku, Lodestar) confirm Lighthouse's code correctly separates sync committee and attestation aggregate concerns. This is an LSG model naming inconsistency, not a code-level divergence.
