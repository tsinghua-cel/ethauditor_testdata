# EthAuditor — Unverified Leads (Needs Manual Review)

**Generated at**: 2026-06-25T14:19:05.585926+00:00

These B-class diffs could **not** be verified against source code during Phase 3. Unlike the false-positives file, these are **not** proven wrong — the evidence gate simply could not resolve concrete code evidence to confirm or refute them. Treat them as candidate leads requiring manual investigation, **not** as audit conclusions.

## Unverified Diffs (4)

### U-1: initial_sync / Targeting

- **Guard**: `N/A (Workflow-level)`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine
- **Description**: When the network's head or finalized checkpoint changes during sync (target drift), Prysm, Lighthouse, Teku, and Lodestar have mechanisms to re-evaluate their sync target (`err == nil` loop in Prysm, `is_outdated` guard in Lighthouse, `IsPeerSyncSuitable` check in Teku, `syncChain.isRemovable` check in Lodestar). Grandine's LSG lacks an explicit transition for this, potentially causing it to sync an obsolete chain until a timeout or other error occurs.
- **Why unverified**: The sub-agent reported that the provided code evidence for Grandine was insufficient to confirm or deny the presence of a sync target re-evaluation mechanism. The snippets were unrelated to the core sync logic for handling target drift.

### U-2: initial_sync / applying_batch

- **Guard**: `IsBlockBatchEmpty`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm
- **Description**: When receiving a response for a range of empty slots, the response will correctly contain zero blocks. Prysm's LSG shows this triggers an error (`len(ib.blocks) == 0` -> `handling_error`), treating a valid response as a failure. Lodestar's LSG shows it handles this case correctly as a non-error. The LSGs for Lighthouse, Grandine and Teku are too abstract to determine their behavior from the model alone.
- **Why unverified**: The provided code evidence for Prysm is insufficient to confirm or deny the claim that it treats a valid empty batch response as an error. The snippets relate to managing a 'bad block' cache and do not show the logic for processing received block batches.

### U-3: initial_sync / Recovery

- **Guard**: `IsMaxDownloadAttemptsExceeded`
- **Original Severity**: MAJOR
- **Deviating client(s)**: prysm, grandine, teku
- **Description**: Lodestar and Lighthouse implement explicit, stateful, and bounded retry mechanisms for batch failures (`download_retry` / `processing_retry` states with `MAX_..._ATTEMPTS` guards). Prysm, Grandine, and Teku use more generic error loops that do not expose equivalent per-batch attempt limits in their LSGs, potentially leading to different behavior under persistent, non-fatal errors.
- **Why unverified**: The evidence for Prysm, Grandine, and Teku is insufficient to confirm that they lack bounded retry mechanisms. The provided snippets are primarily configuration values or unrelated logic, not the implementation of the sync error handling loop. While evidence confirms Lighthouse has the feature (as described), the core claim about the deviating clients cannot be verified.

### U-4: initial_sync / stalled

- **Guard**: `IsSyncStalled`
- **Original Severity**: MAJOR
- **Deviating client(s)**: teku
- **Description**: While most clients have a recovery mechanism for sync stalls, Teku's LSG shows that a stall (`STALL_CHECK_INTERVAL` elapsed without progress) leads to a terminal `stalled` state, from which there is no recovery within this workflow. Other clients like Lighthouse, Grandine, and Lodestar implement recovery loops (e.g., retrying, re-selecting peers), and Prysm's code performs a full resync.
- **Why unverified**: The evidence for Teku confirms the existence of a `SyncStallDetector` (`teku::B-5::5`), but does not show what action is taken when a stall is detected. Therefore, it is not possible to confirm or deny the claim that a stall leads to a terminal state with no recovery. Evidence for other clients (Grandine, Lighthouse) confirms they have recovery mechanisms, but this does not prove the claim about Teku.
