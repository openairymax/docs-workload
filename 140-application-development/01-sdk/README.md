# Airymax SDK 标准规范
> **文档定位**：Airymax SDK 标准规范\
> **文档版本**：v0.1.0-draft | **状态**: 草案 | **日期**: 2026-07-04\
> **版权归属人**：SPHARX Ltd. | **许可证**: AGPL-3.0-or-later OR Apache-2.0（双许可证）

---

## 1. 现状问题（已验证）

### 1.1 SDK 未对齐 OpenAI API 风格（CONFIRMED）
- 四个 SDK（Rust/Python/Go/TypeScript）全部采用 Manager 模式封装自定义 RESTful 路径
- 仅暴露 `TaskManager`/`MemoryManager`/`SessionManager`/`SkillManager`
- 无 OpenAI 风格的嵌套资源 API（网关注册的 OpenAI 兼容入口只有 `/v1/chat/completions` 与 `/v1/embeddings`）

### 1.2 SDK 缺失 Cognition/Safety/Tool 显式覆盖（CONFIRMED）
- 0/4 SDK 覆盖 Cognition/Safety/Tool 三类显式客户端
- 用户无法通过 SDK 直接调用认知引擎、安全审批、工具执行

## 2. 标准规范

### 2.1 双层 API 设计

**Manager 层（保留）**: 现有 `TaskManager`/`MemoryManager`/`SessionManager`/`SkillManager` 保持兼容

**显式能力面（新增）**: 通过网关已注册的 JSON-RPC 方法与 OpenAI 兼容入口提供，不新增 REST 资源路径

| 资源 | JSON-RPC 方法 / 入口 | 描述 |
|------|----------------------|------|
| Cognition | `think.process` | 触发认知循环 |
| Cognition 状态 | `sched.query` | 查询任务状态 |
| Safety | `cupolas.check_permission` | 提交安全权限检查 |
| Safety 审批 | `tool.pending` / `tool.approve` | 查询与批准工具调用 |
| Tool | `tool.execute_tool` / `tool.get_tool` | 执行工具与查询元数据 |
| Chat | POST `/v1/chat/completions` | OpenAI 兼容入口 |
| Embeddings | POST `/v1/embeddings` | OpenAI 兼容入口 |

### 2.2 显式客户端覆盖

每个 SDK 必须提供以下显式客户端类：

```
CognitionClient
  - process(input) -> TaskHandle
  - get_task(id) -> Task
  - stream_events(id) -> Stream

SafetyClient
  - check(event) -> Approval
  - get_approval(id) -> Approval

ToolClient
  - execute(name, args) -> Result
  - list() -> [Tool]
  - get(name) -> Tool

ChatClient  // OpenAI 兼容
  - completions(req) -> Resp
  - embeddings(req) -> Resp
```

### 2.3 跨语言一致性

四语言 SDK 必须提供一致的 API 表面：
- Rust: `agentrt::cognition::CognitionClient`
- Python: `agentrt.cognition.CognitionClient`
- Go: `agentrt.CognitionClient`
- TypeScript: `agentrt.cognition.CognitionClient`

---

<div align="center">

**© 2025-2026 SPHARX Ltd.**

</div>
