# EthAuditor — False Positives, Reclassified & Dropped Diffs

**Generated at**: 2026-05-17T09:44:08.142452+00:00

This file contains B-class diffs excluded from the main report:

- **Rejected** — production code shows the alleged divergence does not exist.
- **Reclassified** — moved to A-class (vocabulary/naming).
- **Dropped (evidence gate)** — evidence cited test/mock code, a non-existent file, or an out-of-range line range; or `[CONSENSUS VULN]` claim lacked any production-code path.

## Rejected Diffs (3)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / updating_peer_status

- **Guard**: `PeerScoreIsBelowThreshold`
- **Original Severity**: MAJOR
- **Description**: Lighthouse actively evaluates PeerScoreIsBelowThreshold and executes BanPeer during the initial sync phase. Prysm, Grandine, Teku, and Lodestar do not explicitly evaluate peer scores or ban misbehaving peers within their main initial sync loops.
- **Rejection Reason**: Evidence proves the claimed missing feature does exist: Prysm actively downscores peers during initial sync, and Lodestar implements peer scoring and bans in its network/peers module, contradicting the claim that they fail to penalize peers.

### FP-2: block_generate / kzg_commitments

- **Guard**: `IsDenebFork`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse, Grandine, Lodestar, and Prysm execute `AttachBlobSidecars`, `PublishBlobSidecars`, and `GenerateKzgCommitments` when assembling and publishing the block. Teku completely lacks this EIP-4844 Blob sidecar handling logic in the block generation workflow.
- **Rejection Reason**: Evidence directly contradicts the claim. Production code in Teku (BlockContainerSignerDeneb.java) explicitly handles Deneb block signing, showing that EIP-4844 Blob sidecar handling logic does exist.

### FP-3: aggregate / aggregate.start

- **Guard**: `SyncCommitteeMessageIsValid`
- **Original Severity**: MAJOR
- **Description**: Grandine evaluates SyncCommitteeMessageIsValid and SyncCommitteeDutyIsKnown within the 'aggregate' workflow. Other clients (Prysm, Lighthouse, Teku, Lodestar) strictly separate sync committee contribution logic from standard attestation aggregation.
- **Rejection Reason**: The diff claims Grandine mixes sync committee duties with standard aggregation, but production code evidence shows Grandine actually uses a dedicated 'sync_committee_agg_pool', strictly separating the concerns like other clients.

## Dropped by Evidence Gate (15)

These findings were silently removed by the deterministic evidence gate. The cited code is in test / mock / generator paths, references a non-existent file, has an out-of-range line number, or is a `[CONSENSUS VULN]` claim with no supporting production-code path.

### DROP-1: initial_sync / fetching_blocks

- **Guard**: `SyncDistanceExceedsThreshold`
- **Original severity**: MAJOR
- **Description**: Grandine, Teku, and Lodestar request beacon blocks and blob sidecars concurrently during range sync (RequestBeaconBlocksByRange, RequestBlobSidecarsByRange). Prysm fetches beacon blocks first, applies state transitions, and only then checks IsDenebFork to request blob sidecars sequentially. Lighthouse does not model blob sidecar requests during initial sync.
- **Security note**: Concurrent fetching of blocks and blobs accelerates sync but could expose the node to bandwidth and memory exhaustion if a malicious peer serves extremely large blob sidecars alongside blocks that ultimately fail validation. Prysm's sequential approach mitigates this by validating blocks before committing resources to blobs.
- **Drop reason**: The finding is unverifiable as the evidence for the deviating client contains only completely unrelated code snippets.
- **Cited evidence**:
  - grandine: `p2p/src/sync_manager.rs` → `build_forward_sync_batches` L[498, 757]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/forward/singlepeer/SyncManager.java` → `isPeerHeadSlotAhead` L[305, 314]

### DROP-2: initial_sync / await_range

- **Guard**: `SyncBatchIsContiguous`
- **Original severity**: CRITICAL
- **Description**: Grandine incrementally executes UpdateHead after processing each contiguous sync batch during the initial sync. Prysm, Lighthouse, Teku, and Lodestar do not update the canonical head until the sync target is verified or the batch is fully checked against the overall chain target.
- **Security note**: [CONSENSUS VULN] Incrementally updating the canonical head during an initial sync before verifying the chain segment up to a trusted finalized checkpoint exposes the node to long-range attacks. An attacker feeding a forged but internally contiguous chain segment can trick the node into adopting a fake head, potentially causing it to serve malicious state via RPC or prematurely vote on a fake chain if it mistakenly believes sync is complete.
- **Drop reason**: Unsupported VULN claim: no production-code path implements the alleged vulnerability in the deviating client.

### DROP-3: initial_sync / fetching_blocks

- **Guard**: `SyncIsStalled`
- **Original severity**: MAJOR
- **Description**: Lighthouse and Grandine execute explicit sync stall handling to restart the sync process when a stall is detected. Teku and Lodestar do not explicitly handle sync stalls in this workflow.
- **Security note**: If a malicious peer intentionally stalls the sync by dropping responses or delaying them indefinitely, clients lacking explicit stall detection and timeout handling may hang in the sync state. This delays their participation in consensus and makes them vulnerable to eclipse attacks.
- **Drop reason**: teku: no evidence provided; lodestar: no evidence provided
- **Cited evidence**:
  - lighthouse: `beacon_node/network/src/sync/custody_backfill_sync/mod.rs` → `start` L[236, 306]
  - grandine: `p2p/src/range_and_root_requests.rs` → `busy_range_peers` L[45, 50]

### DROP-4: regular_sync / idle

- **Guard**: `BlobsAreAvailable`
- **Original severity**: CRITICAL
- **Description**: Teku explicitly evaluates `BlobsAreAvailable` before applying the state transition (`ApplyStateTransition`) during regular block sync. Prysm evaluates `PayloadStatusIsValid` and Lodestar proceeds unconditionally. Not ensuring blobs are available before state transition can lead to premature block acceptance in the Deneb era.
- **Security note**: [CONSENSUS VULN] Missing explicit blob availability checks prior to state transitions can cause a node to accept blocks lacking required data sidecars, potentially leading to consensus stalls or accepting an invalid chain branch.
- **Drop reason**: No valid production-code evidence provided to support the alleged consensus vulnerability and its vulnerable code path.

### DROP-5: regular_sync / fork_choice

- **Guard**: `PayloadStatusIsInvalid`
- **Original severity**: CRITICAL
- **Description**: When the Execution Engine returns an INVALID status, Teku triggers both `InvalidateBlock` and `RollbackToLastValidAncestor`. Prysm handles this by solely triggering `InvalidateBlock`, lacking an explicit state-reversion action in this workflow context.
- **Security note**: [CONSENSUS VULN] Failing to rollback the state to a known-valid ancestor when an execution payload is deemed invalid can leave the consensus client's fork-choice permanently stuck on a bad branch, requiring a node restart or causing a persistent chain stall.
- **Drop reason**: The finding is unverifiable as there is no production code provided that demonstrates the alleged rollback execution path for the consensus vulnerability claim.
- **Cited evidence**:
  - prysm: `beacon-chain/blockchain/receive_block.go` → `validateExecutionOnBlock` L[608, 622]

### DROP-6: checkpoint_sync / validate_anchor

- **Guard**: `WeakSubjectivityCheckFailed`
- **Original severity**: CRITICAL
- **Description**: Grandine completely omits checking whether the fetched checkpoint state falls within the weak subjectivity period. Prysm, Lighthouse, Teku, and Lodestar correctly utilize the `FetchWeakSubjectivityState` action and `WeakSubjectivityCheckFailed` guard to enforce the weak subjectivity period limit.
- **Security note**: [CONSENSUS VULN] Missing weak subjectivity checks bypass the primary defense against long-range attacks. A malicious checkpoint sync endpoint could provide an ancient, finalized state from an attacker-controlled fork, causing Grandine to initialize its fork-choice on a completely divergent and malicious chain, leading to severe consensus failure.
- **Drop reason**: Unsupported CONSENSUS VULN claim; production evidence does not demonstrate the alleged vulnerable code path in the deviating client.
- **Cited evidence**:

### DROP-7: checkpoint_sync / validate_anchor

- **Guard**: `VerifyCheckpointStateRoot`
- **Original severity**: CRITICAL
- **Description**: Teku does not invoke the `VerifyCheckpointStateRoot` action during anchor state validation. Prysm, Lighthouse, Grandine, and Lodestar all explicitly verify that the fetched checkpoint state's root cryptographically matches the state root expected by the corresponding block header.
- **Security note**: [CONSENSUS VULN] A missing state root verification allows a malicious checkpoint provider to supply a block header and a completely modified beacon state that do not match. If the client initializes its anchor state with manipulated balances or validator registries without verifying the `state_root` in the block, it will fork immediately and accept invalid blocks.
- **Drop reason**: Unsupported CONSENSUS VULN claim; evidence fails to provide the vulnerable code path where the check is allegedly missing in Teku.
- **Cited evidence**:

### DROP-8: checkpoint_sync / backfill

- **Guard**: `BackfillIsComplete`
- **Original severity**: MAJOR
- **Description**: Grandine's checkpoint sync workflow terminates without attempting to backfill historical blocks to genesis (`BackfillHistoricalBlocks` action). Prysm, Lighthouse, Teku, and Lodestar transition into a background or synchronous backfill loop after initializing the anchor state to retrieve missing historical block data.
- **Security note**: [LEAD] Missing historical backfill means the node will be permanently unable to serve historical RPC requests. While it can still participate in active consensus starting from the checkpoint, it weakens the network's overall data availability for bootstrapping peers.
- **Drop reason**: The finding is unverifiable as the evidence for the deviating client is completely unrelated to the claim.
- **Cited evidence**:

### DROP-9: attestation_generate / check_doppelganger

- **Guard**: `DoppelgangerDetected`
- **Original severity**: CRITICAL
- **Description**: Lighthouse uniquely performs a doppelganger check during the generation loop, but the transition proceeds to `produce_data` when `DoppelgangerDetected` is true. Other clients omit this check during generation. Proceeding when a doppelganger is detected defeats the protection.
- **Security note**: [CONSENSUS VULN] If Lighthouse continues to produce and sign attestations when a doppelganger (duplicate active validator) is detected, it will invariably lead to equivocation and slashing. It should abort generation instead.
- **Drop reason**: No production-code snippet implements the alleged vulnerable code path; evidence shows Lighthouse accurately enforces doppelganger protection.
- **Cited evidence**:
  - lighthouse: `validator_client/lighthouse_validator_store/src/lib.rs` → `sign_attestation` L[762, 763]

### DROP-10: attestation_generate / receive

- **Guard**: `AttestationIsDuplicate`
- **Original severity**: MAJOR
- **Description**: Prysm's `attestation_generate` workflow is structured around receiving, deduplicating (`AttestationIsDuplicate`), and indexing incoming attestations, completely lacking the local validator duties, delay, and generation loop implemented by Lighthouse, Grandine, Teku, and Lodestar.
- **Security note**: [LEAD] Prysm appears to conflate attestation generation with network-side attestation processing and indexing. This is primarily an architectural or LSG modeling divergence.
- **Drop reason**: prysm: snippet does not mention any claim keyword (checked 27 tokens from guard/description). Likely an unrelated source location stitched into the finding.
- **Cited evidence**:
  - prysm: `beacon-chain/operations/attestations/kv/unaggregated.go` → `SaveUnaggregatedAttestation` L[24, 29]

### DROP-11: attestation_generate / sign

- **Guard**: `AttestationIsNotSlashable`
- **Original severity**: MAJOR
- **Description**: Lighthouse and Teku execute slashing protection steps closer to the signing phase inside the generation workflow, whereas Grandine and Lodestar omit this action in their generation workflows, relying entirely on isolated signing modules.
- **Security note**: [LEAD] Omitting the atomic slashing protection database update in the generation loop places the entirety of the self-slashing prevention burden on isolated signing modules, which is an architectural difference rather than a direct vulnerability.
- **Drop reason**: grandine: no evidence provided; lodestar: no evidence provided
- **Cited evidence**:
  - lighthouse: `validator_client/lighthouse_validator_store/src/lib.rs` → `sign_attestation` L[765, 766]
  - teku: `validator/client/src/main/java/tech/pegasys/teku/validator/client/loader/SlashingProtectionLogger.java` → `createOutdatedSigningRecordClassifier` L[153, 164]

### DROP-12: block_generate / payload_requested

- **Guard**: `LocalPayloadIsMoreProfitable`
- **Original severity**: MAJOR
- **Description**: Lodestar explicitly evaluates `LocalPayloadIsMoreProfitable` to conditionally fallback to a locally built execution payload even when a builder bid is received. Lighthouse and Grandine only fallback unconditionally on `BuilderApiTimeout` or `BuilderCircuitBreakerTripped` without checking relative profitability.
- **Security note**: Failing to check local profitability against builder bids leaves validators vulnerable to adversarial builders who submit valid but extremely low-value bids to grief the validator or manipulate chain value extraction.
- **Drop reason**: The finding is unverifiable; the provided production code snippets for the baseline client (Lodestar) do not demonstrate the claimed profitability check.

### DROP-13: block_generate / optimistic_check

- **Guard**: `BlockIsOptimistic`
- **Original severity**: MAJOR
- **Description**: Teku explicitly evaluates `NodeIsSyncing` and `BlockIsOptimistic` and aborts block generation if either is true. Prysm, Lighthouse, Grandine, and Lodestar do not perform these sync and optimistic execution guards within the block generate workflow.
- **Security note**: Proposing a block on top of an unverified (optimistic) state can lead to building on an invalid execution payload. If the execution client subsequently marks the parent block as INVALID, the new block is orphaned and the validator has wasted its proposal.
- **Drop reason**: Finding is unverifiable; the provided code completely lacks the specific optimistic sync guards claimed for the baseline client.
- **Cited evidence**:
  - teku: `beacon/validator/src/main/java/tech/pegasys/teku/validator/coordinator/ValidatorApiHandler.java` → `createBlock` L[384, 386]

### DROP-14: block_generate / unblind

- **Guard**: `PayloadStatusIsValid`
- **Original severity**: MINOR
- **Description**: Grandine checks PayloadStatusIsValid before publishing the unblinded block. Prysm and Lodestar skip this status check, immediately applying UnblindBlock and publishing when utilizing MEV-Boost payloads.
- **Security note**: Failing to verify the validity of the payload from a builder prior to signing and publishing could result in the validator signing an invalid execution payload. This leads to the block being rejected and affects the validator's reputation score on the network.
- **Drop reason**: grandine: snippet does not mention any claim keyword (checked 29 tokens from guard/description). Likely an unrelated source location stitched into the finding.
- **Cited evidence**:
  - grandine: `block_producer/src/misc.rs` → `hash_tree_root` L[57, 62]

### DROP-15: execute_layer_relation / on_execution_payload_result

- **Guard**: `PayloadStatusIsAccepted`
- **Original severity**: MAJOR
- **Description**: Teku lacks explicit handling for the `ACCEPTED` payload status in this workflow, whereas Prysm, Lighthouse, Grandine, and Lodestar explicitly handle it by triggering `UpdateOptimisticHead`. The `ACCEPTED` status is returned by the EL when it does not yet have the parent block but the payload is structurally valid.
- **Drop reason**: Finding is unverifiable: no valid production evidence demonstrates the invocation of UpdateOptimisticHead for the ACCEPTED status.
- **Cited evidence**:
  - prysm: `beacon-chain/execution/engine_client.go` → `NewPayload` L[142, 202]
  - lighthouse: `beacon_node/execution_layer/src/engine_api/json_structures.rs` → `from` L[884]
  - lodestar: `packages/beacon-node/src/execution/engine/utils.ts` → `getExecutionEngineStateForPayloadStatus` L[163, 184]
