# EthAuditor — False Positives, Reclassified & Dropped Diffs

**Generated at**: 2026-05-10T10:28:10.237213+00:00

This file contains B-class diffs excluded from the main report:

- **Rejected** — production code shows the alleged divergence does not exist.
- **Reclassified** — moved to A-class (vocabulary/naming).
- **Dropped (evidence gate)** — evidence cited test/mock code, a non-existent file, or an out-of-range line range; or `[CONSENSUS VULN]` claim lacked any production-code path.

## Rejected Diffs (3)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: block_generate / request_payload

- **Guard**: `BuilderCircuitBreakerTripped`
- **Original Severity**: MAJOR
- **Description**: Lodestar and Grandine explicitly evaluate a `BuilderCircuitBreakerTripped` guard to fall back to local execution payloads if external builders are unstable or missing consecutive slots. Lighthouse and Prysm rely only on basic health checks or `BuilderApiTimeout`.
- **Rejection Reason**: The diff claims Prysm relies only on basic checks and lacks a circuit breaker, but Prysm's production code explicitly implements `circuitBreakBuilder`. Furthermore, evidence for Lodestar shows no explicit circuit breaker logic. The claimed divergence is a false positive.

### FP-2: block_generate / sign_full

- **Guard**: `SlotAlreadySigned`
- **Original Severity**: CRITICAL
- **Description**: Lodestar explicitly guards block signing with a fast-path `SlotAlreadySigned` check, halting block generation if a block has already been signed for the current slot. Lighthouse and Grandine check `BlockIsNotSlashable`, while Prysm handles this downstream.
- **Rejection Reason**: The diff claims Lodestar uniquely implements a fast-path `SlotAlreadySigned` guard, but the provided Lodestar evidence contains only unrelated helper functions and no proof of this explicit safety check. The difference is a false positive.

### FP-3: execute_layer_relation / evaluating_payload_status

- **Guard**: `PayloadStatusIsAccepted`
- **Original Severity**: MAJOR
- **Description**: Prysm, Lighthouse, Grandine, and Teku explicitly process the `PayloadStatusIsAccepted` response from the execution layer. Lodestar does not contain a transition to handle this specific status, potentially treating it identically to an invalid/failed status.
- **Rejection Reason**: Production code in Lodestar (utils.ts) explicitly handles ExecutionPayloadStatus.ACCEPTED by transitioning the state to SYNCED, directly refuting the claim that it omits handling for this status.

## Dropped by Evidence Gate (23)

These findings were silently removed by the deterministic evidence gate. The cited code is in test / mock / generator paths, references a non-existent file, has an out-of-range line number, or is a `[CONSENSUS VULN]` claim with no supporting production-code path.

### DROP-1: initial_sync / initial_sync.processing_batches

- **Guard**: `PayloadStatusIsSyncing`
- **Original severity**: MAJOR
- **Description**: Prysm immediately applies the block transition and updates the head during optimistic sync (`PayloadStatusIsSyncing`) directly within the initial sync batch processing loop, whereas other clients wait for full payload validation or handle optimistic sync in a separate distinct workflow.
- **Security note**: [LEAD] Updating the head before execution layer validation completes is standard for optimistic sync, but tightly coupling it in the batch processing loop could expose the node to processing overhead or temporary invalid heads if the EL falls out of sync.
- **Drop reason**: The evidence cited for Prysm is disjointed and fails to demonstrate the alleged tight coupling of optimistic sync within the initial sync batch processing loop.

### DROP-2: initial_sync / initial_sync.processing_batches

- **Guard**: `PayloadStatusIsSyncing`
- **Original severity**: MAJOR
- **Description**: Prysm immediately applies the block transition and updates the head during optimistic sync (`PayloadStatusIsSyncing`) directly within the initial sync batch processing loop, whereas other clients wait for full payload validation or handle optimistic sync in a separate distinct workflow.
- **Security note**: [LEAD] Updating the head before execution layer validation completes is standard for optimistic sync, but tightly coupling it in the batch processing loop could expose the node to processing overhead or temporary invalid heads if the EL falls out of sync.
- **Drop reason**: prysm: no evidence provided

### DROP-3: regular_sync / range_sync_fallback

- **Guard**: `SyncIsStalled`
- **Original severity**: MAJOR
- **Description**: Lighthouse explicitly monitors for stalled range syncs (SyncIsStalled) and reacts by resetting the sync chain (ResetSyncChain) and penalizing the peer. Teku, Lodestar, Prysm, and Grandine do not model an explicit stalled sync timeout with an immediate chain reset and peer penalty in their regular sync flows.
- **Security note**: A malicious peer could intentionally initiate a range sync and stall the TCP connection to hold up the node's progress. Lighthouse's specific mechanism mitigates this, whereas other clients might be susceptible to resource exhaustion or sync delays if they lack proper timeouts.
- **Drop reason**: The finding is unverifiable due to out-of-range line numbers [0, 0] in the evidence for the deviating client.
- **Cited evidence**:
  - lighthouse: `beacon_node/network/src/sync/range_sync/range.rs` → `on_chain_removed` L[326, 372]

### DROP-4: checkpoint_sync / verify_ws

- **Guard**: `BlockIsFromFutureSlot`
- **Original severity**: CRITICAL
- **Description**: Prysm bypasses Weak Subjectivity verification if the checkpoint block is from a future slot (`BlockIsFromFutureSlot`), transitioning directly to `vuln_ws_bypass` and continuing to `forward_sync`. Other clients (Lighthouse, Teku, Lodestar) enforce WS checks strictly before accepting the anchor state.
- **Security note**: [CONSENSUS VULN] An attacker could serve a maliciously crafted Weak Subjectivity checkpoint with a future slot. By bypassing the WS check, Prysm initializes its anchor state from an untrusted source, causing it to sync to an attacker's chain and diverge from the canonical network, resulting in a severe consensus failure.
- **Drop reason**: Consensus vulnerability claim is entirely unsupported by production-code evidence.
- **Cited evidence**:

### DROP-5: checkpoint_sync / backfill

- **Guard**: `IsHistoricalSyncComplete`
- **Original severity**: CRITICAL
- **Description**: Lodestar defers Weak Subjectivity verification (`validate_ws`) until after the historical backfill process is complete (`backfill` -> `validate_ws`). In contrast, Prysm, Lighthouse, and Teku perform WS verification immediately upon downloading the checkpoint state and before initializing the backfill process.
- **Security note**: [LEAD] Deferring WS verification allows an attacker to feed a massive sequence of invalid historical blocks to the node. The node expends significant CPU, disk I/O, and bandwidth downloading and processing this fake history before finally rejecting the chain at the end of backfill, leading to a massive resource exhaustion DoS.
- **Drop reason**: No relevant production evidence provided to substantiate the historical backfill deferral claim.
- **Cited evidence**:

### DROP-6: checkpoint_sync / validate_anchor

- **Guard**: `IsDataAvailabilityCheckPassed`
- **Original severity**: CRITICAL
- **Description**: Teku explicitly validates Data Availability (`IsDataAvailabilityCheckPassed`) on the checkpoint anchor state before applying it. Other clients rely solely on state root availability or weak subjectivity verification without a distinct, explicit DA check for the anchor itself.
- **Security note**: [LEAD] Teku's strict DA check on the anchor block ensures that blob data is fully available for the starting state, potentially preventing the node from stalling later due to missing DA data, whereas other clients may delegate this to broader network-layer handling.
- **Drop reason**: Claimed DA validation on anchor state is absent from Teku's production code evidence.
- **Cited evidence**:

### DROP-7: checkpoint_sync / backfill

- **Guard**: `SyncIsStalled`
- **Original severity**: MAJOR
- **Description**: Lighthouse explicitly handles a stalled backfill by aggressively rotating to a new peer (`SelectAlternatePeer`). Other clients do not have an explicit proactive recovery strategy modeled for stalled historical backfills, which can leave them hung in a syncing state.
- **Security note**: [LEAD] Lighthouse's robust peer rotation during a stalled backfill prevents sync lockups. In other clients, attackers could intentionally stall the backfill by feeding historical data extremely slowly, exploiting the lack of timeouts/peer rotation to leave the node indefinitely degraded.
- **Drop reason**: Evidence is only partial and lacks the core mechanism (aggressive peer rotation) that forms the basis of the finding.
- **Cited evidence**:

### DROP-8: checkpoint_sync / verify_ws

- **Guard**: `BlockIsFromFutureSlot`
- **Original severity**: CRITICAL
- **Description**: Prysm bypasses Weak Subjectivity verification if the checkpoint block is from a future slot (`BlockIsFromFutureSlot`), transitioning directly to `vuln_ws_bypass` and continuing to `forward_sync`. Other clients (Lighthouse, Teku, Lodestar) enforce WS checks strictly before accepting the anchor state.
- **Security note**: [CONSENSUS VULN] An attacker could serve a maliciously crafted Weak Subjectivity checkpoint with a future slot. By bypassing the WS check, Prysm initializes its anchor state from an untrusted source, causing it to sync to an attacker's chain and diverge from the canonical network, resulting in a severe consensus failure.
- **Drop reason**: prysm: no evidence provided
- **Cited evidence**:

### DROP-9: checkpoint_sync / backfill

- **Guard**: `IsHistoricalSyncComplete`
- **Original severity**: CRITICAL
- **Description**: Lodestar defers Weak Subjectivity verification (`validate_ws`) until after the historical backfill process is complete (`backfill` -> `validate_ws`). In contrast, Prysm, Lighthouse, and Teku perform WS verification immediately upon downloading the checkpoint state and before initializing the backfill process.
- **Security note**: [LEAD] Deferring WS verification allows an attacker to feed a massive sequence of invalid historical blocks to the node. The node expends significant CPU, disk I/O, and bandwidth downloading and processing this fake history before finally rejecting the chain at the end of backfill, leading to a massive resource exhaustion DoS.
- **Drop reason**: lodestar: no evidence provided
- **Cited evidence**:

### DROP-10: checkpoint_sync / validate_anchor

- **Guard**: `IsDataAvailabilityCheckPassed`
- **Original severity**: CRITICAL
- **Description**: Teku explicitly validates Data Availability (`IsDataAvailabilityCheckPassed`) on the checkpoint anchor state before applying it. Other clients rely solely on state root availability or weak subjectivity verification without a distinct, explicit DA check for the anchor itself.
- **Security note**: [LEAD] Teku's strict DA check on the anchor block ensures that blob data is fully available for the starting state, potentially preventing the node from stalling later due to missing DA data, whereas other clients may delegate this to broader network-layer handling.
- **Drop reason**: teku: no evidence provided
- **Cited evidence**:

### DROP-11: checkpoint_sync / backfill

- **Guard**: `SyncIsStalled`
- **Original severity**: MAJOR
- **Description**: Lighthouse explicitly handles a stalled backfill by aggressively rotating to a new peer (`SelectAlternatePeer`). Other clients do not have an explicit proactive recovery strategy modeled for stalled historical backfills, which can leave them hung in a syncing state.
- **Security note**: [LEAD] Lighthouse's robust peer rotation during a stalled backfill prevents sync lockups. In other clients, attackers could intentionally stall the backfill by feeding historical data extremely slowly, exploiting the lack of timeouts/peer rotation to leave the node indefinitely degraded.
- **Drop reason**: lighthouse: no evidence provided
- **Cited evidence**:

### DROP-12: attestation_generate / validate_nil_attestation

- **Guard**: `NilDataPointerDereference`
- **Original severity**: CRITICAL
- **Description**: Prysm experiences a panic due to a nil data pointer dereference when validating aggregated attestations with missing or null data, while other clients (Lighthouse, Grandine, Teku, Lodestar) safely reject malformed attestations.
- **Security note**: [CONSENSUS VULN] A remote attacker can craft and broadcast an aggregated attestation with maliciously absent data fields. Processing this message triggers a nil pointer panic in Prysm, resulting in a remote denial of service (crash) that removes the node from consensus participation.
- **Drop reason**: No valid production code evidence was found across any client to substantiate the existence of the vulnerability or the baseline mitigation.
- **Cited evidence**:
  - prysm: `beacon-chain/core/helpers/attestation.go` → `ValidateNilAttestation` L[23, 40]

### DROP-13: attestation_generate / evaluate_pool_insertion

- **Guard**: `AttestationIsTooOld`
- **Original severity**: CRITICAL
- **Description**: Lodestar crashes due to an uncaught exception when evaluating an attestation from an excessively old epoch for pool insertion, whereas other clients gracefully drop or reject outdated attestations without interrupting the node process.
- **Security note**: [CONSENSUS VULN] A malicious peer can spam the network with attestations from very old epochs. Because Lodestar does not properly catch the error thrown when processing these excessively old attestations, it crashes. This acts as a cheap remote DoS vector.
- **Drop reason**: The finding is unverifiable as a vulnerability. Throwing a validation error does not equate to a crash, and no reference clients provided valid evidence of the baseline behavior.
- **Cited evidence**:
  - lodestar: `packages/beacon-node/src/chain/opPools/attestationPool.ts` → `add` L[109, 161]

### DROP-14: block_generate / verify_parent_state

- **Guard**: `ChainHeadIsOptimistic`
- **Original severity**: CRITICAL
- **Description**: Teku explicitly checks if the parent block's execution payload is optimistic (`ChainHeadIsOptimistic`) and safely aborts block generation. Other clients (Prysm, Lighthouse, Grandine, Lodestar) do not explicitly model this safety check at the point of block generation.
- **Security note**: [LEAD] Proposing a block on an optimistic (unverified) chain head can result in the network rejecting the block if the execution state turns out to be invalid. Teku's explicit guard prevents the proposer from wasting a slot on an invalid chain.
- **Drop reason**: Evidence contains out-of-range line numbers and fails to cite valid production code for the alleged logic.
- **Cited evidence**:
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `createBlock` L[384, 386]

### DROP-15: block_generate / sign_full

- **Guard**: `SlotAlreadySigned`
- **Original severity**: CRITICAL
- **Description**: Lodestar explicitly guards block signing with a fast-path `SlotAlreadySigned` check, halting block generation if a block has already been signed for the current slot. Lighthouse and Grandine check `BlockIsNotSlashable`, while Prysm handles this downstream.
- **Security note**: [LEAD] While all clients implement a slashing protection database, an explicit short-circuit guard against double-signing the current slot prevents unnecessary computation and potential edge-case race conditions when handling delayed payloads.
- **Drop reason**: lodestar: no evidence provided

### DROP-16: aggregate / aggregate.gossip_validation

- **Guard**: `StateRootMismatch`
- **Original severity**: CRITICAL
- **Description**: Prysm handles 'StateRootMismatch' by dropping the invalid message but then falls into an 'aggregate.vuln_non_compliant_target_check' terminal state, indicating an exposed vulnerability path in its gossip validation logic. Other clients either discard smoothly or rely on stricter pre-checks.
- **Security note**: [CONSENSUS VULN] An attacker can intentionally craft and broadcast aggregate attestations with mismatched state roots to trigger the 'vuln_non_compliant_target_check' path in Prysm, potentially leading to a node crash, processing halt, or an eclipse-enabling state.
- **Drop reason**: No production-code path implements the alleged vulnerability; Prysm safely handles the mismatched state roots by rejecting the message.
- **Cited evidence**:
  - prysm: `beacon-chain/sync/validate_aggregate_proof.go` → `validateAggregatedAtt` L[149, 241]

### DROP-17: execute_layer_relation / optimistic_syncing

- **Guard**: `OptimisticHeadTooDeep`
- **Original severity**: CRITICAL
- **Description**: Prysm, Lighthouse, and Lodestar check if the optimistic chain has grown too deep without execution validation (`OptimisticHeadTooDeep`) and trigger `FallbackToRangeSync` to recover. Grandine and Teku do not enforce this depth boundary fallback in their payload evaluation workflow.
- **Security note**: Without an optimistic head depth boundary, a malicious peer could feed a long chain of unvalidated blocks during an EL outage. Grandine and Teku may be forced into an irrecoverable optimistic state, exhausting memory or disk by continuously following an invalid chain.
- **Drop reason**: Unverifiable finding: Lack of valid production evidence demonstrating the existence of the alleged feature.

### DROP-18: execute_layer_relation / evaluating_payload_status

- **Guard**: `ExecutionEngineDisconnected`
- **Original severity**: CRITICAL
- **Description**: Lodestar explicitly triggers `StartOptimisticSync` upon detecting an EL disconnection (`ExecutionEngineDisconnected`), whereas Prysm and Teku gracefully mark the engine as offline without immediately forcing optimistic sync mode. Lighthouse and Grandine do not explicitly handle the disconnect in this loop.
- **Security note**: Automatically defaulting to optimistic sync solely based on an EL disconnection could cause the CL to begin attesting to unvalidated blocks inappropriately, making it susceptible to slashing or following invalid chains if the EL crash was induced by a DoS vector.
- **Drop reason**: Unverifiable finding: Evidence for the sole deviating client is invalid and does not show the claimed behavior.
- **Cited evidence**:
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/protoarray/ForkChoiceStrategy.java` → `onExecutionPayloadResult` L[552, 560]

### DROP-19: execute_layer_relation / evaluating_payload_status

- **Guard**: `PayloadStatusIsAccepted`
- **Original severity**: CRITICAL
- **Description**: Upon receiving `PayloadStatusIsAccepted`, Grandine and Prysm immediately trigger `UpdateForkChoiceState`. Conversely, Lighthouse triggers `UpdateSyncStatus`, and Teku simply marks the block as not fully validated without altering fork choice.
- **Security note**: [LEAD] Prematurely updating fork choice on an ACCEPTED status (before the state is fully resolved by the EL) can cause the node to temporarily treat a potentially invalid chain as canonical, exacerbating the impact of short-lived optimistic reorgs.
- **Drop reason**: Unverifiable finding: No valid production code evidence supports the alleged consensus vulnerability in the supposedly deviating clients (Grandine, Prysm).
- **Cited evidence**:
  - lighthouse: `beacon_node/execution_layer/src/engine_api/json_structures.rs` → `from` L[890, 898]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/protoarray/ForkChoiceStrategy.java` → `onExecutionPayloadResult` L[561, 564]

### DROP-20: execute_layer_relation / optimistic_syncing

- **Guard**: `OptimisticHeadTooDeep`
- **Original severity**: CRITICAL
- **Description**: Prysm, Lighthouse, and Lodestar check if the optimistic chain has grown too deep without execution validation (`OptimisticHeadTooDeep`) and trigger `FallbackToRangeSync` to recover. Grandine and Teku do not enforce this depth boundary fallback in their payload evaluation workflow.
- **Security note**: Without an optimistic head depth boundary, a malicious peer could feed a long chain of unvalidated blocks during an EL outage. Grandine and Teku may be forced into an irrecoverable optimistic state, exhausting memory or disk by continuously following an invalid chain.
- **Drop reason**: grandine: no evidence provided; teku: no evidence provided

### DROP-21: execute_layer_relation / evaluating_payload_status

- **Guard**: `ExecutionEngineDisconnected`
- **Original severity**: CRITICAL
- **Description**: Lodestar explicitly triggers `StartOptimisticSync` upon detecting an EL disconnection (`ExecutionEngineDisconnected`), whereas Prysm and Teku gracefully mark the engine as offline without immediately forcing optimistic sync mode. Lighthouse and Grandine do not explicitly handle the disconnect in this loop.
- **Security note**: Automatically defaulting to optimistic sync solely based on an EL disconnection could cause the CL to begin attesting to unvalidated blocks inappropriately, making it susceptible to slashing or following invalid chains if the EL crash was induced by a DoS vector.
- **Drop reason**: lodestar: no evidence provided
- **Cited evidence**:
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/protoarray/ForkChoiceStrategy.java` → `onExecutionPayloadResult` L[552, 560]

### DROP-22: execute_layer_relation / evaluating_payload_status

- **Guard**: `PayloadStatusIsAccepted`
- **Original severity**: MAJOR
- **Description**: Prysm, Lighthouse, Grandine, and Teku explicitly process the `PayloadStatusIsAccepted` response from the execution layer. Lodestar does not contain a transition to handle this specific status, potentially treating it identically to an invalid/failed status.
- **Security note**: [LEAD] The ACCEPTED status indicates the payload is syntactically valid but the block hash has not been fully verified. Failing to gracefully process this response can lead to localized sync stalls or failure to follow the optimistic chain correctly.
- **Drop reason**: lodestar: no evidence provided
- **Cited evidence**:
  - lighthouse: `beacon_node/execution_layer/src/engine_api/json_structures.rs` → `from` L[890, 898]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/protoarray/ForkChoiceStrategy.java` → `onExecutionPayloadResult` L[561, 564]

### DROP-23: execute_layer_relation / evaluating_payload_status

- **Guard**: `PayloadStatusIsAccepted`
- **Original severity**: CRITICAL
- **Description**: Upon receiving `PayloadStatusIsAccepted`, Grandine and Prysm immediately trigger `UpdateForkChoiceState`. Conversely, Lighthouse triggers `UpdateSyncStatus`, and Teku simply marks the block as not fully validated without altering fork choice.
- **Security note**: [LEAD] Prematurely updating fork choice on an ACCEPTED status (before the state is fully resolved by the EL) can cause the node to temporarily treat a potentially invalid chain as canonical, exacerbating the impact of short-lived optimistic reorgs.
- **Drop reason**: grandine: no evidence provided; prysm: no evidence provided
- **Cited evidence**:
  - lighthouse: `beacon_node/execution_layer/src/engine_api/json_structures.rs` → `from` L[890, 898]
  - teku: `storage/src/main/java/tech/pegasys/teku/storage/protoarray/ForkChoiceStrategy.java` → `onExecutionPayloadResult` L[561, 564]
