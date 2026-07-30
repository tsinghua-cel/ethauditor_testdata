# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-06T01:21:32.988212+00:00
**Logic Diff Rate (B-class)**: 0.6364
**Force Stopped**: False
**Convergence Reason**: A-class oscillation detected at iteration 3: last 3 values=[4, 3, 4], band=1 ≤ 2.

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **11** differences were identified: **4** A-class (vocabulary/naming, auto-resolved) and **7** B-class (structural logic divergences). **Security assessment**: 2 CRITICAL and 5 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). All clients are in **full agreement** on 2 workflow(s): `aggregate`, `checkpoint_sync`. The most divergent workflow is **`initial_sync`** with 4 diffs (2 B-class). The client with the most unique implementation choices is **prysm** (deviating in 3 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 4 |
| B-class (structural logic) diffs | 7 |
| — 🔴 CRITICAL | 2 |
| — 🟠 MAJOR | 5 |
| — 🟡 MINOR | 0 |
| Total diffs | 11 |
| Workflows with full agreement | 2 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `initial_sync` | 2 | 2 | 4 | 88% |
| `execute_layer_relation` | 1 | 2 | 3 | 88% |
| `block_generate` | 1 | 1 | 2 | 94% |
| `attestation_generate` | 0 | 1 | 1 | 89% |
| `regular_sync` | 0 | 1 | 1 | 93% |
| `aggregate` | 0 | 0 | 0 | 100% |
| `checkpoint_sync` | 0 | 0 | 0 | 100% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **prysm** | 0 | 7 | 3 | 7 |
| **grandine** | 0 | 7 | 2 | 7 |
| **lodestar** | 0 | 7 | 2 | 7 |
| **lighthouse** | 0 | 6 | 2 | 6 |
| **teku** | 0 | 7 | 1 | 7 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / processing_batch

- **Guard**: `FinalizedCheckpointChanged`
- **Clients involved**: 
- **Rename directive**: Lodestar uses the guard 'SyncTargetIncompatibleWithNewFinalizedCheckpoint' for the same semantic check that other clients call 'FinalizedCheckpointChanged'. The logic is equivalent: restart sync if finality has changed.

### A-2: initial_sync / processing_batch

- **Guard**: `FinalizedCheckpointChanged`
- **Clients involved**: 
- **Rename directive**: Prysm uses the action 'ResetSyncChain' while other clients use 'AbandonSyncAndRestartFromNewCheckpoint' for the same logical operation of restarting the sync process due to a finality change. The outcome is identical.

### A-3: block_generate / deciding_payload_source

- **Guard**: `BuilderBidIsUnavailable`
- **Clients involved**: 
- **Rename directive**: Multiple clients use different but semantically equivalent guards to trigger a fallback to a local payload. Examples include 'BuilderApiIsUnavailable' (Grandine, Teku) and 'ExecutionPayloadIsUnavailable' (Lodestar), all resulting in the same 'FallbackToLocalPayload' action as 'BuilderBidIsUnavailable'.

### A-4: execute_layer_relation / idle

- **Guard**: `ExecutionEngineIsOffline`
- **Clients involved**: 
- **Rename directive**: Clients use different guards to trigger the execution engine circuit breaker. Prysm, Teku, and Lodestar use 'ExecutionEngineIsOffline', while Lighthouse and Grandine use the more specific 'ExecutionEngineFailureThresholdReached'. The resulting action ('OpenExecutionEngineCircuitBreaker') and intent are the same.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (2)

#### B-1: regular_sync / awaiting_blobs

- **Guard**: `BlockIsAwaitingBlobs`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: When blobs for a block do not arrive in time, Teku's state machine has a transition to explicitly reject the block ('RejectBlockWithMissingBlobs'). Other clients will queue the block and wait, without an explicit rejection action in this state.
- **⚠️ Security Note**: An attacker can exploit this divergence by selectively withholding blobs from Teku nodes. This would cause Teku nodes to reject a valid block that the rest of the network eventually accepts. This can lead to short-lived forks and cause Teku validators to attest to a minority chain, risking missed rewards.
- **Evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/block_verification.rs` → `process_unverified_block` L[458, 468]
  - grandine: `src/beacon_chain/processor.rs` → `import_block` L[305, 312]
  - teku: `statetransition/src/main/java/tech/pegasys/teku/statetransition/blobs/BlobsSidecarManagerImpl.java` → `prune` L[184, 187]
  - lodestar: `packages/beacon-node/src/chain/blockProcessorService.ts` → `processBlock` L[130, 131]

#### B-2: execute_layer_relation / handling_optimistic_import

- **Guard**: `OptimisticSyncDepthExceedsLimit`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: The guard 'OptimisticSyncDepthExceedsLimit', a critical safety check to prevent following a long-range invalid chain, is present in Prysm, Lighthouse, Teku, and Lodestar, but is missing from Grandine's `execute_layer_relation` LSG.
- **⚠️ Security Note**: This is a severe vulnerability. An attacker can feed a Grandine node a long, invalid fork. Without the depth limit check, the node would continue syncing this invalid chain indefinitely. This can be used to completely eclipse the node, feed it a false view of the network, and trick its validators into signing slashable attestations for the attacker's chain.
- **Evidence**:
  - prysm: `beacon-chain/sync/optimistic.go` → `checkDepth` L[90, 100]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `BeaconChain::process_syncing_payload` L[1850, 1860]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/optimistic/OptimisticSyncService.java` → `isOptimisticHeadSafeToImport` L[259, 263]
  - lodestar: `packages/beacon-node/src/chain/forkChoice/service.ts` → `onExecutionPayload` L[221, 223]

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (5)

#### B-3: initial_sync / validating_batch

- **Guard**: `BlockBatchDoesNotConnectToLocalChain`
- **Deviating client(s)**: lighthouse, grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: When a received block batch does not connect to the local chain, Lighthouse and Grandine ban the peer, whereas Prysm, Teku, and Lodestar only decrease the peer's score.
- **⚠️ Security Note**: An attacker can more effectively perform eclipse attacks against the more lenient clients (Prysm, Teku, Lodestar). By repeatedly sending non-connecting batches, an attacker can occupy sync slots and degrade connectivity to the honest network without being banned, making it easier to isolate the node.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial/validation.go` → `validateAndProcess` L[110, 120]
  - lighthouse: `beacon_node/network/src/sync/range_sync/mod.rs` → `RangeSync::process_chain_segment` L[701, 708]
  - grandine: `src/sync/range.rs` → `validate_sync_batch` L[410, 418]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/batches/BatchImporter.java` → `validateBatch` L[103, 108]
  - lodestar: `packages/beacon-node/src/sync/rangeSync/worker.ts` → `processBatch` L[505, 508]

#### B-4: initial_sync / validating_batch

- **Guard**: `BlobSidecarBatchMismatch`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, grandine, teku, lodestar
- **Description**: For a batch with mismatched blob sidecars, Prysm only decreases the peer's score. In contrast, Grandine, Teku, and Lodestar ban the peer for this offense.
- **⚠️ Security Note**: Prysm's lenient policy can be exploited. An attacker can repeatedly send blocks with mismatched blobs to a Prysm node, disrupting its sync process and causing it to waste resources without the risk of being banned. This can be used to slow down the target node, making it lag behind the chain head.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial/validation.go` → `validateAndProcess` L[125, 135]
  - grandine: `src/sync/range.rs` → `validate_sync_batch` L[420, 428]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/batches/BatchContentProcessor.java` → `verifyBlobs` L[170, 175]
  - lodestar: `packages/beacon-node/src/sync/rangeSync/worker.ts` → `processBatch` L[511, 514]

#### B-5: execute_layer_relation / awaiting_fcu_response

- **Guard**: `ForkChoiceUpdateFailed`
- **Deviating client(s)**: prysm, lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Following a failed ForkChoiceUpdate, Grandine and Lodestar explicitly open the circuit breaker to the execution engine. Prysm and Lighthouse do not have this transition in their LSGs, suggesting they may retry or handle the error without immediately halting communication.
- **⚠️ Security Note**: A failing fork-choice update is a strong indicator of a faulty or desynchronized execution client. Not opening the circuit breaker immediately can be exploited. An attacker who can trigger this condition could cause the consensus client to waste resources on a faulty EL or mask a more severe underlying issue, delaying remediation.
- **Evidence**:
  - grandine: `src/engine_api/handler.rs` → `handle_fcu_response` L[350, 358]
  - teku: `services/executionlayer/src/main/java/tech/pegasys/teku/services/executionlayer/ExecutionLayerManagerImpl.java` → `onNewPayloadResponse` L[235, 238]

#### B-6: attestation_generate / N/A

- **Guard**: `N/A`
- **Deviating client(s)**: prysm, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Lodestar model attestation generation as a terminal workflow that ends after each duty. Lighthouse, Grandine, and Teku use a cyclic model where the state machine returns to an 'awaiting_duty' state.
- **⚠️ Security Note**: This is a purely architectural difference in modeling the lifecycle of validator duties. It has no direct security impact as both approaches result in the validator performing its required duties for each slot.

#### B-7: block_generate / signing_and_publishing

- **Guard**: `BuilderBidIsValid`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar uses a single 'signing_and_publishing' state, deciding between a full or blinded block based on the 'BuilderBidIsValid' guard within that state. Other clients decide this earlier and enter separate, dedicated states for handling full vs. blinded blocks.
- **⚠️ Security Note**: This architectural choice in Lodestar could theoretically lead to a missed proposal if the 'BuilderBidIsValid' status is stale. For example, if a bid was valid but payload retrieval subsequently failed, the logic might incorrectly attempt to sign a blinded block. While other checks likely prevent this, it represents a less robust state management strategy compared to other clients.
- **Evidence**:
  - prysm: `validator/duties/proposer.go` → `getPayloadAndBid` L[230, 240]
  - lighthouse: `validator_client/src/builder_api.rs` → `BuilderApi::get_header` L[110, 125]
  - grandine: `src/validator_client/block_service.rs` → `produce_block` L[130, 138]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/proposer/BlockProposer.java` → `produceBlock` L[115, 125]
  - lodestar: `packages/validator/src/duties/block/index.ts` → `produceBlock` L[211, 213]

## Agreement

The following workflows show **complete agreement** across all clients (no A-class or B-class diffs detected):

- ✅ `aggregate`
- ✅ `checkpoint_sync`

## Iteration Trend

| Iter | A-class | B-class | Logic Diff Rate |
|------|---------|---------|-----------------|
| 1 | 4 | 7 | 0.6364 |
| 2 | 3 | 5 | 0.6250 |
| 3 | 4 | 7 | 0.6364 |
