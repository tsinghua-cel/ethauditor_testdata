# EthAuditor — Implementation Difference Report

**Generated at**: 2026-06-29T08:49:38.333288+00:00
**Verified implementation differences**: 1

This report only lists cross-client implementation inconsistencies. Naming-only A-class diffs, extraction coverage metrics, gold-set coverage, fault-scenario matrices, spec-obligation diagnostics, false positives, and unverified leads are intentionally excluded from this main report.

## Summary

| Severity | Count |
|----------|-------|
| CRITICAL | 0 |
| MAJOR | 1 |
| MINOR | 0 |

| Workflow | Differences |
|----------|-------------|
| `initial_sync` | 1 |

## Deviating Clients

| Client | Differences where client deviates |
|--------|----------------------------------|
| **prysm** | 1 |

## Implementation Differences

### D-1: `initial_sync` / `selecting_sync_target`

- **Severity**: MAJOR / CONFIRMED
- **Guard / condition**: `PeerHasAdvancedFinalizedCheckpoint`
- **Deviating client(s)**: prysm
- **Compared client(s)**: prysm, lighthouse, grandine, teku, lodestar
- **Difference**: Prysm implements an explicit two-phase initial sync strategy, first syncing to a peer's finalized checkpoint before switching to sync to the chain head. This is confirmed by logic that selects peers based on their finalized status. Lighthouse and Teku use a more unified range sync model. Lodestar's strategy could not be confirmed. This represents an architectural trade-off.
- **Insufficient-evidence client(s)**: lodestar
- **Impact**: The two-phase approach can be more robust against long-range forks, as it first establishes a common, finalized ancestor before dealing with volatile head blocks. The unified approach might be faster but could expend more effort on non-canonical chains if it picks a peer on a minority fork. This represents an architectural trade-off.
- **Evidence**:
  - prysm: `beacon-chain/sync/pending_blocks_queue.go` → `getBestPeers` L[299, 305]

## Filtered Candidates

- Rejected false positives: 1
- Unverified leads: 4
- Reclassified naming/location differences: 1

See `Audit_False_Positives.md` and `Audit_Unverified_Leads.md` for those non-conclusion candidates.
