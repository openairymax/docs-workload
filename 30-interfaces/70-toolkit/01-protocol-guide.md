# Airymax 协议系统使用指南
> **文档定位**：Airymax 协议系统使用指南\
> **最后更新**：2026-06-09\
> **上级文档**：[AirymaxAgentRT 接口文档](README.md)

---

## 1. 架构概述

### 分层协议架构

```
┌─────────────────────────────────────────────────────┐
│            应用层 (OpenLab / 第三方应用)              │
│        AgentOSClient (通过 SDK 接入，见第 7 节)       │
├─────────────────────────────────────────────────────┤
│              SDK 客户端层 (Toolkit)                  │
│    ProtocolClient (Go/Python/Rust/TypeScript)       │
├─────────────────────────────────────────────────────┤
│         框架适配层 (LangChain / AutoGen)             │
│  LCEL Chain · Agent · Memory · GroupChat            │
├─────────────────────────────────────────────────────┤
│              网关桥接层                               │
│      gateway_protocol_bridge (自动检测 + 路由)       │
├─────────────────────────────────────────────────────┤
│              核心协议层                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │
│  │ JSON-RPC │ │   MCP    │ │   A2A    │ │ OpenAI │ │
│  │ Adapter  │ │ Adapter  │ │ Adapter  │ │Adapter │ │
│  └──────────┘ └──────────┘ └──────────┘ └────────┘ │
│  ┌──────────┐ ┌──────────┐                         │
│  │OpenJiuwen│ │OpenClaw  │  Claude API Adapter     │
│  │ Adapter  │ │ Adapter  │                         │
│  └──────────┘ └──────────┘                         │
│  ┌────────────────────────────────────────────────┐ │
│  │          协议转换器 (Protocol Transformers)      │ │
│  │  双向转换: JSON-RPC <-> MCP/A2A/OpenAI/...     │ │
│  └────────────────────────────────────────────────┘ │
│  ┌────────────────┐ ┌─────────────────────────────┐ │
│  │ Protocol Router │ │ Protocol Extension Manager   │ │
│  └────────────────┘ └─────────────────────────────┘ │
│  ┌────────────────────────────────────────────────┐ │
│  │        Protocol Registry (注册中心)             │ │
│  │  7内置协议 / 5分类 / 8态状态机 / 依赖追踪       │ │
│  └────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────┤
│            接口层 (I-L1 ~ I-L4)                     │
│  proto_adapter_vtable / proto_router_iface / ...    │
└─────────────────────────────────────────────────────┘
```

### 接口层说明 (I-L1 ~ I-L4)

| 层级 | 接口 | 职责 |
|------|------|------|
| **I-L1** | `proto_adapter_vtable_t` | 单个协议适配器的生命周期与收发 (init/destroy/encode/decode/connect/disconnect/is_connected/send/receive/get_stats/get_name/get_type/get_capabilities) |
| **I-L2** | `proto_router_iface_t` | 协议间消息路由和转换 |
| **I-L3** | `proto_gateway_iface_t` | 协议网关注册、请求处理、自动检测 |
| **I-L4** | `proto_extension_mgr_iface_t` | 动态扩展加载/卸载/自动发现 |

### 核心组件

| 组件 | 位置 | 说明 |
|------|------|------|
| 统一接口 | `protocols/include/airy_protocol_interface.h` | I-L1~I-L4 接口定义 |
| 协议路由器 | `protocols/core/router/` | 消息路由与分发 |
| 协议转换器 | `protocols/core/transformers/` | 双向格式转换 |
| 协议注册中心 | `protocols/core/registry/` | 7内置协议注册/状态机/依赖追踪 |
| MCP 适配器 | `protocols/standards/mcp/` | MCP v1.0 协议实现 |
| A2A 适配器 | `protocols/standards/a2a/` | A2A v0.3 代理间协议 |
| OpenAI 适配器 | `protocols/integrations/openai/` | OpenAI 企业 API 兼容 |
| OpenJiuwen 适配器 | `protocols/integrations/openjiuwen/` | 自定义二进制协议，含 CRC32 |
| **OpenClaw 适配器** | `protocols/integrations/openclaw/` | **离线私有化 AI Agent 平台集成** |
| **Claude API 适配器** | `protocols/integrations/claude/` | **Anthropic Claude API 集成** |
| **LangChain 框架适配** | `protocols/frameworks/langchain/` | **LCEL Chain / Agent / Memory / Tool** |
| **AutoGen 框架适配** | `protocols/frameworks/autogen/` | **多 Agent 对话 / Group Chat / Code Executor** |
| 扩展框架 | `protocols/core/adapter/` | 动态适配器加载系统 (I-L4) |
| 网关桥接 | `gateway/src/gateway/gateway_protocol_bridge.c` | 网关 ↔ 协议集成 (7协议检测+registry集成) |

---

## 2. 支持的协议

### 2.1 JSON-RPC 2.0

Airymax 内部通信的默认和主要协议。

**端点**: `/jsonrpc`
**版本**: 2.0
**Content-Type**: `application/json`

```json
{
  "jsonrpc": "2.0",
  "method": "task.submit",
  "params": { "content": "Hello World" },
  "id": "req-001"
}
```

### 2.2 MCP (Model Context Protocol) v1.0

AI 模型上下文管理的标准化协议。

**端点**: `/mcp`
**版本**: 1.0
**Content-Type**: `application/json`

```json
{
  "jsonrpc": "2.0",
  "method": "tools/list",
  "id": 1
}
```

支持的 MCP 核心方法：
- `tools/list` — 列出可用工具
- `tools/call` — 按名称执行工具
- `initialize` — 会话初始化
- `ping` — 健康检查

### 2.3 A2A (Agent-to-Agent) v0.3

多代理协调与任务委托协议。

**端点**: `/a2a`
**版本**: 0.3
**Content-Type**: `application/json`

```json
{
  "type": "task_delegation",
  "agent_id": "agent-001",
  "task": {
    "description": "Analyze data",
    "input_data": { "source": "database" }
  },
  "priority": "high"
}
```

核心 A2A 操作：
- 代理发现与注册
- 带协商的任务委托
- 基于共识的决策
- 流式进度更新

### 2.4 OpenAI API 兼容

用于 LLM 交互的 OpenAI 兼容 API。

**端点**: `/v1/chat/completions`, `/v1/embeddings`
**版本**: 1.0 (兼容)
**Content-Type**: `application/json`

```json
{
  "model": "gpt-4o",
  "messages": [
    { "role": "user", "content": "Hello" }
  ],
  "temperature": 0.7,
  "max_tokens": 1024
}
```

内置模型：
- `gpt-4o`, `gpt-4o-mini`, `gpt-4-turbo` (聊天补全)
- `text-embedding-ada-002`, `text-embedding-3-small`, `text-embedding-3-large` (向量嵌入)

### 2.5 OpenJiuwen (自定义二进制)

高性能自定义二进制协议，带 CRC32 完整性校验。

**魔数**: `0x4F4A574D` ("OJWM")
**头部大小**: 24 字节
**特性**: 二进制载荷、CRC32 校验和、带版本格式

二进制头部结构：
```
偏移量  大小  字段
0       4     魔数 (0x4F4A574D)
4       2     版本 (uint16)
6       2     消息类型 (uint16)
8       4     载荷长度 (uint32)
12      4     序列号 (uint32)
16      4     时间戳 (uint32)
20      4     CRC32 校验和 (uint32)
```

### 2.6 OpenClaw (离线 AI Agent 平台)

OpenClaw 是离线私有化部署的 AI Agent 平台，支持多模态交互与集群协作。

**端点**: `/openclaw`
**版本**: 1.0
**特性**: 4种运行模式 / 5级安全等级 / 6种模态

```json
{
  "agent_id": "agent-001",
  "action": "send_message",
  "session_id": "sess-abc123",
  "payload": {
    "content": "分析数据趋势",
    "modality": "text",
    "priority": "normal"
  },
  "security_level": 3,
  "cluster_mode": "standalone"
}
```

核心 OpenClaw 能力：
- **Agent 生命周期**: 注册 → 发现 → 注销 + 心跳保活
- **会话管理**: 创建/关闭会话，消息收发
- **任务委派**: 带超时和优先级的任务分发
- **集群模式**: standalone / clustered / hybrid / embedded
- **安全分级**: L0(开放) → L4(最高机密)，5级权限控制
- **多模态**: 文本 / 图像 / 音频 / 视频 / 文件 / 代码

### 2.7 Claude API (Anthropic)

Anthropic Claude 大语言模型 API 集成，支持 Extended Thinking 和 Tool Use。

**端点**: `/v1/messages`
**版本**: 1.0
**Content-Type**: `application/json`

```json
{
  "model": "claude-sonnet-4-20250514",
  "max_tokens": 4096,
  "messages": [
    { "role": "user", "content": "解释 MCIS" }
  ],
  "tools": [
    {
      "name": "web_search",
      "description": "搜索互联网信息",
      "input_schema": {
        "type": "object",
        "properties": { "query": { "type": "string" } }
      }
    }
  ]
}
```

内置模型支持：

| 模型 | 类型 | 最大上下文 | 特性 |
|------|------|-----------|------|
| `claude-opus-4` | 超旗舰 | 200K | 最强推理能力 |
| `claude-sonnet-4` | 旗舰 | 200K | 高性能平衡 |
| `claude-haiku-4` | 轻量 | 200K | 低延迟快速响应 |
| `claude-3.5-sonnet` | 前代旗舰 | 200K | Extended Thinking |
| `claude-3.5-haiku` | 前代轻量 | 200K | 快速工具调用 |
| `claude-3-opus` | 经典旗舰 | 200K | 复杂推理 |

核心 Claude 能力：
- **Messages API**: 完整的对话接口（同步+流式）
- **Tool Use**: 结构化工具调用与结果回传
- **Extended Thinking**: 深度思考模式（思维链输出）
- **Vision**: 图像理解与分析
- **Token 计数**: 精确的 token 用量统计
- **Prompt Caching**: 提示词缓存优化成本

---

## 3. 协议检测

协议检测有两个层次：**系统协议网关层**（C 层，面向入站报文）与 **SDK 层**（面向已部署网关的探测）。两者覆盖的协议集合与置信度口径不同，不可互相替代。

### 3.1 系统协议网关层的内容检测

系统协议网关层在收到请求时按报文体特征判定协议，覆盖 7 种协议，初始置信度为 50.0：

| 判定信号 | 置信度 | 检测到的协议 |
|----------|--------|-------------|
| 报文以 `{"jsonrpc"` 起始 | 98.0 | JSON-RPC |
| 报文含 `"jsonrpc":"2.0"` | 95.0 | JSON-RPC |
| 含 `"type": "message"` 且含 `"role": "user"` | 85.0 | MCP |
| 含 `"protocol": "a2a"` 或 `"task/delegate"` | 90.0 | A2A |
| `"model"` 值为 `gpt`/`o1` 前缀，或含 `"model"` 且含 `"openai"` | 88.0 | OpenAI |
| 含 `"model"` 且含 `"claude-`/`"anthropic"`，或含 `"max_tokens"` 且含 `"anthropic-version"` | 90.0 | Claude API |
| 含 `"openclaw"` 或 `"cluster_mode"`，或含 `"agent_id"` 且含 `"security_level"` | 88.0 | OpenClaw |
| 报文头 3 字节为 `0x4F 0x4A 0x57`（OpenJiuwen 魔数前缀） | 95.0 | OpenJiuwen |

`Content-Type` 亦参与加权：`application/json` +10.0；其中含 `rpc` 判为 JSON-RPC 再 +20.0，含 `"model"`/`"messages"` 判为 OpenAI 再 +25.0，含 `"tools"` 或 `"method"`+`"params"` 判为 MCP 再 +15.0，含 `"agent"` 或 `"task"` 判为 A2A 再 +15.0；`text/event-stream` +10.0 并置位流式标记。最终置信度上限截断为 100.0。未命中任何特征时回退为 JSON-RPC。

### 3.2 SDK 层协议探测

SDK 的 `detect_protocol()` 不读取报文体，而是向网关的 `GET /api/v1/protocols` 发起探测，据此在 JSON-RPC / MCP / A2A / OpenAI 四种协议中判定，起始置信度同样为 50.0：响应 `Content-Type` 含 `json` 时 +20.0；响应体命中 MCP 或 A2A 特征 +30.0、命中 OpenAI 特征 +25.0、命中 JSON-RPC 特征 +40.0，上限截断为 100.0。SDK 层不识别 OpenJiuwen / OpenClaw / Claude——这三种协议的判定只在系统协议网关层进行。

```python
import asyncio
from agentrt.protocol import ProtocolClient, ProtocolConfig

async def main():
    config = ProtocolConfig.from_env()
    client = ProtocolClient(config)

    result = await client.detect_protocol()
    print(f"检测到: {result.type_name}")     # 例如 jsonrpc
    print(f"置信度: {result.confidence:.1f}%")

asyncio.run(main())
```

---

## 4. SDK 使用指南

### Python SDK

#### 安装

```bash
pip install agentrt
```

#### 快速开始

```python
import asyncio
from agentrt.protocol import ProtocolClient, ProtocolConfig, ProtocolType

async def main():
    config = ProtocolConfig(
        protocol_type=ProtocolType.JSONRPC,
        endpoint="http://127.0.0.1:8080",
        api_key="your-api-key",
    )
    client = ProtocolClient(config)

    result = await client.send_request(
        "task.submit",
        {"content": "分析销售数据", "priority": "high"},
    )
    print(f"响应: {result}")

asyncio.run(main())
```

#### 流式响应

流式通道由 `ProtocolConfig.enable_streaming` 开启，分片通过异步回调交付：

```python
import asyncio
from agentrt.protocol import ProtocolClient, ProtocolConfig, ProtocolType

async def on_chunk(chunk: bytes) -> None:
    print(chunk.decode(errors="replace"), end="", flush=True)

async def main():
    config = ProtocolConfig(
        protocol_type=ProtocolType.AUTO_DETECT,
        endpoint="http://127.0.0.1:8080",
        enable_streaming=True,
    )
    client = ProtocolClient(config)
    await client.stream_request(
        "llm.chat",
        {"prompt": "介绍 Airymax"},
        on_chunk,
    )

asyncio.run(main())
```

#### 协议探测与能力查询

```python
from agentrt.protocol import ProtocolClient, ProtocolConfig

client = ProtocolClient(ProtocolConfig(endpoint="http://127.0.0.1:8080"))

protocols = await client.list_protocols()
connection = await client.test_connection("mcp")
capabilities = await client.get_capabilities("mcp")
```

#### 完整 API 参考

```python
class ProtocolClient:
    def __init__(self, config: ProtocolConfig | None = None)
    async def detect_protocol(self) -> ProtocolDetectionResult
    async def send_request(self, method: str, params: dict | None = None) -> dict
    async def stream_request(self, method: str, params: dict | None = None,
                             on_chunk: Callable[[bytes], Awaitable[None]] | None = None) -> None
    async def list_protocols(self) -> list[str]
    async def test_connection(self, protocol_name: str) -> ConnectionTestResult
    async def get_capabilities(self, protocol_name: str) -> dict
    def get_stats(self) -> dict[str, int]

@dataclass
class ProtocolConfig:
    protocol_type: ProtocolType = ProtocolType.JSONRPC
    endpoint: str = "http://127.0.0.1:18789"
    api_key: str | None = None
    timeout: int = 30
    retry_count: int = 3
    retry_delay: float = 1.0
    enable_streaming: bool = False
    headers: dict[str, str] = field(default_factory=dict)

    @classmethod
    def from_env(cls) -> ProtocolConfig

@dataclass
class ProtocolDetectionResult:
    detected_type: ProtocolType
    type_name: str
    confidence: float
    is_streaming: bool
    has_binary_payload: bool

@dataclass
class ConnectionTestResult:
    protocol: str
    status: str
    status_code: int | None = None
    latency_ms: float | None = None
    error: str | None = None

class ProtocolType(IntEnum):
    JSONRPC = 0
    MCP = 1
    A2A = 2
    OPENAI = 3
    AUTO_DETECT = 99
```

---

### Go SDK

#### 安装

```bash
go get github.com/spharx/agentrt/sdk/go/agentrt
```

#### 快速开始

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/spharx/agentrt/sdk/go/agentrt"
)

func main() {
    ctx := context.Background()

    cfg := agentrt.DefaultProtocolConfig()
    cfg.Endpoint = "http://127.0.0.1:8080"
    cfg.APIKey = "your-api-key"

    client, err := agentrt.NewProtocolClient(cfg)
    if err != nil {
        log.Fatal(err)
    }

    detected, confidence, err := client.DetectProtocol(ctx)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("检测到: %s (置信度: %.1f%%)\n", detected, confidence)

    resp, err := client.SendRequest(ctx, "task.submit",
        map[string]interface{}{"content": "Hello from Go"})
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("响应: %s\n", resp)
}
```

#### 流式响应示例

分片通过回调交付；未开启 `EnableStream` 时回退为单次请求后回调一次完整结果：

```go
cfg := agentrt.DefaultProtocolConfig()
cfg.Endpoint = "http://127.0.0.1:8080"
cfg.EnableStream = true

client, err := agentrt.NewProtocolClient(cfg)
if err != nil {
    log.Fatal(err)
}

err = client.StreamRequest(ctx, "llm.chat",
    map[string]interface{}{"prompt": "Tell me about Airymax"},
    func(chunk []byte) error {
        fmt.Print(string(chunk))
        return nil
    })
if err != nil {
    log.Fatal(err)
}
```

#### 完整 API 参考

```go
type ProtocolClient struct { /* ... */ }

func NewProtocolClient(config *ProtocolConfig) (*ProtocolClient, error)
func (c *ProtocolClient) DetectProtocol(ctx context.Context) (ProtocolType, float64, error)
func (c *ProtocolClient) SendRequest(ctx context.Context, method string, params map[string]interface{}) ([]byte, error)
func (c *ProtocolClient) StreamRequest(ctx context.Context, method string, params map[string]interface{}, onChunk func([]byte) error) error
func (c *ProtocolClient) ListProtocols(ctx context.Context) ([]string, error)
func (c *ProtocolClient) TestConnection(ctx context.Context, protocolName string) (map[string]interface{}, error)
func (c *ProtocolClient) GetCapabilities(ctx context.Context, protocolName string) (map[string]interface{}, error)

type ProtocolConfig struct {
    Type           ProtocolType
    Endpoint       string
    APIKey         string
    Timeout        time.Duration
    RetryCount     int
    RetryDelay     time.Duration
    EnableStream   bool
    Headers        map[string]string
}

func DefaultProtocolConfig() *ProtocolConfig
func NewProtocolConfigFromEnv() *ProtocolConfig

type ProtocolType int
const (
    ProtocolJSONRPC ProtocolType = iota
    ProtocolMCP
    ProtocolA2A
    ProtocolOpenAI
    ProtocolAutoDetect
)
func (p ProtocolType) String() string
```

---

### Rust SDK

#### 安装

在 `Cargo.toml` 中添加：

```toml
[dependencies]
agentrt-rs = "0.1.9"
tokio = { version = "1", features = ["full"] }
```

#### 快速开始

```rust
use agentrt_rs::protocol::{ProtocolClient, ProtocolConfig};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = ProtocolConfig {
        endpoint: "http://127.0.0.1:8080".to_string(),
        ..Default::default()
    };

    let client = ProtocolClient::new(config)?;

    let detection = client.detect_protocol().await?;

    println!("检测到: {} ({:.1}%)", detection.type_name, detection.confidence);

    let response = client
        .send_request("task.submit", &serde_json::json!({"content": "Hello from Rust"}))
        .await?;

    println!("响应: {}", response);

    Ok(())
}
```

#### 流式响应与错误处理

```rust
use agentrt_rs::protocol::{ProtocolClient, ProtocolConfig};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = ProtocolConfig {
        endpoint: "http://127.0.0.1:8080".to_string(),
        enable_streaming: true,
        ..Default::default()
    };
    let client = ProtocolClient::new(config)?;

    client
        .stream_request(
            "llm.chat",
            &serde_json::json!({"prompt": "Explain MCIS"}),
            |chunk| print!("{}", String::from_utf8_lossy(&chunk)),
        )
        .await?;

    Ok(())
}
```

#### 完整 API 参考

```rust
pub struct ProtocolClient { /* ... */ }

impl ProtocolClient {
    pub fn new(config: ProtocolConfig) -> Result<Self, AgentOSError>;
    pub fn from_client(client: &reqwest::Client) -> Result<Self, AgentOSError>;
    pub async fn detect_protocol(&self) -> Result<DetectionResult, AgentOSError>;
    pub async fn send_request(&self, method: &str, params: &serde_json::Value) -> Result<serde_json::Value, AgentOSError>;
    pub async fn stream_request<F>(&self, method: &str, params: &serde_json::Value, on_chunk: F) -> Result<(), AgentOSError>
        where F: FnMut(Vec<u8>) + Send + 'static;
    pub async fn list_protocols(&self) -> Result<Vec<String>, AgentOSError>;
    pub async fn test_connection(&self, protocol_name: &str) -> Result<ConnectionTestResult, AgentOSError>;
    pub async fn get_capabilities(&self, protocol_name: &str) -> Result<serde_json::Value, AgentOSError>;
    pub fn get_stats(&self) -> ProtocolStats;
}

pub struct ProtocolConfig {
    pub protocol_type: ProtocolType,
    pub endpoint: String,
    pub api_key: Option<String>,
    pub timeout: Duration,
    pub retry_count: u32,
    pub retry_delay: Duration,
    pub enable_streaming: bool,
    pub extra_headers: HashMap<String, String>,
}
impl Default for ProtocolConfig { /* ... */ }

pub enum ProtocolType {
    JsonRpc,
    Mcp,
    A2a,
    OpenAi,
    AutoDetect,
}
impl Display for ProtocolType { /* ... */ }

pub struct DetectionResult {
    pub detected_type: ProtocolType,
    pub type_name: String,
    pub confidence: f64,
    pub is_streaming: bool,
    pub has_binary_payload: bool,
}

pub struct ConnectionTestResult {
    pub protocol: String,
    pub status: String,
    pub status_code: Option<u16>,
    pub latency_ms: Option<f64>,
    pub error: Option<String>,
}

pub struct ProtocolStats {
    pub requests_sent: u64,
    pub transformations: u64,
}
```

---

### TypeScript SDK

#### 安装

```bash
npm install @agentrt/sdk
# 或
yarn add @agentrt/sdk
```

#### 快速开始

```typescript
import {
  ProtocolClient,
  ProtocolType,
  createProtocolClient,
  createMCPClient,
  createOpenAIClient,
} from '@agentrt/sdk';

async function main() {
  const client = createProtocolClient({
    endpoint: 'http://127.0.0.1:8080',
    apiKey: 'your-api-key',
  });

  const detection = await client.detectProtocol();
  console.log(`检测到: ${detection.typeName} (${detection.confidence.toFixed(1)}%)`);

  const response = await client.sendRequest('task.submit', {
    content: 'Hello from TypeScript',
  });
  console.log('响应:', response);
}

main();
```

#### 工厂函数

三个工厂函数返回同一 `ProtocolClient`，仅预设的协议类型不同：

```typescript
const mcpClient = createMCPClient('http://127.0.0.1:8080');
const protocols = await mcpClient.listProtocols();
const invoked = await mcpClient.sendRequest('tools.call', {
  name: 'search',
  arguments: { query: 'Airymax' },
});

const openaiClient = createOpenAIClient('http://127.0.0.1:8080', 'your-key');
const chat = await openaiClient.sendRequest('chat.completions', {
  model: 'gpt-4o',
  messages: [{ role: 'user', content: '什么是 MCIS?' }],
});
```

传入 `params` 中的 `model`、`messages`、`temperature`、`maxTokens` 会被装配为 OpenAI 请求体；
MCP/A2A 客户端则在请求体中标注 `protocol` 与 `method`，由此走 `/api/v1/invoke` 而非 `/rpc`。

#### 完整 API 参考

```typescript
enum ProtocolType {
  JSONRPC = 'jsonrpc',
  MCP = 'mcp',
  A2A = 'a2a',
  OPENAI = 'openai',
  AUTO_DETECT = 'auto',
}

interface ProtocolConfigOptions {
  protocolType?: ProtocolType;
  endpoint?: string;
  apiKey?: string;
  timeout?: number;
  retryCount?: number;
  retryDelay?: number;
  enableStreaming?: boolean;
  headers?: Record<string, string>;
}

interface ProtocolDetectionResult {
  detectedType: ProtocolType;
  typeName: string;
  confidence: number;
  isStreaming: boolean;
  hasBinaryPayload: boolean;
}

interface ConnectionTestResult {
  protocol: string;
  status: string;
  statusCode?: number;
  latencyMs?: number;
  error?: string;
}

interface ProtocolCapabilities {
  name: string;
  version: string;
  supportedMethods: string[];
  features: string[];
  streamingSupported: boolean;
  authenticationRequired: boolean;
}

class ProtocolClient {
  constructor(options?: ProtocolConfigOptions);
  detectProtocol(): Promise<ProtocolDetectionResult>;
  sendRequest(method: string, params?: Record<string, unknown>): Promise<unknown>;
  streamRequest(
    method: string,
    params: Record<string, unknown>,
    onChunk: (chunk: Buffer) => void | Promise<void>,
  ): Promise<void>;
  listProtocols(): Promise<string[]>;
  testConnection(protocolName: string): Promise<ConnectionTestResult>;
  getCapabilities(protocolName: string): Promise<ProtocolCapabilities>;
  getStats(): { requestsSent: number; transformations: number };
}

function createProtocolClient(options?: ProtocolConfigOptions): ProtocolClient;
function createMCPClient(endpoint: string): ProtocolClient;
function createOpenAIClient(endpoint: string, apiKey: string): ProtocolClient;
```

---

## 5. 协议转换

转换器以 JSON-RPC 2.0 为枢纽：其它协议之间的转换经由 JSON-RPC 中转。所有转换器接收 `unified_message_t`，同签名如下：

```c
int transformer_xxx(const unified_message_t *source, unified_message_t *target, void *context);
```

### 已注册的转换路径

下表与 `protocol_transformers.c` 中的 `g_transform_table[]` 路由表逐项对应，`protocol_auto_transform()` 按该表分派。

| 源 → 目标 | 函数 | 状态 |
|-----------|------|------|
| JSON-RPC → MCP | `transformer_jsonrpc_to_mcp_request` | ✅ |
| MCP → JSON-RPC | `transformer_mcp_to_jsonrpc_response` | ✅ |
| JSON-RPC → A2A | `transformer_jsonrpc_to_a2a_task` | ✅ |
| A2A → JSON-RPC | `transformer_a2a_to_jsonrpc_response` | ✅ |
| JSON-RPC → OpenAI | `transformer_jsonrpc_to_openai_chat` | ✅ |
| OpenAI → JSON-RPC | `transformer_openai_chat_to_jsonrpc` | ✅ |
| JSON-RPC → OpenJiuwen | `transformer_jsonrpc_to_openjiuwen` | ✅ |
| OpenJiuwen → JSON-RPC | `transformer_openjiuwen_to_jsonrpc` | ✅ |

路由表之外，另有以下转换器直接导出可单独调用（不在 `protocol_auto_transform()` 的分派范围内）：

| 函数 | 用途 |
|------|------|
| `transformer_mcp_tools_list_to_jsonrpc` | MCP 工具清单转为 JSON-RPC |
| `transformer_jsonrpc_to_a2a_discover` | JSON-RPC 转为 A2A Agent 发现请求 |
| `transformer_a2a_agents_to_jsonrpc` | A2A Agent 清单转为 JSON-RPC |
| `transformer_openai_stream_chunk_to_jsonrpc` | OpenAI 流式分片转为 JSON-RPC 通知 |
| `transformer_jsonrpc_to_openai_embedding` | JSON-RPC 转为 OpenAI `/v1/embeddings` 请求 |

### 使用自动转换

`protocol_auto_transform()` 依据 `source` 的 `endpoint` 字段与目标协议名在路由表中查找转换器：

```c
#include "protocol_transformers.h"

unified_message_t source;
unified_message_t target;

/* source.endpoint = "jsonrpc", 目标协议名 "mcp" */
int result = protocol_auto_transform(&source, &target, "mcp");
```

转换上下文（trace_id / session_id / agent_id）由 `protocol_auto_transform()` 内部通过 `transform_context_create()` 建立并在返回前销毁；如需手工携带上下文，可自行建立后直接调用表格中的具体转换函数。

枚举当前注册的全部转换器：

```c
size_t count = 0;
const char **names = protocol_list_transformers(&count);
```

### 转换示例

转换器只填充 `target` 的 `protocol` / `protocol_name` / `endpoint` / `method` / `payload` 等字段，完整的 JSON-RPC 信封由调用方（网关）装配。

#### JSON-RPC → MCP

`transformer_jsonrpc_to_mcp_request` 固定输出 `method = "tools/call"`，并从源载荷中提取 `name` 与 `arguments`：

```
输入载荷:  {"name":"web_search","arguments":{"query":"Airymax"}}
输出方法:  tools/call
输出载荷:  {"name":"web_search","arguments":{"query":"Airymax"}}
```

源载荷中缺少 `arguments` 时输出为 `{}`，缺少 `name` 时输出为 `"unknown"`。

#### JSON-RPC → OpenAI

`transformer_jsonrpc_to_openai_chat` 输出 `endpoint = "openai/chat/completions"`，并从源载荷中提取 `model`、`temperature`、`max_tokens`、`messages`；未提供时分别取默认值 `gpt-4o`、`0.7`、`2048`。源载荷中没有 `messages` 数组时，整段源载荷被包装为单条 user 消息。

```
输入载荷:  {"model":"gpt-4o","messages":[{"role":"user","content":"Hello"}],"max_tokens":100}
输出载荷:  {"model":"gpt-4o","messages":[{"role":"user","content":"Hello"}],"temperature":0.7,"max_tokens":100,"stream":false}
```

#### JSON-RPC → OpenJiuwen

`transformer_jsonrpc_to_openjiuwen` 输出 `endpoint = "openjiuwen"`，载荷为二进制格式：

```
| magic(4B) | version(2B) | flags(2B) | msg_type(4B) | request_id(8B) | payload_length(4B) | payload(variable) | CRC32(4B) |
```

- 头部共 24 字节，按 1 字节对齐紧凑排布
- `magic` = `0x4F4A574D`（ASCII `OJWM`）
- `version` = `0x0001`
- `msg_type` = 1（源消息为请求）或 2（源消息为其它方向）
- `request_id` 取自源消息的 `message_id`
- 末 4 字节为 CRC32 校验值，覆盖头部与载荷

---

## 6. 框架适配器

Airymax 协议系统提供对主流 AI 开发框架的适配支持，使 Airymax 能与 LangChain 和 AutoGen 等框架无缝协作。

### 6.1 LangChain 适配器

将 LangChain 的核心概念映射到 Airymax 协议层。

**位置**: `protocols/frameworks/langchain/`

#### 概念映射

| LangChain 概念 | Airymax 映射 | 说明 |
|----------------|-------------|------|
| LCEL Chain | Pipeline (协议会话) | 编译后的执行链 |
| Agent | Protocol Session + Handler | 带工具调用的智能体 |
| Tool | MCP Tool | 通过 executor 回调执行 |
| LLM / ChatModel | LLM Daemon | 大语言模型接口 |
| Memory | MemoryRovol (L1-L4) | 四层滚动记忆 |
| Retriever | memory.search() | 记忆检索 |
| OutputParser | Transformer | 输出格式转换 |

#### 支持的 Chain 类型

对应 `langchain_chain_type_t`：

| 枚举值 | 说明 |
|--------|------|
| `LC_CHAIN_SEQUENTIAL` | 线性步骤链（按序执行） |
| `LC_CHAIN_ROUTER` | 条件路由链（按条件分支） |
| `LC_CHAIN_MAP_REDUCE` | 映射归约链（并行处理+聚合） |
| `LC_CHAIN_PARALLEL` | 并行链（多路同时执行） |
| `LC_CHAIN_CONDITIONAL` | 条件判断链 |
| `LC_CHAIN_CUSTOM` | 自定义链 |

#### 支持的 Agent 类型

对应 `langchain_agent_type_t`：

| 枚举值 | 说明 |
|--------|------|
| `LC_AGENT_REACT` | 推理-行动循环 |
| `LC_AGENT_PLAN_AND_EXECUTE` | 先规划后执行 |
| `LC_AGENT_OPENAI_FUNCTIONS` | OpenAI 函数调用风格 |
| `LC_AGENT_STRUCTURED_CHAT` | 结构化对话 |
| `LC_AGENT_XML` | XML 格式推理 |

#### 使用示例

```c
#include "langchain_adapter.h"

langchain_config_t cfg = langchain_config_default();
langchain_adapter_context_t *lc = langchain_adapter_create(&cfg);

langchain_tool_def_t tool = {
    .id = "calculator",
    .name = "calculator",
    .description = "数学计算",
};
langchain_register_tool(lc, &tool, calculator_execute, NULL);

langchain_chain_def_t chain = {
    .id = "my_chain",
    .name = "my_chain",
    .type = LC_CHAIN_SEQUENTIAL,
    .step_ids = (char *[]){"input", "llm", "output"},
    .step_count = 3,
};
langchain_chain_instance_t instance;
langchain_create_chain(lc, &chain, &instance);

langchain_execution_result_t result;
langchain_execute_chain(lc, "my_chain", "{\"query\":\"1+1\"}", &result);
if (result.success)
    printf("结果: %s\n", result.output_json);

langchain_execute_chain_streaming(lc, "my_chain", "{\"query\":\"分析\"}", my_chunk_callback, NULL);

langchain_execution_result_destroy(&result);
langchain_adapter_destroy(lc);
```

其中工具执行器签名为 `int (*)(const char *tool_name, const char *input_json, char **output_json, void *user_data)`，流式回调签名为 `void (*)(const char *chunk_text, const char *source_step, void *user_data)`。

### 6.2 AutoGen 适配器

将 Microsoft AutoGen 多代理框架集成到 Airymax。

**位置**: `protocols/frameworks/autogen/`

#### 概念映射

| AutoGen 概念 | Airymax 映射 | 说明 |
|-------------|-------------|------|
| ConversableAgent | Agent + Session | 可对话代理 |
| GroupChat | A2A 协议协调 | 多代理群组对话 |
| UserProxyAgent | Human-in-Loop | 人工介入回调 |
| CodeExecutor | Tool Sandbox | 代码执行沙箱 |

#### 支持的角色类型

对应 `autogen_agent_role_t`：

| 枚举值 | 说明 |
|--------|------|
| `AGENT_ROLE_USER_PROXY` | 用户代理（人工交互） |
| `AGENT_ROLE_ASSISTANT` | 助手代理（通用响应） |
| `AGENT_ROLE_CODER` | 编程代理（代码生成） |
| `AGENT_ROLE_PLANNER` | 规划代理（任务分解） |
| `AGENT_ROLE_RESEARCHER` | 研究代理（信息检索） |
| `AGENT_ROLE_REVIEWER` | 审查代理（质量检查） |
| `AGENT_ROLE_CUSTOM` | 自定义角色 |

#### Group Chat 模式

对应 `autogen_chat_mode_t`：

| 枚举值 | 说明 |
|--------|------|
| `GROUP_CHAT_ROUND_ROBIN` | 轮流发言 |
| `GROUP_CHAT_SPEAKER_SELECTION` | 选择下一个发言者 |
| `GROUP_CHAT_RAG` | 检索增强生成模式 |
| `GROUP_CHAT_SEQUENTIAL` | 顺序执行模式 |
| `GROUP_CHAT_PARALLEL` | 并行处理模式 |
| `GROUP_CHAT_CUSTOM` | 自定义调度逻辑 |

#### 使用示例

```c
#include "autogen_adapter.h"

autogen_config_t cfg = autogen_config_default();
autogen_adapter_context_t *ag = autogen_adapter_create(&cfg);

autogen_agent_def_t planner_cfg = {
    .name = "planner",
    .role = AGENT_ROLE_PLANNER,
    .system_message = "你是一个任务规划专家，负责将复杂问题分解为子任务。",
};
char planner_id[64] = {0};
autogen_create_agent(ag, &planner_cfg, planner_id);

autogen_agent_def_t coder_cfg = {
    .name = "coder",
    .role = AGENT_ROLE_CODER,
    .system_message = "你是一个编程专家，负责编写高质量代码。",
};
char coder_id[64] = {0};
autogen_create_agent(ag, &coder_cfg, coder_id);

autogen_group_chat_def_t gc_cfg = {
    .id = "dev_team",
    .name = "dev_team",
    .mode = GROUP_CHAT_ROUND_ROBIN,
    .participant_ids = (char *[]){planner_id, coder_id},
    .participant_count = 2,
    .max_rounds = 10,
};
char group_id[64] = {0};
autogen_create_group_chat(ag, &gc_cfg, group_id);

autogen_group_chat_result_t result;
autogen_initiate_chat(ag, group_id, planner_id, "设计一个REST API服务", &result);
printf("完成轮次: %d\n", result.total_rounds);
printf("消息总数: %d\n", result.total_messages);

autogen_adapter_destroy(ag);
```

`out_agent_id` 与 `out_group_id` 由适配器生成并写入调用方缓冲区（`ag-agent-<序号>` / 群组序号），缓冲区至少 64 字节；`autogen_initiate_chat()` 的 `sender_id` 为发起群聊的代理 ID。

---

## 7. OpenLab 集成

OpenLab 应用通过官方 Python SDK（`agentrt` 包）接入 AgentRT 运行时：SDK 负责与网关建立会话，
协议检测、转换与路由全部由网关侧的协议系统完成，应用侧无需感知具体协议格式。

### 客户端建立与健康检查

```python
from agentrt import AgentOSClient, Task, Memory, Skill

client = AgentOSClient(base_url="http://localhost:8080")

health = await client.health.check()
print(health["status"])
```

端点解析顺序为：显式 `base_url` → 环境变量 `AGENTRT_ENDPOINT` → 内置默认值；
网关默认监听 `8080`。

### 任务、记忆与技能调用

```python
task = await client.task.create(
    name="视频渲染",
    description="渲染 4K 片段",
    metadata={"shot": "A-01"},
    priority="medium",
)
task = await client.task.get(task.id)

await client.memory.store(content="渲染参数已确认", metadata={"type": "research_finding"})
results = await client.memory.search(
    query="渲染参数", limit=10, filters={"type": "research_finding"}
)

result = await client.skill.execute(
    skill_name="data_analysis",
    parameters={"dataset": "metrics.csv"},
    timeout=300,
)
```

### 事件订阅

```python
from agentrt.utils.event_emitter import EventEmitter, BuiltinEvents

emitter = EventEmitter()
emitter.on(BuiltinEvents.TASK_CREATED, lambda e: print("任务创建", e))
emitter.on(BuiltinEvents.TASK_COMPLETED, lambda e: print("任务完成", e))
emitter.on(BuiltinEvents.MEMORY_STORED, lambda e: print("记忆已写入", e))
```

完整可运行示例见 SDK 仓库 `sdk/sdk-python/examples/openlab_integration.py`。

---

## 8. 网关桥接

`gateway_protocol_bridge` 将协议系统接线到 HTTP/WebSocket 网关层：接收原始请求、检测协议、
完成协议转换，并把结果交回网关。所有接口声明见 `gateway/include/gateway_protocol_bridge.h`。

### 配置与创建

```c
#include "gateway_protocol_bridge.h"

gw_protocol_bridge_config_t config = {
    .auto_detect_enabled = true,
    .transform_enabled = true,
    .default_protocol = "jsonrpc",
    .max_concurrent_requests = 64,
    .request_timeout_ms = 30000,
    .max_request_size = 10 * 1024 * 1024,
    .metrics_enabled = true,
    .logging_enabled = true,
};

gw_protocol_bridge_handle_t bridge = NULL;
int rc = gw_protocol_bridge_create(&config, &bridge);
if (rc != 0) {
    /* 创建失败，bridge 保持为 NULL */
}
bool ready = gw_protocol_bridge_is_ready(bridge);
```

`default_protocol` 为定长字段（32 字节），取值为 `"jsonrpc"` / `"mcp"` / `"a2a"` /
`"openai"` / `"openjiuwen"` / `"openclaw"` / `"claude"`。

### 注册协议处理器

`endpoint_pattern` 用于限定该处理器接管的 URL 路径；传 `NULL` 表示匹配所有路径。

```c
static void *jsonrpc_handler(const void *request, size_t request_size, size_t *response_size);

gw_protocol_bridge_register_handler(bridge, GW_PROTO_JSONRPC, "/", jsonrpc_handler);
gw_protocol_bridge_register_handler(bridge, GW_PROTO_MCP, "/mcp", mcp_handler);
gw_protocol_bridge_register_handler(bridge, GW_PROTO_A2A, "/a2a", a2a_handler);
gw_protocol_bridge_register_handler(bridge, GW_PROTO_OPENAI, "/v1", openai_handler);
```

### 请求处理

```c
gw_incoming_request_t incoming = {
    .raw_data = body,
    .raw_size = body_len,
    .content_type = "application/json",
    .path_info = "/mcp",
    .x_trace_id = trace_id,
};

gw_processed_response_t response = {0};
int rc = gw_protocol_bridge_process_request(bridge, &incoming, &response);
/* response.detected_protocol / response.transformed / response.process_time_ns */
```

仅需识别协议类型时，可单独调用检测接口：

```c
gw_detection_result_t detection = {0};
gw_protocol_bridge_detect_protocol(bridge, body, body_len,
                                   "application/json", &detection);
/* detection.detected_type / detection.type_name / detection.confidence
   detection.is_streaming / detection.has_binary_payload */
```

### 统计与诊断

```c
gw_bridge_stats_t stats = {0};
gw_protocol_bridge_get_stats(bridge, &stats);
printf("总请求数: %llu\n", (unsigned long long)stats.total_requests);
printf("转换次数: %llu\n", (unsigned long long)stats.transformations_performed);
printf("检测失败: %llu\n", (unsigned long long)stats.detection_failures);
printf("检测准确率: %.2f\n", stats.detection_accuracy);

char *diagnostics = gw_protocol_bridge_diagnose(bridge);
printf("%s\n", diagnostics);
free(diagnostics);

gw_protocol_bridge_reset_stats(bridge);
```

### 注册中心视图与扩展加载

```c
char *protocols_json = NULL;
gw_protocol_bridge_list_registry_protocols(bridge, &protocols_json);
free(protocols_json);

gw_protocol_bridge_load_extensions_from_config(bridge, config_json);
gw_protocol_bridge_register_extension_adapter(bridge, GW_PROTO_CLAUDE, handler);
```

### 销毁

```c
gw_protocol_bridge_destroy(bridge);
```

---

## 9. CLI 工具参考

协议请求的排查与操作统一通过产品入口 `airy_cli` 完成（命令面见 [CLI 命令参考](../03-cli-reference.md)）：

```bash
airy_cli                    # 进入交互对话模式；输入 /help 查看全部命令
```

| 命令 | 说明 |
|:-----|:-----|
| `/daemons` | 查看全部 daemon 在线状态（含 gateway 探活与 `online N/M` 汇总） |
| `/daemon status [ns...]` | 查看指定 daemon 状态（`ns` 或 `ns_d` 均可） |
| `/stats [ns]` | 查看 daemon 统计 |
| `/rpc <ns>.<method> [json]` | 直接调用 daemon 方法 |
| `/tools` | 列出可用工具（等价 `/rpc tool.list_tools`） |
| `/models` | 列出 LLM 模型（等价 `/rpc llm.list_models`） |

网关按「URL 路径 → Content-Type → 请求体」顺序自动检测协议，因此不存在显式的协议选择命令（list / test / send / transform）。验证协议通路请直接请求对应端点：

```bash
# JSON-RPC（POST /）
curl -s -X POST http://localhost:8080/ \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"ping"}'

# MCP（/mcp）
curl -s -X POST http://localhost:8080/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# OpenAI 兼容（/v1/）
curl -s -X POST http://localhost:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Hello"}]}'
```

各协议的入口路径与路由目标见 [协议入口与路由](./02-protocol-quickstart.md#步骤-1-验证环境)。协议请求计数由网关内部协议处理器统计，未提供对外的统计命令面。

---

## 10. 高级主题

### 10.1 自定义协议适配器开发

添加新协议适配器的步骤：

1. 实现 `proto_adapter_vtable_t` 的全部 13 个函数指针
2. 填充 `proto_adapter_entry_t` 元数据（名称、版本、类型、能力位、vtable）
3. 通过 `proto_extension_mgr_iface_t.register_extension()` 登记，再用 `load_extension()` 激活
4. 若需与既有协议互通，在转换器分发表中补充双向转换条目

```c
#include "airy_protocol_interface.h"
#include "error.h"

#include <stdlib.h>
#include <string.h>

static int my_init(void **context)
{
    *context = calloc(1, sizeof(my_state_t));
    return *context ? 0 : AIRY_ENOMEM;
}

static void my_destroy(void *context)
{
    free(context);
}

static int my_encode(void *context, const unified_message_t *in_msg,
                     void **out_data, size_t *out_size)
{
    return 0;
}

static int my_decode(void *context, const void *in_data, size_t in_size,
                     unified_message_t *out_msg)
{
    return 0;
}

static int my_connect(void *context, const char *address) { return 0; }
static int my_disconnect(void *context) { return 0; }
static bool my_is_connected(void *context) { return true; }

static int my_send(void *context, const unified_message_t *message) { return 0; }
static int my_receive(void *context, unified_message_t *message, int timeout_ms) { return 0; }

static int my_get_stats(void *context, proto_stats_t *stats)
{
    memset(stats, 0, sizeof(*stats));
    return 0;
}

static const char *my_get_name(void) { return "myproto"; }
static protocol_type_t my_get_type(void) { return PROTOCOL_CUSTOM; }

static uint32_t my_get_capabilities(void)
{
    return PROTO_CAP_REQUEST_RESPONSE | PROTO_CAP_TOOL_DISCOVERY;
}

static const proto_adapter_vtable_t my_vtable = {
    .init = my_init,
    .destroy = my_destroy,
    .encode = my_encode,
    .decode = my_decode,
    .connect = my_connect,
    .disconnect = my_disconnect,
    .is_connected = my_is_connected,
    .send = my_send,
    .receive = my_receive,
    .get_stats = my_get_stats,
    .get_name = my_get_name,
    .get_type = my_get_type,
    .get_capabilities = my_get_capabilities,
};
```

登记与激活：

```c
proto_extension_meta_t meta = {0};
snprintf(meta.name, sizeof(meta.name), "myproto");
snprintf(meta.version, sizeof(meta.version), "1.0.0");
snprintf(meta.description, sizeof(meta.description), "自定义协议适配器");
meta.type = PROTOCOL_CUSTOM;
meta.capabilities = my_get_capabilities();
meta.priority = 50;
meta.hot_reloadable = false;

mgr->register_extension(mgr, &meta, &my_vtable);
mgr->load_extension(mgr, "myproto", config_json);
```

`init()` 的 `context` 由适配器自身分配，后续所有回调通过该指针访问适配器状态；
`get_name()` / `get_type()` / `get_capabilities()` 为无上下文查询，须为纯函数。

### 10.2 流式协议模式

所有协议通过统一流式 API 支持流式响应：

- **JSON-RPC**: 通过 `/jsonrpc/stream` 的 Server-Sent Events (SSE)
- **MCP**: 带增量内容的 `notifications/message`
- **A2A**: 基于阶段的进度回调
- **OpenAI**: 原生 SSE 流式响应 (`stream: true`)
- **OpenJiuwen**: 带序列号的分块二进制帧

### 10.3 安全注意事项

- 所有适配器根据 `max_payload_size` 验证输入大小
- OpenJiuwen 使用 CRC32 进行完整性校验
- API 密钥认证通过 `Authorization: Bearer <token>` 头
- 每个协议端点均可配置速率限制
- 通过 Cupolas 安全穹顶进行输入清理

---

## 11. 故障排除

### 常见问题

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| `协议未检测到` | 缺少 content-type 头 | 在请求中显式设置 `contentType` |
| `转换失败` | 不兼容的字段类型 | 检查字段兼容性矩阵 |
| `连接超时` | 网关未运行 | 先探测 `GET /health`，或在 `airy_cli` 中执行 `/daemons` |
| `CRC32 不匹配` | OpenJiuwen 载荷损坏 | 重新发送消息 |
| `未知方法` | 能力未在网关能力注册表登记，或协议处理器未注册 | 检查 `/tools` 输出与 `/daemons` 在线状态 |

### 调试模式

启用详细日志（`AIRY_LOG_LEVEL` 取值为 `DEBUG` / `INFO` / `WARN` / `ERROR` / `FATAL`）：

```bash
export AIRY_LOG_LEVEL=DEBUG
```

### 健康检查序列

```
/daemons                          # 各 daemon 在线状态（含 gateway 探活）
/info                             # 系统信息
/tools                            # 可用工具（MCP tools/list 的数据来源）
/metrics                          # 观测指标
```

---

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 1.2.0 | 2026-09-17 | 校正 I-L1 成员表、组件路径、OpenLab 集成路径，网关桥接与自定义适配器示例改为真实 API |
| 1.1.0 | 2026-04-14 | 新增 OpenClaw/Claude 协议文档 + LangChain/AutoGen 框架适配器文档 + 注册中心说明 + 网关7协议检测 |
| 1.0.0 | 2026-04-14 | 初始版本 — 完整的协议系统文档 |

## 相关文档

- 统一接口规范（`protocols/include/airy_protocol_interface.h`）
- 协议路由器设计（`protocols/core/router/include/protocol_router.h`）
- 转换器实现（`protocols/core/transformers/include/protocol_transformers.h`）
- 网关桥接 API（`gateway/include/gateway_protocol_bridge.h`）
- OpenLab 集成示例（`sdk/sdk-python/examples/openlab_integration.py`）
- [Airymax 架构](../../10-architecture/)
- [快速入门指南](../../140-application-development/01-getting-started.md)