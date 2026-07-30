# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-06-03T13:50:46.910254+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (12)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / init

- **Guard**: `TRUE (no-op entry)`
- **Original Severity**: CRITICAL
- **Description**: Prysm, Teku, and Lodestar have a trivial init→done transition (TRUE guard, no actions). Lighthouse and Grandine have rich multi-state sync workflows with WeakSubjectivityCheck, checkpoint retry loops, peer discovery, batch downloading, blob verification, EL payload validation, backfill, and chain reorganization. This is a massive architectural divergence: majority clients (3/5) model initial_sync as a no-op, while minority (2/5) have the full sync protocol logic.
- **Rejection Reason**: The diff claims Prysm, Teku, and Lodestar have a trivial no-op init→done transition with TRUE guard. However, Prysm's sub-agent found a full initial-sync package (beacon-chain/sync/initial-sync/) with blocks_queue, service states, and batch processing logic. Teku's sub-agent notes its SyncManager has peer selection, batch downloading, and block importing. Lodestar's sub-agent confirms it IS listed as deviating but the evidence shows generic utilities only. The core claim that 3/5 clients model initial_sync as a no-op is a modeling artifact of the LSG representation, not actual implementation divergence. All five clients have operational initial sync workflows. This is a false positive driven by incomplete modeling of Prysm/Teku/Lodestar states.

### FP-2: initial_sync / init

- **Guard**: `WeakSubjectivityCheckFailed action difference`
- **Original Severity**: MAJOR
- **Description**: Both Lighthouse and Grandine handle WeakSubjectivityCheckFailed → init (retry). Lighthouse additionally includes [DecreasePeerScore] in this transition. Grandine also includes [DecreasePeerScore]. Both are aligned here. No divergence.
- **Rejection Reason**: The diff itself states 'Both Lighthouse and Grandine handle WeakSubjectivityCheckFailed → init (retry). Lighthouse additionally includes [DecreasePeerScore] in this transition. Grandine also includes [DecreasePeerScore]. Both are aligned here. No divergence.' The deviating client list is empty. Lighthouse and Prysm sub-agents confirm both clients have DecreasePeerScore in this transition. All sub-agents agree there is no divergence. This should never have been classified as a B-class diff — it's a non-diff that confirms alignment between clients.

### FP-3: checkpoint_sync / checkpoint_sync.vuln_corrupt_local_state_fallback

- **Guard**: `LocalStateCorrupt`
- **Original Severity**: MAJOR
- **Description**: Grandine has a unique vulnerability state 'vuln_corrupt_local_state_fallback' that triggers when 'LocalStateCorrupt' and executes 'FallBackToRemoteCheckpointSilently'. This is a security-relevant design choice: if local state is detected as corrupt, Grandine silently falls back to a remote checkpoint source without notifying the operator or performing additional safety checks. No other client explicitly models this pattern. This silent fallback could be exploited by an attacker who corrupts a node's local database (e.g., via disk manipulation or carefully crafted data) to force the client onto an attacker-controlled checkpoint source.
- **Rejection Reason**: All sub-agents report ABSENT for this pattern. Grandine sub-agent explicitly found no LocalStateCorrupt guard, no vuln_corrupt_local_state_fallback state, and no FallBackToRemoteCheckpointSilently action in the provided code. Lighthouse, Prysm, Teku also have no evidence of this pattern. The 'vuln_corrupt_local_state_fallback' appears to be entirely a modeling construct in the LSG with no corresponding code implementation in any client. This is a pure LSG artifact, not a real code vulnerability.

### FP-4: checkpoint_sync / checkpoint_sync.vuln_checkpoint_root_race

- **Guard**: `RaceConditionOnCheckpointRoot`
- **Original Severity**: CRITICAL
- **Description**: Grandine has a unique vulnerability state 'vuln_checkpoint_root_race' with guard 'RaceConditionOnCheckpointRoot' and action 'PersistInconsistentBlockRoot', which proceeds directly to anchor_initialization. This models a race condition where the checkpoint block root changes between validation and persistence, allowing an inconsistent block root to be persisted. No other client models this race condition. This could cause the client to anchor on a block with a mismatched root, leading to a divergent chain state.
- **Rejection Reason**: All sub-agents report ABSENT for the RaceConditionOnCheckpointRoot pattern. Grandine sub-agent explicitly notes that load_state_and_blocks_from_checkpoint in storage.rs compares requested vs computed block roots and would error on mismatch. There is no PersistInconsistentBlockRoot action. Lighthouse uses anchor_info with compare_and_set_anchor_info for atomic updates. The LSG model's 'vuln_checkpoint_root_race' path has no corresponding code evidence in any client. Grandine's actual code performs root comparison and would error, not persist inconsistent roots.

### FP-5: block_generate / verify_signature

- **Guard**: `Vuln_MissingBlockSignature`
- **Original Severity**: CRITICAL
- **Description**: Prysm has a dedicated 'vuln_skip_sigverify' path that bypasses BLS signature verification entirely via guard Vuln_MissingBlockSignature -> BypassValidation, proceeding directly to broadcast_import. No other client (Grandine, Teku, Lodestar) has an equivalent bypass. Grandine's vuln_randao_cache_reuse still performs signing; Teku always verifies via VerifyBlsSignature; Lodestar always signs via SignBlock in sign_block state. This creates a Prysm-unique path where an unsigned or improperly signed block could be broadcast and imported.
- **Rejection Reason**: All 5 sub-agents confirm Prysm is the only client with the vuln_skip_sigverify path. However, Prysm's own sub-agent explicitly refutes this: Prysm's errMissingBlockSignature is a defined error (roblob.go), BuildSignedBeaconBlock requires a signature parameter (factory.go), and the main proposer flow handles signing. The Vuln_MissingBlockSignature guard is a workflow modeling artifact—NOT an actual code branch. No code evidence shows Prysm can bypass BLS signature verification in production. The path 'vuln_skip_sigverify -> broadcast_import' does not correspond to a real execution path. This is a false positive from the workflow model.

### FP-6: block_generate / broadcast_block

- **Guard**: `TRUE`
- **Original Severity**: CRITICAL
- **Description**: Grandine and Teku both call ExecuteStateTransition during or after broadcast (Grandine in broadcast_block, Teku in broadcast_block). Prysm calls ImportBlockLocally in broadcast_import and UpdateForkChoice in respond. Lodestar does NOT call ExecuteStateTransition or ImportBlockLocally during broadcast — it only calls PublishBlobSidecars then proceeds to done. This means Lodestar may broadcast the block without performing the local state transition first.
- **Rejection Reason**: Lodestar sub-agent confirms this as PRESENT, but the claim that Lodestar does NOT call ExecuteStateTransition or ImportBlockLocally during broadcast is misleading. Lodestar's sub-agent states: 'The state transition is computed earlier (in computeNewStateRoot) but the block is not locally imported as part of broadcast.' This means Lodestar DOES perform the state transition—just before broadcast, not during. The diff conflates 'during broadcast' with 'before broadcast.' The consensus vuln claim that Lodestar would propagate invalid blocks is false: Lodestar computes the new state root and validates the execution payload before broadcasting. The architectural ordering (validate-then-broadcast vs validate-during-broadcast) is different but both validate.

### FP-7: block_generate / done

- **Guard**: `PayloadStatusIsInvalid / PayloadStatusIsSyncing`
- **Original Severity**: CRITICAL
- **Description**: Grandine's update_fork_choice has a PayloadStatusIsInvalid guard leading to done_el_invalid with actions InvalidateBlock, RollbackToLastValidAncestor — i.e., it validates payload status AFTER updating fork-choice. Teku's build_local_payload validates PayloadStatusIsInvalid BEFORE block assembly, with InvalidateBlock, RollbackToLastValidAncestor, InvalidateDescendants. Prysm and Lodestar do not model PayloadStatusIsInvalid at all in block_generate. Grandine's ordering (update fork-choice first, then check payload status) is dangerous.
- **Rejection Reason**: Grandine sub-agent reports ABSENT: 'No specific code evidence was found supporting this claim about Grandine's update_fork_choice state having PayloadStatusIsInvalid guard leading to done_el_invalid. The evidence provided is generic type mapping code (WithStatus::map).' No other sub-agent found evidence of this dangerous ordering in Grandine. The diff appears to describe a workflow model construct (update_fork_choice -> done_el_invalid with PayloadStatusIsInvalid guard) that does not correspond to Grandine's actual code behavior. Grandine's WithStatus type tracks payload status but this does not prove the claimed dangerous ordering exists.

### FP-8: block_generate / check_duties

- **Guard**: `ExecutionEngineDisconnected`
- **Original Severity**: MAJOR
- **Description**: When ExecutionEngineDisconnected fires in check_duties, Grandine performs DecreasePeerScore and transitions to done_skip_slot. The DecreasePeerScore action is unique to Grandine in this context — no other client penalizes peers when the local EL disconnects during duty checking. This is likely a modeling error (should not penalize peers for local failures), but if real, it creates an asymmetry.
- **Rejection Reason**: Grandine sub-agent reports ABSENT: 'No code evidence confirms Grandine penalizes peers on local EL disconnection. This may be a modeling artifact in the workflow graph rather than actual code behavior.' All other sub-agents confirm the DecreasePeerScore-on-EL-disconnect behavior is absent in their clients. The diff's own note says this is 'likely a modeling error (should not penalize peers for local failures).' Without concrete code evidence showing Grandine actually decreases peer scores on local EL disconnect, this should be rejected as a workflow model artifact.

### FP-9: aggregate / publish

- **Guard**: `BeaconNodeIsReachable`
- **Original Severity**: MAJOR
- **Description**: Grandine explicitly checks BeaconNodeIsReachable before publishing, with a fallback to vuln_publish_fail (silent drop). Lodestar also checks BeaconNodeIsReachable but transitions to publish_aggregate which then goes to done. Prysm uses guard TRUE (publishes unconditionally). The difference in publish-failure handling means Grandine silently drops aggregates on unreachable beacon node while Prysm may retry or queue.
- **Rejection Reason**: Grandine sub-agent found the evidence provided for B-4 was entirely about execution engine (notify_new_payload), completely unrelated to aggregate publishing or beacon node reachability checks. No evidence was found supporting the claim that Grandine has an explicit BeaconNodeIsReachable guard before publishing aggregates. Lodestar sub-agent also found no such explicit guard in its code. The LSG model may show this guard, but the actual code evidence does not support it. The diff appears to be based on an LSG model construct rather than observed code behavior.

### FP-10: aggregate / collect_attestations

- **Guard**: `AttestationDataTimedOut`
- **Original Severity**: MAJOR
- **Description**: Grandine has a self-loop on collect_attestations with guard AttestationDataIsEquivalentForAggregation (IncludeOwnAttestation + CombineAttestationsIntoAggregate), allowing continuous collection of matching attestations until timeout. It also has two distinct exit paths: AttestationDataTimedOut → check_empty and CollectionWindowClosed → check_empty. Prysm has a single collection pass (deduplicate → build → sign → publish). Lodestar also collects but exits on either NoAttestationsCollected or after a single aggregation pass. Grandine's loop allows accumulating multiple attestations with the same data over time, while Prysm/Lodestar take a snapshot approach.
- **Rejection Reason**: Grandine sub-agent found ABSENT: the evidence showed attestation_agg_pool module exists (tasks.rs, manager.rs) but none of the evidence showed the specific claimed self-loop pattern with guard AttestationDataIsEquivalentForAggregation allowing continuous collection until timeout. Teku sub-agent found this PRESENT in Teku's code (AggregatingIterator with timeLimitNanos, MatchingDataAttestationGroup) but Teku isn't even listed as a deviating client. Lodestar sub-agent confirmed single-pass approach matching Prysm. The diff's central claim about Grandine's distinctive looping behavior cannot be verified from provided evidence. The Teku finding also contradicts the diff by showing time-bounded collection is common but in a different client than claimed.

### FP-11: aggregate / vuln_equivocating_aggregator_race

- **Guard**: `SelectedAsAggregator`
- **Original Severity**: CRITICAL
- **Description**: Prysm models a vulnerability state vuln_equivocating_aggregator_race where, if selected as aggregator, it immediately subscribes to subnet without computing selection proof, then waits for collection. This is labeled as a vulnerability where an aggregator could subscribe and collect attestations without having properly proven its aggregator status. Similarly, Grandine has vuln_equivocating_collection (duplicate attestation data with different targets) and vuln_equivoc_aggregate_publish (slashing DB check skipped). These are explicitly modeled as vulnerability paths in Prysm and Grandine but not in Lodestar.
- **Rejection Reason**: This diff claims Lodestar lacks vulnerability modeling for equivocating aggregator races that Prysm and Grandine's LSG models include. Lodestar sub-agent found ABSENT in terms of explicit vulnerability states, but noted Lodestar has proper selection proof computation (isAggregatorFromCommitteeLength), subnet subscription as part of normal attestation duties (not a separate race-prone step), and seenCache tracking (isAggregatorKnown). These are modeling differences in the LSG, not real code divergences. The vulnerability states in Prysm and Grandine LSG models appear to be security analysis artifacts rather than actual vulnerabilities — they model 'what if' scenarios. Lodestar follows spec-compliant aggregation where selection proof is properly verified. No actual code vulnerability exists.

### FP-12: aggregate / vuln_unbounded_pool

- **Guard**: `NoMaxPoolSizeEnforced`
- **Original Severity**: CRITICAL
- **Description**: Grandine models a vulnerability vuln_unbounded_pool with guard NoMaxPoolSizeEnforced that loops back to collect_attestations indefinitely. This suggests Grandine's attestation pool for aggregation has no size bound. Neither Prysm nor Lodestar model any pool size enforcement or lack thereof. An unbounded pool is a DoS vector.
- **Rejection Reason**: Grandine sub-agent found ABSENT: no evidence of vuln_unbounded_pool state, NoMaxPoolSizeEnforced guard, or unbounded pool vulnerability in Grandine's code. Lodestar sub-agent confirmed Lodestar has implicit bounds through slot-based pruning (lowestPermissibleSlot) and seenCache with MAX_BLOCK_INPUT_CACHE_SIZE. Teku sub-agent found PRESENT evidence of configurable pool size limits (pendingAttestationsMaxQueue, asyncP2pMaxQueue, asyncBeaconChainMaxQueue) — but these are in Teku, not Grandine. The LSG model may show this vulnerability state for Grandine but the code evidence does not support it.

## Reclassified Diffs (13)

These diffs were reclassified from B-class (logic divergence) to A-class (vocabulary/naming difference). They have been moved to the A-class section of the main report.

### RC-1: regular_sync / regular_sync.waitingForBlock

- **Guard**: `BlockAlreadyKnown`
- **Description**: All clients implement block deduplication. The difference is LSG modeling granularity: Lodestar models BlockAlreadyKnown as an explicit state transition in regular_sync, while other clients embed deduplication in fork-choice (Grandine, Teku), beacon processor (Lighthouse), or sync service (Prysm). No logic divergence.
- **Reclassify Reason**: All five clients have block deduplication. Grandine has validate_gossip_rules in fork_choice_store; Lighthouse has seen-block tracking in beacon_processor; Prysm has isProcessedBlock in round_robin.go; Teku checks in ForkChoice.onBlock(); Lodestar has AddBlockToSeenPool. The difference is purely in LSG modeling granularity — Lodestar chose to model this as an explicit state transition while others embed it in fork-choice or gossip validation layers. No logic divergence; this is a vocabulary/modeling asymmetry (A-class).

### RC-2: regular_sync / regular_sync.importingBlock

- **Guard**: `SlotAlreadySigned`
- **Description**: All clients implement slashing protection for block proposals, but in their validator client modules. Lodestar's LSG models SlotAlreadySigned within regular_sync.importingBlock, while other clients' LSGs place it in separate validator workflows. This is a modeling granularity divergence, not a logic gap.
- **Reclassify Reason**: Slashing protection for block proposal (SlotAlreadySigned check) exists in ALL clients' validator clients, not in the sync/block-import workflow. Lodestar's LSG models this guard in importingBlock; other clients handle it in their validator modules (Prysm: validator/proposer.go, Lighthouse: validator slashing DB, Teku: SlashingProtectionValidator, Grandine: validator client). This is an architectural modeling choice — Lodestar's LSG includes duties within the sync workflow that other clients' LSGs separate. No logic divergence.

### RC-3: regular_sync / regular_sync.headUpdated

- **Guard**: `HeadSlotLagExceedsThreshold && !BackfillComplete`
- **Description**: All clients implement backfill-aware sync behavior, but architecturally separate backfill from the head-update workflow. Lodestar's LSG models HeadSlotLagExceedsThreshold with backfill-aware branching in regular_sync.headUpdated; other clients handle this in dedicated backfill/sync modules. This is an LSG modeling granularity difference.
- **Reclassify Reason**: All clients have backfill/sync awareness but architecturally separate it from the regular_sync fork-choice workflow. Grandine has backfill in p2p/block_sync_service; Lighthouse has backfill_sync module; Prysm has backfill.Service; Teku handles this in SyncManager. Lodestar's LSG explicitly models a backfill-aware branch in headUpdated, while others treat backfill as a separate service. This is a modeling choice about state granularity, not a logic divergence.

### RC-4: regular_sync / regular_sync.importingBlock

- **Guard**: `PayloadStatusIsSyncing || ELIsSyncing`
- **Description**: All clients handle EL syncing status during block import. Lodestar's LSG models PayloadStatusIsSyncing / ELIsSyncing as an explicit bifurcation to an optimisticImport state; other clients handle this inline during block processing in fork-choice or execution layer modules. No logic divergence.
- **Reclassify Reason**: All clients handle EL syncing status during block import. Prysm handles PayloadStatusIsSyncing via notifyNewPayload in execution_engine.go; Lighthouse through execution_layer module; Teku in ForkChoice and ExecutionLayerChannel; Grandine via handle_notified_new_payload. Lodestar's LSG models this as an explicit optimisticImport state bifurcation; other clients handle it inline during block processing. Functionality exists everywhere — pure modeling difference.

### RC-5: regular_sync / regular_sync.importingBlock

- **Guard**: `PayloadStatusIsInvalid`
- **Description**: All clients implement PayloadStatusIsInvalid handling with block invalidation and descendant cleanup. Lodestar's LSG models this in regular_sync.importingBlock; other clients handle it in fork-choice, execution layer, or blockchain modules. This is an LSG modeling asymmetry, not a logic gap.
- **Reclassify Reason**: All clients handle PayloadStatusIsInvalid with invalidation/rollback. Prysm has validateExecutionOnBlock → handleInvalidExecutionError → pruneInvalidBlock in blockchain.Service; Lighthouse propagates invalidation via propagate_execution_payload_validation_by_index; Teku handles in ForkChoice.onBlock(); Grandine handles in fork_choice_control/mutator.rs via handle_notified_new_payload. Lodestar's LSG models this in regular_sync; other clients handle it in fork-choice/blockchain modules. This is purely an LSG modeling asymmetry — the feature exists everywhere.

### RC-6: regular_sync / regular_sync.headUpdated

- **Guard**: `SyncCommitteePeriodChanged`
- **Description**: All clients manage sync committee persistent subnets, but at different architectural locations. Lodestar's LSG models SyncCommitteePeriodChanged in regular_sync.headUpdated; other clients handle this in network services or validator client modules. No logic divergence.
- **Reclassify Reason**: All clients manage sync committee persistent subnets. Lighthouse does so in the network service's update_subnet_service; Grandine in p2p/sync_committee_subnets.rs; Prysm via validator client; Teku in AttestationDutyLoader/SyncCommitteeDutyLoader. Lodestar models this in regular_sync.headUpdated; other clients handle it in network/validator modules. This is an architectural modeling difference — all clients re-evaluate subnets on period changes, just through different triggers.

### RC-7: regular_sync / regular_sync.waitingForBlock

- **Guard**: `SelectedAsAggregator && !NoAttestationsCollected`
- **Description**: Attestation aggregation is a validator-client duty in all clients, including Lodestar (whose aggregation code lives in api/impl/validator). Lodestar's LSG models SelectedAsAggregator in regular_sync.waitingForBlock as a modeling convenience, not a real architectural coupling. All clients separate aggregation from sync in their actual implementations.
- **Reclassify Reason**: Attestation aggregation is a validator-client duty in all clients. Prysm handles it in validator/rpc; Lighthouse in validator duties service; Teku in ValidatorApiHandler; Grandine in validator client. Lodestar's LSG models this in regular_sync.waitingForBlock, but Lodestar's code evidence shows aggregation infrastructure in api/impl/validator (validator module), not in the sync pipeline. Even Lodestar itself doesn't actually colocate aggregation with sync — this is an LSG modeling artifact where Lodestar's model includes validator duties alongside sync states for compactness. No real logic divergence.

### RC-8: regular_sync / regular_sync.fallbackToRange

- **Guard**: `HeadSlotLagExceedsThreshold`
- **Description**: All clients implement range sync (SendBeaconBlocksByRangeRequest loop until head slot lag resolved). Lodestar's LSG models this as a fallbackToRange terminal state within regular_sync; other clients model it as separate workflows (Lighthouse: range_sync, Prysm: initial-sync, Teku: BatchSync, Grandine: block_sync_service). No logic divergence.
- **Reclassify Reason**: All clients implement range sync, just in different architectural locations. Lighthouse: range_sync/chain.rs and range_sync/chain_collection.rs; Prysm: beacon-chain/sync/initial-sync/ as separate service; Teku: SyncManager/BatchSync; Grandine: p2p/block_sync_service.rs. Lodestar's LSG models range sync as a fallbackToRange state within regular_sync; other clients model it as a separate workflow or service. This is a pure LSG modeling/architectural difference — functionality exists everywhere.

### RC-9: regular_sync / regular_sync.headUpdated

- **Guard**: `ProposerBoostApplied`
- **Description**: Proposer boost is a consensus-spec mechanism implemented in all clients as part of fork-choice weight computation. Lodestar's LSG models ProposerBoostApplied as an explicit state transition in regular_sync.headUpdated; other clients apply boost inline during Head() computation without exposing it as a workflow step. This is an LSG modeling granularity difference, not a logic divergence.
- **Reclassify Reason**: Proposer boost is a consensus-spec mechanism implemented in ALL clients as part of fork-choice weight calculation, not as an explicit workflow step. Prysm: doubly-linked-tree/proposer_boost.go in Head() computation; Teku: ProtoArray.computeDeltas and applyScoreChanges; Lighthouse: proto_array score calculation; Grandine: fork_choice_store head computation; Lodestar: forkChoice.ts getProposerHead checks isProposerBoostWornOff. Lodestar's LSG models this as an explicit ProposerBoostApplied guard in headUpdated; all other clients compute boost inline during fork-choice. No logic divergence — Lodestar's LSG just exposes implementation internals as workflow steps.

### RC-10: aggregate / init

- **Guard**: `TRUE`
- **Description**: The Lighthouse and Teku LSG models show a trivial init→done transition with guard TRUE for the aggregate workflow, while Prysm, Grandine, and Lodestar LSG models show full aggregation flow. This represents an LSG modeling gap rather than a real code divergence — all five clients implement attestation aggregation in practice. Lighthouse and Teku aggregation code is simply not captured in their respective LSG snapshots.
- **Reclassify Reason**: All five sub-agents confirm this is an LSG modeling gap, not a real code divergence. Teku sub-agent found PRESENT evidence of full aggregation workflow (AggregationDuty.java with selection proof, signature creation, publishing). Lighthouse sub-agent found only unrelated code but that evidence was from an incomplete LSG snapshot, not Lighthouse's actual codebase. Grandine, Lodestar, and Prysm sub-agents all note that this diff is about OTHER clients (lighthouse, teku), not about them, and these clients DO implement aggregation. The diff describes an LSG model incompleteness (two clients modeled as init→done) rather than an actual implementation divergence. This is properly an A-class difference: the LSG model representation of Lighthouse and Teku is incomplete, not their actual code.

### RC-11: aggregate / sign

- **Guard**: `AttestationIsNotSlashable`
- **Description**: Prysm's LSG includes VerifyBlsSignature as an explicit action during signing, while Grandine and Lodestar LSG models only show SignAggregateAndProof without a separate VerifyBlsSignature step. However, code evidence shows Grandine and Lodestar DO perform BLS signature verification — they just do it earlier in the workflow (during attestation validation/collection or at gossip reception), not at signing time. This is a difference in where the LSG captures the verification step, not a missing security check.
- **Reclassify Reason**: Grandine sub-agent found DIFFERENT_LOCATION: Grandine performs BLS signature verification during attestation validation/collection (validate_attestation → validate_constructed_indexed_attestation), not during signing. Lodestar sub-agent similarly found DIFFERENT_LOCATION: validateAggregateAndProof() verifies aggregate signatures at the beacon node layer during gossip reception (aggregateAndProof.ts L50-270), not at signing time. Prysm sub-agent found that in Prysm's actual code, individual attestation BLS signatures are verified during OnAttestation processing, before attestations enter the pool. This is a difference in WHERE the LSG model places the VerifyBlsSignature action, not a missing security check. All clients verify BLS signatures; they just do it at different workflow stages. This is fundamentally an A-class modeling/location difference.

### RC-12: aggregate / sign_aggregate

- **Guard**: `SlotAlreadySigned`
- **Description**: Grandine's LSG includes an explicit SlotAlreadySigned guard on sign_aggregate state, while Prysm and Lodestar only show AttestationIsNotSlashable (slashing DB check). However, code evidence shows Prysm and Lodestar DO prevent slot-level double-signing through their slashing protection databases — the protection is the same, but modeled differently. Prysm's attester_protection.go and Lodestar's slashing protection DB both check (validator, slot) pairs. This is an A-class LSG modeling difference, not a real security gap.
- **Reclassify Reason**: Teku sub-agent found PRESENT: Teku implements equivalent functionality through SlashingProtectedSigner which prevents double-signing at the (validator, slot) level. Lodestar sub-agent notes Lodestar's slashing protection database checks (validator, slot) pairs before signing — the same protection exists but through a different mechanism. Prysm sub-agent confirms Prysm has attester protection database that prevents signing the same (validator, slot) pair twice. All clients have slot-level double-signing prevention; the difference is whether the LSG model represents it as a separate explicit SlotAlreadySigned guard (Grandine) or bundles it within the slashing DB check (Prysm, Lodestar). This is a modeling/naming difference, not a functional divergence.

### RC-13: aggregate / sign

- **Guard**: `AttestationIsNotSlashable`
- **Description**: Prysm's LSG places VerifyBlsSignature at the signing stage, while Grandine and Lodestar LSG models show it at earlier stages (attestation validation/collection). In actual code, all clients perform BLS signature verification of individual attestations before they enter aggregation pools. The LSG model placement of this verification step differs, but the actual security property (attestations are verified before being aggregated) holds across all clients.
- **Reclassify Reason**: This is essentially the same issue as B-3 but reversed: instead of Grandine/Lodestar lacking VerifyBlsSignature (B-3), this claims Prysm defers verification to signing time. Grandine sub-agent found DIFFERENT_LOCATION confirming verification happens earlier in Grandine. Lodestar sub-agent confirmed verification happens in validateAggregateAndProof() at gossip reception. Prysm sub-agent found DIFFERENT_LOCATION: individual attestation BLS signatures are verified during OnAttestation (beacon-chain/blockchain/process_attestation.go) before attestations enter the pool. The VerifyBlsSignature in Prysm's LSG sign state likely refers to verifying the aggregate's combined BLS signature, not individual attestation signatures. The difference is about where in the LSG model each verification step is placed, not about missing or deferred security checks.
