# EthAuditor — Audit Diff Report

**Generated at**: 2026-06-09T08:09:02.001685+00:00
**Logic Diff Rate (B-class)**: 0.0000
**Force Stopped**: False
**Convergence Reason**: [execute_layer_relation] B-class converged at iter 2 (b_iter 1): stable at 0 ([0, 0])

## Executive Summary

This security-focused audit compares 5 Ethereum consensus clients (prysm, lighthouse, grandine, teku, lodestar) across 7 core workflows. A total of **0** differences were identified: **0** A-class (vocabulary/naming, auto-resolved) and **0** B-class (structural logic divergences). All clients are in **full agreement** on 7 workflow(s): `aggregate`, `attestation_generate`, `block_generate`, `checkpoint_sync`, `execute_layer_relation`, `initial_sync`, `regular_sync`. The most divergent workflow is **`aggregate`** with 0 diffs (0 B-class). The client with the most unique implementation choices is **grandine** (deviating in 0 B-class diffs).

## Summary

| Metric | Count |
|--------|-------|
| A-class (vocabulary alignment) diffs | 0 |
| B-class (structural logic) diffs | 0 |
| — 🔴 CRITICAL | 0 |
| — 🟠 MAJOR | 0 |
| — 🟡 MINOR | 0 |
| 🚨 Consensus Vulnerabilities | 0 |
| Total diffs | 0 |
| Workflows with full agreement | 7 |

## Per-Workflow Summary

| Workflow | A-class | B-class | Total | Similarity |
|----------|---------|---------|-------|------------|
| `aggregate` | 0 | 0 | 0 | 100% |
| `attestation_generate` | 0 | 0 | 0 | 100% |
| `block_generate` | 0 | 0 | 0 | 100% |
| `checkpoint_sync` | 0 | 0 | 0 | 100% |
| `execute_layer_relation` | 0 | 0 | 0 | 100% |
| `initial_sync` | 0 | 0 | 0 | 100% |
| `regular_sync` | 0 | 0 | 0 | 100% |

## Per-Client Deviation Ranking

| Client | A-class | B-class (involved) | B-class (deviating) | Total |
|--------|---------|--------------------|--------------------|-------|
| **grandine** | 0 | 0 | 0 | 0 |
| **lighthouse** | 0 | 0 | 0 | 0 |
| **lodestar** | 0 | 0 | 0 | 0 |
| **prysm** | 0 | 0 | 0 | 0 |
| **teku** | 0 | 0 | 0 | 0 |

## A-Class Vocabulary Alignment Diffs

✅ No vocabulary misalignment detected — all clients use consistent guard and action names.

## B-Class Structural Logic Differences

✅ No structural logic differences found — all clients implement identical state machines.

## Agreement

The following workflows show **complete agreement** across all clients (no A-class or B-class diffs detected):

- ✅ `aggregate`
- ✅ `attestation_generate`
- ✅ `block_generate`
- ✅ `checkpoint_sync`
- ✅ `execute_layer_relation`
- ✅ `initial_sync`
- ✅ `regular_sync`

## Iteration Trend

| Workflow | Iter | A-class | B-class | Logic Diff Rate |
|----------|------|---------|---------|-----------------|
| `initial_sync` | 1 | 0 | 0 | 0.0000 |
| `initial_sync` | 2 | 0 | 0 | 0.0000 |
| | | | | |
| `regular_sync` | 1 | 0 | 0 | 0.0000 |
| `regular_sync` | 2 | 0 | 0 | 0.0000 |
| | | | | |
| `checkpoint_sync` | 1 | 0 | 0 | 0.0000 |
| `checkpoint_sync` | 2 | 0 | 0 | 0.0000 |
| | | | | |
| `attestation_generate` | 1 | 0 | 0 | 0.0000 |
| `attestation_generate` | 2 | 0 | 0 | 0.0000 |
| | | | | |
| `block_generate` | 1 | 0 | 0 | 0.0000 |
| `block_generate` | 2 | 0 | 0 | 0.0000 |
| | | | | |
| `aggregate` | 1 | 0 | 0 | 0.0000 |
| `aggregate` | 2 | 0 | 0 | 0.0000 |
| | | | | |
| `execute_layer_relation` | 1 | 0 | 0 | 0.0000 |
| `execute_layer_relation` | 2 | 0 | 0 | 0.0000 |
