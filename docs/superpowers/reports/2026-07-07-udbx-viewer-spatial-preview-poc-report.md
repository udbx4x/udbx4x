# udbx4go-viewer 空间预览 PoC 验证报告

日期：2026-07-07

## 范围

本次 PoC 验证 `udbx4go-viewer` 空间预览的基础技术路线，不把空间预览接入主界面。

已验证内容：

- Go 后端可以通过 `udbx4go` SDK 暴露 renderer-neutral 空间预览契约。
- 后端可以识别非空间数据集并拒绝空间预览。
- 后端可以从真实 `data/SampleData.udbx` 中读取点数据集并返回有限数量的 `PreviewFeature`。
- 前端可以在当前 Wails / Vite / TypeScript 环境中同时编译 OpenLayers 和 MapLibre 的最小 adapter。
- 前端业务层可以面对统一 `SpatialRendererAdapter` 接口，而不直接绑定具体地图框架。

未验证内容：

- 未做真实浏览器地图截图和像素级渲染检查。
- 未做大数据合成样本压测。
- 未做 viewport query、空间索引、几何简化或 MVT 输出。
- 未接入在线底图。
- 未实现属性表和地图 UI 联动。

## 后端结果

新增后端契约：

- `BoundingBoxDTO`
- `SpatialSummaryDTO`
- `SpatialPreviewRequestDTO`
- `PreviewGeometryDTO`
- `PreviewFeatureDTO`
- `SpatialPreviewDTO`
- `GetDatasetSpatialSummary(datasetName)`
- `LoadSpatialPreview(datasetName, request)`

验证命令：

```bash
cd udbx4go/cmd/udbx4go-viewer
go test ./...
```

结果：

- 红灯阶段：测试失败，原因是 `GetDatasetSpatialSummary`、`LoadSpatialPreview` 和 `SpatialPreviewRequestDTO` 尚不存在。
- 绿灯阶段：测试通过，`ok udbx4go-viewer-wails`。

已覆盖样本：

- `BaseMap_P`：空间点数据集，可返回 summary 和 3 条 preview features。
- `TabularDT`：非空间数据集，summary 返回不支持，preview 返回错误。

后端结论：

- renderer-neutral 空间预览契约可行。
- 当前实现仍是 PoC 级别：summary 的 extent 来自最多 1000 条预览要素聚合，不应视为完整数据集精确范围。
- 下一阶段应把 extent、vertex count、viewport query 和 sampling 下沉到 `udbx4go` SDK，而不是长期留在 viewer app 层。

## 前端结果

新增前端文件：

- `src/spatial/types.ts`
- `src/spatial/SpatialRendererAdapter.ts`
- `src/spatial/OpenLayersSpatialRendererAdapter.ts`
- `src/spatial/MapLibreSpatialRendererAdapter.ts`
- `src/spatial/adapterSmoke.ts`

新增依赖：

- `ol`
- `maplibre-gl`

验证命令：

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run build
```

结果：

- `tsc && vite build` 退出码为 0。
- OpenLayers adapter 与 MapLibre adapter 均可在当前项目中编译。
- Vite 输出 bundle 约 `916.65 KiB / gzip: 278.16 KiB`。

观察到的风险：

- 同时静态引入 OpenLayers 和 MapLibre 会显著增大 bundle。正式 UI 集成时应使用动态 import 或构建期选择一个 renderer。
- 构建仍有大量 MUI `use client` 警告，这是现有前端栈警告，本次 PoC 未处理。
- `npm audit --audit-level=high` 退出码为 1，报告 5 个 audit 项，其中 high 来自 `@babel/core` 任意文件读取 advisory，moderate 包括 `esbuild` / `vite` / `@vitejs/plugin-react` 和 `postcss`。未运行 `npm audit fix` 或破坏性 `npm audit fix --force`，后续需要单独依赖升级任务处理。

前端结论：

- adapter 边界可行。
- OpenLayers 与 MapLibre 都能进入下一阶段可视化 PoC。
- 当前验证只是编译级验证，不足以证明渲染性能、拾取准确性或坐标系统适配。

## 决策

第一版空间预览仍建议优先推进 OpenLayers adapter。

原因：

- UDBX viewer 的第一问题是可靠查看本地 UDBX 空间数据，不是优先做在线底图应用。
- OpenLayers 的 Map / Layer / Source / Feature / Interaction 模型更接近 GIS viewer。
- 无 SRID、本地坐标、白底预览这些能力更适合作为第一阶段基础。

MapLibre adapter 保留为第二候选。

原因：

- MapLibre 适合后续底图、样式规范、MVT/vector tile 路线。
- 当前静态接入成本较高，且对未知 SRID / 本地坐标数据需要更多约束。

暂不进入 MapLibre + deck.gl。

原因：

- 本次 PoC 未证明 OpenLayers 或 MapLibre 在性能上失败。
- deck.gl 会增加状态同步和打包复杂度，应在大规模 GPU 层需求明确后再引入。

## 下一步

下一阶段应拆成两个工作包：

1. `udbx4go` SDK 空间查询基础能力：
   - 数据集 extent。
   - 要素 bbox。
   - 顶点数估算。
   - preview limit / sampling。
   - 后续 viewport query 和简化。

2. `udbx4go-viewer` OpenLayers UI 集成：
   - 主界面增加空间预览面板。
   - 选择空间数据集后加载 summary 和 preview features。
   - 支持适配全图、缩放、平移。
   - 支持表格行点击高亮地图要素。
   - 使用动态 import，避免同时打入 OpenLayers 和 MapLibre。

正式实现前不建议继续扩展 MapLibre UI。应先把 OpenLayers 路线做到真实地图渲染和表图联动，再根据结果决定是否保留 MapLibre adapter。
