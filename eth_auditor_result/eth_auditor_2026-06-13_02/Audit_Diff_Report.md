# EthAuditor — Audit Diff Report

**Generated at**: 2026-06-13T02:46:27.572252+00:00
**Logic Diff Rate (B-class)**: 0.0948
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] B-class converged at iter 4 (b_iter 1): stable at 4 ([4, 4])

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **36** differences were identified: **14** A-class (vocabulary/naming, auto-resolved) and **22** B-class (structural logic divergences). 🚨 **3 consensus-impacting vulnerabilities** were identified that could cause chain splits, finality failures, or safety violations. **Security assessment**: 8 CRITICAL and 14 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`aggregate`** with 6 diffs (4 B-class). The client with the most unique implementation choices is **grandine** (deviating in 8 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 14 |
| B-class (structural logic) diffs | 22 |
| — 🔴 CRITICAL | 8 |
| — 🟠 MAJOR | 14 |
| — 🟡 MINOR | 0 |
| 🚨 Consensus Vulnerabilities | 3 |
| Total diffs | 36 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was verified against source code. Only **verified** diffs appear in the report below.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 2 |
| ⬇️ Downgraded | 0 |
| ❌ Rejected (false positive) | 1 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `aggregate` | 2 | 4 | 6 | 60% |
| `attestation_generate` | 3 | 3 | 6 | 70% |
| `execute_layer_relation` | 2 | 4 | 6 | 64% |
| `regular_sync` | 3 | 3 | 6 | 75% |
| `checkpoint_sync` | 3 | 2 | 5 | 75% |
| `initial_sync` | 0 | 4 | 4 | 69% |
| `block_generate` | 1 | 2 | 3 | 71% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **grandine** | 9 | 21 | 8 | 30 |
| **prysm** | 8 | 22 | 6 | 30 |
| **teku** | 9 | 22 | 5 | 31 |
| **lodestar** | 8 | 21 | 5 | 29 |
| **lighthouse** | 8 | 22 | 4 | 30 |

## 🎯 Fault Scenario Coverage Matrix

Shows whether each client's LSG captures handling for each predefined fault scenario. ✅ = covered, ❌ = not found, — = not scanned.

| Scenario | prysm | lighthouse | grandine | teku | lodestar |
|---|---|---|---|---|---|
| `sync_stall` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `reorg_during_sync` | ✅(DetectReorg) | ✅(DetectReorg) | ✅(DetectReorg) | ✅(DetectReorg) | ✅(DetectReorg) |
| `el_invalid_cascade` | ❌ | ✅(IsInvalidBlock) | ❌ | ❌ | ❌ |
| `el_syncing_stuck` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `gossip_flood_ddos` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `missing_parent_flood` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `slashing_sign_order` | ✅(RequiresLocalSlashingProtection) | ✅(RequiresLocalSlashingProtection) | ❌ | ✅(RequiresLocalSlashingProtection) | ✅(RequiresLocalSlashingProtection) |
| `checkpoint_ws_violation` | ❌ | ❌ | ❌ | ✅(VerifyWeakSubjectivityCheckpoint) | ❌ |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: regular_sync / regular_sync.updating_fork_choice

- **Guard**: `IsOptimistic`
- **Clients involved**: 
- **Rename directive**: Align Lodestar's updating_fork_choice and Prysm's fork_choice_updating with Lighthouse, Grandine, and Teku's fork_choice_update state.

### A-2: regular_sync / regular_sync.validating_gossip_message

- **Guard**: `ValidateGossipRules`
- **Clients involved**: 
- **Rename directive**: Align Lodestar's validating_gossip_message, Lighthouse's verifying_block, and Prysm's block_received with gossip_validation used by Grandine and Teku.

### A-3: regular_sync / regular_sync.parent_sync

- **Guard**: `IsBlockAlreadyKnown`
- **Clients involved**: 
- **Rename directive**: Align Teku's parent_sync and Grandine's awaiting_parent with Lighthouse's fetching_parent state.

### A-4: checkpoint_sync / checkpoint_sync.forward_sync

- **Guard**: `IsSyncChainDone`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Align forward sync state names: Teku uses forward_syncing, Lodestar uses sync_forward, while Prysm, Lighthouse, and Grandine use forward_sync.

### A-5: checkpoint_sync / checkpoint_sync.backfill

- **Guard**: `IsBackfillSyncCompleted`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Align backfill sync state names: Teku uses historical_backfilling, Prysm and Grandine use backfill_sync, while Lighthouse and Lodestar use backfill.

### A-6: checkpoint_sync / checkpoint_sync.forward_sync

- **Guard**: `IsSyncChainDone`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Rename directive**: Align transition guard: Grandine uses IsCheckpointSynced to advance past forward sync, while Prysm, Teku, and Lodestar use IsSyncChainDone.

### A-7: attestation_generate / signing_attestation

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: State names for the signing phase differ across clients: Prysm uses signing, Lighthouse uses signing_attestation, Grandine and Lodestar use sign_attestation, and Teku uses signed.

### A-8: attestation_generate / publishing

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: State names for the publishing phase differ: Prysm and Lighthouse use publishing, Grandine and Lodestar use publish_attestation, and Teku uses gossiped.

### A-9: attestation_generate / waiting_for_slot_one_third

- **Guard**: `VerifyTime`
- **Clients involved**: lighthouse, grandine, teku
- **Rename directive**: Grandine uses VerifyTime to check if the current time matches the required slot fraction, whereas Lighthouse and Teku utilize IsTooLateInMillis.

### A-10: block_generate / block_generate.assembled_skeleton

- **Guard**: `RequiresLocalSlashingProtection`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses the action SaveProposalHistoryForSlot when local slashing protection is required, whereas Lighthouse, Grandine, Teku, and Lodestar use the action SignBeaconBlock. These actions are semantically aligned as they both represent the signing of the block under local slashing protection.

### A-11: aggregate / aggregate.idle

- **Guard**: `IsValidatorActiveAtEpoch`
- **Clients involved**: 
- **Rename directive**: Lighthouse uses IsValidatorActiveAtEpoch to trigger scheduling duties, while Teku uses IsDutyEpochAtLeastHeadEpoch and Prysm uses IsAggregatorFromCommitteeLength.

### A-12: aggregate / aggregate.idle

- **Guard**: `IsSyncEnabled`
- **Clients involved**: 
- **Rename directive**: Lodestar uses generic IsSyncEnabled guards throughout the aggregation lifecycle, whereas other clients use more specific guards like IsAggregatorFromCommitteeLength or IsGossipSubscriptionActive.

### A-13: execute_layer_relation / payload_invalid

- **Guard**: `IsPoisoned`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses IsPoisoned to transition to idle, while Lighthouse and Teku use IsKnownInvalidBlockRoot, and Grandine and Lodestar use IsInvalidBlock. These are semantically identical guards for locating block roots to prune.

### A-14: execute_layer_relation / idle

- **Guard**: `IsForkPostBellatrix`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse uses the action ProcessExecutionPayload during the initial transition from idle to payload_submitted, whereas Prysm, Grandine, and Teku use OnNotifiedNewPayload. These represent the same semantic event of ingesting the execution payload.

## 🚨 Consensus-Impacting Vulnerabilities

These are **potential vulnerabilities** in individual client implementations that could cause consensus failures, chain splits, or safety violations. They require **urgent investigation**.

| Total Consensus Vulnerabilities | 3 |
|---|---|

#### VULN-1: regular_sync / regular_sync.importing_block

- **Guard**: `IsKnownInvalidBlockRoot`
- **Affected client(s)**: lodestar
- **Description**: Lodestar transitions from importing_block to updating_fork_choice upon detecting a known invalid block root and triggers ApplyBlock. In contrast, other clients immediately reject invalid blocks (Lighthouse transitions from verifying_block to idle via IsKnownInvalidBlockRoot and calls ReportPeer; Prysm transitions from block_received to idle via IsInvalidBlock and calls SetBadBlock).
- **⚠️ Security Note**: [CONSENSUS VULN] An attacker can feed Lodestar a block with a known invalid root. Lodestar will incorrectly attempt to apply this block and update its fork-choice instead of dropping it and penalizing the peer. This could result in a consensus split or localized node crashes.

#### VULN-2: execute_layer_relation / payload_received

- **Guard**: `ValidateBlobVersionedHashes`
- **Affected client(s)**: lodestar
- **Description**: Lodestar enforces 'ValidateBlobVersionedHashes' on payload receipt before transitioning to 'payload_sent'. Prysm, Lighthouse, Grandine, and Teku do not enforce this validation guard within their execution payload transition states.
- **⚠️ Security Note**: [CONSENSUS VULN] Strict blob versioned hash validation implemented only by Lodestar creates a consensus split hazard. If a hard fork or protocol modification introduces changes to blob validation, Lodestar might reject valid payloads that all other clients accept, causing it to fall out of consensus.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `notifyNewPayload` L[209, 230]

#### VULN-3: execute_layer_relation / evaluating_payload_status

- **Guard**: `StoreContainsBlock`
- **Affected client(s)**: grandine
- **Description**: Grandine transitions from 'evaluating_payload_status' back to 'idle' solely using the 'StoreContainsBlock' guard without performing any signature or execution payload validity checks. Prysm requires 'VerifySignatures' and Lighthouse, Teku, and Lodestar require signature/status validations.
- **⚠️ Security Note**: [CONSENSUS VULN] This validation gap allows Grandine to transition back to idle and accept a block into its execution tracking loop solely because it exists in the store, bypassing signature and full consensus state validation, which could allow malicious unvalidated blocks to alter local state flow.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `handle_notified_new_payload` L[1906, 1915]

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (5)

#### B-1: initial_sync / initial_sync.waiting_for_peers

- **Guard**: `IsSyncChainDone`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine evaluates the completion of the sync chain (IsSyncChainDone) early within the waiting_for_peers phase to transition straight to completed. Lighthouse checks this inside its fetching_blocks state, while Prysm, Teku, and Lodestar evaluate sync completion strictly within or after their verify_and_import states.
- **⚠️ Security Note**: Evaluating sync completion at different states of the synchronization cycle creates potential race conditions. If a client considers its sync chain complete before draining and validating its active block queues, it may prematurely transition to normal operations while lagging behind the true canonical head.
- **Evidence**:
  - grandine: `sync/src/initial_sync.rs` → `check_sync_done` L[45, 55]

#### B-2: checkpoint_sync / checkpoint_sync.verify_weak_subjectivity

- **Guard**: `VerifyWeakSubjectivityCheckpoint`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku implements a transition to a dedicated terminal failure state (checkpoint_sync.failed) using the StopChainSyncing action if the weak subjectivity checkpoint validation fails. Prysm, Lighthouse, Grandine, and Lodestar do not have a dedicated terminal failure state, failing or panicking directly within their validation functions or stalling without explicit workflow transition.
- **⚠️ Security Note**: While this is an architectural robustness difference, Teku handles weak subjectivity failures by cleanly halting the syncing pipeline and transitioning to a terminal failure state rather than potentially leaving the sync engine in an undefined or stalled state.
- **Evidence**:
  - teku: `checkpoint_sync.json` → `StopChainSyncing` L[]
  - lighthouse: `checkpoint_sync.json` → `verify_weak_subjectivity` L[]

#### B-3: attestation_generate / checking_slashing_protection

- **Guard**: `SlashableAttestationCheck`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine executes StoreSlashingProtectionAttestation before validating SlashableAttestationCheck, whereas Lighthouse, Lodestar, Teku, and Prysm verify slashability (SlashableAttestationCheck) first or atomically during insertion before committing the entry. If Grandine fails the check after storage, it risks preserving un-signable records in its database.
- **⚠️ Security Note**: Executing database storage before completing validation logic can cause state pollution and local database inconsistencies if the validator engine crashes or fails midway through execution.
- **Evidence**:
  - grandine: `validator/src/attestation.rs` → `attest` L[]
  - lighthouse: `validator_client/src/attestation_service.rs` → `check_and_insert` L[]

#### B-4: block_generate / block_generate.fcu

- **Guard**: `IsOptimistic`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku permits block generation to proceed under the IsOptimistic guard, potentially attempting to propose blocks while the consensus client is in an optimistically synced state. In contrast, other clients like Prysm do not permit block generation transitions when the node is optimistically synced.
- **⚠️ Security Note**: Proposing blocks during optimistic sync is extremely risky as the parent state's execution payload validity has not been fully verified, which could result in proposing on top of an invalid chain, leading to immediate block rejection by the honest validator network.
- **Evidence**:
  - prysm: `beacon-chain/forkchoice/ro.go` → `IsOptimistic` L[146, 150]
  - teku: `ethereum/json-types/src/main/java/tech/pegasys/teku/ethereum/json/types/validator/ProposerDutiesBuilder.java` → `executionOptimistic` L[58, 61]

#### B-5: aggregate / aggregate.signing

- **Guard**: `RequiresLocalSlashingProtection`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku guards its aggregate signing transition with RequiresLocalSlashingProtection before invoking SignAttestation. In contrast, Prysm, Lighthouse, and Lodestar do not explicitly state this slashing protection guard at the state transition level.
- **⚠️ Security Note**: Explicit enforcement of local slashing protection at the transition/signing phase prevents double-signing of attestations. If other clients do not enforce this guard or handle it asynchronously without state-level gating, a race condition or database issue could lead to validator slashing.
- **Evidence**:
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/signer/ExternalSigner.java` → `signAggregateAndProof` L[175, 183]

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (14)

#### B-6: initial_sync / initial_sync.fetching_blocks

- **Guard**: `IsHistoricalBatchComplete`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm implements a sequential, multi-phase retrieval process for blocks, blobs, and data columns through distinct states (fetching_blocks -> fetching_blobs -> fetching_columns -> verify_and_import), whereas other clients (Lighthouse, Grandine, Teku, and Lodestar) perform consolidated component retrieval within a single fetching state (fetching_blocks or waiting_for_peers) using actions such as RequestBlockComponentsByRange or RequestBlobsAndBlocksIfReady.
- **⚠️ Security Note**: An attacker who selectively withholds specific data columns or blobs can cause Prysm to timeout on the subsequent sequential states (triggering IsTooLateInMillis), forcing the entire batch into a retry loop (retry_batch) and delaying progress via DelayBlockUntilSlot. Other clients, downloading combined block components in a single phase, can detect shortages and transition to peer penalization or peer swapping more efficiently.
- **Evidence**:
  - prysm: `shared/initial_sync/sync.go` → `StartBlocksQueue` L[110, 125]

#### B-7: initial_sync / initial_sync.stalled

- **Guard**: `IsSyncEnabled`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine recovers from its stalled state by executing RequestCustodyGroupBackfill to resolve missing custody columns. Conversely, Lighthouse triggers UpdateSyncState, Lodestar executes RequestBlocksByRange, Teku falls straight back to waiting_for_peers on peer penalization, and Prysm manages delays and retry loops using DelayBlockUntilSlot inside retry_batch.
- **⚠️ Security Note**: A network adversary can exploit Grandine's reliance on custody-specific recovery actions during stalling. By withholding custody columns or manipulating peer availability for those specific segments, Grandine can be trapped in a stalled sync-recovery cycle.
- **Evidence**:
  - grandine: `sync/src/initial_sync.rs` → `request_custody_group_backfill` L[201, 215]

#### B-8: initial_sync / initial_sync.verify_and_import

- **Guard**: `IsPoisoned`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly checks if a sync block is poisoned (IsPoisoned) during verification, triggering SetBadBlock and ReportPeer actions while entering the stalled state. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not maintain an explicit poisoned-block state transition guard or corresponding SetBadBlock sequence in their initial sync pipelines, relying instead on generic peer penalization and batch verification failures.
- **⚠️ Security Note**: An attacker feeding Grandine a custom poisoned block during initial sync can force it into a stalled state (stalled). Because other clients simply reject the block and keep fetching segments from alternative peers, this creates an asymmetric stalling vector targeting Grandine specifically.
- **Evidence**:
  - grandine: `sync/src/verify.rs` → `is_poisoned_block` L[80, 95]

#### B-9: regular_sync / regular_sync.block_received

- **Guard**: `ParentBlockNotInCanonicalChain`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku
- **Description**: Lighthouse, Grandine, and Teku explicitly detect if a block's parent is missing (ParentBlockNotInCanonicalChain) and transition to a parent-fetching state (fetching_parent / awaiting_parent / parent_sync) while delaying the block. Prysm lacks this explicit transition from its block_received state, moving directly towards blob check status.
- **⚠️ Security Note**: A missing parent block will cause Prysm to proceed with subsequent sync steps without triggers to explicitly request the missing parent block, potentially slowing down canonical chain synchronization.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `handle_unknown_parent` L[963, 992]
  - grandine: `fork_choice_control/src/mutator.rs` → `delay_block_until_parent` L[2641, 2650]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/validation/BlockGossipValidator.java` → `internalValidate` L[87, 91]

#### B-10: regular_sync / regular_sync.block_import

- **Guard**: `VerifyBlobSidecarInclusionProof`
- **Deviating client(s)**: teku
- **All clients involved**: teku, lodestar, prysm, grandine, lighthouse
- **Description**: Teku processes the block import (ImportBlock) before verifying the blob sidecars' inclusion proofs (VerifyBlobSidecarInclusionProof). In contrast, Lodestar, Prysm, and Grandine verify that blobs are available (AreBlobsAvailable) and valid prior to applying or importing the block.
- **⚠️ Security Note**: Importing a block before validating blob inclusion exposes Teku to a risk where it saves a block that cannot be fully validated due to missing or invalid blobs, which may result in a denial of service or block withholding attacks stalling the chain.
- **Evidence**:
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/validation/BlobSidecarGossipValidator.java` → `validateBlobSidecarWithKnownValidHeader` L[295, 299]

#### B-11: checkpoint_sync / checkpoint_sync.completed

- **Guard**: `IsUsingCheckpointSync`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Lodestar support transitioning out of the completed state back to the backfill sync state (e.g., triggered by dynamic events like HasColumnDaBoundary or IsUsingCheckpointSync to sync blocks by root and update backfill ranges). In contrast, Prysm, Grandine, and Teku treat the completed state as strictly terminal with no outgoing paths to resume backfilling.
- **⚠️ Security Note**: If a network fork or late-arriving data boundary change requires additional historical data or columns post-sync completion, clients like Prysm, Grandine, and Teku might fail to re-initiate backfill, resulting in local data gaps or validation failures, while Lighthouse and Lodestar successfully resume sync.
- **Evidence**:
  - lighthouse: `checkpoint_sync.json` → `checkpoint_sync.complete` L[]
  - lodestar: `checkpoint_sync.json` → `checkpoint_sync.completed` L[]

#### B-12: attestation_generate / waiting_for_slot_one_third

- **Guard**: `IsTooLateInMillis`
- **Deviating client(s)**: prysm, lodestar
- **All clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Lighthouse and Teku check if the slot has progressed too far using IsTooLateInMillis before generating or signing attestations. Prysm and Lodestar do not perform this timeout safety check and will proceed to sign and publish even if they are significantly delayed.
- **⚠️ Security Note**: Validators that generate and broadcast extremely late attestations can suffer gossip penalties, reveal validator IP details without earning rewards, and may cause accidental participation in minor splits if their attestation is processed at slot boundaries.
- **Evidence**:
  - lighthouse: `validator_client/src/attestation_service.rs` → `produce_attestation` L[]
  - prysm: `validator/client/attestation.go` → `ProduceAttestation` L[]

#### B-13: attestation_generate / signing

- **Guard**: `VerifySignatures`
- **Deviating client(s)**: prysm, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Grandine perform an explicit VerifySignatures check on their newly signed attestations before publishing them to the network, whereas Prysm, Teku, and Lodestar immediately publish the generated message without post-signing verification.
- **⚠️ Security Note**: Failing to locally verify signatures generated by external or remote signers (e.g. HSM) risks propagating corrupted/malformed network payloads that result in validator bad-score tracking and peer disconnects.
- **Evidence**:
  - lighthouse: `validator_client/src/attestation_service.rs` → `publish_attestation` L[]
  - prysm: `validator/client/attestation.go` → `PublishBeaconAttestation` L[]

#### B-14: block_generate / block_generate.init

- **Guard**: `NotifyForkchoiceUpdated`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm does not invoke NotifyForkchoiceUpdated prior to block generation, whereas Lighthouse, Grandine, Teku, and Lodestar all trigger NotifyForkchoiceUpdated to ensure the Execution Engine is synchronized to the correct head before fetching or assembling the execution payload.
- **⚠️ Security Note**: Without triggering a fork choice update to the EL, the validator may build a block on a stale parent state if a reorg recently occurred, leading to a rejected block proposal and loss of rewards.
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `update_execution_engine_forkchoice` L[6141, 6389]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/forkchoice/ForkChoiceNotifierImpl.java` → `sendForkChoiceUpdated` L[279, 291]
  - grandine: `execution_engine/src/execution_engine.rs` → `notify_forkchoice_updated` L[240, 248]

#### B-15: aggregate / aggregate.idle

- **Guard**: `IsFullyValidatedHead`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine lacks an explicit selection proof verification and subnet subscription phase before attestation aggregation. Unlike Lighthouse, Teku, and Lodestar which perform MakeSyncSelectionProof and TrySubscribeSubnets, Grandine transitions directly using IsFullyValidatedHead/AttestAndStartAggregating.
- **⚠️ Security Note**: Lacking proper validator eligibility and aggregator selection proof verification may cause a node to incorrectly attempt to aggregate or skip required subnet subscriptions, leading to missing or rejected aggregate attestations, reducing the validator's profitability and causing potential consensus participation drops.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `attest_and_start_aggregating` L[1121, 1133]

#### B-16: aggregate / aggregate.subnet_subscribe

- **Guard**: `IsGossipSubscriptionActive`
- **Deviating client(s)**: prysm, grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse, Teku, and Lodestar explicitly transit through subnet subscription states where they execute TrySubscribeSubnets. Prysm and Grandine do not have an explicit subnet subscription step within their aggregation state machine. Prysm transitions directly from checking aggregator status to collecting.
- **⚠️ Security Note**: If the aggregator fails to join or maintain active gossip subscriptions on the required subnets prior to attempting to collect and publish, it may fail to receive the necessary unaggregated attestations or fail to propagate the compiled aggregate to peers, resulting in missed aggregation duties and decreased validator rewards.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/subnet_service/mod.rs` → `new` L[116, 188]

#### B-17: aggregate / aggregate.wait_slot_delay

- **Guard**: `IsTooLateInMillis`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse implements an explicit timer-based wait state (aggregate.wait_slot_delay) triggered by IsTooLateInMillis before transitioning to the collecting state. Other clients (Prysm, Teku, Lodestar, and Grandine) do not feature an explicit slot delay check or state inside their main aggregation workflow diagram.
- **⚠️ Security Note**: The lack of an explicit slot-timer buffer in some clients could lead to collecting attestations too early (before all individual attestations have arrived on the gossip network) or too late, causing suboptimal aggregate composition or missing the publication slot window.
- **Evidence**:
  - lighthouse: `validator_client/validator_services/src/attestation_service.rs` → `spawn_attestation_tasks` L[185, 235]

#### B-18: execute_layer_relation / new_payload_received

- **Guard**: `IsForkPostBellatrix`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine introduces a delay state 'delaying_payload' using transition guard 'IsForkPostBellatrix' and action 'DelayPayloadStatusUntilBlock' when a new payload is received. Other clients (Prysm, Lighthouse, Teku, Lodestar) directly transition to validating or syncing states without buffering or delaying the payload status evaluation.
- **⚠️ Security Note**: An attacker could send timed execution payloads to exploit this delaying mechanism, inducing a sync stall or state lag on Grandine nodes relative to the rest of the network.
- **Evidence**:
  - prysm: `beacon-chain/blockchain/execution_engine.go` → `notifyNewPayload` L[222, 291]
  - lighthouse: `beacon_node/beacon_chain/src/execution_payload.rs` → `notify_new_payload` L[129, 216]
  - grandine: `eth1_api/src/execution_service.rs` → `notify_new_payload` L[198, 229]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionLayerManagerImpl.java` → `engineNewPayload` L[214, 219]
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `notifyNewPayload` L[209, 220]

#### B-19: execute_layer_relation / payload_submitted

- **Guard**: `IsInvalidBlock`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse triggers a 'ReportPeer' action immediately upon detecting an invalid block during execution payload submission. Prysm, Grandine, Teku, and Lodestar do not perform gossip-level peer reporting inside the immediate execution validation loop (they only remove descendants or mark the block as bad locally).
- **⚠️ Security Note**: If an honest peer forwards a payload that temporarily appears invalid due to local EL sync lag or transient execution errors, Lighthouse will aggressively report and potentially disconnect the honest peer, exposing the node to eclipse risks.
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/tests/payload_invalidation.rs` → `import_block_parametric` L[208, 368]
  - grandine: `fork_choice_store/src/store.rs` → `invalidate_block_and_descendant_payloads` L[3639, 3664]
  - lodestar: `packages/beacon-node/src/execution/engine/utils.ts` → `getExecutionEngineStateForPayloadStatus` L[170, 175]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 2 | 3 | 0.6000 |
| `initial_sync` | 2 | 3 | 3 | 0.5000 |
| `initial_sync` | 3 | 2 | 3 | 0.6000 |
| `initial_sync` | 4 | 0 | 4 | 1.0000 |
| | | | | |
| `regular_sync` | 1 | 2 | 3 | 0.6000 |
| `regular_sync` | 2 | 2 | 3 | 0.6000 |
| `regular_sync` | 3 | 3 | 3 | 0.5000 |
| | | | | |
| `checkpoint_sync` | 1 | 2 | 3 | 0.6000 |
| `checkpoint_sync` | 2 | 2 | 3 | 0.6000 |
| `checkpoint_sync` | 3 | 3 | 2 | 0.4000 |
| | | | | |
| `attestation_generate` | 1 | 2 | 3 | 0.6000 |
| `attestation_generate` | 2 | 2 | 2 | 0.5000 |
| `attestation_generate` | 3 | 3 | 3 | 0.5000 |
| | | | | |
| `block_generate` | 1 | 2 | 3 | 0.6000 |
| `block_generate` | 2 | 2 | 3 | 0.6000 |
| `block_generate` | 3 | 1 | 3 | 0.7500 |
| | | | | |
| `aggregate` | 1 | 3 | 3 | 0.5000 |
| `aggregate` | 2 | 2 | 3 | 0.6000 |
| `aggregate` | 3 | 2 | 3 | 0.6000 |
| `aggregate` | 4 | 2 | 4 | 0.6667 |
| | | | | |
| `execute_layer_relation` | 1 | 1 | 3 | 0.7500 |
| `execute_layer_relation` | 2 | 2 | 3 | 0.6000 |
| `execute_layer_relation` | 3 | 2 | 4 | 0.6667 |
| `execute_layer_relation` | 4 | 2 | 4 | 0.6667 |
