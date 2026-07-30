# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-02T13:31:41.987867+00:00
**Logic Diff Rate (B-class)**: 0.8095
**Force Stopped**: False
**Convergence Reason**: A-class delta stabilized at iteration 3: prev=4, cur=4, delta_rate=0.0000 < threshold 0.1.

## Executive Summary

This report compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **21** differences were identified: **4** A-class (vocabulary/naming misalignment, auto-resolved) and **17** B-class (genuine structural/logic divergences requiring human review). The most divergent workflow is **`initial_sync`** with 5 diffs (4 B-class). The client with the most unique implementation choices is **prysm** (involved in 21 diffs, 17 B-class).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 4 |
| B-class (structural logic) diffs | 17 |
| — 🔴 CRITICAL | 0 |
| — 🟠 MAJOR | 12 |
| — 🟡 MINOR | 3 |
| Total diffs | 21 |
| Workflows with full agreement | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `initial_sync` | 1 | 4 | 5 | 92% |
| `execute_layer_relation` | 0 | 4 | 4 | 92% |
| `aggregate` | 1 | 2 | 3 | 92% |
| `regular_sync` | 1 | 2 | 3 | 92% |
| `attestation_generate` | 1 | 1 | 2 | 92% |
| `block_generate` | 0 | 2 | 2 | 92% |
| `checkpoint_sync` | 0 | 2 | 2 | 92% |

## Per-Client Deviation Ranking

| Client | A-class | B-class | Total Diffs Involved |
|--------|---------|---------|----------------------|
| **prysm** | 4 | 17 | 21 |
| **teku** | 4 | 16 | 20 |
| **lighthouse** | 3 | 16 | 19 |
| **grandine** | 4 | 13 | 17 |
| **lodestar** | 4 | 13 | 17 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / prysm.initial_sync.processing_batch

- **Guard**: `BlockBatchIsInternallyConsistent`
- **Clients involved**: prysm, lighthouse, lodestar, grandine, teku
- **Rename directive**: In prysm, lighthouse, and lodestar, rename guard `BlockBatchIsInternallyConsistent` to `BlockBatchConnectsToLocalChain` to align with the canonical vocabulary and usage in grandine and teku.

### A-2: regular_sync / grandine.regular_sync.post_execution_validation

- **Guard**: `ExecutionPayloadIsValid`
- **Clients involved**: grandine, prysm, teku, lodestar
- **Rename directive**: In grandine, rename guard `ExecutionPayloadIsValid` to `BlockStateTransitionIsValid` to align with the majority of clients for this context. `BlockStateTransitionIsValid` is more comprehensive as it covers the full block, not just the payload.

### A-3: attestation_generate / lighthouse.publishing

- **Guard**: `TRUE`
- **Clients involved**: lighthouse, teku, prysm, grandine, lodestar
- **Rename directive**: In lighthouse and teku, rename action `SubmitAttestationToBeaconNode` to `PublishAttestationToSubnet`. The latter describes the P2P network action, which is more consistent with the LSG's abstraction level.

### A-4: aggregate / lighthouse.publishing

- **Guard**: `TRUE`
- **Clients involved**: lighthouse, teku, prysm, grandine, lodestar
- **Rename directive**: In lighthouse and teku, rename action `SubmitAggregateToBeaconNode` to `PublishAggregateAndProof` to align with other clients and better describe the network-level action.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🟠 Major — Behavioral Divergences (12)

#### B-1: initial_sync / prysm.initial_sync.requesting_blocks

- **Guard**: `PeerRpcRequestHasNotTimedOut (Failure Case)`
- **Clients involved**: prysm, lighthouse, grandine, lodestar
- **Description**: On RPC timeout, Prysm enters a dedicated `stalled` state to manage recovery, whereas Lighthouse, Grandine, and Lodestar immediately return to peer selection to attempt a retry with a new peer.

#### B-2: initial_sync / prysm.initial_sync.processing_batch

- **Guard**: `BlockBatchIsInternallyConsistent`
- **Clients involved**: prysm, lighthouse, teku, grandine
- **Description**: Prysm uses distinct states for `processing_batch` and `applying_batch`. Other clients combine batch validation, import, and state updates into a single, more complex processing state, resulting in different sync loop structures.

#### B-3: initial_sync / teku.initial_sync.stalled

- **Guard**: `TRUE`
- **Clients involved**: teku, prysm, lighthouse
- **Description**: Teku's `stalled` state transitions unconditionally to retry with a new peer. Prysm and Lighthouse use a `SyncIsNotStalled` guard, suggesting they wait for a specific condition (e.g., a timer) before retrying.

#### B-4: regular_sync / prysm.regular_sync.listening

- **Guard**: `GossipMessageIsNovel`
- **Clients involved**: prysm, lighthouse, teku, grandine, lodestar
- **Description**: Prysm and Lighthouse first check for gossip novelty (`GossipMessageIsNovel`), then perform deeper validation. Teku, Grandine, and Lodestar use a broader `GossipMessageIsValid` check upfront, indicating a different validation sequence and priority.

#### B-5: regular_sync / lighthouse.regular_sync.processing_block

- **Guard**: `BlockParentIsKnown`
- **Clients involved**: lighthouse, prysm, teku, lodestar, grandine
- **Description**: Lighthouse's logic is highly consolidated, performing block processing, fork choice application, and gossip propagation within a single state. Other clients use a multi-state sequence (e.g., Prysm's `execute_payload` -> `post_processing`) that separates these concerns.

#### B-6: checkpoint_sync / grandine.checkpoint_sync.fetching_checkpoint

- **Guard**: `MaxCheckpointRetriesReached`
- **Clients involved**: grandine, prysm, lighthouse, teku
- **Description**: Grandine explicitly models a `MaxCheckpointRetriesReached` guard for failure, providing clearer logic for terminating retries. Other clients use a generic failure path without an explicit retry limit in the state machine.

#### B-7: checkpoint_sync / prysm.checkpoint_sync.forward_syncing

- **Guard**: `TRUE`
- **Clients involved**: prysm, lodestar, lighthouse, teku
- **Description**: After initializing from a checkpoint, Prysm and Lodestar transition back to their main `initial_sync` workflow to sync remaining blocks. Lighthouse and Teku use a dedicated state within the checkpoint sync workflow to monitor progress until the head is reached.

#### B-8: block_generate / prysm.retrieving_payload

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Clients involved**: prysm, lighthouse, teku
- **Description**: Clients model the choice between a builder-provided payload and a locally-built one differently. Prysm and Lighthouse decide in an `awaiting_payload` state, whereas Teku makes this decision earlier based on `BuilderApiIsConfigured`, representing a structural difference in the block production pipeline.

#### B-9: attestation_generate / grandine.publishing

- **Guard**: `TRUE`
- **Clients involved**: grandine, prysm, lighthouse, teku, lodestar
- **Description**: The validator duty workflows (attestation, block, aggregate) in Grandine are modeled as continuous, cyclic processes that return to an `idle` state. In all other clients, these workflows are modeled as single-shot processes that terminate in a `complete` state.

#### B-10: aggregate / lodestar.collecting_attestations

- **Guard**: `IsCorrectTimeForAggregation`
- **Clients involved**: lodestar, grandine, prysm, lighthouse, teku
- **Description**: Lodestar and Grandine model the attestation collection period with an explicit self-looping state, which more accurately reflects the continuous nature of listening for attestations. Other clients model this as a single point-in-time check or action.

#### B-11: execute_layer_relation / Workflow-level

- **Guard**: `Workflow-level`
- **Clients involved**: prysm, teku, lodestar, lighthouse, grandine
- **Description**: There is a fundamental modeling difference in EL-CL workflow triggers. Prysm, Teku, and Lodestar explicitly model separate paths for handling new consensus-layer blocks versus fork choice update requests. Other clients' models are structured differently, e.g., around a central hub state.

#### B-12: execute_layer_relation / lighthouse.awaiting_payload_status

- **Guard**: `PayloadStatusIsAccepted`
- **Clients involved**: grandine, lighthouse, prysm, teku, lodestar
- **Description**: The sequence of applying a block to fork choice and notifying the EL of the new head differs. For example, Grandine combines `ApplyBlockToForkChoice` and `NotifyExecutionEngineOfForkChoiceUpdate`, while Lighthouse applies the block then transitions to a separate state to send the update.

### 🟡 Minor — Extra/Missing Transitions, Granularity Differences (3)

#### B-13: initial_sync / lighthouse.initial_sync.evaluating_status

- **Guard**: `NodeIsBehindNetworkHead`
- **Clients involved**: lighthouse, lodestar, prysm, teku, grandine
- **Description**: Lighthouse and Lodestar perform an explicit `DiscoverSyncTarget` action when starting sync, while other clients handle sync target discovery implicitly within their peer selection logic.

#### B-14: aggregate / lodestar.collecting_attestations

- **Guard**: `AttestationDataIsEquivalentForAggregation`
- **Clients involved**: lodestar, prysm, lighthouse, teku, grandine
- **Description**: Lodestar includes an explicit `AttestationDataIsEquivalentForAggregation` guard in its collection loop, a specific validation step that is not explicitly modeled by other clients, who may perform this check implicitly.

#### B-15: execute_layer_relation / prysm.optimistic_sync_active

- **Guard**: `ExecutionEngineIsSynced`
- **Clients involved**: prysm, grandine, teku, lodestar
- **Description**: After optimistic sync completes, Prysm and Grandine transition to a dedicated state to validate the optimistic chain (`validating_optimistic_chain`). Teku and Lodestar do not have this explicit validation state, handling the logic implicitly upon returning to their main processing loop.

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Iter | A-class | B-class | Logic Diff Rate |
|------|---------|---------|-----------------|
| 1 | 2 | 17 | 0.8947 |
| 2 | 4 | 17 | 0.8095 |
| 3 | 4 | 17 | 0.8095 |
