# EthAuditor — Unverified Leads (Needs Manual Review)

**Generated at**: 2026-06-22T09:24:23.948121+00:00

These B-class diffs could **not** be verified against source code during Phase 3. Unlike the false-positives file, these are **not** proven wrong — the evidence gate simply could not resolve concrete code evidence to confirm or refute them. Treat them as candidate leads requiring manual investigation, **not** as audit conclusions.

## Unverified Diffs (2)

### U-1: initial_sync / retry_failed_batch

- **Guard**: `IsMaxBatchProcessingAttemptsExceeded`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, grandine
- **Description**: When maximum batch processing attempts are exceeded, Lighthouse, Teku, and Lodestar actively penalize/disconnect the peer or abort the sync chain, while Prysm and Grandine lack an explicit transition or handling for this specific threshold in their state machines.
- **Why unverified**: There is no code evidence supplied for Lighthouse, Lodestar, Teku, or Prysm that demonstrates the state machine transitions or peer penalties triggered specifically when a 'maximum batch processing attempts exceeded' threshold is met. Thus, we cannot confirm whether this divergence is real.

### U-2: initial_sync / stalled

- **Guard**: `IsPeerBelowBadResponseThreshold`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Grandine enters a specific stalled state and clears its range and root requests cache when a peer falls below the response threshold. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not explicitly clear their caches, opting instead to downscore/report the peer and retry.
- **Why unverified**: No code evidence from Grandine contains the stalled state definition, peer response threshold monitoring, or root/range cache clearing logic. Consequently, there is insufficient code evidence to verify this claimed divergence.
