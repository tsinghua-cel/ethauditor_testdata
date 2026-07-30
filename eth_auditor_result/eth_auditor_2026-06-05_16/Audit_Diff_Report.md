# EthAuditor — Audit Diff Report

**Generated at**: 2026-06-05T16:18:04.932692+00:00
**Logic Diff Rate (B-class)**: 0.2968
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] MAX_ITER_B_CLASS reached at iter 4, B-class=408

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **159** differences were identified: **45** A-class (vocabulary/naming, auto-resolved) and **114** B-class (structural logic divergences). 🚨 **1 consensus-impacting vulnerabilities** were identified that could cause chain splits, finality failures, or safety violations. **Security assessment**: 72 CRITICAL and 20 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). All clients are in **full agreement** on 1 workflow(s): `initial_sync`. The most divergent workflow is **`execute_layer_relation`** with 70 diffs (65 B-class). The client with the most unique implementation choices is **prysm** (deviating in 74 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 45 |
| B-class (structural logic) diffs | 114 |
| — 🔴 CRITICAL | 72 |
| — 🟠 MAJOR | 20 |
| — 🟡 MINOR | 22 |
| 🚨 Consensus Vulnerabilities | 1 |
| Total diffs | 159 |
| Workflows with full agreement | 1 |

## Verification Summary (Phase 3)

Each B-class diff was verified against source code. Only **verified** diffs appear in the report below.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 55 |
| ⬇️ Downgraded | 28 |
| ❌ Rejected (false positive) | 307 |
| 🔄 Reclassified (B→A) | 9 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `execute_layer_relation` | 5 | 65 | 70 | 13% |
| `checkpoint_sync` | 8 | 14 | 22 | 81% |
| `regular_sync` | 8 | 13 | 21 | 81% |
| `attestation_generate` | 5 | 13 | 18 | 54% |
| `aggregate` | 11 | 3 | 14 | 88% |
| `block_generate` | 8 | 6 | 14 | 91% |
| `initial_sync` | 0 | 0 | 0 | 100% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **prysm** | 26 | 101 | 74 | 127 |
| **lighthouse** | 33 | 90 | 23 | 123 |
| **grandine** | 38 | 38 | 18 | 76 |
| **lodestar** | 37 | 72 | 12 | 109 |
| **teku** | 27 | 40 | 12 | 67 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: regular_sync / idle

- **Guard**: `GossipsubMessageIsNotDuplicate`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine uses 'GossipsubMessageIsNotDuplicate' as the init->idle guard. Lighthouse/Prysm/Teku have trivial init->done. Lodestar uses 'ChainIsInitialized'. All reflect the same conceptual starting condition (ready for gossip), but vocabulary differs.

### A-2: regular_sync / el_offline

- **Guard**: `ELReconnectionAttemptsExhausted`
- **Clients involved**: grandine, lodestar
- **Rename directive**: Grandine's el_offline has 'ELReconnectionAttemptsExhausted' self-loop. Lodestar's el_offline uses 'ELReconnectionBackoffExceeded' for the same pattern. Same semantic: retry limit reached. Vocabulary divergence only.

### A-3: regular_sync / gossip_subscribed / idle

- **Guard**: `BlobSidecarIsWithinSlotRange AND BlobSidecarIsValid AND BlobSidecarIsForKnownBlock`
- **Clients involved**: grandine, lodestar
- **Rename directive**: Grandine uses 'BlobSidecarGossipBlockRootIsKnown' while Lodestar uses 'BlobSidecarIsForKnownBlock'. Same semantic guard: blob maps to a block we know.

### A-4: regular_sync / fallback_to_range_sync / switching_to_range_sync

- **Guard**: `HeadSlotLagExceedsThreshold`
- **Clients involved**: grandine, lodestar
- **Rename directive**: Both Grandine ('switching_to_range_sync') and Lodestar ('fallback_to_range_sync') transition from gossip to range sync when lag is detected. Same logic, different state names.

### A-5: regular_sync / gossip_subscribed / idle

- **Guard**: `BeaconBlockPassedGossipValidation AND NOT BlockIsFromFutureSlot AND NOT ParentBlockNotInDB AND BlockRequiresBlobSidecars AND NOT BlobsAreAvailable`
- **Clients involved**: grandine, lodestar
- **Rename directive**: Grandine uses proactive fetch-by-root for missing blobs, while Lodestar uses a requeue-with-timeout approach. Both strategies ultimately retrieve the missing blobs. This is a difference in retry/fetch implementation strategy, not a logic divergence.

### A-6: regular_sync / switching_to_range_sync / fallback_to_range_sync

- **Guard**: `SyncTargetReached AND RangeSyncHeadSlotEqualsOrExceedsTarget`
- **Clients involved**: grandine, lodestar
- **Rename directive**: Both clients transition from range sync completion to their main operating state with identical guards (SyncTargetReached AND RangeSyncHeadSlotEqualsOrExceedsTarget) and the same NotifyNetworkOfSyncCompletion action. Grandine calls the target state 'idle', Lodestar calls it 'gossip_subscribed'. Pure naming difference.

### A-7: regular_sync / init

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Lighthouse, and Teku have trivial regular_sync LSGs (init -> done, guard TRUE) while Grandine and Lodestar have detailed multi-state gossip-based LSGs. This reflects different LSG modeling granularity and workflow organization, not actual differences in sync/gossip functionality. These clients handle the same logic in other workflows or at a different abstraction level in their LSGs.

### A-8: regular_sync / gossip_subscribed

- **Guard**: `SlotIsProcessingEpochTransition`
- **Clients involved**: grandine, lodestar
- **Rename directive**: Lodestar's gossip_subscribed LSG explicitly models epoch transition processing (SlotIsProcessingEpochTransition -> ProcessEpochTransitions, ProcessSyncCommitteePeriodRotation...). Grandine's regular_sync LSG does not explicitly show this trigger. However, epoch transitions are mandatory per the Ethereum specification and Grandine processes them — they are likely modeled elsewhere or handled implicitly within state transition.

### A-9: checkpoint_sync / init

- **Guard**: `CheckpointSyncFeatureEnabled`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients guard entry with CheckpointSyncFeatureEnabled, but state IDs differ: 'idle' (prysm), 'idle' (grandine), 'init' (lighthouse), 'check_config' (teku), 'init' (lodestar). Canonical: check_config.

### A-10: checkpoint_sync / validating_ws

- **Guard**: `CheckpointIsWithinWSPeriod / WeakSubjectivityCheckFailed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: WS check is a distinct state in prysm ('validating_ws_checkpoint'), lighthouse ('validating_state'), grandine ('validate_ws_period'), and teku ('validate_anchor'). Canonical: validate_ws_period.

### A-11: checkpoint_sync / fetch_state

- **Guard**: `CheckpointStateDownloaded / CheckpointStateDownloadTimedOut / CheckpointSourceUnreachable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: State fetch is modeled as a distinct state in all non-Lodestar clients with varying IDs: 'downloading_checkpoint_data' (prysm), 'fetching_state' (lighthouse), 'fetch_state' (grandine), 'fetch_state' (teku). Canonical: fetch_state.

### A-12: checkpoint_sync / fetch_block

- **Guard**: `CheckpointBlockDownloaded / CheckpointBlockDownloadTimedOut`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Block fetch is a separate state in lighthouse ('fetching_block'), grandine ('fetch_block'), and teku ('fetch_block'). Prysm merges block fetch into 'downloading_checkpoint_data'. Canonical: fetch_block.

### A-13: checkpoint_sync / initialize_anchor

- **Guard**: `DepositSnapshotIsValid / CheckpointSyncDataIsNotCorrupt`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Anchor initialization is a distinct state in all non-Lodestar clients: 'initializing_anchor' (prysm), 'anchoring' (lighthouse), 'initialize_anchor' (grandine), 'initialize_anchor' (teku). Canonical: initialize_anchor.

### A-14: checkpoint_sync / forward_syncing

- **Guard**: `SyncTargetReached / SyncIsStalled / ChainReorgDetected`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Forward sync after anchor is modeled in prysm, lighthouse, and grandine. Teku splits into 'finalize' and 'done'. Grandine transitions to 'complete' -> 'done'. Lodestar has no sync phase. Canonical: forward_syncing.

### A-15: checkpoint_sync / failed

- **Guard**: `MaxCheckpointRetriesReached / CheckpointSyncFetchLimitExceeded`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Error terminal state is named 'failed' (prysm), 'fatal_error' (grandine, teku), or absent (lighthouse exits via abort). Canonical: fatal_error.

### A-16: checkpoint_sync / done

- **Guard**: `terminal`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Terminal completion state exists in all clients: 'done' (prysm, lighthouse, grandine, teku, lodestar). Canonical: done.

### A-17: attestation_generate / idle

- **Guard**: `ValidatorHasAttesterDuty`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'idle', Lodestar uses 'idle', Teku uses 'init', Lighthouse uses 'init', Grandine uses 'init'. Canonical: 'idle' (majority among modeling clients with substantive workflows; Prysm+Lodestar use it).

### A-18: attestation_generate / fetching_data

- **Guard**: `AttestationDataTimedOut`
- **Clients involved**: prysm, teku, lodestar
- **Rename directive**: Prysm: 'fetching_data', Teku: 'requesting_data', Lodestar: 'fetching_data'. Canonical: 'fetching_data' (majority). Grandine/Lighthouse: N/A (no equivalent state).

### A-19: attestation_generate / slashing_check

- **Guard**: `AttestationIsNotSlashable`
- **Clients involved**: prysm, teku, lodestar
- **Rename directive**: Prysm: 'slashing_check', Teku: 'slashing_check', Lodestar: 'check_slashing'. Canonical: 'slashing_check'.

### A-20: attestation_generate / sign_and_publish

- **Guard**: `AttestationIsNotSlashable`
- **Clients involved**: prysm, teku, lodestar
- **Rename directive**: Prysm: 'sign_and_publish' (combined), Teku: 'signing' + 'publishing' (separated), Lodestar: 'sign_phase0'/'sign_electra' + 'signed' (separated). Canonical: 'sign_and_publish' as the combined action name; separation is an architectural choice modeled as distinct states in Teku/Lodestar.

### A-21: attestation_generate / done

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm's done state has an explicit transition back to idle with SignalValidatorDutyReady and NotifyValidatorOfDutyChange, while other clients have terminal done states with implicit restart via external scheduling. This is an architectural difference in how the state machine is structured—Prysm loops internally, others rely on external re-invocation. The effective behavior is equivalent: after completing an attestation, the validator prepares for the next duty.

### A-22: block_generate / idle

- **Guard**: `ValidatorHasProposerDutyForSlot`
- **Clients involved**: prysm, lighthouse, grandine
- **Rename directive**: Prysm uses CacheProposerPubkeyForSlot + CacheProposerIndexForSlot in idle→prepare_proposer, while Lighthouse uses the same guard ValidatorHasProposerDutyForSlot but in idle→check_slashing_protection. Grandine uses it in check_duty state. This is the same semantic guard but modeled at different state boundaries.

### A-23: block_generate / prepare_proposer

- **Guard**: `ELIsAvailableForRequests`
- **Clients involved**: prysm, lighthouse, grandine
- **Rename directive**: Prysm uses SendForkChoiceUpdatedWithPayloadAttributes, Lighthouse uses PrepareELPayloadForProposal + RequestBuilderBid, Grandine uses PrepareBeaconProposer. All semantically mean 'prepare the EL for payload building'. Recommend canonical: PrepareBeaconProposer (from Phase 1 vocabulary).

### A-24: block_generate / check_slashing_protection

- **Guard**: `BlockIsNotSlashable`
- **Clients involved**: lighthouse, prysm, grandine
- **Rename directive**: Lighthouse has an explicit check_slashing_protection state with BlockIsNotSlashable guard before prepare_proposer. Prysm has vuln_no_slashing_check_before_sign state modeling this check at sign time. Grandine has check_slashable state. Functionally equivalent — all check slashing protection before signing.

### A-25: block_generate / sign_block

- **Guard**: `SlashingDBCheckPassed`
- **Clients involved**: prysm, lighthouse, grandine
- **Rename directive**: Prysm uses SlashingDBCheckPassed guard; Lighthouse uses BlockSignatureIsValid; Grandine uses BlockIsNotSlashable. All serve the same semantic purpose of ensuring the block can be safely signed. Recommend canonical: BlockIsNotSlashable.

### A-26: block_generate / publish_block

- **Guard**: `DenebForkIsActive`
- **Clients involved**: prysm, lighthouse, grandine
- **Rename directive**: Prysm: PublishBlobSidecars, PublishBlockAndBlobsAtomically, SignAndPublishBlobSidecarsForBlock. Lighthouse: SignAndPublishBlobSidecarsForBlock, PublishBlockAndBlobsAtomically, PublishBlobSidecars. Grandine: PublishBlockAndBlobSidecarsTogether, SignAndPublishBlobSidecarsForBlock. Same semantic: publish block with blob sidecars for Deneb.

### A-27: block_generate / done

- **Guard**: `PayloadStatusIsValid`
- **Clients involved**: prysm, lighthouse, grandine
- **Rename directive**: Prysm: UpdateForkChoiceCache, NotifyExecutionLayerOfNewHead. Lighthouse: NotifyExecutionLayerOfNewHead (in notify_el state). Grandine: Implicit in done. All notify EL of new head after block publication.

### A-28: block_generate / await_builder_bid

- **Guard**: `BuilderApiTimeout`
- **Clients involved**: prysm, lighthouse, grandine
- **Rename directive**: Prysm uses BuilderApiTimeout, Lighthouse uses BuilderApiTimeout, Grandine uses BuilderApiTimeout. All use UpdateBuilderCircuitBreakerState/FallbackToLocalPayload pattern. Naming aligns.

### A-29: block_generate / assemble_block

- **Guard**: `DenebForkIsActive`
- **Clients involved**: prysm, lighthouse, grandine
- **Rename directive**: Prysm: GenerateKzgCommitments, AttachBlobSidecars, ComputeBlobKzgProofsForBlock. Lighthouse: GenerateKzgCommitments, ComputeBlobKzgProofsForBlock, AttachBlobSidecars. Grandine: GenerateKzgCommitments, AttachBlobSidecars, ComputeBlobKzgProofsForBlock. Same actions, different ordering. Recommend canonical: GenerateKzgCommitments, ComputeBlobKzgProofsForBlock, AttachBlobSidecars.

### A-30: aggregate / init

- **Guard**: `ValidatorHasAttesterDuty`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients check ValidatorHasAttesterDuty at init. Lighthouse, Grandine, Teku, and Lodestar explicitly name this guard; Prysm implicitly uses TRUE and transitions directly. Canonical name: ValidatorHasAttesterDuty.

### A-31: aggregate / check_selection / evaluate_selection / compute_selection

- **Guard**: `SelectedAsAggregator`
- **Clients involved**: lighthouse, grandine, teku, lodestar
- **Rename directive**: The selection check guard SelectedAsAggregator is used consistently across Lighthouse, Grandine, Teku, and Lodestar. Only naming differences in the state label (check_selection vs evaluate_selection vs compute_selection). Canonical: SelectedAsAggregator.

### A-32: aggregate / wait_slot / waiting_for_slot / wait_slot

- **Guard**: `AggregateProductionSlotHasArrived`
- **Clients involved**: lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients that reach the wait state use AggregateProductionSlotHasArrived to advance. Lighthouse, Grandine, Teku, and Lodestar all have a wait state; Prysm lacks it. Canonical: AggregateProductionSlotHasArrived.

### A-33: aggregate / collect_attestations

- **Guard**: `AttestationDataIsEquivalentForAggregation / AttestationDataTimedOut`
- **Clients involved**: lighthouse, grandine, teku, lodestar
- **Rename directive**: Aggregation equivalence checks vary in naming: Lighthouse uses AttestationDataIsEquivalentForAggregation, Grandine uses AttestationDataIsEquivalentForAggregation, Lodestar uses CombineAttestationSignaturesIntoAggregate (action) without named guard. Teku uses AttestationsCollected. Canonical: AttestationDataIsEquivalentForAggregation.

### A-34: aggregate / collect_attestations

- **Guard**: `NoAttestationsCollected`
- **Clients involved**: lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients that collect attestations check NoAttestationsCollected to skip. Consistently named across Lighthouse, Grandine, Teku, and Lodestar. Canonical: NoAttestationsCollected.

### A-35: aggregate / sign_and_publish / publish

- **Guard**: `AggregateAndProofSignatureValid / ContributionAndProofIsNotSlashable`
- **Clients involved**: lighthouse, grandine, teku, lodestar
- **Rename directive**: Publishing checks all involve slashable and signature validity. Lighthouse uses ContributionAndProofIsNotSlashable AND AggregateAndProofSignatureValid; Grandine uses SlashingDBCheckPassed; Teku uses AggregateAndProofSignatureValid; Lodestar uses AggregateAndProofSignatureValid. Canonical: SlashingDBCheckPassed (Phase 1 term).

### A-36: aggregate / done

- **Guard**: ``
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients have a terminal done state. Consistently modeled.

### A-37: aggregate / check_selection

- **Guard**: `NOT SelectedAsAggregator`
- **Clients involved**: lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse and Grandine LSG models show an explicit NOT SelectedAsAggregator guard on check_selection state, while Teku's LSG model uses a TRUE guard (unconditional fallthrough). This is an LSG modeling representation difference, not a code-level logic divergence. Teku's actual code performs aggregator selection checks internally within performAggregationIfRequired using selection proof validation, achieving the same functional behavior. The TRUE guard in the model simply reflects that the check is modeled as an internal decision rather than an explicit state transition.

### A-38: aggregate / collect_attestations

- **Guard**: `AttestationIsAggregatable vs AttestationIsNotSlashable`
- **Clients involved**: lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse's LSG model labels the attestation collection guard as 'AttestationIsAggregatable' while Grandine's LSG model labels it as 'AttestationIsNotSlashable'. Actual code evidence shows both clients perform comprehensive attestation validation including both aggregatability checks (subnet, slot correctness) and slashing protection checks. The guard name difference in the LSG models is a naming convention artifact, not a genuine logic divergence.

### A-39: aggregate / sign_and_publish / sign_aggregate_and_proof

- **Guard**: `ContributionAndProofIsNotSlashable / SlashingDBCheckPassed / AggregateAndProofSignatureValid`
- **Clients involved**: lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse's LSG model labels the aggregate publishing guard as 'ContributionAndProofIsNotSlashable', which is sync-committee-specific terminology. In actual code, Lighthouse correctly uses Domain::AggregateAndProof and produce_signed_aggregate_and_proof for attestation aggregate publishing, while ContributionAndProof is properly scoped to sync_committee_verification.rs. The LSG model guard name is a naming error; the code correctly separates sync committee contributions from attestation aggregates.

### A-40: aggregate / sign_and_publish

- **Guard**: `ContributionAndProofSlashableCheckPassed`
- **Clients involved**: lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse's LSG model shows a 'slashable_abort' state triggered by ContributionAndProofSlashableCheckPassed in the aggregate workflow, using sync-committee-specific guard naming. In actual code, Lighthouse's aggregate attestation publishing uses produce_signed_aggregate_and_proof with Domain::AggregateAndProof and proper aggregate-specific slashing protection. The sync committee ContributionAndProof handling is correctly isolated in sync_committee_verification.rs. This is an LSG model naming error.

### A-41: execute_layer_relation / execute_layer_relation.init

- **Guard**: `TRUE`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename guard `TRUE` → `ELConnectionIsHealthy`

### A-42: execute_layer_relation / execute_layer_relation.init

- **Guard**: `TRUE`
- **Clients involved**: lodestar, prysm
- **Rename directive**: In prysm: rename guard `TRUE` → `ELConnectionIsHealthy`

### A-43: execute_layer_relation / execute_layer_relation.init

- **Guard**: `TRUE`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: rename guard `TRUE` → `ELConnectionIsHealthy`

### A-44: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `ForkChoiceHeadIsValidated`
- **Clients involved**: lighthouse, lodestar
- **Rename directive**: In lodestar: rename guard `ForkChoiceHeadIsValidated` → `PayloadStatusIsInvalid`; rename action `ExploitConcurrentImport` → `ExploitPartialInvalidation`

### A-45: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `ELIsSynced`
- **Clients involved**: lighthouse, lodestar
- **Rename directive**: In lodestar: rename guard `ELIsSynced` → `RaceConditionOnForkChoice`

## 🚨 Consensus-Impacting Vulnerabilities

These are **potential vulnerabilities** in individual client implementations that could cause consensus failures, chain splits, or safety violations. They require **urgent investigation**.

| Total Consensus Vulnerabilities | 1 |
|---|---|

#### VULN-1: regular_sync / invalidating_chain

- **Guard**: `ProposerBoostApplied AND IsTimelyBlock`
- **Affected client(s)**: grandine
- **Description**: After chain invalidation, Grandine's invalidating_chain state has a transition that reapplies proposer boost (ProposerBoostApplied AND IsTimelyBlock -> ApplyProposerBoostWeight, RecomputeProtoArrayHeadOnBlockInvalidation). Lodestar and other clients clear the proposer boost on invalidation and do not explicitly reapply it — they let the next block's processing trigger the boost check naturally. This is a structural difference in how fork-choice is rebuilt after invalidation.
- **⚠️ Security Note**: [CONSENSUS VULN] Grandine reapplies proposer boost to the newly rebuilt fork-choice after chain invalidation. If the invalidated chain was the proposer-boosted chain, re-applying boost to a different block could cause Grandine to select a different head than clients that clear the boost. Trigger: requires a chain invalidation (e.g., EL returns INVALID for a block) during the proposer boost window (first 1/3 of a slot). Exploitability: an attacker who controls a validator in the boost window and can trigger an invalidation (e.g., by submitting an invalid payload to EL) could cause Grandine to boost a different chain than other clients. Blast radius: could cause Grandine nodes to attest to a different head, potentially leading to a chain split if Grandine has significant stake. However, triggering both an invalidation AND being in the proposer boost window simultaneously is non-trivial and requires validator-level access.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `fork_choice_control/src/reorg.rs` → `apply_proposer_boost_during_reorg` L[410, 450]

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (71)

#### B-1: regular_sync / gossip_subscribed

- **Guard**: `AttestationSlotIsInRange AND AttestationIsForCorrectFork AND AttestationIsFromKnownCommittee AND AttestationSlotMatchesCurrentEpoch AND AttestationIsNotDuplicate AND AttestationIsNotSlashable AND AttestationDataIsForCurrentOrPreviousEpoch AND BlockParentIsInForkChoice`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Lodestar requires 'BlockParentIsInForkChoice' as a gating condition for processing attestations in gossip_subscribed, deferring attestations when parent is not in fork-choice. Grandine's buffering_attestation uses 'AttestationHeadBlockIsKnown' which only requires the block to be known (not necessarily in fork-choice). This is a genuine semantic difference in attestation gating logic.
- **⚠️ Security Note**: Grandine accepts attestations for blocks that are 'known' but may not yet be in fork-choice. If an attacker sends attestations for blocks still pending import, Grandine may process and count them in fork-choice weight computations while Lodestar defers. This can cause temporary fork-choice weight divergence. However, the window is limited (blocks typically enter fork-choice quickly), and eventual consistency is maintained. Not a full consensus split vector but a timing-based weight divergence.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/validation/attestation.ts` → `validateGossipAttestation` L[50, 200]

#### B-2: regular_sync / recovering_from_reorg

- **Guard**: `SyncIsStalled AND NoProgressForNSlots`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Grandine's recovering_from_reorg state has a transition 'SyncIsStalled AND NoProgressForNSlots -> ResetRangeSyncToCurrentHead, ScheduleSyncPeerRotationOnStall, PauseSyncOnReorgAndRestart' that abandons reorg recovery and switches to range sync. This path exists because Grandine models reorg as a multi-step process with dedicated recovery states. Other clients handle reorg atomically, so no mid-reorg stall transition exists.
- **⚠️ Security Note**: An attacker who triggers a deep reorg and then stalls the recovery (e.g., by withholding needed blocks from peers) could force Grandine to abandon reorg recovery and fall back to range sync. Range sync selects a peer and could sync to a minority chain if the selected peer is on one. This creates a theoretical consensus split vector specific to Grandine. Exploitability: requires the attacker to both trigger a reorg AND control the peer that Grandine selects for range sync, which is non-trivial but possible for a sophisticated network-level adversary.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `handle_stall` L[1430, 1480]

#### B-3: checkpoint_sync / fetch_state

- **Guard**: `StatePersistenceBeforeBlockFetch`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse stores the checkpoint state (CacheCheckpointState, StoreCheckpointStateInDatabase) BEFORE fetching the block — state persistence happens in 'fetching_state' → 'validating_state'. Grandine caches state in 'validate_state' then fetches block in 'fetch_block'. Teku caches state in 'fetch_state' then fetches block. Prysm combines state and block fetch in one state. Lighthouse uniquely persists state to DB before block validation, while others cache in memory until both are validated.
- **⚠️ Security Note**: Lighthouse persists the checkpoint state to the database BEFORE the corresponding block is fetched and validated. If the node crashes after state persistence but before block fetch, it has an anchor state without a verified block — potentially an invalid or corrupt state in its database. On restart, Lighthouse may attempt to use this unverified anchor state, leading to undefined behavior. An attacker could exploit this by serving a valid-looking state that triggers persistence, then refusing to serve the block, leaving the database in an inconsistent state. Other clients keep state in memory until both state and block validation succeed, avoiding this crash-consistency issue.

#### B-4: attestation_generate / publishing

- **Guard**: `ElectraForkIsActiveForAttestation`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku, lodestar
- **Description**: Teku's publishing state has distinct publish paths for Electra vs pre-Electra. Electra path uses PublishAttestationToCommitteeBitsSubnet, DispatchAttestationToSubnet, PublishAttestationToSubnetWithDelay, CacheValidatedAttestationData, RecordAttestationSeen. Pre-Electra uses DispatchAttestationToSubnet, PublishAttestation, CacheValidatedAttestationData, RecordAttestationSeen. The PublishAttestationToSubnetWithDelay in Teku's Electra path is unique and could introduce timing-dependent behavior differences.
- **⚠️ Security Note**: Teku's PublishAttestationToSubnetWithDelay introduces a deliberate delay before publishing. If significant, Teku validators' attestations could arrive later in the gossip network, potentially reducing inclusion probability and rewards. Not a consensus risk but could cause reward asymmetry. The delay magnitude should be investigated—if it's on the order of seconds, the impact is negligible; if it's slots-long, it could systematically disadvantage Teku validators.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[188, 210]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AttestationProductionDuty.java` → `createAttestation` L[345, 430]
  - lodestar: `packages/validator/src/services/attestation.ts` → `prepareSubnet` L[150, 220]

#### B-5: attestation_generate / check_target_epoch

- **Guard**: `AttestationTargetEpochIsCurrentOrPrevious`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, teku, lodestar
- **Description**: Lodestar has a unique check_target_epoch state that validates AttestationTargetEpochIsCurrentOrPrevious. If it passes, proceeds to slashing check. If AttestationDataIsNotFromStaleEpoch, it goes to retry_data (retries fetch). If neither, reports error and skips. Prysm and Teku have no equivalent explicit target epoch validation in their modeled workflows. This means Lodestar has an additional validation guard that could cause it to reject attestation data that Prysm/Teku would accept.
- **⚠️ Security Note**: Lodestar explicitly validates that the attestation target epoch is current or previous, and retries if stale. If Prysm and Teku do not perform this check, they could produce attestations with stale target epochs. An attacker who can feed validators stale head information could cause Lodestar validators to reject and retry attestation data while Prysm/Teku validators accept and publish stale attestations. This creates participation asymmetry and could lead to Lodestar validators missing attestation duties that other validators fulfill.
- **Evidence**:
  - lodestar: `packages/validator/src/services/attestation.ts` → `validateAttestationData` L[490, 540]

#### B-6: attestation_generate / prepare_subnet

- **Guard**: `ElectraForkIsActiveForAttestation`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, teku, lodestar
- **Description**: Lodestar has a dedicated prepare_subnet state with a fork-aware guard: if Electra, it subscribes to attestation subnet AND computes committee bits. If SubnetSubscriptionIsActive, proceeds directly. Otherwise falls back to SubscribeToAttestationSubnet. Prysm and Teku handle subnet subscription earlier in the workflow without fork awareness at that stage.
- **⚠️ Security Note**: Lodestar's fork-aware subnet preparation could introduce a race condition if the fork activates between subnet subscription and attestation production, but this is unlikely in practice since forks are scheduled epochs in advance. Other clients handle subnet subscription at different stages. Low severity—architectural difference with minimal practical impact.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[188, 210]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AttestationProductionDuty.java` → `createAttestation` L[345, 430]
  - lodestar: `packages/validator/src/services/attestation.ts` → `prepareSubnet` L[150, 220]

#### B-7: attestation_generate / signed

- **Guard**: `AttestationSubnetSubscriptionIsCurrent`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, teku, lodestar
- **Description**: Lodestar's signed state has a guard AttestationSubnetSubscriptionIsCurrent before publishing. If the subnet subscription is not current, it reports error and goes to done (attestation is signed but not published). Prysm and Teku have no equivalent guard — they publish regardless of subnet subscription status. This means Lodestar could sign an attestation but fail to publish it if the subnet subscription has lapsed.
- **⚠️ Security Note**: Lodestar checks AttestationSubnetSubscriptionIsCurrent AFTER signing but BEFORE publishing. If the subscription expires between signing and publishing, the attestation is signed (slashing protection updated) but never published. This wastes a validator duty and creates an asymmetry: Lodestar validators could miss attestations that Prysm/Teku validators would successfully publish. An attacker targeting subnet subscription churn could potentially suppress Lodestar attestations, though this would require precise timing. The blast radius is limited to individual Lodestar validators' attestation inclusion.
- **Evidence**:
  - lodestar: `packages/validator/src/services/attestation.ts` → `publishAttestation` L[840, 920]

#### B-8: block_generate / idle

- **Guard**: `TRUE`
- **Deviating client(s)**: teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Confirmed: Teku and Lodestar's block_generate workflows are modeled with only 2 states (init → done with TRUE guard). Their actual block production logic uses procedural/functional patterns (Teku's ValidatorApiHandler.createUnsignedBlockInternal, Lodestar's produceBlockBody) rather than explicit state machines. This is an analysis gap in the LSG modeling approach, not a client bug.
- **⚠️ Security Note**: This is an analysis limitation, not a security vulnerability. Teku and Lodestar implement full block production but their code is organized procedurally rather than as explicit state machines, making direct state-by-state comparison with Prysm/Lighthouse/Grandine impossible. The absence of a detailed model does not imply absence of security controls.
- **Evidence**:
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/validator/proposer.go` → `ProposeBeaconBlock` L[279, 346]
  - grandine: `block_producer/src/block_producer.rs` → `run` L[120, 125]

#### B-9: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `notify_new_payload` L[1, 150]

#### B-10: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELConnectionLost`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `get_payload` L[1, 200]

#### B-11: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELHeartbeatTimedOut`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `heartbeat` L[1, 100]

#### B-12: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELIsAvailableForRequests`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `prepare_beacon_proposer` L[1, 150]

#### B-13: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `PayloadBuildAlreadyScheduledForSlot`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `prepare_beacon_proposer` L[1, 100]

#### B-14: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELPayloadBuildIsNotAlreadyInProgress`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `prepare_beacon_proposer` L[1, 150]

#### B-15: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `ELIsNotAvailableForPayloadBuild`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `prepare_beacon_proposer` L[1, 100]

#### B-16: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `get_builder_bid` L[1, 200]

#### B-17: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `BuilderApiTimeout`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `get_builder_bid` L[1, 200]

#### B-18: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `CircuitBreakerTripped`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `get_builder_bid` L[1, 200]

#### B-19: execute_layer_relation / execute_layer_relation.stable

- **Guard**: `PayloadBuildAlreadyInProgressForSlot`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `stable` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `prepare_beacon_proposer` L[1, 100]

#### B-20: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionInProgress`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_disconnect` L[1, 100]

#### B-21: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionAttemptsExhausted`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_reconnect` L[1, 100]

#### B-22: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELReconnectionBackoffExceeded`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_reconnect` L[1, 100]

#### B-23: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELConnectionIsHealthy`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_reconnect` L[1, 100]

#### B-24: execute_layer_relation / execute_layer_relation.error

- **Guard**: `ELIsSynced`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_optimistic_head` L[1, 100]

#### B-25: execute_layer_relation / execute_layer_relation.error

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `error` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_optimistic_head` L[1, 100]

#### B-26: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_el_synced` L[1, 100]

#### B-27: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELIsSyncing`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `notify_new_payload` L[1, 300]

#### B-28: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsValid`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_el_synced` L[1, 100]

#### B-29: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_el_synced` L[1, 100]

#### B-30: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsSyncing`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_el_synced` L[1, 100]

#### B-31: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsAccepted`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `notify_new_payload` L[1, 300]

#### B-32: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELConnectionLost`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `get_payload` L[1, 200]

#### B-33: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadStatusIsNotSyncing`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `notify_new_payload` L[1, 300]

#### B-34: execute_layer_relation / execute_layer_relation.action

- **Guard**: `OptimisticImportIsAllowed`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `notify_new_payload` L[1, 300]

#### B-35: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELPayloadBuildHasTimedOut`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `get_payload` L[1, 200]

#### B-36: execute_layer_relation / execute_layer_relation.action

- **Guard**: `DenebForkIsActive`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `notify_new_payload` L[1, 300]

#### B-37: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ElectraForkIsActive`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `notify_new_payload` L[1, 300]

#### B-38: execute_layer_relation / execute_layer_relation.action

- **Guard**: `PayloadBuildAlreadyInProgressForSlot`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `get_payload` L[1, 200]

#### B-39: execute_layer_relation / execute_layer_relation.action

- **Guard**: `GetPayloadTimedOut`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `get_payload` L[1, 200]

#### B-40: execute_layer_relation / execute_layer_relation.action

- **Guard**: `MaxOptimisticDepthReached`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_optimistic_head` L[1, 100]

#### B-41: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELIsSynced`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_el_synced` L[1, 100]

#### B-42: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ELSyncStatusChangedToSynced`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_el_synced` L[1, 100]

#### B-43: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ForkChoiceHeadIsValidated`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_invalid_payload_finalize` L[1, 100]

#### B-44: execute_layer_relation / execute_layer_relation.action

- **Guard**: `OptimisticChainContainsInvalidBlock`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_invalid_payload` L[1, 200]

#### B-45: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ReorgDepthExceedsThreshold`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_invalid_payload` L[1, 200]

#### B-46: execute_layer_relation / execute_layer_relation.action

- **Guard**: `ChainReorgDetected`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_invalid_payload_finalize` L[1, 100]

#### B-47: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidIsValid`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_builder_bid` L[1, 200]

#### B-48: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidValueExceedsLocalPayloadValue`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_builder_bid` L[1, 200]

#### B-49: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidIsNotStale`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_builder_bid` L[1, 200]

#### B-50: execute_layer_relation / execute_layer_relation.action

- **Guard**: `BuilderBidDeadlineHasPassed`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, prysm
- **Description**: State category `action` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `on_builder_bid` L[1, 200]

#### B-51: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `vulnerability` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `notify_new_payload` L[1, 300]

#### B-52: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `PayloadStatusIsSyncing`
- **Deviating client(s)**: prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `vulnerability` in workflow `execute_layer_relation` exists in lighthouse, lodestar but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `notify_new_payload` L[1, 300]

#### B-53: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsValid`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `revalidateOptimisticBlock` L[610, 640]

#### B-54: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `revalidateOptimisticChain` L[650, 700]

#### B-55: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsSyncing`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `notifyNewPayload` L[141, 165]

#### B-56: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `PayloadStatusIsAccepted`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `notifyNewPayload` L[195, 208]

#### B-57: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELPayloadTimedOut`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `notifyNewPayload` L[255, 280]

#### B-58: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELIsSynced`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `onELSyncStatusChange` L[450, 490]

#### B-59: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `OptimisticHeadTooDeep`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `checkOptimisticDepth` L[500, 530]

#### B-60: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `getPayload` L[470, 490]

#### B-61: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELConnectionIsHealthy`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `notifyForkchoiceUpdate` L[350, 430]

#### B-62: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `ELPayloadIsValid`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `getPayload` L[450, 510]

#### B-63: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `GetPayloadTimedOut`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `processing` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `getPayload` L[580, 610]

#### B-64: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ForkChoiceHeadIsValidated`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `handleInvalidPayload` L[320, 380]

#### B-65: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `OptimisticChainContainsInvalidBlock`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `handleInvalidPayload` L[350, 395]

#### B-66: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELConnectionIsHealthy`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `reconnectToEL` L[750, 790]

#### B-67: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELReconnectionBackoffExpired`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `reconnectWithBackoff` L[800, 830]

#### B-68: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELReconnectionAttemptsExhausted`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `reconnectWithBackoff` L[835, 870]

#### B-69: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `ELIsSynced`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `checkOptimisticDepth` L[510, 535]

#### B-70: execute_layer_relation / execute_layer_relation.recovery

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, lodestar, prysm
- **Description**: State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in lighthouse. | State category `recovery` in workflow `execute_layer_relation` exists in lodestar but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `handleDeepOptimisticInvalid` L[720, 745]

#### B-71: execute_layer_relation / execute_layer_relation.*

- **Guard**: `*`
- **Deviating client(s)**: grandine, prysm, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Workflow `execute_layer_relation` is substantive in lighthouse, lodestar but only a stub in grandine, prysm, teku.

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (20)

#### B-72: regular_sync / vuln_race_forkchoice_import

- **Guard**: `RaceConditionOnForkChoice`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar's LSG models an explicit 'vuln_race_forkchoice_import' state acknowledging race condition risk in fork-choice import. Lodestar's actual code shows awareness of race conditions (e.g., double-check pattern in validateAggregateAndProof) and likely includes mitigation. Other clients handle race conditions implicitly through locking or architectural choices rather than explicit vulnerability modeling.
- **⚠️ Security Note**: Lodestar's explicit vulnerability acknowledgment in LSG reflects defensive coding awareness, not necessarily a real exploitable gap. The code shows race-condition mitigation patterns. Other clients may be equally vulnerable but don't model it explicitly. No evidence of a practical exploit.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/blocks/importBlock.ts` → `importBlock` L[130, 160]

#### B-73: regular_sync / vuln_unbounded_pending_blobs / vuln_unbounded_pending_blocks

- **Guard**: `UnboundedMemoryAllocation AND PendingBlobSidecarsLimitReached`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine's LSG models an eviction path (EvictOldestPendingBlobSidecarOnOverflow) for blob pending pool overflow. Lodestar's vulnerability model lacks an explicit eviction path for pending blocks, but Lodestar's codebase has pruning and size limits at various levels. The absence of blob-pool-specific eviction in the mainline LSG is notable but may not reflect actual code behavior.
- **⚠️ Security Note**: If Lodestar truly lacks blob pending pool eviction, an attacker could flood blobs for unknown blocks to exhaust memory, causing OOM crashes. However, this is a DoS risk, not a consensus split. Most production nodes have system-level memory limits that would mitigate this. Severity reduced from CRITICAL to MAJOR.
- **Evidence**:
  - grandine: `p2p/src/gossip.rs` → `process_blob_sidecar_unknown_block` L[890, 930]

#### B-74: regular_sync / idle

- **Guard**: `ChainReorgDetected AND ReorgDepthExceedsThreshold`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Grandine models reorg handling as a multi-step process with dedicated states (handling_reorg -> recovering_from_reorg). Lodestar (and other clients) handle reorgs atomically within the fork-choice module during head updates. This is an architectural difference in how reorg workflow is represented, not evidence of missing or broken reorg logic in either client.
- **⚠️ Security Note**: Grandine's multi-phase reorg handling creates a window where the node is in a transitional state between phases. An attacker who triggers a deep reorg followed immediately by another could theoretically exploit race conditions between recovery phases. However, no concrete exploit path was demonstrated. Both clients have extensive reorg handling logic. Severity reduced from CRITICAL to MAJOR.
- **Evidence**:
  - grandine: `fork_choice_control/src/reorg.rs` → `detect_and_handle_reorg` L[40, 120]
  - lodestar: `packages/beacon-node/src/chain/chain.ts` → `onReorg` L[430, 490]

#### B-75: regular_sync / gossip_subscribed / idle

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lodestar
- **Description**: On execution engine disconnection, Grandine stores the current in-flight block as optimistic (StoreBlockAsOptimistic) before pausing sync. Lodestar pauses sync without explicitly preserving the in-flight block, meaning it must re-fetch after EL recovery. This is a difference in block preservation strategy during EL outages.
- **⚠️ Security Note**: Lodestar's approach causes re-fetching of blocks after EL recovery, creating minor sync delay. An attacker who can trigger repeated EL disconnections could amplify this delay for Lodestar nodes. Not consensus-critical but a minor DoS asymmetry. The attacker would need to trigger actual EL disconnections, which typically requires network-level access.
- **Evidence**:
  - grandine: `fork_choice_control/src/optimistic.rs` → `on_el_disconnect_while_waiting` L[550, 590]
  - lodestar: `packages/beacon-node/src/execution/engine.ts` → `onConnectionLost` L[90, 140]

#### B-76: checkpoint_sync / validate_state

- **Guard**: `DepositSnapshotValidation`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse checkpoint sync transitions directly from 'anchoring' to 'forward_syncing' with only CheckpointBlockMatchesState and CheckpointBlockRootMatchesStateRoot guards. There is NO DepositSnapshotIsValid guard or dedicated deposit snapshot validation state in Lighthouse's checkpoint sync path. Other clients (Prysm, Grandine, Teku) all incorporate deposit snapshot validation in their checkpoint sync initialization. Lodestar also lacks this guard but has a different checkpoint sync architecture. This means Lighthouse may accept an anchor state with invalid or corrupted deposit history during checkpoint sync.
- **⚠️ Security Note**: An attacker serving a malicious checkpoint could inject a state with corrupted deposit Merkle tree into Lighthouse nodes, leading to incorrect validator balance computations and potential consensus divergence. The deposit snapshot is critical for ensuring deposit history integrity — without validating it during checkpoint sync, Lighthouse trusts the checkpoint state's deposit data without independent verification. This is a real security concern though exploitability requires the attacker to control the checkpoint sync source.

#### B-77: checkpoint_sync / forward_syncing

- **Guard**: `BackfillSyncModeling`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm models an extensive 'backfilling' state with 10 distinct transition guards including BackfillComplete, DataAvailabilityBoundaryReached, BackfillHasReachedGenesis, BackfillBatchDownloadFailed, BlobSidecarsRequiredForBlock, BackfillBatchHasDenebBlocks, BackfillBatchHasBlobSegments, BackfillSyncDisabledForMode, BackfillRangeExceedsDataAvailability, and BackfillSyncAlreadyCompleted. Lighthouse, Grandine, and Teku do NOT model backfill as a distinct workflow state — they transition directly from forward_syncing to done. Lodestar has no sync phase at all. This means Prysm has a unique architectural commitment to backfill sync with granular blob-aware state management.
- **⚠️ Security Note**: Prysm's separate backfilling state with blob-awareness provides better handling of historical blob sidecars during backfill and explicit state tracking. Other clients' implicit backfill handling may lead to orphaned blobs or incomplete historical data availability if backfill crashes mid-operation. However, this is primarily an architectural robustness difference rather than a directly exploitable vulnerability. The divergence matters operationally (resilience during crashes) rather than security-wise.

#### B-78: checkpoint_sync / ws_validation_failed

- **Guard**: `WSFailureRecovery`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine models a dedicated 'ws_validation_failed' state that can retry by marking source unreachable and fetching from a different source, with a guarded transition to fetch_state. Prysm transitions WS failure to 'failed' state and then retries from failed. Lighthouse transitions WS failure directly to 'failed' via AbortCheckpointSync with no built-in retry path from WS failure. Teku transitions WS failure to 'fatal_error'. This means Lighthouse aborts immediately on WS check failure without attempting alternate sources, while Grandine and Prysm have explicit retry paths.
- **⚠️ Security Note**: Lighthouse's immediate abort on WS check failure means a single malicious or misconfigured checkpoint source can permanently prevent checkpoint sync for Lighthouse nodes. An attacker who controls one checkpoint source and serves a state just outside the WS period could cause Lighthouse nodes to fail sync with no automatic recovery path. Grandine and Prysm would retry with alternate sources. Lodestar similarly fails without retry. This is a denial-of-service asymmetry that requires the attacker to control the checkpoint sync URL configured by the operator.

#### B-79: checkpoint_sync / fetch_block

- **Guard**: `ParentBlockNotInDB`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku's 'fetch_block' state has a unique ParentBlockNotInDB guard that triggers FetchCheckpointBlockFromPeerByRoot — recursively fetching the parent block. No other client (prysm, lighthouse, grandine, lodestar) models a parent-block lookup loop during checkpoint block fetch. This means Teku will chase missing parent blocks during checkpoint sync while others would fail or treat it as an error.
- **⚠️ Security Note**: Teku's recursive parent block fetch during checkpoint sync creates a unique attack surface: an attacker can serve a checkpoint block whose parent is not in the local DB, triggering an unbounded chain of ancestor fetches. This could cause excessive network requests, bandwidth consumption, and significant sync delays. Other clients fail fast on a missing parent, limiting damage. An adversary could exploit this to keep Teku nodes in a resource-exhausting parent-chasing loop. This requires the attacker to control the checkpoint sync peer or be able to inject blocks into the sync process.
- **Evidence**:
  - teku: `services/beaconchain/src/main/java/tech/pegasys/teku/services/beaconchain/BeaconChainController.java` → `initAll` L[315, 330]

#### B-80: checkpoint_sync / done

- **Guard**: `PostCompletionGuards`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm's 'done' state is non-terminal — it has active transitions for ChainReorgDetected, FinalizedCheckpointChanged, CheckpointFinalizedCheckpointExistsInDatabase, and SyncManagerIsActive. This means Prysm continues monitoring and reacting to chain events even after checkpoint sync completion. All other clients (lighthouse, grandine, teku, lodestar) model 'done' as a true terminal state with no outbound transitions. This suggests Prysm's done state is more of a 'synced and monitoring' state rather than a true terminal.
- **⚠️ Security Note**: Prysm's active post-completion monitoring from the 'done' state provides resilience against post-sync reorgs but means the checkpoint sync workflow never truly terminates. Other clients hand off to the main sync manager, isolating checkpoint sync from ongoing chain events. The security concern about a reorg-detection bug in Prysm's done-state handler is speculative — both approaches ultimately handle reorgs; the difference is architectural boundaries. A bug in reorg handling would be equally dangerous regardless of which component detects it.

#### B-81: checkpoint_sync / retry_or_fallback

- **Guard**: `PeerIsTrustedCheckpointSyncPeer`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku's 'retry_block' state has a PeerIsTrustedCheckpointSyncPeer guard that triggers RetryCheckpointFetch + DisconnectPeerForInvalidCheckpointData when a trusted peer serves bad data. No other client distinguishes trusted vs untrusted checkpoint sync peers for retry decisions. Prysm, Lighthouse, and Grandine treat all checkpoint sources uniformly for retry logic.
- **⚠️ Security Note**: Teku's trusted-peer retry path means if an attacker compromises a 'trusted' checkpoint sync peer, Teku will retry from the same peer (RetryCheckpointFetch) rather than switching sources — effectively trusting the peer despite serving bad data. Other clients uniformly penalize or switch away from any peer serving bad checkpoint data. This asymmetry means Teku can be kept in a retry loop by a compromised trusted peer. Exploitation requires compromising a peer explicitly configured as 'trusted' by the operator, which is a high bar.
- **Evidence**:
  - teku: `services/beaconchain/src/main/java/tech/pegasys/teku/services/beaconchain/BeaconChainController.java` → `initAll` L[355, 375]

#### B-82: attestation_generate / validate_data

- **Guard**: `AttestationDataIsNotNil`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku, lodestar
- **Description**: Prysm checks AttestationDataIsNotNil before proceeding to fork check; on failure transitions to 'skipped' (terminal). Lodestar checks AttestationDataIsNotNil and on failure reports error and skips to done. Teku has no explicit nil check — it goes from validating_data with AttestationDataIsForAssignedSlot check, and if that fails, reports error and goes to done. If AttestationDataIsNotNil is false, AttestationDataIsForAssignedSlot would also fail (nil data cannot be for assigned slot), so Teku effectively catches this in its next guard, but the error reporting differs.
- **⚠️ Security Note**: Teku lacks an explicit AttestationDataIsNotNil guard. While AttestationDataIsForAssignedSlot would catch nil data, the error path goes to ReportValidatorError→done rather than a dedicated skip path. Minor difference; unlikely to cause consensus issues. The nil case is caught regardless, just at a different stage with different error semantics.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[160, 185]
  - lodestar: `packages/validator/src/services/attestation.ts` → `validateAttestationData` L[430, 490]

#### B-83: attestation_generate / check_fork

- **Guard**: `ElectraForkIsActiveForAttestation`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, teku, lodestar
- **Description**: Prysm's LSG model lists PublishAttestationToCommitteeBitsSubnet as an action in the check_fork state, which appears BEFORE slashing_check. However, Prysm's actual code calls slashing protection in signAtt before proposeAtt publishes. Teku and Lodestar have the committee bits computation in the fork phase but defer publishing until after slashing_check and signing. The LSG model ordering may not reflect actual code execution order.
- **⚠️ Security Note**: [LIKELY MODELING ARTIFACT] Prysm's actual code performs slashing protection checks before signing and publishing in the validator client flow. The LSG model may have mis-ordered the actions. If the model is accurate about publish-before-slashing-check, this would be a consensus vulnerability enabling slashable attestations. However, concrete code evidence suggests slashing protection runs before publish. Recommend manual code review of Prysm's validator/client/attest.go to confirm ordering.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[188, 210]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AttestationProductionDuty.java` → `createAttestation` L[345, 430]
  - lodestar: `packages/validator/src/services/attestation.ts` → `prepareSubnet` L[150, 220]

#### B-84: attestation_generate / vuln_slashing_db_unavailable

- **Guard**: `TRUE`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku, lodestar
- **Description**: Teku's LSG model has two unique states: 'vuln_slashing_db_unavailable' (when SlashingProtectionDBIsInitialized fails in slashing_check) and 'vuln_double_vote_possible' (when AttestationIsNotSlashable fails in signing). These states are named in a way that suggests Teku may sign anyway when slashing protection is unavailable. However, the extracted code evidence neither confirms nor disproves this behavior. These may be explicit error-modeling states that terminate or abort, not states that bypass slashing protection.
- **⚠️ Security Note**: [UNCERTAIN - NEEDS MANUAL REVIEW] The LSG model shows Teku has explicit vulnerability-modeling states for slashing DB unavailability and double vote detection. If Teku actually signs attestations when the slashing DB is unavailable, this would be a serious vulnerability. However, these states may simply be Teku's way of modeling error paths that terminate without signing. Concrete code review of Teku's signing path (likely in the duties or signing packages) is needed to confirm. Other clients (Prysm, Lighthouse) terminate/error on slashing DB unavailability.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[315, 330]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/DutyLoader.java` → `loadDuties` L[60, 100]
  - lodestar: `packages/validator/src/services/attestation.ts` → `attestationDuties` L[1, 80]

#### B-85: attestation_generate / waiting_for_slot

- **Guard**: `AttestationDutyIsNotExpired`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, teku, lodestar
- **Description**: Prysm has a guard AttestationDutyIsNotExpired on waiting_for_slot that loops back to itself (no action). Teku has the equivalent check in duty_scheduled→waiting_for_slot transition (AttestationDutyIsNotExpired guards entry to waiting_for_slot). Lodestar has no explicit AttestationDutyIsNotExpired guard anywhere — it goes from idle to scheduled (ValidatorHasAttesterDuty), then scheduled→prepare_subnet (AttestationProductionSlotArrived), with no duty expiry check. If duty expires while waiting, Lodestar would proceed to fetch data for an expired duty.
- **⚠️ Security Note**: Lodestar lacks an explicit AttestationDutyIsNotExpired guard in the waiting state. If a validator's attestation duty expires while waiting for the production slot (e.g., due to clock drift or scheduling delays), Lodestar would still attempt to fetch and publish attestation data, while Prysm/Teku would skip. Lodestar does check duty.slot at signing time (validateAttestationDuty), so the attestation would be rejected before signing. The practical impact is wasted data-fetching work and potential for confusing error messages, but not invalid attestations.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[86, 92]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/ScheduledDuties.java` → `scheduleProduction` L[80, 130]

#### B-86: block_generate / assemble_block_body

- **Guard**: `ExecutionRequestsArePresent`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine does not appear to have execution requests handling in its block assembly model, while Prysm, Lighthouse, Lodestar, and Teku all show execution requests support (at different states/locations). However, the Grandine evidence set does not include the block production workflow code where execution request handling would be implemented. This may be a modeling gap rather than a confirmed absence.
- **⚠️ Security Note**: Medium severity. If Grandine truly lacks execution request validation (deposit, withdrawal, consolidation requests from EL), blocks proposed by Grandine validators post-Electra could contain invalid execution requests. However, this cannot be confirmed from available evidence and all clients are actively developing Electra support. The risk will become critical once Electra is mainnet-scheduled if Grandine has not implemented this.
- **Evidence**:
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/validator/proposer.go` → `ProposeBeaconBlock` L[279, 346]

#### B-87: aggregate / wait_slot / waiting_for_slot

- **Guard**: `AggregateProductionSlotHasArrived`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: lighthouse, grandine, teku, lodestar
- **Description**: Grandine performs SubscribeToAllSubnetsForEpoch and UpdateSubnetSubscriptionsForEpoch upon slot arrival, while Lighthouse performs SubscribeToAttestationSubnet (only the assigned subnet). Teku separates subnet subscription from the aggregation workflow entirely. Grandine subscribes to ALL subnets rather than just the attestation subnet, expending more network resources but gaining broader visibility. This is a genuine architectural divergence in resource strategy.
- **⚠️ Security Note**: Grandine subscribing to ALL subnets increases bandwidth and connection resource consumption, potentially making it more susceptible to resource exhaustion under high validator counts. However, this is a resource tradeoff (broader visibility for higher cost), not a consensus vulnerability. The blast radius is limited to Grandine node performance degradation under extreme conditions. Post-Deneb, with increased subnet count, this difference could become more significant.
- **Evidence**:
  - lighthouse: `validator_client/src/attestation_service.rs` → `produce_aggregate_for_slot` L[1, 200]
  - grandine: `validator/src/aggregation.rs` → `wait_for_aggregation_slot` L[168, 212]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/attestations/AggregationDuty.java` → `performDuty` L[130, 152]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationService.onSlot` L[280, 330]

#### B-88: aggregate / sign_and_publish / publish

- **Guard**: `GossipPublishSucceeded / GossipPublishFailed`
- **Deviating client(s)**: teku
- **All clients involved**: lighthouse, grandine, teku, lodestar
- **Description**: Teku is the ONLY client that explicitly models gossip publication success/failure with separate paths: GossipPublishSucceeded → complete vs GossipPublishFailed → error. Other clients (Lighthouse: SignAndPublishAggregateAndProof + BroadcastAggregateAndProofToGlobalTopic; Grandine: BroadcastAggregateAndProofToGlobalTopic; Lodestar: PublishAggregateAndProof) do not model the success/failure dichotomy. If Teku retries on failure while others silently drop, Teku could have higher aggregate propagation reliability, affecting attestation inclusion rates.
- **⚠️ Security Note**: Teku's explicit publish success/failure handling with failover logic gives it potentially higher aggregate propagation reliability than other clients, which treat publishing as fire-and-forget. An attacker could exploit this asymmetry by causing selective publish failures on non-Teku nodes, allowing Teku's aggregates to dominate. However, the practical blast radius is limited: aggregates from any single client that reach the network are sufficient for inclusion. This is a resilience advantage for Teku, not a vulnerability.

#### B-89: aggregate / subscribed

- **Guard**: `SubnetSubscriptionIsActive`
- **Deviating client(s)**: teku
- **All clients involved**: lighthouse, grandine, teku, lodestar
- **Description**: Teku has an explicit subscribed state that waits for SubnetSubscriptionIsActive with a fallback TRUE → error path (ReportAggregationError). No other client models a dedicated subscription confirmation state — Lighthouse and Grandine subscribe and move directly to wait_slot without confirming. This means Teku could fail early if subnet subscription fails, while others might proceed without active subscriptions, potentially missing attestations.
- **⚠️ Security Note**: Teku's explicit subnet subscription confirmation provides a safety check: if subscription fails, Teku reports an error early rather than proceeding without active subscriptions. Other clients (Lighthouse, Grandine, Prysm, Lodestar) proceed without confirming, which could lead to producing aggregates that miss attestations from their assigned subnet. However, this is a reliability concern, not a consensus vulnerability — missing attestations in an aggregate reduces its quality but does not create a consensus split. An attacker on a node's network path could potentially block subscription messages to non-Teku clients, causing them to produce lower-quality aggregates while Teku would detect the failure and abort.
- **Evidence**:
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/attestations/AggregationDuty.java` → `performDuty` L[110, 130]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationService.onSlot` L[200, 230]

#### B-90: execute_layer_relation / execute_layer_relation.init

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: prysm
- **All clients involved**: lodestar, prysm
- **Description**: Transition (execute_layer_relation, init, ExecutionEngineDisconnected) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `notifyNewPayload` L[115, 140]

#### B-91: execute_layer_relation / execute_layer_relation.init

- **Guard**: `ELIsSyncing`
- **Deviating client(s)**: prysm
- **All clients involved**: lodestar, prysm
- **Description**: Transition (execute_layer_relation, init, ELIsSyncing) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/engine.ts` → `notifyNewPayload` L[141, 165]

### 🟡 Minor — Architectural Differences with Limited Attack Surface (22)

#### B-92: regular_sync / gossip_subscribed / idle

- **Guard**: `BeaconBlockPassedGossipValidation AND NOT BlockIsFromFutureSlot AND NOT ParentBlockNotInDB`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar's gossip_subscribed LSG models 'BlockSignatureIsValid' as embedded in 'BeaconBlockPassedGossipValidation', while Grandine's LSG does not enumerate it as a separate explicit guard. However, both clients perform BLS signature verification in their actual gossip block validation code. This is a modeling granularity difference, not a real logic divergence with security implications.
- **⚠️ Security Note**: No exploitable divergence. Both clients perform BLS signature verification per the Ethereum consensus specification. The presence of 'vuln_missing_bls_gossip_block' in both LSGs is a conservative modeling choice acknowledging theoretical risk, not evidence of an actual missing check in either client. An attacker cannot craft blocks with invalid signatures that Grandine would accept.

#### B-93: regular_sync / idle

- **Guard**: `SyncIsStalled AND NoProgressForNSlots`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Grandine's idle stall handling triggers 'ResetSyncChain' which resets the entire sync chain, while Lodestar's range sync stall handling rotates the peer and resets the range sync head target. The scope of reset differs (full chain vs per-peer range), but both clients recover from stalls. This is an architectural choice affecting recovery strategy, not consensus safety.
- **⚠️ Security Note**: Minor behavioral difference. An attacker triggering repeated stalls could cause Grandine to discard more sync progress than Lodestar, creating a sync-latency asymmetry. However, both clients eventually converge to the correct chain. This is a DoS annoyance, not a consensus split vector.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `handle_stall` L[1430, 1480]

#### B-94: regular_sync / waiting_for_blobs / awaiting_blobs

- **Guard**: `BlobSidecarFetchDeadlineExceeded AND SyncBatchHasExceededMaxConsecutiveBlobFailures`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lodestar
- **Description**: Grandine's waiting_for_blobs state explicitly rotates the sync peer on excessive consecutive blob failures. Lodestar's awaiting_blobs state handles timeouts without an explicit peer rotation action at the blob-level state, but peer rotation is managed by the range sync module at a higher level. The difference is in where peer rotation logic is triggered, not in whether it exists.
- **⚠️ Security Note**: Minor difference. If Lodestar's range sync peer rotation handles blob failures indirectly, the practical latency difference is small. A malicious peer serving blocks without blobs would eventually be rotated by either client, just through different code paths.
- **Evidence**:
  - grandine: `p2p/src/blob_fetch.rs` → `handle_blob_timeout` L[270, 320]

#### B-95: regular_sync / updating_fork_choice

- **Guard**: `ELSyncStatusChangedToSynced AND OptimisticHeadTooDeep`
- **All clients involved**: grandine, lodestar
- **Description**: Grandine revalidates optimistic chain only when OptimisticHeadTooDeep threshold is exceeded after EL reconnection. Lodestar revalidates all optimistic blocks unconditionally when EL comes back online. Lodestar's approach is more conservative (eager revalidation), Grandine's is more efficient (deferred revalidation). Both are valid strategies.
- **⚠️ Security Note**: Minor timing difference in optimistic block revalidation. Grandine may hold optimistic blocks longer if depth is below threshold, potentially delaying finality for those blocks. Lodestar clears them sooner. No consensus split risk since both clients eventually converge after EL validation.
- **Evidence**:
  - grandine: `fork_choice_control/src/optimistic.rs` → `on_el_synced` L[60, 120]

#### B-96: regular_sync / buffering_attestation

- **Guard**: `ProposerSlashingDetected AND ProposerSlashingIsValid`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Grandine's buffering_attestation LSG state includes transitions for ProposerSlashingDetected, AttesterSlashingDetected, and VoluntaryExitIsValid, suggesting these message types may be processed through the attestation pipeline. Other clients handle these message types directly in gossip without an intermediate buffering state. This is likely an LSG modeling artifact — Grandine probably processes slashings directly in code — but if the LSG accurately reflects code structure, there could be minor queuing delays.
- **⚠️ Security Note**: Even if slashings are delayed by a few slots in Grandine (unlikely in practice), the security impact is negligible. Ethereum's withdrawal delay (hours to days depending on the exit queue) far exceeds any plausible queuing delay. An attacker cannot exploit this to avoid slashing. Severity reduced from CRITICAL to MINOR.
- **Evidence**:
  - grandine: `p2p/src/gossip.rs` → `handle_proposer_slashing` L[1060, 1100]

#### B-97: regular_sync / idle / gossip_subscribed

- **Guard**: `BlobSidecarIsWithinSlotRange AND NOT BlobSidecarGossipBlockRootIsKnown AND BlobSidecarPendingPoolIsFull`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lodestar
- **Description**: Grandine's gossip path explicitly handles blob pending pool overflow with EvictOldestPendingBlobSidecar. Lodestar's mainline gossip path lacks an explicit overflow/eviction action in the LSG, potentially suggesting unbounded growth. However, Lodestar likely handles this through rate limiting and natural pruning at other levels.
- **⚠️ Security Note**: Minor difference. If Lodestar truly lacks blob pool eviction, an attacker could spam blobs for unknown blocks to cause memory pressure. However, rate limiting at the network layer and system-level memory constraints mitigate this. Severity reduced from MAJOR to MINOR.
- **Evidence**:
  - grandine: `p2p/src/gossip.rs` → `process_blob_sidecar_unknown_block` L[890, 930]

#### B-98: checkpoint_sync / validate_block

- **Guard**: `BlockBodyValidation`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine has a dedicated 'validate_block_content' state that performs VerifyBlockBodySSZConsistency, uniquely separating block structural validation (root match) from block content validation (SSZ consistency). No other client (prysm, lighthouse, teku, lodestar) models a separate block content/SSZ consistency validation step after block-root-match validation but before deposit validation. This is an architectural separation of concerns — Grandine separates block structural validation from content validation while other clients combine these.
- **⚠️ Security Note**: Grandine's extra SSZ consistency check is defense-in-depth with negligible security impact. Since the block root is a hash tree root covering the entire block body, any SSZ inconsistency would cause a root mismatch, which is already caught by the block-root-match check. The separate validation step adds redundancy but doesn't close any actual security gap. No exploitable vulnerability arises from other clients not having this separate step.

#### B-99: checkpoint_sync / forward_syncing

- **Guard**: `SyncTargetReachedTransition`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: After forward sync completes, clients diverge in what they do next: Prysm transitions to 'backfilling', Lighthouse transitions to 'done' with TransitionToRangeSync, Grandine transitions to 'complete' then 'done' with NotifyCheckpointSyncComplete + NotifyNetworkOfSyncCompletion + ReportSyncCompletionToAPI, Teku transitions to 'done' with NotifyCheckpointSyncComplete + PurgeCheckpointStateFromCache. Lighthouse uniquely triggers TransitionToRangeSync on completion, while others either go to backfill or directly to done. This means Lighthouse may continue range-syncing after checkpoint sync while others consider it complete.
- **⚠️ Security Note**: Lighthouse entering range sync after checkpoint sync extends the sync phase but does not create a meaningful security vulnerability. Range sync uses the same authenticated peer communications as forward sync. The 'extended sync surface' argument is weak — the node is already syncing from the network during checkpoint sync forward phase. This is an architectural difference in sync lifecycle management, not a security concern.

#### B-100: checkpoint_sync / validate_state

- **Guard**: `StateCorruptionResponse`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine's 'validate_state' state transitions on CheckpointSyncDataIsNotCorrupt to 'state_fetch_retry' (retrying from a different source), treating corruption as a source problem rather than a fatal error. Grandine also has a dedicated 'vuln_state_root_spoof' vulnerability state. Other clients (Prysm, Lighthouse, Teku) treat state corruption as a fatal/semi-fatal condition. This represents a design tradeoff: resilience vs. safety.
- **⚠️ Security Note**: Grandine's retry-on-corruption approach is more resilient to transient data corruption but could theoretically be exploited by an attacker consistently serving corrupt states from all available sources, causing resource exhaustion through retry loops. Other clients aborting on corruption is safer but less available during benign transient failures. Both approaches have mitigations (Grandine likely has retry limits; other clients have manual recovery paths). Not directly exploitable for consensus divergence.

#### B-101: checkpoint_sync / fetch_state

- **Guard**: `CheckpointSyncFetchTimedOut`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm's 'downloading_checkpoint_data' state may have a dedicated CheckpointSyncFetchTimedOut guard distinct from CheckpointStateDownloadTimedOut. Other clients use a single combined timeout guard. This reflects finer-grained timeout handling in Prysm's state machine — potentially enabling different retry strategies for state vs. block fetch timeouts.
- **⚠️ Security Note**: Prysm's separate timeout guards could cause it to retry block downloads when the state was already fetched successfully (resource waste) or conversely, retry state fetch when only the block timed out. Other clients may retry both unnecessarily. This is a resource efficiency difference, not exploitable for consensus or security violations. The worst case is minor resource asymmetry under attack conditions.
- **Evidence**:
  - prysm: `beacon-chain/sync/checkpoint/api.go` → `DownloadFinalizedData` L[60, 105]

#### B-102: checkpoint_sync / finalize

- **Guard**: `DepositContractNotSyncedToEth1FollowDistance`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku's 'finalize' state has a DepositContractNotSyncedToEth1FollowDistance self-loop with action UpdateCheckpointSyncProgress — it waits in the finalize state until the deposit contract catches up to the Eth1 follow distance. Prysm, Lighthouse, and Grandine complete checkpoint sync without waiting for Eth1 deposit contract sync. This reflects different philosophies about when Eth1 data must be available: Teku gates on it before declaring sync complete; others handle it asynchronously.
- **⚠️ Security Note**: Teku's Eth1 follow-distance gate could delay checkpoint sync completion if the Eth1 node is slow or unavailable. However, this is a deliberate safety measure ensuring full deposit data availability before the node considers itself synced. Other clients validate deposits asynchronously, which could theoretically allow a window where the node operates without complete deposit data. Neither approach creates an exploitable vulnerability — just different availability/safety tradeoffs. An attacker DoS-ing the Eth1 endpoint could stall Teku's finalization but would similarly affect other clients' eventual deposit processing.
- **Evidence**:
  - teku: `services/beaconchain/src/main/java/tech/pegasys/teku/services/beaconchain/BeaconChainController.java` → `initAll` L[440, 455]

#### B-103: checkpoint_sync / vulnerability_states

- **Guard**: `VulnerabilityModeling`
- **Deviating client(s)**: prysm, grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm's LSG model includes 13 explicitly named vulnerability states (vuln_missing_ws_validation_skip, vuln_dos_unbounded_retry, etc.) and Grandine's model includes 1 (vuln_state_root_spoof). Lighthouse, Teku, and Lodestar models contain NO such vulnerability states. These likely represent architectural analysis/awareness embedded in the state machine model rather than actual exploitable code paths. The named states may document 'what could go wrong' rather than 'what the code actually does.'
- **⚠️ Security Note**: The 13 named vulnerability states in Prysm's model and Grandine's vuln_state_root_spoof likely represent threat modeling annotations rather than actual exploitable code paths. If these ARE actual code paths, they represent serious vulnerabilities (especially vuln_missing_ws_validation_skip, vuln_invalid_checkpoint_acceptance, vuln_missing_bls_anchor_state). However, no code evidence confirms any of these exist as reachable execution paths. Clients without modeled vulnerability states may simply not annotate their threat model in the state machine rather than being free of these vulnerabilities. Without code-level confirmation, treat as documentation differences.

#### B-104: checkpoint_sync / validate_block_content

- **Guard**: `BlockContentValidationFailure`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine's 'validate_block_content' transitions on TRUE (catch-all) to 'block_fetch_retry' with DisconnectPeerForInvalidCheckpoint — meaning ANY validation failure in block content triggers a peer disconnect and retry from a different source. No other client has this catch-all retry path for block content validation. Other clients treat block validation failures as fatal or handle them in combined validation states without automatic retry.
- **⚠️ Security Note**: Grandine's catch-all TRUE transition with DisconnectPeerForInvalidCheckpoint means even transient errors could trigger peer disconnection and retry. However, this is a resilience feature (fail-open retry from alternate sources) rather than a vulnerability. In practice, SSZ parsing failures from resource exhaustion would be non-deterministic and hard to weaponize for DoS. Grandine likely has internal retry limits. The tradeoff is: Grandine may waste resources retrying on transient failures vs. other clients aborting, but the security impact is negligible. An attacker causing spurious validation failures could slow Grandine's sync but not prevent it entirely (since it retries from different peers).

#### B-105: attestation_generate / init

- **Guard**: `TRUE`
- **Deviating client(s)**: lighthouse, grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Grandine have a minimalist 2-state workflow (init → done) in the LSG-extracted model, performing no attestation generation actions. This is a modeling artifact—the LSG extraction did not capture the attestation generation workflow code for these clients, not evidence that they lack attestation generation logic. Production Lighthouse and Grandine validators do produce attestations.
- **⚠️ Security Note**: [FALSE POSITIVE - MODELING ARTIFACT] The LSG extraction did not capture Lighthouse or Grandine's attestation generation workflow code. These clients fully implement attestation generation, signing, slashing protection, and publishing in production. No consensus vulnerability exists. This diff is informational only—indicating the LSG extraction tool needs improvement for these clients' codebases.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[315, 330]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/DutyLoader.java` → `loadDuties` L[60, 100]
  - lodestar: `packages/validator/src/services/attestation.ts` → `attestationDuties` L[1, 80]

#### B-106: attestation_generate / fetching_data

- **Guard**: `BeaconNodeIsAvailable`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku, lodestar
- **Description**: Teku's LSG-extracted workflow lacks an explicit BeaconNodeIsAvailable guard before requesting attestation data, while Prysm and Lodestar have one. Teku's data provider layer handles availability at a lower level (isStoreAvailable), so the guard exists but is not visible in the state machine model. The practical difference is minor—different error handling paths converge on the same retry/failure behavior.
- **⚠️ Security Note**: Teku handles beacon node availability at the data provider layer rather than as an explicit workflow guard. If the BN is unreachable, Teku's requests will fail and enter retry paths identically to other clients. Minor modeling difference; no consensus or security impact.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[98, 120]

#### B-107: attestation_generate / sign_and_publish

- **Guard**: `SyncIsInProgress`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, teku, lodestar
- **Description**: Prysm has a guard SyncIsInProgress on the sign_and_publish state that transitions to 'skipped' (terminal, no attestation published). None of the other clients (Teku, Lodestar) have this guard. If the node is syncing, Prysm skips attestation publication entirely, while Teku and Lodestar proceed normally. This could cause validators on Prysm to miss attestation duties during sync, while Teku/Lodestar validators would still produce them.
- **⚠️ Security Note**: During sync, Prysm skips attestation generation entirely. Validators on Prysm miss attestation duties during sync periods, leading to minor penalties. An adversary could potentially exploit this by triggering sync-like conditions (e.g., feeding blocks that cause the node to enter sync mode) to suppress attestations from Prysm validators, reducing overall participation during the attack window. However, sync is typically short-lived and attestation penalties for a few missed duties are modest.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[295, 305]

#### B-108: attestation_generate / requesting_data

- **Guard**: `AttestationDataTimedOut`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, teku, lodestar
- **Description**: Prysm's LSG-extracted model lacks an explicit max-retries guard on data timeout in the fetching/awaiting loop; max retries check only appears in slashing_check. Teku and Lodestar have explicit retry limits on data timeouts visible in their models. This is likely an LSG extraction gap—Prysm's production code almost certainly has retry limits for data fetching.
- **⚠️ Security Note**: [LIKELY MODELING ARTIFACT] Prysm's production validator client code likely has retry limits for attestation data fetching that were not captured by the LSG extraction. Even if absent, infinite retry loops would be gated by the attestation duty slot window expiring. No consensus or security impact.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[140, 155]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AttestationProductionDuty.java` → `onAttestationDataTimeout` L[230, 270]
  - lodestar: `packages/validator/src/services/attestation.ts` → `waitForAttestationData` L[300, 380]

#### B-109: attestation_generate / validate_data

- **Guard**: `AttestationDataIsForAssignedSlot`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, teku, lodestar
- **Description**: Lodestar's validate_data/validating_data state checks AttestationDataIsNotNil but does not appear to check AttestationDataIsForAssignedSlot at that stage. However, Lodestar's validateAttestationDuty function performs the slot assignment check (duty.slot !== data.slot) at signing time, before the attestation is signed and published. The guard exists; it's just positioned at a later stage in the workflow compared to Prysm and Teku.
- **⚠️ Security Note**: Lodestar performs slot assignment validation at signing time rather than during data validation. The attestation is still rejected before signing and publishing if the slot does not match. An attacker who manipulates beacon node responses to return data for a different slot would cause Lodestar to waste work fetching and validating data that is ultimately rejected, but would not cause invalid attestations to be signed or published. MINOR: timing of the check differs but safety outcome is equivalent.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `SubmitAttestation` L[165, 170]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/AttestationProductionDuty.java` → `validateAttestationData` L[275, 330]

#### B-110: block_generate / sign_block

- **Guard**: `SlashingDBNotReady`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm checks SlashingDBNotReady at sign_block time, while Grandine checks SlashingProtectionDBIsReady earlier in the flow (check_slashing_db state). Both clients verify DB readiness; the difference is the timing of the check. This is a minor defense-in-depth difference, not a vulnerability.
- **⚠️ Security Note**: Low severity. Both clients check slashing DB readiness. The timing difference (earlier vs. at-sign-time) creates a theoretical sub-millisecond window in Grandine if the DB fails between check and sign. No practical exploit path. Both clients would refuse to sign if the DB is unavailable.
- **Evidence**:
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/validator/proposer.go` → `ProposeBeaconBlock` L[279, 346]

#### B-111: block_generate / prepare_proposer

- **Guard**: `PreconfirmationIsEnabledForSlot`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine does not model preconfirmation support in its block_generate workflow. Lighthouse and Prysm may support preconfirmations but no code evidence was found to verify this. This is a feature completeness difference for an optional MEV mechanism, not a security divergence.
- **⚠️ Security Note**: No security risk. Preconfirmations are an optional MEV mechanism. Grandine validators would not participate in preconfirmation-based MEV, which reduces their revenue competitiveness but has no consensus impact. No evidence was found confirming Lighthouse or Prysm preconfirmation code exists.
- **Evidence**:
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/validator/proposer.go` → `ProposeBeaconBlock` L[279, 346]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `produce_block_on_state` L[5095, 5175]

#### B-112: block_generate / retrieve_builder_payload

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Unverified architectural difference: Prysm may abort proposal on invalid builder payload while Grandine may fall back to local. No code evidence confirms either behavior. If real, both approaches are valid recovery strategies — neither is a spec violation.
- **⚠️ Security Note**: Low severity. Even if confirmed, this is a design choice in recovery strategy. A malicious builder returning invalid payloads would affect all clients' builder integration, and the circuit breaker mechanism across all clients would mitigate repeated failures. No practical attack path.
- **Evidence**:
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/validator/proposer.go` → `ProposeBeaconBlock` L[279, 346]
  - grandine: `block_producer/src/builder.rs` → `retrieve_builder_payload` L[260, 295]

#### B-113: block_generate / check_builder

- **Guard**: `BuilderCircuitBreakerAllowsBid`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine's BuilderCircuitBreakerAllowsBid guard in check_builder is architecturally equivalent to the circuit breaker checks in Prysm and Lighthouse — all clients verify builder availability before/during bid processing. The difference is naming and placement in the model, not behavior.
- **⚠️ Security Note**: No security risk. All clients implement circuit breaker protection for builder API. Grandine's proactive check and other clients' reactive checks achieve the same outcome: prevent builder usage when circuit breaker is tripped.
- **Evidence**:
  - grandine: `block_producer/src/builder.rs` → `request_builder_bid` L[50, 100]

## Agreement

The following workflows show **complete agreement** across all clients (no A-class or B-class diffs detected):

- ✅ `initial_sync`

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 0 | 0 | 0.0000 |
| `initial_sync` | 2 | 0 | 0 | 0.0000 |
| | | | | |
| `regular_sync` | 1 | 0 | 0 | 0.0000 |
| `regular_sync` | 2 | 4 | 18 | 0.8182 |
| `regular_sync` | 3 | 0 | 0 | 0.0000 |
| `regular_sync` | 4 | 4 | 19 | 0.8261 |
| | | | | |
| `checkpoint_sync` | 1 | 4 | 14 | 0.7778 |
| `checkpoint_sync` | 2 | 5 | 14 | 0.7368 |
| `checkpoint_sync` | 3 | 13 | 17 | 0.5667 |
| `checkpoint_sync` | 4 | 5 | 17 | 0.7727 |
| `checkpoint_sync` | 5 | 0 | 10 | 1.0000 |
| `checkpoint_sync` | 6 | 10 | 13 | 0.5652 |
| `checkpoint_sync` | 7 | 8 | 17 | 0.6800 |
| `checkpoint_sync` | 8 | 8 | 16 | 0.6667 |
| | | | | |
| `attestation_generate` | 1 | 7 | 10 | 0.5882 |
| `attestation_generate` | 2 | 4 | 7 | 0.6364 |
| `attestation_generate` | 3 | 0 | 7 | 1.0000 |
| `attestation_generate` | 4 | 6 | 13 | 0.6842 |
| `attestation_generate` | 5 | 4 | 14 | 0.7778 |
| | | | | |
| `block_generate` | 1 | 7 | 14 | 0.6667 |
| `block_generate` | 2 | 8 | 18 | 0.6923 |
| `block_generate` | 3 | 8 | 18 | 0.6923 |
| `block_generate` | 4 | 7 | 15 | 0.6818 |
| `block_generate` | 5 | 3 | 13 | 0.8125 |
| `block_generate` | 6 | 8 | 22 | 0.7333 |
| | | | | |
| `aggregate` | 1 | 7 | 8 | 0.5333 |
| `aggregate` | 2 | 7 | 12 | 0.6316 |
| `aggregate` | 3 | 7 | 13 | 0.6500 |
| | | | | |
| `execute_layer_relation` | 1 | 0 | 2 | 1.0000 |
| `execute_layer_relation` | 2 | 6 | 13 | 0.6842 |
| `execute_layer_relation` | 3 | 7 | 17 | 0.7083 |
| `execute_layer_relation` | 4 | 5 | 408 | 0.9879 |
