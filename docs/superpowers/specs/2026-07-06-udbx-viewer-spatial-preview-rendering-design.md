# udbx4go-viewer 空间预览渲染架构选型设计

日期：2026-07-06

## 背景

`udbx4go-viewer` 当前定位是只读 UDBX 桌面查看器，基于 Wails v2、React、TypeScript 和 `udbx4go` SDK。现有能力包括打开 `.udbx` 文件、列出数据集、分页查看记录、显示错误状态和关闭文件时释放 `DataSource`。

参考 GDB Previewer 的演进方向，空间预览不应作为临时 Canvas 小功能追加，而应从一开始建立可长期演进的地图渲染基础。空间预览后续会影响坐标系处理、要素抽样、表图联动、底图接入、性能边界、测试方式和工具生态分工。

本设计只评估空间预览渲染架构和 PoC 验收标准，不在 viewer 中实现编辑、保存、格式转换或投影变换。

## 目标

- 为 `udbx4go-viewer` 建立面向高性能空间预览的技术路线。
- 比较 OpenLayers WebGL、MapLibre GL JS、MapLibre + deck.gl 三类方案。
- 定义 renderer adapter 边界，避免把具体地图框架 API 泄漏到 viewer 业务层。
- 定义后端空间预览服务契约，确保数据读取仍通过 `udbx4go` SDK。
- 明确 PoC 验收标准，后续以真实 `.udbx` 样本和合成大数据样本验证。

## 非目标

- 不实现属性编辑、文件保存、格式转换、导出或投影变换。
- 不直接在前端解析 SQLite 系统表、GAIA、GeoText 或 CAD BLOB。
- 不默认接入在线底图作为第一阶段依赖。
- 不把某个地图框架确定为不可替换的长期唯一实现。

## 约束

- viewer 必须依赖 `udbx4go` 公开 API 读取 UDBX。
- 空间数据能力不足时，应先扩展 `udbx4spec` 和 `udbx4go`，再让 viewer 消费。
- 空间预览必须支持无底图模式，尤其是 SRID 缺失、本地坐标或投影信息不完整的数据。
- 大数据预览必须有明确上限、抽样、简化或瓦片化策略，不能一次性向前端发送完整图层。
- 表格和地图联动必须以稳定要素 ID 为核心，UDBX 场景优先使用 `SmID`。
- Wails 桌面环境需要支持离线打开本地文件，网络底图只能作为增强能力。

## 候选方案

### 方案 A：OpenLayers WebGL

OpenLayers 更接近传统 GIS 工具模型，内置 Map、View、Layer、Source、Feature、Interaction 等概念，并支持 WebGL 矢量图层。

优点：

- GIS 概念完整，适合要素类、图层、投影、选择、高亮和交互。
- 更适合先做无底图空间预览，再逐步接入底图。
- 对非 Web Mercator 场景更友好，便于保留 UDBX 本地坐标的预览语义。
- 与 React 集成时可将地图实例封装在独立组件内，业务层只面对 adapter。

风险：

- 超大数据仍然需要后端抽样、简化或瓦片化。
- 样式系统和底图生态不如 MapLibre 样式规范统一。
- WebGL Vector Layer 的能力边界需要用真实数据压测确认。

适用阶段：

- 推荐作为第一候选 PoC。
- 适合先实现白底空间预览、适配全图、基础缩放平移、要素点击和表图联动。

### 方案 B：MapLibre GL JS

MapLibre GL JS 是 WebGL 地图库，适合基于 style specification、GeoJSON source 和 vector tile source 构建现代 Web 地图。

优点：

- WebGL 渲染和样式规范成熟。
- 后续接入矢量瓦片、在线底图和栅格底图更自然。
- `queryRenderedFeatures` 等能力适合做地图点击拾取和高亮。
- 生态适合构建类 WebGIS 产品界面。

风险：

- 默认思路偏经纬度和 Web Mercator，UDBX 本地坐标、未知 SRID、无底图预览需要额外适配。
- 如果第一阶段直接围绕 MapLibre 数据源设计，容易把 viewer 绑定到 GeoJSON / MVT 表达。
- 对 CAD、Text、Z 值等 UDBX 特有类型需要定义降级显示规则。

适用阶段：

- 适合作为第二候选 PoC。
- 更适合 SRID 明确、需要底图或未来准备输出 MVT 的场景。

### 方案 C：MapLibre + deck.gl

MapLibre 负责地图容器、底图和视图状态，deck.gl 负责高性能专题层、大规模点线面渲染、GPU picking 和高亮。

优点：

- 大规模数据和 GPU 图层能力强。
- 适合后续做高亮、选区、抽样、热力、聚合等高级可视化。
- 与 MapLibre 可组合，能兼顾底图和专题层。

风险：

- 技术栈更重，React、MapLibre、deck.gl 三方状态同步复杂。
- PoC 成本高于 OpenLayers 和纯 MapLibre。
- 对基础 viewer 来说可能过早引入复杂度。

适用阶段：

- 不作为第一阶段默认实现。
- 当 OpenLayers 或 MapLibre 单独方案在大数据渲染、拾取或高亮上无法满足性能目标时，再作为增强路线评估。

## 推荐方向

推荐采用“渲染器无关的数据契约 + 双 PoC 验证”的路线：

1. 第一候选 PoC：OpenLayers WebGL。
2. 第二候选 PoC：MapLibre GL JS。
3. 延伸候选：MapLibre + deck.gl，仅在大规模专题渲染需求明确后进入。

推荐理由：

- `udbx4go-viewer` 首要任务是可靠查看 UDBX，而不是先成为在线底图应用。
- UDBX 可能存在未知 SRID、本地坐标、Text、CAD 和 Z 类型，OpenLayers 的 GIS 模型更贴近这些问题。
- MapLibre 的优势应保留，尤其是未来接入底图、MVT 和现代 Web 地图样式时。
- 通过 adapter 保持可替换性，可以避免早期选型把业务层锁死。

## 架构设计

```text
udbx4go SDK
  |
  v
viewer spatial service
  |-- GetDatasetSpatialSummary(datasetName)
  |-- LoadSpatialPreview(datasetName, request)
  |-- GetFeatureAttributes(datasetName, featureID)
  |
  v
frontend spatial model
  |-- SpatialSummary
  |-- PreviewFeature
  |-- SelectionState
  |-- ViewportState
  |
  v
renderer adapter
  |-- OpenLayersRendererAdapter
  |-- MapLibreRendererAdapter
  |-- DeckRendererAdapter
```

### 后端空间服务

后端空间服务仍在 `udbx4go-viewer` Go 层中实现，所有 UDBX 读取通过 `udbx4go` 完成。

建议契约：

```go
type SpatialSummary struct {
	DatasetName          string
	Kind                 string
	SRID                 *int
	Extent               *BoundingBox
	ObjectCount          int
	EstimatedVertexCount int
	PreviewSupported     bool
	UnsupportedReason    string
}

type SpatialPreviewRequest struct {
	DatasetName string
	Viewport    *BoundingBox
	Limit       int
	MaxVertices int
	Simplify    bool
}

type PreviewFeature struct {
	ID         int
	Geometry   PreviewGeometry
	BBox       *BoundingBox
	Properties map[string]string
}
```

第一阶段可以先不实现 viewport 空间过滤，但 API 需要保留该参数，避免后续破坏前端契约。

### 前端空间模型

前端不接收数据库行结构，而接收渲染友好的 `PreviewFeature`：

- `ID` 用于表图联动。
- `Geometry` 使用 viewer 内部结构或 GeoJSON-like 结构，不直接暴露 GAIA/CAD BLOB。
- `BBox` 用于定位、高亮和适配视图。
- `Properties` 只携带交互弹窗或侧栏需要的少量属性。

### Renderer Adapter

业务层只调用统一接口：

```ts
interface SpatialRendererAdapter {
  mount(container: HTMLElement): void
  destroy(): void
  setSummary(summary: SpatialSummary): void
  setFeatures(features: PreviewFeature[]): void
  fitExtent(extent: BoundingBox): void
  setSelection(featureIDs: number[]): void
  onFeatureClick(handler: (featureID: number) => void): void
  onViewportChange(handler: (viewport: BoundingBox) => void): void
}
```

adapter 内部可以使用 OpenLayers、MapLibre 或 deck.gl。React 组件只负责生命周期和状态绑定，不直接调用具体地图框架 API。

## 坐标与底图策略

第一阶段必须支持无底图预览：

- SRID 缺失或未知：按数据坐标直接渲染到局部平面视图。
- SRID 明确但暂不支持转换：显示坐标系状态，不叠加底图。
- SRID 可识别且能转换到 Web Mercator：允许叠加底图作为增强能力。

底图接入不作为 PoC 必须项。PoC 验收重点是 UDBX 几何能正确显示、缩放、平移、适配全图和联动属性表。

## 数据规模策略

空间预览必须在后端限制规模：

- `Limit` 限制要素数。
- `MaxVertices` 限制顶点数。
- `ObjectCount` 和 `EstimatedVertexCount` 超过阈值时，返回抽样预览或拒绝预览并给出原因。
- 后续可引入按视窗加载、几何简化、空间索引、MVT 或自定义二进制切片。

建议 PoC 阈值：

- 小样本：1 万要素以内完整预览。
- 中样本：10 万要素抽样预览。
- 大样本：100 万要素验证加载保护和交互不卡死。
- 顶点密集样本：验证 `MaxVertices` 保护是否生效。

## 表图联动

表图联动以 `SmID` 为稳定 ID：

- 点击表格行：地图定位并高亮对应要素。
- 点击地图要素：表格选中对应行，并显示少量属性。
- 多选后续可扩展，但第一阶段只要求单选。
- 当前分页表格不一定包含地图上全部要素，因此选中状态应独立于当前页。

## 类型显示策略

第一阶段支持：

- Point / PointZ：点符号，Z 值作为属性或提示展示。
- Line / LineZ：线符号，Z 值第一阶段不参与 3D 渲染。
- Region / RegionZ：面符号，Z 值第一阶段不参与 3D 渲染。
- Tabular：不支持空间预览，明确提示。
- Text：以点位加文字标签或点位降级显示，取决于 `udbx4go` 可提供的 TextGeometry 信息。
- CAD：按可解析的 CadPoint / CadLine / CadRegion 降级为点、线、面显示；不解析样式时使用统一符号。

## PoC 验收标准

PoC 必须分别验证 OpenLayers WebGL 和 MapLibre GL JS，使用同一后端数据契约。

功能验收：

- 能打开 `data/SampleData.udbx` 并列出可空间预览的数据集。
- 选择点、线、面数据集后能显示空间范围。
- 支持适配全图、缩放、平移。
- 点击表格行能高亮地图要素。
- 点击地图要素能返回 `SmID` 并显示属性摘要。
- 无 SRID 或无法叠底图时仍能白底预览。
- Tabular 数据集明确显示不支持空间预览。

性能验收：

- 1 万要素内首屏预览可用。
- 10 万要素数据能抽样显示，并明确提示抽样状态。
- 100 万要素数据不会导致前端卡死或进程崩溃。
- 顶点数超过阈值时后端能拒绝或简化。

工程验收：

- React 业务组件不直接依赖 OpenLayers 或 MapLibre API。
- OpenLayers 和 MapLibre adapter 可以在同一前端契约下切换。
- 后端测试覆盖 spatial summary 和 preview limit。
- 前端至少有组件级或 Playwright 手工脚本验证地图非空、选择联动和错误状态。

## 评估矩阵

| 维度 | OpenLayers WebGL | MapLibre GL JS | MapLibre + deck.gl |
| --- | --- | --- | --- |
| GIS 概念贴合度 | 高 | 中 | 中 |
| 无底图本地坐标预览 | 高 | 中 | 中 |
| 底图和样式生态 | 中 | 高 | 高 |
| 大规模 GPU 专题层 | 中 | 中 | 高 |
| 表图联动复杂度 | 中 | 中 | 高 |
| Wails 离线适配 | 高 | 高 | 中 |
| 首阶段实现成本 | 中 | 中 | 高 |
| 长期扩展性 | 高 | 高 | 高 |

## 决策

当前阶段不直接锁定最终渲染框架。先以 OpenLayers WebGL 和 MapLibre GL JS 做双 PoC，对比真实 UDBX 样本、合成大数据样本、无 SRID 样本和表图联动成本。

若 OpenLayers WebGL 满足性能和联动目标，第一版空间预览优先采用 OpenLayers adapter。若 MapLibre 在底图、样式或未来 MVT 路线上优势明显，可保留 MapLibre adapter 作为后续实现。若两者在大规模渲染上都不足，再评估 MapLibre + deck.gl。

## 参考资料

- MapLibre GL JS 官方文档：https://maplibre.org/maplibre-gl-js/docs/
- MapLibre GL JS large data guide：https://maplibre.org/maplibre-gl-js/docs/guides/large-data/
- OpenLayers WebGL vector layer 示例：https://openlayers.org/en/latest/examples/webgl-vector-layer.html
- deck.gl MapboxOverlay 文档：https://deck.gl/docs/api-reference/mapbox/mapbox-overlay
