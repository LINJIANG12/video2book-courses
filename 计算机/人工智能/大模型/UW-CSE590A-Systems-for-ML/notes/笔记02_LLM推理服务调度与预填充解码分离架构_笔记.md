# LLM 推理服务调度与预填充解码分离架构

## Orca 连续批处理与选择性批处理

* **推理服务双进程抽象**

    * > **定义**：推理服务器拆分为负责 RPC、排队与批处理的**调度器（Scheduler）**，以及负责向 GPU 发射核函数的**执行引擎（Execution Engine）**；单层 Transformer 包含 10–15 个独立核函数，每轮迭代 CPU 与 GPU 高频交互。

* **请求级静态批处理（Request-level Batching）的缺陷**

    * **短请求空等**：批内早吐出结束符（EOS）的短请求必须死等整批最长的请求跑完才能返回，拉高延迟并白占显存。

    * **新请求阻塞**：已释放的执行槽位无法复用，新到达请求必须等待整批彻底结束才能进场。

* **迭代级调度 / 连续批处理（Iteration-level Scheduling / Continuous Batching，Orca）**

    * > **定义**：将调度器与执行引擎的交互粒度细化至单次迭代（生成 1 个 token），实现请求的动态进出。

    * **执行规则**：每推进 1 步迭代，执行引擎交还控制权；吐出 EOS 的请求立刻返回并释放 KV Cache 槽位，排队中的新请求在下一轮迭代立刻补位。

    * **调度旋钮与显存硬约束**：批处理开销随 batch size 呈亚线性增长（如 16 增至 32 耗时仅从 10 ms 涨到 13 ms），但过大会破坏 TPOT；通常模型权重占显存约 30%、KV Cache 占约 70%，准入控制需防范长生成触发 OOM（必要时抢占或终止请求）。

* **选择性批处理（Selective Batching）**

    * > **定义**：解决连续批处理中“Prefill 与 Decode 混跑且序列长度参差不齐”的张量形态难题——对线性层扁平化全量批处理，对 Attention 层拆分独立执行。

```text
多条请求 (如 2 条 Decode [1, 1] + 2 条 Prefill [2, 3], 共 7 token)
  │
  ▼  1. Flatten 扁平化拼接成 [7, H]
[ QKV 线性投影层 ]  ── 全量批处理，高效复用静态权重矩阵
  │
  ▼  2. Split 按长度数组拆成 4 份
[ X1 Attn ] [ X2 Attn ] [ X3 Attn (FlashAttn) ] [ X4 Attn (FlashAttn) ]
  │
  ▼  3. Merge 重新合并回 [7, H]
[ FFN 前馈网络层 ]  ── 全量批处理，高效复用 FFN 权重矩阵
```

* **拆分不亏的根因**：Prefill 请求内部各自用 FlashAttention 本就高算术强度；Decode 请求的 Attention 跨请求本无 KV 复用收益，拆开单算无损。

---

## Sarathi-Serve 分块预填充与无停顿批处理

* **有效吞吐量（Goodput）与调度两难**

* > **定义**：仅统计同时满足 TTFT 与 TPOT 双重延迟 SLO 的达标请求吞吐量；盲目拉高批大小会拉爆延迟，导致 Goodput 暴跌。

* **业务 SLO 差异**：交互式聊天机器人要求极低 TTFT（几百毫秒）与适中 TPOT；长文档摘要/后台流水线可放宽 TTFT，更看重低 TPOT 与高吞吐。

* **大象级 Prefill 干扰实测（A100，Mistral-7B）**：纯 Decode 批大小从 1 扩至 64，单步耗时仅从约 20 ms 涨至 80 ms（常规长度下 Attention 仅占约 20%–25%，其余 75%–80% 线性层受批处理压扁）；但在 batch size = 32 的纯 Decode 中**混入区区 1 条长 Prefill**，单步耗时瞬间从 45 ms 飙升至 **350 ms**（暴涨近 8 倍）。

| 调度策略 | 代表系统 | 行为方式 | 致命后果 |
| :--- | :--- | :--- | :--- |
| **Prefill 优先** | 早期 vLLM | 暂停在途 Decode，先跑完新请求 Prefill | TTFT 好，但 Decode 严重卡顿，TPOT 违背 SLO |
| **Decode 优先** | NVIDIA FasterTransformer | 死等在途 Decode 全部结束再跑新 Prefill | TPOT 丝滑，但新请求 TTFT 极差且浪费吞吐 |
| **朴素混批** | Orca | 将完整长 Prefill 与 Decode 塞进同一轮迭代 | 巨型 Prefill 拖垮同批所有 Decode 的 TPOT |

* **分块预填充（Chunked Prefill）与无停顿批处理（Stall-free Batching）**

* > **定义**：将超长 Prefill 切分成多个小块（如每块 500 token），每轮迭代仅取 1 块“搭便车（Piggyback）”塞入正在运行的 Decode 批次中。

* **Roofline 洞察**：达到拐点（约 500 token）后 GPU 算力已吃满，一口气喂 2000 token 不增加任何算力效率，只会让迭代耗时线性拉长 4 倍；而 memory-bound 的 Decode 批次正好手握闲置算力与延迟余量（Slack）。

* **流水线并行附带红利**：在跨卡按层切分的流水线并行中，Chunked Prefill 将各轮迭代耗时削峰填谷拉齐，天然消除大量流水线气泡。

* > **易错点**：同一长 Prefill 越靠后的 chunk 需与前面所有 chunk 做 Attention，实际耗时更重；常规几千 token 内因 Attention 占比仅 20%–25% 可近似忽略，超长上下文（$32\text{K}\sim 1\text{M}$）通常路由至独立推理池处理。

---

## 预填充与解码分离架构（DistServe）

* **混部署（Colocation）的两大硬伤**

* **延迟互相绑架**：负载升高时 TTFT 与 TPOT 同步恶化，任一指标率先触碰 SLO 红线就必须限流，白白浪费另一维度的算力余量。

* **并行策略强行耦合**：Prefill 追求低 TTFT，偏好**张量并行（TP）**；Decode 追求高并发容量与吞吐，往往偏好**流水线并行（PP）**与更大 GPU 组。混部署迫使两者共用同一套切分方案。

* **吞吐曲线悬殊**：Prefill 在输入达 1024 token 时单请求（`batch=1`）即近饱和且绝对吞吐高出一个数量级以上（仅 128 token 极短输入攒批有收益）；Decode 则需拉大 batch size（至 128 附近）才能显著拉高吞吐。

* **DistServe 分离工作流与定量收益**

* > **定义**：将 Prefill 与 Decode 彻底拆到两组独立 GPU 实例池，各自匹配最优硬件、并行策略与负载红线。

* **三步工作流**：新请求进入 Prefill 池全速算出首字与完整 KV Cache $\to$ 通过 **GPU Direct RDMA**（可按层流水线异步重叠隐藏延迟）将 KV Cache 迁移至 Decode 池 HBM $\to$ Decode 池以稳定节拍推进连续批处理。

* **3 卡定量对比**：3 张卡混部署时 TPOT 在 `1.6 req/s` 率先触红，3 卡总有效吞吐 $4.8\text{ req/s}$（单卡 `1.6 req/s`）；拆为 **2P1D** 后，单 P 卡扛 `5.6 req/s`（2 卡 `11.2`）、单 D 卡扛 `10 req/s`，3 卡总有效吞吐达 $\min(11.2, 10) = \mathbf{10\text{ req/s}}$（折合单卡 `3.3 req/s`，翻倍有余）；端到端评测相对 vLLM 实现 **2–5 倍**吞吐与有效吞吐提升。

* **新增指标与适用边界**：KV 迁移引入**次字延迟（Time to Second Token）**、轻微 HBM 写干扰及 Decode 满载时的反压（Backpressure）。PD 分离的核心价值是**同时满足严格的 TTFT 与 TPOT 双重 SLO**；离线批处理等不关心延迟 SLO 的场景未必划算。

* **PD 分离三大工程决策**

* **独立并行与异构硬件**：Decode 节点需大显存、高带宽卡（如 H100）扛海量并发 KV；Prefill 节点瞬时 KV 小，可选显存较小、性价比更高且算力强的卡（如 H20）。

* **动态 P:D 实例配比（Provisioning）**：由输入/输出长度分布决定——深度思考模式（Decode 密集）配如 **1P10D**，长文档摘要（Prefill 密集）配如 **3P1D**；设总实例数 $N = N_P + N_D$，最优配比满足 $N_P / N_D \approx \lambda_D / \lambda_P$。

* **拓扑感知放置（Placement）**：跨机带宽极高（如每 H100 独享 800 Gbps 网卡）时可组成全局大池任意路由削峰填谷；跨机带宽受限时需将配套 P/D 塞进同一多卡服务器机箱内。

---

## NanoFlow：单卡跨资源算子重叠与吞吐极限

* **理论最优吞吐量推导**

* > **定义**：在现有顺序执行推理引擎中，GEMM（计算受限）、Decode Attention（显存带宽受限）与集合通信（网络受限）轮流串行，导致最稀缺的 GPU 算力利用率仅约 **40%**，距理论极限差 50% 以上。

* **显存与计算时间公式**：
$$T_{\text{mem}} = \frac{\text{GPU 显存容量}}{\text{HBM 显存带宽}}, \quad T_{\text{comp}} = \frac{2 B_{\text{dense}} P_{\text{model}}}{\text{GPU 峰值算力 (TFLOPS)}}$$

* **核心结论**：真实聊天负载（ShareGPT、LMSYS-Chat）大批处理下，$T_{\text{mem}}$ 仅占 $T_{\text{comp}}$ 的 **20%–30%**，系统整体本质是**计算受限**；约去 $B_{\text{dense}}$ 后，理论吞吐上限为：
$$\text{Optimal Throughput} = \frac{\text{Compute}}{2 P_{\text{model}}}$$
（例如 A100 跑 Llama-70B 理论上限约 **1857 tokens/s/GPU**。）

* **纳米批次错峰重叠（Operation Overlapping）与 ILP 搜索**

* > **定义**：将单轮请求批次切分为多个**纳米批次（Nano-batches）**（如 8B 切 2 批、70B 含通信切 4 批），利用 Decode Attention 仅需少量 SM 即可打满 HBM 带宽的特性，让批 1 的计算型 GEMM 与批 2 的访存型 Attention 及网络通信在单卡内并发重叠。

* **拆批代价与净收益**：只拆批不重叠会因权重重复加载导致吞吐下降约 **15%**；叠加跨资源重叠后权重多读开销被掩盖在计算中，相对 vLLM 实现 **1.73x–1.91x** 加速，逼近理论吞吐极限的 **50%–78.5%**（200 ms SLO 下吞吐达基线 **1.64x**；仅极低请求率下单请求延迟略高）。

* **两阶段整数线性规划（ILP）搜索**：离线剖析并发干扰生成资源兑换率表（Exchange Table），第一阶段定 nano-batch 数量、非均匀大小与重叠骨架，第二阶段锁定骨架按干扰表分配 SM 配额。

* **投机异步调度（Speculative Asynchronous Scheduling）与 Mega-kernel**

* **异步调度**：GPU 跑第 $i$ 轮时，CPU 假设所有请求均未结束，提前排好第 $i+1$ 轮批处理元数据，第 $i$ 轮结束无缝衔接；若发现某请求已吐 EOS 则在第 $i+2$ 轮踢出，仅多算 1 个无用 token 却彻底消除 CPU 调度气泡。

* **内核发射演进**：当前结合 CUDA Graph 批量发射；未来方向为单一大一统持久化 **Mega-kernel** 实现极致 SM 控制，但每个新架构需手写、可维护性挑战极大。
