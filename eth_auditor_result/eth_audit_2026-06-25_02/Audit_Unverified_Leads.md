# EthAuditor — Unverified Leads (Needs Manual Review)

**Generated at**: 2026-06-25T02:38:59.017653+00:00

These B-class diffs could **not** be verified against source code during Phase 3. Unlike the false-positives file, these are **not** proven wrong — the evidence gate simply could not resolve concrete code evidence to confirm or refute them. Treat them as candidate leads requiring manual investigation, **not** as audit conclusions.

## Unverified Diffs (2)

### U-1: initial_sync / awaiting_peers

- **Guard**: `HasMinimumSyncPeers`
- **Original Severity**: MINOR
- **Deviating client(s)**: lighthouse, grandine, lodestar
- **Description**: Before selecting a sync target, Prysm and Teku wait for a minimum number of peers using the `HasMinimumSyncPeers` guard. In contrast, Lighthouse, Grandine, and Lodestar proceed as soon as any suitable peer is available, using guards like `IsPeerChainAheadAndUnknown` or `ArePeersAvailable`.
- **Why unverified**: The provided evidence is insufficient to confirm or deny the core claim of the diff. No relevant code was found for the deviating clients (Lighthouse, Grandine, Lodestar) to determine if they proceed with sync without a minimum peer count. While evidence for Prysm (`prysm::B-1::9`, `prysm::B-1::11`) and a configuration option for Teku (`teku::B-1::3`) suggest they have logic related to a minimum peer count, the behavior of the deviating clients cannot be verified.

### U-2: initial_sync / downloading_blocks

- **Guard**: `IsErrorPeerFault`
- **Original Severity**: MAJOR
- **Deviating client(s)**: grandine, teku
- **Description**: Clients exhibit different strategies for handling a peer fault during batch download. Grandine uses `RemovePeer`, a stronger action than the `PenalizePeer` action used by Prysm, Lighthouse, and Lodestar. Teku handles timeouts by penalizing the peer and resetting its state machine back to `selecting_chain`, a more significant reset than the local retries performed by other clients.
- **Why unverified**: There is no evidence to support the described diverging behaviors in Grandine and Teku. The provided snippets for these clients are unrelated to fault handling during a sync batch download. While evidence for Prysm (`prysm::B-2::1`) shows a mechanism for penalizing peers with bad responses, the specific diverging strategies of the other clients cannot be confirmed.
