# EthAuditor — Implementation Difference Report

**Generated at**: 2026-06-26T05:14:42.775046+00:00
**Verified implementation differences**: 2

This report only lists cross-client implementation inconsistencies. Naming-only A-class diffs, extraction coverage metrics, gold-set coverage, fault-scenario matrices, spec-obligation diagnostics, false positives, and unverified leads are intentionally excluded from this main report.

## Summary

| Severity | Count |
|----------|-------|
| CRITICAL | 0 |
| MAJOR | 2 |
| MINOR | 0 |

| Workflow | Differences |
|----------|-------------|
| `initial_sync` | 2 |

## Deviating Clients

| Client | Differences where client deviates |
|--------|----------------------------------|
| **grandine** | 1 |
| **prysm** | 1 |

## Implementation Differences

### D-1: `initial_sync` / `processing_batch`

- **Severity**: MAJOR / CONFIRMED
- **Guard / condition**: `len(ib.blocks) == 0`
- **Deviating client(s)**: prysm
- **Compared client(s)**: prysm, lighthouse, grandine, teku, lodestar
- **Difference**: When requesting a range of blocks containing only empty slots, a peer should return a valid empty response. Teku (via `blocksToImport.isEmpty()`) and Lodestar correctly handle this as valid progress. Prysm's LSG has a transition `(len(ib.blocks) == 0) [FailSyncChain]`, suggesting it may incorrectly interpret this response as a peer failure, penalize the peer, and restart the sync process.
- **Impact**: An attacker could force a victim node (Prysm) to sync over a range of known empty slots. If the victim incorrectly penalizes honest peers for serving valid empty responses, the attacker can isolate the victim from its honest peers, making it easier to eclipse or stall. Scenario: empty_slot_sparse_response.
- **Evidence**:
  - prysm: `beacon-chain/sync/backfill/service.go` → `importBatches` L[165, 194]

### D-2: `initial_sync` / `selecting_target`

- **Severity**: MAJOR / CONFIRMED
- **Guard / condition**: `is_peer_relevant`
- **Deviating client(s)**: grandine
- **Compared client(s)**: prysm, lighthouse, grandine, teku, lodestar
- **Difference**: Prysm, Lighthouse, Teku, and Lodestar perform explicit peer status validation (chain compatibility, finalized status) before selecting a peer for range sync. Grandine's LSG abstracts this crucial step behind a single `find_chain_to_sync` guard, which does not model how irrelevant peers are filtered out or the failure case where no suitable peers are found.
- **Impact**: An attacker could present itself with an invalid status (e.g., wrong fork version). A client that doesn't properly gate on status might attempt to sync from this peer, fail, and waste time and resources, delaying its ability to join the correct network. Scenario: p2p_peer_status_gate.
- **Evidence**:
  - grandine: `p2p/src/sync_manager.rs` → `find_available_custodial_peers` L[1044, 1051]

## Filtered Candidates

- Rejected false positives: 3
- Unverified leads: 1
- Reclassified naming/location differences: 0

See `Audit_False_Positives.md` and `Audit_Unverified_Leads.md` for those non-conclusion candidates.
