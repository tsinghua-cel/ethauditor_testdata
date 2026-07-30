# EthAuditor — False Positives, Reclassified & Dropped Diffs

**Generated at**: 2026-05-11T10:58:36.288336+00:00

This file contains B-class diffs excluded from the main report:

- **Rejected** — production code shows the alleged divergence does not exist.
- **Reclassified** — moved to A-class (vocabulary/naming).
- **Dropped (evidence gate)** — evidence cited test/mock code, a non-existent file, or an out-of-range line range; or `[CONSENSUS VULN]` claim lacked any production-code path.

## Rejected Diffs (1)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: execute_layer_relation / payload_processing

- **Guard**: `PayloadStatusIsAccepted`
- **Original Severity**: CRITICAL
- **Description**: Lodestar does not explicitly handle the `PayloadStatusIsAccepted` response during payload processing. Prysm, Lighthouse, Grandine, and Teku process it by marking the block as optimistic, caching it, or updating the optimistic sync state.
- **Rejection Reason**: Evidence shows that Lodestar explicitly handles the PayloadStatusIsAccepted response, contradicting the claim.

## Dropped by Evidence Gate (17)

These findings were silently removed by the deterministic evidence gate. The cited code is in test / mock / generator paths, references a non-existent file, has an out-of-range line number, or is a `[CONSENSUS VULN]` claim with no supporting production-code path.

### DROP-1: initial_sync / fetching

- **Guard**: `IsDenebActive`
- **Original severity**: MAJOR
- **Description**: Lodestar, Prysm, and Teku explicitly fetch blob sidecars alongside blocks during initial sync (e.g., using FetchBlobsByRange when Deneb is active). Lighthouse and Grandine omit explicit blob fetching in their range sync workflow model.
- **Security note**: [LEAD] Missing synchronous blob fetching during initial range sync could lead to delays or sync failures when trying to verify blob commitments upon crossing the Deneb fork boundary.
- **Drop reason**: No valid production evidence was found for the feature in any of the allegedly implementing clients.
- **Cited evidence**:
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `requestBatch` L[120, 150]

### DROP-2: regular_sync / process_block

- **Guard**: `SignatureIsValid`
- **Original severity**: MINOR
- **Description**: Lodestar computes sync committee aggregations based solely on 'SignatureIsValid' without explicitly guarding with 'SyncCommitteeIsKnown' and 'SyncCommitteeMessageIsValid' like Lighthouse and Grandine do.
- **Security note**: Failing to check if the sync committee is known before computing aggregation sets opens a vector for attackers to spam signatures for arbitrary or historical committees, causing unbounded CPU load and memory exhaustion during sync.
- **Drop reason**: Baseline claims regarding Lighthouse and Grandine are unsupported by any verifiable production evidence, making the structural diff unverifiable.
- **Cited evidence**:
  - lodestar: `packages/state-transition/src/block/processSyncCommittee.ts` → `processSyncAggregate` L[18, 72]

### DROP-3: regular_sync / fork_choice_update

- **Guard**: `NewHeadIsOnDifferentFork`
- **Original severity**: MAJOR
- **Description**: Teku explicitly evaluates 'NewHeadIsOnDifferentFork' and triggers 'EmitChainReorgEvent' and 'ReorganizeChain' during regular block processing. Other clients like Grandine handle standard payload validation but lack explicit deep reorg handling in this immediate loop.
- **Security note**: [LEAD] The explicit inline handling of chain reorgs helps Teku recover faster from large backfill reorganizations, whereas other clients might stall or rely on delayed scheduled tasks, causing temporary fork-choice lag under targeted latency conditions.
- **Drop reason**: Unverifiable because the deviating client's evidence contains no relevant production code for the claimed feature.

### DROP-4: checkpoint_sync / initialize

- **Guard**: `BlockIsFromPastSlot`
- **Original severity**: CRITICAL
- **Description**: Lodestar improperly processes block headers from past slots during checkpoint sync initialization without validating the epoch difference strictly, resulting in an epoch underflow, whereas Lighthouse and Teku validate the epoch bounds safely.
- **Security note**: [CONSENSUS VULN] An attacker can trigger an integer underflow by sending a crafted checkpoint where the block slot is manipulated to be incorrectly before the state's epoch, causing an unhandled exception or critical state corruption.
- **Drop reason**: No valid production-code evidence provided for the alleged consensus vulnerability.
- **Cited evidence**:
  - teku: `services/beaconchain/src/main/java/tech/pegasys/teku/services/beaconchain/WeakSubjectivityInitializer.java` → `validateAnchorIsWithinWeakSubjectivityPeriod` L[159, 163]
  - lodestar: `packages/beacon-node/src/chain/regen/regen.ts` → `getState` L[148, 303]

### DROP-5: checkpoint_sync / initialize_forkchoice

- **Guard**: `TargetEpochMatchesCurrent`
- **Original severity**: MAJOR
- **Description**: Lighthouse triggers historical sync (StartHistoricalSync) when the target epoch matches the current epoch, Lodestar triggers it when the epoch is finalized, and Teku triggers it unconditionally upon forkchoice initialization.
- **Security note**: [LEAD] The architectural divergence in backfill timing might lead to temporary differences in historical block data availability across the network, but it does not directly impact chain tip consensus or fork-choice safety.
- **Drop reason**: Finding is unverifiable due to invalid and irrelevant code citations across all clients.

### DROP-6: checkpoint_sync / verify_ws

- **Guard**: `WeakSubjectivityCheckFailed`
- **Original severity**: CRITICAL
- **Description**: Prysm bypasses weak subjectivity lookahead validation during checkpoint sync, while Lighthouse, Teku, and Lodestar explicitly enforce the WeakSubjectivityCheckFailed guard and clear the failed checkpoint fetch.
- **Security note**: [CONSENSUS VULN] An attacker could serve a finalized checkpoint that violates weak subjectivity bounds. By bypassing this check, Prysm could sync an invalid or attacker-controlled chain, leading to a chain split or full consensus failure.
- **Drop reason**: prysm: no evidence provided
- **Cited evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `check_block_against_weak_subjectivity_checkpoint` L[4087, 4142]
  - teku: `infrastructure/logging/src/main/java/tech/pegasys/teku/infrastructure/logging/WeakSubjectivityLogger.java` → `finalizedCheckpointOutsideOfWeakSubjectivityPeriod` L[59, 66]
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `checkIfCheckpointSyncedAndValidate` L[503, 544]

### DROP-7: attestation_generate / save_unaggregated

- **Guard**: `UnboundedMemoryAllocation`
- **Original severity**: CRITICAL
- **Description**: Prysm contains a vulnerability where it fails to bound the cache size for unaggregated and aggregated attestations, triggering an 'UnboundedMemoryAllocation' state. Other clients properly bound their memory structures for incoming/generated attestations.
- **Security note**: [CONSENSUS VULN] An attacker flooding the network with unique, validly signed but otherwise useless attestations could exhaust the node's memory, causing an OOM crash and removing the validator from consensus participation.
- **Drop reason**: No valid production-code evidence provided for the alleged unbounded memory allocation vulnerability in Prysm. Dropped due to lack of proof.
- **Cited evidence**:
  - prysm: `beacon-chain/operations/attestations/kv/unaggregated.go` → `SaveUnaggregatedAttestation` L[40, 41]

### DROP-8: attestation_generate / group_and_wait

- **Guard**: `GossipMessageExceedsMaxSize`
- **Original severity**: CRITICAL
- **Description**: Grandine is vulnerable to a 'vuln_oom_dos' crash when processing 'GossipMessageExceedsMaxSize'. Despite triggering a drop for the invalid block, improper memory handling leads to an OOM condition, whereas other clients safely reject oversized payloads without exhausting memory.
- **Security note**: [CONSENSUS VULN] An adversary can send maliciously oversized gossip messages to trigger out-of-bounds memory allocations, crashing the Grandine process and removing the validator from the network.
- **Drop reason**: Consensus vulnerability claims require valid production-code proof of the vulnerable code path. None was provided, so the finding is unverifiable.
- **Cited evidence**:
  - grandine: `http_api/src/standard.rs` → `submit_attestations_to_pool` L[3979, 4085]

### DROP-9: attestation_generate / create_data

- **Guard**: `NodeIsSyncing`
- **Original severity**: MODERATE
- **Description**: Teku and Lodestar explicitly verify if the node is still syncing ('NodeIsSyncing') before computing attestation data, aborting or delaying the generation if true. Prysm and Lighthouse do not perform this check in their local generation workflow.
- **Security note**: Validators on nodes that fail to check their sync status may blindly sign attestations based on stale or incomplete state. This results in generating attestations for an outdated chain view, risking minor slashing or loss of rewards.
- **Drop reason**: prysm: no evidence provided; lighthouse: no evidence provided
- **Cited evidence**:
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `createAttestationData` L[404, 476]
  - lodestar: `packages/validator/src/util/logger.ts` → `error` L[17, 31]

### DROP-10: block_generate / signing

- **Guard**: `BlockIsNotSlashable`
- **Original severity**: CRITICAL
- **Description**: Lighthouse, Grandine, and Lodestar enforce a strict BlockIsNotSlashable guard before constructing or signing a new block. Grandine additionally triggers an explicit UpdateSlashingDatabase action. Prysm and Teku omit this check in their local block generation workflow graph, meaning equivocation protection is fully delegated to an external validator client or local signer abstraction rather than the core state machine.
- **Security note**: [CONSENSUS VULN] Missing slashing protection checks directly at the consensus state machine level before payload integration could result in validator slashing if a local reorg or split-brain setup causes a duplicate payload generation path to trigger.
- **Drop reason**: Unverifiable finding: no production-code evidence positively supports the CONSENSUS VULN claim.
- **Cited evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `produce_block_on_state` L[5048, 5179]
  - grandine: `block_producer/src/misc.rs` → `hash_tree_root` L[57, 62]

### DROP-11: block_generate / broadcasting

- **Guard**: `IsDenebActive`
- **Original severity**: CRITICAL
- **Description**: Lodestar executes GenerateKzgCommitments and AttachBlobSidecars in the 'broadcasting' state, which strictly follows the 'signing' state (SignBeaconBlock). Lighthouse and Grandine accurately apply GenerateKzgCommitments and attach blob sidecars before signing the beacon block.
- **Security note**: [CONSENSUS VULN] Generating KZG commitments is required to calculate the block's body_root, which forms the hash_tree_root signed by the proposer. By signing the beacon block before finalizing the blob KZG commitments and attaching them, the proposer either signs an incomplete block (causing network rejection) or mutates the block post-signing, entirely invalidating the signature.
- **Drop reason**: Unverifiable finding: no valid production-code evidence demonstrates the alleged vulnerability path.
- **Cited evidence**:
  - lighthouse: `consensus/types/src/beacon_block.rs` → `fork_name_unchecked` L[232, 243]
  - grandine: `types/src/nonstandard.rs` → `as_ref` L[323, 328]
  - lodestar: `packages/api/src/beacon/routes/validator.ts` → `serialize` L[708, 716]

### DROP-12: block_generate / wait_for_payload

- **Guard**: `BuilderApiTimeout`
- **Original severity**: MAJOR
- **Description**: Grandine and Lodestar implement an explicit fallback to a locally built execution payload if the Builder API times out (BuilderApiTimeout -> FallbackToLocalPayload). Prysm, Lighthouse, and Teku lack this explicit fallback transition in their primary payload acquisition state, potentially leading to missed slots if the MEV relay is unresponsive.
- **Security note**: If an adversary or network disruption DDoSes the MEV relay, clients without an aggressive local fallback will consistently miss block proposals, degrading overall chain throughput.
- **Drop reason**: prysm: no evidence provided; lighthouse: no evidence provided; teku: no evidence provided

### DROP-13: execute_layer_relation / payload_processing

- **Guard**: `PayloadStatusIsInvalid`
- **Original severity**: CRITICAL
- **Description**: Teku and Grandine do not explicitly trigger a `RollbackToLastValidAncestor` action upon receiving a `PayloadStatusIsInvalid` response, whereas Prysm, Lighthouse, and Lodestar do. They only invalidate the block and its descendants.
- **Security note**: [CONSENSUS VULN] Failing to explicitly roll back the forkchoice to a valid ancestor after an INVALID payload can leave the client stranded on an invalid head, temporarily delaying its ability to follow the honest chain.
- **Drop reason**: Unverifiable: every piece of cited evidence for the secure implementation is invalid or missing.
- **Cited evidence**:
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/protoarray/ForkChoiceStrategy.java` → `onExecutionPayloadResult` L[552, 587]
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `notifyNewPayload` L[209, 312]

### DROP-14: execute_layer_relation / payload_processing

- **Guard**: `ExecutionEngineDisconnected`
- **Original severity**: MAJOR
- **Description**: Grandine lacks explicit failure handling or retries when the Execution Engine disconnects during payload processing, whereas Prysm, Lodestar, Lighthouse, and Teku have specific fallback, retry, or timeout mechanisms to prevent consensus stalls.
- **Security note**: If the Execution Engine disconnects and the consensus layer simply drops the flow without a retry or fallback mechanism, an attacker could exploit minor EL downtime or resource exhaustion to cause the CL to stall or miss state transitions.
- **Drop reason**: Unverifiable: evidence for Grandine fails to demonstrate the relevant payload processing implementation.
- **Cited evidence**:
  - prysm: `beacon-chain/execution/engine_client.go` → `isTimeout` L[876, 880]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/protoarray/ForkChoiceStrategy.java` → `onExecutionPayloadResult` L[552, 587]
  - lodestar: `packages/beacon-node/src/execution/engine/jsonRpcHttpClient.ts` → `fetchWithRetries` L[155, 175]

### DROP-15: execute_layer_relation / initial

- **Guard**: `IsDenebActive`
- **Original severity**: MAJOR
- **Description**: Prysm explicitly validates Blob Versioned Hashes (`ValidateBlobVersionedHashes`) on the consensus side before sending `SendNewPayloadV3WithBlobs` to the Execution Engine. Lighthouse, Grandine, Teku, and Lodestar forward the payload without this CL-side pre-validation.
- **Security note**: Sending payloads with malformed blob versioned hashes directly to the EL without prior CL-side checking could increase EL computational load or trigger edge-case crashes, though the EL should theoretically reject them. [LEAD]
- **Drop reason**: Unverifiable: lacking production evidence for Prysm's implementation.
- **Cited evidence**:
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `notifyNewPayload` L[209, 312]

### DROP-16: execute_layer_relation / forkchoice_update

- **Guard**: `MaxOptimisticDepthReached`
- **Original severity**: CRITICAL
- **Description**: Grandine implements a `MaxOptimisticDepthReached` guard to clear the optimistic flag and halt optimistic syncing if the chain gets too deep. Prysm, Lighthouse, Teku, and Lodestar do not appear to enforce a maximum depth for optimistic sync.
- **Security note**: Without a maximum optimistic depth limit, a malicious peer could theoretically feed an infinitely long optimistic chain, potentially causing resource exhaustion or delayed finality checks in clients. [LEAD]
- **Drop reason**: Unverifiable: no valid evidence for the feature's existence in Grandine.

### DROP-17: execute_layer_relation / payload_processing

- **Guard**: `PayloadStatusIsAccepted`
- **Original severity**: CRITICAL
- **Description**: Lodestar does not explicitly handle the `PayloadStatusIsAccepted` response during payload processing. Prysm, Lighthouse, Grandine, and Teku process it by marking the block as optimistic, caching it, or updating the optimistic sync state.
- **Security note**: [CONSENSUS VULN] Failing to process ACCEPTED payload statuses can prevent a node from tracking valid optimistic branches, potentially causing it to fall behind or fork during Execution Layer sync periods.
- **Drop reason**: lodestar: no evidence provided
- **Cited evidence**:
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/protoarray/ForkChoiceStrategy.java` → `onExecutionPayloadResult` L[552, 587]
