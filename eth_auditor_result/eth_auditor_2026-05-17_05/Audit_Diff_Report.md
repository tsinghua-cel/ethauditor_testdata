# EthAuditor — Audit Diff Report

**Generated at**: 2026-05-17T05:59:30.016271+00:00
**Logic Diff Rate (B-class)**: 0.0439
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] B-class converged at iter 4 (b_iter 1): stable at 3 ([4, 3])

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **19** differences were identified: **10** A-class (vocabulary/naming, auto-resolved) and **9** B-class (structural logic divergences). 🚨 **2 consensus-impacting vulnerabilities** were identified that could cause chain splits, finality failures, or safety violations. **Security assessment**: 2 CRITICAL and 5 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`initial_sync`** with 5 diffs (3 B-class). The client with the most unique implementation choices is **grandine** (deviating in 3 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 10 |
| B-class (structural logic) diffs | 9 |
| — 🔴 CRITICAL | 2 |
| — 🟠 MAJOR | 5 |
| — 🟡 MINOR | 2 |
| 🚨 Consensus Vulnerabilities | 2 |
| Total diffs | 19 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was put through the Phase-3 verifier and the deterministic evidence gate. Only diffs whose verdict is **`confirmed`** (production evidence + verified line range + non-empty exploit chain) should be treated as actionable vulnerabilities; **`lead`** entries require manual review and **`dropped`** entries are excluded from the main report.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 3 |
| ⬇️ Downgraded | 1 |
| ❌ Rejected (false positive) | 1 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `initial_sync` | 2 | 3 | 5 | 62% |
| `execute_layer_relation` | 2 | 2 | 4 | 88% |
| `block_generate` | 3 | 0 | 3 | 100% |
| `aggregate` | 2 | 0 | 2 | 100% |
| `attestation_generate` | 0 | 2 | 2 | 85% |
| `checkpoint_sync` | 1 | 1 | 2 | 91% |
| `regular_sync` | 0 | 1 | 1 | 94% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **grandine** | 2 | 9 | 3 | 11 |
| **lodestar** | 2 | 9 | 2 | 11 |
| **prysm** | 2 | 9 | 2 | 11 |
| **teku** | 2 | 9 | 2 | 11 |
| **lighthouse** | 2 | 9 | 1 | 11 |

## A-Class Vocabulary Suggestions (Unverified — Manual Review Required)

These entries do **not** have full per-client source evidence. They are vocabulary *suggestions* surfaced by structural comparison; the underlying logic has NOT been confirmed equivalent. Treat as leads for manual review — do not apply rename directives blindly.

### A-1 (suggestion): initial_sync / evaluating_sync_state

- **Guard**: `Vocabulary Alignment`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Align initial states across clients: Prysm's 'waiting', Grandine's 'finding_sync_chain', Teku's 'evaluating', and Lodestar's 'target_resolution' all map to the canonical 'evaluating_sync_state' used by Lighthouse.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-2 (suggestion): initial_sync / fetching_blocks

- **Guard**: `Vocabulary Alignment`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Align block fetching states: Prysm's 'fetching', Lighthouse's 'custody_backfill', Grandine's 'building_forward_batches', and Teku's 'forward_sync' all map to the canonical 'fetching_blocks' used by Lodestar.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-3 (suggestion): checkpoint_sync / init

- **Guard**: `OriginCheckpointMissing`
- **Clients involved**: 
- **Description**: Clients use different names to indicate the initial checkpoint state is not present locally and must be fetched. Prysm uses 'OriginCheckpointMissing', Lighthouse uses 'BeaconNodeIsSyncing', and Grandine uses '!StateIsLocallyAvailable'. They should all align on a standard representation indicating the state needs to be downloaded.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-4 (suggestion): block_generate / start

- **Guard**: `SyncStatusCheck`
- **Clients involved**: 
- **Description**: Lighthouse uses ExecutionEngineIsSyncing, Teku uses BeaconNodeIsSyncing, and Lodestar uses ExecutionEngineDisconnected to verify sync and connection status before block generation. Prysm and Grandine check sync status in different ways or omit it from this phase.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-5 (suggestion): block_generate / start

- **Guard**: `ValidatorIsActive`
- **Clients involved**: 
- **Description**: Lighthouse and Lodestar use ValidatorIsActive to fetch duties and begin block creation, while Grandine uses ClockIsSynchronized.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-6 (suggestion): block_generate / broadcast

- **Guard**: `BlockSignatureIsValid`
- **Clients involved**: 
- **Description**: Grandine and Lodestar use PublishBlindedBlock for builder payloads, whereas Prysm uses BroadcastBeaconBlock directly. Lighthouse uses BroadcastBeaconBlockAndBlobs to publish the full package.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-7 (suggestion): aggregate / start

- **Guard**: `SelectedAsAggregator`
- **Clients involved**: 
- **Description**: Clients use different semantic actions when initiating the aggregation workflow. Lighthouse, Grandine, and Teku use 'ComputeAggregatorSelectionProof', while Prysm uses 'FetchAttestationData' and Lodestar relies on an implicit transition.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-8 (suggestion): aggregate / collect

- **Guard**: `AttestationDataIsEquivalentForAggregation`
- **Clients involved**: 
- **Description**: Clients model the grouping of equivalent attestations differently. Lighthouse and Lodestar explicitly represent this as 'ConsolidateAttestations' or 'AddAttestationToPool', while Teku and Prysm transition directly to 'ProduceAggregateAndProof'.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-9 (suggestion): execute_layer_relation / idle

- **Guard**: `ExecutionEngineDisconnected`
- **Clients involved**: 
- **Description**: Lighthouse and Lodestar use `TriggerExecutionEngineSync` while Prysm uses `InitializeExecutionEngine` to handle execution layer disconnections.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-10 (suggestion): execute_layer_relation / awaiting_payload_status

- **Guard**: `PayloadStatusIsValid`
- **Clients involved**: 
- **Description**: Teku uses `UpdateForkChoiceHead` upon receiving a valid payload status, whereas Prysm, Lighthouse, Grandine, and Lodestar explicitly call `CallForkchoiceUpdated`.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

## 🚨 Consensus-Impacting Vulnerabilities

Findings are bucketed by the deterministic **evidence gate**:

- **Confirmed** (2) — production-code citation, verified line range, complete exploit chain.
- **Leads** (1) — partial evidence; worth investigating but not yet a proven consensus bug.

### ✅ Confirmed Vulnerabilities (2)

#### VULN-1: initial_sync / processing_blocks

- **Guard**: `SyncCommitteeMessageIsValid`
- **Affected client(s)**: prysm
- **Severity**: CRITICAL
- **Evidence quality**: STRONG
- **Production**: True | **Line verified**: True
- **Description**: Prysm incorrectly transitions to a terminal 'vuln_incorrect_domain' state when verifying sync committee messages during initial block processing, indicating it uses the wrong signature domain for validation. Other clients properly apply state transitions and evaluate progress without domain mismatch errors.
- **⚠️ Security Note**: [CONSENSUS VULN] Prysm verifies sync committee messages with an incorrect domain during initial sync. An attacker can construct a block with a sync aggregate that uses the wrong domain; Prysm will accept it while other clients correctly reject it, causing a permanent chain split and consensus failure.
- **Exploit chain**:
  - {'actor': 'malicious_peer', 'trigger': 'broadcasts block with invalid sync aggregate using the wrong domain', 'path': 'Prysm evaluates SyncCommitteeMessageIsValid with incorrect domain -> returns true -> applies transition to vulnerable state', 'impact': 'Prysm accepts invalid block, diverging from the honest majority and suffering a consensus split'}
- **Evidence**:
  - prysm: `beacon-chain/core/altair/block.go` → `VerifySyncCommitteeSig` L[134, 157]

#### VULN-2: checkpoint_sync / verifying_ws

- **Guard**: `FutureWSCheckpointBypassed`
- **Affected client(s)**: prysm
- **Severity**: CRITICAL
- **Evidence quality**: STRONG
- **Production**: True | **Line verified**: True
- **Description**: Prysm contains a vulnerability where weak subjectivity verification is entirely bypassed if the configured checkpoint is from the future relative to the node's current clock. Other clients strictly validate the weak subjectivity parameters and do not accept future chains without proper verification.
- **⚠️ Security Note**: [CONSENSUS VULN] An attacker could serve a manipulated future state checkpoint to a syncing Prysm node. Because the node bypasses verification for future checkpoints, it would accept the adversary's chain, immediately poisoning the node and putting it on a malicious fork.
- **Exploit chain**:
  - {'actor': 'malicious peer', 'trigger': 'provide manipulated future weak subjectivity checkpoint during initial sync', 'path': 'Prysm receives future WS checkpoint -> triggers FutureWSCheckpointBypassed guard -> calls AcceptUnverifiedFutureChain -> successfully bypasses WS validation', 'impact': 'node securely attaches to a malicious fork, breaking consensus'}
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `beacon-chain/blockchain/weak_subjectivity_checks.go` → `VerifyWeakSubjectivity` L[63, 67]

### 🟡 Leads — Worth Investigating (1)

#### LEAD-1: execute_layer_relation / awaiting_payload_status

- **Guard**: `ExecutionEngineDisconnected`
- **Affected client(s)**: teku
- **Severity**: MAJOR
- **Evidence quality**: WEAK
- **Production**: True | **Line verified**: True
- **Description**: When the execution engine disconnects while awaiting a payload status response, Teku automatically proceeds by returning early, leaving the block optimistically imported. Other clients correctly handle the disconnect by either re-initializing the connection, triggering an EL sync, or canceling the request without blindly trusting the payload.
- **⚠️ Security Note**: [LEAD] [CONSENSUS VULN] By intentionally triggering an execution engine disconnect (e.g., via network resource exhaustion or targeted DoS) exactly when sending an invalid block, an adversary could trick Teku into optimistically importing and voting for an invalid chain. Other clients correctly pause or cancel the import until the connection is restored.
- **Downgrade reason**: missing exploit_chain (no attacker / trigger / impact described)
- **Verification**: CONFIRMED
- **Evidence**:
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/protoarray/ForkChoiceStrategy.java` → `onExecutionPayloadResult` L[553, 559]
  - lodestar: `packages/beacon-node/src/execution/engine/disabled.ts` → `notifyNewPayload` L[8, 10]

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (4)

#### B-1: initial_sync / evaluating_sync_state

- **Guard**: `HasSufficientPeers`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse executes only RequestBlocksByRange when it has sufficient peers, whereas Prysm, Teku, Lodestar, and Grandine (via HeadSlotLagExceedsThreshold) also execute RequestBlobSidecarsByRange. Lighthouse fails to fetch Deneb blob sidecars concurrently with blocks during the initial sync phase.
- **⚠️ Security Note**: Without fetching blob sidecars alongside blocks, Lighthouse may stall during initial sync on Deneb blocks or fail to validate data availability, potentially leaving the node stuck behind the chain head or unable to verify the canonical chain.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `update_sync_state` L[600, 740]
  - grandine: `p2p/src/sync_manager.rs` → `find_chain_to_sync` L[1074, 1100]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/DefaultSyncServiceFactory.java` → `createForwardSyncService` L[184, 223]
  - lodestar: `packages/beacon-node/src/sync/range/utils/updateChains.ts` → `prioritizeSyncChains` L[60, 66]

#### B-2: initial_sync / finding_peers_to_sync

- **Guard**: `PeerIsUsefulForSync`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine responds to PeerIsUsefulForSync by executing SelectAlternatePeer, actively discarding the valid peer. In contrast, Lodestar executes UpdateSyncTarget to lock onto the useful peer. This inverted logic in Grandine prevents it from properly synchronizing with honest, useful peers.
- **⚠️ Security Note**: An attacker can exploit this by presenting valid chain data to trigger PeerIsUsefulForSync; Grandine will drop the connection and search for an alternate peer, resulting in a sync stall or making it trivial to eclipse the node since honest peers will be systematically dropped.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `update_peer_sync_state` L[542, 586]
  - grandine: `p2p/src/sync_manager.rs` → `find_peers_to_sync` L[1053, 1072]
  - lodestar: `packages/beacon-node/src/sync/utils/remoteSyncType.ts` → `getPeerSyncType` L[24, 80]

#### B-3: regular_sync / finality_check

- **Guard**: `FinalizedCheckpointChanged`
- **Deviating client(s)**: grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: When 'FinalizedCheckpointChanged' is detected, Teku triggers 'PruneForkChoice' and Grandine executes 'UpdateHighestJustifiedCheckpoint' alongside 'UpdateValidatorBalances'. Prysm, Lighthouse, and Lodestar do not action finality updates in their regular sync block processing paths.
- **⚠️ Security Note**: [LEAD] Inconsistent triggering of fork choice tree pruning or balance updates upon finalization boundaries could result in delayed local validator registry states and memory leaks.
- **Evidence**:
  - grandine: `fork_choice_store/src/store.rs` → `update_checkpoints` L[2504, 2518]
  - teku: `beacon/statetransition/src/main/java/tech/pegasys/teku/statetransition/forkchoice/ForkChoice.java` → `processFinalization` L[340, 345]

#### B-4: attestation_generate / add_to_seen_aggregate

- **Guard**: `UnboundedMemoryAllocation`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar exhibits an unbounded memory allocation flaw in its seen aggregate pool logic when caching aggregated attestations. This specific cache vulnerability is unique to Lodestar among the compared clients.
- **⚠️ Security Note**: [LEAD] Lodestar's seenAggregateAndProof cache grows without explicit bounds in the provided evidence. While the network entry point wasn't fully traced, this unbounded array could potentially lead to memory exhaustion under heavy load, requiring further investigation.
- **Evidence**:
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/validator/attester.go` → `ProposeAttestation` L[66, 73]
  - lodestar: `packages/beacon-node/src/chain/seenCache/seenAggregateAndProof.ts` → `add` L[88, 92]

### 🟡 Minor — Architectural Differences with Limited Attack Surface (2)

#### B-5: attestation_generate / receive_attestations

- **Guard**: `ParentBlockIsUnknown`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine explicitly fetches missing parent blocks (RequestMissingParent) and checkpoint states when processing/generating attestations, whereas Prysm, Lighthouse, Teku, and Lodestar rely entirely on background sync or drop attestations referencing unknown states.
- **⚠️ Security Note**: [LEAD] While fetching missing parents ensures attestations are evaluated against the correct state, doing it synchronously in the attestation pipeline might expose Grandine to latency/stalling attacks if a peer intentionally provides attestations for non-existent blocks, causing an artificial delay.
- **Evidence**:
  - grandine: `http_api/src/standard.rs` → `submit_attestations_to_pool` L[3979, 4085]

#### B-6: execute_layer_relation / payload_sent

- **Guard**: `ExecutionEngineDisconnected`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar's `payload_sent` state is missing a transition to handle execution layer disconnections or timeouts (`ExecutionEngineDisconnected` or `EngineApiTimeout`). Prysm, Lighthouse, Grandine, and Teku explicitly define a fallback handling route from their payload-waiting states to prevent indefinite stalls.
- **⚠️ Security Note**: [LEAD] If the execution client crashes or an API response is permanently dropped, Lodestar can stall indefinitely in the `payload_sent` state while waiting for a response, preventing the processing of subsequent blocks and attestations.
- **Evidence**:
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/protoarray/ForkChoiceStrategy.java` → `onExecutionPayloadResult` L[553, 559]
  - lodestar: `packages/beacon-node/src/execution/engine/disabled.ts` → `notifyNewPayload` L[8, 10]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 1 | 3 | 0.7500 |
| `initial_sync` | 2 | 2 | 5 | 0.7143 |
| `initial_sync` | 3 | 2 | 3 | 0.6000 |
| `initial_sync` | 4 | 2 | 3 | 0.6000 |
| | | | | |
| `regular_sync` | 1 | 1 | 1 | 0.5000 |
| `regular_sync` | 2 | 2 | 4 | 0.6667 |
| `regular_sync` | 3 | 2 | 3 | 0.6000 |
| `regular_sync` | 4 | 0 | 4 | 1.0000 |
| | | | | |
| `checkpoint_sync` | 1 | 2 | 3 | 0.6000 |
| `checkpoint_sync` | 2 | 1 | 3 | 0.7500 |
| `checkpoint_sync` | 3 | 2 | 4 | 0.6667 |
| `checkpoint_sync` | 4 | 1 | 3 | 0.7500 |
| | | | | |
| `attestation_generate` | 1 | 0 | 2 | 1.0000 |
| `attestation_generate` | 2 | 1 | 4 | 0.8000 |
| `attestation_generate` | 3 | 0 | 1 | 1.0000 |
| `attestation_generate` | 4 | 0 | 4 | 1.0000 |
| | | | | |
| `block_generate` | 1 | 1 | 3 | 0.7500 |
| `block_generate` | 2 | 1 | 4 | 0.8000 |
| `block_generate` | 3 | 3 | 4 | 0.5714 |
| | | | | |
| `aggregate` | 1 | 3 | 3 | 0.5000 |
| `aggregate` | 2 | 1 | 4 | 0.8000 |
| `aggregate` | 3 | 2 | 3 | 0.6000 |
| `aggregate` | 4 | 2 | 2 | 0.5000 |
| | | | | |
| `execute_layer_relation` | 1 | 2 | 4 | 0.6667 |
| `execute_layer_relation` | 2 | 3 | 3 | 0.5000 |
| `execute_layer_relation` | 3 | 4 | 4 | 0.5000 |
| `execute_layer_relation` | 4 | 2 | 3 | 0.6000 |
