# EthAuditor — Audit Diff Report

**Generated at**: 2026-05-11T10:58:36.276529+00:00
**Logic Diff Rate (B-class)**: 0.0657
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] B-class converged at iter 3 (b_iter 1): stable at 5 ([4, 5])

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **21** differences were identified: **12** A-class (vocabulary/naming, auto-resolved) and **9** B-class (structural logic divergences). 🚨 **2 consensus-impacting vulnerabilities** were identified that could cause chain splits, finality failures, or safety violations. **Security assessment**: 2 CRITICAL and 2 MAJOR findings with potential security implications (eclipse attacks, DoS vectors, consensus divergences). The most divergent workflow is **`aggregate`** with 4 diffs (3 B-class). The client with the most unique implementation choices is **teku** (deviating in 4 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 12 |
| B-class (structural logic) diffs | 9 |
| — 🔴 CRITICAL | 2 |
| — 🟠 MAJOR | 2 |
| — 🟡 MINOR | 5 |
| 🚨 Consensus Vulnerabilities | 2 |
| Total diffs | 21 |
| Workflows with full agreement | 0 |

## Verification Summary (Phase 3)

Each B-class diff was put through the Phase-3 verifier and the deterministic evidence gate. Only diffs whose verdict is **`confirmed`** (production evidence + verified line range + non-empty exploit chain) should be treated as actionable vulnerabilities; **`lead`** entries require manual review and **`dropped`** entries are excluded from the main report.

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 6 |
| ⬇️ Downgraded | 1 |
| ❌ Rejected (false positive) | 1 |
| 🔄 Reclassified (B→A) | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `aggregate` | 1 | 3 | 4 | 62% |
| `initial_sync` | 2 | 2 | 4 | 87% |
| `attestation_generate` | 2 | 1 | 3 | 93% |
| `execute_layer_relation` | 3 | 0 | 3 | 100% |
| `regular_sync` | 2 | 1 | 3 | 92% |
| `block_generate` | 1 | 1 | 2 | 92% |
| `checkpoint_sync` | 1 | 1 | 2 | 92% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **teku** | 5 | 9 | 4 | 14 |
| **lodestar** | 6 | 9 | 3 | 15 |
| **grandine** | 4 | 9 | 2 | 13 |
| **prysm** | 6 | 9 | 1 | 15 |
| **lighthouse** | 5 | 9 | 0 | 14 |

## A-Class Vocabulary Suggestions (Unverified — Manual Review Required)

These entries do **not** have full per-client source evidence. They are vocabulary *suggestions* surfaced by structural comparison; the underlying logic has NOT been confirmed equivalent. Treat as leads for manual review — do not apply rename directives blindly.

### A-1 (suggestion): initial_sync / startup

- **Guard**: `MinSyncPeersConnected`
- **Clients involved**: 
- **Description**: Teku and Lodestar use 'MinSyncPeersConnected' to trigger peer discovery from the initialization state, while Prysm uses 'HeadSlotLagExceedsThreshold' and Grandine uses 'SyncTargetIsHigherThanLocal'.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-2 (suggestion): initial_sync / fetching

- **Guard**: `SyncBatchIsContinuous`
- **Clients involved**: 
- **Description**: Prysm and Teku use 'SyncBatchIsContinuous' to process a batch of blocks, whereas Lodestar uses 'BlockSignatureIsValid' and Grandine uses 'SyncTargetIsHigherThanLocal'.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-3 (suggestion): regular_sync / processing_sync_signature

- **Guard**: `SyncCommitteeMessageIsValid`
- **Clients involved**: 
- **Description**: Lighthouse uses 'processing_sync_signature' and Grandine uses 'process_block_aggregates' for sync aggregate processing, while Prysm uses the standard 'process_sync_aggregate'.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-4 (suggestion): regular_sync / serve_light_client

- **Guard**: `NodeIsSyncing`
- **Clients involved**: 
- **Description**: Lodestar uses 'serve_light_client' whereas Prysm uses 'update_light_client' for handling light client updates during sync.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-5 (suggestion): checkpoint_sync / verify_ws

- **Guard**: `MissingWeakSubjectivityLookaheadValidation`
- **Clients involved**: 
- **Description**: Prysm uses 'MissingWeakSubjectivityLookaheadValidation' whereas the canonical vocabulary uses 'WeakSubjectivityCheckFailed'.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-6 (suggestion): attestation_generate / fetch_duties

- **Guard**: `ValidatorIsActive`
- **Clients involved**: prysm, teku, lodestar
- **Description**: Prysm uses 'ValidatorIsActive' to guard the duty fetching step, whereas Teku and Lodestar use 'AttesterDutyIsUnknown'. 'AttesterDutyIsUnknown' is the canonical vocabulary for initiating the scheduling of validator duties.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-7 (suggestion): attestation_generate / fetch_data

- **Guard**: `AttestationHasCorrectSource`
- **Clients involved**: prysm, lighthouse, lodestar
- **Description**: Prysm checks 'AttestationHasCorrectSource' before generating attestation data, while Lighthouse and Lodestar use 'BeaconNodeIsReachable' to ensure connection to the consensus node. 'BeaconNodeIsReachable' is more precise for the data fetching phase.
- **Evidence**: ⚠️ `partial` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-8 (suggestion): block_generate / payload_ready

- **Guard**: `ExecutionPayloadIsLocallyBuilt`
- **Clients involved**: 
- **Description**: Prysm uses 'ExecutionPayloadIsLocallyBuilt' to signify a block constructed by the local execution engine, whereas Lighthouse models this as 'ExecutionPayloadIsAvailable'.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-9 (suggestion): aggregate / sign_aggregate, sign, collection, process

- **Guard**: `SignatureIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Align general 'SignatureIsValid' to the more precise 'AggregateSignatureIsValid' when verifying the signature of an AggregateAndProof object.
- **Evidence**: ⚠️ `partial` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-10 (suggestion): execute_layer_relation / idle

- **Guard**: `ExecutionPayloadIsAvailable`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Align state names 'idle' (Lighthouse, Teku, Grandine) and 'notify_new_payload' (Lodestar) to the canonical 'initial' state (Prysm).
- **Evidence**: ⚠️ `partial` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-11 (suggestion): execute_layer_relation / awaiting_payload_status

- **Guard**: `PayloadStatusIsValid`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Align states 'awaiting_payload_status' (Lighthouse) and 'requesting_payload' (Grandine) to the canonical 'payload_processing' state.
- **Evidence**: ⚠️ `partial` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

### A-12 (suggestion): execute_layer_relation / optimistic_processing

- **Guard**: `OptimisticImportAllowed`
- **Clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Align states 'optimistic_processing' (Lighthouse) and 'optimistic_sync' (Grandine) to the canonical 'forkchoice_update' state handling optimistic branches.
- **Evidence**: ⚠️ `none` — not fully backed by per-client source citations; do not describe as 'verified' or 'logic equivalent'.

## 🚨 Consensus-Impacting Vulnerabilities

Findings are bucketed by the deterministic **evidence gate**:

- **Confirmed** (2) — production-code citation, verified line range, complete exploit chain.
- **Leads** (1) — partial evidence; worth investigating but not yet a proven consensus bug.

### ✅ Confirmed Vulnerabilities (2)

#### VULN-1: checkpoint_sync / validate_anchor

- **Guard**: `BlockIsFromPastSlot`
- **Affected client(s)**: teku
- **Severity**: CRITICAL
- **Evidence quality**: STRONG
- **Production**: True | **Line verified**: True
- **Description**: Teku triggers ProcessEmptySlot for past slots when validating an anchor, which can lead to unbounded empty slot processing, whereas other clients reject past slots or handle them without unbounded iteration.
- **⚠️ Security Note**: [CONSENSUS VULN] An adversary could provide a valid anchor point but artificially inflate the gap between the block slot and the anchor state's slot, causing Teku to iterate over millions of empty slots. This triggers a denial of service (DoS) through CPU/memory exhaustion.
- **Exploit chain**:
  - {'actor': 'Remote Peer (Attacker)', 'trigger': "Provides a checkpoint with a massive gap between the current time/slot and the state's slot", 'path': ['Teku receives the checkpoint and begins validation', 'Teku evaluates BlockIsFromPastSlot and initiates ProcessEmptySlot', 'Teku iterates indefinitely to catch up, consuming all available CPU threads'], 'impact': 'Node crash or indefinite sync stall (DoS)'}
- **Verification**: CONFIRMED
- **Evidence**:
  - teku: `services/beaconchain/src/main/java/tech/pegasys/teku/services/beaconchain/WeakSubjectivityInitializer.java` → `validateAnchorIsWithinWeakSubjectivityPeriod` L[159, 163]
  - lodestar: `packages/beacon-node/src/chain/regen/regen.ts` → `getState` L[148, 303]

#### VULN-2: aggregate / validate_gossip

- **Guard**: `AttestationHasMatchingTarget`
- **Affected client(s)**: prysm
- **Severity**: CRITICAL
- **Evidence quality**: STRONG
- **Production**: True | **Line verified**: True
- **Description**: Prysm implements an overly strict target check (VerifyLmdFfgConsistency) during aggregate gossip validation. Lighthouse, Grandine, Teku, and Lodestar do not enforce this strict constraint during aggregate validation, accepting valid aggregates even if their local view slightly differs.
- **⚠️ Security Note**: [CONSENSUS VULN] A malicious actor can manipulate network timing or exploit minor fork choice discrepancies to craft aggregates that Prysm nodes reject but other clients accept. This causes Prysm aggregators to drop valid aggregates, leading to degraded network liveness, lost attestation rewards, and potentially amplifying chain splits during periods of low finality.
- **Exploit chain**:
  - {'actor': 'Attacker', 'trigger': 'Broadcast late blocks to induce a minor fork choice discrepancy between Prysm and other clients', 'path': ['Prysm nodes update fork choice locally differently from the rest of the network', 'Prysm evaluates incoming valid aggregate from honest peers', "Prysm's strict target check fails, dropping the aggregate in `vuln_strict_target_check`"], 'impact': 'Degraded liveness, missing aggregate inclusions, and amplified risk of chain split'}
- **Verification**: CONFIRMED
- **Evidence**:
  - prysm: `beacon-chain/sync/validate_aggregate_proof.go` → `validateAggregatedAtt` L[149, 241]

### 🟡 Leads — Worth Investigating (1)

#### LEAD-1: regular_sync / process_block_aggregates

- **Guard**: `AggregateSignatureIsValid`
- **Affected client(s)**: grandine
- **Severity**: MAJOR
- **Evidence quality**: WEAK
- **Production**: True | **Line verified**: True
- **Description**: Grandine triggers 'ProcessRewardsAndPenalties' upon processing sync aggregates during regular sync, whereas Prysm correctly reserves these heavy state computations for epoch boundaries ('process_epoch').
- **⚠️ Security Note**: [LEAD] [CONSENSUS VULN] Calculating rewards and penalties per-aggregate/block instead of strictly at epoch boundaries can lead to immediate state root divergences from the rest of the network (consensus split). It also creates a severe CPU DoS vector if an attacker floods the network with valid aggregate signatures.
- **Downgrade reason**: missing exploit_chain (no attacker / trigger / impact described)
- **Verification**: CONFIRMED
- **Evidence**:
  - grandine: `transition_functions/src/altair/block_processing.rs` → `process_sync_aggregate` L[526, 589]
  - prysm: `beacon-chain/core/altair/block.go` → `VerifySyncCommitteeSig` L[134, 157]

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🟠 Major — Exploitable Asymmetries (Eclipse, DoS, Chain-Split Vectors) (1)

#### B-1: initial_sync / optimistic_import

- **Guard**: `PayloadStatusIsInvalid`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly handles invalid execution payloads during optimistic import by invalidating the block and its descendants, and penalizing the peer. Other clients (Prysm, Lighthouse, Grandine, Teku) do not handle PayloadStatusIsInvalid to penalize the peer within the primary sync workflow machine.
- **⚠️ Security Note**: [LEAD] Failing to penalize peers that serve invalid optimistic payloads allows an attacker to continuously feed invalid chains, wasting execution engine resources and prolonging synchronization.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `processBatch` L[291, 310]

### 🟡 Minor — Architectural Differences with Limited Attack Surface (5)

#### B-2: initial_sync / syncing_batches

- **Guard**: `PeerReturnedEmptyBatch`
- **Deviating client(s)**: teku, lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku and Lodestar detect when a peer returns an empty block batch during initial sync and penalize the peer by decreasing its score, then select an alternate peer. Prysm, Lighthouse, and Grandine do not explicitly penalize peers returning empty batches at this workflow level.
- **⚠️ Security Note**: [LEAD] If empty batches are not penalized, an eclipse attacker or slow peer can monopolize the sync process and cause a denial of service (sync stall) by continuously serving empty responses.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `processBatch` L[151, 180]

#### B-3: attestation_generate / receive_attestations

- **Guard**: `SignatureIsValid`
- **Deviating client(s)**: grandine
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Grandine's implementation for the attestation_generate workflow exclusively models the reception, validation, and processing of incoming network attestations (e.g., updating slasher targets), entirely omitting the local generation of attestations and duty scheduling steps seen in Prysm, Lighthouse, Teku, and Lodestar.
- **⚠️ Security Note**: [LEAD] If Grandine completely delegating attestation generation outside this standard workflow without proper modeling, it may contain hidden integration gaps or mismanage validator duties, risking inactivity leaks.
- **Evidence**:
  - grandine: `fork_choice_control/src/controller.rs` → `on_api_singular_attestation_batch` L[436, 445]

#### B-4: block_generate / check_optimistic

- **Guard**: `ParentBlockIsOptimistic`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku enforces a strict guard that aborts block generation if the parent block is still optimistic (ParentBlockIsOptimistic -> aborted). Prysm, Lighthouse, Grandine, and Lodestar do not enforce this guard, allowing them to propose a block on top of an unverified execution payload.
- **⚠️ Security Note**: [LEAD] Generating blocks on optimistic parents risks proposing on an invalid chain. If the parent's payload is later found to be invalid, the newly generated block will be orphaned, wasting the proposer's slot. Teku sacrifices this to strictly enforce building only on verified state.
- **Evidence**:
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `createBlock` L[386, 387, 388]

#### B-5: aggregate / publish

- **Guard**: `BeaconNodeIsReachable`
- **Deviating client(s)**: teku
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Teku explicitly requires the beacon node to be reachable before broadcasting the AggregateAndProof. Prysm, Lighthouse, Grandine, and Lodestar do not enforce this explicit reachability pre-check in their aggregate broadcast flow, instead attempting broadcast or relying on lower-level network queues.
- **⚠️ Security Note**: [LEAD] A transient failure in reachability might cause Teku to silently drop a valid aggregate without queueing it for retry. While this ensures fail-fast behavior, it may reduce attestation inclusion rates for Teku-based aggregators compared to other clients during momentary API hiccups.
- **Evidence**:
  - teku: `validator/remote/src/main/java/tech/pegasys/teku/validator/remote/typedef/OkHttpValidatorTypeDefClient.java` → `sendAggregateAndProofs` L[276, 282]

#### B-6: aggregate / pool_insertion

- **Guard**: `AttestationIsTooOld`
- **Deviating client(s)**: lodestar
- **All clients involved**: prysm, lighthouse, grandine, teku, lodestar
- **Description**: Lodestar explicitly filters attestations checking if they are too old or already known during pool insertion. Other clients (Prysm, Lighthouse, Grandine, Teku) handle duplicate and age filtering differently or implicitly before this stage.
- **⚠️ Security Note**: [LEAD] Differences in caching and filtering criteria can lead to varied mempool contents. If Lodestar purges attestations too aggressively compared to the rest of the network, it might exclude valid delayed attestations from aggregates.
- **Evidence**:
  - lodestar: `packages/beacon-node/src/chain/opPools/attestationPool.ts` → `add` L[109, 161]

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 2 | 3 | 0.6000 |
| `initial_sync` | 2 | 1 | 3 | 0.7500 |
| `initial_sync` | 3 | 2 | 4 | 0.6667 |
| `initial_sync` | 4 | 2 | 3 | 0.6000 |
| | | | | |
| `regular_sync` | 1 | 1 | 3 | 0.7500 |
| `regular_sync` | 2 | 1 | 3 | 0.7500 |
| `regular_sync` | 3 | 2 | 3 | 0.6000 |
| | | | | |
| `checkpoint_sync` | 1 | 0 | 4 | 1.0000 |
| `checkpoint_sync` | 2 | 1 | 4 | 0.8000 |
| | | | | |
| `attestation_generate` | 1 | 1 | 4 | 0.8000 |
| `attestation_generate` | 2 | 1 | 4 | 0.8000 |
| `attestation_generate` | 3 | 2 | 4 | 0.6667 |
| | | | | |
| `block_generate` | 1 | 1 | 3 | 0.7500 |
| `block_generate` | 2 | 0 | 4 | 1.0000 |
| `block_generate` | 3 | 1 | 4 | 0.8000 |
| | | | | |
| `aggregate` | 1 | 2 | 2 | 0.5000 |
| `aggregate` | 2 | 1 | 3 | 0.7500 |
| `aggregate` | 3 | 2 | 4 | 0.6667 |
| `aggregate` | 4 | 1 | 3 | 0.7500 |
| | | | | |
| `execute_layer_relation` | 1 | 2 | 3 | 0.6000 |
| `execute_layer_relation` | 2 | 2 | 4 | 0.6667 |
| `execute_layer_relation` | 3 | 3 | 5 | 0.6250 |
