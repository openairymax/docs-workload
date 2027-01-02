# Airymax 协议兼容性集成指南
> **文档定位**：Airymax 协议兼容性集成指南\
> **最后更新**：2026-06-09\
> **上级文档**：[AirymaxAgentRT 文档中心](README.md)

---

## 一、协议架构总览

```
                    ┌─────────────────────────────────┐
                    │       Airymax Gateway            │
                    │                                  │
  JSON-RPC ────────►│  ┌─────────────────────────┐    │
  MCP ─────────────►│  │    Protocol Router       │    │
  A2A ─────────────►│  │  (自动检测 + 路由 + 转换) │    │
  OpenAI API ──────►│  └──────────┬──────────────┘    │
                    │             │                    │
                    │  ┌──────────▼──────────────┐    │
                    │  │   Unified JSON-RPC Core  │    │
                    │  └──────────┬──────────────┘    │
                    │             │                    │
                    │  ┌──────────▼──────────────┐    │
                    │  │    IPC Service Bus       │    │
                    │  └─────────────────────────┘    │
                    └─────────────────────────────────┘
```

**核心组件**:
- **Protocol Router**: 协议路由器，负责自动检测、路由分发和协议转换
- **Gateway Protocol Handler**: 网关协议处理器，处理各协议特有逻辑
- **Unified JSON-RPC Core**: 统一JSON-RPC核心，所有协议最终转为JSON-RPC内部调用

---

## 二、JSON-RPC 2.0 集成

### 2.1 标准请求格式

```json
{
  "jsonrpc": "2.0",
  "method": "agent.list",
  "params": {"filter": "active"},
  "id": 1
}
```

### 2.2 支持的方法

| 方法 | 说明 | 参数 |
|------|------|------|
| `agent.list` | 列出智能体 | `{filter?: string}` |
| `agent.spawn` | 创建智能体 | `{spec: object}` |
| `agent.terminate` | 终止智能体 | `{agent_id: string}` |
| `tool.list_tools` | 列出工具 | `{agent_id?: string}` |
| `tool.execute` | 执行工具 | `{tool_id: string, params: object}` |
| `task.submit` | 提交任务 | `{agent_id: string, input: object}` |
| `llm.list_models` | 列出模型 | `{}` |
| `info.system` | 获取系统信息 | `{}` |

### 2.3 批量请求

```json
[
  {"jsonrpc": "2.0", "method": "agent.list", "id": 1},
  {"jsonrpc": "2.0", "method": "llm.list_models", "id": 2},
  {"jsonrpc": "2.0", "method": "tool.list_tools", "id": 3}
]
```

### 2.4 通知（无响应）

```json
{
  "jsonrpc": "2.0",
  "method": "log.record",
  "params": {"level": "info", "message": "Task completed"}
}
```

### 2.5 错误响应

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32601,
    "message": "Method not found",
    "data": {"method": "unknown.method"}
  },
  "id": 1
}
```

**标准错误码**:

| 错误码 | 含义 |
|--------|------|
| -32700 | Parse error（解析错误） |
| -32600 | Invalid Request（无效请求） |
| -32601 | Method not found（方法未找到） |
| -32602 | Invalid params（无效参数） |
| -32603 | Internal error（内部错误） |
| -32001 | Agent not found（智能体未找到） |
| -32002 | Service unavailable（服务不可用） |
| -32003 | Permission denied（权限拒绝） |
| -32004 | Circuit breaker open（熔断器开启） |

---

## 三、MCP (Model Context Protocol) 集成

### 3.1 概述

MCP 是专为 LLM 工具集成设计的协议，Airymax 网关作为 MCP Server 对外提供服务。

### 3.2 工具列表

```json
// 请求
{
  "jsonrpc": "2.0",
  "method": "tools/list",
  "params": {},
  "id": 1
}

// 响应
{
  "jsonrpc": "2.0",
  "result": {
    "tools": [
      {
        "name": "agent_create",
        "description": "创建新的智能体实例",
        "inputSchema": {
          "type": "object",
          "properties": {
            "name": {"type": "string", "description": "智能体名称"},
            "framework": {"type": "string", "enum": ["agent", "memory", "task", "safety", "tool"]}
          },
          "required": ["name"]
        }
      },
      {
        "name": "task_execute",
        "description": "执行智能体任务",
        "inputSchema": {
          "type": "object",
          "properties": {
            "agent_id": {"type": "string"},
            "task_type": {"type": "string"},
            "params": {"type": "object"}
          },
          "required": ["agent_id", "task_type"]
        }
      }
    ]
  },
  "id": 1
}
```

### 3.3 工具调用

```json
// 请求
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "agent_create",
    "arguments": {
      "name": "my-agent",
      "framework": "agent"
    }
  },
  "id": 2
}

// 响应
{
  "jsonrpc": "2.0",
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Agent 'my-agent' created successfully with ID: ag_abc123"
      }
    ]
  },
  "id": 2
}
```

### 3.4 资源访问

```json
// 请求
{
  "jsonrpc": "2.0",
  "method": "resources/list",
  "params": {},
  "id": 3
}

// 响应
{
  "jsonrpc": "2.0",
  "result": {
    "resources": [
      {
        "uri": "agentrt://agents",
        "name": "Active Agents",
        "description": "当前活跃的智能体列表",
        "mimeType": "application/json"
      },
      {
        "uri": "agentrt://tasks",
        "name": "Task Queue",
        "description": "当前任务队列",
        "mimeType": "application/json"
      }
    ]
  },
  "id": 3
}
```

### 3.5 MCP → JSON-RPC 映射

| MCP 方法 | 处理位置 | 说明 |
|----------|---------|------|
| `tools/list` | 网关 MCP server 原生 | 返回已注册工具清单 |
| `tools/call` | 网关 MCP server 原生 | 转发至工具执行域 |
| `resources/list` | 网关 MCP server 原生 | 返回可用资源 |
| `prompts/list` | 网关 MCP server 原生 | 返回已注册提示模板（未注册时为空列表） |

### 3.6 Claude Desktop 集成配置

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "agentrt": {
      "command": "npx",
      "args": ["-y", "@agentrt/mcp-adapter"],
      "env": {
        "AIRY_GATEWAY_URL": "http://localhost:2027",
        "AIRY_API_KEY": "your-api-key"
      }
    }
  }
}
```

---

## 四、A2A (Agent-to-Agent) 集成

### 4.1 概述

A2A 协议支持智能体之间的发现、协商与任务委派，是构建多智能体协作系统的基础。

### 4.2 智能体卡获取

`agent-card/get`、`agent/getAgentCard`（或路径 `/a2a/agent-card`）返回网关自身
的智能体卡；跨智能体发现经 JSON-RPC 业务方法 `a2a.discover_agents` 完成。

```json
// 请求
{
  "jsonrpc": "2.0",
  "method": "agent-card/get",
  "params": {},
  "id": 1
}

// 响应
{
  "jsonrpc": "2.0",
  "result": {
    "name": "agentrt-gateway",
    "version": "0.1.21",
    "url": "http://127.0.0.1:2027",
    "capabilities": {
      "taskExecution": true,
      "streaming": false,
      "pushNotifications": false,
      "negotiation": false,
      "multiTurn": true,
      "stateTransition": false
    },
    "protocolVersion": "0.3.0"
  },
  "id": 1
}
```

### 4.3 任务委派

`tasks/send`、`task/delegate`（或路径 `/a2a/task`）按请求体 `type` 查表调用已注册
任务类型执行器，`message` 作为输入原样传入；未注册类型返回 `-32601`。

```json
// 请求
{
  "jsonrpc": "2.0",
  "method": "task/delegate",
  "type": "coding",
  "id": "tsk_abc123",
  "message": {
    "description": "Generate a Python REST API",
    "language": "python"
  }
}
```

// 响应
{
  "jsonrpc": "2.0",
  "result": {
    "status": "completed",
    "output": {"summary": "done"}
  }
}
```

### 4.4 A2A → JSON-RPC 映射

| 入口方法 | 处理位置 | 说明 |
|----------|---------|------|
| `agent-card/get`、`agent/getAgentCard` | A2A 处理器原生 | 返回网关智能体卡 |
| `tasks/send`、`task/delegate` | A2A 处理器原生 | 按 `type` 查注册表执行任务 |
| `a2a.discover_agents` | JSON-RPC 业务分发 | 发现注册的智能体（直接以 JSON-RPC 方法调用） |
| `a2a.create_task`、`a2a.get_task`、`a2a.cancel_task` | JSON-RPC 业务分发 | 任务记录增查改（经 `a2a_d`） |

### 4.5 多智能体协作模式

```
┌──────────┐    A2A card        ┌──────────┐
│  Agent A │ ──────────────────► │  Agent B │
│ (协调者)  │ ◄────────────────── │ (执行者)  │
└──────────┘    A2A delegate     └──────────┘
     │                                  │
     │  JSON-RPC a2a.create_task     │ JSON-RPC a2a.update_task
     ▼                                  ▼
┌──────────────────────────────────────────┐
│              IPC Service Bus             │
└──────────────────────────────────────────┘
```

---

## 五、OpenAI API 兼容集成

### 5.1 Chat Completions

```bash
curl -X POST http://localhost:2027/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $AIRY_API_KEY" \
  -d '{
    "model": "agentrt-default",
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user", "content": "Create a Python function to sort a list"}
    ],
    "temperature": 0.7,
    "max_tokens": 1000
  }'
```

**响应格式**:

```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1713000000,
  "model": "agentrt-default",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "```python\ndef sort_list(lst):\n    return sorted(lst)\n```"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 25,
    "completion_tokens": 15,
    "total_tokens": 40
  }
}
```

### 5.2 Models 列表

```bash
curl http://localhost:2027/v1/models \
  -H "Authorization: Bearer $AIRY_API_KEY"
```

```json
{
  "object": "list",
  "data": [
    {"id": "agentrt-default", "object": "model", "owned_by": "agentrt"},
    {"id": "agentrt-code-gen", "object": "model", "owned_by": "agentrt"},
    {"id": "agentrt-reasoning", "object": "model", "owned_by": "agentrt"}
  ]
}
```

### 5.3 OpenAI → JSON-RPC 映射

| OpenAI 端点 | JSON-RPC 方法 | 说明 |
|-------------|--------------|------|
| `POST /v1/chat/completions` | `llm.complete` | 聊天补全映射为 LLM 调用 |
| `GET /v1/models` | `llm.list_models` | 网关按路径直分发，返回 OpenAI 形状模型清单 |
| `POST /v1/embeddings` | `llm.embeddings` | 嵌入映射为 LLM 嵌入 |

### 5.4 流式响应 (SSE)

```bash
curl -X POST http://localhost:2027/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $AIRY_API_KEY" \
  -d '{
    "model": "agentrt-default",
    "messages": [{"role": "user", "content": "Hello"}],
    "stream": true
  }'
```

---

## 六、协议自动检测

### 6.1 检测规则

网关按以下优先级自动检测入站请求的协议类型：

| 优先级 | 检测条件 | 协议 |
|--------|---------|------|
| 1 | URL路径以 `/v1/` 开头 + Authorization头 | OpenAI API |
| 2 | URL路径包含 `/mcp` | MCP |
| 3 | URL路径包含 `/a2a` | A2A |
| 4 | 请求体包含 `jsonrpc: "2.0"` | JSON-RPC |
| 5 | 请求体 `method` 以 `tools/` `resources/` `prompts/` 开头 | MCP (回退) |
| 6 | 请求体 `method` 以 `tasks/` `task/` `message/` 开头 | A2A (回退) |

### 6.2 统一接入点

```bash
# 所有协议均可通过统一端点接入，网关自动检测
curl -X POST http://localhost:2027/ \
  -H "Content-Type: application/json" \
  -d '<任意协议格式的请求>'
```

---

## 七、协议转换深度参考

### 7.1 转换矩阵

```
           → JSON-RPC    → MCP         → A2A         → OpenAI
JSON-RPC   Identity      tools/list    agent/list    N/A
MCP        skill.list    Identity      agent/list    N/A
A2A        agent.list    tools/list    Identity      N/A
OpenAI     llm.chat      tools/call    task/delegate Identity
```

### 7.2 转换中的数据保留

- **请求ID**: 始终保留原始ID用于追踪
- **时间戳**: 添加转换时间戳到元数据
- **协议标记**: 在响应中标记原始协议类型
- **错误传播**: 转换错误保留原始错误信息

---

## 八、集成测试验证

### 8.1 运行兼容性测试

```bash
# 完整测试套件
python3 tests/integration/test_protocol_compatibility.py \
  --gateway http://localhost:2027 --verbose

# 仅测试特定协议
python3 tests/integration/test_protocol_compatibility.py \
  --gateway http://localhost:2027 --category jsonrpc

# CI环境运行
# 由 .gitcode/workflows/protocol-compatibility.yml 自动执行
```

### 8.2 测试覆盖矩阵

| 测试类别 | JSON-RPC | MCP | A2A | OpenAI |
|----------|----------|-----|-----|--------|
| 基本请求 | ✅ | ✅ | ✅ | ✅ |
| 批量请求 | ✅ | - | - | - |
| 错误处理 | ✅ | ✅ | ✅ | ✅ |
| 协议转换 | ✅→MCP | ✅→RPC | ✅→RPC | ✅→RPC |
| 自动检测 | ✅ | ✅ | ✅ | ✅ |
| 性能基准 | ✅ | ✅ | ✅ | ✅ |

---

## 参考文档

| 文档 | 路径 |
|------|------|
| 快速入门 | [quickstart_protocol_gateway.md](quickstart_protocol_gateway.md) |
| 最佳实践 | [best_practices.md](best_practices.md) |
| 故障排查 | [troubleshooting_faq.md](troubleshooting_faq.md) |
| API文档 | [Doxygen生成](../../docs/api/) |
