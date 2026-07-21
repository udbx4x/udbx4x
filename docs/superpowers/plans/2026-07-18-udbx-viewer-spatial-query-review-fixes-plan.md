# Viewer 空间查询评审修复实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 修复 PR #2 中 SDK 空间查询契约、能力探测和 packaged benchmark 真实性问题，使 `QuerySpatial` 始终保持视口语义，同时保留 Viewer 的明确有界预览降级。

**Architecture:** `udbx4spec` 将 SDK `SpatialQueryStrategy` 收敛为 `rtree | envelope_cache`；`udbx4go.QuerySpatial` 在包络缓存超预算时返回稳定原因错误。Wails Viewer 捕获该错误后使用现有 `ListContext` 按稳定 ID 顺序生成 `bounded_sample`，并单独维护 Viewer 预览策略。benchmark 使用受控 Promise 门确定性制造旧请求，并以 OpenLayers `rendercomplete` 和 canvas 非透明像素验证真实绘制。

**Tech Stack:** Go 1.24、SQLite、testify、TypeScript、React、Vitest、OpenLayers、Node.js test、AJV、Wails v2、GitHub Actions。

---

## 文件结构与职责

- `udbx4spec/docs/08-api-stable-surface.md`：SDK 视口空间查询的权威行为契约。
- `udbx4spec/reference/json-schema/enum/spatial-query-strategy.json`：SDK 策略枚举，只允许真实空间路径。
- `udbx4spec/reference/typescript/udbx4spec.d.ts`、`reference/java/enums/SpatialQueryStrategy.java`：跨语言参考类型。
- `udbx4spec/tools/spatial-query-contract.test.mjs`：Schema、TypeScript、Java 三方一致性门禁。
- `udbx4go/internal/dataset/spatial_query.go`：RTree、包络缓存和预算错误，不承担 Viewer 采样。
- `udbx4go/internal/dataset/spatial_capability.go`：分别报告 RTree 与可执行 fallback 能力。
- `udbx4go/cmd/udbx4go-viewer/app.go`：把 SDK 预算错误映射为 Viewer 有界预览。
- `frontend/src/benchmark/runBenchmarkScenario.ts`：场景编排和策略证据校验。
- `frontend/src/benchmark/BenchmarkRunner.tsx`：真实协调器、确定性陈旧请求和渲染事实采集。
- `frontend/src/spatial/OpenLayersSpatialRendererAdapter.ts`：OpenLayers 完整渲染等待和 canvas 像素读取。
- `scripts/summarize-viewer-benchmark.mjs`：要求每轮实际观察到陈旧结果丢弃。

### Task 1：收紧 `udbx4spec` SDK 空间查询契约

**Files:**
- Modify: `udbx4spec/tools/spatial-query-contract.test.mjs`
- Modify: `udbx4spec/reference/json-schema/enum/spatial-query-strategy.json`
- Modify: `udbx4spec/reference/typescript/udbx4spec.d.ts`
- Modify: `udbx4spec/reference/java/enums/SpatialQueryStrategy.java`
- Modify: `udbx4spec/docs/01-naming-conventions.md`
- Modify: `udbx4spec/docs/05-error-taxonomy.md`
- Modify: `udbx4spec/docs/08-api-stable-surface.md`

- [x] **Step 1：写失败契约测试**

将测试期望改为 SDK 只包含两种策略，并增加明确拒绝 `bounded_sample` 的结果测试：

```js
const strategyValues = ["rtree", "envelope_cache"];

test("bounded_sample is a Viewer preview strategy, not an SDK spatial query result", async () => {
  const { validators } = await loadContractValidators();
  assertAjvInvalid(validators.result, {
    features: [],
    queriedBounds: { minX: 0, minY: 0, maxX: 1, maxY: 1 },
    strategy: "bounded_sample",
    hasMore: false,
  }, "enum");
});
```

- [x] **Step 2：运行测试并确认 RED**

Run: `cd /Users/zhangyuting/github/udbx4x/udbx4spec && npm run test:spatial-query-contract`

Expected: FAIL；Schema、TypeScript 或 Java 仍包含 `bounded_sample`，且新增实例未被 enum 拒绝。

- [x] **Step 3：最小修改规范与参考定义**

JSON enum 改为：

```json
"enum": [
  "rtree",
  "envelope_cache"
]
```

TypeScript union 改为：

```ts
export type SpatialQueryStrategy =
  | "rtree"
  | "envelope_cache";
```

Java enum 改为：

```java
public enum SpatialQueryStrategy {
    RTREE("rtree"),
    ENVELOPE_CACHE("envelope_cache");
}
```

`08-api-stable-surface.md` 必须明确：普通 `features` 都与 `bounds` MBR 相交，只有 `requiredIds` 可位于视口外；缓存预算不足返回 `envelope_cache_budget_exceeded` 错误；非空间采样不属于 SDK 成功结果。同步清理命名和错误文档中的三策略表述。

- [x] **Step 4：运行契约测试并确认 GREEN**

Run: `npm run test:spatial-query-contract`

Expected: 全部 Node/AJV/TypeScript/Java 契约测试 PASS。

- [x] **Step 5：提交规范分支**

```bash
git add docs reference tools/spatial-query-contract.test.mjs
git commit -m "spec: keep viewport queries spatial"
```

完成记录：质量审查进一步确认严格空间成功结果没有降级路径，因此追加提交 `spec: separate spatial query diagnostics`，从 SDK `SpatialQueryResult` 删除 `degradedReason`；六个原因码保留用于错误和 capability。最终契约测试 `19/19` 通过，规范与质量复审均通过。

### Task 2：让 SDK 返回预算错误，并由 Viewer 单独降级

**Files:**
- Modify: `udbx4go/internal/dataset/spatial_query_test.go`
- Modify: `udbx4go/internal/dataset/spatial_query.go`
- Modify: `udbx4go/pkg/types/spatialquery.go`
- Modify: `udbx4go/pkg/types/spatialquery_test.go`
- Modify: `udbx4go/udbx.go`
- Modify: `udbx4go/cmd/udbx4go-viewer/app_test.go`
- Modify: `udbx4go/cmd/udbx4go-viewer/app.go`

- [x] **Step 1：写 SDK RED 测试**

用完全不相交的视口和拒绝缓存预算的 manager 替换旧成功采样断言：

```go
func TestSpatialQueryBudgetRejectionReturnsErrorWithoutNonSpatialFeatures(t *testing.T) {
    // 使用现有 createSpatialQueryFixture、removeSpatialRTree 和小预算 manager。
    result, err := querier.QueryWithEnvelopeCache(context.Background(), types.SpatialQueryOptions{
        Bounds: types.BoundingBox{MinX: -100, MinY: -100, MaxX: -50, MaxY: -50},
        Limit: 2,
        RequiredIDs: []int{99},
    }, manager)

    assert.Nil(t, result)
    reason, ok := udbxerrors.SpatialQueryReasonOf(err)
    require.True(t, ok)
    assert.Equal(t, types.SpatialQueryReasonEnvelopeCacheBudgetExceeded, reason)
}
```

- [x] **Step 2：写 Viewer RED 测试**

扩展 `bounded sample` 子测试：实际表包含 ID 10、20、30、99，声明对象数触发预算拒绝；视口与普通对象不相交，`Limit=2`、`RequiredIDs=[99]`。断言 Viewer 成功返回 `[10,20,99]`、`strategy=bounded_sample`、预算原因、`HasMore=true`，并保留请求视口用于协调器关联。

- [x] **Step 3：运行定向测试并确认 RED**

Run: `go test ./internal/dataset -run 'BudgetRejection' -v`

Expected: FAIL；SDK 当前返回成功的 `bounded_sample`。

Run: `go test ./cmd/udbx4go-viewer -run 'MapsRTreeCacheAndBoundedSampleStates' -v`

Expected: FAIL；Viewer 还没有从 SDK 预算错误恢复。

- [x] **Step 4：实现 SDK 最小修复**

预算拒绝分支改为错误：

```go
if stderrors.Is(err, errEnvelopeCacheBudgetExceeded) {
    return nil, false, "", "", spatialQueryFailure(
        types.SpatialQueryReasonEnvelopeCacheBudgetExceeded,
        udbxerrors.ConstraintError("spatial query envelope cache exceeds the configured resource budget", err),
    )
}
```

删除 `queryBoundedSampleIDs`、`SpatialQueryStrategyBoundedSample` 和根包公开别名；更新对应枚举测试。

- [x] **Step 5：实现 Viewer 有界预览 helper**

在 `app.go` 定义 Viewer 私有常量和 helper：

```go
const spatialPreviewStrategyBoundedSample = "bounded_sample"

func (a *App) loadBoundedPreviewFeatures(
    ctx context.Context,
    ds interface{},
    limit int,
    requiredIDs []int,
) ([]*types.Feature, bool, error) {
    ordinary, err := a.listPreviewFeatures(ctx, ds, &types.QueryOptions{Limit: limit + 1})
    if err != nil { return nil, false, err }
    hasMore := len(ordinary) > limit
    if hasMore { ordinary = ordinary[:limit] }
    if len(requiredIDs) == 0 { return ordinary, hasMore, nil }
    required, err := a.listPreviewFeatures(ctx, ds, &types.QueryOptions{IDs: requiredIDs, Limit: len(requiredIDs)})
    if err != nil { return nil, false, err }
    return append(ordinary, required...), hasMore, nil
}
```

`LoadSpatialPreview` 仅在 `SpatialQueryReasonOf(queryErr)` 为 `envelope_cache_budget_exceeded` 时调用该 helper，设置请求 `QueriedBounds`、Viewer 私有 `bounded_sample` 和降级原因；其他错误原样返回。Text/CAD 继续使用同一 Viewer 私有策略。

- [x] **Step 6：运行定向和模块测试并确认 GREEN**

Run: `go test ./internal/dataset -run 'SpatialQuery' -v`

Run: `go test ./cmd/udbx4go-viewer -run 'SpatialReason|RequiredID' -v`

Expected: PASS，且 SDK 不再存在成功 `bounded_sample` 路径。

- [x] **Step 7：提交原子修复**

```bash
git add internal/dataset pkg/types udbx.go cmd/udbx4go-viewer/app.go cmd/udbx4go-viewer/app_test.go
git commit -m "fix: separate spatial queries from viewer sampling"
```

完成记录：提交 `2997f32` 分离 SDK 与 Viewer 采样，`fa1e8b0` 恢复既有最小 preview limit，`f059016` 锁定 required ID 重叠、尾排和缺失语义。SDK 与 Viewer 两个 Go module 的普通/race 测试通过；规范和质量复审均通过。SDK API/README/合规报告的旧描述按任务边界留到 Task 7 统一更新。

### Task 3：让 capability 只声明可执行 fallback

**Files:**
- Modify: `udbx4go/internal/dataset/spatial_capability_test.go`
- Modify: `udbx4go/internal/dataset/spatial_capability.go`

- [x] **Step 1：写 capability RED 测试**

增加表驱动测试，分别删除 `geometry_columns` 记录、物理几何列和 ID 列：

```go
assert.True(t, capability.Supported)
assert.False(t, capability.RTreeAvailable)
assert.False(t, capability.FallbackAvailable)
assert.Equal(t, types.SpatialQueryReasonSpatialIndexUnavailable, capability.DiagnosticReason)
```

同时保留“列有效但 RTree 关闭/缺失”用例，断言 `FallbackAvailable=true`。

- [x] **Step 2：运行测试并确认 RED**

Run: `go test ./internal/dataset -run 'Capability.*Fallback' -v`

Expected: 缺少元数据或列的用例 FAIL，当前统一返回 `true`。

- [x] **Step 3：实现最小能力分流**

将 `unavailable` 改为显式参数：

```go
unavailable := func(fallbackAvailable bool) *detectedSpatialCapability {
    return &detectedSpatialCapability{Capability: &types.SpatialQueryCapability{
        Supported: true,
        FallbackAvailable: fallbackAvailable,
        DiagnosticReason: types.SpatialQueryReasonSpatialIndexUnavailable,
    }}
}
```

只有完成表、ID 列、几何列校验后，RTree 声明关闭、表缺失或结构无效才传 `true`；元数据、ID 列或几何列不可执行时传 `false`。

- [x] **Step 4：运行测试并确认 GREEN**

Run: `go test ./internal/dataset -run 'Capability' -v`

Expected: PASS。

- [x] **Step 5：提交**

```bash
git add internal/dataset/spatial_capability.go internal/dataset/spatial_capability_test.go
git commit -m "fix: report executable spatial fallbacks"
```

完成记录：提交 `f84c362`；元数据/物理列失败与 RTree-only 失败已分开报告，定向、全量和 race 测试通过，规范与质量复审均通过。

### Task 4：拒绝缺失的 benchmark 策略证据

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/runBenchmarkScenario.test.ts`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/runBenchmarkScenario.ts`

- [x] **Step 1：写策略证据 RED 测试**

为 `runViewportStep` 分别返回 `strategies: undefined` 和 `strategies: []`，断言场景 reject：

```ts
await expect(runBenchmarkScenario(config, dependencies)).rejects.toThrow('missing strategy evidence')
```

- [x] **Step 2：运行测试并确认 RED**

Run: `npm test -- src/benchmark/runBenchmarkScenario.test.ts`

Expected: FAIL；当前 `undefined` 被替换成期望值，空数组也通过。

- [x] **Step 3：实现最小校验**

```ts
function assertExpectedStrategies(expectedStrategy: string, strategies: string[] | undefined): void {
  if (!strategies?.length) {
    throw new Error(`missing strategy evidence for ${expectedStrategy}`)
  }
  if (strategies.some((strategy) => strategy !== expectedStrategy)) {
    throw new Error(`expected strategy ${expectedStrategy}, received ${strategies.join(', ')}`)
  }
}
```

- [x] **Step 4：运行测试并确认 GREEN**

Run: `npm test -- src/benchmark/runBenchmarkScenario.test.ts`

Expected: PASS。

- [x] **Step 5：提交**

```bash
git add cmd/udbx4go-viewer/frontend/src/benchmark/runBenchmarkScenario.ts cmd/udbx4go-viewer/frontend/src/benchmark/runBenchmarkScenario.test.ts
git commit -m "fix: require benchmark strategy evidence"
```

完成记录：提交 `617b4ec` 增加缺失证据校验，`4f5e618` 将回归测试锁定到正式测量步骤并补充阶段上下文。前端 `194/194` 与 production build 通过，规范与质量复审通过。

### Task 5：确定性验证 packaged app 丢弃陈旧结果

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/types.ts`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/runBenchmarkScenario.test.ts`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/runBenchmarkScenario.ts`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/BenchmarkRunner.test.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/BenchmarkRunner.tsx`
- Modify: `udbx4go/scripts/summarize-viewer-benchmark.test.mjs`
- Modify: `udbx4go/scripts/summarize-viewer-benchmark.mjs`

- [x] **Step 1：写场景与汇总 RED 测试**

给 `BenchmarkDependencies` 增加必需方法：

```ts
runStaleViewportProbe: (
  first: BenchmarkViewportStep,
  latest: BenchmarkViewportStep,
  requiredIDs: number[],
) => Promise<BenchmarkViewportResult>
```

测试断言 `runBenchmarkScenario` 调用 probe；汇总测试断言任一轮 `staleResultsDiscarded === 0` 时 `observedStaleDiscard=false` 并使总门禁失败。

- [x] **Step 2：运行测试并确认 RED**

Run: `npm test -- src/benchmark/runBenchmarkScenario.test.ts src/benchmark/BenchmarkRunner.test.tsx`

Run: `node --test scripts/summarize-viewer-benchmark.test.mjs`

Expected: FAIL；依赖方法和 stale-discard 门禁尚不存在。

- [x] **Step 3：实现 benchmark 专用响应门**

`BenchmarkRunner` 在 probe 期间：

1. 对 first 调用真实 `LoadSpatialPreview`，但用 deferred Promise 暂缓向 coordinator 返回。
2. `applyLoading` 观察到 first 已启动后，立即 schedule latest；`scheduleViewport` 同步递增 version。
3. latest 已排入后释放 first；coordinator 必须把 first 计入 `staleResultsDiscarded`，随后执行 latest。
4. probe 只在 latest 的 `queriedBounds` 已应用并完成绘制时 resolve。

核心门对象：

```ts
interface StaleProbeGate {
  firstVersion: number
  firstStarted: Promise<void>
  releaseFirst: () => void
}
```

实现必须复用生产 `ViewportQueryCoordinator` 和真实 Wails `LoadSpatialPreview`，只控制 Promise 返回时序，不伪造查询结果。

- [x] **Step 4：把 probe 纳入场景和汇总门禁**

使用 `viewportSteps[0]` 和最后一个 step 运行一次 probe，验证策略、记录延迟，并要求最终 coordinator metrics：

```ts
if (coordinatorMetrics.staleResultsDiscarded < 1) {
  throw new Error('stale viewport probe did not discard an obsolete result')
}
```

汇总增加 `observedStaleDiscard`，要求所有真实轮次均为 `true`。

- [x] **Step 5：运行定向测试并确认 GREEN**

Run: `npm test -- src/benchmark/runBenchmarkScenario.test.ts src/benchmark/BenchmarkRunner.test.tsx`

Run: `node --test scripts/summarize-viewer-benchmark.test.mjs`

Expected: PASS，并有测试证明 first 在 latest 调度后才释放、最终范围为 latest。

- [x] **Step 6：提交**

```bash
git add cmd/udbx4go-viewer/frontend/src/benchmark scripts/summarize-viewer-benchmark.mjs scripts/summarize-viewer-benchmark.test.mjs
git commit -m "test: exercise stale packaged viewport results"
```

完成记录：提交 `01dc613` 使用真实 `ViewportQueryCoordinator` 和 Wails `LoadSpatialPreview`，以受控 Promise 门确定性制造并丢弃陈旧请求；场景与汇总均要求每轮 `staleResultsDiscarded >= 1`。代码质量审查发现单步骤或首尾同范围可能误通过，追加提交 `acf44dc` 在任何 benchmark 副作用前拒绝无效场景。定向测试 `25/25`、前端全量测试 `200/200`、汇总与 CLI 测试及构建通过，规范与质量复审均通过。

### Task 6：用 `rendercomplete` 和 canvas 像素验证非白屏

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/OpenLayersSpatialRendererAdapter.test.ts`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/OpenLayersSpatialRendererAdapter.ts`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/BenchmarkRunner.test.tsx`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/benchmark/BenchmarkRunner.tsx`

- [x] **Step 1：写渲染 RED 测试**

将现有事件测试改为只在 `rendercomplete` resolve；增加 canvas 测试：透明像素返回 false，任一 alpha 非零返回 true。

```ts
expect(adapter.hasRenderedFeaturePixels()).toBe(false)
pixelData[3] = 255
expect(adapter.hasRenderedFeaturePixels()).toBe(true)
```

BenchmarkRunner 测试断言 `finalFeatureCount > 0` 但像素检查为 false 时 `blankRender=true`。

- [x] **Step 2：运行测试并确认 RED**

Run: `npm test -- src/spatial/OpenLayersSpatialRendererAdapter.test.ts src/benchmark/BenchmarkRunner.test.tsx`

Expected: FAIL；适配器仍监听 `postrender` 且没有像素 API。

- [x] **Step 3：实现完整渲染与像素检查**

`waitForRenderComplete` 改为监听 `rendercomplete`，timeout 时解绑同一事件。新增：

```ts
private container: HTMLElement | null = null

hasRenderedFeaturePixels(): boolean {
  const canvases = this.container?.querySelectorAll<HTMLCanvasElement>('.ol-layer canvas') ?? []
  return Array.from(canvases).some((canvas) => {
    if (canvas.width <= 0 || canvas.height <= 0) return false
    const context = canvas.getContext('2d', { willReadFrequently: true })
    if (!context) return false
    const pixels = context.getImageData(0, 0, canvas.width, canvas.height).data
    for (let index = 3; index < pixels.length; index += 4) {
      if (pixels[index] !== 0) return true
    }
    return false
  })
}
```

`mount` 在创建 map 前保存 `this.container = container`，`destroy` 在清理 map 后设置 `this.container = null`，避免读取已卸载页面的旧 canvas。

Benchmark `blankRender` 改为 `finalFeatureCount === 0 || !adapter.hasRenderedFeaturePixels()`。

- [x] **Step 4：运行测试并确认 GREEN**

Run: `npm test -- src/spatial/OpenLayersSpatialRendererAdapter.test.ts src/benchmark/BenchmarkRunner.test.tsx`

Expected: PASS。

- [x] **Step 5：提交**

```bash
git add cmd/udbx4go-viewer/frontend/src/spatial/OpenLayersSpatialRendererAdapter.ts cmd/udbx4go-viewer/frontend/src/spatial/OpenLayersSpatialRendererAdapter.test.ts cmd/udbx4go-viewer/frontend/src/benchmark/BenchmarkRunner.tsx cmd/udbx4go-viewer/frontend/src/benchmark/BenchmarkRunner.test.tsx
git commit -m "test: verify rendered viewport pixels"
```

完成记录：提交 `7c20f70` 将等待信号切换为 `rendercomplete`，保存并清理 mount container，以 canvas alpha 作为非白屏证据，并将该证据纳入 benchmark。质量审查后追加 `469ad1c`：统一清理 pending render waits，覆盖 destroy、重复 mount、并发等待和同步异常；像素检查按每块最多 `256 * 1024` 像素完整扫描，降低单次分配峰值且不采用可能漏掉小要素的抽样。定向测试 `43/43`、前端全量测试 `213/213`、构建通过，规范与质量复审均通过。

### Task 7：统一文档并重新验收发布

**Files:**
- Modify: `udbx4go/API.md`
- Modify: `udbx4go/API.zh.md`
- Modify: `udbx4go/README.md`
- Modify: `udbx4go/README.zh.md`
- Modify: `udbx4go/CHANGELOG.md`
- Modify: `udbx4go/cmd/udbx4go-viewer/README.md`
- Modify: `docs/superpowers/reports/2026-07-16-udbx-viewer-viewport-spatial-query-acceptance.md`
- Modify: `docs/superpowers/plans/2026-07-16-udbx-viewer-viewport-spatial-query-plan.md`

- [x] **Step 1：同步长期文档事实**

统一写明：

- SDK `QuerySpatial` 只有 `rtree | envelope_cache`，预算不足返回错误。
- Viewer `bounded_sample` 是非空间有界预览，不属于 SDK 结果。
- 人工第 1 至 4 项、自动化故障注入第 5 项、真实切换加自动化生命周期第 6 项分别记录，不再写“人工六项均完成”。
- 旧 benchmark 因缺少确定性 stale probe 和像素门禁降为历史证据。

- [x] **Step 2：执行 Go 全量验证**

Run: `go test ./...`

Run: `go test -race ./...`

Expected: PASS，0 failures。

- [x] **Step 3：执行 Viewer 前端与脚本验证**

Run: `cd cmd/udbx4go-viewer/frontend && npm test`

Expected: 全部测试 PASS。

Run: `npm run build`

Expected: exit 0；允许既有 chunk-size warning，不允许 TypeScript/Vite error。

Run: `node --test scripts/*.test.mjs`

Run: `bash scripts/viewer-benchmark-process.test.sh`

Run: `bash scripts/viewer-benchmark-rss.test.sh`

Run: `bash scripts/viewer-benchmark-transaction.test.sh`

Expected: 全部 PASS。

- [x] **Step 4：重新构建和运行 macOS packaged benchmark**

使用 `cmd/udbx4go-viewer/README.md` 中固定命令构建 universal `.app`，然后运行 `scripts/run-viewer-macos-benchmark.sh`。新报告必须满足：每轮 `staleResultsDiscarded >= 1`、`staleResultApplied=false`、`blankRenderCount=0`、`pendingFinal=0`，并记录新提交 SHA 和新 App SHA256。

- [x] **Step 5：提交文档和最终验收结果**

```bash
git add API.md API.zh.md README.md README.zh.md CHANGELOG.md cmd/udbx4go-viewer/README.md
git commit -m "docs: align viewport query acceptance"
```

根工作区只暂存验收报告和原实施计划：

```bash
git add docs/superpowers/reports/2026-07-16-udbx-viewer-viewport-spatial-query-acceptance.md docs/superpowers/plans/2026-07-16-udbx-viewer-viewport-spatial-query-plan.md
git commit -m "docs: refresh viewer viewport acceptance"
```

- [x] **Step 6：推送并更新 PR**

先推送 `udbx4spec` 分支并创建 Draft PR；再推送 `codex/viewer-viewport-spatial-query` 更新 `udbx4x/udbx4go#2`。回读两个 PR 的 head SHA、CI、mergeability 和 Draft 状态；在修复后评审完成前不转为 Ready。

完成记录：Go 提交 `a61bc58` 同步 packaged mock fixture，`390bf48` 统一 SDK/Viewer 长期文档，完整 PR 复审后追加 `1863321` 修正 Z 数据集定位类型；根提交 `05ba323` 修订原计划与验收报告。Go 两个 module 的普通/race 测试、前端 `215/215`、Node 脚本 `24/24`、三项 shell 测试、规范契约 `22/22` 和 build 均通过。Git `18633217b781078ad88362c97630d3b1cf5c4f55` 的 x86_64 + arm64 universal app 完成 30 轮真实验收：每轮 `staleResultsDiscarded=1`、`staleResultApplied=false`、`blankRenderCount=0`、`pendingFinal=0`；可执行文件 SHA256 为 `888ac79586f54d6788ba7a1395afa31fbdf7098f8bdcc24f9131ca39d15eed2b`。完整 PR 规范与代码质量复审均通过。2026-07-21 按依赖顺序完成合并：规范 PR `udbx4x/udbx4spec#6` 的 HEAD `093f208` 合入 `main` merge commit `081e8e92`；Go PR `udbx4x/udbx4go#2` 的 HEAD `1863321` 合入 `main` merge commit `decef683`。Go `main` 合并后 Actions `Go #29840291787` 成功，Build、Test 和 Upload coverage 全部通过；规范仓当前未配置 checks。
