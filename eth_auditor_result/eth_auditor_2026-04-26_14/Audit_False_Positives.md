# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-04-26T14:28:27.869957+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (13)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: initial_sync / importing_batch_optimistically

- **Guard**: `OptimisticHeadIsTooFarBehindFinalized`
- **Original Severity**: MAJOR
- **Description**: Lighthouse and Lodestar have safety checks for when an optimistic sync advances too far from the finalized head ('OptimisticHeadIsTooFarBehindFinalized' and 'OptimisticSyncDepthExceedsLimit'). However, their recovery actions diverge significantly. Lighthouse's model falls back to a full sync from genesis, a severe recovery step. Lodestar attempts to roll back the fork choice to a valid head, a more graceful recovery. Prysm, Grandine, and Teku do not explicitly model this specific failure condition in their initial sync workflows.
- **Rejection Reason**: The diff is rejected because it incorrectly claims Teku does not model this safety check. Evidence from Teku's 'SyncConfig.java' shows the 'forwardSyncMaxDistanceFromHead' parameter, which is an explicit mechanism for limiting optimistic sync distance, directly contradicting the diff's premise.

### FP-2: initial_sync / applying_batch

- **Guard**: `DbMapIsFull`
- **Original Severity**: MAJOR
- **Description**: Grandine is the only client that explicitly models a check for database capacity ('DbMapIsFull') during batch application, which triggers 'HaltNodeOnCriticalError'. Other clients likely handle I/O errors implicitly, but may not take such a drastic, immediate action as a hard halt.
- **Rejection Reason**: The diff is rejected because there is no evidence in the provided snippets that Grandine performs an explicit 'DbMapIsFull' check and halts the node. While other clients are confirmed to lack this feature, the positive claim about Grandine's behavior is unsubstantiated by the evidence.

### FP-3: regular_sync / Update Fork Choice

- **Guard**: `IsTimelyBlockForProposerBoost`
- **Original Severity**: MAJOR
- **Description**: Lighthouse, Grandine, and Lodestar apply the proposer boost (action `ApplyProposerBoost`) to timely gossiped blocks to enhance chain stability. Teku also considers this logic. However, Prysm's `regular_sync` model does not show the application of proposer boost for incoming gossip blocks.
- **Rejection Reason**: The diff incorrectly identifies Prysm as the deviating client. Code evidence confirms that Prysm implements proposer boost (`applyProposerBoostScore`). The model is inaccurate. The actual divergence appears to be with Lodestar and Teku, for whom no evidence of this feature was found.

### FP-4: regular_sync / Block Import

- **Guard**: `RaceConditionOnForkChoice`
- **Original Severity**: CRITICAL
- **Description**: Grandine and Lodestar explicitly model a potential race condition during block import. Grandine's `regular_sync.processing_block_in_fork_choice` and Lodestar's `regular_sync.process_block_for_import` both have a transition on `RaceConditionOnForkChoice` to a vulnerability state (`vuln_race_on_import` and `vuln_import_race` respectively). Prysm, Lighthouse, and Teku do not model this specific concurrency issue in their state machines.
- **Rejection Reason**: This is a false positive. Code evidence for both deviating clients, Grandine and Lodestar, shows explicit architectural choices (actor model, serialized execution) that prevent the modeled race condition. Their models are inaccurate. Evidence from other clients also confirms they are not vulnerable.

### FP-5: checkpoint_sync / checkpoint_sync.verifying_checkpoint

- **Guard**: `CheckpointAnchorIsTooOld`
- **Original Severity**: CRITICAL
- **Description**: In the `verifying_checkpoint` state, Grandine has a transition on the `CheckpointAnchorIsTooOld` guard that leads to a `vuln_ws_bypass` state by using the `IgnoreWeakSubjectivityViolation` action. This explicitly bypasses a failed weak subjectivity check, which is a critical security control. All other clients (Prysm, Lighthouse, Teku, Lodestar) treat a `WeakSubjectivityCheckFailed` condition as a fatal error, halting the node.
- **Rejection Reason**: The sub-agent for the deviating client, Grandine, found no evidence of the alleged weak subjectivity bypass. All other clients were confirmed to handle this security check correctly by treating a failure as a fatal error. Lacking positive evidence for such a critical consensus vulnerability, the diff is rejected as a likely modeling error.

### FP-6: checkpoint_sync / checkpoint_sync.initializing_anchor

- **Guard**: `RaceConditionOnForkChoiceInitialization`
- **Original Severity**: CRITICAL
- **Description**: Grandine's FSM explicitly models a vulnerability where a race condition during anchor initialization (`RaceConditionOnForkChoiceInitialization`) can lead to starting the forward sync process with an incomplete state (`StartForwardSyncWithIncompleteState`). This corrupts the fork choice store. None of the other clients model such a race condition, implying their initialization process is, or is assumed to be, atomic.
- **Rejection Reason**: The sub-agent for the deviating client, Grandine, found no evidence of the described race condition, noting the provided code was irrelevant to the initialization process. All other clients were confirmed to have synchronous or sequential initialization that would prevent such a race. The diff is rejected due to a lack of evidence for the claimed consensus vulnerability.

### FP-7: block_generate / prepare_el_payload

- **Guard**: `IsBlockProductionEnabled`
- **Original Severity**: MAJOR
- **Description**: Prysm, Grandine, Teku, and Lodestar send a `forkchoiceUpdated` call to the Execution Layer (EL) before deciding between the local payload and a builder bid. This allows the EL to begin preparing a payload early. Lighthouse delays this interaction until after it has chosen a payload strategy, potentially reducing the time the EL has to build a profitable payload.
- **Rejection Reason**: The Lighthouse sub-agent confirmed that Lighthouse does not delay the `forkchoiceUpdated` call. It is sent early in the block production process via `prepare_execution_payload_routines` to allow the EL to prepare a payload concurrently, which is the standard behavior. The diff is a false positive.

### FP-8: block_generate / awaiting_payloads

- **Guard**: `IsBuilderApiEnabled`
- **Original Severity**: MAJOR
- **Description**: When a builder is enabled, Prysm, Lighthouse, Teku, and Lodestar fetch the builder bid and prepare the local payload in parallel to race them. Grandine's logic is sequential: it waits to receive a builder bid before it requests the local payload for comparison. This serializes the process.
- **Rejection Reason**: There is no evidence in the provided snippets to support the claim that Grandine fetches the builder bid and local payload sequentially. All other clients (Prysm, Lighthouse, Teku, Lodestar) were confirmed to perform these actions in parallel. Without supporting evidence for the deviation, the diff is rejected.

### FP-9: block_generate / unblinding_builder_payload

- **Guard**: `BuilderBidIsMoreProfitable`
- **Original Severity**: MAJOR
- **Description**: Prysm, Lighthouse, and Teku adhere to the standard MEV-Boost flow by signing a blinded block and only receiving the full payload from the relay after committing to the header. In contrast, Grandine and Lodestar retrieve the full, unblinded payload from the builder *before* signing. They assemble and sign a full block, deviating from the Proposer-Builder Separation (PBS) specification.
- **Rejection Reason**: The diff is rejected because the claim against Lodestar is false. The Lodestar sub-agent confirmed that it correctly follows the standard MEV-Boost flow by signing a blinded block before receiving the full payload. The claim against Grandine could not be verified due to a lack of evidence.

### FP-10: aggregate / preparing_duty

- **Guard**: `AggregatorSelectionProofIsValid`
- **Original Severity**: MAJOR
- **Description**: Grandine and Lodestar explicitly model the 'SubscribeToAttestationSubnet' action after being selected as an aggregator. Prysm, Lighthouse, and Teku do not show this action in their aggregate workflows, implying it is handled elsewhere.
- **Rejection Reason**: Evidence from all clients (Lighthouse, Lodestar, Prysm, Teku) indicates that subnet subscription is handled as a preparatory step before the aggregation duty begins, not as an explicit action within this workflow. The model incorrectly represents this for Grandine and Lodestar, making this a false positive.

### FP-11: aggregate / post_signing_pre_record

- **Guard**: `NodeCrashesBeforeRecord`
- **Original Severity**: CRITICAL
- **Description**: Lighthouse and Grandine explicitly model a TOCTOU (Time-of-check-to-time-of-use) vulnerability. Lighthouse separates signing and recording into distinct states ('sign_aggregate', 'post_signing_pre_record'), while Grandine models a 'TocTouValidationGap' transition. In both cases, a node crash after signing but before recording the action in the slashing protection database creates a window where a restart could lead to a double-signature. Lodestar and Grandine (on the successful path) mitigate this by modeling signing and recording ('SignAggregateAndProof', 'RecordAggregateAndProofSlashingProtection') as a single, atomic transition. Prysm and Teku do not model the recording action in this workflow.
- **Rejection Reason**: The diff claims Lighthouse and Grandine explicitly model a TOCTOU vulnerability. However, the sub-agents for both clients reported ABSENT findings, stating that the provided code evidence was irrelevant and contained no logic for signing aggregates or recording them for slashing protection. Without evidence, the claim cannot be substantiated.

### FP-12: aggregate / beacon_node_validating

- **Guard**: `AggregateIsValid AND AggregateHasNewBits`
- **Original Severity**: MAJOR
- **Description**: Lodestar employs a two-step publication process. It first submits the signed aggregate to its local beacon node using 'SubmitAggregateToBeaconNode'. The node then validates it. Only if the aggregate is valid and contains new information ('AggregateIsValid AND AggregateHasNewBits') is it then published to the gossip network. Other clients model a direct publication to the network via 'PublishAggregateAndProof'.
- **Rejection Reason**: Evidence confirms Lodestar performs pre-propagation validation. However, evidence from Prysm, Lighthouse, and Teku demonstrates that they also perform similar checks for new bits or redundancy before gossiping aggregates. The behavior is not unique to Lodestar, making the diff a false positive.

### FP-13: aggregate / beacon_node_validating

- **Guard**: `AggregateIsValid AND NOT AggregateHasNewBits`
- **Original Severity**: MAJOR
- **Description**: Lodestar models a DoS vulnerability. When its beacon node receives an aggregate that is valid but contains no new information ('AggregateIsValid AND NOT AggregateHasNewBits'), it adds it to a seen cache via 'AddAggregateToSeenCache'. This behavior can be exploited.
- **Rejection Reason**: The claim of a DoS vulnerability in Lodestar is false. The sub-agent provided code evidence of a specific check (`isKnown`) that prevents redundant aggregates from being added to the seen cache, which is a direct mitigation against the described attack vector. Other clients like Lighthouse and Teku have similar protections.

## Reclassified Diffs (1)

These diffs were reclassified from B-class (logic divergence) to A-class (vocabulary/naming difference). They have been moved to the A-class section of the main report.

### RC-1: aggregate / fetching_unsigned_aggregate

- **Guard**: `IsElectraForkActive`
- **Description**: The divergence is in modeling style, not underlying logic. Prysm uses an explicit 'IsElectraForkActive' state guard, while other clients like Lighthouse and Lodestar handle fork-specific logic implicitly through typed data structures or different function calls. All major clients are fork-aware for aggregation.
- **Reclassify Reason**: Evidence confirms Prysm uses an explicit fork guard in its model. However, evidence for Lighthouse and Lodestar shows they are also fork-aware, implementing the logic through different code patterns (e.g., fork-specific data structures). This is a difference in modeling and implementation style (A-class), not a functional logic divergence (B-class).
