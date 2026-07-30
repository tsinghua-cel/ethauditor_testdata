# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-06T08:01:42.483022+00:00
**Logic Diff Rate (B-class)**: 0.6875
**Force Stopped**: False
**Convergence Reason**: Deep-dive MAX_ITER (5) reached at iteration 14. B-class count: 11.

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **16** differences were identified: **5** A-class (vocabulary/naming, auto-resolved) and **11** B-class (structural logic divergences). **Security assessment**: 4 CRITICAL and 7 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`block_generate`** with 3 diffs (2 B-class). The client with the most unique implementation choices is **prysm** (deviating in 10 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 5 |
| B-class (structural logic) diffs | 11 |
| — 🔴 CRITICAL | 4 |
| — 🟠 MAJOR | 7 |
| — 🟡 MINOR | 0 |
| Total diffs | 16 |
| Workflows with full agreement | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `block_generate` | 1 | 2 | 3 | 94% |
| `execute_layer_relation` | 1 | 2 | 3 | 92% |
| `initial_sync` | 1 | 2 | 3 | 95% |
| `regular_sync` | 2 | 1 | 3 | 97% |
| `checkpoint_sync` | 0 | 2 | 2 | 93% |
| `aggregate` | 0 | 1 | 1 | 95% |
| `attestation_generate` | 0 | 1 | 1 | 96% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **prysm** | 5 | 11 | 10 | 16 |
| **lodestar** | 5 | 11 | 6 | 16 |
| **teku** | 5 | 11 | 6 | 16 |
| **grandine** | 5 | 11 | 5 | 16 |
| **lighthouse** | 0 | 0 | 0 | 0 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / process_batch

- **Guard**: `MaxPeerPenaltiesReachedForRangeSync`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Rename directive**: Teku and Lodestar use 'RangeSyncMaxBlockRetriesReached' to indicate max block retries, while Prysm and Grandine use 'MaxPeerPenaltiesReachedForRangeSync' for general max peer penalties in range sync. These are semantically similar for penalizing a peer for repeated failures. Aligning to 'MaxPeerPenaltiesReachedForRangeSync'.

### A-2: regular_sync / defer_block

- **Guard**: `IsTimelyBlock`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Rename directive**: Prysm uses 'IsTimelyBlock' for proposer boost, while Teku uses 'BlockIsTimely' for deferred block processing. These are semantically equivalent checks for block timeliness. Aligning to 'IsTimelyBlock'.

### A-3: regular_sync / process_gossip_block

- **Guard**: `BlockRequiresBlobSidecars`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Rename directive**: Prysm and Grandine use 'BlockRequiresBlobSidecars'. Teku uses 'BeaconBlockHasBlobSidecars'. Lodestar uses 'BlockRequiresBlobSidecars AND BlobSidecarsAreMissingForGossipBlock'. All refer to the necessity of blob sidecars for a block. Aligning to 'BlockRequiresBlobSidecars'.

### A-4: block_generate / prepare_payload_attributes

- **Guard**: `ExecutionPayloadAttributesAreAvailable`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Rename directive**: Prysm and Grandine use 'ExecutionPayloadAttributesAreAvailable'. Teku uses 'ExecutionEngineReadyForPayloadAttributes'. These are semantically equivalent. Aligning to 'ExecutionPayloadAttributesAreAvailable'.

### A-5: execute_layer_relation / optimistic_sync_active

- **Guard**: `OptimisticHeadIsTooFarBehindFinalized`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Rename directive**: Grandine and Teku use 'OptimisticHeadIsTooFarBehindFinalized'. Prysm and Lodestar use 'IsOptimisticHeadTooDeep'. These are semantically equivalent for detecting a problematic optimistic sync state. Aligning to 'OptimisticHeadIsTooFarBehindFinalized'.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (4)

#### B-1: attestation_generate / slashing_check

- **Guard**: `HasAlreadyAttested`
- **Deviating client(s)**: prysm, grandine, lodestar
- **All clients involved**: prysm, grandine, teku, lodestar
- **Description**: Teku explicitly checks for 'HasAlreadyAttested' during the slashing protection phase for attestation generation, leading to the duty being missed. Prysm, Grandine, and Lodestar do not have this explicit guard.
- **⚠️ Security Note**: Missing an explicit check for 'HasAlreadyAttested' could lead a validator client to inadvertently sign a second attestation for the same slot, even if it's not strictly 'slashable' by other criteria. This increases the risk of the validator being slashed if the underlying slashing protection database is not fully synchronized or has a bug, or if the client logic doesn't correctly prevent it otherwise. Teku's explicit check adds a layer of safety against self-slashing.
- **Evidence**:
  - teku: `teku/validator/coordinator/AttestationDutyService.java` → `performDuty` L[138, 140]

#### B-2: block_generate / assemble_block

- **Guard**: `BlockRequiresBlobSidecars`
- **Deviating client(s)**: prysm, grandine, lodestar
- **All clients involved**: prysm, grandine, teku, lodestar
- **Description**: Teku has a dedicated 'generate_blobs' state, explicitly triggered by 'BlockRequiresBlobSidecars', where it checks 'KzgCeremonyParametersAreLoaded' and 'RequiredBlobsAreMissingForProposal'. Prysm and Lodestar integrate 'GenerateKzgCommitments' as an action within their block assembly or slashing check states, without a distinct state for blob generation and its specific guards. Grandine's logic is less clear on this aspect.
- **⚠️ Security Note**: While other clients likely perform these checks implicitly, a dedicated state with explicit guards like Teku's provides clearer separation of concerns and stronger guarantees that Kzg ceremony parameters are correctly loaded and all required blobs are available *before* proceeding. Lack of explicit checks here could lead to blocks being proposed with invalid or missing blobs, causing attestation failures or issues with data availability.
- **Evidence**:
  - teku: `teku/validator/coordinator/BeaconBlockProposer.java` → `produceBlock` L[235, 240]

#### B-3: aggregate / compute_selection_proof

- **Guard**: `AggregatorSelectionProofIsValid`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, grandine, teku, lodestar
- **Description**: Teku records 'RecordAggregatorDutyPerformed' *before* computing the selection proof. Prysm records it *after* successfully publishing the aggregate. This means Teku might record a duty as performed even if it fails later during proof generation or publishing.
- **⚠️ Security Note**: Recording aggregator duty as 'performed' prematurely (as Teku does) could lead to an inaccurate representation of network health and validator performance metrics. While not directly a consensus or slashing risk, it could mask underlying issues with the aggregation process or a validator's ability to fulfill its duties, potentially delaying detection of problems that could impact network efficiency or proposer profitability.
- **Evidence**:
  - prysm: `prysm/validator/client/aggregate/coordinator.go` → `(*Coordinator).RunAggregator` L[156, 157]
  - grandine: `eth2_libp2p/src/validator_manager/mod.rs` → `ValidatorManager::do_aggregator_duties` L[590, 600]
  - teku: `teku/validator/coordinator/AttestationAggregationService.java` → `performDuty` L[112, 115]
  - lodestar: `packages/validator/src/attestation/aggregatorManager.ts` → `AggregatorManager.prototype.computeAggregatorSelectionProof` L[130, 140]

#### B-4: execute_layer_relation / optimistic_sync_active

- **Guard**: `OptimisticHeadIsTooFarBehindFinalized`
- **Deviating client(s)**: teku, prysm
- **All clients involved**: prysm, grandine, teku, lodestar
- **Description**: Divergent recovery strategies when the optimistic head is too far behind finalized. Prysm 'ForceElResync'. Grandine 'StopOptimisticImport'. Teku 'InvalidateBlockAndDescendants' and 'RollbackForkChoiceToValidAncestor'. Lodestar 'StopOptimisticImport'. Teku's explicit chain rollback is a more aggressive recovery.
- **⚠️ Security Note**: Divergent recovery strategies could lead to different clients recovering to different chain states, potentially causing a consensus split. Teku's decision to 'InvalidateBlockAndDescendants' and 'RollbackForkChoiceToValidAncestor' is a strong reaction that other clients do not explicitly mirror, creating a significant risk of divergent chain views if an attacker can manipulate the optimistic sync state.
- **Evidence**:
  - prysm: `prysm/beacon-chain/execution/service.go` → `(*Service).MonitorELStatus` L[186, 186]
  - grandine: `eth2_libp2p/src/engine_api/mod.rs` → `EngineApi::on_tick` L[180, 190]
  - teku: `teku/ethereum/execution/ExecutionLayerManagerImpl.java` → `checkOptimisticSyncStatus` L[290, 295]

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (7)

#### B-5: initial_sync / stalled

- **Guard**: `MaxPeerPenaltiesReachedForRangeSync`
- **Deviating client(s)**: prysm, grandine, teku
- **All clients involved**: prysm, grandine, teku, lodestar
- **Description**: Divergent actions upon reaching maximum peer penalties during range sync. Prysm transitions to a terminal 'failed' state without explicitly banning the peer. Grandine and Teku explicitly 'BanPeer' and then attempt to select a new peer or restart sync. Lodestar bans the peer and transitions to a terminal 'failed' state.
- **⚠️ Security Note**: Clients that do not explicitly ban a malicious peer after max penalties are more susceptible to sustained attacks (e.g., eclipse attacks, DoS) by a persistent bad actor. The attacker can keep trying to connect, forcing the client into a failed state without being permanently penalized. Grandine and Teku's approach of banning and retrying offers better resilience compared to Prysm's immediate failure.
- **Evidence**:
  - prysm: `prysm/beacon-chain/sync/range_sync/range_sync.go` → `(*RangeSync).handleStall` L[212, 213]
  - grandine: `eth2_libp2p/src/sync/range_sync/mod.rs` → `RangeSync::register_failure` L[700, 710]

#### B-6: initial_sync / process_batch

- **Guard**: `RangeSyncBlobKzgProofIsInvalid`
- **Deviating client(s)**: prysm, teku
- **All clients involved**: prysm, grandine, teku, lodestar
- **Description**: Grandine and Lodestar explicitly check for 'RangeSyncBlobKzgProofIsInvalid' during range sync batch validation. Prysm and Teku do not have this explicit guard, relying instead on a more general 'RangeSyncBatchValidationFailed' or implicit validation during block processing.
- **⚠️ Security Note**: Clients that do not explicitly validate KZG proofs for blobs received during range sync might accept blocks with invalid blobs, leading to a divergent view of the chain's data availability layer. An attacker could craft blocks with invalid blob sidecars and attempt to propagate them, causing these clients to build on an incorrect chain state or stall. Explicit validation provides an earlier and stronger defense.
- **Evidence**:
  - grandine: `eth2_libp2p/src/sync/range_sync/mod.rs` → `RangeSync::process_buffered_blocks_and_blobs` L[610, 620]

#### B-7: regular_sync / handling_block_dependencies

- **Guard**: `BlockRequestTimedOut`
- **Deviating client(s)**: prysm, teku
- **All clients involved**: prysm, grandine, teku, lodestar
- **Description**: Grandine has dedicated states ('stalled_block_request', 'stalled_blob_request') with explicit actions like 'MarkBlockAsStalled', 'MarkPeerAsStalled', and 'DecreasePeerScore' for handling stalled requests for missing blocks or blob sidecars. Prysm and Teku defer blocks but lack explicit states or guards for stalled *requests*. Lodestar handles 'BlockProductionDataUnavailable' by dropping the block and decreasing peer score.
- **⚠️ Security Note**: Clients without explicit handling for stalled requests for missing blocks or blob sidecars are more vulnerable to liveness attacks. A malicious peer could respond very slowly or not at all to requests for parent blocks or blob sidecars, causing the client to wait indefinitely or process blocks very slowly, leading to chain stalls or divergence. Grandine's explicit stalled request handling provides more robust recovery.
- **Evidence**:
  - grandine: `eth2_libp2p/src/sync/gossip_sync/mod.rs` → `GossipSync::on_block_request_timeout` L[375, 380]

#### B-8: checkpoint_sync / validate_anchor

- **Guard**: `WeakSubjectivityCheckFailed`
- **Deviating client(s)**: prysm, grandine, lodestar
- **All clients involved**: prysm, grandine, teku, lodestar
- **Description**: Teku attempts to 'RestartSync' after a checkpoint validation error, potentially retrying with a different anchor or peer. Prysm, Grandine, and Lodestar transition to a terminal 'failed' or 'stalled' state and 'NotifySyncFailed' or 'StopCheckpointSync' without an explicit restart of the overall checkpoint sync process from idle.
- **⚠️ Security Note**: Clients that immediately fail or stall checkpoint sync upon an anchor validation error, without attempting to restart or select a new anchor source, are more susceptible to DoS attacks. A malicious actor could provide invalid checkpoint data, causing these clients to permanently fail sync, requiring manual intervention. Teku's restart logic offers better resilience.
- **Evidence**:
  - prysm: `prysm/beacon-chain/sync/checkpoint_sync.go` → `(*CheckpointSync).handleValidateAnchorError` L[227, 228]
  - grandine: `eth2_libp2p/src/sync/checkpoint_sync/mod.rs` → `CheckpointSync::on_block_and_state` L[300, 310]
  - teku: `teku/sync/checkpoint/CheckpointSync.java` → `validateCheckpoint` L[200, 210]

#### B-9: checkpoint_sync / validate_anchor

- **Guard**: `CheckpointAnchorIsTooOld`
- **Deviating client(s)**: prysm, grandine, lodestar
- **All clients involved**: prysm, grandine, teku, lodestar
- **Description**: Teku explicitly checks for 'CheckpointAnchorIsTooOld' during anchor validation in checkpoint sync. Prysm, Grandine, and Lodestar do not have this specific guard.
- **⚠️ Security Note**: Without an explicit check for 'CheckpointAnchorIsTooOld', clients might accept a valid but very old anchor, potentially leading to a longer-than-necessary sync process or a chain view that is unnecessarily far behind the network head, increasing the window for certain types of attacks if other validations are also weak.
- **Evidence**:
  - teku: `teku/sync/checkpoint/CheckpointSync.java` → `validateCheckpoint` L[200, 210]

#### B-10: block_generate / request_builder_bid

- **Guard**: `BuilderApiRequestTimedOut`
- **Deviating client(s)**: prysm, lodestar
- **All clients involved**: prysm, grandine, teku, lodestar
- **Description**: Clients have different conditions for falling back from a builder bid to a local execution payload. Grandine includes 'BuilderFallbackIsEnabled' as an explicit trigger. Teku includes 'BuilderBidIsExpired'. Prysm and Lodestar have a more limited set of explicit fallback conditions.
- **⚠️ Security Note**: Divergent fallback logic for builder bids can lead to consensus issues or missed block proposals. If some clients fail to fall back to a local payload when a builder bid is problematic (e.g., expired, or if a circuit breaker is enabled but not explicitly checked), they might fail to propose a block, leading to missed duties and potential chain stalls. Conversely, if some clients fall back too readily, they might miss out on more profitable builder bids.
- **Evidence**:
  - prysm: `prysm/validator/client/proposer/coordinator.go` → `(*Coordinator).GetExecutionPayload` L[300, 301]
  - grandine: `eth2_libp2p/src/validator_manager/mod.rs` → `ValidatorManager::do_proposer_duties` L[460, 470]
  - teku: `teku/validator/coordinator/BlockDutyService.java` → `requestBuilderBid` L[162, 167]

#### B-11: execute_layer_relation / handle_invalid_block

- **Guard**: `ChainReorgRequiresStateRollback`
- **Deviating client(s)**: prysm, teku, lodestar
- **All clients involved**: prysm, grandine, teku, lodestar
- **Description**: Grandine has an explicit 'ChainReorgRequiresStateRollback' guard that triggers 'RollbackBeaconState' after an invalid payload. Prysm, Teku, and Lodestar do not have this explicit guard and action in their EL relation workflow.
- **⚠️ Security Note**: If a 'ChainReorgRequiresStateRollback' scenario occurs after an invalid payload, clients that do not explicitly 'RollbackBeaconState' might end up in an inconsistent state or maintain an invalid fork choice more persistently than Grandine. This could lead to a chain split or a situation where Grandine correctly re-aligns its state while others continue on a divergent path, making them vulnerable to attacks that exploit state inconsistencies.
- **Evidence**:
  - grandine: `eth2_libp2p/src/beacon_chain/fork_choice.rs` → `ForkChoice::on_block_invalidated` L[1200, 1210]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Iter | A-class | B-class | Logic Diff Rate |
|------|---------|---------|-----------------|
| 1 | 21 | 53 | 0.7162 |
| 2 | 6 | 29 | 0.8286 |
| 3 | 2 | 23 | 0.9200 |
| 4 | 3 | 28 | 0.9032 |
| 5 | 7 | 30 | 0.8108 |
| 6 | 12 | 25 | 0.6757 |
| 7 | 15 | 56 | 0.7887 |
| 8 | 6 | 19 | 0.7600 |
| 9 | 0 | 2 | 1.0000 |
| 10 | 0 | 10 | 1.0000 |
| 11 | 0 | 4 | 1.0000 |
| 12 | 0 | 0 | 0.0000 |
| 13 | 0 | 24 | 1.0000 |
| 14 | 3 | 19 | 0.8636 |
| 14 | 5 | 11 | 0.6875 |
