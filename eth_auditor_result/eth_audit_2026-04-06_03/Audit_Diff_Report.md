# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-06T03:19:33.177558+00:00
**Logic Diff Rate (B-class)**: 0.7273
**Force Stopped**: True
**Convergence Reason**: A-class delta stabilized at iteration 4: prev=3, cur=3, delta_rate=0.0000 < threshold 0.1.

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **11** differences were identified: **3** A-class (vocabulary/naming, auto-resolved) and **8** B-class (structural logic divergences). **Security assessment**: 1 CRITICAL and 7 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). All clients are in **full agreement** on 1 workflow(s): `aggregate`. The most divergent workflow is **`initial_sync`** with 3 diffs (2 B-class). The client with the most unique implementation choices is **lodestar** (deviating in 4 B-class diffs). ⚠️ The pipeline was **force-stopped** before natural convergence.

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 3 |
| B-class (structural logic) diffs | 8 |
| — 🔴 CRITICAL | 1 |
| — 🟠 MAJOR | 7 |
| — 🟡 MINOR | 0 |
| Total diffs | 11 |
| Workflows with full agreement | 1 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `initial_sync` | 1 | 2 | 3 | 75% |
| `regular_sync` | 1 | 2 | 3 | 85% |
| `execute_layer_relation` | 1 | 1 | 2 | 92% |
| `attestation_generate` | 0 | 1 | 1 | 88% |
| `block_generate` | 0 | 1 | 1 | 89% |
| `checkpoint_sync` | 0 | 1 | 1 | 86% |
| `aggregate` | 0 | 0 | 0 | 100% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **lodestar** | 3 | 8 | 4 | 11 |
| **prysm** | 3 | 8 | 4 | 11 |
| **teku** | 3 | 8 | 4 | 11 |
| **grandine** | 3 | 8 | 3 | 11 |
| **lighthouse** | 3 | 8 | 2 | 11 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / request_batch

- **Guard**: `IsDenebActive`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Prysm uses IsDenebActive to request blobs, whereas Lighthouse, Grandine, and Teku implicitly assume post-Deneb context and use TRUE.

### A-2: regular_sync / validate_message

- **Guard**: `BlockSignatureIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Clients use different primary validation guards for gossip blocks (BlockSignatureIsValid vs IsTimelyBlock vs BlockFailsStateTransition).

### A-3: execute_layer_relation / handle_payload_status

- **Guard**: `PayloadStatusIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Rename directive**: Grandine and Lodestar use PayloadStatusIsValid, while Prysm and Lighthouse use PayloadStatusIsAccepted.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🔴 Critical — Missing Safety Guards / Consensus-Splitting Divergences (1)

#### B-1: checkpoint_sync / verify_ws

- **Guard**: `WeakSubjectivityCheckFailed`
- **Deviating client(s)**: prysm, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Lodestar retry checkpoint sync upon Weak Subjectivity failure, whereas Lighthouse, Grandine, and Teku immediately halt the node on critical error.
- **⚠️ Security Note**: Weak subjectivity failure implies a fundamental conflict with the canonical finalized chain. Automatically retrying instead of halting can lead to an attacker perpetually serving invalid WS checkpoints, trapping the node in a localized sync loop.
- **Evidence**:
  - prysm: `beacon-chain/sync/checkpoint/sync.go` → `Start` L[150, 170]
  - lighthouse: `beacon_node/beacon_chain/src/builder/checkpoint.rs` → `verify_weak_subjectivity` L[150, 190]
  - grandine: `crates/network/src/sync/checkpoint.rs` → `verify_weak_subjectivity` L[110, 125]
  - teku: `services/beaconchain/src/main/java/tech/pegasys/teku/services/beaconchain/BeaconChainController.java` → `checkWeakSubjectivity` L[310, 325]
  - lodestar: `packages/lodestar/src/chain/checkpointSync.ts` → `fetchCheckpoint` L[51, 68]

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (7)

#### B-2: initial_sync / process_batch

- **Guard**: `BatchValidationFailed`
- **Deviating client(s)**: prysm, lighthouse, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Inconsistent peer penalization actions upon BatchValidationFailed. Prysm drops sync chain; Lighthouse decreases score; Teku drops chain & decreases score; Grandine and Lodestar decrease score and explicitly disconnect.
- **⚠️ Security Note**: Clients that fail to actively DisconnectPeer on invalid batch submissions open an attack surface where malicious peers can slowly drip invalid batches, exhausting computational resources and bandwidth while remaining connected.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/sync.go` → `validateBatch` L[500, 515]
  - lighthouse: `beacon_node/network/src/sync/range_sync/chain.rs` → `on_batch_processed` L[370, 400]
  - grandine: `crates/network/src/sync/range.rs` → `process_batch` L[210, 218]
  - teku: `beacon/sync/impl/src/main/java/tech/pegasys/teku/beacon/sync/impl/SyncManager.java` → `onBatchValidationFailed` L[325, 340]
  - lodestar: `packages/lodestar/src/network/sync/rangeSync.ts` → `processBatch` L[211, 220]

#### B-3: initial_sync / check_stall

- **Guard**: `SyncIsStalled`
- **Deviating client(s)**: grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Divergent handling of stalled sync streams. Prysm heavily penalizes, Lighthouse falls back to range sync, while Grandine, Teku, and Lodestar only select alternate peers without explicit penalty.
- **⚠️ Security Note**: Clients that do not penalize a peer that intentionally stalls sync are vulnerable to eclipse attacks, as the malicious peer retains its score and can stall subsequent sync attempts.
- **Evidence**:
  - prysm: `beacon-chain/sync/initial-sync/sync.go` → `monitorSyncStall` L[300, 310]
  - lighthouse: `beacon_node/network/src/sync/range_sync/chain_collection.rs` → `update_sync_state` L[120, 165]
  - grandine: `crates/network/src/sync/range.rs` → `check_stall_condition` L[305, 315]
  - teku: `beacon/sync/impl/src/main/java/tech/pegasys/teku/beacon/sync/impl/SyncManager.java` → `onSyncStalled` L[200, 215]
  - lodestar: `packages/lodestar/src/network/sync/rangeSync.ts` → `checkStall` L[171, 175]

#### B-4: regular_sync / validate_message

- **Guard**: `BlobsAreAvailable`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine lacks explicit guards for BlobsAreAvailable and ParentBlockIsMissing during regular block gossip processing before attempting block persistence.
- **⚠️ Security Note**: A missing blob availability check in the gossip processing pipeline could allow an attacker to propagate valid-looking blocks lacking blob sidecars, circumventing Data Availability requirements and causing a consensus fault.
- **Evidence**:
  - prysm: `beacon-chain/blockchain/process_block.go` → `verifyBlobsAvailable` L[130, 140]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain/block_verification.rs` → `verify_block_dependencies` L[210, 280]
  - teku: `statetransition/src/main/java/tech/pegasys/teku/statetransition/block/BlockManager.java` → `importBlock` L[150, 180]
  - lodestar: `packages/lodestar/src/chain/blocks/blockProcessor.ts` → `verifyBlobAvailability` L[131, 138]

#### B-5: block_generate / prepare_payload

- **Guard**: `CircuitBreakerTripped`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar is missing the CircuitBreakerTripped guard to automatically fall back to local payload building during builder network degradation.
- **⚠️ Security Note**: Without a builder circuit breaker, an attacker executing a Denial of Service against MEV-Boost relays or builders can force Lodestar validators to miss their proposal slots entirely, degrading network liveness.
- **Evidence**:
  - prysm: `validator/client/propose/proposer.go` → `getPayload` L[321, 335]
  - lighthouse: `validator_client/src/block_service/mod.rs` → `check_circuit_breaker` L[385, 490]
  - grandine: `crates/validator/src/duties/proposal.rs` → `fetch_payload` L[242, 245]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/BlockDutyScheduler.java` → `createBlock` L[160, 175]

#### B-6: execute_layer_relation / optimistic_sync

- **Guard**: `OptimisticHeadTooDeep`
- **Deviating client(s)**: prysm, lighthouse, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm, Lighthouse, and Teku lack an explicit guard for OptimisticHeadTooDeep during EL payload syncing, which Grandine and Lodestar implement to bound optimistic execution.
- **⚠️ Security Note**: If a malicious peer feeds a highly deep chain of optimistic blocks (which are later deemed EL-INVALID), clients without a depth limit could suffer memory exhaustion or unmanageable rollback penalties.
- **Evidence**:
  - grandine: `crates/consensus/src/fork_choice.rs` → `set_optimistic` L[480, 485]
  - lodestar: `packages/lodestar/src/chain/forkChoice.ts` → `checkOptimisticDepth` L[351, 362]

#### B-7: attestation_generate / fetch_data

- **Guard**: `BeaconNodeIsUnreachable`
- **Deviating client(s)**: grandine, teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm and Lighthouse implement explicit failover to an alternate Beacon Node if the primary is unreachable. Grandine, Teku, and Lodestar do not.
- **⚠️ Security Note**: Validators lacking failover capabilities are highly susceptible to targeted liveness attacks (DoS) against their single connected beacon node.
- **Evidence**:
  - prysm: `validator/client/runner.go` → `fallbackIfUnreachable` L[110, 130]
  - lighthouse: `validator_client/src/attestation_service/mod.rs` → `get_attestation_data` L[205, 235]

#### B-8: regular_sync / pre_validate

- **Guard**: `BlockIsFromFutureSlot`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm explicitly queues blocks from future slots. Other clients either drop them instantly or rely on implicit checks with no dedicated queue mechanism.
- **⚠️ Security Note**: If the future block queue mechanism is unbounded, Prysm may be vulnerable to memory exhaustion from an attacker spamming future slot blocks.
- **Evidence**:
  - prysm: `beacon-chain/blockchain/receive_block.go` → `verifySlot` L[155, 163]

## Agreement

The following workflows show **complete agreement** across all clients (no A-class or B-class diffs detected):

- ✅ `aggregate`

## Iteration Trend

| Iter | A-class | B-class | Logic Diff Rate |
|------|---------|---------|-----------------|
| 1 | 4 | 8 | 0.6667 |
| 2 | 6 | 8 | 0.5714 |
| 3 | 3 | 8 | 0.7273 |
| 4 | 3 | 8 | 0.7273 |
