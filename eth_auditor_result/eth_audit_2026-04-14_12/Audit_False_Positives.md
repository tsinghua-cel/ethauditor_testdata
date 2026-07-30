# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-04-14T12:09:48.663756+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (24)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / determining_sync_state

- **Guard**: `IsCheckpointSyncRequired`
- **Original Severity**: MAJOR
- **Description**: Teku explicitly integrates a 'checkpoint_sync' state, initiated from 'determining_sync_state' if 'IsCheckpointSyncRequired'. Other clients (Prysm, Lighthouse, Grandine, Lodestar) do not explicitly model a dedicated 'checkpoint_sync' state within their 'initial_sync' workflow, although they may use checkpoint sync internally as part of their initial sync logic.
- **Rejection Reason**: The evidence for Teku does not support the existence of a dedicated 'checkpoint_sync' state, which is the core deviation claimed by this diff. Evidence for Prysm, Lighthouse, Grandine, and Lodestar confirms they do not have such a dedicated state, supporting the non-deviating part of the description, but the primary deviation is unverified.

### FP-2: regular_sync / Optimistic Block Handling

- **Guard**: `Optimistic Block Processing Logic`
- **Original Severity**: CRITICAL
- **Description**: Grandine and Teku do not show explicit states or guards for handling optimistic blocks in the `regular_sync` workflow. Prysm, Lighthouse, and Lodestar have dedicated logic (`handling_optimistic_block`, `IsBlockOptimistic` guards, `PayloadStatusIsInvalid` handling) to manage the optimistic state, including confirming, reverting, or halting sync based on execution client feedback.
- **Rejection Reason**: Evidence for Grandine and Teku clearly shows explicit optimistic block processing logic, including checks for optimistic status and integration of optimistic payload execution, directly contradicting the diff's claim that these clients lack such logic.

### FP-3: regular_sync / Fork Choice Update

- **Guard**: `Proposer Boost Application`
- **Original Severity**: MAJOR
- **Description**: Lighthouse and Lodestar apply `ProposerBoost` (Lighthouse: `ApplyProposerBoost` on `IsTimelyBlockForProposerBoost`, Lodestar: `ApplyProposerBoost` on `IsTimelyBlock`) during fork choice updates. Prysm, Grandine, and Teku do not explicitly list `ApplyProposerBoost` as an action during regular fork choice updates in this workflow.
- **Rejection Reason**: Evidence for Prysm and Grandine clearly shows explicit application of proposer boost logic within their fork choice updates, directly contradicting the diff's claim that they lack this feature. While Teku's evidence supports its absence, the widespread presence among the listed "deviating" clients invalidates the overall diff.

### FP-4: regular_sync / Attestation Validation/Buffering

- **Guard**: `Immediate Fork Choice Update for Individual Attestations`
- **Original Severity**: MAJOR
- **Description**: Prysm and Lodestar explicitly apply attestation votes to fork choice (`ApplyAttestationToForkChoice`, `ProcessAttestationInForkChoice`) immediately after validating and buffering individual attestations. Lighthouse, Grandine, and Teku do not show this explicit fork choice update for individual attestations at this stage, implying it might be batched or handled later.
- **Rejection Reason**: Evidence for Lighthouse and Teku clearly demonstrates that they *do* explicitly apply individual attestation votes to fork choice, directly contradicting the diff's claim that they lack this feature. Additionally, Prysm, claimed to have the feature, is shown to delay attestation application, further undermining the diff's accuracy.

### FP-5: regular_sync / Attestation Validation/Buffering

- **Guard**: `Specific Attestation Punishment Action`
- **Original Severity**: MAJOR
- **Description**: Grandine has an action `PunishInvalidGossipAttestation` for invalid attestations, which is a more specific action than just `PenalizeGossipPeer` seen in Prysm and Lighthouse, or `DecreasePeerScore` in Lodestar. Teku drops the message.
- **Rejection Reason**: Evidence for Grandine explicitly states the absence of a specific `PunishInvalidGossipAttestation` action, directly contradicting the diff's claim that Grandine has this feature.

### FP-6: regular_sync / Aggregate Attestation Validation

- **Guard**: `Immediate Fork Choice Update for Aggregate Attestations`
- **Original Severity**: CRITICAL
- **Description**: Prysm and Lodestar explicitly apply aggregate attestation votes to fork choice (`ApplyAttestationToForkChoice`, `ProcessAttestationInForkChoice`) after validating and adding to pool. Lighthouse, Grandine, and Teku do not show this explicit fork choice update for aggregate attestations at this stage.
- **Rejection Reason**: Evidence for Lighthouse and Teku clearly demonstrates that they *do* explicitly apply aggregate attestation votes to fork choice, directly contradicting the diff's claim that they lack this feature. Additionally, Prysm, claimed to have the feature, is shown to delay attestation application, further undermining the diff's accuracy.

### FP-7: regular_sync / Blob Sidecar Validation/Buffering

- **Guard**: `Immediate Blob Sidecar Persistence to DB`
- **Original Severity**: MAJOR
- **Description**: Lighthouse explicitly persists blob sidecars to DB (`PersistBlobSidecarsToDB`) immediately after validation. Other clients (Prysm, Grandine, Teku, Lodestar) buffer/cache or queue orphan blob sidecars, but do not explicitly show immediate persistence to DB in this workflow.
- **Rejection Reason**: While Lighthouse's evidence confirms immediate blob sidecar persistence, Prysm's evidence (including external search) indicates that Prysm *does* persist blob sidecars to DB, contradicting the diff's claim that it does not. This inaccuracy invalidates the overall diff.

### FP-8: regular_sync / Data Column Sidecar Gossip Processing

- **Guard**: `Data Column Sidecar Processing Logic`
- **Original Severity**: CRITICAL
- **Description**: Prysm, Grandine, and Teku do not show any explicit states or guards for processing Data Column Sidecars in the `regular_sync` workflow. Lighthouse and Lodestar do, including checks like `IsGossipDataColumnSidecar` / `GossipDataColumnSidecarIsValid` and actions like `CacheDataColumnSidecar` / `PersistDataColumnSidecarsToDB`.
- **Rejection Reason**: Evidence for Prysm and Grandine clearly demonstrates extensive logic for Data Column Sidecar processing, directly contradicting the diff's claim of its absence. Teku's evidence also shows partial support for Data Column Sidecar handling, further invalidating the diff.

### FP-9: regular_sync / Other Gossip Processing

- **Guard**: `Explicit Processing of Other Critical Gossip Messages`
- **Original Severity**: CRITICAL
- **Description**: Prysm, Teku, and Lodestar do not explicitly show dedicated states or guards for processing gossip messages like Attester Slashings, Proposer Slashings, Voluntary Exits, BLS to Execution Changes, or Light Client Updates directly from the gossip network in their `regular_sync` workflow. Lighthouse and Grandine have explicit states/guards for these message types, processing them from gossip.
- **Rejection Reason**: Evidence for Prysm shows explicit `GossipTypeMapping` entries for Light Client Updates, demonstrating dedicated processing for at least some of the "other critical gossip messages" directly from the gossip network, which contradicts the diff's claim of absence for Prysm. While Teku and Lodestar's evidence supports the diff, Prysm's presence invalidates the overall claim for the listed deviants.

### FP-10: checkpoint_sync / checkpoint_sync.fetching_checkpoint

- **Guard**: `TRUE`
- **Original Severity**: MAJOR
- **Description**: Teku handles general checkpoint fetch failures with a 'TRUE' guard, leading to 'ReportCheckpointSyncError', 'ReportCheckpointSyncFailureToUser', 'RetryCheckpointFetch', without explicitly checking 'MaxCheckpointRetriesReached' in this specific transition as Lighthouse and Grandine do. Lodestar separates retry logic into a dedicated 'retry_fetch' state.
- **Rejection Reason**: The diff claims Lighthouse and Grandine *do* check `MaxCheckpointRetriesReached`. However, Grandine's evidence explicitly states this check is ABSENT, directly contradicting the diff's baseline description. Evidence for the deviating clients (Teku and Lodestar) is also ABSENT, meaning their specific deviations cannot be confirmed. Due to the contradiction in the baseline, the diff's premise is flawed and cannot be confirmed.

### FP-11: checkpoint_sync / checkpoint_sync.sync_forward

- **Guard**: `IsSyncStalled`
- **Original Severity**: MAJOR
- **Description**: Teku transitions directly to the 'failed' state upon 'IsSyncStalled'. Prysm resets the range sync and transitions to 'stalled' (which can lead to re-fetching). Grandine and Lodestar implement more active peer management by penalizing stalled peers ('PenalizeStalledPeer', 'PenalizeRangeSyncPeer'), selecting new peers ('SelectNewRangeSyncPeer'), or entering an 'await_peers' state, before potentially failing or retrying.
- **Rejection Reason**: The diff claims Grandine and Lodestar implement 'active peer management' on `IsSyncStalled`. However, Grandine's evidence explicitly states it 'does not confirm the described behavior for Grandine', and Lodestar's evidence also finds the 'specific sophisticated peer management... not supported'. These direct contradictions for the deviating clients mean the diff's claims are unsubstantiated and incorrect.

### FP-12: checkpoint_sync / checkpoint_sync.backfill_in_progress

- **Guard**: `BackfillSyncIsStalled`
- **Original Severity**: MAJOR
- **Description**: Grandine and Lodestar implement highly granular and proactive peer management during backfill failures, including 'PenalizeBatchPeer', 'SwitchSyncPeerForBatch', 'DecreasePeerScore', 'RetryBatchWithNewPeer', 'DiscardInvalidBlockBatch'. Prysm, Lighthouse, and Teku have simpler responses like 'ResetBackfillSync' or 'StopBackfill' and transition to a stalled/failed state without explicit peer switching or batch retries.
- **Rejection Reason**: The diff claims Grandine and Lodestar implement 'highly granular and proactive peer management' during backfill failures. Grandine's evidence explicitly states this contradicts the diff's claim. Lodestar's evidence also finds no support for these specific, granular peer management actions. Lighthouse's evidence supports its 'simpler response' as a non-deviating client. Due to the direct contradictions for the deviating clients, the diff cannot be confirmed.

### FP-13: checkpoint_sync / checkpoint_sync.backfill_validating

- **Guard**: `RangeSyncBlobKzgProofIsInvalid`
- **Original Severity**: CRITICAL
- **Description**: Grandine explicitly includes 'RangeSyncBlobKzgProofIsInvalid' as a guard in its 'backfill_validating' state, leading to 'VerifyBlobKzgProofs', 'PenalizeBatchPeer', and 'ReportRangeSyncError'. Other clients do not explicitly model this specific guard and associated actions during backfill validation, although blob validation would likely be part of general batch processing.
- **Rejection Reason**: The diff claims Grandine explicitly includes `RangeSyncBlobKzgProofIsInvalid` as a guard. Grandine's evidence explicitly states this contradicts the diff's claim. Evidence from other clients (Lighthouse, Lodestar, Prysm, Teku) is consistent with them not explicitly modeling this specific guard. Since the core claim for the deviating client is directly contradicted, the diff cannot be confirmed.

### FP-14: checkpoint_sync / checkpoint_sync.completion

- **Guard**: `TRUE`
- **Original Severity**: MAJOR
- **Description**: Lighthouse uniquely performs 'FinalizeSyncAndSwitchToGossip' upon successful sync completion. This action is not explicitly present in the other clients' completion states.
- **Rejection Reason**: The diff claims Lighthouse uniquely performs 'FinalizeSyncAndSwitchToGossip'. However, the provided code evidence for Lighthouse is entirely irrelevant and does not show this unique action. While evidence for other clients is consistent with not having this action, the primary claim for the deviating client itself is not substantiated by any evidence. Therefore, the diff cannot be confirmed.

### FP-15: attestation_generate / attestation_generate.checking_beacon_node_sync

- **Guard**: `BeaconNodeIsSyncedForAttestation`
- **Original Severity**: MAJOR
- **Description**: Grandine explicitly checks 'AttestationTargetEpochIsTimely' and 'BeaconNodeIsSyncedForAttestation' before fetching attestation data. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not show an explicit state or guard for these checks at this stage, potentially relying on the attestation data fetch to implicitly fail or return invalid data if the node is unsynced or data is untimely.
- **Rejection Reason**: The diff claims Grandine explicitly checks beacon node sync, but Grandine's evidence explicitly states this guard is 'ABSENT'. Lighthouse's evidence shows it performs beacon node sync checks in other critical operations, indicating the capability exists even if not an explicit guard at this exact stage for attestation. The core premise of the diff is disproven by Grandine's own evidence.

### FP-16: attestation_generate / attestation_generate.sign_attestation

- **Guard**: `SlotAlreadySigned`
- **Original Severity**: CRITICAL
- **Description**: Lodestar includes 'SlotAlreadySigned' as a guard in its 'sign_attestation' state, transitioning to 'done_duplicate_sign' if true. This check occurs *after* the 'SignAttestation' action. In contrast, Teku's 'HasAlreadyAttested' check happens *before* signing. Prysm, Lighthouse, and Grandine's slashing protection actions are expected to prevent double-signing, but Lodestar's explicit post-signing check represents a different timing and granularity.
- **Rejection Reason**: The diff claims Lodestar includes a 'SlotAlreadySigned' guard *after* the signing action, but Lodestar's evidence explicitly states this specific post-signing check is 'ABSENT'. Evidence for other clients also confirms the absence of such a post-signing guard. The core premise of the diff regarding Lodestar's unique post-signing check is not supported by the evidence.

### FP-17: block_generate / block_generate.request_builder_bid

- **Guard**: `BuilderFallbackIsEnabled`
- **Original Severity**: MAJOR
- **Description**: Grandine explicitly checks the 'BuilderFallbackIsEnabled' guard as a condition to fallback to local payload if builder bid fetching fails. Other clients (Prysm, Lighthouse, Teku, Lodestar) manage fallback primarily based on builder API errors or circuit breaker status, without an explicit 'BuilderFallbackIsEnabled' guard in this specific transition.
- **Rejection Reason**: Grandine's evidence indicates the explicit 'BuilderFallbackIsEnabled' guard is absent, contradicting the diff's description of Grandine as the deviating client having this feature. Other clients' evidence also confirms the absence of such a guard.

### FP-18: block_generate / block_generate.await_local_payload

- **Guard**: `ExecutionPayloadIsReady`
- **Original Severity**: MAJOR
- **Description**: After the local execution payload is ready, Lighthouse sends another 'SendEngineGetPayloadV4' request and initiates 'MonitorExecutionPayloadBuilding'. Prysm, Grandine, Teku, and Lodestar directly proceed to block assembly or operation collection without these additional actions upon payload readiness.
- **Rejection Reason**: Lighthouse's own evidence does not demonstrate the described actions ('SendEngineGetPayloadV4' and 'MonitorExecutionPayloadBuilding'), contradicting the diff's claim. Evidence from other clients confirms the absence of these actions in their implementations.

### FP-19: block_generate / block_generate.assemble_blinded_block

- **Guard**: `BlockInputIsFullyAvailable`
- **Original Severity**: CRITICAL
- **Description**: For blinded blocks from a builder, Lighthouse's 'assemble_blinded_block' does not explicitly list actions to 'GenerateKzgCommitments' or 'AttachBlobSidecars'. This implies that Lighthouse assumes these are fully provided and valid within the builder's payload. Other clients (Prysm, Grandine, Lodestar) have more explicit steps for handling blob sidecars and KZG commitments, even for builder blocks (e.g., Prysm's 'unblind_block' includes 'UnblindBlobSidecars', Grandine's 'assembling_blinded_block' transitions to 'compute_kzg_commitments' which calls 'GenerateBlobSidecars').
- **Rejection Reason**: While Lighthouse's evidence confirms its described behavior (lack of explicit handling), Grandine's evidence contradicts its classification as a non-deviating client with explicit steps. This indicates the diff's grouping of clients is inaccurate.

### FP-20: block_generate / block_generate.sign_block

- **Guard**: `IsValidatorKeyPresentForProposer`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse performs 'CheckAndInsertBlockSlashingProtection' as an action within its 'sign_block' and 'sign_blinded_block' states, implying the check occurs during or just before signing. In contrast, Prysm, Grandine, Teku, and Lodestar have a distinct slashing protection check state that precedes the block signing state, ensuring the block is deemed non-slashable before any signing attempt.
- **Rejection Reason**: Lighthouse's own evidence does not confirm the described deviation of performing slashing protection within or immediately before signing. Evidence from other clients consistently supports their non-deviating behavior (separate, preceding slashing checks), but this does not confirm Lighthouse's deviation.

### FP-21: block_generate / block_generate.publish_block

- **Guard**: `TRUE`
- **Original Severity**: MAJOR
- **Description**: Teku and Lodestar explicitly list 'PublishBlobSidecars' as an action alongside 'PublishBlock' in their final publishing state. Prysm, Lighthouse, and Grandine do not explicitly list 'PublishBlobSidecars' as a separate action in their final publishing state, implying it's either handled implicitly within 'PublishBlock' or through earlier, separate actions (e.g., Prysm's 'UnblindBlobSidecars').
- **Rejection Reason**: Teku's evidence directly contradicts its classification as a non-deviating client explicitly listing 'PublishBlobSidecars'. Lodestar's evidence for this point was also irrelevant. While deviating clients' (Prysm, Lighthouse, Grandine) evidence supported their described behavior, the lack of confirmation and contradiction from non-deviating clients undermines the overall diff.

### FP-22: aggregate / subscribing_to_aggregator_subnet

- **Guard**: `!IsAggregatorSubnetAssigned`
- **Original Severity**: MAJOR
- **Description**: Prysm explicitly checks '!IsAggregatorSubnetAssigned' before subscribing to the subnet and logs an error if true. Lighthouse, Grandine, and Lodestar do not have this explicit negative check, implying they either proceed directly with 'SubscribeToAggregatorSubnet' or handle the assignment failure implicitly within the subscription action.
- **Rejection Reason**: Prysm's evidence indicates the absence of an explicit `!IsAggregatorSubnetAssigned` check before subnet subscription, directly contradicting the diff's claim that Prysm has this check. All other clients also confirm its absence.

### FP-23: aggregate / collecting_attestations

- **Guard**: `TRUE`
- **Original Severity**: MAJOR
- **Description**: Prysm explicitly calls 'HandleMissingAttestationData' if 'AttestationsCollected' is false after attempting to collect attestations. Lighthouse, Grandine, and Lodestar do not have this explicit action at this point; they either clear collected attestations or move to general error handling without a specific action for 'missing attestation data'.
- **Rejection Reason**: Prysm's evidence indicates the absence of an explicit 'HandleMissingAttestationData' action, directly contradicting the diff's claim that Prysm has this specific error handling. All other clients also confirm its absence.

### FP-24: aggregate / signing_aggregate

- **Guard**: `IsAggregateSlashingProtected`
- **Original Severity**: CRITICAL
- **Description**: Lodestar includes an explicit 'UpdateSlashingProtection' action after signing an aggregate. Prysm and Lighthouse only list 'RecordAggregateAndProofSlashingProtection', which might be a less comprehensive update. Grandine only lists 'SignAggregateAndProof', implying even less explicit slashing protection management at this point.
- **Rejection Reason**: Lodestar's evidence explicitly states the absence of an 'UpdateSlashingProtection' action after signing an aggregate, directly contradicting the diff's claim that Lodestar includes this action. While other clients' specific slashing protection mechanisms are described, the core deviation for Lodestar is unconfirmed.
