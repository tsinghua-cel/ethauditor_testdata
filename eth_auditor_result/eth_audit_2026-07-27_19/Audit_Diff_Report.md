# EthAuditor — Audit Diff Report

**Generated at**: 2026-07-27T19:54:36.219681+00:00
**Logic Diff Rate (B-class)**: 0.2542
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] MAX_ITER_B_CLASS reached at iter 7, B-class=1150

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **452** differences were identified: **47** A-class (vocabulary/naming, auto-resolved) and **405** B-class (structural logic divergences). **Security assessment**: 177 CRITICAL and 226 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`checkpoint_sync`** with 193 diffs (189 B-class). The client with the most unique implementation choices is **grandine** (deviating in 259 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 47 |
| B-class (structural logic) diffs | 405 |
| — 🔴 CRITICAL | 177 |
| — 🟠 MAJOR | 226 |
| — 🟡 MINOR | 2 |
| 🚨 Consensus Vulnerabilities | 0 |
| Total diffs | 452 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was verified against source code. Only **verified** diffs appear in the report below.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 139 |
| ⬇️ Downgraded | 2 |
| ❌ Rejected (false positive) | 293 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `checkpoint_sync` | 4 | 189 | 193 | 0% |
| `attestation_generate` | 0 | 125 | 125 | 0% |
| `execute_layer_relation` | 9 | 50 | 59 | 64% |
| `initial_sync` | 5 | 18 | 23 | 89% |
| `aggregate` | 8 | 13 | 21 | 84% |
| `regular_sync` | 19 | 2 | 21 | 98% |
| `block_generate` | 2 | 8 | 10 | 89% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **grandine** | 9 | 331 | 259 | 340 |
| **lighthouse** | 5 | 264 | 241 | 269 |
| **lodestar** | 8 | 299 | 228 | 307 |
| **teku** | 13 | 244 | 144 | 257 |
| **prysm** | 5 | 236 | 20 | 241 |

## LSG Transition Type Coverage

Breakdown of extracted transitions by type. Higher `error` and `boundary` counts indicate better coverage of non-happy-path code.

| Client | Normal | Error | Boundary | Total | Error+Boundary% |
|--------|--------|-------|----------|-------|-----------------|
| **grandine** | 236 | 127 | 58 | 421 | 44% |
| **lighthouse** | 258 | 163 | 45 | 466 | 45% |
| **lodestar** | 249 | 220 | 55 | 524 | 52% |
| **prysm** | 280 | 242 | 43 | 565 | 50% |
| **teku** | 214 | 150 | 34 | 398 | 46% |

## 🎯 Fault Scenario Coverage Matrix

Shows whether each client's LSG captures handling for each predefined fault scenario. ✅ = covered, ❌ = not found, — = not scanned.

| Scenario | prysm | lighthouse | grandine | teku | lodestar |
|---|---|---|---|---|---|
| `sync_stall` | ❌ | ❌ | ❌ | ❌ | ❌ |
| `reorg_during_sync` | ❌ | ❌ | ✅(IsReorgDetected) | ✅(IsReorgDetected) | ❌ |
| `el_invalid_cascade` | ❌ | ✅(IsExecutionPayloadInvalid) | ❌ | ❌ | ❌ |
| `el_syncing_stuck` | ✅(IsExecutionLayerSyncing) | ❌ | ✅(IsExecutionLayerSyncing) | ✅(IsExecutionLayerSyncing) | ❌ |
| `gossip_flood_ddos` | ✅(IsBadPeerByGossipScore) | ❌ | ❌ | ❌ | ❌ |
| `missing_parent_flood` | ✅(IsParentBlockUnknown) | ✅(IsParentBlockUnknown) | ❌ | ❌ | ❌ |
| `slashing_sign_order` | ✅(IsBlockNotSlashable) | ✅(IsValidatorAlreadyExitedForSigning) | ❌ | ❌ | ❌ |
| `checkpoint_ws_violation` | ✅(IsWeakSubjectivityPeriodExceeded) | ✅(IsStateRootMismatchWithWeakSubjectivityCheckpoint) | ❌ | ✅(IsStateRootMismatchWithWeakSubjectivityCheckpoint) | ❌ |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / initial_sync.sync

- **Guard**: `IsForwardSynced`
- **Clients involved**: grandine, prysm
- **Rename directive**: In grandine: names already aligned

### A-2: initial_sync / initial_sync.network

- **Guard**: `IsColumnDaBoundaryNotReached`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename guard `IsColumnDaBoundaryNotReached` → `IsFuluNotScheduled`

### A-3: initial_sync / initial_sync.network

- **Guard**: `IsForkDenebOrLater`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: rename guard `IsForkDenebOrLater` → `IsColumnDaBoundaryNotReached`; rename action `SendBlobsRequest` → `SendColumnsRequest`

### A-4: initial_sync / initial_sync.error

- **Guard**: `IsBatchDownloadFailedWithRetry`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: rename action `ReportPeerFaultyChain` → ? (no canonical match)

### A-5: initial_sync / initial_sync.fork

- **Guard**: `IsReorgDetected`
- **Clients involved**: grandine, teku
- **Rename directive**: In teku: names already aligned

### A-6: regular_sync / gossip_receive (all clients)

- **Guard**: `IsBlockOriginGossip`
- **Clients involved**: 
- **Rename directive**: All clients check IsBlockOriginGossip at gossip entry, but use different actions: prysm→EmitBlockGossipEvent, lighthouse→SpawnBlockVerifyForGossipTask, grandine→ValidateBlockForGossip, teku→ValidateBlockForGossip, lodestar→ValidateBlockForGossip. Align to: guard=IsBlockOriginGossip, action=ValidateBlockForGossip (majority), with SpawnBlockVerifyForGossipTask as prysm/lighthouse async variant.

### A-7: regular_sync / block_validation (all clients)

- **Guard**: `IsProposerSignatureValid`
- **Clients involved**: 
- **Rename directive**: Block signature validation uses IsProposerSignatureValid as guard in prysm/grandine/lodestar, but teku uses IsProposerSignatureValid as a REJECTION guard (inverted) in blob_full_validation, and lighthouse bundles it into ValidateBlockForGossip. Canonical: IsProposerSignatureValid (accept path), inverted form should be IsProposerSignatureInvalid.

### A-8: regular_sync / parent_lookup (all clients)

- **Guard**: `IsParentBlockUnknown`
- **Clients involved**: 
- **Rename directive**: Unknown parent handling actions differ: prysm→CreateNewParentBlockLookup+SearchUnknownBlockByRoot, lighthouse→HandleUnknownParentBlockSearch+CreateNewParentBlockLookup, grandine→HandleUnknownParentBlock+DelayBlockUntilParent, teku→HandleUnknownParentBlock, lodestar→HandleUnknownParentBlock. Canonical: IsParentBlockUnknown→HandleUnknownParentBlock+CreateNewParentBlockLookup.

### A-9: regular_sync / block_import (all clients)

- **Guard**: `IsBlockImportSuccessful`
- **Clients involved**: 
- **Rename directive**: On successful import, prysm→ApplyBlock, lighthouse→ApplyBlock+UpdateForkChoiceForImportedBlock, grandine→ApplyBlock, teku→ApplyBlock, lodestar→ApplyBlock+PruneDelayedUntilBlock. Canonical: IsBlockImportSuccessful→ApplyBlock.

### A-10: regular_sync / block_rejected (all clients)

- **Guard**: `IsBadPeerByGossipScore`
- **Clients involved**: 
- **Rename directive**: Peer penalization on rejected block varies: prysm→GossipPenalizePeer+ScoreValidationError, lighthouse→SetBadBlock+GossipPenalizePeer, grandine→PropagateValidationResultReject+GossipPenalizePeer+RegisterRejectedBlock, teku→GossipPenalizePeer+RejectBlock. Canonical: IsBadPeerByGossipScore→GossipPenalizePeer.

### A-11: regular_sync / forkchoice_update (all clients)

- **Guard**: `IsExecutionPayloadInvalid`
- **Clients involved**: 
- **Rename directive**: Invalid execution payload handling: prysm→HandleInvalidExecutionError, lighthouse→HandleInvalidExecutionError+ProcessInvalidExecutionPayload, grandine→HandleInvalidExecutionError+ProcessInvalidExecutionPayload, teku→HandleInvalidExecutionError+ProcessInvalidExecutionPayload. Canonical: IsExecutionPayloadInvalid→HandleInvalidExecutionError+ProcessInvalidExecutionPayload.

### A-12: regular_sync / head_update (all clients)

- **Guard**: `IsNotNewHead`
- **Clients involved**: 
- **Rename directive**: Not-new-head handling: prysm→(empty action, returns to gossip_receive), grandine→(empty action, goes to epoch_boundary_check), teku→FindNewChainHead+UpdateHead (inverted logic). Canonical: IsNotNewHead→(skip head update).

### A-13: regular_sync / blob_handling (all clients)

- **Guard**: `IsBlobSidecarFirstForTuple`
- **Clients involved**: 
- **Rename directive**: Blob-sidecar-first-for-tuple handling: prysm→SpawnBlockTask, lighthouse→(empty, goes to blob_ignored), grandine→HandleBlobSidecarAccept+PropagateValidationResultIgnore, teku→ProcessGossipVerifiedDataColumn, lodestar→DelayBlockUntilBlobs. Canonical: IsBlobSidecarFirstForTuple→HandleBlobSidecarAccept.

### A-14: regular_sync / attestation_rejected (all clients)

- **Guard**: `IsBadPeerByGossipScore`
- **Clients involved**: 
- **Rename directive**: Attestation rejection peer handling: prysm→GossipPenalizePeer, lighthouse→GossipPenalizePeer+PropagateValidationResultReject. Canonical: IsBadPeerByGossipScore→GossipPenalizePeer.

### A-15: regular_sync / forkchoice_update (all clients)

- **Guard**: `IsExecutionLayerSyncing`
- **Clients involved**: 
- **Rename directive**: EL syncing handling: prysm→ReportOutcomeAccept or SendForkchoiceUpdateWithExecution (two branches), lighthouse→SendForkchoiceUpdateWithExecution or SpawnExecutionLayerUpdates, grandine→(empty, returns to gossip), teku→DelayPayloadStatusUntilBlock. Canonical: IsExecutionLayerSyncing→DelayPayloadStatusUntilBlock.

### A-16: regular_sync / block_validation (all clients)

- **Guard**: `IsBlockAlreadyAvailable`
- **Clients involved**: 
- **Rename directive**: Duplicate block handling: prysm→IgnoreGossipBlock, lighthouse→IgnoreGossipBlock, grandine→IgnoreGossipBlock, teku→IgnoreGossipBlock, lodestar→(no explicit guard, handled in gossip_receive via BlockAlreadyKnown→IgnoreGossipBlock). Canonical: IsBlockAlreadyAvailable→IgnoreGossipBlock.

### A-17: regular_sync / head_update (all clients)

- **Guard**: `IsHeadBlockTimely`
- **Clients involved**: 
- **Rename directive**: Timely head block handling: prysm→(no explicit guard), lighthouse→ComputeProposerBoostScore, grandine→UpdateHead+ComputeProposerBoostScore, teku→UpdateForkChoiceForImportedBlock+ComputeProposerBoostScore. Canonical: IsHeadBlockTimely→ComputeProposerBoostScore.

### A-18: regular_sync / data_column_processing (all clients)

- **Guard**: `IsSupernodeCustody`
- **Clients involved**: 
- **Rename directive**: Supernode custody handling: prysm→ProcessGossipVerifiedDataColumn, grandine→SpawnDataColumnSidecarReconstruction+ProcessGossipDataColumnsForPublish. Canonical: IsSupernodeCustody→ProcessGossipVerifiedDataColumn.

### A-19: regular_sync / forkchoice_update (all clients)

- **Guard**: `IsReorgDetected`
- **Clients involved**: 
- **Rename directive**: Reorg detection actions: lighthouse→DetectReorg+SendChainReorgEvent+LogReorgEvent, grandine→SendChainReorgEvent+DetectReorg, teku→DetectReorg+ProcessAttestationInProtoArray. Canonical: IsReorgDetected→DetectReorg+SendChainReorgEvent.

### A-20: regular_sync / block_validation (all clients)

- **Guard**: `IsForkDenebOrLater`
- **Clients involved**: 
- **Rename directive**: Deneb fork check for blob/data-column routing: prysm→SendBlobsRequest, lighthouse→SendBlobsRequest, teku→MarkBlobSidecarSignatureValidated, lodestar→MarkBlobSidecarSignatureValidated. Canonical: IsForkDenebOrLater→SendBlobsRequest (for block path), MarkBlobSidecarSignatureValidated (for blob path).

### A-21: regular_sync / attestation_processing (all clients)

- **Guard**: `IsAttestationFromFuture`
- **Clients involved**: 
- **Rename directive**: Future attestation handling: prysm→RetryDelayedAttestation, lighthouse→QueueAggregateAttestationWithDelay, grandine→PropagateValidationResultIgnore, teku→DelayBlockUntilSlot, lodestar→(no explicit future attestation guard in regular_sync). Canonical: IsAttestationFromFuture→QueueAggregateAttestationWithDelay.

### A-22: regular_sync / blob_rejected (all clients)

- **Guard**: `IsBadPeerByGossipScore`
- **Clients involved**: 
- **Rename directive**: Blob rejection peer handling: lighthouse→DisconnectPeer, prysm→(no separate blob_rejected state), grandine→PropagateValidationResultReject+GossipPenalizePeer, teku→RejectBlock. Canonical: IsBadPeerByGossipScore→GossipPenalizePeer.

### A-23: regular_sync / block_validation (all clients)

- **Guard**: `IsSlotBeyondMaxAllowed`
- **Clients involved**: 
- **Rename directive**: Future slot block handling: lighthouse→DelayBlockUntilSlot, grandine→DelayBlockUntilSlot, teku→DelayBlockUntilSlot (via IsSlotBeyondMaxAllowed in block_import). Canonical: IsSlotBeyondMaxAllowed→DelayBlockUntilSlot.

### A-24: regular_sync / forkchoice_update (all clients)

- **Guard**: `IsExecutionPayloadValid`
- **Clients involved**: 
- **Rename directive**: Valid execution payload handling: prysm→NotifyExecutionLayerValidPayload or SendLatestForkchoiceState, lighthouse→(via SpawnExecutionLayerUpdates), grandine→NotifyExecutionLayerValidPayload, teku→(via NotifyNewPayload in fork_choice_notify). Canonical: IsExecutionPayloadValid→NotifyExecutionLayerValidPayload.

### A-25: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `IsWeakSubjectivityCheckpointConfigured` → `IsFirstFinalizedCheckpoint`; rename action `AddCheckpointState` → ? (no canonical match)

### A-26: checkpoint_sync / checkpoint_sync.fork

- **Guard**: `IsFirstFinalizedCheckpoint`
- **Clients involved**: grandine, lighthouse
- **Rename directive**: In grandine: rename action `ForceCheckpoint` → ? (no canonical match)

### A-27: checkpoint_sync / checkpoint_sync.fork

- **Guard**: `IsFirstFinalizedCheckpoint`
- **Clients involved**: lighthouse, prysm
- **Rename directive**: In prysm: rename action `ForceCheckpoint` → ? (no canonical match)

### A-28: checkpoint_sync / checkpoint_sync.fork

- **Guard**: `IsFirstFinalizedCheckpoint`
- **Clients involved**: lighthouse, teku
- **Rename directive**: In teku: rename action `ForceCheckpoint` → ? (no canonical match); rename action `UpdateHead` → ? (no canonical match)

### A-29: block_generate / block_generate.processing

- **Guard**: `IsBuilderValueNotHigher`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: names already aligned

### A-30: block_generate / block_generate.processing

- **Guard**: `IsBellatrixBuilderPayload`
- **Clients involved**: prysm, teku
- **Rename directive**: In teku: rename guard `IsBellatrixBuilderPayload` → `IsBuilderValueBelowMinDiff`

### A-31: aggregate / aggregate.duty_received|aggregate.idle|aggregate.scheduled|aggregate.duty_start|aggregate.select_aggregators|aggregate.on_slot_tick

- **Guard**: `IsInitialSyncWaiterPresent|IsNetworkStateNotRunning|IsForwardSyncedForSubscriptions`
- **Clients involved**: 
- **Rename directive**: Duty-start / sync-readiness guard: All clients check sync readiness before aggregation duties but use different guard names. Align to canonical: IsInitialSyncWaiterPresent (teku), IsNetworkStateNotRunning (lodestar), IsForwardSyncedForSubscriptions (lodestar), IsTickStartOfSlot (grandine), IsInitialSyncWaiterPresent (lighthouse via WaitForInitialSync). Prysm uses IsDistributedValidator and IsLocalValidator for branching. Canonical: IsInitialSyncWaiterPresent for sync gate, IsTickStartOfSlot for slot-tick entry.

### A-32: aggregate / aggregate.check_fork_epoch|aggregate.fetching_aggregate|aggregate.http_batch_submit|aggregate.p2p_publish_dispatch|aggregate.sending_aggregate_and_proofs

- **Guard**: `IsPostElectraForkEpoch|IsPreElectraForkEpoch|IsForkElectraEnabled|IsForkNotElectra|IsAttestationPhase0`
- **Clients involved**: 
- **Rename directive**: Electra fork boundary guard: All clients branch on the Electra fork epoch. Prysm uses IsPostElectraForkEpoch/IsPreElectraForkEpoch, Lighthouse uses IsForkElectraEnabled/IsForkNotElectra, Grandine uses IsPostElectraForkEpoch/IsAttestationPhase0, Teku uses IsPostElectraForkEpoch/IsAttestationPhase0, Lodestar uses IsPostElectraForkEpoch/IsAttestationPhase0. Canonical: IsPostElectraForkEpoch (Phase 1 vocabulary) and IsPreElectraForkEpoch as complement. IsForkElectraEnabled→IsPostElectraForkEpoch, IsForkNotElectra→IsPreElectraForkEpoch, IsAttestationPhase0→IsPreElectraForkEpoch.

### A-33: aggregate / aggregate.submit_selection_proof|aggregate.selection_proof|aggregate.check_is_aggregator|aggregate.aggregator_check|aggregate.aggregator_organization_selected

- **Guard**: `IsAggregatorSelectionProofSuccess|IsSelectedAsAggregator|IsNotSelectedAsAggregator|IsProposerSignatureValid|IsValidatorNotYetActivated`
- **Clients involved**: 
- **Rename directive**: Aggregator selection guard: All clients verify whether the validator is selected as aggregator. Prysm uses IsAggregatorSelectionProofSuccess, Lighthouse uses IsSelectedAsAggregator/IsNotSelectedAsAggregator, Grandine uses IsValidatorNotYetActivated, Teku uses IsProposerSignatureValid (semantically misplaced — likely selection proof check), Lodestar uses IsProposerSignatureValid. Canonical: IsSelectedAsAggregator for the selection result. IsAggregatorSelectionProofSuccess→IsSelectedAsAggregator, IsProposerSignatureValid(in this context)→IsSelectedAsAggregator.

### A-34: aggregate / aggregate.sign_aggregate_and_proof|aggregate.signing|aggregate.signed_construction|aggregate.signed_aggregate_created|aggregate.aggregating_signatures

- **Guard**: `IsAggregateAndProofSignatureInvalid|IsSignAggregateFailed|IsProposerSignatureValid|IsUnknownPubkey`
- **Clients involved**: 
- **Rename directive**: Signing verification guard: Prysm uses IsAggregateAndProofSignatureInvalid/IsRemoteWeb3signer/IsLocalSigning, Lighthouse uses IsSignAggregateFailed/IsUnknownPubkey, Teku uses IsAggregateAndProofSignatureInvalid/IsProposerSignatureValid, Grandine uses IsProposerSignatureValid, Lodestar uses IsProposerSignatureValid/IsAttestationSignatureVerificationFailedForSlasher. The guard IsProposerSignatureValid is used by Grandine/Teku/Lodestar where it semantically means 'signature is valid' but uses a block-proposer canonical name. Canonical: IsAggregateAndProofSignatureInvalid for the failure path, and the success path should use a distinct guard like IsSignedAggregateValid. IsProposerSignatureValid(in signing context)→IsSignedAggregateValid.

### A-35: aggregate / aggregate.broadcast_aggregate|aggregate.publishing|aggregate.publish|aggregate.published|aggregate.sending_aggregate_and_proofs

- **Guard**: `IsBroadcastSuccess|IsBroadcastFailed|IsPublishSuccessful|IsPublishFailed|IsGossipStarted|IsNetworkStateNotRunning`
- **Clients involved**: 
- **Rename directive**: Broadcast/publish result guard: Prysm uses IsBroadcastSuccess/IsBroadcastFailed, Lighthouse uses IsPublishSuccessful/IsPublishFailed, Teku uses IsProposerSignatureValid, Grandine uses IsProposerSignatureValid, Lodestar uses IsGossipStarted/IsNetworkStateNotRunning. Canonical: IsBroadcastSuccess/IsBroadcastFailed from Phase 1 vocabulary. IsPublishSuccessful→IsBroadcastSuccess, IsPublishFailed→IsBroadcastFailed, IsGossipStarted→IsBroadcastSuccess, IsProposerSignatureValid(in publish context)→IsBroadcastSuccess.

### A-36: aggregate / aggregate.gossip_verify_lmd_ffg|aggregate.validate_gossip_aggregate|aggregate.signature_verification|aggregate.gossip_recv|aggregate.gossip_sig_verify

- **Guard**: `IsAggregateAndProofSignatureInvalid|IsProposerSignatureValid|IsLmdFfgInconsistent|IsLmdFfgConsistent`
- **Clients involved**: 
- **Rename directive**: Gossip aggregate signature verification guard: Prysm uses IsAggregateAndProofSignatureInvalid/IsProposerSignatureValid, Lighthouse uses IsAggregateAndProofBase/IsAggregateAndProofElectra (type-based branching), Grandine uses IsAggregateAndProofSignatureInvalid/IsPostElectraForkEpoch, Teku uses IsAggregateAndProofSignatureInvalid, Lodestar uses IsProposerSignatureValid/IsAttestationSignatureVerificationFailedForSlasher. Canonical: IsAggregateAndProofSignatureInvalid for the rejection path. IsProposerSignatureValid(in gossip sig context)→should be IsAggregateAndProofSignatureInvalid complement. IsAttestationSignatureVerificationFailedForSlasher→IsAggregateAndProofSignatureInvalid.

### A-37: aggregate / aggregate.no_attestations_to_aggregate|aggregate.no_aggregator_exit|aggregate.no_aggregate_available|aggregate.noop_complete|aggregate.not_aggregator

- **Guard**: `IsRpcErrorNotFound|IsNoAggregatorInDuties|HasNoPendingDeposits|HasEmptyTodo|IsBlockAlreadyAvailable`
- **Clients involved**: 
- **Rename directive**: No-attestation / no-aggregator exit guard: Prysm uses IsRpcErrorNotFound/IsRpcResponseErrorNoneForBackfill, Lighthouse uses IsNoAggregatorInDuties, Grandine uses HasNoPendingDeposits/IsBlockAlreadyAvailable, Teku uses HasEmptyTodo/HasNoPendingDeposits, Lodestar uses HasEmptyTodo. Canonical: HasEmptyTodo for the empty-duty path. IsRpcErrorNotFound→HasEmptyTodo, IsNoAggregatorInDuties→HasEmptyTodo, IsBlockAlreadyAvailable→HasEmptyTodo.

### A-38: aggregate / aggregate.fetching_aggregate|aggregate.beacon_api_fetch_aggregate_attestation|aggregate.fetch_best_aggregate|aggregate.fetching_unsigned_attestation|aggregate.collect_attestations

- **Guard**: `IsBeaconNodeRequestFailed|IsAggregateFetchFailedV1|IsAggregateFetchFailedV2|IsNoAggregateAvailableV1|IsNoAggregateAvailableV2|IsApiNon200Response|IsRpcErrorSyncRequest`
- **Clients involved**: 
- **Rename directive**: Fetch failure guard: Lighthouse uses IsBeaconNodeRequestFailed/IsAggregateFetchFailedV1/V2/IsNoAggregateAvailableV1/V2, Prysm uses IsRpcErrorNotFound/IsApiNon200Response, Teku uses IsRpcErrorSyncRequest/IsApiNon200Response, Grandine uses IsBlockAlreadyAvailable/HasNoPendingDeposits, Lodestar uses IsProposerSignatureValid. Canonical: IsApiNon200Response (Phase 1) for HTTP errors, IsRpcErrorSyncRequest for RPC errors. IsBeaconNodeRequestFailed→IsRpcErrorSyncRequest, IsAggregateFetchFailedV1/V2→IsApiNon200Response, IsNoAggregateAvailableV1/V2→HasEmptyTodo.

### A-39: execute_layer_relation / execute_layer_relation.error

- **Guard**: `IsExecutionEnabled`
- **Clients involved**: grandine, teku
- **Rename directive**: In grandine: rename guard `IsExecutionEnabled` → `IsExecutionPayloadPreMerge`

### A-40: execute_layer_relation / execute_layer_relation.mode

- **Guard**: `IsExecutionEnabled`
- **Clients involved**: grandine, teku
- **Rename directive**: In grandine: rename guard `IsExecutionEnabled` → `IsExecutionPayloadPreMerge`

### A-41: execute_layer_relation / execute_layer_relation.mode

- **Guard**: `IsExecutionEnabled`
- **Clients involved**: grandine, teku
- **Rename directive**: In grandine: rename guard `IsExecutionEnabled` → `IsExecutionPayloadPreMerge`

### A-42: execute_layer_relation / execute_layer_relation.mode

- **Guard**: `IsExecutionEnabled`
- **Clients involved**: lighthouse, teku
- **Rename directive**: In lighthouse: rename guard `IsExecutionEnabled` → `IsExecutionPayloadPreMerge`

### A-43: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `IsExecutionLayerSyncing`
- **Clients involved**: grandine, lodestar
- **Rename directive**: In grandine: names already aligned

### A-44: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `IsExecutionPayloadInvalid`
- **Clients involved**: lighthouse, lodestar
- **Rename directive**: In lighthouse: rename guard `IsExecutionPayloadInvalid` → `IsRpcErrorSyncRequest`

### A-45: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `IsForwardSynced`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: names already aligned

### A-46: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `IsExecutionLayerSyncing`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: names already aligned

### A-47: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `IsExecutionPayloadPreMerge`
- **Clients involved**: lodestar, teku
- **Rename directive**: In teku: rename guard `IsExecutionPayloadPreMerge` → `IsPostElectraForkEpoch`

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (177)

#### B-1: initial_sync / initial_sync.sync

- **Guard**: `IsHeadSlotBeyondHighestFinalizedSlot`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (initial_sync, sync, IsHeadSlotBeyondHighestFinalizedSlot) present in prysm but no equivalent in grandine. | Transition (initial_sync, sync, IsHeadSlotBeyondHighestFinalizedSlot) present in grandine but no equivalent in prysm. | State category `sync` in workflow `initial_sync` exists in grandine, prysm but is missing in lighthouse. | State category `sync` in workflow `initial_sync` exists in grandine, prysm but is missing in lodestar.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/blocks_queue.go` → `waitHighestExpectedSlot` L[283, 302]
  - grandine: `fork_choice_store/src/store.rs` → `head` L[639, 690]
  - lighthouse: `beacon_node/beacon_chain/tests/payload_invalidation.rs` → `new` L[1289, 1375]
  - lodestar: `packages/beacon-node/src/sync/utils/remoteSyncType.ts` → `getPeerSyncType` L[24, 80]

#### B-2: initial_sync / initial_sync.block

- **Guard**: `IsBlockImportSuccessful`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `block` in workflow `initial_sync` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - lighthouse: `consensus/state_processing/src/per_block_processing/errors.rs` → `from` L[151, 161]

#### B-3: initial_sync / initial_sync.error

- **Guard**: `IsMaxBatchDownloadAttemptsExceeded`
- **Deviating client(s)**: teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `error` in workflow `initial_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/historical/HistoricalBlockSyncService.java` → `createFetcher` L[286, 298]

#### B-4: initial_sync / initial_sync.boundary

- **Guard**: `IsEpochBoundarySlot`
- **Deviating client(s)**: lodestar, prysm, teku
- **All clients involved**: grandine, lodestar, prysm, teku
- **Description**: Transition (initial_sync, boundary, IsEpochBoundarySlot) present in grandine but no equivalent in prysm. | State category `boundary` in workflow `initial_sync` exists in grandine, prysm but is missing in lodestar. | State category `boundary` in workflow `initial_sync` exists in grandine, prysm but is missing in teku.
- **Evidence**:
  - prysm: `beacon-chain/blockchain/testing/mock.go` → `IsFinalized` L[600, 602]
  - lodestar: `packages/beacon-node/src/chain/forkChoice/index.ts` → `initializeForkChoiceFromUnfinalizedState` L[160, 288]
  - teku: `infrastructure/serviceutils/src/main/java/tech/pegasys/teku/service/serviceutils/ServiceFacade.java` → `isRunning` L[28, 28]

#### B-5: initial_sync / initial_sync.validation

- **Guard**: `IsChainSegmentEmpty`
- **Deviating client(s)**: prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `validation` in workflow `initial_sync` exists in grandine, lighthouse, lodestar, teku but is missing in prysm.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `isRemovable` L[262, 264]

#### B-6: initial_sync / initial_sync.exec

- **Guard**: `IsExecutionPayloadValid`
- **Deviating client(s)**: lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `exec` in workflow `initial_sync` exists in grandine, lodestar but is missing in lighthouse. | State category `exec` in workflow `initial_sync` exists in grandine, lodestar but is missing in teku.
- **Evidence**:
  - lighthouse: `validator_client/slashing_protection/src/slashing_database.rs` → `get_validator_id_ignoring_status` L[299, 308]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/logic/versions/capella/block/BlockProcessorCapella.java` → `executionProcessing` L[97, 107]

#### B-7: initial_sync / initial_sync.fork

- **Guard**: `IsNotNewHead`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `fork` in workflow `initial_sync` exists in grandine, lodestar, teku but is missing in lighthouse. | State category `fork` in workflow `initial_sync` exists in grandine, lodestar, teku but is missing in prysm.
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/tests/payload_invalidation.rs` → `new` L[1289, 1375]
  - prysm: `beacon-chain/blockchain/head.go` → `setHead` L[207, 224]

#### B-8: checkpoint_sync / checkpoint_sync.initial

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: State category `initial` in workflow `checkpoint_sync` exists in prysm but is missing in grandine. | State category `initial` in workflow `checkpoint_sync` exists in prysm but is missing in lighthouse. | State category `initial` in workflow `checkpoint_sync` exists in prysm but is missing in lodestar.
- **Evidence**:
  - grandine: `p2p/src/subnet_service.rs` → `on_slot` L[105, 128]
  - lighthouse: `validator_client/validator_services/src/sync.rs` → `make_sync_selection_proof` L[490, 595]
  - lodestar: `packages/state-transition/src/util/rootCache.ts` → `constructor` L[15, 18]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/server/kvstore/dataaccess/KvStoreCombinedDao.java` → `getWeakSubjectivityCheckpoint` L[104, 104]

#### B-9: checkpoint_sync / checkpoint_sync.initial

- **Guard**: `IsWeakSubjectivityCheckpointMissing`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: State category `initial` in workflow `checkpoint_sync` exists in prysm but is missing in grandine. | State category `initial` in workflow `checkpoint_sync` exists in prysm but is missing in lighthouse. | State category `initial` in workflow `checkpoint_sync` exists in prysm but is missing in lodestar.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - lighthouse: `consensus/state_processing/src/per_block_processing/verify_proposer_slashing.rs` → `verify_proposer_slashing` L[18, 65]
  - lodestar: `packages/state-transition/src/util/rootCache.ts` → `constructor` L[15, 18]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/server/kvstore/dataaccess/KvStoreCombinedDao.java` → `getWeakSubjectivityCheckpoint` L[104, 104]

#### B-10: checkpoint_sync / checkpoint_sync.block

- **Guard**: `IsOriginCheckpointAlreadyInDatabase`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in grandine. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in lighthouse. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in lodestar. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `grandine/src/main.rs` → `run` L[167, 322]
  - prysm: `beacon-chain/db/kv/validated_checkpoint.go` → `SaveLastValidatedCheckpoint` L[43, 48]

#### B-11: checkpoint_sync / checkpoint_sync.block

- **Guard**: `IsOriginCheckpointNotInDatabase`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in grandine. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in lighthouse. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in lodestar. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `grandine/src/main.rs` → `run` L[167, 322]
  - prysm: `beacon-chain/db/kv/validated_checkpoint.go` → `SaveLastValidatedCheckpoint` L[43, 48]

#### B-12: checkpoint_sync / checkpoint_sync.block

- **Guard**: `IsFileReadError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in grandine. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in lighthouse. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in lodestar. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `ssz/src/byte_list.rs` → `write_variable` L[70, 72]
  - prysm: `beacon-chain/rpc/eth/helpers/error_handling.go` → `HandleIsOptimisticError` L[35, 48]

#### B-13: checkpoint_sync / checkpoint_sync.block

- **Guard**: `IsFileExistsAndNotDirectory`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in grandine. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in lighthouse. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in lodestar. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `snapshot_test_utils/src/lib.rs` → `file_name` L[141, 146]
  - prysm: `validator/db/filesystem/db.go` → `slashingProtectionDirPath` L[195, 197]

#### B-14: checkpoint_sync / checkpoint_sync.block

- **Guard**: `IsFilePathDirectory`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in grandine. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in lighthouse. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in lodestar. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `slashing_protection/src/lib.rs` → `import_interchange_file` L[219, 231]
  - prysm: `genesis/providers.go` → `existsAndIsFile` L[68, 77]

#### B-15: checkpoint_sync / checkpoint_sync.block

- **Guard**: `IsFileStatError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in grandine. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in lighthouse. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in lodestar. | State category `block` in workflow `checkpoint_sync` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_block` L[1001, 1070]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionBlock` L[60, 80]

#### B-16: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsApiNon200Response`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsApiNon200Response) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsApiNon200Response) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsApiNon200Response) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `p2p/src/subnet_service.rs` → `on_slot` L[105, 128]
  - prysm: `api/client/errors.go` → `Non200Err` L[28, 43]

#### B-17: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsWeakSubjectivityApiResponseOk`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsWeakSubjectivityApiResponseOk) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsWeakSubjectivityApiResponseOk) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsWeakSubjectivityApiResponseOk) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]

#### B-18: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsStateFetchRequestError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsStateFetchRequestError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsStateFetchRequestError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsStateFetchRequestError) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `eth1_api/src/execution_service.rs` → `run` L[39, 142]
  - prysm: `beacon-chain/rpc/eth/shared/request.go` → `IsSyncing` L[107, 148]

#### B-19: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsConfigDetectionError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsConfigDetectionError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsConfigDetectionError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsConfigDetectionError) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `grandine/src/predefined_network.rs` → `genesis_checkpoint_provider` L[140, 193]
  - prysm: `beacon-chain/node/node.go` → `configureBeacon` L[267, 318]

#### B-20: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsStateUnmarshalError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsStateUnmarshalError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsStateUnmarshalError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsStateUnmarshalError) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `handle_aggregate_and_proof` L[956, 1124]
  - prysm: `encoding/ssz/detect/configfork.go` → `UnmarshalBeaconState` L[102, 192]

#### B-21: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBlockFetchRequestError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsBlockFetchRequestError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsBlockFetchRequestError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsBlockFetchRequestError) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `beacon-chain/sync/initial-sync/blocks_fetcher.go` → `requestBlocks` L[729, 756]

#### B-22: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBlockUnmarshalError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsBlockUnmarshalError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsBlockUnmarshalError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsBlockUnmarshalError) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `blinded_block_from_beacon_block` L[995, 1045]
  - prysm: `beacon-chain/rpc/lookup/blocker.go` → `NewBlockNotFoundError` L[33, 37]

#### B-23: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBlockHashTreeRootError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsBlockHashTreeRootError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsBlockHashTreeRootError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsBlockHashTreeRootError) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_block_for_gossip` L[1113, 1137]
  - prysm: `consensus-types/blocks/proto.go` → `initBlockFromProtoPhase0` L[741, 759]

#### B-24: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsStateBlockRootMismatch`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsStateBlockRootMismatch) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsStateBlockRootMismatch) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsStateBlockRootMismatch) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/extra_tests.rs` → `does_not_unload_states_that_may_become_anchors` L[664, 713]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionBlock` L[60, 80]

#### B-25: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsStateBlockRootMatch`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsStateBlockRootMatch) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsStateBlockRootMatch) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsStateBlockRootMatch) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/extra_tests.rs` → `does_not_unload_states_that_may_become_anchors` L[664, 713]
  - prysm: `api/client/beacon/client.go` → `IdFromRoot` L[54, 56]

#### B-26: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsStateHashTreeRootError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsStateHashTreeRootError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsStateHashTreeRootError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsStateHashTreeRootError) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `hash_tree_root` L[199, 209]
  - prysm: `encoding/ssz/detect/configfork.go` → `UnmarshalBeaconState` L[102, 192]

#### B-27: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsWeakSubjectivityApiNotSupported`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsWeakSubjectivityApiNotSupported) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsWeakSubjectivityApiNotSupported) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsWeakSubjectivityApiNotSupported) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - prysm: `beacon-chain/p2p/types/object_mapping.go` → `InitializeDataMaps` L[50, 227]

#### B-28: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsWeakSubjectivityApiErrorUnexpected`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsWeakSubjectivityApiErrorUnexpected) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsWeakSubjectivityApiErrorUnexpected) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsWeakSubjectivityApiErrorUnexpected) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - prysm: `consensus-types/blocks/factory.go` → `NewSignedBeaconBlock` L[33, 90]

#### B-29: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsHeadStateFetchError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsHeadStateFetchError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsHeadStateFetchError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsHeadStateFetchError) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `execution_engine/src/execution_engine.rs` → `notify_forkchoice_updated` L[182, 199]
  - prysm: `beacon-chain/rpc/lookup/stater.go` → `NewFetchStateError` L[29, 34]

#### B-30: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsHeadStateUnmarshalError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsHeadStateUnmarshalError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsHeadStateUnmarshalError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsHeadStateUnmarshalError) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `execution_engine/src/execution_engine.rs` → `notify_forkchoice_updated` L[182, 199]
  - prysm: `encoding/ssz/detect/configfork.go` → `UnmarshalBeaconState` L[102, 192]

#### B-31: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsWeakSubjectivityEpochComputed`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsWeakSubjectivityEpochComputed) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsWeakSubjectivityEpochComputed) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsWeakSubjectivityEpochComputed) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_blinded_beacon_block` L[658, 729]
  - prysm: `beacon-chain/core/helpers/validators.go` → `checkValidatorActiveStatus` L[61, 63]

#### B-32: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsCheckpointStateFetchError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsCheckpointStateFetchError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsCheckpointStateFetchError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsCheckpointStateFetchError) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/tasks.rs` → `run` L[614, 650]
  - prysm: `beacon-chain/core/helpers/beacon_committee.go` → `UpdateCachedCheckpointToStateRoot` L[584, 598]

#### B-33: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBlockRootComputationError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsBlockRootComputationError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsBlockRootComputationError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsBlockRootComputationError) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `process_beacon_block` L[1047, 1081]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionBlock` L[60, 80]

#### B-34: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBlobSidecarFirstForTuple`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsBlobSidecarFirstForTuple) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsBlobSidecarFirstForTuple) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsBlobSidecarFirstForTuple) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `run` L[264, 613]
  - prysm: `cmd/beacon-chain/storage/options.go` → `blobRetentionEpoch` L[173, 186]

#### B-35: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBatchBlobsNeeded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsBatchBlobsNeeded) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsBatchBlobsNeeded) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsBatchBlobsNeeded) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `prune_delayed_until_blobs` L[3084, 3102]
  - prysm: `beacon-chain/sync/backfill/service.go` → `WithBatchSize` L[84, 89]

#### B-36: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBlobResponseOutOfBounds`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsBlobResponseOutOfBounds) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsBlobResponseOutOfBounds) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsBlobResponseOutOfBounds) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `blinded_block_from_beacon_block` L[995, 1045]
  - prysm: `beacon-chain/rpc/eth/events/events.go` → `Flush` L[907, 915]

#### B-37: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBatchColumnsNeeded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsBatchColumnsNeeded) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsBatchColumnsNeeded) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsBatchColumnsNeeded) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `prune_data_columns` L[3840, 3842]
  - prysm: `beacon-chain/db/filesystem/data_column_cache.go` → `newDataColumnStorageSummaryCache` L[96, 101]

#### B-38: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBatchBlobsNotNeeded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsBatchBlobsNotNeeded) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsBatchBlobsNotNeeded) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsBatchBlobsNotNeeded) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `prune_delayed_until_blobs` L[3084, 3102]
  - prysm: `beacon-chain/sync/block_batcher.go` → `error` L[175, 177]

#### B-39: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBatchSyncColumns`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsBatchSyncColumns) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsBatchSyncColumns) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsBatchSyncColumns) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/pool.rs` → `set_committees_with_aggregators` L[333, 338]
  - prysm: `consensus-types/light-client/optimistic_update.go` → `NewEmptyOptimisticUpdateCapella` L[167, 169]

#### B-40: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsColumnDaBoundaryNotReached`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsColumnDaBoundaryNotReached) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsColumnDaBoundaryNotReached) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsColumnDaBoundaryNotReached) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `track_collection_metrics` L[3894, 3981]
  - prysm: `beacon-chain/db/filesystem/data_column.go` → `WithDataColumnRetentionEpochs` L[120, 125]

#### B-41: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsCustodyBackfillColumnDaBoundaryNotReached`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsCustodyBackfillColumnDaBoundaryNotReached) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsCustodyBackfillColumnDaBoundaryNotReached) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsCustodyBackfillColumnDaBoundaryNotReached) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `request_custody_group_backfill` L[1014, 1071]
  - prysm: `beacon-chain/sync/backfill/service.go` → `WithEnableBackfill` L[66, 71]

#### B-42: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsCustodyColumnsMissingForEpoch`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsCustodyColumnsMissingForEpoch) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsCustodyColumnsMissingForEpoch) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsCustodyColumnsMissingForEpoch) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/storage.rs` → `prune_old_data_column_sidecars` L[595, 628]
  - prysm: `beacon-chain/db/filesystem/data_column.go` → `WithDataColumnRetentionEpochs` L[120, 125]

#### B-43: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsCustodyBackfillSyncCompleted`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsCustodyBackfillSyncCompleted) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsCustodyBackfillSyncCompleted) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsCustodyBackfillSyncCompleted) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `prometheus_metrics/src/metrics.rs` → `set_beacon_custody_groups_backfilled` L[1218, 1220]
  - prysm: `beacon-chain/node/node.go` → `RegisterBackfillService` L[1133, 1141]

#### B-44: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsCustodyBackfillBatchProcessingFailed`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsCustodyBackfillBatchProcessingFailed) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsCustodyBackfillBatchProcessingFailed) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsCustodyBackfillBatchProcessingFailed) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `request_custody_group_backfill` L[1014, 1071]
  - prysm: `validator/db/kv/attester_protection.go` → `flushAttestationRecords` L[456, 488]

#### B-45: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsCustodyBackfillErrorPaused`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, network, IsCustodyBackfillErrorPaused) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, network, IsCustodyBackfillErrorPaused) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, network, IsCustodyBackfillErrorPaused) present in prysm but no equivalent in lodestar. | State category `network` in workflow `checkpoint_sync` exists in grandine, lighthouse, lodestar, prysm but is missing in teku.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `request_custody_group_backfill` L[1014, 1071]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabledUsingHeader` L[108, 117]

#### B-46: checkpoint_sync / checkpoint_sync.exec

- **Guard**: `IsOptimisticBlock`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `checkpoint_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `checkpoint_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `checkpoint_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `checkpoint_sync` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/extra_tests.rs` → `does_not_unload_states_that_may_become_anchors` L[664, 713]
  - prysm: `beacon-chain/sync/initial-sync/blocks_fetcher.go` → `sortedBlockWithVerifiedBlobSlice` L[502, 513]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/config/SpecConfigDeneb.java` → `getMaxBlobsPerBlock` L[55, 55]

#### B-47: checkpoint_sync / checkpoint_sync.exec

- **Guard**: `IsNotOptimisticBlock`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `exec` in workflow `checkpoint_sync` exists in prysm but is missing in grandine. | State category `exec` in workflow `checkpoint_sync` exists in prysm but is missing in lighthouse. | State category `exec` in workflow `checkpoint_sync` exists in prysm but is missing in lodestar. | State category `exec` in workflow `checkpoint_sync` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_blinded_beacon_block` L[658, 729]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionBlock` L[60, 80]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/batches/Batch.java` → `isEmpty` L[54, 54]

#### B-48: checkpoint_sync / checkpoint_sync.error

- **Guard**: `IsRetryAttemptsExhausted`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, error, IsRetryAttemptsExhausted) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, error, IsRetryAttemptsExhausted) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, error, IsRetryAttemptsExhausted) present in lodestar but no equivalent in prysm. | Transition (checkpoint_sync, error, IsRetryAttemptsExhausted) present in prysm but no equivalent in teku. | State category `error` in workflow `checkpoint_sync` exists in lighthouse, lodestar, prysm, teku but is missing in grandine.
- **Evidence**:
  - grandine: `fork_choice_control/src/misc.rs` → `is_prune` L[207, 209]
  - lighthouse: `beacon_node/beacon_chain/src/observed_aggregates.rs` → `is_superset` L[130, 140]
  - prysm: `beacon-chain/cache/depositsnapshot/deposit_fetcher.go` → `toFinalizedDepositsContainer` L[212, 217]

#### B-49: checkpoint_sync / checkpoint_sync.error

- **Guard**: `IsBackfillSyncAbortedStatus`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, error, IsBackfillSyncAbortedStatus) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, error, IsBackfillSyncAbortedStatus) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, error, IsBackfillSyncAbortedStatus) present in lodestar but no equivalent in prysm. | Transition (checkpoint_sync, error, IsBackfillSyncAbortedStatus) present in prysm but no equivalent in teku. | State category `error` in workflow `checkpoint_sync` exists in lighthouse, lodestar, prysm, teku but is missing in grandine.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `beacon-chain/node/node.go` → `RegisterBackfillService` L[1133, 1141]

#### B-50: checkpoint_sync / checkpoint_sync.error

- **Guard**: `IsBatchRetryPending`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, error, IsBatchRetryPending) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, error, IsBatchRetryPending) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, error, IsBatchRetryPending) present in prysm but no equivalent in teku. | State category `error` in workflow `checkpoint_sync` exists in lighthouse, lodestar, prysm, teku but is missing in grandine.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/validator/proposer_deposits.go` → `depositTrie` L[174, 213]

#### B-51: checkpoint_sync / checkpoint_sync.error

- **Guard**: `IsBackFillStateFailed`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, error, IsBackFillStateFailed) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, error, IsBackFillStateFailed) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, error, IsBackFillStateFailed) present in prysm but no equivalent in teku. | State category `error` in workflow `checkpoint_sync` exists in lighthouse, lodestar, prysm, teku but is missing in grandine.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_block` L[1001, 1070]
  - prysm: `proto/dbval/dbval.pb.go` → `String` L[42, 44]

#### B-52: checkpoint_sync / checkpoint_sync.error

- **Guard**: `IsCustodyBackFillStatePending`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, error, IsCustodyBackFillStatePending) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, error, IsCustodyBackFillStatePending) present in prysm but no equivalent in teku. | State category `error` in workflow `checkpoint_sync` exists in lighthouse, lodestar, prysm, teku but is missing in grandine.
- **Evidence**:
  - grandine: `prometheus_metrics/src/metrics.rs` → `set_beacon_custody_groups_backfilled` L[1218, 1220]
  - prysm: `beacon-chain/core/epoch/precompute/attestation.go` → `SameHead` L[132, 141]

#### B-53: checkpoint_sync / checkpoint_sync.peer

- **Guard**: `IsFinalizedCheckpointEpochEqual`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in grandine. | State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in lighthouse. | State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `handle_aggregate_and_proof` L[956, 1124]
  - prysm: `proto/prysm/v1alpha1/beacon_state.pb.go` → `GetFinalizedCheckpoint` L[2286, 2291]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/MutableStore.java` → `setFinalizedCheckpoint` L[80, 80]
  - lighthouse: `beacon_node/beacon_chain/src/attestation_verification.rs` → `verify_propagation_slot_range` L[1189, 1231]

#### B-54: checkpoint_sync / checkpoint_sync.peer

- **Guard**: `IsPeerFinalizedCheckpointBeforeRequiredCheckpointEpoch`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in grandine. | State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in lighthouse. | State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `p2p/src/back_sync.rs` → `verify_from_checkpoint` L[410, 503]
  - prysm: `proto/prysm/v1alpha1/beacon_state.pb.go` → `GetCurrentJustifiedCheckpoint` L[2279, 2284]

#### B-55: checkpoint_sync / checkpoint_sync.peer

- **Guard**: `IsPeerFinalizedCheckpointAtOrAboveRequiredCheckpoint`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in grandine. | State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in lighthouse. | State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `p2p/src/back_sync.rs` → `verify_from_checkpoint` L[410, 503]
  - prysm: `proto/prysm/v1alpha1/beacon_state.pb.go` → `GetCurrentJustifiedCheckpoint` L[897, 902]

#### B-56: checkpoint_sync / checkpoint_sync.peer

- **Guard**: `IsAnchorStateGenesisSlot`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in grandine. | State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in lighthouse. | State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `grandine/src/main.rs` → `genesis_checkpoint_provider` L[835, 902]
  - prysm: `beacon-chain/verification/initializer.go` → `NewInitializerWaiter` L[111, 129]
  - teku: `data/beaconrestapi/src/integration-test/java/tech/pegasys/teku/beaconrestapi/v1/beacon/GetFinalizedBlockRootIntegrationTest.java` → `setup` L[31, 34]

#### B-57: checkpoint_sync / checkpoint_sync.peer

- **Guard**: `IsStateRootMismatch`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in grandine. | State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in lighthouse. | State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/extra_tests.rs` → `does_not_unload_states_that_may_become_anchors` L[664, 713]
  - prysm: `proto/dbval/dbval.pb.go` → `GetOriginRoot` L[93, 98]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/client/RecentChainData.java` → `isJustifiedCheckpointFullyValidated` L[637, 640]

#### B-58: attestation_generate / attestation_generate.time

- **Guard**: `IsAttestationDeadlineReached`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: State category `time` in workflow `attestation_generate` exists in grandine, prysm but is missing in lighthouse. | State category `time` in workflow `attestation_generate` exists in grandine, prysm but is missing in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - lighthouse: `beacon_node/lighthouse_network/src/rpc/rate_limiter.rs` → `build` L[184, 265]
  - lodestar: `packages/beacon-node/src/chain/validatorMonitor.ts` → `scrapeMetrics` L[736, 817]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/utils/AttestationBits.java` → `isFromCommittee` L[85, 85]

#### B-59: attestation_generate / attestation_generate.time

- **Guard**: `IsTooLateForAttestationCreation`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: State category `time` in workflow `attestation_generate` exists in grandine, prysm but is missing in lighthouse. | State category `time` in workflow `attestation_generate` exists in grandine, prysm but is missing in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - lighthouse: `consensus/types/src/attestation.rs` → `to_indexed` L[625, 639]
  - lodestar: `packages/beacon-node/src/chain/validation/attestation.ts` → `toElectraSingleAttestation` L[874, 884]
  - prysm: `beacon-chain/operations/attestations/prepare_forkchoice.go` → `batchForkChoiceAtts` L[60, 109]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/PooledAttestation.java` → `fromValidatableAttestation` L[39, 46]

#### B-60: attestation_generate / attestation_generate.time

- **Guard**: `IsAttestationSlotBeforeCurrentSlot`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: State category `time` in workflow `attestation_generate` exists in grandine, prysm but is missing in lighthouse. | State category `time` in workflow `attestation_generate` exists in grandine, prysm but is missing in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - lighthouse: `beacon_node/beacon_chain/src/blob_verification.rs` → `from` L[148, 150]
  - lodestar: `packages/beacon-node/src/network/gossip/gossipsub.ts` → `subscribeTopic` L[164, 171]
  - prysm: `beacon-chain/core/transition/trailing_slot_state_cache.go` → `NextSlotState` L[40, 53]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getForkChoiceStrategy` L[81, 81]

#### B-61: attestation_generate / attestation_generate.validator

- **Guard**: `IsProposerSignatureValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, validator, IsProposerSignatureValid) present in prysm but no equivalent in grandine. | Transition (attestation_generate, validator, IsProposerSignatureValid) present in grandine but no equivalent in prysm. | Transition (attestation_generate, validator, IsProposerSignatureValid) present in prysm but no equivalent in lodestar. | Transition (attestation_generate, validator, IsProposerSignatureValid) present in lodestar but no equivalent in prysm. | State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - lighthouse: `common/eth2/src/types.rs` → `from` L[330, 332]
  - lodestar: `packages/beacon-node/src/db/repositories/proposerSlashing.ts` → `getId` L[12, 14]
  - prysm: `beacon-chain/verification/blob.go` → `ValidProposerSignature` L[180, 208]
  - teku: `data/beaconrestapi/src/main/java/tech/pegasys/teku/beaconrestapi/schema/ProposersData.java` → `getJsonTypeDefinition` L[49, 96]

#### B-62: attestation_generate / attestation_generate.validator

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, validator, IsValidatorSubmissionMissingForEpoch) present in prysm but no equivalent in grandine. | Transition (attestation_generate, validator, IsValidatorSubmissionMissingForEpoch) present in grandine but no equivalent in prysm. | Transition (attestation_generate, validator, IsValidatorSubmissionMissingForEpoch) present in prysm but no equivalent in lodestar. | State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_block_reward.rs` → `compute_beacon_block_attestation_reward_altair_deneb` L[252, 310]
  - lodestar: `packages/beacon-node/src/chain/seenCache/seenAttesters.ts` → `isKnown` L[33, 35]
  - prysm: `beacon-chain/state/state-native/readonly_validator.go` → `WithdrawableEpoch` L[56, 58]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/ValidatorTimingActions.java` → `onValidatorsAdded` L[91, 94]

#### B-63: attestation_generate / attestation_generate.validator

- **Guard**: `IsAttestationCommitteeCountExceedsMax`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, validator, IsAttestationCommitteeCountExceedsMax) present in prysm but no equivalent in grandine. | Transition (attestation_generate, validator, IsAttestationCommitteeCountExceedsMax) present in prysm but no equivalent in lodestar. | State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `attestation_verifier/src/attestation_verifier.rs` → `verify_aggregate_batch_signatures` L[369, 439]
  - lighthouse: `beacon_node/beacon_chain/src/attestation_rewards.rs` → `compute_attestation_rewards_base` L[67, 141]
  - lodestar: `packages/state-transition/src/util/aggregator.ts` → `isAggregatorFromCommitteeLength` L[21, 24]
  - prysm: `beacon-chain/operations/attestations/mock/mock.go` → `AggregatedAttestationCount` L[67, 69]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/MatchingDataAttestationGroupV2.java` → `isEmpty` L[300, 303]

#### B-64: attestation_generate / attestation_generate.validator

- **Guard**: `IsPostElectraForkEpoch`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, validator, IsPostElectraForkEpoch) present in prysm but no equivalent in grandine. | Transition (attestation_generate, validator, IsPostElectraForkEpoch) present in prysm but no equivalent in lodestar. | State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `post_merge_state` L[1898, 1902]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `produce_block_on_state` L[5048, 5179]
  - lodestar: `packages/types/src/utils/typeguards.ts` → `isBlindedBeaconBlockBody` L[54, 58]
  - prysm: `proto/prysm/v1alpha1/attestation.go` → `IsSingle` L[244, 246]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/blockbody/versions/bellatrix/BeaconBlockBodyBuilderBellatrix.java` → `build` L[91, 125]

#### B-65: attestation_generate / attestation_generate.validator

- **Guard**: `IsAttestationPhase0`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, validator, IsAttestationPhase0) present in prysm but no equivalent in grandine. | Transition (attestation_generate, validator, IsAttestationPhase0) present in prysm but no equivalent in lodestar. | State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `execution_engine/src/execution_engine.rs` → `notify_forkchoice_updated` L[182, 199]
  - lighthouse: `consensus/types/src/blob_sidecar.rs` → `from` L[104, 106]
  - lodestar: `packages/beacon-node/src/chain/chain.ts` → `constructor` L[201, 420]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `networking/eth2/src/main/java/tech/pegasys/teku/networking/eth2/gossip/forks/GossipForkSubscriptions.java` → `startGossip` L[34, 34]

#### B-66: attestation_generate / attestation_generate.validator

- **Guard**: `IsAttestationSignatureVerificationFailedForSlasher`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, validator, IsAttestationSignatureVerificationFailedForSlasher) present in prysm but no equivalent in grandine. | Transition (attestation_generate, validator, IsAttestationSignatureVerificationFailedForSlasher) present in grandine but no equivalent in prysm. | Transition (attestation_generate, validator, IsAttestationSignatureVerificationFailedForSlasher) present in prysm but no equivalent in lodestar. | Transition (attestation_generate, validator, IsAttestationSignatureVerificationFailedForSlasher) present in lodestar but no equivalent in prysm. | State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - lighthouse: `testing/web3signer_tests/src/lib.rs` → `new` L[410, 479]
  - lodestar: `packages/beacon-node/src/chain/seenCache/seenGossipBlockInput.ts` → `isVerifiedProposerSignature` L[340, 348]
  - prysm: `consensus-types/mock/block.go` → `SetSignature` L[33, 35]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/AttestationManager.java` → `doStop` L[296, 299]

#### B-67: attestation_generate / attestation_generate.validator

- **Guard**: `IsAttesterSlashingDoubleVote`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (attestation_generate, validator, IsAttesterSlashingDoubleVote) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `validator/src/api.rs` → `slashing_protection` L[181, 184]
  - lighthouse: `slasher/src/slasher.rs` → `process_batch` L[203, 258]
  - lodestar: `packages/beacon-node/src/chain/opPools/opPool.ts` → `insertProposerSlashing` L[164, 166]
  - prysm: `beacon-chain/core/validators/slashing.go` → `SlashingParamsPerVersion` L[10, 43]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/DeferredAttestations.java` → `getDeferredVotesFromSlot` L[66, 69]

#### B-68: attestation_generate / attestation_generate.network

- **Guard**: `IsApiNon200Response`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, network, IsApiNon200Response) present in prysm but no equivalent in grandine. | Transition (attestation_generate, network, IsApiNon200Response) present in prysm but no equivalent in lodestar. | Transition (attestation_generate, network, IsApiNon200Response) present in lodestar but no equivalent in prysm. | State category `network` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `new` L[108, 214]
  - lighthouse: `beacon_node/network/src/sync/network_context.rs` → `from` L[129, 131]
  - prysm: `beacon-chain/sync/rpc_beacon_blocks_by_root.go` → `sendBeaconBlocksRequest` L[32, 91]
  - teku: `services/executionlayer/src/main/java/tech/pegasys/teku/services/executionlayer/ExecutionLayerBlockManagerFactory.java` → `create` L[23, 29]

#### B-69: attestation_generate / attestation_generate.network

- **Guard**: `IsNilBeaconBlockBody`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, network, IsNilBeaconBlockBody) present in prysm but no equivalent in grandine. | Transition (attestation_generate, network, IsNilBeaconBlockBody) present in prysm but no equivalent in lodestar. | State category `network` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `to_header` L[602, 604]
  - lighthouse: `slasher/src/block_queue.rs` → `queue` L[11, 13]
  - prysm: `consensus-types/mock/block.go` → `Body` L[112, 114]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/block/BlockImporter.java` → `notifyBlockOperationSubscribers` L[224, 241]

#### B-70: attestation_generate / attestation_generate.network

- **Guard**: `IsProposerSignatureValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, network, IsProposerSignatureValid) present in prysm but no equivalent in grandine. | Transition (attestation_generate, network, IsProposerSignatureValid) present in grandine but no equivalent in prysm. | Transition (attestation_generate, network, IsProposerSignatureValid) present in prysm but no equivalent in lodestar. | State category `network` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - lighthouse: `common/eth2/src/types.rs` → `from` L[330, 332]
  - prysm: `beacon-chain/verification/blob.go` → `ValidProposerSignature` L[180, 208]
  - teku: `data/beaconrestapi/src/main/java/tech/pegasys/teku/beaconrestapi/schema/ProposersData.java` → `getJsonTypeDefinition` L[49, 96]

#### B-71: attestation_generate / attestation_generate.network

- **Guard**: `IsPostElectraForkEpoch`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, network, IsPostElectraForkEpoch) present in prysm but no equivalent in grandine. | Transition (attestation_generate, network, IsPostElectraForkEpoch) present in prysm but no equivalent in lodestar. | State category `network` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `post_merge_state` L[1898, 1902]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `produce_block_on_state` L[5048, 5179]
  - prysm: `proto/prysm/v1alpha1/attestation.go` → `IsSingle` L[244, 246]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/blockbody/versions/bellatrix/BeaconBlockBodyBuilderBellatrix.java` → `build` L[91, 125]

#### B-72: attestation_generate / attestation_generate.network

- **Guard**: `IsAttestationPhase0`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, network, IsAttestationPhase0) present in prysm but no equivalent in grandine. | Transition (attestation_generate, network, IsAttestationPhase0) present in prysm but no equivalent in lodestar. | State category `network` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `execution_engine/src/execution_engine.rs` → `notify_forkchoice_updated` L[182, 199]
  - lighthouse: `consensus/types/src/blob_sidecar.rs` → `from` L[104, 106]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `networking/eth2/src/main/java/tech/pegasys/teku/networking/eth2/gossip/forks/GossipForkSubscriptions.java` → `startGossip` L[34, 34]

#### B-73: attestation_generate / attestation_generate.network

- **Guard**: `IsAttestationSignatureVerificationFailedForSlasher`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, network, IsAttestationSignatureVerificationFailedForSlasher) present in prysm but no equivalent in grandine. | Transition (attestation_generate, network, IsAttestationSignatureVerificationFailedForSlasher) present in grandine but no equivalent in prysm. | Transition (attestation_generate, network, IsAttestationSignatureVerificationFailedForSlasher) present in prysm but no equivalent in lodestar. | State category `network` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - lighthouse: `testing/web3signer_tests/src/lib.rs` → `new` L[410, 479]
  - prysm: `consensus-types/mock/block.go` → `SetSignature` L[33, 35]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/AttestationManager.java` → `doStop` L[296, 299]

#### B-74: attestation_generate / attestation_generate.network

- **Guard**: `IsRpcErrorSyncRequest`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, network, IsRpcErrorSyncRequest) present in prysm but no equivalent in grandine. | Transition (attestation_generate, network, IsRpcErrorSyncRequest) present in prysm but no equivalent in lodestar. | State category `network` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `handle_aggregate_and_proof` L[956, 1124]
  - lighthouse: `beacon_node/network/src/sync/network_context.rs` → `from` L[135, 137]
  - prysm: `beacon-chain/rpc/core/errors.go` → `ErrorReasonToHTTP` L[40, 54]
  - teku: `validator/remote/src/main/java/tech/pegasys/teku/validator/remote/FailoverValidatorApiHandler.java` → `makeRequestToFailoversUntilSuccess` L[442, 450]

#### B-75: attestation_generate / attestation_generate.network

- **Guard**: `IsUnknownForkDigest`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, network, IsUnknownForkDigest) present in prysm but no equivalent in grandine. | Transition (attestation_generate, network, IsUnknownForkDigest) present in prysm but no equivalent in lodestar. | State category `network` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_blinded_beacon_block` L[658, 729]
  - lighthouse: `testing/execution_engine_integration/src/nethermind.rs` → `build` L[28, 56]
  - prysm: `beacon-chain/execution/options.go` → `WithStateNotifier` L[74, 79]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getForkChoiceStrategy` L[81, 81]

#### B-76: attestation_generate / attestation_generate.network

- **Guard**: `IsSendToValidatorFailed`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (attestation_generate, network, IsSendToValidatorFailed) present in prysm but no equivalent in lodestar. | State category `network` in workflow `attestation_generate` exists in grandine, lodestar, prysm, teku but is missing in lighthouse.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - lighthouse: `validator_client/slashing_protection/src/slashing_database.rs` → `update_validator_status` L[232, 243]
  - prysm: `proto/prysm/v1alpha1/attestation/attestation_utils.go` → `IsValidAttestationIndices` L[192, 221]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/ValidatorClientService.java` → `create` L[148, 326]

#### B-77: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttesterSlashingDoubleVote`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (attestation_generate, validation, IsAttesterSlashingDoubleVote) present in grandine but no equivalent in lighthouse. | Transition (attestation_generate, validation, IsAttesterSlashingDoubleVote) present in lighthouse but no equivalent in grandine. | Transition (attestation_generate, validation, IsAttesterSlashingDoubleVote) present in grandine but no equivalent in lodestar. | Transition (attestation_generate, validation, IsAttesterSlashingDoubleVote) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `validator/src/api.rs` → `slashing_protection` L[181, 184]
  - lighthouse: `slasher/src/slasher.rs` → `process_batch` L[203, 258]
  - prysm: `beacon-chain/core/validators/slashing.go` → `SlashingParamsPerVersion` L[10, 43]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/DeferredAttestations.java` → `getDeferredVotesFromSlot` L[66, 69]

#### B-78: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttesterSlashingSignatureStale`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lodestar
- **Description**: Transition (attestation_generate, validation, IsAttesterSlashingSignatureStale) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `slashing_protection/src/lib.rs` → `build_persistent_slashing_protector` L[1101, 1124]
  - lighthouse: `beacon_node/beacon_chain/src/validator_monitor.rs` → `register_gossip_proposer_slashing` L[1753, 1755]
  - prysm: `proto/prysm/v1alpha1/attestation.go` → `SetSignature` L[223, 223]
  - teku: `validator/api/src/main/java/tech/pegasys/teku/validator/api/ValidatorConfig.java` → `validatorExternalSignerSlashingProtectionEnabled` L[468, 473]

#### B-79: attestation_generate / attestation_generate.state

- **Guard**: `IsEpochNotAdvanced`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsEpochNotAdvanced) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `eth1_api/src/eth1_execution_engine.rs` → `notify_forkchoice_updated` L[46, 62]
  - prysm: `consensus-types/mock/block.go` → `VoluntaryExits` L[194, 196]
  - teku: `infrastructure/serviceutils/src/main/java/tech/pegasys/teku/service/serviceutils/ServiceFacade.java` → `isRunning` L[28, 28]

#### B-80: attestation_generate / attestation_generate.state

- **Guard**: `IsSlotAtGenesisSlot`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsSlotAtGenesisSlot) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `compute_proposer_indices` L[149, 154]
  - prysm: `consensus-types/mock/block.go` → `SetSlot` L[156, 158]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/datacolumns/CurrentSlotProvider.java` → `getCurrentSlot` L[26, 26]

#### B-81: attestation_generate / attestation_generate.state

- **Guard**: `IsHeadBlockTimely`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsHeadBlockTimely) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabledUsingHeader` L[108, 117]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/synccommittee/ChainHeadTracker.java` → `onHeadUpdate` L[44, 52]

#### B-82: attestation_generate / attestation_generate.state

- **Guard**: `IsHeadSlotLagBeyondSyncTolerance`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsHeadSlotLagBeyondSyncTolerance) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabledUsingHeader` L[108, 117]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/blockbody/versions/bellatrix/BlindedBeaconBlockBodyBellatrixImpl.java` → `getSchema` L[155, 158]

#### B-83: attestation_generate / attestation_generate.state

- **Guard**: `IsHeadBlockNotTimelyForReorg`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsHeadBlockNotTimelyForReorg) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabledUsingHeader` L[108, 117]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/AttestationDutyBatchSchedulingStrategy.java` → `onHeadUpdate` L[164, 169]

#### B-84: attestation_generate / attestation_generate.state

- **Guard**: `IsBlockInBeaconDBForAttestation`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsBlockInBeaconDBForAttestation) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `consensus-types/blocks/factory.go` → `NewBeaconBlock` L[93, 148]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/blobs/BlockBlobSidecarsTrackerFactory.java` → `create` L[21, 21]

#### B-85: attestation_generate / attestation_generate.state

- **Guard**: `IsBlockRootNilForBootstrap`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsBlockRootNilForBootstrap) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `new_build_context` L[154, 168]
  - prysm: `consensus-types/blocks/proto.go` → `initBlockFromProtoAltair` L[801, 819]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/BeaconBlockAndState.java` → `getBlock` L[29, 31]

#### B-86: attestation_generate / attestation_generate.state

- **Guard**: `IsAttestationPhase0`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsAttestationPhase0) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `execution_engine/src/execution_engine.rs` → `notify_forkchoice_updated` L[182, 199]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `networking/eth2/src/main/java/tech/pegasys/teku/networking/eth2/gossip/forks/GossipForkSubscriptions.java` → `startGossip` L[34, 34]

#### B-87: attestation_generate / attestation_generate.state

- **Guard**: `IsPostAltairState`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsPostAltairState) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `set_graffiti` L[706, 730]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `storage/api/src/main/java/tech/pegasys/teku/storage/api/StorageUpdate.java` → `isEmpty` L[104, 106]

#### B-88: attestation_generate / attestation_generate.state

- **Guard**: `IsAttestationTargetEpochCurrentEpoch`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsAttestationTargetEpochCurrentEpoch) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `fork_choice_control/src/thread_pool.rs` → `spawn` L[78, 81]
  - prysm: `consensus-types/hdiff/state_diff.go` → `diffToState` L[1329, 1435]
  - teku: `services/executionlayer/src/main/java/tech/pegasys/teku/services/executionlayer/ExecutionLayerBlockManagerFactory.java` → `create` L[23, 29]

#### B-89: attestation_generate / attestation_generate.state

- **Guard**: `IsCheckpointStatePresent`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsCheckpointStatePresent) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `attestation_verifier/src/attestation_verifier.rs` → `current_state` L[284, 300]
  - prysm: `beacon-chain/core/helpers/beacon_committee.go` → `UpdateCachedCheckpointToStateRoot` L[584, 598]
  - teku: `networking/eth2/src/main/java/tech/pegasys/teku/networking/eth2/peers/PeerChainValidator.java` → `verifyFinalizedCheckpointsAreTheSame` L[254, 259]

#### B-90: attestation_generate / attestation_generate.state

- **Guard**: `IsStateRootMismatch`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsStateRootMismatch) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `types/src/preset.rs` → `new` L[721, 767]
  - prysm: `beacon-chain/forkchoice/doubly-linked-tree/forkchoice.go` → `IsOptimistic` L[184, 195]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getForkChoiceStrategy` L[81, 81]

#### B-91: attestation_generate / attestation_generate.state

- **Guard**: `IsAttestationEpochOutOfRange`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsAttestationEpochOutOfRange) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/attestation_packer.rs` → `f64_values_are_approximately_equal` L[392, 394]
  - prysm: `proto/prysm/v1alpha1/attestation/aggregation/attestations/maxcover.go` → `filterContained` L[272, 292]
  - teku: `ethereum/spec/src/testFixtures/java/tech/pegasys/teku/spec/propertytest/suppliers/type/DiverseBlobBytesSupplier.java` → `get` L[29, 33]

#### B-92: attestation_generate / attestation_generate.state

- **Guard**: `IsProposerSignatureValid`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (attestation_generate, state, IsProposerSignatureValid) present in grandine but no equivalent in lodestar. | State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - prysm: `beacon-chain/verification/blob.go` → `ValidProposerSignature` L[180, 208]
  - teku: `data/beaconrestapi/src/main/java/tech/pegasys/teku/beaconrestapi/schema/ProposersData.java` → `getJsonTypeDefinition` L[49, 96]

#### B-93: attestation_generate / attestation_generate.state

- **Guard**: `IsPostElectraForkEpoch`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in lighthouse.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `post_merge_state` L[1898, 1902]
  - prysm: `proto/prysm/v1alpha1/attestation.go` → `IsSingle` L[244, 246]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/blockbody/versions/bellatrix/BeaconBlockBodyBuilderBellatrix.java` → `build` L[91, 125]

#### B-94: attestation_generate / attestation_generate.initial

- **Guard**: `IsHeadSlotLagBeyondSyncTolerance`
- **Deviating client(s)**: grandine, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `initial` in workflow `attestation_generate` exists in lighthouse but is missing in grandine. | State category `initial` in workflow `attestation_generate` exists in lighthouse but is missing in lodestar.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabledUsingHeader` L[108, 117]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/blockbody/versions/bellatrix/BlindedBeaconBlockBodyBellatrixImpl.java` → `getSchema` L[155, 158]

#### B-95: attestation_generate / attestation_generate.initial

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Deviating client(s)**: grandine, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `initial` in workflow `attestation_generate` exists in lighthouse but is missing in grandine. | State category `initial` in workflow `attestation_generate` exists in lighthouse but is missing in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - prysm: `beacon-chain/state/state-native/readonly_validator.go` → `WithdrawableEpoch` L[56, 58]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/ValidatorTimingActions.java` → `onValidatorsAdded` L[91, 94]

#### B-96: attestation_generate / attestation_generate.initial

- **Guard**: `IsAttestationWithinInclusionWindow`
- **Deviating client(s)**: grandine, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `initial` in workflow `attestation_generate` exists in lighthouse but is missing in grandine. | State category `initial` in workflow `attestation_generate` exists in lighthouse but is missing in lodestar.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - prysm: `consensus-types/blocks/proto.go` → `initBlindedBlockFromProtoBellatrix` L[899, 917]
  - teku: `validator/api/src/main/java/tech/pegasys/teku/validator/api/ValidatorConfig.java` → `isLocalSlashingProtectionSynchronizedModeEnabled` L[377, 379]

#### B-97: attestation_generate / attestation_generate.processing

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (attestation_generate, processing, IsValidatorSubmissionMissingForEpoch) present in teku but no equivalent in lighthouse. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in grandine. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - prysm: `beacon-chain/state/state-native/readonly_validator.go` → `WithdrawableEpoch` L[56, 58]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/ValidatorTimingActions.java` → `onValidatorsAdded` L[91, 94]

#### B-98: attestation_generate / attestation_generate.processing

- **Guard**: `IsCurrentSlotOrActiveValidatorsEmpty`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (attestation_generate, processing, IsCurrentSlotOrActiveValidatorsEmpty) present in teku but no equivalent in lighthouse. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in grandine. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - prysm: `beacon-chain/verification/error.go` → `IsBlobValidationFailure` L[20, 22]
  - teku: `validator/api/src/main/java/tech/pegasys/teku/validator/api/ValidatorTimingChannel.java` → `onUpdatedValidatorStatuses` L[48, 49]

#### B-99: attestation_generate / attestation_generate.processing

- **Guard**: `IsSlotBeforeOffset`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (attestation_generate, processing, IsSlotBeforeOffset) present in teku but no equivalent in lighthouse. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in grandine. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `types/src/deneb/container_impls.rs` → `with_execution_payload_header_and_kzg_commitments` L[21, 69]
  - prysm: `consensus-types/mock/block.go` → `SetSlot` L[156, 158]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/datacolumns/CurrentSlotProvider.java` → `getCurrentSlot` L[26, 26]

#### B-100: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationPhase0`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (attestation_generate, processing, IsAttestationPhase0) present in teku but no equivalent in lighthouse. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in grandine. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `execution_engine/src/execution_engine.rs` → `notify_forkchoice_updated` L[182, 199]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `networking/eth2/src/main/java/tech/pegasys/teku/networking/eth2/gossip/forks/GossipForkSubscriptions.java` → `startGossip` L[34, 34]

#### B-101: attestation_generate / attestation_generate.processing

- **Guard**: `IsPostAltairState`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (attestation_generate, processing, IsPostAltairState) present in teku but no equivalent in lighthouse. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in grandine. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `set_graffiti` L[706, 730]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `storage/api/src/main/java/tech/pegasys/teku/storage/api/StorageUpdate.java` → `isEmpty` L[104, 106]

#### B-102: attestation_generate / attestation_generate.processing

- **Guard**: `IsRequestRetryWithinMaxAttempts`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (attestation_generate, processing, IsRequestRetryWithinMaxAttempts) present in teku but no equivalent in lighthouse. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in grandine. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `ssz/src/iter.rs` → `max` L[82, 87]
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/beacon/attestations.go` → `ListAttestations` L[60, 116]
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/performance/DefaultPerformanceTracker.java` → `getBlockPerformanceForEpoch` L[221, 255]

#### B-103: attestation_generate / attestation_generate.processing

- **Guard**: `IsRetryAttemptsExhausted`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (attestation_generate, processing, IsRetryAttemptsExhausted) present in teku but no equivalent in lighthouse. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in grandine. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/misc.rs` → `is_prune` L[207, 209]
  - prysm: `beacon-chain/sync/backfill/error.go` → `isRetryable` L[7, 9]
  - teku: `beacon/sync/src/testFixtures/java/tech/pegasys/teku/beacon/sync/forward/multipeer/batches/BatchAssert.java` → `isEmpty` L[70, 74]

#### B-104: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationTargetEpochBeyondCurrentEpoch`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (attestation_generate, processing, IsAttestationTargetEpochBeyondCurrentEpoch) present in teku but no equivalent in lighthouse. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in grandine. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/thread_pool.rs` → `spawn` L[78, 81]
  - prysm: `beacon-chain/node/config.go` → `configureBuilderCircuitBreaker` L[55, 93]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getForkChoiceStrategy` L[81, 81]

#### B-105: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationEpochOutOfRange`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (attestation_generate, processing, IsAttestationEpochOutOfRange) present in teku but no equivalent in lighthouse. | Transition (attestation_generate, processing, IsAttestationEpochOutOfRange) present in lighthouse but no equivalent in teku. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in grandine. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/attestation_packer.rs` → `f64_values_are_approximately_equal` L[392, 394]
  - prysm: `proto/prysm/v1alpha1/attestation/aggregation/attestations/maxcover.go` → `filterContained` L[272, 292]
  - teku: `ethereum/spec/src/testFixtures/java/tech/pegasys/teku/spec/propertytest/suppliers/type/DiverseBlobBytesSupplier.java` → `get` L[29, 33]

#### B-106: attestation_generate / attestation_generate.processing

- **Guard**: `IsNilHeadBlock`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (attestation_generate, processing, IsNilHeadBlock) present in teku but no equivalent in lighthouse. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in grandine. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionBlock` L[60, 80]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/validation/BlobSidecarGossipValidator.java` → `markForEquivocation` L[276, 280]

#### B-107: attestation_generate / attestation_generate.processing

- **Guard**: `IsPostElectraForkEpoch`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (attestation_generate, processing, IsPostElectraForkEpoch) present in teku but no equivalent in lighthouse. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in grandine. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `post_merge_state` L[1898, 1902]
  - prysm: `proto/prysm/v1alpha1/attestation.go` → `IsSingle` L[244, 246]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/blockbody/versions/bellatrix/BeaconBlockBodyBuilderBellatrix.java` → `build` L[91, 125]

#### B-108: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationBitfieldEmpty`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (attestation_generate, processing, IsAttestationBitfieldEmpty) present in teku but no equivalent in lighthouse. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in grandine. | State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in lodestar.
- **Evidence**:
  - grandine: `types/src/preset.rs` → `new` L[912, 919]
  - prysm: `beacon-chain/core/blocks/attestation.go` → `VerifyAttestationNoVerifySignature` L[46, 182]
  - teku: `infrastructure/ssz/generator/src/main/java/tech/pegasys/teku/infrastructure/ssz/containers/ContainerTemplate.java` → `getField0` L[50, 52]

#### B-109: attestation_generate / attestation_generate.mode

- **Guard**: `IsCurrentSlotOrActiveValidatorsEmpty`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `mode` in workflow `attestation_generate` exists in grandine but is missing in lodestar.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - prysm: `beacon-chain/verification/error.go` → `IsBlobValidationFailure` L[20, 22]
  - teku: `validator/api/src/main/java/tech/pegasys/teku/validator/api/ValidatorTimingChannel.java` → `onUpdatedValidatorStatuses` L[48, 49]

#### B-110: attestation_generate / attestation_generate.mode

- **Guard**: `IsAttestationDeadlineReached`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `mode` in workflow `attestation_generate` exists in grandine but is missing in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/utils/AttestationBits.java` → `isFromCommittee` L[85, 85]

#### B-111: attestation_generate / attestation_generate.mode

- **Guard**: `IsTooLateForAttestationCreation`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `mode` in workflow `attestation_generate` exists in grandine but is missing in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - prysm: `beacon-chain/operations/attestations/prepare_forkchoice.go` → `batchForkChoiceAtts` L[60, 109]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/PooledAttestation.java` → `fromValidatableAttestation` L[39, 46]

#### B-112: attestation_generate / attestation_generate.mode

- **Guard**: `IsGenesisTimeZero`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `mode` in workflow `attestation_generate` exists in grandine but is missing in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/attestation_packer.rs` → `time_until_deadline_in_seconds` L[687, 697]
  - prysm: `time/slots/slottime.go` → `VerifyTime` L[160, 179]
  - teku: `networking/p2p/src/main/java/tech/pegasys/teku/networking/p2p/libp2p/gossip/LibP2PGossipNetworkBuilder.java` → `timeProvider` L[218, 221]

#### B-113: attestation_generate / attestation_generate.mode

- **Guard**: `IsAttestationSlotBeforeCurrentSlot`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `mode` in workflow `attestation_generate` exists in grandine but is missing in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - prysm: `beacon-chain/core/transition/trailing_slot_state_cache.go` → `NextSlotState` L[40, 53]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getForkChoiceStrategy` L[81, 81]

#### B-114: attestation_generate / attestation_generate.block

- **Guard**: `IsBlockAlreadyAvailable`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `block` in workflow `attestation_generate` exists in grandine but is missing in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/misc.rs` → `into_blinded` L[76, 90]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionBlock` L[60, 80]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/SignedBlockContainer.java` → `isBlinded` L[50, 52]

#### B-115: attestation_generate / attestation_generate.block

- **Guard**: `IsRangeRequestTimedOut`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `block` in workflow `attestation_generate` exists in grandine but is missing in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/attestation_packer.rs` → `deadline_reached` L[699, 711]
  - prysm: `beacon-chain/execution/engine_client.go` → `isTimeout` L[876, 880]
  - teku: `infrastructure/async/src/main/java/tech/pegasys/teku/infrastructure/async/timed/RepeatingTaskScheduler.java` → `execute` L[136, 145]

#### B-116: attestation_generate / attestation_generate.block

- **Guard**: `IsPostElectraForkEpoch`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `block` in workflow `attestation_generate` exists in grandine but is missing in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `post_merge_state` L[1898, 1902]
  - prysm: `proto/prysm/v1alpha1/attestation.go` → `IsSingle` L[244, 246]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/blockbody/versions/bellatrix/BeaconBlockBodyBuilderBellatrix.java` → `build` L[91, 125]

#### B-117: attestation_generate / attestation_generate.block

- **Guard**: `IsAttestationPhase0`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `block` in workflow `attestation_generate` exists in grandine but is missing in lodestar.
- **Evidence**:
  - grandine: `execution_engine/src/execution_engine.rs` → `notify_forkchoice_updated` L[182, 199]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `networking/eth2/src/main/java/tech/pegasys/teku/networking/eth2/gossip/forks/GossipForkSubscriptions.java` → `startGossip` L[34, 34]

#### B-118: attestation_generate / attestation_generate.block

- **Guard**: `IsPostAltairState`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `block` in workflow `attestation_generate` exists in grandine but is missing in lodestar.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `set_graffiti` L[706, 730]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `storage/api/src/main/java/tech/pegasys/teku/storage/api/StorageUpdate.java` → `isEmpty` L[104, 106]

#### B-119: attestation_generate / attestation_generate.fork

- **Guard**: `IsBlockViable`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `fork` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `fork` in workflow `attestation_generate` exists in grandine but is missing in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_blinded_beacon_block` L[658, 729]
  - prysm: `beacon-chain/sync/validate_beacon_blocks.go` → `hasBadBlock` L[476, 484]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/BeaconBlockAndState.java` → `getBlock` L[29, 31]

#### B-120: attestation_generate / attestation_generate.fork

- **Guard**: `IsForkChoiceErrorMissingProtoArrayBlock`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `fork` in workflow `attestation_generate` exists in grandine but is missing in lighthouse. | State category `fork` in workflow `attestation_generate` exists in grandine but is missing in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `blinded_block_from_beacon_block` L[995, 1045]
  - prysm: `consensus-types/blocks/factory.go` → `NewBeaconBlock` L[93, 148]
  - teku: `ethereum/performance-trackers/src/main/java/tech/pegasys/teku/ethereum/performance/trackers/BlockProductionPerformance.java` → `getAttestationsForBlock` L[132, 132]

#### B-121: attestation_generate / attestation_generate.start

- **Guard**: `IsRequestRetryWithinMaxAttempts`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `ssz/src/iter.rs` → `max` L[82, 87]
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/beacon/attestations.go` → `ListAttestations` L[60, 116]
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/performance/DefaultPerformanceTracker.java` → `getBlockPerformanceForEpoch` L[221, 255]

#### B-122: attestation_generate / attestation_generate.start

- **Guard**: `IsRetryAttemptsExhausted`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/misc.rs` → `is_prune` L[207, 209]
  - prysm: `beacon-chain/sync/backfill/error.go` → `isRetryable` L[7, 9]
  - teku: `beacon/sync/src/testFixtures/java/tech/pegasys/teku/beacon/sync/forward/multipeer/batches/BatchAssert.java` → `isEmpty` L[70, 74]

#### B-123: attestation_generate / attestation_generate.start

- **Guard**: `IsOptimisticHead`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabledUsingHeader` L[108, 117]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/client/ChainHead.java` → `create` L[46, 52]

#### B-124: attestation_generate / attestation_generate.start

- **Guard**: `IsHeadSlotLagBeyondSyncTolerance`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabledUsingHeader` L[108, 117]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/blockbody/versions/bellatrix/BlindedBeaconBlockBodyBellatrixImpl.java` → `getSchema` L[155, 158]

#### B-125: attestation_generate / attestation_generate.start

- **Guard**: `IsRpcErrorSyncRequest`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `handle_aggregate_and_proof` L[956, 1124]
  - prysm: `beacon-chain/rpc/core/errors.go` → `ErrorReasonToHTTP` L[40, 54]
  - teku: `validator/remote/src/main/java/tech/pegasys/teku/validator/remote/FailoverValidatorApiHandler.java` → `makeRequestToFailoversUntilSuccess` L[442, 450]

#### B-126: attestation_generate / attestation_generate.start

- **Guard**: `IsForwardSynced`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/conversion.rs` → `current_state` L[113, 129]
  - prysm: `api/server/structs/conversions_block.go` → `ToConsensus` L[2531, 2774]
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `isSyncActive` L[772, 775]

#### B-127: attestation_generate / attestation_generate.start

- **Guard**: `IsValidatorNotYetActivated`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - prysm: `beacon-chain/state/state-native/readonly_validator.go` → `NewValidator` L[26, 34]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/OwnedValidatorStatusProvider.java` → `onValidatorsAdded` L[122, 125]

#### B-128: attestation_generate / attestation_generate.start

- **Guard**: `HasEmptyTodo`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `start` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/tasks.rs` → `run` L[114, 183]
  - prysm: `api/server/structs/conversions_block.go` → `ToConsensus` L[2531, 2774]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/hashtree/traversal/BreadthFirstTraversalTreeIterator.java` → `hasNext` L[35, 38]

#### B-129: attestation_generate / attestation_generate.waiting

- **Guard**: `IsTooLateForAttestationCreation`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `waiting` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `waiting` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `waiting` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - prysm: `beacon-chain/operations/attestations/prepare_forkchoice.go` → `batchForkChoiceAtts` L[60, 109]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/PooledAttestation.java` → `fromValidatableAttestation` L[39, 46]

#### B-130: attestation_generate / attestation_generate.waiting

- **Guard**: `IsAttestationDeadlineReached`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `waiting` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `waiting` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `waiting` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/utils/AttestationBits.java` → `isFromCommittee` L[85, 85]

#### B-131: attestation_generate / attestation_generate.waiting

- **Guard**: `IsTickStartOfSlot`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `waiting` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `waiting` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `waiting` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/queries.rs` → `checkpoint_state` L[174, 176]
  - prysm: `consensus-types/mock/block.go` → `SetSlot` L[156, 158]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/datacolumns/CurrentSlotProvider.java` → `getCurrentSlot` L[26, 26]

#### B-132: attestation_generate / attestation_generate.waiting

- **Guard**: `IsAttestationTimelyForPropagation`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `waiting` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `waiting` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `waiting` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `p2p/src/sync_committee_subnets.rs` → `subscribe_to_all_if_needed` L[130, 140]
  - prysm: `beacon-chain/sync/initial-sync/fsm.go` → `setState` L[151, 157]
  - teku: `ethereum/executionclient/src/main/java/tech/pegasys/teku/ethereum/executionclient/web3j/Web3jClientBuilder.java` → `timeProvider` L[66, 69]

#### B-133: attestation_generate / attestation_generate.signing

- **Guard**: `IsAttestationSignatureVerificationFailedForSlasher`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `signing` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `signing` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `signing` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - prysm: `consensus-types/mock/block.go` → `SetSignature` L[33, 35]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/AttestationManager.java` → `doStop` L[296, 299]

#### B-134: attestation_generate / attestation_generate.signing

- **Guard**: `IsContextCancelled`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `signing` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `signing` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `signing` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `types/src/preset.rs` → `new` L[996, 1004]
  - prysm: `monitoring/tracing/trace/span.go` → `NewContext` L[29, 34]
  - teku: `validator/api/src/main/java/tech/pegasys/teku/validator/api/ValidatorConfig.java` → `isLocalSlashingProtectionSynchronizedModeEnabled` L[377, 379]

#### B-135: attestation_generate / attestation_generate.signing

- **Guard**: `IsProposerSignatureValid`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: State category `signing` in workflow `attestation_generate` exists in teku but is missing in grandine. | State category `signing` in workflow `attestation_generate` exists in teku but is missing in lighthouse. | State category `signing` in workflow `attestation_generate` exists in teku but is missing in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - prysm: `beacon-chain/verification/blob.go` → `ValidProposerSignature` L[180, 208]
  - teku: `data/beaconrestapi/src/main/java/tech/pegasys/teku/beaconrestapi/schema/ProposersData.java` → `getJsonTypeDefinition` L[49, 96]

#### B-136: attestation_generate / attestation_generate.init

- **Guard**: `IsReorgDetected`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `init` in workflow `attestation_generate` exists in lodestar but is missing in grandine. | State category `init` in workflow `attestation_generate` exists in lodestar but is missing in lighthouse.
- **Evidence**:
  - grandine: `slashing_protection/src/lib.rs` → `build_in_memory_slashing_protector` L[1126, 1132]
  - prysm: `consensus-types/blocks/factory.go` → `NewSignedBeaconBlock` L[33, 90]
  - teku: `validator/api/src/main/java/tech/pegasys/teku/validator/api/ValidatorConfig.java` → `isLocalSlashingProtectionSynchronizedModeEnabled` L[696, 701]

#### B-137: attestation_generate / attestation_generate.init

- **Guard**: `IsAttestationDeadlineReached`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `init` in workflow `attestation_generate` exists in lodestar but is missing in grandine. | State category `init` in workflow `attestation_generate` exists in lodestar but is missing in lighthouse.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/utils/AttestationBits.java` → `isFromCommittee` L[85, 85]

#### B-138: attestation_generate / attestation_generate.init

- **Guard**: `IsChainReorgEventReceiverPresent`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `init` in workflow `attestation_generate` exists in lodestar but is missing in grandine. | State category `init` in workflow `attestation_generate` exists in lodestar but is missing in lighthouse.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - prysm: `proto/prysm/v1alpha1/beacon_chain.pb.go` → `NewBeaconChainClient` L[4709, 4711]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/ValidatorClientService.java` → `doStart` L[615, 661]

#### B-139: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in grandine. | State category `error` in workflow `attestation_generate` exists in lodestar but is missing in lighthouse.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - prysm: `beacon-chain/state/state-native/readonly_validator.go` → `WithdrawableEpoch` L[56, 58]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/ValidatorTimingActions.java` → `onValidatorsAdded` L[91, 94]

#### B-140: block_generate / block_generate.decision

- **Guard**: `IsPreBellatrixBlock`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: State category `decision` in workflow `block_generate` exists in prysm but is missing in grandine.
- **Evidence**:
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsPreBellatrixVersion` L[120, 122]

#### B-141: block_generate / block_generate.processing

- **Guard**: `IsNilProposerSlashing`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (block_generate, processing, IsNilProposerSlashing) present in prysm but no equivalent in lodestar.
- **Evidence**:
  - prysm: `beacon-chain/core/blocks/proposer_slashing.go` → `ProcessProposerSlashingNoVerify` L[108, 118]

#### B-142: aggregate / aggregate.is_aggregator|aggregate.wait_for_aggregation_slot|aggregate.fetch_best_aggregate

- **Guard**: `IsTooLateForAttestationCreation`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine checks IsTooLateForAttestationCreation before aggregation in two places (aggregate.is_aggregator → aggregate.aggregation_skipped, aggregate.wait_for_aggregation_slot → aggregate.aggregation_skipped), skipping the entire aggregation process if it's too late. Lighthouse checks IsAttestationDeadlineReached (aggregate.aggregator_selected → aggregate.fetching_aggregate) but proceeds to fetch the aggregate anyway — the deadline check triggers the fetch rather than skipping it. Teku, Prysm, and Lodestar have no equivalent attestation-deadline guard before aggregation. This means Grandine will skip publishing aggregates if the deadline has passed, while Prysm, Teku, and Lodestar may publish late aggregates that could be rejected by peers or cause network overhead.
- **⚠️ Security Note**: Inconsistent deadline handling means that at certain slot timings, Grandine will refuse to publish an aggregate that other clients (Prysm, Teku, Lodestar) still attempt to publish. If Grandine is the designated aggregator, the aggregate may never be published, causing attestation inclusion failures and potentially affecting finality if repeated. Conversely, clients that publish late aggregates waste bandwidth and may trigger peer scoring penalties on networks where peers reject late messages. An attacker controlling timing (e.g., via NTP manipulation) could exploit this to selectively suppress aggregation from Grandine nodes.

#### B-143: aggregate / aggregate.check_empty_aggregate

- **Guard**: `IsAttestationBitfieldEmpty`
- **Deviating client(s)**: grandine, lodestar, lighthouse, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly checks IsAttestationBitfieldEmpty in aggregate.check_empty_aggregate and transitions to aggregate.reject_empty_aggregate (error terminal) if the aggregate bitfield is empty — rejecting empty aggregates as invalid. In contrast, Prysm's gossip path checks IsAttestationBitfieldEmpty in aggregate.gossip_validate_bitfield_length and transitions to gossip_reject, which is also a rejection but through a different path. Lodestar checks IsAttestationBitfieldEmpty in aggregate.compute_aggregate and transitions to not_aggregator (effectively skipping). Lighthouse and Teku do not show an explicit empty-bitfield check in their aggregate paths. This means Grandine treats empty aggregates as errors (reject_empty_aggregate), Prysm treats them as gossip rejections, Lodestar treats them as 'not aggregator' (skipping), and Lighthouse/Teku may not explicitly check at all.
- **⚠️ Security Note**: The inconsistency in empty-bitfield handling means that an attacker sending an aggregate-and-proof with an empty aggregation bitfield will get different responses: Grandine rejects with error, Prysm rejects via gossip, Lodestar silently skips, and Lighthouse/Teku may process it further (if no explicit check exists). While empty aggregates are unlikely to affect consensus directly (they carry no attestation weight), the inconsistent handling could be used as a fingerprinting vector to identify client implementations on the network, aiding targeted attacks.
- **Evidence**:
  - prysm: `beacon-chain/sync/validate_aggregate_proof.go` → `validateAggregatedAtt` L[194, 197]
  - grandine: `validator/src/validator.rs` → `publish_aggregates_and_proofs` L[1300, 1320]
  - lodestar: `packages/beacon-node/src/chain/validation/aggregateAndProof.ts` → `validateAggregateAndProof` L[204, 218]

#### B-144: execute_layer_relation / execute_layer_relation.init

- **Guard**: `IsCurrentSlotBeforeBellatrixForkEpoch`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in lighthouse. | State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in lodestar. | State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `complete_partial_beacon_block` L[5426, 5840]
  - lodestar: `packages/types/src/utils/typeguards.ts` → `isBlindedBeaconBlockBody` L[54, 58]
  - prysm: `proto/engine/v1/execution_engine.pb.go` → `ProtoMessage` L[631, 631]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getForkChoiceStrategy` L[81, 81]

#### B-145: execute_layer_relation / execute_layer_relation.init

- **Guard**: `IsExecutionEnabled`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in lighthouse. | State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in lodestar. | State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `noop` L[2272, 2277]
  - lodestar: `packages/beacon-node/src/network/peers/score/score.ts` → `isCoolingDown` L[173, 175]
  - prysm: `proto/engine/v1/execution_engine.pb.go` → `GetShouldOverrideBuilder` L[777, 782]
  - teku: `data/beaconrestapi/src/main/java/tech/pegasys/teku/beaconrestapi/RestApiBuilderAddon.java` → `isEnabled` L[20, 20]

#### B-146: execute_layer_relation / execute_layer_relation.init

- **Guard**: `IsExecutionPayloadPreMerge`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in lighthouse. | State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in lodestar. | State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `noop` L[2272, 2277]
  - lodestar: `packages/beacon-node/src/execution/engine/index.ts` → `getExecutionEngineFromBackend` L[22, 28]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionBuilderModule.java` → `isTransitionNotFinalized` L[355, 357]

#### B-147: execute_layer_relation / execute_layer_relation.init

- **Guard**: `IsNilBeaconBlockBody`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: grandine, prysm, teku
- **Description**: State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `execution_engine/src/execution_engine.rs` → `notify_new_payload` L[201, 211]
  - lighthouse: `slasher/src/block_queue.rs` → `queue` L[11, 13]
  - lodestar: `packages/beacon-node/src/network/processor/gossipHandlers.ts` → `getSequentialHandlers` L[127, 822]
  - prysm: `consensus-types/mock/block.go` → `Body` L[112, 114]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/block/BlockImporter.java` → `notifyBlockOperationSubscribers` L[224, 241]

#### B-148: execute_layer_relation / execute_layer_relation.init

- **Guard**: `IsNilHeadBlockForForkchoiceUpdate`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: grandine, prysm, teku
- **Description**: State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `init` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `execution_engine/src/execution_engine.rs` → `notify_forkchoice_updated` L[240, 248]
  - lighthouse: `beacon_node/http_api/tests/interactive_tests.rs` → `insert` L[144, 149]
  - lodestar: `packages/beacon-node/src/execution/engine/mock.ts` → `notifyForkchoiceUpdate` L[211, 384]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabledUsingHeader` L[108, 117]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/forkchoice/ForkChoiceUpdatedResultSubscriber.java` → `onForkChoiceUpdatedResult` L[25, 26]

#### B-149: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsForkDenebOrLater`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in lighthouse. | State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in lodestar. | State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - lodestar: `packages/types/src/utils/typeguards.ts` → `isBlindedBeaconBlockBody` L[54, 58]
  - prysm: `consensus-types/blocks/proto.go` → `initBlindedBlockBodyFromProtoDeneb` L[1209, 1235]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_block_reward.rs` → `compute_beacon_block_attestation_reward_altair_deneb` L[252, 310]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getForkChoiceStrategy` L[81, 81]

#### B-150: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsExecutionEnabled`
- **Deviating client(s)**: grandine, lodestar, teku
- **All clients involved**: grandine, lodestar, prysm, teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in lodestar. | State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - lodestar: `packages/beacon-node/src/network/peers/score/score.ts` → `isCoolingDown` L[173, 175]
  - teku: `data/beaconrestapi/src/main/java/tech/pegasys/teku/beaconrestapi/RestApiBuilderAddon.java` → `isEnabled` L[20, 20]

#### B-151: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsExecutionPayloadValid`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: grandine, prysm, teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `is_registered_validator` L[186, 188]
  - lodestar: `packages/beacon-node/src/execution/engine/mock.ts` → `getPayloadV1` L[393, 397]
  - teku: `ethereum/executionclient/src/main/java/tech/pegasys/teku/ethereum/executionclient/ExecutionEngineClient.java` → `getPayloadV1` L[49, 49]

#### B-152: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsExecutionLayerSyncing`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: grandine, prysm, teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - lodestar: `packages/fork-choice/src/forkChoice/forkChoice.ts` → `onBlock` L[577, 762]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionBuilderModule.java` → `isTransitionNotFinalized` L[355, 357]

#### B-153: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsInvalidAncestorOfValidPayload`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: grandine, prysm, teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/validatorMonitor.ts` → `scrapeMetrics` L[736, 817]
  - prysm: `beacon-chain/state/state-native/readonly_validator.go` → `EffectiveBalance` L[38, 40]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/loader/SlashingProtectionLogger.java` → `logOutdatedProtectedValidators` L[113, 123]

#### B-154: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsPayloadBlockHashMismatch`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - prysm: `proto/engine/v1/execution_engine.pb.go` → `GetSafeBlockHash` L[1570, 1575]

#### B-155: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsForkchoiceStateHeadBlockHashZero`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `accept_block` L[2068, 2398]

#### B-156: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsPayloadStatusValid`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]

#### B-157: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsHeadNilForOptimisticCheck`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine.
- **Evidence**:
  - prysm: `proto/engine/v1/execution_engine.pb.go` → `GetHeadBlockHash` L[1563, 1568]

#### B-158: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsOptimisticBlock`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: grandine, prysm, teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_blinded_beacon_block` L[658, 729]
  - lodestar: `packages/state-transition/src/util/execution.ts` → `isExecutionBlockBodyType` L[80, 84]
  - prysm: `beacon-chain/sync/initial-sync/blocks_fetcher.go` → `sortedBlockWithVerifiedBlobSlice` L[502, 513]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyForkChoiceStrategy.java` → `isOptimistic` L[50, 50]

#### B-159: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsContextCancelled`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/network/peers/score/score.ts` → `isCoolingDown` L[173, 175]
  - prysm: `monitoring/tracing/trace/span.go` → `NewContext` L[29, 34]

#### B-160: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsForkChoiceStrategyMissing`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine.
- **Evidence**:
  - prysm: `proto/engine/v1/execution_engine.pb.go` → `ProtoMessage` L[1544, 1544]

#### B-161: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsBlockViable`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine.
- **Evidence**:
  - prysm: `beacon-chain/rpc/eth/shared/errors.go` → `WriteBlockFetchError` L[31, 51]

#### B-162: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `HasReorgedFromOriginalHead`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `reorganized` L[3386, 3389]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabledUsingHeader` L[108, 117]

#### B-163: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsMerkleizeCountOverLimit`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in grandine.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/attestation_packer.rs` → `select_max_cover_attestation_integer_programming` L[400, 533]
  - prysm: `beacon-chain/sync/initial-sync/blocks_fetcher.go` → `newBlocksFetcher` L[146, 182]

#### B-164: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsPostElectraForkEpoch`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/blockbody/versions/bellatrix/BeaconBlockBodyBuilderBellatrix.java` → `build` L[91, 125]

#### B-165: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsNilBeaconBlockBody`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/block/BlockImporter.java` → `notifyBlockOperationSubscribers` L[224, 241]

#### B-166: execute_layer_relation / execute_layer_relation.processing

- **Guard**: `IsExecutionPayloadInvalid`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: State category `processing` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - teku: `ethereum/executionclient/src/main/java/tech/pegasys/teku/ethereum/executionclient/ExecutionEngineClient.java` → `getPayloadV1` L[49, 49]

#### B-167: execute_layer_relation / execute_layer_relation.vulnerability

- **Guard**: `IsInvalidAncestorOfValidPayload`
- **Deviating client(s)**: grandine, lodestar, teku
- **All clients involved**: grandine, lodestar, prysm, teku
- **Description**: State category `vulnerability` in workflow `execute_layer_relation` exists in prysm but is missing in grandine. | State category `vulnerability` in workflow `execute_layer_relation` exists in prysm but is missing in lodestar. | State category `vulnerability` in workflow `execute_layer_relation` exists in prysm but is missing in teku.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_attestation` L[1420, 1569]
  - lighthouse: `testing/web3signer_tests/src/lib.rs` → `new` L[317, 383]
  - prysm: `beacon-chain/state/state-native/readonly_validator.go` → `EffectiveBalance` L[38, 40]
  - lodestar: `packages/beacon-node/src/chain/validatorMonitor.ts` → `scrapeMetrics` L[736, 817]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/loader/SlashingProtectionLogger.java` → `logOutdatedProtectedValidators` L[113, 123]

#### B-168: execute_layer_relation / execute_layer_relation.mode

- **Guard**: `IsExecutionPayloadPreMerge`
- **Deviating client(s)**: grandine, lodestar, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, mode, IsExecutionPayloadPreMerge) present in teku but no equivalent in grandine. | State category `mode` in workflow `execute_layer_relation` exists in grandine, lighthouse, teku but is missing in lodestar. | State category `mode` in workflow `execute_layer_relation` exists in grandine, lighthouse, teku but is missing in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - lodestar: `packages/beacon-node/src/execution/engine/index.ts` → `getExecutionEngineFromBackend` L[22, 28]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionBuilderModule.java` → `isTransitionNotFinalized` L[355, 357]
  - prysm: `proto/engine/v1/execution_engine.pb.go` → `ProtoMessage` L[1122, 1122]

#### B-169: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `IsPostElectraForkEpoch`
- **Deviating client(s)**: grandine, prysm
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, exec, IsPostElectraForkEpoch) present in lodestar but no equivalent in grandine. | State category `exec` in workflow `execute_layer_relation` exists in grandine, lighthouse, lodestar, teku but is missing in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `post_merge_state` L[1898, 1902]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `produce_block_on_state` L[5048, 5179]
  - lodestar: `packages/types/src/utils/typeguards.ts` → `isBlindedBeaconBlockBody` L[54, 58]
  - prysm: `consensus-types/blocks/proto.go` → `initBlindedBlockBodyFromProtoElectra` L[1348, 1379]

#### B-170: execute_layer_relation / execute_layer_relation.boundary

- **Guard**: `IsCurrentSlotBeforeBellatrixForkEpoch`
- **Deviating client(s)**: grandine, prysm, teku
- **All clients involved**: grandine, lighthouse, prysm, teku
- **Description**: State category `boundary` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine. | State category `boundary` in workflow `execute_layer_relation` exists in lighthouse but is missing in prysm. | State category `boundary` in workflow `execute_layer_relation` exists in lighthouse but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `complete_partial_beacon_block` L[5426, 5840]
  - lodestar: `packages/types/src/utils/typeguards.ts` → `isBlindedBeaconBlockBody` L[54, 58]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getForkChoiceStrategy` L[81, 81]
  - prysm: `proto/engine/v1/execution_engine.pb.go` → `ProtoMessage` L[631, 631]

#### B-171: execute_layer_relation / execute_layer_relation.boundary

- **Guard**: `ShouldOverrideForkChoiceUpdate`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lighthouse
- **Description**: State category `boundary` in workflow `execute_layer_relation` exists in lighthouse but is missing in grandine.
- **Evidence**:
  - grandine: `eth1_api/src/execution_service.rs` → `run` L[39, 142]

#### B-172: execute_layer_relation / execute_layer_relation.validation

- **Guard**: `IsPayloadStatusValid`
- **Deviating client(s)**: lighthouse, prysm
- **All clients involved**: lighthouse, prysm, teku
- **Description**: Transition (execute_layer_relation, validation, IsPayloadStatusValid) present in teku but no equivalent in lighthouse. | State category `validation` in workflow `execute_layer_relation` exists in lighthouse, teku but is missing in prysm.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - lighthouse: `validator_client/slashing_protection/src/slashing_database.rs` → `get_validator_id_ignoring_status` L[299, 308]
  - lodestar: `packages/beacon-node/src/execution/engine/mock.ts` → `getPayloadV1` L[393, 397]
  - teku: `ethereum/executionclient/src/main/java/tech/pegasys/teku/ethereum/executionclient/ExecutionEngineClient.java` → `getPayloadV2` L[51, 51]
  - prysm: `beacon-chain/execution/engine_client.go` → `GetPayload` L[293, 314]

#### B-173: execute_layer_relation / execute_layer_relation.network

- **Guard**: `IsCurrentSlotBeforeBellatrixForkEpoch`
- **Deviating client(s)**: lighthouse, prysm, teku
- **All clients involved**: grandine, lighthouse, prysm, teku
- **Description**: State category `network` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse. | State category `network` in workflow `execute_layer_relation` exists in grandine but is missing in prysm. | State category `network` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `complete_partial_beacon_block` L[5426, 5840]
  - lodestar: `packages/types/src/utils/typeguards.ts` → `isBlindedBeaconBlockBody` L[54, 58]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getForkChoiceStrategy` L[81, 81]
  - prysm: `proto/engine/v1/execution_engine.pb.go` → `ProtoMessage` L[631, 631]

#### B-174: execute_layer_relation / execute_layer_relation.network

- **Guard**: `IsExecutionEnabled`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse
- **Description**: State category `network` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]

#### B-175: execute_layer_relation / execute_layer_relation.state

- **Guard**: `IsBlockAtHead`
- **Deviating client(s)**: lighthouse, teku
- **All clients involved**: grandine, lighthouse, teku
- **Description**: State category `state` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse. | State category `state` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - lighthouse: `common/eth2/src/types.rs` → `from` L[1847, 1852]
  - lodestar: `packages/beacon-node/src/chain/seenCache/seenGossipBlockInput.ts` → `getByBlob` L[216, 274]
  - prysm: `proto/engine/v1/execution_engine.pb.go` → `GetBlockNumber` L[876, 881]
  - teku: `data/beaconrestapi/src/main/java/tech/pegasys/teku/beaconrestapi/handlers/v1/events/HeadEvent.java` → `getBlock` L[91, 93]

#### B-176: execute_layer_relation / execute_layer_relation.state

- **Guard**: `IsNotNewHead`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse
- **Description**: State category `state` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse.
- **Evidence**:
  - grandine: `execution_engine/src/execution_engine.rs` → `notify_forkchoice_updated` L[73, 88]

#### B-177: execute_layer_relation / execute_layer_relation.state

- **Guard**: `IsOptimisticBlock`
- **Deviating client(s)**: lighthouse, teku
- **All clients involved**: grandine, lighthouse, teku
- **Description**: State category `state` in workflow `execute_layer_relation` exists in grandine but is missing in lighthouse. | State category `state` in workflow `execute_layer_relation` exists in grandine but is missing in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_blinded_beacon_block` L[658, 729]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyForkChoiceStrategy.java` → `isOptimistic` L[50, 50]

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (226)

#### B-178: initial_sync / initial_sync.mode

- **Guard**: `IsContextCancelled`
- **Deviating client(s)**: prysm
- **All clients involved**: lodestar, prysm
- **Description**: Transition (initial_sync, mode, IsContextCancelled) present in prysm but no equivalent in lodestar.
- **Evidence**:
  - prysm: `monitoring/tracing/trace/span.go` → `NewContext` L[29, 34]

#### B-179: initial_sync / initial_sync.mode

- **Guard**: `IsBlockBatchLimitExceedsMaxRequestBlocks`
- **Deviating client(s)**: prysm
- **All clients involved**: lodestar, prysm
- **Description**: Transition (initial_sync, mode, IsBlockBatchLimitExceedsMaxRequestBlocks) present in prysm but no equivalent in lodestar.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/blocks_fetcher.go` → `newBlocksFetcher` L[146, 182]

#### B-180: initial_sync / initial_sync.mode

- **Guard**: `IsHeadSlotBeyondHighestFinalizedSlot`
- **Deviating client(s)**: prysm
- **All clients involved**: lodestar, prysm
- **Description**: Transition (initial_sync, mode, IsHeadSlotBeyondHighestFinalizedSlot) present in prysm but no equivalent in lodestar.
- **Evidence**:
  - prysm: `beacon-chain/blockchain/head.go` → `setHead` L[207, 224]

#### B-181: initial_sync / initial_sync.mode

- **Guard**: `IsShouldReSync`
- **Deviating client(s)**: prysm
- **All clients involved**: lodestar, prysm
- **Description**: Transition (initial_sync, mode, IsShouldReSync) present in prysm but no equivalent in lodestar.
- **Evidence**:
  - prysm: `beacon-chain/sync/rpc_status.go` → `shouldReSync` L[127, 135]

#### B-182: initial_sync / initial_sync.mode

- **Guard**: `IsMultiPeerSyncEnabled`
- **Deviating client(s)**: teku
- **All clients involved**: lodestar, teku
- **Description**: Transition (initial_sync, mode, IsMultiPeerSyncEnabled) present in teku but no equivalent in lodestar.
- **Evidence**:
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/SyncConfig.java` → `isMultiPeerSyncEnabled` L[79, 81]

#### B-183: initial_sync / initial_sync.mode

- **Guard**: `IsForwardSynced`
- **Deviating client(s)**: teku
- **All clients involved**: lodestar, teku
- **Description**: Transition (initial_sync, mode, IsForwardSynced) present in teku but no equivalent in lodestar.
- **Evidence**:
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/SyncService.java` → `getForwardSync` L[29, 29]

#### B-184: initial_sync / initial_sync.mode

- **Guard**: `IsNetworkStateNotRunning`
- **Deviating client(s)**: teku
- **All clients involved**: lodestar, teku
- **Description**: Transition (initial_sync, mode, IsNetworkStateNotRunning) present in teku but no equivalent in lodestar.
- **Evidence**:
  - teku: `infrastructure/serviceutils/src/main/java/tech/pegasys/teku/service/serviceutils/Service.java` → `isRunning` L[53, 56]

#### B-185: initial_sync / initial_sync.peer

- **Guard**: `IsHeadSlotBeyondHighestFinalizedSlot`
- **Deviating client(s)**: teku
- **All clients involved**: lodestar, teku
- **Description**: Transition (initial_sync, peer, IsHeadSlotBeyondHighestFinalizedSlot) present in teku but no equivalent in lodestar.
- **Evidence**:
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/singlepeer/SyncManager.java` → `isPeerHeadSlotAhead` L[305, 314]

#### B-186: initial_sync / initial_sync.sync

- **Guard**: `IsHeadSlotLagBeyondSyncTolerance`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (initial_sync, sync, IsHeadSlotLagBeyondSyncTolerance) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `types/src/phase0/container_impls.rs` → `with_signature` L[10, 15]

#### B-187: initial_sync / initial_sync.network

- **Guard**: `IsRequestCountZero`
- **Deviating client(s)**: teku
- **All clients involved**: lodestar, teku
- **Description**: Transition (initial_sync, network, IsRequestCountZero) present in teku but no equivalent in lodestar.
- **Evidence**:
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/historical/HistoricalBatchFetcher.java` → `shouldRetryBlocksAndBlobSidecarsByRangeRequest` L[257, 259]

#### B-188: initial_sync / initial_sync.block

- **Guard**: `IsBlocksToImportEmpty`
- **Deviating client(s)**: teku
- **All clients involved**: lodestar, teku
- **Description**: Transition (initial_sync, block, IsBlocksToImportEmpty) present in teku but no equivalent in lodestar.
- **Evidence**:
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/historical/HistoricalBatchFetcher.java` → `getStartSlot` L[434, 440]

#### B-189: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsWeakSubjectivityCheckpointConfigured) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsWeakSubjectivityCheckpointConfigured) present in lighthouse but no equivalent in lodestar.
- **Evidence**:
  - grandine: `p2p/src/subnet_service.rs` → `on_slot` L[105, 128]
  - lodestar: `packages/state-transition/src/util/rootCache.ts` → `constructor` L[15, 18]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/server/kvstore/dataaccess/KvStoreCombinedDao.java` → `getWeakSubjectivityCheckpoint` L[104, 104]

#### B-190: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsWeakSubjectivityAlreadyVerified`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsWeakSubjectivityAlreadyVerified) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsWeakSubjectivityAlreadyVerified) present in lodestar but no equivalent in lighthouse.
- **Evidence**:
  - grandine: `fork_choice_control/src/block_processor.rs` → `validate_block` L[199, 266]
  - lodestar: `packages/state-transition/src/util/execution.ts` → `isExecutionEnabled` L[29, 43]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabled` L[89, 104]

#### B-191: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsHistoricalStateDatastoreDisabled`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsHistoricalStateDatastoreDisabled) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsHistoricalStateDatastoreDisabled) present in lodestar but no equivalent in lighthouse.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `track_collection_metrics` L[3894, 3981]
  - lodestar: `packages/beacon-node/src/chain/stateCache/persistentCheckpointsCache.ts` → `isCachedBeaconState` L[877, 881]
  - prysm: `beacon-chain/rpc/service.go` → `NewService` L[132, 331]

#### B-192: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsApiNon200Response`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsApiNon200Response) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsApiNon200Response) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsApiNon200Response) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/subnet_service.rs` → `on_slot` L[105, 128]
  - lodestar: `packages/beacon-node/src/sync/sync.ts` → `close` L[80, 86]
  - prysm: `api/client/errors.go` → `Non200Err` L[28, 43]

#### B-193: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsStateRootMismatch`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsStateRootMismatch) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsStateRootMismatch) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsStateRootMismatch) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/extra_tests.rs` → `does_not_unload_states_that_may_become_anchors` L[664, 713]
  - lodestar: `packages/beacon-node/src/chain/forkChoice/index.ts` → `initializeForkChoiceFromUnfinalizedState` L[160, 288]
  - prysm: `proto/dbval/dbval.pb.go` → `GetOriginRoot` L[93, 98]

#### B-194: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsNoPeersAvailable`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsNoPeersAvailable) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsNoPeersAvailable) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsNoPeersAvailable) present in lighthouse but no equivalent in lodestar. | Transition (checkpoint_sync, mode, IsNoPeersAvailable) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `eth1_api/src/execution_service.rs` → `run` L[39, 142]
  - lodestar: `packages/types/src/utils/typeguards.ts` → `isBlindedBeaconBlockBody` L[54, 58]
  - prysm: `consensus-types/mock/block.go` → `IsBlinded` L[120, 122]

#### B-195: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsChainToSyncSelected`
- **Deviating client(s)**: grandine, lighthouse
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsChainToSyncSelected) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsChainToSyncSelected) present in lodestar but no equivalent in lighthouse.
- **Evidence**:
  - grandine: `fork_choice_control/src/block_processor.rs` → `validate_block` L[199, 266]
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `isSyncing` L[258, 260]
  - prysm: `proto/prysm/v1alpha1/beacon_chain.pb.go` → `NewBeaconChainClient` L[4709, 4711]

#### B-196: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsNetworkStateNotRunning`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsNetworkStateNotRunning) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsNetworkStateNotRunning) present in grandine but no equivalent in lodestar. | Transition (checkpoint_sync, mode, IsNetworkStateNotRunning) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsNetworkStateNotRunning) present in lodestar but no equivalent in teku. | Transition (checkpoint_sync, mode, IsNetworkStateNotRunning) present in teku but no equivalent in lodestar.
- **Evidence**:
  - grandine: `metrics/src/service.rs` → `run` L[84, 260]
  - lodestar: `packages/state-transition/src/util/weakSubjectivity.ts` → `isWithinWeakSubjectivityPeriod` L[153, 164]
  - prysm: `beacon-chain/core/helpers/weak_subjectivity.go` → `IsWithinWeakSubjectivityPeriod` L[123, 148]

#### B-197: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsFinalizedCheckpointPresent`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsFinalizedCheckpointPresent) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsFinalizedCheckpointPresent) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsFinalizedCheckpointPresent) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `http_api/src/standard.rs` → `state_finality_checkpoints` L[552, 572]
  - lodestar: `packages/cli/src/cmds/beacon/initBeaconState.ts` → `initAndVerifyWeakSubjectivityState` L[34, 86]
  - prysm: `proto/eth/v1/events.pb.go` → `GetExecutionOptimistic` L[340, 345]

#### B-198: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `HasNoLastBackSyncedBlock`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, HasNoLastBackSyncedBlock) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, HasNoLastBackSyncedBlock) present in grandine but no equivalent in lodestar. | Transition (checkpoint_sync, mode, HasNoLastBackSyncedBlock) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, HasNoLastBackSyncedBlock) present in lighthouse but no equivalent in lodestar. | Transition (checkpoint_sync, mode, HasNoLastBackSyncedBlock) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_block` L[1001, 1070]
  - lodestar: `packages/beacon-node/src/chain/chain.ts` → `produceBlockWrapper` L[714, 789]
  - prysm: `beacon-chain/sync/backfill/status.go` → `recoverLegacy` L[117, 141]

#### B-199: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBackfillSyncAborted`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsBackfillSyncAborted) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsBackfillSyncAborted) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsBackfillSyncAborted) present in lighthouse but no equivalent in lodestar. | Transition (checkpoint_sync, mode, IsBackfillSyncAborted) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - lodestar: `packages/beacon-node/src/chain/archiveStore/utils/updateBackfillRange.ts` → `updateBackfillRange` L[16, 50]
  - prysm: `beacon-chain/db/kv/finalized_block_roots.go` → `BackfillFinalizedIndex` L[170, 241]

#### B-200: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsSlotAtGenesisSlot`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsSlotAtGenesisSlot) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsSlotAtGenesisSlot) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsSlotAtGenesisSlot) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `compute_proposer_indices` L[149, 154]
  - lodestar: `packages/validator/src/util/clock.ts` → `getCurrentEpoch` L[70, 72]
  - prysm: `proto/dbval/dbval.pb.go` → `GetOriginSlot` L[86, 91]

#### B-201: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsCustodyBackfillAtGenesisSlot`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsCustodyBackfillAtGenesisSlot) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsCustodyBackfillAtGenesisSlot) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsCustodyBackfillAtGenesisSlot) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/misc.rs` → `phase` L[93, 98]
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `fastBackfillDb` L[654, 744]
  - prysm: `consensus-types/light-client/optimistic_update.go` → `NewEmptyOptimisticUpdateCapella` L[167, 169]

#### B-202: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsInsufficientSuitablePeers`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsInsufficientSuitablePeers) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsInsufficientSuitablePeers) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsInsufficientSuitablePeers) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_blinded_beacon_block` L[658, 729]
  - lodestar: `packages/state-transition/src/util/weakSubjectivity.ts` → `isWithinWeakSubjectivityPeriod` L[153, 164]
  - prysm: `consensus-types/blocks/factory.go` → `NewSignedBeaconBlock` L[33, 90]

#### B-203: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBatchDownloading`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsBatchDownloading) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsBatchDownloading) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsBatchDownloading) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `metrics/src/service.rs` → `run` L[84, 260]
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `triggerBatchDownloader` L[359, 366]
  - prysm: `cmd/prysmctl/checkpointsync/download.go` → `cliActionDownload` L[46, 79]

#### B-204: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsContainsBlock`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsContainsBlock) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsContainsBlock) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsContainsBlock) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/block_processor.rs` → `validate_block_for_gossip` L[169, 197]
  - lodestar: `packages/types/src/utils/typeguards.ts` → `isBlindedBeaconBlock` L[42, 46]
  - prysm: `beacon-chain/db/kv/state_summary_cache.go` → `has` L[33, 38]

#### B-205: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBatchWithNoResults`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsBatchWithNoResults) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsBatchWithNoResults) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsBatchWithNoResults) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `prepare_voluntary_exits` L[1331, 1363]
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `triggerBatchDownloader` L[359, 366]
  - prysm: `beacon-chain/sync/backfill/batch.go` → `withState` L[176, 190]

#### B-206: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsPeerFinalizedCheckpointAtOrAboveRequiredCheckpoint`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsPeerFinalizedCheckpointAtOrAboveRequiredCheckpoint) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsPeerFinalizedCheckpointAtOrAboveRequiredCheckpoint) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsPeerFinalizedCheckpointAtOrAboveRequiredCheckpoint) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/back_sync.rs` → `verify_from_checkpoint` L[410, 503]
  - lodestar: `packages/beacon-node/test/unit/chain/blocks/verifyBlocksSanityChecks.test.ts` → `getFinalizedCheckpoint` L[189, 191]
  - prysm: `proto/prysm/v1alpha1/beacon_state.pb.go` → `GetCurrentJustifiedCheckpoint` L[897, 902]

#### B-207: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBatchHistoricalComplete`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsBatchHistoricalComplete) present in lodestar but no equivalent in grandine. | Transition (checkpoint_sync, mode, IsBatchHistoricalComplete) present in lodestar but no equivalent in lighthouse. | Transition (checkpoint_sync, mode, IsBatchHistoricalComplete) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/attestation_subnets.rs` → `actions` L[129, 199]
  - lodestar: `packages/beacon-node/src/chain/forkChoice/index.ts` → `initializeForkChoiceFromFinalizedState` L[79, 155]
  - prysm: `beacon-chain/state/state-native/state_trie.go` → `InitializeFromProtoUnsafeFulu` L[668, 766]

#### B-208: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsForceCheckpointSyncConfigured`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsForceCheckpointSyncConfigured) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `p2p/src/subnet_service.rs` → `on_slot` L[105, 128]
  - lodestar: `packages/fork-choice/src/forkChoice/forkChoice.ts` → `getFinalizedCheckpoint` L[550, 552]
  - prysm: `beacon-chain/blockchain/options.go` → `WithWeakSubjectivityCheckpoint` L[44, 49]
  - teku: `ethereum/weaksubjectivity/src/main/java/tech/pegasys/teku/weaksubjectivity/WeakSubjectivityValidator.java` → `getWSCheckpoint` L[90, 92]

#### B-209: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsAutoStateLoadStrategy`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsAutoStateLoadStrategy) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `attestation_verifier/src/attestation_verifier.rs` → `attestation_batch_triples` L[577, 639]
  - lodestar: `packages/types/src/utils/typeguards.ts` → `isBlindedBeaconBlockBody` L[54, 58]
  - prysm: `consensus-types/blocks/execution.go` → `BlobGasUsed` L[1161, 1163]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/execution/ExecutionPayloadBuilder.java` → `build` L[60, 60]

#### B-210: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsAnchorStateLoadStrategy`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsAnchorStateLoadStrategy) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/helpers.rs` → `unfinalized_states_in_memory` L[126, 130]
  - lodestar: `packages/state-transition/src/util/weakSubjectivity.ts` → `computeWeakSubjectivityPeriodCachedState` L[45, 64]
  - prysm: `beacon-chain/core/epoch/precompute/attestation.go` → `EnsureBalancesLowerBound` L[203, 227]
  - teku: `data/beaconrestapi/src/test/java/tech/pegasys/teku/beaconrestapi/handlers/v1/beacon/GetStatePendingPartialWithdrawalsTest.java` → `setup` L[42, 51]

#### B-211: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsForwardSynced`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsForwardSynced) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/conversion.rs` → `current_state` L[113, 129]
  - lodestar: `packages/cli/src/cmds/beacon/initBeaconState.ts` → `initAndVerifyWeakSubjectivityState` L[34, 86]
  - prysm: `api/server/structs/conversions_block.go` → `ToConsensus` L[2531, 2774]

#### B-212: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `ShouldWaitForJustifiedState`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, ShouldWaitForJustifiedState) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `update_unrealized_checkpoints` L[2521, 2535]
  - lodestar: `packages/fork-choice/src/forkChoice/forkChoice.ts` → `getJustifiedCheckpoint` L[554, 556]
  - prysm: `beacon-chain/forkchoice/doubly-linked-tree/forkchoice.go` → `UpdateJustifiedCheckpoint` L[403, 413]

#### B-213: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBlockFromPriorEpoch`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsBlockFromPriorEpoch) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - lodestar: `packages/beacon-node/src/util/forkChoice.ts` → `isOptimisticBlock` L[3, 5]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionBlock` L[60, 80]

#### B-214: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBlockBlacklisted`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsBlockBlacklisted) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_block_for_gossip` L[1113, 1137]
  - lodestar: `packages/beacon-node/src/api/impl/beacon/blocks/index.ts` → `getBeaconBlockApi` L[75, 814]
  - prysm: `beacon-chain/sync/options.go` → `WithBlockNotifier` L[105, 110]

#### B-215: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsParentBlockUnknown`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsParentBlockUnknown) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - lodestar: `packages/beacon-node/src/api/impl/beacon/blocks/index.ts` → `getBeaconBlockApi` L[75, 814]
  - prysm: `beacon-chain/rpc/endpoints.go` → `beaconEndpoints` L[485, 873]

#### B-216: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsForkDenebOrLater`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsForkDenebOrLater) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - lodestar: `packages/types/src/utils/typeguards.ts` → `isBlindedBeaconBlockBody` L[54, 58]
  - prysm: `consensus-types/blocks/proto.go` → `initBlindedBlockBodyFromProtoDeneb` L[1209, 1235]

#### B-217: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsFuluNotScheduled`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsFuluNotScheduled) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `eth1_api/src/execution_service.rs` → `run` L[39, 142]
  - lodestar: `packages/beacon-node/src/chain/stateCache/persistentCheckpointsCache.ts` → `isCachedBeaconState` L[877, 881]
  - prysm: `beacon-chain/rpc/prysm/beacon/handlers.go` → `GetWeakSubjectivity` L[29, 79]

#### B-218: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBackSyncDefaultMode`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsBackSyncDefaultMode) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `http_api/src/standard.rs` → `state_finality_checkpoints` L[552, 572]
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `close` L[276, 280]
  - prysm: `beacon-chain/sync/checkpoint/api.go` → `Initialize` L[44, 58]

#### B-219: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsSyncingFinalized`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsSyncingFinalized) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/extra_tests.rs` → `does_not_unload_states_that_may_become_anchors` L[664, 713]
  - lodestar: `packages/validator/src/util/logger.ts` → `isSyncing` L[43, 49]
  - prysm: `consensus-types/light-client/finality_update.go` → `NewEmptyFinalityUpdateAltair` L[104, 106]

#### B-220: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `WasNotBackSyncedNowSynced`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (checkpoint_sync, mode, WasNotBackSyncedNowSynced) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `http_api/src/standard.rs` → `state_finality_checkpoints` L[552, 572]
  - lodestar: `packages/beacon-node/src/chain/archiveStore/utils/updateBackfillRange.ts` → `updateBackfillRange` L[16, 50]
  - prysm: `beacon-chain/core/epoch/precompute/attestation.go` → `AttestedCurrentEpoch` L[74, 89]

#### B-221: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsSupernodeCustody`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, lodestar
- **Description**: Transition (checkpoint_sync, mode, IsSupernodeCustody) present in lighthouse but no equivalent in lodestar.
- **Evidence**:
  - grandine: `attestation_verifier/src/attestation_verifier.rs` → `attestation_batch_triples` L[577, 639]
  - lodestar: `packages/cli/src/config/beaconNodeOptions.ts` → `set` L[25, 27]
  - prysm: `cmd/beacon-chain/flags/config.go` → `ConfigureGlobalFlags` L[49, 100]

#### B-222: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsGenesisSync`
- **Deviating client(s)**: teku
- **All clients involved**: lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, IsGenesisSync) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/misc.rs` → `is_empty` L[22, 24]
  - prysm: `beacon-chain/db/kv/genesis.go` → `NewLegacyGenesisProvider` L[111, 113]

#### B-223: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `WasForwardSyncedNowUnsynced`
- **Deviating client(s)**: teku
- **All clients involved**: lodestar, teku
- **Description**: Transition (checkpoint_sync, mode, WasForwardSyncedNowUnsynced) present in teku but no equivalent in lodestar.
- **Evidence**:
  - grandine: `eth1_api/src/execution_service.rs` → `notify_forkchoice_updated` L[144, 196]
  - prysm: `api/server/structs/conversions_block.go` → `ToConsensus` L[2531, 2774]

#### B-224: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsRemoteFetchSuccessful`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, network, IsRemoteFetchSuccessful) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `on_slot` L[608, 672]
  - prysm: `beacon-chain/rpc/service.go` → `NewService` L[132, 331]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/singlepeer/SyncManager.java` → `doStop` L[121, 130]

#### B-225: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsCheckpointSyncFailed`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, network, IsCheckpointSyncFailed) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/checkpoint_sync.rs` → `load_finalized_from_remote` L[22, 62]
  - prysm: `proto/prysm/v1alpha1/beacon_state.pb.go` → `GetFinalizedCheckpoint` L[1684, 1689]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getFinalizedCheckpoint` L[63, 63]

#### B-226: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsWeakSubjectivityStateNil`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, prysm
- **Description**: Transition (checkpoint_sync, network, IsWeakSubjectivityStateNil) present in lighthouse but no equivalent in prysm.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]

#### B-227: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBatchWithNoResults`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, network, IsBatchWithNoResults) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `prepare_voluntary_exits` L[1331, 1363]
  - prysm: `beacon-chain/sync/backfill/batch.go` → `withState` L[176, 190]

#### B-228: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsProposerSignatureValid`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, network, IsProposerSignatureValid) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `get_prepared_proposer_indices` L[290, 298]
  - prysm: `validator/accounts/wallet/wallet.go` → `Exists` L[99, 111]

#### B-229: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsInvalidBlock`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, network, IsInvalidBlock) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/extra_tests.rs` → `does_not_unload_states_that_may_become_anchors` L[664, 713]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionBlock` L[60, 80]

#### B-230: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBatchDownloadFailed`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, network, IsBatchDownloadFailed) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `beacon-chain/sync/initial-sync/blocks_fetcher.go` → `maxBatchLimit` L[186, 203]

#### B-231: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsRpcNoPeerError`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, network, IsRpcNoPeerError) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `handle_aggregate_and_proof` L[956, 1124]
  - prysm: `beacon-chain/p2p/peers/scorers/peer_status.go` → `peerStatusNoLock` L[140, 148]

#### B-232: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBackfillSyncAborted`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, network, IsBackfillSyncAborted) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `beacon-chain/db/kv/finalized_block_roots.go` → `BackfillFinalizedIndex` L[170, 241]

#### B-233: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsBackfillSyncAbortedStatus`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, network, IsBackfillSyncAbortedStatus) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `beacon-chain/node/node.go` → `RegisterBackfillService` L[1133, 1141]

#### B-234: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsOriginCheckpointNotInDatabase`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsOriginCheckpointNotInDatabase) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsOriginCheckpointNotInDatabase) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsOriginCheckpointNotInDatabase) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsOriginCheckpointNotInDatabase) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `grandine/src/main.rs` → `run` L[167, 322]
  - prysm: `beacon-chain/db/kv/validated_checkpoint.go` → `SaveLastValidatedCheckpoint` L[43, 48]

#### B-235: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsFinalizedStateSummaryMissing`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsFinalizedStateSummaryMissing) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsFinalizedStateSummaryMissing) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsFinalizedStateSummaryMissing) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsFinalizedStateSummaryMissing) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `handle_aggregate_and_proof` L[956, 1124]
  - prysm: `beacon-chain/blockchain/options.go` → `WithFinalizedStateAtStartUp` L[188, 193]

#### B-236: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsFirstFinalizedCheckpoint`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (checkpoint_sync, state, IsFirstFinalizedCheckpoint) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsFirstFinalizedCheckpoint) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsFirstFinalizedCheckpoint) present in prysm but no equivalent in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/storage.rs` → `checkpoint_state_slot` L[630, 636]
  - prysm: `proto/prysm/v1alpha1/beacon_state.pb.go` → `GetPreviousJustifiedCheckpoint` L[1670, 1675]

#### B-237: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsCheckpointStateCacheHit`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsCheckpointStateCacheHit) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsCheckpointStateCacheHit) present in grandine but no equivalent in prysm. | Transition (checkpoint_sync, state, IsCheckpointStateCacheHit) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsCheckpointStateCacheHit) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsCheckpointStateCacheHit) present in prysm but no equivalent in teku. | Transition (checkpoint_sync, state, IsCheckpointStateCacheHit) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `genesis/src/lib.rs` → `checkpoint` L[284, 288]
  - prysm: `proto/prysm/v1alpha1/gloas.pb.go` → `GetFinalizedCheckpoint` L[855, 860]

#### B-238: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsCheckpointStateCacheMiss`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsCheckpointStateCacheMiss) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsCheckpointStateCacheMiss) present in grandine but no equivalent in prysm. | Transition (checkpoint_sync, state, IsCheckpointStateCacheMiss) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsCheckpointStateCacheMiss) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsCheckpointStateCacheMiss) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `http_api/src/state_id.rs` → `state` L[11, 29]
  - prysm: `proto/prysm/v1alpha1/gloas.pb.go` → `GetFinalizedCheckpoint` L[855, 860]

#### B-239: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsFinalizedCheckpointNotNewer`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsFinalizedCheckpointNotNewer) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsFinalizedCheckpointNotNewer) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsFinalizedCheckpointNotNewer) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsFinalizedCheckpointNotNewer) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/subnet_service.rs` → `on_slot` L[105, 128]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]

#### B-240: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsFinalizedCheckpointNewer`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsFinalizedCheckpointNewer) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsFinalizedCheckpointNewer) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsFinalizedCheckpointNewer) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsFinalizedCheckpointNewer) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/subnet_service.rs` → `on_slot` L[105, 128]
  - prysm: `beacon-chain/blockchain/setup_forkchoice.go` → `setupForkchoiceCheckpoints` L[148, 177]

#### B-241: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsOptimisticRootError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsOptimisticRootError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsOptimisticRootError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsOptimisticRootError) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsOptimisticRootError) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `types/src/traits.rs` → `attestations` L[1092, 1094]
  - prysm: `config/params/config.go` → `FuluEnabled` L[722, 724]

#### B-242: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsColdStateMigrationComplete`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsColdStateMigrationComplete) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsColdStateMigrationComplete) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsColdStateMigrationComplete) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsColdStateMigrationComplete) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `handle_tick` L[401, 564]
  - prysm: `beacon-chain/rpc/eth/helpers/sync.go` → `IsOptimistic` L[21, 119]

#### B-243: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsColdStateMigrationError`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsColdStateMigrationError) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsColdStateMigrationError) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsColdStateMigrationError) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsColdStateMigrationError) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `run` L[206, 335]
  - prysm: `beacon-chain/rpc/eth/helpers/sync.go` → `IsOptimistic` L[21, 119]

#### B-244: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsSlotAtGenesisSlot`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (checkpoint_sync, state, IsSlotAtGenesisSlot) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsSlotAtGenesisSlot) present in grandine but no equivalent in prysm. | Transition (checkpoint_sync, state, IsSlotAtGenesisSlot) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsSlotAtGenesisSlot) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsSlotAtGenesisSlot) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `compute_proposer_indices` L[149, 154]
  - prysm: `proto/dbval/dbval.pb.go` → `GetOriginSlot` L[86, 91]

#### B-245: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBelowGenesisSlotForBackfill`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: Transition (checkpoint_sync, state, IsBelowGenesisSlotForBackfill) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsBelowGenesisSlotForBackfill) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsBelowGenesisSlotForBackfill) present in prysm but no equivalent in lodestar.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `request_custody_group_backfill` L[1014, 1071]
  - prysm: `beacon-chain/db/kv/finalized_block_roots.go` → `BackfillFinalizedIndex` L[170, 241]

#### B-246: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBatchAwaitingDownload`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBatchAwaitingDownload) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsBatchAwaitingDownload) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsBatchAwaitingDownload) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsBatchAwaitingDownload) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `run` L[264, 613]
  - prysm: `beacon-chain/sync/backfill/batch.go` → `withState` L[176, 190]

#### B-247: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBatchDownloading`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBatchDownloading) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsBatchDownloading) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsBatchDownloading) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsBatchDownloading) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `metrics/src/service.rs` → `run` L[84, 260]
  - prysm: `cmd/prysmctl/checkpointsync/download.go` → `cliActionDownload` L[46, 79]

#### B-248: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBatchDownloadFailed`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBatchDownloadFailed) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsBatchDownloadFailed) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsBatchDownloadFailed) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsBatchDownloadFailed) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `beacon-chain/sync/initial-sync/blocks_fetcher.go` → `maxBatchLimit` L[186, 203]

#### B-249: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBatchDownloadFailedWithRetry`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBatchDownloadFailedWithRetry) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsBatchDownloadFailedWithRetry) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsBatchDownloadFailedWithRetry) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsBatchDownloadFailedWithRetry) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `ad_hoc_bench/src/main.rs` → `run` L[347, 503]
  - prysm: `beacon-chain/sync/initial-sync/blocks_fetcher.go` → `maxBatchLimit` L[186, 203]

#### B-250: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsMaxBatchDownloadAttemptsExceeded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsMaxBatchDownloadAttemptsExceeded) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsMaxBatchDownloadAttemptsExceeded) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsMaxBatchDownloadAttemptsExceeded) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsMaxBatchDownloadAttemptsExceeded) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `track_collection_metrics` L[3564, 3701]
  - prysm: `beacon-chain/sync/backfill/service.go` → `WithBatchSize` L[84, 89]

#### B-251: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBatchAwaitingValidation`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBatchAwaitingValidation) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsBatchAwaitingValidation) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsBatchAwaitingValidation) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsBatchAwaitingValidation) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_attestation` L[1420, 1569]
  - prysm: `validator/db/kv/attester_protection.go` → `flushAttestationRecords` L[456, 488]

#### B-252: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBatchProcessingFailed`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBatchProcessingFailed) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsBatchProcessingFailed) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsBatchProcessingFailed) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsBatchProcessingFailed) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `metrics/src/service.rs` → `run` L[84, 260]
  - prysm: `validator/db/kv/attester_protection.go` → `batchAttestationWrites` L[413, 450]

#### B-253: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBatchValidationRetryable`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBatchValidationRetryable) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsBatchValidationRetryable) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsBatchValidationRetryable) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsBatchValidationRetryable) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_attestation` L[1420, 1569]
  - prysm: `beacon-chain/core/helpers/validators.go` → `IsActiveValidatorUsingTrie` L[51, 53]

#### B-254: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsMaxBatchProcessingAttemptsExceeded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsMaxBatchProcessingAttemptsExceeded) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsMaxBatchProcessingAttemptsExceeded) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsMaxBatchProcessingAttemptsExceeded) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsMaxBatchProcessingAttemptsExceeded) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `best_proposable_attestations` L[137, 147]
  - prysm: `beacon-chain/sync/backfill/service.go` → `WithBatchSize` L[84, 89]

#### B-255: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBackfillSyncAborted`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBackfillSyncAborted) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsBackfillSyncAborted) present in grandine but no equivalent in prysm. | Transition (checkpoint_sync, state, IsBackfillSyncAborted) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsBackfillSyncAborted) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsBackfillSyncAborted) present in prysm but no equivalent in teku. | Transition (checkpoint_sync, state, IsBackfillSyncAborted) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `beacon-chain/db/kv/finalized_block_roots.go` → `BackfillFinalizedIndex` L[170, 241]

#### B-256: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsHasNoLastBackSyncedBlock`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsHasNoLastBackSyncedBlock) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsHasNoLastBackSyncedBlock) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsHasNoLastBackSyncedBlock) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsHasNoLastBackSyncedBlock) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/storage.rs` → `load_state_and_blocks_from_checkpoint` L[822, 869]
  - prysm: `consensus-types/blocks/execution.go` → `BlockHash` L[1137, 1139]

#### B-257: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBatchBlobsNeeded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBatchBlobsNeeded) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsBatchBlobsNeeded) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsBatchBlobsNeeded) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsBatchBlobsNeeded) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `prune_delayed_until_blobs` L[3084, 3102]
  - prysm: `beacon-chain/sync/backfill/service.go` → `WithBatchSize` L[84, 89]

#### B-258: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBatchColumnsNeeded`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBatchColumnsNeeded) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsBatchColumnsNeeded) present in grandine but no equivalent in prysm. | Transition (checkpoint_sync, state, IsBatchColumnsNeeded) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsBatchColumnsNeeded) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsBatchColumnsNeeded) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `prune_data_columns` L[3840, 3842]
  - prysm: `beacon-chain/db/filesystem/data_column_cache.go` → `newDataColumnStorageSummaryCache` L[96, 101]

#### B-259: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBatchRobustAwaitingValidation`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBatchRobustAwaitingValidation) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsBatchRobustAwaitingValidation) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsBatchRobustAwaitingValidation) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsBatchRobustAwaitingValidation) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_attestation` L[1420, 1569]
  - prysm: `beacon-chain/core/epoch/precompute/attestation.go` → `AttestedCurrentEpoch` L[74, 89]

#### B-260: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsCustodyBackfillSyncNotStarted`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsCustodyBackfillSyncNotStarted) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsCustodyBackfillSyncNotStarted) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsCustodyBackfillSyncNotStarted) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsCustodyBackfillSyncNotStarted) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - prysm: `beacon-chain/node/node.go` → `RegisterBackfillService` L[1133, 1141]

#### B-261: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsCustodyBackfillAtGenesisSlot`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsCustodyBackfillAtGenesisSlot) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsCustodyBackfillAtGenesisSlot) present in grandine but no equivalent in prysm. | Transition (checkpoint_sync, state, IsCustodyBackfillAtGenesisSlot) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsCustodyBackfillAtGenesisSlot) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsCustodyBackfillAtGenesisSlot) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/misc.rs` → `phase` L[93, 98]
  - prysm: `consensus-types/light-client/optimistic_update.go` → `NewEmptyOptimisticUpdateCapella` L[167, 169]

#### B-262: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsAnchorLevelOutOfRange`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsAnchorLevelOutOfRange) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsAnchorLevelOutOfRange) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsAnchorLevelOutOfRange) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsAnchorLevelOutOfRange) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `eth1_api/src/eth1_api.rs` → `forkchoice_updated` L[367, 453]
  - prysm: `beacon-chain/state/state-native/getters_state.go` → `ToProtoUnsafe` L[12, 316]

#### B-263: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsSlotBeforeOffset`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsSlotBeforeOffset) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsSlotBeforeOffset) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsSlotBeforeOffset) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsSlotBeforeOffset) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `prometheus_metrics/src/metrics.rs` → `set_beacon_custody_groups_backfilled` L[1218, 1220]
  - prysm: `proto/dbval/dbval.pb.go` → `GetOriginSlot` L[86, 91]

#### B-264: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsStateDiffExponentOutOfRange`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsStateDiffExponentOutOfRange) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsStateDiffExponentOutOfRange) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsStateDiffExponentOutOfRange) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsStateDiffExponentOutOfRange) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/extra_tests.rs` → `does_not_unload_states_that_may_become_anchors` L[664, 713]
  - prysm: `beacon-chain/core/altair/attestation.go` → `HasValidatorFlag` L[143, 148]

#### B-265: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsAnchorLevelInvalid`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsAnchorLevelInvalid) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsAnchorLevelInvalid) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsAnchorLevelInvalid) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsAnchorLevelInvalid) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `validator_statistics/src/statistics.rs` → `is_registered_validator` L[92, 101]
  - prysm: `beacon-chain/core/helpers/validators.go` → `IsActiveValidatorUsingTrie` L[51, 53]

#### B-266: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsAnchorCacheMiss`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsAnchorCacheMiss) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsAnchorCacheMiss) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsAnchorCacheMiss) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsAnchorCacheMiss) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - prysm: `beacon-chain/cache/tracked_validators.go` → `NewTrackedValidatorsCache` L[51, 55]

#### B-267: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsAnchorLoadedFromDb`
- **Deviating client(s)**: grandine, lighthouse, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsAnchorLoadedFromDb) present in prysm but no equivalent in grandine. | Transition (checkpoint_sync, state, IsAnchorLoadedFromDb) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsAnchorLoadedFromDb) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsAnchorLoadedFromDb) present in prysm but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `store_snapshot` L[872, 874]
  - prysm: `validator/db/filesystem/db.go` → `NewStore` L[80, 95]

#### B-268: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsLocalStateStorageEmptyAndCheckpointSyncUrlPresent`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsLocalStateStorageEmptyAndCheckpointSyncUrlPresent) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `run` L[264, 613]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]

#### B-269: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsAnchorCheckpointAlreadyLoadedFromRemote`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsAnchorCheckpointAlreadyLoadedFromRemote) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `attestation_verifier/src/attestation_verifier.rs` → `spawn` L[453, 474]
  - prysm: `proto/eth/v1/events.pb.go` → `GetExecutionOptimistic` L[340, 345]

#### B-270: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsCheckpointSyncUrlPresentButLocalDbExists`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsCheckpointSyncUrlPresentButLocalDbExists) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `http_api/src/standard.rs` → `state_finality_checkpoints` L[552, 572]
  - prysm: `proto/prysm/v1alpha1/beacon_state.pb.go` → `GetFinalizedCheckpoint` L[1424, 1429]

#### B-271: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsLocalStateStorageFull`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsLocalStateStorageFull) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `attesting_indices` L[1710, 1772]
  - prysm: `beacon-chain/verification/blob_test.go` → `IsCanonical` L[569, 571]

#### B-272: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsLocalStateStorageUnfinalizedOnly`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsLocalStateStorageUnfinalizedOnly) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `p2p/src/attestation_subnets.rs` → `subscribe_to_all_if_needed` L[201, 211]
  - prysm: `beacon-chain/verification/blob_test.go` → `IsCanonical` L[569, 571]

#### B-273: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsLocalStateStorageNone`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsLocalStateStorageNone) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/tasks.rs` → `pack_attestations_greedily` L[377, 389]
  - prysm: `beacon-chain/verification/blob_test.go` → `IsCanonical` L[569, 571]

#### B-274: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsCheckpointSyncFailed`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsCheckpointSyncFailed) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/checkpoint_sync.rs` → `load_finalized_from_remote` L[22, 62]
  - prysm: `proto/prysm/v1alpha1/beacon_state.pb.go` → `GetFinalizedCheckpoint` L[1684, 1689]

#### B-275: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsPubkeyCacheLoadFailed`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsPubkeyCacheLoadFailed) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `keymanager/src/proposer_configs.rs` → `graffiti_bytes` L[95, 97]
  - prysm: `validator/helpers/metadata_test.go` → `UpdatePublicKeysBuckets` L[41, 43]

#### B-276: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsPubkeyCacheLoadSuccessful`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsPubkeyCacheLoadSuccessful) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `keymanager/src/proposer_configs.rs` → `graffiti_bytes` L[95, 97]
  - prysm: `validator/helpers/metadata_test.go` → `UpdatePublicKeysBuckets` L[41, 43]

#### B-277: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsAnchorBlockPersisted`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsAnchorBlockPersisted) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `consensus-types/blocks/proto.go` → `initSignedBlockFromProtoBellatrix` L[845, 860]

#### B-278: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsDatabaseBatchWriteFailed`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsDatabaseBatchWriteFailed) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/queries.rs` → `is_forward_synced` L[287, 289]
  - prysm: `validator/db/kv/attester_protection.go` → `flushAttestationRecords` L[456, 488]

#### B-279: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsCheckpointStateNotPresent`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsCheckpointStateNotPresent) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `http_api/src/standard.rs` → `state_finality_checkpoints` L[552, 572]
  - prysm: `proto/eth/v1/events.pb.go` → `GetState` L[326, 331]

#### B-280: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsCheckpointStatePresent`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (checkpoint_sync, state, IsCheckpointStatePresent) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `attestation_verifier/src/attestation_verifier.rs` → `current_state` L[284, 300]
  - prysm: `proto/eth/v1/events.pb.go` → `GetState` L[326, 331]

#### B-281: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBackFillStateFailed`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: grandine, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBackFillStateFailed) present in grandine but no equivalent in prysm. | Transition (checkpoint_sync, state, IsBackFillStateFailed) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_block` L[1001, 1070]
  - prysm: `proto/dbval/dbval.pb.go` → `String` L[42, 44]

#### B-282: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsCustodyBackFillStatePending`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: grandine, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsCustodyBackFillStatePending) present in grandine but no equivalent in prysm. | Transition (checkpoint_sync, state, IsCustodyBackFillStatePending) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `prometheus_metrics/src/metrics.rs` → `set_beacon_custody_groups_backfilled` L[1218, 1220]
  - prysm: `beacon-chain/core/epoch/precompute/attestation.go` → `SameHead` L[132, 141]

#### B-283: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsCustodyBackfillErrorPaused`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: grandine, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsCustodyBackfillErrorPaused) present in grandine but no equivalent in prysm. | Transition (checkpoint_sync, state, IsCustodyBackfillErrorPaused) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `request_custody_group_backfill` L[1014, 1071]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabledUsingHeader` L[108, 117]

#### B-284: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBackfillNotEnabled`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: grandine, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBackfillNotEnabled) present in grandine but no equivalent in prysm. | Transition (checkpoint_sync, state, IsBackfillNotEnabled) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `request_custody_group_backfill` L[1014, 1071]
  - prysm: `beacon-chain/sync/backfill/service.go` → `WithEnableBackfill` L[66, 71]

#### B-285: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsColumnDaBoundaryNotReached`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: grandine, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsColumnDaBoundaryNotReached) present in grandine but no equivalent in prysm. | Transition (checkpoint_sync, state, IsColumnDaBoundaryNotReached) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `track_collection_metrics` L[3894, 3981]
  - prysm: `beacon-chain/db/filesystem/data_column.go` → `WithDataColumnRetentionEpochs` L[120, 125]

#### B-286: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsCustodyBackfillSyncCompleted`
- **Deviating client(s)**: lighthouse, lodestar, teku
- **All clients involved**: lighthouse, lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsCustodyBackfillSyncCompleted) present in prysm but no equivalent in lighthouse. | Transition (checkpoint_sync, state, IsCustodyBackfillSyncCompleted) present in prysm but no equivalent in lodestar. | Transition (checkpoint_sync, state, IsCustodyBackfillSyncCompleted) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `prometheus_metrics/src/metrics.rs` → `set_beacon_custody_groups_backfilled` L[1218, 1220]
  - prysm: `beacon-chain/node/node.go` → `RegisterBackfillService` L[1133, 1141]

#### B-287: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, prysm
- **Description**: Transition (checkpoint_sync, state, IsWeakSubjectivityCheckpointConfigured) present in lighthouse but no equivalent in prysm.
- **Evidence**:
  - grandine: `p2p/src/subnet_service.rs` → `on_slot` L[105, 128]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]

#### B-288: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsEpochsStoreBlobsBlank`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, prysm
- **Description**: Transition (checkpoint_sync, state, IsEpochsStoreBlobsBlank) present in lighthouse but no equivalent in prysm.
- **Evidence**:
  - grandine: `eth1_api/src/execution_blob_fetcher.rs` → `get_blobs_v1` L[92, 210]
  - prysm: `beacon-chain/sync/initial-sync/blocks_fetcher.go` → `fetchBlobsFromPeer` L[684, 726]

#### B-289: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsFinalizedCheckpointPresent`
- **Deviating client(s)**: lodestar, teku
- **All clients involved**: lodestar, prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsFinalizedCheckpointPresent) present in lodestar but no equivalent in prysm. | Transition (checkpoint_sync, state, IsFinalizedCheckpointPresent) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `http_api/src/standard.rs` → `state_finality_checkpoints` L[552, 572]
  - prysm: `proto/eth/v1/events.pb.go` → `GetExecutionOptimistic` L[340, 345]

#### B-290: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsCheckpointEpochAheadOfJustified`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, state, IsCheckpointEpochAheadOfJustified) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/attestation_packer.rs` → `is_valid_for_inclusion` L[571, 595]
  - prysm: `proto/prysm/v1alpha1/beacon_state.pb.go` → `GetCurrentJustifiedCheckpoint` L[1178, 1183]

#### B-291: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsStateRootMismatch`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, state, IsStateRootMismatch) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/extra_tests.rs` → `does_not_unload_states_that_may_become_anchors` L[664, 713]
  - prysm: `proto/dbval/dbval.pb.go` → `GetOriginRoot` L[93, 98]

#### B-292: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsAnchorNotOnEpochBoundary`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, state, IsAnchorNotOnEpochBoundary) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/unbounded_sink.rs` → `unbounded_send` L[31, 34]
  - prysm: `consensus-types/blocks/factory.go` → `NewSignedBeaconBlock` L[33, 90]

#### B-293: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsWeakSubjectivityCheckpointMissing`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, state, IsWeakSubjectivityCheckpointMissing) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]

#### B-294: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBatchHistoricalComplete`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, state, IsBatchHistoricalComplete) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `p2p/src/attestation_subnets.rs` → `actions` L[129, 199]
  - prysm: `beacon-chain/state/state-native/state_trie.go` → `InitializeFromProtoUnsafeFulu` L[668, 766]

#### B-295: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsForkDenebOrLater`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsForkDenebOrLater) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - prysm: `consensus-types/blocks/proto.go` → `initBlindedBlockBodyFromProtoDeneb` L[1209, 1235]

#### B-296: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsStateGenerationRootNotInStore`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsStateGenerationRootNotInStore) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `store_config` L[851, 853]
  - prysm: `beacon-chain/state/stategen/mock/mock.go` → `SaveFinalizedState` L[36, 38]

#### B-297: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsBlockRootKnownInStore`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsBlockRootKnownInStore) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/checkpoint_sync.rs` → `fetch_block` L[64, 73]
  - prysm: `beacon-chain/sync/initial-sync/blocks_queue.go` → `newBlocksQueue` L[105, 157]

#### B-298: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsEpochBoundarySlot`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsEpochBoundarySlot) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `ssz/src/contiguous_list.rs` → `hash_tree_root` L[120, 128]
  - prysm: `beacon-chain/blockchain/testing/mock.go` → `IsFinalized` L[600, 602]

#### B-299: checkpoint_sync / checkpoint_sync.state

- **Guard**: `HasNoLastBackSyncedBlock`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: Transition (checkpoint_sync, state, HasNoLastBackSyncedBlock) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_block` L[1001, 1070]
  - prysm: `beacon-chain/sync/backfill/status.go` → `recoverLegacy` L[117, 141]

#### B-300: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsPreBellatrixBlock`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsPreBellatrixBlock) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_block` L[1001, 1070]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsPreBellatrixVersion` L[120, 122]

#### B-301: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsExecutionEnabled`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsExecutionEnabled) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - prysm: `proto/eth/v1/events.pb.go` → `GetExecutionOptimistic` L[340, 345]

#### B-302: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsRpcErrorSyncRequest`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: Transition (checkpoint_sync, state, IsRpcErrorSyncRequest) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `handle_aggregate_and_proof` L[956, 1124]
  - prysm: `beacon-chain/rpc/eth/shared/errors.go` → `WriteStateFetchError` L[15, 27]

#### B-303: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointConfigured) present in teku but no equivalent in grandine. | Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointConfigured) present in teku but no equivalent in lighthouse. | Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointConfigured) present in lighthouse but no equivalent in teku. | Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointConfigured) present in teku but no equivalent in lodestar.
- **Evidence**:
  - grandine: `p2p/src/subnet_service.rs` → `on_slot` L[105, 128]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/server/kvstore/dataaccess/KvStoreCombinedDao.java` → `getWeakSubjectivityCheckpoint` L[104, 104]

#### B-304: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityAlreadyVerified`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityAlreadyVerified) present in teku but no equivalent in grandine. | Transition (checkpoint_sync, validation, IsWeakSubjectivityAlreadyVerified) present in teku but no equivalent in lighthouse. | Transition (checkpoint_sync, validation, IsWeakSubjectivityAlreadyVerified) present in lighthouse but no equivalent in teku. | Transition (checkpoint_sync, validation, IsWeakSubjectivityAlreadyVerified) present in teku but no equivalent in lodestar. | Transition (checkpoint_sync, validation, IsWeakSubjectivityAlreadyVerified) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/block_processor.rs` → `validate_block` L[199, 266]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabled` L[89, 104]
  - teku: `ethereum/networks/src/main/java/tech/pegasys/teku/networks/StateBoostrapConfig.java` → `isAllowSyncOutsideWeakSubjectivityPeriod` L[59, 61]

#### B-305: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsFinalizedCheckpointNotNewer`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, validation, IsFinalizedCheckpointNotNewer) present in teku but no equivalent in grandine. | Transition (checkpoint_sync, validation, IsFinalizedCheckpointNotNewer) present in teku but no equivalent in lighthouse. | Transition (checkpoint_sync, validation, IsFinalizedCheckpointNotNewer) present in teku but no equivalent in lodestar. | Transition (checkpoint_sync, validation, IsFinalizedCheckpointNotNewer) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/subnet_service.rs` → `on_slot` L[105, 128]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]
  - teku: `ethereum/spec/src/testFixtures/java/tech/pegasys/teku/spec/datastructures/forkchoice/TestStoreImpl.java` → `setFinalizedCheckpoint` L[328, 332]

#### B-306: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsBackfillNotEnabled`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, validation, IsBackfillNotEnabled) present in teku but no equivalent in grandine. | Transition (checkpoint_sync, validation, IsBackfillNotEnabled) present in teku but no equivalent in lighthouse. | Transition (checkpoint_sync, validation, IsBackfillNotEnabled) present in teku but no equivalent in lodestar.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `request_custody_group_backfill` L[1014, 1071]
  - prysm: `beacon-chain/sync/backfill/service.go` → `WithEnableBackfill` L[66, 71]

#### B-307: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityCheckpointMissing`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointMissing) present in teku but no equivalent in grandine. | Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointMissing) present in teku but no equivalent in lighthouse. | Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointMissing) present in lighthouse but no equivalent in teku. | Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointMissing) present in teku but no equivalent in lodestar. | Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointMissing) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/server/kvstore/dataaccess/KvStoreCombinedDao.java` → `getWeakSubjectivityCheckpoint` L[104, 104]

#### B-308: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsPriorToWSCheckpoint`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, validation, IsPriorToWSCheckpoint) present in teku but no equivalent in grandine. | Transition (checkpoint_sync, validation, IsPriorToWSCheckpoint) present in teku but no equivalent in lighthouse. | Transition (checkpoint_sync, validation, IsPriorToWSCheckpoint) present in teku but no equivalent in lodestar.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `run` L[264, 613]
  - prysm: `proto/prysm/v1alpha1/gloas.pb.go` → `GetPreviousJustifiedCheckpoint` L[841, 846]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/store/StoreTransaction.java` → `setFinalizedCheckpoint` L[158, 163]

#### B-309: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsStateRootMismatchWithWeakSubjectivityCheckpoint`
- **Deviating client(s)**: grandine, lodestar
- **All clients involved**: grandine, lodestar, teku
- **Description**: Transition (checkpoint_sync, validation, IsStateRootMismatchWithWeakSubjectivityCheckpoint) present in teku but no equivalent in grandine. | Transition (checkpoint_sync, validation, IsStateRootMismatchWithWeakSubjectivityCheckpoint) present in teku but no equivalent in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/helpers.rs` → `anchor_state` L[150, 152]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]

#### B-310: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityApiNotSupported`
- **Deviating client(s)**: grandine, lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityApiNotSupported) present in teku but no equivalent in grandine. | Transition (checkpoint_sync, validation, IsWeakSubjectivityApiNotSupported) present in teku but no equivalent in lighthouse. | Transition (checkpoint_sync, validation, IsWeakSubjectivityApiNotSupported) present in teku but no equivalent in lodestar.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - prysm: `beacon-chain/p2p/types/object_mapping.go` → `InitializeDataMaps` L[50, 227]

#### B-311: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsAnchorFromCheckpointSync`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, teku
- **Description**: Transition (checkpoint_sync, validation, IsAnchorFromCheckpointSync) present in grandine but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/back_sync.rs` → `verify_from_checkpoint` L[410, 503]
  - prysm: `proto/prysm/v1alpha1/beacon_state.pb.go` → `GetFinalizedCheckpoint` L[1424, 1429]
  - teku: `ethereum/weaksubjectivity/src/main/java/tech/pegasys/teku/weaksubjectivity/policies/WeakSubjectivityViolationPolicy.java` → `onFinalizedCheckpointOutsideOfWeakSubjectivityPeriod` L[43, 46]

#### B-312: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsAnchorStateRootMatched`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, teku
- **Description**: Transition (checkpoint_sync, validation, IsAnchorStateRootMatched) present in grandine but no equivalent in teku.
- **Evidence**:
  - grandine: `attestation_verifier/src/attestation_verifier.rs` → `current_state` L[284, 300]
  - prysm: `beacon-chain/verification/blob_test.go` → `StateByRoot` L[625, 631]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/server/kvstore/dataaccess/KvStoreCombinedDaoAdapter.java` → `addFinalizedStateRoot` L[633, 636]

#### B-313: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsStateRootMismatch`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, teku
- **Description**: Transition (checkpoint_sync, validation, IsStateRootMismatch) present in grandine but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/extra_tests.rs` → `does_not_unload_states_that_may_become_anchors` L[664, 713]
  - prysm: `proto/dbval/dbval.pb.go` → `GetOriginRoot` L[93, 98]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/client/RecentChainData.java` → `isJustifiedCheckpointFullyValidated` L[637, 640]

#### B-314: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsSupernodeCustody`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (checkpoint_sync, validation, IsSupernodeCustody) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `attestation_verifier/src/attestation_verifier.rs` → `attestation_batch_triples` L[577, 639]
  - prysm: `cmd/beacon-chain/flags/config.go` → `ConfigureGlobalFlags` L[49, 100]

#### B-315: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsBlobSidecarIndexOutOfBounds`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (checkpoint_sync, validation, IsBlobSidecarIndexOutOfBounds) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `run` L[264, 613]
  - prysm: `consensus-types/mock/block.go` → `IsBlinded` L[120, 122]

#### B-316: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsBlobStorageIndexOutOfBounds`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (checkpoint_sync, validation, IsBlobStorageIndexOutOfBounds) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `ad_hoc_bench/src/main.rs` → `run` L[347, 503]
  - prysm: `consensus-types/mock/block.go` → `IsBlinded` L[120, 122]

#### B-317: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsNoBlobCommitmentsForOriginBlock`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (checkpoint_sync, validation, IsNoBlobCommitmentsForOriginBlock) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `blinded_block_from_beacon_block` L[995, 1045]
  - prysm: `consensus-types/blocks/proto.go` → `initSignedBlockFromProtoCapella` L[975, 990]

#### B-318: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsForkDenebOrLater`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (checkpoint_sync, validation, IsForkDenebOrLater) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - prysm: `consensus-types/blocks/proto.go` → `initBlindedBlockBodyFromProtoDeneb` L[1209, 1235]

#### B-319: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsFinalizedEpochBeyondWSCheckpointEpoch`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (checkpoint_sync, validation, IsFinalizedEpochBeyondWSCheckpointEpoch) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `notify_about_finalized_checkpoint` L[2511, 2541]
  - prysm: `proto/prysm/v1alpha1/beacon_state.pb.go` → `GetFinalizedCheckpoint` L[2286, 2291]

#### B-320: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsCheckpointStateSlotAtEpochStart`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, teku
- **Description**: Transition (checkpoint_sync, validation, IsCheckpointStateSlotAtEpochStart) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `http_api/src/standard.rs` → `state_finality_checkpoints` L[552, 572]
  - prysm: `beacon-chain/cache/checkpoint_state.go` → `NewCheckpointStateCache` L[36, 40]

#### B-321: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsPeerFinalizedCheckpointAtOrAboveRequiredCheckpoint`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, teku
- **Description**: Transition (checkpoint_sync, validation, IsPeerFinalizedCheckpointAtOrAboveRequiredCheckpoint) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/back_sync.rs` → `verify_from_checkpoint` L[410, 503]
  - prysm: `proto/prysm/v1alpha1/beacon_state.pb.go` → `GetCurrentJustifiedCheckpoint` L[897, 902]

#### B-322: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsFinalizedBlockRootsMismatch`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, teku
- **Description**: Transition (checkpoint_sync, validation, IsFinalizedBlockRootsMismatch) present in lodestar but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_blinded_beacon_block` L[658, 729]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionBlock` L[60, 80]

#### B-323: checkpoint_sync / checkpoint_sync.fork

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Deviating client(s)**: grandine, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, fork, IsWeakSubjectivityCheckpointConfigured) present in lighthouse but no equivalent in grandine. | Transition (checkpoint_sync, fork, IsWeakSubjectivityCheckpointConfigured) present in lighthouse but no equivalent in lodestar. | Transition (checkpoint_sync, fork, IsWeakSubjectivityCheckpointConfigured) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/subnet_service.rs` → `on_slot` L[105, 128]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]

#### B-324: checkpoint_sync / checkpoint_sync.fork

- **Guard**: `IsAnchorNotOnEpochBoundary`
- **Deviating client(s)**: grandine, lodestar, teku
- **All clients involved**: grandine, lighthouse, lodestar, teku
- **Description**: Transition (checkpoint_sync, fork, IsAnchorNotOnEpochBoundary) present in lighthouse but no equivalent in grandine. | Transition (checkpoint_sync, fork, IsAnchorNotOnEpochBoundary) present in lighthouse but no equivalent in lodestar. | Transition (checkpoint_sync, fork, IsAnchorNotOnEpochBoundary) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `fork_choice_control/src/unbounded_sink.rs` → `unbounded_send` L[31, 34]
  - prysm: `consensus-types/blocks/factory.go` → `NewSignedBeaconBlock` L[33, 90]

#### B-325: checkpoint_sync / checkpoint_sync.fork

- **Guard**: `ShouldWaitForJustifiedState`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lighthouse
- **Description**: Transition (checkpoint_sync, fork, ShouldWaitForJustifiedState) present in grandine but no equivalent in lighthouse.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `update_unrealized_checkpoints` L[2521, 2535]
  - prysm: `beacon-chain/forkchoice/doubly-linked-tree/forkchoice.go` → `UpdateJustifiedCheckpoint` L[403, 413]

#### B-326: checkpoint_sync / checkpoint_sync.error

- **Guard**: `IsCustodyBackfillErrorPaused`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (checkpoint_sync, error, IsCustodyBackfillErrorPaused) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `p2p/src/block_sync_service.rs` → `request_custody_group_backfill` L[1014, 1071]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabledUsingHeader` L[108, 117]

#### B-327: checkpoint_sync / checkpoint_sync.error

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: Transition (checkpoint_sync, error, IsWeakSubjectivityCheckpointConfigured) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `p2p/src/subnet_service.rs` → `on_slot` L[105, 128]
  - prysm: `testing/util/lightclient.go` → `WithNoFinalizedCheckpoint` L[91, 95]

#### B-328: attestation_generate / attestation_generate.validator

- **Guard**: `IsSigningRecordOutdated`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (attestation_generate, validator, IsSigningRecordOutdated) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `slashing_protection/src/lib.rs` → `store_current_epoch` L[736, 745]
  - lighthouse: `beacon_node/src/cli.rs` → `cli_app` L[8, 1637]
  - lodestar: `packages/beacon-node/src/network/peers/score/score.ts` → `isCoolingDown` L[35, 37]
  - prysm: `beacon-chain/operations/attestations/metrics.go` → `updateMetricsExperimental` L[64, 67]
  - teku: `data/dataexchange/src/main/java/tech/pegasys/teku/data/SlashingProtectionRepairer.java` → `writeValidatorSigningRecord` L[129, 138]

#### B-329: attestation_generate / attestation_generate.validator

- **Guard**: `IsValidatorAlreadyExitedForSigning`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (attestation_generate, validator, IsValidatorAlreadyExitedForSigning) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `validate_attestation` L[1420, 1569]
  - lighthouse: `testing/web3signer_tests/src/lib.rs` → `new` L[317, 383]
  - lodestar: `packages/beacon-node/src/chain/validatorMonitor.ts` → `scrapeMetrics` L[736, 817]
  - prysm: `beacon-chain/core/epoch/precompute/new.go` → `New` L[20, 59]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/ValidatorTimingActions.java` → `onValidatorsAdded` L[91, 94]

#### B-330: attestation_generate / attestation_generate.validator

- **Guard**: `IsVerifySignaturesForGossip`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (attestation_generate, validator, IsVerifySignaturesForGossip) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `eth1_api/src/eth1_execution_engine.rs` → `notify_forkchoice_updated` L[46, 62]
  - lighthouse: `beacon_node/beacon_chain/src/light_client_finality_update_verification.rs` → `verify` L[68, 165]
  - lodestar: `packages/beacon-node/src/chain/validation/signatureSets/selectionProof.ts` → `getSelectionProofSignatureSet` L[16, 27]
  - prysm: `beacon-chain/blockchain/execution_engine.go` → `notifyForkchoiceUpdate` L[38, 186]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/AttestationManager.java` → `sendToSubscribersIfProducedLocally` L[278, 289]

#### B-331: attestation_generate / attestation_generate.validator

- **Guard**: `IsCheckSignatureEnabledForSlasher`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (attestation_generate, validator, IsCheckSignatureEnabledForSlasher) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/block_processor.rs` → `validate_block` L[199, 266]
  - lighthouse: `beacon_node/beacon_chain/src/block_verification.rs` → `new` L[1098, 1159]
  - lodestar: `packages/beacon-node/src/chain/forkChoice/index.ts` → `initializeForkChoiceFromUnfinalizedState` L[160, 288]
  - prysm: `beacon-chain/blockchain/options.go` → `WithSyncChecker` L[230, 235]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/utils/AttestationBitsElectra.java` → `invalidateCache` L[354, 357]

#### B-332: attestation_generate / attestation_generate.network

- **Guard**: `IsSlotWithinAttestationPropagationRange`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (attestation_generate, network, IsSlotWithinAttestationPropagationRange) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `post_merge_state` L[1898, 1902]
  - lighthouse: `consensus/types/src/beacon_state.rs` → `from` L[2921, 2923]
  - prysm: `beacon-chain/core/helpers/validators.go` → `ProposerIndexAtSlotFromCheckpoint` L[291, 300]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/datacolumns/CurrentSlotProvider.java` → `getCurrentSlot` L[26, 26]

#### B-333: attestation_generate / attestation_generate.network

- **Guard**: `IsGossipsubMessageProcessingDelayed`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (attestation_generate, network, IsGossipsubMessageProcessingDelayed) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_notified_new_payload` L[392, 405]
  - lighthouse: `beacon_node/network/src/network_beacon_processor/gossip_methods.rs` → `process_gossip_optimistic_update` L[2047, 2168]
  - prysm: `beacon-chain/sync/rpc_status.go` → `sendRPCStatusRequest` L[138, 198]
  - teku: `infrastructure/bls/src/main/java/tech/pegasys/teku/bls/impl/PublicKeyMessagePair.java` → `getMessage` L[47, 49]

#### B-334: attestation_generate / attestation_generate.network

- **Guard**: `IsBlockRootNilForBootstrap`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (attestation_generate, network, IsBlockRootNilForBootstrap) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `new_build_context` L[154, 168]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `produce_block_on_state` L[5048, 5179]
  - prysm: `consensus-types/blocks/proto.go` → `initBlockFromProtoAltair` L[801, 819]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/BeaconBlockAndState.java` → `getBlock` L[29, 31]

#### B-335: attestation_generate / attestation_generate.network

- **Guard**: `IsBlockAlreadyAvailable`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (attestation_generate, network, IsBlockAlreadyAvailable) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `block_producer/src/misc.rs` → `into_blinded` L[76, 90]
  - lighthouse: `beacon_node/network/src/network_beacon_processor/gossip_methods.rs` → `process_gossip_unverified_block` L[1191, 1469]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionBlock` L[60, 80]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/SignedBlockContainer.java` → `isBlinded` L[50, 52]

#### B-336: attestation_generate / attestation_generate.network

- **Guard**: `IsAttestationTargetEpochCurrentEpoch`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, prysm
- **Description**: Transition (attestation_generate, network, IsAttestationTargetEpochCurrentEpoch) present in grandine but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/thread_pool.rs` → `spawn` L[78, 81]
  - lighthouse: `beacon_node/lighthouse_network/src/rpc/rate_limiter.rs` → `build` L[184, 265]
  - prysm: `consensus-types/hdiff/state_diff.go` → `diffToState` L[1329, 1435]
  - teku: `services/executionlayer/src/main/java/tech/pegasys/teku/services/executionlayer/ExecutionLayerBlockManagerFactory.java` → `create` L[23, 29]

#### B-337: attestation_generate / attestation_generate.network

- **Guard**: `IsNodeValidityUnknown`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (attestation_generate, network, IsNodeValidityUnknown) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `fork_choice_control/src/queries.rs` → `is_optimistic` L[1021, 1024]
  - lighthouse: `beacon_node/network/src/network_beacon_processor/gossip_methods.rs` → `process_gossip_optimistic_update` L[2047, 2168]
  - prysm: `beacon-chain/sync/backfill/error.go` → `isRetryable` L[7, 9]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/logic/common/statetransition/availability/DataAndValidationResult.java` → `isValid` L[60, 62]

#### B-338: attestation_generate / attestation_generate.network

- **Guard**: `IsGossipStarted`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (attestation_generate, network, IsGossipStarted) present in lodestar but no equivalent in prysm.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/tasks.rs` → `run` L[114, 183]
  - lighthouse: `beacon_node/beacon_processor/src/lib.rs` → `from` L[434, 495]
  - prysm: `beacon-chain/blockchain/service.go` → `Start` L[209, 216]
  - teku: `networking/eth2/src/main/java/tech/pegasys/teku/networking/eth2/gossip/forks/GossipForkSubscriptions.java` → `startGossip` L[34, 34]

#### B-339: attestation_generate / attestation_generate.validation

- **Guard**: `IsBlockInBeaconDBForAttestation`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (attestation_generate, validation, IsBlockInBeaconDBForAttestation) present in grandine but no equivalent in lighthouse. | Transition (attestation_generate, validation, IsBlockInBeaconDBForAttestation) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `produce_block_on_state` L[5048, 5179]
  - prysm: `consensus-types/blocks/factory.go` → `NewBeaconBlock` L[93, 148]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/blobs/BlockBlobSidecarsTrackerFactory.java` → `create` L[21, 21]

#### B-340: attestation_generate / attestation_generate.validation

- **Guard**: `IsBlockRootNilForBootstrap`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (attestation_generate, validation, IsBlockRootNilForBootstrap) present in grandine but no equivalent in lighthouse. | Transition (attestation_generate, validation, IsBlockRootNilForBootstrap) present in grandine but no equivalent in lodestar. | Transition (attestation_generate, validation, IsBlockRootNilForBootstrap) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `new_build_context` L[154, 168]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `produce_block_on_state` L[5048, 5179]
  - prysm: `consensus-types/blocks/proto.go` → `initBlockFromProtoAltair` L[801, 819]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/BeaconBlockAndState.java` → `getBlock` L[29, 31]

#### B-341: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationTargetEpochCurrentEpoch`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (attestation_generate, validation, IsAttestationTargetEpochCurrentEpoch) present in grandine but no equivalent in lighthouse. | Transition (attestation_generate, validation, IsAttestationTargetEpochCurrentEpoch) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `fork_choice_control/src/thread_pool.rs` → `spawn` L[78, 81]
  - lighthouse: `beacon_node/lighthouse_network/src/rpc/rate_limiter.rs` → `build` L[184, 265]
  - prysm: `consensus-types/hdiff/state_diff.go` → `diffToState` L[1329, 1435]
  - teku: `services/executionlayer/src/main/java/tech/pegasys/teku/services/executionlayer/ExecutionLayerBlockManagerFactory.java` → `create` L[23, 29]

#### B-342: attestation_generate / attestation_generate.validation

- **Guard**: `IsCheckpointStatePresent`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (attestation_generate, validation, IsCheckpointStatePresent) present in grandine but no equivalent in lighthouse. | Transition (attestation_generate, validation, IsCheckpointStatePresent) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `attestation_verifier/src/attestation_verifier.rs` → `current_state` L[284, 300]
  - lighthouse: `beacon_node/operation_pool/src/attestation.rs` → `new_for_altair_or_later` L[74, 117]
  - prysm: `beacon-chain/core/helpers/beacon_committee.go` → `UpdateCachedCheckpointToStateRoot` L[584, 598]
  - teku: `networking/eth2/src/main/java/tech/pegasys/teku/networking/eth2/peers/PeerChainValidator.java` → `verifyFinalizedCheckpointsAreTheSame` L[254, 259]

#### B-343: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationBitfieldEmpty`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (attestation_generate, validation, IsAttestationBitfieldEmpty) present in grandine but no equivalent in lighthouse. | Transition (attestation_generate, validation, IsAttestationBitfieldEmpty) present in grandine but no equivalent in lodestar. | Transition (attestation_generate, validation, IsAttestationBitfieldEmpty) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `types/src/preset.rs` → `new` L[912, 919]
  - lighthouse: `beacon_node/beacon_chain/src/observed_attesters.rs` → `len` L[101, 103]
  - prysm: `beacon-chain/core/blocks/attestation.go` → `VerifyAttestationNoVerifySignature` L[46, 182]
  - teku: `infrastructure/ssz/generator/src/main/java/tech/pegasys/teku/infrastructure/ssz/containers/ContainerTemplate.java` → `getField0` L[50, 52]

#### B-344: attestation_generate / attestation_generate.validation

- **Guard**: `IsProposerSignatureValid`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (attestation_generate, validation, IsProposerSignatureValid) present in grandine but no equivalent in lighthouse. | Transition (attestation_generate, validation, IsProposerSignatureValid) present in grandine but no equivalent in lodestar. | Transition (attestation_generate, validation, IsProposerSignatureValid) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - lighthouse: `common/eth2/src/types.rs` → `from` L[330, 332]
  - prysm: `beacon-chain/verification/blob.go` → `ValidProposerSignature` L[180, 208]
  - teku: `data/beaconrestapi/src/main/java/tech/pegasys/teku/beaconrestapi/schema/ProposersData.java` → `getJsonTypeDefinition` L[49, 96]

#### B-345: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationWithinInclusionWindow`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (attestation_generate, validation, IsAttestationWithinInclusionWindow) present in grandine but no equivalent in lighthouse. | Transition (attestation_generate, validation, IsAttestationWithinInclusionWindow) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_block_streamer.rs` → `new` L[65, 74]
  - prysm: `consensus-types/blocks/proto.go` → `initBlindedBlockFromProtoBellatrix` L[899, 917]
  - teku: `validator/api/src/main/java/tech/pegasys/teku/validator/api/ValidatorConfig.java` → `isLocalSlashingProtectionSynchronizedModeEnabled` L[377, 379]

#### B-346: attestation_generate / attestation_generate.validation

- **Guard**: `IsTimelyTargetPostDeneb`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (attestation_generate, validation, IsTimelyTargetPostDeneb) present in grandine but no equivalent in lighthouse. | Transition (attestation_generate, validation, IsTimelyTargetPostDeneb) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `http_api/src/full_config.rs` → `new` L[166, 247]
  - lighthouse: `beacon_node/beacon_chain/src/graffiti_calculator.rs` → `new` L[58, 68]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockDeneb` L[40, 42]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getForkChoiceStrategy` L[81, 81]

#### B-347: attestation_generate / attestation_generate.validation

- **Guard**: `IsSlotWithinAttestationPropagationRange`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (attestation_generate, validation, IsSlotWithinAttestationPropagationRange) present in grandine but no equivalent in lighthouse. | Transition (attestation_generate, validation, IsSlotWithinAttestationPropagationRange) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `post_merge_state` L[1898, 1902]
  - lighthouse: `consensus/types/src/beacon_state.rs` → `from` L[2921, 2923]
  - prysm: `beacon-chain/core/helpers/validators.go` → `ProposerIndexAtSlotFromCheckpoint` L[291, 300]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/datacolumns/CurrentSlotProvider.java` → `getCurrentSlot` L[26, 26]

#### B-348: attestation_generate / attestation_generate.validation

- **Guard**: `IsPostElectraForkEpoch`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: grandine, lighthouse, lodestar
- **Description**: Transition (attestation_generate, validation, IsPostElectraForkEpoch) present in grandine but no equivalent in lighthouse. | Transition (attestation_generate, validation, IsPostElectraForkEpoch) present in grandine but no equivalent in lodestar. | Transition (attestation_generate, validation, IsPostElectraForkEpoch) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `post_merge_state` L[1898, 1902]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `produce_block_on_state` L[5048, 5179]
  - prysm: `proto/prysm/v1alpha1/attestation.go` → `IsSingle` L[244, 246]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/blocks/blockbody/versions/bellatrix/BeaconBlockBodyBuilderBellatrix.java` → `build` L[91, 125]

#### B-349: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationTargetEpochBeyondCurrentEpoch`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse
- **Description**: Transition (attestation_generate, validation, IsAttestationTargetEpochBeyondCurrentEpoch) present in lighthouse but no equivalent in grandine.
- **Evidence**:
  - grandine: `fork_choice_control/src/thread_pool.rs` → `spawn` L[78, 81]
  - lighthouse: `beacon_node/lighthouse_network/src/rpc/rate_limiter.rs` → `build` L[184, 265]
  - prysm: `beacon-chain/node/config.go` → `configureBuilderCircuitBreaker` L[55, 93]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getForkChoiceStrategy` L[81, 81]

#### B-350: attestation_generate / attestation_generate.validation

- **Guard**: `IsVerifySignaturesForGossip`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse
- **Description**: Transition (attestation_generate, validation, IsVerifySignaturesForGossip) present in lighthouse but no equivalent in grandine.
- **Evidence**:
  - grandine: `eth1_api/src/eth1_execution_engine.rs` → `notify_forkchoice_updated` L[46, 62]
  - lighthouse: `beacon_node/beacon_chain/src/light_client_finality_update_verification.rs` → `verify` L[68, 165]
  - prysm: `beacon-chain/blockchain/execution_engine.go` → `notifyForkchoiceUpdate` L[38, 186]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/AttestationManager.java` → `sendToSubscribersIfProducedLocally` L[278, 289]

#### B-351: attestation_generate / attestation_generate.validation

- **Guard**: `IsSigningRecordOutdated`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse
- **Description**: Transition (attestation_generate, validation, IsSigningRecordOutdated) present in lighthouse but no equivalent in grandine.
- **Evidence**:
  - grandine: `slashing_protection/src/lib.rs` → `store_current_epoch` L[736, 745]
  - lighthouse: `beacon_node/src/cli.rs` → `cli_app` L[8, 1637]
  - prysm: `beacon-chain/operations/attestations/metrics.go` → `updateMetricsExperimental` L[64, 67]
  - teku: `data/dataexchange/src/main/java/tech/pegasys/teku/data/SlashingProtectionRepairer.java` → `writeValidatorSigningRecord` L[129, 138]

#### B-352: attestation_generate / attestation_generate.validation

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Deviating client(s)**: lighthouse
- **All clients involved**: grandine, lighthouse
- **Description**: Transition (attestation_generate, validation, IsValidatorSubmissionMissingForEpoch) present in lighthouse but no equivalent in grandine.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_block_reward.rs` → `compute_beacon_block_attestation_reward_altair_deneb` L[252, 310]
  - prysm: `beacon-chain/state/state-native/readonly_validator.go` → `WithdrawableEpoch` L[56, 58]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/ValidatorTimingActions.java` → `onValidatorsAdded` L[91, 94]

#### B-353: attestation_generate / attestation_generate.validation

- **Guard**: `IsProposerEpochMismatch`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lodestar
- **Description**: Transition (attestation_generate, validation, IsProposerEpochMismatch) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `get_payload` L[897, 974]
  - prysm: `beacon-chain/core/epoch/precompute/attestation.go` → `AttestedPrevEpoch` L[92, 117]
  - teku: `data/publisher/src/testFixtures/java/tech/pegasys/teku/test/data/publisher/StubMetricsPublisherSource.java` → `build` L[170, 181]

#### B-354: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationEpochOutOfRange`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lodestar
- **Description**: Transition (attestation_generate, validation, IsAttestationEpochOutOfRange) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/attestation_packer.rs` → `f64_values_are_approximately_equal` L[392, 394]
  - lighthouse: `consensus/proto_array/src/proto_array_fork_choice.rs` → `new` L[396, 403]
  - prysm: `proto/prysm/v1alpha1/attestation/aggregation/attestations/maxcover.go` → `filterContained` L[272, 292]
  - teku: `ethereum/spec/src/testFixtures/java/tech/pegasys/teku/spec/propertytest/suppliers/type/DiverseBlobBytesSupplier.java` → `get` L[29, 33]

#### B-355: attestation_generate / attestation_generate.validation

- **Guard**: `IsValidatorUnslashedAndParticipating`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lodestar
- **Description**: Transition (attestation_generate, validation, IsValidatorUnslashedAndParticipating) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - lighthouse: `testing/web3signer_tests/src/lib.rs` → `new` L[317, 383]
  - prysm: `beacon-chain/state/state-native/readonly_validator.go` → `EffectiveBalance` L[38, 40]
  - teku: `validator/api/src/main/java/tech/pegasys/teku/validator/api/ValidatorTimingChannel.java` → `onValidatorsAdded` L[36, 36]

#### B-356: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationFromFutureState`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lodestar
- **Description**: Transition (attestation_generate, validation, IsAttestationFromFutureState) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `attestation_verifier/src/attestation_verifier.rs` → `current_state` L[284, 300]
  - lighthouse: `beacon_node/execution_layer/src/engines.rs` → `from` L[52, 57]
  - prysm: `beacon-chain/sync/backfill/status.go` → `originState` L[167, 169]
  - teku: `ethereum/performance-trackers/src/main/java/tech/pegasys/teku/ethereum/performance/trackers/BlockProductionPerformance.java` → `stateTransition` L[128, 128]

#### B-357: attestation_generate / attestation_generate.validation

- **Guard**: `IsHeadBlockTimely`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lodestar
- **Description**: Transition (attestation_generate, validation, IsHeadBlockTimely) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `import_block` L[3787, 4051]
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionEnabledUsingHeader` L[108, 117]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/synccommittee/ChainHeadTracker.java` → `onHeadUpdate` L[44, 52]

#### B-358: attestation_generate / attestation_generate.state

- **Guard**: `IsAttestationPoolAtLowestPermissibleSlot`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lodestar
- **Description**: Transition (attestation_generate, state, IsAttestationPoolAtLowestPermissibleSlot) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `new` L[178, 252]
  - prysm: `beacon-chain/operations/slashings/pool.go` → `NewPool` L[23, 29]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/utils/AttestationBits.java` → `isSuperSetOf` L[71, 71]

#### B-359: attestation_generate / attestation_generate.state

- **Guard**: `IsAttestationLate`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lodestar
- **Description**: Transition (attestation_generate, state, IsAttestationLate) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `attestation_verifier/src/attestation_verifier.rs` → `attestation_batch_triples` L[577, 639]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/ForwardSync.java` → `isSyncActive` L[27, 27]

#### B-360: attestation_generate / attestation_generate.state

- **Guard**: `IsAttestationWithinInclusionWindow`
- **Deviating client(s)**: lodestar
- **All clients involved**: grandine, lodestar
- **Description**: Transition (attestation_generate, state, IsAttestationWithinInclusionWindow) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - prysm: `consensus-types/blocks/proto.go` → `initBlindedBlockFromProtoBellatrix` L[899, 917]
  - teku: `validator/api/src/main/java/tech/pegasys/teku/validator/api/ValidatorConfig.java` → `isLocalSlashingProtectionSynchronizedModeEnabled` L[377, 379]

#### B-361: attestation_generate / attestation_generate.processing

- **Guard**: `IsTooLateForAttestationCreation`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (attestation_generate, processing, IsTooLateForAttestationCreation) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - prysm: `beacon-chain/operations/attestations/prepare_forkchoice.go` → `batchForkChoiceAtts` L[60, 109]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/PooledAttestation.java` → `fromValidatableAttestation` L[39, 46]

#### B-362: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationDeadlineReached`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (attestation_generate, processing, IsAttestationDeadlineReached) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]
  - prysm: `testing/util/merge.go` → `NewBeaconBlockBellatrix` L[12, 14]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/utils/AttestationBits.java` → `isFromCommittee` L[85, 85]

#### B-363: attestation_generate / attestation_generate.processing

- **Guard**: `IsHeadBlockEpochAfterAttestationEpoch`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (attestation_generate, processing, IsHeadBlockEpochAfterAttestationEpoch) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - prysm: `beacon-chain/core/epoch/precompute/attestation.go` → `SameHead` L[132, 141]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/synccommittee/ChainHeadTracker.java` → `onHeadUpdate` L[44, 52]

#### B-364: attestation_generate / attestation_generate.processing

- **Guard**: `IsStateRootMismatch`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (attestation_generate, processing, IsStateRootMismatch) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `types/src/preset.rs` → `new` L[721, 767]
  - prysm: `beacon-chain/forkchoice/doubly-linked-tree/forkchoice.go` → `IsOptimistic` L[184, 195]
  - teku: `ethereum/spec/src/main/java/tech/pegasys/teku/spec/datastructures/forkchoice/ReadOnlyStore.java` → `getForkChoiceStrategy` L[81, 81]

#### B-365: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationFromFutureState`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (attestation_generate, processing, IsAttestationFromFutureState) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `attestation_verifier/src/attestation_verifier.rs` → `current_state` L[284, 300]
  - prysm: `beacon-chain/sync/backfill/status.go` → `originState` L[167, 169]
  - teku: `ethereum/performance-trackers/src/main/java/tech/pegasys/teku/ethereum/performance/trackers/BlockProductionPerformance.java` → `stateTransition` L[128, 128]

#### B-366: attestation_generate / attestation_generate.processing

- **Guard**: `IsProposerSignatureValid`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (attestation_generate, processing, IsProposerSignatureValid) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - prysm: `beacon-chain/verification/blob.go` → `ValidProposerSignature` L[180, 208]
  - teku: `data/beaconrestapi/src/main/java/tech/pegasys/teku/beaconrestapi/schema/ProposersData.java` → `getJsonTypeDefinition` L[49, 96]

#### B-367: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationSignatureVerificationFailedForSlasher`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (attestation_generate, processing, IsAttestationSignatureVerificationFailedForSlasher) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - prysm: `consensus-types/mock/block.go` → `SetSignature` L[33, 35]
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/attestation/AttestationManager.java` → `doStop` L[296, 299]

#### B-368: attestation_generate / attestation_generate.processing

- **Guard**: `IsSendToValidatorFailed`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (attestation_generate, processing, IsSendToValidatorFailed) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `set_registered_validators` L[208, 220]
  - prysm: `proto/prysm/v1alpha1/attestation/attestation_utils.go` → `IsValidAttestationIndices` L[192, 221]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/ValidatorClientService.java` → `create` L[148, 326]

#### B-369: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationTimelyForPropagation`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (attestation_generate, processing, IsAttestationTimelyForPropagation) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `p2p/src/sync_committee_subnets.rs` → `subscribe_to_all_if_needed` L[130, 140]
  - prysm: `beacon-chain/sync/initial-sync/fsm.go` → `setState` L[151, 157]
  - teku: `ethereum/executionclient/src/main/java/tech/pegasys/teku/ethereum/executionclient/web3j/Web3jClientBuilder.java` → `timeProvider` L[66, 69]

#### B-370: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationWithinInclusionWindow`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (attestation_generate, processing, IsAttestationWithinInclusionWindow) present in lighthouse but no equivalent in teku.
- **Evidence**:
  - grandine: `types/src/combined.rs` → `into_blinded` L[847, 888]
  - prysm: `consensus-types/blocks/proto.go` → `initBlindedBlockFromProtoBellatrix` L[899, 917]
  - teku: `validator/api/src/main/java/tech/pegasys/teku/validator/api/ValidatorConfig.java` → `isLocalSlashingProtectionSynchronizedModeEnabled` L[377, 379]

#### B-371: block_generate / block_generate.start

- **Guard**: `IsProposerForSlot`
- **Deviating client(s)**: prysm
- **All clients involved**: lodestar, prysm
- **Description**: Transition (block_generate, start, IsProposerForSlot) present in prysm but no equivalent in lodestar.
- **Evidence**:
  - prysm: `beacon-chain/core/helpers/validators.go` → `ProposerIndexAtSlotFromCheckpoint` L[291, 300]

#### B-372: block_generate / block_generate.processing

- **Guard**: `IsForkDenebOrLater`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (block_generate, processing, IsForkDenebOrLater) present in prysm but no equivalent in lodestar.
- **Evidence**:
  - prysm: `beacon-chain/core/time/slot_epoch.go` → `CanUpgradeToDeneb` L[87, 91]

#### B-373: block_generate / block_generate.processing

- **Guard**: `IsNilBeaconBlockBody`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (block_generate, processing, IsNilBeaconBlockBody) present in prysm but no equivalent in lodestar.
- **Evidence**:
  - prysm: `beacon-chain/core/blocks/payload.go` → `IsExecutionBlock` L[60, 80]

#### B-374: block_generate / block_generate.processing

- **Guard**: `IsProposerSignatureValid`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (block_generate, processing, IsProposerSignatureValid) present in prysm but no equivalent in lodestar.
- **Evidence**:
  - prysm: `beacon-chain/verification/blob.go` → `ValidProposerSignature` L[180, 208]

#### B-375: block_generate / block_generate.processing

- **Guard**: `IsPayloadBlockHashMismatch`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, teku
- **Description**: Transition (block_generate, processing, IsPayloadBlockHashMismatch) present in teku but no equivalent in prysm.
- **Evidence**:
  - prysm: `beacon-chain/core/blocks/payload.go` → `ValidatePayloadWhenMergeCompletes` L[132, 148]

#### B-376: block_generate / block_generate.validation

- **Guard**: `IsNilBeaconBlock`
- **Deviating client(s)**: lodestar
- **All clients involved**: lodestar, prysm
- **Description**: Transition (block_generate, validation, IsNilBeaconBlock) present in prysm but no equivalent in lodestar.
- **Evidence**:
  - prysm: `consensus-types/blocks/factory.go` → `NewBeaconBlock` L[93, 148]

#### B-377: aggregate / aggregate.aggregator_organization_selected|aggregate.fetching_unsigned_attestation|aggregate.creating_aggregate|aggregate.aggregating_signatures

- **Guard**: `IsProposerSignatureValid`
- **Deviating client(s)**: teku, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku uses IsProposerSignatureValid as a guard at multiple stages of aggregate construction (aggregate.creating_aggregate, aggregate.aggregating_signatures, aggregate.aggregate_built, aggregate.signed_aggregate_created, aggregate.signing_aggregate_and_proof, aggregate.metric_recording, aggregate.beacon_node_validation) where it appears to serve as a generic 'success' guard rather than a specific aggregate signature validity check. In contrast, Prysm uses IsAggregateAndProofSignatureInvalid explicitly for rejection, and Lighthouse uses IsSignAggregateFailed/IsUnknownPubkey for specific failure modes. Grandine and Lodestar also use IsProposerSignatureValid generically. This means Teku, Grandine, and Lodestar may be overloading the proposer-signature guard to mean 'any signature is valid' including aggregate-and-proof signatures, while Prysm and Lighthouse distinguish between different signature verification failures.
- **⚠️ Security Note**: Using a generic IsProposerSignatureValid guard for aggregate-and-proof signature verification instead of a specific IsAggregateAndProofSignatureInvalid check means the actual signature verification semantics are ambiguous. If IsProposerSignatureValid only checks the block proposer signature and not the aggregate-and-proof BLS signature, an attacker could submit an aggregate with an invalid aggregate signature that passes the generic check, leading to acceptance of invalid attestations into the fork-choice. The ambiguity makes it unclear whether all required signature checks are actually performed.
- **Evidence**:
  - prysm: `validator/client/aggregate.go` → `SubmitAggregateAndProof` L[31, 37]
  - grandine: `p2p/src/subnet_service.rs` → `update_beacon_committee_subscriptions` L[139, 163]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/attestations/AggregationDuty.java` → `performDuty` L[98, 105]
  - lodestar: `packages/beacon-node/src/chain/validation/aggregateAndProof.ts` → `validateAggregateAndProof` L[238, 253]

#### B-378: aggregate / aggregate.wait_for_fully_validated_head

- **Guard**: `IsExecutionLayerSyncing`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine checks IsExecutionLayerSyncing in aggregate.wait_for_fully_validated_head and skips aggregation (→ aggregate.aggregation_skipped) if the execution layer is syncing. It also checks IsExecutionPayloadValid before proceeding to fetch the best aggregate. No other client (Prysm, Lighthouse, Teku, Lodestar) checks execution layer sync status or execution payload validity during the aggregation workflow. This means Grandine will refuse to aggregate attestations while the EL is syncing, while all other clients proceed regardless of EL state.
- **⚠️ Security Note**: If Grandine's execution layer is temporarily syncing (e.g., due to a slow EL or EL restart), Grandine will skip attestation aggregation entirely. If Grandine nodes are the designated aggregators for a committee, no aggregate attestation will be produced, potentially causing missed attestations and affecting chain liveness. An attacker could target Grandine nodes' EL endpoints (e.g., resource exhaustion) to force EL syncing, thereby suppressing their aggregation duties without attacking the beacon node directly. This is a denial-of-service amplification vector.
- **Evidence**:
  - grandine: `validator/src/validator.rs` → `publish_aggregates_and_proofs` L[1281, 1290]

#### B-379: aggregate / aggregate.gossip_reject

- **Guard**: `IsPeerScoreBannedOrTooLow`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar applies peer penalization on gossip rejection: in aggregate.gossip_reject, the guard IsPeerScoreBannedOrTooLow triggers GossipPenalizePeer, creating a self-loop that penalizes the peer and re-checks the score. Prysm's gossip_reject is a terminal state with no peer penalty action. Grandine's aggregate_rejected is terminal with PropagateValidationResultReject but no explicit peer penalty. Lighthouse and Teku do not show explicit peer penalization on aggregate gossip rejection in this workflow. This means Lodestar uniquely applies active peer scoring penalties on invalid aggregate gossip, while others either silently reject or only propagate the validation result.
- **⚠️ Security Note**: Lodestar's active peer penalization on gossip rejection means that an attacker sending crafted invalid aggregate-and-proof messages can cause peer score degradation on Lodestar nodes specifically. If an attacker floods a Lodestar node with subtly invalid aggregates (valid enough to pass initial checks but failing signature verification), the peer score will drop, potentially leading to disconnection of legitimate peers that happen to be forwarding these messages. This creates an asymmetric attack surface: Lodestar nodes can be eclipsed by triggering peer bans that other clients would not enforce. Additionally, if a Lodestar node bans a peer that other clients maintain, the network topology diverges, potentially enabling eclipse attacks against Lodestar-specific nodes.

#### B-380: aggregate / aggregate.gossip_validate_selection_proof|aggregate.gossip_batch_verify_signatures

- **Guard**: `IsAggregateAndProofSignatureInvalid|IsProposerSignatureValid`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: In Prysm's gossip validation path, aggregate.gossip_validate_selection_proof uses IsAggregateAndProofSignatureInvalid to reject invalid selection proofs, but then uses IsProposerSignatureValid as the success guard — which semantically checks the block proposer signature, not the aggregate-and-proof selection proof signature. In aggregate.gossip_batch_verify_signatures, the same pattern repeats: IsAggregateAndProofSignatureInvalid for rejection, IsProposerSignatureValid for acceptance. In contrast, Lighthouse uses VerifySignedAggregateSignatureSet (explicit aggregate signature verification), and Lodestar uses VerifyBlockSignatures and ValidateAttestationInForkChoiceForStateRoot. Grandine uses IsAggregateAndProofSignatureInvalid consistently for both reject and accept paths via IsProposerSignatureValid.
- **⚠️ Security Note**: Prysm uses IsProposerSignatureValid as the success guard after checking IsAggregateAndProofSignatureInvalid, creating ambiguity about which signature is actually verified. If IsProposerSignatureValid only verifies the block proposer signature (as the canonical name implies) and does NOT verify the aggregate-and-proof signature, then an attacker could craft a gossip aggregate-and-proof with a valid proposer signature but invalid aggregate signature that passes Prysm's check. This would allow injection of invalid aggregates into Prysm's attestation pool, potentially corrupting fork-choice attestations. The mismatch between the rejection guard (IsAggregateAndProofSignatureInvalid — correct) and acceptance guard (IsProposerSignatureValid — semantically wrong) suggests either a modeling artifact or a real code path where the aggregate signature is not verified on the success branch.

#### B-381: aggregate / aggregate.collect_attestations

- **Guard**: `IsProposerSignatureValid|IsAttestationAggregationBitsDisjoint|IsAttestationNotAggregated`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar's aggregate.collect_attestations uses IsProposerSignatureValid with action RegisterGossipUnaggregatedAttestation to collect attestations, then uses IsAttestationAggregationBitsDisjoint with FilterAcceptedAttestations, and IsAttestationNotAggregated with AggregateAttestationBits. This mixes unaggregated attestation collection with aggregate construction in a single state, using the proposer-signature guard for what should be attestation signature verification. In contrast, Prysm separates attestation collection from aggregation, Grandine uses IsAttestationNotAggregated/IsAttestationAggregationBitsDisjoint for the aggregation logic specifically, and Lighthouse uses IsAttestationDataEquivalent for aggregation. Teku uses IsAttestationAggregationBitsDisjoint and IsProposerSignatureValid for deduplication.
- **⚠️ Security Note**: Lodestar's use of IsProposerSignatureValid during attestation collection is semantically unclear — if this guard only verifies the block proposer signature and not the individual attestation signatures, unaggregated attestations with invalid signatures could enter the collection pool. However, since the attestations are subsequently aggregated and the aggregate signature is verified before broadcast, the practical impact is limited to wasted computation on aggregating invalid attestations. This is an efficiency concern rather than a direct consensus risk.

#### B-382: aggregate / aggregate.beacon_api_check_optimistic|aggregate.beacon_api_check_aggregator

- **Guard**: `IsOptimisticHead|IsHeadNilForOptimisticCheck|IsOptimisticBlock`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm explicitly checks for optimistic head conditions in the aggregation API path: aggregate.beacon_api_check_optimistic uses IsOptimisticHead → beacon_api_error and IsHeadNilForOptimisticCheck → beacon_api_error and IsOptimisticBlock → proceed. No other client performs an optimistic head check in their aggregation workflow. This means Prysm will refuse to serve aggregation API requests when the head is optimistic (not yet verified by the execution layer), while Lighthouse, Grandine, Teku, and Lodestar do not have this guard.
- **⚠️ Security Note**: Prysm's optimistic head check prevents serving aggregation data when the head block has not been fully validated by the execution layer. While this is a defensive measure that prevents serving potentially invalid attestation data, it means Prysm nodes in optimistic sync will fail API requests that other clients would serve. This could cause validator clients connected to Prysm to miss aggregation duties during optimistic sync periods, creating an availability asymmetry. However, this is a defensive choice rather than a vulnerability, and the behavior is arguably more correct per spec intent.

#### B-383: aggregate / aggregate.http_batch_continue_next

- **Guard**: `IsBroadcastFailed|IsRpcResponseErrorNoneForBackfill`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm's aggregate.http_batch_continue_next has a unique error path: IsRpcResponseErrorNoneForBackfill → aggregate.http_batch_abort, aborting the entire batch submission on an RPC error. No other client has an HTTP batch submission path for aggregates — Lighthouse uses PostValidatorAggregateAndProofV1/V2, Teku uses REST API submission, Grandine uses p2p_publish_dispatch, and Lodestar uses PublishBeaconAttestationOnSubnet. This is a Prysm-specific batch submission architecture that has different error handling (abort on RPC error vs. continue to next item).
- **⚠️ Security Note**: Prysm's batch abort on RPC error (IsRpcResponseErrorNoneForBackfill) means that if one aggregate in a batch encounters an RPC error, the entire batch is aborted rather than continuing with remaining aggregates. This creates an availability risk: a single transient RPC failure can cause multiple valid aggregates to go unpublished, potentially affecting attestation inclusion rates. However, this is an architectural difference with limited direct security impact since the aggregates are simply not published rather than being incorrectly processed.

#### B-384: aggregate / aggregate.gossip_check_forkchoice|aggregate.gossip_fetch_target_state|aggregate.gossip_fetch_committee|aggregate.gossip_validate_bitfield_length|aggregate.gossip_validate_index_in_committee

- **Guard**: `IsBlockRootInForkChoiceStore|IsStateGenerationRootNotInStore|IsShufflingNullForRequestedEpoch|IsAttestationBitfieldEmpty|IsAttestationCommitteeCountExceedsMax`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm performs an extensive multi-step gossip validation chain with specific guards: IsBlockRootInForkChoiceStore (checking if target block is in fork-choice store), IsStateGenerationRootNotInStore (checking if target state can be generated), IsShufflingNullForRequestedEpoch (checking committee shuffling availability), IsAttestationCommitteeCountExceedsMax (committee count bounds check), IsAttestationBitfieldEmpty (bitfield validity), and IsIndexNotInCommittee (index validation). In contrast, Lodestar's gossip path performs IsAttestationEpochOutOfRange, IsSlotWithinAttestationPropagationRange, IsDuplicateAggregatorIndexAndEpoch, IsAttestationAggregationBitsDisjoint, IsAggregatorBitfieldLengthMismatch, IsAttestationBitfieldEmpty, IsInvalidAggregator, IsValidatorNotEligibleForActivationWithFinalizedCheckpoint, then signature verification. Grandine's gossip path is simpler: IsAggregateAndProofSignatureInvalid → reject, then IsAttestationSlotBeforeCurrentSlot → delay. Lighthouse uses VerifySignedAggregateSignatureSet. Teku uses IsAggregateAndProofSignatureInvalid → RejectBlock. The key divergence is that Prysm and Lodestar perform extensive pre-signature structural validation, while Grandine and Teku focus primarily on signature verification with minimal structural checks visible in the LSG.
- **⚠️ Security Note**: If Grandine and Teku do not perform fork-choice store checks (IsBlockRootInForkChoiceStore) or committee validation before accepting gossip aggregates, they may accept aggregates referencing blocks not in their fork-choice store or with invalid committee indices. An attacker could craft aggregate-and-proof messages referencing non-existent blocks or invalid committee assignments. While the signature verification would catch forged signatures, a validly-signed aggregate referencing a block outside the fork-choice store could cause inconsistent fork-choice weight updates. Prysm and Lodestar's pre-checks prevent this by validating structural properties before accepting the aggregate into the pool.

#### B-385: aggregate / aggregate.gossip_accept|aggregate.check_aggregated_state

- **Guard**: `IsExperimentalAttestationPoolEnabled|IsStandardAttestationPool|IsAttestationNotAggregated|IsAttestationAggregated`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm branches on IsExperimentalAttestationPoolEnabled vs IsStandardAttestationPool after gossip acceptance, routing to either save_to_attestation_cache or check_aggregated_state. It then further branches on IsAttestationNotAggregated vs IsAttestationAggregated to save unaggregated or aggregated attestations. No other client has this experimental pool branching. Lighthouse routes to attestation_aggregation with AggregateAttestationBits. Grandine processes via ProcessAttestationInProtoArray or QueueAggregateAttestationWithDelay. Teku uses PropagateAttestationIfTimely. Lodestar uses HandleAttestationAccept. This means Prysm has a configuration-dependent code path that other clients lack.
- **⚠️ Security Note**: Prysm's experimental attestation pool creates a configuration-dependent behavior path. If the experimental pool is enabled, attestations are stored differently (save_to_attestation_cache) compared to the standard pool (check_aggregated_state → save_unaggregated/save_aggregated). This is an operator-configuration difference with limited direct security impact, but it means Prysm nodes with different configurations may handle the same gossip messages differently, potentially leading to inconsistent attestation pool contents across Prysm deployments.

#### B-386: aggregate / aggregate.validate_gossip_aggregate

- **Guard**: `IsAttestationSlotBeforeCurrentSlot`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine has a unique delayed-attestation path: in aggregate.validate_gossip_aggregate, IsAttestationSlotBeforeCurrentSlot triggers QueueAggregateAttestationWithDelay → aggregate.delayed_until_slot, which then re-validates at the appropriate slot via IsSlotWithinAttestationPropagationRange → RetryDelayedAttestation. No other client has this delayed-attestation queuing mechanism. Lighthouse, Prysm, Teku, and Lodestar either accept or reject gossip aggregates immediately without a delay-and-retry mechanism.
- **⚠️ Security Note**: Grandine's delayed-attestation queue means that aggregate-and-proof messages received before the current slot are queued and re-processed later, rather than being accepted or rejected immediately. This creates a timing-dependent acceptance window: an attacker sending aggregates slightly before their intended slot could have them queued by Grandine but rejected by other clients. This timing divergence could be exploited to create inconsistent fork-choice states where Grandine has accepted an aggregate that other clients rejected, or where Grandine processes a delayed aggregate after other clients have already finalized a different view. The retry mechanism also creates a resource exhaustion vector: flooding Grandine with early aggregates fills the delay queue, potentially consuming memory.
- **Evidence**:
  - grandine: `fork_choice_control/src/mutator.rs` → `delay_aggregate_and_proof_until_slot` L[2747, 2772]

#### B-387: aggregate / aggregate.validate_singular_attestation

- **Guard**: `IsAttestationSlotOutsideInclusionRange`
- **Deviating client(s)**: grandine, lighthouse, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine checks IsAttestationSlotOutsideInclusionRange in aggregate.validate_singular_attestation and transitions to aggregate.attestation_ignored (error). Prysm checks IsAttestationSlotOutsideInclusionRange in aggregate.server_validate_time with action ValidateAttestationTime → server_reject_bad_request. Lodestar checks IsAttestationEpochOutOfRange in aggregate.gossip_early_checks → gossip_reject, and IsSlotWithinAttestationPropagationRange for the propagation range check. Lighthouse and Teku do not show an explicit attestation inclusion range check in their aggregate gossip paths. Grandine uses 'ignore' (attestation_ignored) rather than 'reject' (gossip_reject) for out-of-range attestations, while Prysm uses 'reject' (server_reject_bad_request) and Lodestar uses 'reject' (gossip_reject).
- **⚠️ Security Note**: Grandine's choice to 'ignore' rather than 'reject' out-of-range attestations means it does not penalize the peer for sending them, while Lodestar and Prysm do penalize (via reject). This allows an attacker to send out-of-range attestation messages to Grandine nodes without peer scoring consequences, potentially enabling resource exhaustion through message flooding. The absence of explicit inclusion-range checks in Lighthouse and Teku (if confirmed) could mean they accept attestations outside the inclusion window, though they may perform equivalent checks under different guard names not visible in this LSG.
- **Evidence**:
  - prysm: `beacon-chain/rpc/core/validator.go` → `SubmitSignedAggregateSelectionProof` L[386, 392]
  - grandine: `fork_choice_store/src/store.rs` → `validate_attestation` L[1420, 1450]

#### B-388: execute_layer_relation / execute_layer_relation.error

- **Guard**: `IsExecutionPayloadInvalid`
- **Deviating client(s)**: grandine, lodestar, prysm
- **All clients involved**: grandine, lodestar, prysm, teku
- **Description**: Transition (execute_layer_relation, error, IsExecutionPayloadInvalid) present in teku but no equivalent in grandine. | Transition (execute_layer_relation, error, IsExecutionPayloadInvalid) present in teku but no equivalent in lodestar. | Transition (execute_layer_relation, error, IsExecutionPayloadInvalid) present in teku but no equivalent in prysm.
- **Evidence**:
  - grandine: `operation_pools/src/attestation_agg_pool/manager.rs` → `is_registered_validator` L[186, 188]
  - lighthouse: `beacon_node/execution_layer/src/lib.rs` → `noop` L[2272, 2277]
  - teku: `ethereum/executionclient/src/main/java/tech/pegasys/teku/ethereum/executionclient/ExecutionEngineClient.java` → `getPayloadV1` L[49, 49]
  - lodestar: `packages/beacon-node/src/execution/engine/mock.ts` → `getPayloadV1` L[393, 397]
  - prysm: `proto/engine/v1/execution_engine.pb.go` → `ProtoMessage` L[815, 815]

#### B-389: execute_layer_relation / execute_layer_relation.error

- **Guard**: `IsInvalidAncestorOfValidPayload`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, teku
- **Description**: Transition (execute_layer_relation, error, IsInvalidAncestorOfValidPayload) present in teku but no equivalent in grandine.
- **Evidence**:
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/loader/SlashingProtectionLogger.java` → `logOutdatedProtectedValidators` L[113, 123]

#### B-390: execute_layer_relation / execute_layer_relation.error

- **Guard**: `IsExecutionPayloadPreMerge`
- **Deviating client(s)**: grandine, prysm
- **All clients involved**: grandine, prysm, teku
- **Description**: Transition (execute_layer_relation, error, IsExecutionPayloadPreMerge) present in teku but no equivalent in grandine. | Transition (execute_layer_relation, error, IsExecutionPayloadPreMerge) present in teku but no equivalent in prysm.
- **Evidence**:
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionBuilderModule.java` → `isTransitionNotFinalized` L[355, 357]
  - prysm: `proto/engine/v1/execution_engine.pb.go` → `ProtoMessage` L[1122, 1122]

#### B-391: execute_layer_relation / execute_layer_relation.error

- **Guard**: `IsParentBlockAvailable`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, teku
- **Description**: Transition (execute_layer_relation, error, IsParentBlockAvailable) present in teku but no equivalent in grandine.
- **Evidence**:
  - teku: `beacon/pow/src/main/java/tech/pegasys/teku/beacon/pow/TimeBasedEth1HeadTracker.java` → `getBlock` L[196, 201]

#### B-392: execute_layer_relation / execute_layer_relation.error

- **Guard**: `IsParentBlockUnknown`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, teku
- **Description**: Transition (execute_layer_relation, error, IsParentBlockUnknown) present in teku but no equivalent in grandine.
- **Evidence**:
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/gossip/blocks/RecentBlocksFetchService.java` → `setupSubscribers` L[145, 153]

#### B-393: execute_layer_relation / execute_layer_relation.error

- **Guard**: `IsSlotBeyondMaxAllowed`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, teku
- **Description**: Transition (execute_layer_relation, error, IsSlotBeyondMaxAllowed) present in teku but no equivalent in grandine.
- **Evidence**:
  - teku: `infrastructure/collections/src/main/java/tech/pegasys/teku/infrastructure/collections/LimitedMap.java` → `getMaxSize` L[99, 99]

#### B-394: execute_layer_relation / execute_layer_relation.error

- **Guard**: `IsExecutionLayerSyncing`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, teku
- **Description**: Transition (execute_layer_relation, error, IsExecutionLayerSyncing) present in teku but no equivalent in grandine.
- **Evidence**:
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionBuilderModule.java` → `isTransitionNotFinalized` L[355, 357]

#### B-395: execute_layer_relation / execute_layer_relation.error

- **Guard**: `IsNilPayloadStatusResponse`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, teku
- **Description**: Transition (execute_layer_relation, error, IsNilPayloadStatusResponse) present in teku but no equivalent in grandine.
- **Evidence**:
  - teku: `ethereum/executionclient/src/main/java/tech/pegasys/teku/ethereum/executionclient/ExecutionEngineClient.java` → `getPayloadV2` L[51, 51]

#### B-396: execute_layer_relation / execute_layer_relation.error

- **Guard**: `IsPayloadBlockHashMismatch`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, teku
- **Description**: Transition (execute_layer_relation, error, IsPayloadBlockHashMismatch) present in grandine but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]

#### B-397: execute_layer_relation / execute_layer_relation.error

- **Guard**: `IsParentBlockMissingInForkChoice`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, teku
- **Description**: Transition (execute_layer_relation, error, IsParentBlockMissingInForkChoice) present in grandine but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_blinded_beacon_block` L[658, 729]

#### B-398: execute_layer_relation / execute_layer_relation.mode

- **Guard**: `IsExecutionEnabled`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, teku
- **Description**: Transition (execute_layer_relation, mode, IsExecutionEnabled) present in grandine but no equivalent in teku.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `produce_blinded_block` L[1149, 1184]

#### B-399: execute_layer_relation / execute_layer_relation.mode

- **Guard**: `IsForkDenebOrLater`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, teku
- **Description**: Transition (execute_layer_relation, mode, IsForkDenebOrLater) present in teku but no equivalent in lighthouse.
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/beacon_block_reward.rs` → `compute_beacon_block_attestation_reward_altair_deneb` L[252, 310]

#### B-400: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `IsForkDenebOrLater`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (execute_layer_relation, exec, IsForkDenebOrLater) present in lodestar but no equivalent in grandine.
- **Evidence**:
  - grandine: `block_producer/src/block_producer.rs` → `build_beacon_block_without_state_root` L[732, 953]

#### B-401: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `IsNilPayloadStatusResponse`
- **Deviating client(s)**: grandine
- **All clients involved**: grandine, lodestar
- **Description**: Transition (execute_layer_relation, exec, IsNilPayloadStatusResponse) present in grandine but no equivalent in lodestar.
- **Evidence**:
  - grandine: `eth1_api/src/eth1_execution_engine.rs` → `notify_forkchoice_updated` L[46, 62]

#### B-402: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `IsPayloadStatusValid`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: grandine, lodestar, teku
- **Description**: Transition (execute_layer_relation, exec, IsPayloadStatusValid) present in grandine but no equivalent in lodestar. | Transition (execute_layer_relation, exec, IsPayloadStatusValid) present in teku but no equivalent in lodestar.
- **Evidence**:
  - grandine: `p2p/src/network.rs` → `run` L[284, 606]
  - teku: `ethereum/executionclient/src/main/java/tech/pegasys/teku/ethereum/executionclient/ExecutionEngineClient.java` → `getPayloadV2` L[51, 51]

#### B-403: execute_layer_relation / execute_layer_relation.exec

- **Guard**: `IsNilBeaconBlockBody`
- **Deviating client(s)**: teku
- **All clients involved**: lodestar, teku
- **Description**: Transition (execute_layer_relation, exec, IsNilBeaconBlockBody) present in lodestar but no equivalent in teku.
- **Evidence**:
  - teku: `ethereum/statetransition/src/main/java/tech/pegasys/teku/statetransition/block/BlockImporter.java` → `notifyBlockOperationSubscribers` L[224, 241]

### 🟡 Minor — Architectural Differences with Limited Attack Surface (2)

#### B-404: regular_sync / block_import

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Deviating client(s)**: prysm, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and teku perform weak subjectivity checkpoint validation during block import (check_block_against_weak_subjectivity_checkpoint / validateWeakSubjectivityPeriod). Prysm also has weak subjectivity verification infrastructure (NewWeakSubjectivityVerifier, VerifyWeakSubjectivity) but the evidence does not confirm it is called during regular_sync block import specifically. Grandine and lodestar do not show WS checks in the block import path. This is primarily an operator configuration concern rather than a remotely exploitable vulnerability.
- **⚠️ Security Note**: Weak subjectivity checks protect against long-range attacks but require an operator to configure a WS checkpoint at startup. This is NOT a remotely reachable consensus vulnerability — it depends on operator configuration and checkpoint source trust. The attack surface is limited to scenarios where a node syncs from a manipulated checkpoint, which is a local/trust issue, not a network-exploitable vulnerability. Prysm has WS infrastructure (refuting the original claim that it lacks WS checks entirely). The remaining gap in grandine/lodestar is a defense-in-depth measure.
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `check_block_against_weak_subjectivity_checkpoint` L[4087, 4142]
  - prysm: `beacon-chain/blockchain/weak_subjectivity_checks.go` → `NewWeakSubjectivityVerifier` L[32, 51]
  - teku: `services/beaconchain/src/main/java/tech/pegasys/teku/services/beaconchain/BeaconChainController.java` → `validateWeakSubjectivityPeriod` L[583, 590]

#### B-405: regular_sync / forkchoice_update

- **Guard**: `HasForkChoiceTransitionNotOccurred`
- **Deviating client(s)**: lighthouse, grandine, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse has additional forkchoice update override and notification logic (overridden_forkchoice_update_params, update_execution_engine_forkchoice). Lodestar also has shouldOverrideForkChoiceUpdate logic, refuting the claim that lighthouse uniquely has this feature. Grandine appears to unconditionally send forkchoice updates without checking whether a transition has occurred. The specific guard 'HasForkChoiceTransitionNotOccurred' is not found as a literal code pattern in any client — it appears to be a workflow abstraction. The practical impact is limited to edge cases where the EL might temporarily have stale parameters.
- **⚠️ Security Note**: The impact is limited — the EL would eventually receive the next forkchoiceUpdated call, correcting any stale state. The claim that lighthouse uniquely has this feature is refuted by lodestar having shouldOverrideForkChoiceUpdate. This is a minor robustness improvement, not a security vulnerability.
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `overridden_forkchoice_update_params` L[4848, 4863]
  - grandine: `fork_choice_control/src/mutator.rs` → `notify_forkchoice_updated` L[2586, 2609]
  - lodestar: `packages/fork-choice/src/forkChoice/forkChoice.ts` → `shouldOverrideForkChoiceUpdate` L[238, 286]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 6 | 10 | 19 | 0.6552 |
| `initial_sync` | 1 | 10 | 15 | 0.6000 |
| `initial_sync` | 2 | 12 | 16 | 0.5714 |
| `initial_sync` | 3 | 9 | 856 | 0.9596 |
| `initial_sync` | 4 | 5 | 865 | 0.9643 |
| | | | | |
| `regular_sync` | 1 | 10 | 753 | 0.9704 |
| `regular_sync` | 2 | 8 | 784 | 0.9655 |
| `regular_sync` | 3 | 10 | 806 | 0.9641 |
| `regular_sync` | 4 | 8 | 819 | 0.9635 |
| `regular_sync` | 5 | 10 | 17 | 0.6296 |
| `regular_sync` | 6 | 15 | 18 | 0.5455 |
| `regular_sync` | 7 | 14 | 14 | 0.5000 |
| `regular_sync` | 8 | 19 | 11 | 0.3667 |
| | | | | |
| `checkpoint_sync` | 1 | 15 | 13 | 0.4643 |
| `checkpoint_sync` | 2 | 11 | 633 | 0.9519 |
| `checkpoint_sync` | 3 | 7 | 659 | 0.9509 |
| `checkpoint_sync` | 4 | 4 | 691 | 0.9557 |
| | | | | |
| `attestation_generate` | 1 | 5 | 408 | 0.9761 |
| `attestation_generate` | 2 | 0 | 429 | 0.9862 |
| `attestation_generate` | 3 | 1 | 467 | 0.9894 |
| `attestation_generate` | 4 | 1 | 485 | 0.9898 |
| `attestation_generate` | 5 | 0 | 539 | 0.9890 |
| `attestation_generate` | 6 | 0 | 536 | 0.9889 |
| `attestation_generate` | 7 | 0 | 550 | 0.9928 |
| | | | | |
| `block_generate` | 1 | 7 | 532 | 0.9761 |
| `block_generate` | 2 | 15 | 16 | 0.5161 |
| `block_generate` | 3 | 5 | 749 | 0.9842 |
| `block_generate` | 4 | 2 | 803 | 0.9841 |
| | | | | |
| `aggregate` | 1 | 11 | 25 | 0.6944 |
| `aggregate` | 2 | 6 | 612 | 0.9903 |
| `aggregate` | 3 | 6 | 693 | 0.9900 |
| `aggregate` | 4 | 14 | 14 | 0.5000 |
| `aggregate` | 5 | 9 | 774 | 0.9847 |
| `aggregate` | 6 | 12 | 18 | 0.6000 |
| `aggregate` | 7 | 10 | 11 | 0.5238 |
| `aggregate` | 8 | 8 | 13 | 0.6190 |
| | | | | |
| `execute_layer_relation` | 1 | 15 | 13 | 0.4643 |
| `execute_layer_relation` | 2 | 15 | 716 | 0.9471 |
| `execute_layer_relation` | 3 | 10 | 13 | 0.5652 |
| `execute_layer_relation` | 4 | 9 | 1067 | 0.9691 |
| `execute_layer_relation` | 5 | 7 | 13 | 0.6500 |
| `execute_layer_relation` | 6 | 9 | 1154 | 0.9665 |
| `execute_layer_relation` | 7 | 9 | 1150 | 0.9591 |

## Parameter & Behavior Divergences (subsystem domains)


Total divergences: 26

## UDP/discv5 packet rate limit policy  (`discv5::udp_rate_limit_policy`)
- domain: `discv5`  type: `presence_split`  severity: **CRITICAL**
- 4 groups for 'UDP/discv5 packet rate limit policy': prysm,teku → 'absent'; lighthouse → 'lighthouse delegates discv5 packet filtering to the discv5 crate's built-in packet filter (enable_packet_filter), which is enabled by default and can be disabled via --disable-packet-filter. there is no custom udp byte/sec or per-ip packet rate limiter in lighthouse's own code. the rpc rate limiters (inbound/outbound) operate at the libp2p rpc protocol level, not at the udp/discv5 packet level. discv5-level peer/node banning is done via discv5.ban_node(node_id, none) and discv5.ban_ip(ip, none) with no explicit timeout (none = indefinite).'; grandine → 'uses inboundratelimiterconfig::default() and outboundratelimiterconfig::default() from eth2_libp2p when rate limiting is enabled. the concrete limit values are defined by the upstream library defaults, not by grandine itself. rate limiting is gated behind the `disable_rate_limiting` flag — when `disable_rate_limiting` is false (default), both inbound and outbound rate limiter configs are set to some(default).'; lodestar → 'lodestar's discv5 layer does not implement a udp-packet-level rate limiter. the rate limiting visible in the snippets is at the reqresp (rpc) layer, not the udp/discv5 transport layer. reqrespratelimiter uses a token-bucket (gca) limiter with per-peer and total quotas configurable per protocol id, applied via ratelimiter.allows(peerid, protocolid, requestcount) before serving inbound rpc requests. when a peer exceeds the limit, the peer is punished with peeraction.fatal (score deduction) via peerrpcscores.applyaction(peerid, peeraction.fatal, "rate_limit_rpc"). no per-ip or bytes/sec udp rate limiting is present in the provided snippets.'
- value groups:
    - `absent` <- prysm, teku
    - `lighthouse delegates discv5 packet filtering to the discv5 crate's built-in packet filter (enable_packet_filter), which is enabled by default and can be disabled via --disable-packet-filter. there is no custom udp byte/sec or per-ip packet rate limiter in lighthouse's own code. the rpc rate limiters (inbound/outbound) operate at the libp2p rpc protocol level, not at the udp/discv5 packet level. discv5-level peer/node banning is done via discv5.ban_node(node_id, none) and discv5.ban_ip(ip, none) with no explicit timeout (none = indefinite).` <- lighthouse
    - `uses inboundratelimiterconfig::default() and outboundratelimiterconfig::default() from eth2_libp2p when rate limiting is enabled. the concrete limit values are defined by the upstream library defaults, not by grandine itself. rate limiting is gated behind the `disable_rate_limiting` flag — when `disable_rate_limiting` is false (default), both inbound and outbound rate limiter configs are set to some(default).` <- grandine
    - `lodestar's discv5 layer does not implement a udp-packet-level rate limiter. the rate limiting visible in the snippets is at the reqresp (rpc) layer, not the udp/discv5 transport layer. reqrespratelimiter uses a token-bucket (gca) limiter with per-peer and total quotas configurable per protocol id, applied via ratelimiter.allows(peerid, protocolid, requestcount) before serving inbound rpc requests. when a peer exceeds the limit, the peer is punished with peeraction.fatal (score deduction) via peerrpcscores.applyaction(peerid, peeraction.fatal, "rate_limit_rpc"). no per-ip or bytes/sec udp rate limiting is present in the provided snippets.` <- lodestar
- deviating clients: grandine, lighthouse, lodestar

## Rate limiting enabled by default  (`discv5::rate_limit_default_enabled`)
- domain: `discv5`  type: `value_split`  severity: **CRITICAL**
- 5 groups for 'Rate limiting enabled by default': prysm → 'true — the rate limiter is constructed unconditionally in newratelimiter and newblocksfetcher with no cli toggle to disable it. it is always on.'; lighthouse → 'true (both inbound and outbound rpc rate limiters are enabled by default)'; grandine → 'true'; teku → 'true — rate trackers are unconditionally created for every peer in eth2peerfactory.create with no flag to disable them. the limits (peerblocksratelimit, peerblobsidecarsratelimit, peerrequestlimit) come from p2pconfig and are always applied.'; lodestar → 'rate limiting is enabled by default. the `enabled` getter returns `this.ratelimitmultiplier > 0`, meaning the limiter is active whenever the multiplier is greater than zero. the multiplier scales the configured quotas, and a non-zero value activates rate limiting. no explicit cli flag is shown in the snippets to toggle it on/off; instead it is governed by whether ratelimitmultiplier > 0.'
- value groups:
    - `true — the rate limiter is constructed unconditionally in newratelimiter and newblocksfetcher with no cli toggle to disable it. it is always on.` <- prysm
    - `true (both inbound and outbound rpc rate limiters are enabled by default)` <- lighthouse
    - `true` <- grandine
    - `true — rate trackers are unconditionally created for every peer in eth2peerfactory.create with no flag to disable them. the limits (peerblocksratelimit, peerblobsidecarsratelimit, peerrequestlimit) come from p2pconfig and are always applied.` <- teku
    - `rate limiting is enabled by default. the `enabled` getter returns `this.ratelimitmultiplier > 0`, meaning the limiter is active whenever the multiplier is greater than zero. the multiplier scales the configured quotas, and a non-zero value activates rate limiting. no explicit cli flag is shown in the snippets to toggle it on/off; instead it is governed by whether ratelimitmultiplier > 0.` <- lodestar
- deviating clients: grandine, lighthouse, lodestar, prysm, teku

## Scoring algorithm shape  (`peer_scoring::scoring_algorithm_shape`)
- domain: `peer_scoring`  type: `value_split`  severity: **CRITICAL**
- 5 groups for 'Scoring algorithm shape': prysm → 'weighted sum of four independent scorer components: badresponsesscorer (weight 0.3) + blockproviderscorer (weight 0.0) + peerstatusscorer (weight 0.3) + gossipscorer (weight 0.4). each component sub-score is multiplied by scorerweight = weight/totalweight, then summed and rounded via scoreroundingfactor. the gossip scorer sub-score is the raw libp2p gossipsub gossipscore passed through directly (appspecificscore returns 0).'; lighthouse → 'composite: libp2p gossipsub score (periodically synced from gossipsub.peer_score) + lighthouse application-layer score (incremental, modified via peeraction penalties). the gossipsub score is stored separately in `gossipsub_score` field and combined with lighthouse's own `lighthouse_score` to determine overall `score_state()`. lighthouse score is a cumulative score adjusted by discrete peeraction penalties (fatal=min_score, lowtolerance=-10, midtolerance=-5, hightolerance=-1). both scores independently influence state transitions (ban/disconnect/healthy). gossipsub score has its own state logic (ignore negative for top n peers), while lighthouse score triggers ban/disconnect independently.'; grandine → 'action-based peer reporting system (not a numeric weighted-sum). peers are reported via `report_peer(peer_id, peeraction, reportsource, reason)` which sends `serviceinboundmessage::reportpeer` to the network service. peeraction variants observed include `peeraction::lowtoleranceerror`. reportsource variants include `reportsource::processor` and `reportsource::syncservice`. no numeric peer score accumulation is visible in the provided snippets.'; teku → 'composite of two independent scoring layers: (1) application-layer reputation score — a simple additive integer score with adjustments (reputationadjustment), capped at max_reputation_score, with disconnect at disconnect_threshold; (2) libp2p gossipsub peer score — weighted-sum of topic scores (topicscorecap), app-specific score (appspecificweight), ip colocation factor (ipcolocationfactorweight/threshold), and behavioural penalty (behaviourpenaltyweight/decay/threshold). the gossipsub score is wired into peermanager via gossipnetwork.getgossip().getgossipscore(peerid) but is not merged into the app-layer reputation score. additionally, a separate subnet-based peer scoring (subnetscorer) scores peers by attestation/sync-committee/data-column subnet subscriptions for peer selection, using a 1/(n+1)^2 formula. these three scoring mechanisms operate independently.'; lodestar → 'composite: score = lodestarscore (app-layer reputation). if score <= min_lodestar_score_before_ban, return early (ignore gossipsub). otherwise: if gossipscore >= 0, score += gossipscore * gossipsub_positive_score_weight; else if not ignoring negative gossipsub score, score += gossipscore * gossipsub_negative_score_weight.'
- value groups:
    - `weighted sum of four independent scorer components: badresponsesscorer (weight 0.3) + blockproviderscorer (weight 0.0) + peerstatusscorer (weight 0.3) + gossipscorer (weight 0.4). each component sub-score is multiplied by scorerweight = weight/totalweight, then summed and rounded via scoreroundingfactor. the gossip scorer sub-score is the raw libp2p gossipsub gossipscore passed through directly (appspecificscore returns 0).` <- prysm
    - `composite: libp2p gossipsub score (periodically synced from gossipsub.peer_score) + lighthouse application-layer score (incremental, modified via peeraction penalties). the gossipsub score is stored separately in `gossipsub_score` field and combined with lighthouse's own `lighthouse_score` to determine overall `score_state()`. lighthouse score is a cumulative score adjusted by discrete peeraction penalties (fatal=min_score, lowtolerance=-10, midtolerance=-5, hightolerance=-1). both scores independently influence state transitions (ban/disconnect/healthy). gossipsub score has its own state logic (ignore negative for top n peers), while lighthouse score triggers ban/disconnect independently.` <- lighthouse
    - `action-based peer reporting system (not a numeric weighted-sum). peers are reported via `report_peer(peer_id, peeraction, reportsource, reason)` which sends `serviceinboundmessage::reportpeer` to the network service. peeraction variants observed include `peeraction::lowtoleranceerror`. reportsource variants include `reportsource::processor` and `reportsource::syncservice`. no numeric peer score accumulation is visible in the provided snippets.` <- grandine
    - `composite of two independent scoring layers: (1) application-layer reputation score — a simple additive integer score with adjustments (reputationadjustment), capped at max_reputation_score, with disconnect at disconnect_threshold; (2) libp2p gossipsub peer score — weighted-sum of topic scores (topicscorecap), app-specific score (appspecificweight), ip colocation factor (ipcolocationfactorweight/threshold), and behavioural penalty (behaviourpenaltyweight/decay/threshold). the gossipsub score is wired into peermanager via gossipnetwork.getgossip().getgossipscore(peerid) but is not merged into the app-layer reputation score. additionally, a separate subnet-based peer scoring (subnetscorer) scores peers by attestation/sync-committee/data-column subnet subscriptions for peer selection, using a 1/(n+1)^2 formula. these three scoring mechanisms operate independently.` <- teku
    - `composite: score = lodestarscore (app-layer reputation). if score <= min_lodestar_score_before_ban, return early (ignore gossipsub). otherwise: if gossipscore >= 0, score += gossipscore * gossipsub_positive_score_weight; else if not ignoring negative gossipsub score, score += gossipscore * gossipsub_negative_score_weight.` <- lodestar
- deviating clients: grandine, lighthouse, lodestar, prysm, teku

## Gossipsub score bridge weight  (`peer_scoring::gossipsub_bridge_weight`)
- domain: `peer_scoring`  type: `presence_split`  severity: **CRITICAL**
- 5 groups for 'Gossipsub score bridge weight': prysm → '0.4 (normalized: 0.4/1.0 = 0.4)'; lighthouse → 'app_specific_weight: 1.0. the gossipsub score is bridged into libp2p's peer scoring via the app_specific_weight parameter set to 1.0. the lighthouse application-layer score operates independently from the gossipsub score — both are tracked separately in the peerdb. the gossipsub_score field is synced from libp2p's gossipsub.peer_score() periodically, and the lighthouse_score is maintained via peeraction penalties. they are combined in `update_state()` to determine overall peer state.'; grandine → 'absent'; teku → 'no bridge — the gossipsub peer score (getgossipscore) is passed directly to peermanager as a separate callback, not multiplied or merged into the app-layer reputation score. the two scoring systems operate independently.'; lodestar → 'positive gossipsub score weighted by gossipsub_positive_score_weight; negative gossipsub score weighted by gossipsub_negative_score_weight. negative score can be ignored for top-n negative peers (toignorenegativepeers = ceil(targetpeers * allowed_negative_gossipsub_factor)) to allow recovery.'
- value groups:
    - `0.4 (normalized: 0.4/1.0 = 0.4)` <- prysm
    - `app_specific_weight: 1.0. the gossipsub score is bridged into libp2p's peer scoring via the app_specific_weight parameter set to 1.0. the lighthouse application-layer score operates independently from the gossipsub score — both are tracked separately in the peerdb. the gossipsub_score field is synced from libp2p's gossipsub.peer_score() periodically, and the lighthouse_score is maintained via peeraction penalties. they are combined in `update_state()` to determine overall peer state.` <- lighthouse
    - `absent` <- grandine
    - `no bridge — the gossipsub peer score (getgossipscore) is passed directly to peermanager as a separate callback, not multiplied or merged into the app-layer reputation score. the two scoring systems operate independently.` <- teku
    - `positive gossipsub score weighted by gossipsub_positive_score_weight; negative gossipsub score weighted by gossipsub_negative_score_weight. negative score can be ignored for top-n negative peers (toignorenegativepeers = ceil(targetpeers * allowed_negative_gossipsub_factor)) to allow recovery.` <- lodestar
- deviating clients: grandine, lighthouse, lodestar, prysm, teku

## Gossipsub gossipThreshold — below this score peer is excluded from gossip mesh  (`peer_scoring::gossip_threshold`)
- domain: `peer_scoring`  type: `value_split`  severity: **CRITICAL**
- 2 groups for 'Gossipsub gossipThreshold — below this score peer is excluded from gossip mesh': prysm → '-4000'; teku → 'gossipthreshold (parameter name only; literal value not visible in snippets). part of gossipscoringconfig.build().'
- value groups:
    - `-4000` <- prysm
    - `gossipthreshold (parameter name only; literal value not visible in snippets). part of gossipscoringconfig.build().` <- teku
- deviating clients: prysm, teku

## Gossipsub publishThreshold — below this score peer is not published to  (`peer_scoring::publish_threshold`)
- domain: `peer_scoring`  type: `value_split`  severity: **CRITICAL**
- 2 groups for 'Gossipsub publishThreshold — below this score peer is not published to': prysm → '-8000'; teku → 'publishthreshold (parameter name only; literal value not visible in snippets). part of gossipscoringconfig.build().'
- value groups:
    - `-8000` <- prysm
    - `publishthreshold (parameter name only; literal value not visible in snippets). part of gossipscoringconfig.build().` <- teku
- deviating clients: prysm, teku

## Gossipsub graylistThreshold — below this score peer is graylisted  (`peer_scoring::graylist_threshold`)
- domain: `peer_scoring`  type: `value_split`  severity: **CRITICAL**
- 2 groups for 'Gossipsub graylistThreshold — below this score peer is graylisted': prysm → '-16000'; teku → 'graylistthreshold (parameter name only; literal value not visible in snippets). part of gossipscoringconfig.build().'
- value groups:
    - `-16000` <- prysm
    - `graylistthreshold (parameter name only; literal value not visible in snippets). part of gossipscoringconfig.build().` <- teku
- deviating clients: prysm, teku

## Gossipsub acceptPXThreshold — minimum score to accept PX data from a peer  (`peer_scoring::accept_px_threshold`)
- domain: `peer_scoring`  type: `value_split`  severity: **CRITICAL**
- 2 groups for 'Gossipsub acceptPXThreshold — minimum score to accept PX data from a peer': prysm → '100'; teku → 'acceptpxthreshold (parameter name only; literal value not visible in snippets). part of gossipscoringconfig.build().'
- value groups:
    - `100` <- prysm
    - `acceptpxthreshold (parameter name only; literal value not visible in snippets). part of gossipscoringconfig.build().` <- teku
- deviating clients: prysm, teku

## Gossipsub opportunisticGraftThreshold — threshold for opportunistic grafting  (`peer_scoring::opportunistic_graft_threshold`)
- domain: `peer_scoring`  type: `value_split`  severity: **CRITICAL**
- 2 groups for 'Gossipsub opportunisticGraftThreshold — threshold for opportunistic grafting': prysm → '5'; teku → 'opportunisticgraftthreshold (parameter name only; literal value not visible in snippets). part of gossipscoringconfig.build().'
- value groups:
    - `5` <- prysm
    - `opportunisticgraftthreshold (parameter name only; literal value not visible in snippets). part of gossipscoringconfig.build().` <- teku
- deviating clients: prysm, teku

## Gossipsub per-topic score cap  (`peer_scoring::topic_score_cap`)
- domain: `peer_scoring`  type: `value_split`  severity: **MAJOR**
- 3 groups for 'Gossipsub per-topic score cap': prysm → '32.72'; lighthouse → 'max_positive_score * 0.5'; teku → 'topicscorecap (parameter name only; literal value not visible in snippets). configured via gossippeerscoringconfig.'
- value groups:
    - `32.72` <- prysm
    - `max_positive_score * 0.5` <- lighthouse
    - `topicscorecap (parameter name only; literal value not visible in snippets). configured via gossippeerscoringconfig.` <- teku
- deviating clients: lighthouse, prysm, teku

## Gossipsub appSpecificWeight — weight of app-specific score in gossipsub peer score  (`peer_scoring::app_specific_weight`)
- domain: `peer_scoring`  type: `value_split`  severity: **MAJOR**
- 2 groups for 'Gossipsub appSpecificWeight — weight of app-specific score in gossipsub peer score': prysm → '1'; teku → 'appspecificweight (parameter name only; literal value not visible in snippets). configured via gossippeerscoringconfig and passed to gossippeerscoreparams.'
- value groups:
    - `1` <- prysm
    - `appspecificweight (parameter name only; literal value not visible in snippets). configured via gossippeerscoringconfig and passed to gossippeerscoreparams.` <- teku
- deviating clients: prysm, teku

## Gossipsub ipColocationFactorWeight — penalty weight for IP colocation  (`peer_scoring::ip_colocation_factor_weight`)
- domain: `peer_scoring`  type: `value_split`  severity: **MAJOR**
- 3 groups for 'Gossipsub ipColocationFactorWeight — penalty weight for IP colocation': prysm → '-35.11'; lighthouse → '-topic_score_cap (= -(max_positive_score * 0.5))'; teku → 'ipcolocationfactorweight (parameter name only; literal value not visible in snippets).'
- value groups:
    - `-35.11` <- prysm
    - `-topic_score_cap (= -(max_positive_score * 0.5))` <- lighthouse
    - `ipcolocationfactorweight (parameter name only; literal value not visible in snippets).` <- teku
- deviating clients: lighthouse, prysm, teku

## Gossipsub ipColocationFactorThreshold — threshold for IP colocation penalty  (`peer_scoring::ip_colocation_factor_threshold`)
- domain: `peer_scoring`  type: `value_split`  severity: **CRITICAL**
- 3 groups for 'Gossipsub ipColocationFactorThreshold — threshold for IP colocation penalty': prysm → '10'; lighthouse → '8.0 (allow up to 8 nodes per ip)'; teku → 'ipcolocationfactorthreshold (parameter name only; literal value not visible in snippets).'
- value groups:
    - `10` <- prysm
    - `8.0 (allow up to 8 nodes per ip)` <- lighthouse
    - `ipcolocationfactorthreshold (parameter name only; literal value not visible in snippets).` <- teku
- deviating clients: lighthouse, prysm, teku

## Gossipsub behaviourPenaltyWeight — weight for behavioural penalty  (`peer_scoring::behaviour_penalty_weight`)
- domain: `peer_scoring`  type: `value_split`  severity: **CRITICAL**
- 3 groups for 'Gossipsub behaviourPenaltyWeight — weight for behavioural penalty': prysm → '-15.92'; lighthouse → 'gossip_threshold / target_value^2, where target_value = decay_convergence(behaviour_penalty_decay, 10.0/slots_per_epoch) - behaviour_penalty_threshold'; teku → 'behaviourpenaltyweight (parameter name only; literal value not visible in snippets).'
- value groups:
    - `-15.92` <- prysm
    - `gossip_threshold / target_value^2, where target_value = decay_convergence(behaviour_penalty_decay, 10.0/slots_per_epoch) - behaviour_penalty_threshold` <- lighthouse
    - `behaviourpenaltyweight (parameter name only; literal value not visible in snippets).` <- teku
- deviating clients: lighthouse, prysm, teku

## Gossipsub behaviourPenaltyThreshold — threshold for behavioural penalty activation  (`peer_scoring::behaviour_penalty_threshold`)
- domain: `peer_scoring`  type: `value_split`  severity: **CRITICAL**
- 3 groups for 'Gossipsub behaviourPenaltyThreshold — threshold for behavioural penalty activation': prysm → '6'; lighthouse → '6.0'; teku → 'behaviourpenaltythreshold (parameter name only; literal value not visible in snippets).'
- value groups:
    - `6` <- prysm
    - `6.0` <- lighthouse
    - `behaviourpenaltythreshold (parameter name only; literal value not visible in snippets).` <- teku
- deviating clients: lighthouse, prysm, teku

## Gossipsub behaviourPenaltyDecay — decay rate for behavioural penalty  (`peer_scoring::behaviour_penalty_decay`)
- domain: `peer_scoring`  type: `value_split`  severity: **CRITICAL**
- 3 groups for 'Gossipsub behaviourPenaltyDecay — decay rate for behavioural penalty': prysm → 'scoredecay(tenepochs)'; lighthouse → 'score_parameter_decay(epoch * 10)'; teku → 'behaviourpenaltydecay (parameter name only; literal value not visible in snippets).'
- value groups:
    - `scoredecay(tenepochs)` <- prysm
    - `score_parameter_decay(epoch * 10)` <- lighthouse
    - `behaviourpenaltydecay (parameter name only; literal value not visible in snippets).` <- teku
- deviating clients: lighthouse, prysm, teku

## Gossipsub decayInterval  (`peer_scoring::gossipsub_decay_interval`)
- domain: `peer_scoring`  type: `value_split`  severity: **MAJOR**
- 2 groups for 'Gossipsub decayInterval': prysm → 'oneslotduration()'; lodestar → 'config.slot_duration_ms (1 slot)'
- value groups:
    - `oneslotduration()` <- prysm
    - `config.slot_duration_ms (1 slot)` <- lodestar
- deviating clients: lodestar, prysm

## Gossipsub decayToZero  (`peer_scoring::gossipsub_decay_to_zero`)
- domain: `peer_scoring`  type: `value_split`  severity: **MAJOR**
- 2 groups for 'Gossipsub decayToZero': prysm → 'decaytozero'; lodestar → '0.01'
- value groups:
    - `decaytozero` <- prysm
    - `0.01` <- lodestar
- deviating clients: lodestar, prysm

## Score decay half-life  (`peer_scoring::score_decay_halflife`)
- domain: `peer_scoring`  type: `presence_split`  severity: **CRITICAL**
- 5 groups for 'Score decay half-life': prysm → 'gossipsub: decayinterval = oneslotduration() (~12s), behaviour penalty decay = scoredecay(tenepochs). app-layer: blockproviderscorer has decayinterval default (defaultblockproviderdecayinterval), badresponsesscorer has defaultbadresponsesdecayinterval. blockproviderscorer.decay subtracts a fixed decay amount per interval.'; lighthouse → 'gossipsub score uses `decay_interval` (configurable, set as a tokio interval timer) and `decay_to_zero` threshold. behaviour penalty decay = score_parameter_decay(epoch * 10). slow peer decay = 0.1. the decay_interval is used as the periodic update interval for gossipsub score refresh.'; grandine → 'absent'; teku → 'two decay mechanisms: (1) app-layer reputation: no decay half-life — score is reset to default_score on ban/disconnect, no periodic decay. (2) gossipsub score: decayinterval and decaytozero parameters configured via gossippeerscoringconfig, but literal values not visible in snippets.'; lodestar → 'gossipsub score params: decayinterval = slot_duration_ms, decaytozero = 0.01. behaviour penalty decay = scoreparameterdecaywithbase(epochdurationms*10, decayintervalms, decaytozero) i.e. 10 epochs. retain score for 100 epochs after disconnect. app-layer score store prunes entries where abs(newscore) < score_threshold on each update() call.'
- value groups:
    - `gossipsub: decayinterval = oneslotduration() (~12s), behaviour penalty decay = scoredecay(tenepochs). app-layer: blockproviderscorer has decayinterval default (defaultblockproviderdecayinterval), badresponsesscorer has defaultbadresponsesdecayinterval. blockproviderscorer.decay subtracts a fixed decay amount per interval.` <- prysm
    - `gossipsub score uses `decay_interval` (configurable, set as a tokio interval timer) and `decay_to_zero` threshold. behaviour penalty decay = score_parameter_decay(epoch * 10). slow peer decay = 0.1. the decay_interval is used as the periodic update interval for gossipsub score refresh.` <- lighthouse
    - `absent` <- grandine
    - `two decay mechanisms: (1) app-layer reputation: no decay half-life — score is reset to default_score on ban/disconnect, no periodic decay. (2) gossipsub score: decayinterval and decaytozero parameters configured via gossippeerscoringconfig, but literal values not visible in snippets.` <- teku
    - `gossipsub score params: decayinterval = slot_duration_ms, decaytozero = 0.01. behaviour penalty decay = scoreparameterdecaywithbase(epochdurationms*10, decayintervalms, decaytozero) i.e. 10 epochs. retain score for 100 epochs after disconnect. app-layer score store prunes entries where abs(newscore) < score_threshold on each update() call.` <- lodestar
- deviating clients: grandine, lighthouse, lodestar, prysm, teku

## Disconnect threshold  (`peer_scoring::disconnect_threshold`)
- domain: `peer_scoring`  type: `presence_split`  severity: **CRITICAL**
- 4 groups for 'Disconnect threshold': prysm,grandine → 'absent'; lighthouse → 'peer transitions to disconnected when lighthouse score crosses below a threshold determined by `update_state()`. the score_state() method categorizes peers into healthy/banned/disconnected based on score thresholds. disconnected peers get goodbyereason::badscore. the exact numeric threshold is in `score.rs` `update_state()` (not fully shown in snippets), but the mechanism is: score decays, and when it falls below the disconnect threshold, scoretransitionresult::disconnected is returned.'; teku → 'disconnect_threshold (constant name only; literal value not visible in snippets). when newscore <= disconnect_threshold, peer is disconnected with disconnectreason.remote_fault.'; lodestar → 'min_score_before_disconnect — score <= min_score_before_disconnect yields scorestate.disconnected'
- value groups:
    - `absent` <- grandine, prysm
    - `peer transitions to disconnected when lighthouse score crosses below a threshold determined by `update_state()`. the score_state() method categorizes peers into healthy/banned/disconnected based on score thresholds. disconnected peers get goodbyereason::badscore. the exact numeric threshold is in `score.rs` `update_state()` (not fully shown in snippets), but the mechanism is: score decays, and when it falls below the disconnect threshold, scoretransitionresult::disconnected is returned.` <- lighthouse
    - `disconnect_threshold (constant name only; literal value not visible in snippets). when newscore <= disconnect_threshold, peer is disconnected with disconnectreason.remote_fault.` <- teku
    - `min_score_before_disconnect — score <= min_score_before_disconnect yields scorestate.disconnected` <- lodestar
- deviating clients: lighthouse, lodestar, teku

## Ban threshold  (`peer_scoring::ban_threshold`)
- domain: `peer_scoring`  type: `presence_split`  severity: **CRITICAL**
- 5 groups for 'Ban threshold': prysm → 'app-layer: peer is 'bad' if badresponses >= config.threshold or peer status has terminal error or gossipscore < -4000 (gossipthreshold). gossipsub: graylistthreshold = -16000.'; lighthouse → 'peer is banned when lighthouse score falls below ban threshold (determined by `update_state()` in score.rs). peeraction::fatal immediately sets score to min_score, triggering ban. for gossipsub, gossip_threshold=-4000.0 triggers state transitions. the ban operation goes through banoperation variants (readytoban, disconnectthepeer, peerdisconnecting, temporaryban).'; grandine → 'absent'; teku → 'same as disconnect_threshold — when newscore <= disconnect_threshold, peer is banned (suitableafter set to currenttime + ban_period, score reset to default_score). there is no separate ban threshold; the disconnect threshold is the ban trigger.'; lodestar → 'min_score_before_ban — score <= min_score_before_ban yields scorestate.banned'
- value groups:
    - `app-layer: peer is 'bad' if badresponses >= config.threshold or peer status has terminal error or gossipscore < -4000 (gossipthreshold). gossipsub: graylistthreshold = -16000.` <- prysm
    - `peer is banned when lighthouse score falls below ban threshold (determined by `update_state()` in score.rs). peeraction::fatal immediately sets score to min_score, triggering ban. for gossipsub, gossip_threshold=-4000.0 triggers state transitions. the ban operation goes through banoperation variants (readytoban, disconnectthepeer, peerdisconnecting, temporaryban).` <- lighthouse
    - `absent` <- grandine
    - `same as disconnect_threshold — when newscore <= disconnect_threshold, peer is banned (suitableafter set to currenttime + ban_period, score reset to default_score). there is no separate ban threshold; the disconnect threshold is the ban trigger.` <- teku
    - `min_score_before_ban — score <= min_score_before_ban yields scorestate.banned` <- lodestar
- deviating clients: grandine, lighthouse, lodestar, prysm, teku

## Ban cooldown  (`peer_scoring::ban_cooldown_seconds`)
- domain: `peer_scoring`  type: `presence_split`  severity: **CRITICAL**
- 4 groups for 'Ban cooldown': prysm,grandine → 'absent'; lighthouse → 'retain_score = epoch * 100 (seconds). the gossipsub score is retained for 100 epochs after a peer is banned/disconnected. additionally, banned_before_decay mechanism exists: gossipsub score only updates when `last_updated <= instant::now()`, meaning a time-based cooldown prevents score decay during the ban period. the exact banned_before_decay duration constant is referenced but not shown in snippets.'; teku → 'ban_period (constant name only; literal value not visible in snippets). applied as currenttime.plus(ban_period) in both adjustreputation and reportdisconnection paths.'; lodestar → 'banned peers set lastupdate = date.now() + cool_down_before_decay_ms. for banned and score_too_low goodbye reasons, applyreconnectioncooldown returns no_cool_down_applied (relies on scoring system decay). for other reasons: inbound_disconnect/too_many_peers=5min, error/client_shutdown=60min, irrelevant_network=240min.'
- value groups:
    - `absent` <- grandine, prysm
    - `retain_score = epoch * 100 (seconds). the gossipsub score is retained for 100 epochs after a peer is banned/disconnected. additionally, banned_before_decay mechanism exists: gossipsub score only updates when `last_updated <= instant::now()`, meaning a time-based cooldown prevents score decay during the ban period. the exact banned_before_decay duration constant is referenced but not shown in snippets.` <- lighthouse
    - `ban_period (constant name only; literal value not visible in snippets). applied as currenttime.plus(ban_period) in both adjustreputation and reportdisconnection paths.` <- teku
    - `banned peers set lastupdate = date.now() + cool_down_before_decay_ms. for banned and score_too_low goodbye reasons, applyreconnectioncooldown returns no_cool_down_applied (relies on scoring system decay). for other reasons: inbound_disconnect/too_many_peers=5min, error/client_shutdown=60min, irrelevant_network=240min.` <- lodestar
- deviating clients: lighthouse, lodestar, teku

## Trusted peer value  (`peer_scoring::trusted_peer_value`)
- domain: `peer_scoring`  type: `presence_split`  severity: **MAJOR**
- 4 groups for 'Trusted peer value': prysm,grandine → 'absent'; lighthouse → 'trusted peers are exempt from all peer action scoring penalties. `apply_peer_action_to_score` checks `if !self.is_trusted` before applying any peeraction. trusted peers never receive score deductions from application-layer penalties.'; teku → 'static peers are exempt from reputation adjustments entirely — adjustreputation returns false (no disconnect) for peerconnectiontype.static peers. no score value is assigned; instead reputation scoring is bypassed.'; lodestar → 'max_score — new peers initialized with lodestarscore=max_score, score=max_score'
- value groups:
    - `absent` <- grandine, prysm
    - `trusted peers are exempt from all peer action scoring penalties. `apply_peer_action_to_score` checks `if !self.is_trusted` before applying any peeraction. trusted peers never receive score deductions from application-layer penalties.` <- lighthouse
    - `static peers are exempt from reputation adjustments entirely — adjustreputation returns false (no disconnect) for peerconnectiontype.static peers. no score value is assigned; instead reputation scoring is bypassed.` <- teku
    - `max_score — new peers initialized with lodestarscore=max_score, score=max_score` <- lodestar
- deviating clients: lighthouse, lodestar, teku

## Allowed negative gossipsub factor  (`peer_scoring::allowed_negative_gossipsub_factor`)
- domain: `peer_scoring`  type: `value_split`  severity: **MAJOR**
- 2 groups for 'Allowed negative gossipsub factor': lighthouse → 'allowed_negative_gossipsub_factor — fraction of target_peers allowed to have negative gossipsub scores without being penalized (top n negative peers by score are ignored). computed as (target_peers * allowed_negative_gossipsub_factor).ceil() as usize. constant value not shown in snippets.'; lodestar → 'allowed_negative_gossipsub_factor — toignorenegativepeers = ceil(targetpeers * allowed_negative_gossipsub_factor)'
- value groups:
    - `allowed_negative_gossipsub_factor — fraction of target_peers allowed to have negative gossipsub scores without being penalized (top n negative peers by score are ignored). computed as (target_peers * allowed_negative_gossipsub_factor).ceil() as usize. constant value not shown in snippets.` <- lighthouse
    - `allowed_negative_gossipsub_factor — toignorenegativepeers = ceil(targetpeers * allowed_negative_gossipsub_factor)` <- lodestar
- deviating clients: lighthouse, lodestar

## Pruning trigger condition  (`peer_management::prune_trigger_condition`)
- domain: `peer_management`  type: `value_split`  severity: **CRITICAL**
- 2 groups for 'Pruning trigger condition': prysm → 'pruning is triggered when len(store.peers()) > store.config().maxpeers (for disconnected peer pruning) or when len(activepeers) > connectedpeerlimit() (for connected peer pruning)'; lighthouse → 'connected_peer_count > target_peers (not max_peers)'
- value groups:
    - `pruning is triggered when len(store.peers()) > store.config().maxpeers (for disconnected peer pruning) or when len(activepeers) > connectedpeerlimit() (for connected peer pruning)` <- prysm
    - `connected_peer_count > target_peers (not max_peers)` <- lighthouse
- deviating clients: lighthouse, prysm

## Reconnection cooldown duration  (`peer_management::reconnection_cooldown`)
- domain: `peer_management`  type: `presence_split`  severity: **CRITICAL**
- 2 groups for 'Reconnection cooldown duration': lighthouse → 'temporary ban prevents reconnection; unbanned via unban_temporary_banned_peers() in heartbeat. only applied when at target_peers capacity.'; grandine → 'absent'
- value groups:
    - `temporary ban prevents reconnection; unbanned via unban_temporary_banned_peers() in heartbeat. only applied when at target_peers capacity.` <- lighthouse
    - `absent` <- grandine
- deviating clients: grandine, lighthouse
