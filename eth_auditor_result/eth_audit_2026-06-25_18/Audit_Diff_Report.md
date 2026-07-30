# EthAuditor — Implementation Difference Report

**Generated at**: 2026-06-25T18:53:29.944775+00:00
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
| **grandine** | 1 |
| **prysm** | 1 |
| **teku** | 1 |

## Implementation Differences

### D-1: `initial_sync` / `initial_sync.handling_failure`

- **Severity**: MAJOR / DOWNGRADED
- **Guard / condition**: `IsRetryLimitExceeded`
- **Deviating client(s)**: prysm, grandine, teku
- **Compared client(s)**: prysm, lighthouse, grandine, teku, lodestar
- **Difference**: The claim that Prysm, Grandine, and Teku all lack explicit bounded retries is partially incorrect. Prysm's provided code appears to lack a bound, but Teku's code shows an explicit bound. Evidence for Grandine is insufficient. This is a minor, inconsistent deviation rather than a widespread issue.
- **Impact**: The potential for a DoS attack is limited to Prysm among the clients with sufficient evidence. The impact is reduced as this is not a common deviation.
- **Evidence**:
  - prysm: `beacon-chain/sync/backfill/batch.go` → `waitUntilReady` L[276, 287]
  - teku: `beacon/sync/src/main/java/tech/pegasys/teku/beacon/sync/historical/HistoricalBatchFetcher.java` → `shouldRetryBlocksAndBlobSidecarsByRangeRequest` L[257, 259]

## Filtered Candidates

- Rejected false positives: 1
- Unverified leads: 5
- Reclassified naming/location differences: 0

See `Audit_False_Positives.md` and `Audit_Unverified_Leads.md` for those non-conclusion candidates.
