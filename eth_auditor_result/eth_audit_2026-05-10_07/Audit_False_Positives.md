# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-05-10T07:24:31.182544+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (3)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: block_generate / payload_request

- **Guard**: `IsMevBoostEnabled`
- **Original Severity**: MAJOR
- **Description**: Prysm, Lighthouse, Grandine, and Lodestar support MEV-Boost integration (checking IsMevBoostEnabled and executing RequestBuilderBid). Teku's block_generate workflow entirely omits the MEV path and solely requests local execution payloads.
- **Rejection Reason**: Code evidence shows Teku has explicit MEV-Boost integration via BuilderGetPayload, refuting the claim that it entirely omits the MEV path.

### FP-2: aggregate / collecting

- **Guard**: `IsAttestationTooOld`
- **Original Severity**: CRITICAL
- **Description**: Lodestar allows excessively old attestations to accumulate without bound (TriggerOOM), while Prysm, Lighthouse, and Teku enforce strict time/slot limits and drop old attestations immediately.
- **Rejection Reason**: Code evidence shows this is a false positive. Lodestar explicitly drops excessively old attestations, checking `slot < lowestPermissibleSlot` before inserting them into the aggregated attestation pool, which prevents the claimed Out-Of-Memory (OOM) accumulation.

### FP-3: execute_layer_relation / awaiting_payload_status

- **Guard**: `ExecutionPayloadTimeout`
- **Original Severity**: MAJOR
- **Description**: Lighthouse uniquely checks for ExecutionPayloadTimeout during payload evaluation and falls back to local payload generation. Prysm, Grandine, Teku, and Lodestar do not enforce an explicit timeout during this specific state, relying on broader connection drops.
- **Rejection Reason**: No code evidence was found supporting the claim that Lighthouse implements an explicit ExecutionPayloadTimeout guard and fallback. The diff appears to be a hallucination regarding Lighthouse's unique behavior.
