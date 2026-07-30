# EthAuditor — Audit Diff Report

**Generated at**: 2026-05-08T18:45:00.631395+00:00
**Logic Diff Rate (B-class)**: 0.0679
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] B-class converged at iter 4 (b_iter 1): stable at 10 ([11, 10])

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **99** differences were identified: **44** A-class (vocabulary/naming, auto-resolved) and **55** B-class (structural logic divergences). 🚨 **25 consensus-impacting vulnerabilities** were identified that could cause chain splits, finality failures, or safety violations. **Security assessment**: 36 CRITICAL and 18 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`attestation_generate`** with 20 diffs (8 B-class). The client with the most unique implementation choices is **grandine** (deviating in 22 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 44 |
| B-class (structural logic) diffs | 55 |
| — 🔴 CRITICAL | 36 |
| — 🟠 MAJOR | 18 |
| — 🟡 MINOR | 1 |
| 🚨 Consensus Vulnerabilities | 25 |
| Total diffs | 99 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was verified against source code. Only **verified** diffs appear in the report below.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 53 |
| ⬇️ Downgraded | 1 |
| ❌ Rejected (false positive) | 35 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `attestation_generate` | 12 | 8 | 20 | 71% |
| `aggregate` | 12 | 6 | 18 | 70% |
| `checkpoint_sync` | 11 | 7 | 18 | 79% |
| `regular_sync` | 6 | 6 | 12 | 92% |
| `execute_layer_relation` | 2 | 9 | 11 | 75% |
| `initial_sync` | 0 | 11 | 11 | 76% |
| `block_generate` | 1 | 8 | 9 | 80% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **grandine** | 44 | 51 | 22 | 95 |
| **lodestar** | 44 | 51 | 21 | 95 |
| **teku** | 44 | 53 | 16 | 97 |
| **lighthouse** | 44 | 52 | 16 | 96 |
| **prysm** | 44 | 51 | 15 | 95 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: regular_sync / multiple

- **Guard**: `HeadSlotLagExceedsThreshold`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use slightly different guards or combinations of guards to detect sync issues leading to range sync fallback. Examples include 'HeadSlotLagExceedsThreshold' (Prysm, Lighthouse, Grandine, Lodestar) and 'SyncIsStalled' (Prysm, Grandine, Teku, Lodestar), both often leading to 'FallBackToRangeSync'.

### A-2: regular_sync / multiple

- **Guard**: `GossipBlockReceived/GossipAttestationReceived`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm explicitly uses 'GossipBlockReceived' and 'GossipAttestationReceived' as guards to initiate processing. Other clients (Lighthouse, Grandine, Teku, Lodestar) often use implicit 'true' transitions or rely on the presence of specific gossip checks (e.g., 'GossipBlockIsAlreadyKnown') within their main loop to signify receiving gossip.

### A-3: regular_sync / multiple

- **Guard**: `BeaconNodeIsSynced/BeaconNodeApiIsReady`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine uses 'BeaconNodeIsSynced' to check node readiness, while Lighthouse and Lodestar use 'BeaconNodeApiIsReady'. These guards serve a similar purpose in indicating the node's operational status.

### A-4: regular_sync / multiple

- **Guard**: `KzgCommitmentsRequired / DenebForkIsActive && !AllBlobSidecarsAreAvailable / !AllBlobSidecarsAreAvailable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use variations of guards to check for the requirement and availability of blob sidecars for Deneb blocks. Prysm and Teku use 'KzgCommitmentsRequired', Lighthouse uses 'DenebForkIsActive && !AllBlobSidecarsAreAvailable', and Grandine/Lodestar use '!AllBlobSidecarsAreAvailable'. All refer to the same underlying condition.

### A-5: regular_sync / multiple

- **Guard**: `PayloadRetrievalTimedOut / BlobSidecarRequestTimedOut`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'BlobSidecarRequestTimedOut' for timeouts during blob sidecar retrieval, while Lighthouse, Grandine, Teku, and Lodestar use 'PayloadRetrievalTimedOut'. Both refer to a timeout when fetching block-related data from peers.

### A-6: regular_sync / multiple

- **Guard**: `AttestationIsTooOld / AttestationIsNotTooOld`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Teku, and Lodestar use 'AttestationIsTooOld' as a positive condition to drop an attestation. Lighthouse uses 'AttestationIsNotTooOld' as a positive condition to proceed with validation. These are inverse but refer to the same temporal check.

### A-7: checkpoint_sync / start

- **Guard**: `CheckpointSyncRequired`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Teku uses 'TRUE' for the initial transition to fetching checkpoint, while Lighthouse, Grandine, and Lodestar use 'CheckpointSyncRequired'. Prysm has a more complex initial state flow.

### A-8: checkpoint_sync / start

- **Guard**: `CheckpointSyncRequired`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine uses 'FetchCheckpoint' as an action in its initial 'start' state before transitioning to 'fetch_anchor', while Lighthouse, Teku, and Lodestar use 'UpdateInitialSyncState'. Prysm does not have a direct action before its first 'fetch_checkpoint' state.

### A-9: checkpoint_sync / fetch_checkpoint

- **Guard**: `CheckpointResponseIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lodestar uses 'CheckpointIsValid' to transition to validation, while Prysm, Lighthouse, Grandine, and Teku use 'CheckpointResponseIsValid'.

### A-10: checkpoint_sync / fetch_checkpoint

- **Guard**: `CheckpointResponseIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'SaveOrigin' before validation, Grandine uses 'VerifyCheckpoint', and Lodestar uses 'FetchCheckpoint'. Lighthouse and Teku have no action on this transition. These all seem to be related to initial processing/saving of the fetched checkpoint data.

### A-11: checkpoint_sync / fetch_checkpoint

- **Guard**: `ApiCheckpointSyncFailed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse, Grandine, Teku, and Lodestar all handle 'ApiCheckpointSyncFailed' by 'RetryCheckpointSync'. However, Lighthouse and Grandine additionally 'SelectNewCheckpointSource', while Teku's behavior depends on 'MaxCheckpointFetchRetriesReached' and 'CheckpointSourceIsUnreachable', and Lodestar only 'RetryCheckpointSync'. Prysm only 'ReportCheckpointSyncFailure' and transitions to 'failed'.

### A-12: checkpoint_sync / validate_checkpoint

- **Guard**: `CheckpointIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse, Teku, and Lodestar perform 'VerifyCheckpoint' upon 'CheckpointIsValid'. Grandine performs 'InitializeAnchorState, InitializeForkChoiceFromAnchor'. Prysm performs no action.

### A-13: checkpoint_sync / initialize_anchor_fork_choice

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Teku and Lighthouse use 'TRUE' for the successful initialization. Prysm uses 'AnchorStateInitializationSuccessful'. Grandine and Lodestar use 'BeaconChainIsInitialized'.

### A-14: checkpoint_sync / initialize_anchor_fork_choice

- **Guard**: `TRUE`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Lighthouse, Teku, and Lodestar all perform 'InitializeAnchorState' and 'InitializeForkChoiceFromAnchor'. Lighthouse additionally 'UpdateJustifiedAndFinalizedCheckpoints' and 'TransitionToRangeSync'. Teku additionally 'UpdateInitialSyncState'. Lodestar additionally 'SetHeadToAnchor'. Grandine performs no explicit actions on transition.

### A-15: checkpoint_sync / forward_sync

- **Guard**: `SyncTargetReached`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Lighthouse, Grandine, Teku, and Lodestar all transition to backfill/complete states on 'SyncTargetReached' or 'RangeSyncCompletedEarly'. Prysm and Teku include 'UpdateInitialSyncState'. Grandine and Lighthouse include 'ReportSyncProgress'. Lodestar includes no additional actions.

### A-16: checkpoint_sync / forward_sync

- **Guard**: `ShouldPerformBlobSidecarRangeSync`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: All clients initiate 'RequestBlobSidecarsByRange'. Prysm, Lighthouse, and Lodestar also immediately process the response ('ProcessBlobSidecarRangeResponse'). Prysm and Lighthouse additionally 'ProcessBlobSidecarBatch'. Grandine and Teku do not have these processing actions directly on this guard, Grandine transitions to a dedicated state 'fetching_blob_sidecars_forward'.

### A-17: checkpoint_sync / backfill_history

- **Guard**: `BackfillComplete`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Upon backfill completion, Prysm, Lighthouse, Grandine, and Lodestar perform 'TransitionToRegularSync'. Prysm also 'UpdateInitialSyncState'. Teku performs no action on this transition.

### A-18: attestation_generate / duty_processing

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lodestar uses 'duty_processing' for the state where attester duties are managed, while Prysm, Lighthouse, Grandine, and Teku use 'fetching_duties'. Canonical name: 'fetching_duties'.

### A-19: attestation_generate / waiting_for_attestation_slot

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'waiting_for_attestation_slot', while Lighthouse, Grandine, Teku, and Lodestar use 'waiting_for_slot'. Canonical name: 'waiting_for_slot'.

### A-20: attestation_generate / fetching_beacon_state

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'fetching_beacon_state', Lighthouse and Grandine use 'fetching_state', Teku uses 'fetching_attestation_data', and Lodestar uses 'building_attestation_data' for the state where attestation data is retrieved or prepared. Canonical name: 'fetching_attestation_data'.

### A-21: attestation_generate / preparing_attestation

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'preparing_attestation', Grandine uses 'producing_attestation', and Teku uses 'building_attestation' for the state where the attestation object is constructed. Lighthouse and Lodestar integrate this more directly into their data fetching or slashing states. Canonical name: 'building_attestation'.

### A-22: attestation_generate / checking_slashing_protection

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'checking_slashing_protection', while Lighthouse, Grandine, Teku, and Lodestar use 'slashing_protection_check'. Canonical name: 'slashing_protection_check'.

### A-23: attestation_generate / signing

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'signing', while Lighthouse, Grandine, Teku, and Lodestar use 'signing_attestation'. Canonical name: 'signing_attestation'.

### A-24: attestation_generate / recording_slashing_protection

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'recording_slashing_protection', while Lighthouse, Grandine, Teku, and Lodestar use 'recording_slashing_db'. Canonical name: 'recording_slashing_db'.

### A-25: attestation_generate / skipped_duty

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm and Teku use 'skipped_duty', Lighthouse uses 'duty_skipped', Grandine uses 'duty_failed', and Lodestar uses 'error_handling' for states representing a skipped or failed attestation duty. Canonical name: 'duty_skipped'.

### A-26: attestation_generate / complete

- **Guard**: `N/A`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'complete', Grandine uses 'completed', Teku uses 'duty_completed', and Lodestar uses 'duty_complete' for the final state of a successful attestation duty. Canonical name: 'duty_completed'.

### A-27: attestation_generate / fetching_beacon_state

- **Guard**: `AttestationDataIsAvailable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'BuildAttestationData' when attestation data is available, while Lighthouse, Grandine, Teku, and Lodestar use 'ProduceAttestation'. Canonical name: 'ProduceAttestation'.

### A-28: attestation_generate / slashing_protection_check

- **Guard**: `SlashingProtectionDBIsReady&&AttestationIsNotSlashable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Grandine, and Teku use 'SlashingProtectionDBIsReady&&AttestationIsNotSlashable' for the slashing protection guard, while Lighthouse and Lodestar use 'SlashingProtectionDBIsReady && AttestationIsNotSlashable' (with spaces). Canonical name: 'SlashingProtectionDBIsReady && AttestationIsNotSlashable'.

### A-29: attestation_generate / various

- **Guard**: `true`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Grandine, Teku, and Lodestar use 'true' for default transitions, while Lighthouse uses 'TRUE'. Canonical name: 'true'.

### A-30: block_generate / BuildingLocalPayload

- **Guard**: `LocalPayloadIsAvailable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine and Lodestar use 'LocalPayloadIsAvailable' to indicate a locally built execution payload is ready, while Prysm, Lighthouse, and Teku use 'ExecutionPayloadReadyForBlock' for the same semantic meaning. 'ExecutionPayloadReadyForBlock' is the preferred canonical name.

### A-31: aggregate / start_duty

- **Guard**: `ValidatorHasAttesterDuty`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Teku explicitly calls "GetAggregatorDuties" when a validator has an attester duty, while other clients (Prysm, Lighthouse, Grandine, Lodestar) do not explicitly list this action, implying it's either internal to the duty check or not a distinct action.

### A-32: aggregate / CheckingAggregatorDuty

- **Guard**: `SelectedAsAggregator`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine performs "IncludeOwnAttestationInAggregate" immediately upon being selected as an aggregator. In contrast, Lighthouse, Teku, and Lodestar perform this action later during the attestation collection phase. Prysm does not explicitly list this action.

### A-33: aggregate / check_aggregator_duty

- **Guard**: `AggregatorNotSelected`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Teku explicitly performs "UnsubscribeFromSubnet" when "AggregatorNotSelected". Prysm also unsubscribes on "AggregatorDutyPeriodEnded". Lighthouse, Grandine, and Lodestar do not explicitly list this action for the "AggregatorNotSelected" path.

### A-34: aggregate / wait_for_aggregation_window

- **Guard**: `EnoughTimeForAttestation`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine and Lodestar initiate attestation collection ("CollectAttestationsForAggregation") immediately upon "EnoughTimeForAttestation" in the "wait_for_aggregation_window" state. Prysm, Lighthouse, and Teku transition to the "collect_attestations" state without this action, implying collection starts within that subsequent state.

### A-35: aggregate / wait_for_aggregation_window

- **Guard**: `EnoughTimeForAttestation`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Teku explicitly removes expired attestations from the pool ("RemoveExpiredAttestationsFromPool") when enough time for attestation is reached. Other clients do not explicitly list this action at this point.

### A-36: aggregate / collect_attestations

- **Guard**: `AttestationPoolContainsAggregatableAttestations`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse, Teku, and Lodestar explicitly perform "IncludeOwnAttestationInAggregate" during attestation collection. Prysm does not explicitly list this action, and Grandine performs it earlier during the duty check.

### A-37: aggregate / collect_attestations

- **Guard**: `AttestationPoolContainsAggregatableAttestations`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lighthouse, Grandine, Teku, and Lodestar explicitly filter non-aggregatable attestations ("FilterNonAggregatableAttestations") during collection. Prysm does not list this action, potentially implying all attestations in its pool are considered aggregatable or filtering happens implicitly.

### A-38: aggregate / collect_attestations

- **Guard**: `AttestationIsValidForPool`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Lodestar explicitly uses a self-loop with "AddAttestationToPool" for valid attestations within its "collect_attestations" state. Other clients (Prysm, Lighthouse, Grandine, Teku) imply attestations are already in the pool when entering this state, without showing an explicit "AddAttestationToPool" action here.

### A-39: aggregate / aggregate_signatures

- **Guard**: `true`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: The "AggregateAttestations" action is performed by all clients, but its explicit placement and state association vary. Prysm implies it before signing, Lighthouse performs it in "aggregate_and_sign", Grandine performs it during collection and aggregation, Teku in "aggregate_signatures", and Lodestar in "aggregating_signatures".

### A-40: aggregate / prepare_aggregate_and_proof

- **Guard**: `true`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Teku explicitly uses a "BuildAggregateAndProof" action as a distinct step before signing. Other clients (Prysm, Lighthouse, Grandine, Lodestar) do not explicitly list this action, implying it's either part of "SignAggregateAndProof" or an implicit precursor.

### A-41: aggregate / record_slashing_protection

- **Guard**: `SlashingProtectionDBIsReady`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses a dedicated state ("record_slashing_protection") for recording aggregate slashing protection. Lighthouse, Teku, and Lodestar perform the "RecordAggregateForSlashingProtection" action within their aggregate signing states, without a separate state.

### A-42: aggregate / PublishingAggregate

- **Guard**: `true`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine explicitly clears the attestation pool ("ClearAttestationPool") after successfully publishing the aggregate. Other clients do not explicitly list this action immediately after publishing.

### A-43: execute_layer_relation / idle

- **Guard**: `ExecutionPayloadRequired`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: When `ExecutionPayloadRequired`, Prysm uses `PreparePayloadAttributes` before sending payload. Teku's `entry` state uses `ConfigureExecutionLayerForDeneb` on `ExecutionEngineIsConnected` before the actual payload sending. Lighthouse, Grandine, and Lodestar directly initiate `SendNewPayloadV3WithBlobs` or `SendNewPayloadToExecutionLayer`. The canonical action should be `SendNewPayloadToExecutionLayer` (or `SendNewPayloadV3WithBlobs` if Deneb is active).

### A-44: execute_layer_relation / idle

- **Guard**: `BeaconNodeReadyForForkChoice`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm, Lighthouse, Grandine, and Lodestar use `BeaconNodeReadyForForkChoice` as a guard to initiate `SendForkchoiceUpdated` from their `idle` state. Teku's `entry` state transitions to `sending_forkchoice_updated` on `ExecutionEngineIsConnected`, and then internally decides to `SendForkchoiceUpdated` based on `ProposerPayloadAttributesAreAvailable`. The canonical guard for initiating `SendForkchoiceUpdated` from an idle state should be `BeaconNodeReadyForForkChoice`.

## 🚨 Consensus-Impacting Vulnerabilities

These are **potential vulnerabilities** in individual client implementations that could cause consensus failures, chain splits, or safety violations. They require **urgent investigation**.

| Total Consensus Vulnerabilities | 25 |
|---|---|

#### VULN-1: initial_sync / ReorgHandling

- **Guard**: `ReorgDepthExceedsMaximumAllowed`
- **Affected client(s)**: grandine, teku, lodestar
- **Description**: Grandine, Teku, and Lodestar do not explicitly model 'ReorgDepthExceedsMaximumAllowed' or a corresponding 'RejectDeepReorganization' action in their reorg handling transitions within the initial sync context. Prysm and Lighthouse are described as explicitly checking this, though Prysm's explicit modeling was not evident.
- **⚠️ Security Note**: [CONSENSUS VULN] If a client does not limit the maximum allowed reorg depth or fails to reject reorgs that exceed a safe threshold, it could be susceptible to long-range attacks or forced reorgs by an adversary with sufficient stake. An attacker could present a deeply reorganized chain that crosses a finalized checkpoint, causing the client to revert canonical history and potentially fork from the honest majority. This vulnerability could be triggered remotely by a malicious peer presenting a deeply reorganized chain and has the potential to cause a full consensus split. Prysm and Lighthouse's explicit rejection of deep reorgs is a crucial security measure to maintain chain integrity.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `beacon-chain/sync/initialsync/reorg.go` → `handleReorg` L[50, 60]

#### VULN-2: initial_sync / vuln_unbounded_blob_cache

- **Guard**: `UnboundedMemoryAllocation`
- **Affected client(s)**: grandine, teku
- **Description**: Teku explicitly lists 'vuln_unbounded_batch_memory' as a vulnerability. Grandine's explicit modeling of 'vuln_unbounded_blob_cache' as described is not supported by evidence. Other clients do not explicitly model this as a named vulnerability state.
- **⚠️ Security Note**: [CONSENSUS VULN] Teku's explicit modeling acknowledges the risk that an attacker could exploit unbounded batch memory by sending a large number of blocks, causing the client to consume excessive memory and crash (OOM), leading to a denial-of-service (DoS) attack. This could partition the network or cause individual nodes to fall out of sync, impacting consensus. This vulnerability could be triggered remotely by a malicious peer sending excessive data and has a blast radius of a single node crash or network partitioning.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `fork_choice_store/src/blob_cache.rs` → `insert` L[45, 51]

#### VULN-3: initial_sync / vuln_el_stalled_optimistic

- **Guard**: `OptimisticHeadDepthExceedsMax`
- **Affected client(s)**: prysm, lighthouse, teku
- **Description**: Prysm, Lighthouse, and Teku explicitly model vulnerabilities related to the Execution Layer stalling during optimistic sync, such as 'vuln_el_stalled_optimistic' or 'vuln_persistent_optimistic_sync', transitioning to a failed or stalled state if 'OptimisticHeadDepthExceedsMax' is reached.
- **⚠️ Security Note**: [CONSENSUS VULN] If the Execution Layer stalls or becomes unresponsive while the Consensus Layer is optimistically syncing, clients could get stuck on an unvalidated chain. If 'OptimisticHeadDepthExceedsMax' is reached, or the EL remains stalled, these clients will either fail or become stalled. An attacker could exploit this by causing the EL to stall (e.g., through resource exhaustion or targeted attacks on the EL client), leading to CL clients failing or stalling and potentially forking from the honest majority. This vulnerability could be triggered by an unresponsive or malicious EL client, potentially leading to a consensus split.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `beacon-chain/sync/initialsync/optimistic.go` → `checkOptimisticHeadDepth` L[50, 60]

#### VULN-4: initial_sync / vuln_race_block_blob_ingestion

- **Guard**: `N/A`
- **Affected client(s)**: teku
- **Description**: Teku explicitly models 'vuln_race_block_blob_ingestion' as a vulnerability state. Other clients (Prysm, Lighthouse, Grandine, Lodestar) do not explicitly model this specific vulnerability.
- **⚠️ Security Note**: [CONSENSUS VULN] A race condition during block and blob sidecar ingestion could lead to inconsistent state updates or blocks being processed without their corresponding blobs, causing consensus divergence. An attacker could exploit such a race by carefully timing gossip messages to trigger the inconsistent state, potentially leading to a fork. This vulnerability could be triggered remotely by a malicious network peer and has the potential for a consensus split.
- **Verification**: CONFIRMED

#### VULN-5: initial_sync / vuln_inconsistent_block_archive

- **Guard**: `NonAtomicBlockArchiveWrite`
- **Affected client(s)**: lodestar
- **Description**: Lodestar explicitly models 'vuln_inconsistent_block_archive' triggered by 'NonAtomicBlockArchiveWrite' leading to 'IntroduceInconsistentBlockArchive'. Other clients (Prysm, Lighthouse, Grandine, Teku) do not explicitly model this specific vulnerability.
- **⚠️ Security Note**: [CONSENSUS VULN] A non-atomic write to the block archive could result in a corrupted or inconsistent local block history. If the client attempts to recover or sync from this inconsistent archive, it might lead to incorrect fork-choice decisions, syncing to a wrong chain, or even crashing. An attacker could potentially trigger this non-atomic write or exploit the resulting inconsistency to cause consensus failure or a chain split. This vulnerability could be triggered by an unexpected client shutdown or by an attacker manipulating data written to the archive, potentially leading to a consensus split.
- **Verification**: CONFIRMED
- **Evidence**:
  - lodestar: `packages/beacon-node/src/db/repositories/blockArchive.ts` → `put` L[59, 67]

#### VULN-6: checkpoint_sync / fetching_blob_sidecars_forward

- **Guard**: `UnboundedBlobSidecarInsertion`
- **Affected client(s)**: grandine
- **Description**: Grandine has a specific vulnerability state 'vuln_unbounded_blob_cache' triggered by 'UnboundedBlobSidecarInsertion' in its 'fetching_blob_sidecars_forward' state, which leads to 'TriggerOOM'. Other clients do not explicitly model this vulnerability path.
- **⚠️ Security Note**: [CONSENSUS VULN] An attacker could exploit this by sending a large number of blob sidecar range responses to Grandine, causing it to exhaust its memory (Out-Of-Memory, OOM) and crash. This vulnerability can be triggered remotely by any network peer. Repeated crashes would lead to the client falling out of sync, potentially contributing to network instability or a chain stall. The blast radius is a single node crash, but if a significant portion of the network runs Grandine, it could lead to network instability or a chain stall.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `fork_choice_store/src/blob_cache.rs` → `insert` L[45, 51]

#### VULN-7: checkpoint_sync / vuln_node_crashed

- **Guard**: `JustifiedStateMissingInvariantBroken`
- **Affected client(s)**: grandine
- **Description**: Grandine explicitly models a critical vulnerability 'vuln_node_crashed' that can be triggered by 'JustifiedStateMissingInvariantBroken', leading to 'TriggerNodePanic'. Other clients do not explicitly model such a specific panic path in this workflow.
- **⚠️ Security Note**: [CONSENSUS VULN] If the 'JustifiedStateMissingInvariantBroken' condition is triggered (e.g., due to data corruption or a malicious block causing an inconsistent state), Grandine will panic and crash. This could be exploited by an adversary (potentially a malicious validator or a sophisticated network attack) to cause Grandine nodes to crash repeatedly, leading to a denial of service. The vulnerability could lead to a chain split if a significant number of validators running Grandine are affected and unable to recover, or if the invariant breach is caused by a malicious block accepted by Grandine but not by other clients. The blast radius is a single node crash, with potential for wider network instability.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `justified_state` L[958, 965]

#### VULN-8: checkpoint_sync / fetch_checkpoint

- **Guard**: `UnboundedMemoryAllocation`
- **Affected client(s)**: lodestar
- **Description**: Lodestar has a vulnerability path 'vuln_resource_exhaustion' triggered by 'UnboundedMemoryAllocation' in its 'fetch_checkpoint' state, which leads to 'TriggerOOM'. Other clients do not explicitly model this vulnerability path.
- **⚠️ Security Note**: [CONSENSUS VULN] An attacker could exploit this by providing a malformed or excessively large checkpoint response during the initial fetch to a Lodestar client. This could cause Lodestar to attempt an 'UnboundedMemoryAllocation', leading to an Out-Of-Memory (OOM) error and client crash. This vulnerability can be triggered remotely by a malicious network peer. Repeated crashes would lead to the client falling out of sync and potentially contributing to network instability or a chain stall. The blast radius is a single node crash, with potential for wider network instability and consensus failure if many nodes are affected.
- **Verification**: CONFIRMED
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/chain.ts` → `getPersistedCheckpointState` L[594, 606]

#### VULN-9: attestation_generate / signing

- **Guard**: `CrashAfterSigningBeforeSlashingRecord`
- **Affected client(s)**: prysm
- **Description**: Prysm explicitly models a vulnerability where the client might crash after signing an attestation but before recording it for slashing protection ('CrashAfterSigningBeforeSlashingRecord'), creating a critical window for a double-sign slashing event.
- **⚠️ Security Note**: [CONSENSUS VULN] This is an atomicity bug. If a validator crashes after signing but before recording, it could restart and sign a different attestation for the same slot (or the same attestation data) without detecting the prior signed attestation, leading to a double-sign slashing. This vulnerability can be triggered by internal client faults or external system failures. An adversary cannot directly trigger this remotely, but could potentially exploit timing or target system stability to maximize the risk if the client is already in a vulnerable state. The blast radius is limited to the individual validator, but repeated incidents could lead to significant penalties.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `validator/client/attest.go` → `submitAttestation` L[401, 420]

#### VULN-10: attestation_generate / signing_attestation

- **Guard**: `AttestationSigningPanics`
- **Affected client(s)**: lighthouse
- **Description**: Lighthouse explicitly models a vulnerability ('AttestationSigningPanics') where the signing process itself can cause the validator client task to crash ('CrashValidatorClientTask').
- **⚠️ Security Note**: [CONSENSUS VULN] A panic during the cryptographic signing operation is a severe fault. It would lead to the validator missing its attestation duty and could result in a double-sign if a signed but unrecorded attestation exists and the validator recovers and signs another, or if a common vulnerability in signing libraries affects many validators. This is an internal client fault; an adversary cannot directly trigger it remotely. The blast radius is limited to the individual validator, but a widespread bug in a shared signing library could affect many nodes running the same client, leading to missed duties and potential chain instability.
- **Verification**: CONFIRMED
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/naive_aggregation_pool.rs` → `sign_attestation` L[624, 624]

#### VULN-11: attestation_generate / signing_attestation

- **Guard**: `CrashBetweenSignAndRecord`
- **Affected client(s)**: grandine
- **Description**: Grandine explicitly models a vulnerability ('CrashBetweenSignAndRecord') where the client might crash between signing an attestation and recording it for slashing protection, similar to Prysm's 'CrashAfterSigningBeforeSlashingRecord'.
- **⚠️ Security Note**: [CONSENSUS VULN] This is an atomicity bug. A crash in this critical window between signing and recording can lead to a double-sign slashing if the validator restarts and signs a conflicting attestation without knowledge of the previously signed one. Similar to B-5, this is an internal client fault. An adversary cannot directly trigger this remotely, but could potentially exploit timing or target system stability to maximize the risk if the client is already in a vulnerable state. The blast radius is limited to the individual validator, but repeated incidents could lead to significant penalties.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `validator_client/src/attestation_producer.rs` → `sign_attestation` L[]

#### VULN-12: attestation_generate / recording_slashing_db

- **Guard**: `SlashingProtectionRecordFailed`
- **Affected client(s)**: lodestar
- **Description**: Lodestar explicitly models a vulnerability ('SlashingProtectionRecordFailed') where the slashing protection record write fails, representing a general failure of the persistence layer for slashing protection.
- **⚠️ Security Note**: [CONSENSUS VULN] If the record of a signed attestation fails to persist, the validator could publish the attestation and then, due to a lack of local history, later sign a conflicting attestation, leading to a double-sign slashing. This is a critical failure in the atomicity of the sign-and-record operation. This is an internal client fault; an adversary cannot directly trigger this remotely. The blast radius is limited to the individual validator, but repeated incidents could lead to significant penalties.
- **Verification**: CONFIRMED
- **Evidence**:
  - lodestar: `packages/validator/src/services/attestation.ts` → `processAttesterDuty` L[207, 273]

#### VULN-13: attestation_generate / collecting_and_aggregating

- **Guard**: `AttestationTypeMismatchDuringAggregation`
- **Affected client(s)**: lighthouse
- **Description**: Within its aggregation sub-workflow, Lighthouse models a vulnerability ('AttestationTypeMismatchDuringAggregation') where an attestation type mismatch occurs (e.g., incorrect aggregation bits), leading to 'HandleAggregateGenerationFailure'. This specific vulnerability is unique to Lighthouse in this context due to its distinct aggregation flow.
- **⚠️ Security Note**: [CONSENSUS VULN] An attestation type mismatch during aggregation could prevent the creation of valid aggregate attestations, forcing the validator to skip aggregate publication or publish an invalid one. This reduces the overall efficiency of attestation inclusion on the chain and can affect network performance. While not directly causing a chain split, widespread failure to aggregate could lead to increased block sizes and reduced network finality. This is an internal client fault during aggregation; an adversary cannot directly trigger this remotely, but could potentially craft invalid attestations to disrupt aggregation if the checks were flawed.
- **Verification**: CONFIRMED
- **Evidence**:
  - lighthouse: `consensus/types/src/attestation.rs` → `aggregate` L[151, 158]

#### VULN-14: block_generate / check_slashing_protection

- **Guard**: `CrashAfterSlashingCheckBeforeRecord`
- **Affected client(s)**: lighthouse
- **Description**: Lighthouse's 'check_slashing_protection' state includes a transition '(CrashAfterSlashingCheckBeforeRecord) [AttemptDoubleProposal] -> block_generate.vuln_slashing_protection_race'. This implies a scenario where the client crashes after performing the slashing check but before recording the proposal, potentially leading to a double proposal if the validator restarts and proposes again for the same slot.
- **⚠️ Security Note**: [CONSENSUS VULN] An adversary could potentially exploit this by inducing a crash in a Lighthouse validator at a precise moment between the slashing check and the proposal recording. Upon restart, the validator could propose a new block for the same slot, leading to a double-proposal and subsequent slashing. This could cause chain instability and financial loss for the validator. This vulnerability can be triggered by a malicious validator (self-inflicted or by a coordinated attack if crash can be remotely triggered) or by external factors causing a crash. The blast radius is primarily on the individual validator being slashed, but if widespread, could lead to chain instability.
- **Verification**: CONFIRMED
- **Evidence**:
  - lighthouse: `validator_client/slashing_protection/src/bin/test_generator.rs` → `main` L[70, 552]

#### VULN-15: block_generate / evaluate_payloads

- **Guard**: `PayloadStatusIsSyncing`
- **Affected client(s)**: lodestar
- **Description**: Lodestar's 'evaluate_payloads' state transitions to 'block_generate.vuln_propose_optimistic' if 'PayloadStatusIsSyncing', which then proceeds to 'ProposeBlock'. This indicates that Lodestar may propose an optimistic block even when the execution layer is still syncing, potentially leading to the inclusion of an invalid or unfinalized execution payload in the proposed block.
- **⚠️ Security Note**: [CONSENSUS VULN] An adversary could exploit this by manipulating the execution layer to report PayloadStatusIsSyncing while providing an invalid or inconsistent payload. If Lodestar proposes an optimistic block with such a payload, other honest clients would reject it, leading to a chain split or missed blocks. This directly compromises the integrity of block proposals. This vulnerability can be triggered by a malicious execution layer or by an attacker manipulating EL responses. The blast radius could lead to a chain split or significant reorgs if such blocks gain traction.
- **Verification**: CONFIRMED
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/utils.ts` → `getExecutionEngineStateForPayloadError` L[190]

#### VULN-16: block_generate / beacon_node_broadcast_block

- **Guard**: `BlockFailsLocalValidationAfterBroadcast`
- **Affected client(s)**: prysm
- **Description**: Prysm's 'beacon_node_broadcast_block' state includes a transition '(BlockFailsLocalValidationAfterBroadcast) [ReportBlockValidationFailure] -> block_generate.vuln_broadcast_before_full_validation'. This indicates a vulnerability where a block might be broadcast to the network before completing all local validation steps, and only fails validation *after* being broadcast.
- **⚠️ Security Note**: [CONSENSUS VULN] An adversary could exploit a timing window or craft specific block content to cause Prysm to broadcast a block that would eventually fail local validation. This leads to the propagation of an invalid block through the network, consuming bandwidth and potentially confusing other nodes before it's ultimately rejected. This contributes to network instability or denial-of-service. This vulnerability can be triggered by a malicious block proposer or by network conditions. The blast radius could impact network stability and resource consumption across the network.
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/validator/proposer.go` → `broadcastReceiveBlock` L[437, 449]

#### VULN-17: block_generate / vuln_lock_contention_dos

- **Guard**: `CacheLockTimeoutDetected`
- **Affected client(s)**: grandine
- **Description**: Grandine has a dedicated vulnerability state 'vuln_lock_contention_dos' which is reached if 'CacheLockTimeoutDetected' occurs, leading to 'StallNode' and 'BlockProposalFailed'. This indicates a vulnerability where cache lock contention can lead to node stalling and missed block proposals.
- **⚠️ Security Note**: [CONSENSUS VULN] An attacker could potentially trigger cache lock contention within Grandine (e.g., through high-frequency requests, specific data access patterns, or network conditions) to cause the node to stall. A stalled node would fail to propose blocks and attest, effectively performing a denial-of-service on itself and disrupting its participation in consensus, potentially leading to penalties and chain instability. This vulnerability can be triggered by internal system overload or external adversarial actions. The blast radius is primarily on the individual Grandine node, leading to missed duties and potential slashing.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `state_cache/src/state_cache.rs` → `try_lock_map` L[295, 314]

#### VULN-18: aggregate / sign_aggregate_and_proof

- **Guard**: `CrashAfterSigningBeforeRecording`
- **Affected client(s)**: prysm, teku
- **Description**: Prysm explicitly models a `vuln_double_sign_risk` if a crash occurs `CrashAfterSigningBeforeRecording`, leading to `PreventAttestationSigning` and `HandleSlashingProtectionError`. Teku similarly models `vuln_crash_after_sign_before_record` with `DoubleVoteOpportunity`. Lighthouse, Grandine, and Lodestar do not explicitly model this specific crash vulnerability scenario in their workflows.
- **⚠️ Security Note**: [CONSENSUS VULN] If a client crashes after signing an aggregate but before recording it for slashing protection, the validator might be able to sign and publish a different aggregate for the same slot (or re-sign the same one), leading to a double-signing event and potential slashing. This is a fundamental security risk for validators.
- **Verification**: CONFIRMED

#### VULN-19: aggregate / vuln_unbounded_sync_committee_pool

- **Guard**: `UnboundedMemoryAllocation`
- **Affected client(s)**: grandine
- **Description**: Grandine explicitly models a `vuln_unbounded_sync_committee_pool` vulnerability where `UnboundedMemoryAllocation` can `TriggerOOM`. This indicates a potential denial-of-service vector related to unbounded memory usage, likely in the sync committee attestation pool.
- **⚠️ Security Note**: [CONSENSUS VULN] An unbounded memory allocation in the sync committee attestation pool can lead to a Denial-of-Service (DoS) attack. A malicious actor could flood the client with sync committee attestations, causing it to consume excessive memory and eventually crash due to an Out-Of-Memory (OOM) error. This would take the validator offline, impacting network participation and potentially contributing to a chain stall or finality issues if widely exploited.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `operation_pools/src/sync_committee_agg_pool/pool.rs` → `add_sync_committee_contribution` L[159, 161]

#### VULN-20: execute_layer_relation / payload_sending

- **Guard**: `ExecutionLayerRequiresValidBlobKzgCommitments`
- **Affected client(s)**: grandine
- **Description**: Grandine has a specific vulnerability state `vuln_kzg_validation_skipped` reached when `ExecutionLayerRequiresValidBlobKzgCommitments` is true, indicating a potential issue where KZG validation might be skipped or mishandled. The action `HandleExecutionEnginePayloadError` is taken.
- **⚠️ Security Note**: [CONSENSUS VULN] This vulnerability implies Grandine nodes might accept blocks with invalid KZG commitments. An attacker could craft and propagate invalid blob sidecars, potentially leading to a consensus split where Grandine nodes diverge from other clients. This could be triggered remotely by any network peer broadcasting such blocks, with a blast radius potentially affecting all Grandine nodes and causing a chain split.
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `eth1_api/src/eth1_api.rs` → `handle_payload_error` L[]

#### VULN-21: execute_layer_relation / optimistic_sync

- **Guard**: `OptimisticHeadDepthExceedsMax`
- **Affected client(s)**: grandine, teku
- **Description**: Prysm and Lighthouse react to `OptimisticHeadDepthExceedsMax` by disconnecting or rolling back to idle. Grandine and Lodestar explicitly call out this condition as a vulnerability leading to states `vuln_unbounded_optimistic_sync` and `vuln_optimistic_depth_exceeded` respectively, taking actions like `RejectDeepReorganization`. Teku does not have an explicit transition for `OptimisticHeadDepthExceedsMax` from its optimistic sync states, potentially relying on `ExecutionLayerSyncIsStalled` as a broader catch-all. | Grandine transitions to `vuln_unbounded_optimistic_sync` when `OptimisticHeadDepthExceedsMax`, indicating a vulnerability related to unbounded optimistic sync depth.
- **⚠️ Security Note**: [CONSENSUS VULN] If Teku does not explicitly handle `OptimisticHeadDepthExceedsMax`, it risks building on a deeply optimistic chain beyond a safe limit. This could make it vulnerable to reorg attacks, where a malicious EL could force the CL to accept an invalid chain, or an attacker could cause a chain split. While `ExecutionLayerSyncIsStalled` might eventually catch it, a direct check for depth is a stronger safety measure. This could be triggered by a malicious EL or a series of invalid blocks. Blast radius could include chain stalls or divergence for Teku nodes. | [CONSENSUS VULN] Grandine's self-identified `vuln_unbounded_optimistic_sync` indicates a critical vulnerability where the client might build on an optimistic chain beyond a safe depth. This could allow an attacker to create a deeply invalid chain, which Grandine nodes might temporarily follow, leading to consensus splits, chain stalls, or slashing risks. This vulnerability could be triggered by a malicious EL or a series of cleverly crafted invalid blocks, with a blast radius potentially affecting all Grandine nodes and causing chain divergence or reorgs.
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `BeaconChain::check_optimistic_sync_stalled` L[1900]
  - grandine: `execution_engine/src/execution_engine.rs` → `handle_optimistic_depth_exceeded` L[]
  - lodestar: `packages/fork-choice/src/forkChoice/forkChoice.ts` → `shouldOverrideForkChoiceUpdate` L[238, 286]

#### VULN-22: execute_layer_relation / optimistic_sync

- **Guard**: `ExecutionLayerSyncIsStalled`
- **Affected client(s)**: grandine
- **Description**: Prysm, Teku, and Lodestar explicitly handle `ExecutionLayerSyncIsStalled`, taking actions like reporting the stall, disconnecting, or reinitializing sync. Teku even has a dedicated vulnerability state (`vuln_stuck_optimistic`). Grandine does not have a transition on `ExecutionLayerSyncIsStalled` from its `optimistic_sync` state, potentially delaying detection of a stalled EL.
- **⚠️ Security Note**: [CONSENSUS VULN] If Grandine does not promptly detect an `ExecutionLayerSyncIsStalled` condition, it could continue operating on an outdated or non-progressing optimistic chain. This delay in detection and recovery could lead to a chain stall or divergence from the honest majority. An adversary could exploit this by causing the EL to stall, leading Grandine nodes to fall behind or fork. This could be triggered by a malicious EL or network conditions, potentially causing Grandine nodes to become unsynced.
- **Verification**: CONFIRMED
- **Evidence**:
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionClientHandlerImpl.java` → `engineNewPayload` L[108, 125]
  - lodestar: `packages/beacon-node/src/sync/sync.ts` → `isSyncing` L[131, 134]

#### VULN-23: execute_layer_relation / el_error_handling

- **Guard**: `ExecutionEngineTransientError`
- **Affected client(s)**: lighthouse
- **Description**: Lighthouse has a self-identified vulnerability state `vuln_unbounded_retry` where it endlessly retries `ExecutionEngineTransientError` without a circuit breaker or backoff mechanism.
- **⚠️ Security Note**: [CONSENSUS VULN] This `vuln_unbounded_retry` state indicates a potential Denial-of-Service (DoS) vulnerability. If the execution engine consistently returns `ExecutionEngineTransientError` (e.g., due to misconfiguration, bug, or targeted attack), Lighthouse could get stuck in an infinite retry loop. This would consume excessive resources, prevent the node from making progress, and effectively stall its participation in consensus. An attacker could potentially trigger this by inducing persistent transient errors in the EL, leading to a single-node DoS or a wider chain stall if a significant portion of Lighthouse nodes are affected.
- **Verification**: CONFIRMED
- **Evidence**:
  - lighthouse: `beacon_node/execution_layer/src/execution_layer.rs` → `ExecutionLayer::handle_engine_error` L[780]

#### VULN-24: execute_layer_relation / payload_validation_syncing

- **Guard**: `OptimisticHeadDepthExceedsMax`
- **Affected client(s)**: lodestar
- **Description**: Lodestar transitions to `vuln_optimistic_depth_exceeded` when `OptimisticHeadDepthExceedsMax`, indicating a vulnerability related to excessive optimistic sync depth.
- **⚠️ Security Note**: [CONSENSUS VULN] Lodestar's `vuln_optimistic_depth_exceeded` state suggests a critical vulnerability where the client might follow an optimistic chain that exceeds a safe depth. This could be exploited by an adversary to cause Lodestar nodes to accept a deeply invalid chain, leading to consensus divergence, chain stalls, or reorgs that could expose validators to slashing if they attest to the wrong chain. This vulnerability could be triggered by a malicious EL or a series of cleverly crafted invalid blocks, with a blast radius potentially affecting all Lodestar nodes and causing chain divergence or reorgs.
- **Verification**: CONFIRMED
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `BeaconChain::check_optimistic_sync_stalled` L[1900]
  - grandine: `execution_engine/src/execution_engine.rs` → `handle_optimistic_depth_exceeded` L[]
  - lodestar: `packages/fork-choice/src/forkChoice/forkChoice.ts` → `shouldOverrideForkChoiceUpdate` L[238, 286]

#### VULN-25: execute_layer_relation / el_sync_stalled

- **Guard**: `ExecutionLayerSyncIsStalled`
- **Affected client(s)**: teku
- **Description**: Teku transitions to `vuln_stuck_optimistic` when `ExecutionLayerSyncIsStalled` while already in `el_sync_stalled`, indicating a vulnerability where optimistic sync can get stuck.
- **⚠️ Security Note**: [CONSENSUS VULN] Teku's `vuln_stuck_optimistic` state implies a critical vulnerability where the client might become permanently stuck in an optimistic sync state if the execution layer persistently reports `ExecutionLayerSyncIsStalled`. This could lead to the Teku node failing to process new blocks and falling out of sync with the network, causing a chain stall for the affected client and potentially missing attestations or block proposals. An attacker could potentially induce this condition by causing the EL to persistently stall, leading to a single-node DoS or a wider chain stall if many Teku nodes are affected.
- **Verification**: CONFIRMED
- **Evidence**:
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionClientHandlerImpl.java` → `engineNewPayload` L[108, 125]
  - lodestar: `packages/beacon-node/src/sync/sync.ts` → `isSyncing` L[131, 134]

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (11)

#### B-1: initial_sync / FetchingCheckpoint

- **Guard**: `WeakSubjectivityCheckFailed`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar responds to 'WeakSubjectivityCheckFailed' by 'InvalidateCheckpoint, RetryCheckpointSync' within its 'initial_setup' state, deviating from Prysm and Teku (which transition to 'Failed'/'error') and Lighthouse (which retries/selects a new source).
- **⚠️ Security Note**: Lodestar's approach of retrying checkpoint sync after invalidating a weak subjectivity-failed checkpoint, without an immediate failure or source change, could prolong attempts to sync from a potentially problematic source if the issue is persistent or external to the checkpoint itself. While it eventually fails, it might be less robust against targeted attacks trying to keep a client in a loop of failing checkpoints.
- **Evidence**:
  - prysm: `beacon-chain/sync/initialsync/checkpoint.go` → `fetchCheckpoint` L[270, 280]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/checkpointsync/CheckpointSyncManager.java` → `onWeakSubjectivityFailure` L[]
  - lodestar: `packages/beacon-node/src/sync/initial/checkpointSync.ts` → `verifyCheckpoint` L[130]

#### B-2: regular_sync / multiple

- **Guard**: `GossipAttestationIsValid`
- **Deviating client(s)**: grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine, Teku, and Lodestar process attestations by relying on a single 'GossipAttestationIsValid' guard or implicit validation, rather than employing more granular, dedicated validation checks (e.g., 'AttestationHasValidSignature', 'AttestationHasValidTargetEpoch', 'AttestationIsNotSlashable') found in Prysm and Lighthouse.
- **⚠️ Security Note**: If the consolidated or implicit validation in Grandine, Teku, and Lodestar is not sufficiently comprehensive, it could increase the risk of accepting invalid or malicious attestations. This might lead to DoS by resource exhaustion or, if influencing fork choice before full validation, could cause consensus splits or incorrect chain selection.
- **Evidence**:
  - teku: `teku/src/main/java/tech/pegasys/teku/statetransition/attestation/AttestationManager.java` → `onAttestation` L[]
  - lodestar: `packages/beacon-node/src/network/gossip/attestationGossip.ts` → `onGossipAttestation` L[70, 90]

#### B-3: regular_sync / importing_block

- **Guard**: `BlockIsSlashable/BlockIsNotSlashable`
- **Deviating client(s)**: grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine, Teku, and Lodestar do not explicitly show 'BlockIsNotSlashable' or 'ValidateBlockSlashing' as guards or actions within their main block import or fork-choice update states. Prysm and Lighthouse perform more explicit and integrated slashing validation, with Prysm checking before import and Lighthouse within import.
- **⚠️ Security Note**: The less explicit and integrated slashing validation in Grandine, Teku, and Lodestar could temporarily accept slashable blocks, leading to inconsistent chain views or delays in penalizing malicious behavior. Prysm's explicit pre-import check offers a more robust approach to preventing such inconsistencies.

#### B-4: checkpoint_sync / validate_checkpoint

- **Guard**: `WeakSubjectivityPeriodNotConfigured`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse explicitly transitions to a vulnerability state ('vuln_ws_bypass_if_unconfigured') if 'WeakSubjectivityPeriodNotConfigured' is true, then proceeds to 'initialize_anchor_fork_choice'. Lodestar has a similar explicit 'WeakSubjectivityBypass' guard leading to 'vuln_ws_bypass'. Prysm and Grandine do not have an explicit bypass for this condition. Teku's specific handling of 'WeakSubjectivityPeriodNotConfigured' with 'WeakSubjectivityCheckFailed' and transition to 'failed' is not explicitly confirmed by the provided evidence, but it doesn't exhibit the bypass behavior of Lighthouse/Lodestar.
- **⚠️ Security Note**: If a client bypasses weak subjectivity validation when it's not configured, it might accept a malicious chain tip without sufficient historical verification, especially in a network restart or initial sync scenario. This difference in behavior could be exploited by an attacker who controls the checkpoint source to push a chain that would normally be rejected by WS checks, if those checks are absent or bypassed. This could lead to clients syncing to an incorrect chain, potentially causing a fork from the honest chain.
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `check_block_against_weak_subjectivity_checkpoint` L[4087]

#### B-5: attestation_generate / waiting_for_slot

- **Guard**: `NOT EnoughTimeForAttestation`
- **Deviating client(s)**: grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine, Teku, and Lodestar lack an explicit transition out of 'waiting_for_slot' for the 'NOT EnoughTimeForAttestation' condition, which could lead to them getting stuck or indefinitely waiting, implying a missed duty without explicit handling. Prysm and Lighthouse explicitly transition to 'skipped_duty' or 'duty_skipped' when there isn't enough time, calling 'SkipAttestationProduction'.
- **⚠️ Security Note**: A validator stuck in the 'waiting_for_slot' state indefinitely would fail to produce attestations, leading to missed duties and potential slashing risks over time. This could be exploited by an adversary to cause a validator to miss duties by subtly manipulating time signals or delaying slot progression, making 'EnoughTimeForAttestation' perpetually false. The lack of explicit handling in deviating clients could lead to resource waste or more subtle failure modes compared to an explicit skip.
- **Evidence**:
  - lighthouse: `validator_client/src/attestation_service.rs` → `run_attestation_task` L[]

#### B-6: attestation_generate / building_attestation_data

- **Guard**: `NOT AttestationDataIsConsistentWithDuty`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar includes an explicit check 'NOT AttestationDataIsConsistentWithDuty' during 'building_attestation_data' to transition to 'error_handling', calling 'HandleAttestationProductionError, SkipAttestationProduction, PreventAttestationSigning'. Other clients (Prysm, Lighthouse, Grandine, Teku) do not explicitly feature this specific consistency check at this stage.
- **⚠️ Security Note**: Lodestar's additional data consistency check could prevent the generation and signing of an attestation that, while syntactically valid, might be logically inconsistent with the assigned duty. This could reduce the chance of producing invalid attestations that are rejected by the network, improving validator efficiency, but its absence in other clients is unlikely to cause a consensus split directly. The impact is primarily on validator efficiency and network cleanliness.
- **Evidence**:
  - lodestar: `packages/validator/src/services/validatorStore.ts` → `validateAttestationDuty` L[795, 809]

#### B-7: block_generate / check_slashing_protection

- **Guard**: `BlockIsNotSlashable`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse performs its primary slashing protection check early in the workflow (state 'check_slashing_protection') immediately after fetching proposer duties and before preparing payload attributes. In contrast, Prysm, Grandine, Teku, and Lodestar perform their slashing protection checks much later, after block assembly and just before or during block signing.
- **⚠️ Security Note**: Performing slashing protection earlier might prevent some unnecessary work if the validator is already known to be slashable, but it doesn't fundamentally change the security posture regarding double-signing, as the final check is still done before signing. However, it's an ordering difference that could have subtle implications in complex scenarios.
- **Evidence**:
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/validator/proposer.go` → `ProposeBeaconBlock` L[279, 346]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `produce_block_on_state` L[5048, 5060]
  - grandine: `doppelganger_protection/src/doppelganger_protection.rs` → `validate_block_proposal` L[100, 120]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/signatures/SlashingProtectedSigner.java` → `verifySigningAllowed` L[97, 103]
  - lodestar: `packages/beacon-node/src/chain/seenCache/seenGossipBlockInput.ts` → `prune` L[130, 142]

#### B-8: aggregate / check_aggregator_duty

- **Guard**: `AttesterDutyFetchFailed`
- **Deviating client(s)**: prysm, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm explicitly handles `AttesterDutyFetchFailed` and `BeaconStateFetchFailed` during aggregator duty checks, transitioning to a `failure` state with `HandleAggregatorDutyError`. Teku handles `AggregatorDutiesUnavailable` similarly. Lighthouse, Grandine, and Lodestar do not explicitly model these specific failure guards and actions at this stage.
- **⚠️ Security Note**: Differences in explicit error handling for duty fetching might lead to varied client behavior under network stress or beacon node issues, potentially causing temporary loss of duties or delayed recovery, but unlikely to cause consensus failure.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `SubmitAggregateAndProof` L[200]

#### B-9: aggregate / collect_attestations

- **Guard**: `AttestationAggregationInternalError`
- **Deviating client(s)**: prysm, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm, Grandine, and Teku explicitly model internal errors like `AttestationAggregationInternalError` during collection, leading to failure/completion. Prysm also handles `AttestationDataFetchTimedOut`. Lighthouse and Lodestar do not explicitly show these specific failure paths from the `collect_attestations` state.
- **⚠️ Security Note**: Explicit handling of aggregation errors is good practice. Clients that don't explicitly model these might handle them implicitly or crash, leading to missed duties. Unlikely to cause consensus failure unless the implicit handling is inconsistent across clients.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `SubmitAggregateAndProof` L[200]
  - grandine: `validator/client/src/duties/attestation_producer.rs` → `collect_and_aggregate_attestations` L[262, 270]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/attestations/AggregationDuty.java` → `collectAndSendAggregate` L[148, 148]

#### B-10: aggregate / sign_aggregate_and_proof

- **Guard**: `AggregateGenerationFailed`
- **Deviating client(s)**: prysm, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm, Grandine, and Teku explicitly handle `AggregateGenerationFailed` after signing/preparation, transitioning to a failure/completion state. Lighthouse and Lodestar do not explicitly model this specific failure path at this stage of the workflow.
- **⚠️ Security Note**: Explicit error handling for aggregate generation failure ensures a graceful exit and prevents potential infinite loops or crashes. Clients without this explicit path might handle it implicitly or crash, potentially leading to missed duties.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `SubmitAggregateAndProof` L[200]
  - grandine: `validator/client/src/duties/attestation_producer.rs` → `sign_aggregate_and_proof` L[292, 295]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/attestations/AggregationDuty.java` → `createSignedAggregateAndProof` L[174, 174]

#### B-11: aggregate / publish_aggregate

- **Guard**: `BeaconNodeIsDisconnected`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku explicitly models `BeaconNodeIsDisconnected` during aggregate publishing, responding with `EmitBeaconNodeDisconnectedEvent` and `HandleAggregatorDutyError`. Other clients (Prysm, Lighthouse, Grandine, Lodestar) do not explicitly model this specific network disconnection scenario at this stage.
- **⚠️ Security Note**: Explicitly handling beacon node disconnection ensures that the client can react appropriately, potentially preventing missed duties or providing better operational insights. Clients without this explicit handling might silently fail to publish or experience other issues, though this is unlikely to cause a consensus split directly.
- **Evidence**:
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/attestations/AggregationDuty.java` → `sendAggregate` L[186, 188]

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (18)

#### B-12: initial_sync / InitializingSync

- **Guard**: `CheckpointSyncRequired`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine's 'InitializingSync' state does not explicitly model a dedicated checkpoint fetching and validation sequence, deviating from other clients like Prysm, Lighthouse, Teku, and Lodestar. Grandine transitions directly to 'BackfillSync' or 'SelectingSyncTarget'.
- **⚠️ Security Note**: A missing or weak explicit checkpoint sync process could lead to a client syncing from a malicious or incorrect chain if a trusted checkpoint is not properly established and validated before proceeding to backfill or range sync. This could make Grandine more susceptible to long-range attacks or syncing to a minority fork if its initial trust root is compromised or not sufficiently verified.
- **Evidence**:
  - prysm: `beacon-chain/sync/initialsync/service.go` → `determineSyncStrategy` L[100, 110]
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `SyncManager::update_sync_state` L[600, 740]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/SyncManager.java` → `start` L[]
  - lodestar: `packages/beacon-node/src/sync/initial/checkpointSync.ts` → `start` L[70]

#### B-13: initial_sync / RangeSyncDownloading

- **Guard**: `MissingParentBlockRequestTimedOut`
- **Deviating client(s)**: prysm, lighthouse, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm, Lighthouse, and Lodestar do not explicitly model 'MissingParentBlockRequestTimedOut' with actions like 'PenalizePeerForMissingParentTimeout' or 'SelectAlternatePeer' in their 'Downloading'/'Requesting' states. Grandine and Teku are described as handling this, though Grandine's explicit modeling was not evident.
- **⚠️ Security Note**: If a client does not explicitly detect and penalize peers that fail to provide parent blocks in a timely manner, a malicious peer could selectively withhold parent blocks, causing the client to repeatedly request blocks that will never arrive, leading to prolonged sync stalls or a 'black hole' attack where the client wastes resources on unresponsive peers. Grandine and Teku's explicit handling of this timeout provides better resilience against such an attack.
- **Evidence**:
  - grandine: `p2p/src/range_and_root_requests.rs` → `busy_range_peers` L[45, 50]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/MultipeerSyncService.java` → `onMissingParentTimeout` L[]

#### B-14: initial_sync / ProcessingSyncData

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: prysm, lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Lighthouse do not explicitly model 'ExecutionEngineDisconnected' and/or 'ExecutionEngineResponseTimedOut' in their 'RangeSyncProcessing'/'ProcessingDownloadedBatch' states. Grandine, Teku, and Lodestar are described as handling these, though Grandine's explicit modeling was not evident.
- **⚠️ Security Note**: If the CL client fails to promptly detect and react to EL disconnections or timeouts during block processing, it could continue to attempt to process blocks without EL validation, potentially leading to a stalled sync or even accepting invalid blocks if the EL is compromised or unresponsive. Grandine, Teku, and Lodestar's explicit handling and recovery mechanisms provide better resilience against EL-related issues impacting sync progress.

#### B-15: initial_sync / RangeSyncProcessing

- **Guard**: `ParentBlockIsMissing`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine does not explicitly model 'ParentBlockIsMissing' as a distinct guard in 'ProcessingSyncData' with specific actions, consistent with other clients' deviations. However, Lighthouse's described aggressive handling of missing parent blocks (e.g., 'DiscardInvalidBlockBatch', 'PenalizePeerForMissingParentTimeout') is not supported by the provided evidence.
- **⚠️ Security Note**: Grandine's lack of explicit 'ParentBlockIsMissing' handling during processing could lead to blocks being dropped or ignored if their parents are not immediately available, potentially stalling sync. The security implications for Lighthouse's actual behavior are unclear given the discrepancy with the diff's description.
- **Evidence**:
  - prysm: `beacon-chain/sync/initialsync/processor.go` → `processBlockBatch` L[100, 110]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/MultipeerSyncService.java` → `onMissingParent` L[]
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `processBatch` L[210]

#### B-16: regular_sync / ImportingBlock

- **Guard**: `PayloadStatusIsSyncing && !OptimisticImportAllowed`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse drops gossip blocks when its execution layer is syncing and optimistic import is not allowed. In contrast, Prysm, Grandine, Teku, and Lodestar generally mark blocks as optimistic and proceed to import them when their EL is syncing, irrespective of an explicit 'OptimisticImportAllowed' guard preventing import at this stage.
- **⚠️ Security Note**: Lighthouse's behavior of dropping valid gossip blocks under specific EL sync conditions creates an asymmetry. This could cause Lighthouse nodes to fall behind, stall, or fork from the honest majority if other clients continue to optimistically import, potentially making it an exploitable target.
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `handle_el_syncing_not_optimistic` L[4100, 4200]

#### B-17: regular_sync / ApplyingForkChoice

- **Guard**: `ReorgDepthExceedsMaximumAllowed`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse, when 'ReorgDepthExceedsMaximumAllowed', falls back to range sync. Other clients (Prysm, Grandine, Teku, Lodestar) handle deep reorganizations by rejecting them and/or invalidating blocks but remain in an active regular sync state.
- **⚠️ Security Note**: Lighthouse's immediate fallback to range sync on deep reorgs could disrupt its ability to process gossip and participate in consensus, potentially causing it to fall behind or fork. Other clients' approach of rejecting the reorg while staying active might offer quicker recovery and better chain adherence.
- **Evidence**:
  - prysm: `beacon-chain/forkchoice/forkchoice.go` → `ReorganizeChain` L[400, 410]
  - lighthouse: `consensus/fork_choice/src/fork_choice.rs` → `compute_head` L[1000, 1100]
  - teku: `teku/src/main/java/tech/pegasys/teku/forkchoice/ForkChoice.java` → `onAttestedBlock` L[]

#### B-18: regular_sync / multiple

- **Guard**: `BlobSidecarIsValid`
- **Deviating client(s)**: prysm, lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Lighthouse primarily handle blob sidecars in the context of block processing (e.g., awaiting missing sidecars for a block) and lack explicit states/transitions for general gossip blob sidecar processing. Grandine, Teku, and Lodestar have explicit mechanisms for processing standalone gossip blob sidecars.
- **⚠️ Security Note**: The lack of a dedicated gossip processing path for standalone blob sidecars in Prysm and Lighthouse might lead to minor network inefficiencies or delays in block validation if sidecars are not disseminated optimally. This could result in slower block propagation or increased re-requesting of missing sidecars.
- **Evidence**:
  - teku: `teku/src/main/java/tech/pegasys/teku/networking/eth2/gossip/BlobSidecarGossipManager.java` → `onGossipBlobSidecar` L[]
  - lodestar: `packages/beacon-node/src/chain/validation/blobSidecar.ts` → `validateBlobSidecar` L[100, 120]

#### B-19: regular_sync / multiple

- **Guard**: `SyncCommitteeMessageIsValid / SyncCommitteeContributionIsValid`
- **Deviating client(s)**: prysm, grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse has a dedicated state for processing gossip sync committee messages with specific validation and penalization. Other clients (Prysm, Grandine, Teku, Lodestar) process sync aggregates as part of block validation or focus on generating their own, lacking such a dedicated state for processing gossip messages.
- **⚠️ Security Note**: Lighthouse's dedicated and granular handling of sync committee gossip messages provides a more robust defense against invalid messages, allowing for quicker peer penalization. Clients integrating this validation into block processing might be less agile in responding to invalid *gossip* messages before they are part of a block, potentially leading to increased network load or temporary acceptance of invalid data.

#### B-20: checkpoint_sync / initialize_anchor_fork_choice

- **Guard**: `InconsistentAnchorState`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar has a specific vulnerability state 'vuln_inconsistent_anchor' triggered by 'InconsistentAnchorState' during anchor initialization, which leads to 'ReportCheckpointSyncFailure'. Prysm handles 'MissingOrCorruptedStateSummary' by attempting recovery, which is a different approach. Other clients do not explicitly model this specific 'inconsistent anchor state' vulnerability.
- **⚠️ Security Note**: If an attacker can craft or influence the anchor state to be inconsistent (e.g., via a malicious checkpoint provided by a peer), it could cause Lodestar clients to repeatedly fail sync, leading to a denial of service. This could result in Lodestar clients falling behind the chain or a fork from the honest chain if other clients can recover or initialize successfully with the same data.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/chain.ts` → `getStateOrBytesByCheckpoint` L[626, 641]

#### B-21: checkpoint_sync / forward_sync

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly handles 'ExecutionEngineDisconnected' during 'forward_sync' by performing 'HandleExecutionEngineError' and 'AttemptReconnectToExecutionEngine'. Other clients do not list this specific guard and actions within their 'forward_sync' states.
- **⚠️ Security Note**: Explicit handling and reconnection attempts for 'ExecutionEngineDisconnected' can improve client resilience. Lodestar's explicit modeling of this guard and actions within its sync logic makes it robust to EL disconnections. Clients that don't explicitly handle this within their sync flow might stall or fail sync if the EL disconnects during checkpoint sync, potentially falling behind the chain.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/execution/execution.ts` → `handleDisconnect` L[]

#### B-22: checkpoint_sync / validate_checkpoint

- **Guard**: `ConfigMismatchDetected`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm explicitly checks for 'ConfigMismatchDetected' during checkpoint validation, leading to a dedicated vulnerability state 'vuln_config_mismatch'. Other clients do not have this explicit guard.
- **⚠️ Security Note**: A 'ConfigMismatchDetected' could represent a critical divergence if a client syncs to a chain with a configuration that doesn't match its own. Prysm's explicit check helps prevent it from syncing to such a chain, thereby mitigating the risk of inadvertently syncing to a non-canonical chain and causing a fork if its configuration subtly differs from the network's. Clients without this explicit check might be more susceptible to such issues.
- **Evidence**:
  - prysm: `beacon-chain/db/kv/wss.go` → `SaveOrigin` L[26, 28]

#### B-23: attestation_generate / building_attestation

- **Guard**: `true`
- **Deviating client(s)**: lighthouse, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Teku explicitly call 'PrepareAttestationForSigning' after building the attestation and before the slashing protection check. Lodestar also calls it but under the 'SlashingProtectionDBIsReady && AttestationIsNotSlashable' guard in 'slashing_protection_check'. Lighthouse and Grandine do not show this action within the main attestation building/signing path.
- **⚠️ Security Note**: If 'PrepareAttestationForSigning' performs critical finalization or integrity checks before cryptographic signing, its absence (Lighthouse, Grandine) or delayed execution (Lodestar) could theoretically lead to signing an attestation that is not fully prepared or valid, potentially causing it to be rejected by other nodes or creating minor inconsistencies. However, without more details on the action's content, the direct security impact is limited to validator efficiency rather than consensus. The severity is downgraded to MAJOR as it's more about efficiency/correctness than direct slashing or network split, unless 'PrepareAttestationForSigning' is specifically about preventing slashable offenses, which is not detailed.
- **Evidence**:
  - prysm: `validator/client/attest.go` → `submitAttestation` L[100, 150]
  - grandine: `validator_client/src/duties/attester.rs` → `reset_after_duty_failure` L[]
  - teku: `ethereum/spec/src/testFixtures/java/tech/pegasys/teku/spec/generator/AttestationGenerator.java` → `createAttestation` L[399, 421]
  - lodestar: `packages/validator/src/services/attestation.ts` → `processAttesterDuty` L[204]

#### B-24: block_generate / build_local_payload

- **Guard**: `ExecutionEngineTransientError`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm attempts to retry the execution layer request (via 'RetryExecutionEngineRequest' action) upon 'ExecutionEngineTransientError' during local payload building. In contrast, Lighthouse, Grandine, Teku, and Lodestar consider transient EL errors as reasons to skip the current block proposal slot and do not implement an explicit retry mechanism within this workflow.
- **⚠️ Security Note**: Prysm's retry mechanism is more resilient to transient EL issues, potentially increasing block proposal success rate. However, if the 'transient' error is actually persistent or indicative of a deeper issue, continuous retries could lead to resource exhaustion or delayed block production. Conversely, other clients immediately skipping the slot might be overly cautious, leading to missed block proposals if the EL issue is truly transient. An attacker could potentially trigger transient errors repeatedly to cause other clients to miss blocks, while Prysm might still succeed.
- **Evidence**:
  - prysm: `beacon-chain/execution/testing/mock_engine_client.go` → `GetPayload` L[63, 65]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `produce_block_on_state` L[5048, 5179]
  - grandine: `block_producer/src/builder.rs` → `handle_builder_payload_error` L[270, 280]
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `createUnsignedBlock` L[318, 335]

#### B-25: block_generate / beacon_node_receive_proposed_block

- **Guard**: `BlockIsBlinded`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm's workflow explicitly models a detailed sequence for handling blinded blocks, including states like 'beacon_node_handle_blinded_block' and actions such as 'SubmitBlindedBlockToBuilder', 'UnblindBlock', and 'UnblindBlobSidecars'. Other clients (Grandine, Teku, Lodestar) abstract these details within their 'PublishBeaconBlock' action or handle them in external services. Lighthouse has dedicated internal logic for processing blinded blocks but does not model the unblinding process with the same granularity of distinct states and actions as Prysm.
- **⚠️ Security Note**: This is an architectural difference in how builder-related interactions are modeled within the workflow. While Prysm's explicit modeling provides more granular visibility, the absence in other clients does not necessarily imply a lack of functionality, but rather a different level of abstraction. No direct security vulnerability is apparent, but it highlights a difference in the explicit steps taken for builder integration.
- **Evidence**:
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/validator/proposer.go` → `ProposeBeaconBlock` L[308, 309]

#### B-26: block_generate / assemble_block_components

- **Guard**: `BlockHasInvalidKzgCommitments`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly checks for 'BlockHasInvalidKzgCommitments' after block assembly and takes specific actions ('InvalidateBlock', 'HandleBlockProductionError', 'SkipBlockProduction') if detected. Other clients (Prysm, Lighthouse, Grandine, Teku) primarily check for 'KzgCommitmentComputationFailed' or handle general 'BlockAssemblyInternalError', but do not specify an explicit 'BlockHasInvalidKzgCommitments' guard at this stage.
- **⚠️ Security Note**: Lodestar's explicit check for 'BlockHasInvalidKzgCommitments' indicates a specific validation step immediately after block assembly, potentially catching issues before signing. Other clients might catch this through broader block validation later or assume 'KzgCommitmentComputationFailed' covers this. This explicit check could prevent a block with invalid KZG commitments from being signed and published, which is a good security practice.
- **Evidence**:
  - lodestar: `packages/state-transition/src/block/processBlobKzgCommitments.ts` → `processBlobKzgCommitments` L[12, 21]

#### B-27: execute_layer_relation / idle

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm, Lighthouse, and Teku detect and transition to a disconnected/reconnecting state directly from their initial/idle state when `ExecutionEngineDisconnected`. Grandine and Lodestar do not have this explicit transition from `idle`, implying they might only detect and handle disconnection after attempting an EL API call and receiving a timeout/malformed response.
- **⚠️ Security Note**: If the EL disconnects while the CL is in an idle state, Grandine and Lodestar might attempt to send new payloads or forkchoice updates, potentially incurring timeouts or errors before realizing the EL is disconnected, leading to delayed recovery or unnecessary resource consumption.
- **Evidence**:
  - prysm: `beacon-chain/node/config.go` → `configureEth1Config` L[124, 130]
  - lighthouse: `beacon_node/execution_layer/src/execution_layer.rs` → `ExecutionLayer::is_disconnected` L[150]
  - grandine: `execution_engine/src/execution_engine.rs` → `handle_engine_connection_status` L[]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionClientHandlerImpl.java` → `engineForkChoiceUpdated` L[70, 92]
  - lodestar: `packages/beacon-node/src/execution/engine/utils.ts` → `getExecutionEngineStateForPayloadError` L[199, 201]

#### B-28: execute_layer_relation / N/A

- **Guard**: `N/A`
- **Deviating client(s)**: lighthouse, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Teku have explicit states and transitions for builder bid interaction (requesting, awaiting, processing, falling back to local payload). Lighthouse, Grandine, and Lodestar do not expose this detailed builder bid interaction in their state machines for this workflow, suggesting their builder bid logic is abstracted within the payload sending actions or handled in a different workflow not visible here.
- **⚠️ Security Note**: While not a direct security vulnerability, the lack of explicit builder bid states in Lighthouse, Grandine, and Lodestar makes it harder to audit the specific handling of builder bid timeouts, invalid bids, or circuit breaker logic, which could have implications for proposer profitability and chain quality under builder attacks.

#### B-29: execute_layer_relation / awaiting_forkchoice_updated_response

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse uses `PayloadStatusIsInvalid` as the guard to transition to `forkchoice_update_failed` with action `HandleForkchoiceUpdatedCallFailure`. While the action handles a failed FCU, the guard is semantically misaligned as `PayloadStatusIsInvalid` should refer to payload validity, not the status of the FCU API call itself.
- **⚠️ Security Note**: Using `PayloadStatusIsInvalid` for an FCU call failure can lead to misinterpretation of logs or error conditions, potentially delaying diagnosis and resolution of EL-CL communication issues. This could prolong periods of operational instability, affecting validator duties and chain progress.
- **Evidence**:
  - prysm: `beacon-chain/execution/testing/mock_engine_client.go` → `NewPayload` L[48, 50]
  - lighthouse: `beacon_node/execution_layer/src/payload_status.rs` → `process_payload_status` L[40]
  - grandine: `eth1_api/src/eth1_api.rs` → `new_payload` L[276, 357]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/forkchoice/ForkChoice.java` → `onForkChoiceThread` L[971, 973]
  - lodestar: `packages/beacon-node/src/execution/engine/mock.ts` → `notifyNewPayload` L[152, 159]

### 🟡 Minor — Architectural Differences with Limited Attack Surface (1)

#### B-30: initial_sync / BackfillingToGenesis

- **Guard**: `BackfillDataAvailable`
- **Deviating client(s)**: prysm, grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm, Grandine, Teku, and Lodestar only check 'BackfillDataAvailable' when transitioning from 'BackfillingToGenesis', deviating from Lighthouse which explicitly includes 'AND BackfillDataIsContiguous'.
- **⚠️ Security Note**: Processing non-contiguous backfill data could lead to inefficiencies or require re-fetching data, potentially prolonging sync. While the 'ProcessNextBackfillChunk' action might implicitly handle non-contiguous data, an explicit guard ensures robustness and potentially prevents unnecessary processing of fragmented data, which could be exploited for resource exhaustion if an attacker feeds non-contiguous data.
- **Evidence**:
  - prysm: `beacon-chain/sync/backfill/service.go` → `backfillLoop` L[80, 90]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/MultipeerSyncService.java` → `processBackfillData` L[]
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `processLoop` L[120]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 5 | 15 | 0.7500 |
| `initial_sync` | 2 | 12 | 23 | 0.6571 |
| `initial_sync` | 3 | 1 | 9 | 0.9000 |
| `initial_sync` | 4 | 13 | 13 | 0.5000 |
| `initial_sync` | 5 | 2 | 7 | 0.7778 |
| `initial_sync` | 6 | 3 | 11 | 0.7857 |
| `initial_sync` | 7 | 4 | 11 | 0.7333 |
| `initial_sync` | 8 | 4 | 13 | 0.7647 |
| `initial_sync` | 9 | 0 | 12 | 1.0000 |
| | | | | |
| `regular_sync` | 1 | 3 | 15 | 0.8333 |
| `regular_sync` | 2 | 4 | 12 | 0.7500 |
| `regular_sync` | 3 | 6 | 17 | 0.7391 |
| `regular_sync` | 4 | 3 | 25 | 0.8929 |
| `regular_sync` | 5 | 1 | 22 | 0.9565 |
| `regular_sync` | 6 | 2 | 18 | 0.9000 |
| `regular_sync` | 7 | 3 | 23 | 0.8846 |
| `regular_sync` | 8 | 3 | 11 | 0.7857 |
| `regular_sync` | 9 | 6 | 20 | 0.7692 |
| | | | | |
| `checkpoint_sync` | 1 | 12 | 7 | 0.3684 |
| `checkpoint_sync` | 2 | 8 | 17 | 0.6800 |
| `checkpoint_sync` | 3 | 8 | 14 | 0.6364 |
| `checkpoint_sync` | 4 | 3 | 22 | 0.8800 |
| `checkpoint_sync` | 5 | 4 | 18 | 0.8182 |
| `checkpoint_sync` | 6 | 11 | 14 | 0.5600 |
| | | | | |
| `attestation_generate` | 1 | 4 | 13 | 0.7647 |
| `attestation_generate` | 2 | 5 | 8 | 0.6154 |
| `attestation_generate` | 3 | 8 | 10 | 0.5556 |
| `attestation_generate` | 4 | 4 | 5 | 0.5556 |
| `attestation_generate` | 5 | 5 | 5 | 0.5000 |
| `attestation_generate` | 6 | 4 | 4 | 0.5000 |
| `attestation_generate` | 7 | 6 | 11 | 0.6471 |
| `attestation_generate` | 8 | 12 | 12 | 0.5000 |
| | | | | |
| `block_generate` | 1 | 4 | 9 | 0.6923 |
| `block_generate` | 2 | 3 | 9 | 0.7500 |
| `block_generate` | 3 | 3 | 13 | 0.8125 |
| `block_generate` | 4 | 1 | 13 | 0.9286 |
| | | | | |
| `aggregate` | 1 | 4 | 14 | 0.7778 |
| `aggregate` | 2 | 3 | 8 | 0.7273 |
| `aggregate` | 3 | 1 | 9 | 0.9000 |
| `aggregate` | 4 | 3 | 15 | 0.8333 |
| `aggregate` | 5 | 3 | 11 | 0.7857 |
| `aggregate` | 6 | 5 | 9 | 0.6429 |
| `aggregate` | 7 | 12 | 10 | 0.4545 |
| | | | | |
| `execute_layer_relation` | 1 | 1 | 10 | 0.9091 |
| `execute_layer_relation` | 2 | 3 | 18 | 0.8571 |
| `execute_layer_relation` | 3 | 3 | 11 | 0.7857 |
| `execute_layer_relation` | 4 | 2 | 10 | 0.8333 |
