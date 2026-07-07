# udbx4go-viewer OpenLayers 多图层空间预览实施计划

> **面向自动化执行者：** 必须使用 `superpowers:subagent-driven-development`（推荐）或 `superpowers:executing-plans` 按任务逐项执行本计划。步骤使用 checkbox（`- [ ]`）跟踪进度。

**目标：** 在 `udbx4go-viewer` 中集成 OpenLayers，支持创建一副只读地图，同时加载和预览多个 UDBX 空间数据集，并支持地图要素识别、属性查询、图层显隐和属性表联动。

**架构：** UDBX 解析继续留在 `udbx4go` / viewer Go 后端；前端只消费有界的空间预览 DTO，不直接解析 SQLite、GAIA、GeoText 或 CAD BLOB。React 维护“当前文件、数据集列表、地图图层集合、当前属性表数据集、选中要素”这些状态；OpenLayers adapter 只负责渲染多图层、显隐、适配范围和要素拾取。MapLibre 保留为 PoC adapter，不接入本阶段 UI。

**技术栈：** Go、Wails v2、React、TypeScript、MUI、OpenLayers、`udbx4go` SDK、真实样本 `data/SampleData.udbx`。

---

## 当前基线

上一轮 PoC 已完成：

- 后端已有单数据集空间预览 DTO / API：
  - `BoundingBoxDTO`
  - `SpatialSummaryDTO`
  - `SpatialPreviewRequestDTO`
  - `PreviewGeometryDTO`
  - `PreviewFeatureDTO`
  - `SpatialPreviewDTO`
  - `GetDatasetSpatialSummary(datasetName)`
  - `LoadSpatialPreview(datasetName, request)`
- 前端已有 renderer-neutral adapter 接口和 OpenLayers / MapLibre 最小 adapter。
- `frontend/package.json` 已加入 `ol` 与 `maplibre-gl`。
- PoC 报告结论是优先推进 OpenLayers UI 集成。

本计划要从“选择一个数据集就显示一份空间预览”升级为“一个地图可以同时承载多个空间数据集图层”。属性表仍然只显示一个当前数据集，地图可以同时显示多个数据集。

## 非目标

- 不实现编辑、保存、导出、格式转换。
- 不实现在线底图、投影变换、坐标转换。
- 不实现 MapLibre UI 集成。
- 不实现 MVT、空间索引、复杂 viewport query 或大数据几何简化。
- 不在前端直接解析 UDBX 底层格式。

## 设计边界

### 地图与属性表关系

- 地图是多图层视图，可以同时加载 `BaseMap_P`、`BaseMap_L`、`BaseMap_R` 等多个空间数据集。
- 属性表是单数据集视图，只显示“当前属性表数据集”。
- 点击左侧数据集默认行为调整为：
  - 若是空间数据集：加入地图图层，并切换属性表到该数据集。
  - 若是非空间数据集：只切换属性表，并在地图图层列表中不新增图层。
- 地图点击返回 `{ datasetName, featureID }`，而不是只有 `featureID`。
- 属性表点击返回当前属性表数据集的 `{ datasetName, featureID }`。

### 图层状态

前端维护 `MapLayerState[]`：

```ts
export interface MapLayerState {
  datasetName: string
  kind: string
  visible: boolean
  style: LayerStyle
  loading: boolean
  error: string | null
  summary: SpatialSummary | null
  preview: SpatialPreview | null
}
```

选中要素使用复合 ID：

```ts
export interface SelectedMapFeature {
  datasetName: string
  featureID: number
}
```

### 图层样式模型

本阶段必须为点、线、面空间数据预留图层样式设置能力。第一版 UI 可以先不提供完整样式编辑器，但内部状态和 OpenLayers adapter 不得继续硬编码单一颜色。

前端定义 viewer 内部样式模型 `LayerStyle`，它与 OpenLayers 解耦：

```ts
export interface LayerStyle {
  point: PointLayerStyle
  line: LineLayerStyle
  polygon: PolygonLayerStyle
  selected: SelectionLayerStyle
}

export interface PointLayerStyle {
  radius: number
  fillColor: string
  strokeColor: string
  strokeWidth: number
}

export interface LineLayerStyle {
  strokeColor: string
  strokeWidth: number
}

export interface PolygonLayerStyle {
  fillColor: string
  strokeColor: string
  strokeWidth: number
}

export interface SelectionLayerStyle {
  color: string
  pointRadius: number
  strokeWidth: number
  fillColor: string
}
```

默认样式按数据集类型生成：

- Point / PointZ / Text / CAD Point：点符号，默认蓝色圆点。
- Line / LineZ / CAD Line：线符号，默认绿色线。
- Region / RegionZ / CAD Region：面符号，默认琥珀色半透明填充。
- 选中状态：统一使用高对比橙色，覆盖点半径、线宽和面填充。

样式设置技术预留：

- `MapLayerState.style` 存储当前图层样式。
- `SpatialRendererAdapter.setLayer(layer)` 每次接收完整 layer，包括 `style`。
- 后续样式面板只需要修改 `MapLayerState.style`，无需改 OpenLayers adapter 对外接口。
- README 暂不承诺样式编辑 UI，只说明当前内置默认样式并预留后续配置。

### OpenLayers 样式映射

OpenLayers 渲染时通过 `Style` / `CircleStyle` / `Stroke` / `Fill` 将 `LayerStyle` 映射为实际符号：

- 点：`image: new CircleStyle({ radius, fill, stroke })`。
- 线：`stroke: new Stroke({ color, width })`。
- 面：`fill: new Fill({ color })` 加 `stroke`。
- 选中：根据 `{ datasetName, featureID }` 判断是否命中，命中后使用 `selected` 样式覆盖基础样式。

OpenLayers `Feature` 上必须写入：

- `datasetName`
- `featureID`
- `geometryKind`

`geometryKind` 用于样式函数判断点、线、面，而不是只依赖数据集类型。这样 Text / CAD 降级渲染后仍能使用正确符号。

### OpenLayers 图层策略

- 每个 UDBX 数据集对应一个 OpenLayers `VectorLayer`。
- 每个 `Feature` 必须写入：
  - `datasetName`
  - `featureID`
  - `geometryKind`
- OpenLayers adapter 接口从 `setFeatures(features)` 升级为：
  - `setLayer(layer)`
  - `removeLayer(datasetName)`
  - `setLayerVisible(datasetName, visible)`
  - `fitAllVisibleLayers()`
  - `setSelection(selection)`

## 文件结构

计划修改或新增这些文件：

- 修改 `udbx4go/cmd/udbx4go-viewer/app_test.go`：新增多数据集预览和要素属性查询测试。
- 修改 `udbx4go/cmd/udbx4go-viewer/app.go`：新增 `GetFeatureAttributes(datasetName, featureID)`；保留单数据集 preview API，前端以多次调用组合多图层。
- 修改 Wails 生成文件：`frontend/wailsjs/go/main/App.d.ts`、`App.js`、`models.ts`。
- 修改 `udbx4go/cmd/udbx4go-viewer/frontend/src/types/index.ts`：新增多图层地图状态类型。
- 修改 `udbx4go/cmd/udbx4go-viewer/frontend/src/hooks/useUDBX.ts`：管理地图图层集合、图层显隐、属性表当前数据集、要素选择和属性查询。
- 修改 `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/SpatialRendererAdapter.ts`：升级为多图层 adapter 接口。
- 修改 `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/OpenLayersSpatialRendererAdapter.ts`：实现多图层 OpenLayers 渲染和 `LayerStyle` 到 OpenLayers `Style` 的映射。
- 新增 `udbx4go/cmd/udbx4go-viewer/frontend/src/components/MapLayerList.tsx`：显示地图图层列表、显隐、移除、适配全部。
- 新增 `udbx4go/cmd/udbx4go-viewer/frontend/src/components/SpatialPreviewPanel.tsx`：地图容器和选中要素属性摘要。
- 修改 `udbx4go/cmd/udbx4go-viewer/frontend/src/components/DatasetList.tsx`：表达“加入地图 / 切换属性表”行为。
- 修改 `udbx4go/cmd/udbx4go-viewer/frontend/src/components/DataTable.tsx`：支持复合要素选择。
- 修改 `udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`：布局从“左数据集 + 右表格”升级为“左数据集 + 中地图 + 下/右属性表与图层面板”。
- 修改 `udbx4go/cmd/udbx4go-viewer/README.md`：记录多图层空间预览范围和手工验收脚本。

## 任务 1：后端要素属性查询契约

**文件：**
- 修改：`udbx4go/cmd/udbx4go-viewer/app_test.go`
- 修改：`udbx4go/cmd/udbx4go-viewer/app.go`

- [ ] **步骤 1：先写失败测试**

在 `app_test.go` 追加以下测试：

```go
func TestViewerSpatialPreviewSupportsPointLineAndRegionDatasets(t *testing.T) {
	app := NewApp()
	if _, err := app.OpenUDBXFile(sampleDataPath(t)); err != nil {
		t.Fatalf("OpenUDBXFile(sample) error = %v", err)
	}

	cases := []struct {
		name         string
		wantGeomType string
		maxVertices  int
	}{
		{name: "BaseMap_P", wantGeomType: "Point", maxVertices: 10},
		{name: "BaseMap_L", wantGeomType: "MultiLineString", maxVertices: 100},
		{name: "BaseMap_R", wantGeomType: "MultiPolygon", maxVertices: 200},
	}

	for _, tc := range cases {
		preview, err := app.LoadSpatialPreview(tc.name, SpatialPreviewRequestDTO{Limit: 2, MaxVertices: tc.maxVertices})
		if err != nil {
			t.Fatalf("LoadSpatialPreview(%s) error = %v", tc.name, err)
		}
		if len(preview.Features) == 0 {
			t.Fatalf("LoadSpatialPreview(%s) returned no features", tc.name)
		}
		if preview.Features[0].Geometry.Type != tc.wantGeomType {
			t.Fatalf("%s geometry type = %q, want %q", tc.name, preview.Features[0].Geometry.Type, tc.wantGeomType)
		}
	}
}

func TestViewerGetFeatureAttributesUsesDatasetNameAndSmID(t *testing.T) {
	app := NewApp()
	if _, err := app.OpenUDBXFile(sampleDataPath(t)); err != nil {
		t.Fatalf("OpenUDBXFile(sample) error = %v", err)
	}

	preview, err := app.LoadSpatialPreview("BaseMap_P", SpatialPreviewRequestDTO{Limit: 1, MaxVertices: 10})
	if err != nil {
		t.Fatalf("LoadSpatialPreview(BaseMap_P) error = %v", err)
	}
	if len(preview.Features) != 1 {
		t.Fatalf("len(preview.Features) = %d, want 1", len(preview.Features))
	}

	attributes, err := app.GetFeatureAttributes("BaseMap_P", preview.Features[0].ID)
	if err != nil {
		t.Fatalf("GetFeatureAttributes() error = %v", err)
	}
	if attributes.DatasetName != "BaseMap_P" {
		t.Fatalf("DatasetName = %q, want BaseMap_P", attributes.DatasetName)
	}
	if attributes.ID != preview.Features[0].ID {
		t.Fatalf("ID = %d, want %d", attributes.ID, preview.Features[0].ID)
	}
	if attributes.GeometryType != "Point" {
		t.Fatalf("GeometryType = %q, want Point", attributes.GeometryType)
	}
	if attributes.Properties == nil {
		t.Fatal("Properties = nil")
	}
}

func TestViewerGetFeatureAttributesRejectsMissingFeature(t *testing.T) {
	app := NewApp()
	if _, err := app.OpenUDBXFile(sampleDataPath(t)); err != nil {
		t.Fatalf("OpenUDBXFile(sample) error = %v", err)
	}

	_, err := app.GetFeatureAttributes("BaseMap_P", -999999)
	if err == nil || !strings.Contains(err.Error(), "要素不存在") {
		t.Fatalf("GetFeatureAttributes(missing) error = %v", err)
	}
}
```

- [ ] **步骤 2：运行后端测试确认失败**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/cmd/udbx4go-viewer
go test ./...
```

期望：失败，错误包含 `app.GetFeatureAttributes undefined`。

- [ ] **步骤 3：新增后端 DTO**

在 `app.go` 的 DTO 区域加入：

```go
// FeatureAttributesDTO is returned when the user identifies a feature.
type FeatureAttributesDTO struct {
	DatasetName  string            `json:"datasetName"`
	ID           int               `json:"id"`
	GeometryType string            `json:"geometryType"`
	BBox         *BoundingBoxDTO    `json:"bbox,omitempty"`
	Properties   map[string]string `json:"properties"`
}
```

- [ ] **步骤 4：实现 `GetFeatureAttributes`**

在 `LoadSpatialPreview` 附近加入：

```go
// GetFeatureAttributes returns attributes for one feature by SmID.
func (a *App) GetFeatureAttributes(datasetName string, featureID int) (*FeatureAttributesDTO, error) {
	info, ds, err := a.getDatasetForPreview(datasetName)
	if err != nil {
		return nil, err
	}
	if !info.Kind.IsSpatial() {
		return nil, fmt.Errorf("数据集 %s 不支持空间要素查询: 非空间数据集", datasetName)
	}

	fields, err := ds.GetFields()
	if err != nil {
		return nil, err
	}
	features, err := a.listPreviewFeatures(ds, &types.QueryOptions{IDs: []int{featureID}, Limit: 1})
	if err != nil {
		return nil, err
	}
	if len(features) == 0 {
		return nil, fmt.Errorf("要素不存在: %d", featureID)
	}

	feature := features[0]
	properties := make(map[string]string)
	for _, field := range fields {
		if value, ok := feature.Attributes[field.Name]; ok && value != nil {
			properties[field.Name] = fmt.Sprintf("%v", value)
		}
	}

	geometryType := ""
	var bbox *BoundingBoxDTO
	if feature.Geometry != nil {
		geometryType = feature.Geometry.GeometryType()
		bbox = bboxFromSlice(feature.Geometry.GetBBox())
	}

	return &FeatureAttributesDTO{
		DatasetName:  info.Name,
		ID:           feature.ID,
		GeometryType: geometryType,
		BBox:         bbox,
		Properties:   properties,
	}, nil
}
```

- [ ] **步骤 5：格式化并运行测试**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/cmd/udbx4go-viewer
gofmt -w app.go app_test.go
go test ./...
```

期望：通过。

- [ ] **步骤 6：生成 Wails 绑定**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/cmd/udbx4go-viewer
wails generate module
```

期望：`frontend/wailsjs/go/main/App.d.ts`、`App.js`、`models.ts` 包含 `GetFeatureAttributes` 与新增 DTO。

- [ ] **步骤 7：提交后端查询契约**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go
git add cmd/udbx4go-viewer/app.go cmd/udbx4go-viewer/app_test.go cmd/udbx4go-viewer/frontend/wailsjs
git commit -m "feat: add viewer feature attribute query"
```

期望：提交成功。

## 任务 2：前端多图层状态模型

**文件：**
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/types/index.ts`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/hooks/useUDBX.ts`

- [ ] **步骤 1：新增空间与图层类型**

在 `frontend/src/types/index.ts` 中加入：

```ts
export interface BoundingBox {
  minX: number
  minY: number
  maxX: number
  maxY: number
}

export interface SpatialSummary {
  datasetName: string
  kind: string
  srid?: number
  extent?: BoundingBox
  objectCount: number
  estimatedVertexCount: number
  previewSupported: boolean
  unsupportedReason?: string
}

export interface PreviewGeometry {
  type: string
  coordinates: unknown[]
  hasZ: boolean
}

export interface PreviewFeature {
  id: number
  geometry: PreviewGeometry
  bbox?: BoundingBox
  properties?: Record<string, string>
}

export interface SpatialPreview {
  datasetName: string
  kind: string
  srid?: number
  extent?: BoundingBox
  features: PreviewFeature[]
  estimatedVertexCount: number
  sampled: boolean
  sampleReason?: string
}

export interface FeatureAttributes {
  datasetName: string
  id: number
  geometryType: string
  bbox?: BoundingBox
  properties: Record<string, string>
}

export interface PointLayerStyle {
  radius: number
  fillColor: string
  strokeColor: string
  strokeWidth: number
}

export interface LineLayerStyle {
  strokeColor: string
  strokeWidth: number
}

export interface PolygonLayerStyle {
  fillColor: string
  strokeColor: string
  strokeWidth: number
}

export interface SelectionLayerStyle {
  color: string
  pointRadius: number
  strokeWidth: number
  fillColor: string
}

export interface LayerStyle {
  point: PointLayerStyle
  line: LineLayerStyle
  polygon: PolygonLayerStyle
  selected: SelectionLayerStyle
}

export interface MapLayerState {
  datasetName: string
  kind: string
  visible: boolean
  style: LayerStyle
  loading: boolean
  error: string | null
  summary: SpatialSummary | null
  preview: SpatialPreview | null
}

export interface SelectedMapFeature {
  datasetName: string
  featureID: number
}
```

- [ ] **步骤 2：扩展 `useUDBX` 导入**

在 `frontend/src/hooks/useUDBX.ts` 中导入 Wails API：

```ts
  GetDatasetSpatialSummary,
  LoadSpatialPreview,
  GetFeatureAttributes,
```

扩展类型导入：

```ts
import type {
  DatasetInfo,
  PageData,
  FileInfo,
  SpatialSummary,
  SpatialPreview,
  FeatureAttributes,
  LayerStyle,
  MapLayerState,
  SelectedMapFeature,
} from '../types'
```

- [ ] **步骤 3：新增状态**

在 `useUDBX` 中加入：

```ts
  const [activeTableDataset, setActiveTableDataset] = useState<string | null>(null)
  const [mapLayers, setMapLayers] = useState<MapLayerState[]>([])
  const [selectedMapFeature, setSelectedMapFeature] = useState<SelectedMapFeature | null>(null)
  const [selectedFeatureAttributes, setSelectedFeatureAttributes] = useState<FeatureAttributes | null>(null)
```

保留既有 `selectedDataset` 时，将它作为兼容字段，值与 `activeTableDataset` 同步。

- [ ] **步骤 4：打开/关闭文件时重置地图状态**

在打开新文件成功后、设置数据集列表前，执行：

```ts
      setSelectedDataset(null)
      setActiveTableDataset(null)
      setPageData(null)
      setMapLayers([])
      setSelectedMapFeature(null)
      setSelectedFeatureAttributes(null)
```

在 `closeFile` 中重置同样字段。

- [ ] **步骤 5：新增加载属性表函数**

在 `useUDBX` 中新增：

```ts
  const loadTableDataset = useCallback(async (datasetName: string, page: number = 1) => {
    const data: PageData = await LoadDatasetPage(datasetName, page)
    setSelectedDataset(datasetName)
    setActiveTableDataset(datasetName)
    setPageData(data)
  }, [])
```

- [ ] **步骤 6：新增加入地图图层函数**

先在 `useUDBX.ts` 中新增默认样式函数：

```ts
function createDefaultLayerStyle(kind: string): LayerStyle {
  const selected = {
    color: '#d9480f',
    pointRadius: 6,
    strokeWidth: 3,
    fillColor: 'rgba(217,72,15,0.24)',
  }
  switch (kind) {
    case 'line':
    case 'lineZ':
      return {
        point: { radius: 4, fillColor: '#2b8a3e', strokeColor: '#ffffff', strokeWidth: 1 },
        line: { strokeColor: '#2b8a3e', strokeWidth: 1.8 },
        polygon: { fillColor: 'rgba(43,138,62,0.16)', strokeColor: '#2b8a3e', strokeWidth: 1.5 },
        selected,
      }
    case 'region':
    case 'regionZ':
      return {
        point: { radius: 4, fillColor: '#f08c00', strokeColor: '#ffffff', strokeWidth: 1 },
        line: { strokeColor: '#f08c00', strokeWidth: 1.5 },
        polygon: { fillColor: 'rgba(240,140,0,0.18)', strokeColor: '#f08c00', strokeWidth: 1.4 },
        selected,
      }
    default:
      return {
        point: { radius: 4, fillColor: '#1971c2', strokeColor: '#ffffff', strokeWidth: 1 },
        line: { strokeColor: '#1971c2', strokeWidth: 1.5 },
        polygon: { fillColor: 'rgba(25,113,194,0.16)', strokeColor: '#1971c2', strokeWidth: 1.5 },
        selected,
      }
  }
}
```

再新增 `addDatasetToMap`：

```ts
  const addDatasetToMap = useCallback(async (datasetName: string) => {
    setMapLayers((layers) => {
      if (layers.some((layer) => layer.datasetName === datasetName)) {
        return layers
      }
      return [
        ...layers,
        {
          datasetName,
          kind: 'unknown',
          visible: true,
          style: createDefaultLayerStyle('unknown'),
          loading: true,
          error: null,
          summary: null,
          preview: null,
        },
      ]
    })

    try {
      const summary: SpatialSummary = await GetDatasetSpatialSummary(datasetName)
      if (!summary.previewSupported) {
        setMapLayers((layers) => layers.map((layer) => layer.datasetName === datasetName
          ? { ...layer, kind: summary.kind, style: createDefaultLayerStyle(summary.kind), loading: false, error: summary.unsupportedReason || '该数据集不支持空间预览', summary, preview: null }
          : layer))
        return
      }

      const preview: SpatialPreview = await LoadSpatialPreview(datasetName, {
        viewport: undefined,
        limit: 1000,
        maxVertices: 50000,
        simplify: false,
      })
      setMapLayers((layers) => layers.map((layer) => layer.datasetName === datasetName
        ? { ...layer, kind: summary.kind, style: createDefaultLayerStyle(summary.kind), loading: false, error: null, summary, preview }
        : layer))
    } catch (err) {
      setMapLayers((layers) => layers.map((layer) => layer.datasetName === datasetName
        ? { ...layer, loading: false, error: err instanceof Error ? err.message : '加载空间图层失败' }
        : layer))
    }
  }, [])
```

- [ ] **步骤 7：调整 `loadDataset` 为复合行为**

将 `loadDataset` 改为：

```ts
  const loadDataset = useCallback(async (datasetName: string, page: number = 1) => {
    try {
      setLoading(true)
      setError(null)
      setSelectedMapFeature(null)
      setSelectedFeatureAttributes(null)

      await loadTableDataset(datasetName, page)
      await addDatasetToMap(datasetName)

      setLoading(false)
    } catch (err) {
      setError(err instanceof Error ? err.message : '加载数据集失败')
      setLoading(false)
    }
  }, [addDatasetToMap, loadTableDataset])
```

- [ ] **步骤 8：新增图层显隐、移除、要素选择**

加入：

```ts
  const setMapLayerVisible = useCallback((datasetName: string, visible: boolean) => {
    setMapLayers((layers) => layers.map((layer) => layer.datasetName === datasetName ? { ...layer, visible } : layer))
  }, [])

  const removeMapLayer = useCallback((datasetName: string) => {
    setMapLayers((layers) => layers.filter((layer) => layer.datasetName !== datasetName))
    setSelectedMapFeature((selection) => selection?.datasetName === datasetName ? null : selection)
    setSelectedFeatureAttributes((attributes) => attributes?.datasetName === datasetName ? null : attributes)
  }, [])

  const selectFeature = useCallback(async (datasetName: string, featureID: number) => {
    try {
      setError(null)
      setSelectedMapFeature({ datasetName, featureID })
      const attributes: FeatureAttributes = await GetFeatureAttributes(datasetName, featureID)
      setSelectedFeatureAttributes(attributes)
      if (activeTableDataset !== datasetName) {
        await loadTableDataset(datasetName, 1)
      }
    } catch (err) {
      setError(err instanceof Error ? err.message : '查询要素属性失败')
    }
  }, [activeTableDataset, loadTableDataset])
```

- [ ] **步骤 9：返回新增状态和函数**

在 hook return 中加入：

```ts
    activeTableDataset,
    mapLayers,
    selectedMapFeature,
    selectedFeatureAttributes,
    loadTableDataset,
    addDatasetToMap,
    setMapLayerVisible,
    removeMapLayer,
    selectFeature,
```

- [ ] **步骤 10：运行前端构建**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/cmd/udbx4go-viewer/frontend
npm run build
```

期望：通过。若 Wails 绑定名称与计划不同，以生成文件中的实际导出为准修正 import。

- [ ] **步骤 11：提交前端多图层状态模型**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go
git add cmd/udbx4go-viewer/frontend/src/types/index.ts cmd/udbx4go-viewer/frontend/src/hooks/useUDBX.ts
git commit -m "feat: add viewer multi-layer map state"
```

期望：提交成功。

## 任务 3：升级 OpenLayers adapter 为多图层渲染

**文件：**
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/SpatialRendererAdapter.ts`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/OpenLayersSpatialRendererAdapter.ts`

- [ ] **步骤 1：升级 adapter 接口**

将 `SpatialRendererAdapter.ts` 改为：

```ts
import type { BoundingBox, MapLayerState, SelectedMapFeature } from '../types'

export interface SpatialRendererAdapter {
  mount(container: HTMLElement): void
  destroy(): void
  setLayer(layer: MapLayerState): void
  removeLayer(datasetName: string): void
  setLayerVisible(datasetName: string, visible: boolean): void
  fitAllVisibleLayers(): void
  setSelection(selection: SelectedMapFeature | null): void
  onFeatureClick(handler: (datasetName: string, featureID: number) => void): void
  onViewportChange(handler: (viewport: BoundingBox) => void): void
}

export type SpatialRendererKind = 'openlayers' | 'maplibre'
```

- [ ] **步骤 2：重写 OpenLayers adapter 的图层字段**

在 `OpenLayersSpatialRendererAdapter.ts` 中，将单一 `source` 替换为：

```ts
  private layers = new Map<string, VectorLayer<VectorSource>>()
  private sources = new Map<string, VectorSource>()
  private selectedFeature: SelectedMapFeature | null = null
  private featureClickHandler: ((datasetName: string, featureID: number) => void) | null = null
```

- [ ] **步骤 3：实现 `setLayer`**

加入：

```ts
  setLayer(layer: MapLayerState): void {
    if (!this.map || !layer.preview) {
      return
    }

    let source = this.sources.get(layer.datasetName)
    let vectorLayer = this.layers.get(layer.datasetName)
    if (!source || !vectorLayer) {
      source = new VectorSource()
      vectorLayer = new VectorLayer({
        source,
        visible: layer.visible,
        style: (feature) => this.createStyle(String(feature.get('datasetName')), Number(feature.get('featureID'))),
      })
      this.sources.set(layer.datasetName, source)
      this.layers.set(layer.datasetName, vectorLayer)
      this.map.addLayer(vectorLayer)
    }

    source.clear()
    source.addFeatures(layer.preview.features.flatMap((feature) => {
      const geometry = toOpenLayersGeometry(feature)
      if (!geometry) {
        return []
      }
      const olFeature = new Feature({ geometry })
      olFeature.set('datasetName', layer.datasetName)
      olFeature.set('featureID', feature.id)
      olFeature.set('geometryKind', geometryKindFromPreviewType(feature.geometry.type))
      return [olFeature]
    }))
    vectorLayer.setVisible(layer.visible)
    this.map.updateSize()
  }
```

- [ ] **步骤 4：实现图层移除和显隐**

加入：

```ts
  removeLayer(datasetName: string): void {
    const layer = this.layers.get(datasetName)
    if (layer && this.map) {
      this.map.removeLayer(layer)
    }
    this.layers.delete(datasetName)
    this.sources.delete(datasetName)
  }

  setLayerVisible(datasetName: string, visible: boolean): void {
    this.layers.get(datasetName)?.setVisible(visible)
  }
```

- [ ] **步骤 5：实现全图适配与复合选择**

加入：

```ts
  fitAllVisibleLayers(): void {
    if (!this.map) {
      return
    }
    let extent: [number, number, number, number] | null = null
    this.sources.forEach((source, datasetName) => {
      if (!this.layers.get(datasetName)?.getVisible()) {
        return
      }
      const sourceExtent = source.getExtent()
      if (!sourceExtent || sourceExtent.some((value) => !Number.isFinite(value))) {
        return
      }
      extent = extent
        ? [
            Math.min(extent[0], sourceExtent[0]),
            Math.min(extent[1], sourceExtent[1]),
            Math.max(extent[2], sourceExtent[2]),
            Math.max(extent[3], sourceExtent[3]),
          ]
        : [sourceExtent[0], sourceExtent[1], sourceExtent[2], sourceExtent[3]]
    })
    if (extent) {
      this.map.getView().fit(extent, { padding: [24, 24, 24, 24], duration: 0 })
    }
  }

  setSelection(selection: SelectedMapFeature | null): void {
    this.selectedFeature = selection
    this.sources.forEach((source) => source.changed())
    this.map?.render()
  }
```

- [ ] **步骤 6：实现点击识别返回 datasetName 和 featureID**

修改 click handler：

```ts
    this.map.on('singleclick', (event) => {
      const feature = this.map?.forEachFeatureAtPixel(event.pixel, (candidate) => candidate)
      const datasetName = feature?.get('datasetName')
      const featureID = feature?.get('featureID')
      if (typeof datasetName === 'string' && typeof featureID === 'number') {
        this.featureClickHandler?.(datasetName, featureID)
      }
    })
```

修改回调方法：

```ts
  onFeatureClick(handler: (datasetName: string, featureID: number) => void): void {
    this.featureClickHandler = handler
  }
```

- [ ] **步骤 7：实现样式函数**

先加入几何类型归一函数：

```ts
function geometryKindFromPreviewType(type: string): 'point' | 'line' | 'polygon' {
  switch (type) {
    case 'MultiLineString':
    case 'LineString':
      return 'line'
    case 'MultiPolygon':
    case 'Polygon':
      return 'polygon'
    default:
      return 'point'
  }
}
```

再将 `createStyle` 实现为基于 `LayerStyle` 的映射：

```ts
  private createStyle(datasetName: string, featureID: number): Style {
    const sourceFeature = this.sources.get(datasetName)?.getFeatures().find((feature) => Number(feature.get('featureID')) === featureID)
    const geometryKind = sourceFeature?.get('geometryKind') as 'point' | 'line' | 'polygon' | undefined
    const mapLayerState = this.layerStates.get(datasetName)
    const style = mapLayerState?.style
    const selected = this.selectedFeature?.datasetName === datasetName && this.selectedFeature.featureID === featureID
    const selectedStyle = style?.selected
    const pointStyle = style?.point ?? { radius: 4, fillColor: '#1971c2', strokeColor: '#ffffff', strokeWidth: 1 }
    const lineStyle = style?.line ?? { strokeColor: '#1971c2', strokeWidth: 1.5 }
    const polygonStyle = style?.polygon ?? { fillColor: 'rgba(25,113,194,0.16)', strokeColor: '#1971c2', strokeWidth: 1.5 }

    if (geometryKind === 'polygon') {
      return new Style({
        stroke: new Stroke({
          color: selected ? selectedStyle?.color ?? '#d9480f' : polygonStyle.strokeColor,
          width: selected ? selectedStyle?.strokeWidth ?? 3 : polygonStyle.strokeWidth,
        }),
        fill: new Fill({
          color: selected ? selectedStyle?.fillColor ?? 'rgba(217,72,15,0.24)' : polygonStyle.fillColor,
        }),
      })
    }

    if (geometryKind === 'line') {
      return new Style({
        stroke: new Stroke({
          color: selected ? selectedStyle?.color ?? '#d9480f' : lineStyle.strokeColor,
          width: selected ? selectedStyle?.strokeWidth ?? 3 : lineStyle.strokeWidth,
        }),
      })
    }

    return new Style({
      image: new CircleStyle({
        radius: selected ? selectedStyle?.pointRadius ?? 6 : pointStyle.radius,
        fill: new Fill({ color: selected ? selectedStyle?.color ?? '#d9480f' : pointStyle.fillColor }),
        stroke: new Stroke({ color: pointStyle.strokeColor, width: pointStyle.strokeWidth }),
      }),
    })
  }
```

为支持上面的 `this.layerStates`，在 adapter 字段中加入：

```ts
  private layerStates = new Map<string, MapLayerState>()
```

并在 `setLayer(layer)` 一开始写入：

```ts
    this.layerStates.set(layer.datasetName, layer)
```

在 `removeLayer(datasetName)` 中删除：

```ts
    this.layerStates.delete(datasetName)
```

- [ ] **步骤 8：运行前端构建确认 MapLibre adapter 暂时破坏**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/cmd/udbx4go-viewer/frontend
npm run build
```

期望：可能失败，因为 `MapLibreSpatialRendererAdapter` 仍实现旧接口。若失败，进入下一步。

- [ ] **步骤 9：让 MapLibre adapter 明确退为未接入实现**

在 `MapLibreSpatialRendererAdapter.ts` 中实现新接口的空壳方法，所有 UI 不调用它。方法体可以抛出：

```ts
  setLayer(): void {
    throw new Error('MapLibre adapter is not wired in this phase')
  }
```

对 `removeLayer`、`setLayerVisible`、`fitAllVisibleLayers`、`setSelection` 做同样处理；保留 `mount` / `destroy` 最小实现，确保编译通过。

- [ ] **步骤 10：运行前端构建**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/cmd/udbx4go-viewer/frontend
npm run build
```

期望：通过。

- [ ] **步骤 11：提交多图层 adapter**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go
git add cmd/udbx4go-viewer/frontend/src/spatial/SpatialRendererAdapter.ts \
  cmd/udbx4go-viewer/frontend/src/spatial/OpenLayersSpatialRendererAdapter.ts \
  cmd/udbx4go-viewer/frontend/src/spatial/MapLibreSpatialRendererAdapter.ts
git commit -m "feat: support multi-layer openlayers rendering"
```

期望：提交成功。

## 任务 4：地图面板与图层列表 UI

**文件：**
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/MapLayerList.tsx`
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/SpatialPreviewPanel.tsx`

- [ ] **步骤 1：创建图层列表组件**

创建 `MapLayerList.tsx`：

```tsx
import React from 'react'
import { Box, Checkbox, IconButton, List, ListItem, ListItemText, Tooltip, Typography } from '@mui/material'
import { Close as CloseIcon, CenterFocusStrong as FitIcon } from '@mui/icons-material'
import type { MapLayerState } from '../types'

interface MapLayerListProps {
  layers: MapLayerState[]
  onVisibleChange: (datasetName: string, visible: boolean) => void
  onRemoveLayer: (datasetName: string) => void
  onFitAll: () => void
}

export const MapLayerList: React.FC<MapLayerListProps> = ({
  layers,
  onVisibleChange,
  onRemoveLayer,
  onFitAll,
}) => {
  return (
    <Box sx={{ borderTop: 1, borderColor: 'divider' }}>
      <Box sx={{ px: 1.5, py: 1, display: 'flex', alignItems: 'center', justifyContent: 'space-between' }}>
        <Typography variant="subtitle2">地图图层</Typography>
        <Tooltip title="适配全部可见图层">
          <span>
            <IconButton size="small" onClick={onFitAll} disabled={layers.length === 0}>
              <FitIcon fontSize="small" />
            </IconButton>
          </span>
        </Tooltip>
      </Box>
      <List dense disablePadding>
        {layers.map((layer) => (
          <ListItem
            key={layer.datasetName}
            secondaryAction={
              <Tooltip title="从地图移除">
                <IconButton edge="end" size="small" onClick={() => onRemoveLayer(layer.datasetName)}>
                  <CloseIcon fontSize="small" />
                </IconButton>
              </Tooltip>
            }
            >
            <Checkbox
              edge="start"
              size="small"
              checked={layer.visible}
              onChange={(event) => onVisibleChange(layer.datasetName, event.target.checked)}
            />
            <Box
              aria-label={`${layer.datasetName} 图层样式色块`}
              sx={{
                width: 14,
                height: 14,
                borderRadius: '50%',
                bgcolor: layer.style.point.fillColor,
                border: `1px solid ${layer.style.line.strokeColor}`,
                mr: 1,
                flexShrink: 0,
              }}
            />
            <ListItemText
              primary={layer.datasetName}
              secondary={layer.loading ? '加载中' : layer.error || `${layer.kind} · ${layer.preview?.features.length ?? 0} 个预览要素`}
            />
          </ListItem>
        ))}
      </List>
    </Box>
  )
}
```

- [ ] **步骤 1.1：保留样式设置入口说明**

本阶段不实现完整样式编辑器，但 `MapLayerList` 必须显示样式色块，且组件 props 不应阻止后续增加 `onStyleChange(datasetName, style)`。后续样式面板可以在图层行增加设置按钮，修改 `MapLayerState.style` 后调用 `adapter.setLayer(layer)` 重新渲染。

- [ ] **步骤 2：创建空间预览面板**

创建 `SpatialPreviewPanel.tsx`：

```tsx
import React, { useEffect, useRef } from 'react'
import { Alert, Box, Paper, Stack, Typography } from '@mui/material'
import { OpenLayersSpatialRendererAdapter } from '../spatial/OpenLayersSpatialRendererAdapter'
import { MapLayerList } from './MapLayerList'
import type { FeatureAttributes, MapLayerState, SelectedMapFeature } from '../types'

interface SpatialPreviewPanelProps {
  layers: MapLayerState[]
  selectedFeature: SelectedMapFeature | null
  selectedFeatureAttributes: FeatureAttributes | null
  onFeatureSelect: (datasetName: string, featureID: number) => void
  onLayerVisibleChange: (datasetName: string, visible: boolean) => void
  onRemoveLayer: (datasetName: string) => void
}

export const SpatialPreviewPanel: React.FC<SpatialPreviewPanelProps> = ({
  layers,
  selectedFeature,
  selectedFeatureAttributes,
  onFeatureSelect,
  onLayerVisibleChange,
  onRemoveLayer,
}) => {
  const containerRef = useRef<HTMLDivElement | null>(null)
  const adapterRef = useRef<OpenLayersSpatialRendererAdapter | null>(null)

  useEffect(() => {
    if (!containerRef.current) {
      return
    }
    const adapter = new OpenLayersSpatialRendererAdapter()
    adapter.mount(containerRef.current)
    adapter.onFeatureClick(onFeatureSelect)
    adapterRef.current = adapter
    return () => {
      adapter.destroy()
      adapterRef.current = null
    }
  }, [onFeatureSelect])

  useEffect(() => {
    const adapter = adapterRef.current
    if (!adapter) {
      return
    }
    layers.forEach((layer) => {
      if (layer.preview) {
        adapter.setLayer(layer)
        adapter.setLayerVisible(layer.datasetName, layer.visible)
      } else {
        adapter.removeLayer(layer.datasetName)
      }
    })
    adapter.fitAllVisibleLayers()
  }, [layers])

  useEffect(() => {
    adapterRef.current?.setSelection(selectedFeature)
  }, [selectedFeature])

  return (
    <Paper elevation={0} sx={{ height: '100%', display: 'flex', flexDirection: 'column' }}>
      <Box sx={{ flex: 1, minHeight: 280, position: 'relative' }}>
        <Box ref={containerRef} sx={{ position: 'absolute', inset: 0 }} />
        {layers.length === 0 && (
          <Box sx={{ position: 'absolute', inset: 0, display: 'flex', alignItems: 'center', justifyContent: 'center', pointerEvents: 'none' }}>
            <Typography color="text.secondary">选择空间数据集后加入地图预览</Typography>
          </Box>
        )}
      </Box>
      <MapLayerList
        layers={layers}
        onVisibleChange={onLayerVisibleChange}
        onRemoveLayer={onRemoveLayer}
        onFitAll={() => adapterRef.current?.fitAllVisibleLayers()}
      />
      <Box sx={{ p: 1.5, borderTop: 1, borderColor: 'divider', minHeight: 72 }}>
        {layers.some((layer) => layer.error) && (
          <Alert severity="warning" sx={{ mb: 1 }}>
            部分数据集无法加入地图，请查看图层列表。
          </Alert>
        )}
        {selectedFeatureAttributes ? (
          <Stack spacing={0.5}>
            <Typography variant="body2">
              {selectedFeatureAttributes.datasetName} · SmID {selectedFeatureAttributes.id} · {selectedFeatureAttributes.geometryType}
            </Typography>
            <Typography variant="caption" color="text.secondary" noWrap>
              {Object.entries(selectedFeatureAttributes.properties).slice(0, 4).map(([key, value]) => `${key}: ${value}`).join(' · ') || '无用户属性'}
            </Typography>
          </Stack>
        ) : (
          <Typography variant="body2" color="text.secondary">
            点击地图要素或属性表行查看属性摘要
          </Typography>
        )}
      </Box>
    </Paper>
  )
}
```

- [ ] **步骤 3：运行前端构建**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/cmd/udbx4go-viewer/frontend
npm run build
```

期望：通过。

- [ ] **步骤 4：提交地图面板组件**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go
git add cmd/udbx4go-viewer/frontend/src/components/MapLayerList.tsx \
  cmd/udbx4go-viewer/frontend/src/components/SpatialPreviewPanel.tsx
git commit -m "feat: add viewer map layer panel"
```

期望：提交成功。

## 任务 5：接入主界面与属性表联动

**文件：**
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/DataTable.tsx`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/DatasetList.tsx`

- [ ] **步骤 1：扩展 DataTable props**

将 `DataTableProps` 改为：

```ts
interface DataTableProps {
  pageData: PageData | null
  datasetName: string | null
  selectedFeature: { datasetName: string; featureID: number } | null
  onFeatureSelect: (datasetName: string, featureID: number) => void
  onPageChange: (page: number) => void
}
```

- [ ] **步骤 2：属性表使用 SmID 作为 row id**

将 rows 构造改为：

```ts
  const rows = pageData.rows.map((row, rowIndex) => {
    const rowData: Record<string, string> = { id: row[0] || rowIndex.toString() }
    row.forEach((cell, cellIndex) => {
      rowData[`col${cellIndex}`] = cell
    })
    return rowData
  })
```

- [ ] **步骤 3：属性表点击触发复合选择**

在 `DataGrid` 上加入：

```tsx
          onRowClick={(params) => {
            if (!datasetName) {
              return
            }
            const featureID = Number(params.id)
            if (Number.isFinite(featureID)) {
              onFeatureSelect(datasetName, featureID)
            }
          }}
          rowSelectionModel={
            selectedFeature?.datasetName === datasetName
              ? [selectedFeature.featureID.toString()]
              : []
          }
```

移除 `disableRowSelectionOnClick`。

- [ ] **步骤 4：更新 App.tsx 解构字段**

从 `useUDBX()` 解构：

```ts
    activeTableDataset,
    mapLayers,
    selectedMapFeature,
    selectedFeatureAttributes,
    addDatasetToMap,
    setMapLayerVisible,
    removeMapLayer,
    selectFeature,
```

- [ ] **步骤 5：更新数据集选择行为**

将 `handleSelectDataset` 改为：

```ts
  const handleSelectDataset = (name: string) => {
    loadDataset(name, 1)
  }
```

这个 `loadDataset` 会切换属性表并尝试加入地图；非空间数据集由 hook 写入图层错误或只显示属性表，具体以前端多图层状态模型任务的实现为准。

- [ ] **步骤 6：主内容区接入地图和属性表**

在 `App.tsx` 中导入：

```ts
import { SpatialPreviewPanel } from './components/SpatialPreviewPanel'
```

将右侧内容区替换为：

```tsx
          <Box sx={{ flex: 1, overflow: 'hidden', display: 'grid', gridTemplateRows: 'minmax(320px, 1fr) minmax(220px, 0.75fr)' }}>
            <Box sx={{ overflow: 'hidden', borderBottom: 1, borderColor: 'divider' }}>
              <SpatialPreviewPanel
                layers={mapLayers}
                selectedFeature={selectedMapFeature}
                selectedFeatureAttributes={selectedFeatureAttributes}
                onFeatureSelect={selectFeature}
                onLayerVisibleChange={setMapLayerVisible}
                onRemoveLayer={removeMapLayer}
              />
            </Box>
            <Box sx={{ overflow: 'hidden' }}>
              <DataTable
                pageData={pageData}
                datasetName={activeTableDataset}
                selectedFeature={selectedMapFeature}
                onFeatureSelect={selectFeature}
                onPageChange={handlePageChange}
              />
            </Box>
          </Box>
```

- [ ] **步骤 7：DatasetList 文案保守调整**

在 `DatasetList.tsx` 中将标题保持为“数据集列表”，将 secondary 文案继续保留 `${dataset.kind} · ${dataset.objectCount} 条`。不要在列表中增加复杂按钮；本阶段点击即“切换属性表并加入地图”，避免 UI 过度复杂。

- [ ] **步骤 8：运行前端构建**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/cmd/udbx4go-viewer/frontend
npm run build
```

期望：通过，允许既有 MUI `use client` 与 chunk size 警告。

- [ ] **步骤 9：提交主界面集成**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go
git add cmd/udbx4go-viewer/frontend/src/App.tsx \
  cmd/udbx4go-viewer/frontend/src/components/DataTable.tsx \
  cmd/udbx4go-viewer/frontend/src/components/DatasetList.tsx
git commit -m "feat: wire viewer multi-layer map UI"
```

期望：提交成功。

## 任务 6：README 与验收脚本

**文件：**
- 修改：`udbx4go/cmd/udbx4go-viewer/README.md`

- [ ] **步骤 1：更新功能范围**

在当前目标中加入：

```md
- 创建一副只读地图，同时预览多个空间数据集图层。
- 支持地图图层显隐、移除和适配全部可见图层。
- 点、线、面图层使用内置默认样式渲染，并在内部保留 `LayerStyle` 结构供后续样式设置 UI 使用。
- 在地图、图层和属性表之间按 `datasetName + SmID` 做单选联动。
- 点击地图要素或属性表行查看属性摘要。
```

在当前不提供中加入：

```md
- 在线底图、投影变换或坐标转换。
- 空间数据编辑、保存、导出或格式转换。
```

- [ ] **步骤 2：更新后端能力**

加入：

```md
- `GetDatasetSpatialSummary(datasetName)`：读取空间预览摘要。
- `LoadSpatialPreview(datasetName, request)`：读取有限数量空间预览要素。
- `GetFeatureAttributes(datasetName, featureID)`：按 `SmID` 查询要素属性摘要。
```

- [ ] **步骤 3：更新手工验收脚本**

追加：

```text
8. 选择 BaseMap_P 后，地图新增点图层，属性表显示 BaseMap_P。
9. 再选择 BaseMap_L 后，地图同时显示点图层和线图层，属性表切换为 BaseMap_L。
10. 再选择 BaseMap_R 后，地图同时显示点、线、面图层。
11. 在图层列表关闭 BaseMap_P 可见性后，点图层隐藏，线和面仍显示。
12. 从图层列表移除 BaseMap_L 后，线图层从地图消失。
13. 点击地图要素后，属性摘要显示对应 datasetName、SmID 和几何类型。
14. 点击属性表行后，地图高亮同一 datasetName + SmID 的要素。
15. 选择 TabularDT 后，属性表可显示，地图不新增空间图层或显示不支持空间预览信息。
16. 图层列表应显示每个图层的样式色块，点、线、面至少能通过颜色区分。
```

- [ ] **步骤 4：提交 README 更新**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go
git add cmd/udbx4go-viewer/README.md
git commit -m "docs: document viewer multi-layer spatial preview"
```

期望：提交成功。

## 任务 7：最终验证

**文件：**
- 只测试，不修改源码；若验证失败，回到对应任务修复。

- [ ] **步骤 1：后端测试**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/cmd/udbx4go-viewer
go clean -testcache
go test ./...
```

期望：通过。

- [ ] **步骤 2：前端构建**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/cmd/udbx4go-viewer/frontend
npm run build
```

期望：通过。允许既有 MUI `use client` 和 bundle chunk size 警告。

- [ ] **步骤 3：Wails 构建**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/cmd/udbx4go-viewer
wails build
```

期望：通过。若本机缺少 Wails 或桌面构建环境失败，记录完整错误，不声明 Wails 打包成功。

- [ ] **步骤 4：手工 UI 验收**

运行：

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/cmd/udbx4go-viewer
wails dev
```

手工验收：

- 打开 `data/SampleData.udbx`。
- 依次选择 `BaseMap_P`、`BaseMap_L`、`BaseMap_R`。
- 地图应同时显示点、线、面三类图层。
- 图层列表应显示三个图层。
- 关闭一个图层可见性后，该图层隐藏但未移除。
- 移除一个图层后，该图层从地图和图层列表消失。
- 点击地图要素后，属性摘要显示 `datasetName + SmID`。
- 点击属性表行后，地图高亮同一 `datasetName + SmID`。
- 选择 `TabularDT` 后，不应破坏已有地图图层。

- [ ] **步骤 5：最终说明**

最终答复必须说明：

- `go test ./...` 是否通过。
- `npm run build` 是否通过。
- `wails build` 是否通过或阻塞原因。
- 是否运行了 `wails dev` 手工验收。
- `npm audit` 既有风险是否仍未处理。

## 自检

- 覆盖范围：本计划覆盖多数据集空间预览、图层显隐/移除、复合要素选择、属性查询、属性表联动、README 和验证。
- 范围控制：不包含编辑、保存、导出、转换、底图、投影变换、MapLibre UI、MVT、空间索引或大数据简化。
- 样式预留：计划定义 `LayerStyle`，OpenLayers adapter 通过 `createStyle` 映射点、线、面和选中样式，后续可在图层列表增加样式设置 UI。
- 类型一致性：地图选择统一使用 `datasetName + featureID`；后端查询仍使用 `datasetName + SmID`；前端图层状态使用 `MapLayerState`，图层样式使用 `LayerStyle`。
