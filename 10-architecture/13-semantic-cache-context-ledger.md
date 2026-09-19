# 语义缓存与上下文台账

> **文档定位**：AirymaxRT（agentrt）语义缓存（Semantic Cache）与上下文台账（Context Ledger）的公开设计
> **版本**：0.1.0
> **更新**：2026-09-19
> **状态**：已实现（语义缓存与台账内嵌于 mem_d；命中率、台账与 Token 计费经 `/stats mem`、`/stats llm` 用户面可见；2026-09-19 B5 安全门禁落地——缓存准入 `cacheable` 声明门 + 敏感面二次拒绝，台账计数模型声明注入）
> **上级文档**：[系统架构总览](01-system-architecture.md) · [推理语言网关](12-language-gateway.md)

---

## 1. 概述

LLM 调用是 Token 消耗与延迟的主要来源。两次"语义相同"的请求若分别走完整推理链路，会重复消耗 Token、重复等待。语义缓存将**可复用的 LLM 响应**缓存于本地，命中时直接返回；上下文台账则为**每一次会话的上下文构成**建立可审计账本，回答"当前窗口里有什么、各占多少 Token、哪些已被淘汰或压缩"。

两者共同构成会话层的"省 Token 与上下文确定性"基座：

- **语义缓存**：跨会话、跨时刻的响应复用（省 Token、降延迟）。
- **上下文台账**：单会话窗口的构成与预算账本（可观测、可审计、可驱动压缩决策）。

设计遵循 Airymax Unify Design SSoT 思想：存储实现单一化（复用 mem_d 引擎），计数算法单一化（复用 token_standard），契约头单一化（复用 [SC] A-IPC）。

### 1.1 设计原则

- **零 LLM 成本**：缓存键计算、相似度判定、台账记账均为纯本地计算，不产生任何 Token。
- **确定性优先**：缓存命中判定先走精确哈希（确定性、O(1)），再走语义相似（可配置阈值），杜绝误命中污染。
- **可审计**：每次缓存命中返回 `cache_hit` 标记；台账为 append-only，任何淘汰/压缩均有记录。
- **渐进式降级**：缓存引擎不可用时直接回退 LLM 推理，台账不可用时窗口退化为无预算裸运行，均不阻断主流程。
- **SSoT 收敛**：存储复用 mem_d，计数复用 token_standard，不新建平行实现。

---

## 2. 总体架构

```
用户请求（canonical request）
  │
  ▼
┌─────────────────────────────────────────────────────────────────────┐
│ gateway_d（请求入口）                                                │
│  1. mem.ledger_window 拉取当前上下文构成（预算校验）                  │
│  2. mem.cache_get 语义缓存查询                                       │
│     ├─ 命中 → 返回缓存响应（cache_hit=true，零 LLM）                 │
│     └─ 未命中 → 进入 LLM 推理链                                      │
│  3. 推理完成后：mem.cache_put 写入缓存，mem.ledger_append 记账        │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼
┌───────────────┐    ┌─────────────────┐    ┌─────────────────┐
│    mem_d      │    │   mem_d ledger  │    │   llm_d/think_d │
│ 记忆 + 语义缓存│    │  上下文台账 + 预算│    │   LLM 推理链    │
│ mem.cache_*   │    │ mem.ledger_*    │    │ token_standard  │
└───────────────┘    └─────────────────┘    └─────────────────┘
```

### 2.1 模块位置

- **mem_d**（`daemons/mem_d/`）：扩展语义缓存与台账命名空间，复用既有 records 存储引擎与哈希索引；`mem.cache_*` 与 `mem.ledger_*` 方法面均由 mem_d 提供。
- **token_standard**（`commons/utils/token/`）：统一 Token 计数，台账与预算的唯一计数权威。

---

## 3. 语义缓存（Semantic Cache）

### 3.1 目标

- 相同请求（精确文本一致）→ 100% 命中，零推理。
- 相似请求（语义等价但措辞不同）→ 可配置阈值下命中，省 Token ≥ 90%。
- 缓存命中不得改变结果语义：仅缓存确定性场景（显式 `cacheable=true` 的调用）。

### 3.2 缓存键与匹配分级

| 级别 | 判定方式 | 复杂度 | 用途 |
|------|---------|--------|------|
| L0 精确 | SHA-256(canonical_text + model_id) | O(1) | 首选命中路径 |
| L1 语义 | 归一化 Jaccard token 集合相似度 + 长度比 | O(n) | 相似请求命中 |
| L2 向量 | 嵌入向量余弦相似（Phase 2 预留接口） | O(n) | 深度语义命中 |

匹配顺序 L0 → L1（→ L2 预留）。L1 阈值默认 `0.85`，可配置（`cache.semantic_threshold`）；低于阈值不命中，防止语义漂移污染。

### 3.3 数据模型

```
mem.cache 条目（复用 records[] 存储，type=cache）：
  cache_id      : 32 位十六进制（时间戳+计数器+随机）
  exact_key     : SHA-256 十六进制（L0 键，唯一索引）
  text          : 规范化请求文本（canonical text）
  response      : 缓存响应（JSON 序列化）
  model_id      : 所属模型（命中须同模型）
  created_at    : 写入时间（monotonic ns）
  ttl_ms        : 过期时间（默认 3600_000，0=不过期）
  access_count  : 命中计数（LRU 依据）
  last_access   : 最近命中时间
  token_saved   : 预估节省 Token（= 对应请求估算输入 Token）
```

### 3.4 淘汰与容量

- **LRU + TTL 双维度**：先剔除过期条目，再按 `access_count`/`last_access` 淘汰最久未用。
- **容量上限**：条目数（默认 4096）与字节数（默认 64 MiB）双阈值，任一超限触发淘汰，可配置。
- **同模型约束**：缓存键含 `model_id`，模型切换不串缓存（防结果不一致）。

### 3.5 安全边界

- 仅缓存 `cacheable=true` 的调用（敏感数据类请求默认 `cacheable=false`，可配置 mask 规则）。
- 缓存命中响应与原始响应格式一致，仅附加 `cache_hit: true` 与 `cache_id` 元数据。
- 缓存引擎异常（写满/损坏）→ 自动降级为直连 LLM，不阻断主流程。

> **实现状态**：准入双门已落地——调用方 `cacheable` 显式声明（llm_d `service_request.c`：未声明不入缓存）+ mem_d 侧 `mem_cache_admit()` 敏感面二次拒绝（`cache_handlers.c`：api_key、私钥路径、bearer token 等内置黑名单）；敏感面用例见 `test_cache.c`。"可配置 mask 规则"未实现，归 0.2.x。

### 3.6 JSON-RPC 接口（mem_d 扩展）

| 方法 | 参数 | 返回 |
|------|------|------|
| `mem.cache_put` | `{text, response, model_id, ttl?}` | `{cache_id, exact_key, ok}` |
| `mem.cache_get` | `{text, model_id, threshold?}` | `{hit, response?, score, cache_id, cache_hit}` |
| `mem.cache_del` | `{cache_id}` | `{deleted}` |
| `mem.cache_stats` | `{}` | `{entries, hits, misses, hit_rate, evictions, bytes}` |

### 3.7 命中率遥测

`mem.cache_stats` 输出 `hit_rate`（命中/总查询），供观察面（monit_d，0.1.9 M4 吸收 observe_d）聚合；命中率低于阈值（默认 0.3）时提示缓存配置需调整（阈值/容量），但不自动变更（防抖动）。

> **实现状态**：`hit_rate` 统计与输出已实现（`cache.c`）；"低命中提示"未实现，归 0.2.x。

---

## 4. 上下文台账（Context Ledger）

### 4.1 目标

为每个会话维护**上下文构成的不可变账本**：窗口内每个条目（系统提示、工具定义、用户消息、工具结果、助手消息、压缩块、缓存命中）的 Token 成本与状态流转全程可审计，并提供预算校验能力，作为提示词压缩（见后续压缩方案）的决策数据源。

### 4.2 数据模型

```
ledger.entry（append-only，每条目一行）：
  seq          : 会话内递增序号
  entry_id     : 32 位十六进制
  session_id   : 所属会话
  entry_type   : system | tool_def | user | tool_result | assistant |
                 compressed | cache_hit
  token_in     : 该条目估算输入 Token（token_standard 权威）
  token_out    : 该条目产生输出 Token（assistant 类）
  source       : gateway | think | ledger（写入方）
  status       : active | evicted | compressed | deduped
  created_at   : 记账时间
  ref_id       : 关联对象 ID（缓存条目/压缩块/工具调用）
```

台账为 append-only：状态变更（淘汰/压缩）不修改原条目，而是追加一条 `status` 更新记录（保留历史）。

### 4.3 预算控制

- 每会话维护 `ctx_budget`（默认 32K Token，可配置）与 `ctx_headroom`（当前窗口剩余）。
- `mem.ledger_window` 返回当前窗口条目与总 Token；当 `used >= budget * warn_ratio`（默认 0.8）时返回 `warn=true`，触发调用方压缩决策（见提示词压缩方案）。
- 预算计数唯一权威为 token_standard，C/Python 双端一致，杜绝双轨偏差。

### 4.4 JSON-RPC 接口（mem_d ledger 命名空间）

| 方法 | 参数 | 返回 |
|------|------|------|
| `mem.ledger_append` | `{session_id, entries[]}` | `{ledger_id}` |
| `mem.ledger_window` | `{session_id}` | `{entries[], total_tokens, warn}` |
| `mem.ledger_budget` | `{session_id}` | `{used, limit, headroom}` |
| `mem.ledger_mark` | `{session_id, entry_ids[], status}` | `{updated}` |
| `mem.ledger_history` | `{session_id, limit?}` | `{events[]}` |
| `mem.ledger_stats` | `{}` | `{sessions, entries, total_tokens}` |

### 4.5 与压缩方案的接口契约

台账为压缩器提供**候选与依据**：

- 候选：`entry_type ∈ {tool_result, assistant, user}` 且 `status=active` 的条目按 `token_in` 降序。
- 依据：压缩前 `ledger.mark` 置 `compressed`（保留原始条目历史），压缩后 `ledger.append` 追加 `compressed` 块条目（记录 `ref_id` 指向压缩产物）。
- 审计：任何压缩/淘汰动作在 `ledger.history` 中可完整回放，支持 A/B 验证（压缩前后 token 节省与质量评分）。

---

## 5. 配置

```json
{
  "cache": {
    "enabled": true,
    "semantic_threshold": 0.85,
    "max_entries": 4096,
    "max_bytes": 67108864,
    "default_ttl_ms": 3600000,
    "cacheable_mask": ["*"],          // 允许缓存的方法模式
    "cacheable_exclude": ["*secret*"] // 禁止缓存的方法模式
  },
  "ledger": {
    "enabled": true,
    "default_budget": 32768,
    "warn_ratio": 0.8
  }
}
```

---

## 6. 测试要点

- **缓存确定性**：相同请求两次调用，第一次未命中、第二次命中，响应逐字节一致。
- **相似度阈值**：阈值 0.85 下构造改写文本，命中与未命中边界用例均覆盖。
- **淘汰正确性**：TTL 过期、LRU 淘汰、容量上限三类场景均验证。
- **台账完整性**：append-only 属性验证；压缩动作前后台账可回放。
- **降级路径**：缓存/台账服务不可用时主流程不阻断（模拟 EPIPE/EOF）。
- **Token 一致**：C/Python 双端对同一文本计数一致（token_standard 契约）。

---

## 7. 与既有组件的关系

| 组件 | 关系 |
|------|------|
| mem_d | 复用存储引擎与哈希索引，扩展 `mem.cache_*` 命名空间 |
| token_standard | 台账与预算的唯一 Token 计数权威 |
| think_d | 压缩决策消费 mem.ledger_window 数据；GRAD 计划的 token 计入台账 |
| monit_d | 聚合缓存命中率与台账统计，输出可观测性面板（0.1.9 M4 吸收 observe_d） |
| llm_d | 推理结果写入缓存（cache_put）与台账（append） |
| channel_d | 语义缓存/台账服务经既有 IPC 通道访问（A-IPC 契约） |
