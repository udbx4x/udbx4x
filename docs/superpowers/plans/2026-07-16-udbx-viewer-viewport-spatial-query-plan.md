# udbx-viewer 视口驱动的大数据空间预览与查询 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

> **2026-07-20 评审后修订：** 后续规范与代码评审将 SDK 成功结果收紧为 `rtree | envelope_cache`，从 `SpatialQueryResult` 删除降级诊断，并把 `bounded_sample` 明确为 Viewer 私有非空间预览。本文据此修正目标契约和验收状态；原始 TDD 步骤中的失败预期仍是历史计划语境，不表示最初实施时已经采用修正后的契约。Git `18633217b781078ad88362c97630d3b1cf5c4f55` 的 universal packaged app 已完成三场景各 cold 5 + warm 5 共 30 轮重新验收，确定性 stale probe、`rendercomplete` 与 canvas alpha 门禁全部通过。

**Goal:** 为 `udbx4go-viewer` 建立 SDK 原生、视口驱动、支持多图层和选择联动的大数据空间预览与查询能力，并用真实 UDBX 样本和 macOS 打包应用完成性能验收。

**Architecture:** `udbx4spec` 先固定边界框、MBR 相交、查询结果、策略和原因码；`udbx4go.DataSource.QuerySpatial` 只返回真实 RTree 或受预算约束的完整 GAIA 包络缓存空间结果，缓存超预算时返回 `envelope_cache_budget_exceeded` 错误。Wails Viewer 可捕获该预算错误，或处理 Text/CAD 路径，生成私有的非空间 `bounded_sample` 预览和 `degradedReason`，但该策略与字段不属于 SDK 成功结果。React 查询协调器只在 OpenLayers `moveend` 后查询，按图层合并连续请求、限制全局并发并丢弃过期结果，成功时原子替换 Source，失败时保留旧图形。

**Tech Stack:** UDBX/SQLite、Go 1.22、`go-sqlite3`、Wails v2、React 18、TypeScript、OpenLayers、Vitest、Go benchmark、macOS shell/Node.js 性能报告。

---

## 设计依据与执行约束

- 设计依据：`docs/superpowers/specs/2026-07-16-udbx-viewer-viewport-spatial-query-design.md`。
- 首期仅对 Point、Line、Region 及 Z 类型执行视口查询；Text/CAD 保持当前有界预览，Tabular 不进入地图。
- 源 `.udbx` 始终只读；不得删除或禁用真实样本的 RTree，不得创建持久化索引、TEMP RTree 或磁盘缓存。
- 不采用固定对象数阈值。准入只由构建时间、单数据集内存和当前文件总内存预算决定。
- PoC 初始目标：包络缓存构建 P95 `<= 500 ms`、后续过滤 P95 `<= 100 ms`、单数据集 `<= 32 MiB`、当前文件合计 `<= 64 MiB`。
- 打包应用初始目标：RTree 查询热运行 P95 `<= 100 ms`，`moveend` 到地图更新热运行 P95 `<= 300 ms`。
- 每个图层最多一个执行中请求和一个最新待执行视口；全局并发初始为 1，只有打包 PoC 证明提升并发不会恶化 P95 或 RSS 时才提高。
- 所有阶段严格 TDD：先写失败测试并确认失败，再写最小实现、验证和独立提交。
- Wails 生成绑定必须使用 `wails generate module`，不得手工维护生成类型。

## 前置分支门禁

正式实现依赖 `udbx4go` 已完成的 macOS 基准设施。当前基线为：

```text
udbx4go/main: 9f7d856
codex/viewer-macos-performance-acceptance: 4b268ce
worktree: udbx4go/.worktrees/codex-viewer-macos-performance-acceptance
```

`udbx4go` 主检出中的 `CHANGELOG.md` 和 `cmd/udbx4go-viewer/README.md` 存在维护者本地改动。执行者不得暂存、覆盖或丢弃这些改动。Task 0 未满足前，后续任务不得开始。

Task 1 及之后所有 Go/Viewer 命令均在以下功能 worktree 执行，不得回到有本地改动的 `udbx4go` 主检出：

```text
/Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query
```

项目级 `udbx4spec`、`docs` 和 `ROADMAP.md` 命令在 `/Users/zhangyuting/github/udbx4x` 执行。两个 Git 仓库分别暂存和提交，不得在同一个 `git add` 中混合。

## 文件结构

### `udbx4spec`

新增：

- `udbx4spec/reference/json-schema/spatial/bounding-box.json`：有限数值、顺序合法的边界框契约。
- `udbx4spec/reference/json-schema/dataset/spatial-query-options.json`：`bounds + limit + requiredIds`。
- `udbx4spec/reference/json-schema/dataset/spatial-query-result.json`：统一空间查询结果。
- `udbx4spec/reference/json-schema/enum/spatial-query-strategy.json`：`rtree | envelope_cache`。
- `udbx4spec/reference/json-schema/enum/spatial-query-reason.json`：六个稳定原因码。
- `udbx4spec/reference/java/meta/BoundingBox.java`、`SpatialQueryOptions.java`、`SpatialQueryResult.java`：Java 参考接口。
- `udbx4spec/reference/java/enum/SpatialQueryStrategy.java`、`SpatialQueryReason.java`：Java 参考枚举。
- `udbx4spec/tools/spatial-query-contract.test.mjs`：无第三方依赖的引用和枚举一致性测试。

修改：

- `udbx4spec/reference/typescript/udbx4spec.d.ts`：权威 TypeScript 空间查询类型。
- `udbx4spec/reference/json-schema/dataset/dataset-info.json`、`reference/java/meta/DatasetInfo.java`：数据集声明范围。
- `udbx4spec/reference/json-schema/index.json`：新增 Schema 索引。
- `udbx4spec/docs/01-naming-conventions.md`、`02-geometry-model.md`、`05-error-taxonomy.md`、`06-language-mapping.md`、`08-api-stable-surface.md`：查询语义与语言状态。
- `docs/architecture/compatibility-matrix.md`：Java/TypeScript 仅有参考契约、Go 首先实现的状态。

### `udbx4go` SDK

新增：

- `udbx4go/pkg/types/spatialquery.go`、`spatialquery_test.go`：公共边界框、查询选项、结果、策略、原因与策略配置。
- `udbx4go/pkg/errors/spatialquery.go`、`spatialquery_test.go`：携带稳定原因码的查询错误。
- `udbx4go/internal/sqliteutil/identifier.go`、`identifier_test.go`：SQLite 标识符安全引用。
- `udbx4go/internal/dataset/spatial_capability.go`、`spatial_capability_test.go`：数据集类型、`geometry_columns` 和真实 RTree 结构探测。
- `udbx4go/internal/dataset/spatial_query.go`、`spatial_query_test.go`：查询编排、RTree 候选、稳定排序、`limit + 1` 和 `requiredIds`。
- `udbx4go/internal/dataset/envelope_cache.go`、`envelope_cache_test.go`：当前 DataSource 生命周期内的包络缓存与预算治理。
- `udbx4go/internal/dataset/envelope_cache_poc_test.go`：1万到50万级无索引输入的 Go PoC/benchmark。
- `udbx4go/scripts/run-envelope-cache-poc.sh`：固定参数运行 PoC 并输出机器可读结果。
- `docs/superpowers/reports/2026-07-16-udbx-viewer-envelope-cache-poc.md`：由脚本真实测量结果生成的策略报告。

修改：

- `udbx4go/pkg/types/datasetinfo.go`、`internal/system/smregister.go`：映射有效声明范围。
- `udbx4go/internal/system/geometrycolumns.go`：能力探测所需元数据读取。
- `udbx4go/internal/codec/gaia.go`：严格 GAIA MBR 读取和有限数值校验。
- `udbx4go/internal/dataset/vector.go`：按候选 ID 批量读取和统一 Feature 解码。
- `udbx4go/datasource.go`、`udbx.go`：公共查询入口、缓存生命周期和类型重导出。
- `udbx4go/real_samples_test.go`、`real_samples_benchmark_test.go`：`henan.udbx` 真实 RTree 与无索引样本。
- `udbx4go/API.md`、`API.zh.md`、`README.md`、`README.zh.md`、`CHANGELOG.md`、`udbx4spec-compliance-report.md`：公开能力和实现状态。

### Viewer Go/Wails

修改：

- `udbx4go/cmd/udbx4go-viewer/app.go`、`app_test.go`：真正消费 `viewport`，映射 SDK 结果和声明范围。
- `udbx4go/cmd/udbx4go-viewer/settings.go`、`settings_test.go`：把 PoC 校准后的资源策略作为 Viewer 后端默认策略；本阶段不新增未经验证的设置 UI。
- `udbx4go/cmd/udbx4go-viewer/frontend/wailsjs/go/main/App.d.ts`、`App.js`、`models.ts`：重新生成绑定。

### React/OpenLayers

新增：

- `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/ViewportQueryCoordinator.ts`：防抖、单图层请求合并、全局并发和生命周期判断。
- `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/ViewportQueryCoordinator.test.ts`：虚拟时钟和可控 Promise 并发测试。

修改：

- `frontend/src/types/index.ts`：查询策略、原因、图层查询状态和文件生命周期类型。
- `frontend/src/hooks/useUDBX.ts`、`useUDBX.test.tsx`：多图层查询编排、选择必含 ID、文件/显隐/移除失效处理。
- `frontend/src/spatial/SpatialRendererAdapter.ts`：稳定视口、声明范围和对象范围定位接口。
- `frontend/src/spatial/OpenLayersSpatialRendererAdapter.ts`、对应测试：`moveend`、原子 Source 替换和按 BBox 定位。
- `frontend/src/components/MapWorkspace.tsx`、对应测试：连接 adapter 与协调器，保留旧图形并展示轻量状态。
- `frontend/src/components/LayerPanel.tsx`、对应测试：每图层加载、截断、降级和失败状态。
- `frontend/src/components/InspectorPanel.tsx`、`App.tsx` 及测试：属性表选择视口外对象后的定位和高亮。

### 性能与文档

修改：

- `udbx4go/cmd/udbx4go-viewer/benchmark.go` 及测试：视口序列、后端策略和查询耗时指标。
- `frontend/src/benchmark/types.ts`、`runBenchmarkScenario.ts`、`BenchmarkRunner.tsx` 及测试：稳定平移缩放和请求队列观测。
- `udbx4go/scripts/run-viewer-macos-benchmark.sh`、`summarize-viewer-benchmark.mjs` 及测试：新场景与 P95/RSS 门槛。
- `udbx4go/cmd/udbx4go-viewer/README.md`：运行、诊断和验收说明。
- `docs/superpowers/specs/2026-07-16-udbx-viewer-viewport-spatial-query-design.md`：状态和 PoC 决策回写。
- `docs/superpowers/reports/2026-07-16-udbx-viewer-viewport-spatial-query-acceptance.md`：真实样本和打包应用结果。
- `ROADMAP.md`：完成状态和后续 Text/CAD/精确谓词边界。

## Task 0：整合 macOS 性能验收基线并建立隔离分支

**Files:**

- Existing worktree: `udbx4go/.worktrees/codex-viewer-macos-performance-acceptance`
- Preserve: `udbx4go/CHANGELOG.md`
- Preserve: `udbx4go/cmd/udbx4go-viewer/README.md`
- Create worktree: `udbx4go/.worktrees/codex-viewer-viewport-spatial-query`

- [ ] **Step 1：验证现有功能分支自身完整**

```bash
cd udbx4go/.worktrees/codex-viewer-macos-performance-acceptance
git status --short
go test ./...
cd cmd/udbx4go-viewer/frontend
npm test -- --run
npm run build
cd ../../..
node --test scripts/summarize-viewer-benchmark.test.mjs
```

Expected: worktree 无未提交改动；Go、Vitest、TypeScript/Vite 和 Node 汇总器测试全部通过。

- [ ] **Step 2：确认主检出中的维护者改动有独立归属**

```bash
cd udbx4go
git status --short
git diff -- CHANGELOG.md cmd/udbx4go-viewer/README.md
```

Expected: 只审阅，不暂存、不覆盖。若两处仍有未提交改动，本步骤停止，由维护者先提交到明确分支；不得用 `stash`、`checkout --` 或 `reset` 绕过。

- [ ] **Step 3：在清洁 `main` 上合并基准分支**

```bash
cd udbx4go
git switch main
git merge --no-ff codex/viewer-macos-performance-acceptance -m "merge: add viewer macOS performance acceptance"
go test ./...
cd cmd/udbx4go-viewer/frontend
npm test -- --run
npm run build
```

Expected: merge 成功，所有测试通过，`main` 包含 `4b268ce`。

- [ ] **Step 4：建立功能 worktree**

```bash
cd udbx4go
git worktree add .worktrees/codex-viewer-viewport-spatial-query -b codex/viewer-viewport-spatial-query main
cd .worktrees/codex-viewer-viewport-spatial-query
git status --short
git log -1 --oneline
```

Expected: 新 worktree 清洁，HEAD 为 Task 0 合并提交。

## Task 1：完成无索引包络缓存 PoC并锁定资源策略

**Files:**

- Create: `udbx4go/internal/dataset/envelope_cache_poc_test.go`
- Create: `udbx4go/scripts/run-envelope-cache-poc.sh`
- Create: `docs/superpowers/reports/2026-07-16-udbx-viewer-envelope-cache-poc.md`
- Modify: `docs/superpowers/specs/2026-07-16-udbx-viewer-viewport-spatial-query-design.md`

- [ ] **Step 1：写会失败的 PoC 夹具测试**

测试通过临时 SQLite 文件创建无 RTree 的 `poc_points` 表，使用真实 GAIA header 写入 10,000、50,000、100,000、250,000 和 500,000 条记录；断言夹具没有 `idx_poc_points_SmGeometry`，且 `substr(SmGeometry, 1, 43)` 返回固定 43 bytes。

```go
func TestEnvelopeCachePOCFixtureHasNoSpatialIndex(t *testing.T) {
    db := createEnvelopePOCFixture(t, 10_000)
    var count int
    require.NoError(t, db.QueryRow(`SELECT count(*) FROM sqlite_master WHERE name = 'idx_poc_points_SmGeometry'`).Scan(&count))
    assert.Zero(t, count)

    var header []byte
    require.NoError(t, db.QueryRow(`SELECT substr(SmGeometry, 1, 43) FROM poc_points WHERE SmID = 1`).Scan(&header))
    assert.Len(t, header, codec.GaiaHeaderLength)
}
```

- [ ] **Step 2：运行测试确认失败**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query
go test ./internal/dataset -run TestEnvelopeCachePOCFixtureHasNoSpatialIndex -count=1
```

Expected: 编译失败，提示 `createEnvelopePOCFixture` 未定义。

- [ ] **Step 3：实现夹具和基准矩阵**

在同一测试文件定义：

```go
var envelopePOCScales = []int{10_000, 50_000, 100_000, 250_000, 500_000}

func BenchmarkEnvelopeCachePOC(b *testing.B) {
    for _, size := range envelopePOCScales {
        b.Run(fmt.Sprintf("build/%d", size), func(b *testing.B) { benchmarkEnvelopeBuild(b, size) })
        b.Run(fmt.Sprintf("filter/%d", size), func(b *testing.B) { benchmarkEnvelopeFilter(b, size) })
        b.Run(fmt.Sprintf("load/%d", size), func(b *testing.B) { benchmarkCandidateLoad(b, size) })
        b.Run(fmt.Sprintf("cancel/%d", size), func(b *testing.B) { benchmarkEnvelopeCancel(b, size) })
    }
}
```

`benchmarkEnvelopeBuild` 每轮新建缓存并读取 `SmID + GAIA header`；`filter` 复用完整缓存，查询固定命中约 1% 的视口；`load` 批量读取这些 ID 并完整解码；`cancel` 在扫描约 10% 后取消 context，并断言缓存未发布。每个 benchmark 调用 `b.ReportAllocs()`，脚本同时用 `/usr/bin/time -l` 获取最大 RSS。

- [ ] **Step 4：实现可重复 PoC 脚本和报告生成**

脚本固定执行 20 次，记录 `go version`、macOS、CPU、Git commit、样本规模、`ns/op`、`B/op`、`allocs/op` 和最大 RSS；用 Node 内联脚本计算 P50/P95，并直接生成 Markdown 报告。报告必须包含以下机器判定字段，而不是人工占位值：

```json
{
  "buildP95Ms": 0,
  "filterP95Ms": 0,
  "candidateLoadP95Ms": 0,
  "rssDeltaMiB": 0,
  "cancelReleased": true,
  "accepted": false
}
```

其中数值由原始 benchmark 输出计算，`accepted` 仅在本任务四项初始目标全部满足时为 `true`。脚本不得读取或修改 `data/henan.udbx` 的索引。

- [ ] **Step 5：运行 PoC并形成决策门**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query
bash scripts/run-envelope-cache-poc.sh \
  --report /Users/zhangyuting/github/udbx4x/docs/superpowers/reports/2026-07-16-udbx-viewer-envelope-cache-poc.md
```

Expected: 报告覆盖五档规模，明确每档是否通过；最终策略由以下规则自动选出：

1. 缓存估算使用 `cap(entries) * unsafe.Sizeof(envelopeEntry{})`，不使用对象数阈值。
2. 默认单数据集预算不高于 32 MiB，当前文件总预算不高于 64 MiB。
3. 只有构建 P95 `<=500ms` 且过滤 P95 `<=100ms` 的规模可进入包络缓存。
4. 若所有规模均未通过，SDK 对无索引数据集返回 `envelope_cache_budget_exceeded` 错误；Viewer 可捕获该错误并进入私有有界预览，但后续 RTree 路径继续实施。
5. 若 500,000 档通过，也不得取消 32/64 MiB 预算。

- [ ] **Step 6：回写设计并提交**

将报告路径、实测机器、最终默认预算、是否采用分批读取写回设计文档第 10 节。

```bash
git add internal/dataset/envelope_cache_poc_test.go scripts/run-envelope-cache-poc.sh
git commit -m "perf: measure envelope cache resource policy"

cd /Users/zhangyuting/github/udbx4x
git add docs/superpowers/reports/2026-07-16-udbx-viewer-envelope-cache-poc.md \
  docs/superpowers/specs/2026-07-16-udbx-viewer-viewport-spatial-query-design.md
git commit -m "docs: record envelope cache PoC decision"
```

Expected: SDK PoC代码与项目级报告分别提交；报告所有数值来自同一次脚本运行。

## Task 2：固定 `udbx4spec` 空间查询公共契约

**Files:**

- Create: `udbx4spec/reference/json-schema/spatial/bounding-box.json`
- Create: `udbx4spec/reference/json-schema/dataset/spatial-query-options.json`
- Create: `udbx4spec/reference/json-schema/dataset/spatial-query-result.json`
- Create: `udbx4spec/reference/json-schema/enum/spatial-query-strategy.json`
- Create: `udbx4spec/reference/json-schema/enum/spatial-query-reason.json`
- Create: `udbx4spec/reference/java/meta/BoundingBox.java`
- Create: `udbx4spec/reference/java/meta/SpatialQueryOptions.java`
- Create: `udbx4spec/reference/java/meta/SpatialQueryResult.java`
- Create: `udbx4spec/reference/java/enum/SpatialQueryStrategy.java`
- Create: `udbx4spec/reference/java/enum/SpatialQueryReason.java`
- Create: `udbx4spec/tools/spatial-query-contract.test.mjs`
- Modify: `udbx4spec/reference/typescript/udbx4spec.d.ts`
- Modify: `udbx4spec/reference/json-schema/dataset/dataset-info.json`
- Modify: `udbx4spec/reference/json-schema/index.json`
- Modify: `udbx4spec/reference/java/meta/DatasetInfo.java`
- Modify: `udbx4spec/docs/01-naming-conventions.md`
- Modify: `udbx4spec/docs/02-geometry-model.md`
- Modify: `udbx4spec/docs/05-error-taxonomy.md`
- Modify: `udbx4spec/docs/06-language-mapping.md`
- Modify: `udbx4spec/docs/08-api-stable-surface.md`
- Modify: `docs/architecture/compatibility-matrix.md`

- [ ] **Step 1：写失败的契约一致性测试**

`spatial-query-contract.test.mjs` 使用 `node:test` 读取 JSON Schema 和 TypeScript 文件，断言两个策略值、六个原因码、必填字段和 `requiredIds` 最小值一致：

```js
const strategies = ['rtree', 'envelope_cache']
const reasons = [
  'invalid_viewport',
  'spatial_index_unavailable',
  'envelope_cache_budget_exceeded',
  'query_timeout',
  'corrupt_geometry',
  'unsupported_dataset_kind',
]

test('spatial query references use one strategy and reason vocabulary', async () => {
  assert.deepEqual(strategySchema.enum, strategies)
  assert.deepEqual(reasonSchema.enum, reasons)
  for (const literal of [...strategies, ...reasons]) assert.match(typeScriptReference, new RegExp(`"${literal}"`))
})
```

- [ ] **Step 2：运行测试确认失败**

```bash
cd /Users/zhangyuting/github/udbx4x
node --test udbx4spec/tools/spatial-query-contract.test.mjs
```

Expected: FAIL，提示新增 Schema 文件不存在。

- [ ] **Step 3：定义权威 TypeScript 模型**

在 `udbx4spec.d.ts` 增加并保持后续实现同名：

```ts
export interface BoundingBox {
  readonly minX: number
  readonly minY: number
  readonly maxX: number
  readonly maxY: number
}

export type SpatialQueryStrategy = 'rtree' | 'envelope_cache'
export type SpatialQueryReason =
  | 'invalid_viewport'
  | 'spatial_index_unavailable'
  | 'envelope_cache_budget_exceeded'
  | 'query_timeout'
  | 'corrupt_geometry'
  | 'unsupported_dataset_kind'

export interface SpatialQueryOptions {
  readonly bounds: BoundingBox
  readonly limit: number
  readonly requiredIds?: readonly number[]
}

export interface SpatialQueryResult<TFeature extends Feature = Feature> {
  readonly features: readonly TFeature[]
  readonly queriedBounds: BoundingBox
  readonly strategy: SpatialQueryStrategy
  readonly hasMore: boolean
}
```

给 `DatasetInfo` 增加 `readonly extent?: BoundingBox`。文档明确 `features = 前 limit 个视口匹配对象 ∪ requiredIds`，普通对象必须与 `bounds` MBR 相交，只有 required ID 可位于视口外；required ID 按规范化输入顺序追加，重叠对象去重、缺失对象忽略。`hasMore` 只描述视口匹配集合，MBR 边界相交也算命中。SDK `SpatialQueryReason` 只用于错误和 capability 诊断，不进入成功结果。

- [ ] **Step 4：实现 JSON Schema 与 Java 参考接口**

`spatial-query-options.json` 必须要求 `bounds` 和 `limit`，`requiredIds` 为唯一正整数数组；结果 Schema 必须要求 `features`、`queriedBounds`、`strategy`、`hasMore`。Java 接口使用 `List<Integer> getRequiredIds()` 和 `List<? extends Feature> getFeatures()`，不把缓存预算暴露为格式契约。

- [ ] **Step 5：更新规范语义和实现状态**

文档必须写明：

- `BoundingBox` 四个值有限且有序。
- MBR 相交公式包含边界。
- `offset` 不进入空间查询，以稳定 `SmID` 排序配合 `limit + 1`。
- Java、TypeScript 本任务只更新参考契约；Go 是首个实现，不把参考类型误记为已实现。
- 资源预算、15% 预取和前端并发是实现策略，不属于 UDBX 格式语义。

- [ ] **Step 6：验证并提交**

```bash
cd /Users/zhangyuting/github/udbx4x
node --test udbx4spec/tools/spatial-query-contract.test.mjs
find udbx4spec/reference/json-schema -name '*.json' -print0 | xargs -0 -n1 jq empty
git diff --check
git add udbx4spec docs/architecture/compatibility-matrix.md
git commit -m "spec: define viewport spatial query contract"
```

Expected: 契约测试和全部 JSON 语法验证通过。

## Task 3：实现 Go 公共类型、声明范围与安全标识符

**Files:**

- Create: `udbx4go/pkg/types/spatialquery.go`
- Create: `udbx4go/pkg/types/spatialquery_test.go`
- Create: `udbx4go/pkg/errors/spatialquery.go`
- Create: `udbx4go/pkg/errors/spatialquery_test.go`
- Create: `udbx4go/internal/sqliteutil/identifier.go`
- Create: `udbx4go/internal/sqliteutil/identifier_test.go`
- Modify: `udbx4go/pkg/types/datasetinfo.go`
- Modify: `udbx4go/internal/system/smregister.go`
- Modify: `udbx4go/internal/system/smregister_test.go`
- Modify: `udbx4go/udbx.go`

- [ ] **Step 1：写边界框、元数据和标识符失败测试**

覆盖有限值、有序、边界相交、空声明范围、中文/双引号标识符和稳定错误原因：

```go
func TestBoundingBoxValidationAndIntersection(t *testing.T) {
    box := types.BoundingBox{MinX: 0, MinY: 0, MaxX: 10, MaxY: 10}
    require.NoError(t, box.Validate())
    assert.True(t, box.Intersects(types.BoundingBox{MinX: 10, MinY: 5, MaxX: 20, MaxY: 6}))
    assert.Error(t, (types.BoundingBox{MinX: math.NaN(), MaxX: 1, MaxY: 1}).Validate())
    require.NoError(t, (types.BoundingBox{MinX: 1, MinY: 1, MaxX: 1, MaxY: 1}).Validate())
}

func TestQuoteIdentifier(t *testing.T) {
    assert.Equal(t, `"县级""区划"`, sqliteutil.QuoteIdentifier(`县级"区划`))
}
```

`SmRegisterRecord.ToDatasetInfo()` 测试要求四个范围值都有效才产生 `Extent`；任一 NULL、非有限或倒置都返回 `nil`。点数据集可以具有零宽或零高范围，`min == max` 合法。

- [ ] **Step 2：运行测试确认失败**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query
go test ./pkg/types ./pkg/errors ./internal/sqliteutil ./internal/system -run 'BoundingBox|SpatialQuery|QuoteIdentifier|DatasetInfoExtent' -count=1
```

Expected: 编译失败，提示新增类型或包不存在。

- [ ] **Step 3：实现公共类型**

```go
type BoundingBox struct { MinX, MinY, MaxX, MaxY float64 }
type SpatialQueryStrategy string
type SpatialQueryReason string

type SpatialQueryOptions struct {
    Bounds      BoundingBox
    Limit       int
    RequiredIDs []int
}

type SpatialQueryResult struct {
    Features      []*Feature
    QueriedBounds BoundingBox
    Strategy      SpatialQueryStrategy
    HasMore       bool
}

type SpatialQueryPolicy struct {
    MaxDatasetCacheBytes int64
    MaxTotalCacheBytes   int64
    BuildTimeout         time.Duration
}

type SpatialQueryCapability struct {
    Supported        bool
    RTreeAvailable   bool
    FallbackAvailable bool
    DiagnosticReason SpatialQueryReason
}
```

`BoundingBox.Validate()` 拒绝非有限值和倒置范围。`SpatialQueryOptions.Normalize()` 返回规范化副本，拒绝 `Limit <= 0` 和非正 required ID，并按首次出现顺序去重 required ID；不要让只读 `Validate()` 隐式修改调用者切片。`DefaultSpatialQueryPolicy()` 的值必须来自 Task 1 报告，且不超过 32/64 MiB。

- [ ] **Step 4：实现稳定查询错误和标识符引用**

```go
type SpatialQueryError struct {
    Reason types.SpatialQueryReason
    Err    error
}

func (e *SpatialQueryError) Error() string { return fmt.Sprintf("spatial query %s: %v", e.Reason, e.Err) }
func (e *SpatialQueryError) Unwrap() error { return e.Err }
func SpatialQueryReasonOf(err error) (types.SpatialQueryReason, bool)

func QuoteIdentifier(name string) string {
    return `"` + strings.ReplaceAll(name, `"`, `""`) + `"`
}
```

- [ ] **Step 5：映射数据集声明范围并重导出**

给 `DatasetInfo` 增加 `Extent *BoundingBox`。`ToDatasetInfo()` 只有在 `SmLeft/Bottom/Right/Top` 全部 `Valid`、有限且有序时设置范围；点范围允许零宽或零高。不要用前 N 条对象聚合结果伪装完整范围。`udbx.go` 重导出新增类型、常量、默认策略和 `SpatialQueryReasonOf`。

- [ ] **Step 6：格式化、验证和提交**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query
gofmt -w pkg/types/spatialquery.go pkg/types/spatialquery_test.go pkg/types/datasetinfo.go \
  pkg/errors/spatialquery.go pkg/errors/spatialquery_test.go internal/sqliteutil \
  internal/system/smregister.go internal/system/smregister_test.go udbx.go
go test ./pkg/types ./pkg/errors ./internal/sqliteutil ./internal/system
go test ./...
git add pkg internal/sqliteutil internal/system/smregister.go internal/system/smregister_test.go udbx.go
git commit -m "feat: add spatial query types and dataset extents"
```

Expected: Go 全量测试通过。

## Task 4：实现真实 RTree 能力探测与查询路径

**Files:**

- Create: `udbx4go/internal/dataset/spatial_capability.go`
- Create: `udbx4go/internal/dataset/spatial_capability_test.go`
- Create: `udbx4go/internal/dataset/spatial_query.go`
- Create: `udbx4go/internal/dataset/spatial_query_test.go`
- Modify: `udbx4go/internal/system/geometrycolumns.go`
- Modify: `udbx4go/internal/system/geometrycolumns_test.go`
- Modify: `udbx4go/internal/dataset/vector.go`
- Modify: `udbx4go/datasource.go`

- [ ] **Step 1：写能力探测失败测试**

临时库覆盖：正确 RTree；`spatial_index_enabled=1` 但表缺失；普通表冒充 RTree；缺少 `pkid/xmin/xmax/ymin/ymax`；注册表与 `geometry_columns` 表名/几何列不一致；中文表名。核心断言：

```go
capability, err := detectSpatialCapability(ctx, db, info)
require.NoError(t, err)
assert.True(t, capability.RTreeAvailable)
assert.Equal(t, "idx_县级区划_SmGeometry", capability.RTreeName)
```

对缺失或结构错误只返回 `RTreeAvailable=false` 和诊断原因 `spatial_index_unavailable`，不得执行拼接 SQL或崩溃。

- [ ] **Step 2：运行能力测试确认失败**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query
go test ./internal/dataset -run TestDetectSpatialCapability -count=1
```

Expected: 编译失败，提示 `detectSpatialCapability` 未定义。

- [ ] **Step 3：实现能力探测**

探测顺序固定为：支持的 DatasetKind -> `geometry_columns` 唯一记录 -> 声明 `spatial_index_enabled=1` -> `sqlite_master.sql` 包含 `USING rtree` -> `PRAGMA table_info` 五个必需列。索引名由实际物理表和几何列派生，但每个标识符都必须经过 `sqliteutil.QuoteIdentifier`。

- [ ] **Step 4：写 RTree 查询失败测试**

构造边界相交、稳定 SmID 顺序和 required ID 场景：

```go
result, err := querier.Query(ctx, types.SpatialQueryOptions{
    Bounds: types.BoundingBox{MinX: 0, MinY: 0, MaxX: 10, MaxY: 10},
    Limit: 2,
    RequiredIDs: []int{99, 2, 99},
})
require.NoError(t, err)
assert.Equal(t, types.SpatialQueryStrategyRTree, result.Strategy)
assert.Equal(t, []int{1, 2, 99}, featureIDs(result.Features))
assert.True(t, result.HasMore)
```

ID 99 位于视口外；它追加在普通 limit 结果之后，不占 limit，重复 ID 只返回一次。损坏完整几何必须返回 `corrupt_geometry`，不能跳过后伪装为空。

- [ ] **Step 5：运行查询测试确认失败**

```bash
go test ./internal/dataset -run 'TestSpatialQueryRTree|TestSpatialQueryRequiredIDs|TestSpatialQueryCorruptGeometry' -count=1
```

Expected: 编译失败，提示 `SpatialQuerier` 或 `Query` 未定义。

- [ ] **Step 6：实现 RTree 候选和批量要素读取**

候选 SQL 使用参数绑定和稳定 SmID 排序。RTree `pkid` 按 SpatiaLite 语义关联物理表 `rowid`，不得假设任意 UDBX 的 `pkid` 数值都可直接当作 `SmID`：

```sql
SELECT d."<id-column>"
FROM "<rtree>" AS r
JOIN "<dataset-table>" AS d ON d.rowid = r.pkid
WHERE r.xmax >= ? AND r.xmin <= ? AND r.ymax >= ? AND r.ymin <= ?
ORDER BY d."<id-column>"
LIMIT ?
```

参数依次为 `bounds.minX, bounds.maxX, bounds.minY, bounds.maxY, limit+1`。取出第 `limit+1` 条只设置 `hasMore`，不进入普通 ID。`VectorDataset.loadFeaturesByIDs` 分批构造参数占位符并完整解码；普通候选按 `SmID` 稳定排序，required IDs 按规范化输入顺序追加，重叠项去重、缺失项忽略。表名和几何列只走安全引用函数，查询值全部绑定。

- [ ] **Step 7：暴露 DataSource 入口**

```go
func (ds *DataSource) QuerySpatial(
    ctx context.Context,
    datasetName string,
    options SpatialQueryOptions,
) (*SpatialQueryResult, error)

func (ds *DataSource) GetSpatialQueryCapability(
    ctx context.Context,
    datasetName string,
) (*SpatialQueryCapability, error)
```

Task 4 暂时只允许 RTree 可用数据集成功；无 RTree 返回测试可识别的 `spatial_index_unavailable`，Task 5 再接入完整包络缓存。Viewer 私有有界预览在 Task 6 分层处理。

- [ ] **Step 8：格式化、验证和提交**

```bash
gofmt -w internal/dataset/spatial_* internal/system/geometrycolumns* internal/dataset/vector.go datasource.go
go test ./internal/system ./internal/dataset -count=1
go test ./...
git add internal/dataset internal/system/geometrycolumns.go internal/system/geometrycolumns_test.go datasource.go
git commit -m "feat: query viewport candidates through UDBX RTree"
```

Expected: 所有 RTree 单元测试和 Go 全量测试通过。

## Task 5：实现 GAIA 包络缓存与预算治理

**Files:**

- Create: `udbx4go/internal/dataset/envelope_cache.go`
- Create: `udbx4go/internal/dataset/envelope_cache_test.go`
- Modify: `udbx4go/internal/codec/gaia.go`
- Modify: `udbx4go/internal/codec/codec_test.go`
- Modify: `udbx4go/internal/dataset/spatial_query.go`
- Modify: `udbx4go/internal/dataset/spatial_query_test.go`
- Modify: `udbx4go/datasource.go`

- [ ] **Step 1：写严格 GAIA MBR 失败测试**

覆盖 2D/3D Point、Line、Region header，及短数据、错误起始标记、错误字节序、错误 `0x7c`、NaN/Inf 和倒置 MBR：

```go
func TestReadGaiaEnvelopeRejectsNonFiniteMBR(t *testing.T) {
    blob := codec.WriteGaiaHeader(4326, [4]float64{math.NaN(), 0, 1, 1}, codec.GeoTypePoint)
    _, err := codec.ReadGaiaEnvelope(blob)
    require.Error(t, err)
}
```

- [ ] **Step 2：运行 codec 测试确认失败**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query
go test ./internal/codec -run TestReadGaiaEnvelope -count=1
```

Expected: 编译失败，提示 `ReadGaiaEnvelope` 未定义。

- [ ] **Step 3：实现只读 header 的包络解析**

`ReadGaiaEnvelope(data []byte) (types.BoundingBox, error)` 复用 `ReadGaiaHeader`，并调用 `BoundingBox.Validate()`；不得解码坐标数组。

- [ ] **Step 4：写缓存生命周期与预算失败测试**

测试要求：

- 两个并发请求只构建一次，等待者复用同一完整缓存。
- 预估超过单数据集预算时不开始 SQL 扫描。
- 第二图层使总预算超过上限时不驱逐第一个活跃缓存。
- 构建中 context 取消、超时、损坏 header 或实际容量超限时不发布残缺缓存。
- `DataSource.Close()` 清空条目和已预留字节。
- 缓存命中按 SmID 稳定排序，边界接触算相交。

```go
cache, err := manager.GetOrBuild(ctx, cacheKey, objectCount, build)
require.NoError(t, err)
assert.True(t, cache.Complete())
assert.LessOrEqual(t, manager.TotalBytes(), policy.MaxTotalCacheBytes)
```

- [ ] **Step 5：运行缓存测试确认失败**

```bash
go test ./internal/dataset -run 'TestEnvelopeCache|TestSpatialQueryEnvelope|TestSpatialQueryBudgetRejection' -count=1
```

Expected: 编译失败，提示 `EnvelopeCacheManager` 未定义。

- [ ] **Step 6：实现连续缓存和原子发布**

```go
type envelopeEntry struct {
    ID                 int64
    MinX, MinY         float64
    MaxX, MaxY         float64
}

type envelopeCache struct {
    entries []envelopeEntry
    bytes   int64
}
```

构建 SQL 只读 `SmID` 和 `substr(<geometry>, 1, 43)`；每批检查 `ctx.Err()`。预估字节为 `int64(objectCount) * int64(unsafe.Sizeof(envelopeEntry{}))`，实际字节以 slice capacity 计算。只有扫描、校验、排序全部成功后，持锁核对总预算并发布；任何失败关闭 rows、释放预留、唤醒等待者且不留下 map 条目。

- [ ] **Step 7：接入包络缓存和预算错误**

`SpatialQuerier.Query` 顺序固定为：选项合法性检查 -> context 检查 -> capability 探测 -> RTree（可用时）或完整包络缓存（无可用 RTree 时）-> 追加 required IDs -> 批量读取完整几何。包络命中取 `limit+1`；普通候选必须与视口 MBR 相交，required IDs 按规范化输入顺序追加并去重。缓存预算不允许时不执行非空间采样，而是返回：

```go
result, err := querier.QueryWithEnvelopeCache(ctx, options, manager)
assert.Nil(t, result)
reason, ok := udbxerrors.SpatialQueryReasonOf(err)
assert.True(t, ok)
assert.Equal(t, types.SpatialQueryReasonEnvelopeCacheBudgetExceeded, reason)
```

超时返回带 `query_timeout` 的错误，不在已过期 context 上继续处理；损坏 header/完整几何返回 `corrupt_geometry`。Text/CAD 返回 `unsupported_dataset_kind`，由 Viewer 保留私有有界路径。以上是评审后修订的 SDK/Viewer 分层，不改写最初计划的 RED 发生过程。

- [ ] **Step 8：验证取消、race 和全量测试**

```bash
gofmt -w internal/codec/gaia.go internal/codec/codec_test.go internal/dataset/envelope_cache* \
  internal/dataset/spatial_query* datasource.go
go test ./internal/codec ./internal/dataset -count=1
go test -race ./internal/dataset -count=1
go test ./...
```

Expected: 缓存并发测试无 race，所有 Go 测试通过。

- [ ] **Step 9：提交**

```bash
git add internal/codec internal/dataset/envelope_cache* internal/dataset/spatial_query* datasource.go
git commit -m "feat: query unindexed datasets through envelope cache"
```

## Task 6：接入 Viewer Go DTO、真实 viewport 和文件生命周期

**Files:**

- Modify: `udbx4go/cmd/udbx4go-viewer/app.go`
- Modify: `udbx4go/cmd/udbx4go-viewer/app_test.go`
- Modify: `udbx4go/cmd/udbx4go-viewer/settings.go`
- Modify: `udbx4go/cmd/udbx4go-viewer/settings_test.go`
- Modify generated: `udbx4go/cmd/udbx4go-viewer/frontend/wailsjs/go/main/App.d.ts`
- Modify generated: `udbx4go/cmd/udbx4go-viewer/frontend/wailsjs/go/main/App.js`
- Modify generated: `udbx4go/cmd/udbx4go-viewer/frontend/wailsjs/go/models.ts`

- [ ] **Step 1：写 DTO 和调用路径失败测试**

扩展请求/响应：

```go
type SpatialPreviewRequestDTO struct {
    Viewport    *BoundingBoxDTO `json:"viewport,omitempty"`
    Limit       int             `json:"limit"`
    MaxVertices int             `json:"maxVertices"`
    Simplify    bool            `json:"simplify"`
    RequiredIDs []int           `json:"requiredIds,omitempty"`
}

type SpatialPreviewDTO struct {
    // 保留现有字段
    QueriedBounds  *BoundingBoxDTO `json:"queriedBounds,omitempty"`
    Strategy       string          `json:"strategy"`
    HasMore        bool            `json:"hasMore"`
    DegradedReason string          `json:"degradedReason,omitempty"`
    QueryDurationMS float64        `json:"queryDurationMs"`
    FileGeneration uint64          `json:"fileGeneration"`
}
```

给 `SpatialSummaryDTO` 增加 `ViewportQuerySupported`、`RTreeAvailable` 和可选 `QueryDiagnosticReason`。测试验证：合法 viewport 传给 SDK；非法 viewport 返回 `invalid_viewport`；`Extent` 来自 `SmRegister`；required ID 位于视口外仍返回；SDK RTree/缓存状态与 Viewer 私有采样状态分层映射；Text/CAD 不调用 SDK 视口查询；顶点预算截断不改变 SDK 的 `hasMore` 语义。`SpatialPreviewDTO.degradedReason` 是 Viewer 诊断字段，不对应 SDK `SpatialQueryResult` 字段。

- [ ] **Step 2：运行 Viewer Go 测试确认失败**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query/cmd/udbx4go-viewer
go test -run 'TestViewerSpatialViewport|TestViewerSpatialDeclaredExtent|TestViewerSpatialRequiredID|TestViewerSpatialReason' -count=1
```

Expected: 编译或断言失败，因为 `viewport` 当前未消费且响应缺字段。

- [ ] **Step 3：实现 DTO 映射和分流**

`LoadSpatialPreview` 的分流固定为：

1. Point/Line/Region/Z 且 viewport 非空：`DataSource.QuerySpatial`。
2. Point/Line/Region/Z 且 viewport 为空：仅兼容首次无视口调用的有界预览。
3. Text/CAD：忽略 viewport，保留当前有界预览，`strategy=bounded_sample`、`degradedReason=unsupported_dataset_kind`。
4. Tabular：返回稳定不支持错误。

当第 1 项返回 `envelope_cache_budget_exceeded` 时，Viewer 捕获该特定错误并通过稳定 SmID 顺序的 `ListContext` 生成私有 `bounded_sample`；其他 SDK 错误保持失败。该 preview 可保留请求 `queriedBounds` 和 `degradedReason` 供协调器/UI 关联，但它不是 SDK 空间查询成功结果。

`GetDatasetSpatialSummary` 不再为范围而读取前 1,000 条几何；直接使用 `DatasetInfo.Extent`。只有声明范围无效时才允许 `Extent=nil`，由前端显示范围不可用并保留当前视图。

`formatPreviewFeatures` 接收 required ID 集合。普通视口对象受顶点预算约束；当前单选 required 对象即使位于普通预算截断点之后也必须追加一次，确保定位与高亮不丢失。该对象不改变 SDK `hasMore`，响应通过现有顶点预算采样状态说明普通集合已截断。

- [ ] **Step 4：保护打开/关闭和查询并发**

给 `App` 增加 DataSource 生命周期锁和 generation。空间查询获取当前 generation 和 DataSource，使用 Task 1 校准的超时 context；切换文件等待当前有界查询退出后关闭旧 DataSource。响应携带 `fileGeneration`，前端还要做自己的生命周期判断，形成双保险。

- [ ] **Step 5：固定 Viewer 后端策略**

`settings.go` 提供 `spatialQueryPolicy()`，值来自 Task 1 报告并调用 SDK `DefaultSpatialQueryPolicy()`；本阶段不在设置对话框加入缓存 MiB 或并发数字段，避免让未稳定的内部调优参数成为用户契约。现有要素上限和顶点预算继续控制每次响应体。

- [ ] **Step 6：生成 Wails 绑定并验证**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query/cmd/udbx4go-viewer
gofmt -w app.go app_test.go settings.go settings_test.go
go test ./...
wails generate module
cd frontend
npm run build
cd ../../..
```

Expected: 生成模型包含 `requiredIds`、`queriedBounds`、`strategy`、`hasMore`、`degradedReason`、`queryDurationMs` 和 `fileGeneration`。

- [ ] **Step 7：提交**

```bash
git add cmd/udbx4go-viewer/app.go cmd/udbx4go-viewer/app_test.go \
  cmd/udbx4go-viewer/settings.go cmd/udbx4go-viewer/settings_test.go \
  cmd/udbx4go-viewer/frontend/wailsjs
git commit -m "feat: expose viewport spatial previews to viewer"
```

## Task 7：实现 OpenLayers 稳定视口和原子 Source 更新

**Files:**

- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/SpatialRendererAdapter.ts`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/OpenLayersSpatialRendererAdapter.ts`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/OpenLayersSpatialRendererAdapter.test.ts`

- [ ] **Step 1：写 `moveend`、定位和 Source 保留失败测试**

测试使用 mock Map/View/VectorSource，断言：

- mount 后只注册一次 `moveend`，不注册 `change:center`/`change:resolution`。
- `moveend` 只发送有限、有序视口。
- `fitBounds` 对点、线、面 BBox 使用既有类型化范围算法，不把线面压成点。
- `setLayer` 先构造完整新要素数组，转换失败时旧 Source 不清空；成功时一次 `clear(true) + addFeatures`。
- destroy 注销 listener 并不再发 viewport。

```ts
expect(mapOn).toHaveBeenCalledWith('moveend', expect.any(Function))
expect(viewOn).not.toHaveBeenCalledWith('change:center', expect.any(Function))
expect(oldSource.getFeatures()).toHaveLength(3)
```

- [ ] **Step 2：运行测试确认失败**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query/cmd/udbx4go-viewer/frontend
npm test -- --run src/spatial/OpenLayersSpatialRendererAdapter.test.ts
```

Expected: FAIL，当前 adapter 监听连续 view change 且 Source 先清空。

- [ ] **Step 3：扩展 adapter 契约**

```ts
interface SpatialRendererAdapter {
  // 现有方法
  fitBounds(bounds: BoundingBox, geometryKind: 'point' | 'line' | 'polygon'): void
  onViewportChange(handler: (viewport: BoundingBox) => void): () => void
}
```

`fitFeature` 继续服务当前 Source 内对象；新增 `fitBounds` 服务属性表选择的视口外对象和数据集声明范围。无效 BBox 直接返回 false/不改变 view。

- [ ] **Step 4：实现稳定视口与原子替换**

`mount` 在 `map.on('moveend', listener)` 中调用 `calculateExtent`。`setLayer` 先执行 `flatMap(toOpenLayersFeature)`；任一后端声明支持但前端无法转换的几何抛出错误，调用方保留旧 preview。成功后才替换 Source。不要通过清空 Source 表示 loading。

- [ ] **Step 5：验证并提交**

```bash
npm test -- --run src/spatial/OpenLayersSpatialRendererAdapter.test.ts
npm run build
git add src/spatial/SpatialRendererAdapter.ts src/spatial/OpenLayersSpatialRendererAdapter.ts \
  src/spatial/OpenLayersSpatialRendererAdapter.test.ts
git commit -m "feat: emit stable OpenLayers viewports"
```

Expected: adapter 测试和前端构建通过。

## Task 8：实现多图层查询协调器和 React 状态流

**Files:**

- Create: `frontend/src/spatial/ViewportQueryCoordinator.ts`
- Create: `frontend/src/spatial/ViewportQueryCoordinator.test.ts`
- Modify: `frontend/src/types/index.ts`
- Modify: `frontend/src/hooks/useUDBX.ts`
- Modify: `frontend/src/hooks/useUDBX.test.tsx`
- Modify: `frontend/src/components/MapWorkspace.tsx`
- Modify: `frontend/src/components/MapWorkspace.test.tsx`
- Modify: `frontend/src/components/LayerPanel.tsx`
- Modify: `frontend/src/components/LayerPanel.test.tsx`
- Modify: `frontend/src/components/InspectorPanel.tsx`
- Modify: `frontend/src/App.tsx`
- Modify: corresponding component tests

- [ ] **Step 1：写协调器失败测试**

使用 `vi.useFakeTimers()` 和可控 Promise 覆盖：250ms 防抖；同图层一个执行中加一个最新待执行；中间视口被覆盖；全局并发不超过 1；旧版本、隐藏、移除、文件切换结果丢弃；失败不调用 `applyPreview`；结束后立即执行最新 pending。

```ts
coordinator.scheduleViewport(viewportA, visibleLayers, fileGeneration)
await vi.advanceTimersByTimeAsync(200)
expect(loadPreview).not.toHaveBeenCalled()
await vi.advanceTimersByTimeAsync(50)
expect(loadPreview).toHaveBeenCalledTimes(1)
```

- [ ] **Step 2：运行协调器测试确认失败**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query/cmd/udbx4go-viewer/frontend
npm test -- --run src/spatial/ViewportQueryCoordinator.test.ts
```

Expected: FAIL，文件和类尚不存在。

- [ ] **Step 3：实现纯 TypeScript 协调器**

```ts
interface LayerRequestState {
  appliedVersion: number
  nextVersion: number
  inFlight: SpatialQueryJob | null
  pending: SpatialQueryJob | null
}

interface SpatialQueryJob {
  datasetName: string
  bounds: BoundingBox
  requiredIds: number[]
  fileGeneration: number
  version: number
}
```

`scheduleViewport` 先扩展 15% buffer，再对每个可见 Point/Line/Region/Z 图层安排 job。若同层 in-flight 存在，只覆盖 pending；全局 semaphore 初始为 1。应用前逐项检查 generation、图层仍存在可见、version 最新、返回 `queriedBounds` 与请求完全一致。`invalidateLayer` 清除 pending 并使版本失效，`invalidateAll` 用于文件切换和 destroy。

- [ ] **Step 4：写 useUDBX/MapWorkspace 失败测试**

覆盖以下用户流程：

1. 加入 Point/Line/Region/Z 图层时只加载 summary，不做无 viewport 的全量预览；声明范围 fit 后的 moveend 才查询。
2. Text/CAD 加图仍立即走有界预览。
3. 查询中 `preview` 保持旧值，只设置 `queryStatus='loading'`。
4. 成功原子替换 preview；失败保留旧 preview 和错误原因。
5. `hasMore` 显示“当前范围 N+ 个对象，请继续放大”。
6. 无索引采样显示“无空间索引，显示有界预览”。
7. 隐藏/移除图层和切换文件调用失效方法。

- [ ] **Step 5：实现图层查询状态和多图层调度**

`MapLayerState` 增加：

```ts
queryStatus: 'idle' | 'loading' | 'ready' | 'degraded' | 'error'
queryError: string | null
lastQueriedBounds?: BoundingBox
```

`useUDBX` 持有单个 coordinator 实例和递增 `fileGeneration`。它把 `LoadSpatialPreview` 包装为依赖，更新指定图层，不用全局 `loading` 阻塞地图。MapWorkspace mount 时连接 `onViewportChange`，unmount 时解除 listener；新图层有效声明范围使用 `fitBounds` 触发首次 `moveend`。

- [ ] **Step 6：实现轻量状态 UI**

LayerPanel 每行只显示一个最高优先级状态：失败 > 降级 > 截断 > 加载。MapWorkspace 保留现有非阻塞角标，不新增弹窗；普通模式不显示策略和耗时，`ShowPreviewStats=true` 时才显示 `strategy/queryDurationMs/featureCount/vertexCount/reason`。

- [ ] **Step 7：验证并提交协调器和基础状态流**

```bash
npm test -- --run src/spatial/ViewportQueryCoordinator.test.ts src/hooks/useUDBX.test.tsx \
  src/components/MapWorkspace.test.tsx src/components/LayerPanel.test.tsx
npm run build
git add src/spatial/ViewportQueryCoordinator* src/types/index.ts src/hooks/useUDBX* \
  src/components/MapWorkspace* src/components/LayerPanel*
git commit -m "feat: coordinate viewport queries across map layers"
```

Expected: 多图层、失效和保留旧 Source 的测试通过。

- [ ] **Step 8：写视口外选择联动失败测试**

属性表选择一个当前 Source 不含的线/面对象：先取得属性和 BBox，调用 `fitBounds`，新 moveend 请求携带当前单选 `requiredIds=[SmID]`，响应后对象存在且高亮。缺失对象、损坏几何、无效 BBox 时保留表格选择并显示“定位失败”，不得定位到 `[x,y,x,y]` 虚构点范围。

- [ ] **Step 9：实现选择定位和高亮**

MapWorkspace 接收 `selectedFeatureAttributes`。当选择变化且设置允许自动定位时，按 `geometryType` 映射 point/line/polygon，调用 `fitBounds(attributes.bbox, kind)`；协调器从 `selectedMapFeature` 生成当前图层唯一 required ID。Source 更新后 `setSelection` 继续用 `datasetName + featureID` 样式高亮。

- [ ] **Step 10：验证完整前端并提交选择联动**

```bash
npm test -- --run
npm run build
git add src/components/InspectorPanel* src/components/MapWorkspace* src/App* src/hooks/useUDBX* src/types/index.ts
git commit -m "feat: keep offscreen selections in viewport results"
```

Expected: 全部 Vitest 和 TypeScript/Vite 构建通过。

## Task 9：加入真实样本、race 和 SDK 性能回归

**Files:**

- Modify: `udbx4go/real_samples_test.go`
- Modify: `udbx4go/real_samples_benchmark_test.go`
- Modify: `udbx4go/internal/dataset/spatial_query_test.go`

- [ ] **Step 1：写 `henan.udbx` 真实样本失败测试**

测试必须只读打开：

- `weibo`：能力为 RTree，查询小视口返回 `strategy=rtree`，所有普通结果 MBR 相交，数量 `<=limit`。
- `县级行政区划`：没有真实 RTree，当前真实样本在 Task 1 预算内成功进入 `envelope_cache`；若缓存超预算，SDK 必须返回 `envelope_cache_budget_exceeded` 错误，只有 Viewer 可将该错误映射为私有 `bounded_sample`。
- `公路`：RTree 路径。
- 中文物理表名不触发 SQL 语法错误。
- required ID 位于视口外仍返回且不影响 `hasMore`。

```go
result, err := ds.QuerySpatial(ctx, "weibo", udbx4go.SpatialQueryOptions{
    Bounds: udbx4go.BoundingBox{MinX: 113.5, MinY: 34.5, MaxX: 114.0, MaxY: 35.0},
    Limit: 1000,
})
require.NoError(t, err)
assert.Equal(t, udbx4go.SpatialQueryStrategyRTree, result.Strategy)
assert.LessOrEqual(t, len(result.Features), 1000)
```

- [ ] **Step 2：运行真实样本测试确认失败或缺口**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query
UDBX_REAL_SAMPLES=1 go test -run 'TestRealHenan.*SpatialQuery' -count=1
```

Expected: 新测试至少因尚未覆盖真实结构而失败；记录具体元数据差异，只修正通用探测或解码逻辑，不硬编码数据集名。

- [ ] **Step 3：修正真实格式差异并建立 benchmark**

```go
func BenchmarkRealHenanWeiboSpatialQuery(b *testing.B) { /* 固定视口热查询 */ }
func BenchmarkRealHenanCountyEnvelopeQuery(b *testing.B) { /* 首次构建与热过滤分组 */ }
```

benchmark 报告 `allocs/op`，冷构建与热查询分开，不能用一次平均值掩盖首次成本。

- [ ] **Step 4：运行性能和 race 门禁**

```bash
UDBX_REAL_SAMPLES=1 go test -run 'TestRealHenan.*SpatialQuery' -count=1
go test -race ./...
go test -run '^$' -bench 'BenchmarkRealHenan(WeiboSpatialQuery|CountyEnvelopeQuery)' -benchmem -count=20 | tee .benchmark-results/spatial-query.txt
```

Expected: 真实样本测试和 race 通过；RTree 热查询 P95 `<=100ms`，包络缓存满足 Task 1 最终门槛。若不满足，停止前端打包验收，先回到 Task 4/5 优化查询或批量读取。

- [ ] **Step 5：提交**

```bash
git add real_samples_test.go real_samples_benchmark_test.go internal/dataset/spatial_query_test.go
git commit -m "test: cover real UDBX viewport queries"
```

## Task 10：扩展 macOS 打包应用基准并校准前端并发

**Files:**

- Modify: `udbx4go/cmd/udbx4go-viewer/benchmark.go`
- Modify: `udbx4go/cmd/udbx4go-viewer/benchmark_test.go`
- Modify: `frontend/src/benchmark/types.ts`
- Modify: `frontend/src/benchmark/runBenchmarkScenario.ts`
- Modify: `frontend/src/benchmark/runBenchmarkScenario.test.ts`
- Modify: `frontend/src/benchmark/BenchmarkRunner.tsx`
- Modify: `frontend/src/benchmark/BenchmarkRunner.test.tsx`
- Modify: `udbx4go/scripts/run-viewer-macos-benchmark.sh`
- Modify: `udbx4go/scripts/summarize-viewer-benchmark.mjs`
- Modify: `udbx4go/scripts/summarize-viewer-benchmark.test.mjs`
- Create: `docs/superpowers/reports/2026-07-16-udbx-viewer-viewport-spatial-query-acceptance.md`

- [ ] **Step 1：写新基准协议和汇总失败测试**

场景协议增加视口序列和预期策略：

```ts
interface BenchmarkViewportStep {
  bounds: BoundingBox
  expectedStrategy: SpatialQueryStrategy
}

interface BenchmarkSpatialMetrics {
  backendQueryMs: number[]
  moveendToRenderMs: number[]
  maxConcurrentQueries: number
  staleResultsDiscarded: number
  staleResultApplied: boolean
  finalFeatureCount: number
  blankRenderCount: number
}
```

汇总测试要求输出 P50/P95、峰值 RSS、错误轮次、是否实际丢弃陈旧结果、是否应用旧结果、canvas 非白屏和门槛结论；缺任何一轮或 RSS 采样时整体失败。

- [ ] **Step 2：运行测试确认失败**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query/cmd/udbx4go-viewer
go test -run TestBenchmarkSpatial -count=1
cd frontend
npm test -- --run src/benchmark
cd ../../..
node --test scripts/summarize-viewer-benchmark.test.mjs
```

Expected: 新指标字段缺失导致失败。

- [ ] **Step 3：实现固定视口序列和指标采集**

新增三个打包场景，每个运行 5 轮冷/热合计 10 轮：

1. `henan-weibo-rtree-pan-zoom`：连续 8 个普通视口步骤，再执行 1 次确定性 stale probe，验证 RTree 和最终视口。
2. `henan-county-envelope-selection`：3 个普通无索引范围步骤，再执行 1 次确定性 stale probe，验证 envelope cache、第二页面对象选择、定位和 required ID；真实样本自动结果为当前视口 162 个对象，164 是全数据集人工属性表总数。
3. `sampledata-multilayer-viewport`：点线面加 CAD，多图层显隐、移除和连续平移。

评审后修订的 BenchmarkRunner 使用真实 `ViewportQueryCoordinator` 与真实 Wails `LoadSpatialPreview`：受控 Promise 门先暂缓 probe 的第一份真实响应，待 latest 同步增加图层版本后释放 first，确定性要求每轮 `staleResultsDiscarded >= 1` 且 `staleResultApplied=false`。渲染计时只等待 OpenLayers `rendercomplete`，并完整扫描分块 canvas alpha；`finalFeatureCount > 0` 但无非透明像素仍计为白屏。记录协调器最大并发、待执行峰值和最终清空状态。`run-viewer-macos-benchmark.sh` 新增 `--acceptance-report <absolute-path>`，汇总器直接把同一批原始结果生成到项目级验收文档，避免人工转录数值。

- [ ] **Step 4：执行并发候选测量**

先以并发 1 跑完整十轮；再仅在同一构建和样本上以 2、3 运行候选。选择规则：

- 所有场景无失败、无迟到结果、无请求堆积。
- `moveend -> render` P95 不高于并发 1 的 95%。
- 峰值 RSS 不高于并发 1 的 110%。
- 不满足时最终值保持 1；满足多个时选择较小值。

最终值写入一个前端策略常量并重跑十轮，不能把临时候选构建作为最终报告。

- [x] **Step 5：构建、安装并执行最终验收**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query
bash scripts/run-viewer-macos-benchmark.sh \
  --acceptance-report /Users/zhangyuting/github/udbx4x/docs/superpowers/reports/2026-07-16-udbx-viewer-viewport-spatial-query-acceptance.md
```

Expected: 最终报告记录 commit、macOS、CPU、内存、样本 SHA256、应用路径、三场景各十轮原始结果；RTree P95 `<=100ms`，端到端 P95 `<=300ms`，RSS 满足 Task 1 预算，每轮 `staleResultsDiscarded >= 1`、`staleResultApplied=false`、`blankRenderCount=0`、`pendingFinal=0`。

2026-07-20 验收状态：Git `18633217b781078ad88362c97630d3b1cf5c4f55` 的 x86_64 + arm64 universal app 已完成三场景各 cold 5 + warm 5，共 30 轮；全部 `status=passed`，上述四项严格门禁逐轮通过，summary 全部 gates 为 `true`。可执行文件 SHA256 为 `888ac79586f54d6788ba7a1395afa31fbdf7098f8bdcc24f9131ca39d15eed2b`。旧报告因没有确定性 stale probe 和 canvas 像素检查，仅作为历史性能与交互证据。

- [x] **Step 6：按来源记录打包应用交互与生命周期证据**

证据不得统称为“人工六项均完成”。第 1-4 项是同机同样本人工交互；第 5 项是自动化故障注入；第 6 项是真实文件切换加自动化生命周期。2026-07-22 已在最终 packaged app 上重新执行第 1-4 项和真实 `henan.udbx -> SampleData.udbx` 切换；自动 stale/canvas 门禁仍独立记录，不被改写为人工证据。

1. 人工：`henan.udbx/weibo` 平移缩放只加载当前范围，放大后截断提示消失。
2. 人工：县级行政区划全数据集 164 条；第二页 `SmID 101 / 商水县` 能按面范围定位并高亮，当前自动视口结果可少于全量对象数。
3. 人工：`SampleData.udbx` 点、线、面、CAD 多图层可显隐/移除；CAD 继续有界预览。
4. 人工：快速连续缩放不会白屏或回跳旧范围。
5. 自动化故障注入：单图层查询失败保留旧图形，其他图层可继续操作。
6. 真实切换 + 自动化生命周期：关闭/切换文件后，回归测试证明旧请求、旧 generation 和未决并发槽不写入或阻塞新地图。

人工结果与自动报告写入同一验收文档，失败项必须含复现步骤和日志，不写“基本通过”。

- [x] **Step 7：验证和提交**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query
go test ./...
go test -race ./...
cd cmd/udbx4go-viewer/frontend
npm test -- --run
npm run build
cd ../../..
node --test scripts/summarize-viewer-benchmark.test.mjs
git add cmd/udbx4go-viewer scripts
git commit -m "perf: verify packaged viewport spatial queries"

cd /Users/zhangyuting/github/udbx4x
git add docs/superpowers/reports/2026-07-16-udbx-viewer-viewport-spatial-query-acceptance.md
git commit -m "docs: record viewport query acceptance"
```

Expected: 代码和验收报告分别提交，所有自动门禁通过。

## Task 11：更新 SDK、Viewer 和项目状态文档

**Files:**

- Modify: `udbx4go/API.md`
- Modify: `udbx4go/API.zh.md`
- Modify: `udbx4go/README.md`
- Modify: `udbx4go/README.zh.md`
- Modify: `udbx4go/CHANGELOG.md`
- Modify: `udbx4go/udbx4spec-compliance-report.md`
- Modify: `udbx4go/cmd/udbx4go-viewer/README.md`
- Modify: `docs/superpowers/specs/2026-07-16-udbx-viewer-viewport-spatial-query-design.md`
- Modify: `docs/architecture/compatibility-matrix.md`
- Modify: `ROADMAP.md`

- [ ] **Step 1：写最终 API 示例和行为边界**

中英文 API 文档给出可运行示例：

```go
ctx, cancel := context.WithTimeout(context.Background(), time.Second)
defer cancel()

result, err := ds.QuerySpatial(ctx, "weibo", udbx4go.SpatialQueryOptions{
    Bounds: udbx4go.BoundingBox{MinX: 113.5, MinY: 34.5, MaxX: 114.0, MaxY: 35.0},
    Limit: 1000,
    RequiredIDs: []int{12345},
})
```

解释普通对象必须与 bounds MBR 相交、只有 required ID 可位于视口外、`hasMore`、required ID 不占 limit、SDK 两种成功 strategy、六个错误/capability reason、缓存仅在 DataSource 生命周期存在、Text/CAD 非首期 SDK 空间查询范围。预算超限返回 `envelope_cache_budget_exceeded` 错误；Viewer 私有 `bounded_sample` 与 `degradedReason` 需单独说明。

- [ ] **Step 2：更新 Viewer 操作和诊断说明**

README 说明：加入图层后的首次定位、当前范围提示、无索引降级、选择视口外对象、设置中的要素/顶点上限含义、如何运行 SDK PoC 和 macOS 打包基准。不得把 32/64 MiB 写成格式限制，必须标为当前默认资源策略。

- [ ] **Step 3：更新状态、合规和路线图**

设计状态改为“已实现并验收”，链接两个报告；合规矩阵把 Go 标为 implemented/tested，Java/TypeScript 标为 reference-only；ROADMAP 将本阶段完成，并把 Text/CAD 视口查询、投影转换、精确拓扑谓词列为后续工作。

- [ ] **Step 4：全量验证**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query
go test ./...
go test -race ./...
cd cmd/udbx4go-viewer/frontend
npm test -- --run
npm run build
cd /Users/zhangyuting/github/udbx4x
node --test udbx4spec/tools/spatial-query-contract.test.mjs
find udbx4spec/reference/json-schema -name '*.json' -print0 | xargs -0 -n1 jq empty
git diff --check
```

Expected: Go、race、Vitest、前端构建、规范契约和 JSON 校验全部通过。

- [ ] **Step 5：提交文档**

```bash
cd /Users/zhangyuting/github/udbx4x/udbx4go/.worktrees/codex-viewer-viewport-spatial-query
git add API.md API.zh.md README.md README.zh.md CHANGELOG.md \
  udbx4spec-compliance-report.md cmd/udbx4go-viewer/README.md
git commit -m "docs: document Go viewport spatial queries"

cd /Users/zhangyuting/github/udbx4x
git add docs/superpowers/specs/2026-07-16-udbx-viewer-viewport-spatial-query-design.md \
  docs/architecture/compatibility-matrix.md ROADMAP.md
git commit -m "docs: complete viewport spatial query roadmap"
```

## 最终验收清单

- [x] `udbx4spec` 的 TypeScript、JSON Schema、Java 参考类型使用完全相同的字段、两种 SDK 成功策略和原因码；`SpatialQueryResult` 不含降级字段。
- [x] Point、Line、Region 和 Z 类型按稳定视口查询；Text/CAD 保持有界预览。
- [x] `henan.udbx/weibo` 走真实 RTree，不把 469,308 条完整几何发送到前端。
- [x] 无索引数据集只在时间和内存预算允许时构建完整包络缓存，残缺缓存永不查询。
- [x] 没有固定 50,000 或其他对象数准入阈值。
- [x] `features` 和 `hasMore` 严格遵守视口集合与 required IDs 的规范语义。
- [x] 每图层最多一个执行中请求和一个最新 pending，全局并发为打包 PoC 的较小合格值。
- [x] 查询中和失败时旧 Source 保留，成功后原子替换。
- [x] 隐藏、移除、文件切换和旧版本结果不会更新地图。
- [x] 表格选择视口外点、线、面按真实对象 BBox 定位并高亮。
- [x] 源 UDBX 文件无写入、无持久索引和无 TEMP RTree。
- [x] Go 全量/race、前端 Vitest/build、规范契约、真实样本、PoC 和打包应用验收全部通过；packaged 30 轮逐轮观察到陈旧结果丢弃、无陈旧应用、无 canvas 白屏且 pending 清空。

## 回滚边界

- 规范提交一旦被 SDK 使用，不单独回滚字段名；需要修正时先改规范再改实现。
- RTree、包络缓存、Viewer DTO、前端协调器各自独立提交，可在对应阶段失败时回滚到上一阶段，不得用前端全量过滤替代失败的 SDK 路径。
- PoC 不通过时只关闭无索引缓存准入，不能跳过 RTree、生命周期、迟到结果和选择联动实现。
- 打包验收不通过时保留旧有界预览作为发布开关，视口查询默认不开启，直到性能和稳定性门禁通过。
