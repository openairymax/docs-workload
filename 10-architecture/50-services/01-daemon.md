# Airymax Daemon 模块系统架构与使用指南
> **文档定位**：Airymax Daemon 模块系统架构与使用指南\
> **最后更新**：2026-09-02

---

## 模块概述

Airymax Daemon 模块是用户空间用户态服务集合，负责提供 MicroCoreRT 微核心架构中的高级服务功能。每个用户态服务作为独立进程运行，通过 Unix Socket 或 TCP 与其他组件通信。

---

## 服务清单

> **注**: 本文档 V7.0 原列 6 个核心服务。经源码审计确认实际存在 **12 个独立服务进程**（TERMINOLOGY.md v3.0 裁决 #4，P4.8.2 补遗新增 hook_d / plugin_d）。0.1.9 M4 整编（18→15）后稳态为 **15 个独立服务进程**：observe_d/info_d 并入 monit_d（可观测域）、plugin_d 并入 tool_d（执行域），新增 maths_d；完整权威清单见 [daemons 仓](../../../agentrt/daemons/README.md)。以下为 0.1.9 稳态清单：

| 服务 | 端口 (TCP) | Unix Socket | 功能 |
|------|-----------|-------------|------|
| **gateway_d** | HTTP:8080 | $AIRY_HOME/run/gateway.sock | 统一入口网关，HTTP/WebSocket/Stdio → JSON-RPC 转换 |
| **llm_d** | — | $AIRY_HOME/run/llm.sock | 大语言模型推理服务，支持 OpenAI/Anthropic/Google/DeepSeek/本地模型 |
| **think_d** | — | $AIRY_HOME/run/think.sock | 双思考（Dual Think）服务：t2 慢思考 + t1-f 快思考 + t1-p 领域思考，GCCP 与 GRAD 裁决 |
| **agent_d** | — | $AIRY_HOME/run/agent.sock | Agent 执行体调度：spawn/invoke/reap，Python/Rust 双语言 runner |
| **tool_d** | — | $AIRY_HOME/run/tool.sock | 工具注册、发现、执行管理，沙箱执行、超时控制、权限验证（ACL 最小权限）；（0.1.9 M4 吸收 plugin 执行域：dlopen 插件加载/状态机/权限校验，plugin_* 方法注册于 tool 命名空间） |
| **market_d** | — | $AIRY_HOME/run/market.sock | Agent/Skill 应用市场，注册、搜索、安装、版本管理 |
| **sched_d** | — | $AIRY_HOME/run/sched.sock | 智能任务调度与负载均衡，轮询、加权、优先级队列、ML 调度 |
| **monit_d** | HTTP:9090 | $AIRY_HOME/run/monit.sock | 可观测域服务（0.1.9 M4 吸收 observe/info）：Prometheus /metrics、指标采集、系统信息查询、告警（OpenTelemetry 兼容） |
| **channel_d** | — | $AIRY_HOME/run/channel.sock | 通道服务，跨组件通信通道管理 |
| **notify_d** | — | $AIRY_HOME/run/notify.sock | 通知服务，事件通知与消息推送 |
| **cupolas_d** | — | $AIRY_HOME/run/cupolas.sock | 安全穹顶服务（PDP：策略裁定/版本/回滚；LLM/工具/信息安全隔离与护栏） |
| **mem_d** | — | $AIRY_HOME/run/mem.sock | 记忆服务：记录 CRUD + 向量检索（mem.jsonl 持久化） |
| **a2a_d** | — | $AIRY_HOME/run/a2a.sock | Agent-to-Agent 协作协议服务 |
| **hook_d** | — | $AIRY_HOME/run/hook.sock | Hook 挂点 IPC 适配壳（M3 拆库后仅链 `airy_coreloop_hooks`，不再链认知引擎）：hook.* 方法面转发至 atoms/coreloopthree/src/hook/ 的拦截机制；8 种 Hook 类型、优先级与聚合决策实现均在核心库 |
| **maths_d** | — | $AIRY_HOME/run/maths.sock | 数学引擎：纯 C 递归下降数值求值 + 可选 Python 符号后端（solve/求导/积分/矩阵等） |

> **注**：Unix socket 路径统一为 `$AIRY_HOME/run/<ns>.sock`（`$AIRY_HOME` 解析见下节"运行时根目录布局"）。

---

## 运行时根目录布局（AIRY_HOME）

`airymaxrt` 的所有模块（daemon 群、gateway、CLI、TUI、heapstore、memoryrovol）运行时产生的数据**全部集中于运行时根目录** `$AIRY_HOME`（默认 `~/.airymaxrt`，可由环境变量 `AIRY_HOME` 或安装时 `config/install.env` 固化）。路径体系由 `agentrt/commons/platform/platform_paths.c`（`airy_paths_init()`）统一解析与创建，各模块不得自行引入新的运行时目录。

```
$AIRY_HOME/
├── bin/        # 可执行文件：15 个 *_d daemon、airy_cli、agentrt-tui、airymaxrt
├── lib/        # 静态库与运行模块（agentrt/airymax_agents/markets/openlab/cmake）
├── include/    # 安装头文件（agentrt/agentos/airymax/cupolas）
├── share/      # 文档与许可证
├── scripts/    # 运维脚本（install.sh 等）
├── config/     # 配置：model.yaml、secrets.env、install.env、permission_rules.yaml、agentrt.yaml
├── run/        # 运行时易失数据：Unix socket ×15 + pid 文件（可安全删除，重启重建）
├── logs/       # 全部日志：<ns>_d.log、agent_<id>.log、airy_cli.log、airymaxrt.log、agentrt-tui.log
├── data/       # 持久化数据（唯一真相源）：
│   ├── agentrt/
│   │   ├── memory/        # 记忆记录 mem.jsonl（mem_d）
│   │   ├── hall/          # 任务大厅事件流 <tenant>/<task>/<cat>/events.json
│   │   ├── state/         # 任务看板状态 work_hall_state.json（work_hall 写入 / gateway hall.board 读取）
│   │   ├── heapstore/     # 堆式运行时数据持久化根（heapstore 内核/服务/注册/追踪/日志）
│   │   ├── roadmap/       # 蓝图调度 L2 语义缓存 l2_semantic_cache.json
│   │   ├── cli/           # CLI/TUI 命令历史
│   │   └── workspaces/    # 双思考/任务隔离工作区快照（workspace.c）
│   └── memoryrovol/       # memoryrovol 记忆产品数据（raw/metadata.db）
├── tmp/        # 临时文件（scratch，重启可清理）
└── cache/      # 缓存（可重建）
```

设计原则：

1. **run/ 仅存易失数据**——socket 与 pid 文件；任何持久化内容（日志、记忆、状态、缓存）不得落入 run/。
2. **data/agentrt/ 是全模块持久化唯一真相源**——heapstore（`data/agentrt/heapstore`）、记忆（`data/agentrt/memory`）、任务大厅（`data/agentrt/hall` + `data/agentrt/state`）、蓝图缓存（`data/agentrt/roadmap`）、工作区（`data/agentrt/workspaces`）、CLI 历史（`data/agentrt/cli`）全部收敛于此。
3. **禁止硬编码 `/tmp/agentrt` 或 TMPDIR 兜底**——旧实现中 CLI 历史、agent 日志、mem.jsonl、heapstore 日志曾回落 `/tmp`，已全部收敛到 `$AIRY_HOME`（2026-08-19）。
4. **同一路径只存在一个真相源**——work_hall_state.json 由 `work_hall_persist.c` 写入 `data/agentrt/state/`，gateway 的 `hall.board` 从同一路径读取；heapstore 日志随 `AIRY_HEAPSTORE_ROOT` 收敛于 `data/agentrt/heapstore/logs`。

---

## 公共库组件

位于 `common/` 目录，供所有服务共享：

| 组件文件 | 功能 | 使用率 |
|---------|------|--------|
| jsonrpc_helpers.h/c | JSON-RPC 2.0 响应构建 | 100% |
| method_dispatcher.h/c | 方法路由分发器 | 67% (8/12) |
| param_validator.h/c | 参数验证工具集 | 67% (8/12) |
| log_sanitizer.h/c | 日志安全脱敏 | 按需 |
| svc_common.h | 公共类型和宏定义 | 100% |
| svc_logger.h/c | 统一日志接口 | 100% |
| platform.h | 跨平台抽象层 | 100% |

> **注（历史快照，P4.8.2）**: 早期 hook_d / plugin_d 仅完成 IPC Bus 通道引导（`daemon_bootstrap_ipc_start`），未注册具名 JSON-RPC 方法处理器，故公共库使用率按当时 12 daemon 口径计为 8/12。0.1.9 M3/M4 后 hook_d 已注册 hook.* 方法面（gateway cap registry 白名单为凭），plugin.* 方法面并入 tool_d 以 `plugin_*` 注册；比率栏为历史口径，不再反映 15 daemon 稳态。

---

## 架构设计模式

### 1. Method Dispatcher Pattern（方法分发器模式）
- 替代 if-else 链式路由
- 降低圈复杂度从平均 14 → 4.2
- 支持运行时动态注册

### 2. Wrapper/Adapter Pattern（适配器模式）
- 将原有 handle_* 函数适配为统一 method_fn 签名
- 保持向后兼容性

### 3. Macro-Based Response（宏响应模式）
- JSONRPC_SEND_ERROR / JSONRPC_SEND_SUCCESS
- 消除重复的 build→send→free 三行组合

---

## 代码质量指标 (V7)

| 指标 | 当前值 | 目标 | 状态 |
|------|--------|------|------|
| 代码重复率 | < 1% | < 5% | ✅ |
| 平均圈复杂度 | 4.2 | < 5 | ✅ |
| 公共库集成率 | 96% | > 90% | ✅ |
| Doxygen 覆盖率 | 95% | - | ✅ |
| 静态分析 | 0 Critical, 0 Warning | 0 | ✅ |

---

## 编译与部署

```bash
# 构建所有服务
cd agentrt/daemon
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)

# 单独构建某个服务
make llm_d
make tool_d

# 安装到系统路径
sudo make install

# 启动服务（示例）
./llm_d --config /etc/agentrt/llm.conf
./tool_d -p 8081
```

---

## 测试

```bash
# 运行单元测试
ctest --output-on-failure

# 手动测试 JSON-RPC 接口
echo '{"jsonrpc":"2.0","method":"health_check","id":1}' \
  | socat - UNIX-CONNECT:/var/run/agentrt/llm.sock
```

---

## 维护指南

1. **添加新服务**: 复制现有服务模板，实现 handle_* 函数
2. **添加新方法**: 在 register_rpc_methods() 中调用 method_dispatcher_register()
3. **修改公共库**: 确保向后兼容，更新此文档
4. **性能优化**: 使用 param_validator 替代手动 cJSON 解析

---

## 版本历史

| 版本 | 日期 | 变更说明 |
|------|------|---------|
| V9.0 | 2026-09-02 | 0.1.9 M4 整编（18→15）：observe_d/info_d 并入 monit_d（可观测域单点）、plugin_d 并入 tool_d（执行域单点，plugin_* 方法随迁）；新增 maths_d；hook_d 按 M3 拆库表述为薄壳（仅链 airy_coreloop_hooks）；socket/bin 计数同步 15 |
| V8.0 | 2026-07-04 | P4.8.2 补遗：daemon 清单从 10 个修正为 12 个，新增 hook_d（全局 Hook 生命周期管理，8 种 Hook 类型）与 plugin_d（动态插件加载/卸载，4 种插件类型）的完整架构说明；公共库使用率同步更新为 8/12 |
| V7.0 | 2026-04-06 | 生产级优化：统一响应宏、参数验证集成、代码风格标准化 |
| V6.0 | 2026-04-05 | V6 全面检查通过 (S+/96.5分) |
| V5.0 | 2026-04-05 | param_validator + log_sanitizer 实现 |
| V4.0 | 2026-04-05 | method_dispatcher 100% 集成 |
| V3.0 | 2026-04-05 | jsonrpc_helpers 全面迁移 |
| V2.0 | 2026-04-04 | 初始重构版本 |
| V1.0 | 2026-04-03 | 原始版本 |

---

© 2025-2026 SPHARX Ltd. All Rights Reserved.