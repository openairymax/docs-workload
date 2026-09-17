# Airymax 协议快速入门指南
> **文档定位**：Airymax 协议快速入门指南\
> **最后更新**：2026-06-09\
> **上级文档**：[AirymaxAgentRT 接口文档](README.md)

---

## 前置条件

- Airymax 网关运行在 `http://localhost:8080`（或您配置的 URL）
- Python 3.8+（示例使用 Python；也支持 Go/Rust/TypeScript）
- 具备 JSON 和 HTTP 基础知识

---

## 步骤 1: 验证环境

协议请求全部经 gateway 路由到 daemon，因此先确认产品入口可用、daemon 服务面在线：

```bash
airy_cli
```

进入交互模式后输入：

```
/daemons
```

输出为每个 daemon 一行在线状态，末尾给出汇总：

```
agent online
tool online
...
gateway online
online 14/14
```

网关 HTTP 健康检查端点：

```bash
curl -s http://localhost:8080/health
# {"status":"healthy","service":"gateway","version":"..."}
```

协议入口与其路由目标（网关按「URL 路径 → Content-Type → 请求体」顺序自动检测，无需显式指定协议）：

| 协议 | 入口路径 | 路由目标 |
|------|---------|---------|
| JSON-RPC | `POST /` | 能力注册表中的 `<ns>.<method>` |
| MCP | `/mcp` | 内置工具 → `tool_d` |
| A2A | `/a2a` | 任务类型 → `sched_d` |
| OpenAI 兼容 | `/v1/`、`/openai` | `chat/completions` → `llm_d` `complete` |

用真实请求验证各协议通路：

```bash
# JSON-RPC（POST /，L0 ping）
curl -s -X POST http://localhost:8080/ \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"ping"}'

# MCP（路径 /mcp，tools/list）
curl -s -X POST http://localhost:8080/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# OpenAI 兼容（路径 /v1/）
curl -s -X POST http://localhost:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Hello"}]}'
```

---

## 步骤 2: 您的第一个协议请求（Python）

### 安装 SDK

```bash
pip install agentrt
```

### 发送 JSON-RPC 请求

```python
import asyncio
from agentrt.protocol import ProtocolClient, ProtocolConfig, ProtocolType

async def main():
    config = ProtocolConfig(
        protocol_type=ProtocolType.JSONRPC,
        endpoint="http://127.0.0.1:8080",
    )

    client = ProtocolClient(config)

    result = await client.send_request("ping", {})
    print(f"响应: {result}")

asyncio.run(main())
```

运行：
```bash
python my_first_protocol.py
# 响应: {'jsonrpc': '2.0', 'result': {'status': 'ok', 'version': '2.0'}, 'id': '...'}
```

---

## 步骤 3: 自动检测协议

SDK 可以根据内容自动检测应使用哪种协议：

```python
from agentrt.protocol import ProtocolClient, ProtocolType

client = ProtocolClient.from_env()

result = await client.detect_protocol(
    content='{"model":"gpt-4o","messages":[{"role":"user","content":"Hello"}]}',
)
print(f"检测到: {result.protocol_type}")  # ProtocolType.OPENAI

result = await client.detect_protocol(
    content='{"jsonrpc":"2.0","method":"tools/list","id":1}',
)
print(f"检测到: {result.protocol_type}")  # ProtocolType.MCP
```

或直接以真实请求触发网关自动检测（网关按路径 → Content-Type → 请求体顺序判定）：
```bash
curl -s -X POST http://localhost:8080/ \
  -H 'Content-Type: application/json' \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Hello"}]}'
```

---

## 步骤 4: 使用不同协议

### MCP (Model Context Protocol)

```python
from agentrt.protocol import create_mcp_client

mcp = create_mcp_client(base_url="http://localhost:8080")

tools = await mcp.list_tools()
print(f"可用工具: {[t['name'] for t in tools]}")

result = await mcp.call_tool("calculator_add", {"a": 10, "b": 20})
print(f"结果: {result}")
```

### OpenAI API 兼容

```python
from agentrt.protocol import create_openai_client

openai = create_openai_client(
    base_url="http://localhost:8080",
    model="gpt-4o",
)

response = await openai.chat("什么是 Airymax？")
print(response)
```

### A2A (Agent-to-Agent)

```python
from agentrt.protocol import ProtocolClient, ProtocolType

client = ProtocolClient.from_env()

agents = await client.send_request(
    "agent.discover",
    {"capability": "data_analysis"},
    protocol=ProtocolType.A2A,
)
print(f"发现的代理: {agents}")
```

---

## 步骤 5: 流式响应

所有协议都支持流式响应：

```python
async def streaming_example():
    client = ProtocolClient.from_env()

    print("流式响应:")
    async for chunk in client.stream_request(
        method="llm.chat",
        params={"prompt": "用三句话介绍 MCIS"},
    ):
        print(chunk, end="", flush=True)
    print()  # 流结束后换行

asyncio.run(streaming_example())
```

---

## CLI 快速参考

协议相关操作全部通过产品入口 `airy_cli` 完成（交互模式下输入 `/` 命令，命令面见 [CLI 命令参考](../03-cli-reference.md)）：

| 命令 | 说明 |
|---------|-------------|
| `airy_cli` | 进入交互对话模式（自然语言指令经 gateway 自动路由） |
| `/daemons` | 查看全部 daemon 在线状态（含 gateway 探活与 `online N/M` 汇总） |
| `/daemon status [ns...]` | 查看指定 daemon 状态（`ns` 或 `ns_d` 均可，默认全部） |
| `/stats [ns]` | 查看 daemon 统计（如 `/stats llm`、`/stats monit`） |
| `/rpc <ns>.<method> [json]` | 直接调用 daemon 方法（如 `/rpc llm.list_models`） |
| `/models` | 列出 LLM 模型（等价 `/rpc llm.list_models`） |
| `/tools` | 列出可用工具（等价 `/rpc tool.list_tools`） |
| `/info` | 系统信息（等价 `/rpc info.system`） |
| `/metrics` | 查询观测指标 |

### 使用示例

```
# 查看全部 daemon 在线状态
/daemons

# 查看指定 daemon 状态与统计
/daemon status llm
/stats llm

# 直接调用 daemon 方法
/rpc llm.list_models
/rpc tool.list_tools

# 查看观测指标
/metrics
```

> 协议的显式选择（list / info / test / detect / send / transform）没有对应的 CLI 命令：网关对每个请求按「路径 → Content-Type → 请求体」自动检测协议。需要验证某条协议通路时，直接向对应端点发起真实请求（见「步骤 1」）。协议请求计数由网关内部协议处理器统计，未提供对外命令面。

---

## 多语言快速开始

### Go

```go
package main

import (
    "context"
    "fmt"

    "github.com/spharx/agentrt/sdk/go/agentrt"
)

func main() {
    ctx := context.Background()

    cfg := agentrt.NewProtocolConfigFromEnv()
    cfg.Endpoint = "http://127.0.0.1:8080"

    client, err := agentrt.NewProtocolClient(cfg)
    if err != nil {
        panic(err)
    }

    detected, confidence, err := client.DetectProtocol(ctx)
    if err != nil {
        panic(err)
    }
    fmt.Printf("检测到: %s (置信度: %.1f%%)\n", detected, confidence)

    result, err := client.SendRequest(ctx, "ping", map[string]interface{}{})
    if err != nil {
        panic(err)
    }
    fmt.Printf("结果: %s\n", result)
}
```

### Rust

```rust
use agentrt_rs::protocol::{ProtocolClient, ProtocolConfig};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = ProtocolConfig {
        endpoint: "http://127.0.0.1:8080".to_string(),
        ..Default::default()
    };
    let client = ProtocolClient::new(config)?;

    let result = client.send_request("ping", &serde_json::json!({})).await?;
    println!("结果: {}", result);
    Ok(())
}
```

### TypeScript

```typescript
import { createProtocolClient } from '@agentrt/sdk';

const client = createProtocolClient({ endpoint: 'http://127.0.0.1:8080' });

const result = await client.sendRequest('ping', {});
console.log('结果:', result);
```

---

## 协议选择指南

| 使用场景 | 推荐协议 | 原因 |
|----------|---------|------|
| Airymax 通用任务 | **JSON-RPC** | 原生支持，功能完整 |
| 工具调用 / LLM 上下文 | **MCP** | 标准化的工具发现与调用 |
| 多代理协调 | **A2A** | 内置发现、委托、共识机制 |
| LLM 聊天补全 | **OpenAI** | 与 OpenAI 生态即插即用兼容 |
| 高性能二进制 | **OpenJiuwen** | 最低延迟，CRC32 完整性保证 |

---

## 下一步

1. **阅读完整指南**: [PROTOCOL_GUIDE.md](./PROTOCOL_GUIDE.md) — 全面的协议系统文档
2. **尝试 OpenLab 集成**: 在您的代理中使用 `openlab.protocols.ProtocolSessionManager`
3. **构建自定义适配器**: 为新协议实现 `proto_adapter_vtable_t`
4. **探索协议转换**: 阅读 `protocols/core/transformers/` 的消息映射实现（网关按检测结果自动选择转换器）

---

## 故障排除

**网关无响应？**
```bash
curl -s http://localhost:8080/health
```
或在 `airy_cli` 交互模式下执行 `/daemons` 查看 daemon 在线状态。

**协议检测错误？**
- 请求路径与 Content-Type 是网关协议判定的前两级依据（判定顺序：路径 → Content-Type → 请求体），优先使用 `/mcp`、`/a2a`、`/v1/` 等规范路径
- 否则确保请求体携带协议特征（JSON-RPC 的 `jsonrpc` 字段、OpenAI 的 `model` + `messages`）

**连接超时？**
- 检查 `AIRY_GATEWAY_URL` 环境变量
- 确认网关正在运行：`airy_cli` 交互模式下执行 `/daemons`

---

*详细 API 参考请参阅 [PROTOCOL_GUIDE.md](./PROTOCOL_GUIDE.md)*