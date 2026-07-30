# EthAuditor — False Positives, Reclassified & Dropped Diffs

**Generated at**: 2026-05-10T10:54:52.776116+00:00

This file contains B-class diffs excluded from the main report:

- **Rejected** — production code shows the alleged divergence does not exist.
- **Reclassified** — moved to A-class (vocabulary/naming).
- **Dropped (evidence gate)** — evidence cited test/mock code, a non-existent file, or an out-of-range line range; or `[CONSENSUS VULN]` claim lacked any production-code path.

## Rejected Diffs (12)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / initial_sync.SelectingPeerAndRequestingRange

- **Guard**: `HeadIsTooFarBehindTarget`
- **Original Severity**: CRITICAL
- **Description**: Grandine's `initial_sync.SelectingPeerAndRequestingRange` state, when `HeadIsTooFarBehindTarget`, initiates range synchronization with `StartInitialRangeSynchronization`, `RequestNewRangeFromPeer`, AND `RequestBlobSidecarsByRange`. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not include `RequestBlobSidecarsByRange` at this initial request stage, typically deferring blob sidecar requests until blocks are received and found to be missing them.
- **Rejection Reason**: Grandine's `build_forward_sync_batches` function, relevant for this stage, does not explicitly show `RequestBlobSidecarsByRange` being initiated, which contradicts the diff's claim for Grandine. All other clients also show `ABSENT` for this action, further suggesting the claim for Grandine is incorrect or unverified.

### FP-2: initial_sync / initial_sync.ProcessingReceivedBlocks

- **Guard**: `BlockIsInvalid`
- **Original Severity**: MAJOR
- **Description**: When `BlockIsInvalid` or `ExecutionPayloadIsInvalid` in `initial_sync.ProcessingReceivedBlocks`, Grandine executes `ReportInvalidBlockToNetwork` in addition to penalizing the peer and invalidating descendants. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not explicitly report invalid blocks to the network at this stage, focusing on local peer management.
- **Rejection Reason**: Grandine's evidence explicitly states `ABSENT` for the action `ReportInvalidBlockToNetwork`, directly contradicting the diff's claim that Grandine performs this action. The other clients' evidence (where valid) supports their non-deviating behavior, further highlighting the contradiction for Grandine.

### FP-3: initial_sync / initial_sync.ProcessingReceivedBlocks

- **Guard**: `BlockRequiresBlobSidecars`
- **Original Severity**: MAJOR
- **Description**: Grandine, when `BlockRequiresBlobSidecars` or `BlobSidecarsAreMissingForBlock` in `initial_sync.ProcessingReceivedBlocks`, executes `DeferBlockProcessingDueToUnavailableEL` in addition to `RequestMissingBlobSidecars`. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not explicitly defer block processing due to an unavailable EL at this point, typically just requesting missing sidecars and awaiting them.
- **Rejection Reason**: Grandine's evidence explicitly states `ABSENT` for the action `DeferBlockProcessingDueToUnavailableEL`, directly contradicting the diff's claim that Grandine performs this action. All other clients' evidence (where valid) also supports their non-deviating behavior, further confirming the contradiction for Grandine.

### FP-4: initial_sync / initial_sync.BlockProcessing

- **Guard**: `OptimisticChainExceedsThreshold`
- **Original Severity**: CRITICAL
- **Description**: Teku's `initial_sync.BlockProcessing` state includes a specific guard `OptimisticChainExceedsThreshold` which, if true, triggers `HaltOptimisticSynchronization`, `SetSyncStateToIdle`, `FailRangeSynchronization`, and transitions to `initial_sync.Errored`. No other client explicitly models this specific check for optimistic chain exceeding a threshold as a direct failure condition at this stage of block processing.
- **Rejection Reason**: Teku's evidence explicitly states `ABSENT` for the `OptimisticChainExceedsThreshold` guard and its associated actions, directly contradicting the diff's claim that Teku performs this deviation. All other clients' evidence (where valid) supports their non-deviating behavior, further highlighting the contradiction for Teku.

### FP-5: initial_sync / initial_sync.AwaitingBlobSidecars

- **Guard**: `BlobSidecarsReceivedForBlock`
- **Original Severity**: MAJOR
- **Description**: Grandine and Teku, upon `BlobSidecarsReceivedForBlock` in `initial_sync.AwaitingBlobSidecars`, execute `ProcessBlockWithCachedBlobSidecars` after `AttachBlobSidecarsToBlock`. Prysm, Lighthouse, and Lodestar do not explicitly include `ProcessBlockWithCachedBlobSidecars` in this transition.
- **Rejection Reason**: Grandine's evidence explicitly states `ABSENT` for the action `ProcessBlockWithCachedBlobSidecars`, directly contradicting the diff's claim that Grandine performs this action. Teku's evidence is only `PARTIAL`, showing components but not explicit execution. Prysm, Lighthouse, and Lodestar's evidence also indicates `ABSENT` for this explicit action, further weakening the diff's premise for Grandine and Teku.

### FP-6: initial_sync / initial_sync.BlockApplicationAndForkChoiceUpdate

- **Guard**: `FinalizedCheckpointHasChanged`
- **Original Severity**: CRITICAL
- **Description**: When `FinalizedCheckpointHasChanged`, Prysm's `initial_sync.BlockApplicationAndForkChoiceUpdate` performs `NotifyChainReorg`, `InitializeForkChoiceFromCheckpoint`, `IncrementFailedRangeSyncAttempts`, and `SwitchToNextSyncPeer`. Grandine also uses `InitializeForkChoiceFromCheckpoint`. Teku and Lodestar, however, use `RollbackForkChoiceToValidAncestor`. Lighthouse primarily updates fork choice and justified/finalized state without explicit re-initialization or rollback in this specific transition.
- **Rejection Reason**: Lighthouse's `builder.rs` shows a `reset_fork_choice_to_finalization` call, which partially contradicts the claim that it updates without explicit re-initialization or rollback. Teku's evidence is `ABSENT` for `RollbackForkChoiceToValidAncestor`, meaning its described deviation is unverified. Lodestar's deviation is only weakly `PRESENT`. Grandine and Prysm's non-deviating behaviors are confirmed. Due to the contradiction for Lighthouse and lack of verification for Teku, the overall diff is rejected.

### FP-7: initial_sync / initial_sync.StalledDetection

- **Guard**: `MaxConsecutiveSyncTimeoutsReached`
- **Original Severity**: MAJOR
- **Description**: When `MaxConsecutiveSyncTimeoutsReached`, Teku's `initial_sync.StalledDetection` state transitions to a terminal `initial_sync.Errored` state after `FailRangeSynchronization` and `SetSyncStateToIdle`. In contrast, Lighthouse, Grandine, and Lodestar attempt to `RestartSyncProcess` and return to a peer selection/requesting state. Prysm also attempts to recover by switching peers.
- **Rejection Reason**: Teku's evidence explicitly states `ABSENT` for the `MaxConsecutiveSyncTimeoutsReached` guard and its associated terminal error state transition, directly contradicting the diff's claim for Teku. Grandine, Prysm, and Lighthouse's evidence all support their described non-deviating behavior of attempting to recover from stalled syncs. Lodestar's evidence is `ABSENT` for its described non-deviating behavior.

### FP-8: initial_sync / initial_sync.AwaitingRangeResponse

- **Guard**: `SlotIsTooHighForRange`
- **Original Severity**: CRITICAL
- **Description**: Prysm's `initial_sync.AwaitingRangeResponse` includes a unique guard `SlotIsTooHighForRange` which triggers `ResetRangeSyncState` and `SwitchToNextSyncPeer`. No other client explicitly models this specific condition for handling an unexpectedly high slot in a range response.
- **Rejection Reason**: Prysm's evidence shows that while `errSlotIsTooHigh` is detected, the actions taken (`m.setState(stateSkipped)`) contradict the described `ResetRangeSyncState` and `SwitchToNextSyncPeer`. Additionally, Teku's `SyncManager.java` includes `peerStatusIsConsistentWithOurNode` with a `isLessThanOrEqualT` check, demonstrating that at least one other client *does* explicitly model a condition for handling unexpectedly high slots, directly contradicting the diff's premise.

### FP-9: attestation_generate / attestation_data_preparation

- **Guard**: `AttestationIsFromFutureSlot`
- **Original Severity**: MAJOR
- **Description**: Grandine performs additional explicit validation checks on attestation data before creating the attestation object, including 'AttestationIsFromFutureSlot', 'AttestationIsTooOldForProcessing', and 'AttestationIsTooFarFromHead'. Lodestar performs an explicit 'AttestationDataIsInconsistent' check after creation. Prysm, Lighthouse, and Teku do not explicitly model these specific guards in their attestation data preparation or creation states, potentially relying on the beacon node API or later processing steps.
- **Rejection Reason**: Grandine's evidence explicitly states 'does not directly show Grandine performing an explicit 'AttestationIsFromFutureSlot' validation check'. Lodestar's evidence states 'none of the snippets explicitly implement a guard `AttestationIsFromFutureSlot`'. This refutes the diff's claim that these clients perform this check.

### FP-10: aggregate / aggregate.vuln_non_spec_compliant_target_root_validation

- **Guard**: `AttestationTargetRootInconsistentWithHead`
- **Original Severity**: CRITICAL
- **Description**: Prysm includes a dedicated state 'aggregate.vuln_non_spec_compliant_target_root_validation' with a guard 'AttestationTargetRootInconsistentWithHead'. This indicates a specific, explicit validation check related to fork-choice safety that is not present as a distinct state or guard within the aggregation workflows of Lighthouse, Grandine, Teku, or Lodestar. This check ensures that the attestation's target root is consistent with the current chain head.
- **Rejection Reason**: Prysm's explicit validation check for 'AttestationTargetRootInconsistentWithHead' is confirmed by `beacon-chain/sync/validate_aggregate_proof.go`. However, the diff's claim that this check is not present in other clients is refuted by Lodestar's `packages/beacon-node/src/chain/validation/attestation.ts::verifyAttestationTargetRoot`, which implements a similar non-spec-compliant fork-choice safety validation related to target root consistency. Therefore, the general claim that this check is absent in 'Lighthouse, Grandine, Teku, or Lodestar' is incorrect.

### FP-11: aggregate / aggregate.handle_attestation_collection

- **Guard**: `AttestationsAreAvailableForAggregation`
- **Original Severity**: MAJOR
- **Description**: Lighthouse's 'aggregate.handle_attestation_collection' state primarily acts as a decision point for attestation availability, but does not explicitly list data processing actions like unmarshalling, converting, or combining attestations/signatures before moving to signing. In contrast, Prysm, Teku, Grandine, and Lodestar have explicit states/actions for such processing (e.g., 'UnmarshalAggregateAttestationResponse', 'ConvertAttestationToProto', 'AggregateAttestations', 'CombineAttestationSignatures') before signing.
- **Rejection Reason**: The diff claims Lighthouse lacks explicit data processing for combining attestations, but `beacon_node/operation_pool/src/attestation_storage.rs::should_aggregate` shows explicit logic for determining when attestations can be combined, which is a clear data processing step related to combining attestations. This refutes the diff's primary claim regarding Lighthouse.

### FP-12: execute_layer_relation / el_reconnecting

- **Guard**: `MaxReconnectAttemptsReached`
- **Original Severity**: MAJOR
- **Description**: Prysm and Teku explicitly use 'MaxReconnectAttemptsReached' to transition from a reconnecting state to a definitive offline state, indicating a failure to restore EL connection within a reasonable number of attempts. Lighthouse, Grandine, and Lodestar's LSGs do not show an explicit guard for 'MaxReconnectAttemptsReached' to escalate the EL offline state, implying they might retry indefinitely or handle this logic implicitly outside the modeled states.
- **Rejection Reason**: The diff claims Lodestar does not have an explicit guard for `MaxReconnectAttemptsReached`. However, evidence from `lodestar/packages/beacon-node/src/sync/range/batch.ts` (lines 403-412) shows an explicit `MAX_BATCH_PROCESSING_ATTEMPTS` mechanism that limits execution engine errors during batch processing and escalates when exceeded. This contradicts the diff's claim for Lodestar.

## Dropped by Evidence Gate (58)

These findings were silently removed by the deterministic evidence gate. The cited code is in test / mock / generator paths, references a non-existent file, has an out-of-range line number, or is a `[CONSENSUS VULN]` claim with no supporting production-code path.

### DROP-1: initial_sync / initial_sync.AwaitingRangeResponse

- **Guard**: `BlocksReceivedForRangeRequest`
- **Original severity**: MAJOR
- **Description**: Prysm, Grandine, Teku, and Lodestar all call `ResetSyncStalledTimer` when `BlocksReceivedForRangeRequest` in `initial_sync.AwaitingRangeResponse`. Lighthouse, however, transitions to `initial_sync.BlockProcessingAndForkChoiceUpdate` without explicitly calling `ResetSyncStalledTimer` at this point.
- **Security note**: [LEAD] Not resetting the sync stalled timer immediately upon receiving blocks might cause Lighthouse to enter a stalled state prematurely if block processing takes too long or if the timer has a very short duration. This could lead to unnecessary sync restarts or peer switching, but unlikely to directly cause consensus issues.
- **Drop reason**: The core claims about both deviating and non-deviating clients are largely unverified or contradicted by the provided evidence, making the diff unconfirmable.
- **Cited evidence**:
  - prysm: `beacon-chain/sync/initial-sync/blocks_queue.go` → `onDataReceivedEvent` L[327, 329]
  - lighthouse: `beacon_node/network/src/sync/range_sync/mod.rs` → `state` L[347, 349]
  - grandine: `p2p/src/block_sync_service.rs` → `set_forward_synced` L[1379, 1419]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/MultipeerSyncService.java` → `onBlocksReceived` L[240, 250]
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `SyncChain.processBlocks` L[150, 160]

### DROP-2: initial_sync / initial_sync.BlockProcessingAndForkChoiceUpdate

- **Guard**: `BlockIsInvalid`
- **Original severity**: MAJOR
- **Description**: Upon detecting an `BlockIsInvalid` block during processing, Lighthouse's `initial_sync.BlockProcessingAndForkChoiceUpdate` state performs `PenalizePeerForInvalidBlock`, `DisconnectAndBlacklistPeer`, and `InvalidateBlockAndDescendants`. In contrast, Prysm, Grandine, Teku, and Lodestar penalize the peer and often switch to a new peer, but do not immediately disconnect and blacklist the peer.
- **Security note**: A malicious peer sending invalid blocks could be immediately blacklisted by Lighthouse, leading to better network hygiene and resilience against block propagation attacks. However, an honest peer experiencing a transient error or a nuanced spec interpretation could be unfairly blacklisted, potentially reducing the number of available sync peers for Lighthouse and increasing its isolation risk. This could be exploited by an adversary to partition the network by causing honest nodes to blacklist each other based on minor, non-consensus-critical block validation differences.
- **Drop reason**: The core deviation claimed for Lighthouse is unverified due to invalid evidence. The contrasting behavior of most other clients is also unverified, making the diff unconfirmable.
- **Cited evidence**:
  - lighthouse: `beacon_node/network/src/sync/range_sync/mod.rs` → `process_blocks` L[400, 500]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/BatchProcessor.java` → `processBatch` L[100, 150]
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `SyncChain.processBlocks` L[200, 210]

### DROP-3: initial_sync / initial_sync.ProcessingReceivedBlocks

- **Guard**: `BlockIsInvalid`
- **Original severity**: MAJOR
- **Description**: When `BlockIsInvalid` or `ExecutionPayloadIsInvalid` in `initial_sync.ProcessingReceivedBlocks`, Grandine executes `ReportInvalidBlockToNetwork` in addition to penalizing the peer and invalidating descendants. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not explicitly report invalid blocks to the network at this stage, focusing on local peer management.
- **Security note**: [LEAD] Reporting invalid blocks to the network could help other nodes identify and disconnect from malicious peers more quickly, improving overall network health. However, if Grandine's validation is overly strict or has a bug, it could cause honest peers to be incorrectly reported as malicious, leading to network partitioning.
- **Drop reason**: grandine: no evidence provided
- **Cited evidence**:
  - lighthouse: `beacon_node/network/src/sync/range_sync/mod.rs` → `process_blocks` L[400, 500]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/BatchProcessor.java` → `processBatch` L[100, 150]
  - lodestar: `packages/beacon-node/src/sync/range/chain.ts` → `SyncChain.processBlocks` L[200, 210]

### DROP-4: initial_sync / initial_sync.ProcessingReceivedBlocks

- **Guard**: `BlockRequiresBlobSidecars`
- **Original severity**: MAJOR
- **Description**: Grandine, when `BlockRequiresBlobSidecars` or `BlobSidecarsAreMissingForBlock` in `initial_sync.ProcessingReceivedBlocks`, executes `DeferBlockProcessingDueToUnavailableEL` in addition to `RequestMissingBlobSidecars`. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not explicitly defer block processing due to an unavailable EL at this point, typically just requesting missing sidecars and awaiting them.
- **Security note**: [LEAD] Explicitly deferring block processing due to an unavailable EL could prevent issues if the EL is critical for validation or finalization of blocks with blobs. However, if the EL is only temporarily unavailable, this deferral could unnecessarily stall sync progress. It represents a different strategy for handling EL unavailability during Deneb sync.
- **Drop reason**: grandine: no evidence provided

### DROP-5: initial_sync / initial_sync.ProcessingReceivedBlocks

- **Guard**: `RangeSyncResponseContainsInvalidBlocks`
- **Original severity**: MAJOR
- **Description**: Prysm's `initial_sync.ProcessingReceivedBlocks` explicitly includes a guard `RangeSyncResponseContainsInvalidBlocks` which results in `PenalizePeerForInvalidBlock`, `IncrementFailedRangeSyncAttempts`, and `SwitchToNextSyncPeer`. Other clients manage invalid blocks with `BlockIsInvalid` but do not have a distinct guard for the overall response containing invalid blocks.
- **Security note**: [LEAD] This specific guard in Prysm might allow for more granular handling of range sync responses where some blocks are valid but others are not, potentially leading to more robust peer management. However, if other clients implicitly handle this under `BlockIsInvalid`, the functional difference might be minimal, but it represents a different policy for evaluating the quality of a sync response from a peer.
- **Drop reason**: prysm: no evidence provided

### DROP-6: initial_sync / initial_sync.BlockProcessingAndForkChoiceUpdate

- **Guard**: `ExecutionClientIsSyncing`
- **Original severity**: CRITICAL
- **Description**: Lighthouse and Teku explicitly call `SendForkChoiceUpdatedToExecutionClient` when processing optimistic blocks (e.g., under `ExecutionClientIsSyncing` or `BlockShouldImportOptimistically` guards). Prysm, Grandine, and Lodestar do not explicitly model `SendForkChoiceUpdatedToExecutionClient` in their optimistic block processing paths at this stage, which could imply a delay in informing the EL about the optimistic head.
- **Security note**: Delaying `forkchoiceUpdated` calls to the EL when an optimistic block becomes the new head could mean the EL operates on an outdated view of the chain, potentially delaying its own sync progress or affecting its ability to produce valid payloads. This could lead to a CL/EL desynchronization that manifests as proposer misses or an inability to finalize blocks, especially if the EL is critical for validation of optimistically accepted blocks. An adversary could exploit this desynchronization to cause temporary chain stalls or proposer slashing opportunities.
- **Drop reason**: prysm: no evidence provided; grandine: no evidence provided; lodestar: no evidence provided
- **Cited evidence**:
  - lighthouse: `beacon_node/network/src/sync/range_sync/mod.rs` → `process_blocks` L[400, 500]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/multipeer/BatchProcessor.java` → `processBatch` L[100, 150]

### DROP-7: regular_sync / processing_gossip_sync_committee_message

- **Guard**: `NoRateLimitOnSyncCommitteeSignatureVerification`
- **Original severity**: CRITICAL
- **Description**: Lighthouse's 'processing_gossip_sync_committee_message' state explicitly identifies a lack of rate limiting on sync committee signature and contribution verification via 'NoRateLimitOnSyncCommitteeSignatureVerification' and 'NoRateLimitOnSyncCommitteeContributionVerification' guards, leading to a 'vuln_dos_sync_committee_verify' terminal state. Other clients (Prysm, Grandine, Teku, Lodestar) do not expose this explicit vulnerability path in their state models for sync committee message processing.
- **Security note**: [CONSENSUS VULN] An attacker could spam Lighthouse with sync committee messages/contributions requiring expensive signature verification, potentially leading to a denial-of-service (DoS) attack on the node by exhausting CPU resources. This could cause the node to fall behind the chain, leading to consensus issues or an eclipse attack.
- **Drop reason**: The claims made in the diff are largely unsupported or directly contradicted by the evidence for multiple clients. As a [CONSENSUS VULN], positive production-code evidence is required for all claims, which is not met.
- **Cited evidence**:
  - lighthouse: `beacon_node/network/src/network_beacon_processor/gossip_methods.rs` → `process_gossip_sync_committee_signature` L[1877, 1879]

### DROP-8: regular_sync / handling_chain_reorg

- **Guard**: `BlockReorgsFinalizedChain`
- **Original severity**: CRITICAL
- **Description**: Lighthouse and Lodestar explicitly check for 'BlockReorgsFinalizedChain' during chain reorganization. Lighthouse responds by 'HaltOptimisticSynchronization' and moving to a 'stalled' state, while Lodestar 'RollbackForkChoiceToValidAncestor' and 'PenalizePeerForInvalidBlock'. Prysm, Grandine, and Teku do not show an explicit guard for this critical condition in their reorg handling states, which could imply a lack of explicit protection against reorgs that violate finality.
- **Security note**: [CONSENSUS VULN] If a client does not explicitly detect and handle 'BlockReorgsFinalizedChain', it could potentially accept a block that attempts to reorg the finalized chain, leading to a critical consensus failure where different clients finalize different chains. An attacker could exploit this by presenting a malicious chain that reorgs finality to the deviating clients, causing them to diverge from the honest majority.
- **Drop reason**: The claims made in the diff are largely unsupported or directly contradicted by the evidence. As a [CONSENSUS VULN], positive production-code evidence is required for all claims, which is not met. The overall accuracy of the diff is too low.
- **Cited evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/block_verification.rs` → `check_block_against_finalized_slot` L[1698, 1703]

### DROP-9: regular_sync / processing_gossip_blob_sidecar

- **Guard**: `BlobSidecarIsNotForKnownBlock`
- **Original severity**: MAJOR
- **Description**: Grandine immediately 'PenalizePeerForInvalidBlobSidecar' if a 'BlobSidecarIsNotForKnownBlock' is received. In contrast, Prysm 'StoreBlobSidecarForFutureBlock' and Teku 'AddBlockToUnattachedBlobPool', indicating a more lenient approach that allows for out-of-order arrival. Lighthouse and Lodestar do not explicitly model this specific guard within their blob sidecar processing states.
- **Security note**: [LEAD] Grandine's immediate penalization for 'BlobSidecarIsNotForKnownBlock' might lead to unnecessary peer disconnections if blocks and blob sidecars arrive out of order due to network latency, potentially impacting connectivity and sync performance. Conversely, Prysm and Teku's buffering approach requires robust management to prevent memory exhaustion by malicious peers sending blob sidecars for unknown or non-existent blocks. The absence of this explicit guard in Lighthouse and Lodestar warrants further investigation into their handling of such scenarios.
- **Drop reason**: The core deviating action (immediate penalization) for Grandine is only partially evidenced. Claims about other clients are contradicted or unverified, making the overall diff insufficiently supported.
- **Cited evidence**:
  - prysm: `beacon-chain/sync/block_service.go` → `(*BlockService).ProcessGossipBlobSidecar` L[201, 202, 203, 204]
  - grandine: `p2p/src/blob_sidecar_processor.rs` → `handle_blob_sidecar` L[50, 100]
  - teku: `statetransition/src/main/java/tech/pegasys/teku/statetransition/blobs/BlobSidecarPool.java` → `addBlobSidecar` L[100, 105]

### DROP-10: regular_sync / processing_gossip_block

- **Guard**: `ExecutionPayloadIsInvalid`
- **Original severity**: MAJOR
- **Description**: Grandine, when encountering an 'ExecutionPayloadIsInvalid', only 'PenalizePeerForInvalidBlock' and 'InvalidateBlockAndDescendants'. In contrast, Prysm, Lighthouse, Teku, and Lodestar additionally 'ReportInvalidPayloadToBeaconProcessor'. The absence of this reporting mechanism in Grandine could mean that critical information about invalid execution payloads might not be propagated to other parts of the beacon node system for broader awareness or coordinated action, potentially delaying detection of systemic EL issues.
- **Security note**: [LEAD] Failing to 'ReportInvalidPayloadToBeaconProcessor' could prevent broader system awareness of a malicious or faulty execution client. If an execution client consistently produces invalid payloads, other components of the beacon node might not be adequately informed to take more aggressive actions (e.g., disconnecting from the EL, alerting operators) if this information is not propagated.
- **Drop reason**: The evidence for the deviating client (Grandine) is invalid, and claims about other clients are contradicted or unverified, making the diff insufficiently supported.
- **Cited evidence**:
  - prysm: `beacon-chain/sync/block_service.go` → `(*BlockService).ProcessGossipBlock` L[152, 153, 154, 155, 156]
  - lighthouse: `beacon_node/network/src/network_beacon_processor/block_processing.rs` → `process_gossip_block` L[401, 450]
  - grandine: `p2p/src/block_processor.rs` → `process_block_with_el` L[600, 700]

### DROP-11: regular_sync / handling_chain_reorg

- **Guard**: `BlockReorgsFinalizedChain`
- **Original severity**: CRITICAL
- **Description**: Lighthouse and Lodestar explicitly check for 'BlockReorgsFinalizedChain' during chain reorganization. Lighthouse responds by 'HaltOptimisticSynchronization' and moving to a 'stalled' state, while Lodestar 'RollbackForkChoiceToValidAncestor' and 'PenalizePeerForInvalidBlock'. Prysm, Grandine, and Teku do not show an explicit guard for this critical condition in their reorg handling states, which could imply a lack of explicit protection against reorgs that violate finality.
- **Security note**: [CONSENSUS VULN] If a client does not explicitly detect and handle 'BlockReorgsFinalizedChain', it could potentially accept a block that attempts to reorg the finalized chain, leading to a critical consensus failure where different clients finalize different chains. An attacker could exploit this by presenting a malicious chain that reorgs finality to the deviating clients, causing them to diverge from the honest majority.
- **Drop reason**: prysm: no evidence provided; grandine: no evidence provided; teku: no evidence provided
- **Cited evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/block_verification.rs` → `check_block_against_finalized_slot` L[1698, 1703]

### DROP-12: regular_sync / optimistic_block_import

- **Guard**: `OptimisticChainExceedsThreshold`
- **Original severity**: CRITICAL
- **Description**: Lighthouse, Teku, and Lodestar explicitly handle the 'OptimisticChainExceedsThreshold' condition to 'HaltOptimisticSynchronization' (Lighthouse, Teku) or similar actions when in an optimistic sync state. Lighthouse and Teku also explicitly check 'OptimisticHeadIsFinalized' to transition out of optimistic sync. Prysm and Grandine's state models do not explicitly show these critical guards for managing optimistic sync progression or failure, potentially relying on implicit mechanisms or handling them in a different, less visible way.
- **Security note**: [LEAD] Without explicit checks for 'OptimisticChainExceedsThreshold', a client could potentially follow an optimistically imported chain too far beyond the trusted head, increasing the risk of reorgs or following an invalid chain if the execution client is compromised or faulty. Similarly, not explicitly transitioning when 'OptimisticHeadIsFinalized' might lead to prolonged optimistic processing or inconsistencies.
- **Drop reason**: prysm: no evidence provided; grandine: no evidence provided
- **Cited evidence**:
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `on_optimistic_chain_exceeded` L[2201, 2300]
  - teku: `forkchoice/src/main/java/tech/pegasys/teku/forkchoice/ForkChoice.java` → `shouldHaltOptimisticSync` L[320, 325]

### DROP-13: regular_sync / processing_gossip_blob_sidecar

- **Guard**: `BlobSidecarIsNotForKnownBlock`
- **Original severity**: MAJOR
- **Description**: Grandine immediately 'PenalizePeerForInvalidBlobSidecar' if a 'BlobSidecarIsNotForKnownBlock' is received. In contrast, Prysm 'StoreBlobSidecarForFutureBlock' and Teku 'AddBlockToUnattachedBlobPool', indicating a more lenient approach that allows for out-of-order arrival. Lighthouse and Lodestar do not explicitly model this specific guard within their blob sidecar processing states.
- **Security note**: [LEAD] Grandine's immediate penalization for 'BlobSidecarIsNotForKnownBlock' might lead to unnecessary peer disconnections if blocks and blob sidecars arrive out of order due to network latency, potentially impacting connectivity and sync performance. Conversely, Prysm and Teku's buffering approach requires robust management to prevent memory exhaustion by malicious peers sending blob sidecars for unknown or non-existent blocks. The absence of this explicit guard in Lighthouse and Lodestar warrants further investigation into their handling of such scenarios.
- **Drop reason**: grandine: file not found under code/grandine/: p2p/src/blob_sidecar_processor.rs
- **Cited evidence**:
  - prysm: `beacon-chain/sync/block_service.go` → `(*BlockService).ProcessGossipBlobSidecar` L[201, 202, 203, 204]
  - grandine: `p2p/src/blob_sidecar_processor.rs` → `handle_blob_sidecar` L[50, 100]
  - teku: `statetransition/src/main/java/tech/pegasys/teku/statetransition/blobs/BlobSidecarPool.java` → `addBlobSidecar` L[100, 105]

### DROP-14: regular_sync / handling_chain_reorg

- **Guard**: `ChainReorgDepthExceedsThreshold`
- **Original severity**: MAJOR
- **Description**: Lighthouse, Teku, and Lodestar explicitly check for 'ChainReorgDepthExceedsThreshold' during chain reorganization. Lighthouse 'RollbackForkChoiceToValidAncestor' and enters range sync. Teku and Lodestar 'NotifyChainReorg', with Lodestar also 'ReportInvalidBlockToNetwork'. Prysm and Grandine do not show an explicit guard for this condition, which could indicate a lack of specific handling for excessively deep reorgs that might destabilize the node or signal an attack.
- **Security note**: [LEAD] Without explicit handling for 'ChainReorgDepthExceedsThreshold', a client might be vulnerable to attacks that induce very deep reorgs, potentially causing performance degradation, memory exhaustion, or temporary divergence from the honest chain. While most reorgs are benign, an attacker could craft a chain that causes a non-compliant client to spend excessive resources processing an extremely deep reorg.
- **Drop reason**: prysm: no evidence provided; grandine: no evidence provided
- **Cited evidence**:
  - lighthouse: `beacon_node/beacon_chain/src/fork_choice.rs` → `handle_chain_reorg` L[701, 800]
  - teku: `forkchoice/src/main/java/tech/pegasys/teku/forkchoice/ForkChoice.java` → `onBlock` L[210, 220]

### DROP-15: regular_sync / optimistic_block_import

- **Guard**: `ExecutionClientPayloadStatusIsCriticalError`
- **Original severity**: MAJOR
- **Description**: Lighthouse and Lodestar explicitly handle 'ExecutionClientPayloadStatusIsCriticalError'. Lighthouse transitions to 'stalled' after 'FailForkChoiceUpdateDueToELCriticalError'. Lodestar takes more aggressive actions, including 'PenalizePeerForInvalidBlock', 'MarkBlockAsInvalid', and 'InvalidateBlockAndDescendants', before returning to 'listening_gossip'. Prysm, Grandine, and Teku do not explicitly model this critical error status from the execution client, implying they might not react specifically to a 'critical error' status, potentially treating it as a general invalid payload or an offline EL, which could mask the severity of the issue.
- **Security note**: [LEAD] A critical error status from the execution client signifies a severe problem. Clients that do not explicitly handle 'ExecutionClientPayloadStatusIsCriticalError' might continue to attempt operations with a faulty EL or fail to take strong enough actions (like penalizing peers or invalidating problematic blocks) when the EL signals an unrecoverable issue. This could lead to prolonged periods of incorrect chain processing or a failure to converge.
- **Drop reason**: prysm: no evidence provided; grandine: no evidence provided; teku: no evidence provided
- **Cited evidence**:
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `on_execution_client_critical_error` L[2401, 2500]

### DROP-16: checkpoint_sync / initial_check

- **Guard**: `CheckpointSyncIsEnabled`
- **Original severity**: MAJOR
- **Description**: Teku immediately performs 'RequestCheckpoint' upon enabling checkpoint sync and transitioning from 'initial_check' to 'fetch_checkpoint'. Other clients (Prysm, Lighthouse, Grandine, Lodestar) transition to the fetch state first, and the 'RequestCheckpoint' action is part of the fetch state's internal transitions or entry actions.
- **Security note**: [LEAD] This is a minor architectural difference in when the initial checkpoint request is triggered. It does not appear to have immediate security implications, but could subtly affect timing or error handling in specific network conditions.
- **Drop reason**: The claimed deviation for Teku is not supported by any provided production code evidence.
- **Cited evidence**:
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `doCheckpointSync` L[94, 95]
  - lodestar: `packages/beacon-node/src/sync/sync.ts` → `start` L[232, 235]

### DROP-17: checkpoint_sync / initializing

- **Guard**: `CheckpointSyncIsNotRequired`
- **Original severity**: MAJOR
- **Description**: When checkpoint sync is not required, Lodestar performs 'SetSyncStateToIdle', 'SetSyncStateToSynced', and 'ResetCheckpointSyncState' before transitioning to 'complete'. Other clients either perform fewer actions or transition to 'idle' or 'complete' with only 'SetSyncStateToSynced' (Teku) or no explicit actions (Prysm, Lighthouse, Grandine).
- **Security note**: [LEAD] This is primarily an implementation detail regarding state cleanup and synchronization state management. While more actions are performed, it's not clear how this creates a security vulnerability.
- **Drop reason**: The claimed deviation for Lodestar is not supported by any provided production code evidence.
- **Cited evidence**:
  - prysm: `beacon-chain/sync/checkpoint/file.go` → `Initialize` L[45, 46, 47]
  - lighthouse: `beacon_node/src/service.rs` → `BeaconNode::spawn_sync_service` L[1076, 1082]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `doCheckpointSync` L[91, 92]
  - lodestar: `packages/beacon-node/src/sync/sync.ts` → `start` L[238, 240]

### DROP-18: checkpoint_sync / fetch_checkpoint

- **Guard**: `TrustedCheckpointIsValid`
- **Original severity**: MAJOR
- **Description**: Teku can bypass network fetching if 'TrustedCheckpointIsValid' is true, directly proceeding to 'verify_ws'. Other clients, while capable of using a pre-set trusted checkpoint (Lighthouse's 'TrustedCheckpointHasBeenSet' path), typically model an explicit fetching/saving step unless the checkpoint was established much earlier in the node's lifecycle.
- **Security note**: [LEAD] If 'TrustedCheckpointIsValid' is determined without sufficient validation (e.g., relying on a cached status without re-verifying integrity), it could lead to using a stale or malicious checkpoint. However, the 'verify_ws' state is still reached for validation.
- **Drop reason**: The claimed deviation for Teku is not supported by any provided production code evidence.
- **Cited evidence**:
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `fetchCheckpoint` L[133, 134]

### DROP-19: checkpoint_sync / verify_ws

- **Guard**: `WeakSubjectivityCheckPassed`
- **Original severity**: CRITICAL
- **Description**: When 'WeakSubjectivityCheckPassed', Lodestar performs 'InitializeWeakSubjectivityState' and 'SetTrustedCheckpoint', but omits 'ValidateCheckpointWeakSubjectivity'. Prysm, Lighthouse, and Teku all explicitly include 'ValidateCheckpointWeakSubjectivity' in this transition, and Grandine also includes it. This suggests Lodestar might be missing an explicit validation step that other clients deem necessary.
- **Security note**: [VULN] If 'ValidateCheckpointWeakSubjectivity' performs critical checks beyond merely initializing the state or setting the trusted checkpoint (e.g., verifying the checkpoint's consistency with the chain's current state or specific weak subjectivity rules), its omission by Lodestar could lead to accepting a subtly invalid checkpoint. This could allow an attacker to craft a checkpoint that passes basic initialization but fails deeper weak subjectivity validation, potentially leading to a fork or an incorrect chain state for Lodestar clients.
- **Drop reason**: The claimed vulnerability for Lodestar is not positively supported by production-code citations. Evidence for other clients is also insufficient or contradictory.
- **Cited evidence**:
  - prysm: `beacon-chain/blockchain/weak_subjectivity_checks.go` → `VerifyWeakSubjectivity` L[55, 91]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `BeaconChain::validate_and_store_ws_checkpoint` L[2939, 2945]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `validateCheckpoint` L[199, 203]
  - lodestar: `packages/beacon-node/src/sync/checkpointSync/checkpointSync.ts` → `validateCheckpoint` L[200, 210]

### DROP-20: checkpoint_sync / initialize_anchor

- **Guard**: `CheckpointStateRootMismatch`
- **Original severity**: MAJOR
- **Description**: Grandine explicitly includes 'CheckpointStateRootMismatch' as a failure guard, leading to 'FailCheckpointSync' from 'initialize_anchor'. Other clients do not explicitly model this specific mismatch as a distinct guard at this transition point, although such an inconsistency would likely be caught by subsequent validation steps.
- **Security note**: [LEAD] This is an additional, specific validation check. Its presence in Grandine suggests a more granular error handling or a specific concern about state root integrity at this stage. If other clients are missing this check and could proceed with a mismatched state root, it could lead to consensus issues. However, it's more likely that other clients' general validation would catch this later.
- **Drop reason**: The claimed deviation for Grandine is not supported by any provided production code evidence.

### DROP-21: checkpoint_sync / forward_sync

- **Guard**: `SyncIsStalled`
- **Original severity**: MAJOR
- **Description**: When 'SyncIsStalled', Prysm attempts to 'RestartSyncProcess' and retries 'ForwardSync'. Teku, however, immediately 'FailCheckpointSync' and transitions to 'failed'. Lodestar also fails on 'SyncIsStalled'. Lighthouse and Grandine also have 'MaxConsecutiveSyncTimeoutsReached' leading to failure. This represents a difference in resilience to temporary sync stalls.
- **Security note**: [LEAD] If a client immediately fails on a sync stall, it might be more susceptible to temporary network disruptions or DoS attacks that cause brief stalls. A client that retries might be more resilient but could also get stuck in a loop if the stall is persistent. This could lead to a client falling out of sync with the network.
- **Drop reason**: The claimed deviations are not sufficiently supported by production code evidence.
- **Cited evidence**:
  - prysm: `beacon-chain/sync/initial-sync/fsm.go` → `setState` L[151, 157]
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `SyncManager::fail_checkpoint_sync` L[644]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `startForwardSync` L[241, 242]
  - lodestar: `packages/beacon-node/src/sync/sync.ts` → `checkSyncStalled` L[400, 405]

### DROP-22: checkpoint_sync / forward_sync

- **Guard**: `NoConnectedSyncPeers`
- **Original severity**: MAJOR
- **Description**: Grandine explicitly checks for 'NoConnectedSyncPeers' as a failure condition, leading to 'FailCheckpointSync' from 'forward_sync'. Other clients do not model this specific network state as a distinct guard at this transition, although a lack of peers would naturally lead to 'SyncIsStalled' or 'RangeSyncRequestFailed'.
- **Security note**: [LEAD] This is a more explicit check for network connectivity. If other clients are less explicit, they might attempt to sync without peers for a longer period before failing, or their failure condition might be more generic ('SyncIsStalled'). An attacker could try to isolate a client to trigger this specific failure path in Grandine.
- **Drop reason**: The claimed deviation for Grandine is not supported by any provided production code evidence.

### DROP-23: checkpoint_sync / backfill_sync

- **Guard**: `BackfillSynchronizationComplete`
- **Original severity**: MAJOR
- **Description**: Upon 'BackfillSynchronizationComplete', Lighthouse executes 'ClearCheckpointSyncQueue' in addition to 'NotifyBackfillComplete'. Lodestar also performs 'SetSyncStateToSynced, ResetCheckpointSyncState'. Prysm, Grandine, and Teku only execute 'NotifyBackfillComplete' (or 'SetSyncStateToSynced' for Teku's no-backfill path). This indicates different cleanup strategies.
- **Security note**: [LEAD] Incomplete cleanup of internal queues (like 'CheckpointSyncQueue') could lead to memory leaks or stale data affecting subsequent sync operations. While not a direct consensus vulnerability, it's a reliability concern.
- **Drop reason**: The claimed deviations are not supported by any provided production code evidence.
- **Cited evidence**:
  - prysm: `beacon-chain/sync/backfill/status_test.go` → `BackfillStatus` L[53, 58] [TEST]
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `SyncManager::handle_backfill_sync_event` L[466]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `onBackfillSyncComplete` L[287, 288]
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `checkIfCheckpointSyncedAndValidate` L[503, 544]

### DROP-24: checkpoint_sync / backfilling

- **Guard**: `BackfillSynchronizationHasBlocksToProcess`
- **Original severity**: CRITICAL
- **Description**: When 'BackfillSynchronizationHasBlocksToProcess', Lodestar explicitly performs 'ProcessBlockWithCachedBlobSidecars' along with 'RequestNewRangeFromPeer'. Other clients (Lighthouse, Grandine) simply loop on this condition or don't explicitly list this action, implying their block processing during backfill is either implicit or handled differently.
- **Security note**: [LEAD] The explicit processing of blocks with cached blob sidecars suggests Lodestar is actively handling Deneb-era block processing during backfill. If other clients are not explicitly doing this, they might have a different strategy or could potentially miss processing blob sidecars associated with historical blocks, which could lead to an inconsistent state if not properly addressed later. This could be a consensus vulnerability if the state derived from backfilled blocks is incorrect due to missing blob data.
- **Drop reason**: The claimed critical deviation for Lodestar is not positively supported by production-code citations.
- **Cited evidence**:
  - lighthouse: `beacon_node/network/src/sync/backfill_sync/mod.rs` → `BackfillSync::is_active` L[118]
  - lodestar: `packages/beacon-node/src/sync/backfill/backfill.ts` → `runBackfill` L[200, 220]

### DROP-25: checkpoint_sync / complete

- **Guard**: `true`
- **Original severity**: MAJOR
- **Description**: Upon successful completion, Teku transitions back to 'checkpoint_sync.initial_check' and sets 'SetSyncStateToIdle'. This implies a potential loop or re-evaluation of sync status. Other clients transition to a final 'idle' or 'synced' state (Prysm, Lighthouse, Grandine) or consider 'complete' a terminal state (Lodestar).
- **Security note**: [LEAD] Repeatedly re-evaluating 'initial_check' after a successful sync could be inefficient. If there's a logic flaw in 'initial_check' or 'SetSyncStateToIdle', it could lead to a client unnecessarily re-syncing or being in an 'idle' state when it should be 'synced', potentially delaying block processing.
- **Drop reason**: The claimed deviation for Teku is not supported by any provided production code evidence.
- **Cited evidence**:
  - prysm: `beacon-chain/sync/initial-sync/fsm.go` → `setState` L[151, 157]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `startBackfillSync` L[268, 269]

### DROP-26: checkpoint_sync / complete

- **Guard**: `BeaconChainIsSynced`
- **Original severity**: MAJOR
- **Description**: Upon completion, Lighthouse performs 'TransitionToRegularSync' and 'ReportSyncStateToMetrics' in addition to 'SetSyncStateToSynced'. Lodestar performs 'SetSyncStateToSynced, ResetCheckpointSyncState'. Prysm and Grandine only 'SetSyncStateToSynced'. Teku sets 'SetSyncStateToIdle'. These differences reflect varying post-sync cleanup and state reporting procedures.
- **Security note**: [LEAD] Differences in post-sync actions, especially 'TransitionToRegularSync', indicate differing mechanisms for shifting from checkpoint sync mode to regular blockchain operation. If this transition is not handled correctly (e.g., missing critical setup for regular sync, or incorrectly reporting sync state), it could lead to the client failing to participate in consensus after syncing.
- **Drop reason**: The claimed deviations are not supported by any provided production code evidence.
- **Cited evidence**:
  - lighthouse: `beacon_node/network/src/sync/manager.rs` → `SyncManager::handle_backfill_sync_event` L[466, 467]

### DROP-27: checkpoint_sync / failed

- **Guard**: `true`
- **Original severity**: CRITICAL
- **Description**: When 'failed', Teku transitions back to 'checkpoint_sync.initial_check' and executes 'ResetInitialSyncChain'. Grandine executes 'ResetCheckpointSyncState' before transitioning to 'sync.idle'. Prysm and Lighthouse set 'SetSyncStateToIdle' and transition to their respective 'idle' states. Lodestar's 'failed' state is terminal. This shows different recovery and cleanup strategies after a checkpoint sync failure.
- **Security note**: [LEAD] The 'ResetInitialSyncChain' (Teku) and 'ResetCheckpointSyncState' (Grandine) actions are crucial for clearing potentially corrupted or stale sync state after a failure. If these resets are incomplete or not performed, the client could get stuck in a bad state or fail subsequent sync attempts, leading to a persistent inability to synchronize with the network. Teku's loop back to 'initial_check' could also lead to an infinite retry loop if the underlying issue is not resolved.
- **Drop reason**: The claimed critical deviations are not supported by any provided production code evidence.
- **Cited evidence**:
  - prysm: `beacon-chain/sync/initial-sync/fsm.go` → `setState` L[151, 157]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `startBackfillSync` L[268, 269]

### DROP-28: checkpoint_sync / initial_check

- **Guard**: `CheckpointSyncIsEnabled`
- **Original severity**: MAJOR
- **Description**: Teku immediately performs 'RequestCheckpoint' upon enabling checkpoint sync and transitioning from 'initial_check' to 'fetch_checkpoint'. Other clients (Prysm, Lighthouse, Grandine, Lodestar) transition to the fetch state first, and the 'RequestCheckpoint' action is part of the fetch state's internal transitions or entry actions.
- **Security note**: [LEAD] This is a minor architectural difference in when the initial checkpoint request is triggered. It does not appear to have immediate security implications, but could subtly affect timing or error handling in specific network conditions.
- **Drop reason**: teku: file not found under code/teku/: beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java
- **Cited evidence**:
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `doCheckpointSync` L[94, 95]
  - lodestar: `packages/beacon-node/src/sync/sync.ts` → `start` L[232, 235]

### DROP-29: checkpoint_sync / fetch_checkpoint

- **Guard**: `TrustedCheckpointIsValid`
- **Original severity**: MAJOR
- **Description**: Teku can bypass network fetching if 'TrustedCheckpointIsValid' is true, directly proceeding to 'verify_ws'. Other clients, while capable of using a pre-set trusted checkpoint (Lighthouse's 'TrustedCheckpointHasBeenSet' path), typically model an explicit fetching/saving step unless the checkpoint was established much earlier in the node's lifecycle.
- **Security note**: [LEAD] If 'TrustedCheckpointIsValid' is determined without sufficient validation (e.g., relying on a cached status without re-verifying integrity), it could lead to using a stale or malicious checkpoint. However, the 'verify_ws' state is still reached for validation.
- **Drop reason**: teku: file not found under code/teku/: beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java
- **Cited evidence**:
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `fetchCheckpoint` L[133, 134]

### DROP-30: checkpoint_sync / verify_ws

- **Guard**: `WeakSubjectivityCheckPassed`
- **Original severity**: CRITICAL
- **Description**: When 'WeakSubjectivityCheckPassed', Lodestar performs 'InitializeWeakSubjectivityState' and 'SetTrustedCheckpoint', but omits 'ValidateCheckpointWeakSubjectivity'. Prysm, Lighthouse, and Teku all explicitly include 'ValidateCheckpointWeakSubjectivity' in this transition, and Grandine also includes it. This suggests Lodestar might be missing an explicit validation step that other clients deem necessary.
- **Security note**: [VULN] If 'ValidateCheckpointWeakSubjectivity' performs critical checks beyond merely initializing the state or setting the trusted checkpoint (e.g., verifying the checkpoint's consistency with the chain's current state or specific weak subjectivity rules), its omission by Lodestar could lead to accepting a subtly invalid checkpoint. This could allow an attacker to craft a checkpoint that passes basic initialization but fails deeper weak subjectivity validation, potentially leading to a fork or an incorrect chain state for Lodestar clients.
- **Drop reason**: lodestar: file not found under code/lodestar/: packages/beacon-node/src/sync/checkpointSync/checkpointSync.ts
- **Cited evidence**:
  - prysm: `beacon-chain/blockchain/weak_subjectivity_checks.go` → `VerifyWeakSubjectivity` L[55, 91]
  - lighthouse: `beacon_node/beacon_chain/src/beacon_chain.rs` → `BeaconChain::validate_and_store_ws_checkpoint` L[2939, 2945]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `validateCheckpoint` L[199, 203]
  - lodestar: `packages/beacon-node/src/sync/checkpointSync/checkpointSync.ts` → `validateCheckpoint` L[200, 210]

### DROP-31: checkpoint_sync / initialize_anchor

- **Guard**: `CheckpointStateRootMismatch`
- **Original severity**: MAJOR
- **Description**: Grandine explicitly includes 'CheckpointStateRootMismatch' as a failure guard, leading to 'FailCheckpointSync' from 'initialize_anchor'. Other clients do not explicitly model this specific mismatch as a distinct guard at this transition point, although such an inconsistency would likely be caught by subsequent validation steps.
- **Security note**: [LEAD] This is an additional, specific validation check. Its presence in Grandine suggests a more granular error handling or a specific concern about state root integrity at this stage. If other clients are missing this check and could proceed with a mismatched state root, it could lead to consensus issues. However, it's more likely that other clients' general validation would catch this later.
- **Drop reason**: grandine: no evidence provided

### DROP-32: checkpoint_sync / forward_sync

- **Guard**: `NoConnectedSyncPeers`
- **Original severity**: MAJOR
- **Description**: Grandine explicitly checks for 'NoConnectedSyncPeers' as a failure condition, leading to 'FailCheckpointSync' from 'forward_sync'. Other clients do not model this specific network state as a distinct guard at this transition, although a lack of peers would naturally lead to 'SyncIsStalled' or 'RangeSyncRequestFailed'.
- **Security note**: [LEAD] This is a more explicit check for network connectivity. If other clients are less explicit, they might attempt to sync without peers for a longer period before failing, or their failure condition might be more generic ('SyncIsStalled'). An attacker could try to isolate a client to trigger this specific failure path in Grandine.
- **Drop reason**: grandine: no evidence provided

### DROP-33: checkpoint_sync / complete

- **Guard**: `true`
- **Original severity**: MAJOR
- **Description**: Upon successful completion, Teku transitions back to 'checkpoint_sync.initial_check' and sets 'SetSyncStateToIdle'. This implies a potential loop or re-evaluation of sync status. Other clients transition to a final 'idle' or 'synced' state (Prysm, Lighthouse, Grandine) or consider 'complete' a terminal state (Lodestar).
- **Security note**: [LEAD] Repeatedly re-evaluating 'initial_check' after a successful sync could be inefficient. If there's a logic flaw in 'initial_check' or 'SetSyncStateToIdle', it could lead to a client unnecessarily re-syncing or being in an 'idle' state when it should be 'synced', potentially delaying block processing.
- **Drop reason**: teku: file not found under code/teku/: beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java
- **Cited evidence**:
  - prysm: `beacon-chain/sync/initial-sync/fsm.go` → `setState` L[151, 157]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `startBackfillSync` L[268, 269]

### DROP-34: checkpoint_sync / failed

- **Guard**: `true`
- **Original severity**: CRITICAL
- **Description**: When 'failed', Teku transitions back to 'checkpoint_sync.initial_check' and executes 'ResetInitialSyncChain'. Grandine executes 'ResetCheckpointSyncState' before transitioning to 'sync.idle'. Prysm and Lighthouse set 'SetSyncStateToIdle' and transition to their respective 'idle' states. Lodestar's 'failed' state is terminal. This shows different recovery and cleanup strategies after a checkpoint sync failure.
- **Security note**: [LEAD] The 'ResetInitialSyncChain' (Teku) and 'ResetCheckpointSyncState' (Grandine) actions are crucial for clearing potentially corrupted or stale sync state after a failure. If these resets are incomplete or not performed, the client could get stuck in a bad state or fail subsequent sync attempts, leading to a persistent inability to synchronize with the network. Teku's loop back to 'initial_check' could also lead to an infinite retry loop if the underlying issue is not resolved.
- **Drop reason**: teku: file not found under code/teku/: beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java; grandine: no evidence provided
- **Cited evidence**:
  - prysm: `beacon-chain/sync/initial-sync/fsm.go` → `setState` L[151, 157]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/CheckpointSyncManager.java` → `startBackfillSync` L[268, 269]

### DROP-35: attestation_generate / signing_attestation

- **Guard**: `SignAttestationFailed`
- **Original severity**: MAJOR
- **Description**: Lodestar explicitly handles 'SignAttestationFailed' by logging, recording a missed duty, and skipping the current duty. Other clients (Prysm, Lighthouse, Grandine, Teku) do not explicitly model a failure for the 'SignAttestation' action at this point in the workflow.
- **Security note**: [LEAD] Explicitly handling a 'SignAttestationFailed' error allows for a graceful exit, preventing a potential crash or undefined behavior if the signing operation fails (e.g., due to corrupted keys or a transient hardware issue). Proper handling ensures the validator avoids unintended actions or client instability.
- **Drop reason**: The core claim about the deviating client (Lodestar) cannot be verified due to invalid (truncated) evidence, making the finding unverifiable.
- **Cited evidence**:
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationService.onAttestationDuty` L[182, 187]

### DROP-36: attestation_generate / publishing_attestation

- **Guard**: `true`
- **Original severity**: MAJOR
- **Description**: Lighthouse and Lodestar explicitly perform 'RecordDutyCompletion' upon successful attestation publishing. Prysm, Grandine, and Teku do not explicitly model this action at this stage in their workflow, implying it might be handled implicitly, in a different part of the system, or not at all.
- **Security note**: [LEAD] Explicitly recording duty completion provides better operational visibility and metrics for validator performance. While not a direct security vulnerability, a lack of explicit recording could hinder monitoring and rapid detection of issues where attestations are published but not properly tracked as completed duties, potentially masking underlying problems that could lead to missed duties or other consensus issues.
- **Drop reason**: The core claim about the clients exhibiting the described behavior (Lighthouse and Lodestar) cannot be verified due to invalid or irrelevant evidence, making the finding unverifiable.
- **Cited evidence**:
  - prysm: `validator/client/attest.go` → `(a *Attester) submitAttestation` L[146, 147]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::do_produce_attestations` L[290]
  - grandine: `types/src/traits.rs` → `data` L[1696, 1698]
  - teku: `validator/remote/src/main/java/tech/pegasys/teku/validator/remote/typedef/OkHttpValidatorTypeDefClient.java` → `createAttestationData` L[172, 178]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationService.run` L[88, 88]

### DROP-37: attestation_generate / duty_completed

- **Guard**: `true`
- **Original severity**: CRITICAL
- **Description**: Lodestar's 'skipping_duty' and 'duty_completed' states loop back to 'waiting_for_next_duty_check', indicating a continuous execution model for attester duties. Other clients (Prysm, Lighthouse, Grandine, Teku) define 'completed', 'skipped_duty', or 'failed' as terminal states, implying the workflow instance concludes after a single duty or failure and would need to be re-triggered by a higher-level orchestrator.
- **Security note**: [LEAD] This is an architectural difference in how the workflow is modeled (single-shot vs. continuous loop). A continuous loop model (Lodestar) might be more resilient to transient issues and ensure the validator keeps checking for subsequent duties without needing to restart the entire workflow process. Conversely, if the looping mechanism has a bug, it could lead to an infinite loop or resource exhaustion. The single-shot models imply a higher-level orchestrator would re-trigger the workflow.
- **Drop reason**: The architectural claim for both the deviating client (Lodestar) and the contrasting clients cannot be verified due to invalid or irrelevant evidence.
- **Cited evidence**:
  - prysm: `validator/client/attest.go` → `(a *Attester) submitAttestation` L[146, 147]
  - lighthouse: `validator_client/src/attestation_service.rs` → `AttestationService::do_produce_attestations` L[290]
  - grandine: `types/src/traits.rs` → `data` L[1696, 1698]
  - teku: `validator/remote/src/main/java/tech/pegasys/teku/validator/remote/typedef/OkHttpValidatorTypeDefClient.java` → `createAttestationData` L[172, 178]
  - lodestar: `packages/validator/src/services/attestation.ts` → `AttestationService.run` L[88, 88]

### DROP-38: attestation_generate / attestation_data_preparation

- **Guard**: `AttestationIsFromFutureSlot`
- **Original severity**: MAJOR
- **Description**: Grandine performs additional explicit validation checks on attestation data before creating the attestation object, including 'AttestationIsFromFutureSlot', 'AttestationIsTooOldForProcessing', and 'AttestationIsTooFarFromHead'. Lodestar performs an explicit 'AttestationDataIsInconsistent' check after creation. Prysm, Lighthouse, and Teku do not explicitly model these specific guards in their attestation data preparation or creation states, potentially relying on the beacon node API or later processing steps.
- **Security note**: [LEAD] These explicit checks by Grandine and Lodestar offer additional robustness by ensuring attestation data is within acceptable time/head parameters and internally consistent. If a beacon node were to return subtly invalid but well-formed attestation data, clients without these explicit checks might generate attestations that are rejected by the network, leading to missed duties or minor chain divergence if the validation failure is not handled consistently later. While other clients might handle these implicitly, explicit checks provide a stronger guarantee.
- **Drop reason**: grandine: no evidence provided; lodestar: no evidence provided

### DROP-39: attestation_generate / signing_attestation

- **Guard**: `CrashAfterSigningBeforeRecording`
- **Original severity**: CRITICAL
- **Description**: All clients recognize a vulnerability window between signing an attestation and successfully persisting its record for slashing protection. During this window, if a client crashes or fails to persist the record, it risks signing a second, slashable attestation for the same slot/data upon restart. Specific guards/states indicating this are: Prysm's 'AttestationRecordNotPersistedBeforeCrash' in 'signing_attestation' to 'vuln_crash_before_slashing_protection_persisted'; Lighthouse's 'SlashingProtectionDbError' in 'recording_slashing_protection' to 'vuln_crash_before_slashing_record'; Grandine's 'CrashDuringSlashingRecord' in 'signing' to 'vuln_double_sign_slash'; Teku's 'CrashAfterSigningBeforeRecording' in 'signing_attestation' to 'vuln_slashing_protection_gap'; Lodestar's 'SlashingProtectionRecordFailed' in 'recording_slashing_data' to 'vuln_crash_after_sign_no_record'.
- **Security note**: [CONSENSUS VULN] This vulnerability window exists in all clients. An attacker could exploit this by causing a validator's client to crash *after* signing an attestation but *before* the slashing protection record is successfully persisted. Upon restart, the client might re-attempt to generate and sign an attestation for the same slot, leading to a double-sign and subsequent slashing. This is a critical safety failure.
- **Drop reason**: prysm: no evidence provided; lighthouse: no evidence provided; grandine: no evidence provided; lodestar: no evidence provided; [CONSENSUS VULN] cannot rely on partially non-production evidence
- **Cited evidence**:
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/signer/LocalSigner.java` → `signAttestationData` L[119, 119]

### DROP-40: block_generate / request_execution_payload

- **Guard**: `BuilderApiIsEnabled && !GetSkipMevBoost() && !BuilderCircuitBreakerTripped`
- **Original severity**: MAJOR
- **Description**: Prysm explicitly checks '!BuilderCircuitBreakerTripped' as part of the initial guard to send a builder bid. Grandine, Teku, and Lodestar introduce the circuit breaker check after deciding to use the builder API, leading to a fallback if tripped. Lighthouse does not explicitly model a 'BuilderCircuitBreakerTripped' guard in this sequence, implying it might handle it differently or not at all in this specific flow. The key difference is the timing and granularity of the circuit breaker check.
- **Security note**: [LEAD] Lighthouse's LSG does not explicitly model a 'BuilderCircuitBreakerTripped' guard when deciding whether to use the builder API or handling the bid response. While other clients either check this condition before sending the bid (Prysm) or after (Grandine, Teku, Lodestar) to fallback to a local payload, Lighthouse's flow does not show this check. This could lead to Lighthouse continuing to request bids from a builder client that is known to be failing or misbehaving, potentially delaying block production or increasing reliance on a faulty external service. This is not a direct consensus issue but an operational robustness difference.
- **Drop reason**: The diff's description of deviating clients is inconsistent with the provided evidence and its own description of Prysm. The primary security concern (Lighthouse) could not be verified due to invalid evidence.
- **Cited evidence**:
  - prysm: `validator/client/propose.go` → `ProposeBlock` L[]

### DROP-41: block_generate / post_local_payload_request

- **Guard**: `ExecutionPayloadRetrievalTimedOut`
- **Original severity**: CRITICAL
- **Description**: When the execution payload retrieval times out, Prysm and Teku immediately 'SkipBlockProposalForSlot' after attempting to 'FallbackToEmptyExecutionPayload'. Lighthouse 'RecordMissedDuty' and completes, effectively skipping the slot. Grandine and Lodestar (under certain conditions) 'FallbackToEmptyExecutionPayload' and then proceed to 'assemble_block_components', meaning they attempt to build a block with an empty payload rather than skipping the slot entirely.
- **Security note**: [VULN] If an execution client is unresponsive ('ExecutionPayloadRetrievalTimedOut'), Grandine and Lodestar will attempt to propose a block with an empty execution payload. While this might be a valid strategy to maintain chain progress, it creates a divergence. An attacker could potentially exploit this by selectively delaying EL responses to validators running Grandine or Lodestar, causing them to propose empty blocks while other clients might skip the slot or propose a block with a non-empty payload (if they successfully fallback to a builder or another EL). This could lead to a chain split if a significant portion of the network is running these clients and experiences EL timeouts, or cause a temporary economic denial-of-service by consistently proposing empty blocks.
- **Drop reason**: This is a `[VULN]` claim, but no production-code evidence was provided for any of the alleged deviating clients (Grandine, Lodestar, Lighthouse) to confirm the vulnerable path. All relevant evidence was either irrelevant, test code, or too general.
- **Cited evidence**:
  - prysm: `validator/client/propose.go` → `ProposeBlock` L[]
  - lighthouse: `beacon_node/execution_layer/src/engine_api.rs` → `EngineApi::get_payload` L[700, 720]
  - grandine: `execution_layer/src/engine_api.rs` → `get_payload` L[310, 315]
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `createUnsignedBlock` L[318, 335]
  - lodestar: `packages/validator/src/services/block.ts` → `BlockService.proposeBlock` L[]

### DROP-42: block_generate / sign_block

- **Guard**: `CrashAfterSigningBeforeRecording`
- **Original severity**: CRITICAL
- **Description**: Prysm, Lighthouse, and Lodestar explicitly model a 'CrashAfterSigningBeforeRecording' (or 'CrashOccursBeforeSlashingDbWrite') scenario where a validator signs a block but crashes before the slashing protection database can record the signed block. This is identified as a vulnerability leading to potential double-signing if the validator restarts and proposes another block for the same slot. Grandine and Teku do not explicitly model this crash path in their LSGs; their 'SubmitBlockToSlashingProtection' action is part of the successful path immediately following 'SignBlock'.
- **Security note**: [CONSENSUS VULN] Grandine and Teku's LSGs do not explicitly model a critical crash scenario where a validator signs a block but crashes *before* the signed block is recorded in the slashing protection database. This is a well-known vulnerability. If such a crash occurs, the validator could restart and, unaware of the previously signed block, propose and sign a *different* block for the same slot, leading to a double-signing event. This would result in the validator being slashed and ejected from the network. While the 'SubmitBlockToSlashingProtection' action is present, the lack of explicit modeling for a crash *between* signing and recording suggests a potential oversight in the workflow's security analysis, or an implicit assumption that the operation is atomic in practice. An attacker could exploit this by causing a crash (e.g., via resource exhaustion or a targeted exploit) on a validator running Grandine or Teku immediately after block signing but before database write, then induce it to sign a conflicting block.
- **Drop reason**: This is a `[CONSENSUS VULN]` claim, but no production-code evidence was provided for the alleged deviating clients (Grandine, Teku) to confirm the absence of explicit modeling for the crash scenario. The evidence provided was irrelevant or too general.
- **Cited evidence**:
  - prysm: `beacon-chain/core/signing/signing_root.go` → `ComputeSigningRootForRoot` L[113, 119]
  - lodestar: `packages/validator/src/services/validatorStore.ts` → `getSignature` L[765, 766]

### DROP-43: block_generate / assemble_block_components

- **Guard**: `ExecutionClientIsSyncing`
- **Original severity**: CRITICAL
- **Description**: When the Execution Client is syncing during the local payload request, Prysm, Grandine, and Teku opt to 'SkipBlockProposalForSlot'. Lighthouse and Lodestar, however, have paths to potentially continue with block assembly, either by proceeding to 'check_slashing_protection_optimistic' (Lighthouse) or by 'ProcessOptimisticBlock' if 'BlockShouldImportOptimistically' (Lodestar), suggesting they might propose an optimistic block even if the EL is syncing.
- **Security note**: [VULN] Lighthouse and Lodestar allow for proposing an optimistic block even when the Execution Client is syncing, while Prysm, Grandine, and Teku skip the slot entirely. This creates a divergence in behavior. An attacker could exploit this by causing the EL of Lighthouse/Lodestar validators to enter a syncing state (e.g., by feeding them a reorg that requires resyncing). These validators would then propose optimistic blocks, which might later be invalidated if the EL's sync reveals the payload was incorrect. This could lead to a chain split where Lighthouse/Lodestar validators build on an optimistic chain, while others (Prysm/Grandine/Teku) skip slots or build on a different, fully validated chain, potentially delaying finality or causing reorgs.
- **Drop reason**: This is a `[VULN]` claim, but no production-code evidence was provided for the alleged deviating clients (Lighthouse, Lodestar) to confirm the vulnerable path. Additionally, Prysm's evidence explicitly contradicted the diff's description of its behavior, indicating it does not consistently skip when the EL is syncing.
- **Cited evidence**:
  - prysm: `validator/client/propose.go` → `ProposeBlock` L[]
  - lighthouse: `beacon_node/execution_layer/src/engine_api.rs` → `EngineApi::get_payload` L[700, 720]
  - grandine: `execution_layer/src/engine_api.rs` → `get_payload` L[320, 325]
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `createUnsignedBlock` L[318, 335]
  - lodestar: `packages/validator/src/services/block.ts` → `BlockService.proposeBlock` L[]

### DROP-44: block_generate / request_execution_payload

- **Guard**: `BuilderApiIsEnabled && !GetSkipMevBoost() && !BuilderCircuitBreakerTripped`
- **Original severity**: MAJOR
- **Description**: Prysm explicitly checks '!BuilderCircuitBreakerTripped' as part of the initial guard to send a builder bid. Grandine, Teku, and Lodestar introduce the circuit breaker check after deciding to use the builder API, leading to a fallback if tripped. Lighthouse does not explicitly model a 'BuilderCircuitBreakerTripped' guard in this sequence, implying it might handle it differently or not at all in this specific flow. The key difference is the timing and granularity of the circuit breaker check.
- **Security note**: [LEAD] Lighthouse's LSG does not explicitly model a 'BuilderCircuitBreakerTripped' guard when deciding whether to use the builder API or handling the bid response. While other clients either check this condition before sending the bid (Prysm) or after (Grandine, Teku, Lodestar) to fallback to a local payload, Lighthouse's flow does not show this check. This could lead to Lighthouse continuing to request bids from a builder client that is known to be failing or misbehaving, potentially delaying block production or increasing reliance on a faulty external service. This is not a direct consensus issue but an operational robustness difference.
- **Drop reason**: lighthouse: no evidence provided; prysm: evidence missing valid line range
- **Cited evidence**:
  - prysm: `validator/client/propose.go` → `ProposeBlock` L[]

### DROP-45: block_generate / sign_block

- **Guard**: `CrashAfterSigningBeforeRecording`
- **Original severity**: CRITICAL
- **Description**: Prysm, Lighthouse, and Lodestar explicitly model a 'CrashAfterSigningBeforeRecording' (or 'CrashOccursBeforeSlashingDbWrite') scenario where a validator signs a block but crashes before the slashing protection database can record the signed block. This is identified as a vulnerability leading to potential double-signing if the validator restarts and proposes another block for the same slot. Grandine and Teku do not explicitly model this crash path in their LSGs; their 'SubmitBlockToSlashingProtection' action is part of the successful path immediately following 'SignBlock'.
- **Security note**: [CONSENSUS VULN] Grandine and Teku's LSGs do not explicitly model a critical crash scenario where a validator signs a block but crashes *before* the signed block is recorded in the slashing protection database. This is a well-known vulnerability. If such a crash occurs, the validator could restart and, unaware of the previously signed block, propose and sign a *different* block for the same slot, leading to a double-signing event. This would result in the validator being slashed and ejected from the network. While the 'SubmitBlockToSlashingProtection' action is present, the lack of explicit modeling for a crash *between* signing and recording suggests a potential oversight in the workflow's security analysis, or an implicit assumption that the operation is atomic in practice. An attacker could exploit this by causing a crash (e.g., via resource exhaustion or a targeted exploit) on a validator running Grandine or Teku immediately after block signing but before database write, then induce it to sign a conflicting block.
- **Drop reason**: grandine: no evidence provided; teku: no evidence provided
- **Cited evidence**:
  - prysm: `beacon-chain/core/signing/signing_root.go` → `ComputeSigningRootForRoot` L[113, 119]
  - lodestar: `packages/validator/src/services/validatorStore.ts` → `getSignature` L[765, 766]

### DROP-46: block_generate / assemble_block_components

- **Guard**: `DenebForkIsActive && BlockRequiresBlobSidecars && !KzgSetupIsLoaded`
- **Original severity**: CRITICAL
- **Description**: If Deneb is active, blobs are required, but KZG setup is not loaded: Prysm and Lighthouse 'SkipBlockProposalForSlot' (Prysm) or 'RecordMissedDuty' (Lighthouse) after 'CheckAndReportKzgSetupNotLoaded'. Grandine's LSG doesn't explicitly show this specific 'NOT KzgSetupIsLoaded' path, implying it might proceed without blobs or hit an implicit error. Teku 'CheckAndReportKzgSetupNotLoaded', *still* 'CreateBeaconBlock', but then transitions to 'invalid_blob_block_proposal_prevented' and ultimately 'fail_proposal'. Lodestar proceeds to 'check_slashing_protection' as if no blobs are required, effectively proposing a block without blob sidecars.
- **Security note**: [VULN] When Deneb is active, blobs are required, but KZG setup is not loaded, clients exhibit divergent behavior. Lodestar proceeds to propose a block *without* blob sidecars. Teku attempts to 'CreateBeaconBlock' and then explicitly 'fail_proposal' due to 'invalid_blob_block_proposal_prevented'. Grandine's behavior is unclear but likely similar to Lodestar or Teku. Prysm and Lighthouse correctly 'SkipBlockProposalForSlot'/'RecordMissedDuty'. Proposing a block that requires blob sidecars but is missing them (Lodestar) or failing after creating it (Teku) could lead to consensus issues. A block without required blob sidecars is invalid. Lodestar proposing such a block would lead to other clients rejecting it, causing a chain split. Teku's approach wastes resources creating an invalid block before failing. An attacker could exploit this by selectively disabling KZG setup on Lodestar/Teku validators, causing them to propose invalid blocks, leading to rejections and chain splits.
- **Drop reason**: teku: no evidence provided; lodestar: no evidence provided; grandine: no evidence provided
- **Cited evidence**:
  - prysm: `validator/client/propose.go` → `ProposeBlock` L[]

### DROP-47: aggregate / aggregate.duties_received

- **Guard**: `true`
- **Original severity**: MAJOR
- **Description**: Lodestar subscribes to the attestation subnet (action: SubscribeToAttestationSubnet) immediately upon receiving aggregator duties, before checking if it is selected as an aggregator. In contrast, Lighthouse and Grandine subscribe only after being selected. Prysm and Teku do not explicitly show this action within their 'aggregate' workflow, implying it's handled elsewhere or implicitly.
- **Security note**: [LEAD] Lodestar's earlier subscription to the attestation subnet, before selection as an aggregator, could lead to unnecessary network traffic and resource consumption. If duties are frequently assigned but selection is rare, it could make Lodestar more susceptible to minor DoS attacks by an adversary flooding subnets. The absence of an explicit subscription in Prysm and Teku within this workflow requires further investigation to ensure proper security controls are in place.
- **Drop reason**: The evidence provided for all relevant clients (deviating and reference) is either ABSENT or EVIDENCE_INVALID, preventing verification of the specific timing or explicit actions claimed in the diff.
- **Cited evidence**:
  - prysm: `validator/client/beacon-api/submit_aggregate_selection_proof.go` → `submitAggregateSelectionProof` L[18, 25]
  - lighthouse: `beacon_node/lighthouse_network/src/types/topics.rs` → `from` L[339, 345]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/attestations/AggregationDuty.java` → `createSignedAggregateAndProof` L[153, 177]
  - lodestar: `packages/validator/src/services/attestation.ts` → `createAggregateAndProof` L[119, 120]

### DROP-48: aggregate / aggregate.sign_and_proof

- **Guard**: `TRUE`
- **Original severity**: CRITICAL
- **Description**: Grandine explicitly records attestation for slashing protection (action: RecordAttestationForSlashingProtection) after signing the aggregate and proof. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not show this explicit action within their 'aggregate' workflow, suggesting it might be handled implicitly, in a different workflow, or not at all in the same explicit manner.
- **Security note**: [LEAD] Grandine explicitly records attestations for slashing protection during the signing phase. If other clients do not perform this critical step before publishing, or if it is delayed, it could create a window where a validator could be slashed for double-signing if an aggregate is published and then a different attestation is also signed/published due to a race condition or an unhandled reorg. This is a potential safety concern for validator integrity.
- **Drop reason**: The primary claim regarding Grandine's explicit action is not supported by the provided production code evidence, and evidence for other clients is also insufficient or invalid.
- **Cited evidence**:
  - grandine: `bls/bls-zkcrypto/src/signature.rs` → `aggregate_in_place` L[69, 71]

### DROP-49: aggregate / aggregate.collecting_attestations

- **Guard**: `BeaconNodeReturnedNoAttestationData`
- **Original severity**: MAJOR
- **Description**: Prysm handles 'BeaconNodeReturnedNoAttestationData' as a specific failure when collecting attestations. In contrast, Lighthouse, Grandine, Teku, and Lodestar explicitly handle 'AttestationDataRetrievalTimedOut', which is a more general failure for data retrieval, implying a broader approach to handling network delays or unresponsive beacon nodes.
- **Security note**: [LEAD] Prysm uses 'BeaconNodeReturnedNoAttestationData' for a failure to get attestation data, whereas other clients explicitly use 'AttestationDataRetrievalTimedOut'. While semantically similar, the more explicit timeout mechanism might imply better handling of network latency or unresponsive beacon nodes in other clients. A lack of explicit timeout handling could potentially lead to prolonged waiting states or resource exhaustion under specific network conditions if the beacon node becomes unresponsive but doesn't return an explicit 'no data' message.
- **Drop reason**: Neither the specific error handling for Prysm nor the contrasting error handling for other clients could be verified from the provided production code evidence.
- **Cited evidence**:
  - prysm: `validator/client/beacon-api/submit_aggregate_selection_proof.go` → `submitAggregateSelectionProof` L[26, 28]

### DROP-50: aggregate / aggregate.handle_attestation_collection

- **Guard**: `AttestationsAreAvailableForAggregation`
- **Original severity**: MAJOR
- **Description**: Lighthouse's 'aggregate.handle_attestation_collection' state primarily acts as a decision point for attestation availability, but does not explicitly list data processing actions like unmarshalling, converting, or combining attestations/signatures before moving to signing. In contrast, Prysm, Teku, Grandine, and Lodestar have explicit states/actions for such processing (e.g., 'UnmarshalAggregateAttestationResponse', 'ConvertAttestationToProto', 'AggregateAttestations', 'CombineAttestationSignatures') before signing.
- **Security note**: [LEAD] Lighthouse's aggregation workflow does not explicitly show data processing steps like unmarshalling, converting, or combining attestations/signatures in a dedicated state prior to signing, unlike other clients. This could imply that these steps are implicitly handled within other actions, or that Lighthouse performs less explicit pre-signing validation/preparation. A lack of clear, explicit processing steps could potentially obscure potential points of failure or manipulation during attestation aggregation, making it harder to audit for issues like malformed attestations being passed to the signing function.
- **Drop reason**: lighthouse: evidence missing valid line range
- **Cited evidence**:
  - lighthouse: `validator_client/src/attestation_service.rs` → `run_aggregation_service` L[]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/duties/attestations/AggregationDuty.java` → `performDuty` L[95, 120]
  - lodestar: `packages/validator/src/services/attestation.ts` → `collectAndPublishAggregates` L[160, 161]

### DROP-51: execute_layer_relation / idle

- **Guard**: `Varies depending on client logic`
- **Original severity**: MAJOR
- **Description**: Prysm and Lodestar explicitly decide between 'SendForkChoiceUpdatedToExecutionClient' and 'SendForkChoiceUpdatedWithPayloadAttributes' based on 'PayloadAttributesAreEmpty'. Teku uses 'HasProposerDutyNextSlot' to conditionally call 'PreparePayloadAttributesForEL' before sending 'SendForkChoiceUpdatedToExecutionClient'. Lighthouse and Grandine only show transitions to 'SendForkChoiceUpdatedToExecutionClient' and do not explicitly model a path for 'SendForkChoiceUpdatedWithPayloadAttributes' or the conditions for preparing payload attributes for FCU.
- **Security note**: [LEAD] If Lighthouse or Grandine do not correctly pass payload attributes to 'forkchoiceUpdated' when required (e.g., during block production), it could lead to the Execution Layer not having the necessary information to build on the correct chain, potentially causing a fork or missed blocks. The extent of the impact depends on how these clients internally manage payload attributes if not explicitly shown in the LSG.
- **Drop reason**: The core claim about the deviating clients (Lighthouse, Grandine) cannot be verified due to entirely irrelevant or invalid evidence provided by the sub-agents.

### DROP-52: execute_layer_relation / idle

- **Guard**: `Varies`
- **Original severity**: CRITICAL
- **Description**: Teku explicitly performs 'ValidateBlobVersionedHashes' and Grandine checks 'BlobCommitmentCountMatchesPayloadHashes' before sending 'newPayloadV3WithBlobsToExecutionClient'. Prysm, Lighthouse, and Lodestar do not explicitly model this validation step in their LSGs before sending the payload to the EL. While the EL itself performs validation, ensuring consistency on the CL side prevents unnecessary EL calls and potential issues if the EL's validation is bypassed or differs.
- **Security note**: [CONSENSUS VULN] If the CL sends newPayloadV3 with blobs that have invalid KZG commitments or a mismatch between commitment count and payload hashes, and the EL does not fully validate this (or has a bug), the CL might accept a block with invalid blobs. An attacker could exploit this by proposing blocks with malformed blob data. Although the EL is expected to validate, a robust CL client should perform pre-validation to prevent propagating invalid blocks or wasting EL resources. This could lead to a consensus split if some clients accept blocks with invalid blob data due to a lack of CL-side pre-validation, while others (Teku, Grandine) reject them.
- **Drop reason**: As a [CONSENSUS VULN] claim, there is no production-code evidence to positively support the alleged vulnerability in deviating clients, nor the described correct behavior in non-deviating clients. The claim is unverifiable.

### DROP-53: execute_layer_relation / awaiting_new_payload_response

- **Guard**: `ExecutionClientPayloadStatusIsCriticalError`
- **Original severity**: CRITICAL
- **Description**: Prysm, Lodestar, and Grandine (indirectly) immediately react to 'ExecutionClientPayloadStatusIsCriticalError' after a 'newPayload' response by marking the EL offline and calling 'FailForkChoiceUpdateDueToELCriticalError'. Lighthouse only handles this specific critical error within its 'optimistic_sync_active' state, not directly after the initial 'newPayload' response. Teku does not explicitly model this specific guard from 'process_new_payload_response'. This implies Lighthouse and Teku might not immediately recognize and react to a critical EL status, potentially allowing the CL to continue operating with a compromised or misbehaving EL for longer.
- **Security note**: [CONSENSUS VULN] If the Execution Layer returns a CRITICAL_ERROR status (e.g., database corruption, critical internal failure), the CL needs to immediately halt interaction and flag the EL as unhealthy. Delaying this action (as Lighthouse might by only catching it in optimistic sync) or not explicitly handling it (as Teku's LSG shows) could lead to the CL proposing or validating blocks against an EL that is operating incorrectly, potentially causing a chain split or accepting invalid payloads. A malicious EL could exploit this delay to cause consensus issues.
- **Drop reason**: As a [CONSENSUS VULN] claim, there is no production-code evidence to positively support the alleged vulnerability in deviating clients. The claim is unverifiable.
- **Cited evidence**:
  - lighthouse: `beacon_node/execution_layer/src/engine_api/mod.rs` → `check_optimistic_sync_status` L[]
  - grandine: `eth1_api/src/eth1_api.rs` → `new_payload` L[276, 357]
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `updateEngineState` L[612, 614]

### DROP-54: execute_layer_relation / optimistic_sync

- **Guard**: `OptimisticChainExceedsThreshold`
- **Original severity**: CRITICAL
- **Description**: When the optimistic chain depth exceeds a predefined threshold, clients take different actions. Prysm 'DeferBlockProcessingDueToUnavailableEL', Lighthouse and Lodestar call 'FailForkChoiceUpdateDueToELCriticalError' or 'ReportSyncStalledExecutionClient' and invalidate, Grandine logs and invalidates. Teku only calls 'HaltOptimisticSynchronization' and transitions to a safety check, eventually returning to 'idle' without explicitly invalidating or deferring blocks in the same manner. This might imply a less aggressive error response or a different interpretation of the severity of exceeding the optimistic depth.
- **Security note**: [CONSENSUS VULN] An overly deep optimistic chain indicates a potential EL issue or a network attack. If the CL does not appropriately penalize the EL (e.g., mark offline, defer processing, invalidate blocks) or react strongly enough by halting/resetting its optimistic sync state when the threshold is exceeded, it could continue to build on a potentially invalid chain. This could lead to a chain split if other clients, with stronger reactions, prune the chain, or if the EL eventually proves the chain invalid. An attacker could exploit a weaker response to prolong a chain split or confusion.
- **Drop reason**: As a [CONSENSUS VULN] claim, there is no production-code evidence to positively support the alleged vulnerability in the deviating client. The claim is unverifiable.
- **Cited evidence**:
  - lighthouse: `beacon_node/execution_layer/src/engine_api/mod.rs` → `check_optimistic_sync_status` L[]
  - grandine: `types/src/nonstandard.rs` → `is_optimistic` L[292, 294]
  - teku: `ethereum/executionlayer/src/main/java/tech/pegasys/teku/ethereum/executionlayer/ExecutionClientHandlerImpl.java` → `engineNewPayload` L[108, 125]
  - lodestar: `packages/beacon-node/src/api/impl/beacon/blocks/index.ts` → `getBlockV2` L[519, 520]

### DROP-55: execute_layer_relation / idle

- **Guard**: `Varies depending on client logic`
- **Original severity**: MAJOR
- **Description**: Prysm and Lodestar explicitly decide between 'SendForkChoiceUpdatedToExecutionClient' and 'SendForkChoiceUpdatedWithPayloadAttributes' based on 'PayloadAttributesAreEmpty'. Teku uses 'HasProposerDutyNextSlot' to conditionally call 'PreparePayloadAttributesForEL' before sending 'SendForkChoiceUpdatedToExecutionClient'. Lighthouse and Grandine only show transitions to 'SendForkChoiceUpdatedToExecutionClient' and do not explicitly model a path for 'SendForkChoiceUpdatedWithPayloadAttributes' or the conditions for preparing payload attributes for FCU.
- **Security note**: [LEAD] If Lighthouse or Grandine do not correctly pass payload attributes to 'forkchoiceUpdated' when required (e.g., during block production), it could lead to the Execution Layer not having the necessary information to build on the correct chain, potentially causing a fork or missed blocks. The extent of the impact depends on how these clients internally manage payload attributes if not explicitly shown in the LSG.
- **Drop reason**: lighthouse: no evidence provided; grandine: no evidence provided

### DROP-56: execute_layer_relation / idle

- **Guard**: `Varies`
- **Original severity**: CRITICAL
- **Description**: Teku explicitly performs 'ValidateBlobVersionedHashes' and Grandine checks 'BlobCommitmentCountMatchesPayloadHashes' before sending 'newPayloadV3WithBlobsToExecutionClient'. Prysm, Lighthouse, and Lodestar do not explicitly model this validation step in their LSGs before sending the payload to the EL. While the EL itself performs validation, ensuring consistency on the CL side prevents unnecessary EL calls and potential issues if the EL's validation is bypassed or differs.
- **Security note**: [CONSENSUS VULN] If the CL sends newPayloadV3 with blobs that have invalid KZG commitments or a mismatch between commitment count and payload hashes, and the EL does not fully validate this (or has a bug), the CL might accept a block with invalid blobs. An attacker could exploit this by proposing blocks with malformed blob data. Although the EL is expected to validate, a robust CL client should perform pre-validation to prevent propagating invalid blocks or wasting EL resources. This could lead to a consensus split if some clients accept blocks with invalid blob data due to a lack of CL-side pre-validation, while others (Teku, Grandine) reject them.
- **Drop reason**: prysm: no evidence provided; lighthouse: no evidence provided; lodestar: no evidence provided

### DROP-57: execute_layer_relation / awaiting_new_payload_response

- **Guard**: `ExecutionClientPayloadStatusIsCriticalError`
- **Original severity**: CRITICAL
- **Description**: Prysm, Lodestar, and Grandine (indirectly) immediately react to 'ExecutionClientPayloadStatusIsCriticalError' after a 'newPayload' response by marking the EL offline and calling 'FailForkChoiceUpdateDueToELCriticalError'. Lighthouse only handles this specific critical error within its 'optimistic_sync_active' state, not directly after the initial 'newPayload' response. Teku does not explicitly model this specific guard from 'process_new_payload_response'. This implies Lighthouse and Teku might not immediately recognize and react to a critical EL status, potentially allowing the CL to continue operating with a compromised or misbehaving EL for longer.
- **Security note**: [CONSENSUS VULN] If the Execution Layer returns a CRITICAL_ERROR status (e.g., database corruption, critical internal failure), the CL needs to immediately halt interaction and flag the EL as unhealthy. Delaying this action (as Lighthouse might by only catching it in optimistic sync) or not explicitly handling it (as Teku's LSG shows) could lead to the CL proposing or validating blocks against an EL that is operating incorrectly, potentially causing a chain split or accepting invalid payloads. A malicious EL could exploit this delay to cause consensus issues.
- **Drop reason**: lighthouse: evidence missing valid line range; teku: no evidence provided
- **Cited evidence**:
  - lighthouse: `beacon_node/execution_layer/src/engine_api/mod.rs` → `check_optimistic_sync_status` L[]
  - grandine: `eth1_api/src/eth1_api.rs` → `new_payload` L[276, 357]
  - lodestar: `packages/beacon-node/src/execution/engine/http.ts` → `updateEngineState` L[612, 614]

### DROP-58: execute_layer_relation / el_reconnecting

- **Guard**: `MaxReconnectAttemptsReached`
- **Original severity**: MAJOR
- **Description**: Prysm and Teku explicitly use 'MaxReconnectAttemptsReached' to transition from a reconnecting state to a definitive offline state, indicating a failure to restore EL connection within a reasonable number of attempts. Lighthouse, Grandine, and Lodestar's LSGs do not show an explicit guard for 'MaxReconnectAttemptsReached' to escalate the EL offline state, implying they might retry indefinitely or handle this logic implicitly outside the modeled states.
- **Security note**: [LEAD] While indefinite retries might eventually succeed, a lack of a clear maximum retry limit and escalation mechanism could lead to prolonged periods where the CL is unable to process blocks due to a persistently unavailable EL, without adequately signaling the issue or taking more drastic recovery actions (e.g., restarting the EL, alerting an operator). This could impact node health and block processing reliability, especially in scenarios where the EL is truly unrecoverable without manual intervention.
- **Drop reason**: lighthouse: no evidence provided; grandine: no evidence provided; lodestar: no evidence provided
