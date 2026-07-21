# udbx-viewer macOS 本机性能与打包验收设计

日期：2026-07-14

## 背景

`udbx4go-viewer` 已完成只读、多图层空间预览和属性联动第一阶段。现有 Go、前端组件和生产构建验证能够覆盖大部分逻辑，但不能证明打包后的 macOS `.app` 能够稳定启动、执行真实空间预览流程，或在真实样本下保持可接受的资源占用。

本阶段只服务当前 macOS 电脑，不建立 CI 门禁、不上传数据，也不将 `henan.udbx` 纳入仓库或发行包。

## 目标

建立可重复执行的本机验收与性能报告，覆盖下列用户可感知操作：

1. 打开 UDBX 文件。
2. 加载空间图层。
3. 适配可见图层范围。
4. 选择属性表记录并定位到对应空间对象。

每项操作记录耗时，并采集打包应用及其 WebKit 子进程的峰值 RSS。每个场景执行五次，首次为冷启动，其余四次为热运行；报告给出每次原始结果、热运行中位数和最慢值。

## 非目标

- 不设绝对性能阈值或 CI 阻断门禁。
- 不实现视口查询、分块加载、简化、空间索引、样式编辑或在线底图。
- 不为日常用户暴露诊断入口、埋点或上传能力。
- 不使用 macOS Accessibility 自动化点击普通 UI；它依赖权限且容易受系统和布局变化影响。
- 不将基准运行逻辑用于生产功能决策。

## 方案选择

采用“应用内确定性基准流程 + 应用外进程采样 + 人工功能验收”方案。

应用在收到显式 `--benchmark-config <path>` 参数时进入基准模式。前端使用现有 Wails API、`useUDBX` 状态流程和 OpenLayers adapter 执行固定场景，并以 `performance.now()` 记录前端操作时间。基准完成后前端将测量结果交给 Go 后端写入临时 JSON 文件，并主动退出。

外部 macOS shell 脚本负责构建、生成每轮配置、启动 `.app`、轮询应用进程及其后代的 RSS、等待结果文件和汇总报告。这样可同时覆盖 Wails、WebKit 和地图渲染进程，而不需要向常规 UI 添加测试按钮。

## 基准协议

### 启动参数

```text
udbx4go-viewer-wails.app --benchmark-config /absolute/path/run-config.json
```

`run-config.json` 只允许本机绝对路径，包含：

```json
{
  "runId": "sampledata-01",
  "outputPath": "/absolute/path/raw/sampledata-01.json",
  "scenario": {
    "name": "sampledata-multilayer",
    "filePath": "/absolute/path/data/SampleData.udbx",
    "layers": ["BaseMap_P", "BaseMap_L", "BaseMap_R", "CADDT"],
    "selection": { "datasetName": "BaseMap_R", "page": 1, "rowIndex": 0 }
  }
}
```

每次应用启动只执行一个场景。外部脚本为 `sampledata-multilayer` 和 `henan-county-page-2` 分别生成五份配置，因此总计启动应用十次并产生十个原始 JSON。`henan-county-page-2` 使用 `henan.udbx`、`县级行政区划` 图层以及第 2 页第 1 条记录。

选择操作必须先读取指定属性表页，再从该页的 `SmID` 选择记录。若该数据集名称、页码、行号或 `SmID` 不存在，本轮失败并在原始结果写入可诊断错误，而不得静默改用其他对象。

### 测量边界

| 指标 | 起点 | 终点 |
| --- | --- | --- |
| `openFileMs` | 调用 `OpenUDBXFile` 前 | 文件信息和数据集列表均已返回 |
| `loadLayersMs` | 开始加载第一个图层 | 所有指定图层已获得预览数据并完成 adapter `setLayer` |
| `fitVisibleLayersMs` | 调用 `fitAllVisibleLayers` 前 | OpenLayers 视图完成本次同步 `fit` 调用 |
| `selectAndFitMs` | 开始读取指定表页 | 已查询属性、设置选中态并完成 adapter `fitFeature` |
| `peakRssKiB` | 应用进程启动后 | 应用退出前，由外部脚本对应用及后代进程 RSS 求和的最大值 |

地图动画在基准模式中必须为零时长，避免 GPU 帧调度和屏幕刷新将结果变成不可重复的视觉计时。普通模式保持当前交互行为。

### 原始结果格式

每次应用运行只写入一个 JSON 文件：

```json
{
  "runId": "sampledata-01",
  "status": "passed",
  "startedAt": "2026-07-14T16:00:00+08:00",
  "scenario": "sampledata-multilayer",
  "metrics": {
    "openFileMs": 0,
    "loadLayersMs": 0,
    "fitVisibleLayersMs": 0,
    "selectAndFitMs": 0
  },
  "error": ""
}
```

由外部脚本在应用退出后补充 `peakRssKiB`、打包应用路径、Git 提交、macOS 版本、CPU 型号、内存大小、样本文件大小和 SHA-256，并写出不可变的最终原始结果。

## 执行与报告

本机入口为一个 shell 脚本，默认执行以下流程：

1. 确认 macOS、`wails`、`jq`、`ps` 和两份本地样本可用。
2. 运行 `wails build -platform darwin/universal`，定位生成的 `.app`。
3. 针对两套固定场景各自启动五轮应用，第一轮标记 `cold`，其余标记 `warm`，总计十轮。
4. 每 100 ms 读取应用根进程及其后代的 RSS，直至结果文件存在且进程退出或超时。
5. 保留每轮 JSON，生成 Markdown 汇总报告。

报告不比较历史阈值。它必须显示每轮数据、热运行中位数、最慢值、峰值 RSS、运行环境、构建提交和失败详情。后续版本可把同机报告作为人工对比基线，但不得把跨机器的绝对数值作为回归结论。

## 人工打包验收

自动基准不替代功能检查。每次生成报告后，维护者使用打包 `.app` 执行一次人工验收：

1. 打开 `SampleData.udbx`，加载点、线、面和 `CADDT`，确认多图层可见、显隐和移除正常。
2. 在地图和属性表之间双向选择，确认点、线、面都按对应几何范围定位。
3. 打开 `henan.udbx`，加载县级行政区划，确认 164 条面要素可见；选择属性表第 2 页记录后确认高亮和定位。
4. 修改并重新打开 Viewer 设置，确认本机持久化、采样提示和错误提示正常。
5. 打开损坏或不支持的数据集，确认显示错误且应用不白屏或崩溃。

人工验收结果写入汇总报告的检查表。任一失败都使该次报告标记为失败，但不阻止保留原始测量数据。

## 模块边界

- Go 后端：解析命令行配置、向前端提供只读配置、接收前端结果并原子写入 JSON；不负责地图计时或进程内存采样。
- 前端基准协调器：仅在基准模式运行，调用既有数据加载与 OpenLayers adapter API，记录浏览器侧耗时，报告成功或失败。
- OpenLayers adapter：提供一个无动画的完成信号或明确的同步测量边界；普通渲染契约不变。
- macOS 脚本：构建应用、启动五轮、进程树 RSS 采样、超时处理、环境收集和 Markdown 汇总。
- 文档：说明先决条件、执行命令、报告位置、人工验收清单和结果解释。

## 错误处理

- 配置非法、样本缺失、数据集缺失、页码越界、结果文件超时、应用异常退出或 JSON 无法解析时，本轮标记失败。
- 脚本仍继续执行其余轮次和场景，最后以非零退出码返回失败摘要。
- 结果文件通过“写入同目录临时文件后原子重命名”生成，脚本只读取最终文件，避免半写入 JSON。
- 脚本的 RSS 采样失败必须在报告中单列为 `memoryCaptureError`，不得写成零内存。

## 测试策略

- Go 单元测试覆盖配置校验、结果原子写入、异常结果和路径处理。
- 前端 Vitest 覆盖基准协调器的顺序、计时边界、选择第二页记录和失败上报。
- OpenLayers adapter 测试覆盖基准模式下无动画的 `fit` 调用。
- Shell 脚本先对模拟 `.app` 进程和模拟 JSON 做单元级 smoke test，再对实际打包应用执行一次完整五轮流程。
- 运行结束仍执行既有 Viewer Go 测试、前端测试和前端生产构建。

## 验收标准

- 一条本机命令能够生成打包 `.app`、10 轮原始 JSON 和一份汇总 Markdown 报告。
- 报告包含两套场景的四类耗时、每轮峰值 RSS、冷/热标记、热运行中位数和最慢值。
- 缺失样本或任一场景失败时，脚本明确失败且报告保留错误原因。
- 基准参数未传入时，Viewer 不显示或执行任何基准逻辑。
- 打包应用按人工清单通过两份真实样本验收。
