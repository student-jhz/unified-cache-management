---
title: Cache|Posix 深入解析：UCM 前缀缓存的读写、GC 与性能边界
date: 2026-11-22
authors: UCM 团队
summary: 用可逐步点击的流程图拆解 UCM Cache|Posix 在 PD 混合与 PD 分离中的落盘、读盘、模型适配、GC、失败回退和容量规划，并解释什么时候不需要 UCM。
cover: assets/images/blog/UCM-logo.png
---

# Cache|Posix 深入解析：UCM 前缀缓存的读写、GC 与性能边界

`Cache|Posix` 是 UCM 最直观的一条外部 KV Cache 链路：`Cache` 负责设备内存与主机内存之间的搬运，`Posix` 负责主机内存与 SSD、本地文件系统或 NFS 之间的持久化。它让前缀缓存越过 HBM 容量和进程生命周期，变成可跨请求、跨进程、跨实例复用的资源。

本文把这条链路放到两类部署里看：**PD 混合**指 Prefill 和 Decode 在同一个推理实例内执行；**PD 分离**指两者在不同实例上执行。PD 分离又分“共享存储交接”和“传输连接器交接”两条路径。文中的流程图都由按钮逐步推进，每一步对应一个真实模块或接口动作。

## 先明确三个边界

1. **块是基本单位。** UCM 只持久化完整 block，末尾不足一个 block 的 token 不会进入外部缓存。
2. **命中不是数据。** Scheduler 查到块只说明当时存在；Worker 必须等 load 任务成功，数据才可用于 Attention。
3. **保存是异步的。** 请求返回不等于 KV 已经写入 SSD；Dump 有自己的任务生命周期和错误处理。

## PD 混合：同一个实例内的完整链路

PD 混合适用于中小规模部署或单实例服务。Prefill 与 Decode 共用同一个引擎进程和 HBM KV 池，UCM 的价值是把 HBM 装不下的历史前缀搬到外部存储，并在下一个请求到来时加载回来。

<div class="ucm-flow" data-stepflow>
  <div class="ucm-flow__header">
    <h3>PD 混合请求流程</h3>
    <div class="ucm-flow__controls">
      <button class="ucm-btn" type="button" data-flow-prev>上一步</button>
      <button class="ucm-btn ucm-btn--primary" type="button" data-flow-next>下一步</button>
      <button class="ucm-btn" type="button" data-flow-reset>重置</button>
    </div>
    <div class="ucm-flow__progress" aria-live="polite"><span data-flow-count>1 / 10</span></div>
  </div>
  <div class="ucm-flow__diagram">
    <div class="ucm-node" data-node="request"><strong>请求</strong><small>prompt 进入引擎</small></div>
    <div class="ucm-node" data-node="hbm"><strong>HBM Prefix Cache</strong><small>引擎本地已计算边界</small></div>
    <div class="ucm-node" data-node="hash"><strong>RequestHasher</strong><small>链式块标识</small></div>
    <div class="ucm-node" data-node="lookup"><strong>lookup_on_prefix</strong><small>最长连续命中</small></div>
    <div class="ucm-node" data-node="meta"><strong>ConnectorMetadata</strong><small>块 key 到设备地址</small></div>
    <div class="ucm-node" data-node="load"><strong>Cache Load</strong><small>Posix 到 Host，Host 到 HBM</small></div>
    <div class="ucm-node" data-node="compute"><strong>剩余 Prefill</strong><small>计算未命中 token</small></div>
    <div class="ucm-node" data-node="dump"><strong>Cache Dump</strong><small>设备事件同步后 D2H</small></div>
    <div class="ucm-node" data-node="posix"><strong>Posix Write</strong><small>SSD 或 NFS 持久化</small></div>
    <div class="ucm-node" data-node="next"><strong>下一请求</strong><small>外部命中继续扩大</small></div>
  </div>
  <div class="ucm-flow__steps">
    <div class="ucm-step" data-step data-active="request"><strong>1. 请求进入引擎</strong><p>vLLM 先检查本地 HBM Prefix Cache，得到 <code>num_computed_tokens</code>。这个值决定 UCM 从第几个 block 开始查外部存储，避免重复加载。</p></div>
    <div class="ucm-step" data-step data-active="hash"><strong>2. 生成稳定块标识</strong><p>Connector 将 token 序列按 block size 切分，生成链式哈希。父块哈希参与子块计算，因此相同前缀得到相同 key，一旦某块不同，后续 key 全部变化。</p></div>
    <div class="ucm-step" data-step data-active="lookup"><strong>3. 查询最长连续前缀</strong><p>Store 从 HBM 命中边界之后继续扫描，返回最后一个连续存在块的下标。遇到第一个缺失块即停止，不能跳过空洞复用后面的块。</p></div>
    <div class="ucm-step" data-step data-active="meta"><strong>4. 生成加载计划</strong><p>Scheduler 将命中的 UCM block key 与引擎分配的 paged KV block id 绑定，交给 Worker。计划只描述要做什么，不代表数据已搬运。</p></div>
    <div class="ucm-step" data-step data-active="load"><strong>5. 读盘并加载</strong><p>Posix 将文件读入 Host 缓冲，Cache 再把数据搬入 HBM。direct 路径等待本轮完成；layerwise 路径逐层等待，同时预取下一层。</p></div>
    <div class="ucm-step" data-step data-active="compute"><strong>6. 计算剩余部分</strong><p>Attention 使用已加载的 KV，只对未命中 token 执行 Prefill。生成的完整新块进入待保存集合。</p></div>
    <div class="ucm-step" data-step data-active="dump"><strong>7. 设备到主机</strong><p>保存前先等待设备计算事件，确保不会读到半成品 KV。Cache Dump 将 HBM 数据写入 Host 缓冲，并返回异步 Task。</p></div>
    <div class="ucm-step" data-step data-active="posix"><strong>8. 主机到存储</strong><p>Posix 将 Host 缓冲写入 SSD、本地文件系统或 NFS。写完后块才对后续请求可见；失败只影响未来复用，不影响本次输出。</p></div>
    <div class="ucm-step" data-step data-active="next"><strong>9. 下一请求复用</strong><p>相同前缀再次到来时，HBM 未命中的部分可由外部存储提供。HBM 被驱逐或进程重启后，SSD 中的块仍可恢复。</p></div>
    <div class="ucm-step" data-step data-active="next"><strong>10. 完成反馈</strong><p>请求结束时，若仍有异步保存任务，Connector 返回延迟释放信号，等待 Store 写完后再回收相关设备缓冲。</p></div>
  </div>
</div>

## PD 分离：共享存储交接

共享存储方案中，Prefill 和 Decode 都接入同一个 UCM 命名空间。请求先到 Prefill，再由代理或路由器转发到 Decode。UCM 不直接知道对端实例，双方通过“同一份存储”完成交接。

<div class="ucm-flow" data-stepflow>
  <div class="ucm-flow__header">
    <h3>共享存储 PD 分离流程</h3>
    <div class="ucm-flow__controls">
      <button class="ucm-btn" type="button" data-flow-prev>上一步</button>
      <button class="ucm-btn ucm-btn--primary" type="button" data-flow-next>下一步</button>
      <button class="ucm-btn" type="button" data-flow-reset>重置</button>
    </div>
    <div class="ucm-flow__progress" aria-live="polite"><span data-flow-count>1 / 8</span></div>
  </div>
  <div class="ucm-flow__diagram">
    <div class="ucm-node" data-node="router"><strong>Router / Proxy</strong><small>先 Prefill 后 Decode</small></div>
    <div class="ucm-node" data-node="prefill"><strong>Prefill 实例</strong><small>计算提示词 KV</small></div>
    <div class="ucm-node" data-node="plookup"><strong>UCM 查询</strong><small>复用已有外部前缀</small></div>
    <div class="ucm-node" data-node="shared"><strong>共享 Posix</strong><small>SSD 或 NFS 命名空间</small></div>
    <div class="ucm-node" data-node="decode"><strong>Decode 实例</strong><small>查找同一批块</small></div>
    <div class="ucm-node" data-node="dload"><strong>Decode 加载</strong><small>从共享存储读 KV</small></div>
    <div class="ucm-node" data-node="generate"><strong>生成 token</strong><small>Decode 执行</small></div>
    <div class="ucm-node" data-node="fallback"><strong>回退</strong><small>写不可见则重算</small></div>
  </div>
  <div class="ucm-flow__steps">
    <div class="ucm-step" data-step data-active="router"><strong>1. 请求进入 Prefill</strong><p>Router 先把请求送到 Prefill 实例。Prefill 的 UCM Connector 会先查共享存储，能复用的前缀不再重新计算。</p></div>
    <div class="ucm-step" data-step data-active="prefill,plookup"><strong>2. Prefill 混合复用与计算</strong><p>命中部分从外部加载，未命中部分由 Prefill 计算。新完成的完整块通过 Cache Dump 和 Posix 写入共享存储。</p></div>
    <div class="ucm-step" data-step data-active="shared"><strong>3. 写入共享存储</strong><p>SSD 或 NFS 上的文件成为双方共同可见的缓存对象。两侧模型、tokenizer、dtype、block size 和 KV 布局必须兼容。</p></div>
    <div class="ucm-step" data-step data-active="router,decode"><strong>4. 请求进入 Decode</strong><p>Prefill 阶段完成后，Router 将原始提示词交给 Decode 实例。Decode 不接收对端地址，只看到同样的请求上下文。</p></div>
    <div class="ucm-step" data-step data-active="decode,shared"><strong>5. Decode 查询</strong><p>Decode 侧 UCM Connector 用相同规则生成块 key，并在共享存储上做 prefix lookup。写入必须已经可见，查询才能命中。</p></div>
    <div class="ucm-step" data-step data-active="dload"><strong>6. Decode 加载</strong><p>命中的块从共享 Posix 读入 Host，再进入 Decode 实例的 HBM。加载完成后才可进入 Attention。</p></div>
    <div class="ucm-step" data-step data-active="generate"><strong>7. 生成输出</strong><p>Decode 使用加载的 KV 生成 token。若 Prefill 写入尚未完成或部分块缺失，请求仍可通过重算缺失前缀成功。</p></div>
    <div class="ucm-step" data-step data-active="fallback"><strong>8. 不可见时的处理</strong><p>代理以 Prefill HTTP 响应作为阶段切换点，不等待持久化回执。因此共享存储交接要单独验证写入完成与 Decode 命中，不能只看请求成功。</p></div>
  </div>
</div>

## PD 分离：传输连接器与 UCM 组合

在这条路径中，当前请求的 KV 由 Mooncake 等传输连接器直接从 Prefill 交给 Decode；UCM 只在 Prefill 侧负责跨请求的前缀复用。Decode 不读取 UCM 存储，因此缓存复用和 P/D 交接是两条独立链路。

<div class="ucm-flow" data-stepflow>
  <div class="ucm-flow__header">
    <h3>传输连接器 PD 分离流程</h3>
    <div class="ucm-flow__controls">
      <button class="ucm-btn" type="button" data-flow-prev>上一步</button>
      <button class="ucm-btn ucm-btn--primary" type="button" data-flow-next>下一步</button>
      <button class="ucm-btn" type="button" data-flow-reset>重置</button>
    </div>
    <div class="ucm-flow__progress" aria-live="polite"><span data-flow-count>1 / 7</span></div>
  </div>
  <div class="ucm-flow__diagram">
    <div class="ucm-node" data-node="router"><strong>Router</strong><small>选择 P/D 端点</small></div>
    <div class="ucm-node" data-node="ucm"><strong>Prefill UCM</strong><small>外部前缀复用</small></div>
    <div class="ucm-node" data-node="prefill"><strong>Prefill 计算</strong><small>补齐当前请求 KV</small></div>
    <div class="ucm-node" data-node="producer"><strong>传输 Producer</strong><small>发送当前请求 KV</small></div>
    <div class="ucm-node" data-node="consumer"><strong>Decode Consumer</strong><small>接收 KV</small></div>
    <div class="ucm-node" data-node="decode"><strong>Decode</strong><small>生成输出</small></div>
    <div class="ucm-node" data-node="save"><strong>UCM Dump</strong><small>为后续请求持久化</small></div>
  </div>
  <div class="ucm-flow__steps">
    <div class="ucm-step" data-step data-active="router,ucm"><strong>1. Prefill 先查 UCM</strong><p>请求进入 Prefill 后，UCM 从 Cache|Posix 查询可复用前缀。已有 KV 直接加载，减少本次 Prefill 计算。</p></div>
    <div class="ucm-step" data-step data-active="prefill"><strong>2. 计算剩余 token</strong><p>Prefill 只计算未命中部分，得到当前请求完整 KV。该 KV 同时用于本次 P/D 交接和后续外部保存。</p></div>
    <div class="ucm-step" data-step data-active="producer"><strong>3. 传输当前请求</strong><p>传输连接器将当前请求的 KV 发送给 Decode。这个动作与 UCM 的外部前缀复用互不替代。</p></div>
    <div class="ucm-step" data-step data-active="consumer,decode"><strong>4. Decode 接收</strong><p>Decode Consumer 接收 KV 并进入生成阶段。此路径中 Decode 不配置 UCM YAML，也不读取 Posix。</p></div>
    <div class="ucm-step" data-step data-active="save"><strong>5. UCM 保存新块</strong><p>Prefill 侧仍会把新增完整块写入 Cache|Posix，供之后的请求复用。保存失败不影响本次 P/D 传输。</p></div>
    <div class="ucm-step" data-step data-active="router"><strong>6. 重复请求</strong><p>相同前缀再次进入时，Prefill 可以再次命中 UCM，但当前请求 KV 仍需通过传输连接器交给 Decode。</p></div>
    <div class="ucm-step" data-step data-active="router"><strong>7. 度量要分开</strong><p>外部复用、P/D 传输和客户端延迟是三条独立指标。命中率高不代表传输快，请求慢也不一定是缓存慢。</p></div>
  </div>
</div>

## 模型与设备如何适配

UCM 不让存储层猜模型结构。Connector 在启动时注册每层 KV 张量的形状、步长、dtype 和设备地址，推导出 shard size 与 block size；Store 只处理字节数组和任务。不同模型的差异集中在“哪些 rank 写哪些数据、每个 token 占多少字节、能否按层传输”。

<div class="ucm-flow" data-stepflow>
  <div class="ucm-flow__header">
    <h3>模型与设备适配流程</h3>
    <div class="ucm-flow__controls">
      <button class="ucm-btn" type="button" data-flow-prev>上一步</button>
      <button class="ucm-btn ucm-btn--primary" type="button" data-flow-next>下一步</button>
      <button class="ucm-btn" type="button" data-flow-reset>重置</button>
    </div>
    <div class="ucm-flow__progress" aria-live="polite"><span data-flow-count>1 / 7</span></div>
  </div>
  <div class="ucm-flow__diagram">
    <div class="ucm-node" data-node="layout"><strong>KV 布局</strong><small>层、形状、步长</small></div>
    <div class="ucm-node" data-node="key"><strong>命名空间</strong><small>模型、dtype、并行</small></div>
    <div class="ucm-node" data-node="shard"><strong>分片</strong><small>TP / PP / CP</small></div>
    <div class="ucm-node" data-node="writer"><strong>写者选择</strong><small>按 rank 去重</small></div>
    <div class="ucm-node" data-node="device"><strong>设备传输</strong><small>CUDA / Ascend</small></div>
    <div class="ucm-node" data-node="posix"><strong>文件布局</strong><small>shard 与 block</small></div>
    <div class="ucm-node" data-node="verify"><strong>验证</strong><small>重启重放</small></div>
  </div>
  <div class="ucm-flow__steps">
    <div class="ucm-step" data-step data-active="layout"><strong>1. 解析 KV 布局</strong><p>注册 <code>register_kv_caches()</code> 后，Connector 记录每层张量的连续段和空洞。若层间形状不一致，layerwise 模式会拒绝启动并提示改用 direct 或专用布局。</p></div>
    <div class="ucm-step" data-step data-active="key"><strong>2. 生成隔离命名空间</strong><p>块 key 的命名空间包含模型目录名、TP、dtype、投机解码、稀疏量化、DCP/PCP 拓扑和 layout 源码摘要。布局或并行变化后旧数据自然 miss。</p></div>
    <div class="ucm-step" data-step data-active="shard"><strong>3. 处理并行分片</strong><p>Dense GQA 的 KV head 会随 TP 切分，各 rank 保存自己的分片；MLA latent KV 在 TP 间共享，写者会去重。PP 每个 stage 使用独立目录并取各 stage 命中交集。</p></div>
    <div class="ucm-step" data-step data-active="writer"><strong>4. 保证 rank 一致</strong><p>非 MLA 时任一 rank 缺块都会截断公共前缀；MLA 采用写者聚合和缺失标记，避免部分 rank 有数据、部分 rank 没有导致错误复用。</p></div>
    <div class="ucm-step" data-step data-active="device"><strong>5. 选择设备路径</strong><p>CUDA 可用 Copy Engine 或 GPUDirect RDMA；Ascend 使用 CE/SDMA 和设备特定页布局，A2/A3 还有各自的聚合与直传开关。SGLang 由 HiCache 管理 Host 层，适配器默认只接 Posix。</p></div>
    <div class="ucm-step" data-step data-active="posix"><strong>6. 落到文件布局</strong><p>Store 将逻辑 shard 对齐到 4096 字节，推导物理 block size。Posix 按这个布局读写字节；GC 也用相同的持久化大小估算容量。</p></div>
    <div class="ucm-step" data-step data-active="verify"><strong>7. 验证兼容性</strong><p>模型目录名相同不代表 KV 兼容。共享部署必须核对权重、tokenizer、dtype、block size、并行和 PP 层分配，并通过重启重放验证外部命中。</p></div>
  </div>
</div>

### 常见模型形态

| 模型形态 | KV 特征 | Cache|Posix 处理要点 |
| --- | --- | --- |
| Dense GQA / MQA | 每 token 保存 K 与 V，大小约为 <code>2 × kv_heads × head_dim × dtype_bytes</code> | TP 分片，多 rank 保存；块大小按层张量推导 |
| MLA | latent KV 与 rope 部分，每 token 约为 <code>(kv_lora_rank + qk_rope_head_dim) × dtype_bytes</code> | 数据量更小，TP 间共享，写者去重，容量收益明显 |
| Hybrid 全注意力 + 线性注意力 | 除 KV 外还有 Mamba/SSM 状态块 | 多 KV group，状态块常用反向查找；load 失败重算受多 group 限制 |
| MoE | KV 结构通常仍按 attention 层保存，专家权重不进入 KV | 数据量取决于 KV 层而非专家数；部署需关注 TP/EP 组合 |
| PP 多 stage | 每个 stage 只持有部分层 | 独立 stage 目录，命中取所有 stage 的最短公共前缀 |

## 写盘与读盘的关键差异

写盘从“计算完成”出发，读盘从“Attention 需要数据”出发，两者方向相反，完成条件也不同。

| 维度 | Dump 写盘 | Load 读盘 |
| --- | --- | --- |
| 触发 | 新的完整 block 计算完成 | Scheduler 发现外部连续命中 |
| 设备同步 | 等待计算 event，避免读到半成品 | H2D 完成后等待，供 Attention 使用 |
| Host 层 | HBM 到 Host 缓冲 | Host 缓冲若缺失，由 Posix 填充 |
| Posix 层 | Host 到 SSD/NFS | SSD/NFS 到 Host |
| 失败影响 | 本次输出不受影响，未来复用减少 | 可能触发重算或请求失败 |
| 观测 | dump 字节、带宽、等待、错误 | lookup 命中、load 字节、排队、H2D 延迟 |

## 读盘性能差时怎么办

外部缓存只有满足一个条件才划算：**节省的 Prefill 计算时间 > 查询、排队、存储读取、H2D 和同步开销**。读盘慢时，先看指标，再分层处理。

<div class="ucm-flow" data-stepflow>
  <div class="ucm-flow__header">
    <h3>读盘慢时的处理路径</h3>
    <div class="ucm-flow__controls">
      <button class="ucm-btn" type="button" data-flow-prev>上一步</button>
      <button class="ucm-btn ucm-btn--primary" type="button" data-flow-next>下一步</button>
      <button class="ucm-btn" type="button" data-flow-reset>重置</button>
    </div>
    <div class="ucm-flow__progress" aria-live="polite"><span data-flow-count>1 / 7</span></div>
  </div>
  <div class="ucm-flow__diagram">
    <div class="ucm-node" data-node="metrics"><strong>观测</strong><small>排队与带宽</small></div>
    <div class="ucm-node" data-node="host"><strong>Host Cache</strong><small>热数据留在 DRAM</small></div>
    <div class="ucm-node" data-node="layerwise"><strong>Layerwise</strong><small>传输与计算重叠</small></div>
    <div class="ucm-node" data-node="io"><strong>I/O 调整</strong><small>direct / aio / 并发</small></div>
    <div class="ucm-node" data-node="threshold"><strong>阈值</strong><small>避免小命中加载</small></div>
    <div class="ucm-node" data-node="health"><strong>健康熔断</strong><small>隔离慢后端</small></div>
    <div class="ucm-node" data-node="recompute"><strong>回退重算</strong><small>正确性优先</small></div>
  </div>
  <div class="ucm-flow__steps">
    <div class="ucm-step" data-step data-active="metrics"><strong>1. 先定位慢在哪一层</strong><p>看 <code>posix_s2h_bandwidth_gbps</code>、Posix 排队耗时、Cache H2D 耗时和 Connector 等待耗时。整体吞吐低不一定是盘慢，也可能是请求少。</p></div>
    <div class="ucm-step" data-step data-active="host"><strong>2. 扩大热层</strong><p>提高 <code>cache_buffer_capacity_gb</code>，让重复访问的块留在 Host DRAM，减少 SSD/NFS 读。需同步检查 <code>/dev/shm</code> 与每个 worker 的分摊。</p></div>
    <div class="ucm-step" data-step data-active="layerwise"><strong>3. 使用 layerwise 重叠</strong><p><code>use_layerwise: true</code> 时当前层计算与下一层加载重叠，能显著降低长前缀的等待感。布局不兼容时改用 direct。</p></div>
    <div class="ucm-step" data-step data-active="io"><strong>4. 调整文件 I/O</strong><p>本地 SSD 可评估 <code>io_direct: true</code> 与 <code>posix_io_engine: aio</code>；NFS over RDMA 推荐 <code>posix_data_trans_concurrency: 128</code>。必须先确认文件系统支持对齐 direct I/O。</p></div>
    <div class="ucm-step" data-step data-active="threshold"><strong>5. 避免小命中</strong><p>少量命中块的加载开销可能高于重算。DeepSeek V4 可用 <code>load_tokens_threshold</code> 控制；评估阶段用 Lite/Mock 统计命中率，不代表生产配置。</p></div>
    <div class="ucm-step" data-step data-active="health"><strong>6. 熔断异常后端</strong><p>HealthBreaker 周期探测并在失败累积后阻止新 I/O。存储恢复后逐渐放行，避免慢盘持续拖垮请求。</p></div>
    <div class="ucm-step" data-step data-active="recompute"><strong>7. 退化成重算</strong><p>若 load 失败或超时，配置为重算时 Scheduler 会回退计算边界。正确性优先，宁可损失一次性能，也不使用不完整 KV。</p></div>
  </div>
</div>

## SSD 容量有限时如何 GC

Posix GC 的目标是让磁盘只保留近期仍可能命中的块。它不预留空间，而是按配置的逻辑容量持续采样、触发和回收。

<div class="ucm-flow" data-stepflow>
  <div class="ucm-flow__header">
    <h3>Posix GC 流程</h3>
    <div class="ucm-flow__controls">
      <button class="ucm-btn" type="button" data-flow-prev>上一步</button>
      <button class="ucm-btn ucm-btn--primary" type="button" data-flow-next>下一步</button>
      <button class="ucm-btn" type="button" data-flow-reset>重置</button>
    </div>
    <div class="ucm-flow__progress" aria-live="polite"><span data-flow-count>1 / 8</span></div>
  </div>
  <div class="ucm-flow__diagram">
    <div class="ucm-node" data-node="capacity"><strong>容量预算</strong><small>posix_capacity_gb</small></div>
    <div class="ucm-node" data-node="sample"><strong>采样</strong><small>10% 目录</small></div>
    <div class="ucm-node" data-node="trigger"><strong>触发</strong><small>默认 70%</small></div>
    <div class="ucm-node" data-node="scan"><strong>扫描</strong><small>热度与时间</small></div>
    <div class="ucm-node" data-node="select"><strong>选择</strong><small>全局或每目录最冷</small></div>
    <div class="ucm-node" data-node="delete"><strong>删除</strong><small>默认 10%</small></div>
    <div class="ucm-node" data-node="owner"><strong>唯一归属</strong><small>DP0 Scheduler</small></div>
    <div class="ucm-node" data-node="observe"><strong>观测</strong><small>usage 与 GC 状态</small></div>
  </div>
  <div class="ucm-flow__steps">
    <div class="ucm-step" data-step data-active="capacity"><strong>1. 设置逻辑容量</strong><p><code>posix_capacity_gb</code> 大于 0 才启用 GC。它不会预留磁盘空间，必须小于文件系统的可用预算，并为其他用户留余量。</p></div>
    <div class="ucm-step" data-step data-active="sample"><strong>2. 采样估算</strong><p>默认每 30 秒采样 10% 目录，估算当前逻辑使用量。采样值用于触发判断，仍要结合宿主机磁盘剩余空间监控。</p></div>
    <div class="ucm-step" data-step data-active="trigger"><strong>3. 触发回收</strong><p>默认使用量达到配置容量的 70% 时触发。持续接近上限且 GC 跟不上写入时，应扩容或降低写入量。</p></div>
    <div class="ucm-step" data-step data-active="scan,select"><strong>4. 找冷块</strong><p>精准模式在全局找最冷对象，性能模式在每个目录内找最冷对象。访问与 Prefetch 会刷新热度，近期使用过的块尽量保留。</p></div>
    <div class="ucm-step" data-step data-active="delete"><strong>5. 批量删除</strong><p>每轮默认删除当前容量的 10%，单目录最多 50000 个文件，线程池默认 16，任务超时 300 秒。可通过配置调整。</p></div>
    <div class="ucm-step" data-step data-active="owner"><strong>6. 协调归属</strong><p>多个实例共享同一目录时，只能由一个实例启用 GC，vLLM 默认交给 DP0 Scheduler。多个 GC 同时跑会造成重复删除和容量误判。</p></div>
    <div class="ucm-step" data-step data-active="observe"><strong>7. 观察效果</strong><p>看 <code>posix_store_capacity_usage_ratio</code> 和 <code>posix_gc_running</code>。GC 正常运行是回收行为；健康状态为 0 则是后端被熔断。</p></div>
    <div class="ucm-step" data-step data-active="trigger,recompute"><strong>8. 与 load 失败的关系</strong><p>GC 可能在 lookup 之后、load 之前删除块。这正是建议在 PP 场景配置 <code>kv_load_failure_policy="recompute"</code> 的原因之一。</p></div>
  </div>
</div>

## Load KV 失败后请求怎么继续

查询命中和加载成功是两个事件。期间可能发生 GC 删除、文件不可见、NFS 抖动、传输错误或 rank 数据不完整。UCM 的原则是：**不把查询命中当作设备数据**。

<div class="ucm-flow" data-stepflow>
  <div class="ucm-flow__header">
    <h3>Load 失败回退流程</h3>
    <div class="ucm-flow__controls">
      <button class="ucm-btn" type="button" data-flow-prev>上一步</button>
      <button class="ucm-btn ucm-btn--primary" type="button" data-flow-next>下一步</button>
      <button class="ucm-btn" type="button" data-flow-reset>重置</button>
    </div>
    <div class="ucm-flow__progress" aria-live="polite"><span data-flow-count>1 / 7</span></div>
  </div>
  <div class="ucm-flow__diagram">
    <div class="ucm-node" data-node="hit"><strong>查询命中</strong><small>计划外部加载</small></div>
    <div class="ucm-node" data-node="task"><strong>提交 Load</strong><small>异步任务</small></div>
    <div class="ucm-node" data-node="error"><strong>失败</strong><small>I/O 或缺块</small></div>
    <div class="ucm-node" data-node="report"><strong>上报</strong><small>invalid block ids</small></div>
    <div class="ucm-node" data-node="truncate"><strong>截断边界</strong><small>回到最长有效前缀</small></div>
    <div class="ucm-node" data-node="reschedule"><strong>重新调度</strong><small>重算缺失 token</small></div>
    <div class="ucm-node" data-node="policy"><strong>策略差异</strong><small>recompute / fail</small></div>
  </div>
  <div class="ucm-flow__steps">
    <div class="ucm-step" data-step data-active="hit,task"><strong>1. 命中并提交任务</strong><p>Scheduler 生成加载计划，Worker 调用 <code>load_data</code>。任务提交成功只代表进入队列，不代表读取成功。</p></div>
    <div class="ucm-step" data-step data-active="error"><strong>2. 等待时发现失败</strong><p><code>wait</code> 抛出错误或返回失败状态。常见原因包括 GC 竞态、文件读取错误、后端不可用、NFS 不可见或 rank 分片缺失。</p></div>
    <div class="ucm-step" data-step data-active="report"><strong>3. Worker 上报无效块</strong><p>Connector 记录 request 和 block id，并通过 Worker metadata 汇总到 Scheduler。RankConsistency 同时标记跨 rank 缺失块。</p></div>
    <div class="ucm-step" data-step data-active="truncate"><strong>4. 截断计算边界</strong><p>Scheduler 将请求的 <code>num_computed_tokens</code> 回退到第一个失败块之前，保留仍有效的最长前缀。</p></div>
    <div class="ucm-step" data-step data-active="reschedule"><strong>5. 重新调度重算</strong><p>请求被重新调度，缺失 token 由引擎计算。输出仍可与完整计算一致，只是本次 TTFT 变差。</p></div>
    <div class="ucm-step" data-step data-active="policy"><strong>6. 策略差异</strong><p>PP 场景建议 <code>kv_load_failure_policy="recompute"</code>；默认 <code>fail</code> 可能让竞态直接结束请求。Hybrid 多 KV group 不支持 recompute，需使用默认 fail。</p></div>
    <div class="ucm-step" data-step data-active="policy"><strong>7. 不使用半成品</strong><p>失败块不会进入 Attention 输入，也不会被当作已加载数据。Dump 失败则只影响未来复用，本次输出不受影响。</p></div>
  </div>
</div>

## KV 复用如何提升 TTFT 与吞吐

外部命中把 Prefill 的一部分计算替换为 I/O。对长上下文和高重复率负载，计算通常远贵于读取，因此收益主要体现在 TTFT 和系统吞吐上。

粗略估算：

```text
命中节省计算 ≈ 2 × active_params × hit_tokens
读取数据量 ≈ hit_tokens × bytes_per_token
收益条件   ≈ 计算节省时间 > 查询 + 排队 + 存储 + H2D + 同步时间
```

| 指标 | 变化来源 | 典型现象 |
| --- | --- | --- |
| TTFT | Prefill token 减少，外部加载替代重复计算 | 命中越高、上下文越长，收益越明显 |
| 吞吐 | Prefill 占用时间缩短，单位时间完成更多请求 | 高并发下收益放大 |
| TPOT | Decode 本身不因前缀命中大幅减少 | 通常持平或略有开销 |
| HBM 命中率 | 外部层承接被驱逐前缀 | HBM 击穿后 UCM 仍可提供命中 |
| 稳定性 | 写盘和读盘有健康熔断与回退 | 后端异常不等于模型输出错误 |

在 GLM-5.3、A2-8 机、PD 分离、65536 输入、512 输出、预埋率 90% 的测试中，200 请求工况下 HBM prefix hit rate 为 0，PC+UCM external hit rate 为 89.82%；TTFT 从 219.72 秒降至 125.64 秒，单卡吞吐从 265.63 TPS 升至 449.98 TPS，TPOT 仅从 41.2ms 略升至 42.5ms。该结果说明 UCM 在 HBM 被击穿时仍能维持外部命中，但具体收益取决于模型、存储和负载。

## 什么数据链路更适合 UCM

UCM 的读路径是带宽密集型，网络和存储的关键不是“能通”，而是低延迟、高带宽、低抖动，并且不与模型并行通信争抢。

| 链路类型 | 适合程度 | 原因 |
| --- | --- | --- |
| 本地 NVMe / SSD | 最适合 | 带宽高、延迟低、不依赖网络 |
| NFS over RDMA | 适合共享部署 | 跨节点可见，延迟和带宽优于普通 TCP NFS |
| 普通 NFS | 可用但需压测 | 抖动和元延迟会直接影响 TTFT |
| 与 NCCL/HCCL 共享网络 | 不建议 | 模型并行、P/D 传输和缓存 I/O 互相干扰 |
| 高延迟 WAN 共享盘 | 不建议 | 读 KV 可能慢于重新计算 |
| 多路径多后端 | 视配置而定 | 可提高容量和可用性，但需统一 GC 归属 |

容量规划时可以先算带宽需求：

```text
required_read_bandwidth
  ≈ external_hit_bytes / target_TTFT_budget
```

如果 20GB 的命中 KV 希望在 1 秒内进入 HBM，读链路至少要提供 20GB/s 的有效带宽，还要扣除排队、打开文件、元数据和 H2D 开销。写链路同样要评估并发 dump 带宽，否则缓存预热会滞后于请求流量。

## 什么时候不需要 UCM

UCM 不是越多越好。它增加哈希、调度元数据、I/O、Host 内存和运维复杂度。以下情况通常可以先用引擎原生 HBM Prefix Cache：

1. **HBM 容量足够。** 当前并发下活跃的可复用前缀工作集能放进 KV 池，并且没有频繁驱逐。
2. **请求重复率低。** 一次性批处理、随机 prompt、无系统模板或多轮历史，外部命中率无法覆盖开销。
3. **上下文很短。** 少量块的加载开销可能高于重算，TTFT 改善有限。
4. **不需要跨进程或跨实例。** 服务不重启、不多副本、不做 PD 分享，HBM 缓存已能满足。
5. **存储或网络不可靠。** 外部层持续熔断时只会增加错误和观测成本，不如先修复链路。

HBM 是否够，可以用这个下界判断：

```text
HBM_prefix_working_set
  ≈ concurrent_unique_prefix_tokens × bytes_per_token

HBM_KV_budget
  ≈ total_HBM × gpu_memory_utilization
      - model_weights
      - activations_and_runtime_reserve
```

如果 `HBM_prefix_working_set` 明小于 `HBM_KV_budget`，通常不需要 UCM；如果接近或超过，或者需要在重启和多实例间保留，就值得引入外部层。

## 外部存储容量怎么配置

按业务周期估算，而不是按磁盘大小随手填。用户常用的近似公式是：

```text
storage_bytes
  ≈ requests_per_cycle
    × average_request_prefix_tokens
    × bytes_per_token
    × (1 + metadata_and_gc_margin)
```

这里的 cycle 可以是一个任务、一个会话、一个工作日或一个缓存保留窗口。公式是上界：如果多个请求共享同一段系统提示或项目上下文，共享前缀只应计一次；如果会话不断追加历史，则要按新增 token 估算。

更准确的表达是：

```text
storage_bytes
  ≈ unique_prefix_tokens × bytes_per_token
    + metadata_and_gc_margin
```

配置建议：

1. `posix_capacity_gb` 不要等于文件系统总容量，给日志、临时文件和其他租户留 10% 到 20% 余量。
2. 默认 70% 触发 GC，如果写入很快、GC 跟不上，可以提高并发或降低触发阈值。
3. 多实例共享目录时只保留一个 GC owner。
4. Host Cache 只需覆盖热工作集，不是 SSD 的完整镜像；容量过大反而挤占运行时内存。
5. 用 [KV Cache 计算器](../toolkit/kv-cache-calculator.md)先估模型侧，再结合请求周期估外部层。

## 一句话总结

`Cache|Posix` 的本质是把“重复 Prefill 计算”换成“可恢复的 KV 字节流”。当重复前缀超出 HBM、请求跨进程或跨实例复用、存储链路足够快时，它能显著降低 TTFT 并提升吞吐；当 HBM 已经装下活跃前缀或外部读取慢于计算时，UCM 只会带来额外复杂度。

进一步阅读：

- [请求生命周期](../developer-guide/request-lifecycle.md)
- [缓存工作原理](../developer-guide/capability-principles.md)
- [文件系统流水线](../developer-guide/cache-configuration/pipeline.md)
- [PD 集成原理](../developer-guide/pd-integration.md)
- [指标参考](../user-guide/observability/metrics-reference.md)

<style>
.ucm-flow {
  margin: 28px 0;
  padding: 18px;
  border: 1px solid rgba(120,137,141,.35);
  border-radius: 8px;
  background: #fff;
  color: #17242b;
}
.ucm-flow__header { display: flex; flex-wrap: wrap; gap: 12px; align-items: center; justify-content: space-between; }
.ucm-flow__header h3 { margin: 0; font-size: 19px; }
.ucm-flow__controls { display: flex; gap: 8px; }
.ucm-btn {
  min-height: 34px;
  padding: 6px 12px;
  border: 1px solid rgba(120,137,141,.55);
  border-radius: 4px;
  background: #fff;
  color: #17242b;
  font: inherit;
  font-size: 14px;
  cursor: pointer;
}
.ucm-btn--primary { border-color: #007d70; background: #007d70; color: #fff; }
.ucm-btn:disabled { opacity: .45; cursor: default; }
.ucm-btn:focus-visible { outline: 3px solid rgba(0,125,112,.25); outline-offset: 2px; }
.ucm-flow__progress { font-size: 13px; color: #55676e; }
.ucm-flow__diagram {
  display: grid;
  grid-template-columns: repeat(5, minmax(150px, 1fr));
  gap: 10px;
  margin-top: 16px;
}
.ucm-node {
  min-height: 76px;
  padding: 10px;
  border: 1px solid rgba(120,137,141,.45);
  border-radius: 5px;
  background: #f7faf9;
}
.ucm-node strong { display: block; font-size: 14px; }
.ucm-node small { display: block; margin-top: 3px; font-size: 12px; color: #55676e; line-height: 1.35; }
.ucm-node.is-active {
  border-color: #007d70;
  background: #dff3ef;
  box-shadow: inset 0 0 0 1px rgba(0,125,112,.25);
}
.ucm-flow__steps { margin-top: 16px; }
.ucm-step { display: none; padding: 14px; border: 1px solid rgba(120,137,141,.35); border-radius: 5px; background: #f7faf9; }
.ucm-step.is-active { display: block; }
.ucm-step strong { display: block; margin-bottom: 6px; font-size: 16px; }
.ucm-step p { margin: 0; font-size: 15px; line-height: 1.65; }
.ucm-step code { background: #e5efec; color: #16443d; }
@media (max-width: 960px) {
  .ucm-flow__diagram { grid-template-columns: repeat(3, minmax(140px, 1fr)); }
}
@media (max-width: 640px) {
  .ucm-flow { padding: 13px; }
  .ucm-flow__diagram { grid-template-columns: repeat(2, minmax(130px, 1fr)); }
  .ucm-flow__controls { width: 100%; }
  .ucm-btn { flex: 1; }
}
</style>

<script>
(function () {
  "use strict";

  function render(flow, index) {
    var steps = flow.querySelectorAll(".ucm-step");
    if (!steps.length) return;
    index = Math.max(0, Math.min(index, steps.length - 1));

    steps.forEach(function (step, stepIndex) {
      step.classList.toggle("is-active", stepIndex === index);
    });

    var active = steps[index].getAttribute("data-active") || "";
    var activeNames = new Set(active.split(",").map(function (name) {
      return name.trim();
    }).filter(Boolean));

    flow.querySelectorAll(".ucm-node").forEach(function (node) {
      node.classList.toggle("is-active", activeNames.has(node.getAttribute("data-node")));
    });

    var counter = flow.querySelector("[data-flow-count]");
    if (counter) counter.textContent = (index + 1) + " / " + steps.length;

    var next = flow.querySelector("[data-flow-next]");
    var prev = flow.querySelector("[data-flow-prev]");
    if (next) next.disabled = index === steps.length - 1;
    if (prev) prev.disabled = index === 0;
    flow.dataset.stepIndex = String(index);
  }

  document.querySelectorAll("[data-stepflow]").forEach(function (flow) {
    var index = 0;
    render(flow, index);

    flow.addEventListener("click", function (event) {
      var button = event.target.closest("button");
      if (!button || !flow.contains(button)) return;
      index = Number(flow.dataset.stepIndex || 0);
      if (button.hasAttribute("data-flow-next")) index += 1;
      if (button.hasAttribute("data-flow-prev")) index -= 1;
      if (button.hasAttribute("data-flow-reset")) index = 0;
      render(flow, index);
    });
  });
})();
</script>
