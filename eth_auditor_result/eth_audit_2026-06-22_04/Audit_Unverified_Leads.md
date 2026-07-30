# EthAuditor — Unverified Leads (Needs Manual Review)

**Generated at**: 2026-06-22T04:38:24.617983+00:00

These B-class diffs could **not** be verified against source code during Phase 3. Unlike the false-positives file, these are **not** proven wrong — the evidence gate simply could not resolve concrete code evidence to confirm or refute them. Treat them as candidate leads requiring manual investigation, **not** as audit conclusions.

## Unverified Diffs (4)

### U-1: initial_sync / initial_sync.process_batches

- **Guard**: `IsParentUnknown`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm
- **Description**: When encountering a block with an unknown parent during initial sync, Lighthouse and Grandine immediately clean up descendants using RemoveAndDownscoreDescendants and transition back to wait_for_peers. Teku and Lodestar instead transition to retry_failed_batch (with Teku downscoring the peer and Lodestar reporting the peer). Prysm completely lacks an explicit transition handling for IsParentUnknown.
- **Why unverified**: No code evidence from Grandine, Lighthouse, Lodestar, Prysm, or Teku contains references to IsParentUnknown, RemoveAndDownscoreDescendants, or the corresponding FSM transitions in initial sync batch processing. The provided snippets are either absent, unsupported, or cover unrelated features.

### U-2: initial_sync / initial_sync.fetch_batches

- **Guard**: `IsBlobValidationFailure`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: During block/blob download in initial sync, Teku explicitly defines a transition for IsBlobValidationFailure to downscore the peer and move to retry_failed_batch. Other clients (Prysm, Lighthouse, Grandine, Lodestar) do not isolate blob validation failures into a dedicated state transition, either grouping them under generic batch processing errors or lacking a specific scoring response in their sync loop transitions.
- **Why unverified**: While Prysm contains references to IsBlobValidationFailure (prysm::B-2::2) and peer downscoring for invalid blobs (prysm::B-2::4), the evidence for the main deviating client, Teku, is unsupported. Teku's snippets only contain configurations and lack peer scoring or state transition logic associated with blob validation failures.

### U-3: initial_sync / initial_sync.complete

- **Guard**: `IsHistoricalSyncActive`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: Upon completing the initial sync, Teku's state machine checks if historical sync is active via IsHistoricalSyncActive and loops back to wait_for_peers using UpdateSyncState to fetch historical blocks. In contrast, Prysm, Lighthouse, Grandine, and Lodestar treat complete as a terminal state in this workflow and manage historical backfill externally.
- **Why unverified**: The provided code snippets do not contain the termination flow of the initial sync or the usage of the IsHistoricalSyncActive guard in Teku's state machine. Evidence is missing, empty, or off-topic.

### U-4: initial_sync / initial_sync.stalled

- **Guard**: `ShouldReSync`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: Grandine introduces a dedicated stalled state when a range request times out (IsRangeRequestTimedOut), recovering via ShouldReSync and TriggerReSync to reset back to wait_for_peers. Other clients (Prysm, Lighthouse, Teku, Lodestar) do not have a separate stalled state or a ShouldReSync transition, handling timeouts via direct downscoring or standard peer/batch retry mechanisms.
- **Why unverified**: Grandine's retrieved code lacks any evidence of a dedicated stalled state or the ShouldReSync guard/TriggerReSync transition. Although Prysm exhibits similar background re-sync logic (prysm::B-4::3, prysm::B-4::4), we cannot verify the primary claim regarding Grandine's state machine due to insufficient evidence.
