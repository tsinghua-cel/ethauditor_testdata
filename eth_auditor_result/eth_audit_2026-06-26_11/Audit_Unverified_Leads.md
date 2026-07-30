# EthAuditor — Unverified Leads (Needs Manual Review)

**Generated at**: 2026-06-26T11:09:47.932098+00:00

These B-class diffs could **not** be verified against source code during Phase 3. Unlike the false-positives file, these are **not** proven wrong — the evidence gate simply could not resolve concrete code evidence to confirm or refute them. Treat them as candidate leads requiring manual investigation, **not** as audit conclusions.

## Unverified Diffs (5)

### U-1: initial_sync / processing_batch, requesting_blocks, selecting_sync_type

- **Guard**: `BatchProcessResult::NonFaultyFailure, !current.hasSameTarget(chain), remote.finalizedEpoch > local.finalizedEpoch`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, grandine
- **Description**: Lighthouse, Teku, and Lodestar have explicit transitions to handle a chain reorg during initial sync, which invalidates the current sync target. They use guards like `BatchProcessResult::NonFaultyFailure`, `!current.hasSameTarget(chain)`, or re-evaluation of the remote peer's finalized root. The LSGs for Prysm and Grandine lack a specific mechanism for detecting target invalidation due to a reorg, which could delay recovery.
- **Why unverified**: The sub-agent could not find evidence to either confirm or refute the presence of a reorg detection mechanism in Grandine's initial sync logic. No evidence was provided for Prysm. Therefore, the verdict is insufficient evidence for both clients.

### U-2: initial_sync / validating_batches

- **Guard**: `back_sync.verify_blocks`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Prysm, Lighthouse, Teku, and Lodestar correctly model the handling of valid P2P responses that are sparse due to empty slots as a non-error condition. In contrast, Grandine's LSG does not explicitly differentiate between a valid sparse response and a protocol failure in its `validating_batches` state, creating ambiguity and a risk of incorrectly penalizing an honest peer.
- **Why unverified**: The sub-agent could not find the relevant P2P response handling logic in Grandine to confirm or refute the claim that it incorrectly handles sparse responses. The provided evidence was insufficient to make a determination. However, evidence for Prysm (`prysm::B-3::3`) does confirm that it correctly handles this case as a non-error condition, as the diff expects.

### U-3: initial_sync / handling_failure, penalizing_peer

- **Guard**: `BatchExpired, res.err`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine, lodestar
- **Description**: There is a divergence in handling the blob availability window boundary. Scenario analysis indicates that Grandine and Lodestar's logic may incorrectly penalize peers who correctly refuse to serve blobs older than the availability window. The LSGs for Prysm, Lighthouse, and Teku do not model this boundary check at all, making their behavior unconfirmed but highlighting a widespread modeling gap for this critical consensus rule.
- **Why unverified**: The sub-agent's findings for both Grandine and Lodestar were 'ABSENT', meaning no relevant code could be found to either confirm or refute the claim of incorrect peer penalization at the blob availability window boundary. The evidence is insufficient to make a verdict.

### U-4: initial_sync / selecting_target, requesting_blocks

- **Guard**: `all`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Grandine's LSG lacks a mechanism for detecting and handling a change in the sync target (target drift), which can occur during a reorg or when a better peer is found. All other clients have a mechanism for this: Lighthouse (`IsChainTargetOutdated`), Teku (`!current.hasSameTarget(chain)`), Lodestar (`syncChain.isRemovable`), and Prysm (re-selection after each batch).
- **Why unverified**: The sub-agent's finding for Grandine was 'ABSENT'. While it found a reorg event channel, there was no evidence of it being used during initial sync to handle target drift. This absence of evidence is not sufficient to confirm the diff.

### U-5: initial_sync / validating_batch

- **Guard**: `ErrBlobBlockMisaligned`
- **Original Severity**: CRITICAL
- **Deviating client(s)**: teku
- **Description**: Teku's initial_sync LSG does not explicitly model the failure case for blob sidecar inclusion proof validation. While the code may handle it, the modeled control flow lacks a transition from the block processing state for this specific, critical validation failure. Prysm, Lighthouse, Grandine, and Lodestar all have explicit paths to an error/handling state upon validation failure of a batch containing blobs.
- **Why unverified**: This diff claims a critical modeling gap in Teku and asserts that all other clients have the correct validation path. However, the evidence provided for ALL clients, including Teku, was irrelevant to blob sidecar inclusion proof validation during sync. There is insufficient evidence to confirm the deviation in Teku or the correctness of any other client.
