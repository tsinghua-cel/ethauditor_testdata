# Audit Diff Report — 真实性验证报告

**验证日期**: 2026-06-04
**被验证报告**: `output/Audit_Diff_Report.md` (生成于 2026-06-03T13:50:46)
**验证方法**: 对比 Audit_Diff_Report.md、Audit_Diff_Report.json、Audit_False_Positives.md 及 5 个 LSG_final.yaml 文件中的数据一致性，并抽样验证源码证据文件存在性。

---

## 一、总体评估

| 维度 | 结论 |
|------|------|
| **数据自洽性** | ⚠️ 部分不一致 |
| **数值准确性** | ⚠️ 部分偏差 |
| **证据可追溯性** | ✅ 基本可追溯 |
| **摘要与详情的对应** | ❌ 存在显著偏差 |

**总体判断**: 该报告大部分结构化数据（per-workflow 细分、similariy 计算、A/B-class 分类）与底层 JSON/LSG 数据一致，但存在**多处内部不一致**，主要涉及验证摘要的呈现方式、共识漏洞数量声称、以及客户端偏差排名统计。

---

## 二、验证详情

### 2.1 基础计数（✅ 通过）

| 指标 | 报告声称 | JSON 数据 | 一致性 |
|------|---------|-----------|--------|
| A-class diffs | 40 | 40 | ✅ |
| B-class diffs | 59 | 59 (b_class_diffs 数组) | ✅ |
| Total diffs | 99 | 99 | ✅ |
| CRITICAL | 18 | 18 | ✅ |
| MAJOR | 19 | 19 | ✅ |
| MINOR | 22 | 22 | ✅ |

Per-workflow 细分也完全匹配 JSON 数据（见 2.3 节）。

### 2.2 验证摘要 — 重大不一致（❌ 误导性呈现）

**MD 报告声称**:

| Verdict | Count |
|---------|-------|
| ✅ Confirmed | 27 |
| ⬇️ Downgraded | 32 |
| ❌ Rejected (false positive) | 12 |
| 🔄 Reclassified (B→A) | 13 |

**事实**:
- JSON 中 `b_class_diffs` 数组包含 59 个 diff（27 CONFIRMED + 32 DOWNGRADED），**不包含** rejected 或 reclassified
- JSON 中 `rejected_b_diffs` 数组包含 12 个**独立**的 diff
- JSON 中 `reclassified_to_a` 数组包含 13 个**独立**的 diff
- 实际原始 B-class diff 总数 = 59 + 12 + 13 = **84**

**问题**: 报告的 Summary 声称「B-class diffs = 59」，但 Verification Summary 表列出了 84 个裁决项（27+32+12+13=84）。报告没有说明 59 是**验证后保留的** B-class diffs（仅 confirmed + downgraded），而 rejected 和 reclassified 已从中移除。该呈现方式会造成混淆：读者可能误以为 12 个 rejected 和 13 个 reclassified 是 59 个 B-class diff 的子集，实际它们是额外的 25 个 diff。

### 2.3 Per-Workflow 细分（✅ 通过）

| Workflow | A-class | B-class | 报告 Total | JSON Total | Similarity | LSG 验证 |
|----------|---------|---------|-----------|------------|------------|----------|
| `initial_sync` | 7 | 15 | 22 | 22 | 67% | ✅ |
| `block_generate` | 6 | 13 | 19 | 19 | 64% | ✅ |
| `execute_layer_relation` | 5 | 13 | 18 | 18 | 72% | ✅ |
| `regular_sync` | 10 | 8 | 18 | 18 | 81% | ✅ |
| `checkpoint_sync` | 4 | 8 | 12 | 12 | 71% | ✅ |
| `aggregate` | 8 | 2 | 10 | 10 | 88% | ✅ |
| `attestation_generate` | 0 | 0 | 0 | 0 | 100% | ✅ |

所有 per-workflow 数据与 JSON 数据完全一致。Similarity 分数的分母使用了 `_count_transitions_per_workflow()` 中的 MAX 过渡数（从 LSG final YAML 中计算），经验证计算正确。

### 2.4 Per-Client Deviation Ranking（⚠️ 部分偏差）

| Client | 报告 A | 实际 A | 报告 B-inv | 实际 B-inv | 报告 B-dev | 实际 B-dev | 报告 Total |
|--------|--------|--------|-----------|-----------|-----------|-----------|-----------|
| grandine | 40 | 40 | 56 | 56 | **30** | **28** | 96 |
| lodestar | 30 | 30 | 45 | 45 | **21** | **19** | 75 |
| lighthouse | 26 | 26 | 42 | 42 | 5 | 5 | 68 |
| teku | 24 | 24 | 39 | 39 | 11 | 11 | 63 |
| prysm | 27 | 27 | 41 | 41 | **3** | **2** | 68 |

**偏差**:
- **grandine**: B-deviating 报告 30，JSON 实际 28（差 2）
- **lodestar**: B-deviating 报告 21，JSON 实际 19（差 2）
- **prysm**: B-deviating 报告 3，JSON 实际 2（差 1）

这些偏差可能源于报告生成时使用了未经验证的 pre-Phase3 数据（即包含了后来被 rejected/reclassified 的 diff 中的 deviating_clients）。

### 2.5 共识漏洞数量 — 严重不一致（❌）

**报告声称**: Section「🚨 Consensus-Impacting Vulnerabilities」声称 4 个并列出 VULN-1 ~ VULN-4，摘要也写 "4 consensus-impacting vulnerabilities"。

**实际数据**:
- `b_class_diffs` 中 tagged `CONSENSUS VULN`: **13 个**（12 CONFIRMED, 1 DOWNGRADED）
- `rejected_b_diffs` 中 tagged `CONSENSUS VULN`: **4 个**
- 总计带 CONSENSUS VULN 标签的 diff: **17 个**

明细：

| 来源 | Workflow | Guard (摘要) | 状态 |
|------|----------|-------------|------|
| b_class | initial_sync | PayloadStatusIsInvalid → self-loop | CONFIRMED |
| b_class | initial_sync | SyncIsStalled → fatal | CONFIRMED |
| b_class | initial_sync | BlobSidecarReceivedForBlock → race | CONFIRMED |
| b_class | initial_sync | RaceConditionOnForwardSyncFlag | CONFIRMED |
| b_class | initial_sync | RaceConditionOnPeerDisconnect | CONFIRMED |
| b_class | initial_sync | RaceConditionOnForwardSyncFlag #2 | CONFIRMED |
| b_class | initial_sync | Grandine fatal terminal state | CONFIRMED |
| b_class | regular_sync | UnboundedMemoryAllocation_BlobCache | CONFIRMED |
| b_class | regular_sync | MaxOptimisticDepthReached_BypassedByReorg | DOWNGRADED |
| b_class | execute_layer_relation | PayloadStatusIsInvalid (×4) | 4× CONFIRMED |
| rejected | initial_sync | TRUE no-op entry | REJECTED |
| rejected | checkpoint_sync | RaceConditionOnCheckpointRoot | REJECTED |
| rejected | block_generate | Vuln_MissingBlockSignature | REJECTED |
| rejected | block_generate | PayloadStatusIsInvalid/Syncing | REJECTED |

**问题**: 报告仅突出 4 个 execute_layer_relation 的漏洞（VULN-1~4），但底层数据存在 17 个带 CONSENSUS VULN 标签的 diff（其中 12 个 CONFIRMED）。特别是 initial_sync 工作流下有 7 个 CONFIRMED 且 tagged CONSENSUS VULN 的 diff，但报告的专门漏洞章节完全未提及。报告的「4 个共识漏洞」声称严重**低估**了实际标记数量。

### 2.6 Logic Diff Rate（✅ 通过）

报告: 0.3576
JSON: 0.3575757575757576 = 59 / 165

公式为 `n_B / total_transitions`，值正确。但需注意 `total_transitions = 165` 的来源与 LSG 中实际过渡数（sum max = 215, sum all = 463）不完全一致，可能来自 phase2 diff reports 中的聚合值，不影响报告自洽性。

### 2.7 证据文件存在性（✅ 抽样通过）

抽检的关键证据文件均在 `code/` 目录下存在：

| 证据文件 | 存在 |
|---------|------|
| `code/grandine/eth1_api/src/eth1_api.rs` | ✅ |
| `code/lighthouse/beacon_node/beacon_chain/src/beacon_chain.rs` | ✅ |
| `code/teku/.../forkchoice/ForkChoice.java` | ✅ |

但部分证据行的行号为空（如 `L[]`），说明在 LLM 生成证据时未提取到具体行号，证据引用质量参差不齐。

### 2.8 LSG 建模完整性（⚠️ 质量警示）

分析 5 个客户的 LSG 文件发现显著的建模不完整：

| Client | 过渡数最多的 workflow | 过渡数最少的 workflow | 仅 1 过渡的 workflow 数量 |
|--------|----------------------|----------------------|-------------------------|
| prysm | block_generate (36) | 多个 (仅 1) | 4 |
| lighthouse | execute_layer_relation (47) | 多个 (仅 1) | 3 |
| grandine | execute_layer_relation (45) | attestation_generate (1) | 1 |
| teku | block_generate (34) | 多个 (仅 1) | 4 |
| lodestar | regular_sync (42) | 多个 (仅 1) | 3 |

- 5 个客户中有 4 个（prysm, lighthouse, teku, lodestar）对超过半数工作流仅建模了 trivial `init→done` 过渡
- `attestation_generate` 工作流被所有客户建模为 trivial（仅 1 过渡），所谓的「100% 一致」实为**建模缺失**，非真实一致
- 这意味着报告的 diff 计数主要反映的是 **LSG 建模覆盖度的差异**，而非实际代码实现的差异

### 2.9 迭代历史（✅ 通过）

JSON 中 iteration_history 包含 52 条记录，涵盖 7 个工作流：
- initial_sync: 8 iterations
- block_generate: 12 iterations
- execute_layer_relation: 10 iterations
- attestation_generate: 7 iterations
- aggregate: 6 iterations
- checkpoint_sync: 5 iterations
- regular_sync: 4 iterations

收敛原因报告为 `[execute_layer_relation] MAX_ITER_PHASE2 reached, A-class=5`，与 JSON 一致。

---

## 三、发现总结

| # | 严重程度 | 问题 | 详情 |
|---|---------|------|------|
| 1 | 🔴 严重 | 共识漏洞数量低报 | 报告声称 4 个，实际 17 个 diff 含 CONSENSUS VULN 标签 |
| 2 | 🟠 重要 | 验证摘要误导 | 声称 B-class=59 但同时列出 84 个裁决，未区分 pre/post 验证 |
| 3 | 🟠 重要 | 客户端偏差统计偏差 | grandine/lodestar/prysm 的 B-deviating 计数与 JSON 不一致 |
| 4 | 🟡 次要 | LSG 建模不完整 | 多数工作流仅被部分客户建模，影响 diff 的代表性 |
| 5 | 🟡 次要 | 证据行号不完整 | 部分证据引用行号为空 (L[]) |

---

## 四、建议修正

1. **共识漏洞章节**: 应列出所有 17 个带 CONSENSUS VULN 标签的 diff，而非仅挑选 4 个；或明确说明筛选标准
2. **验证摘要**: 应说明原始 B-class 为 84 个，经 Phase 3 验证后保留 59 个（27 CONFIRMED + 32 DOWNGRADED），另有 12 REJECTED + 13 RECLASSIFIED
3. **Per-client ranking**: 应以 verified (post-Phase3) 数据重新计算 B-deviating 计数
4. **LSG 建模**: 应标注 `attestation_generate` 的"100% 一致"为建模覆盖度结果，非真实代码一致性

---

**验证者**: GitHub Copilot CLI (自动验证)
**数据来源**: `output/Audit_Diff_Report.json`, `output/Audit_Diff_Report.md`, `output/Audit_False_Positives.md`, `output/LSG_*_final.yaml`
