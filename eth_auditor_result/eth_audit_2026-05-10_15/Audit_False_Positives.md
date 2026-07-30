# EthAuditor — False Positives, Reclassified & Dropped Diffs

**Generated at**: 2026-05-10T15:38:05.010346+00:00

This file contains B-class diffs excluded from the main report:

- **Rejected** — production code shows the alleged divergence does not exist.
- **Reclassified** — moved to A-class (vocabulary/naming).
- **Dropped (evidence gate)** — evidence cited test/mock code, a non-existent file, or an out-of-range line range; or `[CONSENSUS VULN]` claim lacked any production-code path.

## Rejected Diffs (3)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: regular_sync / pool_sync_signature

- **Guard**: `SyncCommitteeMessageIsDuplicate`
- **Original Severity**: MAJOR
- **Description**: Lighthouse explicitly drops duplicate sync committee messages (`DropGossipMessage`) when `SyncCommitteeMessageIsDuplicate` is true. Prysm, Grandine, Teku, and Lodestar do not explicitly deduplicate these messages at this stage of the sync workflow.
- **Rejection Reason**: Production evidence from Grandine confirms it explicitly deduplicates sync committee messages (`handle_external_message` checking `pool.sync_committee_message_exists`), proving the claim that Grandine lacks this feature is a false positive.

### FP-2: block_generate / evaluate_bid

- **Guard**: `BuilderBidMeetsProfitThreshold`
- **Original Severity**: MAJOR
- **Description**: Lodestar explicitly evaluates a builder profit threshold (`BuilderBidMeetsProfitThreshold`) before submitting a blinded block, falling back to a local payload if the builder bid is not profitable enough. Other clients in this model automatically select the builder bid if valid, potentially missing out on higher MEV from local execution.
- **Rejection Reason**: Evidence shows that other clients (e.g., Teku, Prysm) do not automatically select builder bids blindly; they also implement comparison limits or boost factors to evaluate bid profitability against local execution.

### FP-3: aggregate / aggregate.initial

- **Guard**: `SyncCommitteeMessageIsDuplicate`
- **Original Severity**: CRITICAL
- **Description**: Grandine processes sync committee operations (`ProduceSyncCommitteeContribution`) inside the attestation aggregation workflow, whereas all other clients separate general attestation aggregation from sync committee pooling.
- **Rejection Reason**: Code evidence shows that Grandine maintains a dedicated `sync_committee_agg_pool`, directly contradicting the claim that it erroneously mixes sync committee operations with general attestation aggregation.

## Dropped by Evidence Gate (11)

These findings were silently removed by the deterministic evidence gate. The cited code is in test / mock / generator paths, references a non-existent file, has an out-of-range line number, or is a `[CONSENSUS VULN]` claim with no supporting production-code path.

### DROP-1: regular_sync / validate_voluntary_exit

- **Guard**: `ValidatorIsActive`
- **Original severity**: MAJOR
- **Description**: Grandine processes voluntary exits and pending withdrawals (`ProcessVoluntaryExit`) directly within the `regular_sync` workflow. Prysm, Lighthouse, Teku, and Lodestar isolate operation processing from the core sync loop, handling them during dedicated block execution or gossip validation.
- **Security note**: [LEAD] Processing operations like voluntary exits during the main sync loop could lead to mempool pollution or CPU exhaustion if unverified future operations are spammed by a malicious peer.
- **Drop reason**: The cited evidence for the deviating client has an invalid line range and does not support the claimed logic divergence.
- **Cited evidence**:
  - grandine: `transition_functions/src/unphased/block_processing.rs` → `validate_voluntary_exit_with_verifier` L[622, 681]

### DROP-2: checkpoint_sync / init

- **Guard**: `CheckpointSourceUnreachable`
- **Original severity**: MAJOR
- **Description**: Lighthouse explicitly falls back to range sync when the checkpoint source is unreachable (using FallbackToRangeSync), whereas Prysm simply transitions to a failed state and halts. Other clients do not define an automatic fallback to range sync.
- **Security note**: [LEAD] Network resilience asymmetry. Lighthouse ensures continued sync, but an attacker could force Lighthouse into a slower, less secure range sync mode by deliberately blocking or degrading checkpoint sync requests.
- **Drop reason**: No relevant production code evidence demonstrates the claimed fallback to range sync logic in the deviating client (Lighthouse). Unverifiable finding.
- **Cited evidence**:
  - prysm: `beacon-chain/sync/checkpoint/api.go` → `Initialize` L[53, 56]

### DROP-3: attestation_generate / validate_aggregated

- **Guard**: `ExecutionPayloadIsMissing`
- **Original severity**: CRITICAL
- **Description**: Prysm lacks safe nil-handling when validating aggregated attestations with missing attestation data, resolving to a fatal HaltNodeOnCriticalError. Lighthouse, Grandine, Teku, and Lodestar gracefully reject or ignore attestations with missing data without crashing.
- **Security note**: [CONSENSUS VULN] A remote adversary can broadcast specifically malformed aggregated attestations (missing internal data pointers) on the gossip network. This bypasses initial lightweight checks but triggers a nil-pointer dereference in Prysm's deep validation, crashing the node and potentially causing wide-scale DoS and consensus failure.
- **Drop reason**: No valid production code evidence was provided to support this consensus vulnerability claim.

### DROP-4: attestation_generate / pool_attestation

- **Guard**: `AttestationIsDuplicate`
- **Original severity**: CRITICAL
- **Description**: Teku exhibits a critical race condition when concurrently processing equivalent/duplicate attestations before pooling, leading to an uncaught state corruption and a node crash. Other clients safely deduplicate with thread-safe data structures.
- **Security note**: [CONSENSUS VULN] An attacker controlling a network peer could spam duplicate unaggregated attestations matching the local node's slot and committee. The race condition during equivalency validation crashes the Teku process.
- **Drop reason**: Dropped due to the absence of production code evidence implementing the claimed vulnerable race condition path in Teku.
- **Cited evidence**:
  - prysm: `beacon-chain/operations/attestations/kv/aggregated.go` → `SaveAggregatedAttestation` L[133, 136]
  - lodestar: `packages/beacon-node/src/chain/seenCache/seenAttestationData.ts` → `add` L[80, 105]

### DROP-5: attestation_generate / check_slashing

- **Guard**: `AttestationIsNotSlashable`
- **Original severity**: CRITICAL
- **Description**: Lodestar checks if an attestation is slashable and immediately signs and broadcasts it, but omits a synchronous `UpdateSlashingProtectionDb` action. Lighthouse, Teku, and Grandine strictly persist to the slashing DB before network broadcast.
- **Security note**: If Lodestar crashes right after broadcasting an attestation but before an asynchronous DB flush, it risks double-signing upon reboot. An attacker could intentionally induce a local OOM or crash to force a slashing.
- **Drop reason**: The claim is unsupported by any valid production-code evidence for the deviating client.
- **Cited evidence**:
  - lighthouse: `validator_client/lighthouse_validator_store/src/lib.rs` → `sign_attestation` L[766, 770]
  - grandine: `fork_choice_control/src/controller.rs` → `on_api_singular_attestation_batch` L[439, 443]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/loader/SlashingProtectionLogger.java` → `createOutdatedSigningRecordClassifier` L[153, 164]

### DROP-6: block_generate / sign_block

- **Guard**: `BlockIsNotSlashable`
- **Original severity**: CRITICAL
- **Description**: Grandine explicitly updates the slashing protection database (`UpdateSlashingProtectionDb`) atomically after signing the block to prevent double-proposing. Other clients do not explicitly model this immediate persistence step during the sign transition, which is critical for crash recovery.
- **Security note**: [LEAD] Immediate persistence of slashing protection data is crucial. If a client defers writing to the slashing DB after signing and crashes, it risks equivocating upon rapid restart.
- **Drop reason**: Lack of valid production code evidence supporting the atomic slashing DB write claim for Grandine.
- **Cited evidence**:
  - grandine: `slasher/src/blocks.rs` → `build_block_record_key` L[29, 34]
  - lodestar: `packages/state-transition/src/block/processBlockHeader.ts` → `processBlockHeader` L[13, 54]

### DROP-7: block_generate / broadcast

- **Guard**: `HasSufficientPeers`
- **Original severity**: MAJOR
- **Description**: Lodestar checks for `HasSufficientPeers` before publishing blob sidecars to the network. If the threshold is not met, blobs might be delayed or withheld. In contrast, Grandine checks `IsClockInSync`, and others unconditionally broadcast.
- **Security note**: [LEAD] Validating peer counts before broadcasting large objects like blobs may optimize bandwidth and prevent isolation, but could also cause blobs to be dropped locally if the peer threshold is too high, leading to orphaned blocks due to missing data.
- **Drop reason**: Lack of valid production code evidence demonstrating the specific broadcasting guard logic for either client.

### DROP-8: block_generate / evaluate_bid

- **Guard**: `BuilderBidMeetsProfitThreshold`
- **Original severity**: MAJOR
- **Description**: Lodestar explicitly evaluates a builder profit threshold (`BuilderBidMeetsProfitThreshold`) before submitting a blinded block, falling back to a local payload if the builder bid is not profitable enough. Other clients in this model automatically select the builder bid if valid, potentially missing out on higher MEV from local execution.
- **Security note**: [LEAD] Implementing a profit threshold protects validators from low-value builder bids and potential censorship vectors by ensuring they only outsource block production when economically advantageous.
- **Drop reason**: lodestar: no evidence provided

### DROP-9: aggregate / aggregate.validate_aggregate

- **Guard**: `TargetRootInconsistentWithHead`
- **Original severity**: CRITICAL
- **Description**: Prysm performs a non-spec validation check against aggregate attestations where it drops the message if the target root is inconsistent with the node's current head. Other clients (Lighthouse, Teku, Lodestar, Grandine) do not enforce this requirement, as it violates the P2P specification for `aggregate_and_proof` validation.
- **Security note**: [CONSENSUS VULN] By dropping spec-valid aggregate attestations due to a localized head inconsistency, Prysm nodes may fail to forward critical network aggregates, leading to reduced attestation inclusion rates and degraded network performance during periods of elevated fork choice volatility.
- **Drop reason**: No production-code path implements the alleged vulnerability, rendering the finding unverifiable.
- **Cited evidence**:

### DROP-10: aggregate / aggregate.initial

- **Guard**: `SyncCommitteeMessageIsDuplicate`
- **Original severity**: CRITICAL
- **Description**: Grandine processes sync committee operations (`ProduceSyncCommitteeContribution`) inside the attestation aggregation workflow, whereas all other clients separate general attestation aggregation from sync committee pooling.
- **Security note**: [LEAD] Mixing sync committee contributions with standard attestation aggregation can lead to edge-case bugs and incorrect metric tracking, though it may not be directly exploitable for consensus failure.
- **Drop reason**: grandine: no evidence provided
- **Cited evidence**:

### DROP-11: execute_layer_relation / optimistic_sync

- **Guard**: `OptimisticHeadTooDeep`
- **Original severity**: CRITICAL
- **Description**: During optimistic sync, Prysm and Lighthouse enforce a maximum depth for the optimistic head (OptimisticHeadTooDeep) and trigger a circuit breaker. Grandine, Teku, and Lodestar lack this depth check in their execution layer relation workflows, potentially allowing unbounded optimistic sync.
- **Security note**: Without a limit on optimistic sync depth, a malicious peer could feed a long chain of unverified blocks, exhausting CL memory or massively delaying finality when the chain is eventually invalidated.
- **Drop reason**: Unverifiable finding. No valid production evidence demonstrates the alleged maximum depth constraint for optimistic sync in the reference clients.
- **Cited evidence**:
  - prysm: `beacon-chain/execution/engine_client.go` → `NewPayload` L[142, 202]
