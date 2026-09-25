Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.
"From data intelligence emerges."

# Airymax 统一术语表
> **文档定位**：Airymax 统一术语表\
> **最后更新**：2026-09-25（0.1.19 术语定版：新增 Slot / Atom / Composite / Facade）\
> **上级文档**：[Airymax Documentation Center — 文档中心](README.md)

---

## 一、编制说明

本术语表是 Airymax (极境) 规范体系的**唯一权威术语参考**。

**目的**:
- 统一所有规范文档、代码注释、API 文档中的术语定义
- 当不同文档间存在术语冲突时，**以本表为准**

**使用规则**:
1. 编写文档时必须使用本表的**标准名称**
2. 标注为"禁止使用"的旧称不得出现在任何新的规范文档或代码注释中
3. 新增术语需经架构团队审核后加入
4. 标准计算机专业名词（如 IPC、Daemon、Sandbox 等）遵循业界通用定义，本表不重新定义，仅在"标准计算机名词"分区中说明其在 Airymax 中的使用上下文
5. 当标准名词与 Airymax 特有概念同名时，以 Airymax 特有定义为准

---

## 二、标准计算机名词

本分区所列术语均为计算机科学领域的**业界通用专业名词**，遵循其标准定义，Airymax **不重新定义**。仅说明其在 Airymax 项目中的使用上下文，供文档编写与代码注释参考。

### IPC / 进程间通信

**业界定义**: Inter-Process Communication，操作系统提供的机制，允许不同进程之间交换数据与信号。常见实现包括管道、消息队列、共享内存、信号量、套接字等。

**Airymax 使用上下文**: Airymax 微核心（CoreKern）的核心机制之一，承载用户态服务（Daemon）之间、Agent 与内核之间的消息传递。整个 Airymax 的进程间通信统一采用 A-IPC 设计（见《统一 A-IPC 设计》）。

**系统内代码**: `airy_ipc_*`

**参见**: CoreKern（微核心）、Atoms（微核心系统层）、AirymaxSyscall（系统调用层）、Daemon（用户态服务进程）

---

### Daemon / 用户态服务进程

**业界定义**: 在后台运行的长生命周期进程，通常独立于终端会话，提供特定服务。Unix 传统命名以 `d` 后缀（如 `syslogd`、`sshd`）。

**Airymax 使用上下文**: Airymax 采用微核心架构，将功能服务化为用户态进程，命名遵循 `*_d` 约定（如 `gateway_d`、`llm_d`、`tool_d`）。完整列表见附录 A。

**系统内代码**: `*_d` 进程后缀

**参见**: IPC、Service Isolation（服务隔离）、Protocols（协议适配层）

---

### Sandbox / 沙箱

**业界定义**: 一种安全机制，将程序运行限制在受控的隔离环境中，防止其对宿主系统造成意外或恶意影响。常见于浏览器、容器、JVM 等运行时。

**Airymax 使用上下文**: Airymax 系统调用层（AirymaxSyscall）的七大功能域之一，为 Agent 与 Skill 提供隔离执行环境，配合 Cupolas（安全穹顶）共同构成安全防护体系。

**系统内代码**: `airy_sys_sandbox_*`

**参见**: Cupolas（安全穹顶）、Service Isolation（服务隔离）、Security by Design（安全内生设计）

---

### JSON-RPC 2.0

**业界定义**: JSON Remote Procedure Call，一种无状态、轻量级的远程过程调用协议，使用 JSON 作为数据格式。规范定义于 https://www.jsonrpc.org/specification。

**Airymax 使用上下文**: Airymax 协议适配层（Protocols）支持的标准协议之一，用于 Agent 与外部客户端之间的请求-响应通信。错误码体系与 Airymax 统一错误码体系对接。

**参见**: Protocols（协议适配层）、ErrorCodeSystem（统一错误码体系）

---

### TraceID / 跟踪标识符

**业界定义**: 分布式追踪系统中用于唯一标识一次请求链路的标识符，贯穿请求经过的所有服务节点，支持链路分析与性能诊断。常见于 OpenTelemetry、Jaeger、Zipkin 等可观测性体系。

**Airymax 使用上下文**: Airymax 可观测性子系统的核心标识，贯穿 Agent 任务执行、IPC 消息传递、Daemon 服务调用的全链路，与 SpanID 配合实现调用链追踪。

**参见**: Cupolas（安全穹顶，含审计子系统）、AirymaxSyscall（系统调用层，含 Telemetry 域）

---

### Service Isolation / 服务隔离

**业界定义**: 一种架构模式，将不同服务的运行环境、资源、权限相互隔离，防止单一服务故障或被攻破后影响整体系统。常见实现包括进程隔离、容器隔离、虚拟机隔离等。

**Airymax 使用上下文**: Airymax 微核心架构的设计原则之一，各 Daemon 服务运行于独立进程，通过 IPC 通信，资源与权限相互隔离，与 Sandbox、Cupolas 协同构成纵深防御。

**参见**: Daemon（用户态服务进程）、Sandbox（沙箱）、Cupolas（安全穹顶）、CoreKern（微核心）

---

### Security by Design / 安全内生设计

**业界定义**: 一种工程理念，将安全作为系统设计的首要原则，在架构层面而非附加层面解决安全问题。与"安全左移"（Shift Left Security）理念一致，强调默认安全（Secure by Default）。

**Airymax 使用上下文**: Airymax 的核心设计理念之一，贯穿 CoreKern、Cupolas、Memory Safety Macro System、合规编译模式（AIRY_COMPLIANCE_STRICT）等所有安全相关组件。

**参见**: Cupolas（安全穹顶）、Memory Safety Macro System（安全宏体系）、Sandbox（沙箱）

---

## 三、Airymax 特有架构术语

### Agent / 智能体

**定义**: 具有认知能力的实体，能够感知环境、进行推理决策并执行行动。Agent 是 Airymax 的基本执行单元。

**系统内代码**: `airy_sys_agent_*`

**参见**: Skill（技能）、Contract（契约）

---

### AirymaxSyscall / 系统调用层

**定义**: 用户态程序请求内核服务的标准接口，覆盖 Agent、Task、Skill、Session、Sandbox、Memory、Telemetry 七大功能域。遵循机制与策略分离原则。

**标准名称**: 系统调用层 (AirymaxSyscall)

**系统内代码**: `airy_sys_*`

**参见**: CoreKern（微核心）、Atoms（微核心系统层）、IPC

---

### Atom / 原子件

**定义**: 体系的最小实现单元 —— 填入某个能力格（Slot）、不可再分、只含机制不含策略的实现件。原子件是「件」，与容纳它的「格」分离：**格固定不变，件可替换**。原子件准入以三问裁定（是否机制 / 是否收敛型抽象 / 是否 N≥3 复用），不满足者不得造件。

**标准名称**: 原子件 (Atom)

**旧称/禁止使用**: "原子原语"、"原子组件"、"Atomic"（形容词不作可数名词，且与 C11 `<stdatomic.h>` 冲突）

**代码目录**: `agentrt/atoms/`（各原子件按所属能力格归入模块）

**参见**: Slot（能力格）、Composite（组合件）、Facade（形态面）、Atoms（微核心系统层）

---

### Atoms / 微核心系统层

**定义**: AirymaxRT 的微核心系统层源码区，聚合微核心（CoreKern）及其上方的原子能力模块（系统调用层 AirymaxSyscall、三层认知循环 CoreLoopThree、任务流引擎 TaskFlow 等）。本层只提供机制，不含业务策略。

**标准名称**: 微核心系统层 (Atoms)

**代码目录**: `agentrt/atoms/`

**参见**: CoreKern（微核心）、AirymaxSyscall（系统调用层）、CoreLoopThree（三层认知循环）、TaskFlow（任务流引擎）

---

### CognitiveEvolution / 认知进化系统

**定义**: CoreLoopThree 认知层的自适应能力提升系统。通过经验记录→模式提取→策略进化→知识迁移的闭环，实现感知→反应→学习→推理→创造的五级认知层级跃迁。

**系统内代码**: `cog_*` / `airy_cog_*`

**参见**: 双思考系统（GRAD 计划级批判循环）、CoreLoopThree（三层认知循环）、MAC（多智能体协作框架）

---

### Commons / 统一基础库

**定义**: AirymaxRT 全仓共享的统一基础库源码区，承载数据结构、算法、统一错误码、IPC 客户端封装等跨模块公共实现。工程铁律：OS 屏蔽与通用轮子统一收敛于本库，本库须委托既有成熟实现、不得自研重复轮子；微核心（CoreKern）不得依赖本库。

**标准名称**: 统一基础库 (Commons)

**代码目录**: `agentrt/commons/`

**参见**: CoreKern（微核心）、Daemons（用户态服务层）、ErrorCodeSystem（统一错误码体系）、IPC（进程间通信）

---

### Composite / 组合件

**定义**: 由两个及以上原子件（Atom）按装配算子 `⊗` 组合得到的组件，是「功能是组合形成的」这一原则的产物。组合件在**装配期**成型（进程内、函数调用）；跨进程组合由编排算子 `⊙` 产生系统级复合。装配须满足五性质：类型律（`A×A→C/F`、`C×A→C/F`）、地位律（`F⊗F` 非法）、闭合律、结合律、幂等律。

**标准名称**: 组合件 (Composite)

**旧称/禁止使用**: "复合件"、"合成体"、"组件树"、"composition"

**参见**: Atom（原子件）、Facade（形态面）、Slot（能力格）

---

### Contract / 契约

**定义**: 机器可读的能力描述文件，定义 Agent 或 Skill 的接口、能力、权限等元数据。采用 JSON Schema 格式。

**参见**: Input Schema、Output Schema

---

### CoreKern / 微核心

**定义**: Airymax 微核心中不可再分的基础内核实现，承载 IPC、内存管理、任务调度、时间服务、OOM 处理、可观测性等原子机制。是体系并行论中基础体 (Base Body) 的具象实现。

**标准名称**: 微核心 (CoreKern)

**旧称/禁止使用**: "原子核心"

> **注**: CoreKern 是标准模块名（对应目录 `corekern/`，隶属微核心系统层 `atoms/`）。MicroCoreRT 是其历史架构概念层名称（0.1.16 术语定版：标准中文名「微核心」归 CoreKern），两者共享同一目录和代码前缀，并非独立模块。详见下方 MicroCoreRT 条目。

**系统内代码**: `airy_core_*`

**代码目录**: `agentrt/atoms/corekern/`

**参见**: MicroCoreRT（微核心运行时，历史概念名）、Atoms（微核心系统层）、IPC、AirymaxSyscall（系统调用层）

---

### CoreLoopThree / 三层认知循环

**定义**: Airymax 的三层认知-执行-记忆主循环运行时：

| 层级 | 名称 | 职责 |
|------|------|------|
| L1 认知层 | Cognition Engine | 意图解析 → 规划 → 分发 → 协调 → 批判 |
| L2 执行层 | Execution Engine | 任务执行 → 单元调度 → 补偿事务 |
| L3 记忆层 | Memory Engine | 结果写入 → 查询 → 挂载 |

认知层实现双思考系统（GRAD 计划级批判循环）的 t2/t1-f/t1-p 三权分立架构。

**标准名称**: 三层认知循环 (CoreLoopThree)

**旧称/禁止使用**: "三层循环运行时"、"三层一体架构"、"三层循环核心"

**系统内代码**: `airy_loop_*`

**代码目录**: `agentrt/atoms/coreloopthree/`

**参见**: 双思考系统（GRAD 计划级批判循环）、MemoryRovol（记忆卷载）、TaskFlow（任务流引擎）

---

### Cupolas / 安全穹顶

**定义**: Airymax 的内生安全防护层，采用输入净化→权限仲裁→网络过滤→审计记录四重防护链，包含 Guards、Permission、Sanitizer、Audit、Workbench、Security Vault、Network Security 七个子系统。

**标准名称**: 安全穹顶 (Cupolas)

**系统内代码**: `cupolas_*`

**参见**: Security by Design（安全内生设计）、Sandbox（沙箱）、Service Isolation（服务隔离）

---

### Daemons / 用户态服务层

**定义**: AirymaxRT 的用户态服务层源码区，承载全部业务策略实现：15 个 `*_d` 用户态服务进程（见附录 A）。所有业务功能均在本层实现；内核机制仅被本层服务面访问；客户端（CLI/TUI/外部）访问业务功能一律经 Gateway，禁止直连 daemon。

**标准名称**: 用户态服务层 (Daemons)

> **注**: §二的「Daemon / 用户态服务进程」是进程级概念；本条目是源码区级术语，二者对应。

**代码目录**: `agentrt/daemons/`

**参见**: Daemon（用户态服务进程）、Gateway（系统协议网关层）、Service Isolation（服务隔离）

---

### ErrorCodeSystem / 统一错误码体系

**定义**: Airymax 采用双错误码体系：

| 体系 | 适用场景 | 格式 |
|------|---------|------|
| **C 负整数体系**（首要） | C 内核和 daemon 层 | `AIRY_EOK=0`、`AIRY_EINVAL=-22`、`AIRY_ENOMEM=-12`、`AIRY_ETIMEDOUT=-110`（对齐 POSIX errno 负值；权威定义位于 `agentrt/commons/utils/error/include/error.h` + `agentrt/commons/include/airy_types.h`，方案 A SSoT；`airy_err_t = int32_t` 类型定义于 `airy_types.h:41`） |
| **SDK 十六进制体系**（次要） | SDK 和外部接口 | `0x0000`-`0x7FFF` 分段 |

**系统内代码**: `AIRY_E*`（统一命名；成功码统一为 `AIRY_EOK = 0`，不再使用 `AIRY_OK`）

**禁止**: C 内核代码中使用十六进制错误码；SDK 中使用负整数错误码

**参见**: JSON-RPC 2.0

---

### Facade / 形态面

**定义**: 按职责面向外暴露的组合件集合，是服务层的「面」。Airymax 固化四面：**ingress（入口）/ execute（执行）/ state（状态）/ governance（治理）**。形态面 = 声明（manifest）+ 生成（样板）+ 薄胶水（唯一私有头），**不承载业务策略**。

**标准名称**: 形态面 (Facade)

**旧称/禁止使用**: "aspect"、"面化"、"功能面"、"形态层"

> **注**: 「形态面」（服务层，4 面）与「功能面」（机制层 `coreloopthree`，3 面）**不是同一概念**，清单不同构（3≠4），严禁互称或混用。

**系统内代码**: 随所属服务进程前缀（如 `sched_d`）

**参见**: Composite（组合件）、Atom（原子件）、Daemon（用户态服务进程）

---

### Forgetting Engine / 遗忘机制

**定义**: 基于艾宾浩斯遗忘曲线驱动的记忆衰减与清理机制。遗忘公式: R(t) = e^(-t/τ)，τ 默认 7 天。支持 NONE/EBBINGHAUS/LINEAR/ACCESS_BASED 四种遗忘策略。

**系统内代码**: `airy_forgetting_*`

**代码目录**: `MemoryRovol/src/forgetting/`

**参见**: MemoryRovol（记忆卷载）、MemorySwap（记忆交换算法）

---

### Gateway / 系统协议网关层

**定义**: AirymaxRT 的系统协议网关层，唯一进程边界：将 HTTP / WS / SSE / Stdio / MCP / A2A / OpenAI 等外部协议翻译为 JSON-RPC 2.0 并派发到用户态服务层，零业务逻辑。所有客户端（CLI/TUI/外部）访问业务功能必须经本层，禁止绕过 gateway 直连 daemon。

**标准名称**: 系统协议网关层 (Gateway)

> **辨析**: Gateway（系统协议网关层）是源码区级术语，对应 `gateway_d` 进程与 `agentrt/gateway/` 目录；Protocols（协议适配层）是协议抽象/适配框架（`agentrt/protocols/`），为 Gateway 与各服务提供协议编解码能力，两者不是同一概念。

**代码目录**: `agentrt/gateway/`

**参见**: Daemon（用户态服务进程）、Daemons（用户态服务层）、Protocols（协议适配层）、JSON-RPC 2.0

---

### HeapStore / 运行时数据存储层

**定义**: Airymax 的运行时数据存储层，提供结构化数据分区持久能力，支持日志、追踪、会话、Agent、Skill、内存、Token、IPC 等多数据分区的批量写入与熔断保护。

**标准名称**: 运行时数据存储层 (HeapStore)

**旧称/禁止使用**: "数据分区存储"、"堆式运行时数据存储"

**系统内代码**: `airy_heapstore_*`

**代码目录**: `agentrt/heapstore/`

---

### MAC / 多智能体协作框架

**定义**: CoreLoopThree 认知层的多智能体协作基础设施，支持独立、协作、共识、委托四种协作模式，以及多数投票、全票通过、加权投票、领导者否决四种共识策略。

**系统内代码**: `mac_*` / `airy_mac_*`

**旧称/禁止使用**: "Multi-Agent System"（过于泛化）

**参见**: 双思考系统（GRAD 计划级批判循环）、CognitiveEvolution（认知进化系统）

---

### Memory Safety Macro System / 安全宏体系

**定义**: Airymax 的内存操作安全宏体系，覆盖分配、释放、字符串操作和禁止函数，确保内存操作的类型安全和空指针安全。

**核心宏**:
- 分配: `AIRY_MALLOC` / `AIRY_CALLOC` / `AIRY_REALLOC`
- 释放: `AIRY_FREE` / `MEMORY_FREE_SAFE`
- 字符串: `AIRY_STRDUP` / `AIRY_STRNCPY_TERM`
- 拷贝: `AIRY_MEMCPY_SAFE`
- 清除: `AIRY_SEC_CLEAR`

**禁止函数**: `malloc`、`free`、`printf`、`strcpy`、`strcat`、`sprintf`、`gets` 等（完整列表见 `banned_functions.h`）

**参见**: MEMORY_FREE_SAFE、Security by Design（安全内生设计）

---

### MemorySwap / 记忆交换算法

**定义**: 记忆卷载的存储层级交换机制。借鉴操作系统虚拟内存分页交换，将记忆按访问热度划分为热/温/冷三个存储层级，在不同层级之间自动迁移。

**标准名称**: 记忆交换算法（正式）/ MemorySwap（简称）

**系统内代码**: `airy_memory_swap_manager_t`

**参见**: MemoryRovol（记忆卷载）、Forgetting Engine（遗忘机制）

---

### MemoryRovol / 记忆卷载

**定义**: Airymax 的四层渐进式记忆架构，从原始数据到深层模式的完整处理管线：

| 层级 | 名称 | 功能 |
|------|------|------|
| L1 原始卷 | Raw Storage | SHA-256 哈希 + ZSTD 压缩，append-only 持久化 |
| L2 特征层 | Feature Extraction | HNSW 向量检索 + BM25 文本检索 + 混合融合 |
| L3 结构层 | Structure Binding | 知识图谱 + VSA 绑定/解绑算子 |
| L4 模式层 | Pattern Mining | HDBSCAN 聚类 + 0D 持久同调 + 模式挖掘 |

**名称由来**: Memory + Rovol（Roll + Volume 的融合造词），寓意记忆的滚动卷载。

**标准名称**: 记忆卷载 (MemoryRovol)

**旧称/禁止使用**: "记忆漩涡引擎"

**系统内代码**: `airy_layer*_*` / `airy_mr_*`

**代码目录**: `MemoryRovol/`（独立模块，原位于 `agentrt/atoms/memoryrovol/`，现已独立为 Airymax 商业化核心模块）

**参见**: CoreLoopThree（三层认知循环）、Forgetting Engine（遗忘机制）、TimeSliceInfer（分时推理框架）、MemorySwap（记忆交换算法）

---

### MEMORY_FREE_SAFE

**定义**: 安全释放宏。释放内存后将指针置 NULL，防止悬垂指针。

**签名**: `MEMORY_FREE_SAFE(ptr_to_ptr)` — 参数为指向待释放指针的指针

**参见**: Memory Safety Macro System（安全宏体系）

---

### MicroCoreRT / 微核心运行时（历史概念名）

**定义**: 极简的运行时内核抽象层（用户态微核心，非操作系统内核），只提供最基本的 IPC、内存管理、任务调度、时间管理、可观测性功能。其他功能作为用户态服务实现。名称取自 Micro + Core + RT（Runtime）。

> 注: 这是"微内核风格"的用户态抽象层，不是真正的操作系统内核（不运行在 ring 0，不管理硬件）。

**与 CoreKern 的关系**: MicroCoreRT 是 **CoreKern（微核心）的历史概念层名称**，描述"极简内核抽象层"的设计理念。CoreKern 是该理念的具体实现模块（对应目录 `corekern/`，代码前缀 `airy_core_*`）。两者**不是独立模块**，共享同一目录和代码前缀。0.1.16 术语定版：现行标准中文名「微核心」归 CoreKern，MicroCoreRT 仅作为历史概念名在旧文档解读中使用。

**旧称/禁止使用**: "微内核"、"Microkernel"（不加限定词时易与真正 OS 内核混淆）

**系统内代码**: `airy_core_*`（与 CoreKern 共享）

**代码目录**: `agentrt/atoms/corekern/`（与 CoreKern 同目录）

**参见**: CoreKern（微核心，标准模块名）、IPC、AirymaxSyscall（系统调用层）、Service Isolation（服务隔离）

---

### Protocols / 协议适配层

**定义**: Airymax 的多协议适配层，提供统一的协议抽象、路由、转换和扩展框架。支持 9 种协议类型：JSON-RPC 2.0、MCP v1、A2A v0.3、OpenAI、Claude、OpenJiuwen、OpenClaw、ChinaEco、AGNTCY ACP。

**标准名称**: 协议适配层 (Protocols)

**代码目录**: `agentrt/protocols/`

**参见**: Daemon（用户态服务进程）、Gateway（系统协议网关层）

---

### Skill / 技能

**定义**: 可复用的执行单元，为智能体提供文件操作、网络请求、数据分析、浏览器自动化等具体能力。每个 Skill 通过 Contract 定义其接口和能力。

**标准名称**: 技能 (Skill)

**系统内代码**: `airy_sys_skill_*`

**参见**: Agent（智能体）、Contract（契约）

---

### Slot / 能力格

**定义**: 能力的最小归类槽位，是「格」。Airymax 固化 **25 个能力格**（基础层 10 + 中间层 8 + 应用层 7）+ **3 个补充格**（韧性 / 流 / 校准）。格固定不变，是准入与分派的坐标系；**留格不建件**——格可空置，空置须有六个月判据。

**标准名称**: 能力格 (Slot)

**旧称/禁止使用**: "能力网格"、"能力槽"、"capability lattice"

**系统内代码**: 随宿主模块

**参见**: Atom（原子件）、Composite（组合件）、Facade（形态面）、Atoms（微核心系统层）

---

### TaskFlow / 任务流引擎

**定义**: 基于 Pregel BSP（Bulk Synchronous Parallel）图计算模型的任务流引擎，提供超步计算、检查点容错、工作流模式等功能，支撑复杂任务的有向无环图（DAG）编排。

**标准名称**: 任务流引擎 (TaskFlow)

**代码目录**: `agentrt/atoms/taskflow/`

**参见**: CoreLoopThree（三层认知循环）

---

### 双思考系统（GRAD 计划级批判循环）

**定义**: Airymax 的核心认知创新，默认实现为 **GRAD（Goal-oriented Relative Accuracy Determination）计划级批判循环**，采用三权分立架构，验证对象为 DAG 计划（结构化图纸）而非文本：

| 角色 | 模型槽位 | 功能 |
|------|----------|------|
| **模型 A（生成者）** | t2 主思考 | 构造/修正 DAG 计划（骨架 → 增量补丁 Δ_k） |
| **模型 C（逻辑验证者）** | t1-p 专业思考 | 确定性四验（E-01 因果 / E-02 死锁 / E-03 资源 / E-04 目的漂移） |
| **模型 B（语境终裁者）** | t1-f 快思考 | 结合历史语境与目标 G 对 C 的判决终审 |

以 GCCP 目标 G 为强锚定，通过差分熵削减（仅验证增量补丁及其一阶闭包）实现 O(M×N)→O(N+M·Δ_max)。"双思"指深度思考（t2）与快速思考（t1）两大思维模式的协作。旧 TC3 **文本级**批判循环保留为降级回退路径（`!enable_grad` 时启用）。

**标准中文名**: 双思考系统（正式）
**标准英文名**: Dual-Thinking System（完整）/ GRAD-based Plan-Level Critique Loop（当前实现）

**旧称/禁止使用**: "认知双思系统"、"双系统认知模型"、"Thinkdual"（历史简称，已弃用）、"Triple Coordinator"（triple_coordinator 是 TC3 降级路径的协调器，非系统名称）

**系统内代码**: `grad_*`（GRAD 计划级批判循环）/ `tc3_*`（TC3 文本级降级回退）/ `tc_*`（思考链）/ `mc_*`（元认知）/ `sc_*`（流式验证）

**代码目录**: `agentrt/atoms/coreloopthree/src/cognition/critique/`

**参见**: CoreLoopThree（三层认知循环）、GCCP（目标完备确认）、GRAD（计划级批判循环协议）

---

### TimeSliceInfer / 分时推理框架

**定义**: 记忆卷载的分时推理框架。将单次"全量加载→推理"分解为多个时间片上的"渐进式加载→增量推理→状态传递"流水线。每一时间片处理一个记忆子集，时间片间通过推理状态向量传递上下文连续性。

**标准名称**: 分时推理框架（正式）/ TimeSliceInfer（简称）

**旧称/禁止使用**: "时间切片推理"

**系统内代码**: `ts_inference_session_t`（设计中）

**参见**: MemoryRovol（记忆卷载）、MemorySwap（记忆交换算法）

---

## 四、标准化名称映射总表

| 标准中文 | 标准英文 | 代码前缀 | 禁止使用的旧称 |
|----------|----------|---------|---------------|
| 智能体 | Agent | `airy_sys_agent_*` | — |
| 系统调用层 | AirymaxSyscall | `airy_sys_*` | Syscall Layer |
| 原子件 | Atom | 随所属能力格 | 原子原语、原子组件、Atomic（名词用法） |
| 微核心系统层 | Atoms | 随子模块（`airy_core_*` 等） | — |
| 认知进化系统 | CognitiveEvolution | `cog_*` | — |
| 统一基础库 | Commons | `airy_*` 公共件 | — |
| 组合件 | Composite | 随装配结果 | 复合件、合成体、composition |
| 契约 | Contract | — | — |
| 微核心 | CoreKern | `airy_core_*` | 原子核心 |
| 三层认知循环 | CoreLoopThree | `airy_loop_*` | 第三循环内核、三层循环运行时、三层一体架构 |
| 安全穹顶 | Cupolas | `cupolas_*` | Cupolas安全模块 |
| 用户态服务进程 | Daemon | `*_d` 进程 | 守护进程、后端服务层 |
| 用户态服务层 | Daemons | 15 个 `*_d` 服务（见附录 A） | 运行时守护进程服务 |
| 统一错误码体系 | ErrorCodeSystem | `AIRY_E*` | — |
| 形态面 | Facade | 随所属服务进程 | aspect、面化、功能面、形态层 |
| 反馈闭环 | Feedback Loop | — | — |
| 遗忘机制 | Forgetting Engine | `airy_forgetting_*` | — |
| 系统协议网关层 | Gateway | `gateway_d` | API 网关（不加限定词时）、协议网关 |
| 运行时数据存储层 | HeapStore | `airy_heapstore_*` | 数据分区存储、堆式运行时数据存储 |
| 进程间通信 | IPC | `airy_ipc_*` | — |
| 多智能体协作框架 | MAC | `mac_*` | Multi-Agent System |
| 安全宏体系 | Memory Safety Macro System | `AIRY_MALLOC` 等 | — |
| 记忆交换算法 | MemorySwap | `airy_memory_swap_*` | — |
| 记忆卷载 | MemoryRovol | `airy_layer*_*` | 记忆漩涡引擎 |
| 微核心运行时（历史概念名） | MicroCoreRT（CoreKern 历史概念名） | `airy_core_*`（与 CoreKern 共享） | 微内核、Microkernel |
| 协议适配层 | Protocols | — | — |
| 沙箱 | Sandbox | `airy_sys_sandbox_*` | — |
| 安全内生设计 | Security by Design | — | — |
| 服务隔离 | Service Isolation | — | — |
| 技能 | Skill | `airy_sys_skill_*` | — |
| 能力格 | Slot | 随宿主模块 | 能力网格、能力槽、capability lattice |
| 任务流引擎 | TaskFlow | `airy_taskflow_*` | — |
| 双思考系统 | GRAD 计划级批判循环 | `grad_*` / `tc3_*`（降级） | Thinkdual（历史简称，已弃用）、认知双思系统、双系统认知模型 |
| 分时推理框架 | TimeSliceInfer | `ts_*` | 时间切片推理 |
| 跟踪标识符 | TraceID | — | — |

---

## 五、MemoryRovol 子系统术语

### L1 原始卷

| 标准中文 | 标准英文 | 系统内代码 |
|----------|----------|-----------|
| 原始卷 | L1 Raw | `airy_layer1_raw_*` |
| 元数据索引 | Metadata DB | `airy_raw_metadata_db_*` |
| 异步存储引擎 | Async Storage Engine | `async_storage_engine` |

### L2 特征层

| 标准中文 | 标准英文 | 系统内代码 |
|----------|----------|-----------|
| 特征层 | L2 Feature | `airy_layer2_feature_*` |
| HNSW 索引 | HNSW Index | `hnsw_index_t` |
| BM25 索引 | BM25 Index | `airy_bm25_index_*` |
| 混合检索 | Hybrid Search | `airy_hybrid_search_*` |
| 嵌入器 | Embedder | `generate_*_embedding` |

### L3 结构层

| 标准中文 | 标准英文 | 系统内代码 |
|----------|----------|-----------|
| 结构层 | L3 Structure | `airy_layer3_structure_*` |
| 知识图谱 | Knowledge Graph | `airy_knowledge_graph_*` |
| 绑定算子 | VSA Binder | `airy_binder_*` |
| 解绑算子 | VSA Unbinder | `airy_unbinder_*` |
| 关系编码器 | Relation Encoder | `airy_relation_encoder_*` |

### L4 模式层

| 标准中文 | 标准英文 | 系统内代码 |
|----------|----------|-----------|
| 模式层 | L4 Pattern | `airy_layer4_pattern_*` |
| 持久同调 | Persistent Homology | `airy_persistence_*` |
| 模式挖掘器 | Pattern Miner | `miner_discover_patterns` |
| 规则生成器 | Rule Generator | `airy_rule_generator_*` |

### 检索系统

| 标准中文 | 标准英文 | 系统内代码 |
|----------|----------|-----------|
| 吸引子网络 | Attractor Network | `airy_attractor_network_*` |
| 检索缓存 | Retrieval Cache | `airy_retrieval_cache_*` |
| 重排序器 | Reranker | `airy_reranker_*` |
| 挂载算子 | Mount Operator | `airy_mr_mount` |

### 遗忘机制

| 标准中文 | 标准英文 | 系统内代码 |
|----------|----------|-----------|
| 遗忘引擎 | Forgetting Engine | `airy_forgetting_*` |
| 遗忘策略 | Forget Strategy | `airy_forget_strategy_t` |
| 遗忘裁剪 | Prune | `airy_forgetting_prune` |
| 记忆归档 | Archive | `archive_memory` |

### 跨层事件

| 标准中文 | 标准英文 | 系统内代码 |
|----------|----------|-----------|
| 跨层事件队列 | Cross-Layer Event Queue | `event_queue_*` |
| 事件类型 | Event Type | `cross_layer_event_type_t` |

---

## 六、命名规范速查

### 函数命名

| 模块 | 格式 | 示例 |
|------|------|------|
| 内核 | `airy_core_[action]` | `airy_init` |
| 系统调用 | `airy_sys_[domain]_[action]` | `airy_sys_task_submit` |
| 认知层 | `airy_[prefix]_[action]` | `airy_tc_context_window_append` |
| 安全穹顶 | `cupolas_[subsystem]_[action]` | `cupolas_permission_check` |
| 用户态服务 | `[service]_[action]` | `llm_d_complete` |
| 认知进化 | `cog_[action]` / `airy_cog_[action]` | `cog_evolution_create` |
| 多智能体 | `mac_[action]` / `airy_mac_[action]` | `mac_framework_create` |

### 结构体命名

| 规范 | 格式 | 示例 |
|------|------|------|
| 公共结构体 | `airy_[name]_t` | `airy_err_t` |
| 子系统结构体 | `[prefix]_[name]_t` | `tc_context_window_t` |
| 配置结构体 | `airy_[name]_config_t` | `airy_cognition_config_t` |

### 枚举命名

| 规范 | 格式 | 示例 |
|------|------|------|
| 状态枚举 | `AIRY_[NAME]_STATE_*` | `AIRY_TASK_STATE_READY` |
| 类型枚举 | `AIRY_[NAME]_TYPE_*` | `AIRY_PROTOCOL_TYPE_MCP` |

### 文件/目录命名

| 规范 | 规则 |
|------|------|
| 用户态服务目录 | `[name]_d`（如 `llm_d/`） |
| 源文件 | 下划线分隔 + `.c`（如 `thinking_chain.c`） |
| 头文件 | 下划线分隔 + `.h`（如 `cupolas.h`） |
| 测试文件 | `test_[module].c`（如 `test_loop.c`） |

---

## 七、附录

### A. Daemon 服务完整列表（15 个，0.1.9 M4 整编稳态）

> 0.1.9 M4（18→15）：`observe_d`/`info_d` 并入 `monit_d`（可观测域），`plugin_d` 并入 `tool_d`（执行域）；旧命名空间经 gateway cap registry 保留转发。

| 服务 | 功能 |
|------|------|
| gateway_d | 系统协议网关层（唯一进程边界：HTTP / WS / SSE / MCP / A2A / OpenAI ↔ JSON-RPC 翻译；零业务逻辑） |
| llm_d | LLM 推理代理（缓存/计费/多 Provider 路由） |
| tool_d | 工具执行（注册/沙箱执行/验证；0.1.9 M4 吸收 plugin 执行域） |
| sched_d | 任务调度服务（DAG 图 + roadmap 蓝图三级路由） |
| market_d | 市场/注册表服务（Agent/Skill 分发安装） |
| monit_d | 可观测域服务（指标/告警/系统信息；0.1.9 M4 吸收 observe/info） |
| channel_d | 数据面应用级通道服务 |
| notify_d | 事件扇出 pub/sub 通知服务 |
| hook_d | Hook 挂点 IPC 适配壳（核心在 atoms/coreloopthree） |
| mem_d | 持久化记忆服务（mem.*，JSONL + 混合检索） |
| agent_d | Agent 执行引擎（本地生命周期 + 执行循环） |
| a2a_d | 跨 Agent（A2A）协议服务 |
| think_d | 认知服务面（双思考 / GRAD） |
| cupolas_d | Cupolas 安全穹顶（PDP：策略裁定/版本/回滚） |
| maths_d | 数学引擎（纯 C 数值 + Python 符号后端） |

### B. 协议适配层完整列表（9 种）

| 类别 | 协议 | 枚举值 |
|------|------|--------|
| 标准协议 | MCP v1 | `PROTO_MCP` |
| 标准协议 | A2A v0.3 | `PROTO_A2A` |
| 标准协议 | AGNTCY ACP | `PROTO_AGNTCY` |
| 集成适配 | OpenAI | `PROTO_OPENAI` |
| 集成适配 | Claude | `PROTO_CLAUDE` |
| 集成适配 | OpenJiuwen | `PROTO_OPENJIUWEN` |
| 集成适配 | OpenClaw | `PROTO_OPENCLAW` |
| 集成适配 | China Eco | `PROTO_CHINA_ECO` |
| 框架适配 | LangChain / AutoGen | — |

### C. 错误码分段表

| 段 | 范围 | 含义 |
|----|------|------|
| 成功 | 0 | `AIRY_EOK` |
| 通用 | -1 ~ -999 | `AIRY_EUNKNOWN` 等 |
| Task | -1001 ~ -1099 | 任务相关错误 |
| Memory | -2001 ~ -2099 | 记忆相关错误 |
| Session | -3001 ~ -3099 | 会话相关错误 |
| Telemetry | -4001 ~ -4099 | 遥测相关错误 |
| Internal | -5001 ~ -5099 | 内部通用错误 |
| Skill | -6001 ~ -6099 | 技能相关错误 |
| Agent | -7001 ~ -7099 | Agent 相关错误 |
| Sandbox | -8001 ~ -8099 | 沙箱相关错误 |
| Security | -9001 ~ -9099 | 安全相关错误 |

---

## 参考文献

[1] 体系并行论 — `00-requirements/01-mcis-cn.md`
[2] 认知层理论 — `00-requirements/02-cognition-design-cn.md`
[3] 记忆层理论 — `00-requirements/03-memory-design-cn.md`
[4] 设计原则 — `00-requirements/04-design-principles-cn.md`
[5] 架构设计原则 — `00-architectural-principles.md`
[6] MemoryRovol 架构文档 — `10-architecture/03-memoryrovol.md`
[7] 微核心架构（MicroCoreRT） — `10-architecture/04-microcorert.md`
[8] 三层认知循环 — `10-architecture/02-coreloopthree.md`
[9] 系统调用层 — `10-architecture/05-syscall.md`
