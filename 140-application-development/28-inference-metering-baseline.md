Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.
"From data intelligence emerges."

# Airymax 推理计量基线（T8 三档）

> **文档定位**：推理链计量回归的档位定义与判据映射，供性能回归与容量评估共用\
> **最后更新**：2026-11-20\
> **上级文档**：[AirymaxAgentRT 文档中心](README.md)

---

## 1. 目的与边界

本文档只回答一件事：**在哪三种请求形态下，用什么字段，按什么规则判定"计量没有退化"**。

它不定义性能阈值。首字延迟与解码吞吐的达标线由
`tools/scripts/ci/quality/gates/g37-perf-budget.txt` 单独持有，本文档引用而不复制——
两处各写一套阈值必然漂移，而漂移的阈值比没有阈值更坏。

三档的划分依据是**对计量面的压力**，不是对硬件的假设：

| 档位 | 并发 | 输入 | 输出 | 前缀缓存 | 压力面 |
|---|---|---|---|---|---|
| **A 单流** | 1 | ≤256 tok | 64 tok | 关 | 计量的**口径正确性**：`prefill_tokens` 必须与 `usage.prompt_tokens` 同量级 |
| **B 2 路** | 2 | 同上 | 64 tok | 关 | 计量的**聚合正确性**：两路样本不相加错，`meas_samples` 逐请求 +1 |
| **C 长 prompt** | 1 | ≥2048 tok | 64 tok | 关 | 计量的**分段正确性**：`prompt_ms` 与 `predicted_ms` 不同量级时仍不混淆 |

三档都必须先关闭前缀缓存。开着缓存测 prefill，测到的是缓存命中率，不是计量链。

---

## 2. 观测面

计量的唯一事实来源是端点自报的 `timings` 段（llama.cpp 兼容端点顶层字段），
不是客户端墙钟。链路上的四个锚点：

| 环节 | 载体 | 语义 |
|---|---|---|
| 装载 | `provider_envelope.h` `provider_timings_load()` | `prompt_n` → `prefill_tokens`、`predicted_n` → `decode_tokens`、`cache_n` → `kv_cache_tokens`、`prompt_ms`、`predicted_ms`；段缺失时结构体保持零值，不做估算 |
| 路由聚合 | `llm_router.c` `llm_rtr_meas()` | 仅统计真实上报 `timings` 的请求；未上报者不入样本，防止分列均值被零值稀释 |
| 单请求回显 | `rpc/response.c` | 响应内嵌 `timings` 段，五个字段仅供诊断；端点未上报时整段缺席 |
| 聚合导出 | `rpc/service.c` `get_stats` | `measurement.meas_samples` / `prefill_tokens` / `decode_tokens` / `kv_cache_tokens` / `prefill_ms` / `decode_ms` |

派生量按下列口径计算，**不得换用其它分母**：

```
decode_tps    = decode_tokens / (decode_ms / 1000)
prefill_tps   = prefill_tokens / (prefill_ms / 1000)
prefix_ratio  = kv_cache_tokens / prefill_tokens      # prefill_tokens 为 0 时无定义
report_ratio  = meas_samples / submitted_requests
```

---

## 3. 档位到判据的映射

共六条判据，按档位适用，逐条可脚本判定。`R2` 与 `R3` 判的是**计量链自身是否自洽**，
不依赖任何性能基线，因此在新机器上也能立即执行；`R5` 判回归。

| 编号 | 适用档 | 判据 | 取值字段 | 判定 | 失败含义 |
|---|---|---|---|---|---|
| **R1 上报率** | A/B/C | 端点上报 timings 的请求占比 | `report_ratio` | ≥ 0.95 | 端点兼容层丢 `timings`，本档测量无效 |
| **R2 口径自洽** | A/B/C | prefill 侧与输入同量级 | `prefill_tokens` vs `usage.prompt_tokens` | 偏差 ≤ 2% | 装载字段错位（`prompt_n` 与 `cache_n` 互换等） |
| **R3 缓存可辨** | A/B/C | 关闭缓存时前缀命中应接近零 | `prefix_ratio` | ≤ 0.05 | 缓存开关未生效，或 `cache_n` 被误读为 `prompt_n` |
| **R4 聚合一致** | B | 两路样本不得互相覆盖 | `meas_samples` 增量 | 每次请求 +1 | 聚合路径存在共享状态竞争 |
| **R5 回归容差** | A/B/C | 相对同机记录基线的漂移 | `decode_tps` / `prefill_ms` | `decode_tps` ≥ 基线 × 0.95 且 `prefill_ms` ≤ 基线 × 1.10 | 真实退化；无基线时本判据不适用（见 §5） |
| **R6 并发下限** | B | 两路聚合吞吐不得低于单流 | `decode_tps` 聚合 | ≥ A 档同机 `decode_tps` | 并发路径串行化，或后端槽位不足 |

样本量：报 p50/p95/max 时每档 ≥100 请求；不足 100 只报原始值并注明 `n`。

### 3.1 各档证据级别

证据级别沿用 `0.1.20` 方案 §0.1 的定义（A 类：端点逐请求原始字段；B 类：累计量或墙钟差；C 类：推演）。

| 档位 | 默认级别 | 依据 | 降级条件 |
|---|---|---|---|
| **A 单流** | **A** | 单请求 `timings` 五字段逐请求可得 | `R1` 不成立 → 降 **B**（仅剩墙钟） |
| **B 2 路** | **A** | 同上，聚合由 `meas_samples` 逐请求计数 | `R1` 不成立或 `R4` 失败 → 降 **B** |
| **C 长 prompt** | **A** | 同上；长 prefill 使 `prompt_ms` 占比足够大，分段可辨 | 端点无 `timings` 段 → **C**，不得作为结论（例如非 llama.cpp 兼容端点） |

**级别是用出来的，不是标上去的**：一旦 `R1` 或 `R2` 失败，该档当期结论自动失效，
不论上一次测得多么漂亮。

---

## 4. 采集方法

计量数据经 `llm_d` 的 unix socket 取，不经 HTTP 反向代理——代理会重写优先级队列行为。

```
# 1. 逐请求：complete / chat 响应内嵌 timings 段（端点上报时才出现）
$AIRY_HOME/run/llm.sock   method=complete   params={"model":..., "prompt":..., "cache_prompt":false}

# 2. 聚合：全部请求跑完后取一次
$AIRY_HOME/run/llm.sock   method=get_stats    params={}
#    读 result.measurement.{meas_samples,prefill_tokens,decode_tokens,
#                          kv_cache_tokens,prefill_ms,decode_ms}
```

单流与长 prompt 档串行发送，2 路档两连接同时保持；三档之间必须重启服务，
否则上一档的 `kv_cache_tokens` 会进入下一档的 `prefill_tokens` 分母。
`agentrt-llm-e2e.sh` 的 `rpc_call()` 已实现短连接单行 JSON 的调用形态，可直接复用。

---

## 5. 基线记录与回归

基线是**同机、同模型、同后端**的一次记录，不是跨机器常数。每次采集写入带机器指纹的记录：

```json
{
  "schema": "airy.t8.meter/1",
  "measured_at": "<ISO-8601>",
  "machine": "<sha256(cpu-model|ram-gb|backend|os-release) 前 16 位>",
  "backend": "sycl|cpu|cuda",
  "model": "<model_id>",
  "tiers": {
    "a_single":   {"n": 100, "decode_tps": 0.0, "prefill_ms": 0.0, "prefix_ratio": 0.0},
    "b_dual":     {"n": 100, "decode_tps": 0.0, "prefill_ms": 0.0, "prefix_ratio": 0.0},
    "c_long":     {"n": 100, "decode_tps": 0.0, "prefill_ms": 0.0, "prefix_ratio": 0.0}
  },
  "evidence": "A"
}
```

三条纪律：

1. **没有记录就等于没有基线**。此时 `R5` 不适用，该机只能报原始值，不得申报"回归通过"；
2. **机器指纹不符的基线不可用于 `R5`**。换了后端（`sycl` ↔ `cpu`）即视为换机器；
3. **基线只升不降地保留历史**。退化发生后，新基线必须在记录内保留旧值与差值，不允许覆盖。

### 5.1 首测基线：285H（2026-11-19，machine `089f7fe751a3e230`）

由 `gate:lab` 脚本 `tools/scripts/lab/t8-meter-baseline.sh --runs 12` 产出：
机器 Core Ultra 9 285H / 16 核，后端 `cpu`，模型 Qwen3-0.6B-Q8_0。
n=12 < 100，按 §3 只报原始值；证据对随 tools 仓 `scripts/lab/evidence/` 入库。
该记录即本机当前有效基线，同机同后端同模型的后续重跑适用 §3 `R5` 容差。

| 档位 | 负载 | 延迟（原始值区间） | 内存（KB） | 结论 |
|---|---|---|---|---|
| **A 单流** | 单流 ×12 | decode 68.59~75.68 tps（mean 71.82）；prefill 850.0~986.8 ms | 1,936,504 | R1=1.0、R2 偏差 0.0、prefix 0.0471，evidence A |
| **B 2 路** | 6 波 barrier，每波 2 路（`max_concurrent: 2`） | 波次聚合 tps 85.3~93.68；单路 decode 44.06~47.84 tps；prefill 2148.0~2409.0 ms | 2,249,156 | `meas_samples`=12 逐请求 +1（R4 过）、prefix 0.0417，evidence A |
| **C 长 prompt** | 单流 ×12，输入约 2300 tok | prefill 15782.2~16465.5 ms；decode 28.03~34.11 tps | 5,379,420 | prefix 0.0037，分段可辨，evidence A |

内存口径：`llama-server` 与 `llm_d` 常驻 RSS 合计，档末采样。
B 档波次聚合 tps 为 `R6` 口径（≥ A 档即过，本测 85.3 ≥ 68.59）；
`get_stats` 聚合口径另有 16.89 tps，其分母含并发排队墙钟，不作 `R6` 判据。

`R5` 的容差（0.95 / 1.10）是回归噪声门限，不是性能目标；性能目标见 §1 引用的预算文件。

---

## 6. 与门禁的关系

| 判据 | 载体 | 频次 |
|---|---|---|
| 首字延迟与解码吞吐达标线 | `g37-perf-budget.txt` + `g37-perf-budget-gate.sh` | 发版前 |
| 计量链自洽（R1-R4） | 本文档 §3；用例落 `llm_d` 单测（`timings` 装载与聚合） | 每次改动计量路径 |
| 回归（R5-R6） | 本文档 §5 记录 | 每次性能相关变更 |

三者互不替代：预算门禁判"够不够快"，自洽判据判"数得对不对"，回归判据判"有没有变慢"。
**数得不对的时候，"够快"没有意义**——这正是本文档把 R1-R4 排在 R5 之前的原因。
