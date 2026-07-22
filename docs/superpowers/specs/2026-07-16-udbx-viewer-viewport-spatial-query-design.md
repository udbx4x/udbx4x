# udbx-viewer 视口驱动的大数据空间预览与查询设计

日期：2026-07-16

状态：已实现并完成 macOS packaged 验收

状态依据：Go 包络缓存 PoC 见 [PoC 报告](../reports/2026-07-16-udbx-viewer-envelope-cache-poc.md)；打包运行与人工验收证据分类见 [验收报告](../reports/2026-07-16-udbx-viewer-viewport-spatial-query-acceptance.md)。2026-07-20 评审修复后的 universal app 已完成三场景各 cold 5 + warm 5 共 30 轮重跑，确定性陈旧结果、`rendercomplete`、canvas 非空像素和 pending 清空门禁全部通过；2026-07-22 已对同一 packaged app 完成人工 Smoke Test，覆盖 `weibo` 视口更新、县级行政区划面选择定位、`SampleData.udbx` 多图层操作和快速缩放。

## 1. 背景

`udbx4go-viewer` 第一阶段已经支持本地只读 UDBX 浏览、多图层空间预览、属性表分页、地图点选与表格行选联动。当前空间预览仍是有上界的首次加载：Viewer 按 `SmID` 读取前 N 条空间对象，再把结果一次性送入 OpenLayers。这个方式可以控制内存，但不能完整浏览超过预览上限的大数据集。

现有实现已经具备部分接口基础：

- OpenLayers adapter 可以计算当前视口范围。
- `SpatialPreviewRequestDTO` 已定义可选 `viewport` 字段。
- Viewer 设置包含要素上限和顶点预算。
- 图层、要素选择和属性表使用 `datasetName + SmID` 联动。

关键缺口是：

- OpenLayers 当前监听中心和分辨率连续变化，不是稳定的 `moveend` 查询时机。
- Viewer Go 后端没有使用 `viewport`。
- `udbx4go.QueryOptions` 只支持 ID、Limit 和 Offset，没有空间范围查询。
- 数据集范围由前 N 条预览对象聚合，不能代表完整数据集声明范围。
- 没有处理迟到请求、多图层查询合并、无空间索引降级和包络缓存资源预算。

真实样本证据：

- `henan.udbx/weibo` 包含 469,308 个点，物理表为 `henan_P`，存在 `idx_henan_P_SmGeometry` RTree。
- `henan.udbx/公路` 也存在 RTree。
- “县级行政区划”等多数中小数据集没有 RTree。
- `SmRegister` 提供 `SmLeft`、`SmBottom`、`SmRight`、`SmTop` 数据集声明范围。
- GAIA Geometry 头部包含 MBR，可以在不解码完整几何的情况下读取包络。

因此，视口查询必须下沉到 SDK，优先使用真实 RTree，并为无索引数据集提供受资源预算约束的包络缓存回退。不得在前端全量读取后裁剪，也不得由 Viewer 复制 UDBX SQL、索引或二进制解析逻辑。

## 2. 目标

本阶段目标：

1. 让点、线、面数据集按 OpenLayers 当前视口加载，而不是固定读取前 N 条。
2. 对已有 RTree 的大数据集提供稳定、低延迟的 MBR 相交查询。
3. 对无 RTree 的数据集，在时间和内存预算允许时构建当前数据源生命周期内的只读包络缓存。
4. 在平移、缩放、多图层、图层隐藏和快速连续操作下，只显示最新视口结果。
5. 保持属性表和地图的双向选择；表格选择视口外对象后仍能定位并高亮。
6. 严格区分 SDK 空间查询与 Viewer 有界预览，避免把非空间采样伪装成视口查询结果。
7. 建立真实样本和打包应用性能验收，使用测量结果校准资源策略。

## 3. 非目标

首期不实现：

- Text 和 CAD 的视口查询；二者继续使用当前有界预览。
- 在线底图、坐标参考系配置或投影转换。
- 精确拓扑谓词，如 `Intersects`、`Contains`、`Within`；首期只保证 MBR 相交。
- 修改源 UDBX 文件或自动创建持久化空间索引。
- 会话级 SQLite TEMP RTree。
- 属性表达式过滤、空间分析、编辑、导出或格式转换。
- 跨进程持久化包络缓存。

## 4. 方案决策

采用 SDK 原生双路径空间查询，并在 Viewer 工具层提供显式预览降级：

1. 已有 RTree 时，使用 RTree 查询候选对象。
2. 没有 RTree 时，先执行包络缓存资源评估；评估通过后读取 GAIA 头部 MBR 并构建内存缓存。
3. 评估或构建超出预算时，SDK 以 `envelope_cache_budget_exceeded` 结束空间查询，不返回视口外对象。
4. Viewer 捕获该原因后，使用 SDK 现有有界列表和按 ID 查询能力生成非空间预览，返回 Viewer 自己的 `bounded_sample` 策略和稳定原因码。

不采用以下方案：

- 前端 RBush：会增加 Wails 传输和前端内存，并把格式查询职责放到工具层。
- 首期构建 TEMP RTree：需要额外的构建进度、取消、生命周期和 SQLite 临时库治理，超出本阶段范围。
- 无条件全表扫描：无法保证大数据集上的交互延迟和资源上限。

## 5. 总体架构

```mermaid
flowchart LR
  OL["OpenLayers moveend"] --> Coordinator["Viewer 查询协调器"]
  Coordinator --> Wails["Wails 空间预览 API"]
  Wails --> SDK["udbx4go 空间查询"]
  SDK --> Detect{"查询能力检测"}
  Detect -->|"RTree 可用"| RTree["RTree MBR 查询"]
  Detect -->|"无 RTree且预算允许"| Cache["GAIA 包络缓存"]
  Detect -->|"预算不允许"| BudgetError["预算错误"]
  RTree --> Result["统一空间查询结果"]
  Cache --> Result
  Result --> Coordinator
  BudgetError --> Wails
  Wails --> Sample["Viewer 有界预览降级"]
  Sample --> Coordinator
  Coordinator --> Source["原子替换 OpenLayers Source"]
```

职责边界：

- `udbx4spec` 定义空间范围、MBR 相交语义、SDK 查询策略、截断语义和错误原因码；`bounded_sample` 不属于 SDK 空间查询策略。
- `udbx4go` 负责数据集范围、RTree 探测、标识符安全、GAIA MBR 解析、包络缓存和候选要素读取。
- Viewer Go 后端负责 Wails DTO、Viewer 设置预算和 SDK 结果映射。
- React 查询协调器负责视口稳定、防抖、请求合并、迟到结果丢弃和图层状态。
- OpenLayers adapter 负责 `moveend`、视口计算、Source 更新、选择样式和范围定位。

## 6. 规范与公共模型

重要公开能力先进入 `udbx4spec`。建议统一模型：

```text
BoundingBox
  minX: number
  minY: number
  maxX: number
  maxY: number

SpatialQueryOptions
  bounds: BoundingBox
  limit: integer
  requiredIds: integer[]

SpatialQueryResult
  features: Feature[]
  queriedBounds: BoundingBox
  strategy: rtree | envelope_cache
  hasMore: boolean
  degradedReason?: SpatialQueryReason
```

语义：

- `bounds` 必须包含有限数值，并满足 `minX <= maxX`、`minY <= maxY`。
- 空间过滤使用要素 MBR 与查询 MBR 相交：`feature.maxX >= query.minX`、`feature.minX <= query.maxX`、`feature.maxY >= query.minY`、`feature.minY <= query.maxY`。
- 查询读取 `limit + 1` 个视口候选；多出的 1 条只用于计算 `hasMore`，不会进入 `features`。
- `requiredIds` 是少量必含对象 ID。它们在存在时追加到普通 Limit 结果之后，避免选中对象因排序、截断或暂时位于视口外而消失。
- `features` 明确定义为“视口 MBR 匹配集合与 `requiredIds` 对象集合的去重并集”。除显式 `requiredIds` 外，每个返回对象都必须与 `queriedBounds` 相交。
- `hasMore` 只描述视口 MBR 匹配集合，不计算 `requiredIds`；必含对象不占用普通 `limit`。Viewer 首期只携带当前单选对象 ID。
- `strategy` 和 `degradedReason` 是结果事实，不由前端根据对象数猜测。
- `QuerySpatial` 不得因为资源预算改变空间结果语义。无法建立完整包络缓存时返回带稳定原因码的错误；Viewer 是否继续展示非空间样本属于工具层决策。
- 首期不返回精确命中总数，因为大范围 `COUNT` 会增加不必要成本。

公共 API 变更必须同步更新 `udbx4spec` 参考类型、Go API 文档和兼容性矩阵。Java、TypeScript 的实现状态必须显式记录，不得让同名类型出现不同语义。

## 7. 数据集范围与查询能力

SDK 从 `SmRegister.SmLeft/SmBottom/SmRight/SmTop` 读取数据集声明范围，并放入 `DatasetInfo` 或等价空间元数据对象。

处理规则：

- 四个值有效且范围非空时，用于首次图层定位。
- 元数据缺失、非有限或左右/上下颠倒时，不伪造完整范围；Viewer 可以退回当前预览范围，并显示范围不可用状态。
- 声明范围用于定位，不作为单个要素精确范围来源。

SDK 查询能力检测至少验证：

1. 数据集类型为首期支持的 Point、Line、Region 及对应 Z 类型。
2. `geometry_columns` 的物理表和几何列与注册信息一致。
3. `spatial_index_enabled` 声明为启用。
4. `idx_<table>_<geometry>` 实际存在且是包含 `pkid/xmin/xmax/ymin/ymax` 的 RTree 虚表。

只有物理数据表、业务 ID 列和几何列均存在且注册信息一致时，能力对象才可声明包络缓存 fallback 可用。RTree 不可用不等于 fallback 必然可用。

元数据声明有索引但实际表缺失或结构不符时，不执行拼接 SQL，也不直接报崩溃；该数据集进入无索引资源评估，并返回可诊断信息。

所有物理表名、几何列名和索引名必须通过 SDK 的 SQLite 标识符引用函数处理。查询值必须使用参数绑定。不得把数据集名直接拼入 SQL。

## 8. RTree 查询路径

RTree 路径执行：

1. 使用规范 MBR 相交条件查询 RTree 的 `pkid`。
2. 以稳定顺序读取最多 `limit + 1` 个候选。
3. 使用候选 rowid/SmID 从数据表批量读取完整要素。
4. 解码 GAIA Geometry，并转换为统一 `Feature`。
5. 合并当前 `requiredIds` 对应对象并去重。

RTree 只用于候选过滤。若索引包络与实际几何不一致，首期不做完整几何精确相交复核；这是 MBR 查询语义的一部分。损坏或无法解码的候选几何返回明确格式错误，不能被当作空结果。

## 9. 无索引包络缓存路径

包络缓存只服务当前打开的 `DataSource`，不写入数据库。缓存条目使用连续、无指针或低开销结构保存：

```text
EnvelopeEntry
  id
  minX
  minY
  maxX
  maxY
```

构建过程：

1. 根据对象数和实测条目大小做初步内存估算。
2. 估算不满足单数据集或全局预算时不开始扫描，并以 `envelope_cache_budget_exceeded` 结束 SDK 空间查询。
3. SQL 只读取 `SmID` 和 GAIA 头部所需字节，不把完整几何传入 Go。
4. 校验 GAIA 起始标记、字节序、长度和四个 MBR 数值。
5. 持续检查上下文截止时间和实际缓存占用。
6. 任一预算超限、取消或格式错误时丢弃未完成缓存；残缺缓存永不参与查询。
7. 构建成功后，后续视口查询先过滤缓存 ID，再批量读取完整要素。

缓存治理：

- 单数据集初始内存目标为不超过 32 MiB。
- 当前文件全部包络缓存初始总目标为不超过 64 MiB。
- 切换或关闭文件时同步释放所有缓存。
- 首期不跨文件复用，也不写磁盘。
- 若多个图层竞争全局预算，已有活跃可见图层优先；新缓存无法获得预算时返回预算错误，不驱逐正在使用的缓存。Viewer 可以在工具层继续显示明确标识的有界预览。

32/64 MiB 是 PoC 初始资源目标，不是格式规则，也不是未经测量的最终常量。

## 10. PoC 与资源策略校准

Go 侧 PoC 已完成，完整报告见 [2026-07-16-udbx-viewer-envelope-cache-poc.md](../reports/2026-07-16-udbx-viewer-envelope-cache-poc.md)。PoC 隔离测量代码提交为 `11ff879f5c63b9b458bc7384afc8ba1c1a3d1906`。

实测机器：

- macOS `26.5.2`。
- Apple M3 Pro。
- Go `1.24.1 darwin/arm64`。
- 每个规模固定 20 次，每个 `(sample,size)` 使用独立 `go test` 进程，`-benchtime=1x`，每个进程只运行一个规模。

PoC 使用临时 SQLite `poc_points` 表，不创建 RTree，不读取、删除、关闭或修改 `data/henan.udbx` 的任何索引。脚本先在 benchmark 进程外预生成五个夹具；每个测量进程以只读 immutable 模式打开单个规模数据库，因此夹具写入和其他规模的堆分配不会污染构建前 RSS 基线。`SmGeometry` 使用真实 GAIA Point 编码；包络构建只读取 `SmID` 和 43 字节 GAIA header。

构建前执行 GC 和空闲页释放，再采集三次当前 RSS 的中位数。构建后保持完整 cache 存活，以相同方式采集稳定态 RSS。稳定态 RSS 增量是构建后稳定态 RSS 减构建前基线；外部最大 RSS 是 `/usr/bin/time -l` 记录的隔离进程绝对峰值，两者分栏报告，绝对 RSS 不作为增量。

实测 P95：

| 规模 | Build cold | Build hot | Filter | Candidate load | Cache capacity | 稳定态 RSS 增量 | 外部最大 RSS | Cancel released | 判定 |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|:---:|
| 10,000 | 10.259 ms | 8.029 ms | 0.069 ms | 0.302 ms | 0.382 MiB | 3.859 MiB | 137.750 MiB | 是 | 通过 |
| 50,000 | 39.524 ms | 30.608 ms | 0.395 ms | 0.747 ms | 1.907 MiB | 7.703 MiB | 137.938 MiB | 是 | 通过 |
| 100,000 | 65.856 ms | 53.969 ms | 0.396 ms | 1.273 ms | 3.815 MiB | 11.470 MiB | 137.391 MiB | 是 | 通过 |
| 250,000 | 142.561 ms | 126.702 ms | 0.562 ms | 2.396 ms | 9.537 MiB | 23.190 MiB | 138.328 MiB | 是 | 通过 |
| 500,000 | 263.279 ms | 248.009 ms | 1.712 ms | 4.287 ms | 19.070 MiB | 42.340 MiB | 137.578 MiB | 是 | 不通过 |

资源策略据此锁定：

- 默认单数据集包络缓存预算为 32 MiB。
- 当前文件全部包络缓存总预算为 64 MiB。
- raw 缓存容量按 `cap(slice) * unsafe.Sizeof(entry)` 单独报告，不直接作为预算 charge。正式预算按 PoC 拟合的经验稳定 RSS 模型计费：每数据集固定约 4 MiB，加每个 capacity entry 约 80 bytes；80 bytes 来自 250k/500k 稳定 RSS P95 斜率。构建前、增长峰值和发布账本都使用同一 charge 模型。
- 对象数只用于构建前容量估算；实际准入必须同时满足单数据集预算、文件总预算和上下文时限，不能形成固定对象数硬阈值。
- 10,000、50,000、100,000 和 250,000 档通过。500,000 档虽然构建和过滤时延通过，且仅看 19.070 MiB raw capacity 可能通过，但经验 RSS charge 约 42.15 MiB、稳定态 RSS 增量 P95 为 42.340 MiB，均超过单数据集 32 MiB 目标，因此在 SQL 扫描前按资源公式拒绝。
- 对象数不转化为硬阈值：正式实现用对象数预估初始 capacity，再按固定 charge、每 capacity entry charge、文件总预算和时限动态准入。预算不满足时 SDK 返回预算错误，Viewer 再进入有界预览降级；已有 RTree 路径继续正常使用。
- 包络 header 使用单个 `rows` 流式读取，不采用 `LIMIT/OFFSET` 分页。候选完整 geometry 按 500 个 ID 分批读取和真实 codec 解码，以约束 SQLite 参数数量、rows 生命周期和峰值分配。
- 取消在约 10% 扫描后触发，20 次均返回 `context.Canceled`、未发布残缺缓存，并可在 1 秒内复用同一单连接数据库。

准入验收条件保持为首次构建 `P95 <= 500 ms`、内存过滤 `P95 <= 100 ms`、单数据集 RSS 增量 `P95 <= 32 MiB`、取消资源释放成功。资源策略属于 SDK/Viewer 配置和性能治理，不进入 UDBX 格式语义。

## 11. Viewer 查询数据流

### 11.1 首次加入图层

1. Viewer 获取空间摘要、数据集声明范围和查询能力。
2. 图层进入加载状态，但不清空地图其他图层。
3. 地图按有效的完整声明范围执行首次 `fit`。
4. `fit` 完成触发 `moveend`。
5. 查询协调器对当前稳定视口发起首次查询。
6. 结果返回后原子替换该图层的 OpenLayers Source。

查询范围在当前视口四周扩展约 15%，降低小幅平移造成的重复查询。扩展比例是 Viewer 交互策略，需在打包应用中验证，不进入 SDK 或格式规范。

### 11.2 平移和缩放

OpenLayers 只在 `moveend` 产生稳定视口。查询协调器执行 100 ms 防抖。

每个图层维护：

- 当前已应用版本。
- 当前执行中的请求。
- 最新待执行视口。
- 图层可见性和生命周期标识。

Wails 首期不要求强制取消已经进入 Go/SQLite 的查询。协调器采用合并策略：每个图层最多保留一个执行中请求和一个最新待执行视口；连续操作只覆盖待执行视口，不向后端堆积全部中间请求。执行中请求完成后，如果存在更新视口，则丢弃旧结果并立即执行最新请求。

多图层请求使用有上界的并发队列。实现和自动门禁支持候选并发 1/2/3；由于锁屏阻止了真实打包应用候选测量，并发 2/3 没有合格性能证据，最终并发常量保持 1。该值是当前 Viewer 运行策略，不是格式规则。

结果只有同时满足以下条件才可应用：

- 当前文件生命周期标识一致。
- 图层仍存在且可见。
- 图层请求版本仍是最新版本。
- 返回的 `queriedBounds` 与请求一致。

加载期间保留旧 Source。SDK 空间查询成功或 Viewer 有界预览降级成功后一次性替换；查询失败时保留旧图形并更新状态，避免地图闪空。

### 11.3 选择联动

地图点选继续从当前 Source 读取 `datasetName + SmID`，再查询属性。

属性表选择可能指向视口外对象：

1. 按 SmID 查询属性和对象 BBox。
2. OpenLayers 按对象 BBox 定位。
3. 新视口触发自动范围查询。
4. 请求携带当前 `requiredIds`。
5. 新 Source 包含并高亮选中对象。

如果对象不存在、几何损坏或 BBox 无效，保留属性表选择并显示定位失败，不把地图缩放到虚构点范围。

## 12. Wails DTO 与响应状态

`LoadSpatialPreview` 必须先使用 `viewport` 调用 SDK 空间查询；只有收到 `envelope_cache_budget_exceeded` 时才执行 Viewer 有界预览。它返回：

- 查询视口。
- 查询策略。
- 是否存在更多对象。
- 降级原因。
- 返回要素数和顶点数。
- 现有采样和顶点预算状态。

Viewer DTO 的预览策略为 `rtree | envelope_cache | bounded_sample`。其中 `bounded_sample` 只表示工具层按稳定 ID 顺序返回的非空间预览：普通对象不承诺与查询视口相交，`hasMore` 描述有界列表集合，`requiredIds` 仍追加且不占普通 `limit`。SDK 的 `SpatialQueryStrategy` 不包含该值。

稳定原因码：

- `invalid_viewport`
- `spatial_index_unavailable`
- `envelope_cache_budget_exceeded`
- `query_timeout`
- `corrupt_geometry`
- `unsupported_dataset_kind`

前端不能通过中文错误文本判断逻辑。原因码控制状态，中文文本只负责展示。

## 13. 界面与交互

每个图层只显示必要状态：

- “加载当前范围”
- “当前范围 1,000+ 个对象，请继续放大”
- “无空间索引，显示有界预览”
- “当前范围加载失败”

查询状态使用图层行和地图区域现有轻量提示，不新增阻塞弹窗。旧图形在查询期间保持可见。高级预览统计可以显示查询策略、查询耗时、返回对象数、顶点数和降级原因，普通模式不长期展示内部技术信息。

## 14. 错误处理

- 非法视口在进入 SQL 前拒绝。
- RTree 声明和实际结构不一致时进入无索引评估。
- 包络缓存超预算时丢弃未完成缓存，SDK 返回预算错误；Viewer 单独执行有界预览并标记降级状态。
- 单图层失败不影响其他图层。
- 隐藏或移除图层的迟到结果静默丢弃。
- 损坏 GAIA 头和完整几何解码失败必须可诊断。
- 查询失败保留旧地图要素，不把失败表现为空数据。
- 切换文件后，旧文件请求结果不得更新新文件地图。
- 关闭数据源时释放 SQLite rows、查询上下文和包络缓存。

## 15. 测试策略

### 15.1 `udbx4spec`

- BoundingBox 有效性。
- MBR 相交边界条件。
- `hasMore` 的 `limit + 1` 语义。
- `requiredIds` 去重和必含语义。
- 查询策略和原因码枚举。
- `bounded_sample` 不得进入 SDK `SpatialQueryStrategy` 或成功结果。

### 15.2 `udbx4go`

- RTree 能力探测和查询计划。
- 中文物理表名和安全标识符引用。
- RTree 缺失、结构错误和元数据不一致。
- capability 只在数据表、ID 列和几何列均可执行时声明 fallback 可用。
- 无索引包络缓存构建、命中、取消、超预算和释放。
- Little-Endian GAIA 2D/3D Point、Line、Region MBR。
- 非法、截断、非有限 MBR 和损坏完整几何。
- `requiredIds`、去重、稳定排序和 `hasMore`。
- DataSource 切换后缓存和请求生命周期隔离。

### 15.3 Viewer Go

- `viewport` 被传入 SDK，而不是忽略。
- 数据集声明范围映射。
- 查询策略、降级原因、`hasMore` 和顶点预算映射。
- SDK 预算错误转换为 Viewer `bounded_sample`，并保留 `requiredIds`。
- 非空间、Text、CAD 和错误原因码。

### 15.4 React/OpenLayers

- `moveend + 100 ms` 防抖。
- 一个执行中请求加一个最新待执行视口的合并行为。
- 旧请求不覆盖新视口。
- 隐藏、移除和切换文件后不应用迟到结果。
- 查询期间保留旧 Source，成功后原子替换。
- 查询失败保留旧图形并显示状态。
- 属性表选择视口外对象后定位、高亮和必含 ID。
- 多图层独立状态和有界并发。

### 15.5 真实样本与打包应用

- `henan.udbx/weibo`：验证 469,308 点的 RTree 视口查询。
- `henan.udbx/县级行政区划`：验证无索引路径和资源评估。
- `SampleData.udbx`：验证点、线、面多图层、显隐、移除和双向选择无回归。
- 连续平移和缩放：通过 benchmark 专用确定性响应门控制造“旧请求执行中又产生新视口”，验证旧结果确实被丢弃、最终范围严格等于最新请求、无请求堆积和无持续内存增长。
- 无白屏门禁等待 OpenLayers `rendercomplete`，并检查无底图场景中地图 canvas 存在非透明要素像素；仅有 VectorSource 对象不算渲染成功。

打包应用初始性能目标：

- RTree 后端视口查询热运行 `P95 <= 100 ms`。
- 从 `moveend` 到地图更新热运行 `P95 <= 300 ms`。
- 包络缓存和多图层连续操作满足已校准的 RSS 预算。

性能结果只在同一机器、同一系统、同一样本和同一构建条件下比较。

### 15.6 当前验收状态

截至 2026-07-21 最终合并后：

- SDK、Viewer Go、React/OpenLayers、真实样本自动测试、race、前端构建、规范契约和 JSON 校验全部通过；前端为 `215/215`，规范契约为 `22/22`。
- SDK `bounded_sample` 契约冲突已修正为 Viewer 私有降级；packaged benchmark 已确定性制造陈旧结果并验证 canvas 非空像素。
- macOS `.app` production universal 构建完成三场景各 cold 5 + warm 5 共 30 轮最终重跑，全部 `status=passed`，最终并发为 1。
- 人工验收第 1 至 4 项为真实 GUI 操作；第 5 项为自动化故障注入；第 6 项为真实文件切换加自动化生命周期验证。长期文档必须准确区分证据类型。
- 规范 PR `udbx4spec#6` 和实现 PR `udbx4go#2` 已按依赖顺序合并，Go `main` 合并后 CI 成功。

最终结论以验收报告记录的新构建、原始结果目录和应用 SHA256 为准；后续发布候选仍需执行可追溯人工 smoke test，不得把自动证据改写为人工证据。

## 16. 实施边界与顺序

正式实施前必须先把已完成的 `codex/viewer-macos-performance-acceptance` 分支集成到 `udbx4go/main`，因为本设计依赖其中的打包应用基准和 CAD/Text 分类修复。

之后按以下顺序推进：

1. Go 侧包络缓存 PoC 和资源策略校准。
2. `udbx4spec` 空间查询公共语义，明确 SDK 成功结果只含视口匹配对象。
3. `udbx4go` 数据集范围、能力探测和双路径查询；预算不足返回稳定错误。
4. Viewer Go DTO、预算错误到有界预览的降级与错误状态。
5. React 查询协调器和 OpenLayers `moveend` 集成。
6. 真实样本自动门禁、打包验收编排和最终 packaged 重跑已完成；人工证据按验收报告分类保留，发布候选另执行人工 smoke test。

每一阶段必须先有失败测试，再实现最小能力。PoC 结论应先回写本设计或性能报告，再固定默认预算。

## 17. 验收标准

- 点、线、面图层按稳定视口查询，不再固定显示前 N 条。
- `weibo` 通过真实 RTree 查询，不读取全量几何到前端。
- 无索引数据集按资源预算进入包络缓存；预算不足时 SDK 不返回伪空间结果，Viewer 进入明确标识的有界预览降级，不执行不可控扫描。
- 快速连续平移缩放只应用最新视口结果。
- 多图层查询不会无限堆积后端请求。
- 当前视口超过上限时显示 `hasMore` 提示。
- 表格选择视口外对象后可以定位并高亮。
- 查询失败、图层移除和文件切换不会导致白屏或旧结果回写。
- 源 UDBX 文件保持只读，不创建持久化索引或缓存。
- Go、Viewer、React/OpenLayers 和规范自动门禁通过；打包应用必须确定性验证旧结果丢弃和 canvas 非空像素。真实样本轮次、并发候选、最终重跑及按证据类型记录的六项验收通过后，才可标记完整验收。
