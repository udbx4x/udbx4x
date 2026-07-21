# udbx-viewer 无索引包络缓存 PoC 报告

日期：2026-07-16

## 1. 运行环境

- 运行开始时间：2026-07-16T01:44:20Z
- 报告生成时间：2026-07-16T01:45:59Z
- Go：`go version go1.24.1 darwin/arm64`
- macOS：`26.5.2`
- CPU：`Apple M3 Pro`
- Git commit：`11ff879f5c63b9b458bc7384afc8ba1c1a3d1906`
- 测量次数：每个规模固定 20 次；每个 `(sample,size)` 使用独立 `go test` 进程，`-benchtime=1x`，每个进程只运行一个规模。
- 规模：10,000、50,000、100,000、250,000、500,000。

## 2. 测量方法

- 脚本先在测量进程外生成五个临时 SQLite 夹具。benchmark 进程以 `mode=ro&immutable=1` 只读打开对应规模数据库，不执行夹具写入。
- 夹具表为 `poc_points`，不创建 `idx_poc_points_SmGeometry` 或任何 RTree。每条 `SmGeometry` 使用真实 GAIA Point 编码。
- 每个 benchmark 进程只测量一个规模。`build cold` 前执行 GC/释放空闲页并采集三次当前 RSS 中位数；构建后保持 cache 存活，再以相同方式采集稳定态 RSS。
- `stableRssDeltaMiB` 是构建后稳定态 RSS 减构建前基线，不是进程绝对 RSS；负抖动按 0 计。`externalMaxRssMiB` 是 macOS `/usr/bin/time -l` 记录的该隔离进程绝对峰值，单独报告且不作为增量。
- 缓存容量按 `cap(slice) * unsafe.Sizeof(pocEnvelopeEntry{})` 单独报告。正式预算按经验稳定 RSS charge 计费：每数据集固定约 4 MiB，加每个 capacity entry 约 80 bytes；80 bytes 来自 250k/500k 稳定 RSS P95 斜率拟合。对象数只用于预估 capacity，不作为准入阈值。
- `filter` 复用完整连续缓存，固定视口命中正好 1%。`candidate load` 按 500 个 ID 一批读取完整 geometry，并通过真实 `GaiaGeometryCodec` 解码。
- `cancel` 在扫描达到约 10% 时取消 context，要求返回 `context.Canceled`、不发布残缺缓存，并可继续复用同一单连接数据库。

## 3. 资源策略判定

准入条件：`build cold P95 <= 500 ms`、`filter P95 <= 100 ms`、稳定态 RSS 增量 `P95 <= 32 MiB`、20 次取消均释放资源。当前文件全部包络缓存预算上限保持 64 MiB。

| 规模 | Build cold P50/P95 ms | Build hot P50/P95 ms | Filter P50/P95 ms | Candidate load P50/P95 ms | Cache capacity P50/P95 MiB | 稳定态 RSS 增量 P50/P95 MiB | 外部最大 RSS P50/P95 MiB | Cancel released | 判定 |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|:---:|
| 10,000 | 9.458 / 10.259 | 7.150 / 8.029 | 0.024 / 0.069 | 0.264 / 0.302 | 0.382 / 0.382 | 3.750 / 3.859 | 135.406 / 137.750 | 是 | 通过 |
| 50,000 | 35.379 / 39.524 | 29.202 / 30.608 | 0.105 / 0.395 | 0.629 / 0.747 | 1.907 / 1.907 | 7.391 / 7.703 | 136.438 / 137.938 | 是 | 通过 |
| 100,000 | 60.612 / 65.856 | 52.235 / 53.969 | 0.196 / 0.396 | 1.081 / 1.273 | 3.815 / 3.815 | 11.000 / 11.470 | 136.359 / 137.391 | 是 | 通过 |
| 250,000 | 136.379 / 142.561 | 123.050 / 126.702 | 0.311 / 0.562 | 2.232 / 2.396 | 9.537 / 9.537 | 22.660 / 23.190 | 136.547 / 138.328 | 是 | 通过 |
| 500,000 | 256.573 / 263.279 | 238.357 / 248.009 | 0.833 / 1.712 | 4.100 / 4.287 | 19.070 / 19.070 | 41.780 / 42.340 | 136.359 / 137.578 | 是 | 不通过 |

本机五档中通过的规模：10,000、50,000、100,000、250,000。准入仍由内存预算和实测时延共同决定，不设置对象数硬阈值。

候选 geometry 读取保留 500 ID 分批策略。默认资源策略保持单数据集 32 MiB、当前文件全部包络缓存 64 MiB，并按经验稳定 RSS charge 计费。500,000 档若只看 19.070 MiB raw capacity 可能通过，但约 42.15 MiB 的 RSS charge 与 42.340 MiB 实测 P95 都不能通过 32 MiB 门；拒绝来自资源公式，不是硬编码对象数。

## 4. 机器判定 JSON

`accepted` 只由首次构建、过滤、稳定态 RSS 增量和取消释放四项条件计算；外部最大 RSS 与候选加载时延单独记录。

```json
[
  {
    "size": 10000,
    "buildP95Ms": 10.259,
    "buildHotP95Ms": 8.029,
    "filterP95Ms": 0.069,
    "candidateLoadP95Ms": 0.302,
    "cacheCapacityMiB": 0.382,
    "rssDeltaMiB": 3.859,
    "stableRssDeltaMiB": 3.859,
    "externalMaxRssMiB": 137.75,
    "cancelReleased": true,
    "accepted": true
  },
  {
    "size": 50000,
    "buildP95Ms": 39.524,
    "buildHotP95Ms": 30.608,
    "filterP95Ms": 0.395,
    "candidateLoadP95Ms": 0.747,
    "cacheCapacityMiB": 1.907,
    "rssDeltaMiB": 7.703,
    "stableRssDeltaMiB": 7.703,
    "externalMaxRssMiB": 137.938,
    "cancelReleased": true,
    "accepted": true
  },
  {
    "size": 100000,
    "buildP95Ms": 65.856,
    "buildHotP95Ms": 53.969,
    "filterP95Ms": 0.396,
    "candidateLoadP95Ms": 1.273,
    "cacheCapacityMiB": 3.815,
    "rssDeltaMiB": 11.47,
    "stableRssDeltaMiB": 11.47,
    "externalMaxRssMiB": 137.391,
    "cancelReleased": true,
    "accepted": true
  },
  {
    "size": 250000,
    "buildP95Ms": 142.561,
    "buildHotP95Ms": 126.702,
    "filterP95Ms": 0.562,
    "candidateLoadP95Ms": 2.396,
    "cacheCapacityMiB": 9.537,
    "rssDeltaMiB": 23.19,
    "stableRssDeltaMiB": 23.19,
    "externalMaxRssMiB": 138.328,
    "cancelReleased": true,
    "accepted": true
  },
  {
    "size": 500000,
    "buildP95Ms": 263.279,
    "buildHotP95Ms": 248.009,
    "filterP95Ms": 1.712,
    "candidateLoadP95Ms": 4.287,
    "cacheCapacityMiB": 19.07,
    "rssDeltaMiB": 42.34,
    "stableRssDeltaMiB": 42.34,
    "externalMaxRssMiB": 137.578,
    "cancelReleased": true,
    "accepted": false
  }
]
```

## 5. 原始 benchmark 汇总

| 规模 | 阶段 | ns/op P50 (ms) | ns/op P95 (ms) | B/op P50 | B/op P95 | allocs/op P50 | allocs/op P95 |
|---:|---|---:|---:|---:|---:|---:|---:|
| 10,000 | build cold | 9.458 | 10.259 | 2,480,008 | 2,480,008 | 69,763 | 69,763 |
| 10,000 | build hot | 7.150 | 8.029 | 2,479,896 | 2,479,896 | 69,761 | 69,761 |
| 10,000 | filter | 0.024 | 0.069 | 896 | 896 | 1 | 1 |
| 10,000 | candidate load | 0.264 | 0.302 | 55,944 | 55,944 | 1,010 | 1,010 |
| 10,000 | cancel | 1.757 | 1.976 | 769,288 | 770,696 | 8,773 | 8,776 |
| 50,000 | build cold | 35.379 | 39.524 | 12,406,200 | 12,411,672 | 349,775 | 349,782 |
| 50,000 | build hot | 29.202 | 30.608 | 12,405,784 | 12,411,192 | 349,768 | 349,773 |
| 50,000 | filter | 0.105 | 0.395 | 4,096 | 4,096 | 1 | 1 |
| 50,000 | candidate load | 0.629 | 0.747 | 275,992 | 275,992 | 5,010 | 5,010 |
| 50,000 | cancel | 6.633 | 6.992 | 3,848,408 | 3,849,112 | 44,778 | 44,781 |
| 100,000 | build cold | 60.612 | 65.856 | 24,805,064 | 24,810,520 | 699,777 | 699,783 |
| 100,000 | build hot | 52.235 | 53.969 | 24,804,632 | 24,804,840 | 699,768 | 699,770 |
| 100,000 | filter | 0.196 | 0.396 | 8,192 | 8,192 | 1 | 1 |
| 100,000 | candidate load | 1.081 | 1.273 | 552,048 | 552,048 | 10,030 | 10,030 |
| 100,000 | cancel | 13.842 | 14.460 | 7,687,096 | 7,688,984 | 89,778 | 89,785 |
| 250,000 | build cold | 136.379 | 142.561 | 62,001,672 | 62,007,240 | 1,749,779 | 1,749,786 |
| 250,000 | build hot | 123.050 | 126.702 | 62,001,096 | 62,001,352 | 1,749,767 | 1,749,770 |
| 250,000 | filter | 0.311 | 0.562 | 20,480 | 20,480 | 1 | 1 |
| 250,000 | candidate load | 2.232 | 2.396 | 1,380,216 | 1,380,216 | 25,090 | 25,090 |
| 250,000 | cancel | 33.536 | 34.459 | 19,204,120 | 19,206,856 | 224,778 | 224,785 |
| 500,000 | build cold | 256.573 | 263.279 | 124,004,104 | 124,009,688 | 3,499,779 | 3,499,786 |
| 500,000 | build hot | 238.357 | 248.009 | 124,003,544 | 124,003,704 | 3,499,767 | 3,499,769 |
| 500,000 | filter | 0.833 | 1.712 | 40,960 | 40,960 | 1 | 1 |
| 500,000 | candidate load | 4.100 | 4.287 | 2,760,496 | 2,760,496 | 50,190 | 50,190 |
| 500,000 | cancel | 66.048 | 68.757 | 38,410,376 | 38,415,592 | 449,787 | 449,795 |

原始逐次输出和临时夹具在报告原子发布后删除，不进入仓库。
