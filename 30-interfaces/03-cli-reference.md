Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# Airymax CLI 命令参考手册

> **文档定位**：AgentRT 交互式产品入口 `airy_cli` 的完整命令面参考\
> **入口**：`airy_cli`（构建目标 `tools/airy_cli`，CMake 选项 `BUILD_CLI`，默认 ON）\
> **版本**：见仓库根 `VERSION` 文件（版本 SSoT）\
> **最后更新**：2026-09-17

---

## 目录

- [1. 概述](#1-概述)
- [2. 启动选项](#2-启动选项)
- [3. 交互命令面](#3-交互命令面)
- [4. 对话与渲染范式](#4-对话与渲染范式)
- [5. 全屏 TUI 渲染层](#5-全屏-tui-渲染层)
- [6. 环境变量](#6-环境变量)
- [7. 退出码](#7-退出码)

---

## 1. 概述

`airy_cli` 是 AgentRT 的交互式产品入口。在 AgentRT 的分层中：

**TUI 渲染，CLI 组织，gateway 翻译，daemon 干活，内核机制只被 daemon 服务面访问。**

由此确定 `airy_cli` 的职责边界：

- **组织**：会话装配、命令分发、模式决策（交互 / 单轮 / 全屏 TUI）、审批决议回传；
- **不持有机制**：CLI 进程内不持有工作大厅、认知引擎或调度器；任务规划与执行全量经 gateway 派发至 daemon 服务面；
- **不直接触达内核**：所有内核机制仅由 daemon 服务面访问，CLI 不越过 gateway。

### 基本用法

```bash
airy_cli [选项] [PROMPT]
```

- 直接运行 `airy_cli`（不带参数）进入交互对话模式；
- 带 `-p` / `--print` 进入单轮模式（无界面，执行一条指令后退出）；
- 带 `--tui` 进入全屏 TUI 渲染层。

### 交互流程

```
用户自然语言大任务指令
  → 推理语言标准化（gateway → think_d lang_process，语言约束注入）
  → 蓝图三级路由判定（gateway → sched_d sched.plan）
  → 认知规划（gateway → think_d think.process）
  → 提交（plan → gateway → sched_d，唯一执行通路）
  → 任务看板轮询 / 等待（sched_d）
  → 结果渲染与执行结果回灌（sched.absorb）
```

### 降级行为

| 依赖 | 不可用时的行为 |
|------|---------------|
| gateway（think / sched 等服务面入口） | 任务规划 / 提交 / 查询**显式报错**并给出可执行提示（"网关不在线（host:port），请运行 airymaxrt 启动服务"）；不伪造数据、无本地引擎降级 |
| `think.lang_process` | 静默降级：语言约束缺失不阻塞对话主流程 |
| `sched_d` | 任务提交 / 看板查询显式报错（本地工作大厅降级已退役） |

### 机制 / 策略分离

CLI 是产品层（交互策略），agentrt 是机制层。同一套机制面可被多个前端（CLI、TUI、桌面端、多语言 SDK）复用，策略差异不写入机制层。

---

## 2. 启动选项

| 选项 | 说明 |
|:-----|:-----|
| `-p`, `--print` `[PROMPT]` | 服务器单轮模式：执行一条指令后退出。无 banner、无提示符；省略 `PROMPT` 时从 stdin 读取 |
| `--json` | 结构化 JSON 输出（与 `-p` 组合使用） |
| `--tui` | 全屏 TUI 渲染层（启动 `agentrt-tui` 子进程，退出码回传） |
| `--events ndjson` | 事件流出口：stdout 只输出 NDJSON 帧，人类可读输出改道 stderr（可与 `-p` 同用） |
| `--quiet` | 抑制非必要的人类可读提示，仅保留结果与错误 |
| `--continue`, `--resume` | 恢复上次会话上下文（读 `mem_d` 最近记忆装配视图） |
| `-h`, `--help` | 显示帮助 |

### 约束

- `--tui` 与 `-p` **互斥**（全屏渲染层 vs 无界面单轮）；
- `--events ndjson` 与 `--json`、`--tui` **互斥**：事件流本身就是结构化输出，无需再叠加；
- `-p` 只接受一个 `PROMPT`，多余的位置参数报错；
- 非选项参数**仅**可用于 `-p` 模式；
- 选项与 `PROMPT` 顺序任意（`-p --json "prompt"`、`--json -p "prompt"`、`-p "prompt" --json` 均合法）；
- 未知选项 / 未知参数报错并打印用法，不再继续启动。

### 示例

```bash
# 交互模式
airy_cli

# 单轮模式
airy_cli -p "为项目实现登录模块，包含前端页面、后端接口与单元测试"

# 单轮 + 结构化输出（供脚本消费）
airy_cli --json -p "总结当前调度队列状态"

# 从管道读取指令
echo "检查最近的失败任务" | airy_cli -p

# 恢复上次会话上下文
airy_cli --continue

# 全屏 TUI
airy_cli --tui

# 事件流出口（供 TUI / 自动化消费）
airy_cli --events ndjson -p "检查最近的失败任务"
```

### 事件流出口（`--events ndjson`）

stdout 只承载 NDJSON 帧，一行一帧；人类可读输出（banner、提示符、进度）一律改道
stderr，因此 `airy_cli --events ndjson -p "..." | jq` 不会被人读文本污染。

帧信封固定为：

```json
{"schema":1,"seq":1,"ts":1763412345678,"type":"text_delta","payload":{...}}
```

- `payload` 原样承载服务端 run-stream 事件对象，CLI 不新造语义、只补帧头；
- `seq` 跨轮单调，进程内从 1 起算，重连续传以它为锚点；
- CLI 自有的控制帧只有四类：`snapshot`（任务态 + 最近 64 帧摘要）、`notice`
  （输入帧被拒等本地提示）、`heartbeat`（15 s 空闲心跳）、`control_request`
  （高风险管理动作待裁决）；
- 每轮**恰好一个**终态帧 `run_end`；流异常中断时由 CLI 补齐 `error` + `run_end`
  （`status=failed`），不允许无终态的悬挂流。

**握手续传**：向 stdin 写入 `{"type":"hello","last_seq":N}`，CLI 先回一帧
`snapshot`，再补发 `N < seq <= 当前` 的环形缓冲帧，不重复、不跳号。缓冲保留最近
64 帧（单帧摘要上限 64 KiB），更早的帧不再可续，由 `snapshot` 承载当前状态。

**反向控制**：高风险动作（`rm -rf`、`mkfs`、`dd if=`、`sudo`、`shutdown` 等）在提交前
发 `control_request`，等待 stdin 的 `control_response`（`{"allow":true|false}`）；
120 s 无响应或显式拒绝即按拒绝处理并回 `notice`，fail-closed。

**输入帧**：stdin 支持 `input`（`kind=prompt|paste|key|confirm|cancel`）。stdin 为
管道时持续接受 prompt 帧直到 EOF（多轮会话）；stdin 为终端时单回合结束即退出。
坏 JSON 与未知 `type` 只回 `notice`，不断流。

**背压与断线**：stdout 非阻塞；增量帧超过 800 ms 写预算即丢弃并计数（`dropped`
写入后续帧头），终态帧给 30 s 预算；对端关闭（EPIPE）后停止取数并干净退出；
单帧超 1 MiB 截断为 `truncated:true` 摘要并保留 `run_end` 的 `status`/`code`。

---

## 3. 交互命令面

交互模式下输入 `/help` 可列出全部命令。命令分为四类：会话控制、系统状态、资源查询、安全与权限。

### 3.1 会话控制

| 命令 | 说明 |
|:-----|:-----|
| `/help` | 显示所有命令 |
| `/clear` | 清屏并清空对话上下文 |
| `/quit` | 退出 agentrt |
| `/tui` | 切换到全屏 TUI 渲染层（退出后返回行式对话） |
| `/sanitize <input>` | 输入净化 |

### 3.2 系统状态

| 命令 | 说明 |
|:-----|:-----|
| `/status` | 查看调度器任务状态 |
| `/chain [task_id]` | 决策链可视化（默认列出最近任务） |
| `/hall` | 事件流：`/hall`（统计）/ `/hall audit`（审计完整性）/ `/hall replay [n]`（全局回放） |
| `/orch <task>` | 流程编排：七阶段管线（分解 → 规划 → 生成 → 批判 → 验证 → 审计 → 对齐） |
| `/daemons` | 查看全部 daemon 在线状态 |
| `/daemon start\|stop\|restart\|status [ns...]` | 管理 daemon（默认全部） |
| `/rpc <ns>.<method> [json]` | 直接调用 daemon 方法（`ns` 或 `ns_d` 均可） |
| `/stats [ns]` | 查看 daemon 统计 |
| `/metrics` | 查询观测指标 |
| `/alerts` | 查看监控告警 |
| `/tasks` | 调度状态与检查点 |
| `/info` | 系统信息 |

### 3.3 资源查询

| 命令 | 说明 |
|:-----|:-----|
| `/agents` | 列出已注册智能体 |
| `/tools` | 列出可用工具 |
| `/hooks` | 列出事件钩子 |
| `/plugins` | 列出插件 |
| `/channels` | 列出消息通道 |
| `/market` | 搜索市场（`/market skill` 搜技能） |
| `/models` | 列出 LLM 模型 |
| `/mem` | 记忆链：`/mem`（最近记忆）/ `/mem <query>`（检索）/ `/mem get <id>`（详情） |
| `/a2a` | 发现 A2A 智能体 |

### 3.4 安全与权限

| 命令 | 说明 |
|:-----|:-----|
| `/apikey` | 配置模型 API Key：`/apikey list` / `/apikey set <N> <key>`（`N` = `model.yaml` 行号） |
| `/notify <topic> <msg>` | 发布通知 |
| `/vault list` | 凭据保险库 |
| `/perm <agent> <action> <resource>` | 权限裁决 |
| `/security` | 安全状态（网络规则统计） |
| `/pending` | 待审批工具调用（只读视图） |
| `/approve <request_id> allow\|always\|deny` | 回传审批决议 |

### 3.5 服务面命名空间

`/rpc`、`/daemon`、`/stats` 的 `ns` 取值为 daemon 服务名：

```
tool_d  llm_d  gateway_d  agent_d  mem_d  monit_d  market_d  hook_d
a2a_d   channel_d  cupolas_d  maths_d  notify_d  sched_d  think_d
```

### 3.6 未知命令

输入未注册的命令时，CLI 打印提示并指向 `/help`，不中断会话：

```
  未知命令 /xxx，输入 /help 查看可用命令。
```

---

## 4. 对话与渲染范式

交互界面遵循终端对话范式，同时保留 Airymax 自身的角色体系与 Linux 工具哲学（流式、无 curses、SSH / 管道 / 日志输出一致）。

### 4.1 四角色会话结构

每行以 `[角色]` 前缀标识，颜色区分：

| 角色 | 颜色 | 含义 |
|------|------|------|
| `[For Thee]` | 青 | 用户（操作者）输入，`›` 前缀 |
| `[Super Agent]` | 绿 | agentrt 本体：最终答复与决策 |
| `[Dual Think]` | 黄 | 双思考系统轨迹：GCCP / 蓝图路由；按思考链细分 `[Dual Slow Think]`(t2) / `[Dual Fast Think]`(t1-f) / `[Dual Prof Think]`(t1-p) |
| `[Sub xxx Agent]` | 品红 | 子代理与执行体：`think_d` / `sched_d` / `lang` 等服务面，`◇` 前缀 |

### 4.2 渲染约定

- 全部内容左对齐于共享 gutter（2 空格），不居中、不对齐表格列宽；
- 小图示编码状态：`›` 用户 · `•` 事件 · `✓` 成功 · `✗` 失败 · `◇` 运行 / 计划 · `□` 待办 · `✔` 完成 · `⚠` 警告 · `■` 错误；
- markdown 轻量渲染：标题、列表、GFM 任务复选框（`- [x]` → `✔` / `- [ ]` → `□`）、引用、代码块、`**粗体**` / `*强调*` / `` `行内码` ``；管道表格降级为对齐键值行；
- 单行状态指示器（spinner）：`⠋ 标题 (耗时)` 原地刷新；stdout 非 TTY（管道 / 日志 / SSH 无终端）时降级为静态行 `• 标题`，日志保持可读；
- 回合分隔线：每个回合结束打印 `── Worked for Ns · 指标 ──`；
- 任务看板行：`[tag] ◇ id state [████░░] 60%`，状态图标随 state 变化（completed → `✓` 绿 / failed → `✗` 红 / running·pending·active·queued → `◇` 黄）。

### 4.3 执行编排展示

规划阶段（思考 / 认知 / DAG 适配）以子代理报告呈现；提交与看板轮询只在新状态 / 进度变化时打印一行，避免固定间隔刷屏；最终结果由 Super Agent 以 markdown 呈现。

### 4.4 色彩

色彩按主题解析：终端为深色主题时使用深色配色，浅色主题时切换为浅色配色。探测依据 `COLORFGBG` 等环境信息；无法探测或非 TTY 时以深色兜底。可用 `AIRY_CLI_THEME` 显式指定。

---

## 5. 全屏 TUI 渲染层

TUI 是 CLI 的**增强包**，是 CLI 的渲染层，不构成第二条命令面：

- 入口：`airy_cli --tui`，或交互模式下输入 `/tui`（退出后返回行式对话）；
- 实现形态：CLI 父进程持有模式决策、gateway 客户端、审批决议与会话装配；TUI 子进程（`agentrt-tui`）持有终端；两者以 JSON Lines 事件流通信，退出码回传；
- 该边界位于「TUI 是 CLI 的渲染层」这一同层内部，不构成跨层调用；
- 命令面与交互模式完全一致（同一份命令注册表）；
- 反馈时序：请求受理后首个 busy 帧（50ms 节拍）即显示「已受理 · N.Ns」，提交零反馈窗口 ≤200ms；流式增量到帧即上屏（不截断、分片拼接与服务端原文逐字符一致）；
- 打字机动画默认**关闭**（增量上屏即最终文本，首字延迟与服务端首字节解耦）；`AIRY_TUI_TYPEWRITER=1|true|on|yes` 显式开启，开启后动画仅作用于流式期间，不门控最终文本落定。

---

## 6. 环境变量

### 6.1 运行环境

| 环境变量 | 默认值 | 说明 |
|:---------|:-------|:-----|
| `AIRY_HOME` | `~/.airymaxrt` | AgentRT 运行根目录（配置、运行时端口、数据目录的基准） |
| `AIRY_GATEWAY_URL` | 空（读 `$AIRY_HOME/run/gateway.port`，回退 `127.0.0.1:8080`） | Gateway 地址，支持 `http://host:port` 与 `host:port` 两种形态。显式设置后不再探测运行时端口 |
| `AIRY_CONFIG_DIR` | `$AIRY_HOME/config` | 配置目录（凭据文件 `secrets.env` 所在目录） |
| `AIRY_AGENT_FILE` | 空 | 指定智能体定义文件 |

> 端口发现：完整启动器在端口漂移后会把实际端口固化到 `$AIRY_HOME/run/gateway.port`；CLI / TUI 与该文件同源读取，避免硬编码端口导致的"网关不在线"。

### 6.2 会话与模型

| 环境变量 | 默认值 | 说明 |
|:---------|:-------|:-----|
| `AIRY_CHAT_HISTORY_ROUNDS` | 内置默认 | 对话历史保留回合数 |
| `AIRY_MODEL_T1F` | 空 | 快思考（t1-f）使用的模型名覆盖 |

### 6.3 终端与渲染

| 环境变量 | 默认值 | 说明 |
|:---------|:-------|:-----|
| `AIRY_CLI_THEME` | `auto` | 主题：`auto` / `dark` / `light` |
| `AIRY_TUI_TYPEWRITER` | 空（关闭） | TUI 打字机动画开关：`1`/`true`/`on`/`yes` 开启（纯观感，默认关闭以获得最低首字延迟） |
| `NO_COLOR` | 空 | 设置后禁用色彩（遵循 NO_COLOR 约定） |
| `FORCE_COLOR` | 空 | 设置后强制启用色彩（即使非 TTY） |
| `TERM` | 由终端设置 | 终端类型；影响色彩与能力判定 |
| `COLORTERM` | 由终端设置 | 真彩色能力判定 |
| `COLUMNS` / `LINES` | 由终端设置 | 终端尺寸覆盖 |
| `COLORFGBG` | 由终端设置 | 主题探测依据 |

### 6.4 输入法

| 环境变量 | 默认值 | 说明 |
|:---------|:-------|:-----|
| `AIRY_IME_DICT` | 内置词典 | 输入法词库路径 |
| `AIRY_IME_KEY` | 内置默认键位 | 输入法激活 / 切换键位 |

### 6.5 服务自愈

| 环境变量 | 默认值 | 说明 |
|:---------|:-------|:-----|
| `AIRY_SELF_HEAL_MAX_RESTARTS` | 内置默认 | 服务异常自动重启的最大次数 |
| `AIRY_SELF_HEAL_BACKOFF_MS` | 内置默认 | 自动重启退避间隔（毫秒） |
| `AIRY_SELF_HEAL_POLL_MS` | 内置默认 | 健康轮询间隔（毫秒） |

### 示例

```bash
# 连接到远程 Gateway
export AIRY_GATEWAY_URL="http://agentrt.example.com:8080"

# 自定义运行根目录
export AIRY_HOME="/data/agentrt"

# 固定浅色主题
export AIRY_CLI_THEME="light"
```

---

## 7. 退出码

| 退出码 | 含义 |
|:-------|:-----|
| `0` | 正常退出（含用户主动 `/quit`；事件流模式下 `completed`/`paused`/`unverified`） |
| `1` | 启动参数错误、依赖不可用或运行期失败（错误信息已输出到 stdout / stderr）；事件流模式下其余终态（含缺失 `status`） |
| `2` | 用法错误（事件流模式下 `--events` 缺参、取值非 `ndjson`、与 `--json`/`--tui` 互斥冲突） |
| `130` | 事件流模式下终态为 `cancelled`（与 Ctrl-C 语义一致） |

`--tui` 模式下，TUI 子进程的退出码回传给 CLI 父进程，再由父进程作为自身退出码返回。

---

Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.
