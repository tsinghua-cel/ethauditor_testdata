# EthAuditor — Audit Diff Report

**Generated at**: 2026-05-17T09:44:08.132251+00:00
**Logic Diff Rate (B-class)**: 0.0662
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] B-class converged at iter 4 (b_iter 1): stable at 3 ([3, 3])

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **20** differences were identified: **11** A-class (vocabulary/naming, auto-resolved) and **9** B-class (structural logic divergences). **Security assessment**: 0 CRITICAL and 1 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`aggregate`** with 6 diffs (3 B-class). The client with the most unique implementation choices is **lighthouse** (deviating in 5 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 11 |
| B-class (structural logic) diffs | 9 |
| — 🔴 CRITICAL | 0 |
| — 🟠 MAJOR | 1 |
| — 🟡 MINOR | 8 |
| 🚨 Consensus Vulnerabilities | 0 |
| Total diffs | 20 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was put through the Phase-3 verifier and the deterministic evidence gate. Only diffs whose verdict is **`confirmed`** (production evidence + verified line range + non-empty exploit chain) should be treated as actionable vulnerabilities; **`lead`** entries require manual review and **`dropped`** entries are excluded from the main report.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 3 |
| ⬇️ Downgraded | 3 |
| ❌ Rejected (false positive) | 3 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `aggregate` | 3 | 3 | 6 | 73% |
| `execute_layer_relation` | 2 | 2 | 4 | 82% |
| `attestation_generate` | 1 | 2 | 3 | 78% |
| `block_generate` | 2 | 1 | 3 | 88% |
| `regular_sync` | 1 | 1 | 2 | 89% |
| `checkpoint_sync` | 1 | 0 | 1 | 100% |
| `initial_sync` | 1 | 0 | 1 | 100% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **lighthouse** | 4 | 9 | 5 | 13 |
| **grandine** | 2 | 9 | 3 | 11 |
| **teku** | 2 | 8 | 3 | 10 |
| **prysm** | 2 | 7 | 3 | 9 |
| **lodestar** | 4 | 9 | 2 | 13 |

## A-Class Vocabulary Suggestions (Unverified — Manual Review Required)

These entries do **not** have full per-client source evidence. They are vocabulary *suggestions* surfaced by structural comparison; the underlying logic has NOT been confirmed equivalent. Treat as leads for manual review — do not apply rename directives blindly.

### A-1 (suggestion): initial_sync / check_progress

- **Guard**: `SyncTargetIsReached`
- **Clients involved**: 
- **Description**: Lodestar uses TargetBlockIsFinalized and SyncTargetIsReached to denote the end of the sync batching process, whereas Lighthouse uses BackfillIsComplete. Both mechanisms semantically map to completing the bulk fetch of missing chain segments.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-2 (suggestion): regular_sync / process_sync_aggregate

- **Guard**: `SignatureIsValid`
- **Clients involved**: prysm, grandine, lodestar, lighthouse
- **Description**: Grandine and Lodestar use `SignatureIsValid` for processing sync aggregates, while Prysm and Lighthouse use the more precise Canonical term `SyncCommitteeSignatureIsValid`.
- **Evidence**: ⚠️ `partial` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-3 (suggestion): checkpoint_sync / fetch_anchor

- **Guard**: `default`
- **Clients involved**: prysm, lighthouse, teku, lodestar
- **Description**: Clients use different default or empty guards to denote successful fetch before weak subjectivity checks. Mapped to CheckpointIsWithinWeakSubjectivityPeriod.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-4 (suggestion): attestation_generate / check_duty

- **Guard**: ``
- **Clients involved**: 
- **Description**: Lighthouse uses `FetchCommitteeDuties` and Teku uses `ScheduleAttestationDuties`, whereas Grandine uses `DetermineValidatorDuties`. All represent the step of fetching and evaluating validator assignments.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-5 (suggestion): block_generate / payload_requested

- **Guard**: `BuilderBidIsReceivedAndValid`
- **Clients involved**: lighthouse, grandine, lodestar
- **Description**: Clients use different state names for requesting payload from builder: Lighthouse uses `payload_requested`, Grandine uses `fetch_payload`, and Lodestar uses `produce_payload`.
- **Evidence**: ⚠️ `partial` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-6 (suggestion): block_generate / signing

- **Guard**: `BlockIsNotSlashable`
- **Clients involved**: teku, lighthouse, lodestar
- **Description**: Clients use different state names for signing the block: Teku uses `signing`, Lighthouse uses `signed`, Lodestar uses `sign_and_publish`.
- **Evidence**: ⚠️ `partial` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-7 (suggestion): aggregate / aggregate.start

- **Guard**: `SelectedAsAggregator`
- **Clients involved**: 
- **Description**: Clients use different state names to represent the initialization and selection check for the aggregate workflow. Prysm uses 'aggregate.check_selection', Lighthouse uses 'aggregate_start', Grandine uses 'aggregate.start', and Lodestar uses 'aggregate.check_duty'.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-8 (suggestion): aggregate / aggregate.fetch_aggregate

- **Guard**: `NoAttestationsCollected`
- **Clients involved**: 
- **Description**: Clients skip generating an empty aggregate proof using different state contexts. Prysm, Grandine, and Lodestar do this in 'aggregate.fetch_aggregate', Lighthouse in 'evaluate_publish', and Teku in 'aggregate.combine'.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-9 (suggestion): aggregate / aggregate.publish_aggregate

- **Guard**: `SignatureIsValid`
- **Clients involved**: 
- **Description**: Publishing the final aggregate uses different state names: 'aggregate.publish_aggregate' (Prysm, Lodestar), 'evaluate_publish' (Lighthouse), 'aggregate.publish' (Grandine, Teku).
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-10 (suggestion): execute_layer_relation / idle

- **Guard**: `ExecutionEngineIsConnected`
- **Clients involved**: 
- **Description**: Clients trigger the payload send process using slightly different preconditions. Prysm uses ExecutionPayloadMatchesBlock, Lodestar uses NodeIsSyncing and fork checks (IsElectraFork/IsDenebFork), while Grandine and Teku use ExecutionEngineIsConnected. ExecutionEngineIsConnected is the canonical guard.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-11 (suggestion): execute_layer_relation / process_payload_response

- **Guard**: `PayloadStatusIsValid`
- **Clients involved**: 
- **Description**: Upon a valid payload status, Prysm uses ClearOptimisticStatus, Teku uses UpdateSafeBlock, and Lodestar uses UpdateHead. These effectively align with the conceptual update of the chain state upon valid EL execution.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (1)

#### B-1: execute_layer_relation / process_payload_response

- **Guard**: `PayloadStatusIsInvalidBlockHash`
- **Deviating client(s)**: prysm, lighthouse, grandine, teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: (1) Prysm, Lighthouse, Grandine, and Teku improperly handle the `INVALID_BLOCK_HASH` payload status by applying general invalidation logic (`RollbackToLastValidAncestor`), whereas Lodestar correctly isolates it using `InvalidateBlock`. (2) Affected clients: Prysm, Lighthouse, Grandine, Teku. (3) Attack scenario: An attacker broadcasts a block with a structurally valid payload but an incorrect execution block hash. The EL returns `INVALID_BLOCK_HASH`, which explicitly omits a `latestValidHash` (returns null). (4) Expected behavior: The CL should only invalidate the specific block (as done by Lodestar). Actual behavior: Affected clients attempt to execute `RollbackToLastValidAncestor` using the null hash, which can cause a state root mismatch panic or inadvertently roll back the chain to genesis, leading to a local node crash or permanent chain split.
- **⚠️ Security Note**: [LEAD]
- **Evidence**:
  - prysm: `beacon-chain/execution/engine_client.go` → `NewPayload` L[142, 202]
  - lighthouse: `beacon_node/execution_layer/src/engine_api/json_structures.rs` → `from` L[885]
  - lodestar: `packages/beacon-node/src/execution/engine/utils.ts` → `getExecutionEngineStateForPayloadStatus` L[163, 184]

### 🟡 Minor — Architectural Differences with Limited Attack Surface (8)

#### B-2: regular_sync / process_sync_signature

- **Guard**: `GossipValidationFailed`
- **Deviating client(s)**: lighthouse
- **All clients involved**: lighthouse, prysm, grandine, lodestar
- **Description**: Lighthouse detects `GossipValidationFailed` during sync message processing and actively triggers application-level `DecreasePeerScore`. Other clients process or reject these using built-in underlying libp2p mechanisms without additional explicit application-level peer scoring actions.
- **⚠️ Security Note**: [LEAD] Explicit application-level peer penalties can provide finer control over misbehaving peers, although underlying libp2p validation scoring generally mitigates the primary resource exhaustion risks from invalid gossip spam.
- **Evidence**:
  - lighthouse: `beacon_node/network/src/network_beacon_processor/gossip_methods.rs` → `handle_sync_committee_message_failure` L[2758, 3102]

#### B-3: attestation_generate / submit_to_pool

- **Guard**: `ParentBlockIsMissing`
- **Deviating client(s)**: grandine
- **All clients involved**: lighthouse, grandine, teku, lodestar
- **Description**: Grandine checks if `ParentBlockIsMissing` before publishing the attestation, queuing it (`wait_for_missing_blocks`) if true. Lighthouse, Teku, and Lodestar publish the attestation immediately without verifying parent block presence at this stage.
- **⚠️ Security Note**: [LEAD] Grandine's block presence check may prevent sending orphaned attestations to peers, but could also delay valid attestations if the local node is slightly lagging.
- **Evidence**:
  - grandine: `http_api/src/standard.rs` → `submit_attestations_to_pool` L[3979, 4085]

#### B-4: attestation_generate / check_sync

- **Guard**: `NodeIsSyncing`
- **Deviating client(s)**: teku
- **All clients involved**: lighthouse, grandine, teku, lodestar
- **Description**: Teku checks `NodeIsSyncing` and fails attestation generation if the node is syncing. Lighthouse, Grandine, and Lodestar proceed with duties and delay timers without an explicit sync status check in this loop.
- **⚠️ Security Note**: [LEAD] Syncing nodes generating attestations may vote on stale or incorrect heads. Teku guards against this safely, while other clients may rely on earlier global guards.
- **Evidence**:
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `createAttestationData` L[404, 408]

#### B-5: block_generate / signing

- **Guard**: `BlockIsNotSlashable`
- **Deviating client(s)**: lighthouse, grandine, teku, prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar performs SaveBlockToDatabase immediately before PublishBlock during the signing phase. Lighthouse, Grandine, Teku, and Prysm omit this explicit block persistence step prior to network broadcast in this workflow.
- **⚠️ Security Note**: [LEAD] If a node crashes immediately after broadcasting the block but before persisting it to the local database, it could forget it made the proposal. This crash must occur in a tiny execution window. If slashing protection is not rigorously updated before signing, a quick restart could lead to equivocation.
- **Evidence**:
  - lighthouse: `consensus/types/src/signed_beacon_block.rs` → `try_into_full_block` L[710, 745]
  - grandine: `block_producer/src/misc.rs` → `hash_tree_root` L[57, 62]
  - lodestar: `packages/beacon-node/src/chain/chain.ts` → `persistBlock` L[881, 890]

#### B-6: aggregate / pool_aggregate

- **Guard**: `IsElectraFork`
- **Deviating client(s)**: lighthouse
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Teku explicitly check fork boundaries (e.g., IsElectraFork, noMatchingPreElectraAttestations) during 'pool_aggregate' before performing CombineAttestationSignatures, dropping mismatched attestations. Other clients (Prysm, Lodestar) do not explicitly isolate aggregation combinations by checking fork context at this stage, relying only on AttestationData equivalence.
- **⚠️ Security Note**: [LEAD] Isolating aggregation pools by fork boundary prevents attackers from mixing signatures across fork transitions, which could cause valid signatures to be discarded or combined into an invalid aggregate.
- **Evidence**:
  - lighthouse: `beacon_node/operation_pool/src/attestation_storage.rs` → `aggregate` L[186, 198]

#### B-7: aggregate / aggregate.validate_indices

- **Guard**: `ValidatorIndexIsValid`
- **Deviating client(s)**: prysm
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Prysm explicitly enforces a ValidatorIndexIsValid check on gossip aggregates after signature validation. Other clients (e.g., Lighthouse, Lodestar, Teku) do not perform this distinct index validation state step during the gossip aggregate workflow.
- **⚠️ Security Note**: [LEAD] Enforcing explicit bounds checking on validator indices prevents out-of-bounds panics if a malicious peer sends an aggregate containing manipulated validator index pointers.
- **Evidence**:
  - prysm: `proto/prysm/v1alpha1/attestation/attestation_utils.go` → `IsValidAttestationIndices` L[192, 221]

#### B-8: aggregate / aggregate.combine_signatures

- **Guard**: `AttestationIsDuplicate`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly checks for AttestationIsDuplicate and drops the attestation before attempting to combine signatures. Other clients do not have an explicit pre-combination duplicate drop state and likely handle deduplication implicitly during bitfield union or caching.
- **⚠️ Security Note**: [LEAD] Explicitly dropping duplicates before combination saves CPU cycles on redundant BLS operations, mitigating minor DoS vectors from peers spamming duplicate attestations.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/opPools/attestationPool.ts` → `aggregateAttestationInto` L[228, 246]

#### B-9: execute_layer_relation / send_new_payload

- **Guard**: `ExecutionEngineIsConnected`
- **Deviating client(s)**: lighthouse, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lighthouse and Lodestar explicitly validate blob versioned hashes (`ValidateBlobVersionedHashes`) before sending a new payload to the execution engine. Prysm, Grandine, and Teku omit this pre-validation step in this immediate execution sequence, relying solely on the EL for versioned hash validation.
- **⚠️ Security Note**: [LEAD]
- **Evidence**:
  - prysm: `beacon-chain/blockchain/execution_engine.go` → `notifyForkchoiceUpdate` L[38, 186]
  - grandine: `eth1_api/src/eth1_api.rs` → `execute` L[533, 556]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionClientHandlerImpl.java` → `engineNewPayload` L[108, 125]
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `notifyForkchoiceUpdate` L[339, 403]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 1 | 3 | 0.7500 |
| `initial_sync` | 2 | 0 | 2 | 1.0000 |
| `initial_sync` | 3 | 2 | 4 | 0.6667 |
| `initial_sync` | 4 | 1 | 4 | 0.8000 |
| | | | | |
| `regular_sync` | 1 | 2 | 4 | 0.6667 |
| `regular_sync` | 2 | 2 | 4 | 0.6667 |
| `regular_sync` | 3 | 1 | 3 | 0.7500 |
| | | | | |
| `checkpoint_sync` | 1 | 1 | 2 | 0.6667 |
| `checkpoint_sync` | 2 | 0 | 2 | 1.0000 |
| `checkpoint_sync` | 3 | 1 | 3 | 0.7500 |
| | | | | |
| `attestation_generate` | 1 | 1 | 4 | 0.8000 |
| `attestation_generate` | 2 | 1 | 4 | 0.8000 |
| `attestation_generate` | 3 | 1 | 5 | 0.8333 |
| | | | | |
| `block_generate` | 1 | 2 | 4 | 0.6667 |
| `block_generate` | 2 | 1 | 3 | 0.7500 |
| `block_generate` | 3 | 2 | 4 | 0.6667 |
| `block_generate` | 4 | 2 | 5 | 0.7143 |
| | | | | |
| `aggregate` | 1 | 1 | 2 | 0.6667 |
| `aggregate` | 2 | 2 | 3 | 0.6000 |
| `aggregate` | 3 | 2 | 5 | 0.7143 |
| `aggregate` | 4 | 3 | 4 | 0.5714 |
| | | | | |
| `execute_layer_relation` | 1 | 2 | 2 | 0.5000 |
| `execute_layer_relation` | 2 | 3 | 5 | 0.6250 |
| `execute_layer_relation` | 3 | 2 | 3 | 0.6000 |
| `execute_layer_relation` | 4 | 2 | 3 | 0.6000 |
