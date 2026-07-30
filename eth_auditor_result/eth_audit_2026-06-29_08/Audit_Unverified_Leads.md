# EthAuditor — Unverified Leads (Needs Manual Review)

**Generated at**: 2026-06-29T08:49:38.335264+00:00

These B-class diffs could **not** be verified against source code during Phase 3. Unlike the false-positives file, these are **not** proven wrong — the evidence gate simply could not resolve concrete code evidence to confirm or refute them. Treat them as candidate leads requiring manual investigation, **not** as audit conclusions.

## Unverified Diffs (4)

### U-1: initial_sync / syncing

- **Guard**: `StallTimeout`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm
- **Description**: Lighthouse, Grandine, Teku, and Lodestar have explicit mechanisms to detect and recover from a sync stall, such as timeouts or lack of progress checks. Lighthouse transitions to a 'stalled' state on 'RpcRequestSendError::NoPeer', Teku uses a 'StallCheckIntervalElapsed' guard, Grandine uses a batch request timeout, and Lodestar removes peerless chains. Prysm's LSG does not model an equivalent periodic stall check or timeout-based recovery mechanism.
- **Why unverified**: The claim that Lighthouse, Grandine, and Lodestar have explicit sync stall detection is not supported by the provided evidence. While the evidence for Teku confirms the feature (`teku::B-1::3`), the evidence for the deviating client, Prysm, is insufficient to confirm the absence of the feature. As the baseline for comparison is unconfirmed for most clients, a divergence cannot be established.

### U-2: initial_sync / syncing

- **Guard**: `SyncTargetInvalidated`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lighthouse
- **Description**: Prysm, Grandine, Teku, and Lodestar have explicit logic to handle a change in the sync target (target drift), which can be caused by a reorg. Prysm transitions from 'syncing_to_finalized' to 'syncing_to_head', Teku uses a 'SyncTargetChanged' guard, and Lodestar/Grandine have mechanisms to remove/restart outdated chains. The Lighthouse LSG for initial_sync lacks an explicit transition to handle a change in the finalized checkpoint or target head during the 'syncing_chain' state.
- **Why unverified**: The claim that Lighthouse lacks a mechanism to handle sync target changes is not proven by the provided evidence. Furthermore, the claims that Grandine and Teku possess this feature are also not supported by their respective evidence. While Prysm and Lodestar do show evidence of this feature, the overall divergence is not established.

### U-3: initial_sync / handling_invalid_batch

- **Guard**: `MaxProcessingAttemptsExceeded`
- **Original Severity**: MAJOR
- **Deviating client(s)**: lodestar
- **Description**: When a sync batch repeatedly fails processing, Lodestar fails the entire sync chain and penalizes all peers associated with that chain. Other clients (Prysm, Lighthouse, Teku, Grandine) handle batch failures by penalizing only the single peer that provided the invalid batch and retrying with a different peer.
- **Why unverified**: The central claim that Lodestar penalizes all peers on a chain for a single bad batch is not supported by the provided evidence. Evidence for most other clients (Prysm, Teku, Grandine) regarding their handling strategy is also absent, making it impossible to confirm the described divergence.

### U-4: initial_sync / validating_batch

- **Guard**: `IsBatchEmptyButValid`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, lighthouse, grandine, lodestar
- **Description**: Teku's LSG explicitly models the correct handling of a valid but empty batch response (due to skipped slots) with the transition 'BatchIsValidButEmpty' -> 'RequestNextBlockByRoot'. The LSGs for Prysm, Lighthouse, Grandine, and Lodestar do not explicitly model this specific success case, showing only generic success/failure paths, which reduces confidence in their handling of this edge case.
- **Why unverified**: The diff's premise that Teku explicitly handles valid but empty batches is contradicted by the sub-agent's findings, which found no supporting evidence. Furthermore, the evidence for all allegedly deviating clients (Prysm, Lighthouse, Grandine, Lodestar) is also insufficient to determine their behavior in this scenario. The divergence cannot be confirmed.
