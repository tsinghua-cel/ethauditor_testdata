# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-06T04:40:12.007918+00:00
**Logic Diff Rate (B-class)**: 1.0000
**Force Stopped**: False
**Convergence Reason**: Deep-dive converged at iteration 4 (deepdive iter 2): B-class stable at 4 over last 2 rounds (values=[4, 4]).

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **4** differences were identified: **0** A-class (vocabulary/naming, auto-resolved) and **4** B-class (structural logic divergences). **Security assessment**: 1 CRITICAL and 3 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). All clients are in **full agreement** on 3 workflow(s): `aggregate`, `attestation_generate`, `regular_sync`. The most divergent workflow is **`block_generate`** with 1 diffs (1 B-class). The client with the most unique implementation choices is **prysm** (deviating in 2 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 0 |
| B-class (structural logic) diffs | 4 |
| — 🔴 CRITICAL | 1 |
| — 🟠 MAJOR | 3 |
| — 🟡 MINOR | 0 |
| Total diffs | 4 |
| Workflows with full agreement | 3 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `block_generate` | 0 | 1 | 1 | 94% |
| `checkpoint_sync` | 0 | 1 | 1 | 93% |
| `execute_layer_relation` | 0 | 1 | 1 | 94% |
| `initial_sync` | 0 | 1 | 1 | 94% |
| `aggregate` | 0 | 0 | 0 | 100% |
| `attestation_generate` | 0 | 0 | 0 | 100% |
| `regular_sync` | 0 | 0 | 0 | 100% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **prysm** | 0 | 4 | 2 | 4 |
| **grandine** | 0 | 4 | 1 | 4 |
| **lighthouse** | 0 | 4 | 1 | 4 |
| **lodestar** | 0 | 4 | 1 | 4 |
| **teku** | 0 | 4 | 1 | 4 |

## A-Class Vocabulary Alignment Diffs

✅ No vocabulary misalignment detected — all clients use consistent guard and action names.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (1)

#### B-1: execute_layer_relation / processing_payload_status

- **Guard**: `PayloadStatusIsSyncing`
- **Deviating client(s)**: lighthouse, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: When the Execution Layer reports it is syncing, Prysm, Grandine, and Lodestar have an explicit safety check ('OptimisticHeadIsUnsafe') to halt optimistic sync if it proceeds too far without a verified payload. The LSG models for Lighthouse and Teku lack this explicit check, suggesting they might import optimistically without a defined depth limit.
- **⚠️ Security Note**: A compromised or malicious Execution Layer could feed a long, invalid chain to the Consensus Layer. Clients without an optimistic sync depth limit (Lighthouse, Teku) are vulnerable to being led far down this invalid chain. This could cause them to be eclipsed from the canonical network, and to propose or attest to invalid blocks, leading to slashing.
- **Evidence**:
  - prysm: `beacon-chain/blockchain/process_block.go` → `(*Service).processBlockExecution` L[338, 341]
  - lighthouse: `beacon_node/fork_choice/src/fork_choice.rs` → `ForkChoice::on_payload_status` L[559, 563]
  - grandine: `beacon_node/fork_choice/src/lib.rs` → `ForkChoice::on_payload_status` L[520, 528]
  - teku: `beacon/forkchoice/src/main/java/tech/pegasys/teku/beacon/forkchoice/ForkChoiceNotifier.java` → `onExecutionPayloadResult` L[326, 330]
  - lodestar: `packages/beacon-node/src/chain/blockProcessor/blockProcessor.ts` → `onExecutionPayloadResponse` L[214, 218]

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (3)

#### B-2: checkpoint_sync / fetching_state

- **Guard**: `MaxCheckpointRetriesReached`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Following repeated network failures to fetch a checkpoint state ('CheckpointSourceIsUnreachable'), Prysm, Lighthouse, Grandine, and Teku automatically fall back to syncing from genesis. Lodestar enters a permanent failed state that requires operator intervention.
- **⚠️ Security Note**: The automated fallback to genesis sync in four of the five clients presents a significant DoS vector. An attacker can advertise a public checkpoint endpoint and then make it unavailable, tricking the majority of network nodes into initiating a computationally expensive genesis sync. Lodestar's approach of failing safely prevents this attack, at the cost of requiring manual recovery.
- **Evidence**:
  - prysm: `beacon-chain/node/node.go` → `(*Node).startCheckpointSync` L[411, 416]
  - lighthouse: `beacon_node/eth2/src/sync/checkpoint.rs` → `CheckpointSync::on_download_failure` L[170, 175]
  - grandine: `beacon_node/network/src/sync/checkpoint_sync.rs` → `start_checkpoint_sync` L[95, 102]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/client/CombinedChainDataClient.java` → `getInitialAnchor` L[434, 440]
  - lodestar: `packages/beacon-node/src/sync/checkpointSync/fetch.ts` → `fetchCheckpoint` L[79, 82]

#### B-3: initial_sync / processing_batch

- **Guard**: `PeerHasNoBlobSidecarsInRange`
- **Deviating client(s)**: prysm, grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Clients have different penalty strategies when a peer fails to provide requested blob sidecars during initial sync. Grandine bans the peer; Lighthouse, Lodestar, and Teku terminate the session and decrease the peer's score; Prysm resets its entire sync chain process, which is a less direct penalty to the peer.
- **⚠️ Security Note**: Inconsistent penalties for withholding blobs can be exploited. An attacker can selectively feed blocks without blobs to nodes. Against Prysm, this forces costly sync resets without getting the malicious peer banned, enabling a resource-exhaustion DoS. The difference in behavior between banning (Grandine) and session termination (majority) can also be used to selectively disconnect certain clients from the network.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial/service.go` → `(*Service).sendBlobSidecarsBatchRequest` L[498, 502]
  - lighthouse: `beacon_node/eth2/src/sync/range_sync/mod.rs` → `RangeSync::handle_blob_range_response` L[966, 970]
  - lodestar: `packages/beacon-node/src/sync/rangeSync/main.ts` → `processBatch` L[289, 290]

#### B-4: block_generate / evaluating_builder_bid

- **Guard**: `CircuitBreakerTripped`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: When a builder relay trips the circuit breaker, only Prysm has an explicit action ('RecordBuilderRelayFailure') to record failure details for future heuristics. Other clients fall back to a local payload without this explicit feedback-gathering action.
- **⚠️ Security Note**: The lack of detailed failure recording in Lighthouse, Grandine, Teku, and Lodestar could make their circuit breaker logic less effective against subtle attacks. A malicious relay could use intermittent or non-standard failures to avoid being penalized. Prysm's explicit recording enables more robust heuristics to detect and permanently block such relays, making it more resilient.
- **Evidence**:
  - prysm: `validator/client/builder.go` → `(*Client).GetHeader` L[112, 118]
  - lighthouse: `validator_client/src/builder.rs` → `BuilderProposals::get_header` L[219, 226]
  - grandine: `validator_client/src/builder/mod.rs` → `BuilderService::handle_bid_response` L[210, 220]
  - teku: `validator/coordinator/src/main/java/tech/pegasys/teku/validator/coordinator/builder/ProposerDefaultingBuilderService.java` → `getPayload` L[92, 99]
  - lodestar: `packages/validator/src/builder/mevBoost.ts` → `getPayload` L[100, 105]

## Agreement

The following workflows show **complete agreement** across all clients (no A-class or B-class diffs detected):

- ✅ `aggregate`
- ✅ `attestation_generate`
- ✅ `regular_sync`

## Iteration Trend

| Iter | A-class | B-class | Logic Diff Rate |
|------|---------|---------|-----------------|
| 1 | 3 | 10 | 0.7692 |
| 2 | 3 | 7 | 0.7000 |
| 3 | 2 | 4 | 0.6667 |
| 4 | 0 | 4 | 1.0000 |
