# Airymax Gateway API 参考手册

> **P4.3.6** — Airymax Gateway HTTP/WebSocket 端点 API 参考，涵盖 JSON-RPC 2.0 方法、REST API、协议适配器端点、错误码、速率限制与分页。
>
> 版本：AirymaxRT 0.1.21 | Gateway 默认端口：`2027`（容器部署映射为 8080）

---

## 目录

- [1. Gateway 概述](#1-gateway-概述)
- [2. 认证（Authentication）](#2-认证authentication)
- [3. JSON-RPC 2.0 方法](#3-json-rpc-20-方法)
  - [3.1 能力清单的权威来源](#31-能力清单的权威来源)
  - [3.2 统一请求与响应](#32-统一请求与响应)
  - [3.3 task.submit — 统一任务入口](#33-tasksubmit--统一任务入口)
  - [3.4 agent.* — 智能体](#34-agent--智能体)
  - [3.5 tool.* — 工具](#35-tool--工具)
  - [3.6 llm.* — 模型服务](#36-llm--模型服务)
  - [3.7 记忆与可观测](#37-记忆与可观测)
  - [3.8 健康检查](#38-健康检查)
- [4. REST API 端点](#4-rest-api-端点)
- [5. 协议特定端点](#5-协议特定端点)
  - [5.1 MCP（Model Context Protocol）](#51-mcpmodel-context-protocol)
  - [5.2 A2A（Agent-to-Agent）](#52-a2aagent-to-agent)
  - [5.3 OpenAI 兼容 API](#53-openai-兼容-api)
  - [5.4 OpenJiuwen（规划中）](#54-openjiuwen规划中)
- [6. 错误码参考](#6-错误码参考)
- [7. 速率限制与分页](#7-速率限制与分页)
- [8. WebSocket 支持](#8-websocket-支持)

---

## 1. Gateway 概述

Airymax Gateway 是 Airymax 平台的统一接入层，负责将外部请求转换为内部系统调用。Gateway 基于 **JSON-RPC 2.0** 协议，默认监听端口 **2027**，同时支持 HTTP 和 WebSocket 两种传输方式。

### 架构定位

```
外部客户端 → Gateway（协议转换层） → agentrt/atoms/syscall（系统调用层）
```

Gateway 只做协议转换，零业务逻辑，所有业务能力通过底层 syscall 接口暴露。

### 基本特性

| 特性 | 说明 |
|:-----|:-----|
| **协议** | JSON-RPC 2.0（Request/Response） |
| **默认端口** | `2027`（HTTP），`2028`（WebSocket） |
| **传输方式** | HTTP POST、WebSocket、Stdio |
| **Content-Type** | `application/json` |
| **认证方式** | API Key（`Authorization: Bearer` 或 `?api_key=`） |
| **速率限制** | 令牌桶算法，默认 100 req/s，突发 150 |
| **超时时间** | 默认 30,000 ms |

### 启动 Gateway

```bash
# 使用默认配置启动（HTTP: 2027, WS: 2028）
agentrt-gateway

# 指定端口启动
agentrt-gateway -h 0.0.0.0 -p 2027 -w 2028

# 从配置文件启动
agentrt-gateway -c /etc/agentrt/gateway.conf
```

---

## 2. 认证（Authentication）

Gateway 支持通过 API Key 进行请求认证。API Key 通过以下两种方式传递：

### 方式一：Bearer Token（推荐）

```bash
curl -X POST http://localhost:2027/ \
  -H "Authorization: Bearer sk-your-api-key-here" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"info.health","id":1}'
```

### 方式二：api_key 查询参数

```bash
curl -X POST "http://localhost:2027/?api_key=sk-your-api-key-here" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"info.health","id":1}'
```

### 环境变量

SDK 支持通过环境变量设置认证信息：

```bash
export AIRY_ENDPOINT="http://localhost:2027"
export AIRY_API_KEY="sk-your-api-key-here"
```

---

## 3. JSON-RPC 2.0 方法

所有 JSON-RPC 2.0 请求通过 `POST /` 端点发送。请求体格式遵循 [JSON-RPC 2.0 规范](https://www.jsonrpc.org/specification)：

```json
{
  "jsonrpc": "2.0",
  "method": "<方法名>",
  "params": { ... },
  "id": 1
}
```

### 3.1 能力清单的权威来源

网关可调用的 JSON-RPC 方法由 `agentrt/gateway/.manifest` 声明，经
`tools/codegen/gateway_gen.py` 生成能力表后编译进 `gateway_d`。**只有
manifest 中的方法会被派发**，其余方法一律返回 `-32601 Method not found`。
本书记录的方法与 manifest 保持一致；新增能力必须先改 manifest，再改代码。

| 命名空间 | 方法 |
|:---------|:-----|
| `agent` | run, run_stream, cancel, run_cancel, spawn, terminate, invoke, list, count, turns, vocab, health_check, get_stats |
| `task` | submit, submit_stream |
| `llm` | complete, complete_stream, list_models, count_tokens, embeddings, probe, slots_get, slots_set, health_check, get_stats |
| `tool` | list_tools, get_tool, execute, submit, poll, cancel, jobs, job, pending, approve, register, verify, list, health_check, get_stats |
| `plugin` | load, unload, start, stop, execute, install, uninstall, list, get_metadata, get_state, health_check, get_stats |
| `sched` | register_agent, unregister_agent, schedule_task, get_task, cancel, submit, query, plan, absorb, dag_submit, dag_status, dag_list, dag_cancel, checkpoint_save, roadmap_status, health_check, get_stats |
| `think` | process, orchestrate, lang_process, lang_postprocess, lang_stats, review, health_check, get_stats |
| `mem` | write, search, get, delete, count, recent, evolve, compress, kb_ingest, kb_search, kb_delete, kb_list, cache_put, cache_get, cache_del, cache_stats, ledger_append, ledger_window, ledger_budget, ledger_mark, ledger_history, ledger_stats, health_check, get_stats |
| `market` | register_agent, search_agents, install_agent, uninstall_agent, register_skill, search_skills, uninstall_skill, publish, search, install, check_update, sync_registry, health_check, get_stats |
| `monit` | record_metric, get_metrics, metrics, trigger_alert, get_alerts, alert_raise, alert_resolve, generate_report, heartbeat, health_check, get_stats |
| `observe` | record_metric, query_metrics, get_metrics, health_check, get_stats |
| `info` | system, history, health, hardware, health_check, get_stats |
| `notify` | publish, subscribe, unsubscribe, list, health, shutdown, health_check, get_stats |
| `channel` | ping, list, open, close, send, health, health_check, get_stats |
| `a2a` | register_agent, unregister_agent, discover_agents, create_task, update_task, cancel_task, get_task, send_message, send, receive, count, health_check, get_stats |
| `cupolas` | check_permission, sanitize, execute_command, add_rule, audit_flush, vault_*, net_*, entitlements_*, health_check, get_stats |
| `policy` | load, activate, rollback, status |
| `maths` | recognize, eval, stats, plot, solve, differentiate, integrate, limit, simplify, factor, expand, matrix, units, numerical, finance, number_theory, health_check, get_stats |
| `hook` | register, unregister, trigger, list, status, stats, health, ping, health_check, get_stats |
| `hall` | board, tasks, replay, stream |

所有命名空间另带 `health_check` / `get_stats` 两个通用方法；`shutdown` 为网关
L2 方法。

### 3.2 统一请求与响应

```json
{
  "jsonrpc": "2.0",
  "method": "<namespace>.<method>",
  "params": { },
  "id": 1
}
```

成功时 `result` 由所属守护进程的契约决定；失败时返回标准错误对象：

```json
{
  "jsonrpc": "2.0",
  "error": {"code": -32601, "message": "Method not found"},
  "id": 1
}
```

| 错误码 | 含义 |
|:-------|:-----|
| -32700 | Parse error：请求体不是合法 JSON |
| -32600 | Invalid Request：缺少 `jsonrpc` / `method` |
| -32601 | Method not found：方法不在 manifest 能力表中 |
| -32602 | Invalid params：参数缺失或类型不符 |
| -32603 | Internal error：守护进程执行失败 |

### 3.3 task.submit — 统一任务入口

`task.submit` 是 CLI / TUI / SDK 的唯一任务入口：客户端只提交目标，服务端
裁决 chat/task、生成 `task_id`，并按需进入计划执行。流式版本为
`task.submit_stream`，事件类型为 `task_state`。

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|:-----|:-----|:-----|:-----|
| `goal` | string | 是* | 任务目标；也可用 `messages[0].content` 或 `prompt` 承载 |
| `resume_token` | string | 否 | 断点续跑令牌，存在时可省略 `goal` |
| `mode` | string | 否 | `auto` / `chat` / `task`；缺省与 `auto` 同义 |
| `success_criteria` | string \| array | 否 | 可执行判据；显式声明 `task` 时必填 |
| `messages` | array | 否 | 历史消息 |
| `gccp_answers` | string \| object | 否 | 目标补全（GCCP）材料 |
| `gccp_confirmed` | bool | 否 | 目标是否已确认；未确认不触达工具 |
| `budget` | object | 否 | `{rounds, tokens, seconds}` |
| `session_id` | string | 否 | 会话标识 |
| `client` | string | 否 | `cli` / `tui` / `sdk`，用于审计 |
| `model` | string | 否 | 覆盖默认模型 |
| `allow_dangerous` | bool | 否 | 显式接受高危工具风险（审计留痕） |

\* `goal`、`messages[0].content`、`prompt`、`resume_token` 四者至少提供一项。

**响应（`result.status` 一级终态）：**

| status | 含义 |
|:-------|:-----|
| `ok` | 已执行并产出结果 |
| `needs_intent` | 目标未确认，返回 `gccp_missing` 待客户端补全 |
| `needs_criteria` | 显式 task 缺可执行判据，返回示例待重提 |

**curl 示例：**

```bash
curl -X POST http://localhost:2027/ \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "task.submit",
    "params": {
      "goal": "统计当前仓库中未使用的头文件",
      "mode": "task",
      "success_criteria": ["输出文件清单", "每条附引用位置"],
      "client": "cli"
    },
    "id": 1
  }'
```

流式事件 `task_state` 的 `state` 取值：`submitted`、`planned`、`executing`、
`completed`、`paused`、`failed`、`cancelled`、`unverified`。

`task_state`、`run_end` 与同步 `result` 中的 `tokens` 统一为三键数字对象：

```json
{"input": 128, "output": 32, "total": 160}
```

- `input`/`output`/`total` 缺省为 `0`，不得为 `null` 或缺失；客户端直接读取展示，
  无需空值兜底。
- `input + output` 与 `total` 可能因上游只报总量而不相等；估算值由同帧
  `usage.source` 标注，不再在 `tokens` 内增加额外键。
- 三处载荷由 `agent_d` 的 `agent_tokens_obj()` 统一构建，TUI/CLI/Desktop
  只消费该对象，不保留旧标量或平铺字段分支。

### 3.4 agent.* — 智能体

| 方法 | 说明 |
|:-----|:-----|
| `agent.run` | 同步运行一次提示词，参数同 `task.submit` 的 `prompt` / `model` / `messages` / `rounds` / `resume_token` / `session_id` / `agent` / `agent_file` |
| `agent.run_stream` | 同上，事件流式返回 |
| `agent.cancel` | 取消运行中的请求 |
| `agent.spawn` / `agent.terminate` | 拉起 / 终止智能体实例 |
| `agent.list` / `agent.count` | 列出 / 计数已注册智能体 |
| `agent.turns` / `agent.vocab` | 查询轮次与词表 |

```bash
curl -X POST http://localhost:2027/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"agent.list","params":{},"id":2}'
```

### 3.5 tool.* — 工具

```bash
# 列出工具
curl -X POST http://localhost:2027/ \
  -d '{"jsonrpc":"2.0","method":"tool.list_tools","params":{},"id":3}'

# 执行工具
curl -X POST http://localhost:2027/ \
  -d '{"jsonrpc":"2.0","method":"tool.execute",
       "params":{"tool_id":"<id>","params":{},"agent_id":"<agent>"},"id":4}'
```

`tool.execute` 要求 `tool_id` 与 `params`（对象）同时存在；`agent_id`、
`allow_dangerous` 可选。长任务改用 `tool.submit` + `tool.poll` + `tool.job(s)`。

### 3.6 llm.* — 模型服务

```bash
curl -X POST http://localhost:2027/ \
  -d '{"jsonrpc":"2.0","method":"llm.list_models","params":{},"id":5}'
```

`llm.complete` / `llm.complete_stream` 承担补全，`llm.embeddings` 承担向量化，
`llm.slots_get` / `llm.slots_set` 读写并发槽位，`llm.get_stats` 暴露调用与
熔断读数（`airy_cli breakers` 读取同一数据源）。

### 3.7 记忆与可观测

```bash
# 记忆检索
curl -X POST http://localhost:2027/ \
  -d '{"jsonrpc":"2.0","method":"mem.search","params":{"query":"构建失败"},"id":6}'

# 系统信息
curl -X POST http://localhost:2027/ \
  -d '{"jsonrpc":"2.0","method":"info.system","params":{},"id":7}'

# 指标
curl -X POST http://localhost:2027/ \
  -d '{"jsonrpc":"2.0","method":"monit.metrics","params":{},"id":8}'
```

`mem.*` 覆盖写入/检索/删除/计数、知识库（`kb_*`）、缓存（`cache_*`）与账本
（`ledger_*`）；运行态指标优先经 `observe.*` / `monit.*` 查询，Prometheus
抓取走 `monit_d` 的 `/metrics`。

### 3.8 健康检查

网关存活与依赖状态通过 HTTP 端点读取，不占用 JSON-RPC 方法名：

```bash
curl -s http://localhost:2027/health
curl -s http://localhost:2027/metrics | head -20
```

需要逐命名空间探活时，调用对应命名空间的 `health_check`
（如 `llm.health_check`、`monit.health_check`）；`info.health` 汇总运行态。

---

## 4. REST API 端点

Gateway 的 HTTP 路由表是唯一的端点清单。带 JSON 体的 `POST` 请求（流式端点
除外）统一进入 JSON-RPC 聚合入口，再按路径与报文识别协议；其余路径按表匹配，
未登记路径返回 404。

| 方法 | 路径 | 说明 | 鉴权 |
|:-----|:-----|:-----|:-----|
| `POST` | `/` | JSON-RPC 2.0 入口（`/v1/*` 按路径分发给 OpenAI 适配器） | 是 |
| `GET` | `/v1/models` | OpenAI 兼容模型列表 | 是 |
| `POST` | `/api/v1/agent/run/stream` | `agent.run_stream` 的 SSE 翻译端点 | 是 |
| `GET` | `/api/v1/hall/watch` | `hall` 事件推送（SSE） | 是 |
| `GET` | `/health` | 存活探针 | 否 |
| `GET` | `/metrics` | 运行态指标（telemetry 导出） | 是 |
| `OPTIONS` | `*` | CORS 预检 | 否 |

### 4.1 GET /health — 存活探针

```json
{
  "status": "healthy",
  "service": "gateway",
  "version": "0.1.21",
  "build": "<build-id>",
  "epoch": 1718700000
}
```

```bash
curl http://localhost:2027/health
```

### 4.2 GET /metrics — 运行态指标

返回 `airy_sys_telemetry_metrics()` 导出的 JSON 指标；导出失败时返回
`{"error":"failed to get metrics"}`，HTTP 状态仍为 200。

```bash
curl -H "Authorization: Bearer $AIRY_API_KEY" http://localhost:2027/metrics
```

### 4.3 POST /api/v1/agent/run/stream — SSE 事件流

请求体为 `agent.run_stream` 参数（`prompt` / `messages` / `model` 等），响应以
`text/event-stream` 逐帧推送运行事件。

```bash
curl -N -X POST http://localhost:2027/api/v1/agent/run/stream \
  -H "Content-Type: application/json" \
  -d '{"prompt":"列出当前工作目录","model":"<model>"}'
```

### 4.4 GET /api/v1/hall/watch — 看板事件流

订阅 `hall` 看板事件，响应为 `text/event-stream`；`hall.board` / `hall.tasks` /
`hall.replay` 提供同一数据的快照与回放视图。


---

## 5. 协议特定端点

Gateway 通过智能协议检测自动将请求路由到对应的协议处理器。检测顺序为：**URL 路径 → Content-Type → 请求体内容**。

### 5.1 MCP（Model Context Protocol）

Gateway 内置 MCP Server（`gateway_mcp_server.c`），遵循 MCP
`2024-11-05` 版协商。MCP 请求与 JSON-RPC 共用 `POST /` 入口，按 `method`
前缀识别后转交 MCP 处理器。

**已实现的方法（与代码一一对应）：**

| 方法 | 说明 |
|:-----|:-----|
| `initialize` | 协商协议版本并返回 `capabilities` / `serverInfo` |
| `tools/list` | 返回工具名、描述与 `inputSchema` |
| `tools/call` | 调用工具，结果封装为 `content` 文本数组 |
| `resources/list` | 返回已注册资源（当前版本未注册内置资源，结果为空数组） |
| `resources/read` | 按 `uri` 读取资源；未注册时返回 `-32602` |
| `ping` | 存活探测 |

`prompts/list` 等其余 MCP 方法尚未实现，返回 `-32601`。

#### 5.1.1 initialize

```json
{
  "jsonrpc": "2.0",
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {"name": "my-client", "version": "1.0.0"}
  },
  "id": 1
}
```

```json
{
  "jsonrpc": "2.0",
  "result": {
    "protocolVersion": "2024-11-05",
    "capabilities": {
      "tools": {"listChanged": true},
      "resources": {"subscribe": true, "listChanged": true}
    },
    "serverInfo": {"name": "airymax-gateway", "version": "0.1.21"}
  },
  "id": 1
}
```

#### 5.1.2 tools/list

工具目录并非硬编码，而是在启动时由 `tool.list_tools` 从 `tool_d` 拉取后注册；
`tool_d` 不可达时目录为空。

```json
{
  "jsonrpc": "2.0",
  "method": "tools/list",
  "params": {},
  "id": 2
}
```

```json
{
  "jsonrpc": "2.0",
  "result": {
    "tools": [
      {
        "name": "fs_read",
        "description": "Read a file's content from the local filesystem",
        "inputSchema": {
          "type": "object",
          "properties": {"path": {"type": "string"}},
          "required": ["path"]
        }
      }
    ]
  },
  "id": 2
}
```

#### 5.1.3 tools/call

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "fs_read",
    "arguments": {"path": "/tmp/demo.txt"}
  },
  "id": 3
}
```

```json
{
  "jsonrpc": "2.0",
  "result": {
    "content": [{"type": "text", "text": "文件内容"}]
  },
  "id": 3
}
```

工具不存在返回 `-32601 Tool not found`，执行失败返回 `-32603`。

#### 5.1.4 resources/list 与 resources/read

```bash
# 列出资源
curl -X POST http://localhost:2027/ \
  -d '{"jsonrpc":"2.0","method":"resources/list","params":{},"id":4}'

# 读取资源
curl -X POST http://localhost:2027/ \
  -d '{"jsonrpc":"2.0","method":"resources/read","params":{"uri":"agentrt://agents"},"id":5}'
```

#### 5.1.5 ping

```bash
curl -X POST http://localhost:2027/ \
  -d '{"jsonrpc":"2.0","method":"ping","id":6}'
```

### 5.2 A2A（Agent-to-Agent）

A2A 语义由 `a2a` 命名空间承载，方法名遵循 manifest：

| A2A 动作 | 网关方法 |
|:---------|:---------|
| 注册 / 注销智能体 | `a2a.register_agent` / `a2a.unregister_agent` |
| 发现智能体 | `a2a.discover_agents` |
| 创建 / 更新 / 取消任务 | `a2a.create_task` / `a2a.update_task` / `a2a.cancel_task` |
| 查询任务 | `a2a.get_task` |
| 发送消息 / 计数 | `a2a.send_message` / `a2a.count` |
| 底层收发 | `a2a.send` / `a2a.receive` |

```bash
# 发现可用智能体
curl -X POST http://localhost:2027/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"a2a.discover_agents","params":{},"id":1}'

# 创建协作任务
curl -X POST http://localhost:2027/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"a2a.create_task",
       "params":{"agent_id":"<target>","input":{}},"id":2}'
```

任务状态经 `a2a.get_task` 查询；`a2a.update_task` 只允许推进状态与附加上下文，
终态由 `a2a.cancel_task` 或任务完成事件确定。

### 5.3 OpenAI 兼容 API

**端点：** `POST /v1/chat/completions`、`POST /v1/embeddings`、`GET /v1/models`

Airymax Gateway 提供与 OpenAI API 兼容的接口，允许使用 OpenAI SDK 直接调用 Airymax 服务。

#### 5.3.1 POST /v1/chat/completions — Chat Completions

兼容 OpenAI Chat Completions API。

**请求格式：**

```json
{
  "model": "<model-id>",
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Hello! What is Airymax?"}
  ],
  "temperature": 0.7,
  "max_tokens": 4096
}
```

| 参数 | 类型 | 必填 | 说明 |
|:-----|:-----|:-----|:-----|
| `model` | string | 否 | 模型名称；缺省时用服务端默认模型（`llm.list_models` 可查，或由 `AIRY_AGENT_MODEL` 指定） |
| `messages` | array | 是 | 对话消息数组 |
| `temperature` | number | 否 | 采样温度，默认 0.7 |
| `max_tokens` | number | 否 | 最大生成 token 数，默认 4096 |
| `functions` / `tools` | array | 否 | 函数调用定义 |

**响应格式：**

```json
{
  "id": "chatcmpl-xxx",
  "object": "chat.completion",
  "created": 1718700000,
  "model": "<model-id>",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Airymax 是 SPHARX 开发的多智能体运行时框架..."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 20,
    "completion_tokens": 50,
    "total_tokens": 70
  }
}
```

**错误处理：**

| HTTP 状态码 | 说明 |
|:-----------|:-----|
| `400` | Invalid request：请求体为空或格式错误 |
| `429` | Rate limit exceeded：超出速率限制 |
| `500` | LLM call failed：LLM 后端调用失败 |
| `503` | No LLM backend configured：未配置 LLM 后端 |

**curl 示例：**

```bash
curl -X POST http://localhost:2027/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-your-api-key" \
  -d '{
    "model": "<model-id>",
    "messages": [
      {"role": "user", "content": "Hello! What is Airymax?"}
    ],
    "temperature": 0.7,
    "max_tokens": 4096
  }'
```

**Python SDK 用法：**

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:2027/v1",
    api_key="sk-your-api-key"
)

response = client.chat.completions.create(
    model="<model-id>",
    messages=[{"role": "user", "content": "Hello!"}]
)
print(response.choices[0].message.content)
```

---

#### 5.3.2 POST /v1/embeddings — Embeddings

兼容 OpenAI Embeddings API。

**请求格式：**

```json
{
  "model": "<embedding-model>",
  "input": "The quick brown fox jumps over the lazy dog"
}
```

| 参数 | 类型 | 必填 | 说明 |
|:-----|:-----|:-----|:-----|
| `model` | string | 是 | 嵌入模型名称 |
| `input` | string / array | 是 | 要嵌入的文本（单个字符串或字符串数组） |

**响应格式：**

```json
{
  "object": "list",
  "data": [
    {
      "object": "embedding",
      "index": 0,
      "embedding": [0.01, 0.02, 0.03, "..."]
    }
  ],
  "model": "<embedding-model>",
  "usage": {
    "prompt_tokens": 8,
    "total_tokens": 8
  }
}
```

**错误处理：**

| HTTP 状态码 | 说明 |
|:-----------|:-----|
| `400` | Invalid request：请求体为空 |
| `500` | Embedding failed：嵌入计算失败 |
| `503` | No embedding backend configured：未配置嵌入后端 |

**curl 示例：**

```bash
curl -X POST http://localhost:2027/v1/embeddings \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-your-api-key" \
  -d '{
    "model": "<embedding-model>",
    "input": "The quick brown fox jumps over the lazy dog"
  }'
```

---

#### 5.3.3 GET /v1/models — 列出模型

获取可用的模型列表。

**响应格式：**

```json
{
  "object": "list",
  "data": [
    {
      "id": "<model-id>",
      "object": "model",
      "owned_by": "agentrt"
    }
  ]
}
```

**curl 示例：**

```bash
curl http://localhost:2027/v1/models \
  -H "Authorization: Bearer sk-your-api-key"
```

---

### 5.4 OpenJiuwen（规划中）

`openjiuwen` 仅在协议目录（`protocols/catalog`）中登记为集成型协议，标注
`BINARY` / `LOW_LATENCY` / `CRC_CHECKSUM` 能力；**当前版本没有对应的适配器
实现，也没有对外端点**。任何 OpenJiuwen 二进制帧都不会被 Gateway 解析，
请勿据此对接。落地时须先在 `gateway/.manifest` 登记能力并补齐适配器与测试。


---

## 6. 错误码参考

### JSON-RPC 2.0 标准错误码

| 错误码 | 名称 | 说明 |
|:-------|:-----|:-----|
| `-32700` | Parse error | JSON 解析错误 |
| `-32600` | Invalid Request | 请求格式无效（缺少 jsonrpc/method 字段） |
| `-32601` | Method not found | 方法不存在 |
| `-32602` | Invalid params | 参数无效或缺失 |
| `-32603` | Internal error | 内部错误 |
| `-32000` | Server error | 服务端通用错误（含系统调用失败） |

### Gateway 专用错误码

| 错误码 | 枚举值 | 说明 |
|:-------|:-------|:-----|
| `0` | `GATEWAY_SUCCESS` | 成功 |
| `-1` | `GATEWAY_ERROR_INVALID` | 无效参数 |
| `-2` | `GATEWAY_ERROR_MEMORY` | 内存不足 |
| `-3` | `GATEWAY_ERROR_IO` | I/O 错误 |
| `-4` | `GATEWAY_ERROR_TIMEOUT` | 超时 |
| `-5` | `GATEWAY_ERROR_CLOSED` | 连接已关闭 |
| `-6` | `GATEWAY_ERROR_PROTOCOL` | 协议错误 |

### HTTP 状态码

| 状态码 | 说明 | 场景 |
|:-------|:-----|:-----|
| `200` | OK | 请求成功 |
| `400` | Bad Request | 请求格式错误 |
| `401` | Unauthorized | API Key 缺失或无效 |
| `404` | Not Found | 端点或资源不存在 |
| `429` | Too Many Requests | 超出速率限制 |
| `500` | Internal Server Error | 服务器内部错误 |
| `503` | Service Unavailable | 服务不可用（后端未配置） |

### 错误响应示例

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32602,
    "message": "Invalid params: task_id required",
    "data": null
  },
  "id": 1
}
```

---

## 7. 速率限制与分页

### 7.1 速率限制（Rate Limiting）

Gateway 使用令牌桶算法实现速率限制，防止 DoS 攻击和资源滥用。

**默认配置：**

| 参数 | 默认值 | 说明 |
|:-----|:-------|:-----|
| `enabled` | `false` | 是否启用速率限制 |
| `requests_per_second` | 100 | 每秒请求数限制 |
| `requests_per_minute` | 6000 | 每分钟请求数限制 |
| `requests_per_hour` | 360000 | 每小时请求数限制 |
| `burst_size` | 150 | 突发容量（令牌桶大小） |
| `cleanup_interval_sec` | 300 | 过期客户端清理间隔（秒） |

**OpenAI 兼容接口速率限制：**

| 参数 | 默认值 | 说明 |
|:-----|:-------|:-----|
| `rate_limit_rpm` | 60 | 每分钟请求数限制 |

**超出限制时的响应：**

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32000,
    "message": "Rate limit exceeded"
  },
  "id": 1
}
```

HTTP 状态码：`429 Too Many Requests`

**响应头：**

| Header | 说明 |
|:-------|:-----|
| `X-RateLimit-Limit` | 限制值 |
| `X-RateLimit-Remaining` | 剩余可用请求数 |
| `X-RateLimit-Reset` | 重置时间（Unix 时间戳） |
| `Retry-After` | 建议重试等待时间（秒） |

### 7.2 分页（Pagination）

列表类方法是否支持分页由所属守护进程契约决定，支持时使用 `limit` 和 `offset` 参数：

| 参数 | 类型 | 默认值 | 说明 |
|:-----|:-----|:-------|:-----|
| `limit` | number | 20 | 每页返回的最大记录数 |
| `offset` | number | 0 | 分页偏移量（跳过的记录数） |

**分页响应格式：**

```json
{
  "jsonrpc": "2.0",
  "result": {
    "items": [...],
    "total": 100,
    "limit": 20,
    "offset": 0
  },
  "id": 1
}
```

---

## 8. WebSocket 支持

Airymax Gateway 支持通过 WebSocket 进行 JSON-RPC 2.0 双向通信，适用于需要实时推送、流式响应或长连接的场景。

### 8.1 连接

**WebSocket 端点：** `ws://localhost:2028`（默认端口）

```javascript
// JavaScript 示例
const ws = new WebSocket('ws://localhost:2028');

ws.onopen = () => {
  console.log('WebSocket 连接已建立');
};
```

### 8.2 JSON-RPC over WebSocket

WebSocket 通信完全遵循 JSON-RPC 2.0 协议，每条消息为一个完整的 JSON-RPC 请求或响应。

**发送请求：**

```javascript
// 发送 JSON-RPC 请求
ws.send(JSON.stringify({
  jsonrpc: "2.0",
  method: "info.health",
  id: 1
}));

// 提交任务
ws.send(JSON.stringify({
  jsonrpc: "2.0",
  method: "task.submit",
  params: {
    goal: "分析当前构建失败原因",
    mode: "task",
    success_criteria: ["给出失败阶段", "给出修复建议"]
  },
  id: 2
}));
```

**接收响应：**

```javascript
ws.onmessage = (event) => {
  const response = JSON.parse(event.data);
  
  if (response.id === 1) {
    console.log('健康状态:', response.result);
  } else if (response.id === 2) {
    console.log('任务已提交:', response.result);
  }
  
  // 处理错误响应
  if (response.error) {
    console.error('错误:', response.error.code, response.error.message);
  }
};
```

### 8.3 服务端推送（Notifications）

WebSocket 支持 JSON-RPC 2.0 通知（无需 `id` 字段的请求），用于服务端主动推送事件：

```json
{
  "jsonrpc": "2.0",
  "method": "task_state",
  "params": {
    "task_id": "task-1718700000-1",
    "state": "executing"
  }
}
```

### 8.4 认证

WebSocket 连接支持通过查询参数传递 API Key：

```javascript
const ws = new WebSocket('ws://localhost:2028?api_key=sk-your-api-key');
```

或在连接建立后通过首个消息发送认证信息：

```javascript
ws.onopen = () => {
  ws.send(JSON.stringify({
    jsonrpc: "2.0",
    method: "auth",
    params: { api_key: "sk-your-api-key" },
    id: 0
  }));
};
```

### 8.5 心跳保活

WebSocket 连接支持通过 `ping` 方法进行心跳检测：

```javascript
// 每 30 秒发送一次心跳
setInterval(() => {
  if (ws.readyState === WebSocket.OPEN) {
    ws.send(JSON.stringify({ jsonrpc: "2.0", method: "ping", id: Date.now() }));
  }
}, 30000);
```

### 8.6 错误处理与重连

```javascript
let reconnectAttempts = 0;
const maxReconnectAttempts = 5;

function connectWebSocket() {
  const ws = new WebSocket('ws://localhost:2028');

  ws.onclose = (event) => {
    if (reconnectAttempts < maxReconnectAttempts) {
      reconnectAttempts++;
      const delay = Math.min(1000 * Math.pow(2, reconnectAttempts), 30000);
      console.log(`WebSocket 断开，${delay}ms 后重连 (${reconnectAttempts}/${maxReconnectAttempts})`);
      setTimeout(connectWebSocket, delay);
    }
  };

  ws.onerror = (error) => {
    console.error('WebSocket 错误:', error);
  };

  return ws;
}
```

---

## 附录：快速参考

### 常用 curl 命令速查

```bash
# 网关基址取端口 SSoT（commons/include/airy_defaults.h 的 AIRY_PORT_GATEWAY_HTTP）
GW="http://localhost:${AIRY_PORT_GATEWAY_HTTP}"

# 健康检查
curl "$GW/health"

# 心跳检测
curl -X POST "$GW/" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"info.health","id":1}'

# 提交任务
curl -X POST "$GW/" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"task.submit","params":{"goal":"执行一次自检","client":"cli"},"id":1}'

# 查询智能体
curl -X POST "$GW/" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"agent.list","params":{},"id":2}'

# OpenAI Chat Completions
curl -X POST "$GW/v1/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-your-key" \
  -d '{"model":"<model-id>","messages":[{"role":"user","content":"Hello!"}]}'

# 健康探针
curl "$GW/health"

# 运行态指标
curl "$GW/metrics"
```

### 环境变量速查

| 环境变量 | 默认值 | 说明 |
|:---------|:-------|:-----|
| `AIRY_ENDPOINT` | `http://127.0.0.1:2027` | Gateway 端点地址 |
| `AIRY_API_KEY` | （空） | API 认证密钥 |
| `AIRY_MAX_TASKS` | `256` | 最大任务数 |
| `AIRY_MAX_RECORDS` | `1024` | 最大记忆记录数 |
| `AIRY_MAX_SESSIONS` | `64` | 最大会话数 |
| `MAC_MAX_AGENTS` | `1024` | 最大 Agent 数（内核硬上限，基准测试验证到 1000 并发） |
| `AIRY_RATE_LIMIT_TABLE_SIZE` | `1021` | 速率限制哈希表大小 |

---

> **文档版本：** P4.3.6 | **最后更新：** 2026-06-18 | **维护团队：** Team-B (Gateway)