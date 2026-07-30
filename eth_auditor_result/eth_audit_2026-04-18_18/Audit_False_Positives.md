# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-04-18T18:23:13.136211+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (8)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: regular_sync / regular_sync.await_execution_layer_response

- **Guard**: `EngineApiRequestTimedOut`
- **Original Severity**: CRITICAL
- **Description**: Lodestar's model shows that if an Engine API request to the Execution Layer (EL) times out, it considers this a critical error and halts the node using `HaltNodeOnCriticalError`. Other clients typically implement more resilient error handling, such as retries or falling back to an alternate EL, which is not explicitly modeled here as a node-halting failure.
- **Rejection Reason**: The Lodestar sub-agent found direct code evidence (`this.rpc.fetchWithRetries`) showing that Lodestar implements a retry mechanism for Engine API requests. This contradicts the model's claim that the node halts on a timeout, making the diff a false positive.

### FP-2: regular_sync / regular_sync.handling_invalid_payload

- **Guard**: `InvalidPayloadHasNoLatestValidHash`
- **Original Severity**: CRITICAL
- **Description**: When the EL returns an `INVALID` status without a `latestValidHash`, clients diverge significantly. Prysm treats this as a critical failure, transitioning to a `vuln_invalid_el_rollback` state that halts the node (`HaltOnInvalidForkchoiceUpdate`). Teku attempts recovery by requesting a full resync from the EL (`RequestELResync`). Lighthouse and Lodestar simply invalidate the block and its descendants.
- **Rejection Reason**: The Prysm sub-agent provided code evidence showing that when an `INVALID` status is received without a `latestValidHash`, the client logs a warning and continues, explicitly *not* halting. This directly refutes the model's claim of a critical DoS vulnerability in Prysm. The behavior of Teku could not be verified from the provided evidence.

### FP-3: checkpoint_sync / initializing

- **Guard**: `IsTrustedCheckpointAvailableInStorage`
- **Original Severity**: MAJOR
- **Description**: Grandine includes an optimization to check for a checkpoint state in its local database (`IsTrustedCheckpointAvailableInStorage`) before attempting to fetch one from the network. If found, it loads the state via `LoadCheckpointStateFromDB` and skips the fetching phase. The other four clients (Prysm, Lighthouse, Teku, Lodestar) always proceed to fetch the anchor data from a remote source.
- **Rejection Reason**: The diff claims this optimization is unique to Grandine. However, evidence from Teku's sub-agent shows Teku implements the same logic (checking local storage for a checkpoint before fetching), invalidating the premise that the other four clients always fetch remotely.

### FP-4: checkpoint_sync / initializing

- **Guard**: `HasTrustedCheckpointSyncUrl`
- **Original Severity**: MAJOR
- **Description**: Lodestar explicitly differentiates between two remote sources for checkpoints: a trusted API URL (`HasTrustedCheckpointSyncUrl` -> `fetch_from_api`) and P2P peers (`IsTrustedCheckpointConfigured` -> `fetch_from_peers`). Other clients model a single, generic remote fetching process.
- **Rejection Reason**: The diff claims Lodestar is unique in its ability to fetch a checkpoint from a specific trusted URL. Evidence shows that Teku has an identical feature, making the described divergence not specific to Lodestar and invalidating the diff's premise.

### FP-5: checkpoint_sync / initializing_fork_choice

- **Guard**: `CheckpointStateIsMalformed`
- **Original Severity**: MAJOR
- **Description**: Prysm performs an additional validation check for a malformed state during its `saving_anchor` state (part of the `initializing_fork_choice` group). Lighthouse, Grandine, Teku, and Lodestar complete all validation checks before this stage. This indicates Prysm either has a redundant check or a unique validation step performed during the state-saving process.
- **Rejection Reason**: The diff's premise is that Prysm deviates from a baseline where all other clients complete validation early. This baseline is incorrect. Lodestar's sub-agent provided evidence that it performs significant validation much later in the process (during backfill), invalidating the grouping.

### FP-6: checkpoint_sync / backfilling

- **Guard**: `IsBackfillConfigured`
- **Original Severity**: MAJOR
- **Description**: Lighthouse has a significantly different architecture for backfill. Instead of treating it as the final stage of checkpoint sync, it marks checkpoint sync complete after the forward sync and transitions to regular gossip sync. The backfill process (`StartBackfillSync`) is then initiated from within the regular sync workflow. Prysm, Grandine, Teku, and Lodestar all model backfill as an integral part of the checkpoint sync workflow itself.
- **Rejection Reason**: The diff claims Lighthouse's architecture (separating backfill from the main sync process) is a unique deviation. Evidence from Prysm's sub-agent shows it has a similar architecture, where backfill is a distinct background service. This invalidates the premise that Lighthouse is the sole deviating client.

### FP-7: aggregate / prysm.requesting_aggregate

- **Guard**: `BeaconNodeAttestationDataIsMalformed`
- **Original Severity**: CRITICAL
- **Description**: Prysm's model includes a state 'vuln_signing_unvalidated_data' reached when attestations from the beacon node are malformed. The workflow proceeds from this state to slashing protection checks and then signing. This implies Prysm may attempt to sign an aggregate constructed from potentially invalid data. Other clients (e.g., Lighthouse, Teku) have failure paths on similar conditions that lead to aborting the duty, not proceeding towards signing.
- **Rejection Reason**: The diff is rejected because code evidence for Prysm shows the opposite of the model's claim. Prysm's code contains explicit validation functions (`convertAttestationDataToProto`, `IsValidAttestationIndices`) that return errors on malformed or nil attestation data from the beacon node, preventing the validator from signing it. This is a model inaccuracy.

### FP-8: aggregate / lodestar.unsubscribing_from_subnet

- **Guard**: `TRUE`
- **Original Severity**: MAJOR
- **Description**: Lodestar explicitly models unsubscribing from the attestation subnet via 'UnsubscribeFromAttestationSubnet' after its aggregation duty is complete. Lighthouse and Grandine model subscribing but not the corresponding unsubscription within this workflow. Prysm and Teku do not model subscription management here at all. Failing to unsubscribe leads to receiving unnecessary gossip traffic.
- **Rejection Reason**: The diff is rejected because the central claim—that Lodestar explicitly unsubscribes from the attestation subnet—is not supported by the provided code evidence. Evidence from all other clients also shows an absence of this feature, suggesting there is no divergence and the model is inaccurate about Lodestar's behavior.
