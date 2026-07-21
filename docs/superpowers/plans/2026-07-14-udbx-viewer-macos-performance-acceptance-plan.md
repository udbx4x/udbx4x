# udbx-viewer macOS 本机性能与打包验收 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 为打包后的 `udbx4go-viewer` 建立仅当前 macOS 本机使用、可重复执行的十轮性能测量和人工验收报告。

**Architecture:** Wails 应用只在收到 `--benchmark-config` 时进入基准模式；Go 后端校验配置并原子写结果，React 基准协调器复用现有 Wails API 和 OpenLayers adapter 执行固定场景。外部 shell 脚本构建并启动 `.app`，采样应用进程树 RSS，Node 汇总器输出 JSON 与 Markdown；普通 Viewer 流程不受影响。

**Tech Stack:** Go、Wails v2、React 18、TypeScript、OpenLayers、Vitest、macOS shell、`ps`、`jq`、Node.js。

---

## 前置约束

- 设计依据：`docs/superpowers/specs/2026-07-14-udbx-viewer-macos-performance-acceptance-design.md`。
- 在 `udbx4go` 独立 worktree 和 `codex/` 前缀分支执行，保留主工作区现有 README/CHANGELOG 改动。
- `data/henan.udbx` 仅作为本机样本，不提交、不复制到发布包。
- 原始结果默认写入 `udbx4go/.benchmark-results/`，该目录加入 `.gitignore`。
- 普通启动不读取样本、不创建报告、不显示基准 UI。

## 文件结构

新增：

- `udbx4go/cmd/udbx4go-viewer/benchmark.go`：配置 DTO、校验、Wails API、原子结果写入。
- `udbx4go/cmd/udbx4go-viewer/benchmark_test.go`：配置和结果持久化测试。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/types.ts`：前端基准协议类型。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/runBenchmarkScenario.ts`：可注入依赖的确定性场景执行器。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/runBenchmarkScenario.test.ts`：顺序、计时、第二页选择和错误测试。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/BenchmarkRunner.tsx`：真实 Wails/OpenLayers 基准入口。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/BenchmarkRunner.test.tsx`：基准入口成功/失败上报测试。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/layerStyle.ts`：Viewer 与基准共享默认图层样式。
- `udbx4go/scripts/run-viewer-macos-benchmark.sh`：构建、十轮启动、RSS 采样和结果编排。
- `udbx4go/scripts/summarize-viewer-benchmark.mjs`：结果统计和 Markdown 输出。
- `udbx4go/scripts/summarize-viewer-benchmark.test.mjs`：中位数、最慢值和失败汇总测试。

修改：

- `udbx4go/cmd/udbx4go-viewer/main.go`：解析 `--benchmark-config` 并注入 `App`。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`：基准 gate 与普通 Viewer 分离。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/hooks/useUDBX.ts`：改用共享默认样式函数。
- `udbx4go/cmd/udbx4go-viewer/frontend/wailsjs/go/main/App.d.ts`、`App.js`、`models.ts`：更新 Wails 绑定。
- `udbx4go/.gitignore`：忽略 `.benchmark-results/`。
- `udbx4go/cmd/udbx4go-viewer/README.md`：本机命令、报告解释和人工验收。

## Task 1：Go 基准配置与结果持久化

**Files:**

- Create: `udbx4go/cmd/udbx4go-viewer/benchmark.go`
- Create: `udbx4go/cmd/udbx4go-viewer/benchmark_test.go`
- Modify: `udbx4go/cmd/udbx4go-viewer/app.go`

- [ ] **Step 1：写失败测试**

在 `benchmark_test.go` 覆盖：合法绝对路径配置可读取；相对样本路径、空图层、非法页码和输出路径等于输入路径时拒绝；保存结果使用最终 JSON 且不遗留临时文件；非基准启动返回 `nil` 配置。

核心断言使用：

```go
func TestLoadBenchmarkConfigAcceptsOneScenario(t *testing.T) {
    configPath := writeBenchmarkConfigFixture(t, BenchmarkConfigDTO{
        RunID:      "sampledata-01",
        OutputPath: filepath.Join(t.TempDir(), "result.json"),
        Scenario: BenchmarkScenarioDTO{
            Name:     "sampledata-multilayer",
            FilePath: sampleDataPath(t),
            Layers:   []string{"BaseMap_P", "BaseMap_L", "BaseMap_R", "CADDT"},
            Selection: BenchmarkSelectionDTO{
                DatasetName: "BaseMap_R",
                Page:        1,
                RowIndex:    0,
            },
        },
    })

    config, err := loadBenchmarkConfig(configPath)
    if err != nil {
        t.Fatalf("loadBenchmarkConfig() error = %v", err)
    }
    if config.RunID != "sampledata-01" || len(config.Scenario.Layers) != 4 {
        t.Fatalf("config = %+v", config)
    }
}
```

- [ ] **Step 2：运行测试确认失败**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer
go test -run 'TestLoadBenchmarkConfig|TestSaveBenchmarkResult|TestGetBenchmarkConfig' -count=1
```

Expected: 编译失败，提示 `BenchmarkConfigDTO` 或 `loadBenchmarkConfig` 未定义。

- [ ] **Step 3：实现配置和结果 API**

在 `benchmark.go` 定义以下协议：

```go
type BenchmarkConfigDTO struct {
    RunID      string               `json:"runId"`
    OutputPath string               `json:"outputPath"`
    Scenario   BenchmarkScenarioDTO `json:"scenario"`
}

type BenchmarkScenarioDTO struct {
    Name      string                `json:"name"`
    FilePath  string                `json:"filePath"`
    Layers    []string              `json:"layers"`
    Selection BenchmarkSelectionDTO `json:"selection"`
}

type BenchmarkSelectionDTO struct {
    DatasetName string `json:"datasetName"`
    Page        int    `json:"page"`
    RowIndex    int    `json:"rowIndex"`
}

type BenchmarkMetricsDTO struct {
    OpenFileMS         float64 `json:"openFileMs"`
    LoadLayersMS       float64 `json:"loadLayersMs"`
    FitVisibleLayersMS float64 `json:"fitVisibleLayersMs"`
    SelectAndFitMS     float64 `json:"selectAndFitMs"`
}

type BenchmarkResultDTO struct {
    RunID     string              `json:"runId"`
    Status    string              `json:"status"`
    StartedAt string              `json:"startedAt"`
    Scenario  string              `json:"scenario"`
    Metrics   BenchmarkMetricsDTO `json:"metrics"`
    Error     string              `json:"error"`
}
```

`loadBenchmarkConfig` 使用 `encoding/json.Decoder` 和 `DisallowUnknownFields()`；所有文件路径必须绝对，`RunID`、场景名、图层和选择数据集非空，`Page >= 1`、`RowIndex >= 0`。`SaveBenchmarkResult` 必须检查 `RunID` 和场景匹配配置，然后通过同目录 `os.CreateTemp`、`Sync`、`Close`、`Rename` 原子写入。

在 `App` 增加：

```go
benchmarkConfigPath string
benchmarkConfig     *BenchmarkConfigDTO
```

并提供 Wails API：

```go
func (a *App) GetBenchmarkConfig() (*BenchmarkConfigDTO, error)
func (a *App) SaveBenchmarkResult(result BenchmarkResultDTO) error
func (a *App) QuitBenchmark()
```

`QuitBenchmark` 只在 `benchmarkConfig != nil` 时调用 `runtime.Quit(a.ctx)`。

- [ ] **Step 4：格式化并验证**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer
gofmt -w benchmark.go benchmark_test.go app.go
go test ./...
```

Expected: Viewer Go 测试全部通过。

- [ ] **Step 5：提交**

```bash
git add cmd/udbx4go-viewer/benchmark.go cmd/udbx4go-viewer/benchmark_test.go cmd/udbx4go-viewer/app.go
git commit -m "feat: add viewer benchmark protocol"
```

## Task 2：命令行基准启动和 Wails 绑定

**Files:**

- Modify: `udbx4go/cmd/udbx4go-viewer/main.go`
- Create: `udbx4go/cmd/udbx4go-viewer/main_test.go`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/wailsjs/go/main/App.d.ts`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/wailsjs/go/main/App.js`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/wailsjs/go/models.ts`

- [ ] **Step 1：写参数解析失败测试**

```go
func TestParseBenchmarkConfigArg(t *testing.T) {
    path, err := parseBenchmarkConfigArg([]string{"--benchmark-config", "/tmp/run.json"})
    if err != nil || path != "/tmp/run.json" {
        t.Fatalf("path = %q, err = %v", path, err)
    }
    if _, err := parseBenchmarkConfigArg([]string{"--benchmark-config"}); err == nil {
        t.Fatal("missing value error = nil")
    }
}
```

- [ ] **Step 2：运行测试确认失败**

Run: `cd udbx4go/cmd/udbx4go-viewer && go test -run TestParseBenchmarkConfigArg -count=1`

Expected: 编译失败，提示 `parseBenchmarkConfigArg` 未定义。

- [ ] **Step 3：实现参数解析并注入 App**

`parseBenchmarkConfigArg` 只识别零个或一个 `--benchmark-config <absolute-path>`；未知参数返回错误。`main()` 在 `wails.Run` 前完成配置读取，失败时打印错误并以非零状态退出；普通无参数启动保持现状。

为了可测试，拆出：

```go
func newAppFromArgs(args []string) (*App, error)
```

该函数解析参数、调用 `loadBenchmarkConfig`，并把路径和配置注入 `App`。

- [ ] **Step 4：生成 Wails 绑定**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer
wails generate module
```

Expected: `App.d.ts`、`App.js`、`models.ts` 出现三个基准 API 和 DTO。

- [ ] **Step 5：验证并提交**

```bash
cd udbx4go/cmd/udbx4go-viewer
gofmt -w main.go main_test.go
go test ./...
cd frontend
npm run build
cd ../../../..
git add cmd/udbx4go-viewer/main.go cmd/udbx4go-viewer/main_test.go cmd/udbx4go-viewer/frontend/wailsjs
git commit -m "feat: start viewer benchmark mode"
```

Expected: Go 测试和前端构建通过。

## Task 3：共享样式与确定性前端场景执行器

**Files:**

- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/layerStyle.ts`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/hooks/useUDBX.ts`
- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/types.ts`
- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/runBenchmarkScenario.ts`
- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/runBenchmarkScenario.test.ts`

- [ ] **Step 1：写执行顺序和第二页选择测试**

使用依赖注入记录调用顺序，固定时钟返回 `[0, 10, 20, 50, 60, 62, 70, 90]`。断言调用序列至少包含：

```text
open:/data/henan.udbx
list
summary:县级行政区划
preview:县级行政区划
setLayer:县级行政区划
fitAll
page:县级行政区划:2
attributes:县级行政区划:101
setSelection:县级行政区划:101
fitFeature:县级行政区划:101
```

分页夹具：

```ts
const pageData = {
  columns: ['SmID', 'Geometry', 'Name'],
  rows: [['101', 'MultiPolygon', '示例县']],
  currentPage: 2,
  totalPages: 2,
}
```

另写错误测试：`rowIndex` 越界时抛出包含 `rowIndex` 的错误，且不调用 `getFeatureAttributes`。

- [ ] **Step 2：运行测试确认失败**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/benchmark/runBenchmarkScenario.test.ts
```

Expected: FAIL，模块不存在。

- [ ] **Step 3：提取共享默认样式**

把 `useUDBX.ts` 中 `createDefaultLayerStyle` 原样移动到 `spatial/layerStyle.ts` 并导出；`useUDBX` 改为导入，不改变颜色或默认值。

- [ ] **Step 4：实现执行器**

`types.ts` 定义与 Go JSON 一致的 `BenchmarkConfig`、`BenchmarkScenario`、`BenchmarkResult` 和 `BenchmarkMetrics`。执行器签名：

```ts
export async function runBenchmarkScenario(
  config: BenchmarkConfig,
  dependencies: BenchmarkDependencies,
): Promise<BenchmarkResult>
```

`BenchmarkDependencies` 注入现有 Wails 数据 API、地图 adapter 操作和 `now()`。加载图层时使用设置默认的 `limit: 1000`、`maxVertices: 1000000`，构造完整 `MapLayerState` 后调用 `setLayer`。选择阶段从 `columns` 找到 `SmID`，严格解析正整数，再查询属性、设置选择并定位。

每段耗时使用相邻 `now()` 差值；失败由上层转换为 `status: failed`，执行器不吞异常。

- [ ] **Step 5：运行前端测试和构建**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test -- src/benchmark/runBenchmarkScenario.test.ts src/hooks/useUDBX.test.tsx
npm run build
```

Expected: 测试和构建通过。

- [ ] **Step 6：提交**

```bash
git add cmd/udbx4go-viewer/frontend/src/spatial/layerStyle.ts cmd/udbx4go-viewer/frontend/src/hooks/useUDBX.ts cmd/udbx4go-viewer/frontend/src/benchmark
git commit -m "feat: execute viewer benchmark scenarios"
```

## Task 4：基准 Gate 与真实 OpenLayers/Wails 运行器

**Files:**

- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/BenchmarkRunner.tsx`
- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/BenchmarkRunner.test.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/App.test.tsx`

- [ ] **Step 1：写普通模式与基准模式测试**

`App.test.tsx` mock `GetBenchmarkConfig`：返回 `null` 时仍显示普通工具栏；返回配置时只渲染基准状态，不渲染“打开文件”。`BenchmarkRunner.test.tsx` 注入执行器，断言成功和失败都调用一次 `SaveBenchmarkResult` 和 `QuitBenchmark`。

失败结果必须为：

```ts
{
  runId: config.runId,
  status: 'failed',
  startedAt: expect.any(String),
  scenario: config.scenario.name,
  metrics: {
    openFileMs: 0,
    loadLayersMs: 0,
    fitVisibleLayersMs: 0,
    selectAndFitMs: 0,
  },
  error: 'boom',
}
```

- [ ] **Step 2：运行测试确认失败**

Run: `cd udbx4go/cmd/udbx4go-viewer/frontend && npm test -- src/benchmark/BenchmarkRunner.test.tsx src/App.test.tsx`

Expected: FAIL，缺少 `BenchmarkRunner` 或 App 尚未读取配置。

- [ ] **Step 3：实现 BenchmarkRunner**

组件挂载一个全窗口地图容器并创建 `OpenLayersSpatialRendererAdapter`。通过真实 Wails API构造 `BenchmarkDependencies`，运行 `runBenchmarkScenario`，保存结果后延迟一个 animation frame 再调用 `QuitBenchmark`。卸载时销毁 adapter。

页面只显示场景名和“本机基准运行中”，不提供交互控件。

- [ ] **Step 4：拆分 App Gate**

保留当前业务代码为 `ViewerApp`。新的默认 `App` 先调用 `GetBenchmarkConfig()`：

- 返回配置：渲染 `BenchmarkRunner`。
- 返回 `null`：渲染 `ViewerApp`。
- 读取失败：显示不可交互错误页，避免误进入普通模式。

- [ ] **Step 5：验证并提交**

```bash
cd udbx4go/cmd/udbx4go-viewer/frontend
npm test
npm run build
cd ../../../..
git add cmd/udbx4go-viewer/frontend/src/App.tsx cmd/udbx4go-viewer/frontend/src/App.test.tsx cmd/udbx4go-viewer/frontend/src/benchmark
git commit -m "feat: run viewer benchmark in packaged app"
```

Expected: 前端全量测试和生产构建通过。

## Task 5：macOS 十轮采样脚本与报告汇总器

**Files:**

- Modify: `udbx4go/.gitignore`
- Create: `udbx4go/scripts/run-viewer-macos-benchmark.sh`
- Create: `udbx4go/scripts/summarize-viewer-benchmark.mjs`
- Create: `udbx4go/scripts/summarize-viewer-benchmark.test.mjs`

- [ ] **Step 1：写汇总器失败测试**

使用 `node:test` 创建五轮同场景夹具，其中四轮热运行的 `openFileMs` 为 `[10, 30, 20, 40]`。断言中位数为 `25`、最慢值为 `40`，报告保留冷启动值并在任一 `status=failed` 时整体状态为失败。

- [ ] **Step 2：运行测试确认失败**

Run: `cd udbx4go && node --test scripts/summarize-viewer-benchmark.test.mjs`

Expected: FAIL，汇总器模块不存在。

- [ ] **Step 3：实现 JSON/Markdown 汇总**

汇总器导出：

```js
export function summarizeRuns(runs) {}
export function renderMarkdown(summary) {}
```

CLI 接收 `--input-dir`、`--json-out`、`--markdown-out`。按场景分组，`iteration === 1` 为冷启动，2-5 为热运行；四项耗时分别计算中位数和最大值，RSS 计算五轮最大值。Markdown 包含环境、逐轮表、汇总表、失败详情和人工验收空检查表。

- [ ] **Step 4：实现 macOS 驱动脚本**

脚本使用 `set -euo pipefail`，支持：

```text
--sample-data /absolute/path/SampleData.udbx
--henan-data /absolute/path/henan.udbx
--output-dir /absolute/path/result-dir
--skip-build
```

默认从工作区 `../data/` 解析样本，默认输出 `.benchmark-results/<timestamp>/`。构建命令为：

```bash
cd cmd/udbx4go-viewer
wails build -platform darwin/universal
```

每个场景生成五份单场景配置并直接启动：

```bash
"$app_path/Contents/MacOS/udbx4go-viewer-wails" --benchmark-config "$config_path" &
app_pid=$!
```

每 100 ms 使用 `ps -axo pid=,ppid=,rss=` 对根 PID 和所有后代求 RSS 总和并保留最大值。60 秒无最终 JSON、异常退出或 JSON `status != passed` 时记录失败但继续剩余轮次。应用退出后用 `jq` 原子补入 `iteration`、`temperature`、`peakRssKiB` 和环境字段，最后调用 Node 汇总器。

- [ ] **Step 5：脚本静态和汇总器验证**

```bash
cd udbx4go
bash -n scripts/run-viewer-macos-benchmark.sh
node --test scripts/summarize-viewer-benchmark.test.mjs
```

Expected: shell 语法检查和 Node 测试通过。

- [ ] **Step 6：忽略本机结果并提交**

向 `.gitignore` 加入：

```gitignore
.benchmark-results/
```

提交：

```bash
git add .gitignore scripts/run-viewer-macos-benchmark.sh scripts/summarize-viewer-benchmark.mjs scripts/summarize-viewer-benchmark.test.mjs
git commit -m "feat: add macOS viewer benchmark runner"
```

## Task 6：真实打包验收、报告与文档

**Files:**

- Modify: `udbx4go/cmd/udbx4go-viewer/README.md`
- Generate locally: `udbx4go/.benchmark-results/<timestamp>/summary.json`
- Generate locally: `udbx4go/.benchmark-results/<timestamp>/summary.md`

- [ ] **Step 1：运行全量自动验证**

```bash
cd udbx4go
go test ./...
cd cmd/udbx4go-viewer
go test ./...
cd frontend
npm test
npm run build
```

Expected: Go、67 项既有前端测试及新增测试全部通过，生产构建成功。

- [ ] **Step 2：运行真实十轮基准**

```bash
cd udbx4go
./scripts/run-viewer-macos-benchmark.sh \
  --sample-data ../data/SampleData.udbx \
  --henan-data ../data/henan.udbx
```

Expected: `wails build` 成功，两个场景各五轮，共十个原始 JSON，并生成 `summary.json`、`summary.md`。脚本退出码为 0。

- [ ] **Step 3：执行人工打包验收**

打开本次构建的 `.app`，按设计文档清单验证 `SampleData.udbx`、`henan.udbx`、设置持久化、错误提示和损坏文件。把每项结果填写到本地 `summary.md`，任何失败保留现象和复现步骤。

- [ ] **Step 4：更新 README**

补充：先决条件、完整命令、冷/热定义、RSS 口径、结果目录、失败处理、人工验收清单，以及“本机基线不可跨机器比较”的解释。

- [ ] **Step 5：最终验证**

```bash
cd udbx4go
git diff --check
go test ./...
cd cmd/udbx4go-viewer
go test ./...
cd frontend
npm test
npm run build
cd ..
wails build -platform darwin/universal
```

Expected: 所有命令退出码为 0；`git status --short` 不包含 `frontend/dist`、`build/bin`、样本副本或 `.benchmark-results/`。

- [ ] **Step 6：提交文档**

```bash
git add cmd/udbx4go-viewer/README.md
git commit -m "docs: document viewer macOS benchmark"
```
