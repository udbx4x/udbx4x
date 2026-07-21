# udbx-viewer UI/UX Optimization Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 优化 `udbx4go-viewer` 当前工作台界面，解决截图中暴露的布局拥挤、地图被压缩、图层操作过重、属性表密度不足和联动反馈不清晰问题。

**Architecture:** 保留现有 React/MUI/Wails 架构和组件边界，在 `TopToolbar`、`DatasetExplorer`、`InspectorPanel`、`LayerPanel`、`AttributeTableDrawer`、`DataTable`、`MapWorkspace` 上做渐进式优化。UI 状态集中在 `App.tsx` 或组件内部，数据读取、OpenLayers adapter 数据契约和 Go 后端不变。

**Tech Stack:** Wails v2、React 18、TypeScript、MUI v7、MUI X DataGrid、Vitest、Testing Library、OpenLayers、`udbx4go` SDK。

---

## 设计依据

- `docs/superpowers/specs/2026-07-11-udbx-viewer-ui-ux-optimization-design.md`
- `docs/standards/viewer-ui-design-system.md`
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/*`
- `udbx4go/cmd/udbx4go-viewer/frontend/src/theme/viewerTheme.ts`

## 前置约束

- 执行前在 `udbx4go` 中创建隔离 worktree 或确认当前分支只用于本轮 UI 优化。
- 本计划只修改 `udbx4go/cmd/udbx4go-viewer/frontend` 和 `udbx4go/cmd/udbx4go-viewer/README.md`。
- 不修改 Go 后端、SDK、OpenLayers adapter 数据契约。
- 不提交 `frontend/dist`、`build/bin`、Wails 构建副作用或 `node_modules`。
- 每个任务先写失败测试，再实现，再运行相关测试并提交。

## 文件结构

计划修改：

- `udbx4go/cmd/udbx4go-viewer/frontend/src/theme/viewerTheme.ts`：扩展布局常量，增加数据集栏、检查器、属性表三态尺寸。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/TopToolbar.tsx`：简化顶部工具栏，关闭文件移入更多菜单，移除顶部属性表切换按钮。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/TopToolbar.test.tsx`：覆盖更多菜单和关闭文件操作。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/DatasetExplorer.tsx`：增加搜索、类型过滤、长名称 tooltip、轻量“已加入”徽标和加入地图动作。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/DatasetExplorer.test.tsx`：覆盖过滤、长名称、状态徽标和选择行为。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/AttributeTableDrawer.tsx`：从 boolean open 改为三态 drawer mode，分页移动到标题栏。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/DataTable.tsx`：去掉底部分页区，增加紧凑密度、tooltip、选中行样式。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/AttributeTableDrawer.test.tsx`：新增属性表抽屉测试。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/InspectorPanel.tsx`：增加 `图层 / 属性 / 样式` tabs。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/InspectorPanel.test.tsx`：新增检查器 tabs 测试。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/LayerPanel.tsx`：图层删除移入更多菜单，采样和错误状态行内显示。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/LayerPanel.test.tsx`：覆盖更多菜单、采样状态、移除回调。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/FeaturePanel.tsx`：优化 key-value 属性布局和长字段 tooltip。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/FeaturePanel.test.tsx`：覆盖 tooltip 和属性摘要。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/MapWorkspace.tsx`：增加空状态文案、采样提示和地图工具视觉微调。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/MapWorkspace.test.tsx`：覆盖空状态和采样提示。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`：集中管理属性表三态和检查器自动切换策略。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/App.test.tsx`：覆盖状态装配不回退。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/test/fixtures.ts`：增加长名称、unknown、sampled layer fixture。
- `udbx4go/cmd/udbx4go-viewer/README.md`：更新 UI 手工验收脚本。

新增：

- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/AttributeTableDrawer.test.tsx`
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/InspectorPanel.test.tsx`

---

## Task 1: 更新测试夹具和布局常量

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/test/fixtures.ts`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/theme/viewerTheme.ts`
- Test: `udbx4go/cmd/udbx4go-viewer/frontend/src/test/fixtures.test.ts`

- [ ] **Step 1: 扩展测试夹具**

修改 `src/test/fixtures.ts`，把 `datasetFixtures` 扩展成长名称、unknown、空间和非空间混合数据：

```ts
export const datasetFixtures: DatasetInfo[] = [
  { name: 'BaseMap_P', kind: 'point', objectCount: 10, iconType: 'point' },
  { name: 'BaseMap_L', kind: 'line', objectCount: 8, iconType: 'line' },
  { name: 'BaseMap_R', kind: 'region', objectCount: 6, iconType: 'region' },
  { name: 'TabularDT', kind: 'tabular', objectCount: 3, iconType: 'tabular' },
  {
    name: 'Jingjin_NetworkZ_Node',
    kind: 'pointZ',
    objectCount: 698,
    iconType: 'point',
  },
  {
    name: 'modeldt_Texture',
    kind: 'unknown',
    objectCount: 47,
    iconType: 'unknown',
  },
]
```

在 `mapLayerFixtures` 后追加采样图层：

```ts
export const sampledMapLayerFixture: MapLayerState = {
  ...mapLayerFixtures[0],
  datasetName: 'Jingjin_NetworkZ_Node',
  kind: 'pointZ',
  preview: {
    datasetName: 'Jingjin_NetworkZ_Node',
    kind: 'pointZ',
    features: [],
    estimatedVertexCount: 50000,
    sampled: true,
    sampleReason: '预览达到要素上限',
  },
}
```

- [ ] **Step 2: 运行夹具测试**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/test/fixtures.test.ts
```

Expected: PASS。

- [ ] **Step 3: 扩展布局常量**

修改 `viewerTheme.ts`：

```ts
export const viewerLayout = {
  toolbarHeight: 44,
  datasetPanelWidth: 300,
  inspectorWidth: 340,
  tableCollapsedHeight: 40,
  tableHalfHeight: 260,
  tableFullMaxHeightRatio: 0.5,
}
```

如果仍有代码引用 `tableExpandedHeight`，本任务先保留兼容字段：

```ts
export const viewerLayout = {
  toolbarHeight: 44,
  datasetPanelWidth: 300,
  inspectorWidth: 340,
  tableCollapsedHeight: 40,
  tableHalfHeight: 260,
  tableExpandedHeight: 260,
  tableFullMaxHeightRatio: 0.5,
}
```

- [ ] **Step 4: 运行前端全量测试**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test
```

Expected: PASS。

- [ ] **Step 5: 提交**

```bash
cd udbx4go
git add cmd/udbx4go-viewer/frontend/src/test/fixtures.ts cmd/udbx4go-viewer/frontend/src/theme/viewerTheme.ts
git commit -m "test: expand viewer ui fixtures"
```

---

## Task 2: 优化顶部工具栏信息层级

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/TopToolbar.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/TopToolbar.test.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`

- [ ] **Step 1: 写失败测试**

修改 `TopToolbar.test.tsx`，将 props 类型改为不再包含 `tableOpen` 和 `onToggleTable`：

```ts
type TopToolbarProps = {
  currentFile: string | null
  loading: boolean
  onOpenFile: () => void
  onCloseFile: () => void
}
```

更新默认 props：

```ts
const defaultProps: TopToolbarProps = {
  currentFile: null,
  loading: false,
  onOpenFile: vi.fn(),
  onCloseFile: vi.fn(),
}
```

替换测试为：

```ts
it('未打开文件时显示状态且更多菜单不暴露关闭动作', () => {
  renderToolbar()

  expect(screen.getByText('未打开文件')).toBeInTheDocument()
  expect(screen.getByRole('button', { name: '打开文件' })).toBeEnabled()
  expect(screen.getByRole('button', { name: '更多文件操作' })).toBeDisabled()
})

it('有当前文件时可通过更多菜单关闭文件', () => {
  const onOpenFile = vi.fn()
  const onCloseFile = vi.fn()

  renderToolbar({
    currentFile: '/tmp/SampleData.udbx',
    onOpenFile,
    onCloseFile,
  })

  expect(screen.getByText('SampleData.udbx')).toBeInTheDocument()

  fireEvent.click(screen.getByRole('button', { name: '打开文件' }))
  fireEvent.click(screen.getByRole('button', { name: '更多文件操作' }))
  fireEvent.click(screen.getByRole('menuitem', { name: '关闭文件' }))

  expect(onOpenFile).toHaveBeenCalledTimes(1)
  expect(onCloseFile).toHaveBeenCalledTimes(1)
})
```

- [ ] **Step 2: 运行测试确认失败**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/components/TopToolbar.test.tsx
```

Expected: FAIL，原因是 `TopToolbar` 仍要求 `tableOpen/onToggleTable`，且没有“更多文件操作”按钮。

- [ ] **Step 3: 实现工具栏更多菜单**

修改 `TopToolbar.tsx`：

```tsx
import React from 'react'
import {
  Box,
  Button,
  CircularProgress,
  IconButton,
  Menu,
  MenuItem,
  Stack,
  Tooltip,
  Typography,
} from '@mui/material'
import {
  Close as CloseIcon,
  MoreHoriz as MoreIcon,
} from '@mui/icons-material'
import { viewerLayout } from '../theme/viewerTheme'

interface TopToolbarProps {
  currentFile: string | null
  loading: boolean
  onOpenFile: () => void
  onCloseFile: () => void
}

const getFileName = (path: string | null) => {
  if (!path) {
    return '未打开文件'
  }
  return path.split(/[\\/]/).pop() || path
}

export const TopToolbar: React.FC<TopToolbarProps> = ({
  currentFile,
  loading,
  onOpenFile,
  onCloseFile,
}) => {
  const [menuAnchor, setMenuAnchor] = React.useState<HTMLElement | null>(null)
  const menuOpen = Boolean(menuAnchor)

  const handleCloseFile = () => {
    setMenuAnchor(null)
    onCloseFile()
  }

  return (
    <Box
      component="header"
      sx={{
        height: viewerLayout.toolbarHeight,
        minHeight: viewerLayout.toolbarHeight,
        px: 1.5,
        display: 'flex',
        alignItems: 'center',
        gap: 1.5,
        borderBottom: 1,
        borderColor: 'divider',
        bgcolor: 'background.paper',
      }}
    >
      <Typography variant="subtitle2" component="h1" sx={{ whiteSpace: 'nowrap' }}>
        UDBX Viewer
      </Typography>

      <Typography
        variant="body2"
        color={currentFile ? 'text.primary' : 'text.secondary'}
        title={getFileName(currentFile)}
        sx={{ minWidth: 0, flex: 1, overflow: 'hidden', textOverflow: 'ellipsis', whiteSpace: 'nowrap' }}
      >
        {getFileName(currentFile)}
      </Typography>

      {loading && (
        <Stack direction="row" spacing={1} alignItems="center" aria-label="加载状态">
          <CircularProgress size={16} />
          <Typography variant="caption" color="text.secondary">
            加载中...
          </Typography>
        </Stack>
      )}

      <Button size="small" variant="contained" onClick={onOpenFile}>
        打开文件
      </Button>
      <Tooltip title="更多文件操作">
        <span>
          <IconButton
            size="small"
            aria-label="更多文件操作"
            disabled={!currentFile}
            onClick={(event) => setMenuAnchor(event.currentTarget)}
          >
            <MoreIcon fontSize="small" />
          </IconButton>
        </span>
      </Tooltip>
      <Menu anchorEl={menuAnchor} open={menuOpen} onClose={() => setMenuAnchor(null)}>
        <MenuItem onClick={handleCloseFile}>
          <CloseIcon fontSize="small" sx={{ mr: 1 }} />
          关闭文件
        </MenuItem>
      </Menu>
    </Box>
  )
}
```

- [ ] **Step 4: 更新 App 调用**

修改 `App.tsx` 中 `TopToolbar` 调用，删除 `tableOpen` 和 `onToggleTable`：

```tsx
<TopToolbar
  currentFile={currentFile}
  loading={loading}
  onOpenFile={handleOpenFile}
  onCloseFile={handleCloseFile}
/>
```

- [ ] **Step 5: 运行测试确认通过**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/components/TopToolbar.test.tsx src/App.test.tsx
```

Expected: PASS。

- [ ] **Step 6: 提交**

```bash
cd udbx4go
git add cmd/udbx4go-viewer/frontend/src/components/TopToolbar.tsx cmd/udbx4go-viewer/frontend/src/components/TopToolbar.test.tsx cmd/udbx4go-viewer/frontend/src/App.tsx
git commit -m "refactor: simplify viewer toolbar actions"
```

---

## Task 3: 优化数据集浏览器

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/DatasetExplorer.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/DatasetExplorer.test.tsx`

- [ ] **Step 1: 写搜索、过滤和状态徽标测试**

在 `DatasetExplorer.test.tsx` 追加：

```ts
it('支持按名称搜索并按类型过滤数据集', () => {
  renderExplorer()

  fireEvent.change(screen.getByRole('textbox', { name: '搜索数据集' }), {
    target: { value: 'Jingjin' },
  })

  expect(screen.getByText('Jingjin_NetworkZ_Node')).toBeInTheDocument()
  expect(screen.queryByText('BaseMap_P')).not.toBeInTheDocument()

  fireEvent.change(screen.getByRole('textbox', { name: '搜索数据集' }), {
    target: { value: '' },
  })
  fireEvent.click(screen.getByRole('button', { name: '未知' }))

  expect(screen.getByText('modeldt_Texture')).toBeInTheDocument()
  expect(screen.queryByText('BaseMap_P')).not.toBeInTheDocument()
})

it('长名称使用 tooltip 且已加入地图显示轻量状态', () => {
  renderExplorer()

  const longName = screen.getByText('Jingjin_NetworkZ_Node')
  expect(longName).toHaveAttribute('title', 'Jingjin_NetworkZ_Node')
  expect(screen.getByText('已加入')).toBeInTheDocument()
})
```

确保 `renderExplorer` 使用包含 `Jingjin_NetworkZ_Node` 的 fixtures，并让 `mapLayerFixtures` 或额外 map layer 包含该数据集。

- [ ] **Step 2: 运行测试确认失败**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/components/DatasetExplorer.test.tsx
```

Expected: FAIL，原因是当前没有搜索框、类型过滤和“已加入”徽标。

- [ ] **Step 3: 实现搜索过滤 UI**

在 `DatasetExplorer.tsx` 增加 imports：

```tsx
import {
  AddCircleOutline as AddIcon,
  CropDin as RegionIcon,
  HelpOutline as UnknownIcon,
  LocationOn as PointIcon,
  Search as SearchIcon,
  ShowChart as LineIcon,
  TableChart as TableIcon,
} from '@mui/icons-material'
import {
  Box,
  Chip,
  InputAdornment,
  List,
  ListItem,
  ListItemButton,
  ListItemIcon,
  ListItemText,
  Paper,
  Stack,
  TextField,
  ToggleButton,
  ToggleButtonGroup,
  Tooltip,
  Typography,
} from '@mui/material'
```

增加过滤类型：

```ts
type DatasetFilter = 'all' | 'spatial' | 'tabular' | 'unknown'

const isSpatialDataset = (dataset: DatasetInfo) =>
  ['point', 'pointZ', 'line', 'lineZ', 'region', 'regionZ'].includes(dataset.kind)

const matchesFilter = (dataset: DatasetInfo, filter: DatasetFilter) => {
  if (filter === 'all') {
    return true
  }
  if (filter === 'spatial') {
    return isSpatialDataset(dataset)
  }
  if (filter === 'tabular') {
    return dataset.kind === 'tabular'
  }
  return dataset.kind === 'unknown' || dataset.iconType === 'unknown'
}
```

在组件内增加状态和过滤：

```tsx
const [query, setQuery] = React.useState('')
const [filter, setFilter] = React.useState<DatasetFilter>('all')
const normalizedQuery = query.trim().toLowerCase()
const visibleDatasets = datasets.filter((dataset) => {
  const nameMatched = normalizedQuery === '' || dataset.name.toLowerCase().includes(normalizedQuery)
  return nameMatched && matchesFilter(dataset, filter)
})
```

把顶部标题区替换为搜索和过滤：

```tsx
<Box sx={{ p: 1.5, borderBottom: 1, borderColor: 'divider' }}>
  <Stack spacing={1}>
    <Stack direction="row" alignItems="baseline" justifyContent="space-between">
      <Typography variant="subtitle2">数据集</Typography>
      <Typography variant="caption" color="text.secondary">
        {datasets.length} 个
      </Typography>
    </Stack>
    <TextField
      size="small"
      value={query}
      onChange={(event) => setQuery(event.target.value)}
      placeholder="搜索数据集"
      inputProps={{ 'aria-label': '搜索数据集' }}
      InputProps={{
        startAdornment: (
          <InputAdornment position="start">
            <SearchIcon fontSize="small" />
          </InputAdornment>
        ),
      }}
    />
    <ToggleButtonGroup
      size="small"
      exclusive
      value={filter}
      onChange={(_, nextFilter: DatasetFilter | null) => {
        if (nextFilter) {
          setFilter(nextFilter)
        }
      }}
      aria-label="数据集类型过滤"
      fullWidth
    >
      <ToggleButton value="all" aria-label="全部">全部</ToggleButton>
      <ToggleButton value="spatial" aria-label="空间">空间</ToggleButton>
      <ToggleButton value="tabular" aria-label="表格">表格</ToggleButton>
      <ToggleButton value="unknown" aria-label="未知">未知</ToggleButton>
    </ToggleButtonGroup>
  </Stack>
</Box>
```

渲染 `visibleDatasets`，每行使用轻量徽标和 tooltip：

```tsx
<ListItemButton selected={isSelected} onClick={() => onSelectDataset(dataset.name)} sx={{ minHeight: 56, pr: 1 }}>
  <ListItemIcon sx={{ minWidth: 40 }}>{getDatasetIcon(dataset.iconType)}</ListItemIcon>
  <ListItemText
    primary={
      <Typography variant="body2" noWrap title={dataset.name}>
        {dataset.name}
      </Typography>
    }
    secondary={`${dataset.kind === 'unknown' ? '未知类型' : dataset.kind} · ${dataset.objectCount} 条`}
    secondaryTypographyProps={{ noWrap: true, title: `${dataset.kind} · ${dataset.objectCount} 条` }}
  />
  {isMapLayer ? (
    <Chip label="已加入" size="small" variant="filled" sx={{ bgcolor: 'primary.light', color: 'primary.dark' }} />
  ) : isSpatialDataset(dataset) ? (
    <Tooltip title="加入地图">
      <AddIcon fontSize="small" color="action" />
    </Tooltip>
  ) : null}
</ListItemButton>
```

- [ ] **Step 4: 运行测试确认通过**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/components/DatasetExplorer.test.tsx
```

Expected: PASS。

- [ ] **Step 5: 提交**

```bash
cd udbx4go
git add cmd/udbx4go-viewer/frontend/src/components/DatasetExplorer.tsx cmd/udbx4go-viewer/frontend/src/components/DatasetExplorer.test.tsx
git commit -m "feat: improve viewer dataset browser"
```

---

## Task 4: 属性表抽屉改为三态并提升表格密度

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/AttributeTableDrawer.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/DataTable.tsx`
- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/AttributeTableDrawer.test.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/AppShell.tsx`

- [ ] **Step 1: 创建失败测试**

创建 `AttributeTableDrawer.test.tsx`：

```tsx
import { ThemeProvider } from '@mui/material/styles'
import { fireEvent, render, screen } from '@testing-library/react'
import { describe, expect, it, vi } from 'vitest'
import { pageDataFixture, selectedFeatureFixture } from '../test/fixtures'
import { viewerTheme } from '../theme/viewerTheme'
import { AttributeTableDrawer } from './AttributeTableDrawer'

describe('AttributeTableDrawer', () => {
  it('折叠时只显示标题摘要和展开动作', () => {
    const onModeChange = vi.fn()

    render(
      <ThemeProvider theme={viewerTheme}>
        <AttributeTableDrawer
          mode="collapsed"
          pageData={pageDataFixture}
          datasetName="BaseMap_P"
          selectedFeature={selectedFeatureFixture}
          onModeChange={onModeChange}
          onFeatureSelect={vi.fn()}
          onPageChange={vi.fn()}
        />
      </ThemeProvider>,
    )

    expect(screen.getByText('BaseMap_P')).toBeInTheDocument()
    expect(screen.getByText('第 1 / 2 页 · 共 2 条记录')).toBeInTheDocument()
    expect(screen.queryByRole('grid')).not.toBeInTheDocument()

    fireEvent.click(screen.getByRole('button', { name: '半展开属性表' }))
    expect(onModeChange).toHaveBeenCalledWith('half')
  })

  it('半展开时显示表格并在标题栏分页', () => {
    const onPageChange = vi.fn()

    render(
      <ThemeProvider theme={viewerTheme}>
        <AttributeTableDrawer
          mode="half"
          pageData={pageDataFixture}
          datasetName="BaseMap_P"
          selectedFeature={selectedFeatureFixture}
          onModeChange={vi.fn()}
          onFeatureSelect={vi.fn()}
          onPageChange={onPageChange}
        />
      </ThemeProvider>,
    )

    expect(screen.getByRole('grid')).toBeInTheDocument()
    fireEvent.click(screen.getByRole('button', { name: 'Go to page 2' }))
    expect(onPageChange).toHaveBeenCalledWith(2)
  })
})
```

- [ ] **Step 2: 运行测试确认失败**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/components/AttributeTableDrawer.test.tsx
```

Expected: FAIL，原因是 `mode/onModeChange` 不存在。

- [ ] **Step 3: 修改 AttributeTableDrawer API**

在 `AttributeTableDrawer.tsx` 定义：

```ts
export type AttributeTableMode = 'collapsed' | 'half' | 'full'
```

替换 props：

```ts
interface AttributeTableDrawerProps {
  mode: AttributeTableMode
  pageData: PageData | null
  datasetName: string | null
  selectedFeature: { datasetName: string; featureID: number } | null
  onModeChange: (mode: AttributeTableMode) => void
  onFeatureSelect: (datasetName: string, featureID: number) => void
  onPageChange: (page: number) => void
}
```

增加高度计算：

```ts
const getDrawerHeight = (mode: AttributeTableMode) => {
  if (mode === 'collapsed') {
    return viewerLayout.tableCollapsedHeight
  }
  if (mode === 'full') {
    return '50vh'
  }
  return viewerLayout.tableHalfHeight
}
```

标题栏分页：

```tsx
{pageData && mode !== 'collapsed' && (
  <Pagination
    size="small"
    count={pageData.totalPages}
    page={pageData.currentPage}
    onChange={(_, page) => onPageChange(page)}
    color="primary"
    showFirstButton
    showLastButton
  />
)}
```

三态按钮：

```tsx
<Tooltip title="折叠属性表">
  <span>
    <IconButton
      size="small"
      aria-label="折叠属性表"
      disabled={mode === 'collapsed'}
      onClick={() => onModeChange('collapsed')}
    >
      <CollapseTableIcon fontSize="small" />
    </IconButton>
  </span>
</Tooltip>
<Tooltip title="半展开属性表">
  <IconButton size="small" aria-label="半展开属性表" onClick={() => onModeChange('half')}>
    <TableRowsIcon fontSize="small" />
  </IconButton>
</Tooltip>
<Tooltip title="全展开属性表">
  <span>
    <IconButton
      size="small"
      aria-label="全展开属性表"
      disabled={mode === 'full'}
      onClick={() => onModeChange('full')}
    >
      <ExpandTableIcon fontSize="small" />
    </IconButton>
  </span>
</Tooltip>
```

仅在非折叠时渲染表格：

```tsx
{mode !== 'collapsed' && (
  <Box sx={{ flex: 1, minHeight: 0 }}>
    <DataTable
      pageData={pageData}
      datasetName={datasetName}
      selectedFeature={selectedFeature}
      onFeatureSelect={onFeatureSelect}
    />
  </Box>
)}
```

- [ ] **Step 4: 修改 DataTable 去掉分页 props**

把 `DataTableProps` 改为：

```ts
interface DataTableProps {
  pageData: PageData | null
  datasetName: string | null
  selectedFeature: { datasetName: string; featureID: number } | null
  onFeatureSelect: (datasetName: string, featureID: number) => void
}
```

删除 `Pagination`、`Stack` imports 和底部分页 `<Box>`。

在 `DataGrid` 加入紧凑样式：

```tsx
sx={{
  border: 'none',
  '& .MuiDataGrid-cell': {
    fontSize: '0.8125rem',
    py: 0,
  },
  '& .MuiDataGrid-columnHeader': {
    fontWeight: 600,
    fontSize: '0.75rem',
  },
  '& .MuiDataGrid-row.Mui-selected': {
    bgcolor: 'primary.light',
  },
}}
```

- [ ] **Step 5: 修改 App 使用三态**

在 `App.tsx` 引入类型：

```ts
import type { AttributeTableMode } from './components/AttributeTableDrawer'
```

替换状态：

```tsx
const [tableMode, setTableMode] = React.useState<AttributeTableMode>('half')
```

传入 drawer：

```tsx
<AttributeTableDrawer
  mode={tableMode}
  pageData={pageData}
  datasetName={activeTableDataset}
  selectedFeature={selectedMapFeature}
  onModeChange={setTableMode}
  onFeatureSelect={selectFeature}
  onPageChange={handlePageChange}
/>
```

- [ ] **Step 6: 运行相关测试**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/components/AttributeTableDrawer.test.tsx src/App.test.tsx
```

Expected: PASS。

- [ ] **Step 7: 提交**

```bash
cd udbx4go
git add cmd/udbx4go-viewer/frontend/src/components/AttributeTableDrawer.tsx cmd/udbx4go-viewer/frontend/src/components/AttributeTableDrawer.test.tsx cmd/udbx4go-viewer/frontend/src/components/DataTable.tsx cmd/udbx4go-viewer/frontend/src/App.tsx cmd/udbx4go-viewer/frontend/src/components/AppShell.tsx
git commit -m "feat: add three-state attribute table drawer"
```

---

## Task 5: 右侧检查器增加图层/属性/样式 tabs

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/InspectorPanel.tsx`
- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/InspectorPanel.test.tsx`

- [ ] **Step 1: 创建失败测试**

创建 `InspectorPanel.test.tsx`：

```tsx
import { ThemeProvider } from '@mui/material/styles'
import { fireEvent, render, screen } from '@testing-library/react'
import { describe, expect, it, vi } from 'vitest'
import { featureAttributesFixture, mapLayerFixtures } from '../test/fixtures'
import { viewerTheme } from '../theme/viewerTheme'
import { InspectorPanel } from './InspectorPanel'

const renderInspector = () => render(
  <ThemeProvider theme={viewerTheme}>
    <InspectorPanel
      layers={mapLayerFixtures}
      selectedFeatureAttributes={featureAttributesFixture}
      onLayerVisibleChange={vi.fn()}
      onRemoveLayer={vi.fn()}
    />
  </ThemeProvider>,
)

describe('InspectorPanel', () => {
  it('默认显示图层 tab 并可切换到属性和样式', () => {
    renderInspector()

    expect(screen.getByRole('tab', { name: '图层' })).toHaveAttribute('aria-selected', 'true')
    expect(screen.getByText('地图图层')).toBeInTheDocument()

    fireEvent.click(screen.getByRole('tab', { name: '属性' }))
    expect(screen.getByText('要素属性')).toBeInTheDocument()
    expect(screen.getByText('BaseMap_P')).toBeInTheDocument()

    fireEvent.click(screen.getByRole('tab', { name: '样式' }))
    expect(screen.getByText('样式设置将在后续版本支持')).toBeInTheDocument()
  })
})
```

- [ ] **Step 2: 运行测试确认失败**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/components/InspectorPanel.test.tsx
```

Expected: FAIL，原因是当前没有 tabs。

- [ ] **Step 3: 实现 tabs**

修改 `InspectorPanel.tsx`：

```tsx
import React from 'react'
import { Box, Tab, Tabs, Typography } from '@mui/material'
import { FeaturePanel } from './FeaturePanel'
import { LayerPanel } from './LayerPanel'
import type { FeatureAttributes, MapLayerState } from '../types'

type InspectorTab = 'layers' | 'properties' | 'styles'
```

组件内部状态：

```tsx
const [tab, setTab] = React.useState<InspectorTab>('layers')

React.useEffect(() => {
  if (selectedFeatureAttributes) {
    setTab('properties')
  }
}, [selectedFeatureAttributes])
```

渲染：

```tsx
<Box sx={{ height: '100%', display: 'flex', flexDirection: 'column', minHeight: 0, bgcolor: 'background.paper' }}>
  <Tabs
    value={tab}
    onChange={(_, nextTab: InspectorTab) => setTab(nextTab)}
    variant="fullWidth"
    aria-label="检查器视图"
    sx={{ minHeight: 40, borderBottom: 1, borderColor: 'divider' }}
  >
    <Tab value="layers" label="图层" sx={{ minHeight: 40 }} />
    <Tab value="properties" label="属性" sx={{ minHeight: 40 }} />
    <Tab value="styles" label="样式" sx={{ minHeight: 40 }} />
  </Tabs>
  <Box sx={{ flex: 1, minHeight: 0, overflow: 'hidden' }}>
    {tab === 'layers' && (
      <LayerPanel layers={layers} onVisibleChange={onLayerVisibleChange} onRemoveLayer={onRemoveLayer} />
    )}
    {tab === 'properties' && <FeaturePanel attributes={selectedFeatureAttributes} />}
    {tab === 'styles' && (
      <Box sx={{ px: 2, py: 3 }}>
        <Typography variant="body2" color="text.secondary">
          样式设置将在后续版本支持
        </Typography>
      </Box>
    )}
  </Box>
</Box>
```

- [ ] **Step 4: 运行测试确认通过**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/components/InspectorPanel.test.tsx src/components/FeaturePanel.test.tsx src/components/LayerPanel.test.tsx
```

Expected: PASS。

- [ ] **Step 5: 提交**

```bash
cd udbx4go
git add cmd/udbx4go-viewer/frontend/src/components/InspectorPanel.tsx cmd/udbx4go-viewer/frontend/src/components/InspectorPanel.test.tsx
git commit -m "feat: add viewer inspector tabs"
```

---

## Task 6: 优化图层面板操作和采样状态

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/LayerPanel.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/LayerPanel.test.tsx`

- [ ] **Step 1: 写失败测试**

在 `LayerPanel.test.tsx` 追加：

```tsx
import { sampledMapLayerFixture } from '../test/fixtures'
```

新增测试：

```tsx
it('通过更多菜单移除图层并显示采样状态', () => {
  const onRemoveLayer = vi.fn()

  renderLayerPanel({
    layers: [sampledMapLayerFixture],
    onRemoveLayer,
  })

  expect(screen.getByText('预览达到要素上限')).toBeInTheDocument()

  fireEvent.click(screen.getByRole('button', { name: 'Jingjin_NetworkZ_Node 更多操作' }))
  fireEvent.click(screen.getByRole('menuitem', { name: '移除图层' }))

  expect(onRemoveLayer).toHaveBeenCalledWith('Jingjin_NetworkZ_Node')
})
```

- [ ] **Step 2: 运行测试确认失败**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/components/LayerPanel.test.tsx
```

Expected: FAIL，原因是没有更多菜单，采样原因没有独立显示。

- [ ] **Step 3: 实现图层更多菜单**

修改 imports：

```tsx
import {
  Box,
  Checkbox,
  IconButton,
  List,
  ListItem,
  ListItemText,
  Menu,
  MenuItem,
  Stack,
  Tooltip,
  Typography,
} from '@mui/material'
import {
  DeleteOutline as DeleteIcon,
  MoreHoriz as MoreIcon,
  PaletteOutlined as StyleIcon,
  WarningAmber as WarningIcon,
} from '@mui/icons-material'
```

增加状态：

```tsx
const [menuLayer, setMenuLayer] = React.useState<string | null>(null)
const [menuAnchor, setMenuAnchor] = React.useState<HTMLElement | null>(null)
const menuOpen = Boolean(menuAnchor)
```

更多按钮：

```tsx
<Tooltip title="更多操作">
  <IconButton
    edge="end"
    size="small"
    aria-label={`${layer.datasetName} 更多操作`}
    onClick={(event) => {
      setMenuLayer(layer.datasetName)
      setMenuAnchor(event.currentTarget)
    }}
  >
    <MoreIcon fontSize="small" />
  </IconButton>
</Tooltip>
```

菜单：

```tsx
<Menu anchorEl={menuAnchor} open={menuOpen} onClose={() => setMenuAnchor(null)}>
  <MenuItem disabled>
    <StyleIcon fontSize="small" sx={{ mr: 1 }} />
    样式设置
  </MenuItem>
  <MenuItem
    onClick={() => {
      if (menuLayer) {
        onRemoveLayer(menuLayer)
      }
      setMenuAnchor(null)
      setMenuLayer(null)
    }}
  >
    <DeleteIcon fontSize="small" sx={{ mr: 1 }} />
    移除图层
  </MenuItem>
</Menu>
```

采样状态：

```tsx
const sampleReason = layer.preview?.sampled ? layer.preview.sampleReason || '已采样预览' : null
```

在 secondary 中渲染：

```tsx
secondary={
  <Stack spacing={0.25}>
    <Typography variant="caption" color={layer.error ? 'error' : 'text.secondary'} noWrap title={getLayerStatus(layer)}>
      {getLayerStatus(layer)}
    </Typography>
    {sampleReason && (
      <Stack direction="row" spacing={0.5} alignItems="center">
        <WarningIcon color="warning" sx={{ fontSize: 14 }} />
        <Typography variant="caption" color="warning.main" noWrap title={sampleReason}>
          {sampleReason}
        </Typography>
      </Stack>
    )}
  </Stack>
}
secondaryTypographyProps={{ component: 'div' }}
```

- [ ] **Step 4: 运行测试确认通过**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/components/LayerPanel.test.tsx
```

Expected: PASS。

- [ ] **Step 5: 提交**

```bash
cd udbx4go
git add cmd/udbx4go-viewer/frontend/src/components/LayerPanel.tsx cmd/udbx4go-viewer/frontend/src/components/LayerPanel.test.tsx
git commit -m "feat: improve viewer layer panel interactions"
```

---

## Task 7: 优化地图空状态、采样提示和属性面板

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/MapWorkspace.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/MapWorkspace.test.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/FeaturePanel.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/components/FeaturePanel.test.tsx`

- [ ] **Step 1: 写地图采样提示测试**

在 `MapWorkspace.test.tsx` 中追加：

```tsx
import { sampledMapLayerFixture } from '../test/fixtures'
```

新增测试：

```tsx
it('存在采样图层时显示轻量采样提示', () => {
  render(
    <ThemeProvider theme={viewerTheme}>
      <MapWorkspace
        layers={[sampledMapLayerFixture]}
        selectedFeature={null}
        onFeatureSelect={vi.fn()}
      />
    </ThemeProvider>,
  )

  expect(screen.getByText('部分图层为采样预览')).toBeInTheDocument()
})
```

- [ ] **Step 2: 写属性面板 tooltip 测试**

在 `FeaturePanel.test.tsx` 的属性测试中追加：

```tsx
expect(screen.getByText('示例点')).toHaveAttribute('title', '示例点')
expect(screen.getByText('Name')).toHaveAttribute('title', 'Name')
```

- [ ] **Step 3: 运行测试确认失败**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/components/MapWorkspace.test.tsx src/components/FeaturePanel.test.tsx
```

Expected: FAIL，原因是地图没有采样提示，属性值 title 不完整。

- [ ] **Step 4: 实现地图采样提示**

在 `MapWorkspace.tsx` 中添加：

```tsx
const sampledLayerCount = layers.filter((layer) => layer.preview?.sampled).length
```

在地图工具区附近渲染：

```tsx
{sampledLayerCount > 0 && (
  <Box
    sx={{
      position: 'absolute',
      left: 12,
      bottom: 12,
      px: 1,
      py: 0.5,
      borderRadius: 1,
      bgcolor: 'background.paper',
      border: 1,
      borderColor: 'divider',
    }}
  >
    <Typography variant="caption" color="warning.main">
      部分图层为采样预览
    </Typography>
  </Box>
)}
```

把空状态文案改为：

```tsx
<EmptyState title="从左侧选择空间数据集加入地图" />
```

- [ ] **Step 5: 优化 FeaturePanel key-value**

在 `FeaturePanel.tsx` 中确保字段名和值都有 title：

```tsx
<Typography variant="caption" color="text.secondary" noWrap title={key}>
  {key}
</Typography>
<Typography variant="body2" noWrap title={value}>
  {value}
</Typography>
```

如果当前已有该结构，保持不变，只补测试期望。

- [ ] **Step 6: 运行测试确认通过**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/components/MapWorkspace.test.tsx src/components/FeaturePanel.test.tsx
```

Expected: PASS。

- [ ] **Step 7: 提交**

```bash
cd udbx4go
git add cmd/udbx4go-viewer/frontend/src/components/MapWorkspace.tsx cmd/udbx4go-viewer/frontend/src/components/MapWorkspace.test.tsx cmd/udbx4go-viewer/frontend/src/components/FeaturePanel.tsx cmd/udbx4go-viewer/frontend/src/components/FeaturePanel.test.tsx
git commit -m "feat: improve viewer map and feature feedback"
```

---

## Task 8: App 状态装配和最终验证

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/App.test.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/README.md`

- [ ] **Step 1: 写 App 装配测试**

在 `App.test.tsx` 中补充或更新断言：

```tsx
it('默认使用半展开属性表并向检查器传入图层和属性', () => {
  render(<App />)

  expect(screen.getByText('第 1 / 2 页 · 共 2 条记录')).toBeInTheDocument()
  expect(screen.getByRole('tab', { name: '图层' })).toBeInTheDocument()
})
```

如果 `App.test.tsx` 已 mock 子组件，则断言 mock props：

```ts
expect(capturedTableDrawerProps?.mode).toBe('half')
expect(capturedInspectorPanelProps?.layers).toEqual(mockUseUDBXState.mapLayers)
```

- [ ] **Step 2: 运行 App 测试确认失败或通过**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/App.test.tsx
```

Expected: 如果 Task 4 已完成且 App 测试未更新，先 FAIL；更新后 PASS。

- [ ] **Step 3: 更新 README 手工验收脚本**

修改 `udbx4go/cmd/udbx4go-viewer/README.md` 的 UI 手工验收部分，追加：

```text
13. 长数据集名称不被“已加入”状态覆盖，hover 可看到完整名称。
14. 左侧数据集可按名称搜索，并可按全部、空间、表格、未知过滤。
15. 属性表支持折叠、半展开和全展开，默认不会长期压缩地图。
16. 右侧检查器可在图层、属性、样式之间切换。
17. 图层移除操作位于更多菜单中，不常驻暴露删除按钮。
18. 采样预览图层在图层面板和地图区域都有轻量提示。
```

- [ ] **Step 4: 前端全量测试**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test
```

Expected: PASS。

- [ ] **Step 5: 前端构建**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run build
```

Expected: 退出码 0；允许既有 Vite `'use client' was ignored` 和 chunk size warning。

- [ ] **Step 6: Wails 构建**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer
wails build
```

Expected: 退出码 0，生成 `build/bin/udbx4go-viewer-wails.app`。

- [ ] **Step 7: 清理构建副作用**

Run:

```bash
cd udbx4go
git status --short
```

如果 `wails build` 改写以下文件且只是格式副作用，恢复它们：

```bash
git checkout -- cmd/udbx4go-viewer/frontend/package.json.md5 cmd/udbx4go-viewer/frontend/wailsjs/go/models.ts
```

不要恢复真实源代码改动。

- [ ] **Step 8: 提交**

```bash
cd udbx4go
git add cmd/udbx4go-viewer/frontend/src/App.tsx cmd/udbx4go-viewer/frontend/src/App.test.tsx cmd/udbx4go-viewer/README.md
git commit -m "docs: update viewer ui ux validation"
```

## 计划自检

- 设计文档中的 P0 项已覆盖：数据集长名称、省略和 tooltip；“已加入”轻量徽标；属性表三态；图层删除进入更多菜单；表格行选中反馈。
- 设计文档中的 P1 项已覆盖：右侧 tabs；数据集搜索过滤；图层采样状态；地图采样提示。
- 后端、SDK、OpenLayers 数据契约不在修改范围内。
- 每个任务都有测试、运行命令和提交点。
- 最终验证包含 `npm test`、`npm run build` 和 `wails build`。
