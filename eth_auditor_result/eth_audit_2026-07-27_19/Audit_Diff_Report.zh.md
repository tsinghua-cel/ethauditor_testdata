# EthAuditor — 审计差异报告（中文 · 概览版）

> 本文件是 `Audit_Diff_Report.md` **叙事与汇总部分**的中文翻译，便于快速理解审计结论。
> 后半部分（A-1…A-47、B-1…B-405 共 452 条逐项差异）主要是**代码标识符、文件路径、函数名与证据片段**，机械翻译价值低且体积巨大，保留在英文原报告中未译；如需某条目的中文释义，可按编号单独提出。

**生成时间**：2026-07-27T19:54:36.219681+00:00
**B-class 逻辑差异率**：0.2542
**是否强制停止**：否
**收敛原因**：[execute_layer_relation] 在第 7 轮达到 MAX_ITER_B_CLASS 上限，B-class=1150

---

## 执行摘要

本次以安全为焦点的审计对比了 5 个以太坊共识客户端（prysm、lighthouse、grandine、teku、lodestar）在 7 个核心工作流上的实现。共识别出 **452** 处差异：**47** 处 A-class（词汇/命名差异，已自动对齐）与 **405** 处 B-class（结构性逻辑分歧）。

**安全评估**：177 处 CRITICAL、226 处 MAJOR，具有潜在安全影响（日蚀攻击 eclipse、DoS 向量、共识分歧）。差异最集中的工作流是 **`checkpoint_sync`**（193 处，其中 189 处 B-class）。实现选择最独特（偏离最多）的客户端是 **grandine**（在 259 处 B-class 中偏离）。

## 汇总

| 指标 | 数量 |
|--------|-------|
| A-class（词汇对齐）差异 | 47 |
| B-class（结构性逻辑）差异 | 405 |
| — 🔴 CRITICAL | 177 |
| — 🟠 MAJOR | 226 |
| — 🟡 MINOR | 2 |
| 🚨 共识漏洞 | 0 |
| 差异总数 | 452 |
| 完全一致的工作流 | 0 |

## 验证汇总（Phase 3）

每条 B-class 差异都对照源码做了验证。下方报告仅保留**已验证**的差异。

| 裁决 | 数量 |
|---------|-------|
| ✅ 已确认（Confirmed） | 139 |
| ⬇️ 降级（Downgraded） | 2 |
| ❌ 拒绝（误报） | 293 |
| 🔄 重分类（B→A） | 0 |

## 各工作流汇总

| 工作流 | A-class | B-class | 总数 | 相似度 |
|----------|---------|---------|-------|------------|
| `checkpoint_sync` | 4 | 189 | 193 | 0% |
| `attestation_generate` | 0 | 125 | 125 | 0% |
| `execute_layer_relation` | 9 | 50 | 59 | 64% |
| `initial_sync` | 5 | 18 | 23 | 89% |
| `aggregate` | 8 | 13 | 21 | 84% |
| `regular_sync` | 19 | 2 | 21 | 98% |
| `block_generate` | 2 | 8 | 10 | 89% |

## 各客户端偏离排名

| 客户端 | A-class | B-class（涉及） | B-class（偏离） | 总数 |
|--------|---------|--------------------|--------------------|-------|
| **grandine** | 9 | 331 | 259 | 340 |
| **lighthouse** | 5 | 264 | 241 | 269 |
| **lodestar** | 8 | 299 | 228 | 307 |
| **teku** | 13 | 244 | 144 | 257 |
| **prysm** | 5 | 236 | 20 | 241 |

## LSG 转移类型覆盖

按类型拆分提取出的转移。`error`（错误路径）与 `boundary`（边界条件）越多，说明对非正常路径代码的覆盖越好。

| 客户端 | Normal | Error | Boundary | 总数 | Error+Boundary 占比 |
|--------|--------|-------|----------|-------|-----------------|
| **grandine** | 236 | 127 | 58 | 421 | 44% |
| **lighthouse** | 258 | 163 | 45 | 466 | 45% |
| **lodestar** | 249 | 220 | 55 | 524 | 52% |
| **prysm** | 280 | 242 | 43 | 565 | 50% |
| **teku** | 214 | 150 | 34 | 398 | 46% |

## 🎯 故障场景覆盖矩阵

展示各客户端的 LSG 是否捕获了对每个预定义故障场景的处理。✅ = 已覆盖，❌ = 未发现，— = 未扫描。

| 场景 | prysm | lighthouse | grandine | teku | lodestar |
|---|---|---|---|---|---|
| 同步停滞 `sync_stall` | ❌ | ❌ | ❌ | ❌ | ❌ |
| 同步中重组 `reorg_during_sync` | ❌ | ❌ | ✅(IsReorgDetected) | ✅(IsReorgDetected) | ❌ |
| EL 非法级联 `el_invalid_cascade` | ❌ | ✅(IsExecutionPayloadInvalid) | ❌ | ❌ | ❌ |
| EL 同步卡住 `el_syncing_stuck` | ✅(IsExecutionLayerSyncing) | ❌ | ✅(IsExecutionLayerSyncing) | ✅(IsExecutionLayerSyncing) | ❌ |
| gossip 洪水/DoS `gossip_flood_ddos` | ✅(IsBadPeerByGossipScore) | ❌ | ❌ | ❌ | ❌ |
| 缺父块洪水 `missing_parent_flood` | ✅(IsParentBlockUnknown) | ✅(IsParentBlockUnknown) | ❌ | ❌ | ❌ |
| 签名顺序 slashing `slashing_sign_order` | ✅(IsBlockNotSlashable) | ✅(IsValidatorAlreadyExitedForSigning) | ❌ | ❌ | ❌ |
| 检查点 WS 违例 `checkpoint_ws_violation` | ✅(IsWeakSubjectivityPeriodExceeded) | ✅(IsStateRootMismatchWithWeakSubjectivityCheckpoint) | ❌ | ✅(IsStateRootMismatchWithWeakSubjectivityCheckpoint) | ❌ |

---

## 关于下半部分（452 条逐项差异）

原报告随后逐条列出 A-class（A-1…A-47）与 B-class（B-1…B-405）差异，每条含：工作流、状态、转移 guard、差异描述、涉及/偏离客户端、严重度、以及源码证据（文件/函数/行号）。这些条目以代码标识符与证据为主，**未在本中文版中逐条翻译**，请参阅 `Audit_Diff_Report.md` 原文。如需某条目的中文释义，告诉我编号即可。
