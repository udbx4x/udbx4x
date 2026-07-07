# udbx-viewer UI Interaction Refactor Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将 `udbx4go-viewer` 前端重构为符合 `docs/standards/viewer-ui-design-system.md` 的轻量地图工作台界面，并保持现有多图层空间预览、图层显隐/移除、地图与属性表联动能力不回退。

**Architecture:** 本次只重构 viewer 前端 UI 与交互组织，不修改 UDBX 解析、Go 后端 API 或 OpenLayers adapter 数据契约。重构后由 `AppShell` 负责整体工作台布局，`TopToolbar`、`DatasetExplorer`、`MapWorkspace`、`InspectorPanel`、`LayerPanel`、`FeaturePanel`、`AttributeTableDrawer` 分别承担单一 UI 职责；`useUDBX` 继续作为业务状态来源，新增少量纯 UI 状态控制属性表抽屉和检查器折叠。

**Tech Stack:** Wails v2、React 18、TypeScript、MUI v7、MUI X DataGrid、OpenLayers、`udbx4go` SDK、真实样本 `data/SampleData.udbx`。

---

## 当前基线

当前 viewer 已具备：

- 打开和关闭本地 `.udbx` 文件。
- 列出数据集。
- 分页查看属性表。
- 使用 OpenLayers 在一副地图中同时预览多个空间数据集。
- 图层显隐、移除和适配全部可见图层。
- 地图要素点击与属性表行点击按 `datasetName + SmID` 单选联动。
- 图层样式已有 `LayerStyle` 抽象模型。

当前 UI 的主要问题：

- `SpatialPreviewPanel` 同时承载地图、图层列表和属性摘要，职责混杂。
- `App.tsx` 将属性表固定放在下半区，长期压缩地图。
- 顶部仍使用原生 `button`，未纳入 MUI theme 和设计 token。
- `style.css` / `App.css` 仍保留 Wails 模板样式，包含深色背景、居中文本和旧按钮样式。
- 右侧检查器缺失，图层、属性和后续样式设置入口没有稳定位置。

## 非目标

- 不修改 Go 后端 UDBX 读取逻辑。
- 不修改 Wails 生成文件。
- 不新增完整图层样式编辑器。
- 不新增在线底图、投影转换、空间查询、过滤、导出或编辑能力。
- 不引入新的 UI 框架或图标库。
- 不提交 `frontend/dist` 构建产物。

## 设计依据

必须遵守：

- `docs/standards/viewer-ui-design-system.md`
- `docs/superpowers/specs/2026-07-06-udbx-viewer-spatial-preview-rendering-design.md`
- `docs/superpowers/plans/2026-07-07-udbx-viewer-openlayers-integration-plan.md`
- `udbx4go/cmd/udbx4go-viewer/README.md`

## 文件结构

计划新增：

- `udbx4go/cmd/udbx4go-viewer/frontend/src/theme/viewerTheme.ts`：MUI theme、设计 token、图层颜色和通用尺寸。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/AppShell.tsx`：整体工作台布局。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/TopToolbar.tsx`：顶部文件和视图工具栏。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/DatasetExplorer.tsx`：替代 `DatasetList` 的左侧数据集浏览器。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/MapWorkspace.tsx`：只负责地图画布、空状态和地图工具。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/InspectorPanel.tsx`：右侧检查器容器。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/LayerPanel.tsx`：替代 `MapLayerList` 的图层面板。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/FeaturePanel.tsx`：选中要素属性摘要面板。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/AttributeTableDrawer.tsx`：底部属性表抽屉。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/EmptyState.tsx`：统一空状态组件。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/test/fixtures.ts`：前端组件测试夹具。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/test/setup.ts`：Vitest / Testing Library 测试初始化。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/*.test.tsx`：组件级测试。

计划修改：

- `udbx4go/cmd/udbx4go-viewer/frontend/package.json`：新增测试脚本和测试依赖。
- `udbx4go/cmd/udbx4go-viewer/frontend/package-lock.json`：随依赖更新。
- `udbx4go/cmd/udbx4go-viewer/frontend/vite.config.ts`：配置 Vitest jsdom 测试环境。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/vite-env.d.ts`：加入 Vitest 类型引用。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/main.tsx`：保持入口，必要时只调整格式。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`：改为业务状态装配和 UI 状态控制，不再直接写大布局。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/DataTable.tsx`：去掉 Paper 外壳，由抽屉负责容器；保留表格渲染和行选择。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/SpatialPreviewPanel.tsx`：拆分后删除或改为兼容导出，最终不再由 `App.tsx` 使用。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/MapLayerList.tsx`：拆分后删除或改为兼容导出，最终不再由 `App.tsx` 使用。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/DatasetList.tsx`：拆分后删除或改为兼容导出，最终不再由 `App.tsx` 使用。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/components/StatusBar.tsx`：顶部工具栏接管文件状态后删除或不再使用。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/style.css`：清理 Wails 模板样式，改为全局 reset、字体和 CSS 变量。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/App.css`：删除无用模板样式；若无引用则删除文件。
- `udbx4go/cmd/udbx4go-viewer/README.md`：更新 UI 布局和手工验收脚本。

---

## 任务 1：建立前端测试基础

**文件：**
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/package.json`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/package-lock.json`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/vite.config.ts`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/vite-env.d.ts`
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/test/setup.ts`
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/test/fixtures.ts`

- [ ] **步骤 1：安装测试依赖**

运行：

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

预期：

- `package.json` 出现测试依赖。
- `package-lock.json` 更新。
- 命令退出码为 0。

- [ ] **步骤 2：修改 `package.json` 脚本**

将 `scripts` 调整为：

```json
{
  "dev": "vite",
  "build": "tsc && vite build",
  "preview": "vite preview",
  "test": "vitest run",
  "test:watch": "vitest"
}
```

预期：

- `npm run test` 可以被调用。

- [ ] **步骤 3：配置 Vitest**

修改 `udbx4go/cmd/udbx4go-viewer/frontend/vite.config.ts` 为：

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
    globals: true,
  },
})
```

如果 TypeScript 提示 `test` 不是 `UserConfig` 属性，在文件顶部使用：

```ts
/// <reference types="vitest" />
```

预期：

- Vite build 行为不变。
- Vitest 使用 jsdom。

- [ ] **步骤 4：加入 Vitest 类型引用**

在 `udbx4go/cmd/udbx4go-viewer/frontend/src/vite-env.d.ts` 顶部追加：

```ts
/// <reference types="vitest/globals" />
```

预期：

- 测试文件可直接使用 `describe`、`it`、`expect`。

- [ ] **步骤 5：新增测试初始化文件**

创建 `udbx4go/cmd/udbx4go-viewer/frontend/src/test/setup.ts`：

```ts
import '@testing-library/jest-dom/vitest'
```

预期：

- 测试可使用 `toBeInTheDocument()` 等 matcher。

- [ ] **步骤 6：新增组件测试夹具**

创建 `udbx4go/cmd/udbx4go-viewer/frontend/src/test/fixtures.ts`：

```ts
import type {
  DatasetInfo,
  FeatureAttributes,
  MapLayerState,
  PageData,
  SelectedMapFeature,
} from '../types'

export const datasetFixtures: DatasetInfo[] = [
  { name: 'BaseMap_P', kind: 'point', objectCount: 10, iconType: 'point' },
  { name: 'BaseMap_L', kind: 'line', objectCount: 8, iconType: 'line' },
  { name: 'BaseMap_R', kind: 'region', objectCount: 6, iconType: 'region' },
  { name: 'TabularDT', kind: 'tabular', objectCount: 3, iconType: 'tabular' },
]

export const selectedFeatureFixture: SelectedMapFeature = {
  datasetName: 'BaseMap_P',
  featureID: 1,
}

export const featureAttributesFixture: FeatureAttributes = {
  datasetName: 'BaseMap_P',
  id: 1,
  geometryType: 'Point',
  properties: {
    Name: '示例点',
    Category: 'POI',
    Code: 'P001',
  },
}

export const pageDataFixture: PageData = {
  columns: ['SmID', 'Name', 'Category'],
  rows: [
    ['1', '示例点', 'POI'],
    ['2', '第二个点', 'POI'],
  ],
  currentPage: 1,
  totalPages: 2,
}

export const mapLayerFixtures: MapLayerState[] = [
  {
    datasetName: 'BaseMap_P',
    kind: 'point',
    visible: true,
    loading: false,
    error: null,
    summary: null,
    preview: {
      datasetName: 'BaseMap_P',
      kind: 'point',
      features: [],
      estimatedVertexCount: 0,
      sampled: false,
    },
    style: {
      point: { radius: 4, fillColor: '#1971C2', strokeColor: '#FFFFFF', strokeWidth: 1 },
      line: { strokeColor: '#1971C2', strokeWidth: 1.5 },
      polygon: { fillColor: 'rgba(25, 113, 194, 0.16)', strokeColor: '#1971C2', strokeWidth: 1.5 },
      selected: {
        color: '#E85D04',
        pointRadius: 6,
        strokeWidth: 3,
        fillColor: 'rgba(232, 93, 4, 0.24)',
      },
    },
  },
]
```

预期：

- 测试夹具不依赖 Wails 后端。

- [ ] **步骤 7：运行测试命令确认空测试集状态**

运行：

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run test -- --passWithNoTests
```

预期：

- 命令退出码为 0。

- [ ] **步骤 8：提交**

```bash
git -C /Users/zhangyuting/github/udbx4x/udbx4go add cmd/udbx4go-viewer/frontend/package.json cmd/udbx4go-viewer/frontend/package-lock.json cmd/udbx4go-viewer/frontend/vite.config.ts cmd/udbx4go-viewer/frontend/src/vite-env.d.ts cmd/udbx4go-viewer/frontend/src/test/setup.ts cmd/udbx4go-viewer/frontend/src/test/fixtures.ts
git -C /Users/zhangyuting/github/udbx4x/udbx4go commit -m "test: add viewer frontend component test setup"
```

预期：

- 生成一个只包含测试基础设施的提交。

## 任务 2：落地设计 token 和全局样式

**文件：**
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/theme/viewerTheme.ts`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/style.css`
- 删除或清空：`udbx4go/cmd/udbx4go-viewer/frontend/src/App.css`

- [ ] **步骤 1：新增 theme 文件**

创建 `udbx4go/cmd/udbx4go-viewer/frontend/src/theme/viewerTheme.ts`：

```ts
import { createTheme } from '@mui/material/styles'

export const viewerColors = {
  bg: '#F6F8FA',
  surface: '#FFFFFF',
  surfaceMuted: '#F9FAFB',
  mapBg: '#EEF2F5',
  textPrimary: '#17202A',
  textSecondary: '#52616F',
  textTertiary: '#8492A0',
  border: '#DDE3EA',
  borderSubtle: '#E8EDF2',
  accent: '#0B7FAB',
  accentHover: '#096C91',
  accentSoft: '#E5F4F9',
  success: '#2E7D32',
  warning: '#B26A00',
  danger: '#C62828',
  selection: '#E85D04',
}

export const viewerLayerColors = {
  point: '#1971C2',
  line: '#2B8A3E',
  polygon: '#F08C00',
  selection: '#E85D04',
}

export const viewerLayout = {
  toolbarHeight: 44,
  datasetPanelWidth: 280,
  inspectorWidth: 320,
  tableCollapsedHeight: 40,
  tableExpandedHeight: 280,
}

export const viewerTheme = createTheme({
  palette: {
    mode: 'light',
    background: {
      default: viewerColors.bg,
      paper: viewerColors.surface,
    },
    primary: {
      main: viewerColors.accent,
      dark: viewerColors.accentHover,
      light: viewerColors.accentSoft,
      contrastText: '#FFFFFF',
    },
    text: {
      primary: viewerColors.textPrimary,
      secondary: viewerColors.textSecondary,
    },
    divider: viewerColors.border,
    error: {
      main: viewerColors.danger,
    },
    warning: {
      main: viewerColors.warning,
    },
    success: {
      main: viewerColors.success,
    },
  },
  typography: {
    fontFamily:
      '-apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", "Noto Sans CJK SC", sans-serif',
    h6: {
      fontSize: 18,
      lineHeight: '26px',
      fontWeight: 600,
    },
    subtitle1: {
      fontSize: 16,
      lineHeight: '24px',
      fontWeight: 600,
    },
    subtitle2: {
      fontSize: 14,
      lineHeight: '20px',
      fontWeight: 600,
    },
    body1: {
      fontSize: 14,
      lineHeight: '22px',
    },
    body2: {
      fontSize: 13,
      lineHeight: '20px',
    },
    caption: {
      fontSize: 12,
      lineHeight: '18px',
    },
    button: {
      fontSize: 13,
      fontWeight: 600,
      textTransform: 'none',
    },
  },
  shape: {
    borderRadius: 6,
  },
  components: {
    MuiButton: {
      defaultProps: {
        disableElevation: true,
      },
    },
    MuiIconButton: {
      styleOverrides: {
        root: {
          borderRadius: 6,
        },
      },
    },
    MuiPaper: {
      defaultProps: {
        elevation: 0,
      },
    },
  },
})
```

- [ ] **步骤 2：在 App 中使用 viewerTheme**

将 `App.tsx` 中的本地 `createTheme` 删除，改为：

```ts
import { viewerTheme } from './theme/viewerTheme'
```

并将：

```tsx
<ThemeProvider theme={theme}>
```

改为：

```tsx
<ThemeProvider theme={viewerTheme}>
```

预期：

- 全局 MUI theme 来自设计规范。

- [ ] **步骤 3：清理 `style.css`**

将 `udbx4go/cmd/udbx4go-viewer/frontend/src/style.css` 改为：

```css
:root {
  --viewer-bg: #F6F8FA;
  --viewer-surface: #FFFFFF;
  --viewer-surface-muted: #F9FAFB;
  --viewer-map-bg: #EEF2F5;
  --viewer-text-primary: #17202A;
  --viewer-text-secondary: #52616F;
  --viewer-text-tertiary: #8492A0;
  --viewer-border: #DDE3EA;
  --viewer-border-subtle: #E8EDF2;
  --viewer-accent: #0B7FAB;
  --viewer-accent-hover: #096C91;
  --viewer-accent-soft: #E5F4F9;
  --viewer-selection: #E85D04;
}

* {
  box-sizing: border-box;
}

html,
body,
#root {
  width: 100%;
  height: 100%;
  margin: 0;
}

body {
  overflow: hidden;
  background: var(--viewer-bg);
  color: var(--viewer-text-primary);
  font-family:
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    "PingFang SC",
    "Microsoft YaHei",
    "Noto Sans CJK SC",
    sans-serif;
}

button,
input,
textarea,
select {
  font: inherit;
}
```

预期：

- 移除模板深色背景、居中文本和 Nunito 强制字体。

- [ ] **步骤 4：处理 `App.css`**

如果 `App.css` 不再被任何文件引用，删除：

```bash
rm udbx4go/cmd/udbx4go-viewer/frontend/src/App.css
```

如果仍被引用，先删除引用再删除文件。

预期：

- `rg "App.css|#logo|input-box|result" udbx4go/cmd/udbx4go-viewer/frontend/src` 没有结果。

- [ ] **步骤 5：运行构建**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run build
```

预期：

- TypeScript 和 Vite build 通过。

- [ ] **步骤 6：提交**

```bash
git -C /Users/zhangyuting/github/udbx4x/udbx4go add cmd/udbx4go-viewer/frontend/src/theme/viewerTheme.ts cmd/udbx4go-viewer/frontend/src/App.tsx cmd/udbx4go-viewer/frontend/src/style.css
git -C /Users/zhangyuting/github/udbx4x/udbx4go add -u cmd/udbx4go-viewer/frontend/src/App.css
git -C /Users/zhangyuting/github/udbx4x/udbx4go commit -m "style: add viewer ui design tokens"
```

预期：

- 生成一个只包含 theme 和全局样式的提交。

## 任务 3：引入 AppShell 和顶部工具栏

**文件：**
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/AppShell.tsx`
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/TopToolbar.tsx`
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/TopToolbar.test.tsx`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`

- [ ] **步骤 1：先写 TopToolbar 测试**

创建 `udbx4go/cmd/udbx4go-viewer/frontend/src/components/TopToolbar.test.tsx`：

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { ThemeProvider } from '@mui/material/styles'
import { viewerTheme } from '../theme/viewerTheme'
import { TopToolbar } from './TopToolbar'

function renderToolbar(props?: Partial<React.ComponentProps<typeof TopToolbar>>) {
  const onOpenFile = vi.fn()
  const onCloseFile = vi.fn()
  const onToggleTable = vi.fn()

  render(
    <ThemeProvider theme={viewerTheme}>
      <TopToolbar
        currentFile={null}
        loading={false}
        tableOpen={false}
        onOpenFile={onOpenFile}
        onCloseFile={onCloseFile}
        onToggleTable={onToggleTable}
        {...props}
      />
    </ThemeProvider>,
  )

  return { onOpenFile, onCloseFile, onToggleTable }
}

describe('TopToolbar', () => {
  it('shows unopened file state and disables close', () => {
    renderToolbar()

    expect(screen.getByText('未打开文件')).toBeInTheDocument()
    expect(screen.getByRole('button', { name: '关闭文件' })).toBeDisabled()
  })

  it('shows the current file name and calls commands', async () => {
    const user = userEvent.setup()
    const handlers = renderToolbar({ currentFile: '/tmp/SampleData.udbx', tableOpen: true })

    expect(screen.getByText('SampleData.udbx')).toBeInTheDocument()

    await user.click(screen.getByRole('button', { name: '打开文件' }))
    await user.click(screen.getByRole('button', { name: '关闭文件' }))
    await user.click(screen.getByRole('button', { name: '收起属性表' }))

    expect(handlers.onOpenFile).toHaveBeenCalledTimes(1)
    expect(handlers.onCloseFile).toHaveBeenCalledTimes(1)
    expect(handlers.onToggleTable).toHaveBeenCalledTimes(1)
  })
})
```

- [ ] **步骤 2：运行测试确认失败**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run test -- TopToolbar.test.tsx
```

预期：

- 失败原因包含无法找到 `./TopToolbar`。

- [ ] **步骤 3：实现 TopToolbar**

创建 `udbx4go/cmd/udbx4go-viewer/frontend/src/components/TopToolbar.tsx`：

```tsx
import React from 'react'
import {
  Box,
  Button,
  CircularProgress,
  IconButton,
  Tooltip,
  Typography,
} from '@mui/material'
import {
  Close as CloseIcon,
  FolderOpen as FolderOpenIcon,
  TableRows as TableRowsIcon,
  KeyboardArrowDown as CollapseTableIcon,
} from '@mui/icons-material'
import { viewerLayout } from '../theme/viewerTheme'

interface TopToolbarProps {
  currentFile: string | null
  loading: boolean
  tableOpen: boolean
  onOpenFile: () => void
  onCloseFile: () => void
  onToggleTable: () => void
}

function getFileName(path: string | null): string {
  if (!path) {
    return '未打开文件'
  }
  return path.split('/').pop() || path
}

export const TopToolbar: React.FC<TopToolbarProps> = ({
  currentFile,
  loading,
  tableOpen,
  onOpenFile,
  onCloseFile,
  onToggleTable,
}) => {
  return (
    <Box
      component="header"
      sx={{
        height: viewerLayout.toolbarHeight,
        px: 1.5,
        display: 'flex',
        alignItems: 'center',
        gap: 1,
        borderBottom: 1,
        borderColor: 'divider',
        bgcolor: 'background.paper',
        flexShrink: 0,
      }}
    >
      <Typography variant="subtitle2" sx={{ mr: 1, whiteSpace: 'nowrap' }}>
        UDBX Viewer
      </Typography>
      <Typography
        variant="body2"
        color="text.secondary"
        noWrap
        sx={{ flex: 1, minWidth: 0 }}
        title={currentFile || undefined}
      >
        {getFileName(currentFile)}
      </Typography>
      {loading && (
        <Box sx={{ display: 'flex', alignItems: 'center', gap: 0.75, color: 'text.secondary' }}>
          <CircularProgress size={16} />
          <Typography variant="caption">加载中</Typography>
        </Box>
      )}
      <Button
        size="small"
        variant="contained"
        startIcon={<FolderOpenIcon fontSize="small" />}
        onClick={onOpenFile}
      >
        打开文件
      </Button>
      <Button
        size="small"
        variant="outlined"
        startIcon={<CloseIcon fontSize="small" />}
        onClick={onCloseFile}
        disabled={!currentFile}
      >
        关闭文件
      </Button>
      <Tooltip title={tableOpen ? '收起属性表' : '展开属性表'}>
        <span>
          <IconButton
            size="small"
            aria-label={tableOpen ? '收起属性表' : '展开属性表'}
            onClick={onToggleTable}
          >
            {tableOpen ? <CollapseTableIcon fontSize="small" /> : <TableRowsIcon fontSize="small" />}
          </IconButton>
        </span>
      </Tooltip>
    </Box>
  )
}
```

- [ ] **步骤 4：实现 AppShell**

创建 `udbx4go/cmd/udbx4go-viewer/frontend/src/components/AppShell.tsx`：

```tsx
import React from 'react'
import { Box } from '@mui/material'
import { viewerLayout } from '../theme/viewerTheme'

interface AppShellProps {
  toolbar: React.ReactNode
  datasetExplorer: React.ReactNode
  mapWorkspace: React.ReactNode
  inspector: React.ReactNode
  tableDrawer: React.ReactNode
}

export const AppShell: React.FC<AppShellProps> = ({
  toolbar,
  datasetExplorer,
  mapWorkspace,
  inspector,
  tableDrawer,
}) => {
  return (
    <Box sx={{ height: '100vh', display: 'flex', flexDirection: 'column', bgcolor: 'background.default' }}>
      {toolbar}
      <Box
        sx={{
          flex: 1,
          minHeight: 0,
          display: 'grid',
          gridTemplateColumns: `${viewerLayout.datasetPanelWidth}px minmax(360px, 1fr) ${viewerLayout.inspectorWidth}px`,
          gridTemplateRows: 'minmax(320px, 1fr) auto',
          overflow: 'hidden',
        }}
      >
        <Box sx={{ gridRow: '1 / 3', minHeight: 0, borderRight: 1, borderColor: 'divider' }}>
          {datasetExplorer}
        </Box>
        <Box sx={{ minHeight: 0, overflow: 'hidden' }}>
          {mapWorkspace}
        </Box>
        <Box sx={{ gridRow: '1 / 3', minHeight: 0, borderLeft: 1, borderColor: 'divider' }}>
          {inspector}
        </Box>
        <Box sx={{ minHeight: 0, borderTop: 1, borderColor: 'divider' }}>
          {tableDrawer}
        </Box>
      </Box>
    </Box>
  )
}
```

- [ ] **步骤 5：临时接入 AppShell 和 TopToolbar**

在 `App.tsx` 中：

- 增加 `const [tableOpen, setTableOpen] = React.useState(true)`。
- 使用 `TopToolbar` 替代当前原生按钮菜单。
- 用 `AppShell` 包住当前 `DatasetList`、`SpatialPreviewPanel`、空的右侧占位和 `DataTable`。

右侧占位可先使用：

```tsx
<Box sx={{ height: '100%', bgcolor: 'background.paper' }} />
```

预期：

- 顶部工具栏来自新组件。
- 当前功能仍可通过旧组件工作。

- [ ] **步骤 6：运行测试和构建**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run test -- TopToolbar.test.tsx
npm run build
```

预期：

- 测试通过。
- 构建通过。

- [ ] **步骤 7：提交**

```bash
git -C /Users/zhangyuting/github/udbx4x/udbx4go add cmd/udbx4go-viewer/frontend/src/components/AppShell.tsx cmd/udbx4go-viewer/frontend/src/components/TopToolbar.tsx cmd/udbx4go-viewer/frontend/src/components/TopToolbar.test.tsx cmd/udbx4go-viewer/frontend/src/App.tsx
git -C /Users/zhangyuting/github/udbx4x/udbx4go commit -m "feat: add viewer app shell and toolbar"
```

预期：

- 生成一个布局外壳和顶部工具栏提交。

## 任务 4：重构左侧数据集浏览器

**文件：**
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/DatasetExplorer.tsx`
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/DatasetExplorer.test.tsx`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`

- [ ] **步骤 1：先写 DatasetExplorer 测试**

创建 `DatasetExplorer.test.tsx`：

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { ThemeProvider } from '@mui/material/styles'
import { viewerTheme } from '../theme/viewerTheme'
import { datasetFixtures, mapLayerFixtures } from '../test/fixtures'
import { DatasetExplorer } from './DatasetExplorer'

function renderExplorer(props?: Partial<React.ComponentProps<typeof DatasetExplorer>>) {
  const onSelectDataset = vi.fn()
  render(
    <ThemeProvider theme={viewerTheme}>
      <DatasetExplorer
        datasets={datasetFixtures}
        selectedDataset="BaseMap_P"
        activeTableDataset="BaseMap_P"
        mapLayers={mapLayerFixtures}
        onSelectDataset={onSelectDataset}
        {...props}
      />
    </ThemeProvider>,
  )
  return { onSelectDataset }
}

describe('DatasetExplorer', () => {
  it('shows dataset count and joined map marker', () => {
    renderExplorer()

    expect(screen.getByText('数据集')).toBeInTheDocument()
    expect(screen.getByText('4 个数据集')).toBeInTheDocument()
    expect(screen.getByText('已加入地图')).toBeInTheDocument()
  })

  it('calls selection callback when dataset is clicked', async () => {
    const user = userEvent.setup()
    const { onSelectDataset } = renderExplorer()

    await user.click(screen.getByText('BaseMap_L'))

    expect(onSelectDataset).toHaveBeenCalledWith('BaseMap_L')
  })
})
```

- [ ] **步骤 2：运行测试确认失败**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run test -- DatasetExplorer.test.tsx
```

预期：

- 失败原因包含无法找到 `./DatasetExplorer`。

- [ ] **步骤 3：实现 DatasetExplorer**

创建 `DatasetExplorer.tsx`：

```tsx
import React from 'react'
import {
  Box,
  Chip,
  List,
  ListItem,
  ListItemButton,
  ListItemIcon,
  ListItemText,
  Tooltip,
  Typography,
} from '@mui/material'
import {
  CropDin as RegionIcon,
  Help as UnknownIcon,
  Layers as JoinedMapIcon,
  LocationOn as PointIcon,
  ShowChart as LineIcon,
  TableChart as TableIcon,
} from '@mui/icons-material'
import type { DatasetInfo, MapLayerState } from '../types'

interface DatasetExplorerProps {
  datasets: DatasetInfo[]
  selectedDataset: string | null
  activeTableDataset: string | null
  mapLayers: MapLayerState[]
  onSelectDataset: (name: string) => void
}

function getDatasetIcon(iconType: string) {
  switch (iconType) {
    case 'point':
      return <PointIcon fontSize="small" color="primary" />
    case 'line':
      return <LineIcon fontSize="small" color="success" />
    case 'region':
      return <RegionIcon fontSize="small" color="warning" />
    case 'tabular':
      return <TableIcon fontSize="small" color="action" />
    default:
      return <UnknownIcon fontSize="small" color="disabled" />
  }
}

export const DatasetExplorer: React.FC<DatasetExplorerProps> = ({
  datasets,
  selectedDataset,
  activeTableDataset,
  mapLayers,
  onSelectDataset,
}) => {
  const joinedDatasetNames = new Set(mapLayers.map((layer) => layer.datasetName))

  return (
    <Box sx={{ height: '100%', bgcolor: 'background.paper', display: 'flex', flexDirection: 'column' }}>
      <Box sx={{ px: 1.5, py: 1.25, borderBottom: 1, borderColor: 'divider' }}>
        <Typography variant="subtitle2">数据集</Typography>
        <Typography variant="caption" color="text.secondary">
          {datasets.length} 个数据集
        </Typography>
      </Box>
      {datasets.length === 0 ? (
        <Box sx={{ p: 2 }}>
          <Typography variant="body2" color="text.secondary">
            打开 UDBX 文件后查看数据集
          </Typography>
        </Box>
      ) : (
        <List dense disablePadding sx={{ overflow: 'auto', flex: 1 }}>
          {datasets.map((dataset) => {
            const joined = joinedDatasetNames.has(dataset.name)
            const selected = selectedDataset === dataset.name || activeTableDataset === dataset.name

            return (
              <ListItem key={dataset.name} disablePadding>
                <ListItemButton
                  selected={selected}
                  onClick={() => onSelectDataset(dataset.name)}
                  sx={{
                    minHeight: 48,
                    px: 1.25,
                    '&.Mui-selected': {
                      bgcolor: 'primary.light',
                    },
                  }}
                >
                  <ListItemIcon sx={{ minWidth: 32 }}>{getDatasetIcon(dataset.iconType)}</ListItemIcon>
                  <ListItemText
                    primary={
                      <Tooltip title={dataset.name}>
                        <Typography variant="body2" noWrap>
                          {dataset.name}
                        </Typography>
                      </Tooltip>
                    }
                    secondary={`${dataset.kind} · ${dataset.objectCount} 条`}
                  />
                  {joined && (
                    <Chip
                      size="small"
                      icon={<JoinedMapIcon sx={{ fontSize: 14 }} />}
                      label="已加入地图"
                      sx={{ height: 22, ml: 1 }}
                    />
                  )}
                </ListItemButton>
              </ListItem>
            )
          })}
        </List>
      )}
    </Box>
  )
}
```

- [ ] **步骤 4：App 接入 DatasetExplorer**

在 `App.tsx` 中用 `DatasetExplorer` 替换 `DatasetList`，传入：

```tsx
<DatasetExplorer
  datasets={datasets}
  selectedDataset={selectedDataset}
  activeTableDataset={activeTableDataset}
  mapLayers={mapLayers}
  onSelectDataset={handleSelectDataset}
/>
```

预期：

- 左侧面板显示“已加入地图”标记。
- 旧 `DatasetList` 不再被 `App.tsx` 使用。

- [ ] **步骤 5：运行测试和构建**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run test -- DatasetExplorer.test.tsx
npm run build
```

预期：

- 测试通过。
- 构建通过。

- [ ] **步骤 6：提交**

```bash
git -C /Users/zhangyuting/github/udbx4x/udbx4go add cmd/udbx4go-viewer/frontend/src/components/DatasetExplorer.tsx cmd/udbx4go-viewer/frontend/src/components/DatasetExplorer.test.tsx cmd/udbx4go-viewer/frontend/src/App.tsx
git -C /Users/zhangyuting/github/udbx4x/udbx4go commit -m "feat: add viewer dataset explorer"
```

## 任务 5：拆出地图工作区

**文件：**
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/EmptyState.tsx`
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/MapWorkspace.tsx`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/SpatialPreviewPanel.tsx`

- [ ] **步骤 1：创建 EmptyState**

创建 `EmptyState.tsx`：

```tsx
import React from 'react'
import { Box, Typography } from '@mui/material'

interface EmptyStateProps {
  title: string
  description?: string
}

export const EmptyState: React.FC<EmptyStateProps> = ({ title, description }) => {
  return (
    <Box sx={{ p: 2, textAlign: 'center', color: 'text.secondary' }}>
      <Typography variant="body2">{title}</Typography>
      {description && (
        <Typography variant="caption" sx={{ display: 'block', mt: 0.5 }}>
          {description}
        </Typography>
      )}
    </Box>
  )
}
```

- [ ] **步骤 2：实现 MapWorkspace**

创建 `MapWorkspace.tsx`：

```tsx
import React, { useEffect, useRef } from 'react'
import { Box, IconButton, Tooltip, Typography } from '@mui/material'
import { CenterFocusStrong as FitIcon } from '@mui/icons-material'
import { OpenLayersSpatialRendererAdapter } from '../spatial/OpenLayersSpatialRendererAdapter'
import { viewerColors } from '../theme/viewerTheme'
import type { MapLayerState, SelectedMapFeature } from '../types'

interface MapWorkspaceProps {
  layers: MapLayerState[]
  selectedFeature: SelectedMapFeature | null
  onFeatureSelect: (datasetName: string, featureID: number) => void
}

export const MapWorkspace: React.FC<MapWorkspaceProps> = ({
  layers,
  selectedFeature,
  onFeatureSelect,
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
    <Box sx={{ height: '100%', position: 'relative', bgcolor: viewerColors.mapBg }}>
      <Box ref={containerRef} sx={{ position: 'absolute', inset: 0 }} />
      {layers.length === 0 && (
        <Box
          sx={{
            position: 'absolute',
            inset: 0,
            display: 'flex',
            alignItems: 'center',
            justifyContent: 'center',
            pointerEvents: 'none',
          }}
        >
          <Typography color="text.secondary">选择空间数据集后加入地图预览</Typography>
        </Box>
      )}
      <Box sx={{ position: 'absolute', top: 12, right: 12, display: 'flex', gap: 0.75 }}>
        <Tooltip title="适配全部可见图层">
          <span>
            <IconButton
              size="small"
              aria-label="适配全部可见图层"
              onClick={() => adapterRef.current?.fitAllVisibleLayers()}
              disabled={layers.length === 0}
              sx={{ bgcolor: 'background.paper', border: 1, borderColor: 'divider' }}
            >
              <FitIcon fontSize="small" />
            </IconButton>
          </span>
        </Tooltip>
      </Box>
    </Box>
  )
}
```

- [ ] **步骤 3：App 接入 MapWorkspace**

在 `App.tsx` 中用 `MapWorkspace` 替换 `SpatialPreviewPanel` 的地图职责：

```tsx
<MapWorkspace
  layers={mapLayers}
  selectedFeature={selectedMapFeature}
  onFeatureSelect={selectFeature}
/>
```

右侧检查器暂时仍为空或继续放旧信息占位。

预期：

- 地图不再和图层列表、属性摘要共用一个组件。
- 图层列表暂时将在后续任务迁移到右侧检查器。

- [ ] **步骤 4：移除 App 对 SpatialPreviewPanel 的依赖**

确认：

```bash
rg "SpatialPreviewPanel" udbx4go/cmd/udbx4go-viewer/frontend/src
```

预期：

- 只有旧文件自身或没有结果。

- [ ] **步骤 5：运行构建**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run build
```

预期：

- 构建通过。

- [ ] **步骤 6：提交**

```bash
git -C /Users/zhangyuting/github/udbx4x/udbx4go add cmd/udbx4go-viewer/frontend/src/components/EmptyState.tsx cmd/udbx4go-viewer/frontend/src/components/MapWorkspace.tsx cmd/udbx4go-viewer/frontend/src/App.tsx
git -C /Users/zhangyuting/github/udbx4x/udbx4go commit -m "feat: split viewer map workspace"
```

## 任务 6：实现右侧检查器、图层面板和要素属性面板

**文件：**
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/InspectorPanel.tsx`
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/LayerPanel.tsx`
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/FeaturePanel.tsx`
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/LayerPanel.test.tsx`
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/FeaturePanel.test.tsx`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`

- [ ] **步骤 1：先写 LayerPanel 测试**

创建 `LayerPanel.test.tsx`：

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { ThemeProvider } from '@mui/material/styles'
import { viewerTheme } from '../theme/viewerTheme'
import { mapLayerFixtures } from '../test/fixtures'
import { LayerPanel } from './LayerPanel'

describe('LayerPanel', () => {
  it('shows layers and invokes layer actions', async () => {
    const user = userEvent.setup()
    const onVisibleChange = vi.fn()
    const onRemoveLayer = vi.fn()

    render(
      <ThemeProvider theme={viewerTheme}>
        <LayerPanel
          layers={mapLayerFixtures}
          onVisibleChange={onVisibleChange}
          onRemoveLayer={onRemoveLayer}
        />
      </ThemeProvider>,
    )

    expect(screen.getByText('地图图层')).toBeInTheDocument()
    expect(screen.getByText('BaseMap_P')).toBeInTheDocument()
    expect(screen.getByText('point · 0 个预览要素')).toBeInTheDocument()

    await user.click(screen.getByRole('checkbox', { name: '切换 BaseMap_P 图层可见性' }))
    await user.click(screen.getByRole('button', { name: '从地图移除 BaseMap_P' }))

    expect(onVisibleChange).toHaveBeenCalledWith('BaseMap_P', false)
    expect(onRemoveLayer).toHaveBeenCalledWith('BaseMap_P')
  })
})
```

- [ ] **步骤 2：先写 FeaturePanel 测试**

创建 `FeaturePanel.test.tsx`：

```tsx
import { render, screen } from '@testing-library/react'
import { ThemeProvider } from '@mui/material/styles'
import { viewerTheme } from '../theme/viewerTheme'
import { featureAttributesFixture } from '../test/fixtures'
import { FeaturePanel } from './FeaturePanel'

describe('FeaturePanel', () => {
  it('shows empty state when no feature is selected', () => {
    render(
      <ThemeProvider theme={viewerTheme}>
        <FeaturePanel attributes={null} />
      </ThemeProvider>,
    )

    expect(screen.getByText('点击地图要素或属性表行查看属性')).toBeInTheDocument()
  })

  it('shows selected feature attributes', () => {
    render(
      <ThemeProvider theme={viewerTheme}>
        <FeaturePanel attributes={featureAttributesFixture} />
      </ThemeProvider>,
    )

    expect(screen.getByText('BaseMap_P')).toBeInTheDocument()
    expect(screen.getByText('SmID 1')).toBeInTheDocument()
    expect(screen.getByText('Name')).toBeInTheDocument()
    expect(screen.getByText('示例点')).toBeInTheDocument()
  })
})
```

- [ ] **步骤 3：运行测试确认失败**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run test -- LayerPanel.test.tsx FeaturePanel.test.tsx
```

预期：

- 失败原因包含找不到 `LayerPanel` 和 `FeaturePanel`。

- [ ] **步骤 4：实现 LayerPanel**

创建 `LayerPanel.tsx`：

```tsx
import React from 'react'
import {
  Box,
  Checkbox,
  IconButton,
  List,
  ListItem,
  ListItemText,
  Tooltip,
  Typography,
} from '@mui/material'
import {
  Close as CloseIcon,
  Palette as StyleIcon,
} from '@mui/icons-material'
import type { MapLayerState } from '../types'

interface LayerPanelProps {
  layers: MapLayerState[]
  onVisibleChange: (datasetName: string, visible: boolean) => void
  onRemoveLayer: (datasetName: string) => void
}

export const LayerPanel: React.FC<LayerPanelProps> = ({
  layers,
  onVisibleChange,
  onRemoveLayer,
}) => {
  return (
    <Box>
      <Box sx={{ px: 1.5, py: 1.25, borderBottom: 1, borderColor: 'divider' }}>
        <Typography variant="subtitle2">地图图层</Typography>
        <Typography variant="caption" color="text.secondary">
          {layers.length} 个图层
        </Typography>
      </Box>
      <List dense disablePadding>
        {layers.length === 0 && (
          <Box sx={{ p: 1.5 }}>
            <Typography variant="body2" color="text.secondary">
              选择空间数据集后加入地图
            </Typography>
          </Box>
        )}
        {layers.map((layer) => (
          <ListItem
            key={layer.datasetName}
            disablePadding
            secondaryAction={
              <Box sx={{ display: 'flex', alignItems: 'center', gap: 0.25, pr: 0.5 }}>
                <Tooltip title="样式设置预留">
                  <span>
                    <IconButton size="small" aria-label={`${layer.datasetName} 样式设置预留`} disabled>
                      <StyleIcon fontSize="small" />
                    </IconButton>
                  </span>
                </Tooltip>
                <Tooltip title="从地图移除">
                  <IconButton
                    size="small"
                    aria-label={`从地图移除 ${layer.datasetName}`}
                    onClick={() => onRemoveLayer(layer.datasetName)}
                  >
                    <CloseIcon fontSize="small" />
                  </IconButton>
                </Tooltip>
              </Box>
            }
            sx={{ minHeight: 54, px: 1 }}
          >
            <Checkbox
              size="small"
              checked={layer.visible}
              inputProps={{ 'aria-label': `切换 ${layer.datasetName} 图层可见性` }}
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
              primary={<Typography variant="body2" noWrap>{layer.datasetName}</Typography>}
              secondary={
                layer.loading
                  ? '加载中'
                  : layer.error || `${layer.kind} · ${layer.preview?.features.length ?? 0} 个预览要素`
              }
              secondaryTypographyProps={{
                color: layer.error ? 'error' : 'text.secondary',
              }}
            />
          </ListItem>
        ))}
      </List>
    </Box>
  )
}
```

- [ ] **步骤 5：实现 FeaturePanel**

创建 `FeaturePanel.tsx`：

```tsx
import React from 'react'
import { Box, Divider, Stack, Typography } from '@mui/material'
import type { FeatureAttributes } from '../types'

interface FeaturePanelProps {
  attributes: FeatureAttributes | null
}

export const FeaturePanel: React.FC<FeaturePanelProps> = ({ attributes }) => {
  if (!attributes) {
    return (
      <Box sx={{ p: 1.5 }}>
        <Typography variant="subtitle2">要素属性</Typography>
        <Typography variant="body2" color="text.secondary" sx={{ mt: 1 }}>
          点击地图要素或属性表行查看属性
        </Typography>
      </Box>
    )
  }

  return (
    <Box sx={{ p: 1.5 }}>
      <Typography variant="subtitle2">要素属性</Typography>
      <Stack spacing={0.5} sx={{ mt: 1 }}>
        <Typography variant="body2">{attributes.datasetName}</Typography>
        <Typography variant="caption" color="text.secondary">
          SmID {attributes.id} · {attributes.geometryType}
        </Typography>
      </Stack>
      <Divider sx={{ my: 1.25 }} />
      <Stack spacing={0.75}>
        {Object.entries(attributes.properties).length === 0 ? (
          <Typography variant="body2" color="text.secondary">
            无用户属性
          </Typography>
        ) : (
          Object.entries(attributes.properties).slice(0, 8).map(([key, value]) => (
            <Box key={key} sx={{ display: 'grid', gridTemplateColumns: '96px minmax(0, 1fr)', gap: 1 }}>
              <Typography variant="caption" color="text.secondary" noWrap title={key}>
                {key}
              </Typography>
              <Typography variant="caption" noWrap title={String(value)}>
                {String(value)}
              </Typography>
            </Box>
          ))
        )}
      </Stack>
    </Box>
  )
}
```

- [ ] **步骤 6：实现 InspectorPanel**

创建 `InspectorPanel.tsx`：

```tsx
import React from 'react'
import { Box, Divider } from '@mui/material'
import type { FeatureAttributes, MapLayerState } from '../types'
import { FeaturePanel } from './FeaturePanel'
import { LayerPanel } from './LayerPanel'

interface InspectorPanelProps {
  layers: MapLayerState[]
  selectedFeatureAttributes: FeatureAttributes | null
  onLayerVisibleChange: (datasetName: string, visible: boolean) => void
  onRemoveLayer: (datasetName: string) => void
}

export const InspectorPanel: React.FC<InspectorPanelProps> = ({
  layers,
  selectedFeatureAttributes,
  onLayerVisibleChange,
  onRemoveLayer,
}) => {
  return (
    <Box sx={{ height: '100%', bgcolor: 'background.paper', display: 'flex', flexDirection: 'column' }}>
      <Box sx={{ flex: '0 0 auto', minHeight: 0, maxHeight: '55%', overflow: 'auto' }}>
        <LayerPanel
          layers={layers}
          onVisibleChange={onLayerVisibleChange}
          onRemoveLayer={onRemoveLayer}
        />
      </Box>
      <Divider />
      <Box sx={{ flex: 1, minHeight: 0, overflow: 'auto' }}>
        <FeaturePanel attributes={selectedFeatureAttributes} />
      </Box>
    </Box>
  )
}
```

- [ ] **步骤 7：App 接入 InspectorPanel**

在 `App.tsx` 中右侧区域传入：

```tsx
<InspectorPanel
  layers={mapLayers}
  selectedFeatureAttributes={selectedFeatureAttributes}
  onLayerVisibleChange={setMapLayerVisible}
  onRemoveLayer={removeMapLayer}
/>
```

预期：

- 图层列表和要素属性摘要出现在右侧检查器。
- 地图下方不再显示图层列表和属性摘要。

- [ ] **步骤 8：运行测试和构建**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run test -- LayerPanel.test.tsx FeaturePanel.test.tsx
npm run build
```

预期：

- 测试通过。
- 构建通过。

- [ ] **步骤 9：提交**

```bash
git -C /Users/zhangyuting/github/udbx4x/udbx4go add cmd/udbx4go-viewer/frontend/src/components/InspectorPanel.tsx cmd/udbx4go-viewer/frontend/src/components/LayerPanel.tsx cmd/udbx4go-viewer/frontend/src/components/FeaturePanel.tsx cmd/udbx4go-viewer/frontend/src/components/LayerPanel.test.tsx cmd/udbx4go-viewer/frontend/src/components/FeaturePanel.test.tsx cmd/udbx4go-viewer/frontend/src/App.tsx
git -C /Users/zhangyuting/github/udbx4x/udbx4go commit -m "feat: add viewer inspector panel"
```

## 任务 7：实现底部属性表抽屉

**文件：**
- 新增：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/AttributeTableDrawer.tsx`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/DataTable.tsx`
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`

- [ ] **步骤 1：调整 DataTable 为纯内容组件**

修改 `DataTable.tsx`：

- 删除外层 `Paper`。
- 空状态返回简单 `Box`。
- 保留 `DataGrid` 和分页逻辑。
- 顶部标题移交给 `AttributeTableDrawer`。

核心返回结构应为：

```tsx
return (
  <Box sx={{ height: '100%', display: 'flex', flexDirection: 'column' }}>
    <Box sx={{ flex: 1, minHeight: 0, overflow: 'hidden' }}>
      <DataGrid ... />
    </Box>
    <Box sx={{ p: 0.75, borderTop: 1, borderColor: 'divider' }}>
      <Stack direction="row" justifyContent="center">
        <Pagination ... />
      </Stack>
    </Box>
  </Box>
)
```

预期：

- DataTable 不再决定抽屉高度和标题。

- [ ] **步骤 2：实现 AttributeTableDrawer**

创建 `AttributeTableDrawer.tsx`：

```tsx
import React from 'react'
import { Box, IconButton, Tooltip, Typography } from '@mui/material'
import {
  KeyboardArrowDown as CollapseIcon,
  KeyboardArrowUp as ExpandIcon,
  TableRows as TableIcon,
} from '@mui/icons-material'
import { viewerLayout } from '../theme/viewerTheme'
import type { PageData, SelectedMapFeature } from '../types'
import { DataTable } from './DataTable'

interface AttributeTableDrawerProps {
  open: boolean
  pageData: PageData | null
  datasetName: string | null
  selectedFeature: SelectedMapFeature | null
  onToggleOpen: () => void
  onFeatureSelect: (datasetName: string, featureID: number) => void
  onPageChange: (page: number) => void
}

export const AttributeTableDrawer: React.FC<AttributeTableDrawerProps> = ({
  open,
  pageData,
  datasetName,
  selectedFeature,
  onToggleOpen,
  onFeatureSelect,
  onPageChange,
}) => {
  const height = open ? viewerLayout.tableExpandedHeight : viewerLayout.tableCollapsedHeight

  return (
    <Box sx={{ height, bgcolor: 'background.paper', display: 'flex', flexDirection: 'column' }}>
      <Box
        sx={{
          height: viewerLayout.tableCollapsedHeight,
          px: 1.5,
          display: 'flex',
          alignItems: 'center',
          gap: 1,
          borderBottom: open ? 1 : 0,
          borderColor: 'divider',
          flexShrink: 0,
        }}
      >
        <TableIcon fontSize="small" color="action" />
        <Typography variant="subtitle2" noWrap sx={{ flex: 1 }}>
          {datasetName || '属性表'}
        </Typography>
        {pageData && (
          <Typography variant="caption" color="text.secondary">
            第 {pageData.currentPage} / {pageData.totalPages} 页 · 当前页 {pageData.rows.length} 条
          </Typography>
        )}
        <Tooltip title={open ? '收起属性表' : '展开属性表'}>
          <IconButton size="small" aria-label={open ? '收起属性表' : '展开属性表'} onClick={onToggleOpen}>
            {open ? <CollapseIcon fontSize="small" /> : <ExpandIcon fontSize="small" />}
          </IconButton>
        </Tooltip>
      </Box>
      {open && (
        <Box sx={{ flex: 1, minHeight: 0 }}>
          <DataTable
            pageData={pageData}
            datasetName={datasetName}
            selectedFeature={selectedFeature}
            onFeatureSelect={onFeatureSelect}
            onPageChange={onPageChange}
          />
        </Box>
      )}
    </Box>
  )
}
```

- [ ] **步骤 3：App 接入属性表抽屉**

在 `App.tsx` 中使用：

```tsx
<AttributeTableDrawer
  open={tableOpen}
  pageData={pageData}
  datasetName={activeTableDataset}
  selectedFeature={selectedMapFeature}
  onToggleOpen={() => setTableOpen((open) => !open)}
  onFeatureSelect={selectFeature}
  onPageChange={handlePageChange}
/>
```

预期：

- 属性表默认可展开/收起。
- 顶部工具栏的属性表按钮与抽屉状态一致。

- [ ] **步骤 4：运行构建**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run build
```

预期：

- 构建通过。

- [ ] **步骤 5：提交**

```bash
git -C /Users/zhangyuting/github/udbx4x/udbx4go add cmd/udbx4go-viewer/frontend/src/components/AttributeTableDrawer.tsx cmd/udbx4go-viewer/frontend/src/components/DataTable.tsx cmd/udbx4go-viewer/frontend/src/App.tsx
git -C /Users/zhangyuting/github/udbx4x/udbx4go commit -m "feat: add viewer attribute table drawer"
```

## 任务 8：清理旧组件和稳定 App 装配

**文件：**
- 修改：`udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`
- 删除或保留未引用：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/DatasetList.tsx`
- 删除或保留未引用：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/MapLayerList.tsx`
- 删除或保留未引用：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/SpatialPreviewPanel.tsx`
- 删除或保留未引用：`udbx4go/cmd/udbx4go-viewer/frontend/src/components/StatusBar.tsx`

- [ ] **步骤 1：整理 App.tsx**

`App.tsx` 最终应只负责：

- 引入 `viewerTheme`。
- 调用 `useUDBX()`。
- 管理 `errorOpen` 和 `tableOpen` 两个 UI 状态。
- 定义 `handleOpenFile`、`handleCloseFile`、`handleSelectDataset`、`handlePageChange`。
- 使用 `AppShell` 装配 `TopToolbar`、`DatasetExplorer`、`MapWorkspace`、`InspectorPanel`、`AttributeTableDrawer`。
- 保留 `Snackbar` 错误提示。

预期：

- `App.tsx` 不再包含大块布局样式和原生 `button`。

- [ ] **步骤 2：删除未引用旧组件**

运行：

```bash
rg "DatasetList|MapLayerList|SpatialPreviewPanel|StatusBar" udbx4go/cmd/udbx4go-viewer/frontend/src
```

如果只剩旧组件文件自身被匹配，则删除：

```bash
rm udbx4go/cmd/udbx4go-viewer/frontend/src/components/DatasetList.tsx
rm udbx4go/cmd/udbx4go-viewer/frontend/src/components/MapLayerList.tsx
rm udbx4go/cmd/udbx4go-viewer/frontend/src/components/SpatialPreviewPanel.tsx
rm udbx4go/cmd/udbx4go-viewer/frontend/src/components/StatusBar.tsx
```

预期：

- 没有未使用旧组件残留。

- [ ] **步骤 3：运行全量前端验证**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run test
npm run build
```

预期：

- 所有组件测试通过。
- TypeScript 和 Vite build 通过。

- [ ] **步骤 4：提交**

```bash
git -C /Users/zhangyuting/github/udbx4x/udbx4go add cmd/udbx4go-viewer/frontend/src/App.tsx
git -C /Users/zhangyuting/github/udbx4x/udbx4go add -u cmd/udbx4go-viewer/frontend/src/components
git -C /Users/zhangyuting/github/udbx4x/udbx4go commit -m "refactor: simplify viewer ui composition"
```

## 任务 9：更新 viewer 文档和手工验收脚本

**文件：**
- 修改：`udbx4go/cmd/udbx4go-viewer/README.md`

- [ ] **步骤 1：更新 README 当前目标**

在 `README.md` 当前目标中补充：

```md
- 使用轻量地图工作台布局：左侧数据集、中央地图、右侧检查器、底部属性表抽屉。
- 支持属性表展开和收起，避免长期压缩地图预览区域。
- 图层列表和选中要素属性位于右侧检查器，并为后续图层样式设置保留入口。
```

- [ ] **步骤 2：更新手工验收脚本**

在手工脚本中替换 UI 相关步骤，确保包含：

```text
1. 启动 wails dev。
2. 初始状态下顶部显示“未打开文件”，“关闭文件”按钮不可用。
3. 打开 data/SampleData.udbx 后，左侧显示数据集列表，顶部显示 SampleData.udbx。
4. 选择 BaseMap_P 后，中央地图显示点图层，右侧图层列表显示 BaseMap_P。
5. 再选择 BaseMap_L 和 BaseMap_R 后，中央地图同时显示点、线、面图层，右侧图层列表显示三个图层。
6. 在右侧图层列表关闭 BaseMap_P 可见性后，点图层隐藏，线和面仍显示。
7. 从右侧图层列表移除 BaseMap_L 后，线图层从地图消失。
8. 点击地图要素后，右侧要素属性面板显示 datasetName、SmID、几何类型和属性摘要。
9. 展开底部属性表后，当前数据集记录可见；点击属性表行后，地图高亮同一 datasetName + SmID 的要素。
10. 收起底部属性表后，地图获得更大预览空间。
11. 选择 TabularDT 后，属性表切换为 TabularDT，地图已有空间图层不被清空。
12. 打开不存在或损坏文件时显示错误提示，已打开文件状态不被错误数据污染。
```

- [ ] **步骤 3：运行文档和构建验证**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run test
npm run build
cd ..
go test ./...
```

预期：

- 前端测试通过。
- 前端构建通过。
- viewer Go 测试通过。

- [ ] **步骤 4：提交**

```bash
git -C /Users/zhangyuting/github/udbx4x/udbx4go add cmd/udbx4go-viewer/README.md
git -C /Users/zhangyuting/github/udbx4x/udbx4go commit -m "docs: update viewer ui refactor validation"
```

## 任务 10：端到端手工验收

**文件：**
- 不需要修改文件。

- [ ] **步骤 1：启动开发服务**

```bash
cd udbx4go/cmd/udbx4go-viewer
wails dev
```

预期：

- viewer 正常启动。
- 前端没有控制台构建错误。

- [ ] **步骤 2：执行手工验收脚本**

按 `udbx4go/cmd/udbx4go-viewer/README.md` 的脚本执行：

- 打开 `data/SampleData.udbx`。
- 依次选择 `BaseMap_P`、`BaseMap_L`、`BaseMap_R`。
- 验证地图多图层显示。
- 验证右侧图层显隐、移除。
- 验证地图点击要素后右侧属性更新。
- 验证底部属性表展开/收起。
- 验证属性表行点击联动地图高亮。
- 验证 `TabularDT` 不清空已有地图图层。

预期：

- 所有验收步骤通过。

- [ ] **步骤 3：停止开发服务并清理临时文件**

停止 `wails dev` 后检查：

```bash
git -C /Users/zhangyuting/github/udbx4x/udbx4go status --short
```

如果出现运行时临时文件，如 `*.udbx-shm` 或 `*.udbx-wal`，删除对应临时文件；不要删除真实样本 `.udbx`。

预期：

- 工作区只包含计划内源码、测试和文档变更。

## 任务 11：最终验证

**文件：**
- 不需要修改文件。

- [ ] **步骤 1：运行 viewer Go 测试**

```bash
cd udbx4go/cmd/udbx4go-viewer
go test ./...
```

预期：

- Go 测试通过。

- [ ] **步骤 2：运行前端测试和构建**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm run test
npm run build
```

预期：

- 组件测试通过。
- TypeScript 和 Vite build 通过。

- [ ] **步骤 3：运行 Wails 构建**

```bash
cd udbx4go/cmd/udbx4go-viewer
wails build
```

预期：

- Wails 构建通过。

- [ ] **步骤 4：检查工作区状态**

```bash
git -C /Users/zhangyuting/github/udbx4x/udbx4go status --short
git -C /Users/zhangyuting/github/udbx4x status --short
```

预期：

- 只存在预期变更。
- 没有 `frontend/dist`、`.udbx-shm`、`.udbx-wal` 或其他运行时临时产物。

## 计划自检

- 设计规范覆盖：任务 2 落地色彩、文字、全局样式；任务 3-8 落地轻量地图工作台布局；任务 6 预留样式入口；任务 7 保证属性表抽屉；任务 9 更新文档验收。
- 空间预览契约覆盖：本计划不改后端 API、不改 `MapLayerState`、不改 OpenLayers adapter 对外契约；任务 5 只移动地图容器职责。
- 交互覆盖：数据集选择、图层显隐/移除、地图选择、属性表选择、属性表展开/收起均有任务和验收步骤。
- 验证覆盖：组件测试、前端 build、Go 测试、Wails build、手工验收均纳入计划。
- 范围检查：本计划聚焦 UI/交互重构，不包含完整样式编辑器、底图、查询、过滤、导出或编辑。

