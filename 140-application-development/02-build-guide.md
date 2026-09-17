# Airymax 构建规范文档
> **文档定位**：Airymax 构建规范文档\
> **最后更新**：2026-06-09\
> **上级文档**：[AirymaxAgentRT 文档中心](README.md)

---

## 📋 目录

- [核心原则](#核心原则)
- [目录结构](#目录结构)
- [构建方式](#构建方式)
- [清理规则](#清理规则)
- [常见问题](#常见问题)

---

## 核心原则

### 🎯 源码和产物分离

**Airymax严格遵循"源码和产物分离"原则：**

1. ✅ **源码目录 (`agentrt/`)** - 仅包含源代码、配置文件和脚本
2. ✅ **构建目录 (`agentrt-build/`)** - 所有构建产物统一输出到此目录
3. ✅ **禁止在源码目录内进行任何构建操作**

### ❌ 禁止行为

```bash
# ❌ 错误：在源码目录内运行cmake
cd Airymax
cmake .                     # 禁止！会产生build/目录
cmake -B build              # 禁止！
mkdir build && cd build     # 禁止！
```

### ✅ 正确行为

```bash
# ✅ 正确：使用外部构建目录
cd agentrt-build            # 切换到构建目录
cmake ../Airymax            # 指向源码目录
make -j$(nproc)             # 编译
```

---

## 目录结构

```
airymaxhub/                     ← 源码区
├── agent-workload/             ← 用户态管理仓群
│   ├── agentrt/                ← agentrt 管理仓（纯源码，禁止构建）
│   │   ├── atoms/              # 微核心系统层
│   │   │   └── corekern/       # 微核心
│   │   ├── commons/            # 统一基础库
│   │   ├── daemons/            # 用户态服务层
│   │   ├── gateway/            # 系统协议网关层
│   │   ├── heapstore/          # 运行时数据存储层
│   │   ├── protocols/          # 协议适配
│   │   ├── tools/airy_cli/     # 交互式产品入口
│   │   ├── scripts/            # install.sh · install.ps1 · verify_release_gates.sh
│   │   ├── tests/              # 单元与集成测试（含 e2e/）
│   │   ├── CMakeLists.txt      # 构建入口
│   │   └── VERSION             # 版本 SSoT
│   ├── sdk/                    # 开发者 SDK（console / tui / sdk-*）
│   ├── ecosystem/              # 生态仓（prompts / manager 等）
│   └── products/               # 产品层
│
└── docs/                       ← 独立文档目录（独立仓库）

<源码区外>/agentrt-build/        ← 唯一构建输出目录（不纳入版本控制）
├── CMakeCache.txt              # CMake 缓存
├── CMakeFiles/                 # 构建临时文件
├── Makefile                    # 自动生成的 Makefile
├── bin/                        # 可执行文件
└── lib/                        # 库文件
```

---

## 构建方式

### 方式1: 首次构建（推荐）

```bash
# 设置项目根目录变量（根据实际路径修改）
export AIRY_ROOT="$(pwd)"        # 假设当前在 Airymax 目录
export BUILD_DIR="../agentrt-build"  # 或使用绝对路径

# 1. 创建构建目录（如不存在）
mkdir -p ${BUILD_DIR}

# 2. 进入构建目录
cd ${BUILD_DIR}

# 3. 配置CMake
cmake ${AIRY_ROOT} \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/usr/local \
    -DBUILD_TESTING=ON \
    -DAIRY_ENABLE_EXAMPLES=ON

# 4. 编译
make -j$(nproc)

# 5. 运行测试
ctest --output-on-failure -j$(nproc)

# 6. 生成发行包
make package
```

**或者使用相对路径的简化版本：**

```bash
# 从 OpenAirymax 目录执行
mkdir -p agentrt-build && cd agentrt-build
cmake ../Airymax -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
ctest --output-on-failure -j$(nproc)
```

### 方式2: 增量编译

```bash
# 直接进入已有构建目录
cd agentrt-build

# 重新编译（仅编译变更部分）
make -j$(nproc)
```

### 方式3: 清理重建

```bash
# 完全清理构建目录（从 OpenAirymax 目录执行）
rm -rf agentrt-build
mkdir agentrt-build && cd agentrt-build

# 重新配置和编译
cmake ../Airymax -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

### 方式4: Debug模式

```bash
cd agentrt-build
cmake ../Airymax \
    -DCMAKE_BUILD_TYPE=Debug \
    -DAIRY_SANITIZE=ON \
    -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
make -j$(nproc)
```

---

## 清理规则

### 🗑️ 自动清理脚本

Airymax 提供了自动清理脚本 `scripts/release/cleanup_builds.sh`：

```bash
# 从 Airymax 源码目录执行
./scripts/release/cleanup_builds.sh
```

该脚本会：
- ✅ 清理所有 CMake 构建产物（CMakeCache.txt, CMakeFiles 等）
- ✅ 清理 build/, _build/ 等构建目录
- ✅ 清理 Python 缓存（__pycache__, *.pyc）
- ✅ 清理编译产物（*.so, *.so.*）
- ✅ 保留 agentrt-build/ 目录（外部构建目录）

### 手动清理命令

```bash
# 在Airymax源码目录中执行
cd <path-to-Airymax>

# 查找并显示所有构建产物
find . -type d \( -name "build" -o -name "_build" -o -name "CMakeFiles" \) \
    -not -path "./.git/*" -not -path "*/node_modules/*"

# 删除所有CMake产物
find . -name "CMakeCache.txt" -delete
find . -type d -name "CMakeFiles" -exec rm -rf {} +
find . -name "compile_commands.json" -type l -delete
find . -name "CTestTestfile.cmake" -delete

# 删除Python缓存
find . -type d -name "__pycache__" -exec rm -rf {} +
find . -name "*.pyc" -delete
```

---

## .gitignore 规则

### 关键规则说明

Airymax 的 `.gitignore` 已包含以下关键规则（版本号 9.0.0+）：

```gitignore
# CMake构建目录（所有层级）
build/
_build/
agentrt-build/

# 子目录中的构建产物（关键！）
**/build/
**/_build/
**/CMakeCache.txt
**/CMakeFiles/
**/compile_commands.json

# Python缓存
**/__pycache__/
**/*.pyc

# Rust构建
**/target/

# TypeScript构建
**/node_modules/
**/dist/

# Visual Studio 构建输出（排除 scripts/release/）
[Dd]ebug/
[Rr]elease/
!scripts/release/
```

### 验证规则生效

```bash
# 在Airymax源码目录中执行
cd <path-to-Airymax>

# 检查文件是否被.gitignore排除
git check-ignore -v agentrt/build
git check-ignore -v CMakeCache.txt
git check-ignore -v agentrt/toolkit/rust/target

# 预期输出：显示匹配的规则编号
```

---

## 常见问题

### Q1: 为什么会在源码目录内产生构建产物？

**原因**：
- 直接在 Airymax 目录内运行 `cmake .` 或 `cmake ..`
- IDE（如 CLion）自动在源码目录创建 cmake-build-* 目录
- 测试脚本错误配置构建路径

**解决**：
- 始终使用 `agentrt-build` 目录
- 在 IDE 中配置 "Build directory" 为外部路径
- 修改测试脚本使用正确的构建路径

### Q2: 已有构建产物在源码目录，如何清理？

```bash
# 方法1: 使用清理脚本（推荐）
./scripts/release/cleanup_builds.sh

# 方法2: 手动清理（见上文"手动清理命令"）

# 方法3: 使用 git clean（小心使用！）
cd <path-to-Airymax>
git clean -fdX    # 删除所有 .gitignore 匹配的文件/目录
```

### Q3: 如何防止 IDE 产生构建产物？

**CLion 配置**：
```
File → Settings → Build, Execution, Deployment → CMake
- Build directory: /path/to/agentrt-build
- 取消勾选 "Reload CMake project on editing CMakeLists.txt"
```

**VS Code 配置**：
```json
// .vscode/settings.json
{
    "cmake.buildDirectory": "${workspaceFolder}/../agentrt-build",
    "cmake.configureOnOpen": false
}
```

### Q4: 如何验证源码目录完全干净？

```bash
cd <path-to-Airymax>

# 检查是否有未追踪的构建产物
git status --porcelain | grep -E "build|CMake|\.pyc|target"

# 显示所有构建相关目录
find . -type d \( -name "build" -o -name "_build" -o -name "CMakeFiles" \) \
    -not -path "./.git/*"

# 无输出表示源码目录完全干净 ✅
```

---

## 发行制品与安装

> 本文档描述 AgentRT 的发行口径与安装方式。发行载体与模块策略如下：

### 版本口径

- 全链路版本口径统一为 **`v0.1.5`**：唯一真相源 `agentrt/VERSION`，构建脚本（`tools/scripts/ci/release/*`）、安装器（`agentrt/scripts/install.sh`、`agentrt/scripts/install.ps1`）、C/C++/Rust 侧 `CMakeLists.txt` / `Cargo.toml` 均引用该 SSoT。
- 版本 tag 采用 `v<semver>` 格式（如 `v0.1.5`）。

### 制品命名规范

发行制品统一命名：`agentrt-<v版本>-<os>-<arch>.<后缀>`，例如：

| 平台 | 制品名 |
|------|--------|
| Linux x86_64 | `agentrt-v0.1.6f-linux-x64.tar.gz` |
| Linux x86 (32 位) | `agentrt-v0.1.6f-linux-x86.tar.gz` |
| Linux ARM64 | `agentrt-v0.1.6f-linux-arm64.tar.gz` |
| Linux ARM32 (armhf) | `agentrt-v0.1.6f-linux-arm32.tar.gz` |
| Linux RISC-V | `agentrt-v0.1.6f-linux-riscv64.tar.gz` |
| macOS arm64 | `agentrt-v0.1.6f-macos-arm64.tar.gz` |
| Windows x64 | `agentrt-v0.1.6f-windows-x64.zip` |

- **制品平台命名（0.1.6e 起，32/64 数字形式）**：弃用 i686/armv7l 等
  易误导字样。旧版（≤0.1.6d）的 uname 原始名（linux-x86_64/aarch64/
  armv7l/i686）在 manifest 中以别名键保留（同一 url/sha256/size），
  保证存量旧安装器 `airymaxrt update` 可自举更新，无需重装。
- **平台支持矩阵（第 86 条口径）**：ARM（aarch64/armv7l，树莓派 Pi4/Pi5 等）、RISC-V（riscv64，qemu 多架构容器构建）与 x86（x86_64/i686）三架构可运行；Windows / Linux / macOS 三端可用（发布矩阵 `release.yml`：linux-x64、linux-x86、linux-arm64、linux-arm32、linux-riscv64、macos-arm64、windows-x64，其中 arm64/arm32/riscv64/x86 走交叉工具链或 QEMU 多架构容器构建）。daemon 运行时以 Unix socket 为默认 IPC，Windows 走命名管道，由 `daemon_platform_ext.h` 统一抽象。
- **CLI / TUI 随时转换**：统一经 `airymaxrt` 启动器进入前端——默认进入 Rust TUI（全屏交互）；`airymaxrt cli` 显式进入 `airy_cli`（TTY 交互 / 非 TTY 流式 `-p` 单轮）；退出 CLI 后重新执行 `airymaxrt` 即回到 TUI。TUI 缺失时自动降级 airy_cli。

- 包内顶层目录为 `agentrt-<数字版本>`（如 `agentrt-0.1.5`），安装器按 `agentrt-*` 目录匹配解压位置。
- 命名规范贯穿 `.github/workflows/release.yml` 与 `tools/scripts/ci/release/build-arch.sh` / `package-full-release.sh`。

### 分发通道

- **默认承载：atomgit 制品仓** `openairymax/agentrt`（`https://atomgit.com/openairymax/agentrt/releases`），社区安装默认从该仓拉取制品与 manifest；`latest/` 目录为稳定入口（`latest/manifest.<stable|beta|rc>.json`）。
- **GitHub 为镜像**：源码与 release 制品同步镜像到 GitHub，便于海外用户访问。

### 安装方式（三模式）

| 模式 | 适用场景 | 说明 |
|------|----------|------|
| 二进制（binary） | 普通用户 | 下载完全体 tarball（含闭源预编译模块），免工具链，`AIRY_RELEASE_URL` 指向对应平台包 |
| 混合（hybrid） | 开发者 | 公开源码本地编译 + 闭源模块（atoms / memoryrovol）预编译包注入 |
| 全源码（source） | 内部开发 | 本地持有全部源码（含闭源仓），`-DAIRY_WITH_MEMORYROVOL=ON -DMEMORYROVOL_FULL_LOCAL=ON` 全功能集成 |

### 模块交付策略

- **atoms**：以**闭源预编译**方式对外交付（静态库 + 公共 API 头，不含实现源码），防止核心实现被抄袭；内部本地开发构建为全量源码集成。
- **memoryrovol**：计划**商业付费**模块。内部本地开发构建全功能可用（L1-L4 全量集成）；社区用户按混合模式使用 OSS 层（L1+L2）或按授权使用 PRO 层。
- 社区用户按上述设计模式使用，无需构建闭源模块源码。

### Q5: 多个构建目录可以共存吗？

**可以**。推荐以下配置组合：

```
OpenAirymax/
├── agentrt/                  ← 源码
├── agentrt-build/           ← Release 构建
├── agentrt-build-debug/     ← Debug 构建
└── agentrt-build-coverage/  ← Coverage 构建
```

每个构建目录独立配置：
```bash
# Release 构建
mkdir agentrt-build && cd agentrt-build
cmake ../Airymax -DCMAKE_BUILD_TYPE=Release

# Debug 构建
mkdir agentrt-build-debug && cd agentrt-build-debug
cmake ../Airymax -DCMAKE_BUILD_TYPE=Debug

# Coverage 构建
mkdir agentrt-build-coverage && cd agentrt-build-coverage
cmake ../Airymax -DCMAKE_BUILD_TYPE=Debug -DAIRY_COVERAGE=ON
```

---

## CI/CD 集成

### GitHub Actions 示例

```yaml
name: Build Airymax

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Create build directory
      run: mkdir -p ../agentrt-build
    
    - name: Configure CMake
      run: |
        cd ../agentrt-build
        cmake $GITHUB_WORKSPACE/Airymax \
          -DCMAKE_BUILD_TYPE=Release \
          -DBUILD_TESTING=ON
    
    - name: Build
      run: |
        cd ../agentrt-build
        make -j$(nproc)
    
    - name: Test
      run: |
        cd ../agentrt-build
        ctest --output-on-failure
```

---

## 项目仓库信息

### 远程仓库地址

**Airymax 主仓库：**
- 主仓库：https://atomgit.com/openairymax/agentrt
- GitHub 镜像：https://github.com/SpharxTeam/Airymax
- Gitee 镜像：https://gitee.com/SpharxTeam/agentrt

**关联模块仓库：**
- Docs 文档模块：https://atomgit.com/openairymax/docs
- Docker 模块：https://atomgit.com/openairymax/docker
- Desktop 桌面客户端：https://atomgit.com/openairymax/desktop

**相关项目：**
- Workshop 工作坊：https://atomgit.com/spharx/workshop
- Deepness 深度学习：https://atomgit.com/spharx/deepness
- Benchmark 基准测试：https://atomgit.com/spharx/benchmark

---

## 维护指南

### 定期检查清单

- [ ] 验证 Airymax 目录内无构建产物
- [ ] 检查 `.gitignore` 规则是否完整
- [ ] 确认所有开发者使用外部构建
- [ ] 更新本文档（如有新规则）

### 违规处理

如果发现开发者在源码目录内构建：

1. 立即停止构建
2. 清理产生的产物
3. 教育正确的构建方式
4. 在 PR review 中检查构建路径

### 文档更新日志

- **v1.1.0 (2026-04-28)**: 
  - 移除所有硬编码本地路径
  - 使用相对路径和环境变量
  - 添加 CI/CD 配置示例
  - 添加项目仓库信息
  - 更新 scripts/ 目录结构说明
  
- **v1.0.0 (2026-04-28)**: 
  - 初始版本
  - 定义源码和产物分离原则

---

**文档维护者**: Airymax Build Team  
**最后更新**: 2026-04-28  
**适用版本**: v0.0.4+

© 2025-2026 SPHARX Ltd. All Rights Reserved.