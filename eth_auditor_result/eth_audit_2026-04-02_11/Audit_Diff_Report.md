# EthAuditor — Audit Diff Report

**Generated at**: 2026-04-02T11:47:20.130823+00:00
**Logic Diff Rate (B-class)**: 0.9535
**Force Stopped**: False
**Convergence Reason**: A-class delta stabilized at iteration 15: prev=4, cur=4, delta_rate=0.0000 < threshold 0.1.

## Executive Summary

This report compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **85** differences were identified: **4** A-class (vocabulary/naming misalignment, auto-resolved) and **81** B-class (genuine structural/logic divergences requiring human review). The most divergent workflow is **`regular_sync`** with 23 diffs (22 B-class). The client with the most unique implementation choices is **lodestar** (involved in 78 diffs, 75 B-class).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 4 |
| B-class (structural logic) diffs | 81 |
| — 🔴 CRITICAL | 0 |
| — 🟠 MAJOR | 0 |
| — 🟡 MINOR | 1 |
| Total diffs | 85 |
| Workflows with full agreement | 0 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `regular_sync` | 1 | 22 | 23 | 78% |
| `aggregate` | 2 | 12 | 14 | 77% |
| `initial_sync` | 1 | 13 | 14 | 78% |
| `checkpoint_sync` | 0 | 12 | 12 | 77% |
| `execute_layer_relation` | 0 | 9 | 9 | 78% |
| `attestation_generate` | 0 | 7 | 7 | 77% |
| `block_generate` | 0 | 6 | 6 | 77% |

## Per-Client Deviation Ranking

| Client | A-class | B-class | Total Diffs Involved |
|--------|---------|---------|----------------------|
| **lodestar** | 3 | 75 | 78 |
| **lighthouse** | 4 | 71 | 75 |
| **prysm** | 2 | 71 | 73 |
| **grandine** | 3 | 64 | 67 |
| **teku** | 0 | 0 | 0 |

## A-Class Vocabulary Alignment Diffs

These differences reflect **naming misalignment only** — the underlying logic is equivalent. The system has generated rename directives to align vocabulary across clients.

### A-1: initial_sync / lighthouse.initial_sync.await_response

- **Guard**: `IsPeerRespondingToRangeRequest`
- **Clients involved**: lighthouse, grandine
- **Rename directive**: In lighthouse, rename action 'HandleRangeBlocks' to 'ProcessReceivedBlocks' for consistency with grandine. Both actions process received blocks from a range sync response.

### A-2: regular_sync / lighthouse.regular_sync.handle_gossip_aggregate

- **Guard**: `IsGossipMessageValid`
- **Clients involved**: lighthouse, lodestar
- **Rename directive**: In lighthouse, rename guard 'IsGossipMessageValid' to 'IsGossipMessageValidSignature' for aggregate messages, aligning with lodestar's more specific guard.

### A-3: aggregate / prysm.aggregate.combine_and_sign

- **Guard**: `IsAggregateSlashingProtected`
- **Clients involved**: prysm, lighthouse, grandine, lodestar
- **Rename directive**: In prysm, rename guard 'IsAggregateSlashingProtected' to 'SufficientAttestationsForAggregation' for the combination step, aligning with lighthouse and lodestar's more direct check for attestation sufficiency.

### A-4: aggregate / grandine.aggregate.combine_and_sign

- **Guard**: `IsAggregateSlashingProtected`
- **Clients involved**: prysm, lighthouse, grandine, lodestar
- **Rename directive**: In grandine, rename guard 'IsAggregateSlashingProtected' to 'SufficientAttestationsForAggregation' for the combination step, aligning with lighthouse and lodestar's more direct check for attestation sufficiency.

## B-Class Structural Logic Differences

These are **genuine design divergences** between client implementations that require human review. They reflect architectural choices, not naming inconsistencies.

### 🟡 Minor — Extra/Missing Transitions, Granularity Differences (1)

#### B-1: aggregate / prysm.aggregate.unsubscribe_subnet

- **Guard**: `TRUE`
- **Clients involved**: grandine, lighthouse, lodestar, prysm
- **Description**: prysm and grandine do not explicitly 'ClearCollectedAttestations' in 'unsubscribe_subnet'/'cleanup', while lighthouse and lodestar do. prysm also includes 'ClearCollectedAttestations' earlier in 'combine_and_sign'. | prysm and lodestar transition to 'complete' (terminal) state. Lighthouse and grandine loop back to fetch duties.

## Agreement

No workflows show complete agreement across all clients. Every workflow has at least one A-class or B-class diff.

## Iteration Trend

| Iter | A-class | B-class | Logic Diff Rate |
|------|---------|---------|-----------------|
| 1 | 8 | 108 | 0.9310 |
| 2 | 22 | 0 | 0.0000 |
| 3 | 25 | 38 | 0.6032 |
| 4 | 57 | 51 | 0.4722 |
| 5 | 22 | 32 | 0.5926 |
| 6 | 12 | 71 | 0.8554 |
| 7 | 1 | 54 | 0.9818 |
| 8 | 21 | 0 | 0.0000 |
| 9 | 18 | 41 | 0.6949 |
| 10 | 8 | 108 | 0.9310 |
| 11 | 3 | 119 | 0.9754 |
| 12 | 33 | 59 | 0.6413 |
| 13 | 12 | 106 | 0.8983 |
| 14 | 4 | 51 | 0.9273 |
| 15 | 4 | 82 | 0.9535 |
