# EthAuditor — Unverified Leads (Needs Manual Review)

**Generated at**: 2026-06-13T02:46:27.576737+00:00

These B-class diffs could **not** be verified against source code during Phase 3. Unlike the false-positives file, these are **not** proven wrong — the evidence gate simply could not resolve concrete code evidence to confirm or refute them. Treat them as candidate leads requiring manual investigation, **not** as audit conclusions.

## Unverified Diffs (20)

### U-1: initial_sync / initial_sync.fetching_blocks

- **Guard**: `IsHistoricalBatchComplete`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm
- **Description**: Prysm implements a sequential, multi-phase retrieval process for blocks, blobs, and data columns through distinct states (fetching_blocks -> fetching_blobs -> fetching_columns -> verify_and_import), whereas other clients (Lighthouse, Grandine, Teku, and Lodestar) perform consolidated component retrieval within a single fetching state (fetching_blocks or waiting_for_peers) using actions such as RequestBlockComponentsByRange or RequestBlobsAndBlocksIfReady.
- **Why unverified**: No code evidence was retrieved for Prysm's multi-phase retrieval or other clients' consolidated fetching states, making verification of IsHistoricalBatchComplete impossible.

### U-2: initial_sync / initial_sync.stalled

- **Guard**: `IsSyncEnabled`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Grandine recovers from its stalled state by executing RequestCustodyGroupBackfill to resolve missing custody columns. Conversely, Lighthouse triggers UpdateSyncState, Lodestar executes RequestBlocksByRange, Teku falls straight back to waiting_for_peers on peer penalization, and Prysm manages delays and retry loops using DelayBlockUntilSlot inside retry_batch.
- **Why unverified**: No code snippets were provided to verify the IsSyncEnabled guard or the exact stalled state calling context in Grandine and other clients.

### U-3: initial_sync / initial_sync.verify_and_import

- **Guard**: `IsPoisoned`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Grandine explicitly checks if a sync block is poisoned (IsPoisoned) during verification, triggering SetBadBlock and ReportPeer actions while entering the stalled state. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not maintain an explicit poisoned-block state transition guard or corresponding SetBadBlock sequence in their initial sync pipelines, relying instead on generic peer penalization and batch verification failures.
- **Why unverified**: Although sub-agents note partial mentions of is_poisoned in Grandine, no actual code evidence snippets showing its integration into the initial sync pipeline or the IsPoisoned guard were retrieved.

### U-4: initial_sync / initial_sync.waiting_for_peers

- **Guard**: `IsSyncChainDone`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine, lighthouse
- **Description**: Grandine evaluates the completion of the sync chain (IsSyncChainDone) early within the waiting_for_peers phase to transition straight to completed. Lighthouse checks this inside its fetching_blocks state, while Prysm, Teku, and Lodestar evaluate sync completion strictly within or after their verify_and_import states.
- **Why unverified**: No code evidence was retrieved for the IsSyncChainDone guard or waiting_for_peers/fetching_blocks state completion checks across the clients.

### U-5: regular_sync / regular_sync.importing_block

- **Guard**: `IsKnownInvalidBlockRoot`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lodestar
- **Description**: Lodestar transitions from importing_block to updating_fork_choice upon detecting a known invalid block root and triggers ApplyBlock. In contrast, other clients immediately reject invalid blocks (Lighthouse transitions from verifying_block to idle via IsKnownInvalidBlockRoot and calls ReportPeer; Prysm transitions from block_received to idle via IsInvalidBlock and calls SetBadBlock).
- **Why unverified**: No code evidence was retrieved for Lodestar or other clients regarding the invalid block root guard and the transition from importing_block to updating_fork_choice, making it impossible to verify the claim.

### U-6: regular_sync / regular_sync.block_received

- **Guard**: `ParentBlockNotInCanonicalChain`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm
- **Description**: Lighthouse, Grandine, and Teku explicitly detect if a block's parent is missing (ParentBlockNotInCanonicalChain) and transition to a parent-fetching state (fetching_parent / awaiting_parent / parent_sync) while delaying the block. Prysm lacks this explicit transition from its block_received state, moving directly towards blob check status.
- **Why unverified**: No code evidence was retrieved for Prysm's block_received state, parent validation logic, or state transitions, so the claim that Prysm lacks this check cannot be verified.

### U-7: regular_sync / regular_sync.block_import

- **Guard**: `VerifyBlobSidecarInclusionProof`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Teku processes the block import (ImportBlock) before verifying the blob sidecars' inclusion proofs (VerifyBlobSidecarInclusionProof). In contrast, Lodestar, Prysm, and Grandine verify that blobs are available (AreBlobsAvailable) and valid prior to applying or importing the block.
- **Why unverified**: No code evidence showing the block import pipeline or the relative ordering of block import versus blob sidecar inclusion proof verification was retrieved for Teku.

### U-8: checkpoint_sync / checkpoint_sync.completed

- **Guard**: `IsUsingCheckpointSync`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse, lodestar
- **Description**: Lighthouse and Lodestar support transitioning out of the completed state back to the backfill sync state (e.g., triggered by dynamic events like HasColumnDaBoundary or IsUsingCheckpointSync to sync blocks by root and update backfill ranges). In contrast, Prysm, Grandine, and Teku treat the completed state as strictly terminal with no outgoing paths to resume backfilling.
- **Why unverified**: No code evidence was retrieved for Grandine, Lighthouse, Lodestar, Prysm, or Teku demonstrating the state machine transitions or logic regarding IsUsingCheckpointSync and transitioning out of the completed sync state back to backfill.

### U-9: checkpoint_sync / checkpoint_sync.verify_weak_subjectivity

- **Guard**: `VerifyWeakSubjectivityCheckpoint`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: Teku implements a transition to a dedicated terminal failure state (checkpoint_sync.failed) using the StopChainSyncing action if the weak subjectivity checkpoint validation fails. Prysm, Lighthouse, Grandine, and Lodestar do not have a dedicated terminal failure state, failing or panicking directly within their validation functions or stalling without explicit workflow transition.
- **Why unverified**: No code evidence was retrieved showing Teku transitioning to a dedicated terminal failure state (checkpoint_sync.failed) using StopChainSyncing on weak subjectivity checkpoint validation failure, nor was there evidence for the lack thereof in Grandine, Lighthouse, Lodestar, or Prysm.

### U-10: attestation_generate / checking_slashing_protection

- **Guard**: `SlashableAttestationCheck`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: Grandine executes StoreSlashingProtectionAttestation before validating SlashableAttestationCheck, whereas Lighthouse, Lodestar, Teku, and Prysm verify slashability (SlashableAttestationCheck) first or atomically during insertion before committing the entry. If Grandine fails the check after storage, it risks preserving un-signable records in its database.
- **Why unverified**: No code evidence was retrieved for the deviating client (grandine) to verify the order of StoreSlashingProtectionAttestation and SlashableAttestationCheck. While Lighthouse and Prysm show implementations of slashing protection checks prior to insertion, we cannot confirm Grandine's implementation details without code evidence.

### U-11: attestation_generate / waiting_for_slot_one_third

- **Guard**: `IsTooLateInMillis`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, lodestar
- **Description**: Lighthouse and Teku check if the slot has progressed too far using IsTooLateInMillis before generating or signing attestations. Prysm and Lodestar do not perform this timeout safety check and will proceed to sign and publish even if they are significantly delayed.
- **Why unverified**: No code evidence was retrieved for the deviating clients (prysm, lodestar) demonstrating the lack of IsTooLateInMillis slot progression safety checks during attestation generation. Similarly, Lighthouse and Teku lack sufficient code evidence verifying the presence of this specific timing guard in their active attestation production flows.

### U-12: attestation_generate / signing

- **Guard**: `VerifySignatures`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, teku, lodestar
- **Description**: Lighthouse and Grandine perform an explicit VerifySignatures check on their newly signed attestations before publishing them to the network, whereas Prysm, Teku, and Lodestar immediately publish the generated message without post-signing verification.
- **Why unverified**: No code evidence was retrieved for the deviating clients (prysm, teku, lodestar) to prove the absence of post-signing signature verification, nor for Grandine or Lighthouse to confirm its existence before broadcasting newly generated attestations.

### U-13: block_generate / block_generate.init

- **Guard**: `IsDutyEpochAtLeastHeadEpoch`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: lighthouse
- **Description**: Lighthouse enforces IsDutyEpochAtLeastHeadEpoch and IsProductionSlotNewerThanLast before starting block production, which ensures that duties are not performed for historical epochs and blocks are not proposed for slots already produced. Prysm, Grandine, Teku, and Lodestar do not enforce these guards at the initiation of the block generation workflow.
- **Why unverified**: The provided code snippets do not contain Lighthouse's implementation of IsDutyEpochAtLeastHeadEpoch or IsProductionSlotNewerThanLast at the block generation workflow level. Most snippets are test-related or off-topic.

### U-14: aggregate / aggregate.idle

- **Guard**: `IsFullyValidatedHead`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Grandine lacks an explicit selection proof verification and subnet subscription phase before attestation aggregation. Unlike Lighthouse, Teku, and Lodestar which perform MakeSyncSelectionProof and TrySubscribeSubnets, Grandine transitions directly using IsFullyValidatedHead/AttestAndStartAggregating.
- **Why unverified**: No code evidence was retrieved for the grandine client to confirm its deviation from the attestation aggregation workflow. The code snippets retrieved from other clients like Lighthouse and Lodestar contain general API routes and helpers but do not provide sufficient context to evaluate structural state machine deviations or transition-level differences.

### U-15: aggregate / aggregate.subnet_subscribe

- **Guard**: `IsGossipSubscriptionActive`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, grandine
- **Description**: Lighthouse, Teku, and Lodestar explicitly transit through subnet subscription states where they execute TrySubscribeSubnets. Prysm and Grandine do not have an explicit subnet subscription step within their aggregation state machine. Prysm transitions directly from checking aggregator status to collecting.
- **Why unverified**: The grandine client has no retrieved code evidence. While other clients show capabilities of checking active subscriptions (such as Teku's getSubscriptionActiveAtSlot), the evidence is insufficient to verify whether Prysm and Grandine lack subnet subscription handling altogether during their active aggregation process or if they process it asynchronously.

### U-16: aggregate / aggregate.wait_slot_delay

- **Guard**: `IsTooLateInMillis`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Lighthouse implements an explicit timer-based wait state (aggregate.wait_slot_delay) triggered by IsTooLateInMillis before transitioning to the collecting state. Other clients (Prysm, Teku, Lodestar, and Grandine) do not feature an explicit slot delay check or state inside their main aggregation workflow diagram.
- **Why unverified**: All production clients must wait for the slot's 2/3 boundary before compiling and publishing aggregate attestations (e.g., Prysm's waitToSlotTwoThirds). The presence or absence of a explicitly modeled wait_slot_delay state is a design choice in state machine diagrams rather than a genuine functional logic divergence, and the retrieved evidence is insufficient to prove a behavioral divergence.

### U-17: aggregate / aggregate.signing

- **Guard**: `RequiresLocalSlashingProtection`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: Teku guards its aggregate signing transition with RequiresLocalSlashingProtection before invoking SignAttestation. In contrast, Prysm, Lighthouse, and Lodestar do not explicitly state this slashing protection guard at the state transition level.
- **Why unverified**: Slashing protection is a standard requirement for all Ethereum consensus clients when signing any consensus objects. Whether local slashing protection is checked as an explicit guard on the state transition level or inside the lower-level signing module (such as SlashingProtectedSigner) is an implementation detail. The evidence is insufficient to confirm a structural logic divergence or vulnerability.

### U-18: execute_layer_relation / new_payload_received

- **Guard**: `IsForkPostBellatrix`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Grandine introduces a delay state 'delaying_payload' using transition guard 'IsForkPostBellatrix' and action 'DelayPayloadStatusUntilBlock' when a new payload is received. Other clients (Prysm, Lighthouse, Teku, Lodestar) directly transition to validating or syncing states without buffering or delaying the payload status evaluation.
- **Why unverified**: The sub-agent for Grandine reports that the code snippets do not contain the 'delaying_payload' state, 'DelayPayloadStatusUntilBlock' action, or the transition guard 'IsForkPostBellatrix'. Thus, we cannot verify the logic divergence.

### U-19: execute_layer_relation / payload_submitted

- **Guard**: `IsInvalidBlock`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Lighthouse triggers a 'ReportPeer' action immediately upon detecting an invalid block during execution payload submission. Prysm, Grandine, Teku, and Lodestar do not perform gossip-level peer reporting inside the immediate execution validation loop (they only remove descendants or mark the block as bad locally).
- **Why unverified**: The sub-agent for Lighthouse reports that the peer reporting action within the immediate execution validation loop is not visible in the provided code snippets. Therefore, there is insufficient evidence to confirm this logic divergence.

### U-20: execute_layer_relation / evaluating_payload_status

- **Guard**: `StoreContainsBlock`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: grandine
- **Description**: Grandine transitions from 'evaluating_payload_status' back to 'idle' solely using the 'StoreContainsBlock' guard without performing any signature or execution payload validity checks. Prysm requires 'VerifySignatures' and Lighthouse, Teku, and Lodestar require signature/status validations.
- **Why unverified**: The sub-agent for Grandine reports that the code snippets do not contain any transition logic from 'evaluating_payload_status' back to 'idle' or the 'StoreContainsBlock' transition guard, so there is no evidence to support this validation gap.
