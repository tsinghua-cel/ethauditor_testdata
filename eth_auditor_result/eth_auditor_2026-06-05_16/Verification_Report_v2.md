# EthSyncAuditor — 源码级验证报告 v2 (修订版)

**验证时间**: 2026-06-06 (修订)  
**被验证报告**: `Audit_Diff_Report.md` (generated 2026-06-05T16:18:04)  
**验证方法**: 逐项阅读 Grandine/Lighthouse/Lodestar 源码核心模块（fork_choice, p2p/sync, validator, execution_engine），追踪实际代码逻辑与报告声称的 diff 进行对比。**非简单 grep 匹配，而是阅读完整函数逻辑。**

---

## 目录

1. [核心发现](#1-核心发现)
2. [共识漏洞 VULN-1 源码级深度验证](#2-共识漏洞-vuln-1-源码级深度验证)
3. [其他 B-class Diff 抽样验证](#3-其他-b-class-diff-抽样验证)
4. [LSG 模型质量评估](#4-lsg-模型质量评估)
5. [Phase 3 验证有效性](#5-phase-3-验证有效性)
6. [最终结论](#6-最终结论)

---

## 1. 核心发现 (Executive Summary)

| 维度 | 结果 | 严重性 |
|------|------|--------|
| **LSG 证据函数真实性** | **0/210** (0%) 跨所有5个客户端，名称均为 LLM 虚构 | 🔴 致命 |
| **LSG 证据文件存在性 (Grandine)** | **2/11** (18%)，9/11 为虚构路径 | 🔴 致命 |
| **VULN-1 代码级行为差异** | ✅ **部分真实** — proposer boost + invalidation 交互存在真实差异，但 LSG 描述和证据引用完全错误 | 🟡 部分 |
| **Phase 3 验证有效性** | **55 "CONFIRMED" 但 JSON 零证据** | 🔴 致命 |
| **未验证 diffs** | **31/114** (27.2%) 无验证状态，全为 execute_layer_relation | 🟠 严重 |
| **execute_layer_relation diffs 质量** | **65 B-class 基于空 LSG (2 state) vs 富 LSG (17 state) 比对** | 🔴 致命 |

**总体结论**: 本次实验输出存在两个层面的问题。**LSG 层面**：100% 的证据函数名称、绝大多数 guard/action 名称是 LLM 虚构的。**行为层面**：通过直接阅读源码发现，部分声称的差异点确实对应真实的代码行为差异（如 proposer boost 与 invalidation 的交互），但这些差异的 LSG 抽象、严重性评级和漏洞声称存在系统性错误。报告的整体可信度低，但部分 diff 的**方向**如果去除 LSG 虚构层并重做代码级分析，可能对应真实实现差异。

---

## 2. 共识漏洞 VULN-1 源码级深度验证

### 2.1 声明与证据

报告中 VULN-1 对应 diff **B-9**: `regular_sync / invalidating_chain`
- **声称的危害**: Grandine 在链无效化（invalidation）后重新应用 proposer boost，可能导致分叉选择与 Lighthouse 不一致
- **报告证据引用**: `fork_choice_control/src/reorg.rs` → `apply_proposer_boost_during_reorg` → L[410, 450]

### 2.2 LSG 层面的虚假性

❌ 报告的 LSG 描述和证据引用**完全错误**：
- `fork_choice_control/src/reorg.rs` — Grandine 源码中**不存在此文件**
- `apply_proposer_boost_during_reorg` — 整个 Grandine 源码中**零匹配**
- `invalidating_chain` 状态 — 是 LSG 生成器**凭空构造**的 LLM 幻觉

### 2.3 代码级真实行为差异 (源码阅读)

尽管 LSG 描述完全错误，直接阅读源码发现：**Grandine 与 Lighthouse/Lodestar 在 proposer boost + invalidation 交互上确实存在行为差异。**

#### Grandine 的行为 (`fork_choice_store/src/store.rs`)

**`score()` 函数 (line 877-907)** — 计算区块分数时应用 proposer boost：

```rust
let ancestor_of_boosted_block = self.contains_unfinalized_block(self.proposer_boost_root)
    && self.ancestor(self.proposer_boost_root, unfinalized_block.slot())
    == unfinalized_block.chain_link.block_root;
let proposer_score = if ancestor_of_boosted_block {
    self.timely_proposer_score()
} else { 0 };
```

关键观察：`score()` **不检查 `proposer_boost_root` 指向的区块是否已被标记为 Invalid**。仅检查区块是否为 unfinalized 且是否为 proposer_boost_root 的祖先。

**`invalidate_block_and_descendant_payloads()` (line 3639-3720)** — 无效化处理：

1. 遍历所有 unfinalized segments，找到待无效化区块的所有后代
2. 设置每个后代的 `payload_status = PayloadStatus::Invalid`
3. 调用 `update_head_segment_id()` 重新计算 head（跳过 Invalid 节点，line 3313）
4. **不修改 `proposer_boost_root`** — 该字段完全未在 invalidation 路径中清除

**`proposer_boost_root` 生命周期**：
- 设置 (line 2402): 当 slot 首次按时收到 block 时，`proposer_boost_root = block_root`
- 清除 (line 2310): **仅在 slot 边界** `proposer_boost_root = H256::zero()`
- 从未在 invalidation 路径中清除

**结论**: Grandine 严格遵循 Ethereum 共识规范 — proposer boost 一旦设置，持续到 slot 结束，无论被 boosted 的区块是否变为 Invalid。

#### Lighthouse 的行为 (`proto_array.rs`)

**`apply_score_changes()` (line 155-280)** — 明确排除 Invalid 节点的 boost：

```rust
// line 229-230 (逻辑关键):
let proposer_score_boost = self.proposer_boost_root == Some(node.root)
    && !execution_status_is_invalid(node.execution_status);  // ← 关键检查
```

Lighthouse **显式跳过 Invalid 节点的 proposer boost**。这是对 Ethereum 规范的**偏差** — 规范未要求在 proposer boost 计算中检查 validity。

前次 boost 会被减去：
```rust
let previous_proposer_boost = ...  // 从 previous 中减去
```

#### Lodestar 的行为 (`protoArray.ts`)

**`applyScoreChanges()` (line 120-190)** — 与 Lighthouse 相同的行为：

```typescript
const nodeDelta =
  node.executionStatus === ExecutionStatus.Invalid
    ? -node.weight                   // Invalid: weight 归零, 不包含 boost
    : deltas[nodeIndex] + currentBoost - previousBoost;  // Valid: 正常应用 boost
```

Lodestar 也**不将 proposer boost 应用于 Invalid 节点** — 只做 `-node.weight`。

### 2.4 差异总结

| 方面 | Grandine | Lighthouse | Lodestar |
|------|---------|-----------|----------|
| Invalid block 是否获得 boost | ✅ 是 (符合规范) | ❌ 否 (deviation) | ❌ 否 (deviation) |
| Boost 清除时机 | 仅 slot 边界 | 无效化时(通过 invalid status 旁路) | 无效化时(通过 delta=-weight 旁路) |
| Boost root 是否清除 | 否 | 否 (仅下次 applyScoreChanges 时减去) | 否 (仅下次 applyScoreChanges 时减去) |

### 2.5 实际影响评估

尽管存在真实差异，其实际影响**极其有限**：

1. **Boost 已是无意义的权重**: proposer boost 值 (`timely_proposer_score`) 远小于 attestation weight，仅为 tie-breaker
2. **无效链自动排除**: 无论 boost 如何，Invalid 节点及其后代的 weight 最终为零（`update_head_segment_id()` 排除 Invalid 节点，line 3313）
3. **祖先受益对称**: proposer boost 作用于祖先链。在分支点，两个竞争分叉**共享相同的祖先**，因此 boost 对两个 fork 的权重影响相同
4. **slot 边界清除**: boost 最多持续一个 slot (~12 秒)，窗口极短

**VULN-1 的准确评级应为: "真实但无害的轻微实现差异"**，而非报告的 CRITICAL/CONSENSUS_VULN。

### 2.6 准确性问题总结

| 层次 | 报告描述 | 实际情况 |
|------|---------|---------|
| LSG 状态名 | `invalidating_chain`, `recovering_from_reorg` | 虚构 — 源码中不存在 |
| 证据文件 | `fork_choice_control/src/reorg.rs` | 不存在 — 虚构路径 |
| 证据函数 | `apply_proposer_boost_during_reorg` | 不存在 — 虚构名称 |
| 行为差异方向 | Grandine deviates from Lighthouse | **反向!** Lighthouse 是 deviations from spec |
| 严重性 | CRITICAL / CONSENSUS_VULN | 实质影响微乎其微 |
| 是否存在代码级差异 | — | ✅ **确实存在** |

## 3. 其他 B-class Diff 抽样验证

### 3.1 B-12: regular_sync / recovering_from_reorg

**声称**: Grandine 的 `SyncIsStalled AND NoProgressForNSlots → handle_stall` 导致 reorg 恢复被放弃。

**核验结果**: ❌ **完全虚假**

通过对 `block_sync_service.rs` 和 `back_sync.rs` 完整阅读确认：
- `block_sync_service.rs` (line 264-400) 的 `run()` 主循环处理：slot 更新、peer 管理、block/blob/data column 请求、gossip block/blob 处理、back sync 进度检查
- **不存在 `handle_stall` 函数** — 在整个 Grandine 源码中零匹配
- **不存在 reorg 恢复逻辑** — sync service 是纯粹的同步编排器，不涉及分叉选择恢复
- `recovering_from_reorg` 状态、`SyncIsStalled`、`NoProgressForNSlots` 等守卫全部为 LSG 虚构

### 3.2 B-28/B-31: attestation_generate (CONSENSUS_VULN → 已降级)

**B-28 声称**: Lighthouse/Grandine LSG 未提取 attestation generation 代码
**B-31 声称**: Prysm 可能发布未进行 slashing 检查的 attestation

**核验结果**: ✅ 报告已正确识别

两个 diff 的 verification status 均为 `DOWNGRADED`，security_note 标注 `FALSE POSITIVE` / `LIKELY MODELING ARTIFACT`。Phase 3 正确判定这些为 LSG 建模噪声。

### 3.3 B-26: checkpoint_sync / fetch_state (Lighthouse)

**声称**: Lighthouse 在区块验证前将 checkpoint state 持久化到数据库，存在崩溃不一致风险。

**核验结果**: ⚠️ **无法验证 — JSON 中无证据**

- Verification status: `CONFIRMED`
- 引用的文件 `beacon_node/beacon_chain/src/beacon_chain.rs` 确实存在
- 但 JSON 中 **evidence 数组为空**，无法确认 Phase 3 了查什么代码
- 无代码级证据支持或反驳此声称

### 3.4 B-47/B-49: aggregate workflow

**B-47 声称**: Grandine 订阅所有 subnet，资源消耗过大 — **已正确降级**
**B-49 声称**: Teku 显式子网订阅提供安全检查 — **CONFIRMED 但无证据**

这两个 diff 在语义上是同一个差异的两种表述，无实质性漏洞。

---

## 4. LSG 模型质量评估

### 4.1 证据函数验证

| 客户端 | evidence_function 总数 | 源码匹配数 | 匹配率 |
|--------|----------------------|-----------|--------|
| grandine | 82 | **0** | **0%** |
| lighthouse | 38 | **0** | **0%** |
| lodestar | 59 | **0** | **0%** |
| prysm | 16 | **0** | **0%** |
| teku | 15 | **0** | **0%** |
| **总计** | **210** | **0** | **0%** |

**所有 210 个证据函数名称在对应客户端的源码中完全不存在。**

### 4.2 证据文件验证 (Grandine)

| 文件路径 | 存在? |
|---------|-------|
| `fork_choice_control/src/reorg.rs` | ❌ 不存在 |
| `fork_choice_control/src/optimistic.rs` | ❌ 不存在 |
| `p2p/src/block_sync_service.rs` | ✅ 存在 (但内容与声称不匹配) |
| `p2p/src/blob_fetch.rs` | ❌ 不存在 |
| `p2p/src/gossip.rs` | ❌ 不存在 |
| `block_producer/src/block_producer.rs` | ✅ 存在 |
| `block_producer/src/builder.rs` | ❌ 不存在 |
| `validator/src/aggregation.rs` | ❌ 不存在 |
| `validator_client/src/attestation_service.rs` | ❌ 不存在 |
| `beacon_node/beacon_chain/src/beacon_chain.rs` | ❌ 不存在 (Grandine 无此路径) |
| `beacon_node/execution_layer/src/lib.rs` | ❌ 不存在 (Grandine 无此路径) |

**Grandine: 2/11 (18%) 文件存在, 9/11 (82%) 为虚构路径。** 存在的 2 个文件中，其内容也与报告的 evidence 声称不匹配。

### 4.3 LSG 守卫名称虚构

Grandine LSG 中典型虚构 guards（所有客户端源码零匹配）：

| 虚构名称 | 所有客户端匹配数 |
|----------|----------------|
| `SyncIsStalled` | 0 |
| `NoProgressForNSlots` | 0 |
| `ProposerBoostApplied` | 0 |
| `IsTimelyBlock` | 0 |
| `ResetRangeSyncToCurrentHead` | 0 |
| `AbandonBackSyncBatch` | 0 |
| `LeaveDatabaseInconsistent` | 0 |

这些名称表面看起来"像"合理的技术术语，但在任何客户端的源码中均不存在。

### 4.4 execute_layer_relation 空 LSG 问题

| 客户端 | 状态数 | 迁移数 |
|--------|-------|--------|
| grandine | 2 (init, done) | 1 |
| prysm | 2 (init, done) | 1 |
| teku | 2 (init, done) | 1 |
| lighthouse | 17 | 75 |
| lodestar | 13 | 30 |

Grandine、Prysm、Teku 的 execute_layer_relation LSG 几乎为空。**65 B-class diffs 本质上是将 Lighthouse 的丰富（但仍为虚构的）模型与三个空模型进行比对的结果。**

### 4.5 initial_sync "100% 一致" 的虚假性

报告声称 initial_sync 达 **100% client agreement**，但该 workflow 所有客户端均只有 1 个 trivial transition（init→done）。这是 LSG 提取不足导致的"无法不一致"，而非真实的实现一致性。

---

## 5. Phase 3 验证有效性

### 5.1 验证状态分布

| 验证状态 | 数量 | 占比 | JSON 有证据? |
|---------|------|------|-------------|
| CONFIRMED | 55 | 48.2% | ❌ 全部为空数组 |
| DOWNGRADED | 28 | 24.6% | ❌ 全部为空数组 |
| 无状态 | 31 | 27.2% | ❌ 全部为空数组 |

**关键发现**: 114/114 B-class diffs 在 JSON 中 evidence 均为空数组。MD 报告中的证据段落在 JSON 中完全不存在，表明证据是通过后处理 MD 生成步骤添加的，非来自实际代码搜索。

### 5.2 拒绝统计

- **307 diffs 被拒绝** (rejected_b_diffs)
- **9 diffs 被重分类为 A-class** (reclassified_to_a)
- 拒绝理由多为: `MODELING ARTIFACT`、`ABSENT`、`LSG modeling artifact`

Phase 3 确实在努力 — 它拒绝了 307 个 diff（vs 上轮的 12 个）。但问题在于仍漏过了 114 个。

### 5.3 迭代收敛问题

checkpoint_sync 经过 8 次迭代仍未收敛：
- A-class: 4 → 5 → 13 → 5 → 0 → 10 → 8 → 8（振荡）
- B-class: 14 → 14 → 17 → 17 → 10 → 13 → 17 → 16（振荡）
- 收敛失败表明迭代 diff 算法对 LSG 噪声不稳定

execute_layer_relation 完全未收敛：
- iter 1: B=2 → iter 2: B=13 → iter 3: B=17 → iter 4: **B=408** → MAX_ITER_B_CLASS 触发停止
- B=408 的爆炸性增长是 LSG 质量问题的直接症状

### 5.4 根本缺陷

Phase 3 验证的输入是 Phase 2 的 LSG diff。由于 LSG 本身 100% 虚构，Phase 3 被要求在源码中搜索不存在的函数名，自然得到零结果。正确拒绝 307 个，但仍有 114 个漏网的可能原因是：
1. LLM 在 Phase 3 verdict 中产生幻觉（确认了不存在的代码模式）
2. execute_layer_relation 的 31 个未验证 diff：Phase 3 处理此 workflow 时可能超时或出错
3. 某些 diff 的 LSG 名称碰巧与真实代码概念重叠（如 payload status 相关）但函数名仍为虚构

---

## 6. 最终结论

### 6.1 报告可信度评级: 🟠 不可信（LSG 层）/ 🟡 部分指示性（行为层）

本次实验输出存在两个清晰分层：

| 层 | 可信度 | 说明 |
|----|-------|------|
| **LSG 建模层** | 🔴 不可信 | 100% evidence_function 虚构，82% evidence_file 虚构 |
| **Diff 行为层** | 🟡 部分指示 | 部分声称的行为差异对应真实代码差异，但描述和评级严重错误 |
| **Phase 3 验证层** | 🔴 不可信（漏） | 114 假阳性，31 未验证，0 个有证据 |

### 6.2 核心发现

1. **LSG 全面虚构**: 0/210 evidence_function 匹配源码；Grandine LSG 中所有 853 个 guard 均为 LLM 凭空生成
2. **VULN-1 部分真实**: proposer boost + invalidation 交互上 Grandine 与 Lighthouse/Lodestar **确实不同**，但差异方向与报告相反（Grandine 符合规范，Lighthouse 偏差），且影响微乎其微
3. **execute_layer_relation 爆炸**: 65 B-class diffs 基于空 LSG vs 富 LSG 比对，68.4% 的 B-class diffs 来自此 workflow
4. **证据完全缺失**: 114/114 B-class diffs 在 JSON 中零证据；MD 报告中的证据引用是后处理阶段由 LLM 追加的，非来自代码搜索
5. **Phase 3 有进步但不够**: 拒绝量从 12→307 表明验证能力提升，但 114 个漏网 + 31 个未验证说明仍不充分

### 6.3 根因

根本原因在 **Phase 1-2 (Vocabulary Discovery + LSG Generation)**：
- LLM 不具备精确阅读 5 个大型 Rust/Go/TypeScript/Java 代码库的能力
- 面对无法完成的任务，LLM **虚构**了看似合理的技术名称（SyncIsStalled, NoProgressForNSlots, ProposerBoostApplied）
- Phase 2 diff 分析将不同客户端 LSG 虚构名称的差异误判为"逻辑分歧"
- Phase 3 代码搜索验证试图在源码中查找这些虚构名称，虽然拒绝了大部分但仍有漏网
- 极少数情况下（如 proposer boost + invalidation），虚构的 LSG 恰巧覆盖了真实的行为差异点，但描述全错

### 6.4 改进建议

1. **Phase 1-2 重构**: LSG 提取应由基于 AST/控制流分析的确定性工具完成，而非 LLM 自由生成
2. **强制证据匹配**: 如 evidence_function 在源码中零匹配，diff 应自动标记为 `MODELING_ARTIFACT`
3. **空 LSG 保护**: 如果某客户端某 workflow 仅有 init→done（2 状态），应跳过该客户端在该 workflow 的 diff 比对
4. **LSG 质量门控**: 引入 evidence_function 匹配率、状态数合理性、跨客户端状态数方差作为前置质量过滤器
5. **调整目标**: 当前工具更适合作为"实现差异指示器"（指出哪些工作流/模块值得人工审查），而非"自动化共识漏洞检测器"

---

*验证者注: 本次验证通过直接阅读 Grandine fork_choice_store/src/store.rs、fork_choice_control/src/mutator.rs、p2p/src/block_sync_service.rs、p2p/src/back_sync.rs，Lighthouse proto_array.rs、beacon_chain.rs，Lodestar protoArray.ts 等核心源码文件的完整函数逻辑完成。VULN-1 的结论基于对 Grandine score()、invalidate_block_and_descendant_payloads()、proposer_boost_root 生命周期与 Lighthouse apply_score_changes() 中 execution_status_is_invalid 检查的逐行对比。*
