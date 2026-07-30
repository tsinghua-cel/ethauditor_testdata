# EthAuditor — False Positives, Reclassified & Dropped Diffs

**Generated at**: 2026-05-17T05:59:30.027582+00:00

This file contains B-class diffs excluded from the main report:

- **Rejected** — production code shows the alleged divergence does not exist.
- **Reclassified** — moved to A-class (vocabulary/naming).
- **Dropped (evidence gate)** — evidence cited test/mock code, a non-existent file, or an out-of-range line range; or `[CONSENSUS VULN]` claim lacked any production-code path.

## Rejected Diffs (1)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: regular_sync / execution_validation

- **Guard**: `PayloadStatusIsInvalid`
- **Original Severity**: MAJOR
- **Description**: Teku explicitly checks 'PayloadStatusIsInvalid' from the Execution Layer and executes 'InvalidateBlockAndDescendants'. The other four clients lack this strict, immediate descendant invalidation step in their regular block processing flow.
- **Rejection Reason**: The diff claims that clients other than Teku lack strict descendant invalidation. However, production evidence demonstrates that Prysm actively invalidates and purges descendants via 'pruneInvalidBlock' and 'removeInvalidBlockAndState'. Additionally, Teku's evidence relies on invalid line ranges.

## Dropped by Evidence Gate (14)

These findings were silently removed by the deterministic evidence gate. The cited code is in test / mock / generator paths, references a non-existent file, has an out-of-range line number, or is a `[CONSENSUS VULN]` claim with no supporting production-code path.

### DROP-1: regular_sync / fork_choice_processing

- **Guard**: `IsTimelyBlock`
- **Original severity**: MAJOR
- **Description**: Prysm and Teku explicitly evaluate 'IsTimelyBlock' and invoke 'ApplyProposerBoost' during block processing, whereas Grandine, Lighthouse, and Lodestar do not handle proposer boost logic directly within this workflow.
- **Security note**: If proposer boost is conditionally bypassed or handled non-atomically compared to other clients, it can lead to temporary fork choice divergences and an increased vulnerability to balancing and reorg attacks.
- **Drop reason**: Every piece of cited evidence for the deviating clients is either in test code, points to unrelated attestation logic, or has an out-of-range line number.
- **Cited evidence**:
  - teku: `beacon/statetransition/src/main/java/tech/pegasys/teku/statetransition/forkchoice/ForkChoice.java` → `processBlock` L[300, 305]

### DROP-2: regular_sync / block_received

- **Guard**: `DuplicateBlockReceived`
- **Original severity**: MAJOR
- **Description**: Prysm and Teku check for 'DuplicateBlockReceived' and 'DropStaleGossipMessage' prior to further deep block validation. Grandine, Lighthouse, and Lodestar do not perform this filtering at this workflow stage.
- **Security note**: [LEAD] Processing duplicate blocks unnecessarily can increase load on signature verification and the database, moderately increasing the risk of resource exhaustion during gossip spikes.
- **Drop reason**: Finding is unverifiable; evidence for Teku is out of bounds or in test code, and Prysm evidence does not support the explicit guards claimed.
- **Cited evidence**:
  - prysm: `beacon-chain/db/kv/blocks.go` → `SaveBlock` L[556, 558]
  - teku: `beacon/statetransition/src/main/java/tech/pegasys/teku/statetransition/block/BlockImporter.java` → `importBlock` L[150, 155]

### DROP-3: regular_sync / execution_validation

- **Guard**: `PayloadStatusIsInvalid`
- **Original severity**: MAJOR
- **Description**: Teku explicitly checks 'PayloadStatusIsInvalid' from the Execution Layer and executes 'InvalidateBlockAndDescendants'. The other four clients lack this strict, immediate descendant invalidation step in their regular block processing flow.
- **Security note**: Immediate invalidation of an entire branch built on an invalid execution payload is critical to avoid wasting compute resources and accidentally extending a non-viable fork.
- **Drop reason**: teku: snippet does not mention any claim keyword (checked 33 tokens from guard/description). Likely an unrelated source location stitched into the finding.
- **Cited evidence**:
  - teku: `beacon/statetransition/src/main/java/tech/pegasys/teku/statetransition/block/BlockImporter.java` → `onPayloadStatus` L[210, 215]

### DROP-4: checkpoint_sync / validate_ws

- **Guard**: `UnboundedMemoryAllocation`
- **Original severity**: CRITICAL
- **Description**: Teku explicitly models a vulnerability to unbounded memory allocation during weak subjectivity validation, leading to an Out-Of-Memory (OOM) crash (UnboundedMemoryAllocation -> TriggerOOM). The other clients do not exhibit this specific state and successfully bound their memory during WS validation.
- **Security note**: A malicious peer can supply a specially crafted weak subjectivity checkpoint or WS parameters during the sync process that triggers unbounded memory allocation in Teku, causing the node process to crash.
- **Drop reason**: Unverifiable finding: all evidence for the deviating client is either in test code or has out-of-range line numbers. Absence of valid production-code evidence mandates dropping the [CONSENSUS VULN] claim.
- **Cited evidence**:
  - teku: `services/beaconchain/src/main/java/tech/pegasys/teku/services/beaconchain/WeakSubjectivityInitializer.java` → `validateAnchorIsWithinWeakSubjectivityPeriod` L[151, 179]

### DROP-5: checkpoint_sync / backfill

- **Guard**: `DataAvailabilityBoundaryReached`
- **Original severity**: MAJOR
- **Description**: Lighthouse explicitly performs historical blob sidecar backfilling up to the Data Availability boundary during checkpoint sync. Other clients (Prysm, Grandine, Teku, Lodestar) do not explicitly model fetching historical blobs as a blocking step of their checkpoint sync backfill process.
- **Security note**: [LEAD] Nodes that do not correctly backfill missing blob sidecars up to the DA boundary may have issues servicing historical blob requests or validating the full chain data.
- **Drop reason**: lighthouse: no evidence provided

### DROP-6: attestation_generate / save_unaggregated

- **Guard**: `UnboundedMemoryAllocation`
- **Original severity**: CRITICAL
- **Description**: Prysm contains an unbounded memory allocation vulnerability (leading to unbounded goroutine creation) when saving unaggregated attestations, which is not present in Lighthouse, Grandine, Teku, or Lodestar.
- **Security note**: [CONSENSUS VULN] An attacker can spam unaggregated attestations to trigger unbounded memory allocation via goroutines, causing an Out-Of-Memory (OOM) crash in Prysm nodes. This leads to node crashes, missed attestations, and degraded consensus health.
- **Drop reason**: The provided evidence shows goroutine creation only in the local validator RPC API, lacking a network gossip entry point, making the remote exploit chain impossible. The vulnerability claim is unsupported.
- **Cited evidence**:
  - prysm: `beacon-chain/rpc/prysm/v1alpha1/validator/attester.go` → `ProposeAttestation` L[66, 73]
  - lodestar: `packages/beacon-node/src/chain/seenCache/seenAggregateAndProof.ts` → `add` L[88, 92]

### DROP-7: attestation_generate / signed_attestation

- **Guard**: `AttestationSubnetIsSubscribed`
- **Original severity**: MAJOR
- **Description**: Lighthouse checks if the node is actively subscribed to the attestation subnet (AttestationSubnetIsSubscribed) before broadcasting. Other clients (e.g., Prysm, Lodestar) broadcast attestations directly after signing and recording them without an explicit synchronous subnet subscription check.
- **Security note**: [LEAD] Missing a subnet subscription check before broadcast might result in unnecessary network noise or local node errors, but it does not represent an exploitable consensus vulnerability.
- **Drop reason**: The finding is unverifiable as the required production evidence from Lighthouse is missing or invalid.

### DROP-8: block_generate / vuln_broadcast_before_validation

- **Guard**: `MissingBLSVerification`
- **Original severity**: CRITICAL
- **Description**: Prysm directly broadcasts locally generated blocks (or blinded blocks) before verifying BLS signatures or running slashing protection checks (`vuln_broadcast_before_validation` state with `MissingBLSVerification`). Other clients explicitly sign and verify before broadcasting.
- **Security note**: [CONSENSUS VULN] Prysm skips slashing protection and BLS signature verification before broadcasting a newly generated block. An attacker with access to the validator API could force the node to broadcast a slashable block, leading to self-slashing and polluting the network.
- **Drop reason**: No valid production-code evidence supports the existence of the vulnerable code path.
- **Cited evidence**:

### DROP-9: block_generate / slashing_check

- **Guard**: `BlockIsNotSlashable`
- **Original severity**: CRITICAL
- **Description**: Lighthouse, Grandine, and Lodestar explicitly perform a slashing protection check (`BlockIsNotSlashable`) and record the signature in the slashing DB before signing the block. Prysm and Teku omit this check in the generate workflow.
- **Security note**: Failing to check the slashing database before signing could lead to validator slashing if the key is used across multiple nodes or in a dual-homed setup without built-in remote signer protections.
- **Drop reason**: Evidence for the slashing protection checks in the allegedly secure clients is completely unrelated or invalid.
- **Cited evidence**:

### DROP-10: block_generate / check_el_status

- **Guard**: `BlockIsOptimistic`
- **Original severity**: MAJOR
- **Description**: Teku and Lodestar explicitly abort block generation if the parent block is optimistic (`BlockIsOptimistic`), preventing the creation of blocks on an unverified payload. Prysm, Lighthouse, and Grandine do not check this.
- **Security note**: [LEAD] Proposing on top of an optimistic block that later turns out to be invalid wastes a slot and could lead to missed rewards. Lodestar and Teku prevent this by skipping block generation.
- **Drop reason**: Lacking valid production evidence to confirm the explicit abort logic for optimistic parent blocks in positive clients.
- **Cited evidence**:

### DROP-11: block_generate / wait_for_bid

- **Guard**: `BuilderApiTimeout`
- **Original severity**: MAJOR
- **Description**: Lodestar implements a fallback mechanism (`FallbackToLocalPayload`) if the Builder API times out or the circuit breaker trips. Prysm and Teku do not attempt to fallback to a local execution payload if the builder bid fails.
- **Security note**: [LEAD] Without a fallback to local block production, validators running Prysm or Teku might miss block proposals when the builder network (mev-boost) is unresponsive.
- **Drop reason**: prysm: no evidence provided; teku: no evidence provided
- **Cited evidence**:

### DROP-12: aggregate / collect_contributions

- **Guard**: `UnboundedMemoryAllocation`
- **Original severity**: CRITICAL
- **Description**: Grandine exhibits a vulnerability where unaggregated attestations or sync committee contributions are collected in an unbounded memory pool prior to aggregation, leading to a potential Out-Of-Memory (OOM) crash via 'TriggerOOM'. Other clients strictly bound this collection or consolidate items iteratively on the fly.
- **Security note**: [CONSENSUS VULN] An attacker can flood a Grandine node with an excessive number of valid (or structurally sound but invalid) unaggregated messages targeting the aggregator's slot. Because the collection phase lacks a strict bound, memory allocation will grow indefinitely until the node crashes. This results in denial-of-service, a dropped node, and missed block/aggregator duties.
- **Drop reason**: No valid production-code evidence was provided to substantiate this [CONSENSUS VULN] claim.
- **Cited evidence**:

### DROP-13: aggregate / sign

- **Guard**: `AttestationIsNotSlashable`
- **Original severity**: CRITICAL
- **Description**: Teku and Lighthouse check whether the attestation is slashable (with Teku explicitly emitting 'RecordSignatureInSlashingDb') before producing and publishing the aggregate. Prysm, Grandine, and Lodestar do not perform this slashing protection check explicitly during the aggregation aggregation workflow.
- **Security note**: [LEAD] While validators inherently check for slashable actions before originally signing an attestation, re-checking at the aggregation stage (and recording the aggregate_and_proof signature) adds defense-in-depth. Since an aggregate encapsulates a previously signed attestation but under a different domain (AggregateAndProof), the absence of this check in the majority of clients is functionally safe but reveals an inconsistency in slashing database thoroughness.
- **Drop reason**: Evidence for the presence of the feature in the deviating clients is invalid or absent.
- **Cited evidence**:

### DROP-14: execute_layer_relation / optimistic_sync

- **Guard**: `MaxOptimisticDepthReached`
- **Original severity**: CRITICAL
- **Description**: When the maximum optimistic sync depth is exceeded, Prysm executes `InvalidateBlockAndDescendants` and rolls back the chain. In contrast, Lighthouse and Grandine safely halt optimistic import by transitioning to a regular sync or triggering an execution engine sync, without invalidating the chain itself.
- **Security note**: [CONSENSUS VULN] If an adversary spams the network with deeply nested optimistic blocks, or if the EL simply falls behind during heavy network load, Prysm will hit its maximum optimistic depth and actively invalidate a potentially canonical chain. This violates the specification (which dictates pausing, not invalidation) and will induce a deterministic chain split and consensus failure for Prysm nodes.
- **Drop reason**: No production-code path implements the alleged vulnerability (maximum optimistic depth limit triggering invalidation). Unsupported VULN claims are dropped.
