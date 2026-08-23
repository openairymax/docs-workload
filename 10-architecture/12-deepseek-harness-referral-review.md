# DeepSeek Harness 借鉴复核（Referral Review）

> 状态：生效（v0.1.3，2026-08-23）
> 适用范围：AirymaxRT 用户态工程（`agent-workload/agentrt`）
> 研究对象：`.engineer-reference/用户态/deepseek-harness-master`（DeepSeek Harness，`dsh`，MIT）

## 1. 定位

本文件复核 DeepSeek Harness（DeepSeek AI 开源的 agent harness）中可借鉴融合的技术与思想，
对照 AirymaxRT 现状逐项确认**是否可以真的借鉴**，并给出优先级。研究结论只涉及设计层，
不构成对既有工程实现的改动要求；任何落地改动须另行评审并遵循 `50-engineering-standards`。

## 2. DeepSeek Harness 核心机制

`dsh` 由 Cordis 驱动，采用**一切皆插件**架构：应用是插件树，连 agent 循环、会话存储、工具注册表
都是插件，扩展 = 挂载新插件，注册 = 可逆副作用（卸载逆序回滚）。

四个关键机制：

1. **能力 seam 三角色模型**：Service Definition（接口声明）/ Service Provider（实现）/ Consumer
   （面向模型的工具）。换一个 Provider 即换整个产品行为；一个 context 一个实现、重复注册抛错。
2. **事件域三分**：Session events（持久事实，append 日志，`模型可见 ⟺ 已记录` 不变量）/
   Agent events（活体运行时）/ Capability events（seam 上的策略与适配器）。dispatch mode 公开契约：
   emit / waterfall（next() 委托、短路即决策）/ parallel / serial。
3. **工具执行把关链**：`tools/pre-execute`（allow/deny/ask）→ 单调 guard（只能 deny 不能 allow）→
   审批服务（ask/never + fail-closed + allowed-once）→ `tools/execute` → `tools/post-execute`
   （accept/block/replace）。参数冻结不可改写，结果深度冻结后广播。
4. **沙箱抽象（argv 包装）**：`confine(argv, policy) → ConfinedArgv`，返回 runner+profile+原 argv
   数组，消费方直接 spawn；携带 denialSignatures（本后端拒绝方言）与 runnerFailureRules
   （区分 runner 失败 vs 命令被拒）。策略 per-call 携带，本地（bwrap/Landlock/Seatbelt/ACL）
   与远程（e2b 替换 ctx.fs+ctx.subprocess 实现"可移植执行世界"）同级。

## 3. 对照分析

| Harness 设计 | AirymaxRT 现状 | 差距 |
|---|---|---|
| 工具把关链（pre-execute → guard → 审批） | `tool_d` SafetyGuard bridge（permission/rate-limit/quota/audit）+ 单调 deny + fail-closed | 把关点已具备；缺"参数冻结后不可改写"与"post-execute 结果改写/封锁"两段 |
| 沙箱 argv 包装 + 方言分类 | `tool_d` Landlock `os_sandbox`（allowed paths，EACCES） | 缺"runner 失败 vs 命令被拒"的结构化分类 |
| 事件溯源（模型可见 ⟺ 已记录） | `daemon_hall_write` 事件流（task/chain/result）+ hall_store 落盘 | 事件流已具备；状态文件仍是"真相"而非"投影缓存" |
| 可逆副作用（注册即 disposer） | daemon 优雅停止（TERM→等待→KILL） | 缺每 daemon 内部逆序资源清理的强制约定 |
| 插件树 + 分层 patch | `plugin_d`（discovery/permission/service）+ profile（full/minimal/auto） | 插件机制已具备；缺"配置分层 id-targeted 覆盖" |
| jobs 生产方/运行时契约（first-wins 结算、owner 授权） | work_hall 执行大厅 | 缺 first-wins 终态结算与 owner 授权语义 |
| goal 持久相位/进程内激活分离 | GRAD 决策链（`think_d`） | 思想同构；未明确"相位=事实、激活=可否继续" |
| subagent 具名提供方注册表 | `a2a_d` / `agent_d` | 缺"能力前置校验（fail loud）"与"生命周期归管理器" |
| compaction 上下文压缩（锁事件对 + 配对平衡） | 会话落盘 + 记忆链 | 缺工具结果修剪（无模型摘要的字节预算截断） |
| session-query（SQLite FTS 只读授权工具） | `mem_d` 向量检索 | 缺 SQLite FTS 精确检索 + 只读授权工具面 |

## 4. 复核结论（能否真的借鉴）

### 4.1 可以真实借鉴（与语言无关，C/Rust 均落地）

1. **单调 guard + fail-closed + 审批 ask/never**：`tool_d` 执行链已有同构实现（SafetyGuard），
   可补齐"post-execute 结果改写/封锁"与"审计事件对仅落盘不进模型"。
2. **沙箱 argv 包装 + runner/被拒分类**：C 生态顺理成章——`confine()` 返回包装 argv、
   execvp 前替换；退出码 + stderr 签名区分设施失败与任务失败。
3. **事件溯源落地为"投影缓存"**：hall_store 状态文件降级为投影，真相是事件流，
   崩溃恢复 = 重放。与 0.1.2 单真相源断言同构。
4. **first-wins 结算 + owner 授权**：work_hall 结算一次终态、释放全部 waiter，
   防重复通知（reported 标志）。
5. **compaction 骨架**：先做"工具结果按字节预算修剪（保留事件数据、仅改 content、
   记录被遮蔽节点）"，再演进 LLM 摘要。
6. **subagent 能力前置校验**：start 前对照 capabilities 检查，缺失即类型化拒绝，
   "fail loud, no silent degradation"；提供方只参与初始 spec，生命周期归管理器。
7. **配置分层 id-targeted patch**：C 用 JSON/TOML 配置链 + 显式 id 覆盖，避免深合并漂移。

### 4.2 不能直接借鉴（语言/架构差异）

1. **Cordis 单进程共享 ctx + 进程内同步事件派发**：agentrt 是 16 socket daemon 多进程，
   事件必须过 IPC 序列化；waterfall next() 延续传递需改写为固定三段策略链 + 单一权威取消通道。
2. **TS declaration merging 类型级扩展**（SessionEventMap 等 6 张 Map）：编译期类型级插件扩展
   C/Rust 无法复刻，替代为运行时注册表 + 显式校验。
3. **JS 动态能力**（HMR 热重载、`!!js` 配置表达式、node-pty 原生胶水）：C 无等效，
   热更新只能到"配置层重组合"为止。
4. **Code Mode / run_code**（vm 执行模型程序、结构化克隆、绑定注入）：需嵌入 wasm 运行时，
   递归子调用重新进入完整受守卫流水线的成本极高，暂不做。
5. **委派外部产品 SDK**（codex/claude-code 后端锁定官方 JS SDK）：需在 C 侧重写协议层，
   验证成本高；更现实的是 ACP 风格自有协议委派。

### 4.3 优先级

- **P0（与既有方向直接对齐）**：工具结果修剪 compaction、hall_store 投影缓存化、
  first-wins 结算、沙箱 runner/被拒分类。
- **P1（低成本高收益）**：post-execute 结果改写/封锁、subagent 能力前置校验、
  配置分层 id-targeted patch。
- **P2（需改造，待架构评审）**：IPC 事件 schema 化（接 `syscall.xml` codegen 管道）、
  事件域三分 + dispatch mode 契约落地、作用域过滤派发。

## 5. 与基石底座契约的关系

本复核不改变 `11-foundation-base-contract.md` 的基石界定：`commons`/`atoms`/`cupolas`/`gateway`
四模块契约稳定、实现可演进；服务层可大规模拔插。可借鉴点大多落在服务层
（`tool_d`/`work_hall`/`plugin_d`/`mem_d`）或四模块内部实现演进，不触碰公开契约，
与基石底座的"不可动摇"语义不冲突。

## 6. 后续

P0 项可立项为独立小任务逐步落地（每项遵循"边开发边测试"），P2 项须先产出设计文档评审。
本文件不承诺具体时间表。
